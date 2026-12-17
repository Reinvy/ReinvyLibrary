---
title: "Silabus Arsitektur Data Offline dan Sinkronisasi Flutter"
description: "Kurikulum tingkat lanjut untuk membangun aplikasi Flutter local-first — pemilihan engine penyimpanan, internal Drift dan SQLite, migrasi skema, penyimpanan terenkripsi, sync engine, resolusi konflik, sinkronisasi latar belakang, dan pengujian keandalan sinkronisasi."
category: "mobile"
technology: "flutter"
difficulty: "advanced"
type: "syllabus"
locale: "id"
---

# Silabus Arsitektur Data Offline dan Sinkronisasi Flutter

## Ringkasan

Silabus ini melatih engineer Flutter untuk membangun aplikasi local-first di mana basis data di perangkat menjadi sumber kebenaran dan jaringan diperlakukan sebagai peer yang tidak dapat diandalkan. Alih-alih memperlakukan persistensi sebagai cache yang menempel pada pemanggilan API, kurikulum ini memperlakukannya sebagai arsitektur: pemilihan engine penyimpanan, SQL bertipe aman dengan Drift, evolusi skema pada perangkat yang tidak dapat dijangkau, enkripsi data saat istirahat, sync engine berbasis outbox, resolusi konflik yang deterministik, eksekusi latar belakang di bawah batasan sistem operasi, serta praktik pengujian dan telemetri yang membuat sync engine tetap dapat dipercaya. Setiap modul memasangkan keputusan desain dengan mode kegagalan yang dicegah, sehingga peserta didik dapat menalar kehilangan data, penulisan ganda, dan divergensi senyap di produksi.

## Kurikulum

### Modul 1: Lanskap Storage Engine dan Pemilihannya
- **Taksonomi Penyimpanan**: Penyimpanan key-value (`shared_preferences`, Hive), engine relasional (sqflite, Drift), basis data objek (Isar, ObjectBox), dan file biasa — untuk apa masing-masing dioptimalkan dan di mana masing-masing menurun kualitasnya.
- **Kebutuhan Query dan Skala**: Memperkirakan jumlah baris, pola query, dan kebutuhan agregasi sebelum memilih engine, serta mengenali kapan penyimpanan key-value tidak lagi memadai.
- **Lokasi Penyimpanan Platform**: Direktori documents, support, cache, dan temporary melalui `path_provider`, ditambah aturan backup Android dan pengecualian backup iCloud di iOS.
- **Matriks Keputusan**: Membandingkan engine pada keamanan tipe, dukungan migrasi, enkripsi, query reaktif, ukuran biner, dan risiko pemeliharaan jangka panjang.

### Modul 2: Fondasi Drift dan SQLite
- **Tabel dan Skema**: Mendeklarasikan tabel Dart, tipe kolom dan konverter tipe, kelas data yang dihasilkan, serta primary key komposit.
- **Query dan DAO**: Operasi select, insert, update, dan delete bertipe aman, jalur keluar SQL kustom, join, dan pengorganisasian akses di balik kelas DAO.
- **Stream Reaktif**: Menonton query, granularitas stream, dan menghindari rebuild widget yang tidak perlu saat watch memancarkan data.
- **Transaksi dan Batch**: Penulisan atomik lintas tabel, batch insert, dan transaksi terisolasi yang menjaga pembukuan sinkronisasi konsisten dengan data domain.

### Modul 3: Evolusi Skema dan Migrasi
- **Migrasi Berversi**: `MigrationStrategy` dengan `onCreate` dan `onUpgrade`, serta langkah migrasi `from`/`to` bertahap alih-alih satu lompatan besar.
- **Snapshot Skema dan Pengujian**: Menyimpan dump skema per versi, menulis uji migrasi yang melakukan upgrade dari setiap versi sebelumnya, dan memastikan data tetap utuh.
- **Backfill dan Transformasi**: Memigrasikan baris dalam batch terbatas, menurunkan kolom baru, dan menangani kegagalan di tengah migrasi tanpa merusak keadaan perangkat.
- **Pemulihan Maju**: Pola tambah-kolom-lalu-salin, nilai bawaan yang aman untuk baris lama, dan jalur pemulihan ketika upgrade gagal di perangkat pengguna.

### Modul 4: Performa Query, Indeks, dan Pencarian
- **Perencanaan Query**: Membaca keluaran `EXPLAIN QUERY PLAN`, menemukan pemindaian tabel penuh, dan menambahkan covering index ketika memang memberi manfaat.
- **Strategi Indeks**: Indeks satu kolom, komposit, dan parsial, biaya tulis tiap indeks, serta urutan kolom untuk query rentang.
- **Pencarian Teks Penuh**: Tabel virtual FTS5, tokenizer, peringkat dengan `bm25`, penyorotan snippet, dan sinkronisasi indeks yang digerakkan trigger.
- **Volume Data Besar**: Paginasi keyset, pembacaan bertahap, penyetelan `PRAGMA` seperti mode WAL dan ukuran cache, serta profiling dengan database inspector di DevTools.

### Modul 5: Enkripsi, Privasi, dan Siklus Hidup Data
- **Basis Data Terenkripsi**: SQLCipher bersama Drift dan sqflite, penurunan kunci, dan alasan kunci basis data tidak boleh berada di sebelah file basis data.
- **Manajemen Kunci**: Akses keystore dan keychain platform melalui `flutter_secure_storage`, kunci yang dijaga biometrik, dan prosedur rotasi kunci.
- **Perlindungan Tingkat Kolom**: Mengenkripsi kolom sensitif, menokenkan pengenal, dan menyunting data pribadi dari log serta laporan crash.
- **Retensi dan Penghapusan**: Ekspor dan penghapusan atas permintaan pengguna, pembersihan per akun, kedaluwarsa cache, dan ekspektasi regulasi untuk penyimpanan lokal.

### Modul 6: Arsitektur Local-First dan UI Reaktif
- **Melapisi Tumpukan Data**: Repository domain di atas DAO, basis data lokal sebagai sumber kebenaran tunggal, dan API remote diperlakukan sebagai peer sinkronisasi alih-alih jalur render.
- **Pembaruan Optimistis**: Menulis secara lokal terlebih dahulu, menandai baris sebagai pending, dan merekonsiliasi saat server mengonfirmasi atau menolak perubahan.
- **Propagasi State**: Mengekspos query yang ditonton melalui provider Riverpod atau `StreamBuilder`, serta menangani state loading, kosong, dan basi tanpa kedip.
- **Permukaan Kegagalan**: Menampilkan mode offline, state percobaan ulang, dan kesalahan sinkronisasi tanpa memblokir interaksi pengguna.

### Modul 7: Desain Sync Engine
- **Pola Outbox**: Tabel outbox append-only yang menyimpan jenis operasi, id entitas, payload, urutan dependensi, dan penghitung percobaan.
- **Pelacakan Perubahan dan Kursor**: Nomor urut dari server atau kursor updated-at untuk delta pull, tombstone untuk penghapusan, dan batas snapshot yang konsisten.
- **Siklus Push dan Pull**: Pengurutan, batching, dan penanganan dependensi antar operasi yang mengantre, ditambah idempotency key agar percobaan ulang tidak pernah menjadi duplikat.
- **Idempotensi dan Pengurutan**: Pengenal yang dihasilkan klien (UUID v7 atau ULID), upsert yang aman terhadap konflik, dan dead-letter queue untuk operasi yang tidak akan pernah berhasil.

### Modul 8: Resolusi Konflik dan Data Konvergen
- **Deteksi Konflik**: Mendeteksi penulisan divergen dengan version vector, timestamp per field, atau pemeriksaan revisi server.
- **Strategi Merge**: Last-write-wins, merge tingkat field, resolusi yang berwenang di server, dan penggabungan manual atas permintaan pengguna.
- **Fondasi CRDT**: Counter, set, dan sequence CRDT, overhead metadatanya, dan kapan sebuah CRDT sepadan dengan kompleksitasnya.
- **Audit dan Pemulihan**: Menyimpan change log lokal, menampilkan riwayat sinkronisasi di UI, dan merekonstruksi state ketika merge berjalan keliru.

### Modul 9: Sinkronisasi Latar Belakang, Konektivitas, dan Baterai
- **Kesadaran Konektivitas**: Bereaksi terhadap perubahan jaringan dengan `connectivity_plus`, membedakan "punya antarmuka jaringan" dari "punya internet yang berfungsi", dan menunda sinkronisasi pada koneksi bermeter.
- **Eksekusi Latar Belakang**: `workmanager` di Android dan `BGTaskScheduler` di iOS, jendela eksekusi, batasan dari sistem operasi, dan pekerjaan apa yang sebenarnya diizinkan berjalan.
- **Kebijakan Percobaan Ulang**: Exponential backoff dengan jitter, menghormati header retry-after, circuit breaking setelah kegagalan berulang, dan menyimpan jadwal percobaan ulang lintas restart aplikasi.
- **Transfer yang Dapat Dilanjutkan**: Unggahan bertahap dengan offset yang dapat dilanjutkan, progres yang dipersistenkan, dan pembatalan operasi yang tergantikan.

### Modul 10: Blob, Media, dan Manajemen Cache
- **Penyimpanan Biner**: Menjauhkan file besar dari SQLite, penyimpanan file berbasis alamat konten, dan pemeriksaan integritas saat pembacaan.
- **Pipeline Media**: Memperkecil dan mengompresi gambar sebelum diunggah, membuat thumbnail untuk daftar, dan memuat secara lazy dari disk.
- **Antrean Unggah**: Melacak referensi blob dari outbox, membersihkan file yatim, dan pulih dari unggahan parsial.
- **Eviksi dan Kuota**: Eviksi LRU, anggaran ruang disk, mendeteksi kondisi penyimpanan menipis, dan membersihkan cache tanpa membuang data yang belum tersinkron.

### Modul 11: Multi-Akun, Multi-Perangkat, dan Identitas Sinkronisasi
- **Isolasi Akun**: File basis data per pengguna atau tabel yang dibatasi cakupan, berpindah akun tanpa membocorkan data, dan menghapus data saat logout.
- **Registrasi Perangkat**: Mengidentifikasi perangkat, mengelola sesi sinkronisasi, dan mencabut akses perangkat yang hilang terhadap data tersinkron.
- **Konvergensi Lintas Perangkat**: Menangani catatan yang sama yang diedit offline di dua perangkat, dan memilih kebijakan konflik per jenis entitas.
- **Enkripsi End-to-End**: Mengenkripsi payload sinkronisasi di sisi klien, backup dan pemulihan kunci, serta kompromi terhadap pencarian dan penggabungan di sisi server.

### Modul 12: Pengujian, Observabilitas, dan Integritas Data
- **Uji Basis Data**: Basis data Drift in-memory untuk uji DAO dan repository, fixture, serta jam yang disuntikkan agar timestamp deterministik.
- **Suite Uji Migrasi**: Uji upgrade otomatis dari setiap versi skema yang pernah dirilis, diisi data mirip produksi.
- **Simulasi Sinkronisasi**: Server palsu yang dapat menjatuhkan respons, mengurutkan ulang operasi, dan menggandakan pengiriman, dijalankan dengan skenario yang dapat diulang.
- **Telemetri Produksi**: Metrik latensi sinkronisasi, kedalaman antrean, tingkat kegagalan, dan frekuensi konflik, ditambah pemeriksaan integritas pada jumlah baris dan checksum.

## Proyek Akhir

Peserta didik membangun aplikasi Flutter offline-first yang tetap benar sebelum, selama, dan setelah koneksi hilang. Cakupan proyek yang disarankan:

- **Lapisan Data Lokal**: Skema Drift dengan setidaknya empat tabel yang berelasi, indeks FTS5, basis data terenkripsi, dan jalur migrasi teruji dari versi skema lama yang sudah terisi data.
- **Sync Engine**: Push dan pull berbasis outbox dengan pengenal yang dihasilkan klien, delta pull berbasis kursor, percobaan ulang dengan backoff, dan dead-letter queue untuk operasi yang gagal.
- **Penanganan Konflik**: Kebijakan konflik terdokumentasi per entitas, setidaknya satu kasus merge tingkat field, dan riwayat sinkronisasi yang dapat diperiksa pengguna.
- **UX Latar Belakang dan Offline**: Sinkronisasi latar belakang terjadwal, antrean unggahan media dengan cache blob, serta state UI yang dengan jelas membedakan perubahan pending, tersinkron, dan gagal.
- **Suite Uji**: Uji unit DAO, uji migrasi, dan simulasi sinkronisasi deterministik yang mencakup edit offline, pengiriman ganda, dan penulisan yang berkonflik.

## Kriteria Penilaian

- **Tugas**: 40% — latihan mingguan yang mencakup alasan pemilihan penyimpanan, desain skema Drift, uji migrasi, analisis query plan, tonggak sync engine, dan matriks resolusi konflik.
- **Proyek Akhir**: 60% — dinilai dari integritas data setelah crash paksa di tengah sinkronisasi, konvergensi setelah edit offline yang bersamaan, kebenaran migrasi, latensi sinkronisasi dan kedalaman antrean pada jaringan tidak stabil tersimulasi, cakupan enkripsi, serta kedalaman pengujian dan dokumentasi.

## Referensi

- **Dokumentasi Flutter**: [https://docs.flutter.dev](https://docs.flutter.dev) — penyimpanan platform, eksekusi latar belakang, dan panduan platform channel.
- **Drift**: [https://drift.simonbinder.eu](https://drift.simonbinder.eu) — tabel, migrasi, query reaktif, dan pengujian.
- **SQLite**: [https://sqlite.org/docs.html](https://sqlite.org/docs.html) — FTS5, mode WAL, perencanaan query, dan referensi pragma.
- **SQLCipher**: [https://www.zetetic.net/sqlcipher](https://www.zetetic.net/sqlcipher) — konfigurasi SQLite terenkripsi dan penanganan kunci.
- **Local-First Software**: Kleppmann, Wiggins, van Hardenberg, dan McGranaghan — "Local-first software: you own your data, in spite of the cloud" (2019).
- **CRDT**: Shapiro, Preguiça, Baquero, dan Zawirski — "Conflict-free Replicated Data Types" (2011).
- **Paket Ekosistem**: `connectivity_plus`, `workmanager`, `flutter_secure_storage`, `path_provider`, dan `sqlite3_flutter_libs` di pub.dev.
