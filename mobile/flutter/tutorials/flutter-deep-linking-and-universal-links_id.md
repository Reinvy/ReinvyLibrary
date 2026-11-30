---
title: "Deep Linking dan Universal Links di Flutter"
description: "Menerapkan deep link siap produksi di Flutter dengan go_router, Android App Links, dan iOS Universal Links, mencakup guard rute, redirect cold start, deferred link, dan verifikasi end-to-end."
category: "mobile"
technology: "flutter"
difficulty: "intermediate"
type: "tutorial"
locale: "id"
---

# Deep Linking dan Universal Links di Flutter

## Ringkasan

Tutorial ini membahas penerapan deep link pada aplikasi Flutter yang bekerja di Android maupun iOS. Anda akan menghubungkan `go_router` ke lapisan platform, mendeklarasikan Android App Links dan iOS Universal Links dengan berkas asosiasi yang benar, melindungi rute di balik autentikasi tanpa kehilangan tujuan awal pengguna, serta memverifikasi seluruh alur dari command line dan dari perangkat sungguhan.

Hasil akhirnya adalah tautan seperti `https://app.example.com/orders/4821?ref=email` yang langsung membuka layar detail pesanan di aplikasi terpasang — bahkan pada cold start, dan bahkan ketika pengguna harus masuk terlebih dahulu.

## Target Audiens

- Pengembang Flutter yang sudah merilis minimal satu aplikasi produksi dan kini membutuhkan tautan yang berfungsi.
- Mobile engineer yang menambahkan navigasi dari kampanye pemasaran, referral, atau notifikasi ke aplikasi yang sudah ada.
- Pengembang yang berlatarbelakang backend dan perlu memahami proses handshake berkas asosiasi antara situs web dan aplikasi mobile.

## Prasyarat

- Flutter 3.16 atau lebih baru, dengan emulator atau perangkat Android dan simulator atau perangkat iOS yang siap dipakai.
- Memahami `Navigator`, named route, dan dasar siklus hidup widget.
- Dependensi `go_router` pada `pubspec.yaml` (tutorial ini memakai versi 14 atau lebih baru).
- Domain yang Anda kendalikan melalui HTTPS, dan Anda dapat menyajikan berkas dari `/.well-known/`.
- Akses ke keystore penandatanganan Android dan team identifier Apple Developer.

## Tujuan Pembelajaran

Setelah menyelesaikan tutorial ini, Anda akan dapat:

- Menjelaskan perbedaan antara custom URL scheme, Android App Links, dan iOS Universal Links.
- Menerbitkan berkas asosiasi `assetlinks.json` dan `apple-app-site-association` dengan benar.
- Meneruskan tautan masuk melalui `go_router` dengan skema URL yang stabil.
- Mempertahankan tujuan yang dimaksud selama alur login menggunakan state redirect.
- Menangani cold start dan warm start tanpa navigasi ganda.
- Memverifikasi perilaku tautan dengan `adb`, `simctl`, dan harness integration test Flutter.

## Konteks dan Motivasi

Deep link adalah kontrak antara sesuatu di luar aplikasi Anda — email, SMS, kode QR, push notification, hasil pencarian — dengan layar tertentu di dalamnya. Ketika kontrak itu rusak, kegagalannya tidak terlihat oleh tim namun mahal bagi pengguna: tautan terbuka di browser alih-alih di aplikasi, aplikasi terbuka di halaman utama dan membuang tujuan, atau pengguna terdampar di dinding "sesi kedaluwarsa" tanpa jalan kembali ke hal yang tadi ditekan.

Custom URL scheme (`myapp://orders/4821`) mudah didaftarkan dan mudah dibajak: aplikasi lain dapat mengklaim skema yang sama, dan di iOS sistem dapat memilih pengklaim secara acak. App Links dan Universal Links diciptakan untuk menyelesaikan tepat masalah itu dengan mengikat skema ke domain milik Anda, diverifikasi lewat berkas di server HTTPS domain tersebut.

Konsekuensi praktisnya, deep linking hanya sepuluh persen Dart. Sembilan puluh persen sisanya adalah berkas asosiasi, konfigurasi signing, entitlement, dan desain rute yang tetap waras ketika aplikasi tumbuh melewati empat layar. Tutorial ini memperlakukan bagian-bagian itu sebagai acara utama, karena di situlah bug produksi sebenarnya berasal.

## Konten Inti

### Perjalanan Lengkap Sebuah Tautan

Setiap deep link melewati lima tahap yang sama, dan memahami kelimanya membuat proses debugging jauh lebih cepat dibanding menebak-nebak.

```text
1. Trigger      Email / SMS / QR / push / tap di browser
2. OS resolve   Android resolve intent → cek App Links; iOS cek AASA → Universal Link
3. App launch   Cold start (proses dibuat) atau warm start (activity di-resume)
4. Framework    Mesin Flutter menerima initial route atau push notification
5. App route    go_router mem-parsing URI → guard → layar
```

Kerusakan pada tahap 2 terlihat sebagai "tautan membuka browser". Kerusakan pada tahap 3 atau 4 terlihat sebagai "aplikasi terbuka tetapi mengabaikan tautan". Kerusakan pada tahap 5 terlihat sebagai "aplikasi membuka layar yang benar namun dengan data yang salah". Mengetahui tahap mana yang gagal menentukan apakah Anda harus memeriksa manifest, tabel rute, atau API.

### Anatomi Sebuah Deep Link

Perlakukan setiap tautan sebagai empat bagian independen, karena masing-masing divalidasi di tempat yang berbeda.

```text
https://app.example.com/orders/4821?ref=email#timeline
└──┬───┘└─────┬────────┘└────┬────┘└────┬────┘└───┬────┘
 scheme     host           path      query    fragment
```

- **Scheme dan host** harus cocok dengan domain yang dideklarasikan di berkas asosiasi. Tautan dari `www.example.com` tidak akan membuka aplikasi yang hanya mengklaim `app.example.com`.
- **Path** sebaiknya memetakan ke pola rute, bukan ke detail implementasi layar. `/orders/4821` lebih awet dibanding `/orderDetailV2/4821`.
- **Query parameter** membawa atribusi dan flag perilaku (`ref=email`, `utm_source`) yang boleh diteruskan ke analitik tetapi tidak boleh menjadi penentu kebenaran.
- **Fragment** adalah bagian paling tidak andal. Sebagian intent filter Android membuangnya sebelum aplikasi melihatnya, jadi jangan pernah menaruh identitas wajib di sana.

### App Links, Universal Links, dan Custom Scheme

| Mekanisme | Contoh | Terverifikasi | Bertahan setelah instalasi? | Penggunaan terbaik |
|---|---|---|---|---|
| Custom scheme | `myapp://orders/4821` | Tidak | Tidak | Navigasi internal, build debug |
| Android App Link | `https://app.example.com/orders/4821` | Ya, `assetlinks.json` | Ya | Tautan publik, pemasaran |
| iOS Universal Link | `https://app.example.com/orders/4821` | Ya, berkas AASA | Ya | Tautan publik, pemasaran |

Perbedaan operasional yang penting adalah apa yang terjadi bila aplikasi belum terpasang. Universal Link atau App Link akan jatuh ke situs web, yang dapat menampilkan konten dan mengajak pengguna memasang aplikasi — itulah sebabnya rute web sebaiknya tetap ada meski hanya berupa halaman stub. Custom scheme langsung gagal dengan error OS dan tidak memberi fallback apa pun.

Gunakan custom scheme pada build debug untuk iterasi cepat tanpa menerbitkan ulang berkas asosiasi, dan kirim App Links serta Universal Links pada build rilis.

### Merancang Skema URL Sebelum Menulis Rute

Tabel rute murah diubah di awal dan mahal diubah setelah tautan beredar, karena tautan yang sudah terbit bersifat permanen. Rancang skemanya lebih dahulu dengan tiga batasan berikut:

- **Path berorientasi resource.** `/orders/4821`, `/products/sku-99`, `/invites/abc123`. Pengguna yang melihat URL dapat menebak layarnya.
- **Prefiks yang dapat diversikan.** Sisakan pola pikir `/v1/` meski tidak pernah dirilis; bila harus memutus sebuah path, tambahkan path baru dan redirect path lama di sisi server.
- **Tanpa nama layar.** `/settings/notifications` stabil; `/notificationSettingsScreen` membocorkan widget tree Anda ke dalam kontrak publik.

Jaga skema tetap cukup datar sehingga satu berkas `GoRouter` bisa menjelaskannya. Bila tabelnya butuh lebih dari sekitar empat puluh entri, itu biasanya tanda aplikasi sebaiknya menyusun sub-router per area fitur alih-alih memperpanjang satu daftar.

### Guard Tanpa Kehilangan Tujuan

Bug deep link paling umum di aplikasi nyata adalah dinding autentikasi. Pengguna menekan tautan ke sebuah pesanan, aplikasi dalam keadaan keluar, layar login muncul, dan setelah masuk pengguna mendarat di feed beranda. Tautannya hilang.

Solusinya adalah membuat redirect mengembalikan nilai *return-to*, bukan boolean. Callback `redirect` milik `go_router` menerima `GoRouterState` yang diminta, sehingga Anda dapat membawa lokasi asli ke rute login sebagai query parameter dan mengonsumsinya sekali setelah autentikasi selesai.

Dua aturan membuat ini aman:

- Hanya terima path relatif sebagai target kembali. Menavigasi langsung ke URL absolut yang dipasok penyerang mengubah aplikasi Anda menjadi open redirect.
- Bersihkan target kembali setelah sekali pakai agar render ulang tidak memantulkan pengguna kembali ke alur yang sama.

### Cold Start versus Warm Start

Flutter mengekspos tautan awal dan tautan berikutnya melalui kanal yang berbeda, dan mencampuradukkannya menyebabkan navigasi ganda — aplikasi membuka layar deep link dua kali, atau lebih buruk, menumpuk halaman beranda di atasnya.

- **Cold start** berarti proses belum ada. OS mengirimkan tautan, Flutter menyajikannya sebagai initial route sebelum frame pertama.
- **Warm start** berarti aplikasi sudah berada di memori. OS mengirim intent atau URL baru ke proses yang berjalan, dan Flutter menyajikannya sebagai event stream.

Pada `go_router`, cold start ditangani oleh router yang membaca initial location dari platform; warm start datang melalui callback `WidgetsBindingObserver`, terutama `didPushRouteInformation`. Tangani keduanya di satu tempat agar kedua jalur bertemu pada satu panggilan `router.go`, dan lindungi dari re-entrancy dengan sebuah flag agar intent yang terkirim ulang tidak menavigasi dua kali.

### Deferred Link dan Celah Instalasi

Tautan yang dikirim ke ponsel tanpa aplikasi terpasang harus bertahan melewati proses instalasi. Rantainya seperti ini:

```text
Tap tautan → situs web → halaman store → instalasi → peluncuran pertama → pulihkan tujuan
```

Apple dan Google sama-sama membatasi apa yang dapat dibawa melewati celah itu, sehingga sebagian besar tim memilih pencocokan best-effort (referrer di Android, clipboard atau pilihan lanjut oleh pengguna di iOS) atau memakai layanan deferred deep link. Apa pun pilihannya, implementasikan sebagai pemeriksaan peluncuran pertama yang menghasilkan *string rute tertunda*, lalu arahkan ke sana setelah onboarding. Menyimpannya sebagai string biasa membuat mekanisme deferred mudah diganti.

## Contoh Kode

### Konfigurasi Android App Links

Intent filter harus menyertakan `autoVerify` agar Android memeriksa `assetlinks.json` saat instalasi alih-alih meminta pengguna memilih aplikasi.

```xml
<!-- android/app/src/main/AndroidManifest.xml -->
<activity
    android:name=".MainActivity"
    android:exported="true"
    android:launchMode="singleTop">

    <!-- Tautan publik -->
    <intent-filter android:autoVerify="true">
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="https" />
        <data android:host="app.example.com" />
        <data android:pathPrefix="/orders" />
        <data android:pathPrefix="/products" />
        <data android:pathPrefix="/invites" />
    </intent-filter>

    <!-- Custom scheme khusus debug untuk iterasi cepat -->
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="exampleapp" android:host="open" />
    </intent-filter>
</activity>
```

`launchMode="singleTop"` penting di sini: tanpanya, warm start dapat membuat salinan kedua `MainActivity` dan Anda akan melihat navigasi ganda.

Berkas asosiasi yang sesuai harus disajikan di `https://app.example.com/.well-known/assetlinks.json` dengan content type `application/json` dan tanpa redirect.

```json
[
  {
    "relation": ["delegate_permission/common.handle_all_urls"],
    "target": {
      "namespace": "android_app",
      "package_name": "com.example.app",
      "sha256_cert_fingerprints": [
        "AA:BB:CC:DD:EE:FF:00:11:22:33:44:55:66:77:88:99:AA:BB:CC:DD:EE:FF:00:11:22:33:44:55:66:77:88:99"
      ]
    }
  }
]
```

Sertakan fingerprint dari setiap kunci penandatanganan yang mengirim build — kunci upload *dan* kunci Play App Signing. Fingerprint Play yang hilang adalah penyebab paling sering App Links terverifikasi di debug namun gagal di produksi.

### Konfigurasi iOS Universal Links

Dua berkas diperlukan: entitlement associated-domains dan berkas AASA di domain.

```text
# ios/Runner/Runner.entitlements
com.apple.developer.associated-domains
    applinks:app.example.com
```

```json
{
  "applinks": {
    "details": [
      {
        "appIDs": ["ABCDE12345.com.example.app"],
        "components": [
          { "/": "/orders/*", "comment": "Detail pesanan" },
          { "/": "/products/*", "comment": "Detail produk" },
          { "/": "/invites/*", "comment": "Penerimaan undangan" },
          { "/": "/", "exclude": true, "comment": "Beranda tetap di web" }
        ]
      }
    ]
  }
}
```

Sajikan berkas AASA di `https://app.example.com/.well-known/apple-app-site-association` dengan content type `application/json` dan tanpa ekstensi `.json`. Berbeda dengan Android, iOS melakukan cache berkas ini secara agresif — setelah mengubahnya, hapus aplikasi dari perangkat dan pasang ulang, atau aturan lama akan tetap berlaku berjam-jam.

### Mendefinisikan Rute dengan go_router

Router adalah satu-satunya tempat string tautan berubah menjadi layar.

```dart
import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';

final router = GoRouter(
  initialLocation: '/',
  redirect: (context, state) {
    final session = SessionScope.of(context);
    final loggingIn = state.matchedLocation == '/login';
    final target = state.uri.toString();

    if (!session.isAuthenticated && !loggingIn && _isProtected(target)) {
      // Pertahankan tujuan, tetapi hanya sebagai path relatif.
      final returnTo = Uri.encodeComponent(
        state.uri.path + (state.uri.hasQuery ? '?${state.uri.query}' : ''),
      );
      return '/login?returnTo=$returnTo';
    }

    if (session.isAuthenticated && loggingIn) {
      return _safeReturnTo(state);
    }

    return null;
  },
  routes: [
    GoRoute(path: '/', builder: (_, __) => const HomeScreen()),
    GoRoute(path: '/login', builder: (context, state) => LoginScreen(
      returnTo: state.uri.queryParameters['returnTo'],
    )),
    GoRoute(
      path: '/orders/:id',
      builder: (context, state) => OrderDetailScreen(
        orderId: state.pathParameters['id']!,
        referral: state.uri.queryParameters['ref'],
      ),
    ),
    GoRoute(
      path: '/products/:sku',
      builder: (context, state) => ProductScreen(sku: state.pathParameters['sku']!),
    ),
  ],
);

bool _isProtected(String location) =>
    location.startsWith('/orders') || location.startsWith('/invites');

String _safeReturnTo(GoRouterState state) {
  final raw = state.uri.queryParameters['returnTo'];
  if (raw == null || raw.isEmpty) return '/';
  // Tolak URL absolut dan path protocol-relative untuk mencegah open redirect.
  if (raw.startsWith('http') || raw.startsWith('//')) return '/';
  return raw.startsWith('/') ? raw : '/$raw';
}
```

`_safeReturnTo` adalah batas keamanannya. Tanpa fungsi itu, `?returnTo=https://evil.example` menjadi primitif redirect yang dapat dipakai kampanye phishing terhadap pengguna Anda sendiri.

### Menangani Cold Start dan Warm Start di Satu Tempat

Daripada menyebar panggilan navigasi ke berbagai hook `initState`, alirkan semua tautan masuk melalui satu listener.

```dart
class DeepLinkHandler extends StatefulWidget {
  const DeepLinkHandler({super.key, required this.router, required this.child});

  final GoRouter router;
  final Widget child;

  @override
  State<DeepLinkHandler> createState() => _DeepLinkHandlerState();
}

class _DeepLinkHandlerState extends State<DeepLinkHandler>
    with WidgetsBindingObserver {
  String? _lastHandled;

  @override
  void initState() {
    super.initState();
    WidgetsBinding.instance.addObserver(this);
  }

  @override
  void didPushRouteInformation(RouteInformation routeInformation) {
    final location = routeInformation.uri.toString();
    if (location == _lastHandled) return; // Penjaga re-entrancy
    _lastHandled = location;
    widget.router.go(location);
  }

  @override
  void dispose() {
    WidgetsBinding.instance.removeObserver(this);
    super.dispose();
  }

  @override
  Widget build(BuildContext context) => widget.child;
}
```

Penjaga `_lastHandled` bukan sekadar lapisan pertahanan tambahan. Android mengirim ulang intent saat terjadi perubahan konfigurasi dan iOS dapat mengirim URL yang sama dua kali ketika scene tersambung kembali, sehingga navigasi ganda adalah perilaku default, bukan kasus tepi.

### Memverifikasi Tautan dari Command Line

Jangan pernah mengandalkan tap manual di browser sebagai satu-satunya pengujian. Jalankan langsung melalui platform.

```bash
# Android: pastikan domain berhasil diverifikasi
adb shell pm get-app-links com.example.app

# Android: simulasikan tautan yang mengarah ke host Anda
adb shell am start -a android.intent.action.VIEW \
  -d "https://app.example.com/orders/4821?ref=test" com.example.app

# Android: custom scheme mode debug untuk iterasi rute yang cepat
adb shell am start -a android.intent.action.VIEW \
  -d "exampleapp://open/orders/4821"

# iOS: buka Universal Link dari simulator
xcrun simctl openurl booted "https://app.example.com/orders/4821?ref=test"
```

`pm get-app-links` mencetak status verifikasi per domain. `verified` adalah satu-satunya nilai yang dapat diterima pada build rilis; `none` atau `legacy_failure` berarti fingerprint atau penyajian berkasnya salah, dan tidak ada jumlah debugging Dart yang akan menolong sampai itu diperbaiki.

## Insight Penting

- Deep linking adalah masalah kepemilikan domain, bukan masalah navigasi. Bila berkas asosiasi salah, kode routing tidak relevan.
- Sajikan berkas asosiasi dari hostname persis yang Anda tautkan. Redirect dari `www` ke apex, atau dari `http` ke `https`, tidak diikuti saat verifikasi.
- Pertahankan custom scheme khusus debug. Ini memisahkan pengembangan rute dari penerbitan berkas asosiasi dan memungkinkan iterasi dalam hitungan detik alih-alih instalasi ulang.
- Bawa tujuan melewati autentikasi hanya sebagai path relatif, dan validasi terhadap allowlist. Perlakukan `returnTo` sebagai input yang tidak tepercaya.
- Lindungi dari navigasi ganda secara eksplisit. Intent warm start dapat berulang, dan navigasi ganda yang dihasilkan bersifat intermiten serta sulit direproduksi.
- Perkirakan perilaku fallback yang berbeda antar platform. App Links yang tidak terverifikasi membuka browser; Universal Links yang tidak terverifikasi masih dapat ditawarkan ke pengguna atau diam-diam membuka Safari.
- Berkas asosiasi di-cache oleh OS. Setelah mengubahnya, hapus dan pasang ulang aplikasi sebelum menyimpulkan perubahan tidak berhasil, dan bersihkan cache CDN di depan `.well-known`.
- Catat rute hasil resolve bersama URL pemicu selama pengembangan. Ketika pengguna melaporkan "tautannya tidak berfungsi", satu baris log itu memberi tahu Anda tahap mana dari lima tahap yang gagal.

## Langkah Berikutnya

- Tambahkan plumbing atribusi agar parameter `ref` dan `utm_*` sampai ke pipeline analitik tanpa bocor ke penanganan rute.
- Bangun alur deferred deep link untuk celah instalasi, dan ujilah terhadap build store alih-alih build debug.
- Perluas tabel rute yang sama untuk menangani payload push notification sehingga notifikasi dan tautan bertemu di satu titik masuk navigasi.
- Baca panduan lokalisasi Flutter sebelum merilis tautan dengan prefiks locale, karena `/en/orders/1` dan `/orders/1` perlu penanganan konsisten di lapisan redirect.
- Untuk peta jalan yang lebih luas yang menempatkan deep linking bersama release engineering, dukungan offline, dan observability, lihat silabus production engineering Flutter.

## Kesimpulan

Deep link berfungsi ketika empat hal benar sekaligus: domain menyajikan berkas asosiasi yang valid, aplikasi mendeklarasikan intent filter dan entitlement yang cocok, router memetakan path stabil ke layar, dan autentikasi mempertahankan tujuan. Masing-masing berada di lapisan berbeda, itulah sebabnya bug tautan sering salah didiagnosis.

Bangun alurnya dalam urutan ini — berkas asosiasi lebih dahulu, diverifikasi di perangkat dengan `pm get-app-links` dan `simctl openurl`, lalu routing, lalu guard. Ketika status verifikasi sudah `verified` dan router mencatat satu navigasi per tap, sisa perilakunya mengikuti secara terprediksi.
