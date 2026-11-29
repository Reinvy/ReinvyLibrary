---
title: "Pembelian Dalam Aplikasi dan Langganan dengan StoreKit 2"
description: "Tutorial lanjutan membangun lapisan pembelian produksi dengan StoreKit 2 — memuat produk, menangani hasil pembelian, verifikasi transaksi, penurunan hak akses, status perpanjangan langganan, refund, dan notifikasi sisi server."
category: "mobile"
technology: "swift"
difficulty: "advanced"
type: "tutorial"
locale: "id"
---

# Pembelian Dalam Aplikasi dan Langganan dengan StoreKit 2

## Ringkasan

Tutorial ini membangun lapisan pembelian yang lengkap dan siap produksi untuk aplikasi iOS menggunakan StoreKit 2. Anda akan memodelkan produk di App Store Connect, memuatnya lewat `Product.products(for:)`, menjalankan pembelian yang menangani keempat kemungkinan hasil (sukses, tertunda, dibatalkan, gagal), menurunkan hak akses secara eksklusif dari transaksi terverifikasi, menjaga listener transaksi tetap hidup sepanjang umur aplikasi, melaporkan status langganan otomatis termasuk masa tenggang dan percobaan penagihan ulang, serta meneruskan transaksi bertanda tangan ke backend yang mengonsumsi App Store Server Notifications V2.

Hasil akhirnya adalah `StoreManager` yang bisa langsung dipakai di aplikasi nyata: ia mengetahui apa yang sudah dibayar pengguna, bertahan melewati peluncuran ulang, menolak payload yang tidak terverifikasi, mengirim produk konsumabel tepat satu kali, dan tetap berperilaku wajar ketika jaringan tidak tersedia. Kode menargetkan iOS 17 untuk model observasinya, tetapi API StoreKit 2 sendiri sudah tersedia sejak iOS 15.

## Target Audiens

- Pengembang iOS yang sudah merilis aplikasi dan sekarang perlu memonetisasinya, baik dengan sekali beli, langganan, maupun kredit konsumabel.
- Tingkat kemampuan yang diharapkan: Mahir — Anda seharusnya nyaman dengan Swift concurrency, state `@Observable`, dan membaca dokumentasi framework Apple tanpa pembungkus yang menyederhanakan segalanya.

## Prasyarat

- Xcode 15 atau lebih baru, dengan simulator iOS 17 dan perangkat fisik untuk pengujian sandbox.
- Keanggotaan Apple Developer Program berbayar, karena produk pembelian dalam aplikasi, sandbox tester, dan notifikasi server semuanya membutuhkan tim App Store Connect yang nyata.
- Minimal satu produk yang sudah dikonfigurasi di App Store Connect, atau file konfigurasi StoreKit lokal untuk pengembangan offline.
- Pemahaman yang baik tentang `async/await`, `Task`, dan pembatalan structured concurrency.
- Familiaritas dasar dengan `@Observable` (atau `ObservableObject` bila Anda mendukung versi iOS lebih lama) dan komposisi view SwiftUI.
- Backend HTTPS yang Anda kendalikan, untuk bagian verifikasi sisi server. Server lokal yang diekspos lewat proxy dapat dipakai saat pengembangan.

## Tujuan Pembelajaran

Setelah menyelesaikan tutorial ini, Anda akan dapat:

- Menjelaskan mengapa StoreKit 2 ada, apa yang berubah dari alur berbasis receipt, dan apa yang tetap tidak diselesaikannya.
- Mendefinisikan produk konsumabel, non-konsumabel, dan langganan otomatis serta memuatnya dengan aman saat runtime.
- Menangani keempat hasil pembelian, termasuk transaksi tertunda akibat Ask to Buy, tanpa memberikan akses lebih awal.
- Menurunkan hak akses dari `Transaction.currentEntitlements`, bukan dari nilai kembalian pemanggilan pembelian.
- Menjaga `Transaction.updates` tetap berjalan sepanjang umur aplikasi dan menjelaskan apa yang rusak bila tidak.
- Menafsirkan status perpanjangan langganan, masa tenggang, dan percobaan penagihan ulang, lalu menampilkannya secara akurat di UI.
- Memverifikasi transaksi bertanda tangan di server dan bereaksi terhadap App Store Server Notifications V2 tanpa memberikan hak akses ganda.
- Menguji seluruh alur dengan file konfigurasi StoreKit dan `SKTestSession` sebelum menyentuh sandbox.

## Konteks dan Motivasi

Monetisasi adalah bagian aplikasi iOS di mana satu bug kecil merugikan uang nyata di dua arah. Berikan akses kepada orang yang tidak membayar dan Anda membagikan produk secara gratis; tolak akses orang yang sudah membayar dan Anda menghasilkan tiket dukungan, ulasan bintang satu, serta kemungkinan permintaan refund.

Generasi pertama kode pembelian dalam aplikasi membuat ini sulit. Anda menerima blob receipt base64 yang tidak transparan, mengirimnya ke server, dan memanggil endpoint verifikasi yang kini sudah deprecated oleh Apple. Setiap peluncuran aplikasi membutuhkan perjalanan jaringan sebelum Anda bisa memutuskan apakah pengguna adalah pelanggan, dan peluncuran offline selalu berakhir salah: menolak pengguna yang membayar atau memberi akses gratis. Produk konsumabel bahkan lebih buruk, karena satu-satunya catatan pembelian yang tahan lama adalah receipt yang harus Anda parsing sendiri.

StoreKit 2 mengubah bentuk masalahnya. Transaksi adalah objek diskret yang ditandatangani Apple, dapat diverifikasi di perangkat dengan kunci publik Apple, dan tersedia sebagai aliran asinkron yang melanjutkan dari titik terakhir pengguna. Pemeriksaan hak akses menjadi lokal dan instan, sementara server menyimpan salinan bertanda tangan yang paralel untuk otoritas dan rekonsiliasi.

Yang tidak diubah StoreKit 2 adalah batas kepercayaan. Perangkat memberi tahu Anda apa yang diyakini App Store; perangkat tidak memberi tahu Anda apa yang diizinkan oleh aturan bisnis Anda. Barang digital bernilai tinggi, hak akses lintas perangkat, tinjauan fraud, dan pemblokiran tingkat akun tetap harus berada di server. Tutorial ini mengajarkan kedua sisi dan, yang paling penting, di mana garis pemisahnya.

## Konten Inti

### Model Mental StoreKit 2

StoreKit 2 dibangun di atas empat primitif, dan hampir semua bug pada lapisan pembelian muncul dari mencampuradukkannya:

| Primitif | Apa yang diwakilinya | Cara memperolehnya |
|----------|----------------------|--------------------|
| `Product` | Entri katalog yang dikonfigurasi di App Store Connect | `Product.products(for:)` |
| `Transaction` | Satu catatan bertanda tangan atas pembelian, perpanjangan, atau refund | Hasil pembelian, `Transaction.updates`, atau `Transaction.currentEntitlements` |
| `VerificationResult` | Pembungkus yang menyatakan apakah tanda tangan Apple valid | Setiap API yang mengembalikan transaksi atau produk |
| `Product.SubscriptionInfo` | Kontrak perpanjangan yang melekat pada produk langganan | `product.subscription` |

`Product` bukan pembelian. Pemanggilan pembelian bukan hak akses. Transaksi adalah satu-satunya fakta yang tahan lama, dan transaksi yang *terverifikasi* adalah satu-satunya fakta yang boleh Anda tindak lanjuti. Ingat empat kalimat itu dan sisa API menjadi mudah diprediksi.

Pergeseran mental kedua adalah bahwa StoreKit adalah sumber peristiwa, bukan klien request-response. Pembelian dapat selesai saat aplikasi di latar belakang, langganan diperpanjang pukul tiga pagi, refund masuk berminggu-minggu kemudian, dan persetujuan Ask to Buy dari seorang anak dapat tiba berjam-jam setelah permintaan. Semua peristiwa itu datang lewat `Transaction.updates`, itulah sebabnya listener dalam tutorial ini dijalankan saat aplikasi diluncurkan, bukan saat paywall dibuka.

### App Store Connect sebagai Sumber Kebenaran Produk

Identifier produk hidup di App Store Connect, bukan di binary Anda. Kode Anda hanya merujuk string; store mengubahnya menjadi objek `Product` yang berisi harga terlokalisasi, nama tampilan, dan metadata langganan. Indireksi itu berguna (Anda bisa mengubah harga tanpa pembaruan aplikasi) dan berbahaya (identifier yang salah ketik tidak mengembalikan apa pun saat runtime, pada layar tempat pengguna mengharapkan tombol beli).

Tiga aturan membuat ini terkelola:

- Simpan identifier di satu tempat, diturunkan dari enum, bukan sebagai literal string yang tersebar.
- Perlakukan daftar produk kosong sebagai state UI kelas satu, bukan error yang dicatat lalu dilupakan. Produk gagal dimuat karena alasan di luar kendali kode Anda: produk tidak ada, belum disetujui, atau perangkat sedang offline.
- Jangan pernah menuliskan string harga secara hardcoded. `product.displayPrice` sudah diformat untuk storefront pengguna; harga "$4.99" yang ditulis manual salah di sebagian besar dunia.

Langganan otomatis menambahkan subscription group. Produk dalam grup yang sama saling eksklusif, dan itulah cara App Store menangani upgrade serta downgrade: membeli tier lebih tinggi mengakhiri tier bawah pada waktu yang tepat, dan StoreKit melaporkan transisi itu melalui `Transaction.isUpgraded` serta renewal info, bukan sebagai dua hak akses independen.

### Memuat Produk dan Kontrak VerificationResult

`Product.products(for:)` hanya mengembalikan identifier yang berhasil diresolusi oleh store. Ia tidak melempar error untuk identifier yang tidak dikenal; produk yang hilang sekadar tidak muncul di array. Perilaku itu disengaja, yang berarti Anda harus merekonsiliasi hasilnya dengan daftar yang Anda minta.

Produk datang sebagai `VerificationResult<Product>`. Pembungkus itu ada karena StoreKit tidak memercayai apa pun yang tidak ia tandatangani, termasuk metadata katalog. Produk yang tidak terverifikasi tetap membawa data, tetapi dalam model ancaman yang dirancang API ini, data tersebut dikendalikan penyerang, dan memakainya untuk menampilkan harga adalah cara perangkat yang di-jailbreak menampilkan langganan seharga satu sen.

Dalam praktiknya Anda memverifikasi produk persis seperti transaksi: buka pembungkusnya, dan bila gagal, buang produk tersebut sambil mencatat diagnostik. Produk yang dibuang menghasilkan paywall yang terlihat tidak lengkap, dan itu jauh lebih baik daripada paywall yang menyesatkan.

### Alur Pembelian dan Keempat Hasilnya

`product.purchase(options:)` mengembalikan `Product.PurchaseResult` dengan tiga kasus plus default untuk kompatibilitas masa depan:

- `.success(VerificationResult<Transaction>)` — pembelian berhasil. Verifikasi transaksi, terapkan hak akses, lalu panggil `finish()`.
- `.pending` — pembelian ditunda, biasanya karena Ask to Buy. Jangan berikan apa pun. Transaksi sebenarnya akan datang lewat `Transaction.updates` nanti, mungkin pada peluncuran berbeda. Tampilkan pesan yang menjelaskan bahwa persetujuan masih tertunda.
- `.userCancelled` — pengguna membatalkan. Tidak ada yang diberikan dan tidak perlu menampilkan peringatan.
- Kasus `@unknown default` — versi StoreKit di masa depan menambahkan hasil baru. Perlakukan sebagai "tanpa hak akses" dan catat log, sehingga OS mendatang tidak membuat aplikasi Anda crash.

Urutan di dalam cabang sukses sangat penting dan mudah dibalik. Anda memverifikasi, memberikan hak akses, lalu *baru* memanggil `finish()`. Memanggil `finish()` sebelum hak akses tersimpan permanen berarti crash di antaranya meninggalkan transaksi yang sudah dianggap selesai tanpa apa pun terkirim, dan satu-satunya jalan pemulihan adalah meminta pengguna melakukan restore — yang tidak akan membantu, karena StoreKit menganggapnya beres. Menempatkan `finish()` di akhir membuat operasi bersifat at-least-once, dan pengiriman idempoten di sisi Anda membuatnya aman.

`finish()` ada karena StoreKit menyimpan transaksi yang belum diselesaikan dalam antrean dan memutarnya kembali lewat `Transaction.updates` sampai Anda mengakuinya. Antrean itu adalah mekanisme pemulihan crash Anda, dan mengabaikannya berubah menjadi lingkaran paywall di mana pengguna ditagih tetapi tidak pernah terbuka aksesnya.

### Hak Akses Berasal dari Transaksi, Bukan dari Pemanggilan Pembelian

Kesalahan arsitektur yang paling umum adalah memperlakukan hasil pembelian sebagai hak akses. Itu berhasil pada jalur bahagia dan gagal di semua tempat lain: instalasi ulang, ganti perangkat, perpanjangan, refund, atau dua peluncuran di sekitar reset sandbox.

Sumber yang benar adalah `Transaction.currentEntitlements`, sebuah async sequence yang menghasilkan satu transaksi terverifikasi untuk setiap hak akses aktif — non-konsumabel yang dimiliki, serta langganan yang sedang dalam masa berbayar atau masa tenggang. Mengiterasinya saat peluncuran dan setelah setiap pembelian memberi Anda himpunan yang benar terlepas dari bagaimana pengguna sampai ke sana.

Dua filter mudah terlupa. Sebuah transaksi bisa tetap muncul di `currentEntitlements` namun tidak boleh memberikan akses bila telah direfund (`revocationDate != nil`) atau bila `expirationDate` sudah lewat. Selain itu, langganan yang di-upgrade meninggalkan transaksi lama di aliran dengan `isUpgraded == true`; melewati upgrade mencegah pemberian dua tier sekaligus selama jendela prorasi.

Karena `currentEntitlements` adalah aliran, bukan snapshot, Anda harus menentukan apakah cukup satu lintasan atau perlu mendengarkan terus-menerus. Satu lintasan saat peluncuran ditambah pembacaan ulang setelah setiap pembaruan transaksi cukup untuk sebagian besar aplikasi dan menjaga transisi state mudah dipahami; listener jangka panjang juga sah, tetapi harus ditangani dengan kehati-hatian yang sama seperti listener transaksi.

`Transaction.all` adalah API pelengkap: riwayat pembelian penuh, termasuk produk konsumabel. Gunakan untuk rekonsiliasi dan pemulihan akun, bukan untuk pemeriksaan hak akses — ukurannya tumbuh tanpa batas dan berisi item yang sudah lama kedaluwarsa.

### Mendengarkan Transaction.updates Sepanjang Umur Aplikasi

`Transaction.updates` mengirimkan semua yang App Store lakukan terhadap Apple ID ini yang belum diakui aplikasi Anda: pembelian yang selesai di luar proses aplikasi, perpanjangan, refund, pencabutan, dan pembelian tertunda yang akhirnya disetujui. Bila listener ini tidak berjalan, peristiwa tersebut menunggu di antrean sampai ada peluncuran yang menjalankannya. Bila listener berjalan tetapi cakupannya sebuah view, peristiwa hanya tiba selama view itu ada — dan begitulah pengguna "kehilangan" perpanjangan yang sebenarnya sudah terjadi dengan benar.

Jalankan listener di akar aplikasi, sebelum layar pertama dirender, dan pertahankan task-nya hidup selama proses berlangsung. Di SwiftUI cara bersihnya adalah task yang dilekatkan pada app atau root scene, dengan handle `Task` disimpan agar bisa dibatalkan secara sengaja di pengujian dan preview.

Setiap peristiwa harus diverifikasi, diterapkan, lalu diselesaikan. Satu pengecualian adalah transaksi yang sama sekali tidak bisa Anda tangani, misalnya identifier produk dari SKU yang sudah dihapus: catat log, jangan panggil `finish()`, dan biarkan peristiwa itu muncul kembali pada versi aplikasi berikutnya yang mampu memprosesnya. Menyelesaikan sesuatu yang tidak Anda pahami adalah cara hak akses menghilang secara diam-diam.

Ada persyaratan urutan yang halus: bila aliran peristiwa dimulai *setelah* pembacaan hak akses pertama, sebuah peristiwa dapat mendarat di antara keduanya dan diterapkan dua kali. Penerapan bersifat idempoten dalam desain di bawah, sehingga konsekuensinya hanya baris log ganda dan bukan tagihan ganda, tetapi ada baiknya mengetahui mengapa pola ini menoleransi tumpang tindih tersebut alih-alih berpura-pura tidak ada.

### Langganan Otomatis: Status, Masa Tenggang, Penagihan Ulang

Langganan memiliki siklus hidup yang tidak bisa diwakili boolean. `product.subscription?.status` mengembalikan array status untuk subscription group, dan `state`-nya adalah nilai yang seharusnya menggerakkan UI Anda:

- `.subscribed` — berbayar dan aktif. Berikan akses.
- `.inGracePeriod` — tagihan perpanjangan gagal tetapi Apple memberi jendela singkat bagi pengguna untuk memperbaiki pembayaran. Berikan akses disertai banner peringatan lembut.
- `.inBillingRetryPeriod` — Apple mencoba menagih ulang. Berikan atau batasi akses sesuai kebijakan Anda, tetapi beri tahu pengguna; memutus akses diam-diam di tengah siklus terasa seperti bug.
- `.expired` — tidak lagi berbayar. Cabut akses.
- `.revoked` — direfund, atau dicabut melalui kontrol Family Sharing. Cabut akses.

Renewal info yang melekat pada setiap status membawa `willAutoRenew`, yaitu flag di balik pesan "langganan Anda akan berakhir". Pengguna yang mematikan perpanjangan otomatis tetap pelanggan; ia hanya tidak akan memperpanjang, dan memperlakukannya sebagai churn lebih awal akan membingungkan penagihan.

Status adalah properti asinkron, sehingga bisa melempar error. Simpan nilai terakhir yang valid dan terus sajikan nilai itu, alih-alih meruntuhkannya menjadi "tidak berlangganan" saat jaringan putus — kegagalan sesaat yang mencabut akses pengguna berbayar adalah tiket dukungan yang tidak bisa Anda tanggung.

### Konsumabel, Refund, Pencabutan, dan Upgrade

Produk konsumabel perlu paragraf sendiri karena mereka merusak model hak akses. Transaksi konsumabel diselesaikan tepat saat dikirim, sehingga `currentEntitlements` tidak akan pernah memuatnya. Anda bertanggung jawab atas ledger: simpan identifier transaksi, bandingkan dengan himpunan identifier yang sudah diterapkan, dan baru setelah itu berikan kredit ke pengguna.

`Transaction.updates` juga memuat notifikasi refund untuk konsumabel, dalam bentuk transaksi dengan `revocationDate`. Anda tidak dapat menarik kembali 100 kredit secara andal, tetapi Anda dapat menandai akun, dan itulah yang sebenarnya dilakukan kebijakan fraud.

Untuk non-konsumabel dan langganan, pencabutan bersifat langsung: hitung ulang hak akses dari `currentEntitlements` dan item yang dicabut akan hilang dengan sendirinya. Untuk upgrade, periksa `isUpgraded` dan `ownershipType` — hak akses anggota Family Sharing memang nyata, tetapi bukan pembelian oleh pengguna tersebut, dan server yang mencatatnya sebagai penjualan akan menghitung pendapatan terlalu tinggi serta salah menangani refund.

### Kebenaran Sisi Server: Transaksi Bertanda Tangan dan Notifikasi V2

Verifikasi di perangkat membuktikan Apple menandatangani payload. Itu tidak membuktikan payload yang Anda lihat adalah keseluruhan cerita, dan tidak dapat melindungi backend Anda dari klien yang dimodifikasi. Server membutuhkan salinannya sendiri dari dua sumber:

- Klien meneruskan `verification.jwsRepresentation` setelah pembelian, dan server Anda memverifikasi ulang rantai tanda tangan dengan root certificate Apple sebelum mencatat apa pun.
- Apple mengirim App Store Server Notifications V2 ke endpoint HTTPS yang Anda daftarkan, mencakup perpanjangan, kedaluwarsa, refund, dan kegagalan penagihan yang terjadi saat aplikasi Anda tidak berjalan.

Kedua payload adalah JWS, keduanya diverifikasi terhadap rantai sertifikat yang berakar pada Apple, dan keduanya harus diperlakukan sebagai input tak terautentikasi sampai rantai itu lolos pemeriksaan. Jangan pernah memercayai `transactionId` dari body request: verifikasi dulu, baru baca.

Notifikasi yang tidak boleh Anda abaikan adalah `SUBSCRIBED`, `DID_RENEW`, `EXPIRED`, `DID_FAIL_TO_RENEW`, `GRACE_PERIOD_EXPIRED`, `REFUND`, `REVOKE`, dan `PRICE_INCREASE`. Petakan masing-masing ke state machine atas catatan langganan Anda sendiri yang dikunci oleh `originalTransactionId` — bukan `transactionId`, yang berubah pada setiap perpanjangan dan akan membuat baris langganan baru setiap bulan bila Anda salah di sini.

`appAccountToken` adalah jembatan antara transaksi App Store dan akun pengguna Anda. Setel saat pembelian ke UUID yang sudah mengidentifikasi pengguna di sistem Anda, dan nilai itu akan muncul di setiap transaksi serta notifikasi berikutnya. Tanpa itu Anda hanya mencocokkan berdasarkan waktu dan produk, dan begitulah dua akun berbagi satu langganan.

Terakhir, tangani percobaan ulang dan pengiriman yang tidak berurutan. Apple mengulang pengiriman notifikasi yang gagal selama berhari-hari, jadi handler Anda harus idempoten terhadap `notificationUUID`, dan harus tahan menerima `EXPIRED` sebelum `DID_RENEW` yang mendahuluinya. Simpan peristiwa, bandingkan timestamp dari payload bertanda tangan, dan hanya majukan state.

### Matriks Pengujian: File Konfigurasi, Sandbox, TestFlight, Produksi

Empat lingkungan berperilaku berbeda, dan perbedaannya menyebabkan sebagian besar bug pembelian "berhasil di mesin saya":

- File konfigurasi `.storekit` menyediakan produk instan, offline, dan deterministik tanpa perjalanan ke App Store Connect. Perpanjangan dapat dipercepat menjadi hitungan detik. Gunakan untuk pekerjaan UI dan pengujian unit.
- `SKTestSession` (framework `StoreKitTest`) menggerakkan konfigurasi itu secara programatik dalam pengujian: hapus transaksi, paksa pembelian gagal, simulasikan perpanjangan, atau kedaluwarsakan langganan sesuai permintaan.
- Sandbox memakai infrastruktur App Store nyata dengan sandbox tester, latensi nyata, dan kasus tepi nyata — Ask to Buy, pembelian terputus, dan pergantian akun. Perpanjangan sandbox berjalan pada jadwal yang dipadatkan (lima menit untuk langganan satu bulan adalah kejutan klasik).
- TestFlight dan produksi berbagi perilaku tetapi berbeda pada field `environment` di dalam payload bertanda tangan, yang harus dibaca server Anda, bukan diasumsikan.

Rencana uji yang hanya mencakup file konfigurasi akan melewatkan setiap bug timing; rencana uji yang hanya mencakup sandbox tidak dapat diulang. Gunakan file untuk logika dan sandbox untuk kenyataan.

## Contoh Kode

### Katalog Produk dan Identifier Bersama

Satu enum memiliki semua identifier, sehingga salah ketik menjadi kegagalan saat kompilasi alih-alih baris paywall yang hilang.

```swift
import StoreKit

enum StoreProduct: String, CaseIterable, Identifiable {
    case proMonthly = "com.example.app.pro.monthly"
    case proYearly = "com.example.app.pro.yearly"
    case credits10 = "com.example.app.credits.10"

    var id: String { rawValue }

    var grantsPro: Bool {
        switch self {
        case .proMonthly, .proYearly: return true
        case .credits10: return false
        }
    }

    var isConsumable: Bool { self == .credits10 }
}
```

### StoreManager: Satu Sumber State Pembelian

Manager ini memiliki produk, hak akses, dan status langganan. Ia `@MainActor` karena setiap pembacaan UI harus konsisten, dan `@Observable` agar SwiftUI merender ulang tanpa perpipaan objek manual.

```swift
import StoreKit
import Observation

@Observable
@MainActor
final class StoreManager {
    private(set) var products: [StoreProduct: Product] = [:]
    private(set) var proUnlocked = false
    private(set) var subscriptionState: Product.SubscriptionInfo.RenewalState?
    private(set) var willAutoRenew = true
    private(set) var isLoadingProducts = false
    private(set) var lastErrorMessage: String?

    private let accountToken: UUID
    private var updatesTask: Task<Void, Never>?

    init(accountToken: UUID) {
        self.accountToken = accountToken
    }

    func start() async {
        beginObservingTransactions()
        await loadProducts()
        await refreshEntitlements()
    }

    func loadProducts() async {
        isLoadingProducts = true
        defer { isLoadingProducts = false }

        do {
            let requested = Set(StoreProduct.allCases.map(\.rawValue))
            let loaded = try await Product.products(for: requested)

            var resolved: [StoreProduct: Product] = [:]
            for result in loaded {
                guard case .verified(let product) = result,
                      let known = StoreProduct(rawValue: product.id) else { continue }
                resolved[known] = product
            }
            products = resolved

            let missing = requested.subtracting(resolved.keys.map(\.rawValue))
            if !missing.isEmpty {
                lastErrorMessage = "Produk tidak tersedia: \(missing.sorted().joined(separator: ", "))"
            }
        } catch {
            lastErrorMessage = "Gagal memuat store: \(error.localizedDescription)"
        }
    }

    private func beginObservingTransactions() {
        updatesTask?.cancel()
        updatesTask = Task { [weak self] in
            for await update in Transaction.updates {
                guard let self else { return }
                guard let transaction = await self.verified(update) else { continue }
                if await self.claim(transaction) {
                    await transaction.finish()
                }
            }
        }
    }

    private func verified<T>(_ result: VerificationResult<T>) async -> T? {
        switch result {
        case .verified(let value):
            return value
        case .unverified(_, let error):
            lastErrorMessage = "Verifikasi tanda tangan gagal: \(error.localizedDescription)"
            return nil
        }
    }
}
```

Perhatikan bentuk listener-nya: ia tidak pernah melempar error, ia memeriksa ulang verifikasi untuk setiap peristiwa, dan ia hanya menyelesaikan transaksi yang benar-benar sudah diterapkannya. Kegagalan menerapkan karena itu membiarkan transaksi tetap dalam antrean untuk peluncuran berikutnya, bukan menghilangkannya.

### Menurunkan Hak Akses dari currentEntitlements

Fungsi inilah yang memutuskan apakah pengguna adalah pelanggan berbayar. Sisanya hanyalah pembukuan di sekitarnya.

```swift
extension StoreManager {
    func refreshEntitlements() async {
        var unlocked = false

        for await result in Transaction.currentEntitlements {
            guard let transaction = await verified(result),
                  transaction.revocationDate == nil,
                  transaction.isUpgraded == false,
                  let product = StoreProduct(rawValue: transaction.productID),
                  product.grantsPro else { continue }

            if let expiration = transaction.expirationDate, expiration <= .now {
                continue
            }
            unlocked = true
        }

        proUnlocked = unlocked
    }

    func apply(_ transaction: Transaction) async {
        await refreshEntitlements()
        await refreshSubscriptionState()
    }

    func claim(_ transaction: Transaction) async -> Bool {
        guard let product = StoreProduct(rawValue: transaction.productID) else {
            return false
        }

        if product.isConsumable {
            _ = await deliverCreditsIfNeeded(transaction)
            return true
        }

        await apply(transaction)
        return true
    }
}
```

Helper `claim` di atas mengarahkan produk konsumabel ke ledger kredit dan produk lainnya ke pembaruan hak akses; ia mengembalikan `false` hanya untuk identifier produk yang tidak dikenal build saat ini, sehingga transaksi tersebut tetap di antrean alih-alih dibuang.

### Membeli dengan Keempat Hasil

```swift
extension StoreManager {
    @discardableResult
    func purchase(_ product: Product) async -> PurchaseOutcome {
        do {
            let result = try await product.purchase(options: [
                .appAccountToken(accountToken)
            ])

            switch result {
            case .success(let verification):
                guard let transaction = await verified(verification) else {
                    return .failed("Pembelian tidak dapat diverifikasi.")
                }
                await apply(transaction)
                await transaction.finish()
                return .purchased

            case .pending:
                return .pendingApproval

            case .userCancelled:
                return .cancelled

            @unknown default:
                return .failed("Hasil pembelian tidak dikenali.")
            }
        } catch {
            return .failed(error.localizedDescription)
        }
    }
}

enum PurchaseOutcome: Equatable {
    case purchased
    case pendingApproval
    case cancelled
    case failed(String)
}
```

Mengembalikan enum alih-alih `Bool` memaksa UI mengatakan sesuatu yang berguna untuk `.pendingApproval`, yaitu state yang paling sering disalahartikan pengguna sebagai kegagalan.

### Status Langganan, Masa Tenggang, dan Niat Perpanjangan

```swift
extension StoreManager {
    func refreshSubscriptionState() async {
        let subscription = products.values.compactMap(\.subscription).first
        guard let subscription,
              let statuses = try? await subscription.status,
              let current = statuses.first else { return }

        subscriptionState = current.state
        willAutoRenew = current.state == .subscribed
    }

    var accessLevel: AccessLevel {
        switch subscriptionState {
        case .subscribed:
            return proUnlocked ? .full : .none
        case .inGracePeriod:
            return proUnlocked ? .fullWithWarning("Perbarui metode pembayaran agar akses tetap aktif.") : .none
        case .inBillingRetryPeriod:
            return proUnlocked ? .fullWithWarning("Pembayaran gagal. Kami mencoba lagi.") : .none
        case .expired, .revoked:
            return .none
        default:
            return proUnlocked ? .full : .none
        }
    }
}

enum AccessLevel: Equatable {
    case full
    case fullWithWarning(String)
    case none
}
```

Karena pemanggilan status dapat melempar error, kode keluar lebih awal dan mempertahankan nilai sebelumnya. Mempertahankan state terakhir yang diketahui adalah perbedaan antara jaringan yang tidak stabil dan langganan yang dicabut.

### View Paywall dan Restore

```swift
import SwiftUI

struct PaywallView: View {
    @Environment(StoreManager.self) private var store
    @State private var message: String?
    @State private var isPurchasing = false

    var body: some View {
        VStack(spacing: 20) {
            Text("Buka Pro")
                .font(.largeTitle.bold())

            if store.isLoadingProducts {
                ProgressView("Memuat paket...")
            } else {
                ForEach(StoreProduct.allCases) { item in
                    if let product = store.products[item] {
                        Button {
                            Task { await buy(product) }
                        } label: {
                            HStack {
                                Text(product.displayName)
                                Spacer()
                                Text(product.displayPrice)
                            }
                        }
                        .buttonStyle(.borderedProminent)
                        .disabled(isPurchasing)
                    }
                }
            }

            Button("Pulihkan Pembelian") {
                Task {
                    try? await AppStore.sync()
                    await store.refreshEntitlements()
                }
            }

            if let message {
                Text(message)
                    .font(.footnote)
                    .foregroundStyle(.secondary)
            }
        }
        .padding()
    }

    private func buy(_ product: Product) async {
        isPurchasing = true
        defer { isPurchasing = false }

        switch await store.purchase(product) {
        case .purchased:
            message = nil
        case .pendingApproval:
            message = "Menunggu persetujuan. Akses terbuka otomatis setelah disetujui."
        case .cancelled:
            message = nil
        case .failed(let reason):
            message = "Pembelian gagal: \(reason)"
        }
    }
}
```

`AppStore.sync()` adalah jalur restore. Ia bukan pembelian dan dapat meminta kredensial App Store, jadi tempatnya di balik aksi pengguna yang eksplisit, bukan dijalankan otomatis saat peluncuran.

### Kredit Konsumabel dengan Pengiriman Idempoten

```swift
extension StoreManager {
    private var deliveredKey: String { "deliveredTransactionIDs" }

    private var deliveredIDs: Set<UInt64> {
        get {
            let stored = UserDefaults.standard.array(forKey: deliveredKey) as? [NSNumber] ?? []
            return Set(stored.map(\.uint64Value))
        }
        set {
            UserDefaults.standard.set(newValue.map { NSNumber(value: $0) }, forKey: deliveredKey)
        }
    }

    func deliverCreditsIfNeeded(_ transaction: Transaction) async -> Bool {
        guard transaction.revocationDate == nil else { return false }

        var delivered = deliveredIDs
        guard !delivered.contains(transaction.id) else { return false }

        CreditLedger.shared.credit(transaction.quantity * 10, reason: "purchase")
        delivered.insert(transaction.id)
        deliveredIDs = delivered
        return true
    }

    func reconcileConsumables() async {
        for await result in Transaction.all {
            guard let transaction = await verified(result),
                  let product = StoreProduct(rawValue: transaction.productID),
                  product.isConsumable else { continue }
            _ = await deliverCreditsIfNeeded(transaction)
            await transaction.finish()
        }
    }
}
```

Di aplikasi nyata, ledger adalah basis data atau pemanggilan server, bukan `UserDefaults`, dan pemeriksaan identifier harus berada dalam transaksi yang sama dengan pemberian kredit. Yang penting adalah polanya: simpan identifier dan efeknya bersamaan, sehingga percobaan ulang tidak mungkin memberi kredit dua kali.

### Handler Server untuk App Store Server Notifications V2

Server memverifikasi ulang rantai tanda tangan lalu memajukan state machine yang dikunci oleh `originalTransactionId`. Sketsa ini memakai library server Apple dan sengaja dibuat tipis pada detail penyimpanan.

```typescript
import express from "express";
import {
  SignedDataVerifier,
  Environment,
  type ResponseBodyV2DecodedPayload,
} from "@apple/app-store-server-library";

const app = express();
app.use(express.json({ limit: "512kb" }));

const verifier = new SignedDataVerifier(
  appleRootCAs,
  true,
  Environment.PRODUCTION,
  "com.example.app",
  1234567890
);

app.post("/apple/notifications", async (req, res) => {
  const { signedPayload } = req.body as { signedPayload?: string };
  if (!signedPayload) return res.status(400).send("missing payload");

  let notification: ResponseBodyV2DecodedPayload;
  try {
    notification = await verifier.verifyAndDecodeNotification(signedPayload);
  } catch (error) {
    console.error("signature verification failed", error);
    return res.status(401).send("invalid signature");
  }

  if (await alreadyProcessed(notification.notificationUUID)) {
    return res.sendStatus(200);
  }

  if (notification.notificationType === "REFUND" || notification.notificationType === "REVOKE") {
    await revokeEntitlement(notification.data?.signedTransactionInfo!);
  } else if (notification.notificationType === "EXPIRED") {
    await expireSubscription(notification.data?.signedTransactionInfo!);
  }

  await markProcessed(notification.notificationUUID);
  return res.sendStatus(200);
});
```

Dua detail memikul beban di sini. Dedupe pada `notificationUUID` adalah yang membuat jadwal percobaan ulang Apple aman, dan parameter environment harus cocok dengan field `environment` di payload — verifier produksi yang diarahkan ke lalu lintas sandbox akan menolak peristiwa yang sah.

### Harness Pengujian dengan SKTestSession

```swift
import XCTest
import StoreKitTest
@testable import ExampleApp

final class StoreManagerTests: XCTestCase {
    private var session: SKTestSession!

    override func setUpWithError() throws {
        session = try SKTestSession(configurationFileNamed: "Store")
        session.resetToDefaultState()
        session.clearTransactions()
        session.disableDialogs = true
        session.askToBuyEnabled = false
    }

    func testPurchaseUnlocksPro() async throws {
        let manager = StoreManager(accountToken: UUID())
        await manager.loadProducts()

        let product = try XCTUnwrap(manager.products[.proMonthly])
        let outcome = await manager.purchase(product)

        XCTAssertEqual(outcome, .purchased)
        XCTAssertTrue(manager.proUnlocked)
    }

    func testAskToBuyStaysPending() async throws {
        session.askToBuyEnabled = true

        let manager = StoreManager(accountToken: UUID())
        await manager.loadProducts()

        let product = try XCTUnwrap(manager.products[.proMonthly])
        let outcome = await manager.purchase(product)

        XCTAssertEqual(outcome, .pendingApproval)
        XCTAssertFalse(manager.proUnlocked)
    }

    func testExpiryRevokesAccess() async throws {
        session.clearTransactions()
        try session.expireSubscription(productIdentifier: StoreProduct.proMonthly.rawValue)

        let manager = StoreManager(accountToken: UUID())
        await manager.refreshEntitlements()

        XCTAssertFalse(manager.proUnlocked)
    }
}
```

Ketiga tes ini mencakup mode kegagalan yang paling penting: pembelian bersih, pembelian tertunda yang tidak boleh memberi akses, dan kedaluwarsa yang harus mencabutnya. Tambahkan tes refund dengan `session.refundTransaction(identifier:)` setelah ledger konsumabel ada, karena penanganan refund adalah tempat bug idempotensi bersembunyi.

## Insight Penting

- **Hasil pembelian adalah peristiwa, bukan state.** Baca hak akses dari `Transaction.currentEntitlements` dan perlakukan `purchase(options:)` sebagai cara memicu peristiwa. Setiap instalasi ulang, ganti perangkat, dan perpanjangan akan membuktikannya.
- **Selesaikan transaksi paling akhir.** Verifikasi, simpan, berikan akses, lalu `finish()`. Antrean transaksi yang belum selesai adalah pemulihan crash Anda; menyelesaikannya terlalu awal membuang mekanisme itu.
- **Jalankan listener saat peluncuran, bukan saat paywall dibuka.** Perpanjangan, refund, dan pembelian Ask to Buy yang disetujui terjadi ketika tidak ada paywall di layar. Listener yang bercakup view akan kehilangan peristiwa itu.
- **`.pending` bukan kegagalan.** Ask to Buy adalah alur yang didukung dengan UX tersendiri. Memberi akses pada `.pending` adalah celah fraud; melaporkannya sebagai error adalah tiket dukungan.
- **Pertahankan status terakhir saat pemanggilan status melempar error.** Meruntuhkannya menjadi "tidak berlangganan" pada gangguan jaringan sesaat akan mencabut akses pengguna berbayar.
- **Kunci state server pada `originalTransactionId`, bukan `transactionId`.** Yang kedua berubah pada setiap perpanjangan dan diam-diam melipatgandakan baris langganan Anda.
- **Kirim `appAccountToken` pada setiap pembelian.** Itu satu-satunya tautan andal antara transaksi App Store dan catatan pengguna Anda, dan nilainya hadir di semua notifikasi berikutnya.
- **Verifikasi di kedua sisi.** Verifikasi di perangkat melindungi UI Anda; verifikasi rantai sertifikat di server dengan root Apple melindungi ledger dan laporan pendapatan Anda.
- **Timing sandbox menipu.** Perpanjangan yang dipadatkan menjadi hitungan menit dan refund instan tidak akan mereproduksi perilaku produksi; uji state machine dengan `SKTestSession`, bukan dengan menunggu.
- **Konsumabel butuh ledger, bukan hak akses.** Simpan identifier transaksi bersama kreditnya, atau percobaan ulang akan memberi dua kali.

## Langkah Berikutnya

- Perluas manager dengan promotional offer dan win-back offer untuk pelanggan yang berhenti, yang memakai siklus transaksi sama tetapi opsi pembelian berbeda.
- Tambahkan konfigurasi paywall yang digerakkan server agar urutan produk, teks, dan aturan kelayakan dapat berubah tanpa rilis aplikasi.
- Pelajari `advanced-swiftui-syllabus` untuk pola arsitektur aplikasi yang menjaga lapisan pembelian tetap dapat diuji saat permukaan fitur bertambah.
- Gabungkan dengan `swift-background-tasks-tutorial` untuk memperbarui status langganan dan menguras transaksi yang belum selesai selama background app refresh.
- Baca `swift-ios-security-data-protection-guide` sebelum menyimpan hak akses atau identifier transaksi di luar sandbox aplikasi.

## Kesimpulan

StoreKit 2 mengubah pembelian dalam aplikasi dari latihan parsing receipt menjadi aliran peristiwa transaksi bertanda tangan, dan pergeseran itulah yang membuat lapisan pembelian yang benar menjadi mungkin. Arsitektur dalam tutorial ini kecil dengan sengaja: katalog produk, manager yang memiliki state terverifikasi, satu listener berumur panjang, fungsi hak akses yang menyaring pencabutan, kedaluwarsa, dan upgrade, serta server yang memverifikasi payload yang sama secara independen.

Detail yang menentukan apakah ini bekerja di produksi tidaklah glamor. Selesaikan transaksi setelah memberi akses, bukan sebelumnya. Jalankan listener saat peluncuran. Pertahankan status ketika pemanggilan jaringan gagal. Dedupe notifikasi. Kunci semuanya pada identifier transaksi asli. Tangani masa tenggang dan percobaan penagihan ulang sebagai state yang berbeda, bukan sebagai "belum bayar".

Lakukan itu dengan benar dan paywall menjadi membosankan, dan memang itulah yang seharusnya: pengguna membayar, fitur terbuka, dan tidak ada yang perlu memikirkannya lagi.
