---
title: "Panduan Alur Kerja Terjadwal dan Otomasi Berbasis Event di GitHub Actions"
description: "Rancang pipeline GitHub Actions berbasis cron dan event yang andal: menangani pergeseran jadwal, run yang terlewat, idempotensi, pengendalian tumpang tindih, dan dispatch antar-repositori di produksi."
category: "devops"
technology: "github-actions"
difficulty: "advanced"
type: "guide"
locale: "id"
---

# Panduan Alur Kerja Terjadwal dan Otomasi Berbasis Event di GitHub Actions

## Pendahuluan

Alur kerja berbasis waktu dan event gagal dengan cara yang berbeda dari pipeline build. Build yang rusak sangat berisik: pull request menjadi merah dan semua orang mengetahuinya dalam hitungan menit. Pekerjaan cron yang rusak justru senyap. Ia berhenti berjalan, atau berjalan empat jam terlambat, atau berjalan dua kali, dan tidak ada apa pun di repositori yang memberi sinyal bahwa rekonsiliasi malam tidak pernah dijalankan. Tim biasanya baru menyadarinya beberapa hari kemudian ketika laporan hilir, perpanjangan sertifikat, atau sinkronisasi data terlihat basi.

Panduan ini membahas rekayasa operasional di sekitar dua keluarga trigger: `schedule` (cron) dan trigger dispatch/event yang merangkai alur kerja satu sama lain. Tujuannya adalah otomasi yang bisa dipercaya tanpa harus diawasi — pekerjaan yang aman dijalankan ulang, tidak dapat saling menumpuk, mengumumkan ketidakhadirannya sendiri, dan dapat diuji sebelum mencapai branch default.

Permukaan trigger jauh lebih luas daripada yang biasa dipakai tim. Tabel berikut merangkum kegunaan nyata setiap titik masuk.

| Trigger | Titik asal | Paling cocok untuk |
| --- | --- | --- |
| `schedule` | Hanya branch default, waktu bersifat best-effort | Audit malam, perpanjangan sertifikat, pemanasan cache |
| `workflow_dispatch` | Semua branch, manual atau panggilan API dengan input | Menjalankan ulang, backfill, pekerjaan yang dipicu operator |
| `repository_dispatch` | Semua branch, melalui REST API dengan tipe event kustom | Fan-out dan rangkaian antar-repositori |
| `workflow_run` | Selesainya alur kerja lain | Pemrosesan lanjutan atas keluaran build |
| `workflow_call` | Dipanggil oleh alur kerja lain | Logika bersama di balik antarmuka yang stabil |
| `issue_comment`, `pull_request_target` | Aktivitas komentar dan PR | Perintah chat-ops, otomasi review |

Pertanyaan produksi bukanlah "trigger mana yang tersedia" melainkan "trigger mana yang menurun dengan baik ketika platform lambat, pekerjaan tumpang tindih, atau run diulang".

## Praktik Terbaik

### 1. Perlakukan `schedule` sebagai Best-Effort, Bukan sebagai Jam

GitHub menjalankan alur kerja terjadwal secara best-effort. Run dimasukkan ke antrean, bukan dijamin, dan saat beban tinggi dapat tertunda cukup lama. Dokumentasi menyatakan secara eksplisit bahwa event terjadwal dapat hilang selama periode beban tinggi, dan penundaan beberapa menit di sekitar awal jam adalah hal normal. Artinya cron tidak boleh menjadi satu-satunya mekanisme yang menjaga tenggat keras. Jika sertifikat kedaluwarsa pukul 03:00, jadwalkan perpanjangan beberapa hari lebih awal dan tambahkan detektor ketidakhadiran, bukan cron yang lebih ketat.

### 2. Patok Setiap Jadwal ke UTC dan Dokumentasikan Maksud Lokalnya

Ekspresi cron di GitHub Actions selalu UTC. Tidak ada bidang zona waktu pada `schedule`. Tim yang berpikir dalam waktu lokal sering merilis "laporan harian 08:00" yang sebenarnya berjalan pukul 01:00 waktu lokal, atau "pembersihan tengah malam" yang mendarat di tengah hari kerja. Selalu tulis ekspresi UTC beserta komentar yang menyatakan padanan waktu lokal yang dimaksud dan offset UTC yang berlaku saat itu — dan ingat bahwa daylight saving menggeser makna lokalnya dua kali setahun untuk lokalitas non-UTC.

### 3. Anggap Hanya Branch Default yang Menjalankan Jadwal

Alur kerja terjadwal dibaca dari branch default. Mendorong cron baru ke branch fitur tidak menghasilkan run dan tidak menghasilkan error, sehingga pengujian terasa seperti tidak terjadi apa-apa. Konsekuensi praktisnya: perubahan cron tidak dapat divalidasi di branch sama sekali, jadi harus melewati `workflow_dispatch` terlebih dahulu (lihat Langkah 9) atau di-merge secara sengaja dengan jendela observasi singkat sesudahnya.

### 4. Buat Setiap Pekerjaan Terjadwal Idempoten dan Dapat Dijalankan Ulang

Karena run dapat tertunda, hilang, diulang, atau dipicu ulang secara manual, setiap pekerjaan terjadwal bisa dieksekusi dua kali untuk jendela logis yang sama. Logika pekerjaan karena itu harus aman dijalankan dua kali: rekonsiliasi ke keadaan target alih-alih menerapkan penambahan, gunakan upsert alih-alih insert, periksa penanda yang sudah ada sebelum menulis penanda baru, dan kaitkan pekerjaan pada pengenal jendela yang deterministik (tanggal, watermark, commit SHA) sehingga run duplikat tidak menemukan sisa pekerjaan.

### 5. Kendalikan Tumpang Tindih dengan `concurrency`

Pekerjaan malam yang lambat ditambah retry ditambah dispatch manual adalah resep klasik bagi dua proses yang mengubah data yang sama. Grup `concurrency` per tugas logis menyerialkan run tersebut. Tentukan apakah run baru harus mengantre di belakang run yang sedang berjalan atau membatalkannya — pembatalan tepat untuk pekerjaan bergaya deploy di mana hanya keadaan terbaru yang penting, dan salah untuk rekonsiliasi data di mana setiap jendela harus selesai.

### 6. Deteksi Run yang Terlewat, Jangan Menunggu Kegagalan

Alur kerja terjadwal yang tidak pernah gagal tetapi juga tidak pernah berjalan lebih berbahaya daripada yang gagal dengan berisik. Lacak run sukses terakhir per alur kerja terjadwal dan beri peringatan ketika irama yang diharapkan terputus. Ini adalah otomasi paling bernilai dalam panduan ini, karena mengubah kesenyapan menjadi sinyal — dan berlaku untuk setiap alur kerja terjadwal di organisasi, termasuk yang ditambahkan kemudian.

### 7. Utamakan Event Dispatch Eksplisit daripada `workflow_run` untuk Rangkaian

`workflow_run` praktis tetapi mengikat alur kerja hilir pada nama file alur kerja hulu, terpicu pada setiap penyelesaian termasuk pembatalan, dan secara historis mengevaluasi file alur kerja branch default alih-alih versi PR — sumber masalah privilege dan version skew yang halus. Untuk rangkaian yang disengaja, panggilan `repository_dispatch` atau `workflow_dispatch` eksplisit di akhir pekerjaan penghasil lebih mudah dipahami: ia menyebut event target, membawa payload, dan dapat diulang secara independen.

### 8. Jaga File Trigger Tetap Kecil dan Delegasikan ke Reusable Workflow

File alur kerja yang memuat cron, cakupan permission, dan ratusan baris logika job sulit ditinjau dan lebih sulit diuji. Batasi file trigger pada schedule, permissions, concurrency, dan satu panggilan `uses:` ke reusable workflow, lalu letakkan logikanya di sana. Lapisan trigger kemudian menjadi permukaan kecil yang dapat diaudit dan dapat berubah secara independen dari internal job.

### 9. Beri Peringatan atas Ketidakhadiran, Bukan Hanya Kegagalan

Notifikasi kegagalan memberitahu Anda bahwa sebuah run mencoba dan gagal. Ia tidak mengatakan apa pun tentang alur kerja yang dinonaktifkan, cron yang diam-diam terhapus saat refactor, atau batas penagihan tingkat organisasi yang menghentikan semua run. Pasangkan setiap peringatan kegagalan dengan peringatan ketidakhadiran yang digerakkan oleh timestamp sukses terakhir, dan pisahkan kedua kanal agar tumpukan noise kegagalan tidak menutupi kesenyapan jadwal yang berhenti.

### 10. Uji Lapisan Trigger Terpisah dari Logika Job

Karena trigger cron itu sendiri tidak dapat berjalan di branch, ujilah dalam dua bagian: jalankan logika job secara lokal dengan `act`, lalu jalankan job yang sama melalui `workflow_dispatch` dengan input identik. Setelah itu yang belum teruji hanyalah ekspresi cron — satu baris yang dapat diverifikasi dengan membacanya, ditambah detektor ketidakhadiran yang akan menyadarinya jika salah.

## Langkah Implementasi

### Langkah 1: Inventarisasi Setiap Alur Kerja Terjadwal dan Berbasis Event

Mulai dari penghitungan. Branch default adalah sumber kebenaran untuk jadwal, jadi audit di sana dan catat cron, pemilik, serta irama setiap alur kerja.

```bash
git checkout main
grep -rn -A3 "schedule:" .github/workflows/ --include="*.yml" --include="*.yaml"
```

Daftarkan irama yang tersirat dan konsekuensi bisnisnya jika satu jendela terlewat. Apa pun yang ketidakhadirannya tidak akan disadari hari ini masuk ke daftar deteksi pada Langkah 6. Apa pun yang menduplikasi jadwal pekerjaan lain sebaiknya dipertimbangkan menjadi reusable workflow.

### Langkah 2: Normalisasi Ekspresi Cron dan Geser Menitnya

Tulis setiap jadwal dalam UTC dengan komentar eksplisit, dan geser pekerjaan menjauh dari menit nol. Awal jam adalah momen tersibuk bagi penjadwal, tepat ketika penundaan paling panjang.

```yaml
on:
  schedule:
    # 02:17 UTC setiap hari = 09:17 WIB (UTC+7) — rekonsiliasi malam
    - cron: "17 2 * * *"
    # 06:47 UTC tanggal 1 = 13:47 WIB tanggal 1 — ekspor tagihan bulanan
    - cron: "47 6 1 * *"
```

Dua catatan yang sering terlewat. Pertama, satu alur kerja boleh mendeklarasikan beberapa entri cron dan masing-masing menghasilkan run independen. Kedua, bentuk pendek seperti `@daily`, `@weekly`, dan `@monthly` tidak diterima di sini — gunakan bentuk POSIX lima bidang meskipun lebih panjang.

### Langkah 3: Tambahkan Concurrency, Timeout, dan Permissions

Kunci run sebelum menulis satu baris logika job. Concurrency mencegah tumpang tindih, `timeout-minutes` mencegah job yang macet menahan slot concurrency sampai platform merebutnya kembali, dan blok `permissions` minimal menjaga job terjadwal tidak mewarisi akses tulis yang tidak dibutuhkannya.

```yaml
name: Nightly Reconciliation

on:
  schedule:
    - cron: "17 2 * * *"
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: nightly-reconciliation
  cancel-in-progress: false

jobs:
  reconcile:
    runs-on: ubuntu-latest
    timeout-minutes: 45
    steps:
      - uses: actions/checkout@v4
      - name: Reconcile ledger
        run: ./scripts/reconcile.sh
```

Setel `cancel-in-progress: false` untuk pekerjaan apa pun yang mengubah data — Anda ingin run kedua menunggu, bukan mematikan run pertama di tengah jalan. Gunakan `true` hanya untuk pekerjaan di mana keadaan terbaru sepenuhnya menggantikan run lama, misalnya menyegarkan preview statis.

### Langkah 4: Buat Job Menjadi Idempoten

Idempotensi adalah yang membuat langkah sebelumnya aman. Rekonsiliasi ke keadaan target, dan turunkan jendela kerja secara deterministik agar run duplikat mengarah ke jendela yang sama dan mendapatinya sudah selesai.

```bash
WINDOW_START="${WINDOW_START:-$(date -u -d 'yesterday' +%Y-%m-%d)}"

if [ -f ".state/reconciled-${WINDOW_START}.done" ]; then
  echo "Window ${WINDOW_START} already reconciled — exiting cleanly."
  exit 0
fi

./scripts/reconcile.sh --window "${WINDOW_START}"
mkdir -p .state
touch ".state/reconciled-${WINDOW_START}.done"
```

Menimpa jendela melalui variabel lingkungan melakukan dua hal sekaligus: mendokumentasikan bahwa jendela adalah input, bukan "sekarang" yang di-hardcode, dan membuat backfill hanya soal menjalankan ulang `workflow_dispatch` dengan nilai berbeda. Simpan penanda di mana pun keadaan job berada — tabel basis data, key object store, atau file state yang di-commit — bukan di filesystem runner yang hilang bersama job.

### Langkah 5: Terbitkan Heartbeat dari Setiap Run

Setiap run yang sukses sebaiknya memancarkan catatan "saya selesai pada T untuk jendela W" yang dapat dibaca mesin. Job summary adalah tempat yang baik untuk tampilan manusia, dan penulisan status memberi detektor sesuatu untuk dibaca.

```yaml
      - name: Publish heartbeat
        if: success()
        run: |
          cat >> "$GITHUB_STEP_SUMMARY" <<EOF
          | Field | Value |
          | --- | --- |
          | Window | ${WINDOW_START} |
          | Completed | $(date -u +%FT%TZ) |
          | Run | ${{ github.run_id }} |
          EOF
          curl -fsS -X POST "$HEARTBEAT_URL" \
            -H "Content-Type: application/json" \
            -d "{\"job\":\"nightly-reconciliation\",\"window\":\"${WINDOW_START}\"}"
```

Heartbeat lebih penting daripada penampakannya: ia adalah input untuk Langkah 6, dan ia yang memungkinkan Anda menjawab "kapan ini terakhir benar-benar berhasil" tanpa membuka UI Actions dan menggulir.

### Langkah 6: Bangun Detektor Ketidakhadiran

Tambahkan satu alur kerja terjadwal yang tugasnya hanya memverifikasi bahwa yang lain masih hidup. Baca run sukses terakhir per alur kerja dari API dan buka issue ketika jaraknya melebihi irama yang diharapkan.

```yaml
name: Schedule Watchdog

on:
  schedule:
    - cron: "23 */6 * * *"
  workflow_dispatch:

permissions:
  actions: read
  issues: write

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - name: Verify last-success cadence
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          ./scripts/check-cadence.sh \
            --workflow nightly-reconciliation.yml --max-age-hours 30 \
            --workflow monthly-billing-export.yml --max-age-hours 780
```

Skrip pembantu membandingkan run sukses terbaru tiap alur kerja dengan usia maksimum yang diizinkan, lalu membuka atau memperbarui satu issue pelacak ketika irama terputus. Jaga agar peringatan terdeduplikasi — satu issue yang tetap terbuka selama job basi dan tertutup otomatis saat pulih — jika tidak, detektor berubah menjadi sumber noise lain yang tidak dibaca siapa pun.

### Langkah 7: Tambahkan Titik Masuk Dispatch Eksplisit

Beri setiap alur kerja terjadwal titik masuk manual dengan input untuk parameter yang dibutuhkan job. Inilah yang memungkinkan backfill dan gladi bersih tanpa menyunting cron.

```yaml
on:
  schedule:
    - cron: "17 2 * * *"
  workflow_dispatch:
    inputs:
      window:
        description: "UTC date to reconcile (YYYY-MM-DD)"
        required: false
        type: string
```

Picu dari CLI, yang juga menjadi cara otomasi antar-repositori memanggilnya:

```bash
gh workflow run nightly-reconciliation.yml -f window=2026-12-01
gh run list --workflow nightly-reconciliation.yml --limit 5
```

Perlakukan jalur dispatch sebagai antarmuka utama dan jadwal sebagai pembungkus kemudahan di atasnya. Job yang dirancang seperti ini dapat diuji, diaudit, dan di-backfill secara konstruktif.

### Langkah 8: Rangkai Otomasi Antar-Repositori dengan Token Terbatas

Ketika satu repositori harus memicu pekerjaan di repositori lain, gunakan `repository_dispatch` dengan token yang dibatasi hanya untuk repositori target itu. `GITHUB_TOKEN` bawaan tidak dapat melakukan dispatch ke repositori lain, jadi ini memerlukan token instalasi GitHub App atau personal access token fine-grained dengan `contents: write` hanya pada target.

```yaml
      - name: Notify downstream repository
        env:
          DISPATCH_TOKEN: ${{ secrets.DOWNSTREAM_DISPATCH_TOKEN }}
        run: |
          gh api repos/Reinvy/downstream-repo/dispatches \
            -f event_type=content-published \
            -f 'client_payload[commit]=${{ github.sha }}'
```

Di sisi penerima, dengarkan tipe event kustom tersebut dan validasi payload sebelum bertindak:

```yaml
on:
  repository_dispatch:
    types: [content-published]

jobs:
  ingest:
    runs-on: ubuntu-latest
    steps:
      - name: Validate payload
        env:
          COMMIT: ${{ github.event.client_payload.commit }}
        run: |
          [[ "$COMMIT" =~ ^[0-9a-f]{40}$ ]] || { echo "Bad payload"; exit 1; }
```

Payload `repository_dispatch` adalah input yang dikendalikan penyerang jika ada kontributor yang dapat menjangkau cakupan token. Validasi bentuknya, jangan pernah menyisipkannya langsung ke perintah shell, dan jaga token dispatch tetap sempit.

### Langkah 9: Gladi Bersih Seluruh Rangkaian Sebelum Rilis

Jalankan logika job secara lokal, lalu jalankan job yang sama melalui dispatch, kemudian merge dan amati. `act` dapat mengeksekusi alur kerja dengan event `schedule` sehingga logika job teruji tanpa menunggu penjadwal:

```bash
act schedule -W .github/workflows/nightly-reconciliation.yml \
  --env WINDOW_START=2026-12-01
```

`act` menyimulasikan event, bukan penjadwal — ia tidak akan memberi tahu apakah ekspresi cron benar atau apakah platform akan menghilangkan run saat beban tinggi. Itulah fungsi Langkah 6. Setelah me-merge perubahan cron, amati dua siklus alami pertama sebelum menganggap migrasi selesai; siklus kedua yang membuktikan pengaman concurrency berperilaku pada tumpang tindih nyata, bukan tumpang tindih hasil latihan.

## Kesimpulan

Otomasi terjadwal yang andal dibangun dari sekumpulan kebiasaan kecil, bukan satu konfigurasi tunggal. Tulis cron dalam UTC dengan komentar offset, jaga file trigger tetap tipis, serialkan run yang tumpang tindih dengan concurrency, buat pekerjaan idempoten dan digerakkan jendela, sediakan jalur dispatch untuk backfill, dan selalu tambahkan alur kerja yang menyadari kesenyapan. Hasilnya adalah otomasi yang mode kegagalannya berupa tiket — bukan laporan basi yang ditemukan seminggu kemudian oleh orang lain.
