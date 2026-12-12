---
title: "Silabus Rekayasa Pemrograman Sisi Server Redis"
description: "Kurikulum lanjutan 12 minggu tentang kode yang berjalan di dalam Redis: model eksekusi single-threaded dan kontrak atomisitas, pemrograman Lua, semantik determinisme dan replikasi, batas performa script, library Redis Functions, pola berbasis event, internal modul C, serta pekerjaan pengujian, keamanan, dan rollout yang diperlukan untuk mengoperasikan kode sisi server di produksi."
category: "database"
technology: "redis"
difficulty: "advanced"
type: "syllabus"
locale: "id"
---

# Silabus Rekayasa Pemrograman Sisi Server Redis

## Ringkasan

Sebagian besar pengetahuan tentang Redis berhenti di baris perintah: `GET`, `INCR`, `ZADD`, mungkin sebuah pipeline. Pekerjaan rekayasa yang menarik justru dimulai satu lapis lebih dalam, ketika logika harus dieksekusi *di dalam* server. Pemeriksaan kuota yang harus membaca tiga key dan menulis dua tanpa race condition. Penghitung yang harus bertambah dan kedaluwarsa dalam satu tarikan napas. Jalur panas di mana tiga perjalanan bolak-balik jaringan lebih mahal daripada pekerjaannya sendiri. Pembaruan papan peringkat yang harus konsisten dengan penambahan ke stream. Redis menjawab semua ini dengan tiga alat berbeda — script Lua, library Functions, dan modul native — dan masing-masing membawa kontrak kebenaran, cerita deployment, dan mode kegagalan yang berbeda. Memilih alat yang salah jarang berakhir sebagai masalah performa; biasanya berakhir sebagai masalah integritas data yang baru ditemukan sebulan kemudian.

Kurikulum ini memperlakukan kode sisi server sebagai perangkat lunak produksi, bukan sebagai trik untuk menghemat satu round-trip. Materi di pasaran sudah terlalu banyak yang menampilkan `EVAL` lima baris lalu berhenti tepat di titik pertanyaan dimulai: apa yang terjadi ketika script berjalan terlalu lama, apa yang sebenarnya direplikasi ke replika, apa isi AOF setelah restart, bagaimana sebuah library diverifikasi dan di-rollback, bagaimana sebuah modul mempertahankan tipe datanya, dan siapa yang me-review kode yang kini dieksekusi pada thread yang sama dengan seluruh klien lain di instance tersebut. Pertanyaan-pertanyaan itulah kurikulumnya.

Alurnya disusun sengaja dan urutannya tidak bisa ditukar. Minggu 1 sampai 3 membangun model eksekusi: bagaimana event loop menyerialkan perintah, apa arti "atomik" sesungguhnya dibandingkan `MULTI`/`EXEC`, bagaimana error muncul ke permukaan, dan mengapa determinisme masih penting di era effects replication. Minggu 4 dan 5 beralih ke performa dan permukaan API modern — cache script, batas kompleksitas, risiko blocking, serta Redis Functions sebagai pengganti script lepas yang jauh lebih ramah deployment. Minggu 6 sampai 8 masuk lebih dalam daripada yang biasanya dibutuhkan tim dan karena itu sering dilewati: keyspace notification sebagai sumber event, API modul, dan sebuah modul C yang benar-benar bekerja dengan tipe data persisten miliknya sendiri. Minggu 9 sampai 11 adalah disiplin rekayasa yang menentukan apakah semua ini bertahan saat bertemu produksi: pengujian dan benchmarking, keamanan kode yang berjalan dengan akses data penuh, serta rollout beserta rollback-nya. Minggu 12 adalah proyek akhir yang mengirim library dan modul nyata, bukan notebook.

Peserta masuk dengan pengalaman mengoperasikan Redis: mereka pernah mengatur `maxmemory`, pernah membaca `SLOWLOG`, dan memahami replikasi pada tingkat "replika tertinggal". Keterampilan menulis Lua atau bahasa scripting kecil lainnya diharapkan ada, dan minggu-minggu modul mengasumsikan kemampuan membaca C serta men-debug proses build. Tidak diperlukan pengalaman menulis kode sisi server Redis sebelumnya — justru itu inti Minggu 1.

## Kurikulum

### Modul 1: Model Eksekusi dan Kontrak Atomisitas (Minggu 1)

- **Bagaimana Redis Mengeksekusi Apa Pun**
  - Event loop single-threaded: parsing perintah, eksekusi, dan penulisan balasan pada satu thread
  - Mengapa script yang lambat memblokir setiap klien lain, termasuk health check dan ACK replikasi
  - I/O thread (6.0+) serta apa yang benar-benar diparalelkan dan apa yang tidak — eksekusi perintah tetap serial
  - Thread latar yang memang ada: `fsync`, `lazyfree`, rewrite AOF, dan mengapa semuanya tidak menyelamatkan script yang memblokir
- **Arti Atomik Sesungguhnya**
  - Script sebagai satu unit yang tidak bisa diinterupsi: tidak ada perintah lain menyelip di antara penulisan pertama dan terakhir
  - Script versus `MULTI`/`EXEC`: tanpa abort `WATCH`, tanpa antrean, tanpa eksekusi parsial saat error
  - Script versus penguncian optimistik berbasis `WATCH`: kapan retry optimistik lebih murah daripada kode sisi server
  - Jaminan isolasi yang *tidak* diberikan Redis: tidak ada rollback atas penulisan sebelumnya ketika perintah berikutnya di dalam script gagal
- **Semantik Error**
  - Error saat kompilasi (script tidak pernah berjalan) versus error saat runtime (penulisan sebelumnya sudah diterapkan)
  - `redis.call` yang melempar error versus `redis.pcall` yang mengembalikan tabel error
  - Bagaimana error yang dilempar menyebar ke klien dan apa yang aman untuk di-retry
  - Interaksi `redis.setresp` dengan bentuk error pada RESP3
- **Sakelar Pembunuh dan Batasannya**
  - `lua-time-limit`: apa yang sebenarnya ia lakukan (menolak penulisan dan menjawab `BUSY`) dan apa yang tidak (menghentikan script)
  - `SCRIPT KILL` hanya berlaku untuk script yang belum menulis; setelah penulisan pertama, hanya `SHUTDOWN NOSAVE` yang tersisa
  - `FUNCTION KILL` dan pembatasan berbasis penulisan yang sama untuk pemanggilan function
- **Kapan Kode Sisi Server Adalah Jawaban yang Salah**
  - Join fan-out ke ribuan key, dan godaan `KEYS`/`SCAN` di dalam script
  - Apa pun yang membutuhkan I/O eksternal: pemanggilan jaringan, pembacaan disk, percabangan bergantung jam
  - Logika yang berubah setiap minggu dan butuh review kode untuk setiap perubahan — letakkan di aplikasi saja
- **Lab Praktik**: Reproduksi instance yang terblokir secara sengaja. Jalankan script loop 20 detik pada instance uji, amati klien lain menerima `BUSY`, coba `SCRIPT KILL`, lalu jelaskan secara tertulis mengapa percobaan itu gagal dan perintah apa satu-satunya yang tersisa

### Modul 2: Dasar-Dasar Scripting Lua (Minggu 2)

- **Siklus Hidup Script**
  - `EVAL script numkeys key... arg...` dan mengapa `numkeys` adalah fitur kebenaran, bukan formalitas
  - `SCRIPT LOAD` dan `EVALSHA`: cache script sebagai penyimpanan berbasis hash konten
  - `SCRIPT EXISTS` sebelum dispatch, dan error `NOSCRIPT` yang wajib ditangani setiap klien produksi
  - `SCRIPT FLUSH` (dengan `ASYNC`/`SYNC`) dan dampaknya terhadap retry yang sedang berjalan
- **Disiplin Key dan Argumen**
  - `KEYS` untuk key yang disentuh script, `ARGV` untuk sisanya
  - Mengapa nama key yang di-hardcode di dalam script rusak di Redis Cluster: server tidak bisa merutekan atau memvalidasinya
  - Hash tag pada nama key untuk memaksa co-location ketika script harus menyentuh beberapa key
  - `EVAL_RO` dan `FCALL_RO` untuk jalur baca-saja yang bisa dijalankan pada replika
- **API Lua-plus-Redis**
  - `redis.call` dan `redis.pcall` dengan bentuk perintah multi-argumen
  - Pemetaan tipe: string dan number Lua menjadi bulk string, `nil` menjadi null, tabel menjadi array multi-bulk
  - Jebakan pemotongan presisi: angka Redis menjadi float di Lua, sehingga penghitung besar kehilangan presisi saat bolak-balik
  - `redis.status_reply`, `redis.error_reply`, dan menyusun balasan berbentuk rapi untuk klien
- **Sandbox**
  - Global yang diblokir: tanpa `os`, `io`, `require`, `loadfile`, tanpa akses filesystem atau jaringan
  - Yang tersisa: `cjson`, `cmsgpack`, `struct`, `bit`, `string`, `math`, `table`
  - `math.random` dan `redis.randomseed` — bisa dipakai, tetapi hanya bisa dipertanggungjawabkan di bawah effects replication
  - Script minimal yang mengembalikan struktur stabil untuk dikonsumsi klien
- **Lab Praktik**: Implementasikan script `CHECK_AND_SET` yang membandingkan string versi tersimpan dan menukar payload dalam satu langkah, termasuk penanganan `NOSCRIPT` dan jalur pemanasan `SCRIPT LOAD` di sisi klien

### Modul 3: Determinisme, Replikasi, dan Kebenaran (Minggu 3)

- **Bagaimana Efek Sampai ke Replika**
  - Replikasi verbatim (historis) versus effects replication (`redis.replicate_commands()` dan menjadi default sejak 5.0)
  - Mengapa effects replication melegalkan `TIME`, `SRANDMEMBER`, dan urutan iterasi di dalam script
  - Konsekuensi pada AOF: yang dipersistenkan adalah efeknya, bukan script-nya
  - `redis.set_repl` untuk menekan atau memaksa propagasi, dan lubang replikasi yang bisa dibukanya
- **Menulis Script yang Tetap Benar**
  - Operasi idempoten dan mengapa pengiriman at-least-once menuntutnya
  - Menghindari pembacaan jam dinding di tempat yang hasilnya harus dapat direproduksi saat failover
  - Bahaya urutan: urutan `SMEMBERS` dan iterasi hash bukan jaminan untuk mendasari logika
  - Pemodelan kegagalan parsial: memutuskan, per perintah, apakah error berarti abort atau perbaikan
- **Interaksi Deadline dan Kedaluwarsa**
  - `PEXPIRE` di dalam script versus `SET ... PX`: keduanya atomik, berbeda dalam keteramatan
  - Key yang kedaluwarsa di tengah script: apa yang dilihat script dan bagaimana expiry aktif berinteraksi
  - Menggunakan `TIME` untuk penghitung berbasis jendela dan cerita clock-skew antar replika
- **Stabilitas Bentuk Balasan**
  - Perbedaan balasan RESP2 versus RESP3 untuk map, set, dan double
  - Membungkus hasil agar peningkatan library klien tidak merusak parsing
  - Teks pesan error sebagai API implisit — versikan secara sengaja
- **Lab Praktik**: Ambil script yang menggunakan `TIME` dan urutan `SMEMBERS`, buat ia deterministik tanpa mengubah perilaku eksternalnya, lalu buktikan ekuivalensinya dengan memutar ulang rekaman aliran perintah terhadap primary dan replika serta membandingkan hasilnya

### Modul 4: Rekayasa Performa Script (Minggu 4)

- **Cache dan Mode Kegagalannya**
  - Mengapa `EVALSHA` adalah jalur produksi default, dan biaya jaringan `EVAL` dengan body penuh
  - Badai `NOSCRIPT` setelah failover ke node baru atau setelah `SCRIPT FLUSH`: retry dengan backoff, bukan loop rapat
  - Memuat script lebih awal saat aplikasi mulai; menjaga body tetap kecil dan stabil
  - Biaya cache setelah script dihapus — lakukan flush ketika sebuah versi dipensiunkan
- **Kompleksitas Adalah Anggaran Sesungguhnya**
  - Kerja per key harus tetap O(1) atau O(log N); hampir tidak ada yang lain bisa dipertahankan pada thread bersama
  - Perintah yang tidak boleh muncul di dalam script: `KEYS`, `SCAN`, `HGETALL` pada hash besar, `SMEMBERS` tanpa batas
  - Membatasi kumpulan hasil dengan argumen bergaya `LIMIT` yang dikirim dari klien
  - Memperkirakan latensi script dari kompleksitas perintah sebelum pernah di-deploy
- **Mengukur, Bukan Menebak**
  - `redis-benchmark` dengan `EVALSHA` dan cache hangat, pada kedalaman pipeline yang realistis
  - `SLOWLOG` dan `LATENCY HISTORY` di sekitar jendela eksekusi script
  - Membandingkan script dengan kode klien tiga round-trip yang setara pada perangkat keras yang sama
  - Menafsirkan titik silang: kapan round-trip bukan lagi bottleneck
- **Men-debug Kode Sisi Server**
  - Level `redis.log` dan mengapa log adalah satu-satunya kanal debugging yang tahan lama di produksi
  - `redis-cli --ldb` dan `--ldb-sync-mode`: breakpoint, stepping, dan keamanan mode sinkron
  - `redis.breakpoint` dan `redis.debug` sebagai alat sementara yang tidak boleh ikut terkirim
- **Lab Praktik**: Ambil script agregasi naif berbasis `HGETALL`, beri batas, lalu benchmark kedua versi pada 5.000 permintaan per detik dan laporkan selisih p99 beserta perubahan kebenaran yang dipaksa oleh pembatasan tersebut

### Modul 5: Redis Functions — Library sebagai Kode yang Dapat Di-deploy (Minggu 5)

- **Perubahan Model**
  - Functions sebagai kode bernama, persisten, dan berversi, bukan body yang di-cache berdasarkan hash
  - Sumber library dengan shebang: `#!lua name=quotas` dan `redis.register_function`
  - `FCALL` dan `FCALL_RO` versus `EVAL`: titik masuk bernama, deklarasi key eksplisit
  - Mengapa library bertahan melewati restart sementara cache script tidak
- **Siklus Hidup dan Distribusi**
  - `FUNCTION LOAD` (dengan `REPLACE`), `FUNCTION LIST`, `FUNCTION DUMP`, `FUNCTION RESTORE`
  - Persistensi: payload library hidup di RDB dan AOF, sehingga restart memulihkannya
  - Strategi versi: mengganti di tempat versus nama library baru dengan jendela dua versi berjalan bersamaan
  - `FUNCTION STATS` untuk jumlah pemanggilan per function dan visibilitas script yang sedang berjalan
- **Flag yang Menyandikan Niat**
  - `no-writes` dan `allow-oom`, `allow-stale`, `no-cluster` — serta kelas bug yang dicegah masing-masing
  - Mendeklarasikan key dengan benar agar `FCALL_RO` berjalan di replika dan routing cluster bekerja
  - Apa yang terjadi ketika function bertanda `no-writes` mencoba menulis
- **Mesin JavaScript (7.2+)**
  - `V8_SCRIPT` sebagai mesin alternatif dan perbedaan permukaan API yang perlu diketahui
  - Di mana Lua tetap menjadi default yang lebih aman: jejak memori, perkakas, dan pola komunitas
  - Mencampur mesin dalam satu instance
- **Migrasi dari Script Lepas**
  - Memetakan call site `EVALSHA` yang ada ke function bernama tanpa mengubah perilaku klien
  - Jendela dua implementasi: menjalankan versi script dan function berdampingan
  - Menghapus jalur script lama hanya setelah function terbukti setara di produksi
- **Lab Praktik**: Ubah script Minggu 2 menjadi library dengan dua function terdaftar, satu baca-saja, lalu tunjukkan pembacaan replika lewat `FCALL_RO`, perjalanan bolak-balik `FUNCTION DUMP`/`RESTORE`, dan restart penuh dengan library tetap utuh

### Modul 6: Pola Sisi Server Berbasis Event (Minggu 6)

- **Batas dari Apa yang Tersedia**
  - Tidak ada callback pengguna di dalam server: Redis tidak memanggil kode Anda saat sebuah key berubah
  - Keyspace notification sebagai sumber event yang didukung, beserta pengiriman at-most-once-nya
  - Stream sebagai pelengkap yang tahan lama ketika sebuah event tidak boleh hilang
  - Mengapa desain "trigger" harus berbasis consumer, dan implikasinya terhadap urutan
- **Notifikasi Keyspace dan Keyevent**
  - Komposisi flag `notify-keyspace-events` (`K`, `E`, `g`, `$`, `l`, `s`, `h`, `z`, `x`, `e`, `m`, `n`, `A`)
  - Berlangganan ke `__keyspace@0__:orders:*` versus `__keyevent@0__:expired`
  - Event expired dan evicted sebagai dasar alur kerja yang digerakkan kedaluwarsa
  - Langganan di seluruh cluster: Pub/Sub sharded dan realitas cakupan per node
- **Membuat Alur Event Andal**
  - Penanganan at-least-once dengan consumer idempoten dan key dedupe
  - Urutan: urutan per key tidak dijamin antar shard — desainlah untuk itu atau gagal secara berisik
  - Backpressure: kapan consumer tertinggal, dan metrik lag yang wajib ada
  - Rekonsiliasi event yang hilang dengan penyapuan periodik alih-alih berpura-pura notifikasi itu andal
- **Pola Sisi Server Kanonik**
  - Rate limiting sliding-window dan token-bucket dengan read-modify-write atomik
  - Distributed lock dengan fencing token, dan race saat failover yang dilewatkan hampir semua tutorial
  - Deduplikasi dan jalur penulisan mendekati exactly-once dengan set plus TTL
  - Priority queue dan delayed job lewat sorted set dengan pengambilan klaim atomik
- **Lab Praktik**: Bangun sistem reservasi yang digerakkan kedaluwarsa — klaim atomik sisi server, consumer keyspace notification untuk pelepasan saat kedaluwarsa, dan penyapuan rekonsiliasi — lalu matikan consumer di tengah jalan dan tunjukkan sistem memulihkan diri

### Modul 7: Modul — Memperluas Server Itu Sendiri (Minggu 7)

- **Apa yang Bisa Dilakukan Modul dan Tidak Bisa Dilakukan Script**
  - Perintah baru dengan arity, flag, dan kategori ACL miliknya sendiri
  - Tipe data baru dengan encoding kustom dan persistensi native
  - Perintah blocking, emisi event keyspace, dan hook yang sadar cluster
  - Biayanya: biner native di dalam proses server, dengan potensi crash native
- **Permukaan API**
  - `RedisModule_OnLoad`: mendaftarkan perintah, tipe, dan penangan event
  - Parsing argumen: `RedisModule_StringPtrLen`, `RedisModule_LongLong`, dan balasan bertipe aman
  - Keluarga `RedisModule_ReplyWith*` dan penyajian ganda RESP2/RESP3
  - Emisi notifikasi keyspace dan `RedisModule_SubscribeToKeyspaceEvents`
- **Tipe Data Kustom**
  - `RedisModuleTypeMethods`: free, free_effort, mem_usage, digest, dan callback RDB/AOF
  - `rdb_load`, `rdb_save`, `aof_rewrite` — tipe tanpa ketiganya adalah bug kehilangan data
  - Disiplin akuntansi memori: `RedisModule_Alloc`/`Calloc`/`Free` agar `MEMORY USAGE` tetap jujur
  - Digest untuk pemeriksaan konsistensi replikasi
- **Thread, Blocking, dan Cluster**
  - Konteks thread-safe dan aturan menyentuh key di luar thread utama
  - Perintah blocking dan kontrak reply-later
  - Hook cluster untuk migrasi slot dan penolakan perintah lintas slot
- **Memilih Alat yang Tepat**
  - Matriks keputusan antara script, function, dan modul pada biaya deployment, kemampuan, dan radius dampak
  - Mengapa sebagian besar tim sebaiknya berhenti di function dan hanya menyentuh modul bila ada kebutuhan struktur data
  - Survei ekosistem: bagaimana RediSearch, JSON, TimeSeries, dan vector set dibangun di atas API ini
- **Lab Praktik**: Baca kontrak type-method dari modul open-source yang ada, lalu tulis catatan desain satu halaman yang membenarkan modul versus function untuk tiga fitur yang diusulkan, lengkap dengan konsekuensi persistensi dan upgrade-nya

### Modul 8: Membangun dan Mempersistenkan Modul C (Minggu 8)

- **Kerangka Proyek**
  - Tata letak repositori, `CMakeLists.txt`, dan menautkan hanya terhadap `redismodule.h`
  - Disiplin simbol dan ABI: API modul adalah tabel fungsi, bukan library yang ditautkan
  - Memuat dengan `loadmodule` di `redis.conf` dan memverifikasi lewat `MODULE LIST`
  - Flag build yang penting: tanpa `-march=native` pada artefak yang dikirim ke produksi
- **Perintah Pertama**
  - `RedisModule_CreateCommand` dengan nama, entry point, arity, dan flag
  - Memisahkan key dari argumen dengan benar agar routing cluster dan ACL bekerja
  - Mengirim error dengan `RedisModule_ReplyWithError` dan kode error yang stabil
  - Mendaftarkan kategori ACL agar operator bisa memberi izin secara sempit
- **Tipe Data C, dari Awal sampai Akhir**
  - Mengalokasikan tipe dan membuat key dengan `RedisModule_OpenKey`/`ModuleTypeSetValue`
  - Struct terenkapsulasi dengan penghitung, peralihan jendela, dan pertumbuhan terbatas
  - Implementasi `mem_usage`, karena tipe yang melaporkan memori terlalu rendah merusak akurasi eviction
  - Perjalanan bolak-balik `rdb_save`/`rdb_load` dan `aof_rewrite` untuk kebenaran persistensi
- **Mengeraskan Kode Native**
  - Setiap alokasi diperiksa; tanpa rekursi tanpa batas; panjang input divalidasi sebelum dipakai
  - Menghindari pekerjaan blocking di thread utama, dan lock yang diperlukan bila harus
  - Fuzzing jalur parsing argumen dan persistensi di CI
  - Pertahanan terhadap bug modul klasik: membebaskan nilai yang masih direferensikan key lain
- **Lab Praktik**: Implementasikan tipe data modul `quota.counter` dengan `QC.INCRBY`, peralihan jendela yang tidak bergantung TTL, persistensi RDB, dan uji restart yang membuktikan nilai, batas jendela, serta TTL semuanya bertahan melewati `DEBUG RELOAD`

### Modul 9: Pengujian, Benchmarking, dan Integrasi Berkelanjutan (Minggu 9)

- **Harness Uji yang Deterministik**
  - Redis sekali pakai per suite: container, port efemeral, `FLUSHALL` antar kasus uji
  - Memuat library dan modul sebagai bagian dari setup uji, bukan langkah manual
  - Menguji jalur error: arity salah, tipe salah, OOM, dan `NOSCRIPT`
  - Menguji *bentuk* balasan, bukan hanya nilainya, agar perubahan RESP3 tertangkap
- **Uji Konkurensi dan Atomisitas**
  - Membuktikan atomisitas dengan N klien konkuren menghantam satu key panas dan satu invarian penghitung
  - Menguji jalur failover: promosikan replika, putar ulang beban kerja, verifikasi invarian tetap terjaga
  - Menguji pembacaan replika lewat `FCALL_RO` dan menerima staleness terbatas secara eksplisit
  - Memanipulasi jam untuk peralihan jendela: suntikkan waktu di tempat desain mengizinkannya
- **Benchmark yang Jujur**
  - Perintah kustom `redis-benchmark` dan `memtier_benchmark` untuk beban campuran
  - Mengisolasi kontribusi script: keyspace sama, payload sama, cache hangat
  - Persentil latensi di atas throughput sebagai metrik utama pada server single-threaded
  - Apa yang wajib dinyatakan sebuah benchmark agar dipercaya: ukuran instance, kedalaman pipeline, payload, dan kardinalitas keyspace
- **Gerbang CI**
  - Lint untuk Lua dan C, plus pemeriksaan bahwa tidak ada script memuat `KEYS` atau `SCAN`
  - Uji anggaran kompleksitas dengan asersi waktu dan margin yang longgar
  - Uji modul terhadap setiap versi mayor Redis yang didukung, karena API tumbuh dan tidak pernah menyusut
  - Provenance artefak: penandatanganan, checksum, dan build yang dapat direproduksi
- **Lab Praktik**: Kirim pipeline CI untuk modul Minggu 8 yang membangun secara reprodusibel, menjalankan suite persistensi dan atomisitas terhadap dua versi Redis, menerbitkan artefak bertanda tangan, dan menggagalkan build ketika anggaran waktu terlampaui

### Modul 10: Keamanan Kode yang Berjalan di Dalam Server (Minggu 10)

- **Apa yang Dilindungi Sandbox dan Apa yang Tidak**
  - Global Lua yang diblokir menghentikan akses filesystem dan jaringan — tetapi tidak menghentikan pembacaan setiap key yang bisa dinamai
  - Script adalah batas hak istimewa yang Anda ciptakan sendiri; Redis tidak punya pembatasan key per script secara default
  - Modul tidak punya sandbox sama sekali: modul adalah kode native dengan otoritas penuh atas proses
- **Kontrol Akses yang Benar-Benar Berlaku**
  - Kategori ACL dan pemberian izin per perintah untuk `EVAL`, `EVALSHA`, `FCALL`
  - Selektor pola key untuk membatasi pemanggil pada prefiksnya, dan jalur kebocoran yang melewatinya
  - Menonaktifkan `EVAL` sepenuhnya di tempat function menjadi satu-satunya permukaan yang disetujui
  - Pengguna per tenant, dan mengapa kredensial bersama menjadikan setiap script pembaca lintas tenant
- **Memperlakukan Script sebagai Kode yang Di-review**
  - Review wajib untuk apa pun yang di-deploy ke dalam server, dengan diff tersimpan di repositori
  - Jangan pernah menyusun key dari `ARGV`: itu mengubah input pengguna menjadi akses data
  - Membatasi input (jumlah key maksimum, panjang payload maksimum) sebelum script mengalokasikan apa pun
  - Provenance atas apa yang benar-benar dimuat: `FUNCTION LIST WITHCODE` dalam audit produksi
- **Denial of Service dan Skenario Server Macet**
  - Loop tanpa batas, kerja string kuadratik, dan payload balasan raksasa sebagai bug ketersediaan
  - `lua-time-limit`, `BUSY`, dan opsi nyata operator setelah sebuah penulisan terjadi
  - Payload AOF dan RDB sebagai permukaan rantai pasok: memulihkan library yang tidak pernah Anda review
  - Entri runbook untuk script macet, OOM di dalam script, dan perintah modul yang lepas kendali
- **Lab Praktik**: Lakukan review adversarial atas library kuota yang sengaja dibuat rentan — temukan injeksi penyusunan key, loop tanpa batas, dan batas ACL yang hilang — lalu kirim versi yang sudah diperkeras dengan uji yang gagal pada cacat aslinya

### Modul 11: Deployment, Siklus Hidup, dan Operasi (Minggu 11)

- **Mengirim Kode Sisi Server**
  - Pemuatan saat boot: urutan di `redis.conf`, semantik kegagalan ketika library gagal dimuat
  - Deployment idempoten: `FUNCTION LOAD REPLACE` versus membuat library berversi
  - Mengoordinasikan rollout dengan deploy aplikasi agar tidak ada klien memanggil function yang belum ada
  - Konfigurasi sebagai kode, dan aturan paritas lingkungan yang menjaga staging tetap jujur
- **Rollout dan Rollback**
  - Dua versi berjalan bersamaan di balik nama berbeda, dengan key sakelar di sisi server
  - Rollback library tanpa me-restart instance: hapus, lalu muat ulang sumber sebelumnya
  - Rollback modul: butuh restart, jadi rencanakan jendela pemeliharaan sebelum mengirim
  - Kompatibilitas format data: modul yang di-downgrade tetap harus membaca apa yang ditulis versi lebih baru
- **Cluster dan Skala**
  - Mendistribusikan library dan modul ke setiap node, lalu memverifikasi dengan `FUNCTION LIST`
  - Co-location key lewat hash tag sebagai batasan desain, bukan renungan setelahnya
  - Perilaku migrasi slot ketika script atau function menyentuh beberapa key
  - Titik pemeriksaan kapasitas: memastikan setiap node baru boot dengan kode yang sama
- **Keteramatan**
  - `FUNCTION STATS`, `INFO commandstats`, dan latensi per perintah dari `LATENCY HISTORY`
  - Dashboard tingkat error yang dikunci pada kode error stabil, bukan pada teks pesan
  - Alert atas balasan `BUSY`, percobaan `SCRIPT KILL`, dan latensi perintah modul
  - Mengorelasikan regresi latensi dengan perubahan versi library memakai penanda deploy
- **Runbook dan On-Call**
  - Empat insiden yang ditemui setiap tim: script macet, OOM saat script, badai `NOSCRIPT`, perintah modul lepas kendali
  - Tabel keputusan kill versus failover versus restart, beserta konsekuensi kehilangan data masing-masing
  - Pertanyaan review pasca-insiden yang khusus untuk kode sisi server
  - Mendokumentasikan apa yang dilakukan kode terhadap model data, untuk engineer yang mewarisinya
- **Lab Praktik**: Latih rollout library yang buruk pada cluster tiga node — deploy versi dengan loop blocking, deteksi dari `FUNCTION STATS` dan alert, rollback tanpa downtime, lalu susun linimasa insiden beserta metrik yang paling dulu menangkapnya

### Modul 12: Proyek Akhir — Platform Ekstensi Sisi Server (Minggu 12)

- **Kebutuhan dan Review Desain**
  - Kebutuhan fungsional: alokasi kuota atomik, peralihan jendela, jalur pelaporan baca-saja
  - Kebutuhan non-fungsional: anggaran overhead p99, tanpa restart tak terencana, persistensi tahan restart
  - Keputusan perkakas: logika mana yang masuk library function, mana yang masuk modul, mana yang tetap di aplikasi
  - Mode kegagalan dan runbook yang dibutuhkan masing-masing sebelum satu baris kode ditulis
- **Bangun dan Perkeras**
  - Library Lua dengan function bernama, key terdeklarasi, dan `no-writes` pada jalur pelaporan
  - Modul C penyedia tipe penghitung kompak dengan persistensi RDB/AOF dan akuntansi memori yang akurat
  - Lapisan klien dengan penanganan `NOSCRIPT`/`NOLOGS`, input terbatas, dan kode error terstruktur
  - Suite uji yang mencakup atomisitas di bawah konkurensi, pembacaan replika, restart, dan jalur OOM
- **Presentasikan dan Pertahankan**
  - Overhead terukur setiap entry point terhadap baseline perintah langsung
  - Demonstrasi rollback langsung, library maupun modul
  - Temuan review keamanan dan bagaimana setiap temuan ditutup
  - Runbook satu halaman yang bisa diikuti engineer on-call tanpa kehadiran penulisnya

## Proyek Akhir

Peserta membangun dan mengoperasikan **QuotaGuard**, sebuah ekstensi sisi server yang menyediakan penegakan kuota per tenant secara atomik untuk API multi-tenant. Ia dikirim dalam dua bagian. Pertama, library Redis Functions `#!lua name=quotaguard` yang mengekspos `quota.consume` (check-and-decrement multi-key atomik dengan peralihan jendela), `quota.inspect` (baca-saja, aman di replika), dan `quota.reset` (administratif, dibatasi ACL). Kedua, modul C kecil `quota.counter` yang menyimpan penghitung jendela tetap yang kompak dengan encoding sendiri, pelaporan memori akurat, peralihan yang tidak bergantung TTL, dan persistensi RDB serta AOF yang benar sehingga batas jendela bertahan melewati restart.

Hasil akhirnya adalah sistem yang ter-deploy, bukan kumpulan script di repositori. Ia harus memuat: laporan benchmark yang membandingkan setiap entry point dengan implementasi round-trip sisi klien yang setara, dengan p50 dan p99 pada beban yang dinyatakan; uji konkurensi yang menjalankan invarian pada sedikitnya lima puluh klien simultan dan membuktikan kuota tidak pernah terambil melebihi batas; uji restart yang menunjukkan nilai, batas jendela, dan kedaluwarsa tetap utuh setelah `DEBUG RELOAD` dan setelah failover ke replika; review keamanan yang mendokumentasikan batas ACL per tenant dan desain yang ditolak karena akan menyusun key dari input pengguna; rekaman latihan rollback dari awal sampai akhir; serta dashboard dengan `FUNCTION STATS`, hitungan `BUSY`, latensi perintah, dan memori modul.

Multi-tenancy harus nyata: sedikitnya tiga tenant simulasi pada satu instance, dibatasi oleh pola key ACL, dengan percobaan keluar dari prefiks yang gagal dan tercatat. Penilaian memberi bobot besar pada artefak operasional — kuota yang cepat dan benar tetapi tidak bisa di-rollback, atau yang tipenya rusak saat reload, tidak lulus, berapa pun angka benchmark-nya.

## Kriteria Penilaian

- **Lab Mingguan (40%)**: Dua belas lab, masing-masing dinilai berdasarkan apakah pengukuran atau demonstrasi yang dinyatakan benar-benar dihasilkan. Lab yang melaporkan kode itu cepat tanpa persentil dari beban yang dinyatakan, atau mengklaim persistensi bekerja tanpa uji restart, tidak mendapat nilai. Lab 3, 8, dan 10 (determinisme, persistensi modul, review adversarial) berbobot ganda karena di situlah kesalahan produksi yang mahal berada.
- **Review Desain — Pemilihan Alat (15%)**: Pembelaan tertulis atas logika mana yang masuk script, mana yang masuk function, dan mana yang menjadi kode native, dengan biaya deployment dan radius dampak setiap pilihan dinyatakan eksplisit. Reviewer menguji keputusan yang diambil secara default; "kami memakai modul karena lebih cepat" tanpa pengukuran tidak lulus.
- **Kesiapan Operasional (20%)**: Rollback yang didemonstrasikan untuk library maupun modul, cakupan alert untuk `BUSY` dan tingkat error, persistensi tahan restart yang dibuktikan dengan uji, serta runbook yang bisa diikuti reviewer tanpa pendampingan. Dinilai dari demonstrasi langsung, bukan hanya dari dokumen.
- **Proyek Akhir (20%)**: Kebenaran penegakan kuota atomik di bawah konkurensi, isolasi tenant yang diverifikasi melalui percobaan keluar prefiks, persistensi yang diverifikasi melewati restart dan failover, overhead terukur terhadap baseline, dan rollback bersih tanpa permintaan gagal.
- **Kualitas Kode dan Keamanan (5%)**: Tidak ada key yang disusun dari argumen, input terbatas, alokasi diperiksa di C, key terdeklarasi pada setiap function, dan tidak ada `KEYS`/`SCAN` di dalam kode sisi server.

## Referensi

- Dokumentasi Redis — Programmability: <https://redis.io/docs/latest/develop/programmability/>
- Dokumentasi Redis — Scripting dengan Lua: `EVAL`, `EVALSHA`, `SCRIPT LOAD`, `SCRIPT KILL`, `redis.call`, `redis.pcall`
- Dokumentasi Redis — Functions: `FUNCTION LOAD`, `FCALL`, `FUNCTION DUMP`, `FUNCTION RESTORE`, `FUNCTION STATS`
- Dokumentasi Redis — Referensi Modules API: <https://redis.io/docs/latest/develop/reference/modules/>
- Dokumentasi Redis — Keyspace notification dan `notify-keyspace-events`
- Dokumentasi Redis — Replikasi, effects replication, dan format AOF
- Sumber Redis — `scripting.c`, `function_lua.c`, `module.c` (acuan otoritatif ketika dokumentasi kurang rinci)
- Contoh Redis Modules SDK dan header `redismodule.h`, termasuk kontrak type-methods
- Redis University — RU202 (Redis Streams) dan RU102 (Redis untuk pengembang) unit programmability
- Kleppmann, *Designing Data-Intensive Applications* — atomisitas, idempotensi, dan pengiriman at-least-once
- Blog Redis — catatan produksi tentang performa scripting, pengembangan modul, dan postmortem kegagalan
