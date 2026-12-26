---
title: "Panduan Sharding Horizontal PostgreSQL dengan Citus"
description: "Panduan produksi untuk melakukan sharding horizontal PostgreSQL dengan Citus — memilih kolom distribusi, co-location tabel, routing query ke shard, menganggarkan biaya two-phase commit, mengisolasi tenant panas, dan rebalancing seiring pertumbuhan klaster."
category: "database"
technology: "postgres"
difficulty: "advanced"
type: "guide"
locale: "id"
---

# Panduan Sharding Horizontal PostgreSQL dengan Citus

## Pendahuluan

Setiap deployment PostgreSQL akhirnya menemui dinding yang sama. Satu tabel — biasanya event, order, atau pesan — tumbuh lebih cepat daripada tabel lainnya, indeksnya tidak lagi muat di memori, autovacuum tidak pernah mengejar ketertinggalan, dan satu-satunya pengungkit yang tersisa pada server 64 core adalah server 128 core. Partitioning deklaratif membeli waktu di dalam satu mesin, tetapi tidak menambah CPU, memori, atau throughput tulis: semua partisi tetap berbagi satu WAL writer, satu buffer pool, dan satu set disk.

Sharding menghilangkan batas itu dengan menyebarkan baris dari satu tabel logis ke beberapa server PostgreSQL. **Citus** adalah cara paling langsung untuk melakukannya di PostgreSQL karena ia berupa ekstensi, bukan proxy middleware: coordinator berbicara dengan protokol PostgreSQL biasa, menyimpan skema metadata kecil yang menjelaskan di mana setiap shard berada, dan menulis ulang setiap query masuk menjadi task yang dijalankan worker secara paralel.

```text
                     ┌────────────────────────────────────┐
     aplikasi ──────▶│ coordinator                        │
                     │  metadata: pg_dist_shard,          │
                     │  pg_dist_placement, pg_dist_node   │
                     └───────┬──────────┬──────────┬──────┘
                             │          │          │
                      ┌──────▼───┐ ┌────▼─────┐ ┌──▼───────┐
                      │ worker-1 │ │ worker-2 │ │ worker-3 │
                      │  shards  │ │  shards  │ │  shards  │
                      └──────────┘ └──────────┘ └──────────┘
```

Citus menyediakan beberapa cara untuk menyebarkan data. **Tabel hash-distributed** membagi baris berdasarkan kolom distribusi dan menjadi andalan untuk SaaS multi-tenant serta beban kerja time-series. **Tabel referensi** direplikasi ke setiap node sehingga bisa di-join dengan bebas. **Schema-based sharding**, yang hadir di Citus 12, mendistribusikan seluruh skema untuk isolasi yang lebih sederhana tetapi lebih kasar. Panduan ini membangun dua yang pertama, karena keputusan yang menyakitkan di produksi — kolom distribusi yang salah, co-location yang tidak disengaja, transaksi lintas shard di jalur panas — semuanya adalah keputusan sharding berbasis baris.

Yang tidak diklaim panduan ini: sharding bukan pengganti indexing, bukan pengganti tuning vacuum, dan bukan keuntungan gratis. Ia melipatgandakan sumber daya yang tersedia untuk sebuah tabel dan, sebagai gantinya, membuat join lintas shard dan penulisan multi-shard menjadi mahal serta menjadikan perubahan skema dan backup sebagai operasi tingkat klaster, bukan operasi satu node. Panduan ini ditujukan untuk tim yang sudah menghabiskan opsi satu node dan menginginkan klaster yang bisa dioperasikan, bukan klaster yang hanya bisa didemokan.

## Praktik Terbaik

### 1. Pilih Kolom Distribusi dari Pola Query

Kolom distribusi menentukan query mana yang bisa dijawab di dalam satu shard dan mana yang harus di-fan-out ke semua shard. Daftar sepuluh query paling sering dan sepuluh query paling mahal, temukan kolom yang menjadi filternya, lalu shard berdasarkan kolom itu. Untuk aplikasi multi-tenant ini hampir selalu `tenant_id`; untuk pipeline IoT atau analitik sering kali `device_id` atau `account_id`.

Jangan shard berdasarkan timestamp, ID auto-increment, atau UUID kecuali setiap query panas memfilter kolom tersebut. Tabel yang di-shard berdasarkan `created_at` hanya bisa melayani "satu jam terakhir untuk tenant 42" dengan memindai setiap shard yang menyimpan jam itu, dan primary key UUID memberi distribusi tulis yang sempurna tetapi tanpa lokalitas sama sekali — setiap pembacaan menjadi scatter ke seluruh klaster.

### 2. Co-Locate Tabel yang Di-Join, dan Isolasi yang Tidak

Dua tabel hash-distributed berada dalam satu co-location bila berbagi colocation group, yang berarti shard-nya ditempatkan pada node yang sama dalam pasangan yang cocok. Join pada kolom distribusi antar tabel yang co-located di-pushdown ke worker dan berjalan dengan kecepatan memori lokal, tanpa perpindahan data.

Citus melakukan co-location secara implisit bila tabel berbagi tipe kolom distribusi dan jumlah shard yang sama melalui `colocate_with => 'default'`. Default itu praktis dan sesekali salah: dua tabel yang tidak berhubungan tetapi kebetulan memakai `bigint` akan masuk grup yang sama, dan setiap rebalance kemudian memindahkannya bersama sebagai cascade. Berikan `colocate_with` eksplisit yang menyebut tabel induk bila join-nya nyata, dan `colocate_with => 'none'` bila tidak.

### 3. Jaga Tabel Referensi Tetap Kecil

Tabel referensi direplikasi sebagai satu shard ke setiap node, sehingga join antara tabel distributed dan tabel referensi juga merupakan pushdown — tabel kecil sudah ada di sana. Inilah yang membuat data lookup (mata uang, negara, definisi paket, feature flag) bisa dipakai dalam skema yang di-shard.

Biayanya adalah setiap penulisan ke tabel referensi menjadi two-phase commit terdistribusi dan setiap penambahan node menyalin seluruh tabel. Jaga tabel referensi pada kisaran beberapa ribu baris dengan sedikit penulisan; bila data "referensi" tumbuh atau berubah setiap jam, itu tabel distributed, bukan tabel referensi.

### 4. Routing Query Panas Melalui Kolom Distribusi

Query yang memfilter kolom distribusi menyentuh satu shard. Query yang sama tanpa filter itu menyentuh semua shard, mengalikan pekerjaan dengan jumlah shard, dan memaksa coordinator melakukan multiplexing hasil. Aplikasi harus menyertakan identitas tenant di setiap metode repository — bukan hanya demi keamanan, tetapi agar planner bisa memilih satu task.

Ini keputusan arsitektur aplikasi sama besarnya dengan keputusan database: fungsi helper, background job, dan halaman admin semuanya perlu mengalirkan tenant ID. Melakukan retrofit setelah sharding jauh lebih menyakitkan daripada merancangnya sejak awal.

### 5. Anggarkan Two-Phase Commit sebagai Biaya

Setiap statement yang menulis ke lebih dari satu shard — `UPDATE` multi-tenant, `COPY` ke tabel hash-distributed, penulisan ke tabel referensi — memakai two-phase commit PostgreSQL antar worker. Itu benar dan lambat dibandingkan commit satu node: round trip tambahan, prepared transaction, dan coordinator yang harus menunggu setiap worker.

Ada dua konsekuensi. Pertama, naikkan `max_prepared_transactions` di setiap worker (biasanya sebesar `max_connections`); nilai default `0` akan membuat penulisan multi-shard gagal total. Kedua, rancang jalur bervolume tinggi agar menulis di dalam satu tenant/shard (batch per tenant, atau `COPY` dengan file terurut berdasarkan tenant) sehingga beban kerja stabil menghindari 2PC sama sekali.

### 6. Ukuran Shard untuk Klaster yang Akan Datang

`citus.shard_count` default-nya 32. Jumlah shard murah diubah hanya di awal — perubahan setelahnya memerlukan `alter_distributed_table`, yang menulis ulang dan memindahkan data. Pilih jumlah yang membagi rata node yang Anda perkirakan saat puncak, kira-kira 2–4 shard per core worker, dan jaga tetap sama di dalam satu colocation group.

Terlalu sedikit shard berarti setiap node memegang beberapa shard besar, yang membatasi seberapa merata Anda bisa rebalance saat satu tenant atau satu rentang waktu tumbuh. Terlalu banyak shard berarti overhead metadata, lebih banyak koneksi per query, dan planning time lebih panjang. Kisaran 32–128 mencukupi sebagian besar klaster yang muat di selusin worker.

### 7. Siapkan Diri untuk Skew Zipfian

Tenant jarang berukuran merata. Sejumlah kecil pelanggan biasanya memiliki sebagian besar baris, dan hashing tidak akan memecah satu tenant ke beberapa shard — satu tenant adalah satu nilai hash dan mendarat di satu shard. Ketika satu tenant terlalu besar, shard-nya menjadi sebesar gabungan shard lain, dan baik performa maupun rebalancing menderita.

Citus menyediakan `isolate_tenant_to_new_shard()` untuk memecah tenant itu ke shard sendiri (Citus 11.1 dan setelahnya melakukannya tanpa memblokir penulisan). Jalankan untuk tenant yang mendominasi ukuran atau trafik, lalu pindahkan shard itu ke node khusus dengan `citus_move_shard_placement()` bila perlu.

### 8. Rebalance Sesuai Jadwal, Bukan Saat Insiden

Menambah worker tidak memindahkan shard yang sudah ada: node baru hanya menerima shard dari tabel yang baru dibuat. Karena itu setiap klaster langsung tidak seimbang sejak provisioning kecuali seseorang memanggil `rebalance_table_shards()`.

Lakukan rebalance secara proaktif sebagai bagian dari perencanaan kapasitas, dengan strategi `by_disk_size` yang eksplisit, dan periksa rencananya lebih dulu dengan `get_rebalance_table_shards_plan()`. Rebalancing memindahkan data melalui logical replication dan memerlukan `wal_level = logical` di worker.

### 9. Terima Trade-Off Relasional Sejak Awal

Citus menegakkan aturan relasional di mana ia bisa dan menolaknya di mana ia tidak bisa, dan penolakan itu membentuk desain skema:

- Primary key dan unique constraint harus menyertakan kolom distribusi, sehingga keunikan hanya ditegakkan per shard.
- Foreign key bekerja antar tabel distributed yang co-located hanya bila key-nya menyertakan kolom distribusi, dan dari tabel distributed ke tabel referensi. Foreign key dari tabel referensi ke tabel distributed tidak didukung.
- Sequence tidak dikoordinasikan antar shard; ID yang terurut global butuh skema lain (UUID, komposit bergaya snowflake, atau counter per tenant yang menyertakan tenant ID).
- `JOIN` lintas shard yang tidak menyertakan kolom distribusi jatuh ke repartition join, yang mengocok data dalam jumlah besar; agregasi lintas shard selalu membawa overhead coordinator.

Tidak satu pun dari ini menjadi penghalang, tetapi menemukannya saat migrasi skema itu mahal. Modelkan semuanya di fase desain.

### 10. Buktikan Rencana dengan EXPLAIN Sebelum Memindahkan Data

Sebelum memindahkan data produksi, jalankan query representatif melalui coordinator dengan `citus.explain_all_tasks` aktif dan baca jumlah task-nya. Query tenant yang ter-routing dengan baik seharusnya menunjukkan satu task; laporan lintas tenant seharusnya menunjukkan task sebanyak jumlah shard, dengan rencana terlihat per task. Bila query yang seharusnya single-shard menunjukkan puluhan task, kolom distribusinya salah atau query-nya kehilangan predikat — lebih murah diperbaiki pada klaster kosong daripada pada klaster live.

## Langkah Implementasi

### Langkah 1: Siapkan Coordinator dan Tiga Worker

Gunakan image resmi Citus agar coordinator dan worker berbagi versi PostgreSQL dan ekstensi yang sama. Di pengembangan satu `docker-compose.yml` sudah cukup; di produksi topologi yang sama berlaku dengan setiap node di host sendiri.

```yaml
services:
  coordinator:
    image: citusdata/citus:12.1
    environment:
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: app
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d app"]
      interval: 5s
      retries: 10

  worker-1:
    image: citusdata/citus:12.1
    environment:
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: app
    ports:
      - "5433:5432"

  worker-2:
    image: citusdata/citus:12.1
    environment:
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: app
    ports:
      - "5434:5432"

  worker-3:
    image: citusdata/citus:12.1
    environment:
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: app
    ports:
      - "5435:5432"
```

Nyalakan stack dan pastikan ekstensinya ada di coordinator:

```bash
docker compose up -d
docker compose wait coordinator
docker compose exec coordinator psql -U postgres -d app -c "SELECT extversion FROM pg_extension WHERE extname = 'citus';"
```

Setiap container mendengarkan di 5432 secara internal. Port yang dipublikasikan untuk klien Anda; coordinator berbicara dengan worker melalui network compose, jadi node didaftarkan dengan port 5432.

### Langkah 2: Daftarkan Worker

Pada klaster yang dimulai sebagai single node, daftarkan dulu alamat coordinator sendiri, lalu tambahkan worker. Kedua perintah dijalankan di coordinator sebagai superuser.

```sql
-- Beri tahu worker cara menghubungi coordinator (jalankan sekali, di klaster single-node)
SELECT citus_set_coordinator_host('coordinator', 5432);

-- Daftarkan setiap worker; coordinator menyimpannya di pg_dist_node
SELECT * FROM citus_add_node('worker-1', 5432);
SELECT * FROM citus_add_node('worker-2', 5432);
SELECT * FROM citus_add_node('worker-3', 5432);

-- Verifikasi: tiga worker aktif, ditambah coordinator
SELECT nodename, nodeport, isactive
FROM citus_get_active_worker_nodes()
ORDER BY nodename;
```

Periksa pengaturan commit di setiap worker sekarang, bukan saat penulisan multi-shard pertama:

```sql
SHOW max_prepared_transactions;
SHOW max_connections;
```

Bila `max_prepared_transactions` bernilai `0`, setel minimal sebesar perkiraan penulis multi-shard bersamaan (titik awal umum adalah nilai yang sama dengan `max_connections`) lalu restart worker.

### Langkah 3: Rancang Skema di Sekitar Shard Key

Skema di bawah adalah model penagihan multi-tenant kecil. Perhatikan tiga pilihan desain: setiap tabel distributed membawa `tenant_id`, setiap primary key menyertakannya, dan foreign key antara `order_items` dan `orders` bersifat komposit sehingga menyertakan kolom distribusi.

```sql
CREATE TABLE tenants (
    tenant_id  bigint PRIMARY KEY,
    name       text NOT NULL,
    plan       text NOT NULL DEFAULT 'free',
    created_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE orders (
    tenant_id   bigint NOT NULL REFERENCES tenants (tenant_id),
    order_id    bigint NOT NULL,
    status      text NOT NULL,
    total_cents bigint NOT NULL CHECK (total_cents >= 0),
    created_at  timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (tenant_id, order_id)
);

CREATE TABLE order_items (
    tenant_id bigint NOT NULL,
    order_id  bigint NOT NULL,
    line_no   integer NOT NULL,
    sku       text NOT NULL,
    quantity  integer NOT NULL CHECK (quantity > 0),
    PRIMARY KEY (tenant_id, order_id, line_no),
    FOREIGN KEY (tenant_id, order_id)
        REFERENCES orders (tenant_id, order_id)
);

CREATE TABLE usage_events (
    tenant_id   bigint NOT NULL,
    event_id    bigint NOT NULL,
    event_type  text NOT NULL,
    payload     jsonb NOT NULL DEFAULT '{}',
    recorded_at timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (tenant_id, event_id)
);

CREATE TABLE currencies (
    code   char(3) PRIMARY KEY,
    name   text NOT NULL,
    symbol text NOT NULL
);
```

`usage_events` sengaja tidak memiliki foreign key ke `tenants`. Itu tabel bervolume tinggi; menjaganya di luar colocation group tenant berarti rebalance tabel penagihan tidak akan menyeret terabyte event bersamanya.

### Langkah 4: Distribusikan Tabel Sesuai Urutan Dependensi

Tabel harus ada sebelum bisa didistribusikan, dan tabel yang dirujuk harus terdistribusi sebelum tabel yang menunjuk ke sana. Urutan di bawah mengikuti foreign key: `tenants`, lalu `orders`, lalu `order_items`. Tabel referensi dibuat dengan fungsinya sendiri.

```sql
-- Default tingkat klaster untuk tabel yang dibuat di sesi ini
SET citus.shard_count = 32;
SET citus.shard_replication_factor = 1;

SELECT create_distributed_table('tenants', 'tenant_id');
SELECT create_distributed_table('orders', 'tenant_id', colocate_with => 'tenants');
SELECT create_distributed_table('order_items', 'tenant_id', colocate_with => 'tenants');

-- Colocation group terpisah: tidak di-join dengan penagihan, di-rebalance mandiri
SELECT create_distributed_table('usage_events', 'tenant_id', colocate_with => 'none');

-- Direplikasi ke setiap node agar join dan lookup tetap pushdown
SELECT create_reference_table('currencies');
```

Bila tabel sudah berisi baris sebelum distribusi, Citus menyalinnya ke shard tetapi meninggalkan baris asli di coordinator. Sisa data itu tidak terlihat oleh query dan bisa memicu pelanggaran constraint yang membingungkan, jadi hapus secara eksplisit:

```sql
SELECT truncate_local_data_after_distributing_table('orders');
```

### Langkah 5: Pastikan Penempatan, Colocation, dan Skew

`citus_tables` memberi satu baris per tabel yang dikelola Citus; `citus_shards` memberi satu baris per penempatan shard beserta node, port, dan ukurannya.

```sql
SELECT table_name,
       citus_table_type,
       distribution_column,
       colocation_id,
       shard_count
FROM citus_tables
ORDER BY table_name;
```

Lalu periksa bahwa shard terbesar tidak menumpuk di satu node:

```sql
SELECT table_name,
       nodename,
       nodeport,
       count(*)                       AS shards,
       pg_size_pretty(sum(shard_size)) AS total_size
FROM citus_shards
WHERE table_name IN ('orders'::regclass, 'usage_events'::regclass)
GROUP BY table_name, nodename, nodeport
ORDER BY table_name, nodename;
```

Pada titik ini semua tabel masih kosong, jadi ukurannya belum berarti — nilai query ini baru terlihat setelah beban produksi, ketika node yang memegang bagian `usage_events` secara tidak proporsional adalah tanda pertama bahwa tenant panas perlu diisolasi.

### Langkah 6: Verifikasi Query Pushdown dengan EXPLAIN

Aktifkan rencana per task dan bandingkan query ter-routing dengan query yang scatter.

```sql
SET citus.explain_all_tasks = on;

-- Ter-routing: predikat berisi kolom distribusi
EXPLAIN (COSTS OFF)
SELECT order_id, total_cents
FROM orders
WHERE tenant_id = 42
  AND status = 'paid'
ORDER BY created_at DESC
LIMIT 20;

-- Scatter: tanpa kolom distribusi, jadi setiap shard di-query
EXPLAIN (COSTS OFF)
SELECT status, count(*)
FROM orders
GROUP BY status;
```

Rencana pertama melaporkan satu task; yang kedua melaporkan satu task per shard (32 dengan default di atas). Bacalah jumlah task, bukan estimasi cost: Citus menyerahkan cost setiap task ke worker yang menjalankannya, sehingga angka di coordinator tidak sebanding dengan rencana satu node.

Bila query yang semestinya ter-routing menunjukkan banyak task, periksa predikat yang diterapkan setelah subquery atau cast yang menyembunyikan `tenant_id`, dan periksa apakah partner join-nya ada di colocation group yang sama.

### Langkah 7: Isolasi Tenant Panas dan Scale Out

Ketika satu tenant tumbuh tidak proporsional, pecah ke shard sendiri lalu pindahkan shard itu ke node khusus.

```sql
-- Pecah rentang hash tenant ini menjadi shard khusus (Citus 11.1+: online)
SELECT isolate_tenant_to_new_shard('usage_events', 42, 'CASCADE') AS new_shard_id;

-- Lihat di mana shard terisolasi mendarat
SELECT shardid, nodename, nodeport, pg_size_pretty(shard_size)
FROM citus_shards
WHERE table_name = 'usage_events'::regclass
ORDER BY shard_size DESC
LIMIT 5;

-- Pindahkan itu ke worker pilihan (memerlukan wal_level = logical)
SELECT citus_move_shard_placement(
    102411,
    'worker-1', 5432,
    'worker-3', 5432
);
```

Untuk menumbuhkan klaster, daftarkan node baru dan rebalance shard yang ada ke sana. Tinjau rencana sebelum memindahkan apa pun; strategi `by_disk_size` menyeimbangkan penyimpanan, sedangkan `by_shard_count` menyeimbangkan jumlah shard tanpa melihat ukuran.

```sql
SELECT * FROM citus_add_node('worker-4', 5432);

SELECT * FROM get_rebalance_table_shards_plan('orders', strategy => 'by_disk_size') LIMIT 10;

SELECT rebalance_table_shards('orders', strategy => 'by_disk_size');
```

Untuk menonaktifkan sebuah node, drain dulu — `drain_only => true` memindahkan semua shard darinya tanpa merebalance sisa klaster — lalu hapus node itu.

```sql
SELECT rebalance_table_shards(drain_only => true);
SELECT citus_remove_node('worker-4', 5432);
```

### Langkah 8: Ubah Skema dan Jumlah Shard Tanpa Downtime

Dua operasi memerlukan pendekatan yang direncanakan: mendistribusikan tabel yang sudah berisi data produksi, dan mengubah jumlah shard sebuah colocation group.

Untuk tabel reguler yang sudah ada, `create_distributed_table_concurrently()` menyalin baris ke shard memakai logical replication selagi pembacaan dan penulisan berjalan, dengan memblokir penulisan sebentar di akhir untuk switchover. Ia memerlukan `wal_level = logical`, replication slot, output plugin `citus`, dan primary key (atau replica identity) — dan harus dijalankan di coordinator di luar blok transaksi.

```sql
-- Prasyarat: logical replication dikonfigurasi di semua node,
-- wal_level = logical, dan citus ditambahkan ke allowlist output plugin
SELECT create_distributed_table_concurrently(
    'device_logs',
    'device_id',
    colocate_with => 'none',
    shard_count => 32
);
```

Mengubah jumlah shard grup yang sudah mapan berarti menulis ulang dan memindahkan data. Terapkan ke seluruh colocation group sekaligus, dan jadwalkan di jendela maintenance meskipun penulisan ulangnya online:

```sql
SELECT alter_distributed_table(
    'tenants',
    shard_count := 64,
    cascade_to_colocated := true
);
```

DDL terdistribusi dipropagasikan ke setiap worker dan memerlukan lock di sana, jadi perlakukan migrasi skema dengan kehati-hatian yang sama seperti pada satu node: setel `lock_timeout`, jalankan DDL di luar transaksi yang juga menulis data, dan ingat bahwa migrasi panjang di satu worker memblokir query pada shard itu.

```sql
BEGIN;
SET LOCAL lock_timeout = '5s';
ALTER TABLE orders ADD COLUMN IF NOT EXISTS currency char(3);
COMMIT;
```

### Langkah 9: Operasikan Backup, Failover, dan Upgrade

Alat backup melihat klaster Citus sebagai instance PostgreSQL yang independen. Setiap node — coordinator dan setiap worker — membutuhkan backup sendiri dan arsip WAL sendiri bila Anda menginginkan point-in-time recovery. `pgBackRest` dan alat sejenis bekerja per node; mereka tidak sadar klaster.

```bash
# Base backup fisik per node + pengarsipan WAL (contoh untuk satu node)
pgbackrest --stanza=citus-worker-1 --type=full backup
pgbackrest --stanza=citus-worker-1 --type=incr backup
```

Metadata coordinator (`pg_dist_node`, `pg_dist_placement`, `pg_dist_shard`) kecil dan bisa di-dump terpisah, dan itulah yang membuat restore mungkin: setelah me-restore worker ke titik waktu yang konsisten, restore coordinator lalu pastikan `pg_dist_node` masih menunjuk hostname dan port yang benar.

Pada Citus 13.3 dan 14.1 serta setelahnya, `citus_cluster_changes_block()` menghentikan sementara commit multi-node dan perubahan topologi di seluruh klaster sehingga snapshot disk antar node menjadi konsisten; pembacaan dan penulisan satu shard tetap berjalan selama blok dipegang.

```sql
-- Koordinasikan snapshot seluruh klaster
SELECT citus_cluster_changes_block();
-- ambil snapshot node di sini, di luar SQL
SELECT citus_cluster_changes_unblock();
```

Untuk coordinator, gunakan streaming replication PostgreSQL ke hot standby dan promosikan saat gagal — metadatanya kecil, jadi ini tidak mahal. Untuk worker, lindungi shard dengan replika streaming di dalam setiap node group, dan pastikan `citus_get_active_worker_nodes()` melaporkan keadaan yang diharapkan setelah failover apa pun, karena Citus melacak kesehatan node di metadata.

Upgrade berjalan berurutan: versi ekstensi dan PostgreSQL di worker lebih dulu, lalu coordinator, lalu `ALTER EXTENSION citus UPDATE` di coordinator. Jaga semua node pada versi Citus yang sama sebelum dan sesudah jendela upgrade.

### Langkah 10: Load Test dan Setujui Rencana Sharding

Keputusan sharding jauh lebih murah diubah sebelum data masuk. Jalankan beban representatif sebelum migrasi dan periksa empat angka: rasio task lintas shard terhadap total task, latensi tulis p99 per shard, rasio ukuran shard terbesar terhadap terkecil, dan porsi commit 2PC dalam beban kerja.

```bash
# Campuran single-tenant: seharusnya menyentuh satu shard per transaksi
pgbench -h localhost -U postgres -d app \
  -f /tmp/tenant_reads.sql -c 32 -j 4 -T 120

# Pelaporan lintas tenant: amati biaya fan-out dan CPU coordinator
pgbench -h localhost -U postgres -d app \
  -f /tmp/report_queries.sql -c 8 -j 2 -T 60
```

Lacak angka yang sama setelah perubahan jumlah shard atau colocation. Rencana dinyatakan lulus bila query berlingkup tenant tetap satu task, tidak ada node yang memegang jauh lebih dari porsi adil byte shard, dan penulisan multi-shard terbatas pada background job, bukan jalur request.

## Kesimpulan

Melakukan sharding PostgreSQL dengan Citus sebagian besar adalah latihan desain yang terjadi sebelum baris pertama masuk. Kolom distribusi menentukan query mana yang lokal; colocation menentukan join mana yang murah; jumlah shard dan colocation group menentukan seberapa baik klaster bisa di-rebalance nanti; dan 2PC menentukan berapa banyak beban kerja yang membayar pajak lintas node. Benarkan keempatnya, dan Citus berperilaku seperti satu server PostgreSQL yang kebetulan punya lebih banyak core, memori, dan disk di belakangnya.

Secara operasional, perlakukan klaster sebagai sekumpulan instance PostgreSQL independen yang berbagi katalog metadata: backup setiap node terpisah, naikkan `max_prepared_transactions` sebelum penulisan terdistribusi pertama, rebalance sesuai jadwal alih-alih setelah insiden, dan isolasi tenant panas sebelum mereka mendistorsi seluruh peta penempatan. Validasi dengan jumlah task `EXPLAIN` lebih awal — sebelum beban produksi — karena itulah momen termurah untuk menemukan bahwa query panas ternyata tidak pernah menyertakan shard key.
