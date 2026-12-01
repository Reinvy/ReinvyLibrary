---
title: "Panduan Notifikasi Push Android Kotlin dengan Firebase Cloud Messaging"
description: "Panduan produksi notifikasi push pada aplikasi Android Kotlin dengan Firebase Cloud Messaging — siklus hidup token, channel notifikasi, izin runtime Android 13+, pesan data-only, penanganan idempoten, routing deep link, dan pengiriman dari backend dengan OAuth2."
category: "mobile"
technology: "kotlin"
difficulty: "advanced"
type: "guide"
locale: "id"
---

# Panduan Notifikasi Push Android Kotlin dengan Firebase Cloud Messaging

## Pendahuluan

Notifikasi push terlihat sepele dari luar: panggil satu endpoint, banner muncul. Di produksi, ini salah satu fitur yang paling sering gagal, karena lima sistem independen harus sepakat pada saat yang sama — backend Anda, infrastruktur FCM Google, layanan notifikasi Android, manajer baterai OEM, dan pengaturan izin pengguna. Ketika salah satunya menolak, notifikasi hilang tanpa jejak dan dashboard crash-free tetap hijau.

Firebase Cloud Messaging adalah transport, bukan fiturnya. FCM hanya menjamin pesan sampai ke *suatu* proses perangkat ketika memungkinkan; ia tidak menjamin urutan, dan secara eksplisit mengirim minimal satu kali (at-least-once). Semua yang dianggap pengguna sebagai "notifikasi" — channel, ikon, tujuan tap, dedupe — adalah kode yang Anda miliki.

Jalur permintaannya seperti ini:

```text
Backend Anda ──HTTP v1 + OAuth2 (service account)──> FCM
                                                      │
                                            pengiriman per perangkat
                                                      ▼
                                     FirebaseMessagingService.onMessageReceived
                                                      │
                                        ┌─────────────┴─────────────┐
                                        ▼                           ▼
                              simpan + dedupe           tampilkan notifikasi
                                                                  │
                                                 tap → deep link → layar
```

Panduan ini membahas bagian yang bermasalah: token yang berganti setelah install ulang dan restore, channel yang harus ada sebelum pengiriman pertama, izin runtime Android 13, pesan data-only versus notification, handler idempoten, deep link yang aman, dan backend yang menghapus token mati alih-alih mencoba ulang selamanya.

## Praktik Terbaik

### 1. Buat Channel Notifikasi Saat Startup, Jangan Saat Pengiriman

Pada Android 8.0 (API 26) ke atas, notifikasi yang dikirim ke channel yang tidak ada akan dibuang tanpa error. Membuat channel secara lazy di dalam handler pesan berarti push pertama setelah instalasi bersih bisa hilang saat handler masih berlomba dengan layanan notifikasi.

Buat semua channel di `Application.onCreate()`, sebelum service atau activity mana pun dapat mengirim. Perlakukan ID channel sebagai API yang tidak boleh berubah: setelah pengguna mem-bisukan atau menyetel sebuah channel, mengganti ID-nya akan mengatur ulang pilihan mereka dan memberi notifikasi ulang pada volume penuh. Rilis ID baru hanya jika Anda memang menginginkan kategori baru yang belum dibisukan.

### 2. Perlakukan Token Registrasi FCM sebagai State yang Mudah Berubah

Token FCM bukan ID perangkat. Token berganti saat data aplikasi dihapus, install ulang, restore ke perangkat baru, dan kadang dengan sendirinya; `onNewToken` dapat terpanggil saat aplikasi di background. Jangan pernah menyimpannya hanya di memori, dan jangan menganggap token yang didaftarkan saat login masih valid ketika pesan dikirim.

Model yang andal: simpan token saat ini, kaitkan dengan pengguna yang sedang login, dan rekonsiliasi setiap aplikasi dijalankan. Ketika pengguna logout, beri tahu backend untuk melupakan token tersebut — jika tidak, orang berikutnya yang login di perangkat yang sama akan menerima notifikasi milik pengguna sebelumnya.

### 3. Kirim Pesan Data dan Tampilkan Notifikasi Sendiri

Pesan `notification` dirender oleh sistem ketika aplikasi di background, artinya `onMessageReceived` tidak pernah dipanggil, routing kustom Anda tidak berjalan, dan isi tray sepenuhnya ditentukan payload. Pesan `data`-only selalu sampai ke `onMessageReceived` (dengan catatan Doze saat prioritas normal), sehingga satu jalur kode membangun setiap notifikasi — foreground maupun background, banner dalam aplikasi maupun entri tray.

Data-only juga menempatkan logika tampilan di klien, tempat lokalisasi, pemformatan per pengguna, dan aturan "jangan ganggu saat aplikasi dibuka" berada. Gunakan pesan `notification` hanya untuk siaran pemasaran sederhana yang memang Anda serahkan pemformatannya ke sistem.

### 4. Minta POST_NOTIFICATIONS Secara Kontekstual, dengan Alasan

Sejak Android 13 (API 33), `POST_NOTIFICATIONS` adalah izin runtime. Memintanya saat peluncuran pertama melatih pengguna untuk menolak permanen, dan setelah dua penolakan dialog berhenti muncul sama sekali — pemulihannya lalu memerlukan kunjungan ke pengaturan sistem.

Mintalah ketika pengguna baru saja menyatakan niat: mengaktifkan peringatan harga, bergabung ke chat, berlangganan topik. Tampilkan penjelasan dalam aplikasi lebih dulu, lalu buka dialog sistem. Periksa `NotificationManagerCompat.areNotificationsEnabled()` pada setiap start, karena pengguna dapat mencabut izin dari pengaturan kapan saja tanpa menyentuh aplikasi Anda.

### 5. Jangan Pernah Menyimpan Kredensial Server di Perangkat

API HTTP v1 FCM melakukan autentikasi dengan access token OAuth2 yang dibuat dari private key service account. Kunci itu tidak boleh dibundel di APK, di `assets/`, atau di build config field — apa pun yang dikirim bersama aplikasi dapat diekstrak.

`google-services.json` berbeda: isinya pengenal proyek dan client API key yang bukan rahasia dalam pengertian FCM, tetapi tetap sebaiknya tidak masuk repositori publik. Jalur pengiriman berada sepenuhnya di server yang Anda kendalikan.

### 6. Buat Penanganan Pesan Idempoten

FCM mengirim minimal satu kali. Retry setelah kegagalan transport, perangkat tersambung kembali, dan bangun dari Doze semuanya dapat mengulang pesan yang sama. Tanpa dedupe, pengguna menerima peringatan yang sama dua kali, dan logika "tambahkan ke inbox" akan menduplikasi baris.

Sertakan `id` yang stabil pada payload data dari backend dan catat ID yang sudah diproses (LRU di memori untuk sesi berjalan plus set persisten dengan TTL untuk daya tahan). Lakukan dedupe sebelum menampilkan notifikasi, bukan sesudahnya.

### 7. Arahkan Setiap Tap Lewat Satu Handler Deep Link

Tap notifikasi datang sebagai `PendingIntent` dan dapat membuka aplikasi dalam kondisi cold, warm, atau sudah tampil. Jika setiap jenis notifikasi membangun `Intent` sendiri, Anda berakhir dengan belasan titik masuk yang tidak konsisten, activity ganda, dan bug back-stack.

Kirim satu field `deepLink`, validasi terhadap allowlist host dan path yang dikenal, lalu teruskan ke satu handler — `NavController.handleDeepLink()` atau resolver rute eksplisit. Selalu set `PendingIntent.FLAG_IMMUTABLE`; pending intent yang mutable adalah kerentanan pengalihan intent.

### 8. Gunakan Topic untuk Siaran, Token untuk Penargetan per Pengguna

Mengirim ke topic menjangkau semua pelanggan dengan satu panggilan API tanpa registri perangkat — ideal untuk pengumuman, catatan rilis, dan kategori konten. Mengirim ke token menjangkau satu instalasi dan merupakan satu-satunya pilihan yang benar untuk peristiwa personal (pesan, pesanan, pembayaran).

Jangan membangun fitur siaran dengan melakukan loop atas tabel token Anda; itu mengikat latensi pengiriman pada jumlah pengguna dan melipatgandakan dampak kesalahan. Langganan topic dilakukan di sisi klien dan idempoten, jadi berlangganan ulang pada setiap start aman.

### 9. Jaga Pratinjau di Layar Kunci Bebas Data Sensitif

Isi notifikasi terlihat di layar kunci secara default, dan sejak Android 11 sistem hanya menyamarkannya jika Anda menandainya sensitif. Jangan pernah menaruh token, OTP, nomor rekening lengkap, atau isi pesan yang memuat data pribadi di field `title`/`body`.

Kirim ringkasan netral ("Pesan baru dari tim akun Anda") dan biarkan aplikasi menampilkan detail setelah autentikasi. Jika payload harus membawa field sensitif, tandai notifikasi dengan `setVisibility(NotificationCompat.VISIBILITY_PRIVATE)` dan sediakan versi publik yang sudah disamarkan.

### 10. Verifikasi Ketiga Kondisi Aplikasi Sebelum Rilis

Foreground, background, dan force-stop berperilaku berbeda: di foreground Anda mengendalikan UI dan dapat melewati tray; di background pesan data tetap masuk tetapi bisa ditunda di bawah Doze; aplikasi yang force-stop tidak menerima apa pun sampai pengguna membukanya lagi. Uji ketiganya di perangkat fisik, pada build OEM dengan optimasi baterai, dan dengan layar mati.

Uji juga kondisi yang tidak bisa dipalsukan secara lokal: izin ditolak, channel dibisukan, token berganti karena data aplikasi dihapus, dan token basi yang menghasilkan `UNREGISTERED` dari API.

## Langkah Implementasi

### Langkah 1: Tambahkan Dependensi Firebase Messaging

Sematkan BOM Firebase dan plugin Google Services di version catalog agar semua artefak Firebase berada pada satu versi:

```toml
# gradle/libs.versions.toml
[versions]
googleServices = "4.4.2"
firebaseBom = "33.5.1"
coroutinesPlayServices = "1.9.0"

[libraries]
firebase-bom = { module = "com.google.firebase:firebase-bom", version.ref = "firebaseBom" }
firebase-messaging = { module = "com.google.firebase:firebase-messaging" }
play-services-coroutines = { module = "org.jetbrains.kotlinx:kotlinx-coroutines-play-services", version.ref = "coroutinesPlayServices" }

[plugins]
google-services = { id = "com.google.gms.google-services", version.ref = "googleServices" }
```

```kotlin
// app/build.gradle.kts
plugins {
  alias(libs.plugins.google.services)
}

dependencies {
  implementation(platform(libs.firebase.bom))
  implementation(libs.firebase.messaging)
  implementation(libs.play.services.coroutines)
}
```

Letakkan `google-services.json` di `app/`. Plugin akan menggagalkan build jika file tidak ada, jadi sediakan secret CI atau langkah unduh artefak alih-alih meng-commit salinan produksi.

### Langkah 2: Deklarasikan Service dan Izin di Manifest

Deklarasikan izin notifikasi dan service messaging milik Anda. Intent filter `MESSAGING_EVENT` yang mengarahkan pesan masuk ke subclass Anda; `exported="false"` wajib pada Android 12+ untuk komponen dengan intent filter yang tidak boleh di-bind aplikasi lain.

```xml
<!-- AndroidManifest.xml -->
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />

<application>
  <service
    android:name=".push.PushMessagingService"
    android:exported="false">
    <intent-filter>
      <action android:name="com.google.firebase.MESSAGING_EVENT" />
    </intent-filter>
  </service>
</application>
```

Jangan tambahkan meta-data `default_notification_channel_id` kecuali Anda juga mengirim pesan `notification` — pada desain data-only itu hanya kebisingan yang memancing kontributor berikutnya masuk ke jalur yang dirender sistem.

### Langkah 3: Implementasikan Messaging Service

Buat service tetap tipis: parse, dedupe, simpan, delegasikan. Pekerjaan di sini berjalan pada thread background dengan anggaran waktu terbatas, jadi apa pun yang lambat harus masuk ke coroutine atau job WorkManager.

```kotlin
// push/PushMessagingService.kt
class PushMessagingService : FirebaseMessagingService() {

  private val container by lazy { (application as PushApplication).container }

  override fun onNewToken(token: String) {
    // Dipanggil di thread worker; simpan secara sinkron, sinkronkan ke server nanti.
    container.pushTokenStore.save(token)
    TokenSyncWorker.enqueue(applicationContext)
  }

  override fun onMessageReceived(message: RemoteMessage) {
    val payload = PushPayload.from(message.data)
    if (payload == null) {
      Log.w(TAG, "Push tidak valid dibuang, messageId=${message.messageId}")
      return
    }

    val key = message.messageId ?: payload.id
    if (!container.processedIds.firstSeen(key)) {
      Log.d(TAG, "Melewati pengiriman duplikat $key")
      return
    }

    container.inbox.append(payload)
    container.notifications.show(payload)
  }

  private companion object {
    const val TAG = "PushMessagingService"
  }
}
```

`onNewToken` juga terpanggil pada peluncuran pertama setelah instalasi. Menyimpan tanpa syarat dan membiarkan worker sinkronisasi merekonsiliasi lebih sederhana daripada mencoba mendeteksi "pertama" versus "berganti".

### Langkah 4: Bangun Manajer Channel Notifikasi

Daftarkan channel sekali, dari scope aplikasi, sebelum pesan apa pun dapat masuk:

```kotlin
// push/PushChannels.kt
object PushChannels {
  const val MESSAGES = "messages_v1"
  const val ANNOUNCEMENTS = "announcements_v1"

  fun register(context: Context) {
    val channels = listOf(
      NotificationChannelCompat
        .Builder(MESSAGES, NotificationManagerCompat.IMPORTANCE_HIGH)
        .setName(context.getString(R.string.channel_messages))
        .setDescription(context.getString(R.string.channel_messages_description))
        .setShowBadge(true)
        .build(),
      NotificationChannelCompat
        .Builder(ANNOUNCEMENTS, NotificationManagerCompat.IMPORTANCE_DEFAULT)
        .setName(context.getString(R.string.channel_announcements))
        .setDescription(context.getString(R.string.channel_announcements_description))
        .setShowBadge(false)
        .build()
    )
    NotificationManagerCompat.from(context).createNotificationChannelsCompat(channels)
  }
}
```

```kotlin
// PushApplication.kt
class PushApplication : Application() {
  lateinit var container: AppContainer
    private set

  override fun onCreate() {
    super.onCreate()
    container = AppContainer(this)
    PushChannels.register(this)   // harus berjalan sebelum pengiriman apa pun
  }
}
```

Tingkat kepentingan channel dimiliki pengguna setelah pembuatan pertama: memanggil `createNotificationChannelsCompat` lagi dengan importance berbeda tidak akan menaikkan channel yang sudah dibisukan. Jika semantik sebuah channel berubah, rilis ID baru.

### Langkah 5: Tampilkan Notifikasi dengan Aman

Bangun entri tray di satu tempat, dijaga oleh pemeriksaan izin yang diwajibkan Android lint dan mencegah `SecurityException` pada Android 13+:

```kotlin
// push/NotificationDispatcher.kt
class NotificationDispatcher(private val context: Context) {

  fun show(payload: PushPayload) {
    if (!canPost()) return

    val notification = NotificationCompat.Builder(context, payload.channelId)
      .setSmallIcon(R.drawable.ic_notification)
      .setContentTitle(payload.title)
      .setContentText(payload.body)
      .setStyle(NotificationCompat.BigTextStyle().bigText(payload.body))
      .setCategory(NotificationCompat.CATEGORY_MESSAGE)
      .setPriority(NotificationCompat.PRIORITY_HIGH)
      .setAutoCancel(true)
      .setVisibility(NotificationCompat.VISIBILITY_PRIVATE)
      .setContentIntent(tapIntent(payload))
      .build()

    NotificationManagerCompat.from(context).notify(payload.id.hashCode(), notification)
  }

  private fun canPost(): Boolean {
    val enabled = NotificationManagerCompat.from(context).areNotificationsEnabled()
    val permissionGranted = Build.VERSION.SDK_INT < Build.VERSION_CODES.TIRAMISU ||
      ContextCompat.checkSelfPermission(context, Manifest.permission.POST_NOTIFICATIONS) ==
      PackageManager.PERMISSION_GRANTED
    return enabled && permissionGranted
  }

  private fun tapIntent(payload: PushPayload): PendingIntent {
    val uri = payload.deepLink?.toUri() ?: "app://inbox/${payload.id}".toUri()
    val intent = Intent(Intent.ACTION_VIEW, uri, context, MainActivity::class.java).apply {
      flags = Intent.FLAG_ACTIVITY_NEW_TASK or Intent.FLAG_ACTIVITY_CLEAR_TOP
    }
    return PendingIntent.getActivity(
      context,
      payload.id.hashCode(),
      intent,
      PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE
    )
  }
}
```

Gunakan ikon kecil monokrom khusus. Resource shrinking dapat menghapus ikon yang hanya dirujuk dari kode, jadi daftarkan di `res/raw/keep.xml`; ikon kecil yang hilang melempar exception saat pengiriman pada beberapa build OEM.

### Langkah 6: Minta Izin Runtime di Compose

Ekspos state izin sebagai state Compose dan picu dialog dari momen niat, bukan dari start aplikasi:

```kotlin
// ui/NotificationPermission.kt
class NotificationPermissionState(
  val granted: Boolean,
  val request: () -> Unit
)

@Composable
fun rememberNotificationPermissionState(): NotificationPermissionState {
  val context = LocalContext.current
  var granted by remember {
    mutableStateOf(NotificationManagerCompat.from(context).areNotificationsEnabled())
  }
  val launcher = rememberLauncherForActivityResult(
    ActivityResultContracts.RequestPermission()
  ) { result -> granted = result }

  val lifecycleOwner = LocalLifecycleOwner.current
  DisposableEffect(lifecycleOwner) {
    val observer = LifecycleEventObserver { _, event ->
      if (event == Lifecycle.Event.ON_RESUME) {
        granted = NotificationManagerCompat.from(context).areNotificationsEnabled()
      }
    }
    lifecycleOwner.lifecycle.addObserver(observer)
    onDispose { lifecycleOwner.lifecycle.removeObserver(observer) }
  }

  return NotificationPermissionState(granted) {
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU && !granted) {
      launcher.launch(Manifest.permission.POST_NOTIFICATIONS)
    }
  }
}
```

```kotlin
@Composable
fun AlertToggleRow(state: NotificationPermissionState, onEnabled: (Boolean) -> Unit) {
  Row(verticalAlignment = Alignment.CenterVertically) {
    Text("Peringatan penurunan harga", modifier = Modifier.weight(1f))
    Switch(
      checked = state.granted,
      onCheckedChange = { wanted ->
        if (wanted) state.request() else onEnabled(false)
      }
    )
  }
}
```

Baca ulang `areNotificationsEnabled()` pada `ON_RESUME` agar pengguna yang kembali dari pengaturan sistem melihat switch berubah tanpa memulai ulang aplikasi.

### Langkah 7: Sinkronkan Token dengan Backend

Simpan token secara lokal, lalu daftarkan pada pengguna yang sedang login. Antrekan sinkronisasi sebagai work agar kegagalan jaringan atau proses yang mati antara login dan upload tidak menghilangkan registrasi:

```kotlin
// push/TokenSyncWorker.kt
class TokenSyncWorker(
  appContext: Context,
  params: WorkerParameters,
  private val api: DeviceApi,
  private val store: PushTokenStore
) : CoroutineWorker(appContext, params) {

  override suspend fun doWork(): Result {
    val token = store.current() ?: FirebaseMessaging.getInstance().token.await()
    store.save(token)

    return try {
      api.register(token, BuildConfig.VERSION_NAME, Locale.getDefault().toLanguageTag())
      Result.success()
    } catch (e: IOException) {
      Result.retry()
    } catch (e: HttpException) {
      if (e.code() in 400..499) Result.failure() else Result.retry()
    }
  }
}
```

Kontrak backend sengaja dibuat kecil:

```json
POST /v1/devices
{
  "token": "fM4x...:APA91bH...",
  "platform": "android",
  "appVersion": "4.2.0",
  "locale": "id-ID"
}
```

Saat logout, panggil `DELETE /v1/devices/{token}` sebelum membersihkan state lokal. Saat login, daftarkan token saat ini untuk pengguna baru — satu instalasi sah-sah saja memiliki token yang pernah diasosiasikan dengan beberapa akun sepanjang masa hidupnya.

### Langkah 8: Arahkan Tap Notifikasi ke Tujuan

Tangani deep link di tepat satu tempat, dan tangani dua kali: sekali pada komposisi pertama untuk cold start, sekali pada `onNewIntent` ketika aplikasi sudah berjalan.

```kotlin
// MainActivity.kt
class MainActivity : ComponentActivity() {

  private val navController = createNavController()

  override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    setContent { AppTheme { AppNavHost(navController) } }
    handleIntent(intent)
  }

  override fun onNewIntent(intent: Intent) {
    super.onNewIntent(intent)
    setIntent(intent)
    handleIntent(intent)
  }

  private fun handleIntent(intent: Intent?) {
    val uri = intent?.data ?: return
    if (!PushDeepLinks.isAllowed(uri)) return   // allowlist scheme + host
    navController.handleDeepLink(intent)
  }
}
```

```kotlin
// push/PushDeepLinks.kt
object PushDeepLinks {
  private val allowedHosts = setOf("inbox", "order", "chat")

  fun isAllowed(uri: Uri): Boolean =
    uri.scheme == "app" && uri.host in allowedHosts && uri.pathSegments.isNotEmpty()
}
```

Validasi bukan hiasan. Payload yang membiarkan server memilih URI `Intent` sembarang adalah pengalihan ke activity yang tidak pernah Anda maksudkan untuk terbuka, dan `FLAG_IMMUTABLE` saja tidak menghentikan URI bermusuhan untuk dikirim.

### Langkah 9: Kirim Push Uji dari Backend

Verifikasi seluruh jalur dengan satu pesan sebelum menyambungkan producer. API HTTP v1 membutuhkan access token OAuth2 dengan scope `firebase.messaging`:

```bash
PROJECT_ID="shop-prod-4f21"
ACCESS_TOKEN=$(gcloud auth print-access-token \
  --scopes=https://www.googleapis.com/auth/firebase.messaging)

cat > /tmp/push.json <<'JSON'
{
  "message": {
    "token": "fM4x...:APA91bH...",
    "data": {
      "id": "ord_8812",
      "title": "Pesanan dikirim",
      "body": "Paket Anda telah meninggalkan gudang.",
      "deepLink": "app://order/8812",
      "channel": "messages_v1"
    },
    "android": { "priority": "high", "ttl": "3600s" }
  }
}
JSON

curl -s -X POST \
  "https://fcm.googleapis.com/v1/projects/${PROJECT_ID}/messages:send" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d @/tmp/push.json
```

Respons sukses berbentuk `{"name": "projects/.../messages/<id>"}`. Pengirim produksi membutuhkan lebih dari ini: fan-out dalam batch, retry hanya pada 5xx dan `UNAVAILABLE`, serta hapus token yang mengembalikan `UNREGISTERED` atau `INVALID_ARGUMENT` alih-alih mencoba ulang selamanya.

```javascript
// push-sender.js (sisi server, firebase-admin)
async function sendBatch(tokens, payload) {
  const response = await messaging.sendEachForMulticast({
    tokens,
    data: payload,
    android: { priority: 'high', ttl: 3600 * 1000 },
  });

  const dead = [];
  response.responses.forEach((result, index) => {
    if (result.success) return;
    const code = result.error?.code ?? '';
    if (code.includes('unregistered') || code.includes('invalid-argument')) {
      dead.push(tokens[index]);
    }
  });

  if (dead.length > 0) await deviceStore.deleteMany(dead);
  return { sent: response.successCount, failed: response.failureCount, pruned: dead.length };
}
```

### Langkah 10: Debug dan Verifikasi

Gejala memetakan ke sekumpulan kecil penyebab. Periksa dengan urutan ini — setiap langkah menyingkirkan semua yang di bawahnya:

```text
| Gejala                                   | Kemungkinan penyebab                           | Perbaikan                                  |
|------------------------------------------|------------------------------------------------|--------------------------------------------|
| onMessageReceived tidak pernah dipanggil | Payload memakai "notification", bukan "data"   | Kirim pesan data-only                      |
| Tidak ada yang muncul, tanpa exception   | ID channel tidak ada atau dibisukan            | Daftarkan channel saat startup             |
| Tidak muncul di Android 13+              | POST_NOTIFICATIONS ditolak                     | Minta kontekstual, tautkan ke pengaturan   |
| Terkirim tetapi ganda                    | Pengiriman ulang at-least-once tanpa dedupe    | Dedupe pada messageId/id payload           |
| Tap tidak melakukan apa pun              | PendingIntent hilang atau deep link ditolak    | Satu handler + pemeriksaan allowlist       |
| Jalan di foreground, tidak di background | Prioritas normal ditunda di bawah Doze         | Gunakan priority high untuk event pengguna |
| send mengembalikan UNREGISTERED          | Token berganti atau aplikasi di-uninstall      | Hapus token, daftar ulang saat start       |
```

Periksa klien langsung dengan logcat dan dump notifikasi; keduanya bekerja tanpa debugger terpasang:

```bash
adb shell setprop log.tag.FirebaseMessaging DEBUG
adb logcat -s FirebaseMessaging:V PushMessagingService:V

# Pastikan channel ada dan periksa importance-nya
adb shell dumpsys notification --noredact | grep -A 6 "messages_v1"

# Posting notifikasi lokal untuk memisahkan rendering dari pengiriman
adb shell cmd notification post -S bigtext -t "Cek lokal" tag_check "Dirender oleh sistem"
```

Jika posting lokal berhasil dirender tetapi push tidak, masalahnya ada pada pengiriman atau izin — bukan pada builder notifikasi Anda. Pemisahan tunggal itu menghemat sebagian besar sesi debugging.

## Kesimpulan

Notifikasi push adalah ujung terlihat dari sebuah rantai: token service account di backend Anda, token registrasi per perangkat yang direkonsiliasi klien, channel yang sudah ada sebelum pengiriman pertama, izin runtime yang diberikan pengguna dengan sadar, dan handler yang tahan terhadap pengiriman duplikat. FCM memindahkan byte; perilaku produk adalah kode di sekelilingnya. Bangun rantai itu dalam urutan tersebut, uji ketiga kondisi aplikasi di perangkat nyata, dan notifikasi menjadi fitur yang andal alih-alih kadang-kadang.
