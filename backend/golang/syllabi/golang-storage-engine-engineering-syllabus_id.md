---
title: "Silabus Rekayasa Storage Engine Go"
description: "Kurikulum 12 minggu tingkat lanjut bagi insinyur Go yang ingin membangun storage engine database dari prinsip dasar — format halaman dan buffer pool, indeks B-tree dan LSM-tree, write-ahead logging dan pemulihan setelah crash, MVCC dan isolasi transaksi, kompaksi serta kendali amplifikasi ruang, semantik durabilitas, dan pengujian kebenaran dengan fault injection dan model checking."
category: "backend"
technology: "golang"
difficulty: "advanced"
type: "syllabus"
locale: "id"
---

# Silabus Rekayasa Storage Engine Go

## Ringkasan

Silabus 12 minggu tingkat lanjut ini ditulis untuk insinyur Go yang sudah membangun layanan dan kini ingin memahami — dengan cara membangunnya sendiri — apa yang berada di bawah sebuah database: komponen yang mengubah `Put` dan `Get` menjadi byte pada halaman, halaman menjadi file, file menjadi struktur yang konsisten setelah crash, serta pembaca dan penulis yang berjalan bersamaan menjadi urutan state ter-commit yang benar. Kursus ini sengaja dibuat berlapis rendah. Semuanya diimplementasikan dalam Go, di atas standard library, tanpa bergantung pada database tertanam yang sudah ada, karena inti latihan ini adalah mengambil keputusan yang biasanya disembunyikan oleh query planner, page cache, atau log manager.

Kurikulum mengikuti urutan konstruksi sebuah storage engine nyata. Peserta memulai dari model biaya — I/O sekuensial versus acak, granularitas halaman, mengapa `fsync` adalah satuan durabilitas, dan apa yang sebenarnya dihukum oleh SSD — lalu membangun buffer pool berorientasi halaman, B-tree di atas halaman-halaman itu, write-ahead log dengan pass pemulihan bergaya ARIES, lapisan MVCC di atas keduanya, dan akhirnya sebuah engine LSM-tree dengan penjadwal kompaksi sehingga dua keluarga arsitektur storage besar dapat dibandingkan berdasarkan bukti praktik, bukan mitos. Modul berikutnya membahas bagian yang membedakan proyek kuliah dari engine yang layak dikirim: indeks sekunder dan evolusi katalog, lock manager dengan deteksi deadlock, durabilitas di bawah semantik filesystem nyata, serta verifikasi bahwa crash di titik mana pun meninggalkan state yang dapat dipulihkan.

Pada akhir kursus, peserta akan mampu merancang format on-disk dengan kontrak stabilitas yang terdokumentasi, mengimplementasikan serta menalar struktur B-tree dan LSM-tree, membuktikan kepada dirinya sendiri — dengan fault injection dan pengujian berbasis properti — bahwa pemulihan berjalan benar, memilih arsitektur storage dengan model biaya yang dapat dipertahankan, serta menjelaskan trade-off latensi, throughput, dan amplifikasi ruang dari desainnya dalam istilah yang dikenali pengguna database.

## Kurikulum

### Modul 1: Fondasi Storage Engine dan Model Biaya (Minggu 1)

- **Apa sebenarnya storage engine itu**
  - Pemisahan tanggung jawab: access method, manajemen buffer, logging, dan transaksi
  - Row store versus column store, in-place update versus log-structured
  - Kontrak engine tertanam: `Put`, `Get`, `Delete`, `Scan`, `Commit`
  - Di mana engine berakhir dan lapisan SQL, planner, serta cache dimulai
- **Model biaya perangkat keras**
  - Baca sekuensial versus acak pada HDD dan SSD, serta angka yang penting
  - Granularitas halaman: mengapa 4 KiB atau 8 KiB menjadi satuan segala hal
  - `fsync` sebagai batas atomik durabilitas, dan biaya satu panggilan
  - Amplifikasi tulis, amplifikasi baca, dan amplifikasi ruang sebagai tiga anggaran
  - Penggabungan fsync, group commit, dan mengapa batching mengubah seluruh desain
- **Anatomi engine yang akan kita bangun**
  - Engine B-tree berorientasi halaman (terinspirasi desain in-place-update klasik)
  - Engine log-structured merge (memtable, SSTable, kompaksi)
  - Append-only log sebagai struktur durable paling sederhana yang benar
  - Desain mana yang menang pada beban kerja mana, dan bagaimana mengukurnya
- **Menyiapkan lab dan disiplin kontrak format**
  - Struktur repositori: `pager`, `wal`, `btree`, `lsm`, `txn`, `internal/...`
  - Mendeklarasikan versi format on-disk dan apa yang boleh berubah
  - Golden-file test untuk format biner dan satu aturan: jangan pernah mengubah format diam-diam

### Modul 2: Format Halaman, Slotted Page, dan Buffer Pool (Minggu 2)

- **Merancang format halaman**
  - Field header halaman: id halaman, tipe, versi, LSN, checksum, pointer ruang bebas
  - Slotted page: array slot tumbuh dari depan, record dari belakang
  - Record berukuran variabel, bitmap null, dan overflow record ke halaman sekunder
  - Fragmentasi ruang bebas dan kapan harus memadatkan halaman di tempat
- **Primitif encoding dan endianness**
  - Little-endian versus `encoding/binary`, varint, dan integer berlebar tetap
  - Checksum: CRC32C versus xxHash dan biaya verifikasi setiap pembacaan
  - Pembacaan tanpa salinan dengan potongan `[]byte`, serta aturan aliasing yang menyertainya
  - Lapisan serialisasi kecil tanpa refleksi di jalur panas
- **Buffer pool**
  - Frame, page table, dan pin count — kontrak tiga bagian
  - Membaca halaman: pencarian, I/O bila absen, pin, lalu menyerahkan view
  - Kebijakan eviction: LRU, clock, dan masalah ketahanan scan pada LRU naif
  - Halaman kotor, write-back, dan flushing yang digerbangi LSN
  - Konkurensi: latch per frame, latching page table, dan menghindari pembalikan urutan lock
  - Akuntansi memori: page cache yang menghormati anggaran byte alih-alih tumbuh hingga OOM
- **Lab: page manager yang durable**
  - `ReadPage`, `WritePage`, `AllocatePage`, `FreePage` di atas file sparse
  - Alokasi yang aman terhadap crash dan free-page list yang bertahan setelah restart
  - Uji: urutan alokasi/bebas acak, buka ulang file, pastikan peta halaman utuh

### Modul 3: Implementasi B-Tree di Atas Halaman (Minggu 3)

- **Struktur dan invariant**
  - Tata letak node: leaf versus internal, jumlah key, pointer anak, tautan sibling
  - Pemilihan orde: key per node, fan-out, dan tinggi yang tersirat untuk sejuta key
  - Jalur pencarian dari root ke leaf, dan biaya lookup titik dalam jumlah pembacaan halaman
  - Range scan melalui tautan sibling dan konvensi fake-key untuk akhir scan
- **Mutasi**
  - Sisip ke leaf: geser slot di tempat versus bangun ulang node
  - Split: varian A (titik tengah), varian B (append-max), dan aturan 5/8
  - Delete, underflow, pinjam dari sibling, merge, dan kasus root collapse
  - Rebalancing sebagai fungsi eksplisit agar test dapat memanggilnya langsung
- **Kait persistensi dan durabilitas**
  - Menulis split dengan aman: halaman mana berubah, dalam urutan apa, dan mengapa
  - Copy-on-write B-tree sebagai alternatif — pemulihan lebih sederhana, lebih banyak churn alokasi
  - Log sequence number yang ditempelkan pada setiap halaman yang dimodifikasi
  - Urutan penulisan halaman terdokumentasi yang dapat diandalkan pemulihan
- **Lab: ordered map persisten**
  - `Open`, `Put`, `Get`, `Delete`, `Scan(lo, hi)` di atas page manager
  - Uji properti: log operasi acak diterapkan ke B-tree dan ke map Go harus menghasilkan hal sama
  - Metrik: jumlah pembacaan halaman per lookup ketika tree tumbuh melewati sejuta key

### Modul 4: Write-Ahead Logging dan Pemulihan Crash (Minggu 4)

- **Mengapa logging adalah segalanya**
  - In-place update ditambah log: aturan write-ahead dan arti torn write
  - Log record: tipe, id transaksi, id halaman, before image, after image, LSN
  - Logging fisik versus logis versus fisiologis, dan mana yang dipakai engine ini
- **Desain log file**
  - Record dalam log melingkar atau tersegmentasi dengan LSN monoton
  - Framing: prefiks panjang, checksum header, checksum per record
  - Group commit: membatch commit bersamaan di belakang satu `fsync`
  - Pemotongan log dan checkpoint: dari mana restart dapat mulai membaca
- **Pemulihan ARIES dalam tiga pass**
  - Analysis: membangun ulang tabel transaksi dan dirty page table dari checkpoint
  - Redo: mengulang history dari minimum recovery LSN, termasuk mengulang para loser
  - Undo: membatalkan transaksi yang belum commit dalam urutan LSN terbalik dengan CLR
  - Fuzzy checkpoint dan mengapa checkpoint non-fuzzy menghentikan seluruh engine
- **Lab: harness pemulihan crash**
  - Log writer dengan group commit, log reader yang tahan terhadap record ekor terpotong
  - Pulihkan page file dari log setelah simulasi kehilangan daya
  - Matriks fault: matikan proses di setiap batas write/fsync, lalu pastikan state hasil pemulihan adalah salah satu state legal

### Modul 5: Durabilitas di Bawah Semantik Filesystem Nyata (Minggu 5)

- **Apa yang dijanjikan dan tidak dijanjikan sistem operasi**
  - Page cache versus penyimpanan durable, dan mengapa `write` yang kembali belum berarti durabilitas
  - `fsync` direktori untuk pembuatan file, atomisitas rename, dan file yang sudah dipralokasi
  - `fdatasync`, `O_DSYNC`, dan selisih biaya yang diukur bukan diasumsikan
  - Torn page dan mengapa checksum pada setiap halaman tidak bisa ditawar
- **Model kegagalan engine**
  - Crash fail-stop, penulisan parsial, data lama muncul kembali setelah kehilangan daya
  - Apa yang dijanjikan engine: tidak ada transaksi commit yang hilang, tidak ada yang belum commit bertahan
  - Catatan filesystem pada volume kontainer Linux dan apa yang berubah di macOS
- **Doublewrite dan shadow paging**
  - Perlindungan torn page dengan menulis halaman ke file samping lebih dulu
  - Penggantian halaman atomik melalui dua header region dan nomor generasi
  - Perbandingan biaya dengan log WAL berisi full-page record
- **Lab: pengukuran durabilitas**
  - Benchmark yang melaporkan commit per detik untuk ukuran grup 1, 8, 64
  - Uji yang mematikan proses dengan sinyal setelah sejumlah penulisan acak
  - Laporan: kehilangan commit yang teramati pada setiap ukuran grup dan bagaimana itu memetakan ke janji engine

### Modul 6: MVCC dan Isolasi Transaksi (Minggu 6)

- **Pemberian versi pada baris**
  - Header tuple: id transaksi pembuat, id transaksi penghapus, timestamp atau sequence commit
  - Aturan visibilitas untuk READ COMMITTED, REPEATABLE READ, dan SNAPSHOT ISOLATION
  - Menyimpan snapshot transaksi dan id transaksi aktif tertua
  - Mengapa snapshot tertua memblokir vacuum — dan cara menjelaskannya ke pengguna
- **Konflik tulis dan anomali isolasi**
  - Lost update, write skew, phantom read, dan aturan first-updater-wins
  - Mendeteksi konflik tulis-tulis pada key yang sama dari dua transaksi panjang
  - Serializable snapshot isolation sebagai penyempurnaan opsional
  - Pembaca tanpa lock dan masalah memory ordering yang akan ditemukan race detector Go
- **Pengumpulan sampah versi mati**
  - Vacuum yang dikendalikan snapshot aktif tertua, per halaman
  - Bloat, reklamasi ruang kosong di dalam halaman, dan alternatif visibility map
  - Kasus patologis pembaca berumur panjang dan timeout transaksi sebagai pertahanan
- **Lab: MVCC di atas B-tree**
  - Key multi-versi (key, id transaksi) atau rantai versi per key — pilih satu dan pertahankan alasannya
  - Uji skenario: dua pembaca dan satu penulis; satu penulis commit saat snapshot sedang membaca
  - Uji yang membuktikan pembaca panjang melihat snapshot stabil di tengah commit bersamaan

### Modul 7: Fondasi LSM-Tree (Minggu 7)

- **Desain log-structured**
  - Jalur tulis: append ke WAL, sisip ke memtable di memori, freeze, flush
  - Sorted string table: blok data, blok indeks, bloom filter, footer
  - Level, sorted run, dan invariant bahwa setiap level memuat rentang key yang saling lepas
  - Delete sebagai tombstone, dan mengapa delete adalah penulisan
- **Struktur yang diimplementasikan**
  - Memtable: skip list konkuren atau slice terurut dengan lock, beserta trade-off-nya
  - Penulis dan pembaca SSTable dengan restart point untuk key terkompresi prefiks
  - Bloom filter: bit per key, k fungsi hash, matematika false positive, dan penghematan pembacaan
  - Blok indeks sparse dan pencarian biner di dalam blok
- **Amplifikasi baca**
  - Pembacaan merge multi-level: memtable, lalu setiap level yang mungkin memuat key
  - Kompaksi leveled versus tiered, dinyatakan sebagai trade-off baca/tulis/ruang
  - Cache blok indeks dan bloom filter, serta anggaran yang dikonsumsinya
- **Lab: engine LSM yang berfungsi**
  - `Put`, `Get`, `Delete`, `Scan` dengan tombstone dan pencarian level minimum
  - Uji crash: replay WAL untuk membangun ulang memtable setelah shutdown tidak bersih
  - Metrik: byte yang ditulis per put saat jumlah level bertambah

### Modul 8: Kompaksi, Amplifikasi Ruang, dan Penjadwalan (Minggu 8)

- **Mekanika kompaksi**
  - Memilih input: satu file dari level N plus file yang tumpang tindih di level N+1
  - Merge-iterate, membuang key yang tertimpa dan tombstone yang kedaluwarsa
  - Keamanan tombstone: delete hanya boleh dibuang bila tidak dapat membangkitkan data lama
  - Atomisitas melalui edit manifest dan version set di memori
- **Penjadwalan dan backpressure**
  - Write stall: kapan harus menahan penulis alih-alih mengantre tanpa batas
  - Utang kompaksi, skor per level, dan prioritas file mana yang dikompaksi
  - Pembatasan throughput agar kompaksi tidak membuat pembacaan foreground kelaparan
  - Kompaksi manual dan compaction filter untuk key yang kedaluwarsa
- **Masalah ruang dan durabilitas**
  - Memperkirakan amplifikasi ruang dari ukuran level dan fan-out
  - Retensi snapshot pada LSM — mengapa snapshot memaku file, bukan baris
  - Durabilitas manifest: ganti versi, fsync direktori, baru hapus file lama
  - Prosedur repair ketika edit manifest terpotong di tengah crash
- **Lab: kompaksi di bawah beban**
  - Jalankan beban baca/tulis campuran sambil kompaksi berjalan, catat latensi p99
  - Setel fan-out, pengali level, dan ukuran write buffer pada beban kerja yang sama
  - Tulis laporan satu halaman yang mempertahankan konfigurasi Anda dengan pengukuran

### Modul 9: Indeks Sekunder, Katalog, dan Evolusi Skema (Minggu 9)

- **Key selain primary key**
  - Encoding key komposit untuk range scan prefiks
  - Entri indeks yang menunjuk tuple id versus menduplikasi barisnya
  - Pemeliharaan indeks di dalam transaksi yang sama dengan perubahan baris
  - Indeks sekunder tak terurut dan masalah deferred-update
- **Katalog dan metadata**
  - Menyimpan definisi tabel, kolom, dan indeks sebagai record di dalam engine sendiri
  - Bootstrap: halaman pertama, root katalog, versi skema
  - DDL sebagai transaksi: membuat indeks yang dapat di-rollback bersih oleh crash
- **Evolusi format**
  - Menambah kolom dengan default, menambah indeks, mengubah tipe
  - Gerbang versi katalog dan menolak membuka format yang lebih baru dari yang Anda kenal
  - Pembangunan indeks online: backfill, catch-up dari log, lalu swap
  - Skrip migrasi sebagai program teruji, dapat dilanjutkan, dan idempoten
- **Lab: lapisan tabel kecil**
  - Encoding baris dengan decoder yang sadar skema dan bitmap null
  - Indeks sekunder pada kolom string, dengan range scan diuji terhadap filter brute-force
  - Uji DDL: buat indeks, crash di tengah pembangunan, buka ulang, verifikasi tidak ada indeks parsial yang terlihat

### Modul 10: Kontrol Konkurensi, Latching, dan Deadlock (Minggu 10)

- **Dua jenis masalah konkurensi**
  - Latch: berumur pendek, fisik, melindungi halaman dan struktur indeks
  - Lock: berlingkup transaksi, logis, melindungi key dan rentang
  - Disiplin urutan lock, latch crabbing, dan latch coupling untuk penurunan B-tree
- **Lock manager**
  - Mode lock: shared, exclusive, intention share, intention exclusive
  - Matriks kompatibilitas, wait-for graph, dan deteksi siklus untuk memilih korban deadlock
  - Lock escalation, timeout, dan membatalkan transaksi yang memegang lock
  - Range lock atau predicate lock untuk perlindungan phantom, beserta biayanya
- **Struktur data konkuren di Go**
  - `sync.RWMutex` per halaman versus tabel lock ter-shard: jurang contention
  - Atomic, `sync.Pool` untuk buffer halaman, dan bug aliasing yang diundangnya
  - `-race` di CI, dan stress test yang benar-benar menghasilkan interleaving
  - Pembersihan goroutine per koneksi dan pembatalan berbasis context pada lock yang menunggu
- **Lab: beban kerja konkuren**
  - 32 penulis bersamaan melakukan transfer antar rekening, invariant: jumlahnya tidak pernah berubah
  - Sengaja suntikkan skenario deadlock dan pastikan tepat satu transaksi dibatalkan
  - Bandingkan throughput satu lock global, latch per halaman, dan pembacaan berbasis MVCC saja

### Modul 11: Memverifikasi Storage Engine (Minggu 11)

- **Kebenaran melampaui analisis statis**
  - Modul ini tentang verifikasi di lapisan persistensi, bukan linting atau type checking
  - Tiga klaim yang harus dibuktikan: tidak ada penulisan commit yang hilang, tidak ada struktur robek, pembacaan linearizable
  - Menyusun spesifikasi model: perlakukan engine sebagai map dengan transaksi lalu bandingkan dengannya
- **Fault injection dan pengujian crash**
  - Intersep setiap write dan fsync melalui interface yang dapat dipalsukan
  - Enumerasi titik crash secara menyeluruh untuk beban kecil, lalu sampling untuk beban lebih besar
  - Simulasikan torn write dengan memotong record atau membalik satu byte, lalu pastikan pemulihan menolak atau memperbaikinya
  - Replay deterministik dari seed yang gagal agar uji crash dapat direproduksi
- **Pengujian properti, model, dan diferensial**
  - Pemeriksaan linearizability API key-value dengan pemeriksa history (misalnya porcupine)
  - Generator beban acak dengan map bayangan Go dan shrinking untuk kasus kegagalan
  - Pengujian diferensial terhadap engine yang sudah ada (misalnya SQLite atau BoltDB) pada operasi yang sama
  - Benchmark sebagai regression test: jaga agar perubahan format tidak menggandakan amplifikasi tulis
- **Lab: suite verifikasi**
  - Enumerator titik crash atas beban 50 operasi dengan assertion pemulihan per titik
  - Uji linearizability untuk 8 klien bersamaan dengan campuran baca, tulis, dan delete
  - Job CI yang menjalankan seluruh suite dengan `-race` dan set seed tetap

### Modul 12: Proyek Akhir — Storage Engine Tertanam yang Lengkap (Minggu 12)

- **Ruang lingkup proyek**
  - Serahkan satu engine dari ujung ke ujung: pager, log, indeks, transaksi, pemulihan, dan CLI
  - Pilih arsitektur: B-tree dengan WAL, LSM-tree dengan manifest, atau hibrida terdokumentasi
  - Tulis dokumen arsitektur yang menyatakan kontrak format dan jaminannya
- **Luaran yang disyaratkan**
  - Format on-disk terdokumentasi dengan versi, tata letak halaman, dan diagram log record
  - `Put`, `Get`, `Delete`, `Scan` yang durable dengan tingkat isolasi yang dapat dikonfigurasi
  - Pemulihan yang dibuktikan suite uji titik crash, bukan satu uji manual
  - Endpoint metrik atau perintah benchmark yang melaporkan amplifikasi baca/tulis/ruang
  - Aturan kompatibilitas: perubahan format memerlukan migrasi dan golden-file test
  - README yang menyatakan janji secara tepat: apa yang bertahan setelah crash dan apa yang tidak
- **Fokus evaluasi**
  - Kebenaran di bawah fault injection pada setiap batas fsync
  - Dokumentasi trade-off dan batas yang diketahui secara jujur
  - Performa terukur pada beban kerja yang Anda tetapkan, dengan angka yang Anda prediksi
  - Pelapisan yang bersih: indeks yang dapat ditukar tanpa menyentuh log atau pager

## Proyek Akhir

Proyek akhir adalah sebuah storage engine tertanam yang lengkap, dibangun bertahap selama dua belas minggu dan diselesaikan di capstone. Peserta memilih satu arsitektur — B-tree berorientasi halaman dengan write-ahead logging, engine log-structured merge dengan manifest, atau hibrida terdokumentasi — dan menyerahkan engine dengan kontrak format yang dinyatakan, operasi key-value yang durable, isolasi transaksi yang dapat dikonfigurasi, serta jalur pemulihan yang diverifikasi alih-alih diklaim. Pengumpulan mencakup engine, suite verifikasinya, dan dokumen arsitektur yang diagramnya cocok dengan byte di disk: tata letak halaman, tata letak log record, struktur checkpoint, dan urutan pemulihan crash. Perintah benchmark harus melaporkan amplifikasi baca, amplifikasi tulis, dan amplifikasi ruang untuk beban kerja yang ditetapkan peserta dan diprediksi lebih dulu; evaluasi membandingkan prediksi dengan hasil pengukuran. Peserta mendemonstrasikan tiga hal secara langsung: crash yang disuntikkan pada batas fsync sembarang diikuti pemulihan yang berhasil, delapan klien bersamaan yang lolos pemeriksaan linearizability, serta satu pass kompaksi atau vacuum yang mereklamasi ruang tanpa melanggar snapshot pembaca. README adalah bagian dari luaran dan harus menyatakan dalam bahasa sederhana apa yang dijanjikan engine setelah crash dan di mana janji itu berakhir.

## Kriteria Penilaian

- **Tugas**: Sebelas lab (satu per modul dari Minggu 1 sampai Minggu 11), masing-masing dinilai berdasarkan apakah implementasi memenuhi invariant di bawah harness uji yang disediakan, apakah kegagalan dapat direproduksi dari seed yang dicatat, dan apakah peserta dapat menjelaskan angka biaya yang teramati (pembacaan halaman per lookup, byte tertulis per put, commit per detik per ukuran grup).
- **Proyek Akhir**: Dinilai berdasarkan kebenaran di bawah enumerator titik crash, pelapisan yang bersih antara pager, log, indeks, dan lapisan transaksi, ketepatan kontrak format yang didokumentasikan, selisih antara angka amplifikasi yang diprediksi dan diukur, serta kejelasan pernyataan durabilitas di README.
- **Partisipasi**: Peninjauan terhadap engine peserta lain: peninjau harus dapat membaca dokumen arsitektur, membuka file data dengan alat yang didokumentasikan, dan mengidentifikasi setidaknya satu celah antara jaminan yang dinyatakan dan pengujian yang mendukungnya.

## Referensi

- Dokumentasi Go: paket standard library `encoding/binary`, `hash/crc32`, `os`, `syscall` — https://pkg.go.dev/std
- Dokumentasi Go: The Go Memory Model — https://go.dev/ref/mem
- Blog Go: Profiling Go Programs — https://go.dev/blog/pprof
- Dokumentasi Go: Data Race Detector — https://go.dev/doc/articles/race_detector
- Dokumentasi Go: Fuzzing — https://go.dev/doc/fuzz/
- Makalah ARIES: Mohan et al., "ARIES: A Transaction Recovery Method Supporting Fine-Granularity Locking and Partial Rollbacks Using Write-Ahead Logging" — https://doi.org/10.1145/128765.128770
- Architecture of a Database System, Hellerstein, Stonebraker, Hamilton — https://doi.org/10.1561/1900000002
- Database Internals, Alex Petrov (O'Reilly) — https://www.databasedev.internals.org/
- Readings in Database Systems (Red Book), edisi ke-5 — http://www.redbook.io/
- SQLite: Atomic Commit In SQLite — https://www.sqlite.org/atomiccommit.html
- SQLite: Write-Ahead Logging — https://www.sqlite.org/wal.html
- Wiki RocksDB: Leveled Compaction dan Write Amplification — https://github.com/facebook/rocksdb/wiki/Leveled-Compaction
- LMDB: MDB Technical Information — https://www.lmdb.tech/doc/
- Porcupine: pemeriksa linearizability untuk Go — https://github.com/anishathalye/porcupine
- BoltDB (bbolt): penyimpanan key/value B+tree tertanam dalam Go — https://github.com/etcd-io/bbolt
