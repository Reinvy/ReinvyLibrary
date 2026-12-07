---
title: "Panduan Migrasi dan Upgrade Redis Tanpa Downtime"
description: "Memindahkan dan meng-upgrade Redis produksi tanpa memutus jalur tulis: upgrade versi bergulir dengan replika lebih dulu, migrasi standalone ke cluster, transfer data berbasis replikasi, cutover terukur, pemeriksaan kesetaraan data, dan rollback yang sudah dilatih."
category: "database"
technology: "redis"
difficulty: "advanced"
type: "guide"
locale: "id"
---

# Panduan Migrasi dan Upgrade Redis Tanpa Downtime

## Pendahuluan

Setiap deployment Redis pada akhirnya harus dipindahkan: upgrade versi mayor untuk perbaikan keamanan, instance standalone yang sudah melampaui kapasitas satu mesin, perpindahan layanan terkelola, atau konsolidasi datastore. Ini adalah operasi dengan radius dampak terbesar, karena mode kegagalannya bukan query yang lambat — melainkan cache kosong pada trafik puncak, jalur tulis ganda dengan dua kumpulan data yang menyimpang, atau node target yang memuat file RDB yang tidak dapat dibaca oleh versi servernya.

Migrasi bukan satu peristiwa tunggal. Migrasi adalah empat risiko terpisah yang sering dicampur: transfer data, perubahan topologi, perubahan versi, dan pengalihan klien. Panduan ini memperlakukan keempatnya sebagai tahap independen, masing-masing dengan sinyal keberhasilan dan kriteria pembatalannya sendiri, dan menuntut satu sifat di sepanjang proses: pada setiap saat hanya ada tepat satu penulis otoritatif, dan selalu ada jalur untuk kembali.

Strategi di sini mengasumsikan Anda mengendalikan sumber maupun target. Layanan terkelola yang memblokir `REPLICAOF`, `DEBUG`, atau perintah admin memerlukan strategi dual-write pada Langkah 5 alih-alih replikasi, dan batasan itu harus ditemukan pada langkah inventaris, bukan saat cutover.

## Praktik Terbaik

### 1. Tulis kontrak migrasi sebelum menyentuh satu node pun

Nyatakan target pemulihan dan kriteria pembatalan secara tertulis: durasi pembekuan tulis yang dapat diterima (sering kali di bawah lima detik), kehilangan data maksimum yang dapat ditoleransi (hitungan menit penulisan), periode soak sebelum dekomisioning, dan sinyal persis yang berarti "batalkan dan rollback". Migrasi tanpa pemicu rollback tertulis akan berubah menjadi improvisasi pada pukul dua pagi.

### 2. Upgrade replika sebelum master, satu node setiap kali

Upgrade bergulir berhasil karena replika dapat bergabung kembali ke master yang menjalankan versi lebih lama — kompatibilitas protokol replikasi lebih toleran daripada kompatibilitas file RDB. Upgrade semua replika, verifikasi kesehatan replikasi, paksa failover agar replika yang sudah di-upgrade menjadi master, lalu upgrade master lama dan gabungkan kembali sebagai replika. Jangan pernah mematikan satu-satunya master lebih dulu.

### 3. Periksa arah kompatibilitas versi RDB secara eksplisit

File RDB hanya kompatibel ke depan: server yang lebih baru biasanya dapat membaca file lama, tetapi server lama tidak dapat membaca file baru. Menyalin RDB dari node 7.x ke node 6.2 menghasilkan kegagalan pemuatan pada saat paling buruk. Muat RDB produksi ke node sementara dengan versi target dan jalankan `redis-check-rdb` sebelum merencanakan apa pun.

### 4. Audit kompatibilitas perintah dan modul sejak awal

Upgrade versi menghapus perintah yang sudah usang, mengubah nilai bawaan `CONFIG`, dan mengganti nama opsi. Rekam permukaan yang ada dengan `COMMAND DOCS` dan `MODULE LIST`, lalu bandingkan dengan ekspektasi versi target. Modul yang dikompilasi terhadap ABI lama akan menolak dimuat setelah upgrade dan membawa serta seluruh dataset — biner modul harus dibangun ulang untuk versi target yang tepat.

### 5. Pindahkan data dengan replikasi, bukan dengan loop salin

Loop apa pun yang membaca kunci dan menulisnya ke tempat lain akan kehilangan data di bawah penulisan bersamaan dan menambah latensi sebanding ukuran dataset. Gunakan mekanisme server sendiri: `REPLICAOF` untuk perpindahan versi yang sama, `redis-cli --cluster import` untuk standalone ke cluster, dan alat tingkat shard yang mapan untuk perpindahan cluster lintas versi. Keduanya mengalirkan snapshot konsisten lalu menerapkan aliran perintah langsung, satu-satunya cara untuk konvergen pada dataset yang terus bergerak.

### 6. Verifikasi konvergensi dengan sinyal terukur

"Replika melaporkan terhubung" bukanlah verifikasi. Wajibkan tiga pemeriksaan independen: kesamaan offset replikasi antara master dan target, jumlah kunci per basis data yang cocok (`DBSIZE` per DB, atau jumlah per slot untuk cluster), dan kesamaan nilai sampel — ambil beberapa ratus kunci acak dengan `SCAN` lalu bandingkan nilai terserialisasi menggunakan `DUMP`. Perbandingan dump bersifat eksak dan menangkap penyimpangan encoding yang tidak terlihat oleh jumlah kunci.

### 7. Lakukan cutover dengan pembekuan, bukan dengan harapan

Jendela pengalihan seharusnya berupa jeda tulis yang disengaja, bukan perlombaan. `CLIENT PAUSE WRITE` pada sumber menghentikan penulisan sambil membiarkan pembacaan berjalan; jeda singkat (beberapa detik) memberi target waktu menyelesaikan penerapan aliran, lalu Anda mempromosikannya dan mengarahkan ulang klien. Pahami semantiknya sebelum bergantung padanya: jeda dibatasi waktu, perintah klien yang melampaui jendela jeda menerima error, dan klien harus memiliki logika retry yang mampu menoleransi ledakan error singkat.

### 8. Gunakan dual-write dan shadow-read saat replikasi mustahil

Jika sumber tidak dapat menjadi sumber replikasi — layanan terkelola yang melarang `REPLICAOF`, atau datastore non-Redis — migrasikan melalui aplikasi. Tulis ke kedua penyimpanan, baca dari yang lama, dan bandingkan hit serta miss di latar belakang. Setelah itu geser pembacaan, lalu penulisan. Cara ini lebih lambat dan menuntut penanganan cermat untuk penulisan yang berhasil di satu penyimpanan tetapi gagal di yang lain, karena itulah jalur tulis harus mentoleransi kegagalan satu penyimpanan selama transisi.

### 9. Biarkan jalur balik terbuka hingga soak berakhir

Sepanjang periode soak, instance lama harus dapat menerima data kembali. Pada pendekatan replikasi, artinya mengarahkan master lama sebagai replika dari node baru, sehingga rollback menjadi promosi, bukan pemulihan. Uji jalur balik dalam gladi — rollback yang belum diuji bukanlah rollback.

### 10. Migrasikan konfigurasi, bukan hanya kunci

`maxmemory`, kebijakan eviction, `appendonly` dan kebijakan fsync, ACL, flag notifikasi keyspace, `notify-keyspace-events`, `timeout`, batas output-buffer klien, dan pengaturan khusus cluster semuanya mengubah perilaku. Migrasi yang menyalin data tetapi membiarkan target pada konfigurasi bawaan akan lolos setiap pemeriksaan data lalu diam-diam mengevict kunci yang salah. Susun diff konfigurasi efektif dan selesaikan setiap baris secara sengaja.

### 11. Buat klien sadar akan pengalihan

DNS dengan TTL panjang mengubah cutover lima detik menjadi gangguan lima menit. Utamakan proxy atau lapisan service discovery, atau turunkan TTL jauh sebelum jendela dimulai. Connection pool memegang soket ke node lama — kuras dan bangun ulang alih-alih membiarkannya bertahan. Klien cluster harus mampu menyegarkan topologi; klien standalone yang diarahkan ke cluster akan gagal pada `MOVED` pertama.

### 12. Sisakan headroom memori pada target, per node

Mode cluster mengubah akuntansi memori: setiap node hanya menyimpan rentang slot-nya, tetapi overhead per node, buffer replikasi, dan fragmentasi berbeda menurut versi. Perubahan encoding antarversi dapat memperbesar dataset logis yang sama. Ukur target sehingga setelah impor ia berada di bawah sekitar 60-70 persen `maxmemory`, menyisakan ruang untuk persistensi berbasis fork dan promosi failover.

### 13. Soak, lalu dekomisioning sesuai jadwal

Pertahankan sumber dalam mode hanya-baca untuk periode yang ditentukan — sepekan adalah angka umum untuk cache, lebih lama untuk data otoritatif — dan pantau error yang merujuk endpoint lama. Lakukan dekomisioning hanya setelah jendela soak tertutup bersih, dan simpan RDB terakhir sumber di luar kedua cluster.

## Langkah Implementasi

### Langkah 1: Inventaris beban kerja

Catat ukuran dataset, jumlah kunci per basis data, campuran perintah, dan permukaan operasional sebelum memutuskan apa pun.

```bash
redis-cli -h source.internal INFO keyspace
redis-cli -h source.internal INFO memory | grep -E "used_memory_human|maxmemory|mem_fragmentation_ratio"
redis-cli -h source.internal DBSIZE
redis-cli -h source.internal CONFIG GET maxmemory-policy appendonly appendfsync notify-keyspace-events timeout
redis-cli -h source.internal COMMAND DOCS > /tmp/command-docs.txt
redis-cli -h source.internal MODULE LIST
redis-cli -h source.internal INFO server | grep -E "redis_version|os|config_file"
```

Lalu ambil sampel kunci terbesar, karena kunci itulah yang menentukan waktu migrasi sekaligus headroom memori:

```bash
redis-cli -h source.internal --scan --pattern '*' --count 1000 \
  | head -n 200 \
  > /tmp/sample-keys.txt
```

Untuk setiap kunci dalam sampel, catat `MEMORY USAGE` dan `TYPE`. Dataset yang didominasi string kecil berperilaku sangat berbeda dari yang didominasi beberapa sorted set besar.

### Langkah 2: Pilih strategi migrasi

Strategi mengikuti batasan sumber dan durasi pembekuan yang diizinkan, bukan preferensi.

```text
| Strategi            | Digunakan saat                             | Pembekuan | Risiko utama                        |
|---------------------|--------------------------------------------|-----------|-------------------------------------|
| Perpindahan replika | Keluarga sama, perintah admin diizinkan    | Detik     | Konfigurasi menyimpang, klien lambat|
| Impor cluster       | Standalone atau cluster ke Redis Cluster   | Detik     | Asumsi cross-slot pada aplikasi     |
| Upgrade bergulir    | Topologi sama, versi mayor baru            | Detik     | ABI modul, perintah yang dihapus    |
| Dual write          | Sumber terkelola atau non-Redis            | Tanpa     | Penyimpanan menyimpang, tulis ganda |
| Backup dan restore  | Dataset kecil, downtime diterima           | Menit     | File usang, kejutan saat restore    |
```

Dokumentasikan pilihan beserta alasannya. Jika jawabannya "backup dan restore", pastikan dulu bahwa gangguan selama itu benar-benar dapat diterima.

### Langkah 3: Bangun lingkungan gladi

Berlatih dengan data nyata dan versi target yang sebenarnya. Di sinilah masalah kompatibilitas RDB dan modul muncul dengan biaya murah.

```bash
# Muat snapshot produksi ke node sementara dengan versi target
redis-server --port 6390 --dbfilename dump.rdb --dir /tmp/rehearsal &
redis-check-rdb /tmp/rehearsal/dump.rdb
redis-cli -p 6390 DBSIZE
redis-cli -p 6390 INFO memory | grep used_memory_human
```

Bandingkan jumlah kunci dan jejak memori hasil gladi dengan sumber. Selisih memori yang besar berarti versi target meng-encode dataset yang sama secara berbeda — itu masalah kapasitas nyata, bukan pembulatan.

### Langkah 4: Siapkan target dan selaraskan konfigurasi

Bangun topologi target (standalone, cluster, atau pasangan tereplikasi), lalu bandingkan konfigurasi efektif dengan sumber.

```bash
redis-cli -h source.internal CONFIG GET '*' | paste - - | sort > /tmp/source-config.txt
redis-cli -h target.internal CONFIG GET '*' | paste - - | sort > /tmp/target-config.txt
diff /tmp/source-config.txt /tmp/target-config.txt > /tmp/config-diff.txt
```

Selesaikan setiap perbedaan secara eksplisit. Kunci terkait persistensi biasanya memang berbeda selama perpindahan — putuskan dan catat alasannya, lalu setel nilai produksi sebelum cutover:

```bash
redis-cli -h target.internal CONFIG SET maxmemory 12gb
redis-cli -h target.internal CONFIG SET maxmemory-policy allkeys-lfu
redis-cli -h target.internal CONFIG SET appendonly yes
redis-cli -h target.internal CONFIG REWRITE
```

`CONFIG REWRITE` penting: nilai yang hanya diset saat runtime akan hilang pada restart berikutnya, dan restart itulah yang justru terjadi saat failover.

### Langkah 5: Bangun replikasi dari sumber ke target

Untuk perpindahan versi yang sama, jadikan target replika sumber dan biarkan mesin yang melakukan transfer.

```bash
redis-cli -h target.internal REPLICAOF source.internal 6379
redis-cli -h target.internal INFO replication
```

Amati tiga bidang: `master_link_status` harus `up`, `master_last_io_seconds_ago` harus tetap mendekati nol, dan `slave_repl_offset` harus mengikuti `master_repl_offset` pada sumber. Untuk dataset besar, sinkronisasi awal memakan waktu dan target akan melaporkan `master_link_status: down` sampai transfer penuh selesai — itu wajar, bukan kegagalan.

Jika target berupa cluster, replikasikan per shard: setiap master cluster menjadi replika sumber, dan penetapan slot diterapkan setelah sinkronisasi selesai, bukan sebelumnya.

Untuk sumber yang melarang replikasi, terapkan dual-write di aplikasi dengan feature flag, lalu bandingkan kedua penyimpanan:

```python
def read_through(key):
    primary = old_store.get(key)
    shadow = new_store.get(key)
    if primary != shadow:
        metrics.increment("migration.value_mismatch")
    return primary
```

Penghitung ketidakcocokan harus turun ke nol sebelum jalur baca digeser.

### Langkah 6: Validasi kesetaraan data

Jalankan ketiga pemeriksaan dan tuntut ketiganya lolos. Jumlah kunci menangkap penulisan yang hilang, offset menangkap lag, dan perbandingan dump menangkap perbedaan nilai yang senyap.

```bash
# 1. Jumlah kunci per basis data
for db in 0 1 2; do
  echo "db${db} sumber: $(redis-cli -h source.internal -n $db DBSIZE)"
  echo "db${db} target: $(redis-cli -h target.internal -n $db DBSIZE)"
done
```

Setelah itu bandingkan nilai terserialisasi dari sampel acak. Output `DUMP` membawa tag versi, jadi jalankan perbandingan ini antarnode versi sama; untuk perpindahan lintas versi bandingkan proyeksi bertipe sebagai gantinya:

```bash
while read -r key; do
  src=$(redis-cli -h source.internal --no-raw DUMP "$key" | md5sum | cut -d' ' -f1)
  dst=$(redis-cli -h target.internal --no-raw DUMP "$key" | md5sum | cut -d' ' -f1)
  [ "$src" = "$dst" ] || echo "MISMATCH $key"
done < /tmp/sample-keys.txt
```

Ketidakcocokan apa pun adalah kondisi berhenti. Selidiki sebelum cutover — penyebab umumnya adalah kunci yang kedaluwarsa saat pengambilan sampel, penulisan yang mencapai sumber setelah sampel diambil, dan tipe data yang di-encode berbeda oleh versi target.

### Langkah 7: Jalankan jendela cutover

Jendela ini memiliki urutan tetap: jeda tulis, konfirmasi konvergensi, promosi, pengalihan, pelepasan. Setiap langkah punya pemeriksaan eksplisit.

- Umumkan jendela dan pastikan monitoring aktif untuk kedua node.
- Jeda penulisan pada sumber dengan durasi yang membatasi kasus terburuk.

```bash
redis-cli -h source.internal CLIENT PAUSE 10000 WRITE
```

- Segera bandingkan offset dan tuntut keduanya sama atau berselisih beberapa byte saja.

```bash
redis-cli -h source.internal INFO replication | grep master_repl_offset
redis-cli -h target.internal INFO replication | grep slave_repl_offset
```

- Promosikan target sehingga menjadi master independen.

```bash
redis-cli -h target.internal REPLICAOF NO ONE
redis-cli -h target.internal CONFIG SET replica-read-only yes
```

- Arahkan ulang klien: perbarui target proxy, record service discovery, atau connection string, lalu kuras pool yang ada sehingga koneksi baru mendarat di target.
- Pastikan penulisan berhasil di target dan tingkat error aplikasi kembali ke baseline sebelum jeda berakhir. Jika promosi atau pengalihan gagal, biarkan sumber tetap sebagai penulis — jeda berakhir dengan sendirinya dan trafik pulih di sana.

```bash
redis-cli -h target.internal INFO keyspace
redis-cli -h target.internal MONITOR --count 20
```

### Langkah 8: Lakukan upgrade versi mayor secara bergulir

Untuk perubahan versi di tempat tanpa perpindahan topologi, polanya adalah: upgrade replika, verifikasi, failover, upgrade master lama, gabungkan kembali.

```bash
# Pada satu replika: pasang versi baru, lalu pastikan ia bergabung dan sinkron
redis-cli -h replica-1.internal INFO server | grep redis_version
redis-cli -h replica-1.internal INFO replication | grep master_link_status
```

Setelah itu picu failover terkendali dari master agar node yang sudah di-upgrade mengambil alih. `FAILOVER` adalah mekanisme teraman pada 6.2 dan setelahnya karena mengoordinasikan serah terima dengan para replika:

```bash
redis-cli -h master.internal FAILOVER TO replica-1.internal 6379 TIMEOUT 5000
redis-cli -h master.internal INFO replication | grep role
```

Setelah master lama di-upgrade dan bergabung kembali sebagai replika, ulangi untuk node berikutnya. Jaga urutan upgrade tetap terdokumentasi agar proses yang terputus meninggalkan keadaan yang diketahui — cluster setengah ter-upgrade dengan master yang belum di-upgrade masih dapat dipulihkan, sedangkan cluster setengah ter-upgrade tanpa replika yang sinkron tidak.

### Langkah 9: Verifikasi kesehatan pasca-cutover

Kesetaraan data membuktikan dataset tiba; pemeriksaan berikut membuktikan sistem bekerja.

```bash
redis-cli -h target.internal INFO stats | grep -E "instantaneous_ops_per_sec|keyspace_hits|keyspace_misses|evicted_keys"
redis-cli -h target.internal INFO commandstats | sort -t= -k4 -rn | head -20
redis-cli -h target.internal SLOWLOG GET 20
redis-cli -h target.internal LATENCY HISTORY command
redis-cli -h target.internal INFO persistence | grep -E "rdb_last_bgsave_status|aof_last_write_status"
```

Dua sinyal perlu perhatian khusus pada jam pertama. `evicted_keys` yang naik berarti target kurang kapasitas dibanding `maxmemory` sumber, dan rasio cache hit yang turun berarti dataset tidak lengkap atau kebijakan eviction berubah. Keduanya tampak seperti masalah aplikasi, padahal bukan.

### Langkah 10: Siagakan rollback sepanjang soak

Rollback adalah mekanisme yang sama dijalankan terbalik: jadikan node lama replika dari node baru, verifikasi konvergensi, lalu balik arah cutover. Latih ini di lingkungan gladi agar perintahnya tidak diimprovisasi.

```bash
redis-cli -h old.internal REPLICAOF target.internal 6379
redis-cli -h old.internal INFO replication | grep -E "master_link_status|slave_repl_offset"
```

Jaga node lama tetap dapat dijangkau dan termonitor selama periode soak. Rollback yang menuntut pemulihan dari backup bukanlah rencana rollback — itu rencana kehilangan data dengan langkah tambahan, dan penulisan yang mendarat di target setelah cutover akan dibuang.

### Langkah 11: Dekomisioning sesuai jadwal tertulis

Ketika jendela soak tertutup tanpa error yang merujuk endpoint lama, matikan topologi lama secara bertahap: cabut akses klien, simpan satu salinan RDB terakhir di luar cluster, hentikan monitoring untuk node yang dipensiunkan, lalu kembalikan infrastrukturnya. Hapus feature flag runbook migrasi pada changeset yang sama — jalur dual-write yang dibiarkan aktif setelah migrasi akan terus menulis ke penyimpanan yang sudah didekomisioning, dan kegagalannya datang diam-diam, berbulan-bulan kemudian, sebagai error koneksi ke host yang sudah tidak ada.
