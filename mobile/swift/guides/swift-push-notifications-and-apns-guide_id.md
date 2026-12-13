---
title: "Panduan Rekayasa Push Notification dan APNs untuk Swift"
description: "Panduan produksi untuk notifikasi remote di iOS: autentikasi APNs berbasis token, siklus hidup dan rotasi device token, otorisasi provisional, kategori actionable dan deep link, notification service extension untuk media kaya, silent push sebagai petunjuk cache, kontrak payload, dan observabilitas pengiriman."
category: "mobile"
technology: "swift"
difficulty: "advanced"
type: "guide"
locale: "id"
---

# Panduan Rekayasa Push Notification dan APNs untuk Swift

## Pendahuluan

Push notification adalah bagian dari aplikasi iOS yang paling sering dirilis terakhir dan paling sulit diubah setelahnya. Kode di sisi klien singkat — satu permintaan izin, satu panggilan registrasi, satu method delegate — tetapi sistem di sekelilingnya tidak. Device token adalah kredensial yang dirotasi oleh Apple, skema payload adalah kontrak yang dibagi dengan backend yang mungkin bukan milik tim Anda, dan setiap keputusan perilaku (apa yang membangunkan aplikasi, apa yang menampilkan banner, apa yang lolos dari mode Focus) dikodekan di header dan key payload, bukan di Swift.

Hasilnya adalah fitur yang bekerja di demo dan gagal di produksi dengan cara yang tidak terlihat di simulator: token yang berhenti cocok setelah restore, notifikasi yang tiba tetapi tidak pernah dirender, silent push yang diam-diam tidak melakukan apa pun karena payload melebihi 4 KB, atau action yang membuka aplikasi tetapi berakhir di layar kosong.

Panduan ini memperlakukan notifikasi sebagai infrastruktur. Cakupannya adalah siklus hidup token, model otorisasi, desain payload, kontrak server, extension, pengujian, dan metrik yang dibutuhkan untuk membedakan pipeline yang rusak dari pengguna yang memang sedang sepi. Asumsinya adalah aplikasi yang sudah berjalan di iOS 16 atau lebih baru dan backend yang berbicara HTTP/2 ke APNs.

Arsitektur acuan yang dibangun panduan ini:

```text
Backend ──HTTP/2 + JWT──► APNs ──┬── payload alert ──► Notification Service Extension ──► banner/UI
                                 └── payload background (content-available) ──► aplikasi, dibatasi sistem

Perangkat ──token──► Backend (upsert, versi, hapus saat 410)
Perangkat ──event open/action──► Analitik (satu-satunya sinyal pengiriman yang andal)
```

## Praktik Terbaik

### 1. Perlakukan Device Token sebagai Kredensial yang Berotasi, Bukan User ID

Device token mengidentifikasi satu instalasi aplikasi pada satu perangkat, dalam satu environment. Token berubah setelah restore perangkat, instalasi ulang aplikasi, migrasi OS, dan kadang tanpa tindakan pengguna sama sekali. Menyimpannya sebagai satu kolom pada baris user lalu menganggapnya selesai menjamin sebagian pengguna Anda diam-diam berhenti menerima apa pun.

Simpan token pada tabel tersendiri dengan kunci `(token, topic, environment)` dan timestamp `last_seen_at`, lalu unggah ulang pada setiap cold launch. Token tetap valid sampai APNs mengembalikan `410 Unregistered` untuk token tersebut — itulah satu-satunya sinyal otoritatif, sehingga worker pengiriman Anda harus menanganinya sebagai cabang normal, bukan pengecualian.

### 2. Daftarkan Kategori dan Action Sebelum Notifikasi Pertama

Kategori notifikasi didaftarkan dengan `setNotificationCategories(_:)` dan hanya berlaku untuk notifikasi yang tiba *setelah* registrasi. Jika registrasi dilakukan setelah pengambilan data jaringan atau di dalam alur onboarding, notifikasi pertama yang diketuk pengguna akan dirender tanpa tombol action-nya, dan ketukan itu akan didekode sebagai default action biasa.

Daftarkan secara sinkron di `application(_:didFinishLaunchingWithOptions:)`, sebelum pekerjaan asinkron apa pun. Kategori tidak mahal: sekumpulan identifier dan judul statis, tanpa jaringan, tanpa disk.

### 3. Gerbang Permintaan Izin pada Konteks, Bukan pada Launch

Prompt sistem hanya bisa ditampilkan sekali. Pengguna yang menekan "Don't Allow" sambil menutup layar onboarding yang tidak berkaitan telah menghapus kanal tersebut secara permanen sejauh aplikasi Anda concerned — Anda tidak bisa meminta ulang, hanya mengarahkan mereka ke Settings dan berharap.

Mintalah pada momen nilainya jelas: setelah pengguna memfavoritkan item, berlangganan sebuah thread, atau mengonfirmasi pesanan. Gunakan `UNAuthorizationOptions.provisional` bila Anda ingin uji senyap (`provisional` mengirim ke Notification Center tanpa prompt dan naik ke prompt penuh saat pengguna pertama kali berinteraksi), dan baca kembali `notificationSettings()` sebelum mengasumsikan sebuah kanal tersedia.

### 4. Pilih Push Type yang Tepat untuk Pekerjaannya

`apns-push-type` bukan opsional pada APNs saat ini dan nilai yang salah membuat pengiriman gagal sepenuhnya. Notifikasi alert memakai `alert` dan membutuhkan `apns-priority: 10`; sinkronisasi background memakai `background` dan membutuhkan `apns-priority: 5`. Memakai `alert` prioritas 10 untuk pemanasan cache membuang baterai pengguna dan bisa terkena rate limit, sedangkan memakai `background` untuk sesuatu yang harus dilihat pengguna tidak menghasilkan apa pun yang terlihat.

Pilih type dari niat yang berorientasi pengguna, lalu payload mengikuti. Pesan dari rekan kerja adalah `alert`. "Kotak masuk Anda berubah, ambil saat nyaman" adalah `background`. Pembaruan Live Activity adalah `liveactivity` dan memakai ActivityKit, bukan jalur alert.

### 5. Jaga Payload Alert Tetap Kecil, Stabil, dan Bebas Data Sensitif

Payload notifikasi remote biasa dibatasi 4 KB. Melebihinya tidak terpotong dengan rapi — APNs menolak request tersebut. Teks panjang, thumbnail base64, dan objek terserialisasi adalah penyebab umumnya.

Payload juga dapat dibaca siapa pun yang memegang perangkat dan sering ditampilkan di lock screen. Jangan pernah menaruh access token, alamat lengkap, atau detail kesehatan di `aps.alert`. Kirim identifier dan string tampilan singkat; biarkan aplikasi (atau service extension) mengambil bagian sensitif lewat kanal yang terautentikasi.

Terakhir, beri versi pada kontrak tersebut. Tambahkan key `schema_version` dan buat klien mentoleransi key tak dikenal, sehingga backend dapat meluncurkan field baru tanpa mengoordinasikan rilis aplikasi.

### 6. Gunakan Notification Service Extension untuk Media, Bukan untuk Logika Bisnis

`mutable-content: 1` mengarahkan alert melalui `UNNotificationServiceExtension` Anda, yang memberi sekitar 30 detik untuk memutasi konten — biasanya mengunduh dan melampirkan gambar. Itulah satu-satunya penggunaan yang resmi.

Banyak tim melangkah lebih jauh: menyinkronkan database lokal, menandai pesan terbaca, menjalankan analitik. Ini rapuh. Extension adalah proses terpisah dengan anggaran waktu ketat, hanya diluncurkan ketika notifikasi tiba, dan jika melewati anggarannya sistem memanggil `serviceExtensionTimeWillExpire()` lalu mengirimkan apa pun yang sudah Anda siapkan. Jaga extension tetap idempoten dan best-effort: selalu kirimkan *sesuatu*, dan perlakukan setiap kegagalan sebagai fallback ke payload teks asli.

### 7. Jadikan Silent Push Sebuah Petunjuk, Tidak Pernah Sumber Kebenaran

Notifikasi `content-available: 1` membangunkan aplikasi di background tanpa UI yang terlihat pengguna. Pengirimannya dibatasi sistem berdasarkan seberapa sering aplikasi dipakai, dan secara eksplisit tidak dijamin tersampaikan. Pengiriman bisa tertunda berjam-jam atau dilewati sepenuhnya pada mode hemat daya.

Karena itu payload tidak boleh membawa state yang dibutuhkan aplikasi — hanya instruksi untuk mengambilnya. Aplikasi harus memperlakukan silent push sebagai "server mengira ada sesuatu yang baru", melakukan fetch terautentikasi, dan tetap benar ketika push tersebut tidak pernah datang (yang memang harus demikian, karena pengguna juga bisa membuka aplikasi secara langsung).

### 8. Buat Pengiriman Server Idempoten dan Token Tetap Higienis

Push adalah masalah fan-out: satu event logis, N perangkat, M percobaan ulang. Tanpa idempotensi Anda akan mengirim duplikat saat retry, dan tanpa higiene token Anda akan menumpuk token mati sampai sebagian besar volume pengiriman terbuang.

Setel `apns-collapse-id` pada notifikasi yang saling menggantikan (status pesanan, thread chat), sehingga yang baru menggantikan yang tertunda alih-alih menumpuk. Setel `apns-expiration` agar alert basi tidak tiba berjam-jam terlambat. Perlakukan `410` sebagai hapus, `400 BadDeviceToken` sebagai hapus, `429` sebagai backoff, dan `403` sebagai alarm konfigurasi — tidak pernah sebagai sesuatu yang layak di-retry membabi buta.

### 9. Anggarkan Volume Notifikasi dan Hormati Interruption Level

`interruption-level` menentukan seberapa agresif notifikasi mengganggu: `passive` (hanya Notification Center), `active` (default), `time-sensitive` (menembus Focus, membutuhkan entitlement Time Sensitive), dan `critical` (melewati tombol senyap, membutuhkan entitlement terpisah dari Apple yang kemungkinan besar tidak Anda miliki).

Sisakan `time-sensitive` untuk event yang benar-benar terikat waktu. Aplikasi yang menandai semuanya time-sensitive akan kehilangan entitlement tersebut saat review atau melatih pengguna untuk mematikan notifikasi sepenuhnya. Kelompokkan juga notifikasi terkait dengan `thread-id` agar fitur yang cerewet menyatu menjadi satu tumpukan, bukan sepuluh banner.

### 10. Instrumentasikan Pengiriman, Pembukaan, dan Jalur Kegagalan dari Ujung ke Ujung

APNs tidak memberi Anda tanda terima pengiriman per pesan untuk notifikasi alert. "Terkirim" dari worker Anda berarti "diterima Apple", tidak lebih. Satu-satunya sinyal yang bisa dipercaya ada di klien: notifikasi diterima (service extension atau delegate foreground), notifikasi dibuka (`UNNotificationDefaultActionIdentifier`), action diambil, dan token dihapus.

Kirim event tersebut bersama identifier notifikasi dan key event atau campaign, lalu pantau berdampingan dengan volume pengiriman. Penurunan mendadak pada rasio diterima-terhadap-terkirim adalah masalah certificate, entitlement, atau topic — bukan masalah konten — dan Anda hanya akan melihatnya jika metriknya ada.

## Langkah Implementasi

### Langkah 1: Aktifkan Capability dan Deklarasikan Background Mode

Tambahkan capability Push Notifications ke target (ini membuat entitlement `aps-environment`), dan tambahkan `remote-notification` ke `UIBackgroundModes` di `Info.plist` jika Anda memakai `content-available`. Tanpa background mode tersebut, silent push dibuang tanpa error di sisi perangkat.

```xml
<key>UIBackgroundModes</key>
<array>
    <string>remote-notification</string>
</array>
```

Jika Anda berencana memakai interruption `time-sensitive`, tambahkan juga capability Time Sensitive Notifications; bila tidak, interruption level akan diturunkan menjadi `active` saat pengiriman.

### Langkah 2: Modelkan Permukaan Notifikasi di Satu Tempat

Sebelum menulis kode delegate, definisikan identifier yang akan dirujuk payload. Menyimpannya dalam satu enum menghilangkan kelas bug ketika backend mengirim `ORDER_UPDATE` sementara aplikasi mendaftarkan `ORDER_UPDATES`.

```swift
enum NotificationCategoryID {
    static let message = "MESSAGE"
    static let orderUpdate = "ORDER_UPDATE"
}

enum NotificationActionID {
    static let reply = "REPLY"
    static let markRead = "MARK_READ"
    static let trackOrder = "TRACK_ORDER"
}

enum NotificationUserInfoKey {
    static let schemaVersion = "schema_version"
    static let deepLink = "deeplink"
    static let threadID = "thread_id"
    static let messageID = "message_id"
    static let imageURL = "image_url"
}
```

### Langkah 3: Registrasi Notifikasi Remote dan Tangani Siklus Hidup Token

Otorisasi dan registrasi remote adalah dua langkah berbeda: `requestAuthorization` mengatur apakah pengguna melihat notifikasi, `registerForRemoteNotifications()` meminta token ke APNs. Pengguna bisa memberi izin tetapi tetap gagal registrasi (tidak ada jaringan, simulator tanpa runtime ber-push), jadi tangani kedua hasilnya.

```swift
import UIKit
import UserNotifications

@MainActor
enum PushRegistrar {
    static func requestAuthorizationAndRegister() async -> Bool {
        let center = UNUserNotificationCenter.current()
        do {
            let granted = try await center.requestAuthorization(
                options: [.alert, .badge, .sound, .provisional]
            )
            guard granted else { return false }
            UIApplication.shared.registerForRemoteNotifications()
            return true
        } catch {
            return false
        }
    }

    static func currentAuthorizationStatus() async -> UNAuthorizationStatus {
        await UNUserNotificationCenter.current().notificationSettings().authorizationStatus
    }
}
```

Panggil `registerForRemoteNotifications()` lagi pada setiap cold launch. Panggilan ini idempoten dan murah, dan merupakan satu-satunya cara menyadari token yang berubah ketika aplikasi tidak berjalan.

### Langkah 4: Bangun Pipeline Sinkronisasi Token dengan Retry dan Versi

Konversi token ke hex sekali, lalu dorong melalui actor kecil yang melakukan deduplikasi, mengantre saat gagal, dan mencoba ulang pada launch berikutnya. Mengunggah pada setiap event foreground tidak berbahaya; mengunggah token basi setelah instalasi ulang berbahaya.

```swift
import Foundation

enum PushEnvironment: String, Codable {
    case sandbox
    case production
}

actor DeviceTokenSync {
    static let shared = DeviceTokenSync()

    private var pending: (token: String, environment: PushEnvironment)?
    private var lastUploadedToken: String?

    func enqueue(_ token: String, environment: PushEnvironment) async {
        pending = (token, environment)
        await flush()
    }

    func flush() async {
        guard let pending, pending.token != lastUploadedToken else { return }
        do {
            try await upload(token: pending.token, environment: pending.environment)
            lastUploadedToken = pending.token
            self.pending = nil
        } catch {
            // Biarkan token tetap di antrean; launch atau event foreground berikutnya mencoba lagi.
        }
    }

    private func upload(token: String, environment: PushEnvironment) async throws {
        var request = URLRequest(url: URL(string: "https://api.example.com/push/devices")!)
        request.httpMethod = "PUT"
        request.setValue("application/json", forHTTPHeaderField: "Content-Type")
        request.httpBody = try JSONEncoder().encode([
            "token": token,
            "environment": environment.rawValue,
            "topic": Bundle.main.bundleIdentifier ?? ""
        ])
        let (_, response) = try await URLSession.shared.data(for: request)
        guard let http = response as? HTTPURLResponse, (200..<300).contains(http.statusCode) else {
            throw URLError(.badServerResponse)
        }
    }
}
```

Delegate yang mengisinya berada di app delegate:

```swift
func application(
    _ application: UIApplication,
    didRegisterForRemoteNotificationsWithDeviceToken deviceToken: Data
) {
    let hex = deviceToken.map { String(format: "%02x", $0) }.joined()
    let environment: PushEnvironment = Bundle.main.appStoreReceiptURL?
        .lastPathComponent == "sandboxReceipt" ? .sandbox : .production
    Task { await DeviceTokenSync.shared.enqueue(hex, environment: environment) }
}

func application(
    _ application: UIApplication,
    didFailToRegisterForRemoteNotificationsWithError error: Error
) {
    // Normal terjadi pada simulator tanpa runtime ber-push; jangan tampilkan ke pengguna.
    print("Registrasi remote gagal: \(error.localizedDescription)")
}
```

### Langkah 5: Konfigurasi App Delegate dan Presentasi Foreground

Pengguna mengharapkan notifikasi untuk layar yang sedang mereka lihat entah tidak muncul atau muncul dengan tenang. Tentukan itu di `willPresent`, berdasarkan apakah thread dari payload sedang tampil.

```swift
final class AppDelegate: UIResponder, UIApplicationDelegate, UNUserNotificationCenterDelegate {
    func application(
        _ application: UIApplication,
        didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]? = nil
    ) -> Bool {
        let center = UNUserNotificationCenter.current()
        center.delegate = self
        NotificationCenterRegistry.registerCategories()
        Task { await DeviceTokenSync.shared.flush() }
        return true
    }

    func userNotificationCenter(
        _ center: UNUserNotificationCenter,
        willPresent notification: UNNotification
    ) async -> UNNotificationPresentationOptions {
        let userInfo = notification.request.content.userInfo
        let threadID = userInfo[NotificationUserInfoKey.threadID] as? String
        if let threadID, await ChatVisibilityTracker.shared.isVisible(threadID: threadID) {
            return []
        }
        return [.banner, .list, .sound]
    }
}
```

### Langkah 6: Sambungkan Notifikasi Actionable dan Deep Link

Daftarkan kategori sekali, lalu dekode setiap respons — ketukan default, action khusus, dismiss, dan input teks — melalui router yang sama. Notifikasi yang membuka aplikasi tetapi bukan layar yang tepat lebih buruk daripada tidak ada notifikasi, karena pengguna harus merekonstruksi konteks secara manual.

```swift
enum NotificationCenterRegistry {
    static func registerCategories() {
        let reply = UNTextInputNotificationAction(
            identifier: NotificationActionID.reply,
            title: "Balas",
            options: [],
            textInputButtonTitle: "Kirim",
            textInputPlaceholder: "Pesan"
        )
        let markRead = UNNotificationAction(
            identifier: NotificationActionID.markRead,
            title: "Tandai terbaca",
            options: []
        )
        let trackOrder = UNNotificationAction(
            identifier: NotificationActionID.trackOrder,
            title: "Lacak pesanan",
            options: [.foreground]
        )

        let message = UNNotificationCategory(
            identifier: NotificationCategoryID.message,
            actions: [reply, markRead],
            intentIdentifiers: [],
            options: [.customDismissAction]
        )
        let order = UNNotificationCategory(
            identifier: NotificationCategoryID.orderUpdate,
            actions: [trackOrder],
            intentIdentifiers: [],
            options: []
        )

        UNUserNotificationCenter.current().setNotificationCategories([message, order])
    }
}

extension AppDelegate {
    func userNotificationCenter(
        _ center: UNUserNotificationCenter,
        didReceive response: UNNotificationResponse
    ) async {
        let userInfo = response.notification.request.content.userInfo

        switch response.actionIdentifier {
        case NotificationActionID.markRead:
            if let messageID = userInfo[NotificationUserInfoKey.messageID] as? String {
                await InboxStore.shared.markRead(messageID: messageID)
            }
        case NotificationActionID.reply:
            if let text = response as? UNTextInputNotificationResponse {
                await MessageSender.shared.send(text.userText)
            }
        case UNNotificationDefaultActionIdentifier, NotificationActionID.trackOrder:
            if let link = userInfo[NotificationUserInfoKey.deepLink] as? String {
                await DeepLinkRouter.shared.open(link)
            }
        default:
            break
        }
    }
}
```

### Langkah 7: Tambahkan Notification Service Extension untuk Media Kaya

Buat target Notification Service Extension, lalu lampirkan gambar yang diunduh. Extension memiliki anggaran waktu yang ketat, sehingga harus selalu mengirimkan objek konten yang valid — teks asli jika unduhan gagal.

```swift
import UserNotifications

final class NotificationService: UNNotificationServiceExtension {
    private var contentHandler: ((UNNotificationContent) -> Void)?
    private var bestAttempt: UNMutableNotificationContent?

    override func didReceive(
        _ request: UNNotificationRequest,
        withContentHandler contentHandler: @escaping (UNNotificationContent) -> Void
    ) {
        self.contentHandler = contentHandler
        guard let mutable = request.content.mutableCopy() as? UNMutableNotificationContent else {
            contentHandler(request.content)
            return
        }
        bestAttempt = mutable

        guard let raw = mutable.userInfo[NotificationUserInfoKey.imageURL] as? String,
              let url = URL(string: raw) else {
            contentHandler(mutable)
            return
        }

        URLSession.shared.downloadTask(with: url) { [weak self] location, response, _ in
            guard let self else { return }
            defer { self.deliver() }
            guard let location,
                  (response as? HTTPURLResponse)?.statusCode == 200 else { return }

            let suffix = url.pathExtension.isEmpty ? "jpg" : url.pathExtension
            let destination = URL(fileURLWithPath: NSTemporaryDirectory())
                .appendingPathComponent(UUID().uuidString)
                .appendingPathExtension(suffix)

            do {
                try FileManager.default.moveItem(at: location, to: destination)
                let attachment = try UNNotificationAttachment(
                    identifier: "hero", url: destination, options: nil
                )
                mutable.attachments = [attachment]
            } catch {
                // Pertahankan payload teks saja daripada menggagalkan pengiriman.
            }
        }.resume()
    }

    override func serviceExtensionTimeWillExpire() {
        deliver()
    }

    private func deliver() {
        guard let contentHandler, let bestAttempt else { return }
        self.contentHandler = nil
        contentHandler(bestAttempt)
    }
}
```

Perhatikan `deliver()` yang mengosongkan `contentHandler`: memanggilnya dua kali menyebabkan crash, dan callback unduhan maupun expiry sama-sama bisa terpicu.

### Langkah 8: Perkuat Kontrak Payload dan Pengiriman Server

Payload alert produksi menjaga `aps` tetap minimal dan menaruh key Anda sendiri di objek bersaudara. Gunakan `mutable-content` hanya ketika extension benar-benar ada, dan `interruption-level` hanya saat niatnya membenarkan.

```json
{
  "schema_version": 2,
  "aps": {
    "alert": { "title": "Pesanan dikirim", "body": "Pesanan Anda sedang dalam perjalanan." },
    "category": "ORDER_UPDATE",
    "thread-id": "order-8472",
    "badge": 1,
    "sound": "default",
    "mutable-content": 1,
    "interruption-level": "active",
    "relevance-score": 0.8
  },
  "deeplink": "myapp://orders/8472",
  "order_id": "8472",
  "image_url": "https://cdn.example.com/orders/8472/hero.jpg"
}
```

Di server, tanda tangani JWT sekali lalu pakai ulang. APNs menolak token yang lebih tua dari satu jam, dan Apple meminta Anda tidak membuat token baru lebih sering dari setiap dua puluh menit — jadi cache-lah, jangan per request.

```python
import time

import jwt


def apns_token(team_id: str, key_id: str, private_key: str) -> str:
    issued_at = int(time.time())
    return jwt.encode(
        {"iss": team_id, "iat": issued_at},
        private_key,
        algorithm="ES256",
        headers={"kid": key_id},
    )
```

Lalu kirim melalui HTTP/2 dengan header yang membuat perilaku eksplisit:

```bash
curl --http2 \
  --header "authorization: bearer ${APNS_JWT}" \
  --header "apns-topic: com.example.app" \
  --header "apns-push-type: alert" \
  --header "apns-priority: 10" \
  --header "apns-expiration: $(( $(date +%s) + 3600 ))" \
  --header "apns-collapse-id: order-8472" \
  --data @payload.json \
  "https://api.push.apple.com/3/device/${DEVICE_TOKEN}"
```

Kode respons membawa seluruh diagnosis, jadi percabangkan secara eksplisit alih-alih hanya mencatat nomor status:

```text
200  Accepted                     → hitung sebagai terkirim saja
400  BadDeviceToken               → hapus token, alarm bila lajunya melonjak
400  DeviceTokenNotForTopic       → token dari bundle id / environment lain
403  InvalidProviderToken         → JWT kedaluwarsa, key id salah, atau team salah
404  BadPath                      → path device tidak valid
410  Unregistered                 → hapus token (instalasi ulang atau aplikasi dihapus)
413  PayloadTooLarge              → payload melebihi 4 KB, perbaiki kontrak
429  TooManyRequests              → backoff per token, jangan langsung retry
```

### Langkah 9: Uji Lokal dengan Payload Simulator dan Environment Staging

Anda tidak perlu perangkat untuk mengiterasi rendering dan routing. `simctl push` mengirim payload langsung ke simulator yang booting, yang menguji service extension, kategori, dan handler respons Anda.

```bash
xcrun simctl push booted com.example.app payload.apns
```

Ubah `payload.json` menjadi file `.apns` dengan menambahkan bundle target, atau pertahankan JSON-nya dan berikan bundle id sebagai argumen. Uji setidaknya empat jalur: alert biasa, alert dengan `mutable-content` dan URL gambar lambat (untuk memicu `serviceExtensionTimeWillExpire`), push background, dan ketukan action dari kondisi aplikasi dimatikan.

Untuk perubahan sisi server, siapkan key APNs staging dan kirim ke `api.sandbox.push.apple.com` dengan token sandbox. Token sandbox tidak bekerja terhadap produksi, dan error `DeviceTokenNotForTopic` adalah gejala umum pencampuran keduanya.

### Langkah 10: Luncurkan dengan Metrik, Pembersihan Token, dan Kill Switch

Sebelum mengaktifkan fitur untuk semua orang, siapkan bagian operasionalnya: feature flag per event, aliran event diterima/dibuka, dan loop pembersihan yang digerakkan respons APNs.

```swift
extension AppDelegate {
    func userNotificationCenter(
        _ center: UNUserNotificationCenter,
        didReceive response: UNNotificationResponse
    ) async {
        let identifier = response.notification.request.identifier
        let eventKey = response.notification.request.content.userInfo["event_key"] as? String

        Analytics.shared.track("push_opened", properties: [
            "notification_id": identifier,
            "event_key": eventKey ?? "unknown",
            "action": response.actionIdentifier
        ])
    }
}
```

Pantau tiga rasio setelah peluncuran: diterima-terhadap-diterima-APNs, diterima-terhadap-dibuka, dan porsi pengiriman yang dibuang sebagai `410`/`BadDeviceToken`. Pipeline yang sehat menjaga porsi pembuangan tetap rendah dan stabil; porsi yang menanjak berarti sinkronisasi token Anda gagal di suatu titik. Tambahkan sakelar sisi server per kategori notifikasi agar fitur yang bising bisa dibungkam dalam hitungan menit tanpa review App Store.

## Kesimpulan

Push notification gagal secara senyap. Izin diberikan, request diterima APNs, dan tidak ada yang muncul — karena token sudah basi, kategori tidak pernah didaftarkan, payload melebihi 4 KB, atau extension tidak pernah memanggil content handler-nya.

Memperlakukan setiap hal tersebut sebagai kontrak eksplisit menghilangkan sebagian besar kelas masalahnya: token adalah kredensial berotasi dengan jalur pembersihan, kategori didaftarkan saat launch, payload kecil dan berversi, silent push adalah petunjuk alih-alih transport, dan setiap hasil pengiriman dipercabangkan alih-alih sekadar dicatat. Ketidakpastian yang tersisa adalah penjadwalan dari Apple, yang tidak bisa Anda kendalikan dan tidak boleh Anda andalkan — aplikasi harus tetap benar ketika tidak ada notifikasi yang pernah tiba.
