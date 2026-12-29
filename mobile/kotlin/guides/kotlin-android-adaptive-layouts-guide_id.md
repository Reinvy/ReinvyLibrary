---
title: "Panduan Layout Adaptif Android dengan Kotlin untuk Berbagai Faktor Bentuk"
description: "Panduan produksi untuk layout adaptif Android dengan Kotlin dan Jetpack Compose — window size class, canonical layout, NavigationSuiteScaffold, panel list-detail, postur foldable, penanganan inset, dan pengujian breakpoint."
category: "mobile"
technology: "kotlin"
difficulty: "advanced"
type: "guide"
locale: "id"
---

# Panduan Layout Adaptif Android dengan Kotlin untuk Berbagai Faktor Bentuk

## Pendahuluan

Layout yang terlihat sempurna di ponsel 6,1 inci akan menjadi layout ponsel yang diregangkan di tablet, strip berletterbox di layar dalam foldable, dan daftar satu kolom dengan 2000dp ruang kosong di jendela desktop. Android sudah lama bukan platform ponsel saja: APK yang sama berjalan di ponsel, foldable book-style, foldable clamshell, tablet, Chromebook, desktop Samsung DeX, layar Android Automotive, dan dalam mode multi-window freeform di mana pengguna bisa menyeret jendela aplikasi ke lebar berapa pun.

Ini bukan masalah kosmetik. Layout yang mengasumsikan satu kolom lebar membuat konten tidak terbaca pada 1000dp, `bottomBar` yang di-hardcode menempatkan navigasi di sisi yang berlawanan dari jempol pengguna tablet, dan layar yang menyimpan state di composable alih-alih ViewModel kehilangan semuanya begitu foldable dibuka. Sistem juga akan memberi letterbox pada aplikasi Anda (kata yang terdengar ramah untuk "menggambar bar hitam di sekeliling UI ponsel") jika aplikasi menolak berubah ukuran.

Model mental yang memperbaiki semua ini adalah berhenti berpikir dalam kategori perangkat dan mulai berpikir dalam **ukuran jendela**. Aplikasi Anda tidak tahu apakah ia berjalan di "tablet"; ia tahu seberapa lebar dan tinggi jendelanya saat ini, dan jendela itu berubah selama sesi — rotasi, membuka lipatan, masuk split-screen, menyeret tepi jendela desktop. Desain adaptif adalah praktik menulis keputusan layout sebagai fungsi dari jendela yang terukur tersebut.

```text
┌────────────────────────────────────────────────────────────────┐
│  Kelas lebar jendela       Konsekuensi layout                  │
├────────────────────────────────────────────────────────────────┤
│  compact   (< 600dp)   →  bottom NavigationBar, 1 panel        │
│  medium    (600–839dp) →  NavigationRail, panel kedua opsional │
│  expanded  (≥ 840dp)   →  NavigationDrawer, list + detail      │
└────────────────────────────────────────────────────────────────┘
```

Jetpack Compose membuat layout adaptif bisa dikelola karena layout memang sudah merupakan fungsi murni dari state: ketika jendela berubah ukuran, komposisi diukur ulang dan Anda hanya perlu memutuskan apa yang dirender untuk ukuran baru. Panduan ini membahas keputusan yang penting di produksi — dari mana membaca ukuran jendela, canonical layout mana yang dipakai alih-alih mengarang sendiri, cara menukar shell navigasi tanpa membangun ulang layar, cara mengamati postur engsel foldable, cara mempertahankan state antar perubahan konfigurasi, dan cara menguji setiap breakpoint di CI alih-alih mempercayai satu emulator.

## Praktik Terbaik

### 1. Rancang Terhadap Window Size Class, Bukan Kategori Perangkat

Pemeriksaan tipe perangkat (`isTablet()`, `smallestWidthDp >= 600`, "kalau ini foldable") cepat menua dan rusak begitu faktor bentuk baru muncul. Window size class — `compact`, `medium`, `expanded` pada lebar, dan tiga kelas yang sama pada tinggi — adalah kosakata yang stabil. Kelas ini diturunkan dari dp jendela yang terukur, bukan dari perangkat keras, sehingga ponsel dalam split-screen dengan benar melaporkan `compact` dan tablet dalam mode landscape dengan benar melaporkan `expanded`.

Gunakan kelas lebar untuk keputusan navigasi dan panel, kelas tinggi untuk seberapa banyak konten vertikal yang terlihat (ponsel landscape punya lebar `expanded` dan tinggi `compact` — kasus yang merusak layout apa pun yang mengasumsikan "lebar berarti banyak ruang"). Ada dua API yang dipakai aktif: `androidx.compose.material3.windowsizeclass.calculateWindowSizeClass(activity)` (stabil, Material 3) dan `currentWindowAdaptiveInfo().windowSizeClass` dari `androidx.compose.material3.adaptive:adaptive`, yang mengembalikan `androidx.window.core.layout.WindowSizeClass` yang lebih baru dengan helper seperti `isWidthAtLeastBreakpoint(840)`. Pilih satu untuk seluruh aplikasi; jangan mencampur kedua idiom di graf layar yang sama.

Hindari angka ajaib yang tersebar di banyak composable. Pusatkan breakpoint di balik pemetaan kecil (`WidthSizeClass → kebijakan layout`) supaya kelas `extraLarge` di masa depan atau breakpoint produk 1200dp cukup diubah di satu file.

### 2. Perlakukan Setiap Perubahan Konfigurasi sebagai Resize, Bukan Rotasi

Rotasi hanyalah satu penyebab perubahan konfigurasi; membuka foldable, mengubah ukuran jendela desktop, masuk split-screen, mengubah skala font, berganti dark mode, dan memindahkan jendela ke monitor eksternal adalah penyebab lain. Kode yang ditulis sebagai "if orientation == landscape" salah pada foldable yang terbuka menjadi landscape tanpa activity pernah berotasi, dan salah pada jendela freeform di mana orientasi tidak pernah berubah sama sekali.

Framing yang benar: konfigurasi berubah, maka jendela berubah bentuk, maka hitung ulang keputusan berbasis pengukuran dan render ulang. Di Compose itu berarti membaca size class dari state holder yang diperbarui sistem, dan membiarkan layout menjadi fungsi murni darinya. Jangan pernah menyimpan keputusan ukuran di blok `remember {}` yang bertahan melewati komposisi ulang tanpa key, dan jangan pernah menyimpan size class atau pengukuran piksel di ViewModel — itu milik konfigurasi, bukan milik state bisnis.

### 3. Gunakan Canonical Layout Sebelum yang Kustom

Canonical layout Android — **list-detail**, **supporting pane**, dan **feed** — mencakup sebagian besar layar. List-detail adalah daftar di sebelah konten item yang dipilih; supporting pane menjaga tugas utama tetap terlihat sementara panel konteks sekunder (komentar, detail, filter) berada di sampingnya; feed adalah grid atau kolom kartu yang bisa ditata ulang. Pengguna sudah mengharapkan pola ini, dan pustaka Material 3 adaptive mengimplementasikannya dengan ukuran panel, penanganan back, dan perluasan panel yang benar.

Layout "dua kolom kalau lebar" yang dikustom mudah ditulis dan mahal untuk dirawat: biasanya melewatkan predictive back dari panel detail, animasi antar state panel, dan urutan fokus aksesibilitas. Mulailah dengan `ListDetailPaneScaffold` atau `SupportingPaneScaffold` dan tulis layout khusus hanya ketika canonical layout terbukti tidak bisa mengekspresikan layar tersebut.

### 4. Simpan State UI di ViewModel Supaya Resize Gratis

Bug layout adaptif termurah untuk ditemui adalah kehilangan state. Foldable dibuka → activity dibuat ulang → posisi gulir, tab terpilih, dan separuh input form menghilang. Perbaikannya bukan `android:configChanges`; itu model state standar: state yang terlihat pengguna di `ViewModel` (bertahan melewati perubahan konfigurasi), state tampilan sementara di `rememberSaveable` (bertahan melewati pembuatan ulang), dan hanya state animasi yang benar-benar sekali pakai di `remember` biasa.

`rememberSaveable` penting untuk hal seperti indeks gulir atau input yang baru terisi sebagian, dan `SavedStateHandle` di ViewModel menangani process death. `LazyListState` bawaan Compose sudah menyertakan `Saver`, jadi `rememberSaveable { LazyListState() }` menjaga posisi gulir melewati rotasi secara gratis. Jika sebuah layar meledak saat pengguna membuka lipatan perangkat, hampir selalu ini bagian yang hilang.

### 5. Tukar Shell Navigasi dengan NavigationSuiteScaffold

`NavigationSuiteScaffold` adalah composable dengan nilai tertinggi dalam migrasi adaptif. Ia membaca window size class dan merender `NavigationBar` bawah pada compact, `NavigationRail` pada medium, dan `NavigationDrawer` permanen pada expanded — dari satu daftar item tujuan, tanpa percabangan di kode layar dan tanpa duplikasi layout per ukuran.

Syarat kritisnya adalah daftar tujuan didefinisikan sekali, dari sealed class atau enum dengan ikon dan resource label, dan shell di atasnya tidak membuat ulang NavHost ketika jenis shell berubah. State tujuan hidup di `NavController` (atau state holder navigasi Anda), yang di-remember di atas shell, sehingga mengubah ukuran saat bernavigasi menempatkan pengguna tepat di posisi yang sama.

### 6. Gunakan Grid Adaptif alih-alih Jumlah Kolom yang Di-hardcode

`LazyVerticalGrid(columns = GridCells.Fixed(2))` adalah keputusan khusus ponsel yang tertanam di dalam feed. Pada jendela expanded dua kartu selebar 400dp terlihat tidak masuk akal; pada jendela split-screen 320dp keduanya terpotong. `GridCells.Adaptive(minSize = 180.dp)` mengekspresikan maksudnya saja — "kartu minimal 180dp, muat sebanyak yang jendela izinkan" — dan grid menghitung ulang kolom pada setiap resize tanpa satu pun percabangan di kode Anda.

Ide yang sama berlaku untuk jarak dan margin: turunkan padding horizontal dari size class (16dp compact, 24dp medium, 24dp plus kolom konten terpusat pada expanded) alih-alih meng-hardcode, dan batasi area konten supaya panjang baris tetap nyaman dibaca.

### 7. Amati Postur Lipatan dan Geometri Engsel Secara Eksplisit

Layar dalam foldable bukan sekadar persegi panjang yang lebih besar. Ketika setengah terbuka, perangkat mengekspos `FoldingFeature` dengan `state` (`FLAT` atau `HALF_OPENED`), `orientation` (`VERTICAL` untuk lipatan buku, `HORIZONTAL` untuk clamshell tabletop), flag `isSeparating`, dan `occlusionType` (`NONE` atau `FULL`). Mengabaikannya menempatkan tombol di bawah engsel dan memotong paragraf di lipatan.

Ada dua postur yang paling penting. **Tabletop** (horizontal, setengah terbuka) berarti separuh atas bisa memuat konten dan separuh bawah menjadi permukaan kontrol — pemutar video di atas, kontrol scrub di bawah. **Book** (vertikal, setengah terbuka) berarti dua panel logis yang menghormati lipatan. Ketika `isSeparating` benar, perlakukan engsel sebagai batas keras dengan margin (biasanya 16dp) alih-alih meletakkan konten melintasinya; ketika `occlusionType == FULL`, engsel benar-benar menyembunyikan piksel, jadi tidak boleh ada apa pun di sana.

Sama pentingnya: jangan merancang "UI foldable" terpisah. Terlipat dan terbuka hanyalah jendela compact dan expanded. Penanganan postur adalah *tambahan* pada layout size class, diterapkan hanya bila geometri lipatan mengubah apa yang bisa dilihat manusia — itulah pembeda antara aplikasi yang sadar foldable dan aplikasi yang hanya berubah ukuran.

### 8. Batasi Lebar Bacaan dan Tangani Inset pada Jendela Besar

Pada jendela expanded, teks isi yang selebar penuh dengan 32sp tidak terbaca — mata kehilangan arah kembali ke baris berikutnya. Batasi kolom konten utama dengan `Modifier.widthIn(max = 840.dp)` dan pusatkan, sementara latar dan shell navigasi tetap edge-to-edge. Daftar bisa memakai grid multikolom di sini; teks panjang, form, dan dialog tidak boleh melebihi ukuran baris sekitar 640–840dp.

Inset tidak lagi sepele dalam mode multi-window dan desktop. Posisi status bar, gesture bar, dan taskbar berubah bersama jendela, dan `statusBarsPadding()` yang di-hardcode salah begitu aplikasi diberi letterbox atau ditempatkan di jendela desktop dengan taskbar di bawah. Gunakan `WindowInsets.safeDrawing` melalui `Scaffold(contentWindowInsets = ...)` atau `Modifier.windowInsetsPadding(WindowInsets.safeDrawing)`, dan konsumsi inset secara eksplisit untuk konten edge-to-edge supaya kode yang sama benar di ponsel, tablet dengan taskbar, dan jendela desktop yang bisa diubah ukurannya.

### 9. Deklarasikan Resizability dan Hapus Kunci Orientasi

Manifest adalah tempat layout adaptif dimenangkan atau dikalahkan. `android:resizeableActivity="true"` (default untuk `targetSdkVersion` 24+, tetapi menyatakannya lebih jelas) memungkinkan multi-window dan resize desktop; `android:screenOrientation="portrait"` pada activity diam-diam menolak perilaku adaptif dan mengundang letterbox di layar besar dan ChromeOS. Hapus kunci-kunci itu dan hapus entri `android:configChanges` untuk ukuran dan orientasi kecuali Anda benar-benar menangani konfigurasi baru sendiri — di Compose Anda hampir tidak pernah memerlukannya, karena komposisi ulang adalah penanganannya.

Untuk kamera, media, dan game di mana orientasi tetap memang kebutuhan produk, terapkan pada activity spesifik itu dan dokumentasikan alasannya; kunci portrait global adalah pernyataan bahwa aplikasi ini khusus ponsel.

### 10. Verifikasi Setiap Breakpoint di Pengujian, Bukan Hanya di Emulator

Kode adaptif gagal di *batas* — 599dp, 600dp, 839dp, 840dp — dan tidak ada orang yang menyeret jendela emulator resizable tepat ke 839dp secara manual. Pratinjau Compose (`@Preview(device = Devices.TABLET)`, `Devices.FOLDABLE`, `Devices.DESKTOP`, ditambah `widthDp`/`heightDp` eksplisit) membuat Anda melihat setiap ukuran kanonik saat mengedit, dan Gradle Managed Devices membuat CI menjalankan pengujian instrumentasi pada image ponsel, foldable, dan tablet per pull request.

Uji perilakunya, bukan pikselnya: bar bawah ada pada compact dan rail ada pada medium, panel detail terlihat pada expanded, state bertahan melewati perubahan ukuran. Screenshot test layak ditambahkan untuk tiga lebar kanonik setelah layout stabil, tetapi asersi breakpoint-lah yang menangkap regresi yang benar-benar terkirim ke produksi.

## Langkah Implementasi

### Langkah 1: Hapus Kunci Manifest yang Khusus Ponsel

Buka setiap `<activity>` di `AndroidManifest.xml`. Hapus `android:screenOrientation`, hapus `android:resizeableActivity="false"` bila ada, dan hapus entri ukuran/orientasi dari `android:configChanges`. Jika sebuah layar sebelumnya mengandalkan `configChanges` agar state tidak hilang, perbaiki itu dengan ViewModel pada Langkah 9, bukan dengan mempertahankan kunci.

```xml
<!-- Sebelum: menolak semua perilaku adaptif -->
<activity
    android:name=".MainActivity"
    android:exported="true"
    android:screenOrientation="portrait"
    android:configChanges="orientation|screenSize|screenLayout" />

<!-- Sesudah: resizable, state ditangani ViewModel/rememberSaveable -->
<activity
    android:name=".MainActivity"
    android:exported="true"
    android:resizeableActivity="true" />
```

### Langkah 2: Tambahkan Dependensi Adaptif

Tambahkan artefak window size class plus kumpulan Material 3 adaptive. Jaga versi tetap selaras melalui Compose BOM bila sudah dipakai, dan hindari menarik `material3-window-size-class` lama sekaligus artefak `adaptive` yang lebih baru di kode baru — pilih `adaptive` untuk layar baru.

```kotlin
// app/build.gradle.kts
dependencies {
    implementation("androidx.window:window:1.3.0")
    implementation("androidx.compose.material3.adaptive:adaptive:1.0.0")
    implementation("androidx.compose.material3.adaptive:adaptive-layout:1.0.0")
    implementation("androidx.compose.material3.adaptive:adaptive-navigation:1.0.0")
}
```

### Langkah 3: Hitung Window Size Class Sekali di Root

Baca size class satu kali per activity dan teruskan ke bawah, alih-alih memanggil perhitungannya di setiap composable daun. Ini membuat keputusan layout bisa diuji: pratinjau atau pengujian bisa menyuntikkan `WindowAdaptiveInfo` langsung.

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            val adaptiveInfo = currentWindowAdaptiveInfo()
            ReinvyTheme {
                ReinvyApp(adaptiveInfo = adaptiveInfo)
            }
        }
    }
}

@Composable
fun ReinvyApp(adaptiveInfo: WindowAdaptiveInfo) {
    val widthClass = adaptiveInfo.windowSizeClass.windowWidthSizeClass
    val isExpanded = adaptiveInfo.windowSizeClass.isWidthAtLeastBreakpoint(840)
    // ... layout dikendalikan widthClass / isExpanded
}
```

`currentWindowAdaptiveInfo()` masih eksperimental pada versi 1.0; anotasi call site dengan `@OptIn(ExperimentalMaterial3AdaptiveApi::class)` dan biarkan anotasinya berada di satu file root, bukan di setiap layar.

### Langkah 4: Kendalikan Shell Navigasi dari Size Class

Ganti `Scaffold(bottomBar = { ... })` buatan sendiri dengan `NavigationSuiteScaffold`. Definisikan tujuan sekali, lalu biarkan suite memilih bar, rail, atau drawer untuk jendela saat ini.

```kotlin
enum class TopLevelDestination(
    val route: String,
    val icon: ImageVector,
    val labelRes: Int,
) {
    Dashboard("dashboard", Icons.Outlined.Home, R.string.nav_dashboard),
    Library("library", Icons.Outlined.Bookmarks, R.string.nav_library),
    Settings("settings", Icons.Outlined.Settings, R.string.nav_settings),
}

@Composable
fun ReinvyShell(navController: NavHostController) {
    val backStackEntry by navController.currentBackStackEntryAsState()
    val currentRoute = backStackEntry?.destination?.route

    NavigationSuiteScaffold(
        navigationSuiteItems = {
            TopLevelDestination.entries.forEach { dest ->
                item(
                    selected = currentRoute == dest.route,
                    onClick = {
                        navController.navigate(dest.route) {
                            popUpTo(navController.graph.findStartDestination().id) {
                                saveState = true
                            }
                            launchSingleTop = true
                            restoreState = true
                        }
                    },
                    icon = { Icon(dest.icon, contentDescription = null) },
                    label = { Text(stringResource(dest.labelRes)) },
                )
            }
        },
    ) {
        NavHost(navController, startDestination = TopLevelDestination.Dashboard.route) {
            composable(TopLevelDestination.Dashboard.route) { DashboardScreen() }
            composable(TopLevelDestination.Library.route) { LibraryScreen() }
            composable(TopLevelDestination.Settings.route) { SettingsScreen() }
        }
    }
}
```

Tambahkan `LayoutType.BottomBar` pada compact, `LayoutType.NavigationRail` pada medium, dan `LayoutType.NavigationDrawer` pada expanded hanya bila Anda perlu menimpa pemetaan default — pemetaan default sudah mengikuti panduan Material.

### Langkah 5: Bangun Canonical Layout List-Detail

Untuk fitur apa pun berpola "daftar plus detail", gunakan `ListDetailPaneScaffold` beserta navigatornya, yang memiliki visibilitas panel, penanganan back, dan transisi antara mode satu panel dan dua panel.

```kotlin
@OptIn(ExperimentalMaterial3AdaptiveApi::class)
@Composable
fun InboxScreen(messages: List<Message>, onOpenMessage: (Message) -> Unit) {
    val navigator = rememberListDetailPaneScaffoldNavigator<Long>()
    val scope = rememberCoroutineScope()

    ListDetailPaneScaffold(
        directive = navigator.scaffoldDirective,
        value = navigator.scaffoldValue,
        listPane = {
            AnimatedPane {
                MessageList(
                    messages = messages,
                    onMessageClick = { message ->
                        onOpenMessage(message)
                        scope.launch { navigator.navigateToDetail(message.id) }
                    },
                )
            }
        },
        detailPane = {
            AnimatedPane {
                val selectedId = navigator.currentDestination?.contentKey
                if (selectedId != null) {
                    MessageDetail(id = selectedId)
                } else {
                    EmptyDetailPlaceholder()
                }
            }
        },
    )
}
```

Pada jendela compact scaffold menampilkan satu panel sekaligus dan gesture back sistem kembali ke daftar; pada jendela expanded kedua panel terlihat dan pilihan di daftar memperbarui detail di tempat. Perilaku itulah alasan memakai scaffold alih-alih `if (isExpanded) Row(...) else List(...)` manual.

### Langkah 6: Buat Grid dan Feed Adaptif

Ubah setiap grid berkolom tetap menjadi `GridCells.Adaptive`, dan turunkan padding halaman dari kelas lebar agar kartu punya ruang napas pada jendela besar.

```kotlin
@Composable
fun LibraryGrid(items: List<LibraryItem>, widthClass: WindowWidthSizeClass) {
    val horizontalPadding = when (widthClass) {
        WindowWidthSizeClass.Expanded -> 24.dp
        WindowWidthSizeClass.Medium -> 24.dp
        else -> 16.dp
    }

    LazyVerticalGrid(
        columns = GridCells.Adaptive(minSize = 180.dp),
        contentPadding = PaddingValues(horizontal = horizontalPadding, vertical = 16.dp),
        horizontalArrangement = Arrangement.spacedBy(12.dp),
        verticalArrangement = Arrangement.spacedBy(12.dp),
    ) {
        items(items, key = { it.id }) { item ->
            LibraryCard(item)
        }
    }
}
```

Jika sebuah feed harus membatasi lebar kartu maksimum pada jendela yang sangat besar, batasi dengan kontainer `widthIn(max = ...)` yang terpusat alih-alih kembali ke jumlah kolom tetap.

### Langkah 7: Batasi Lebar Konten untuk Layar Teks Panjang

Bungkus permukaan bacaan — halaman detail, form, pengaturan — dalam kontainer terpusat dengan lebar terbatas supaya ukuran baris tetap nyaman dibaca sementara shell tetap edge-to-edge.

```kotlin
@Composable
fun DetailContent(message: Message) {
    Box(
        modifier = Modifier
            .fillMaxSize()
            .windowInsetsPadding(WindowInsets.safeDrawing),
        contentAlignment = Alignment.TopCenter,
    ) {
        Column(
            modifier = Modifier
                .widthIn(max = 840.dp)
                .fillMaxWidth()
                .padding(horizontal = 24.dp, vertical = 16.dp),
        ) {
            Text(text = message.title, style = MaterialTheme.typography.headlineMedium)
            Spacer(Modifier.height(12.dp))
            Text(text = message.body, style = MaterialTheme.typography.bodyLarge)
        }
    }
}
```

### Langkah 8: Baca Folding Feature untuk UI yang Sadar Postur

Kumpulkan info layout jendela dan bercabang hanya ketika geometri lipatan mengubah apa yang bisa dipakai: kontrol pemutaran mode tabletop, layout dua panel mode buku, dan konten apa pun yang akan melintasi engsel yang memisahkan.

```kotlin
class PlayerActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val tracker = WindowInfoTracker.getOrCreate(this)
        setContent {
            val layoutInfo by tracker.windowLayoutInfo(this)
                .collectAsStateWithLifecycle(initialValue = WindowLayoutInfo(emptyList()))
            val foldingFeature = layoutInfo.displayFeatures
                .filterIsInstance<FoldingFeature>()
                .firstOrNull { it.isSeparating }

            val isTabletop = foldingFeature?.state == FoldingFeature.State.HALF_OPENED &&
                foldingFeature.orientation == FoldingFeature.Orientation.HORIZONTAL

            if (isTabletop) {
                // video di atas lipatan, scrubber dan antrean di bawahnya
                Column(Modifier.fillMaxSize()) {
                    VideoSurface(Modifier.weight(1f).fillMaxWidth())
                    PlayerControls(Modifier.fillMaxWidth().padding(16.dp))
                }
            } else {
                PlayerContent()
            }
        }
    }
}
```

Jaga percabangannya dengan `isSeparating` supaya foldable datar dengan engsel yang tidak memisahkan (lipatan yang masih bisa dibaca mata) mempertahankan layout normal alih-alih memecahnya tanpa alasan.

### Langkah 9: Pertahankan State Melewati Resize

Audit setiap layar untuk state yang harus bertahan melewati perubahan konfigurasi. Angkat state itu ke ViewModel atau `rememberSaveable` yang didukung `Saver`; apa pun yang terikat pada geometri (nilai `dp`, size class) seharusnya dihitung ulang, bukan disimpan.

```kotlin
@Composable
fun InboxScreen(viewModel: InboxViewModel = hiltViewModel()) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    // Bertahan melewati rotasi dan membuka lipatan; posisi daftar dipulihkan Saver-nya.
    val listState = rememberSaveable(saver = LazyListState.Saver) { LazyListState() }

    MessageList(
        messages = uiState.messages,
        listState = listState,
        onMessageClick = viewModel::openMessage,
    )
}
```

Uji ini dengan sengaja: buka daftar, gulir ke tengah, buka lipatan perangkat (atau ubah ukuran emulator) dan pastikan offset gulir, tab terpilih, dan input yang diketik tetap ada.

### Langkah 10: Uji Breakpoint dengan Pratinjau dan Managed Device

Tambahkan pratinjau untuk lebar kanonik supaya pekerjaan layout terlihat saat mendesain, lalu biarkan CI menjalankan asersi yang sama pada faktor bentuk nyata.

```kotlin
@Preview(name = "Compact", widthDp = 360, heightDp = 800, showBackground = true)
@Preview(name = "Medium", device = Devices.TABLET, showBackground = true)
@Preview(name = "Expanded", device = Devices.DESKTOP, showBackground = true)
@Preview(name = "Foldable unfolded", device = Devices.FOLDABLE, showBackground = true)
@Composable
fun InboxScreenPreview() {
    ReinvyTheme { InboxScreen(messages = sampleMessages) }
}
```

```kotlin
// app/build.gradle.kts
android {
    testOptions {
        managedDevices {
            devices {
                create("pixelTabletApi34") {
                    device = "Pixel Tablet"
                    apiLevel = 34
                    systemImageSource = "aosp-atd"
                }
            }
        }
    }
}
```

```bash
./gradlew pixelTabletApi34DebugAndroidTest
```

Asersi yang layak ditulis: navigation suite merender bar pada compact, rail pada medium, dan drawer pada expanded; panel detail muncul ketika size class melewati batas expanded; state bertahan melewati `ActivityScenario.recreate()`.

## Kesimpulan

Pekerjaan layout adaptif sebagian besar soal menghapus asumsi yang di-hardcode: kunci di manifest, jumlah kolom tetap, padding seukuran ponsel, state di holder yang salah, dan percabangan "if orientation". Setelah semua itu hilang, layout menjadi apa yang memang diinginkan Compose — fungsi dari state terukur — dan layar yang sama melayani ponsel, foldable yang terbuka, tablet, dan jendela desktop yang bisa diubah ukurannya tanpa satu pun pemeriksaan perangkat.

Kerjakan langkah-langkahnya secara berurutan; manifest dan pembacaan size class di root membuka semua yang lain, dan canonical layout (navigation suite, list-detail, grid adaptif) mencakup mayoritas besar layar produksi. Setelah itu jaga kejujurannya dengan pratinjau pada tiga lebar kanonik dan satu run managed device per pull request, supaya regresi breakpoint gagal di CI alih-alih di perangkat lipat pengguna berikutnya.
