---
title: "Silabus Makro dan Perkakas Kompilator Swift"
description: "Kurikulum tingkat lanjut 11 minggu untuk menguasai metaprogramming Swift — SwiftSyntax, makro attached dan freestanding, pengujian serta distribusi makro, result builder, property wrapper, plugin build tool, aturan lint kustom, dan internal kompilator di baliknya."
category: "mobile"
technology: "swift"
difficulty: "advanced"
type: "syllabus"
locale: "id"
---

# Silabus Makro dan Perkakas Kompilator Swift

## Ringkasan

Silabus tingkat lanjut 11 minggu ini ditujukan bagi engineer iOS dan Swift yang ingin bekerja satu tingkat di bawah permukaan bahasa: menulis makro, builder, wrapper, plugin, dan aturan lint yang diimpor oleh developer lain. Framework Apple modern sudah digerakkan oleh makro — `@Observable` di Observation, `@Model` di SwiftData, `#expect` di Swift Testing, `#Predicate` di Foundation — sehingga tim yang memahami proses ekspansi bisa membaca diagnostik framework, merancang API yang ergonomis, dan menghilangkan seluruh kategori boilerplate tanpa biaya runtime.

Kurikulum bergerak dari fondasi menuju produksi. Dimulai dari pipeline kompilator Swift dan SwiftSyntax agar setiap perkakas selanjutnya berpijak pada model pohon yang sama; kemudian membahas makro attached dan freestanding, pengujian serta distribusi makro, result builder, property wrapper dan key path, plugin build tool SwiftPM, aturan SwiftLint dan swift-format kustom, hingga akhirnya internal kompilator di level SIL dan pengukuran performa build. Setiap minggu memasangkan materi konseptual dengan lab praktik di workspace SwiftPM, dan capstone-nya adalah paket makro yang dirilis lengkap dengan dokumentasi, tes, matriks CI, serta biaya waktu kompilasi yang terukur.

Prasyarat: pengalaman Swift dan SwiftUI yang kuat, nyaman dengan generics, protocol, dan key path, pengetahuan kerja Swift Package Manager, serta Mac Apple Silicon dengan toolchain Xcode terbaru. Pengalaman menulis ekstensi kompilator tidak diwajibkan — tetapi bersiaplah membaca source kompilator, proposal Swift Evolution, dan dokumentasi API SwiftSyntax secara cermat.

## Kurikulum

### Modul 1: Fondasi Metaprogramming dan Pipeline Kompilator (Minggu 1)

- **Mengapa Metaprogramming**
  - Menghilangkan boilerplate tanpa reflection runtime atau langkah code-generation
  - Tangga trade-off: generics → protocol → result builder → makro → build plugin → generator eksternal
  - Kapan ekspansi compile-time mengalahkan sintesis `Codable` dan kapan justru berlebihan
- **Apa Itu Makro Sebenarnya**
  - Ekspansi makro sebagai transformasi sintaks, bukan substitusi teks
  - Perbedaan makro, property wrapper, dan fitur dinamis runtime
- **Pipeline Kompilator Swift**
  - Lexing dan parsing menjadi pohon SwiftSyntax, AST, type checking, generasi SIL, optimasi SIL, LLVM IR
  - Di mana makro attached dan freestanding diekspansi, dan di mana plugin SwiftPM berjalan
  - Memeriksa setiap fase dengan `swiftc -dump-ast`, `-emit-sil`, dan `-Xfrontend -dump-macro-expansions`
- **Penyiapan Toolchain dan Dependensi**
  - Pinning branch `swift-syntax` per rilis Swift, dan mengapa harus cocok dengan toolchain
  - Matriks kompatibilitas versi Xcode/Swift untuk paket makro yang dipublikasikan
  - Mendapatkan diagnostik ekspansi di Xcode maupun dari command line
- **Lab Praktik**: Buat workspace SwiftPM berisi target library, target makro, dan target tes; pin `swift-syntax` ke toolchain yang terpasang, cetak ekspansi makro sederhana, lalu catat fase kompilator mana yang terlihat dari setiap flag output

### Modul 2: Dasar-Dasar SwiftSyntax (Minggu 2)

- **Parsing dan Tipe Node**
  - `SwiftParser` dan `Parser.parse(source:)`; hierarki node sintaks dari `SyntaxProtocol`
  - Node bertipe (`DeclSyntax`, `ExprSyntax`, `StmtSyntax`, …) dan kapan turun ke `Syntax` tanpa tipe
  - `SyntaxCollection` serta iterasi atas member, statement, dan parameter
- **Menelusuri dan Membaca Pohon**
  - Child node dan `children(viewMode:)`, token melalui `tokens(viewMode:)`
  - `TokenSyntax`, identifier, keyword, dan aksesor token literal
  - Trivia: mempertahankan spasi serta komentar leading dan trailing saat rewriting
- **Posisi dan Pemetaan Sumber**
  - `AbsolutePosition`, `SourceLocation`, dan `SyntaxLocationConverter`
  - Memetakan node sintaks kembali ke offset file untuk diagnostik dan refactor
- **Visitor dan Rewriter**
  - `SyntaxVisitor` untuk analisis read-only dan inspeksi bergaya lint
  - `SyntaxRewriter` untuk transformasi, beserta biaya membangun ulang subtree
- **Disiplin Stabilitas API**
  - SwiftSyntax berversi bersama kompilator: conditional compilation dan pinning branch
  - Menghindari bentuk node yang deprecated dan menjaga lapisan shim kompatibilitas
- **Lab Praktik**: Bangun CLI kecil yang mem-parse file Swift dan mencetak setiap deklarasi tipe beserta jumlah member, jenis, dan lokasi sumbernya — diimplementasikan sekali dengan `SyntaxVisitor` dan sekali dengan penelusuran child manual

### Modul 3: Makro Attached — Member, Peer, Accessor, dan Conformance (Minggu 3)

- **Peran Attached**
  - `@attached(member)`, `peer`, `accessor`, `memberAttribute`, `extension`, dan `conformance`
  - Apa yang boleh dihasilkan tiap peran, dan di mana ekspansinya disisipkan
  - Kombinasi peran (makro yang sekaligus menambah conformance dan menyintesis member)
- **Tipe Implementasi Makro**
  - Konformansi protokol `MemberMacro`, `PeerMacro`, `AccessorMacro`, dan `ExtensionMacro`
  - Tanda tangan ekspansi: atribut, `DeclGroupSyntax`, dan `MacroExpansionContext`
  - Pemeriksaan kelayakan: class, struct, enum, actor, serta penolakan deklarasi yang tidak didukung
- **Membangun Sintaks dengan Aman**
  - Interpolasi string ke `DeclSyntax(stringLiteral:)` dan risiko injeksi yang menyertainya
  - Menyusun node secara programatik ketika sumber hasil interpolasi berpotensi tidak valid
  - Memformat kode yang dihasilkan agar hasil ekspansi tetap lolos lint dengan bersih
- **Memancarkan Diagnostik**
  - `context.diagnose` dengan `Diagnostic`, `Message`, dan anchor node
  - Fix-it yang menulis ulang deklarasi bermasalah
  - Merancang pesan error yang menjelaskan kontrak makro
- **Lab Praktik**: Implementasikan makro attached member yang menyintesis initializer dan `CodingKeys` untuk sebuah struct, menambahkan conformance lewat peran `extension`, dan memancarkan diagnostik beserta fix-it saat diterapkan pada deklarasi yang tidak memenuhi syarat

### Modul 4: Makro Freestanding (Minggu 4)

- **Peran Freestanding**
  - Makro expression, declaration, dan `codeItem` (bentuk `#`)
  - `ExpressionMacro`, `DeclarationMacro`, `CodeItemMacro`, `FreestandingMacroExpansion`
  - Bagaimana makro assertion bergaya `#expect` dan makro validasi compile-time dibentuk
- **Parsing dan Validasi Argumen**
  - Membaca `LabeledExprListSyntax`: label, literal, closure, dan trailing closure
  - Mengekstrak nilai literal saat kompilasi dan menolak ekspresi dinamis
  - Menangani overload ganda dan diagnostik jumlah argumen
- **Perilaku Saat Kompilasi**
  - Memilih antara melempar error ekspansi atau memancarkan diagnostik
  - Menghindari biaya runtime tersembunyi: ekspansi harus murni, deterministik, dan tanpa efek samping
  - Menangkap lokasi sumber serta konteks file untuk pesan error yang lebih baik
- **Perakitan Deklarasi Makro**
  - `#externalMacro(module:type:)` dan permukaan deklarasi makro publik
  - Atribut `@freestanding(expression)`, parameter generik, dan availability
- **Lab Praktik**: Tulis makro `#URL` yang memvalidasi string literal saat kompilasi dan gagal dengan diagnostik presisi pada input yang salah format, plus makro code-item `#fence` yang membungkus blok dengan log mulai/selesai, lalu uji keduanya untuk argumen tidak valid

### Modul 5: Pengujian, Pengemasan, dan Distribusi Paket Makro (Minggu 5)

- **Menguji Ekspansi**
  - `SwiftSyntaxMacrosTestSupport` dan `assertMacroExpansion` di XCTest maupun Swift Testing
  - Menguji diagnostik dan fix-it, bukan hanya sumber hasil ekspansi
  - Snapshot testing untuk ekspansi besar dan normalisasi format dengan `SwiftBasicFormat`
  - Pembungkus praktis bergaya `swift-macro-testing` dan kapan itu membantu
- **Tata Letak Paket untuk Library Makro**
  - Target library dan target `macro` yang terpisah; entry point `CompilerPlugin` dan produk plugin `.macro`
  - Tipe target `swiftCompilerPlugin` dan pembatasan dependensi plugin
  - Mengapa ekspansi berjalan di host plugin yang tersandbox tanpa akses file system atau jaringan
- **Biaya Ekspansi dan Perilaku Build**
  - Cara kerja caching ekspansi dan mengapa modul berat makro lebih sering rebuild
  - Mengukur waktu build dan jumlah ekspansi sebelum serta sesudah penulisan ulang dengan makro
  - Menjaga ekspansi tetap minimal dan menghindari pertumbuhan sumber yang eksponensial
- **Versioning dan Kompatibilitas**
  - Semantic versioning dengan `swift-syntax` yang dipin per toolchain; branch rilis
  - Matriks CI lintas versi Xcode dan mode bahasa Swift
  - Mendokumentasikan platform yang didukung dengan pemeriksaan availability di dalam ekspansi
- **Lab Praktik**: Kemas library makro dengan entry point plugin, ubah pemeriksaan ekspansi manual menjadi snapshot test, lalu tambahkan workflow CI yang build dan tes terhadap dua toolchain Swift

### Modul 6: Result Builder dan Desain DSL (Minggu 6)

- **Protokol Result Builder**
  - `buildBlock`, `buildExpression`, `buildOptional`, `buildEither`, `buildArray`, `buildPartialBlock`, dan `buildLimitedAvailability`
  - Transformasi per statement dan bagaimana alur kontrol berubah menjadi pemanggilan method
  - `buildFinalResult` untuk tipe keluaran yang sudah dibentuk
- **Merancang DSL**
  - Memodelkan API deklaratif sebagai builder bersarang: view, aturan validasi, request builder, test plan
  - Mengungkapkan batasan yang tidak bisa ditangani sistem tipe: urutan, field wajib, keunikan
  - Mendukung konten kondisional dan perulangan tanpa merusak transformasi
- **Inferensi Tipe dan Diagnostik**
  - Mengapa ekspresi builder yang kebesaran memperlambat type checking
  - Memakai overload `buildExpression` dan tipe parameter spesifik untuk mempertajam pesan error
  - Parameter generik `@resultBuilder` dan API yang dibatasi availability
- **Interaksi dengan Makro**
  - Kapan makro adalah pilihan lebih baik dan kapan builder sudah cukup
  - Menghasilkan API berbentuk builder dari deklarasi
- **Lab Praktik**: Bangun dua DSL — builder aturan validasi yang menghasilkan skema sekaligus kegagalan yang mudah dibaca, dan request builder deklaratif — kemudian bandingkan alternatif berbasis makro untuk API yang sama dan dokumentasikan trade-off-nya

### Modul 7: Property Wrapper, Dynamic Member Lookup, dan Key Path (Minggu 7)

- **Desain Property Wrapper**
  - `wrappedValue`, projected value, `init(wrappedValue:)`, dan batasan generik
  - Bentuk atribut wrapper serta batas komposisi dan pewarisan
  - Wrapper yang butuh konteks enclosing instance dan mengapa itu merepotkan
- **Dynamic Member Lookup**
  - `@dynamicMemberLookup` dengan subscript key-path untuk penerusan bertipe
  - Membangun kontainer environment, dependency, dan konfigurasi
  - Biaya, keterbacaan, dan kapan protocol biasa lebih jelas
- **Key Path sebagai Nilai Kelas Satu**
  - `KeyPath`, `WritableKeyPath`, `PartialKeyPath`, `AnyKeyPath`, dan ekspresi key path
  - Key path dalam hashing, binding, dan dependency graph
  - Bagaimana `@Observable` melacak pembacaan lewat `access(keyPath:)` dan `withMutation(keyPath:)`
- **Menjembatani Wrapper, Makro, dan Observation**
  - Makro accessor yang menginstrumentasi akses properti
  - Interaksi dengan `Codable`, `Sendable`, actor, dan associated value pada enum
- **Lab Praktik**: Implementasikan property wrapper `@Validated` yang melaporkan kegagalan, kontainer dynamic-member-lookup untuk dependency, dan makro accessor yang menghitung pembacaan properti selama sesi tes

### Modul 8: Build Tool Plugin dan Code Generation (Minggu 8)

- **Dasar Plugin SwiftPM**
  - Konformansi `Plugin`, perbandingan `BuildToolPlugin` dan `CommandPlugin`, serta permukaan API plugin
  - `context.pluginWorkDirectory` dan mengapa output diletakkan di sana, bukan di dalam source tree
  - Cara target plugin dideklarasikan dan cara consumer mengaktifkannya
- **Prebuild Command dan Incremental Build**
  - `buildCommand` dengan tool executable, file input, dan output yang dideklarasikan
  - Menulis output yang terdaftar ke build system agar rebuild tetap incremental
  - Strategi caching dan urutan output yang deterministik
- **Diagnostik dan Sandboxing**
  - `context.diagnose` untuk warning dan error saat build
  - Pembatasan jaringan dan file system di sandbox plugin
  - Reproducibility dan build hermetik di CI
- **Menghasilkan Kode dari Spesifikasi**
  - Menghasilkan Swift dari spesifikasi OpenAPI, protobuf, GraphQL, atau JSON
  - Menghasilkan dari manifest internal: endpoint, feature flag, kunci lokalisasi
  - Membandingkan generasi lewat plugin dengan ekspansi makro dan generator command-line
- **Lab Praktik**: Tulis build tool plugin yang membaca manifest endpoint JSON dan menghasilkan file klien Swift bertipe ke direktori kerja plugin, memancarkan diagnostik untuk field yang hilang, serta memverifikasi bahwa incremental rebuild dilewati ketika manifest tidak berubah

### Modul 9: Diagnostik, Linting, dan Editor Tooling (Minggu 9)

- **Permukaan Diagnostik**
  - Diagnostik kompilator dari makro dan plugin versus diagnostik dari tool terpisah
  - Severity, anchor, dan fix-it — membuat tooling terasa native
- **Aturan SwiftLint Kustom**
  - Aturan berbasis regex dan batasannya
  - Aturan kebenaran berbasis SwiftSyntax memakai API aturan SwiftLint
  - Aturan correctable yang memancarkan source edit dan bagaimana itu muncul sebagai fix-it
  - Menguji aturan terhadap fixture dan memasangnya sebagai gerbang di CI
- **Memformat dengan swift-format**
  - Konfigurasi aturan, komentar suppression, dan penegakan di CI
  - Menulis aturan formatter untuk gaya internal yang belum ditangani aturan bawaan
- **Integrasi Editor**
  - Bagaimana SourceKit-LSP mengonsumsi diagnostik dan fix-it kompilator
  - Mengekspos diagnostik tool ke editor dan meninjau pengalaman developer
  - Menjalankan analisis sekali di CI alih-alih di setiap sesi editor
- **Lab Praktik**: Tulis aturan SwiftLint kustom yang menandai konstruksi URL web dengan force unwrap di kode view beserta fix-it yang memperbaikinya, tambahkan fixture test, lalu pasang di job lint dan hook pre-commit

### Modul 10: Internal Kompilator, SIL, dan Performa Build (Minggu 10)

- **Gambaran Internal Kompilator**
  - Fase frontend, type checker, SILGen, pass optimasi SIL, dan emisi LLVM IR
  - Membaca output `-print-ast` dan `-emit-sil` untuk file kecil
  - Flag diagnostik dan opsi frontend internal yang berguna untuk men-debug makro
- **SIL dan Optimasi**
  - Tipe SIL, konvensi ownership dan borrow, serta spesialisasi fungsi
  - Atribut dengan konsekuensi lintas modul: `@inlinable`, `@usableFromInline`, `@frozen`
  - Mode library evolution, stabilitas `.swiftinterface`, dan kode hasil generasi yang harus tetap aman ABI
- **Rekayasa Performa Build**
  - Mengukur biaya type-check ekspresi dan biaya ekspansi makro
  - Mendiagnosis amplifikasi rebuild dan pertumbuhan ukuran modul pada kode berat makro
  - Build timeline, module caching, dan trade-off whole-module optimization
- **Kebersihan Paket dan Biner**
  - Memisahkan modul makro yang berat dari target aplikasi
  - Memeriksa kontribusi ukuran biner dari kode hasil generasi
  - Pertimbangan distribusi biner prabangun untuk paket makro closed-source
- **Lab Praktik**: Profilkan waktu kompilasi modul berat makro, periksa SIL untuk initializer hasil sintesis makro, lalu turunkan waktu build dengan memisahkan target dan memperkecil ekspansi — dokumentasikan angka sebelum dan sesudah

### Modul 11: Capstone — Paket Makro Produksi dan Integrasi Toolchain (Minggu 11)

- **Cakupan Capstone**
  - Paket makro yang dapat dipakai ulang plus build tool plugin, ditujukan untuk distribusi publik maupun internal
  - Aplikasi iOS contoh yang mengadopsi paket tersebut sebagai permukaan API utama
- **Deliverable Wajib**
  - Makro attached dan freestanding dengan diagnostik serta fix-it lengkap
  - Suite snapshot dan diagnostik, dokumentasi DocC, serta katalog contoh
  - Build tool plugin yang terintegrasi ke pipeline aplikasi contoh
  - Aturan lint kustom yang menegakkan pedoman penggunaan paket
  - Matriks CI yang build dan tes terhadap beberapa toolchain Swift, beserta biaya ekspansi terukur
- **Rilis dan Adopsi**
  - Kebijakan semantic versioning untuk paket yang dipin ke kompilator
  - Review API, strategi deprecation, dan panduan migrasi untuk perubahan makro
  - Triase issue untuk regresi ekspansi yang dilaporkan consumer
- **Lab Praktik**: Kemas, dokumentasikan, tandai rilis, dan presentasikan library makro secara end-to-end, termasuk review desain singkat atas permukaan API

## Proyek Akhir

Peserta harus menyerahkan paket makro Swift yang dirilis beserta build tool plugin. Submission mencakup: target library dan makro dengan entry point plugin; setidaknya satu makro attached member dan satu makro freestanding, masing-masing dengan diagnostik dan fix-it; snapshot dan diagnostik test untuk input valid, tidak valid, serta kasus batas; dokumentasi DocC dengan contoh penggunaan; build tool plugin yang menghasilkan Swift bertipe dari manifest; aturan SwiftLint kustom yang menegakkan konvensi paket; aplikasi iOS contoh yang permukaan API utamanya adalah paket tersebut; serta matriks CI yang build dan tes terhadap minimal dua toolchain Swift sekaligus melaporkan biaya ekspansi dan waktu build yang terukur. Paket harus build dari checkout bersih tanpa sumber hasil generasi yang belum di-commit.

## Kriteria Penilaian

- **Tugas**: Setiap lab mingguan dinilai dari ketepatan penanganan sintaks, kualitas diagnostik, cakupan tes untuk jalur kegagalan, dan apakah kode hasil generasi cukup bersih untuk lolos aturan lint repositori itu sendiri. Kode ekspansi harus deterministik, aman di sandbox, dan bebas dari jalan pintas injeksi string ketika konstruksi node lebih tepat.
- **Proyek Akhir**: Dievaluasi dari ergonomi API (apakah makro menghilangkan boilerplate tanpa menyembunyikan perilaku), ketangguhan diagnostik dan fix-it, kualitas dokumentasi, keluasan matriks CI, overhead waktu build terukur yang tetap dalam anggaran yang disepakati, serta apakah aplikasi contoh terbaca natural tanpa pembaca perlu mengetahui internal makro.

## Referensi

- Dokumentasi Apple Developer: Macros, Observation, SwiftData, dan Swift Testing
- Dokumentasi The Swift Programming Language dan arsitektur kompilator Swift
- Proposal Swift Evolution: SE-0382 (Expression macros), SE-0389 (Attached macros), SE-0397 (Freestanding declaration macros), SE-0415 (Function body macros), SE-0289 (Result builders), SE-0258 (Property wrappers), SE-0195 (Dynamic member lookup)
- Dokumentasi repositori `swift-syntax` dan panduan SwiftSyntaxMacrosTestSupport
- Dokumentasi Swift Package Manager: plugin, build tool plugin, dan command plugin
- Dokumentasi SwiftLint dan swift-format untuk penulisan aturan kustom
- Point-Free: seri pengujian makro Swift dan metaprogramming
- Dokumentasi pengembangan kompilator Swift: SIL dan flag diagnostik frontend
