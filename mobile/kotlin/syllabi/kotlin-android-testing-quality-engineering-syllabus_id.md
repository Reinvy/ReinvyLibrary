---
title: "Silabus Rekayasa Pengujian dan Kualitas Android Kotlin"
description: "Kurikulum lanjutan 12 minggu tentang merekayasa keyakinan ke dalam aplikasi Android Kotlin — strategi pengujian dan testabilitas, unit test dengan JUnit 5 dan Kotest, test double dan fake, pengujian coroutine serta Flow, pengujian ViewModel dan lapisan data, pengujian UI Jetpack Compose, Robolectric dan Espresso, pengujian regresi screenshot, pemeriksaan performa dan aksesibilitas, analisis statis dengan detekt dan Konsist, serta gerbang kualitas CI."
category: "mobile"
technology: "kotlin"
difficulty: "advanced"
type: "syllabus"
locale: "id"
---

# Silabus Rekayasa Pengujian dan Kualitas Android Kotlin

## Ringkasan

Silabus lanjutan 12 minggu ini memperlakukan pengujian sebagai disiplin rekayasa untuk membangun keyakinan, bukan sebagai angka coverage yang dikejar. Cheatsheet Pengujian dan Mocking Kotlin menyediakan sintaksis masing-masing perkakas; kurikulum ini menyediakan pertimbangan untuk memutuskan perkakas mana, lapisan mana, dan pengujian mana yang layak ditulis. Materi bergerak dari strategi dan testabilitas melewati fondasi unit test di ekosistem Kotlin, lalu keluar melalui ViewModel dan lapisan data, pengujian UI Compose, Robolectric, pengujian terinstrumentasi Espresso, rangkaian regresi screenshot, pemeriksaan berbasis benchmark, analisis statis, hingga gerbang CI dan umpan balik produksi yang menjaga agar rangkaian pengujian tetap dapat dipercaya bertahun-tahun.

Setiap minggu memadukan prinsip dengan lab konkret menggunakan perkakas produksi: JUnit 5, Kotest, MockK, Turbine, API pengujian Compose, Robolectric, ActivityScenario, Espresso, Paparazzi dan Roborazzi, MigrationTestHelper milik Room, MockWebServer, Macrobenchmark, detekt, ktlint, Android Lint, Konsist, Kover, dan Pitest. Benang merahnya adalah desain berbasis perilaku dan anti-flakiness: pengujian hanya bernilai jika gagal karena alasan yang benar, gagal dengan cepat, dan menjelaskan penyebabnya. Kursus ini mengasumsikan peserta sudah membangun aplikasi Android dengan Kotlin, Compose, coroutine, dan Hilt, serta dapat membaca skrip build Gradle. Kursus ditutup dengan penugasan rekayasa kualitas pada aplikasi nyata: strategi, rangkaian pengujian yang terimplementasi di setiap lapisan, gerbang CI, dan cerita pengukuran tentang apakah investasinya terbukti berhasil.

## Kurikulum

### Minggu 1: Strategi Kualitas, Risiko, dan Mendesain untuk Testabilitas

- **Makna rekayasa kualitas di Android**: kurva biaya cacat, mengapa "menambah test" bukan sebuah strategi, dan perbedaan antara verifikasi (apakah memenuhi spesifikasi) dan validasi (apakah yang dibangun memang tepat)
- **Piramida pengujian untuk Android**: unit test JVM lokal di dasar, pengujian Robolectric dan integrasi di tengah, pengujian UI serta end-to-end terinstrumentasi di puncak; trade-off kecepatan dan fidelitas yang menentukan lapisan sebuah pemeriksaan
- **Apa yang diuji dan apa yang tidak**: perilaku ketimbang implementasi, asersi tautologis, menguji framework alih-alih kode sendiri, dan coverage sebagai peta celah bukan target yang harus dinaikkan
- **Prioritisasi berbasis risiko**: memetakan alur pengguna kritis (login, checkout, sinkronisasi, tap notifikasi) ke dampak kegagalan, serta membelanjakan anggaran pengujian di tempat bug paling merugikan
- **Testabilitas sebagai arsitektur**: seam injeksi konstruktor melalui Hilt, state hoisting, reducer state murni, adapter di sekitar tipe framework Android, serta `Clock` dan generator ID yang dapat diinjeksi agar waktu dan keacakan tetap terkendali
- **Taksonomi test double**: dummy, stub, spy, mock, dan fake — apa yang diverifikasi masing-masing, dan mengapa fake menjadi pilihan bawaan untuk kode milik sendiri sementara mock cocok untuk interaksi batas
- **Praktik**: Menulis strategi pengujian satu halaman untuk aplikasi contoh — peringkat risiko, penugasan lapisan per fitur, hal yang secara eksplisit tidak dicakup, dan lima pengujian pertama yang akan ditulis

### Minggu 2: Unit Testing Kotlin dengan JUnit 5 dan Kotest

- **JUnit 5 di JVM dan di Android**: mengaktifkan JUnit Platform di Gradle (`useJUnitPlatform()`), anotasi siklus hidup, pengelompokan `@Nested`, `@DisplayName`, assumption, serta mengapa JUnit 4 masih menjadi bawaan untuk pengujian terinstrumentasi
- **Asersi dan gaya spec Kotest**: matcher (`shouldBe`, `shouldContain`, `shouldThrow`), soft assertion, dan kapan FunSpec, StringSpec, atau BehaviorSpec paling jelas mengutarakan maksud
- **Penamaan dan struktur sebagai dokumentasi**: nama pengujian berupa kalimat perilaku, susunan given-when-then, satu alasan gagal per pengujian, dan menghindari logika di dalam pengujian
- **Pengujian parameter dan tabel**: `@ParameterizedTest` dengan `@ValueSource`, `@CsvSource`, dan `@MethodSource`; batas nilai serta kelas ekuivalensi untuk fungsi murni
- **Desain data uji**: test data builder dengan nilai bawaan yang masuk akal versus pabrik Object Mother, keacakan ber-seed, dan mengapa fixture yang bermutasi bersama menimbulkan kegagalan bergantung urutan
- **Asersi pengecualian dan kontrak**: `assertFailsWith`, asersi pesan dan cause, `assertEquals` dengan toleransi, serta matcher kustom yang menjelaskan keluaran kegagalan
- **Praktik**: Membangun modul pendukung pengujian yang dapat digunakan ulang berisi builder, matcher kustom, dan rangkaian parameter untuk fungsi harga atau validasi, lalu meninjau pengujian mana yang redundan

### Minggu 3: Test Double, MockK, dan Substitusi Dependensi

- **MockK secara mendalam**: mock strict versus relaxed, partial mock `spyk`, stubbing `every` dan `coEvery`, `answers`, penangkapan argumen `slot`, `verify` dengan jumlah dan urutan, serta `confirmVerified` untuk mendeteksi over-mocking
- **Jebakan static mocking**: `mockkStatic`, `mockkObject`, `mockkConstructor` beserta pembersihan `unmockk` yang diwajibkan, mengapa static mock bocor antar pengujian, dan mengapa antarmuka pembungkus tipis hampir selalu menjadi seam yang lebih baik
- **Fake sebagai kode kelas satu**: fake repository tulisan tangan, sumber data in-memory, clock dan generator ID palsu, ditambah contract test yang menjalankan rangkaian sama pada implementasi palsu maupun nyata
- **Masalah stub `android.jar`**: kegagalan "Method not mocked", mengapa `returnDefaultValues = true` menyembunyikan bug, dan bagaimana adapter menjauhkan panggilan framework dari unit test JVM
- **Seam pengujian Hilt**: penggantian modul `@TestInstallIn`, `@UninstallModules`, `@BindValue`, `HiltAndroidRule`, dan `HiltTestApplication` di bawah Robolectric; menjaga graf produksi dan graf uji tetap jujur secara struktural
- **Berbagi fixture antar source set**: source set `testFixtures` untuk modul library Android, menempatkan builder dan fake di satu tempat yang dikonsumsi `src/test` maupun `src/androidTest`
- **Praktik**: Mengganti mock MockK di pengujian ViewModel yang ada dengan fake tulisan tangan, mengukur perubahan keterbacaan dan waktu eksekusi, lalu menambahkan contract test yang memastikan repository palsu dan nyata berperilaku identik

### Minggu 4: Pengujian Coroutines, Flow, dan Kode Bergantung Waktu

- **Blok bangunan pengujian coroutine**: `runTest`, `StandardTestDispatcher` versus `UnconfinedTestDispatcher`, `TestScope`, `backgroundScope`, `TestCoroutineScheduler` di belakangnya, serta `advanceUntilIdle`, `advanceTimeBy`, dan `runCurrent`
- **Dispatcher Main**: `Dispatchers.setMain` dengan extension atau rule JUnit 5, mengatur ulang di teardown, dan mengapa kelas produksi sebaiknya menerima dispatcher sebagai parameter konstruktor alih-alih mengandalkan `Dispatchers.IO`
- **Waktu virtual dan timeout**: melewati `delay` tanpa tidur, memverifikasi perilaku `withTimeout`, dan menjauhkan waktu dinding nyata dari setiap pengujian
- **Menguji Flow dengan Turbine**: `awaitItem`, `awaitComplete`, `awaitError`, `expectNoEvents`, `cancelAndIgnoreRemainingEvents`, serta mengumpulkan di `backgroundScope` untuk hot flow
- **Semantik StateFlow dan SharedFlow**: konflasi, replay cache, timeout `SharingStarted.WhileSubscribed`, dan pengujian logika penekanan duplikat serta pemulihan state
- **API berbasis callback dan operator**: `callbackFlow` dengan `awaitClose`, buffering channel pada `callbackFlow`, dan pengujian deterministik untuk `debounce`, `retryWhen`, `flatMapLatest`, serta `combine`
- **Waktu sebagai dependensi**: injeksi `java.time.Clock` atau `kotlinx-datetime`, pengujian kedaluwarsa cache dan jadwal refresh token, serta fake scheduler untuk pekerjaan berkala
- **Praktik**: Menulis rangkaian pengujian deterministik untuk ViewModel pencarian ber-debounce yang mencakup loading, sukses, kosong, error, dan pembatalan saat kueri baru masuk, tanpa penundaan nyata

### Minggu 5: ViewModel, State UI, dan Pengujian Lapisan Data

- **Menguji state UI sebagai data**: asersi emisi StateFlow, salinan state immutable, pengujian reducer atau state holder murni, dan memisahkan event sekali jalan dari state yang persisten
- **SavedStateHandle dan kematian proses**: pengujian pemulihan melalui fixture `SavedStateHandle`, memverifikasi argumen dibaca secara defensif, dan menyimulasikan pembuatan ulang proses
- **Repository dan lapisan data lokal**: basis data in-memory Room, sumber remote palsu, logika cache-first dan offline-first, serta memverifikasi urutan baca lokal versus remote
- **Paging 3 dalam pengujian**: menguji `PagingSource` dengan `TestPager` dan `AsyncPagingDataDiffer`, mencakup error pemuatan, refresh versus append, dan invalidasi remote mediator
- **Pemetaan error antar lapisan**: pengujian pemetaan `Result` domain atau error sealed, kegagalan HTTP dan IO menjadi state yang terlihat pengguna, serta perilaku Retry-After dan backoff tanpa panggilan jaringan nyata
- **Contract test untuk antarmuka**: satu rangkaian bersama yang harus dilewati implementasi palsu maupun produksi, agar test double tidak melenceng dari kenyataan
- **Praktik**: Membangun rangkaian pengujian ViewModel lengkap untuk fitur pencarian dan paginasi — pemuatan awal, pengetikan, append halaman, retry error, dan pemulihan saved state — seluruhnya terhubung melalui fake

### Minggu 6: Pengujian UI Jetpack Compose

- **Persiapan pengujian Compose**: `createComposeRule` versus `createAndroidComposeRule`, dependensi manifes pengujian, dan apa yang selayaknya diuji di pengujian Compose versus pengujian ViewModel
- **Pohon semantik**: `onNodeWithText`, `onNodeWithTag`, `hasText`, `hasClickAction`, penggabungan versus `useUnmergedTree`, dan memperlakukan semantik sebagai kontrak aksesibilitas publik sebuah composable
- **Aksi dan asersi**: `performClick`, `performTextInput`, `performKeyInput`, `performScrollToNode` pada lazy list, `assertIsDisplayed`, `assertIsEnabled`, dan API gestur
- **Sinkronisasi dan jam pengujian**: idling otomatis, `mainClock.autoAdvance = false` dengan `advanceTimeBy`, timeout `waitUntil`, serta pengujian animasi tak berujung, placeholder shimmer, dan indikator progres
- **Navigasi dan injeksi state**: menguji navigasi dengan `TestNavHostController`, dan mendesain composable yang menerima state serta lambda biasa agar pengujian UI tidak memerlukan Hilt atau ViewModel hidup
- **Test tag dan stabilitas**: kapan test tag dibenarkan dibanding teks yang terlihat, menjaga tag stabil melewati refaktor, dan menghindari asersi terhadap pohon layout internal
- **Praktik**: Menulis pengujian Compose untuk layar formulir — error validasi muncul, tombol kirim nonaktif saat loading, sukses berpindah layar, dan animasi lambat tidak membuat pengujian menggantung

### Minggu 7: Robolectric, Pengujian Terinstrumentasi, dan Espresso

- **Cara kerja Robolectric**: menjalankan framework Android di JVM, `@Config` untuk level SDK dan manifes, mode looper, shadow seperti `ShadowToast` dan `Shadows.shadowOf`, serta mode grafis native
- **Keunggulan Robolectric**: Activity dan fragment, resolusi resource dan tema, perilaku `Context`, `SavedStateHandle`, basis data in-memory Room, dan pengujian Compose tanpa emulator
- **Fondasi pengujian terinstrumentasi**: `AndroidJUnit4`, `ActivityScenario` dan `FragmentScenario`, konteks instrumentasi, pembersihan `@Before` dan `@After`, serta pengujian Hilt terinstrumentasi dengan `HiltAndroidRule`
- **Espresso untuk UI sistem View**: `onView` dan `onData`, matcher, aksi, asersi, idling resource untuk pekerjaan asinkron, dan aksi RecyclerView
- **Matriks perangkat**: Gradle Managed Devices, memilih level API dan ABI, sharding dan orchestrator pengujian untuk isolasi, serta menangani flakiness emulator di CI
- **Memilih lapisan yang tepat**: matriks keputusan yang membandingkan unit test JVM, Robolectric, dan pengujian terinstrumentasi pada kecepatan, fidelitas, dan kemudahan debug, serta kebiasaan menulis pengujian terkecil yang mampu menangkap bug
- **Praktik**: Mengambil satu pengujian layar terinstrumentasi yang lambat, memindahkan asersi bisnisnya ke unit test JVM, mengonversi asersi UI yang tersisa ke Robolectric bila setara, dan mendokumentasikan apa yang masih memerlukan perangkat nyata

### Minggu 8: Pengujian Screenshot dan Regresi Visual

- **Mengapa pengujian semantik melewatkan bug visual**: terpotong, tumpang tindih, kontras tema, luapan font scale, dan regresi layout yang tetap lolos semua asersi
- **Lanskap perkakas screenshot**: Paparazzi di JVM dengan layoutlib, Roborazzi dengan grafis native Robolectric, plugin Compose Preview Screenshot Testing Android yang masih eksperimental, dan pustaka screenshot terinstrumentasi; fidelitas render versus kecepatan serta biaya penyiapan
- **Membuat render deterministik**: font dan densitas tetap, locale dan font scale, inset system bar, animasi dibekukan, waktu tetap, dan image loader palsu seperti mesin uji Coil agar foto dan avatar tidak berubah
- **Alur rekam-dan-verifikasi**: merekam baseline secara lokal, memverifikasinya di CI, menyimpan gambar referensi ke kontrol versi, meninjau diff di pull request, dan menangani perubahan UI yang sah
- **Matriks cakupan**: tema terang dan gelap, layout RTL, font scale besar, berbagai ukuran jendela, serta state error dan loading yang ditangkap sebagai snapshot tingkat komponen
- **Kendali biaya dan pemeliharaan**: snapshot komponen alih-alih seluruh layar, mengecualikan konten dinamis, menghapus snapshot usang, dan membatasi cakupan pada design system serta layar dengan trafik tinggi
- **Praktik**: Menambahkan pengujian screenshot untuk kartu atau layar yang dapat digunakan ulang dalam tema terang dan gelap dengan dua state, menjalankan tugas verifikasi dalam mode CI, dan mendokumentasikan aturan tinjauan untuk menerima diff visual

### Minggu 9: Pengujian Data, Jaringan, dan Persistensi

- **Room dalam pengujian**: builder basis data in-memory, pengujian kueri dan Flow DAO, pemeriksaan rollback transaksi, JSON skema terekspor, dan pengujian migrasi dengan `MigrationTestHelper`
- **DataStore dan preferensi**: membangun `PreferenceDataStore` atau `ProtoDataStore` dengan berkas sementara dan scope uji, menguji penanganan korupsi, dan memverifikasi migrasi dari SharedPreferences
- **MockWebServer**: respons antrean dan dispatcher, asersi `RecordedRequest` atas path, header, dan body, serta cakupan 4xx, 5xx, body rusak, timeout, dan panggilan yang dibatalkan
- **Kontrak serialisasi**: fixture JSON emas, toleransi field tak dikenal, nilai default dan nullable, payload polimorfik, dan memverifikasi fixture lama tetap dapat didekode setelah model berubah
- **Logika offline-first dan sinkronisasi**: jaringan palsu di atas basis data in-memory nyata, kedaluwarsa cache dengan clock yang diinjeksi, resolusi konflik, retry idempoten, dan pengurasan antrean saat tersambung kembali
- **Kebersihan fixture**: fixture ber-versi di bawah resource pengujian, tanpa endpoint langsung dalam rangkaian, dan contract test yang memvalidasi respons server terekam terhadap skema yang diharapkan
- **Praktik**: Mengganti pengujian MockWebServer yang memeriksa string JSON mentah dengan contract test serialisasi berbasis fixture, lalu menambahkan pengujian migrasi untuk versi skema Room terbaru

### Minggu 10: Pemeriksaan Performa, Stabilitas, Aksesibilitas, dan Keamanan

- **Macrobenchmark**: modul benchmark khusus dengan `StartupTimingMetric` dan `FrameTimingMetric`, mode kompilasi, pembuatan baseline profile dengan `BaselineProfileRule`, dan verifikasi dengan `BaselineProfileMode.Require`
- **Microbenchmark dan benchmark JVM**: `kotlinx-benchmark` atau JMH untuk jalur panas Kotlin murni, putaran pemanasan dan pengukuran, serta menjaga derau benchmark keluar dari asersi pengujian biasa
- **Pemeriksaan stabilitas dalam rangkaian**: listener instrumentasi LeakCanary untuk menggagalkan pengujian saat ada kebocoran, StrictMode selama pengujian debug, serta target crash dan ANR yang dimodelkan dari ambang Play Vitals
- **Pengujian aksesibilitas**: asersi semantik untuk content description dan target sentuh, pemeriksaan aksesibilitas Espresso, Accessibility Scanner Android, dan pemeriksaan TalkBack manual yang tidak dapat digantikan otomasi
- **Pekerjaan latar belakang dan permukaan sistem**: `WorkManagerTestInitHelper` dengan `TestDriver` untuk constraint dan penundaan, pengujian penanganan notifikasi dan deep link, serta alur izin yang dijalankan melalui API pengujian AndroidX
- **Invarian keamanan sebagai pengujian**: memastikan lalu lintas cleartext dinonaktifkan, komponen terekspor tidak ada, dan rahasia tidak tertanam di `BuildConfig`, ditambah verifikasi dependensi sebagai gerbang tingkat build
- **Praktik**: Menambahkan modul benchmark yang menghasilkan baseline profile, menulis pemeriksaan regresi startup, serta mengimplementasikan dua asersi aksesibilitas dan satu pengujian invarian keamanan

### Minggu 11: Analisis Statis, Pengujian Arsitektur, dan Gerbang CI

- **detekt**: konfigurasi dan ruleset, resolusi tipe, berkas baseline yang di-commit dan dikurangi bertahap, aturan kustom seperti melarang `runBlocking` di kode produksi, serta keluaran SARIF untuk pemindaian kode
- **Formatting dengan ktlint dan Spotless**: aturan EditorConfig, `ktlintCheck` versus `ktlintFormat`, hook pre-commit atau pre-push, dan mengeluarkan perdebatan format dari code review
- **Android Lint**: menjalankan `lintDebug` di CI, memutuskan apa yang masuk baseline, memahami penjelasan isu, dan menulis detektor lint kustom dengan `IssueRegistry` beserta pengujian di `lintTests`
- **Pengujian arsitektur dengan Konsist**: pelapisan paket, arah dependensi, konvensi penamaan, impor terlarang, dan menjalankannya sebagai pengujian JUnit biasa yang gagal cepat saat review
- **Penjaga tingkat kompiler**: `allWarningsAsErrors`, explicit API mode untuk library, `binary-compatibility-validator` dengan API dump yang diperiksa di CI, dan Kotlin power-assert untuk pesan kegagalan asersi yang terbaca
- **Desain pipeline CI**: caching build Gradle dan Android, shard pengujian paralel, publikasi hasil XML JUnit dan anotasi PR, deteksi flaky test melalui pengulangan, serta aturan karantina dan penghapusan yang eksplisit
- **Praktik**: Merangkai gerbang kualitas pull request yang memblokir lint, detekt, Konsist, unit test, dan ambang coverage, lalu mengukur waktu dinding serta memangkas pemeriksaan redundan yang paling lambat

### Minggu 12: Coverage, Teknik Lanjutan, dan Kualitas di Produksi

- **Coverage yang bermakna**: metrik baris dan cabang Kover atau JaCoCo, laporan gabungan antar varian, coverage baris yang berubah di pull request, dan mengapa kode hasil generate serta getter sepele menggelembungkan angka
- **Mutation testing**: Pitest pada modul JVM murni, membaca mutation score terhadap coverage, kendali biaya melalui pemilihan cakupan, dan memakai mutant untuk mengaudit kekuatan asersi
- **Property-based testing**: properti Kotest dengan generator `Arb`, jqwik, shrinking, dan invarian untuk parser, aritmetika uang, validator, serta perjalanan bolak-balik serialisasi
- **Flaky test sebagai cacat**: akar penyebab pada waktu, urutan, state bersama, jaringan, animasi, dan emulator; mendeteksi flake lewat pengulangan, memperbaiki atau mengkarantina dengan pemilik dan tanggal kedaluwarsa, dan tidak pernah mengabaikan build merah
- **Umpan balik pra-rilis dan produksi**: laporan pre-launch Play, jalur pengujian internal, sesi bebas crash dan laju ANR, rollout bertahap dan kill switch, serta melakukan triase cacat yang lolos kembali menjadi pengujian
- **Metrik kualitas dan retrospektif**: durasi rangkaian, laju flake, change failure rate, cacat yang lolos, dan tren coverage ditinjau bersama dasbor crash serta ANR, bukan secara terpisah
- **Praktik**: Menetapkan dasbor kualitas untuk aplikasi capstone, menghitung biaya rangkaian yang ada, dan menulis daftar periksa kesiapan rilis yang menyatakan sinyal mana yang memblokir rilis

## Proyek Akhir

Peserta memilih aplikasi Android nyata — milik sendiri, proyek open-source, atau aplikasi referensi yang disediakan — dan melakukan penugasan rekayasa kualitas secara menyeluruh. Keluarannya adalah paket kualitas yang berisi: strategi pengujian yang memberi peringkat fitur berdasarkan risiko dan menugaskan setiap pemeriksaan ke lapisan tertentu; pengujian terimplementasi di sedikitnya empat lapisan (unit test JVM, coroutine dan Flow, ViewModel atau repository, UI Compose atau Robolectric, serta cakupan screenshot atau terinstrumentasi bila dibenarkan); perubahan desain yang diperlukan agar kode dapat diuji, seperti clock yang diinjeksi, adapter, atau antarmuka baru; pipeline CI dengan gerbang lint, detekt, Konsist, dan coverage yang kegagalannya dapat ditindaklanjuti; modul benchmark dengan baseline profile yang dihasilkan serta pemeriksaan regresi startup atau frame yang terdokumentasi; dan definisi dasbor kualitas dengan metrik serta ambang yang akan dipantau tim setelah rilis.

Penugasan harus berbasis perilaku, bukan berbasis alat: setiap rangkaian menjelaskan mengapa ia berada di lapisan itu, setiap fake diverifikasi terhadap implementasi nyata, dan setiap asersi menjelaskan regresi apa yang akan ditangkapnya. Laporan juga harus menjelaskan apa yang sengaja tidak diuji — pemeriksaan mahal yang hanya bisa di perangkat, SDK pihak ketiga, dan layar berisiko rendah — beserta alasannya. Peserta mempresentasikan paket ini seperti kepada engineering lead, menunjukkan waktu eksekusi rangkaian sebelum dan sesudah optimasi, triase flaky test yang ditemukan, dan sedikitnya satu bug yang benar-benar tertangkap pengujian baru selama pengembangan.

## Kriteria Penilaian

- **Tugas**: Lab mingguan dinilai dari apakah pengujian gagal karena alasan yang dimaksud, apakah deterministik pada eksekusi berulang, apakah menguji perilaku ketimbang detail implementasi, dan apakah lapisan yang dipilih adalah yang termurah namun tetap memberi keyakinan. Kuis mencakup semantik JUnit 5 dan Kotest, trade-off MockK versus fake, dispatcher pengujian coroutine dan waktu virtual, matcher semantik Compose, shadow Robolectric, serta perbedaan coverage dan mutation score.
- **Proyek Akhir**: Dievaluasi dari kelayakan peringkat risiko dan penugasan lapisan, keluasan serta keandalan rangkaian yang diimplementasikan, kejelasan gerbang CI dan pesan kegagalannya, kekukuhan bukti benchmark dan baseline profile, serta realisme dasbor kualitas dan daftar periksa kesiapan rilis. Rangkaian yang lolos dengan mem-mock semuanya, menunggu berbasis `sleep`, atau mengasersi internal privat akan dikurangi nilainya, demikian pula benchmark tanpa kondisi terkendali.
- **Pertimbangan profesional**: Nilai diberikan untuk kemampuan mengenali kapan sebuah pengujian tidak sebanding biaya pemeliharaannya, menghapus atau menulis ulang pengujian rapuh alih-alih menutupinya dengan retry, memperlakukan flaky test sebagai cacat nyata, dan mendokumentasikan celah yang disengaja alih-alih mengklaim coverage menyeluruh.

## Referensi

- [Dokumentasi pengujian Android](https://developer.android.com/training/testing)
- [Unit test lokal Android](https://developer.android.com/training/testing/local-tests)
- [Pengujian terinstrumentasi Android](https://developer.android.com/training/testing/instrumented-tests)
- [Menguji layout Compose](https://developer.android.com/develop/ui/compose/testing)
- [Panduan pengguna JUnit 5](https://junit.org/junit5/docs/current/user-guide/)
- [Dokumentasi Kotest](https://kotest.io/docs/framework/framework.html)
- [Panduan MockK](https://mockk.io/)
- [Turbine untuk pengujian Kotlin Flow](https://github.com/cashapp/turbine)
- [Dokumentasi Robolectric](http://robolectric.org/)
- [Dokumentasi Espresso](https://developer.android.com/training/testing/espresso)
- [Pengujian screenshot Paparazzi](https://cashapp.github.io/paparazzi/)
- [Pengujian screenshot Roborazzi](https://github.com/takahirom/roborazzi)
- [Compose Preview Screenshot Testing](https://developer.android.com/studio/preview/compose-screenshot-testing)
- [Pengujian migrasi Room](https://developer.android.com/training/data-storage/room/migrating-db-versions)
- [MockWebServer](https://square.github.io/okhttp/)
- [Pengujian WorkManager](https://developer.android.com/training/testing/other-components/workmanager)
- [Macrobenchmark dan baseline profile](https://developer.android.com/topic/performance/baselineprofiles/overview)
- [Gradle Managed Devices](https://developer.android.com/studio/test/gradle-managed-devices)
- [Analisis statis detekt](https://detekt.dev/)
- [Pengujian arsitektur Konsist](https://github.com/LemonAppDev/konsist)
- [ktlint](https://ktlint.github.io/)
- [Android Lint](https://developer.android.com/studio/write/lint)
- [Plugin coverage Kover](https://github.com/Kotlin/kotlinx-kover)
- [Property-based testing Kotest](https://kotest.io/docs/proptest/property-based-testing.html)
- [Mutation testing Pitest](https://pitest.org/)
- [Laporan pre-launch Play](https://support.google.com/googleplay/android-developer/answer/9844483)
