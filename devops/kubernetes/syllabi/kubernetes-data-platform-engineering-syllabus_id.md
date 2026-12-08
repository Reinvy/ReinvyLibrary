---
title: "Silabus Rekayasa Platform Data di Kubernetes"
description: "Kurikulum lanjutan 12 minggu untuk membangun dan mengoperasikan platform data di Kubernetes: penyimpanan untuk workload data, streaming Kafka dengan Strimzi, operator Spark dan Flink, analitik SQL Trino, perawatan tabel lakehouse, orkestrasi workflow, gang scheduling dan kuota untuk tim data, observabilitas pipeline, serta rekayasa biaya."
category: "devops"
technology: "kubernetes"
difficulty: "advanced"
type: "syllabus"
locale: "id"
---

# Silabus Rekayasa Platform Data di Kubernetes

## Ringkasan

Sebagian besar kurikulum Kubernetes mengajarkan cara menjalankan layanan tanpa state: Deployment di belakang Service, rolling update, lalu HPA. Platform data meruntuhkan hampir semua asumsi di balik model tersebut. Broker menyimpan state di disk dan melakukan rebalance ketika pod berpindah. Driver Spark mengoordinasikan ratusan executor berumur pendek yang semuanya start bersamaan dan semuanya gagal bila satu saja ditolak scheduler. Job streaming harus checkpoint ke penyimpanan durable dan melanjutkan dari offset yang tepat. Mesin analitik membutuhkan worker berumur panjang dengan profil memori yang heterogen. Semua workload terikat pada throughput, sebagian besar biaya keluar untuk object storage dan menit komputasi, dan kegagalannya senyap: pipeline yang berhenti menghasilkan baris baru tetap melaporkan pod yang sehat.

Silabus ini adalah dua belas minggu rekayasa untuk dunia tersebut. Ini bukan kursus Kafka atau kursus Spark; keduanya sudah ada di tempat lain. Yang dibahas adalah lapisan platform di bawahnya: storage class, pola operator, kebijakan penjadwalan, model kuota, model observabilitas, dan otomasi siklus hidup yang memungkinkan beberapa tim data berbagi satu cluster tanpa backfill satu tim membuat tim lain kelaparan.

Urutan materinya mengikuti platform yang benar-benar akan dibangun. Minggu 1–2 membangun fondasi fisik: node pool, storage class, scratch NVMe lokal, dan model biaya yang menyertainya. Minggu 3–5 menambahkan mesin ingestion dan batch, masing-masing diajarkan sebagai workload yang digerakkan operator dengan state machine sendiri, bukan sebagai CLI yang dijalankan manual. Minggu 6–8 naik ke lapisan atas: pemrosesan stream, penyajian SQL, dan tabel lakehouse, tempat kebenaran bergantung pada compaction, checkpointing, dan perilaku katalog sama besarnya dengan YAML. Minggu 9–12 adalah paruh operasional, dan di sinilah sebagian besar platform nyata gagal: orkestrasi dan backfill, gang scheduling serta keadilan antar tim, observabilitas tingkat pipeline yang mengukur data bukan pod, dan rekayasa biaya yang menjaga platform bersama tetap layak secara ekonomi.

Setiap modul diakhiri lab pada cluster nyata dengan object storage nyata — kind atau k3s untuk Modul 1–2 karena latihannya tentang mekanika penjadwalan, dan cluster terkelola (EKS, GKE, atau AKS) sejak Modul 3 karena driver CSI, taint node pool, dan identitas object storage berperilaku berbeda di sana. Peserta tidak pernah memakai `kubectl exec` ditambah `spark-submit` manual untuk menyelesaikan pekerjaan. Operator, custom resource, dan konfigurasi yang dikelola Git adalah satu-satunya jalur yang didukung, karena itulah yang dibutuhkan produksi.

## Kurikulum

### Modul 1: Platform Data sebagai Produk Kubernetes (Minggu 1)

- **Mengapa workload data adalah masalah platform yang berbeda**
  - Koordinasi stateful versus replikasi stateless: kebutuhan broker, driver, dan coordinator terhadap scheduler
  - Asimetri start-up dan shutdown: gelombang 400 executor dan job streaming 12 jam memiliki kebutuhan penjadwalan yang berlawanan
  - Semantik kegagalan: restart pod murah untuk web tier dan mahal untuk driver Spark
- **Pola operator sebagai antarmuka platform**
  - Mengapa setiap layanan data di Kubernetes dikirim sebagai CRD plus controller
  - Membaca status condition operator, bukan menebak dari kondisi pod
  - Jalur upgrade versi: konversi CRD, validasi webhook, dan rolling restart yang dipimpin operator
- **Arsitektur referensi**
  - Peta lapisan: ingestion, pemrosesan, penyajian, orkestrasi, tata kelola
  - Topologi node pool: general, memory-optimized, scratch NVMe lokal, spot untuk batch
  - Model namespace dan kepemilikan yang mengikuti batas tim, bukan batas alat
- **Lab**: siapkan cluster dengan tiga node pool (satu diberi taint untuk batch), deploy satu operator, lalu dokumentasikan setiap lapisan platform yang akan dibangun beserta keputusan resource, kuota, dan observabilitas yang masih ditunda

### Modul 2: Penyimpanan dan Substrat Node untuk Workload Data (Minggu 2)

- **Object storage sebagai system of record**
  - Mengapa object storage, bukan PVC, menyimpan checkpoint, data tabel, dan spill shuffle pada platform elastis
  - Identitas workload untuk akses bucket: IRSA, Workload Identity, atau managed identity — bukan kunci statis di dalam Secret
  - Pola request yang penting: banyak GET kecil versus pembacaan sekuensial besar, dan bagaimana masing-masing muncul sebagai latensi
- **Block dan file storage saat benar-benar dibutuhkan**
  - Driver CSI, StorageClass, `volumeBindingMode: WaitForFirstConsumer`, dan batasan topologi
  - Reclaim policy dan tagihan volume yatim yang tidak disadari selama tiga bulan
  - Perilaku ekspansi volume per driver, dan mengapa memperbesar PVC StatefulSet tetap butuh rolling restart
- **NVMe lokal sebagai ruang scratch**
  - Volume ephemeral, risiko hostPath, dan penggunaan local PV atau dukungan scratch bawaan operator
  - Penempatan shuffle dan spill: tuas performa terbesar untuk Spark dan Flink
  - Menentukan kapasitas scratch dari perkiraan volume shuffle, bukan dari ukuran node
- **Model biaya substrat**
  - Hitungan per GB-bulan untuk storage class versus biaya per request untuk object storage
  - Pool spot dan preemptible: penanganan interupsi untuk batch, dan mengapa keduanya salah untuk broker
- **Lab**: sediakan dua StorageClass (network-attached dan lokal), tulis checkpoint dari job contoh ke object storage, lalu evict pod di tengah proses dan buktikan job melanjutkan dari checkpoint

### Modul 3: Ingestion Streaming dengan Kafka di Kubernetes (Minggu 3)

- **Strimzi sebagai control plane Kafka untuk cluster**
  - Resource `Kafka` dan `KafkaNodePool`: memisahkan identitas pool broker dari konfigurasi broker
  - Mode KRaft: penentuan jumlah kuorum controller, dan konsekuensi operasional tanpa ZooKeeper
  - Desain listener: TLS internal, akses eksternal untuk konsumen lintas cluster, dan autentikasi listener
- **Penyimpanan dan identitas broker**
  - Template PVC per broker, pemilihan storage class, dan alasan penyimpanan broker tidak boleh di node spot
  - Rack awareness dan constraint spread topologi agar replika tidak berbagi node atau zona
  - Rolling restart, `strimzi.io/manual-rolling-update`, dan peran Cruise Control dalam rebalance setelahnya
- **Kapasitas dan desain topik**
  - Replication factor, `min.insync.replicas`, dan pertukaran ketersediaan versus durabilitas
  - Jumlah partisi sebagai keputusan sekali jalan: batas paralelisme konsumen, biaya rebalance, beban metadata
  - Retensi berbasis waktu versus ukuran, dan tiered storage untuk retensi panjang tanpa disk lokal tak terbatas
- **Lab**: jalankan cluster tiga broker bermode KRaft dengan penempatan rack-aware, buat topik dengan kebijakan durabilitas yang disengaja, lalu matikan satu broker saat trafik produser tinggi dan buktikan tidak ada kehilangan data serta tidak ada gangguan konsumen

### Modul 4: Operasi Streaming yang Andal (Minggu 4)

- **Manajemen skema dan kontrak**
  - Deployment Schema Registry, mode kompatibilitas (backward, forward, full), dan biaya migrasi bila salah pilih
  - Strategi penamaan subject dan aturan evolusi yang tetap bertahan setelah tim berganti nama
- **Keandalan konsumen**
  - Consumer group, pembagian partisi, dan mengapa konsumen lambat merupakan insiden ketersediaan
  - Strategi commit offset dan biaya reproduksibilitas dari pemrosesan at-least-once
  - Lag sebagai SLI utama, dengan ambang alert yang diturunkan dari laju konsumsi bukan angka tetap
- **Lintas cluster dan disaster recovery**
  - Pilihan topologi MirrorMaker 2: active-passive, active-active, dan masalah penerjemahan offset
  - Runbook failover: pengalihan endpoint DNS atau klien, verifikasi lag, dan rekonsiliasi jendela duplikat
  - Strategi backup untuk metadata topik dan offset konsumen, bukan hanya data pesan
- **Lab**: bangun mirror active-passive ke cluster kedua, kirim pesan yang tidak kompatibel dengan skema untuk membuktikan registry menolaknya, lalu jalankan drill failover dan dokumentasikan selisih data yang terukur

### Modul 5: Pemrosesan Batch dengan Spark di Kubernetes (Minggu 5)

- **Spark Kubernetes Operator**
  - Resource `SparkApplication` dan `ScheduledSparkApplication`: image, main resource, argumen, dan restart policy
  - Siklus hidup driver: apa yang terjadi pada executor ketika pod driver mati, dan cara membatasi radius dampaknya
  - Pod template untuk executor — node selector, toleration, mount scratch, dan injeksi sidecar
- **Menjadwalkan ratusan pod sekaligus**
  - Dynamic allocation versus jumlah executor tetap di cluster bersama
  - Gang scheduling: mengapa job yang baru sebagian berjalan lebih boros daripada job yang menunggu di antrean
  - Antrean melalui petunjuk Kueue atau Volcano, dan risiko preemption yang diterima job panjang
- **Rekayasa shuffle dan spill**
  - Shuffle disk lokal versus remote shuffle service; mengukur mana yang benar-benar dibutuhkan job Anda
  - Model memori executor: overhead, off-heap, dan diagnosis OOMKilled yang hampir selalu bukan soal ukuran heap saja
  - Adaptive query execution dan penentuan ukuran partisi agar jumlah task tetap wajar
- **Lab**: jalankan job berisi join berat di node pool spot yang bertahan dari preemption executor, lalu pangkas waktu eksekusi secara signifikan dengan memindahkan shuffle ke NVMe lokal dan menyetel ukuran executor — beserta angka sebelum dan sesudah

### Modul 6: Pemrosesan Stream dengan Flink (Minggu 6)

- **Flink Kubernetes Operator**
  - Resource `FlinkDeployment` dan `FlinkSessionJob`, mode upgrade job (`stateless`, `savepoint`, `last-state`)
  - Checkpoint storage di object storage: interval, timeout, dan ambang checkpoint inkremental
  - High availability: pemilihan leader melalui ConfigMap, failover JobManager, dan anggaran waktu pemulihan
- **State dan semantik exactly-once**
  - Keyed state, state backend (hashmap di heap versus RocksDB dengan disk lokal), dan pertumbuhan ukuran state selama berbulan-bulan
  - Sink dua fase commit versus upsert idempoten: memilih per sistem tujuan
  - Watermark, allowed lateness, dan makna operasional dari watermark yang macet
- **Autoscaling dan kaitan observabilitas**
  - Autoscaler bawaan, keputusan berbasis metrik, dan biaya cold-start setelah scale-up
  - Deteksi backpressure dan apa yang dikatakannya tentang kapasitas hilir
- **Lab**: deploy job stateful dengan state RocksDB, ambil savepoint, upgrade image job dengan restore `last-state`, dan buktikan output exactly-once dengan merekonsiliasi jumlah di sink setelah memicu kegagalan TaskManager

### Modul 7: Penyajian Analitik SQL dengan Trino (Minggu 7)

- **Topologi coordinator dan worker**
  - Coordinator sebagai single point of failure: penentuan ukuran, heap JVM, dan alasan tidak boleh menempatkannya bersama worker
  - Worker pool per kelas workload (interaktif versus ETL), dipisahkan melalui node pool dan limit resource
  - Konfigurasi katalog: Iceberg, Hive Metastore, JDBC, dan penanganan kredensial yang menghindari secret di file properties
- **Rekayasa performa query**
  - Perilaku pushdown connector dan predikat yang diam-diam mematikannya
  - Pilihan distribusi join dan biaya broadcast yang tidak muat
  - Resource group untuk isolasi workload, antrean, dan batas konkurensi per tim
- **Mengoperasikan tier SQL bersama**
  - Batas per query, konfigurasi spill-to-disk, dan pesan kegagalan yang berarti "butuh memori worker lebih besar"
  - Tata kelola session property dan pengalaman self-service yang tidak menuntut akses cluster
- **Lab**: siapkan coordinator dengan dua worker pool, jalankan query analitik yang sama pada data terpartisi dan tidak terpartisi, lalu terapkan resource group yang membatasi konkurensi satu tim tanpa menurunkan latensi tim lain

### Modul 8: Tabel Lakehouse dan Otomasi Perawatan (Minggu 8)

- **Keputusan format tabel dan katalog**
  - Iceberg, Delta, dan Hudi: isolasi snapshot, hidden partitioning, dan perbedaan dukungan update yang penting secara operasional
  - Pilihan katalog — Hive Metastore, REST catalog, Nessie, Polaris — dan jaminan commit atomik masing-masing
  - Tata letak metadata di object storage, dan mengapa banyak file metadata kecil memperlambat waktu perencanaan
- **Beban perawatan yang jarang dijadwalkan**
  - Compaction file kecil: strategi bin-packing, ukuran file target, dan menjalankannya tanpa menahan write lock berjam-jam
  - Snapshot expiry dan pembersihan file yatim sebagai CronJob dengan kebijakan retensi yang benar
  - Penulisan ulang manifest dan pengaruhnya terhadap latensi perencanaan query
- **Tata kelola dan siklus hidup**
  - Evolusi partisi dan jalur migrasi untuk tabel yang sudah ada
  - Penegakan kebijakan retensi: legal hold, penghapusan GDPR, dan perbedaan antara "di-drop" dan "benar-benar hilang"
- **Lab**: ingest data dengan file yang sengaja dibuat kecil, ukur latensi perencanaan sebelum dan sesudah compaction, jadwalkan compaction plus snapshot expiry sebagai CronJob Kubernetes, dan tunjukkan selisih biaya object storage

### Modul 9: Orkestrasi dan Penjadwalan Berbasis Data (Minggu 9)

- **Memilih orkestrator**
  - Argo Workflows untuk DAG yang native container; Airflow dengan `KubernetesExecutor` untuk DAG yang kaya ekosistem
  - Di mana scheduler sebaiknya berada: di dalam cluster atau eksternal, dan radius dampak masing-masing
  - Resource request pada template task: penyebab paling umum pipeline tidak dapat dijadwalkan
- **Backfill dan idempotensi**
  - Run berparameter, backfill berbasis partisi, dan batas konkurensi agar backfill tidak membuat trafik produksi kelaparan
  - Penulisan idempoten: kunci merge-on-read, jalur output deterministik, dan keamanan eksekusi ulang
  - Kebijakan prioritas dan preemption agar backfill 90 hari tidak pernah mengalahkan job kritis per jam
- **Lineage dan kontrak data**
  - Mengirim event OpenLineage dari Spark, Flink, dan Trino sehingga lineage tingkat kolom dapat diturunkan
  - Kontrak data sebagai gerbang pipeline: asersi skema, kesegaran, dan volume yang diperiksa sebelum promosi
- **Lab**: orkestrasikan pipeline tiga tahap (ingest, transform, publish) dengan backfill terpartisi, buktikan eksekusi ulang satu partisi bersifat idempoten, dan tangkap lineage untuk seluruh graf

### Modul 10: Penjadwalan, Kuota, dan Multi-Tenansi untuk Tim Data (Minggu 10)

- **Gang scheduling dan pembagian adil**
  - `ClusterQueue` dan `LocalQueue` Kueue serta borrowing antar cohort; Volcano untuk pod group dan keadilan antrean
  - Mengapa platform data membutuhkan admission kuota, bukan hanya mengandalkan ResourceQuota
  - Preemption: apa yang harus mampu ditanggung job Spark yang dipreempt, dan cara memastikan hal itu terpenuhi
- **Desain namespace dan kuota**
  - Satu namespace per tim, satu per environment, atau keduanya — beserta konsekuensi RBAC dan network policy
  - Default `LimitRange` agar request yang terlupa tidak menjadi insiden seluruh node
  - Headroom kuota: perbedaan antara batas keras dan porsi yang dapat dipinjam
- **Kendali noisy-neighbour**
  - Throttling CPU versus tekanan memori: mana yang muncul sebagai "platform lambat"
  - Bandwidth disk dan jaringan sebagai sumber daya bersama di node data, dengan batas tingkat cgroup bila tersedia
  - Taint node pool sebagai alat isolasi yang kasar namun andal untuk broker dan driver
- **Lab**: konfigurasikan dua ClusterQueue dengan borrowing, lalu jalankan tiga workload bersamaan (streaming, batch, SQL ad-hoc) dan tunjukkan pembagian adil plus penegakan kuota saat terjadi kontensi

### Modul 11: Observabilitas yang Mengukur Data, Bukan Pod (Minggu 11)

- **SLI pipeline**
  - Kesegaran, kelengkapan, volume, distribusi, dan stabilitas skema — serta cara menghitung masing-masing
  - Mengubah SLI kesegaran menjadi SLO dengan error budget yang mengarahkan alert
  - Alert pada lag dan watermark yang macet, bukan pada jumlah restart pod
- **Metrik dan trace per mesin**
  - Kafka: metrik broker dan consumer group, partisi under-replicated, kesehatan controller
  - Spark: kehilangan executor, spill, skew, dan durasi per stage; Flink: durasi checkpoint, backpressure, ukuran state
  - Distributed trace untuk job dan query, serta korelasinya dengan ID run orkestrasi
- **Gerbang kualitas data dan respons insiden**
  - Asersi di dalam pipeline (jumlah baris, rasio null, pemeriksaan referensial) dengan perilaku fail-fast versus karantina
  - Runbook untuk empat insiden umum: tidak ada data, data salah, data terlambat, data duplikat
  - Post-incident review yang berakhir pada test, monitor, atau kontrol otomatis — bukan pada dokumen
- **Lab**: instrumentasikan platform, definisikan dua SLO, sengaja munculkan produser yang terlambat, dan tunjukkan bahwa alert kesegaran menyala sebelum konsumen hilir menyadari ada baris yang hilang

### Modul 12: Biaya, Performa, dan Rekayasa Siklus Hidup (Minggu 12)

- **Ekonomi unit platform data**
  - Biaya per GB yang di-ingest, per query, per eksekusi pipeline — dan dari mana atribusinya benar-benar berasal
  - Label, namespace, dan penandaan node pool sebagai tiga lapisan atribusi biaya
  - Pertukaran penyimpanan versus komputasi: retensi, frekuensi compaction, dan kehangatan cache
- **Right-sizing dan elastisitas**
  - Penentuan ukuran executor dan worker dari utilisasi terukur, bukan dari kebiasaan
  - Strategi spot per kelas workload, dengan anggaran interupsi dan frekuensi checkpoint yang disesuaikan
  - Scale-to-zero untuk endpoint interaktif dan anggaran cold-start yang masih ditoleransi pengguna
- **Rekayasa siklus hidup dan upgrade**
  - Urutan upgrade operator, CRD, dan mesin, dengan kriteria rollback yang ditetapkan sejak awal
  - Siklus hidup cluster: rotasi node pool, version skew, dan pengosongan broker atau driver dengan aman
  - Artefak roadmap platform: layanan yang didukung, kebijakan deprecation, dan kontrak on-call
- **Lab**: susun model biaya untuk platform yang telah dibangun, identifikasi tiga pemicu pengeluaran terbesar beserta buktinya, terapkan satu optimasi, lalu ukur penurunan biaya sekaligus dampaknya terhadap keandalan

## Proyek Akhir

Peserta membangun dan mengoperasikan platform data referensi yang melayani dua tim internal dari satu cluster. Tim ingestion memiliki aliran event transaksional; tim analitik memiliki tabel terkurasi dan permukaan SQL. Keduanya berbagi cluster, dan tidak satu pun boleh menurunkan kualitas layanan yang lain.

Hasil kerja wajib mencakup: substrat node pool dan penyimpanan dengan scratch NVMe lokal untuk shuffle serta object storage untuk checkpoint dan data tabel; cluster Kafka KRaft yang dikelola Strimzi dengan penempatan rack-aware, kebijakan durabilitas, dan mirror ke cluster kedua untuk disaster recovery; lapisan batch Spark yang berjalan di kapasitas spot dengan gang scheduling dan bertahan dari preemption; lapisan streaming Flink dengan state RocksDB, upgrade berbasis savepoint, dan output exactly-once ke lakehouse; lakehouse Iceberg dengan katalog yang berfungsi serta compaction dan snapshot expiry terjadwal; tier penyajian Trino dengan worker pool terisolasi per workload dan resource group; pipeline terorkestrasi dengan backfill terpartisi dan eksekusi ulang idempoten; kebijakan kuota yang terbukti mencegah satu tim membuat tim lain kelaparan; serta observabilitas yang melaporkan kesegaran terhadap SLO beserta runbook untuk empat insiden data standar.

Platform harus reproducible dari konfigurasi deklaratif di Git, dapat dipulihkan dari kehilangan seluruh cluster dengan langkah terdokumentasi, dan dapat dipertanggungjawabkan secara ekonomi: peserta mempresentasikan biaya unit per eksekusi pipeline dan per query beserta bukti di balik angkanya.

## Kriteria Penilaian

- **Tugas**: Sebelas lab praktik, masing-masing dikumpulkan sebagai manifest yang reproducible plus analisis tertulis tentang apa yang diukur dan apa yang gagal. Dinilai dari kebenaran konfigurasi, apakah drill kegagalan benar-benar mereproduksi kegagalan, dan kualitas penalaran atas trade-off.
- **Kuis Modul**: Kuis singkat setelah Minggu 4, 8, dan 12 mencakup durabilitas streaming, mekanika perawatan tabel, dan ekonomi unit.
- **Proyek Akhir**: Dievaluasi dari kelengkapan arsitektur berlapis, kebenaran operasi stateful (restore checkpoint, upgrade savepoint, failover broker, idempotensi backfill), kekuatan kontrol multi-tenansi (admission kuota, gang scheduling, bukti isolasi), kematangan operasional (alert berbasis SLO, runbook, rencana upgrade), serta kredibilitas model biaya. Platform dinyatakan lulus bila ingestion dan streaming tetap sehat saat backfill besar berjalan, job streaming pulih dari savepoint tanpa kehilangan data, dan angka kesegaran serta biaya yang dilaporkan konsisten dengan sistem di baliknya.
- **Tinjauan Sejawat**: Satu tinjauan terstruktur atas runbook insiden peserta lain, berfokus pada apakah jalur diagnosis cocok dengan mode kegagalannya.

## Referensi

- Dokumentasi Kubernetes — workload, penjadwalan, storage class, dan manajemen resource
- Dokumentasi Strimzi — resource Kafka dan KafkaNodePool, Cruise Control, serta konfigurasi listener
- Dokumentasi Apache Spark on Kubernetes dan referensi Kubeflow Spark Operator
- Dokumentasi Apache Flink Kubernetes Operator — checkpointing, savepoint, dan autoscaling
- Dokumentasi Apache Iceberg — perawatan tabel, compaction, dan opsi katalog
- Dokumentasi Trino — resource group, pushdown connector, dan tuning query
- Dokumentasi Kueue dan Volcano — ClusterQueue, borrowing antar cohort, dan gang scheduling
- Panduan Apache Airflow KubernetesExecutor dan operator Argo Workflows
- Referensi spesifikasi OpenLineage dan kontrak data
- The Data Engineering Cookbook, Designing Data-Intensive Applications karya Martin Kleppmann, dan Google SRE Workbook tentang SLO serta error budget
