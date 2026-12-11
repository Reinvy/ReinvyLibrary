---
title: "Silabus Rekayasa Migrasi dan Modernisasi Armada PM2"
description: "Kurikulum lanjutan 12 minggu untuk engineer yang memindahkan layanan lama yang sudah disupervisi ke PM2 dan memodernisasi armada PM2 yang menua: inventarisasi supervisor, penerjemahan systemd, supervisord, forever dan nodemon, arkeologi ecosystem file, upgrade runtime Node, migrasi versi mayor PM2, cutover dua supervisor tanpa downtime, serah terima proses stateful dan terjadwal, kesinambungan log dan secret, verifikasi paritas, dekomisioning, serta jalur keluar dari PM2."
category: "devops"
technology: "pm2"
difficulty: "advanced"
type: "syllabus"
locale: "id"
---

# Silabus Rekayasa Migrasi dan Modernisasi Armada PM2

## Ringkasan

Silabus lanjutan 12 minggu ini mengajarkan cara memindahkan armada proses produksi yang sudah berjalan ke PM2 — atau memindahkan instalasi PM2 yang menua ke versi modern — tanpa kehilangan request, job, maupun waktu tidur. Pekerjaan migrasi bukan pekerjaan greenfield. Host sudah berjalan, proses sudah memiliki PID, log sudah mengalir ke suatu tempat, boot sequence sudah menyalakan sesuatu, dan monitoring sudah memanggil seseorang saat ada masalah. Karena itu setiap migrasi adalah latihan mengganti sistem yang sedang hidup di tempatnya: pertama Anda harus mempelajari apa yang sebenarnya berjalan dan siapa pemiliknya, lalu menerjemahkan konfigurasi lama ke semantik PM2, kemudian melakukan cutover dengan cara yang bisa dibalik dalam hitungan menit.

Kurikulum ini disusun dalam tiga fase. Minggu 1–4 membangun keterampilan inventarisasi dan penerjemahan: membaca host yang hidup untuk menemukan setiap proses yang disupervisi beserta pemilik sebenarnya, lalu mengonversi unit systemd, program supervisord, skrip forever, dan watch loop nodemon menjadi aplikasi PM2 dengan semantik restart, environment, serta boot yang setara. Minggu 5–9 menangani bagian tersulit — cutover: mengubah state CLI imperatif bertahun-tahun menjadi ecosystem file deklaratif, memodernisasi runtime Node dan package manager di bawah aplikasi, meng-upgrade PM2 itu sendiri antar versi mayor, mengeksekusi cutover dua supervisor tanpa downtime, serta memigrasikan worker stateful dan job terjadwal tanpa pemrosesan ganda atau pekerjaan yang hilang. Minggu 10–12 menutup siklus: kesinambungan log dan secret, verifikasi paritas terhadap baseline pra-migrasi, dekomisioning supervisor lama secara jujur, dan capstone yang memigrasikan host multi-layanan nyata dalam satu maintenance window dengan rollback yang terdokumentasi.

Keterampilan pembeda yang diajarkan kursus ini adalah bukti. Migrasi selesai ketika Anda dapat membuktikan paritas, bukan ketika PM2 melaporkan proses sebagai `online`. Setiap lab mingguan menghasilkan pengukuran — pemeriksaan kepemilikan PID, perbandingan jumlah restart, jejak urutan boot, audit duplikasi job, timeline drain — dan capstone menuntut peserta mempertahankan setiap klaim terhadap baseline pra-migrasi. Peserta yang menyelesaikan kursus ini mampu masuk ke host legacy yang belum dikenal, memetakan topologi supervisinya, memigrasikannya ke armada PM2 deklaratif, dan membuktikan tidak ada yang mengalami regresi.

Silabus ini mengasumsikan pengetahuan kerja tentang manajemen proses Linux, dasar-dasar systemd, dan fundamental PM2 (start, stop, reload, ecosystem file). Silabus ini adalah pasangan dari kurikulum pengenalan manajemen proses: jika kursus itu mengajarkan PM2, kursus ini mengajarkan cara menggantikan sesuatu dengan PM2.

## Kurikulum

### Modul 1: Lanskap Supervisor Legacy (Minggu 1)

- **Mengapa migrasi gagal**
  - Asumsi greenfield: memperlakukan host yang sedang berjalan seolah kosong dan menemukan konflik saat boot
  - Dua mode kegagalan yang paling penting: trafik terputus saat cutover dan pekerjaan terduplikasi saat parallel run
  - Configuration drift sebagai muatan migrasi yang sebenarnya — state yang berjalan bukan state yang ter-commit
- **Taksonomi supervisor dan apa yang dimiliki masing-masing**
  - systemd: PID 1, unit service, socket activation, journald, kebijakan restart, timer
  - supervisord: blok program, `autorestart`, `numprocs`, socket kontrol XML-RPC miliknya sendiri
  - forever dan nodemon: pembungkus satu proses dengan watch loop dan tanpa model armada
  - `node` polos, shell loop, `nohup`, serta sesi screen atau tmux — para supervisor informal
  - PM2 itu sendiri pada versi lama: instalasi v2, v3, dan v4 yang masih berjalan di produksi
- **Tumpang tindih adalah norma, bukan pengecualian**
  - Proses yang dijalankan dua kali: unit systemd yang juga memanggil `pm2 start`, atau crontab yang me-restart apa yang sudah disupervisi PM2
  - Proses supervisor hantu: `forever` yang masih memegang port 3000 sementara PM2 gagal bind
  - Perintah berguna: inspeksi process tree, pemetaan listening socket ke PID, silsilah cgroup
- **Apa yang PM2 ubah dari kontrak lama**
  - PM2 melakukan daemonisasi secara default dan menjadi parent — integrasi boot harus berpindah pemilik, bukan hanya berpindah perintah
  - Satu daemon per user per `PM2_HOME`: batas migrasi adalah direktori home
  - Cluster mode adalah kemampuan baru, bukan hasil penerjemahan: paritas mode fork harus didahulukan
- **Lab Praktik**: Pada host legacy yang telah disediakan, susun peta topologi supervisi yang mencantumkan setiap proses, parent sebenarnya, port yang didengarkan, dan mekanisme yang me-restart-nya

### Modul 2: Menemukan Armada yang Sedang Berjalan (Minggu 2)

- **Membaca host, bukan repositori**
  - Silsilah `ps` dan `systemctl list-units --type=service` sebagai dua sumber otoritas
  - Korelasi listening socket ke PID dan apa artinya socket tanpa pemilik
  - Bukti urutan startup: `systemctl list-dependencies` dibandingkan urutan boot yang benar-benar teramati
- **Register penemuan**
  - Satu baris per proses: nama, perintah, cwd, user, port, sumber env, tujuan log, mekanisme restart, pemilik, tingkat kekritisan
  - Membedakan layanan berjalan lama dari job sekali-jalan yang tidak boleh menjadi layanan tersupervisi
  - Menemukan proses yang tidak didokumentasikan siapa pun: worker yatim, build debug, dan pemanggil cron yang terlupakan
- **Arkeologi konfigurasi**
  - Di mana konfigurasi sebenarnya hidup: unit file, `/etc/supervisor/conf.d`, `.forever`, `nodemon.json`, shell wrapper, dan flag environment `-e` inline
  - Asal-usul variabel environment: `Environment=` systemd, `EnvironmentFile=`, file `.env`, profil shell, dan entrypoint container
  - Secret yang ditemukan terbuka saat penemuan dan cara mencatatnya tanpa menyalinnya ke dalam register
- **Pengambilan baseline sebelum menyentuh apa pun**
  - Jumlah restart, uptime, memori dan CPU per proses, serta laju request per layanan
  - Volume log dan sampel format per layanan — baseline yang nanti akan di-diff
  - Menyimpan baseline sebagai artefak yang dapat dibaca mesin, bukan sebagai halaman wiki
- **Lab Praktik**: Bangun register penemuan dan artefak baseline untuk host legacy dengan tujuh proses, lalu identifikasi tiga proses yang akan berkonflik saat cutover

### Modul 3: Dari systemd ke PM2 (Minggu 3)

- **Menerjemahkan unit, bukan hanya perintah**
  - `ExecStart` menjadi `script` plus `args`, dan mengapa `ExecStartPre` tidak punya padanan langsung di PM2
  - `Restart=always`, `RestartSec`, dan `StartLimitBurst` dipetakan ke `autorestart`, `restart_delay`, `min_uptime`, dan `max_restarts`
  - `Environment` dan `EnvironmentFile` menjadi `env` dan `env_file`, termasuk presedensi di antara keduanya
  - `WorkingDirectory`, `User`, `Group`, `LimitNOFILE`, dan `KillSignal` ke padanan ecosystem-nya
- **Memutuskan apa yang tetap di systemd**
  - Aturan satu pemilik PID: unit yang menjalankan PM2 menyupervisi daemon, bukan aplikasinya
  - `pm2 startup` dibandingkan unit tulisan tangan yang memanggil `pm2 resurrect` — trade-off-nya saat boot
  - Kapan socket activation, timer systemd, dan integrasi journald sebaiknya dipertahankan daripada diganti
- **Semantik boot yang rusak secara diam-diam**
  - Resureksi daemon berjalan sebagai user berbeda dengan `PM2_HOME` berbeda
  - Perbedaan environment saat boot: PATH dari login shell, shim nvm yang hilang di bawah systemd
  - Dependensi `After=` dan `Wants=` yang tidak bisa diekspresikan PM2 — memindahkannya ke readiness aplikasi
- **Signal, readiness, dan shutdown**
  - `KillMode`, `TimeoutStopSec`, dan `SendSIGKILL` dibandingkan `kill_timeout` dan `listen_timeout`
  - Mengapa `Type=notify` tidak punya analog di PM2 dan apa yang sebenarnya dicakup `wait_ready`
  - Memastikan drain yang rapi tetap berjalan ketika PM2, bukan systemd, yang mengirim signal
- **Lab Praktik**: Konversi dua layanan systemd menjadi aplikasi PM2, pertahankan satu layanan di systemd dengan alasan yang sah, dan dokumentasikan jejak urutan boot untuk kedua jalur

### Modul 4: Dari supervisord, forever, dan nodemon ke PM2 (Minggu 4)

- **Penerjemahan program supervisord**
  - `command`, `directory`, `user`, `environment` menjadi `script`, `cwd`, `uid`, dan `env`
  - `autostart`, `autorestart`, `startretries`, `startsecs` menjadi `autorestart`, `max_restarts`, `min_uptime`, `restart_delay`
  - `numprocs` dan `process_name` menjadi `instances` serta cluster mode — dan mengapa templating `%(process_num)` tidak punya padanan langsung
  - Pengaturan rotasi `stdout_logfile` yang tidak boleh hilang ketika PM2 mengambil alih logging
- **Memensiunkan forever dan nodemon**
  - `forever start --uid` menjadi aplikasi PM2 bernama; masalah port tertahan ketika keduanya berjalan selama cutover
  - Watch loop nodemon menjadi `--watch` dengan `ignore_watch`, dan alasan produksi untuk menghapus watch sepenuhnya
  - Menghapus skrip npm yang menjalankan wrapper, agar tidak ada yang membangkitkannya kembali setelah reboot
- **Para supervisor informal**
  - `nohup node app.js &` serta sesi screen atau tmux: menemukannya, mengadopsinya, dan menutup celahnya
  - Loop shell `while true; do node app.js; done` yang harus diganti, bukan dibungkus
  - Entri cron yang menduplikasi tugas supervisor atau me-restart apa yang sudah dimiliki PM2
- **Pemeriksaan paritas untuk perpindahan wrapper ke supervisor**
  - Membandingkan perilaku restart pada crash yang disengaja dan pada kondisi start yang lambat
  - Memastikan environment yang sama mencapai proses dengan membandingkan dump runtime sebelum dan sesudah
  - Memverifikasi paritas baris log, termasuk baris prefix milik wrapper yang biasa di-grep operator
- **Lab Praktik**: Migrasikan armada supervisord dan satu layanan berbungkus forever ke PM2, lalu crash setiap aplikasi dan bandingkan timeline restart terhadap baseline pra-migrasi

### Modul 5: Arkeologi dan Konversi Ecosystem File (Minggu 5)

- **Dari state imperatif ke file deklaratif**
  - Merekonstruksi `ecosystem.config.js` dari `pm2 describe`, proses yang berjalan, dan perintah yang menjalankannya
  - Apa yang tidak dipertahankan PM2 dalam dump: `cwd` yang bergeser, path skrip relatif, dan environment yang diwarisi
  - Memilih file konfigurasi yang ter-commit sebagai sumber kebenaran alih-alih `pm2 dump`, dan menjaga `pm2 save` tetap selaras
- **Penamaan dan identitas**
  - Nama aplikasi sebagai kontrak migrasi: skrip hilir, dashboard, dan path log bergantung padanya
  - Mengganti nama tanpa entri yatim, serta perbedaan `pm2 delete` dan `pm2 restart` selama konversi
  - Namespace dan process file untuk mengelompokkan layanan berdasarkan kepemilikan atau environment
- **Detail skema konfigurasi yang menggigit saat konversi**
  - Pemisahan `script` dan `args` untuk flag yang sebelumnya menempel di command line
  - `instances`, `exec_mode`, dan keputusan untuk tetap di mode fork pada cutover pertama
  - `watch`, `ignore_watch`, `max_memory_restart`, `exp_backoff_restart_delay`, dan `cron_restart` ditetapkan eksplisit, bukan diwarisi
- **Pelapisan environment antar environment**
  - Blok `env`, `env_production`, `env_file`, dan urutan presedensi di antaranya
  - Membuat file development, staging, dan production hanya berbeda pada nilai, tidak pernah pada struktur
  - Menangani secret: apa yang masuk file ter-commit, apa yang masuk `env_file`, dan apa yang tetap di secret store sistem
- **Lab Praktik**: Konversi armada multi-aplikasi yang dijalankan via CLI menjadi ecosystem file ter-commit, lalu hapus dan bangkitkan kembali armada hanya dari file itu dan buktikan setiap aplikasi kembali identik

### Modul 6: Modernisasi Runtime di Bawah Supervisor (Minggu 6)

- **Transisi versi Node**
  - Mengaudit versi Node yang didukung per aplikasi dan memilih target alih-alih mengejar versi terbaru
  - Path shim nvm dan asdf dibandingkan `interpreter` absolut, dan mengapa path absolut lebih bertahan saat reboot
  - Menjalankan versi Node campuran dalam satu ecosystem file dengan interpreter per aplikasi
- **Perubahan sistem modul**
  - CommonJS ke ESM: `"type": "module"` di `package.json`, semantik entry point yang berubah, dan flag yang dulu diperlukan sebelum dukungan penuh
  - Interop `require`, dynamic import, dan skrip pembungkus yang dulu dipakai menjembatani celah
  - Interaksi ESM dan cluster mode yang baru muncul setelah migrasi PM2 mengeksposnya
- **Modernisasi package manager dan dependensi**
  - npm ke pnpm atau yarn: migrasi lockfile, perbedaan hoisting, dan langkah rebuild native
  - Modul native (`node-gyp`, binary prebuilt) dan kegagalan ABI mismatch yang hanya muncul saat restart
  - Dependensi dev yang bocor ke instalasi produksi, dan apa yang berubah pada memori serta waktu startup
- **Kepemilikan flag dan opsi runtime**
  - `node_args` untuk ukuran heap, `--enable-source-maps`, dan flag eksperimental yang sebelumnya diatur di unit file
  - Flag V8 yang berkonflik dengan `max_memory_restart`, dan cara mendeteksi interaksinya
  - Memverifikasi konfigurasi runtime efektif dengan dump per proses, bukan dengan asumsi
- **Lab Praktik**: Modernisasi satu aplikasi melintasi versi mayor Node dan perubahan package manager di bawah PM2, lalu buktikan runtime efektif, batas heap, dan perilaku source map sesuai target yang dimaksud

### Modul 7: Rekayasa Upgrade Versi Mayor PM2 (Minggu 7)

- **Mengapa supervisor itu sendiri butuh rencana migrasi**
  - Version skew daemon: daemon v4 yang mengelola CLI v5, atau sebaliknya, dan kegagalan membingungkan yang dihasilkannya
  - Jalur `pm2 update` di tempat dibandingkan stop, kill, dan reinstall bersih
  - Persyaratan versi Node per rilis mayor PM2 dan konsekuensi urutannya
- **Opsi yang deprecated dan berubah antar versi mayor**
  - Config key dan flag CLI yang diganti nama, dihapus, atau diabaikan diam-diam antar versi mayor
  - Kompatibilitas API modul dan `@pm2/io`, termasuk perubahan perilaku agen pada rilis lebih baru
  - Transisi Keymetrics ke PM2 Plus dan apa artinya bagi kesinambungan monitoring
- **Rehearsal upgrade**
  - Mengkloning definisi armada ke host non-produksi dan menjalankan upgrade penuh di sana terlebih dahulu
  - Memulihkan `pm2 dump` nyata dan membuktikan resureksi melintasi batas versi
  - Menulis rollback: versi global yang di-pin, dump tersimpan, dan urutan persis untuk kembali
- **Verifikasi pasca-upgrade**
  - Membandingkan perilaku restart, format log, dan endpoint metrik terhadap baseline pra-upgrade
  - Mendeteksi regresi senyap: `max_memory_restart` yang hilang, blok `env` yang terlepas, `exec_mode` default yang berubah
  - Ke mana harus melihat ketika daemon melaporkan `online` tetapi aplikasi tidak dapat dijangkau
- **Lab Praktik**: Lakukan upgrade versi mayor PM2 penuh pada armada yang telah direhearsal, eksekusi rollback yang terdokumentasi, lalu upgrade lagi dengan koreksi yang ditemukan percobaan pertama

### Modul 8: Cutover Tanpa Downtime (Minggu 8)

- **Strategi cutover dan kapan masing-masing berlaku**
  - Stop-start dalam maintenance window: paling sederhana, dan jujur tentang biayanya
  - Parallel run dua supervisor pada port kedua dengan pengalihan trafik di proxy
  - Blue-green berdasarkan nama aplikasi, dengan switch upstream atomik dan pembalikan instan
  - Pengurutan per layanan sehingga layanan kritis berpindah terakhir dan sendirian
- **Masalah serah terima port**
  - Dua supervisor tidak dapat mem-bind satu port: urutan drain lalu rebind dan celah milidetik yang tak terhindarkan
  - Menggunakan proxy di depan agar switch menjadi atomik, dan konfigurasi yang menjaganya dapat dibalik
  - Opsi socket handoff ketika runtime mendukungnya, dan batasannya di bawah process manager
- **Kendali trafik selama window**
  - Drain proses lama: tolak koneksi baru, selesaikan request yang sedang berjalan, lalu stop
  - Gate readiness agar proxy hanya mengirim trafik ke aplikasi PM2 yang benar-benar siap
  - Verifikasi dari luar, bukan dari `pm2 list`: request nyata, status code nyata, latensi nyata
- **Rollback yang sudah teruji**
  - Set artefak pra-cutover: dump, ecosystem file, unit file, environment, dan perintah persisnya
  - Membatasi waktu keputusan dan mendefinisikan kriteria abort sebelum window dibuka
  - Melatih rollback sebagai drill, karena rollback yang tidak diuji hanyalah harapan
- **Lab Praktik**: Cutover host multi-layanan ke PM2 di belakang proxy tanpa request gagal, lalu eksekusi rollback penuh dan cutover lagi tanpa window kedua

### Modul 9: Proses Stateful, Terjadwal, dan Antrean (Minggu 9)

- **Worker stateful selama migrasi**
  - Konsumer berjalan lama, job yang sedang diproses, dan tenggat drain: apa yang terjadi pada pekerjaan saat cutoff
  - Distributed lock agar parallel run tidak mengonsumsi ganda dari antrean yang sama
  - Idempotensi sebagai jaring pengaman migrasi, dan biaya retrofit-nya selama window
- **Job terjadwal**
  - cron dan timer systemd menjadi `cron_restart` serta penjadwalan eksternal — dan job mana yang seharusnya tidak hidup di PM2 sama sekali
  - Window tumpang tindih: risiko fire ganda ketika crontab lama dan PM2 menjalankan jadwal yang sama
  - Job sekali-jalan, `autorestart: false`, dan jebakan crash-loop untuk tugas yang memang seharusnya keluar
- **Konsumer antrean dan backpressure**
  - Consumer group, pengaturan prefetch, dan visibility timeout yang menentukan apakah migrasi kehilangan pekerjaan
  - Menjeda konsumsi selama cutover alih-alih mencoba menyerahkan konsumer yang sedang aktif
  - Memverifikasi nol pesan hilang dan nol duplikat dengan bukti tingkat antrean, bukan inspeksi log
- **Perilaku deployment dan rilis setelah perpindahan**
  - Semantik `pm2 reload` untuk proses stateful: mengapa rolling reload tidak selalu aman
  - `kill_timeout` yang disesuaikan dengan job sah terlama, dan konsekuensi menetapkannya terlalu rendah
  - Kapan layanan stateful harus di-cutover dengan stop penuh dan jeda konsumer terkoordinasi
- **Lab Praktik**: Migrasikan satu konsumer antrean dan dua job terjadwal ke PM2 dengan antrean hidup, lalu buktikan nol pesan hilang, nol duplikat, dan tidak ada jadwal bertumpuk melintasi cutover

### Modul 10: Kesinambungan Log, Disk, dan Secret (Minggu 10)

- **Penggantian pipeline log**
  - journald, logfile supervisord, dan log `forever` menjadi file log PM2: perbedaan format, prefix, dan rotasi
  - Konfigurasi pm2-logrotate sebagai langkah migrasi kelas satu, bukan renungan belakangan
  - Mempertahankan apa yang biasa di-grep operator: timestamp, prefix aplikasi, dan field terstruktur
- **Tekanan disk adalah risiko migrasi**
  - Penulis ganda selama parallel run yang menggandakan volume log pada volume yang sama
  - Penerjemahan kebijakan retensi dan headroom ruang disk yang dibutuhkan selama window cutover
  - Apa yang diselesaikan dan tidak diselesaikan `pm2 flush`, serta jejak audit yang dapat dihancurkannya
- **Kesinambungan secret**
  - Dari kredensial systemd dan `EnvironmentFile` ke `env_file`, dengan kepemilikan dan mode yang dipertahankan
  - Izin direktori home `.pm2`: daemon membaca environment atas nama setiap aplikasi
  - Merotasi secret setelah migrasi dan membuktikan setiap aplikasi mengambilnya
- **Kesinambungan observability**
  - Mengarahkan ulang scraper, tailer, dan alert berbasis log ke path baru sebelum path lama senyap
  - Menjaga metrik proses tetap dapat dibandingkan: nama metrik, label, dan agregasi yang sama
  - Cakupan alert selama transisi — jendela ketika tidak ada yang memanggil karena tidak ada yang terpasang
- **Lab Praktik**: Migrasikan pipeline logging dan secret untuk armada yang berjalan, lalu buktikan rotasi, retensi, dan setiap alert yang ada tetap bekerja tanpa menyentuh kode aplikasi

### Modul 11: Verifikasi Paritas dan Dekomisioning (Minggu 11)

- **Checklist paritas**
  - Kepemilikan PID: tepat satu supervisor yang me-restart setiap proses, dibuktikan dengan crash yang disengaja
  - Perilaku boot: reboot penuh dan jejak cold start yang menunjukkan urutan benar tanpa duplikasi
  - Batas sumber daya: file descriptor, batas memori, dan kebijakan restart yang sesuai baseline
  - Paritas environment: dump runtime per proses yang di-diff terhadap tangkapan pra-migrasi
- **Mendekomisioning supervisor lama dengan aman**
  - Menonaktifkan, bukan menghapus: masking unit systemd dan menghapus autostart supervisord sebelum uninstall
  - Menghapus entri crontab dan skrip npm yang akan membangkitkan jalur lama setelah reboot
  - Masa soak: berapa lama konfigurasi lama disimpan, dan bukti apa yang mengakhirinya
- **Audit pasca-migrasi**
  - Membandingkan jumlah restart, uptime, dan laju error selama sepekan penuh terhadap baseline
  - Meninjau register untuk proses yang ditemukan tetapi tidak pernah dimigrasikan, dan memutuskannya secara jujur
  - Mendokumentasikan armada sebagaimana adanya sekarang, termasuk bagian yang sengaja dibiarkan
- **Ketika jawaban yang benar adalah meninggalkan PM2**
  - Memigrasikan PM2 ke container dengan `pm2-runtime`, dan tumpang tindih supervisor yang ditimbulkannya
  - Migrasi ke Kubernetes atau langsung ke systemd: apa yang dilepas PM2 ketika ia berada di bawah orkestrator
  - Memilih tetap di PM2 dengan ecosystem file deklaratif dan jalur upgrade yang terdokumentasi
- **Lab Praktik**: Jalankan checklist paritas penuh pada host yang telah dimigrasikan, reboot dingin, dan eksekusi urutan dekomisioning dengan bukti untuk setiap item

### Modul 12: Capstone — Migrasi Armada Satu Window (Minggu 12)

- **Cakupan capstone**: migrasikan host legacy multi-layanan yang disediakan — campuran unit systemd, program supervisord, sisa dev nodemon, konsumer antrean, dan dua job terjadwal — ke armada PM2 deklaratif dalam satu maintenance window
- **Artefak wajib sebelum window**
  - Register penemuan dan tangkapan baseline untuk setiap proses
  - Ecosystem file ter-commit dengan `env`, pengaturan restart, dan sumber daya yang eksplisit per aplikasi
  - Runbook tertulis dengan urutan cutover, kriteria abort, langkah rollback, dan pemilik yang disebut namanya
- **Bukti wajib selama window**
  - Timeline drain per layanan yang membuktikan nol request eksternal gagal selama cutover
  - Bukti tingkat antrean untuk nol pekerjaan hilang dan nol duplikasi melintasi migrasi konsumer
  - Log proxy dan aplikasi yang dikorelasikan menjadi satu timeline cutover
- **Bukti wajib setelah window**
  - Checklist paritas yang telah dieksekusi plus jejak cold reboot
  - Catatan dekomisioning untuk setiap mekanisme supervisor lama, beserta bukti bahwa ia tidak lagi menyalakan apa pun
  - Drill rollback yang dilakukan setelah window untuk menunjukkan jalur balik masih berfungsi
- **Presentasi**: pertahankan urutan langkah, tunjukkan pengukuran, dan jelaskan setiap penyimpangan dari runbook beserta alasannya

## Proyek Akhir

Peserta memigrasikan armada layanan nyata yang sebelumnya disupervisi ke PM2 dan membuktikan migrasinya lengkap. Deliverable-nya adalah host yang telah dimigrasikan beserta set artefak yang membenarkannya: register penemuan yang mencakup setiap proses dan pemilik sebenarnya, tangkapan baseline berisi jumlah restart, penggunaan sumber daya, dan sampel log, ecosystem file ter-commit yang menjadi satu-satunya sumber kebenaran armada, runbook dengan cutover dan rollback yang telah direhearsal, serta laporan paritas yang membandingkan sepekan pasca-migrasi terhadap baseline.

Migrasi harus mencakup minimal satu layanan hasil konversi systemd, satu layanan hasil konversi supervisord atau forever, satu konsumer antrean stateful, dan satu job terjadwal, karena masing-masing membawa mode kegagalan berbeda — kepemilikan boot, serah terima port, pekerjaan yang sedang berjalan, dan tumpang tindih jadwal. Peserta juga harus menunjukkan cold reboot yang menyalakan semuanya tepat satu kali, dan mendekomisioning mekanisme supervisi lama dengan bukti bahwa tidak ada yang membangkitkannya.

Pengumpulan akhir adalah repositori berisi ecosystem file dan runbook, artefak register dan baseline, timeline cutover, laporan paritas, serta retrospektif singkat yang mengidentifikasi apa yang salah pada runbook di percobaan pertama dan bagaimana hal itu diperbaiki.

## Kriteria Penilaian

- **Tugas**: Lab mingguan dinilai berdasarkan apakah armada yang dimigrasikan benar-benar berjalan di bawah supervisor yang dimaksud (diverifikasi dengan crash yang disengaja dan reboot, bukan hanya `pm2 list`), kualitas bukti yang dikumpulkan, dan kejujuran register — lab yang melaporkan migrasi bersih sementara wrapper yatim masih memegang port dinyatakan gagal, berapa pun dokumentasi yang menyertainya. Cutover tanpa request gagal pada Lab 8 dan migrasi antrean tanpa duplikasi pada Lab 9 diberi bobot lebih karena keduanya adalah dua pengukuran yang memisahkan rehearsal dari migrasi nyata.
- **Proyek Akhir**: Capstone divalidasi terhadap set artefak (register, baseline, ecosystem file, runbook, laporan paritas), bukti cutover (timeline drain tanpa request eksternal gagal, bukti tingkat antrean bahwa tidak ada pekerjaan hilang atau terduplikasi), dan catatan dekomisioning (setiap mekanisme lama terbukti tidak aktif setelah cold reboot). Proyek yang tidak dapat menunjukkan rollback yang telah direhearsal, atau yang laporan paritasnya tidak dapat direproduksi evaluator dari artefak yang diserahkan, dinyatakan tidak lulus.

## Referensi

- [Dokumentasi resmi PM2](https://pm2.keymetrics.io/docs/usage/quick-start/) — manajemen proses, ecosystem file, cluster mode, dan integrasi startup
- [Referensi ecosystem file PM2](https://pm2.keymetrics.io/docs/usage/application-declaration/) — skema konfigurasi lengkap dan pelapisan environment
- [Startup dan resureksi boot PM2](https://pm2.keymetrics.io/docs/usage/startup/) — semantik `pm2 startup`, `pm2 save`, dan `pm2 resurrect`
- [Changelog dan release notes PM2](https://github.com/Unitech/pm2/releases) — perubahan versi mayor, opsi yang deprecated, dan persyaratan versi Node
- [PM2 runtime untuk container](https://pm2.keymetrics.io/docs/usage/docker-pm2-nodejs/) — `pm2-runtime` dan tumpang tindih supervisinya dengan orkestrator container
- [Referensi unit service systemd](https://www.freedesktop.org/software/systemd/man/systemd.service.html) — target penerjemahan `ExecStart`, `Restart`, `KillMode`, dan `TimeoutStopSec`
- [Environment dan kredensial systemd.exec](https://www.freedesktop.org/software/systemd/man/systemd.exec.html) — `Environment`, `EnvironmentFile`, dan `LoadCredential`
- [Referensi konfigurasi Supervisor](https://supervisord.org/configuration.html) — blok program, `autorestart`, `numprocs`, dan pengaturan rotasi log
- [Dokumentasi ESM Node.js](https://nodejs.org/api/esm.html) — resolusi modul, interop, dan perilaku entry point selama upgrade runtime
- [pm2-logrotate](https://github.com/keymetrics/pm2-logrotate) — konfigurasi rotasi dan retensi selama serta setelah migrasi
- [Dokumentasi @pm2/io](https://github.com/keymetrics/pm2-io-apm) — metrik kustom dan kompatibilitasnya lintas versi mayor PM2
