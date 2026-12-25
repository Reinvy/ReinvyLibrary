---
title: "Silabus Otomatisasi Infrastruktur dan Rekayasa Platform MongoDB"
description: "Kurikulum 12 minggu tingkat lanjut bagi insinyur platform dan insinyur keandalan situs untuk menguasai otomatisasi infrastruktur MongoDB sebagai kode — Atlas Administration API, provider Terraform mongodbatlas, Atlas Kubernetes Operator, alur kerja GitOps, provisioning topologi dan jaringan, manajemen akses dan kunci, otomatisasi backup dan pemulihan bencana, otomatisasi Ops Manager untuk cluster kelolaan sendiri, orkestrasi upgrade bergulir, serta guardrail CI/CD dengan policy as code."
category: "database"
technology: "mongodb"
difficulty: "advanced"
type: "syllabus"
locale: "id"
---

# Silabus Otomatisasi Infrastruktur dan Rekayasa Platform MongoDB

## Ringkasan

Silabus 12 minggu tingkat lanjut ini dirancang bagi insinyur platform, insinyur infrastruktur, dan insinyur keandalan situs yang sudah menjalankan MongoDB di produksi dan kini perlu melakukan provisioning, perubahan, serta perlindungan melalui otomatisasi alih-alih konsol. Alih-alih mengajarkan kueri atau pemodelan data, kursus ini memperlakukan MongoDB sebagai permukaan infrastruktur: segala hal tentang sebuah deployment — proyek, cluster, pengguna database, aturan akses jaringan, kebijakan backup, konfigurasi alert, dan urutan upgrade — diekspresikan sebagai kode, ditinjau seperti kode, dan direkonsiliasi secara berkelanjutan oleh control loop yang menghilangkan drift konfigurasi.

Kurikulum ini mengikuti pekerjaan sebuah tim platform yang memindahkan estate MongoDB yang dikelola manual ke model operasi otomatis. Peserta memulai dengan konsep bidang kendali (perubahan deklaratif versus imperatif, bidang kendali versus bidang data, idempotensi, dan lanskap perkakas di Atlas, Ops Manager, serta CLI resmi), lalu melangkah keluar ke setiap lapisan yang harus mereka otomatisasi: Atlas Administration API, provider Terraform `mongodbatlas`, Atlas Kubernetes Operator di bawah Argo CD atau Flux, blueprint topologi dan deployment multi-region, siklus hidup pengguna dan kredensial database, isolasi jaringan dengan PrivateLink dan peering, backup dan pemulihan dengan latihan pemulihan terjadwal, agen otomatisasi Ops Manager untuk deployment kelolaan sendiri, orkestrasi upgrade yang sadar feature compatibility version, dan akhirnya pipeline CI/CD yang melakukan plan pada pull request, apply saat merge, serta menegakkan guardrail dengan policy as code. Setiap modul memadukan model konseptual dengan lab langsung pada perkakas nyata, dan setiap lab ditulis agar dapat diterapkan ulang tanpa klik konsol manual.

Pada akhir kursus ini, peserta akan mampu mengekspresikan deployment MongoDB lengkap sebagai infrastruktur berversi, mengadopsi estate yang sudah ada ke dalam state tanpa downtime, menjaga konsistensi lingkungan melalui modul yang dapat digunakan ulang, merotasi kredensial dan aturan jaringan secara otomatis, mengotomatisasi verifikasi backup dan latihan pemulihan bencana, menyusun upgrade bergulir secara aman melintasi replica set dan klaster sharded, serta menginstrumentasi pipeline pengiriman yang memblokir perubahan tidak aman sebelum mencapai produksi sekaligus menghasilkan bukti audit untuk setiap perubahan yang diterapkan.

## Kurikulum

### Modul 1: Fondasi Otomatisasi Platform (Minggu 1)

- **Mengapa infrastructure as code untuk platform database**
  - Perubahan lewat konsol: cepat di hari pertama, tak dapat ditinjau dan tak dapat direproduksi pada kuartal kedua
  - Drift konfigurasi sebagai risiko keandalan dan keamanan yang senyap
  - Intent deklaratif versus skrip imperatif, dan mengapa idempotensi adalah garis pemisahnya
  - Argumen radius ledakan: rencana Terraform yang buruk versus sore yang buruk di UI

- **Model mental bidang kendali dan bidang data**
  - Bidang kendali MongoDB: metadata cluster, pengguna, aturan jaringan, kebijakan backup
  - Bidang data: proses mongod, penyimpanan, replikasi, perutean sharded
  - Perubahan mana yang hanya metadata (cepat, dapat dibalik) dan mana yang menyentuh bidang data (berjam-jam, berisiko)
  - Rekonsiler: bagaimana dokumen keadaan yang diinginkan menjadi kenyataan yang konvergen

- **Lanskap perkakas otomatisasi**
  - Atlas Administration API (dahulu Cloud Manager API) dan spesifikasi OpenAPI-nya
  - Atlas CLI dan provider Terraform `mongodbatlas` sebagai klien API
  - Atlas Kubernetes Operator sebagai rekonsiler di dalam klaster
  - Otomatisasi Ops Manager dan Automation Config untuk deployment kelolaan sendiri
  - Koleksi Ansible komunitas dan skrip administratif `mongosh`

- **Model operasi dan kepemilikan**
  - Tingkatan lingkungan: development, staging, produksi, dan apa yang wajib berbeda di antaranya
  - Tata letak repositori untuk ruang kerja platform: modul, lingkungan, state, pipeline
  - Kepemilikan, penandaan, dan alokasi biaya sebagai atribut infrastruktur kelas satu
  - Alur peninjauan perubahan: siapa yang menyetujui apply produksi dan apa yang harus ada di dalam diff

### Modul 2: Mengotomatisasi Atlas Administration API (Minggu 2)

- **Fondasi API**
  - Hierarki organisasi, proyek, dan cluster sebagai jalur sumber daya
  - Model API key: kunci tingkat organisasi versus tingkat proyek, cakupan, least privilege
  - Autentikasi digest, base URL, versi, dan envelope respons
  - Batas laju, paginasi (`itemsPerPage`, `pageNum`), dan strategi backoff

- **Desain klien untuk otomatisasi infrastruktur**
  - Menghasilkan klien bertipe dari spesifikasi OpenAPI
  - Fungsi pembungkus idempoten: get-or-create, update-or-noop
  - Kebijakan retry: kode status mana yang aman diulang, dan mengapa POST tidak selalu tidak aman
  - Logging terstruktur dan correlation identifier untuk setiap panggilan yang mengubah keadaan

- **Otomatisasi access list dan allowlist IP**
  - Mengelola `accessListEntries` untuk proyek dan organisasi
  - Entri sementara: bidang TTL untuk akses break-glass dengan kedaluwarsa otomatis
  - Mendeteksi entri usang atau terlalu luas lalu merekonsiliasinya ke kebijakan
  - Menangani masalah bootstrap "IP saat ini harus diizinkan" secara aman

- **Event, audit, dan inventaris**
  - Event stream organisasi dan proyek sebagai jejak audit otomatisasi
  - Melakukan polling event untuk mendeteksi perubahan konsol di luar jalur otomatis
  - Membangun laporan inventaris sumber daya dari daftar API
  - Endpoint konfigurasi alert sebagai pemantauan yang didefinisikan sebagai kode

### Modul 3: Terraform dengan Provider mongodbatlas (Minggu 3)

- **Penyiapan dan autentikasi provider**
  - Blok provider `mongodbatlas`, pinning versi, dan sumber kredensial
  - Autentikasi service account versus API key serta di mana rahasia disimpan
  - Region, base URL, dan alias provider multi-organisasi
  - Memvalidasi konfigurasi provider di CI tanpa melakukan apply

- **Sumber daya inti dan data source**
  - Proyek, cluster, pengguna database, IP access list, dan pengaturan proyek
  - Bentuk advanced cluster: `replication_specs`, `region_configs`, ukuran instance
  - Data source untuk sumber daya yang sudah ada dan untuk pencarian atribut
  - Membaca kembali atribut terhitung: connection string dari konsol, bukan dari state

- **Manajemen state dan mengadopsi estate yang sudah ada**
  - Remote backend, penguncian state, dan mengapa berkas state adalah rahasia
  - `terraform import` untuk cluster, proyek, dan pengguna yang sudah berjalan di produksi
  - Blok import dan `terraform plan -generate-config-out` untuk adopsi massal
  - Memverifikasi rencana yang bersih setelah import — satu-satunya bukti adopsi tuntas

- **Desain modul dan kendali siklus hidup**
  - Menyusun modul yang dapat digunakan ulang dengan permukaan variabel yang kecil dan tegas
  - `ignore_changes`, `prevent_destroy`, dan atribut yang hanya bisa diganti
  - Menghindari penggantian cluster tak sengaja: bidang mana yang memaksa cluster baru
  - Etiket peninjauan rencana: membaca rencana dari sisi dampak bidang data, bukan sekadar jumlah baris

### Modul 4: Kubernetes Operator dan Pengiriman GitOps (Minggu 4)

- **Dasar Atlas Kubernetes Operator**
  - Custom resource: `AtlasProject`, `AtlasCluster`, `AtlasDatabaseUser`, `AtlasBackupSchedule`
  - Deployment operator berskala namespace versus berskala klaster dan izin watch-nya
  - Mereferensikan kredensial melalui Kubernetes Secret dan penyimpanan rahasia milik operator
  - Anotasi adopsi untuk proyek dan cluster Atlas yang sudah ada

- **Control loop GitOps**
  - Argo CD atau Flux sebagai rekonsiler manifes operator
  - Gelombang sinkronisasi dan urutan: proyek, lalu cluster, lalu pengguna dan aturan akses
  - Semantik prune dan self-heal terhadap sumber daya Atlas yang juga dimiliki Terraform
  - Memilih satu pemilik per sumber daya — jangan pernah membagi kepemilikan antara Terraform dan operator

- **Pola multi-cluster dan multi-tenant**
  - Satu operator mengelola banyak proyek Atlas di berbagai lingkungan
  - Isolasi satu namespace per tenant dan kuota sumber daya per tim
  - Klaster Kubernetes lintas region sebagai tingkatan platform
  - Promosi GitOps: chart yang sama, nilai berbeda per lingkungan

- **Mode kegagalan pada rekonsiliasi cluster**
  - Kondisi status `AtlasCluster` yang macet dan cara membacanya
  - Finalizer yang memblokir penghapusan dan prosedur membuka blokirnya secara manual
  - Drift akibat suntingan konsol dan bagaimana operator membalikkannya
  - Menangani transisi keadaan cluster selama upgrade

### Modul 5: Topologi dan Blueprint Deployment sebagai Kode (Minggu 5)

- **Mendeskripsikan topologi secara deklaratif**
  - Replica set versus klaster sharded sebagai bentuk sumber daya, bukan pilihan manual
  - `replication_specs` dengan `region_configs` per region dan prioritasnya
  - Read preference, write concern, dan read concern sebagai default berversi
  - Pemetaan provider, region, dan ukuran instance per tingkatan lingkungan

- **Desain multi-region dan zonal**
  - Zone sharding diekspresikan melalui publish/subscribe dan rentang shard key
  - Toleransi latensi: di mana pembacaan analitik dan operasional berada
  - Penempatan anggota pemilih dan perilaku pemilihan saat kegagalan regional
  - Topologi blue-green untuk migrasi regional

- **Ukuran, penskalaan, dan kendali biaya**
  - Kebijakan auto-scaling untuk compute dan penyimpanan, serta biaya cold start-nya
  - Memilih batas tier agar peristiwa penskalaan tetap dapat diprediksi
  - IOPS dan throughput yang diprovision untuk beban bising
  - Guardrail biaya: anggaran, batas atas tier cluster, dan jadwal mematikan non-produksi

- **Blueprint per lingkungan**
  - Satu modul, tiga berkas nilai: dev satu node, staging tiga node, produksi multi-region
  - Menandai infrastruktur opsional dengan feature flag: search node, time series, private endpoint
  - Mendokumentasikan keputusan topologi bersama kode yang mengkodekannya
  - Menguji blueprint pada proyek sekali pakai sebelum melakukan promosi

### Modul 6: Identitas, Akses, dan Otomatisasi Siklus Hidup Kunci (Minggu 6)

- **Pengguna, peran, dan least privilege sebagai kode**
  - Pengguna database per aplikasi dibuat oleh otomatisasi, bukan oleh tangan
  - Peran bawaan versus peran khusus yang didefinisikan secara deklaratif
  - Disiplin cakupan: hak istimewa tingkat database versus tingkat cluster
  - Menonaktifkan pengguna: nonaktifkan, verifikasi, hapus, dan catat alasannya

- **Siklus hidup kredensial**
  - Kata sandi yang dihasilkan hanya dikembalikan saat pembuatan — tangkap, simpan, jangan dibaca ulang
  - Alur rotasi: buat penerus, deploy konsumen, cabut pendahulu
  - Integrasi dengan penyimpanan rahasia eksternal dan mekanisme sinkronisasi rahasia
  - Kredensial break-glass dengan kedaluwarsa dan peninjauan audit

- **Federasi dan identitas perusahaan**
  - Federasi OIDC dan SAML untuk akses manusia, API key untuk otomatisasi
  - Autentikasi LDAP dan sertifikat klien X.509 pada cluster kelolaan sendiri
  - Peran tingkat organisasi versus peran tingkat proyek
  - Tinjauan akses yang dihasilkan dari keadaan API, bukan dari spreadsheet

- **Kunci enkripsi**
  - Konfigurasi customer-managed key yang diekspresikan sebagai infrastruktur
  - Prosedur rotasi kunci dan graf ketergantungan antara key vault, cluster, dan backup
  - Apa yang rusak ketika sebuah kunci dinonaktifkan — dan cara melatih kegagalannya
  - Memisahkan kepemilikan manajemen kunci dari kepemilikan cluster di tata letak kode

### Modul 7: Isolasi Jaringan dan Otomatisasi Konektivitas (Minggu 7)

- **Kendali akses jaringan sebagai kode**
  - IP access list proyek versus kebijakan tingkat organisasi
  - Kebersihan CIDR, deteksi duplikat, dan penolakan `0.0.0.0/0` pada rencana produksi
  - Sumber daya peering dan PrivateLink yang dimiliki repositori yang sama dengan cluster
  - Pertimbangan DNS untuk private endpoint dan otomatisasinya

- **Provisioning konektivitas privat**
  - Sumber daya AWS PrivateLink, Azure Private Link, dan GCP Private Service Connect
  - Permintaan, persetujuan, dan transisi status sebagai keadaan yang dapat direkonsiliasi
  - Network container dan aturan pewarisan region-nya
  - Pekerjaan validasi konektivitas yang berjalan setelah apply dan menggagalkan pipeline saat timeout

- **Pola multi-cluster dan hibrida on-premises**
  - VPC yang di-peer dan dibagi antara akun aplikasi dan akun database
  - Cluster yang dihosting Ops Manager di Kubernetes dengan jaringan kelolaan sendiri
  - Topologi transit gateway dan hub-and-spoke dalam bentuk kode
  - Agen otomatisasi on-premises dan kebutuhan jaringannya yang hanya keluar

- **Drift, drift, drift**
  - Entri allowlist yang ditambahkan lewat konsol sebagai kelas drift paling umum
  - Pekerjaan rekonsiliasi terjadwal dan bagaimana ia melapor alih-alih diam-diam memperbaiki
  - Mendeteksi koneksi peering yang dihapus sebelum pelanggan menyadarinya
  - Persetujuan perubahan jaringan dan pemeriksaan kedaluwarsa akses darurat

### Modul 8: Backup, Pemulihan, dan Otomatisasi Pemulihan Bencana (Minggu 8)

- **Kebijakan backup sebagai kode**
  - Jadwal snapshot, jendela retensi, dan lebar jendela point-in-time
  - Salinan snapshot lintas region dan trade-off biaya penyimpanannya
  - Jadwal backup Atlas versus snapshot filesystem atau blockstore kelolaan sendiri
  - Drift kebijakan antar lingkungan dan mengapa produksi harus paling ketat

- **Otomatisasi pemulihan**
  - Pekerjaan restore yang dikendalikan dari API: tool, proyek target, dan cluster target
  - Memulihkan ke proyek sementara untuk validasi alih-alih menimpa produksi
  - Memilih titik waktu dari penanda yang diketahui baik
  - Memverifikasi hasil pemulihan: jumlah baris, checksum koleksi, keberadaan indeks

- **Latihan pemulihan terjadwal**
  - Pipeline yang memulihkan snapshot terbaru setiap minggu dan memeriksa invarian
  - Mencatat durasi pemulihan sebagai metrik keandalan yang dilacak
  - Gagal dengan lantang ketika backup tidak ada atau lebih tua dari jadwal yang diizinkan
  - Melatih skenario "cluster hilang, pulihkan dari arsip" secara menyeluruh

- **Arsitektur pemulihan bencana**
  - RPO dan RTO dirumuskan sebagai kebijakan yang ditegakkan kode, bukan aspirasi
  - Failover regional: mempromosikan anggota, memindahkan primary, dan peran operator
  - Melindungi dari kesalahan operator: delete protection, termination protection, dan persetujuan
  - Otomatisasi runbook yang menjalankan latihan sementara manusia mengawasi log

### Modul 9: Manajemen Konfigurasi untuk Fleet Kelolaan Sendiri (Minggu 9)

- **Dasar otomatisasi Ops Manager**
  - Agen otomatisasi dan dokumen konfigurasi otomatisasi
  - Proyek, host, dan item deployment sebagai sumber daya terkelola
  - Rolling restart yang dikendalikan otomatisasi alih-alih manual
  - Membaca status otomatisasi dan alasan kegagalan secara programatik

- **Membuat templat konfigurasi mongod**
  - Menghasilkan `mongod.conf` dari satu sumber kebenaran per peran
  - Konfigurasi replica set, distribusi keyFile dan materi TLS
  - Ukuran cache WiredTiger, opsi storage engine, dan kesadaran NUMA
  - Mempertahankan override khusus host tanpa mem-fork templat

- **Operasi administratif seluruh fleet**
  - Skrip `mongosh` untuk aksi administratif yang terverifikasi dan idempoten
  - Menguras sebuah host, menurunkan primary, dan menunggu keadaan sehat
  - Pembangunan indeks yang terkoordinasi di seluruh fleet dengan eksekusi bergulir
  - Mengaudit konfigurasi fleet terhadap baseline yang diharapkan

- **MongoDB dalam kontainer dan Kubernetes**
  - StatefulSet, volume persisten, dan skrip bootstrap replica set
  - Deployment kelolaan sendiri yang dikelola operator versus tanpa operator
  - Pembaruan ConfigMap dan secret yang membutuhkan restart yang disengaja
  - Backup dan pemulihan untuk deployment dalam kontainer

### Modul 10: Orkestrasi Upgrade dan Siklus Hidup Versi (Minggu 10)

- **Manajemen siklus hidup versi**
  - Melacak versi MongoDB yang tersedia dan tanggal akhir dukungan yang akan datang
  - Mem-pin versi dalam kode versus mengambang ke terbaru — dan kegagalan masing-masing
  - Menyiapkan staging upgrade baca-saja dari snapshot produksi terlebih dahulu
  - Pemberitahuan deprecation sebagai peringatan pipeline, bukan pengingat kalender

- **Feature compatibility version**
  - Mengapa jalur cepat membutuhkan kenaikan feature compatibility version secara eksplisit
  - Urutan: upgrade biner, lalu feature compatibility version, lalu fitur baru
  - Batasan downgrade dan konsekuensi perencanaannya
  - Memverifikasi keadaan compatibility version di setiap node setelah langkah tersebut

- **Prosedur dan otomatisasi upgrade bergulir**
  - Replica set: secondary lebih dulu, lalu turunkan primary, lalu upgrade node terakhir
  - Klaster sharded: config server, lalu router mongos, lalu shard
  - Mengotomatisasi gerbang kesehatan di antara setiap node agar anggota tersendat menghentikan rollout
  - Rencana rollback ketika sebuah secondary gagal bergabung kembali setelah upgrade

- **Upgrade canary dan blue-green**
  - Memilih canary: shard paling tidak kritis, region paling tidak kritis, atau cluster klon
  - Perbandingan traffic bayangan dan latensi antar versi
  - Cutover melalui perubahan connection string versus rekonfigurasi replica set
  - Verifikasi pasca-upgrade: kompatibilitas driver, regresi rencana kueri, tingkat galat

### Modul 11: Pipeline CI/CD, Kebijakan, dan Observabilitas Platform (Minggu 11)

- **Arsitektur pipeline untuk infrastruktur database**
  - Plan pada pull request, apply saat merge, dengan persetujuan manual di produksi
  - Terraform Cloud, Atlantis, atau runner kelolaan sendiri dengan penguncian state
  - Cakupan kredensial: token plan hanya-baca versus identitas apply hanya-tulis
  - Lingkungan tinjauan sekali pakai yang dihancurkan setelah setiap pull request

- **Policy as code dan guardrail**
  - Aturan Open Policy Agent atau Conftest atas JSON rencana Terraform
  - Memblokir akses jaringan publik, tier kebesaran, dan kebijakan backup yang hilang
  - Kebijakan tag dan kepemilikan wajib yang ditegakkan sebelum merge
  - Alur break-glass: bagaimana manusia melewati guardrail dan meninggalkan rekam jejak

- **Kebersihan rahasia dan rantai pasok**
  - Kredensial berumur pendek dan federasi OIDC alih-alih kunci berumur panjang
  - Enkripsi state dan mengunci akses backend
  - Mem-pin versi provider dan modul dengan pull request pembaruan otomatis
  - Memverifikasi image kontainer dan biner CLI yang dipakai pipeline

- **Observabilitas platform itu sendiri**
  - Konfigurasi alert yang di-deploy sebagai kode bersama cluster
  - SLO platform: waktu konvergensi, jumlah drift, tingkat keberhasilan latihan pemulihan
  - Dashboard untuk kepemilikan, biaya, dan status siklus hidup di seluruh estate
  - Runbook insiden disimpan di sebelah otomatisasi yang mengimplementasikannya

### Modul 12: Proyek Akhir — Blueprint Platform MongoDB Terotomatisasi (Minggu 12)

- **Ruang lingkup proyek**
  - Membangun repositori platform lengkap dan dapat direproduksi untuk estate MongoDB yang realistis
  - Pilih domain: backend API publik, SaaS multi-tenant, atau platform analitik
  - Luaran: modul, definisi lingkungan, pipeline, otomatisasi latihan, dokumentasi

- **Luaran yang disyaratkan**
  - Modul Terraform untuk proyek, cluster, pengguna, akses jaringan, dan kebijakan backup
  - Tiga definisi lingkungan yang memakai satu modul dengan nilai berbeda
  - Rencana adopsi untuk setidaknya satu cluster yang sudah ada, berakhir dengan rencana bersih
  - Konfigurasi GitOps atau pipeline yang melakukan plan pada pull request dan apply saat merge
  - Aturan policy as code yang menolak setidaknya tiga konfigurasi tidak aman
  - Latihan pemulihan otomatis dan runbook upgrade dengan gerbang kesehatan
  - Perlindungan prevent-destroy dan jalur akses break-glass berbasis kedaluwarsa

- **Fokus evaluasi**
  - Idempotensi: apply kedua tidak menghasilkan perubahan, berulang kali
  - Reversibilitas: setiap parameter punya rencana bagaimana mengubahnya kembali
  - Least privilege di seluruh API key, pengguna database, dan identitas pipeline
  - Bukti deteksi drift bekerja pada perubahan konsol yang sengaja diperkenalkan
  - Kejelasan dokumentasi: anggota tim baru dapat menerapkan tumpukan hanya dari repositori

## Proyek Akhir

Proyek akhir adalah blueprint otomatisasi lengkap untuk platform MongoDB, dibangun selama dua minggu terakhir kursus. Peserta memilih skenario realistis — backend API publik, produk SaaS multi-tenant, atau platform analitik — dan menghasilkan repositori yang dapat menegakkan serta mengoperasikan estate tanpa klik konsol: modul Terraform yang dapat digunakan ulang untuk proyek, cluster, pengguna database, aturan jaringan, dan kebijakan backup, tiga definisi lingkungan yang memakai satu modul, jalur adopsi berhasil untuk satu cluster yang sudah ada yang berakhir dengan rencana kosong, pipeline yang melakukan plan pada pull request dan apply saat merge di bawah persetujuan, aturan policy as code yang menolak akses jaringan publik dan tier non-produksi kebesaran, latihan pemulihan mingguan otomatis yang gagal dengan lantang ketika backup tidak ada, serta runbook upgrade yang gerbang kesehatannya menghentikan rollout jika sebuah anggota gagal bergabung kembali. Peserta mendemonstrasikan siklus hidup lengkap secara langsung: memperkenalkan drift di konsol, menyaksikan pipeline mendeteksi dan mengoreksinya, lalu memicu latihan pemulihan dan upgrade bergulir sementara otomatisasi menceritakan kemajuannya. Panduan operasi tertulis menyertai repositori, menjelaskan setiap guardrail, setiap flag perlindungan, dan apa yang harus dilakukan insinyur on-call ketika otomatisasi menolak untuk melanjutkan.

## Kriteria Penilaian

- **Tugas**: Sepuluh lab (satu per modul dari Minggu 1-11) dievaluasi berdasarkan idempotensi, penggunaan mekanisme otomatisasi spesifik yang diajarkan secara benar, dan tidak adanya langkah konsol dalam prosedur yang direkam. Kuis mingguan memverifikasi pemahaman konseptual tentang bidang kendali, manajemen state, rekonsiliasi, dan urutan upgrade.
- **Proyek Akhir**: Dievaluasi berdasarkan kelengkapan dan kegunaan ulang modul, apply kedua yang dapat direproduksi tanpa perubahan, deteksi drift yang didemonstrasikan, desain kredensial dengan least privilege, otomatisasi latihan pemulihan yang berfungsi, urutan upgrade yang benar dengan gerbang kesehatan, serta kualitas panduan operasi tertulis.
- **Partisipasi**: Peninjauan sejawat terhadap repositori platform peserta lain, berfokus pada desain antarmuka modul, cakupan guardrail, dan kemudahan peninjauan rencana yang dihasilkan.

## Referensi

- Dokumentasi MongoDB: Atlas Administration API — https://www.mongodb.com/docs/atlas/api/
- Dokumentasi MongoDB: Atlas CLI — https://www.mongodb.com/docs/atlas/cli/current/
- Terraform MongoDB Atlas Provider — https://registry.terraform.io/providers/mongodb/mongodbatlas/latest/docs
- Dokumentasi MongoDB: Atlas Kubernetes Operator — https://www.mongodb.com/docs/atlas/atlas-kubernetes-operator/
- Dokumentasi MongoDB: Otomatisasi Ops Manager — https://www.mongodb.com/docs/ops-manager/current/core/automation/
- Dokumentasi MongoDB: Cloud Backup dan Penjadwalan Snapshot — https://www.mongodb.com/docs/atlas/backup/cloud-backup/overview/
- Dokumentasi MongoDB: Private Link dan Koneksi Peering — https://www.mongodb.com/docs/atlas/security-private-link/
- Dokumentasi MongoDB: Production Notes — https://www.mongodb.com/docs/manual/administration/production-notes/
- Dokumentasi MongoDB: setFeatureCompatibilityVersion — https://www.mongodb.com/docs/manual/reference/command/setFeatureCompatibilityVersion/
- Argo CD Declarative GitOps Continuous Delivery — https://argo-cd.readthedocs.io/
- Dokumentasi Open Policy Agent — https://openpolicyagent.org/docs/latest/
- Kursus MongoDB University — https://learn.mongodb.com/
