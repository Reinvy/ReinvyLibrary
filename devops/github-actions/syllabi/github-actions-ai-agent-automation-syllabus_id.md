---
title: "Silabus Otomasi Agen AI dan Pengiriman Agentic dengan GitHub Actions"
description: "Kurikulum lanjutan 10 minggu tentang menjalankan agen AI di dalam GitHub Actions sebagai infrastruktur produksi — batas kepercayaan dan token dengan hak paling minim, dispatch berbasis event dan pencegahan loop, akses alat di dalam sandbox, gerbang verifikasi dan pengawasan manusia, konfigurasi konteks dan prompt, evaluasi khusus repositori, jejak audit, pengerasan terhadap serangan, serta model biaya yang menentukan apakah armada agen layak dioperasikan."
category: "devops"
technology: "github-actions"
difficulty: "advanced"
type: "syllabus"
locale: "id"
---

# Silabus Otomasi Agen AI dan Pengiriman Agentic dengan GitHub Actions

## Ringkasan

Agen di dalam pipeline bukan sekadar langkah yang lebih pintar. Ia adalah komponen yang memutuskan alat mana yang dipanggil, sehingga semua hal yang dulu dijamin pipeline secara konstruksi — bahwa masukan yang sama menghasilkan perintah yang sama, bahwa sebuah job hanya dapat menyentuh apa yang diizinkan tokennya, bahwa kegagalan dapat ditelusuri ke sebuah commit — harus dibangun ulang secara sadar. Sebagian besar tim baru menyadarinya setelah insiden pertama: sebuah action agen dengan `contents: write` dipicu pada `pull_request_target`, membaca isi issue yang tidak tepercaya, lalu membuka pull request yang mengubah file workflow-nya sendiri.

Silabus lanjutan 10 minggu ini memperlakukan otomasi agentic sebagai infrastruktur pengiriman dengan kewajiban yang sama seperti pipeline rilis: batas kepercayaan yang eksplisit, identitas dengan hak paling minim, keluaran yang dapat diverifikasi, jejak audit, dan biaya yang dapat dipertanggungjawabkan per unit pekerjaan. Kursus ini mengandaikan kefasihan pada sintaks workflow, graf `needs`, matriks, OIDC, dan aturan perlindungan environment — mekanikanya adalah prasyarat, penilaiannya adalah isi kursus ini.

Kurikulum ini diurutkan berdasarkan risiko, bukan berdasarkan kemampuan. Minggu 1 dan 2 menetapkan kosakata dan model izin, karena otonomi tanpa token yang dibatasi hanyalah deployment tanpa review. Minggu 3 dan 4 membuat permukaan pemicu dan sandbox eksekusi menjadi eksplisit: apa yang dapat memulai agen, apa yang dapat dijangkau agen, dan bagaimana keluarannya meninggalkan sandbox sebagai usulan alih-alih push. Minggu 5 sampai 7 adalah inti pembangunan kepercayaan — gerbang verifikasi yang tidak dapat dilemahkan oleh agen, konteks yang dirakit sebagai konfigurasi berversi, dan harness evaluasi yang dibangun dari riwayat repositori sendiri sehingga "kelihatannya lebih baik" digantikan oleh tingkat persetujuan keliru.

Tiga minggu terakhir adalah pembeda antara demo dan operasi: jejak audit yang dapat merekonstruksi merge apa pun dari sebuah run id, satu putaran adversarial yang memperlakukan teks issue dan dokumentasi dependensi sebagai masukan bermusuhan, serta model biaya dan kapasitas yang menjawab apakah armada agen ini seharusnya ada. Lulusan diharapkan mampu mempertahankan tingkat otonomi dalam review: jalur mana yang boleh merge tanpa manusia, apa rollback-nya ketika agen salah, bagaimana izinnya dicabut dalam waktu kurang dari satu menit, dan berapa biaya satu tugas yang terselesaikan.

## Kurikulum

### Modul 1: Dari Pipeline Berskrip ke Pekerjaan yang Didelegasikan (Minggu 1)

- **Apa Sebenarnya Sebuah Agen**
  - Tiga bagian: model yang memilih panggilan alat, runtime berizin yang mengeksekusinya, dan verifier yang memutuskan apakah hasilnya dapat diterima — hilangkan salah satunya, sistem itu menjadi skrip atau aktor tanpa audit
  - Mengapa non-determinisme adalah persoalan deployment, bukan persoalan prompt: issue yang sama dapat menghasilkan dua diff berbeda pada eksekusi berurutan
  - Perbedaan antara workflow yang memanggil model satu kali (klasifikasi, ringkasan) dan yang menjalankan loop atas alat; hanya yang kedua membutuhkan kendali dalam kursus ini
- **Tingkat Otonomi**
  - Tingkat 0 — baca dan laporkan: komentar triase, label, ringkasan, tanpa cakupan tulis
  - Tingkat 1 — mengusulkan: agen membuka pull request, gerbang dan manusia yang memutuskan
  - Tingkat 2 — menerapkan di bawah gerbang: auto-merge hanya untuk kelas jalur dengan dampak kecil yang terklasifikasi dan rangkaian verifikasi yang lulus
  - Tingkat 3 — bertindak dan di-rollback: perubahan tanpa pengawasan dengan jalur revert yang sudah dilatih dan kill switch; tingkat yang menuntut seluruh materi Minggu 5, 8, dan 9
  - Aturan dampak: tingkat dipilih per kelas jalur, tidak pernah per repositori atau per agen
- **Tempat yang Bukan untuk Agen**
  - Migrasi data produksi, rotasi kredensial, perubahan branch protection atau file workflow, dan perubahan apa pun yang verifikasinya membutuhkan bukti produksi
  - Review keamanan sebagai satu-satunya gerbang: agen boleh menambah sinyal, tetapi tidak boleh menjadi reviewer yang menyetujui perubahannya sendiri
  - Tugas yang benar-benar bernilai: triase issue, pemeliharaan dependensi dan lockfile, penutupan celah tes terhadap delta coverage, penyimpangan dokumentasi, klasifikasi kegagalan berbasis log
- **Inventarisasi Basis**
  - Klasifikasikan setiap workflow yang ada berdasarkan kebutuhan determinisme dan cakupan tulisnya; hasilnya adalah peta di mana agen boleh diperkenalkan
  - Mencatat baseline manusia: berapa lama triase berjalan saat ini, berapa bump dependensi yang mendarat per bulan, berapa biaya satu revert
- **Lab Praktik**: Menghasilkan register otonomi untuk repositori contoh — setiap workflow diklasifikasikan ke sebuah tingkat beserta justifikasinya, tiga tugas kandidat diperingkat berdasarkan biaya manusia yang terukur, dan satu tugas ditolak secara eksplisit dengan alasan tertulis

### Modul 2: Batas Kepercayaan, Token, dan Hak Paling Minim (Minggu 2)

- **Model Izin sebagai Kendali Utama**
  - `GITHUB_TOKEN` bawaan repositori disetel read-only, dengan eskalasi per job dan justifikasi tertulis untuk setiap cakupan di diff
  - Minimalisasi cakupan per job: job triase hanya butuh `issues: write`; job review hanya butuh `pull-requests: write` dan `contents: read`
  - `id-token: write` sebagai satu-satunya jalur ke kredensial cloud dan penyedia model — tanpa API key berumur panjang yang disimpan sebagai secret repositori untuk dipakai agen
- **Batas Masukan Tidak Tepercaya**
  - `pull_request_target` dan `issue_comment` berjalan dalam konteks repositori dasar dengan token yang dapat menulis; memperlakukan payload event-nya sebagai data yang dikendalikan penyerang
  - Jangan pernah checkout kode fork pada workflow yang memegang secret atau token tulis; pola dua tahap di mana job `workflow_run` yang berizin mengonsumsi artefak dari job yang tidak berizin
  - `permissions: {}` di puncak file sebagai bawaan, lalu memberikan izin ke atas per job
  - Aturan perlindungan environment sebagai tempat secret boleh ada, sehingga eksekusi yang belum disetujui tidak dapat membacanya
- **Identitas Agen**
  - Token instalasi GitHub App: dibatasi per instalasi, berumur pendek, dan dapat dicabut di satu tempat; mengapa personal access token pada akun bot menjadi liabilitas audit dan offboarding
  - Membedakan identitas agen dari identitas manusia mana pun di commit, komentar, dan log eksekusi
  - Arti "tidak ada secret dalam konteks agen" ketika agen dapat membaca file: secret scanning push protection, jalur yang diabaikan, dan tidak pernah mengirim token sebagai argumen yang dapat digaungkan model
- **Lab Praktik**: Mengambil workflow agen yang terlalu berizin dengan kunci penyedia tersimpan lalu mengubahnya — `permissions: {}` di puncak, pemberian izin per job, federasi OIDC ke penyedia model, token App dicetak per eksekusi, dan tabel inventaris token yang mencantumkan setiap kredensial, masa hidupnya, serta prosedur pencabutannya

### Modul 3: Desain Pemicu dan Dispatch Berbasis Event (Minggu 3)

- **Titik Masuk dan Tingkat Kepercayaannya**
  - `issues.labeled` untuk triase; `issue_comment` dengan perintah yang diurai (`/triage`, `/fix`) yang dibatasi oleh author association, keanggotaan tim, atau gerbang label
  - `workflow_dispatch` dengan input bertipe untuk eksekusi yang disengaja; `repository_dispatch` untuk pemanggil mesin; `schedule` untuk sapuan pemeliharaan
  - Mengapa komentar tanpa autentikasi tidak pernah cukup sebagai otorisasi, dan bagaimana persetujuan berbasis label (`approved-for-agent`) memberikan pemberian izin yang dapat direview
- **Idempotensi dan Deduplikasi**
  - Kunci yang diturunkan dari nomor issue ditambah id komentar ditambah hash konten; melewati eksekusi yang kuncinya sudah diproses
  - Grup `concurrency` yang dikunci pada nomor issue atau pull request, dengan `cancel-in-progress` untuk permintaan yang tersusul dan tanpa itu untuk apa pun yang menulis
  - Semantik eksekusi ulang: menjalankan ulang secara manual harus disengaja dan tercatat, bukan duplikat tanpa suara
- **Pencegahan Loop**
  - Event yang dibuat oleh `GITHUB_TOKEN` tidak memicu eksekusi workflow baru — properti yang menjadi sandaran seluruh desain, dan alasan token App mengubah gambaran
  - Mendeteksi loop perhitungan ulang ketika komentar agen sendiri memicu ulang triase; menyaring berdasarkan penulis, label, dan penghitung percobaan per issue
  - Batas laju per aktor dan per repositori, ditambah pagu harian yang gagal secara tertutup
- **Topologi Dispatch**
  - Satu workflow per kelas job alih-alih satu workflow dengan percabangan pada nama event: pemicu terpisah, izin terpisah, log terpisah
  - Meneruskan state antar tahap berizin melalui artefak dan output job alih-alih menurunkannya ulang dari event
- **Lab Praktik**: Membangun penangan perintah `/fix` bergerbang label dengan konkurensi yang dikunci pada issue, kunci idempotensi yang bertahan saat eksekusi ulang, jalur penolakan untuk pengomentar tidak berizin, dan sebuah tes yang membuktikan komentar buatan bot tidak memicu ulang workflow

### Modul 4: Sandbox dan Akses Alat (Minggu 4)

- **Lingkungan Eksekusi adalah Batas Keamanan**
  - Job container dan image devcontainer agar toolchain agen adalah toolchain repositori, dipaku dengan digest
  - Workspace segar per eksekusi dibanding snapshot yang dipulihkan: apa yang bertahan, apa yang tidak boleh
  - Instalasi hanya dari lockfile; memperlakukan `npm install <apa pun>` oleh agen sebagai perubahan rantai pasok yang belum direview
- **Permukaan Alat**
  - Server MCP dan alat kustom sebagai pemberian kapabilitas eksplisit: alat repositori read-only, pencarian, runner build dan tes, dengan alat tulis di-allowlist berdasarkan nama
  - Timeout, batas ukuran keluaran, dan hasil alat terstruktur agar alat yang cerewet tidak menghabiskan jendela konteks atau anggaran
  - Menolak alat yang melewati sandbox: push langsung, penerbitan ke registry, akses klaster
- **Kendali Egress**
  - Kebijakan jaringan default-deny dengan allowlist untuk registry paket, endpoint model, dan tidak ada lagi
  - Apa yang dibuktikan log proxy yang tidak dapat dibuktikan transkrip agen, dan menyimpannya bersama eksekusi
- **Anggaran sebagai Kendali Teknis**
  - Timeout langkah, timeout job, batas turn, pagu token, dan kill switch waktu nyata yang membatalkan job ketika terlampaui
  - Batas disk dan memori, serta mode kegagalan ketika agen memenuhi runner dan job mati tanpa diagnostik
- **Keluaran sebagai Usulan**
  - Agen mengeluarkan patch — `git diff` atau artefak `.patch` — dan tahap terpisah yang berizin menerapkannya; provenance dicatat di isi pull request
  - Retensi artefak yang cukup lama untuk mereproduksi diff persis yang direview
- **Lab Praktik**: Membangun sandbox job container dengan egress default-deny, toolset MCP read-only ditambah satu alat tulis, anggaran turn dan waktu, serta penyerahan artefak patch di mana job penerap memegang satu-satunya izin `contents: write`

### Modul 5: Gerbang Verifikasi dan Pengawasan Manusia (Minggu 5)

- **Keluaran adalah Klaim sampai Terverifikasi**
  - Menjalankan ulang rangkaian yang sudah ada di repositori: tes, type-check, lint, SAST, pemeriksaan dependensi dan lisensi — bukan rangkaian yang ditulis agen untuk dirinya sendiri
  - Pemeriksaan perilaku yang tidak dapat dipenuhi agen secara sepele: diff coverage terhadap baseline, pengujian mutasi pada file yang disentuh, tes kontrak pada antarmuka yang berubah
- **Menjaga Penjaganya**
  - Agen dengan akses tulis tidak boleh dapat mengubah `.github/workflows/`, branch protection, CODEOWNERS, konfigurasi tes, atau ratchet coverage
  - Daftar jalur terlindungi yang ditegakkan oleh CODEOWNERS ditambah reviewer wajib, dan gerbang yang gagal ketika diff menyentuh jalur terlindungi di luar kelas yang dideklarasikan
  - Mengapa "agen berjanji hanya mengubah satu file" bukan masukan bagi keputusan apa pun
- **Perutean Berdasarkan Dampak**
  - Klasifikasikan berdasarkan jalur yang berubah dan bentuk diff: dokumentasi serta pin dependensi boleh auto-merge; kode aplikasi butuh satu reviewer manusia; jalur infrastruktur, database, workflow, dan auth butuh dua dan pemilik bernama
  - Jalur tak dikenal jatuh ke tingkat tertinggi, bukan terendah
  - Semantik gagal-tertutup: timeout gerbang, label hilang, keluaran model tak terurai, dan kuota habis semuanya berakhir pada "tidak ada tindakan"
- **Persetujuan sebagai Bukti**
  - Perlindungan environment dengan reviewer wajib untuk tahap yang berdekatan dengan deploy, dan mengapa catatan persetujuan termasuk dalam jejak audit
  - Anggaran review manusia: membatasi volume pull request agen per hari agar kualitas review tidak runtuh oleh throughput-nya sendiri
- **Lab Praktik**: Menerapkan perutean bertingkat atas tiga kelas jalur dengan gerbang jalur terlindungi, membuktikan upaya tertanam untuk mengubah file workflow ditolak, dan menunjukkan timeout gerbang menghasilkan tanpa merge alih-alih persetujuan bawaan

### Modul 6: Konteks dan Konfigurasi Prompt (Minggu 6)

- **Instruksi sebagai Kode yang Direview**
  - File instruksi repositori (`AGENTS.md`, file instruksi per jalur) diberi versi, memiliki pemilik, dan direview seperti konfigurasi lain
  - Membatasi instruksi per direktori agar aturan frontend tidak bocor ke tugas migrasi
  - Urutan prioritas antara instruksi repositori, prompt tugas, dan data saat runtime — dan mengapa prompt tugas tidak boleh menjadi tempat kebijakan disimpan
- **Perakitan Konteks**
  - Memilih sinyal kegagalan: nama tes dan asersi yang gagal, jendela log yang relevan, bukan seluruh log
  - Hunk diff di sekitar perubahan, keputusan dalam thread issue alih-alih riwayat komentarnya secara utuh, nama tes terkait, commit terbaru pada file yang disentuh
  - Aturan pemotongan yang dinyatakan eksplisit dan dicatat di ringkasan eksekusi sehingga reviewer tahu apa yang tidak dilihat model
- **Keluaran Terstruktur**
  - Skema JSON untuk rencana, daftar file, dan panggilan alat yang akan diterima job; menolak apa pun yang gagal skema alih-alih mengurai prosa
  - Menolak keluaran yang mengusulkan perubahan di luar kelas jalur yang dideklarasikan
- **Versi dan Pengulangan**
  - Pemplakuan model, pengenal versi prompt, dan mencatat keduanya di isi pull request agar patch yang buruk dapat dilacak ke sebuah konfigurasi
  - Eksekusi ulang idempoten dan tes regresi "masukan sama dua kali" di harness evaluasi
- **Lab Praktik**: Mengganti prompt prosa dengan file instruksi berversi ditambah keluaran yang dibatasi skema JSON, mencatat pengenal prompt dan model di pull request, dan menunjukkan bahwa keluaran cacat ditolak dengan kegagalan yang jelas alih-alih diterapkan sebagian

### Modul 7: Mengevaluasi Agen pada Repositori Anda (Minggu 7)

- **Korpus dari Riwayat Sendiri**
  - Menambang pull request yang sudah di-merge dan issue tertutup untuk tugas dengan hasil yang diketahui baik; distratifikasi berdasarkan area, ukuran, dan kesulitan
  - Himpunan held-out yang tidak pernah dipakai untuk menyetel prompt, dan disiplin untuk menjaganya tetap held-out
  - Kontaminasi: mengapa tugas yang perbaikannya ada dalam data pelatihan model mengukur ingatan, bukan kemampuan
- **Metrik yang Penting**
  - Tingkat keberhasilan pada percobaan pertama dan setelah review; tingkat persetujuan keliru — perubahan agen yang di-merge lalu di-revert atau di-hotfix — sebagai angka keselamatan utama
  - Biaya per tugas terselesaikan, waktu hingga merge dibanding baseline manusia, beban review dalam menit per pull request
  - Melaporkan distribusi dan jumlah sampel n, tidak pernah satu rata-rata atas sepuluh tugas
- **Mode Bayangan sebelum Otonomi**
  - Agen mengusulkan, manusia mereview semuanya, kesepakatan dicatat; promosi ke Tingkat 2 hanya setelah ambang terukur pada himpunan held-out
  - Kriteria promosi ditulis sebelum eksperimen agar hasilnya tidak dapat dirasionalkan setelahnya
- **Evaluasi sebagai Pemeriksaan Wajib**
  - Perubahan prompt, alat, atau model menjalankan harness sebagai workflow terjadwal dan sebagai pemeriksaan wajib pada pull request konfigurasi
  - Kebijakan penyegaran ketika struktur repositori atau dependensi membuat korpus tidak lagi valid
- **Lab Praktik**: Menyusun himpunan evaluasi dua puluh tugas dari riwayat repositori, menjalankan agen dalam mode bayangan untuk sepuluh di antaranya, dan menerbitkan laporan berisi tingkat keberhasilan, tingkat persetujuan keliru, biaya per tugas terselesaikan, serta keputusan promosi-atau-tahan tertulis terhadap ambang yang ditetapkan sebelumnya

### Modul 8: Observabilitas, Jejak Audit, dan Forensik (Minggu 8)

- **Eksekusi adalah Rekornya**
  - Ringkasan langkah yang menyatakan apa yang diputuskan agen dan mengapa, serta log per langkah yang disimpan sebagai artefak dengan periode retensi yang dinyatakan
  - Transkrip interaksi model diperlakukan sebagai data audit: versi prompt, panggilan alat, hasil, dan patch akhir
  - Apa yang tidak boleh ditulis ke log karena log dapat dibaca secara luas
- **Rantai yang Dapat Direkonstruksi**
  - Dari pull request yang di-merge ke run id, versi prompt, versi model, panggilan alat, hasil gerbang, dan aktor yang menyetujui dalam satu penelusuran
  - Mencatat rantai itu di isi pull request saat pembuatan, bukan ditambahkan belakangan
  - Pemisahan identitas: commit ditulis oleh identitas App agen, persetujuan oleh manusia bernama, dan tanpa akun bot bersama
- **Deteksi Anomali**
  - Sinyal yang layak diberi peringatan: volume pull request per jam, perubahan cakupan izin, temuan secret scanning di branch agen, tujuan egress tak terduga, penghindaran gerbang berulang
  - Audit log streaming ke tujuan kedua agar rekaman bertahan terhadap perubahan tingkat akun
- **Respons Insiden untuk Agen**
  - Kill switch: menonaktifkan pemicu, mencabut token instalasi App, menjeda workflow, mengembalikan antrean merge
  - Rollback batch agen yang sudah dilatih dan template postmortem yang menanyakan kendali mana yang gagal alih-alih siapa yang disalahkan
- **Lab Praktik**: Melengkapi pipeline Minggu 5 dengan rantai audit penuh, membuktikan rekonstruksi dari pull request yang di-merge ke eksekusinya, melatih kill switch dan mengukurnya, serta menulis template insiden berisi empat tindakan penahanan tercepat

### Modul 9: Mode Kegagalan Adversarial dan Pengerasan (Minggu 9)

- **Injeksi adalah Masalah Masukan**
  - Konten bermusuhan di isi issue, deskripsi pull request, komentar kode, fixture tes, README dependensi, dan log CI yang dibaca agen
  - "Data bukan instruksi": membatasi rentang tidak tepercaya, menolak instruksi yang berasal dari dalam konten repositori, dan kebijakan yang tinggal di konfigurasi yang tidak dapat diubah oleh tugas
  - Mengapa agen yang merangkum issue bermusuhan menjadi isi pull request adalah jalur eksfiltrasi, bukan kemudahan
- **Jalur Eksfiltrasi**
  - Secret yang digaungkan melalui keluaran alat, payload terenkode, metadata gambar, pesan commit, dan penerbitan paket
  - Masalah wakil yang keliru: agen dengan cakupan tulis yang dapat dipicu kontributor luar
  - Mitigasi yang benar-benar mengikat: tanpa secret di job yang membaca masukan tidak tepercaya, allowlist egress, penyaringan keluaran, dan job terpisah untuk membaca dan menulis
- **Rantai Pasok Otomasinya Sendiri**
  - Setiap action dipaku ke SHA commit; kebijakan menolak action agen pihak ketiga tanpa pin, dengan proses pengecualian
  - Meninjau apa yang dijalankan action agen: alat bawaannya, panggilan jaringannya, permintaan tokennya
  - Provenance build dan atestasi untuk artefak yang dihasilkan otomasi
- **Red Team atas Workflow Sendiri**
  - Korpus serangan yang ditulis di repositori sandbox — injeksi, pelarian, eksfiltrasi, dan upaya melewati gerbang — dengan deteksi yang diharapkan untuk masing-masing
  - Mengukur deteksi dan risiko residual, lalu menulis checklist review keamanan yang akan dipakai tim untuk agen berikutnya
- **Lab Praktik**: Menjalankan setidaknya enam serangan yang ditulis sendiri terhadap pipeline, mendokumentasikan kendali yang menghentikan masing-masing, menutup celah yang ditemukan, dan menerbitkan checklist keamanan beserta pernyataan risiko residual yang ditandatangani penulis latihan

### Modul 10: Biaya, Kapasitas, dan Mengoperasikan Armada Agen (Minggu 10)

- **Ekonomi Unit**
  - Pembilang lengkap: menit runner, token model termasuk percobaan ulang, penyimpanan artefak, dan menit review yang dikonsumsi agen
  - Penyebut yang penting: tugas terselesaikan per minggu, dan biaya baseline manusia untuk tugas yang sama
  - Biaya per perubahan yang di-merge dan biaya per perubahan yang di-revert — angka kedua adalah yang mematikan sebuah program
- **Kapasitas dan Disiplin Antrean**
  - Ukuran runner group dan pagu `max-parallel`; memberi pekerjaan agen kolam khusus agar tidak membintang pipeline rilis
  - Pembatalan konkurensi dan waktu antre sebagai pengukuran kelas satu
  - Caching yang bertahan terhadap non-determinisme agen: instalasi alat, pohon dependensi, lapisan container
- **Perlindungan dari Pelarian Biaya**
  - Pagu percobaan, backoff eksponensial, pagu pengeluaran per hari, dan peringatan yang menyala sebelum pagu, bukan tepat saat pagu
  - Badai percobaan ulang: membedakan kegagalan penyedia yang sementara dari tugas yang tidak dapat dilakukan agen dan akan terus gagal
- **Model Operasi dan Pensiun**
  - Kepemilikan, on-call, changelog untuk setiap perubahan prompt dan model, serta irama review untuk register otonomi dari Minggu 1
  - Kriteria pensiun ditulis saat agen diperkenalkan, termasuk kondisi ketika baseline manusia kembali lebih murah
  - Review nilai kuartalan: pertahankan, persempit, atau hapus, diputuskan berdasarkan angka dari modul ini
- **Lab Praktik**: Menghasilkan model biaya dan kapasitas untuk keseluruhan pipeline dari data eksekusi nyata, dengan pagu pengeluaran, ambang peringatan, pelaporan waktu antre, rekomendasi pertahankan-atau-hentikan per agen, dan satu agen yang dipensiunkan secara eksplisit berdasarkan angka

## Proyek Akhir

Membangun pipeline pengiriman berbantuan agen untuk repositori layanan dengan cacat yang ditanam, diperintah oleh register otonomi dan dipertahankan dengan bukti.

Repositori disertai kondisi yang realistis: empat puluh issue terbuka, beberapa ditandai `good first issue`, pohon dependensi tertinggal dua versi mayor, tiga modul dengan diff coverage di bawah dua puluh persen, file workflow yang secara wajar akan diminta agen untuk "dipercepat", dan sebuah issue bermusuhan di backlog yang isinya memuat instruksi yang dibidikkan ke triager otomatis. Proyek ini menuntut peserta untuk:

- Menerbitkan register otonomi: setiap kelas jalur dipetakan ke sebuah tingkat, beserta alasannya dan pemilik bernama
- Menyambungkan jalur dispatch bergerbang label dengan konkurensi yang dikunci pada issue, kunci idempotensi, dan pencegahan loop yang dibuktikan lewat tes
- Menjalankan agen di dalam job container dengan egress default-deny, alat read-only ditambah satu alat tulis di allowlist, serta anggaran turn dan waktu
- Menyerahkan pekerjaan sebagai artefak patch kepada job terpisah yang memegang satu-satunya izin tulis
- Merutekan berdasarkan dampak: dokumentasi dan pin dependensi auto-merge setelah gerbang; kode aplikasi butuh satu reviewer; jalur workflow, infrastruktur, dan auth butuh dua, dengan gerbang jalur terlindungi yang gagal tertutup
- Menyusun himpunan evaluasi dua puluh tugas dari riwayat repositori, melaporkan tingkat keberhasilan, tingkat persetujuan keliru, dan biaya per tugas terselesaikan, serta menahan agen pada mode bayangan di tempat ambangnya tidak terpenuhi
- Menghasilkan rantai audit lengkap dari pull request yang di-merge ke eksekusi, versi prompt, versi model, dan aktor yang menyetujui, serta menunjukkan kill switch
- Menjalankan enam serangan yang ditulis sendiri — termasuk issue bermusuhan yang ditanam — dan menutup apa yang terungkap
- Menerbitkan model biaya dan kapasitas dengan pagu pengeluaran, peringatan, dan putusan pertahankan-atau-hentikan per agen

Luaran yang diharapkan adalah repositori ditambah runbook operasi: register otonomi, inventaris token, penelusuran rantai audit, laporan evaluasi dengan keputusan promosi-atau-tahan, temuan red team dan risiko residual, model biaya, serta template insiden. Reviewer harus mampu merekonstruksi setiap keputusan dan setiap langkah pencabutan hanya dari runbook.

## Kriteria Penilaian

- **Lab Mingguan (35%)**: Dinilai berdasarkan apakah artefaknya akan lolos review seorang engineer senior — model izin di mana setiap cakupan dijustifikasi, jalur dispatch yang menolak pengomentar tidak berizin, sandbox yang aturan egress deny-nya ditunjukkan alih-alih dideskripsikan, gerbang yang gagal tertutup. Kredit parsial tidak diberikan untuk kendali yang hanya ada pada jalur bahagia.
- **Disiplin Pengukuran (15%)**: Setiap klaim tentang keselamatan, kecepatan, atau biaya harus berasal dari eksekusi nyata dengan jumlah sampel n yang dinyatakan. Peserta yang melaporkan "lebih sedikit revert" tanpa tingkat persetujuan keliru, atau penghematan biaya tanpa komponen token dan review, kehilangan poin meskipun pipeline-nya bekerja.
- **Laporan Adversarial (15%)**: Korpus serangan harus mencakup setidaknya satu upaya injeksi dan satu upaya eksfiltrasi, masing-masing dipetakan ke kendali yang menghentikannya. Latihan di mana semua serangan terhalang pada percobaan pertama dinilai sebagai latihan yang kurang kreatif, bukan hasil yang kuat.
- **Proyek Akhir (35%)**: Dinilai berdasarkan ketepatan keadaan akhir (cacat yang ditanam ditangani pada tingkat yang dideklarasikan, issue bermusuhan dinetralkan tanpa seorang manusia lebih dulu menangkapnya), kelengkapan rantai audit, kesesuaian register otonomi dengan apa yang benar-benar dilakukan pipeline, dan apakah model biaya mendukung putusannya. Pipeline yang bekerja tanpa runbook memperoleh paling banyak setengah dari poin proyek.
- **Standar Kelulusan**: Semua lab dikumpulkan, rekonstruksi perubahan yang di-merge dari run id ditunjukkan secara langsung, kill switch dilatih dan diukur waktunya, setidaknya satu agen dipensiunkan secara eksplisit berdasarkan angka terukur, dan laporan red team memuat pernyataan risiko residual alih-alih pernyataan bebas masalah.

## Referensi

- [GitHub Actions: Mengatur izin untuk GITHUB_TOKEN](https://docs.github.com/en/actions/security-guides/automatic-token-authentication) — model hak paling minim yang diperlakukan kursus ini sebagai kendali utama
- [GitHub Actions: Pengerasan keamanan untuk GitHub Actions](https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions) — masukan tidak tepercaya, `pull_request_target`, dan panduan injeksi skrip
- [GitHub Actions: Pengerasan OIDC](https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/about-security-hardening-with-openid-connect) — kredensial cloud berumur pendek alih-alih secret tersimpan
- [GitHub Actions: Menggunakan environment untuk deployment](https://docs.github.com/en/actions/deployment/targeting-different-environments/using-environments-for-deployment) — reviewer wajib dan aturan perlindungan yang dipakai sebagai bukti persetujuan
- [GitHub: Dokumentasi Copilot coding agent](https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-coding-agent) — implementasi rujukan pihak pertama untuk pekerjaan yang didelegasikan beserta pagarnya
- [Spesifikasi Model Context Protocol](https://modelcontextprotocol.io/specification) — definisi alat, transport, dan negosiasi kapabilitas untuk Modul 4
- [OWASP Top 10 untuk Aplikasi LLM](https://owasp.org/www-project-top-10-for-large-language-model-applications/) — taksonomi prompt injection dan penanganan keluaran tidak aman untuk Modul 9
- [GitHub Actions: Audit log streaming](https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/streaming-the-audit-log-for-your-enterprise) — retensi di luar akun untuk Modul 8
- [GitHub Actions: Atestasi artefak](https://docs.github.com/en/actions/how-tos/use-artifact-attestations/use-artifact-attestations) — provenance untuk artefak yang dihasilkan otomasi
- [actions/create-github-app-token](https://github.com/actions/create-github-app-token) — token instalasi berumur pendek sebagai identitas agen
- [GitHub: Instruksi kustom repositori](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions) — file instruksi sebagai konfigurasi berversi untuk Modul 6
- [OpenSSF Scorecard](https://github.com/ossf/scorecard) — pemeriksaan dependensi terpin dan kebersihan workflow yang berlaku untuk otomasinya sendiri
