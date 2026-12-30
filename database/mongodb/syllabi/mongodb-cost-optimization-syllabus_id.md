---
title: "Silabus Optimasi Biaya dan Perencanaan Kapasitas MongoDB"
description: "Kurikulum 12 minggu tingkat lanjut bagi insinyur database, tim platform, dan praktisi FinOps untuk menguasai rekayasa biaya MongoDB — dimensi penagihan, pengukuran beban kerja dan chargeback, perencanaan kapasitas dan right-sizing, ekonomi indeks serta penyimpanan, biaya topologi dan egress, hingga guardrail tata kelola yang menjaga pengeluaran tetap terprediksi."
category: "database"
technology: "mongodb"
difficulty: "advanced"
type: "syllabus"
locale: "id"
---

# Silabus Optimasi Biaya dan Perencanaan Kapasitas MongoDB

## Ringkasan

Silabus 12 minggu tingkat lanjut ini dirancang bagi insinyur database, tim platform, dan praktisi FinOps yang sudah menjalankan MongoDB di produksi dan kini harus menjawab pertanyaan yang lebih sulit daripada "apakah ini berjalan?" — "berapa biayanya, berapa biayanya kuartal depan, dan biaya mana yang sengaja kita pilih?" MongoDB menagih pada beberapa dimensi independen sekaligus: jam instance compute, penyimpanan yang diprovisikan, IOPS yang dikonsumsi, snapshot backup, transfer data antar-region, dan tier dukungan. Satu indeks yang tidak pernah ditinjau, shard key yang memusatkan penulisan pada satu anggota, atau aturan retensi yang tak pernah menghapus apa pun dapat menggandakan tagihan bulanan tanpa menyentuh satu baris pun kode aplikasi.

Kurikulum ini memperlakukan biaya sebagai properti rekayasa lapisan data, bukan urusan finansial yang dipikirkan belakangan. Peserta memulai dari model penagihan yang sebenarnya — meter apa saja yang ada, bagaimana masing-masing bergerak, dan keputusan aplikasi mana yang menggerakkannya — lalu membangun disiplin pengukuran yang membuat optimasi aman: memprofilkan bentuk beban kerja nyata, mengatribusikan pengeluaran per tenant dan per fitur, serta memperkirakan kapasitas dari kurva working set dan pertumbuhan alih-alih menebak. Dari situ kursus menelusuri tuas-tuasnya sesuai urutan dampak: pemilihan tier cluster dan autoscaling, jejak indeks dan efisiensi kueri, kompresi serta tata letak penyimpanan WiredTiger, siklus hidup data dan tiering arsip, ekonomi topologi replica set dan sharded, biaya jaringan dan backup, hingga akhirnya trade-off konkurensi dan caching yang biasanya dibingkai sebagai pekerjaan performa tetapi sebenarnya adalah keputusan pengeluaran.

Setiap modul memasangkan model biaya dengan pengukuran yang membuktikannya dan perubahan yang menangkapnya. Peserta tidak mengoptimalkan berdasarkan intuisi: setiap lab mensyaratkan baseline, hipotesis, metrik spesifik yang harus bergerak, dan rencana rollback, sehingga penghematan dapat diatribusikan dan tidak pernah menukar keandalan secara diam-diam. Kursus ditutup dengan tata kelola — anggaran, deteksi anomali, guardrail policy as code, laporan showback, dan irama tinjauan yang mencegah biaya merayap kembali.

Pada akhir kursus ini, peserta akan mampu memodelkan pengeluaran MongoDB dari prinsip dasar, menginstrumentasi atribusi biaya lintas tenant dan fitur, memperkirakan kapasitas dengan pita keyakinan yang dinyatakan, menjalankan kampanye right-sizing dan pemangkasan indeks yang bertahan di bawah beban produksi, serta memasang guardrail yang membuat kecelakaan mahal sulit terjadi secara struktural, bukan sekadar tidak dianjurkan.

## Kurikulum

### Modul 1: Model Biaya MongoDB (Minggu 1)

- **Bagaimana pengeluaran sebenarnya bertambah**
  - Meter penagihan: jam instance compute, penyimpanan yang diprovisikan, IOPS, transfer data masuk dan keluar, penyimpanan snapshot backup, dukungan serta fitur premium
  - Perbedaan antara kapasitas yang diprovisikan dan kapasitas yang dikonsumsi, dan mengapa selisih itulah tempat anggaran mati
  - Biaya tetap (tier dasar per lingkungan) versus biaya variabel (pertumbuhan, lonjakan trafik, utang retensi)
  - Total biaya kelolaan sendiri: perangkat keras, replika, kelas penyimpanan, target backup, dan tenaga operasional yang mudah dilupakan

- **Memetakan keputusan aplikasi ke meter penagihan**
  - Ukuran dokumen dan pilihan indeks menggerakkan meter penyimpanan dan IOPS
  - Read preference dan pola replicate-your-reads menggerakkan meter transfer data
  - Kebijakan retensi menggerakkan kurva penyimpanan lebih besar daripada keputusan tunggal lainnya
  - Pola kueri dengan collection scan langsung berubah menjadi tekanan IOPS dan tier

- **Kosakata biaya dan unit economics**
  - Biaya per juta operasi, per tenant aktif, per gigabyte tersimpan, per request yang dilayani
  - Menormalkan mata uang: membuat unit biaya sebanding lintas cluster, region, dan tier
  - Mengapa total pengeluaran bulanan adalah indikator tertinggal dan unit cost adalah indikator terdepan
  - Menyepakati baseline biaya sebelum optimasi apa pun dimulai

### Modul 2: Pengukuran dan Atribusi Biaya (Minggu 2)

- **Himpunan metrik yang menjelaskan pengeluaran**
  - `serverStatus`, `collStats`, `dbStats`, dan `$indexStats` sebagai bahan mentah analisis biaya
  - Operasi per detik, rasio scanned-to-returned, kedalaman antrean, dan tekanan cache
  - Ukuran working set versus memori tersedia: sinyal kapasitas paling prediktif
  - Distribusi operasi primer versus sekunder dan pertanyaan read-scaling yang dijawabnya

- **Infrastruktur profiling**
  - Mengaktifkan database profiler pada ambang operasi lambat yang tepat tanpa membanjiri oplog
  - Atlas Query Profiler dan Performance Advisor sebagai tampilan terkelola atas data yang sama
  - Mengagregasi keluaran profiler per namespace, nama app, dan bentuk kueri, digabung dengan `$collStats`
  - Disiplin sampling: cara memprofilkan jendela yang representatif, bukan sore yang beruntung

- **Atribusi dan showback**
  - Menandai koleksi dan operasi dengan metadata aplikasi untuk memisahkan beban kerja
  - Atribusi per tenant pada cluster yang dipakai bersama: volume request, porsi penyimpanan, porsi indeks
  - Mengalokasikan overhead bersama (backup, replika, monitoring) dengan aturan yang terdokumentasi
  - Mengubah atribusi menjadi laporan yang dapat ditindaklanjuti tim produk, bukan sekadar spreadsheet

### Modul 3: Dasar Perencanaan Kapasitas (Minggu 3)

- **Sizing dari bentuk beban kerja**
  - Rasio puncak terhadap rata-rata, kurva musiman, dan kebijakan headroom yang mengikutinya
  - Intuisi antrean: mengapa throughput runtuh secara nonlinier begitu utilisasi melewati jurang
  - Profil berat baca versus berat tulis versus campuran dan sumber daya yang dikonsumsi masing-masing
  - Memetakan profil beban kerja ke tier awal, lalu memvalidasinya alih-alih memercayainya

- **Perencanaan working set dan memori**
  - Memperkirakan working set dari ukuran indeks, porsi dokumen panas, dan pola kueri
  - Kardinalitas indeks dan pengaruhnya pada jejak indeks
  - Mendeteksi tekanan eviction cache sebelum latensi menyadarinya
  - Merencanakan memori untuk himpunan indeks masa depan, bukan hanya yang sekarang ada

- **Peramalan pertumbuhan**
  - Pemodelan pertumbuhan penyimpanan dari jumlah dokumen, ukuran rata-rata, dan jendela retensi
  - Pergeseran rasio kompresi seiring data menua dan populasi field berubah
  - Perencanaan skenario: trafik berlipat dua, jalur tulis fitur baru, lonjakan onboarding tenant
  - Menyatakan perkiraan dengan pita keyakinan dan tanggal tinjauan, bukan satu angka tunggal

- **Kalibrasi beban**
  - Menggunakan generator beban terhadap cluster staging untuk menemukan lutut sesungguhnya, bukan angka brosur
  - Mencatat rekaman kalibrasi: tier, beban kerja, batas atas throughput, dan hambatan yang teramati
  - Mengkalibrasi ulang setelah perubahan skema atau indeks besar

### Modul 4: Right-Sizing Cluster dan Tier (Minggu 4)

- **Pemilihan instance**
  - Keluarga general purpose, low CPU, dan local NVMe serta beban kerja yang cocok untuk masing-masing
  - Kapan memori lebih besar mengalahkan CPU lebih banyak, dan kapan keduanya bukan kendala pengikat
  - Kelas penyimpanan dan provisi IOPS: biaya menjamin performa
  - Tier serverless dan flex sebagai uji kecocokan terhadap beban kerja steady-state

- **Autoscaling secara sengaja**
  - Ambang autoscaling compute dan storage, cooldown, serta interaksinya dengan lonjakan trafik
  - Mengapa autoscaling adalah jaring pengaman, bukan strategi sizing
  - Mengamati kejadian scale untuk osilasi — tanda tangan ambang yang diset terlalu ketat
  - Implikasi biaya autoscaling turun: minimum apa yang melindungi ketersediaan, dan berapa biayanya

- **Kampanye right-sizing**
  - Baseline, hipotesis, tier target, metrik guardrail, dan aturan rollback yang ditulis sebelum menyentuh apa pun
  - Mengubah ukuran produksi dengan aman: replika dulu, lalu anggota electable, dengan health gate
  - Memverifikasi kemenangan dengan metrik unit cost yang sama dengan yang dipakai di baseline
  - Studi kasus: cluster yang berjalan dengan dua puluh persen kapasitas terprovisi untuk melayani trafik yang sama

### Modul 5: Ekonomi Indeks dan Efisiensi Kueri (Minggu 5)

- **Matematika jejak indeks**
  - Biaya per entri: ukuran key, pointer, dan overhead B-tree untuk storage engine yang dipakai
  - Urutan field pada indeks compound dan mengapa prefix redundan membuang seluruh pepohonan indeks
  - Covering index sebagai teknik pengurangan IOPS, dihargai terhadap biaya penyimpanannya
  - Mendeteksi indeks tak terpakai dan duplikat dengan `$indexStats` serta profiler, lalu membuktikan keamanannya sebelum dihapus

- **Pola kueri yang diam-diam paling mahal**
  - Collection scan pada koleksi besar: kueri termurah untuk ditulis dan termahal untuk dijalankan
  - Tahap sort yang tumpah ke disk dan indeks yang akan menghilangkannya
  - Fan-out `$lookup` dan biaya tahap pipeline tanpa batas
  - Regex, `$or`, dan filter tak selektif yang mengalahkan estimasi selektivitas

- **Menjalankan kampanye optimasi**
  - Memeringkat bentuk kueri berdasarkan total biaya, bukan berdasarkan latensi tunggal terburuk
  - Mengubah satu hal, mengukur jendela yang sama, dan menyimpan sebelum serta sesudahnya
  - Mengenali saat jawaban yang benar adalah indeks, perubahan skema, atau lapisan caching
  - Mencatat kampanye agar insinyur berikutnya mewarisi penalaran, bukan hanya daftar indeks

### Modul 6: Jejak Penyimpanan dan Rekayasa Kompresi (Minggu 6)

- **Bagaimana WiredTiger menyimpan byte**
  - Kompresi koleksi versus indeks dan codec bawaannya, beserta trade-off CPU-nya
  - Sizing jurnal dan oplog: apa yang dibayar oleh durability dalam disk dan apa yang tidak
  - Ruang kosong, fragmentasi, dan perbedaan antara ukuran logis dan fisik
  - Mengapa `compact` dan resync adalah pemeliharaan terjadwal yang berbiaya, bukan perbaikan rutin

- **Penghematan di tingkat skema**
  - Panjang nama field pada document store: biaya majemuk dari key yang bertele-tele
  - Pilihan tipe BSON dan keadilan tipe numerik pada koleksi besar
  - Bucket pattern dan dokumen pra-agregat versus satu dokumen per peristiwa
  - Koleksi time series sebagai keputusan kompresi yang sama besarnya dengan keputusan kueri

- **Menurunkan tier byte dari jalur panas**
  - Aturan Online Archive dan pengaruhnya pada ukuran hot tier serta himpunan indeksnya
  - Atlas Data Federation untuk mengueri data dingin tanpa membayar agar data itu duduk di memori
  - Ekspor ke object storage sebagai tujuan arsip dengan biaya pengambilan tersendiri
  - Mendokumentasikan data mana yang panas, hangat, dan dingin, serta bagaimana batasnya bergeser

### Modul 7: Siklus Hidup Data dan Kendali Biaya Retensi (Minggu 7)

- **Retensi sebagai kebijakan rekayasa**
  - Menerjemahkan persyaratan retensi regulasi dan produk menjadi aturan penghapusan
  - TTL index: granularitas monitoring, biaya indeks, dan tumpukan penghapusan yang bisa ditimbulkannya
  - Penghapusan rentang berdasarkan partisi waktu versus TTL, dan kapan masing-masing lebih murah
  - Membuktikan penghapusan terjadi: bukti audit yang sekaligus memenuhi kepatuhan

- **Pipeline arsip**
  - Ekspor, verifikasi, lalu hapus — urutan yang mencegah kehilangan data
  - Pekerjaan arsip inkremental yang menghormati trafik tulis dan lag replika
  - Menerapkan kebijakan arsip ke koleksi yang sudah ada tanpa downtime
  - Akuntansi biaya untuk byte yang diarsipkan versus byte di hot tier

- **Ekonomi retensi dalam praktik**
  - Kurva retensi: biaya setiap bulan tambahan riwayat pada pertumbuhan saat ini
  - Menegosiasikan retensi dengan pemilik produk menggunakan kurva itu, bukan opini
  - Menyelaraskan retensi backup dengan retensi data agar tidak ada yang hidup melebihi tujuannya

### Modul 8: Ekonomi Topologi (Minggu 8)

- **Redundansi adalah pos biaya**
  - Replica set tiga anggota sebagai lantai biaya standar dan apa yang dibeli setiap anggota tambahan
  - Pengaturan multi-region dan multi-cloud: tagihan latensi, ketersediaan, dan transfer
  - Anggota electable versus analytical versus read-only dan beban kerja yang diserapnya
  - Hidden member dan delayed replica sebagai asuransi dengan premi terukur

- **Sharding dan efek biaya shard key**
  - Distribusi shard key yang tak merata membiarkan satu anggota panas sementara yang lain menganggur
  - Migrasi chunk sebagai biaya latar yang muncul saat rebalancing
  - Zone sharding untuk isolasi beban kerja dan biaya memaku data ke region tertentu
  - Kapan cluster yang lebih besar lebih murah daripada cluster ditambah sistem analitik

- **Keputusan read scaling**
  - Read preference dan biaya memindahkan pembacaan antar-region
  - Pembacaan dari sekunder sebagai peredam beban hanya bila beban kerja benar-benar toleran terhadap data basi
  - Memutuskan antara scale up, scale out, dan caching — dengan angka di depan mata

### Modul 9: Biaya Jaringan, Backup, dan Telemetri (Minggu 9)

- **Transfer data**
  - Ingress, egress, antar-region, dan antar-provider serta bagaimana masing-masing ditagih
  - Private Link dan peering sebagai kendali keamanan sekaligus keputusan biaya
  - Topologi aplikasi yang chatty dan batching yang menghilangkan perjalanan pulang-pergi
  - Change stream dan pipeline CDC: transfer yang dihasilkannya di hilir database

- **Ekonomi backup**
  - Pertumbuhan penyimpanan snapshot versus kebijakan retensi, dan biaya restore dari kebijakan panjang
  - Frekuensi backup, snapshot inkremental, dan jendela point-in-time sebagai pilihan anggaran
  - Latihan restore: membuktikan pemulihan sambil membelanjakan seminimum mungkin untuk geladi
  - Menyesuaikan arsitektur backup dengan tujuan pemulihan yang benar-benar disepakati

- **Pengeluaran telemetri**
  - Verbositas log, pengaturan profiler, dan tier monitoring sebagai biaya berkelanjutan
  - Kardinalitas metrik: pengali senyap dalam tagihan observability
  - Sampling dan retensi pipeline log sebagai kendali biaya di sisi observability
  - Memutuskan apa yang disimpan pada fidelitas penuh dan apa yang disampel

### Modul 10: Konkurensi, Koneksi, dan Tuas Efisiensi (Minggu 10)

- **Efisiensi koneksi dan pooling**
  - Overhead koneksi per server: biaya memori dan penjadwalan per koneksi terbuka
  - Sizing pool untuk armada aplikasi, dan matematika fan-out yang membuat pool terlalu besar
  - Badai koneksi, amplifikasi retry, dan kenaikan tier yang bisa dipicunya
  - Pengaturan load balancer dan connection string yang menjaga pool tetap jujur

- **Tuning jalur tulis**
  - Trade-off write concern: jaminan durability yang dihargai dalam latensi dan throughput
  - Batching bulk write, ordered versus unordered, dan perjalanan pulang-pergi yang dihematnya
  - Desain idempotensi yang menghindari badai retry saat beban tinggi
  - Disiplin cakupan transaksi: menjaga transaksi multi-dokumen tetap singkat dan jarang

- **Caching dan keputusan build-versus-buy**
  - Cache-aside dengan TTL versus tier cache khusus, dihargai dari ujung ke ujung
  - Memutuskan pembacaan mana yang tak perlu pernah mencapai database
  - Strategi invalidasi sebagai biaya tersembunyi dari caching
  - Kapan kueri termurah adalah kueri yang tidak dikirim

### Modul 11: Tata Kelola Biaya dan Operasi FinOps (Minggu 11)

- **Guardrail di atas disiplin**
  - Ambang anggaran dan alert per proyek, lingkungan, dan tenant
  - Aturan policy as code yang menolak tier non-produksi kelebihan ukuran dan eksposur jaringan publik
  - Tiering lingkungan: apa yang boleh dikonsumsi development dan staging
  - Alur persetujuan untuk perubahan yang menggerakkan pengeluaran melewati ambang tertentu

- **Respons anomali**
  - Mendefinisikan anomali biaya, ambang, dan pemiliknya sebelum terjadi
  - Mendiagnosis lonjakan: penyimpanan, IOPS, transfer, atau topologi — dan kueri pertama untuk masing-masing
  - Runbook tertulis dengan langkah rollback untuk setiap mitigasi
  - Tinjauan pasca-insiden yang memperbarui guardrail alih-alih mencari siapa yang salah

- **Irama operasi**
  - Tinjauan biaya mingguan: tren unit cost, antrean anomali, dan tiket optimasi terbuka
  - Laporan showback bulanan dengan atribusi, perkiraan, dan penjelasan selisih
  - Tinjauan arsitektur kuartalan yang mencakup retensi, topologi, dan komitmen tier
  - Perencanaan kapasitas terpesan dan komitmen terhadap perkiraan dengan pita keyakinan

### Modul 12: Proyek Akhir — Program Optimasi Biaya (Minggu 12)

- **Desain program**
  - Menginventarisasi estate MongoDB dan memeringkat cluster berdasarkan pengeluaran serta ruang optimasi
  - Membangun baseline pengukuran dan model atribusi yang lolos audit
  - Menyusun inisiatif berdasarkan penghematan yang diharapkan terhadap risiko dan usaha
  - Menulis kebijakan biaya yang benar-benar akan diikuti organisasi

- **Pengiriman**
  - Menjalankan setidaknya dua kampanye optimasi dari awal sampai akhir dengan sebelum dan sesudah yang terukur
  - Menerbitkan perkiraan dengan pita keyakinan dan tanggal tinjauan yang bernama
  - Mempresentasikan program: penghematan yang ditangkap, keandalan yang dipertahankan, guardrail yang terpasang
  - Menyerahkan runbook agar insinyur berikutnya dapat menjalankan irama tanpa Anda

## Proyek Akhir

Proyek akhir adalah sebuah program optimasi biaya untuk estate MongoDB yang realistis, dikirim sebagai repositori ditambah laporan tertulis. Peserta memilih skenario — backend SaaS multi-tenant, platform ingestion peristiwa bervolume tinggi, atau layanan analitik dengan persyaratan retensi panjang — dan menghasilkan: rencana pengukuran yang menyebut meter dan metrik yang dipakai, beserta kueri monitoring yang menghasilkannya; model atribusi yang memisahkan pengeluaran per tenant, fitur, dan lingkungan dengan aturan terdokumentasi untuk overhead bersama; perkiraan kapasitas dua kuartal ke depan dengan pita keyakinan dan asumsi di belakangnya; setidaknya dua kampanye optimasi yang dieksekusi, masing-masing dengan baseline, perubahan yang diterapkan, metrik yang bergerak, dan aturan rollback yang ditulis sebelum perubahan; desain retensi dan arsip dengan proyeksi kurva biaya pada satu, tiga, dan dua belas bulan riwayat; sekumpulan guardrail policy as code dengan ambang alert dan pemiliknya; serta kebijakan biaya satu halaman yang menjelaskan irama tinjauan dan siapa yang menyetujui perubahan yang menggerakkan pengeluaran. Peserta mempresentasikan program secara langsung: unit cost sebelum dan sesudah, metrik keandalan yang bertahan, dan guardrail yang kini membuat kecelakaan mahal menjadi sulit.

## Kriteria Penilaian

- **Tugas**: Lab praktik mingguan dinilai berdasarkan ketelitian pengukuran, bukan besarnya penghematan yang diklaim — lab yang melaporkan penghematan tanpa baseline, jendela pengukuran yang sepadan, dan metrik yang bernama tidak lulus. Kuis memeriksa model konseptual: meter mana yang digerakkan setiap keputusan aplikasi, bagaimana working set berhubungan dengan memori, dan mengapa autoscaling bukan sizing.
- **Proyek Akhir**: Dinilai berdasarkan kebenaran model atribusi, kredibilitas perkiraan (asumsi dinyatakan, pita keyakinan ada), reproduksibilitas kedua kampanye optimasi, bukti bahwa keandalan dipertahankan, serta apakah guardrail dan kebijakannya cukup konkret sehingga insinyur baru dapat menjalankannya tanpa serah terima lisan.
- **Partisipasi**: Tinjauan sejawat atas program peserta lain, berfokus pada apakah rencana pengukurannya akan bertahan di hadapan mitra finansial yang skeptis dan apakah setiap penghematan yang diklaim benar-benar dapat diatribusikan.

## Referensi

- MongoDB Documentation: Cost Optimization — https://www.mongodb.com/docs/atlas/billing/
- MongoDB Documentation: Cluster Configuration and Tier Sizing — https://www.mongodb.com/docs/atlas/cluster-config/
- MongoDB Documentation: Server Statistics and Monitoring — https://www.mongodb.com/docs/manual/administration/monitoring/
- MongoDB Documentation: Index Builds and Stats — https://www.mongodb.com/docs/manual/reference/operator/aggregation/indexStats/
- MongoDB Documentation: Storage Engine and WiredTiger Compression — https://www.mongodb.com/docs/manual/core/wiredtiger/
- MongoDB Documentation: Time Series Collections — https://www.mongodb.com/docs/manual/core/timeseries-collections/
- MongoDB Documentation: Online Archive — https://www.mongodb.com/docs/atlas/online-archive/
- MongoDB Documentation: Data Federation — https://www.mongodb.com/docs/atlas/data-federation/
- MongoDB Documentation: Backup and Snapshot Scheduling — https://www.mongodb.com/docs/atlas/backup/cloud-backup/overview/
- MongoDB Documentation: Sharding and Zone Design — https://www.mongodb.com/docs/manual/sharding/
- MongoDB Documentation: Atlas Data Transfer and Private Link — https://www.mongodb.com/docs/atlas/security-private-link/
- FinOps Foundation: FinOps Framework and Capabilities — https://www.finops.org/framework/
