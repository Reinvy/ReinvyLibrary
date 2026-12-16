---
title: "Silabus Rekayasa Pencarian Laravel"
description: "Kurikulum lanjutan sepuluh minggu tentang membangun sistem pencarian dan penemuan kelas produksi dengan Laravel, mencakup arsitektur indeks, Scout dan driver mesin kustom, penyetelan relevansi, facet dan pencarian geo, reindex tanpa downtime, pencarian multi-tenant sadar izin, autocomplete, pengambilan hibrida berbasis vektor, serta analitik kualitas pencarian."
category: "backend"
technology: "laravel"
difficulty: "advanced"
type: "syllabus"
locale: "id"
---

# Silabus Rekayasa Pencarian Laravel

## Ringkasan

Pencarian adalah fitur yang paling keras dinilai pengguna dan paling sering salah dikerjakan aplikasi CRUD. Jawaban bawaan Laravel — `WHERE title LIKE '%term%'` — adalah pemindaian tabel penuh tanpa gagasan relevansi, dan berubah menjadi tebak-tebakan begitu katalog melewati beberapa ribu baris atau kueri mengandung salah ketik. Pencarian sungguhan adalah datastore kedua dengan skema, jalur tulis lewat queue, teori perangkingan, dan mode kegagalannya sendiri. Silabus ini memperlakukannya sebagai sistem yang harus direkayasa, bukan plugin yang sekadar dipasang.

Kurikulum sepuluh minggu ini dibangun di atas hal yang sudah disediakan Laravel — Scout sebagai lapisan orkestrasi pengindeksan dan kueri, queue dan Horizon sebagai jalur tulis, Eloquent sebagai sumber kebenaran — lalu masuk dalam ke mesin di bawahnya: Meilisearch dan Typesense untuk relevansi yang ramah pengembang, OpenSearch untuk pencarian dokumen dan log berskala klaster, pencarian teks penuh PostgreSQL ketika datastore kedua tidak terjustifikasi, dan indeks vektor untuk pengambilan semantik. Relevansi diajarkan sebagai sifat yang terukur: kumpulan judgement, precision at k, normalised discounted cumulative gain, analisis click-through, dan uji A/B atas perubahan perangkingan — bukan opini.

Kursus ini mengasumsikan pembaca sudah membangun aplikasi Laravel dengan percaya diri (silabus pengembangan, lanjutan, dan e-commerce di repositori ini adalah latar belakang yang tepat). Kursus ini sengaja jujur tentang biaya pencarian: dokumen indeks yang didenormalisasi akan melenceng, pengindeksan lewat queue tertinggal dari penulisan, filter izin dapat membocorkan dokumen bila diterapkan di lapisan yang salah, dan reindex terhadap indeks yang sedang melayani trafik bisa menjatuhkan produksi bila tidak dilakukan secara blue-green. Peserta akan bertemu semua mode kegagalan itu di lab sebelum bertemu di produksi.

Setiap modul adalah satu minggu teori plus lab praktik yang memperluas proyek yang sama: platform pencarian marketplace multi-tenant atas produk, penjual, dan pesanan. Pada minggu terakhir proyek harus bertahan menghadapi reindex di bawah beban, probe izin yang bermusuhan, kumpulan kueri penuh salah ketik, dan suite regresi relevansi.

## Kurikulum

### Modul 1: Perumusan Masalah Pencarian dan Arsitektur Indeks (Minggu 1)

- **Mengapa basis data berhenti memadai**
  - Apa yang sebenarnya dilakukan `LIKE '%term%'`: pemindaian sekuensial, indeks terlewati oleh wildcard di depan, tanpa perangkingan, tanpa toleransi salah ketik
  - Kapan pencarian teks penuh PostgreSQL (`tsvector`, indeks GIN, `websearch_to_tsquery`) benar-benar mengalahkan datastore kedua — dan kapan tidak
  - Mencocokkan mesin dengan beban kerja: penemuan produk, pencarian log, pencarian dokumen, pencarian pesan obrolan, pencarian geografis
- **Cara kerja indeks terbalik**
  - Dokumen, term, postings list, frekuensi term, data posisi
  - Rantai analisis: filter karakter, tokenizer, stemming, stop word, dan mengapa ketidakcocokan analyzer antara saat indeks dan saat kueri merusak recall
  - Pensekorean leksikal (BM25) versus kemiripan vektor — dua model pengambilan dengan mode kegagalan yang berbeda
- **Lanskap mesin dan matriks keputusan**
  - Meilisearch dan Typesense: toleran salah ketik secara bawaan, atribut sortable dan filterable, faceting langsung di respons kueri
  - OpenSearch dan Elasticsearch: template indeks, mapping, klaster multi-shard, dan biaya operasional yang menyertainya
  - `tsvector` PostgreSQL plus `pgvector`, serta opsi hibrida yang mempertahankan satu datastore
- **Lab Praktik**: Membandingkan `LIKE`, teks penuh PostgreSQL, dan Meilisearch pada tabel produk 50.000 baris yang sama dengan kumpulan kueri tetap; mencatat latensi, recall, dan kualitas hasil dalam memo keputusan singkat

### Modul 2: Fondasi Scout dan Jalur Tulis (Minggu 2)

- **Scout sebagai lapisan orkestrasi, bukan mesin**
  - Trait `Searchable`, `toSearchableArray()`, dan apa yang sebenarnya diserialisasi ke dokumen indeks
  - Penamaan indeks per lingkungan (`products_dev`, `products_prod`), konfigurasi prefix, dan menghindari kejutan indeks bersama
  - `searchable()`, `unsearchable()`, `makeSearchable()` dan kapan event model memanggilnya secara otomatis
- **Denormalisasi adalah keputusan desain**
  - Meratakan relasi ke dokumen indeks (nama kategori, jumlah varian, rating penjual) versus hidrasi dari basis data saat baca
  - Dokumen indeks basi: field mana yang aman didenormalisasi dan mana yang harus difilter saat kueri
  - Soft delete, status publikasi, dan flag visibilitas — menghapus dokumen dari indeks, bukan menyaringnya
- **Pengindeksan lewat queue dan keandalannya**
  - `queue: true` versus pengindeksan sinkron, dan anggaran latensi yang menentukan pilihan
  - Koneksi queue pencarian khusus dan supervisor Horizon agar reindex tidak membintang job pesanan
  - Retry, backoff, penanganan dead-letter, dan job rekonsiliasi yang mengantre ulang dokumen yang `updated_at`-nya lebih baru daripada cap waktu indeks
- **Lab Praktik**: Mengindeks katalog marketplace lewat Scout dengan jalur tulis ber-queue, menambahkan prefix indeks per tenant, dan menulis perintah rekonsiliasi yang melaporkan selisih antara Eloquent dan mesin

### Modul 3: Skema Indeks dan Dasar Relevansi (Minggu 3)

- **Pengaturan indeks yang eksplisit**
  - Atribut yang dicari dan urutan prioritasnya; field khusus tampilan dan biaya mencari segalanya
  - Atribut filterable, sortable, dan harga memori pengindeksan untuk masing-masing
  - Aturan perangkingan sebagai pipeline terurut: words, typo, proximity, attribute, sort, exactness — dan bagaimana menukar urutannya mengubah hasil
- **Penyetelan toleransi salah ketik dan analisis teks**
  - `minWordSizeForTypos`, perilaku satu versus dua salah ketik, dan aturan forbidden word untuk SKU, nomor model, dan merek
  - Sinonim, stop word, dan kepekaan huruf untuk keunikan per locale (imbuhan bahasa Indonesia, pluralisasi, diakritik)
  - Pembobotan atribut: judul versus deskripsi versus tag, dan mengapa menaikkan deskripsi sering menurunkan presisi
- **Mengukur relevansi daripada berdebat tentangnya**
  - Membangun kumpulan judgement: 30 sampai 50 kueri dengan hasil yang diharapkan secara bertingkat
  - Precision at k, recall, dan nDCG yang dihitung terhadap kumpulan judgement lewat perintah artisan Laravel
  - Menguji regresi perubahan perangkingan: skor harus disimpan dan dibandingkan, bukan dibaca sekilas di layar
- **Lab Praktik**: Menyusun pengaturan indeks katalog, membangun kumpulan judgement 40 kueri dari log pencarian nyata, dan menghasilkan skor dasar sebelum menyetel satu pun aturan perangkingan

### Modul 4: Pemfilteran, Facet, dan Pencarian Terstruktur (Minggu 4)

- **Ekspresi filter tanpa injeksi string**
  - Klausa `where()` dari Scout versus filter mesin mentah; daftar putih untuk kunci dan nilai facet yang dikirim pengguna
  - Menggabungkan batasan terstruktur dengan pencarian teks penuh dalam satu permintaan, serta fallback saat pengguna mengirim kueri kosong
  - Filter rentang, facet numerik, dan jendela tanggal untuk "baru minggu ini" serta rentang harga
- **Facet sebagai fitur produk**
  - `facetsDistribution` dan `facetStats` pada respons pencarian; facet disjungtif ketika hitungan sebuah facet mencerminkan semua filter aktif kecuali filter miliknya sendiri
  - Status facet terpilih di query string, filter yang dapat direkonstruksi dari URL, dan paginasi yang mempertahankannya
  - Jebakan facet berkardinalitas tinggi: ledakan tag, facet ID numerik, dan bucket yang dihitung lebih dulu
- **Pencarian geo dan yang dapat diurutkan**
  - Pengindeksan geopoint, filter radius dan kotak batas, serta perangkingan "penjual terdekat" dengan pemecah seri berbasis jarak
  - Pengurutan berdasarkan harga, rating, dan kebaruan tanpa merusak relevansi — dan aturan sort multi-atribut yang diizinkan mesin
  - Paginasi kursor untuk infinite scroll versus batas paginasi offset pada mesin pencari
- **Lab Praktik**: Mengirim endpoint pencarian produk ber-facet dengan rentang harga, radius geo, dan hitungan facet disjungtif, lalu menulis feature test yang memastikan hitungan facet berubah dengan benar saat filter diterapkan

### Modul 5: Pipeline Pengindeksan dalam Skala Besar (Minggu 5)

- **Throughput dan batching**
  - Profil memori `scout:import`; `chunkById` alih-alih `chunk` untuk paginasi stabil selama impor besar
  - Ukuran batch, batas payload mesin, dan cara menampilkan kemajuan tanpa perintah hening selama 30 menit
  - Membatasi sumber dokumen: eager load di `makeAllSearchableUsing()` dan pemangkasan kolom agar tidak menghidrasi sejuta model penuh
- **Reindex tanpa downtime**
  - Pola blue-green: membangun `products_v2` di samping `products_v1`, memvalidasi jumlah dan skor, lalu menukar
  - Mekanika penukaran alias atau indeks per mesin (swap index Meilisearch, alias OpenSearch), dan daftar periksa cutover
  - Rollback yang dapat dibalik: membiarkan indeks sebelumnya tetap siap sampai indeks baru melayani trafik satu siklus bisnis penuh
- **Pengindeksan parsial dan berbasis event**
  - Mengindeks ulang dokumen saat model terkait berubah (kategori diganti nama, penjual disuspensi) lewat observer dan job ter-batch
  - Strategi backfill untuk field yang baru ditambahkan, serta perintah reindex per tenant
  - Penjaga tenggat: job pengindeksan yang melampaui anggaran waktu harus gagal dengan lantang, bukan memblokir queue
- **Lab Praktik**: Melakukan reindex penuh atas 500.000 dokumen di bawah trafik langsung dengan penukaran alias, mencatat jumlah sebelum dan sesudah, serta membalikkan secara sengaja untuk membuktikan jalurnya bekerja

### Modul 6: Pencarian Multi-Model dan Multi-Tenant (Minggu 6)

- **Pencarian terpadu lintas model**
  - Mencari produk, penjual, dan pesanan dalam satu respons: kelas Searchable per model versus tabel dokumen pencarian khusus
  - Menggabungkan kumpulan hasil heterogen — menormalkan skor, mempertahankan identitas model, dan mengurutkan tipe campuran secara bermakna
  - Hidrasi hasil tanpa kueri N+1: `query()` dengan eager load, transformer resource, dan hitungan yang ditunda
- **Isolasi tenant di mesin bersama**
  - Satu indeks dengan filter tenant wajib versus satu indeks per tenant — trade-off memori, biaya reindex, dan radius dampak
  - Menegakkan filter tenant di lapisan query builder, tidak pernah memercayai filter dari klien
  - Uji kebocoran lintas tenant: pemeriksaan otomatis bahwa setiap model yang dapat dicari mengembalikan nol dokumen asing saat identitas tenant dipalsukan
- **Pencarian sadar izin (security trimming)**
  - Mengodekan kontrol akses ke indeks (id pemilik, daftar peran, enum visibilitas) dan menyaringnya berdasarkan principal terautentikasi di setiap kueri
  - Masalah reindex saat izin berubah: perubahan peran dan pemberian sumber daya bersama yang harus memperbarui dokumen secara asinkron
  - Dokumen yang tidak boleh masuk indeks sama sekali (draf, arsip, baris terhapus lunak) — tegakkan di `shouldBeSearchable()`
- **Lab Praktik**: Membangun pencarian terpadu atas tiga model dengan cakupan tenant dan pemangkasan berbasis peran, lalu mencoba menerobosnya dengan id tenant palsu, peran basi, dan dokumen terarsip

### Modul 7: Autocomplete, Saran, dan Pemahaman Kueri (Minggu 7)

- **Pencarian saat mengetik**
  - Pencocokan prefix versus token penyelesaian; mengapa pencarian teks penuh pada setiap ketikan adalah bawaan yang salah
  - Debounce, pembatalan, dan panjang kueri minimum di klien; permintaan HTTP yang dapat dibatalkan dan pembuangan respons basi
  - Anggaran latensi saran: p95 di bawah 50ms, dan implikasinya bagi ukuran indeks serta pemfilteran
- **Saran di luar indeks**
  - Kueri populer dan saran hasil teratas yang direkam dari trafik nyata, dengan job agregasi malam
  - Ekspansi kueri dan injeksi sinonim untuk kueri tanpa hasil; koreksi ejaan dan "mungkin maksud Anda" dari kecocokan terdekat
  - Log nol hasil sebagai umpan balik relevansi termurah yang tersedia — klaster setiap minggu dan ubah klaster teratas menjadi sinonim atau celah katalog
- **Pemahaman kueri**
  - Klasifikasi niat untuk kueri navigasional versus eksploratif (SKU persis langsung melompat ke halaman produk)
  - Penulisan ulang kueri: melepas satuan, menormalkan harga dan dimensi, menangani kueri campuran bahasa
  - Penjaga terhadap pola kueri yang menyalahgunakan: kueri sangat panjang, string hanya wildcard, dan upaya injeksi skrip yang diteruskan ke mesin
- **Lab Praktik**: Mengimplementasikan endpoint autocomplete ter-debounce dengan saran kueri populer, mencatat pencarian nol hasil, dan mengirim laporan mingguan yang menyebut lima celah katalog teratas

### Modul 8: Pengambilan Semantik dan Hibrida (Minggu 8)

- **Embedding sebagai primitif pengambilan**
  - Strategi pemotongan dokumen panjang, abstraksi penyedia embedding di balik antarmuka, dan batching dengan kesadaran biaya
  - Menyimpan vektor di PostgreSQL dengan `pgvector`, atau di Meilisearch dan OpenSearch yang sudah mendukung pencarian vektor
  - Indeks tetangga terdekat aproksimatif: parameter HNSW, trade-off recall versus latensi, dan kapan pemindaian datar masih memadai
- **Pencarian hibrida dan reranking**
  - Menggabungkan hasil leksikal dan vektor dengan reciprocal rank fusion, serta membobot kedua lengan per kelas kueri
  - Reranking kandidat teratas dan biaya latensi panggilan model kedua
  - Kebaruan embedding: menyematkan ulang saat teks sumber berubah, dan pemeriksaan drift yang membandingkan vektor tersimpan dengan konten saat ini
- **Mode kegagalan dan kendali biaya**
  - Fallback saat penyedia terganggu: pencarian leksikal saja harus tetap berfungsi ketika API embedding tidak tersedia
  - Menyimpan cache embedding berdasarkan hash konten, deduplikasi potongan identik, dan batas pengeluaran bulanan yang tegas
  - Apakah pencarian semantik terjustifikasi untuk suatu fitur — evaluasi harus menunjukkan peningkatan terukur atas pencarian leksikal yang sudah disetel
- **Lab Praktik**: Menambahkan pengambilan hibrida pada fitur pencarian dokumen, mengevaluasinya terhadap kumpulan judgement Modul 3, dan mempertahankannya hanya jika nDCG meningkat tanpa melanggar anggaran latensi

### Modul 9: Operasi Kualitas Pencarian dan Eksperimen (Minggu 9)

- **Analitik trafik sebagai umpan balik**
  - Skema event untuk interaksi pencarian: kueri, kumpulan hasil, dokumen yang diklik, posisi, lama tinggal, dan konversi
  - Model klik dan bias posisi — mengapa CTR mentah menyanjung hasil peringkat satu dan cara membandingkan ranker secara adil
  - Dasbor untuk tingkat nol hasil, click-through per klaster kueri, dan persentil latensi, dihitung dari tabel event teragregasi alih-alih baris mentah
- **Eksperimen yang lolos pemeriksaan**
  - Menguji A/B perubahan perangkingan dengan penetapan lengket dan metrik utama yang dideklarasikan di awal
  - Metrik penjaga: latensi pencarian, tingkat nol hasil, dan konversi hilir tidak boleh memburuk saat relevansi membaik
  - Kesalahan sekuensial yang harus dihindari: mengintip hasil awal, sampel kurang daya, dan mengubah dua hal sekaligus
- **Penjaminan relevansi berkelanjutan**
  - Suite kueri emas dijalankan di CI terhadap indeks staging; kegagalan memblokir deployment perubahan perangkingan
  - Peringatan atas lag indeks (`updated_at` terindeks terbaru versus basis data), jumlah dokumen indeks, dan tekanan memori mesin
  - Ritual tinjauan relevansi bulanan dengan changelog tertulis atas pengaturan, penambahan sinonim, dan selisih skor
- **Lab Praktik**: Menginstrumentasikan pelacakan klik, membangun dasbor nol hasil dan latensi, serta menjalankan simulasi uji A/B atas trafik kueri terekam dengan pembacaan hasil tertulis

### Modul 10: Operasi Produksi, Ketahanan, dan Kickoff Proyek Akhir (Minggu 10)

- **Mengoperasikan mesin**
  - Penentuan ukuran dan persistensi untuk Meilisearch atau Typesense node tunggal versus klaster OpenSearch; memori versus penyimpanan berbasis disk
  - Snapshot, jadwal pencadangan, dan drill pemulihan yang membuktikan indeks dapat dibangun ulang dari basis data bahkan bila cadangan tidak terpakai
  - Peningkatan versi dan migrasi: membaca catatan rilis untuk perubahan perangkingan atau pengaturan yang memutus kompatibilitas, dan menguji peningkatan di staging terhadap kumpulan judgement
- **Ketahanan dan degradasi yang anggun**
  - Buku panduan gangguan pencarian: circuit breaker di sekitar panggilan mesin, fallback ke teks penuh PostgreSQL atau hasil ber-cache, dan status terganggu yang terlihat pengguna
  - Timeout, retry dengan jitter, dan mencegah mesin yang lambat menghabiskan worker PHP
  - Kunci API berlingkup per lingkungan dan per layanan, kunci admin berhak minimum, serta isolasi jaringan mesin
- **Observabilitas dan biaya**
  - Latensi kueri, lag indeks, durasi impor, tingkat galat per endpoint, dan kedalaman queue sebagai metrik kelas utama
  - Perencanaan kapasitas dari pertumbuhan ukuran indeks, dan tinjauan apakah datastore kedua masih sepadan dengan biaya operasionalnya
- **Kickoff proyek akhir**
  - Penjelasan spesifikasi proyek akhir, pembentukan tim, dan daftar periksa pengiriman yang dipetakan kembali ke Modul 1 sampai 9
- **Lab Praktik**: Menjalankan drill pemulihan, memicu circuit breaker secara sengaja untuk memverifikasi jalur fallback, dan mempresentasikan tinjauan kesiapan produksi bagi platform pencarian yang berjalan

## Proyek Akhir

Peserta membangun dan mengirim **platform pencarian marketplace multi-tenant** di Laravel yang melayani tiga model — produk, penjual, dan pesanan — melalui satu API pencarian terpadu.

Platform harus mencakup skema indeks yang dikonfigurasi eksplisit dengan aturan perangkingan dan sinonim, pipeline pengindeksan ber-queue dengan rekonsiliasi, reindex blue-green tanpa downtime yang dijalankan terhadap indeks langsung, hasil berlingkup tenant dan terpangkas izin yang dibuktikan uji kebocoran, penemuan produk ber-facet dan berfilter geo dengan hitungan facet disjungtif, endpoint autocomplete ter-debounce yang bersandar pada saran kueri populer, serta lengan pengambilan hibrida yang ditambahkan hanya setelah terbukti memberikan kenaikan nDCG terukur atas dasar leksikal yang sudah disetel.

Secara operasional proyek harus mengekspos dasbor latensi, lag indeks, dan nol hasil, menjalankan suite relevansi kueri emas di CI, serta menyertakan runbook tertulis yang mencakup pemulihan indeks penuh dan drill fallback saat pencarian terganggu. Proyek dikirim ke lingkungan mirip produksi dan dipertahankan dalam walkthrough terekam.

## Kriteria Penilaian

- **Tugas**: Lab mingguan dinilai atas kebenaran dalam kondisi bermusuhan (id tenant palsu, peran basi, impor yang diulang), bukti pengukuran (skor, jumlah sebelum dan sesudah, angka latensi), serta kebersihan operasional (pengindeksan ber-queue, ukuran batch terbatas, kunci berhak minimum). Lab yang melaporkan "hasilnya terlihat lebih baik" tanpa skor kumpulan judgement tidak lulus.
- **Proyek Akhir**: Dinilai atas relevansi hasil terpadu terhadap kumpulan kueri yang dipegang instruktur, isolasi tenant dan pemangkasan izin yang dibuktikan lewat test, downtime reindex terukur nol, perilaku fallback saat gangguan mesin dipaksakan, dasbor dan aturan peringatan yang benar-benar berbunyi dalam drill, serta kejelasan runbook dan pembelaan arsitektur.
- **Tinjauan Sebaya**: Setiap peserta mengaudit platform pencarian satu rekan terhadap daftar periksa kebocoran dan gangguan, lalu mengirim temuan terstruktur yang dinilai atas ketepatan dan keterlaksanaannya.

## Referensi

- [Dokumentasi Laravel Scout](https://laravel.com/docs/scout) — pengindeksan, mesin kustom, dan pengindeksan ber-queue
- [Dokumentasi Meilisearch](https://www.meilisearch.com/docs) — aturan perangkingan, atribut filterable, facet, dan pencarian vektor
- [Dokumentasi Typesense](https://typesense.org/docs/) — toleransi salah ketik, pencarian geo, dan operasi klaster
- [Dokumentasi OpenSearch](https://opensearch.org/docs/latest/) — mapping, analyzer, alias, dan pencarian k-NN
- [Pencarian teks penuh PostgreSQL](https://www.postgresql.org/docs/current/textsearch.html) — `tsvector`, fungsi perangkingan, dan indeks GIN
- [pgvector](https://github.com/pgvector/pgvector) — penyimpanan vektor dan pengindeksan HNSW di PostgreSQL
- [Elasticsearch: The Definitive Guide](https://www.elastic.co/guide/en/elasticsearch/guide/current/index.html) — teori relevansi, BM25, dan rantai analisis
- [Reciprocal Rank Fusion](https://plg.uwaterloo.ca/~gvcormac/cormacksigir09-rrf.pdf) — makalah RRF asli untuk penggabungan hasil hibrida
- [Dokumentasi Laravel Horizon](https://laravel.com/docs/horizon) — mengawasi queue pengindeksan pencarian
