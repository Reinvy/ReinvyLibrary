---
title: "Silabus Keamanan Supply Chain dan Provenance Image Docker"
description: "Silabus lanjutan 10 modul tentang mengamankan image container secara menyeluruh: identitas image lewat digest, pembuatan dan konsumsi SBOM, triase kerentanan tanpa alert fatigue, signing Sigstore, provenance SLSA, build yang diperketat dengan build secret, kontrol registry, verifikasi admission, dan respons insiden."
category: "devops"
technology: "docker"
difficulty: "advanced"
type: "syllabus"
locale: "id"
---

# Silabus Keamanan Supply Chain dan Provenance Image Docker

## Ringkasan

Sebagian besar tim mengamankan container saat runtime: mereka mencabut capability, menjalankan sebagai non-root, dan memasang profil seccomp. Jauh lebih sedikit yang mampu menjawab pertanyaan yang lebih sulit saat diminta — image mana yang sedang berjalan di produksi sekarang, siapa yang membangunnya, dari commit mana, dan apa isinya. Di celah itulah insiden supply chain terjadi. Image bukan satu artefak tunggal yang Anda percayai; ia adalah manifest, sebuah config, dan tumpukan layer yang dirakit oleh sistem build dari base image, registry paket, kode sumber, dan secret. Setiap input tersebut adalah peluang untuk mengirim sesuatu yang tidak Anda maksudkan.

Silabus ini adalah kurikulum lanjutan 10 modul untuk platform engineer, DevSecOps engineer, dan backend engineer senior yang bertanggung jawab atas jalur dari kode sumber hingga container berjalan. Materi ini memperlakukan keamanan supply chain sebagai disiplin rekayasa yang dibangun di atas empat artefak: identitas yang tidak dapat berubah (digest), daftar bahan penyusun (SBOM), bukti kriptografis tentang asal (signature), dan bukti bagaimana image dibangun (provenance). Semua hal lain — scanning, kebijakan, admission control, respons insiden — adalah mesin yang dibangun di atas keempat hal tersebut.

Kursus ini sengaja dibuat build-first. Modul 1 sampai 4 membangun identitas dan visibilitas: apa isi sebenarnya sebuah image, mengapa tag menipu, dan bagaimana menghasilkan SBOM yang bisa ditindaklanjuti. Modul 5 sampai 7 membahas lapisan kepercayaan: signing Sigstore, provenance SLSA, dan penguatan pipeline build agar kunci penanda tangan tidak menandatangani keluaran yang sudah dikompromikan. Modul 8 dan 9 bergerak ke luar menuju registry dan admission control sebagai titik penegakan. Modul 10 membahas bagian yang dilewati banyak kurikulum: apa yang harus dilakukan ketika jawabannya buruk — image yang tercemar, CVE kritis di layer dasar, atau artefak yang tidak dapat diverifikasi di produksi.

Ini bukan pengulangan silabus containerization tingkat dasar, silabus platform engineering, atau silabus performance engineering. Ketiganya membahas apa itu container, cara mengoperasikannya, dan cara membuatnya cepat. Silabus ini mengasumsikan Anda sudah bisa membangun dan menjalankan image, dan sepenuhnya berfokus pada kepercayaan: membuktikan apa yang Anda bangun, membuktikan siapa yang membangunnya, dan menegakkan bukti tersebut sebelum apa pun di-deploy.

## Kurikulum

### Modul 1: Model Ancaman Supply Chain Container
- **Apa Sebenarnya Sebuah Image**
  - Manifest, config blob, dan digest layer; mengapa image ID bukan identitas yang bisa dipin antar-registry
  - Input sebuah build: base image, registry package manager, commit sumber, build argument, build secret, dan CI runner itu sendiri
- **Di Mana Supply Chain Rusak**
  - Base image upstream yang dikompromikan dan paket typosquatting; dependency confusion dan substitusi registry
  - Eksfiltrasi saat build melalui layer cache, build argument yang terlihat di `docker history`, dan secret yang ikut terpanggang di layer
  - Kompromi registry, tag yang bisa berubah, dan kelas insiden "tag sama, image berbeda"
- **Empat Artefak Kepercayaan**
  - Referensi immutable, daftar bahan penyusun, signature, dan provenance — apa yang dibuktikan masing-masing dan apa yang tidak
  - Memetakan kontrol ke pelaku ancaman: pemindai oportunistik, maintainer berniat jahat, dan penyerang bertarget
- **Lab**: Buat threat model untuk satu image yang tim Anda kirim, daftar setiap input build-nya, dan tandai artefak mana yang saat ini menutupi masing-masing input

### Modul 2: Identitas Image dan Referensi Immutable
- **Tag versus Digest**
  - Mengapa tag adalah pointer yang bisa berubah dan digest adalah identitas berbasis konten
  - Manifest list multi-arsitektur: digest mana yang dipin, dan perbedaan antara digest index dengan digest manifest per platform
- **Pinning dalam Praktik**
  - Mereferensikan `image@sha256:...` di Compose, manifest Kubernetes, dan konfigurasi CI
  - Pinning digest untuk base image di Dockerfile tanpa kehilangan kemampuan rebuild
- **Mendeteksi dan Mencegah Tag Berpindah**
  - Pengaturan immutability tag di sisi registry dan efeknya pada alur rilis
  - Deteksi drift runtime: membandingkan digest yang benar-benar berjalan dengan digest yang dicatat saat deploy
- **Lab**: Pin sebuah image lewat digest di Compose dan manifest Kubernetes, pindahkan tag di upstream, lalu tunjukkan deployment yang dipin tidak terpengaruh

### Modul 3: SBOM — Menghasilkan Daftar Bahan yang Bisa Dipakai
- **Format dan Perbedaannya**
  - SPDX versus CycloneDX: struktur, ekosistem tooling, dan format yang diminta pemindai Anda
  - Paket OS versus dependensi tingkat bahasa versus binari vendored dan statically linked
- **Menghasilkan SBOM untuk Image**
  - Keluaran attestation BuildKit, `syft`, dan SBOM dari pemindai; menyimpannya sebagai OCI referrer di samping image
  - SBOM per layer versus per image, dan mengapa atribusi tingkat artefak penting saat triase
- **Di Mana SBOM Gagal**
  - Entri yang hilang untuk binari hasil kompilasi statis, dependensi vendored, dan paket yang dipasang dari sumber
  - Masalah "SBOM ada tapi tidak ada yang membacanya": membuat berkasnya bisa diquery dan tersambung ke inventaris Anda
- **Lab**: Hasilkan SBOM untuk image multi-stage, rekonsiliasi dengan audit dependensi manual, dan dokumentasikan setiap selisih

### Modul 4: Manajemen Kerentanan Tanpa Alert Fatigue
- **Realitas Pemindai**
  - Bagaimana pemindai berbeda dalam sumber basis data, logika pencocokan, dan penetapan severity untuk image yang sama
  - Trivy, Grype, dan Docker Scout dibandingkan; mengapa dua alat berbeda pendapat dan cara memilih satu sumber kebenaran
- **Triase yang Berskala**
  - Severity, exploitability, dan reachability; kapan CVE kritis di paket yang tidak dipakai benar-benar tidak mendesak
  - Pernyataan VEX sebagai cara terbaca-mesin untuk mencatat "tidak terdampak, ini alasannya"
  - Tingkat SLA perbaikan berdasarkan severity dan eksposur, serta proses pengecualian dengan pemilik dan tanggal kedaluwarsa
- **Siklus Hidup Base Image**
  - Base image distroless, slim, dan full: trade-off antara permukaan serangan dan risiko operasional
  - Kadensi rebuild dan bot pembaruan base image otomatis; mengapa rebuild mengalahkan patch pada container yang sedang berjalan
- **Lab**: Jalankan dua pemindai pada image yang sama, rekonsiliasi perbedaannya, dan buat keputusan triase untuk setiap temuan di atas ambang severity Anda

### Modul 5: Signing dan Verifikasi dengan Sigstore
- **Model Signing**
  - Signing berbasis kunci dengan `cosign` dan masalah pengelolaan kunci yang ditimbulkannya
  - Keyless signing dengan identitas OIDC, sertifikat Fulcio, dan transparency log Rekor
- **Apa yang Sebenarnya Anda Tandatangani**
  - Menandatangani digest image, menandatangani SBOM, menandatangani attestation; mengapa signature atas tag yang bisa berubah tidak bernilai
  - Penemuan signature: OCI 1.1 referrer versus konvensi tag lama `sha256-....sig`
- **Verifikasi sebagai Gerbang**
  - `cosign verify` dengan batasan identitas dan issuer, bukan sekadar "apakah sudah ditandatangani"
  - Trust root: identitas siapa yang boleh menandatangani apa, dan bagaimana kebijakan itu ditinjau
- **Lab**: Tandatangani image secara keyless dari workflow CI, verifikasi secara lokal dengan batasan identitas, lalu coba verifikasi dengan identitas tidak berwenang dan pastikan ditolak

### Modul 6: Provenance dan SLSA untuk Build
- **Model SLSA**
  - Level build dan apa yang dijamin masing-masing tentang platform build, input, dan isolasi antar-keduanya
  - Mengapa provenance menjawab "bagaimana ini dibangun" sementara signature hanya menjawab "siapa yang mengklaimnya"
- **Menghasilkan Provenance**
  - Mode provenance BuildKit, format attestation in-toto, dan melampirkan provenance ke image di registry
  - Apa yang harus ada dalam catatan: repositori sumber, commit, parameter build, identitas builder, dan digest material
- **Mengonsumsi Provenance**
  - Memverifikasi provenance sebelum deploy dan memeriksa bahwa commit sumber yang tercatat cocok dengan tag rilis Anda
  - Build hermetik versus non-hermetik; kesenjangan reproducibility dan cara mendeskripsikannya secara jujur
- **Lab**: Publikasikan image dengan provenance maksimum, ekstrak attestation-nya, dan tulis pemeriksaan verifikasi yang gagal ketika commit tercatat tidak cocok dengan rilis yang di-deploy

### Modul 7: Memperketat Pipeline Build
- **Secret dan Input Build**
  - Build argument versus build secret; memakai secret mount agar kredensial tidak pernah masuk ke layer
  - Memverifikasi dengan `docker history` dan inspeksi layer bahwa tidak ada secret yang tertangkap
- **Higiene Dockerfile sebagai Pengurangan Permukaan Serangan**
  - Build multi-stage, pengguna non-root, digest base image yang dipin, dan hanya menyalin yang dibutuhkan
  - Disiplin `.dockerignore`: menjaga metadata version control, kredensial lokal, dan fixture pengujian keluar dari context
- **Kebijakan di Pipeline**
  - Linting Dockerfile dengan hadolint dan pemeriksaan kebijakan saat build yang menggagalkan build, bukan sekadar memperingatkan
  - Mengisolasi CI runner dari pull request yang tidak tepercaya; mengapa PR dari fork tidak boleh menerima kewenangan signing
- **Lab**: Hapus build argument yang bocor dari sebuah pipeline, ganti dengan secret mount, dan tambahkan pemeriksaan kebijakan yang menggagalkan build untuk menangkap kesalahan semula

### Modul 8: Kontrol Registry dan Distribusi
- **Registry sebagai Titik Kebijakan**
  - Registry privat, kontrol akses per repositori, dan jalur pull terautentikasi untuk cluster
  - Pull-through cache dan mirror: kenyamanan sekaligus pertanyaan kepercayaan yang diperkenalkannya
- **Tata Kelola Konten**
  - Immutability tag, kebijakan retensi dan garbage collection, serta mencegah image rentan yang terlantar tetap tinggal
  - Menyimpan SBOM dan attestation di samping image, dan mempertahankannya selama image itu ada
- **Merespons Image yang Tercemar**
  - Sinyal deteksi: digest tak terduga, ketidakcocokan provenance, signature tidak ada atau dari identitas tak terduga
  - Karantina, pencabutan, dan notifikasi konsumen; mengapa menghapus tag bukan sebuah respons
- **Lab**: Konfigurasikan immutability tag pada sebuah repositori, simulasikan push tidak berwenang, dan dokumentasikan langkah deteksi serta karantina

### Modul 9: Admission Control dan Penegakan Runtime
- **Verifikasi di Sisi Cluster**
  - Kebijakan admission yang memverifikasi signature, provenance, dan keberadaan SBOM sebelum pod dibuat
  - Kyverno `verifyImages`, Sigstore policy-controller, dan Gatekeeper dengan data eksternal
  - Mode kegagalan: registry tidak tersedia, sertifikat kedaluwarsa, dan trade-off ketersediaan pada kebijakan fail-closed
- **Sisi Runtime**
  - Root filesystem read-only, penegakan non-root, capability yang dicabut, dan profil seccomp sebagai pertahanan berlapis
  - Deteksi drift image pada beban kerja yang berjalan dan alert untuk container yang digest-nya berbeda dari kumpulan yang disetujui
- **Menutup Celah**
  - Mengapa admission control tidak mencakup `docker run` di laptop engineer, dan bagaimana verifikasi lokal terstandar seharusnya
  - Kebijakan signing dan verifikasi untuk image tooling internal, bukan hanya layanan produksi
- **Lab**: Tulis kebijakan admission yang menolak image tanpa signature, deploy image bertanda tangan dengan sukses, lalu coba image tanpa signature dan tangkap jalur penolakannya

### Modul 10: Respons Insiden, Reproducibility, dan Tata Kelola Program
- **Forensik pada Image**
  - Merekonstruksi riwayat build dari provenance, attestation, dan entri transparency log
  - Membedakan "kami membangun ini dari commit yang salah" dengan "orang lain membangun ini"
- **Rebuild dan Rollback**
  - Rebuild bit-for-bit versus setara-secara-rebuild; mengetahui klaim mana yang benar-benar bisa Anda buat
  - Rollback ke digest yang diketahui baik dengan bukti, bukan ke tag yang diingat
- **Desain Program**
  - Kepemilikan base image dan template build, kadensi tinjauan kebijakan signing, dan higiene pengecualian
  - Metrik yang mencerminkan pengurangan risiko: persentase image ter-deploy dengan provenance terverifikasi, median waktu perbaikan, dan jumlah image tanpa signature
- **Lab**: Jalankan tabletop incident pada base image yang dikompromikan, dari deteksi hingga rebuild, re-signing, redeploy, dan catatan postmortem

## Proyek Akhir

Peserta membangun supply chain lengkap yang dapat diverifikasi untuk aplikasi multi-layanan kecil dan membuktikan bahwa rantai itu bekerja dalam kondisi adversarial. Keluarannya adalah pipeline plus paket bukti tertulis:

- Build yang diperketat yang mem-pin setiap base image lewat digest, memakai secret mount untuk kredensial, dan tidak menghasilkan secret bocor di layer mana pun
- SBOM yang dihasilkan per image dan disimpan sebagai lampiran registry, dengan rekonsiliasi terdokumentasi terhadap audit dependensi manual
- Workflow signing keyless yang dibatasi hanya untuk identitas workflow rilis, dengan pull request dari fork secara eksplisit ditolak kewenangan signing-nya
- Provenance pada detail maksimum yang dilampirkan ke setiap image yang dipublikasikan, plus langkah verifikasi yang membandingkan commit sumber tercatat dengan tag rilis
- Kebijakan admission di cluster uji yang menolak image tanpa signature atau yang tidak dapat diverifikasi, dengan bukti jalur diterima maupun ditolak
- Runbook insiden yang mencakup base image tercemar: sinyal deteksi, langkah karantina, prosedur rebuild dan re-signing, serta notifikasi konsumen yang dipicunya

Paket bukti harus memuat keluaran perintah verifikasi yang sebenarnya. Klaim bahwa sebuah image sudah ditandatangani, tanpa bukti verifikasi sukses dan bukti verifikasi gagal yang tertangkap, dianggap belum terbukti.

## Kriteria Penilaian

- **Lab (35%)**: Latihan hands-on mingguan, dinilai dari apakah kontrolnya benar-benar bekerja (dibuktikan dengan perintah dan keluarannya), bukan dari ada-tidaknya konfigurasi di sebuah berkas.
- **Tinjauan Kebijakan (20%)**: Dua tinjauan di mana peserta mempresentasikan kebijakan signing atau admission dan mempertahankan mode kegagalannya, termasuk apa yang terjadi ketika registry atau transparency log tidak tersedia.
- **Proyek Akhir (35%)**: Pipeline dan paket bukti, dinilai dari cakupan pinning digest, akurasi SBOM, penargetan cakupan signature, verifikasi provenance, penegakan admission, dan realisme runbook insiden.
- **Bonus (maksimal 10%)**: Menyumbangkan skrip verifikasi, kebijakan admission, atau otomasi rebuild base image yang bisa diadopsi tim lain tanpa modifikasi.

## Referensi

- [SLSA: Supply-chain Levels for Software Artifacts](https://slsa.dev/spec/v1.0/)
- [Dokumentasi Sigstore](https://docs.sigstore.dev/)
- [cosign: Menandatangani Container dan Blob](https://docs.sigstore.dev/cosign/signing/overview/)
- [Docker Docs: Build Attestation dan SBOM](https://docs.docker.com/build/attestations/)
- [Docker Docs: Build Secret](https://docs.docker.com/build/building/secrets/)
- [Dokumentasi Docker Scout](https://docs.docker.com/scout/)
- [Anchore Syft: Pembuatan SBOM](https://github.com/anchore/syft)
- [Spesifikasi CycloneDX](https://cyclonedx.org/specification/overview/)
- [Spesifikasi SPDX](https://spdx.github.io/spdx-spec/)
- [Kerangka Attestation in-toto](https://github.com/in-toto/attestation)
- [Kyverno: Verifikasi Image](https://kyverno.io/docs/writing-policies/verify-images/)
- [NIST SP 800-190: Panduan Keamanan Container Aplikasi](https://csrc.nist.gov/pubs/sp/800/190/final)
