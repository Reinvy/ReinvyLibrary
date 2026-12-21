---
title: "Silabus Migrasi dan Modernisasi PostgreSQL"
description: "Spesialisasi 12 minggu untuk memindahkan workload produksi dari Oracle, SQL Server, dan MySQL ke PostgreSQL — asesmen dan inventaris, konversi skema dan tipe data, penulisan ulang kode prosedural, cutover berbasis replikasi, validasi paritas data, dan penyetelan ulang performa pasca-migrasi."
category: "database"
technology: "postgres"
difficulty: "advanced"
type: "syllabus"
locale: "id"
---

# Silabus Migrasi dan Modernisasi PostgreSQL

## Ringkasan

Sebagian besar kurikulum PostgreSQL mengajarkan cara membangun di atas database kosong. Padahal karier nyata sering dihabiskan untuk masalah sebaliknya: skema Oracle berumur lima belas tahun dengan 3.400 objek, dua ratus paket PL/SQL, dan tim keuangan yang akan menyadari selisih pembulatan sebelum harinya berakhir — lalu Anda harus memindahkannya ke PostgreSQL tanpa merusak payroll.

Spesialisasi 12 minggu ini membahas migrasi heterogen dari awal sampai akhir: memutuskan apakah dan bagaimana harus pindah, menginventarisasi apa yang benar-benar ada, mengonversi skema dan kode prosedural, memindahkan data tanpa kehilangan satu baris pun, memvalidasi kesetaraan alih-alih berharap, melakukan cutover dengan jalur rollback, dan menyetel ulang workload setelah berjalan di optimizer yang berbeda. Kurikulum ini sengaja tidak membahas `pg_upgrade` di tempat atau mekanisme perubahan skema di PostgreSQL itu sendiri — keduanya adalah prasyarat. Yang dibahas adalah masalah antar-vendor: penerjemahan dialek, perbedaan semantik yang halus, dan manajemen proyek yang mencegah migrasi berubah menjadi penulisan ulang total.

Setiap minggu memasangkan kuliah desain dengan lab terhadap skema sampel legacy yang sudah diisi data (database bergaya HR dari Oracle dan database order-entry T-SQL), sehingga setiap teknik dipraktikkan pada sesuatu yang berperilaku seperti produksi, bukan sekadar dijelaskan secara abstrak. Capstone-nya adalah gladi bersih migrasi lengkap dengan runbook cutover tertulis.

## Kurikulum

### Minggu 1: Strategi Migrasi dan Argumen Bisnis

- **Memutuskan untuk migrasi**
  - Lisensi, siklus dukungan, dan total biaya kepemilikan
  - Kesenjangan fitur serta kemampuan yang diperoleh atau hilang
  - Build versus migrate versus replatform atas output `pg_dump`
- **Pola migrasi**
  - Big bang, bertahap per modul, dual-run, dan strangler fig
  - Memilih workload pilot dengan rasio risiko terhadap sinyal terbaik
  - Kriteria sukses, anggaran rollback, dan gate go/no-go
- **Struktur program**
  - Workstream: skema, data, kode, aplikasi, operasi
  - Estimasi usaha dari jumlah objek dan kelas kompleksitas

### Minggu 2: Discovery, Inventaris, dan Audit Kompatibilitas

- **Discovery otomatis**
  - Membaca view data dictionary Oracle dan DMV SQL Server
  - Mengekstrak metadata `information_schema` MySQL
  - Membangun inventaris objek dengan jumlah baris, ukuran, dan dependensi
- **Analisis dependensi dan risiko**
  - Memetakan graf dependensi objek dan referensi sirkular
  - Memberi skor risiko berdasarkan jenis objek, volume data, dan kekritisan bisnis
  - Mendeteksi fitur yang tidak didukung atau hanya didukung sebagian sejak awal
- **Laporan kompatibilitas**
  - Apa yang terkonversi otomatis, apa yang perlu ditulis ulang, apa yang tidak bisa dipindah
  - Meninjau laporan bersama pemangku kepentingan dan membekukan ruang lingkup

### Minggu 3: Konversi Skema dan Tipe Data

- **Keputusan pemetaan tipe**
  - `NUMBER` dan `NUMBER(p,s)` ke `numeric`, `integer`, atau `bigint`
  - Semantik padding dan spasi di belakang `VARCHAR2`, `NVARCHAR`, `CHAR`
  - Pemetaan `DATE`, `TIMESTAMP`, dan `TIMESTAMP WITH TIME ZONE`
  - Padanan untuk `CLOB`, `BLOB`, `RAW`, dan `XMLTYPE`
- **Konversi struktur**
  - Sequence dan kolom identity, termasuk perilaku cache dan cycle
  - Primary key, foreign key, check constraint, dan aturan deferrable
  - Tabel terpartisi, subpartition, dan index-organized table
  - View, materialized view, dan synonym yang digantikan skema serta search path
- **Inventaris kode tersimpan**
  - Trigger, package, procedure mandiri, dan job yang dijadwalkan di dalam database
  - Menentukan logika mana yang memang layak tetap di database

### Minggu 4: Otomasi Konversi dengan Ora2Pg, pgloader, dan SCT

- **Lanskap perkakas**
  - Ora2Pg untuk Oracle, pgloader untuk MySQL dan file datar
  - AWS Schema Conversion Tool dan SQLines untuk asesmen serta penerjemahan
  - Kapan perkakas benar-benar membantu dan kapan SQL tulisan tangan tetap menang
- **Menjalankan konversi**
  - File konfigurasi, override pemetaan tipe, dan filter aksi
  - Menghasilkan DDL, mengonversi kode prosedural, dan membuat laporan asesmen
- **Mengelola hasilnya**
  - Memversi SQL hasil generate sebagai artefak yang bisa ditinjau di Git
  - Pemeriksaan CI yang mengonversi ulang skema pada setiap perubahan
  - Melacak cakupan konversi sebagai persentase, bukan perasaan

### Minggu 5: Penerjemahan Dialek dan Jebakan Semantik

- **Penerjemahan dialek query**
  - `NVL`, `DECODE`, dan query hierarkis `CONNECT BY` Oracle ke recursive CTE
  - `ROWNUM` dan `FETCH FIRST` ke `LIMIT` serta `OFFSET`
  - `TOP`, `ISNULL`, `GETDATE()`, dan `APPLY` SQL Server ke `LATERAL`
  - `GROUP_CONCAT` MySQL ke `string_agg`, `ON DUPLICATE KEY UPDATE` ke `ON CONFLICT`
- **Perbedaan semantik yang diam-diam mengubah hasil**
  - String kosong versus `NULL`, dan dampaknya pada klausa `WHERE`
  - Sensitivitas huruf besar-kecil: identifier tanpa kutip terlipat ke huruf kecil
  - Perbedaan konversi implisit dan urutan collation
  - Perilaku pembagian numerik, pembulatan, dan aritmetika tanggal
- **Penanganan kasus khusus**
  - `NVL2`, varian `MERGE`, dan fungsi analitik khas vendor
  - Menulis ulang outer join bergaya vendor yang memakai sintaks `(+)`

### Minggu 6: Penulisan Ulang Kode Prosedural dan Pengujiannya

- **PL/SQL ke PL/pgSQL**
  - Package menjadi skema berisi fungsi, dan pengganti state package
  - `DBMS_OUTPUT` ke `RAISE NOTICE`, exception, dan kode error
  - Ketiadaan autonomous transaction serta pola yang menggantikannya
  - Kontrol transaksi di dalam procedure dan volatility function
- **Kode tersimpan T-SQL dan MySQL**
  - `@@ROWCOUNT` dan `GET DIAGNOSTICS`, temp table dan table variable
  - Pola cursor, loop `WHILE`, dan penulisan ulang berbasis set
  - Trigger: perilaku row-level versus statement-level
- **Menguji logika hasil konversi**
  - Unit test dengan `pgTAP` untuk setiap routine yang diporting
  - Pasangan input dan output golden yang diambil dari sistem legacy
  - Membenchmark hasil penulisan ulang sebelum memindahkan proses bisnis apa pun

### Minggu 7: Pemindahan Data Massal

- **Strategi pemuatan**
  - `COPY` versus `pgloader`, paralelisme, dan batching per partisi
  - Menghapus dan membangun ulang constraint serta indeks di sekitar proses load
  - Tabel unlogged sebagai jalan pintas staging dan kompromi durabilitasnya
- **Fidelitas data**
  - Encoding karakter, migrasi `LATIN1`, dan pembersihan spasi di belakang
  - Large object dan kolom biner, termasuk ekstraksi streaming
  - Asumsi zona waktu timestamp dan kehilangan presisi
- **Verifikasi selama load**
  - Jumlah baris per tabel, hash total, dan perbandingan sampel
  - Reject file dan pemrosesan ulang baris yang gagal
  - Laju load yang berkelanjutan dan kemampuan restart saat load terputus

### Minggu 8: Sinkronisasi Inkremental dan Cutover Tanpa Downtime

- **Menjaga target tetap mutakhir**
  - Subscription logical replication ke PostgreSQL
  - Change data capture dari Oracle, SQL Server, dan MySQL melalui `Debezium`
  - Job catch-up ETL, kolom watermark, dan penanganan duplikat
- **Desain cutover**
  - Jendela downtime terencana versus migrasi kontinu dengan replikasi
  - Sinkronisasi sequence dan replay delta terakhir
  - Cutover connection string, DNS, dan pooler dengan postur blue-green
- **Rollback dan gladi bersih**
  - Kriteria rollback, masa berlakunya, dan periode keep-alive sistem legacy
  - Disiplin gladi bersih: minimal dua cutover penuh pada data seukuran produksi
  - Rencana komunikasi dan gate keputusan selama masa freeze

### Minggu 9: Validasi, Paritas, dan Penerimaan

- **Kesetaraan fungsional**
  - Membandingkan hasil query antar-engine pada golden query set
  - Rekonsiliasi laporan dan agregat dengan toleransi
  - Tes kontrak dan integrasi tingkat aplikasi terhadap database baru
- **Pemeriksaan paritas data**
  - Checksum tingkat baris, agregat per kolom, dan perbandingan pola null
  - Data batas: string kosong, spasi di belakang, `NULL` versus nol
  - Mengaudit baris yang ditolak dan memutuskan nasib bisnisnya
- **Sign-off**
  - Kriteria penerimaan disepakati sebelum cutover, bukan sesudahnya
  - Perbedaan yang diketahui terdokumentasi beserta pemiliknya

### Minggu 10: Penyetelan Ulang Performa Pasca-Migrasi

- **Mengapa rencana eksekusi berubah**
  - Perbedaan optimizer, statistik, dan asumsi cost model
  - Hint Oracle serta query hint SQL Server yang sudah tidak ada
  - Membandingkan rencana eksekusi antar-engine dan membaca `EXPLAIN` PostgreSQL
- **Pekerjaan indeks dan statistik**
  - Menerjemahkan strategi indeks, bitmap, dan function-based index
  - Extended statistics, `default_statistics_target`, dan korelasi
  - Partial index dan covering index dengan `INCLUDE`
- **Validasi workload**
  - Membenchmark dengan `pgbench` dan memutar ulang trace mirip produksi
  - Connection pooling dengan PgBouncer dan penyetelan ukuran pool
  - Autovacuum, bloat, dan penyetelan jalur tulis untuk skema OLTP hasil migrasi

### Minggu 11: Modernisasi Aplikasi dan Operasi

- **Perubahan aplikasi**
  - Perbedaan driver, prepared statement, dan semantik transaksi
  - Kompatibilitas ORM dan query builder, kapitalisasi identifier, dan klausa returning
  - Mengganti fitur vendor dengan ekstensi: PostGIS, `pg_trgm`, `pgcrypto`
  - Memindahkan job, laporan, dan artefak penjadwal keluar dari database lama
- **Kesiapan operasional**
  - Role, grant, dan row-level security pengganti model hak akses legacy
  - Backup, restore, point-in-time recovery, dan replikasi untuk klaster baru
  - Monitoring, alerting, dan rencana dekomisi sistem legacy

### Minggu 12: Capstone — Gladi Bersih Migrasi Lengkap

- **Gladi bersih end-to-end**
  - Laporan asesmen, skema terkonversi, data terisi, dan cutover yang dijalankan
  - Laporan validasi dengan bukti paritas dan register perbedaan yang diketahui
  - Catatan penyetelan dengan pengukuran sebelum dan sesudah
- **Runbook dan serah terima**
  - Runbook cutover berisi langkah, penanggung jawab, waktu, dan titik abort
  - Rencana rollback dengan pemicu teruji dan masa berlaku yang eksplisit
  - Tinjauan pasca-migrasi dan checklist dekomisi sistem legacy

## Proyek Akhir

Peserta memigrasikan database sampel legacy yang realistis dari Oracle atau SQL Server ke PostgreSQL dan menyerahkan paket migrasi lengkap yang siap digelar:

1. Laporan asesmen berisi inventaris objek, skor risiko, dan strategi migrasi yang dijustifikasi secara tertulis.
2. Skema PostgreSQL terkonversi dengan keputusan pemetaan tipe yang terdokumentasi dan paritas constraint.
3. Minimal lima routine prosedural hasil port, masing-masing ditutup tes `pgTAP`.
4. Proses load data yang reproduktif untuk minimal lima juta baris dengan verifikasi paritas melalui jumlah baris dan checksum.
5. Rencana cutover dengan mekanisme sinkronisasi inkremental, kriteria rollback, dan log gladi bersih berwaktu.
6. Laporan validasi yang mendaftar setiap perbedaan perilaku yang diketahui beserta keputusan penerimaannya.
7. Laporan penyetelan pasca-migrasi yang membandingkan latensi query utama sebelum dan sesudah, lengkap dengan indeks dan setelan yang berubah.

## Kriteria Penilaian

- **Tugas**: Lab mingguan (minggu 1–11) dinilai berdasarkan kebenaran artefak hasil konversi, bukti yang dihasilkan untuk pemeriksaan paritas, dan kualitas keputusan tertulis. Setiap lab harus dijalankan terhadap skema sampel yang disediakan.
- **Proyek Akhir**: Capstone dievaluasi berdasarkan kelengkapan paket migrasi, apakah cutover dapat dijalankan ulang dari runbook oleh engineer lain, ketelitian bukti validasi, dan realisme rencana rollback.
- **Kuis**: Dua kuis singkat mencakup jebakan penerjemahan dialek dan perbedaan semantik antar-engine yang diam-diam mengubah hasil query.

## Referensi

- [Dokumentasi PostgreSQL](https://www.postgresql.org/docs/current/)
- [Wiki PostgreSQL — Konversi Oracle ke PostgreSQL](https://wiki.postgresql.org/wiki/Oracle_to_Postgres_Conversion)
- [Dokumentasi Ora2Pg](https://ora2pg.darold.net/)
- [Dokumentasi pgloader](https://pgloader.readthedocs.io/en/latest/)
- [Panduan Pengguna AWS Schema Conversion Tool](https://docs.aws.amazon.com/SCT/latest/userguide/)
- [pgTAP — Unit Testing untuk PostgreSQL](https://pgtap.org/)
- [Dokumentasi Debezium](https://debezium.io/documentation/)
- [SQLines — Penerjemahan Dialek SQL](https://www.sqlines.com/)
