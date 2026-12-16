---
title: "Lingkungan Pengembangan Reproduksibel dengan Docker dan Dev Containers"
description: "Jadikan repositori sebagai lingkungan pengembangannya sendiri: tulis devcontainer.json dengan image, Dockerfile, atau tumpukan Compose, tambahkan fitur dan hook siklus hidup, simpan cache tanpa mencemari workspace, dan verifikasi lingkungan di CI."
category: "devops"
technology: "docker"
difficulty: "intermediate"
type: "tutorial"
locale: "id"
---

# Lingkungan Pengembangan Reproduksibel dengan Docker dan Dev Containers

## Ringkasan

Tutorial ini menunjukkan cara membuat repositori bertanggung jawab atas lingkungan pengembangannya sendiri menggunakan Docker dan spesifikasi Development Containers. Anda akan menulis `devcontainer.json` yang dapat tetap berbasis image, beralih ke Dockerfile kustom, atau bergabung dengan tumpukan Compose multi-layanan, menambahkan perkakas melalui fitur container, menjalankan perintah siklus hidup yang idempoten, dan menjaga cache paket tetap cepat dengan volume bernama. Anda akan menyelesaikan alur kerja CLI `devcontainer`, jalur GitHub Codespaces, serta job CI yang membangun lingkungan dan menjalankan smoke test di dalamnya.

## Target Audiens

- Pengembang aplikasi yang lelah dengan onboarding "works on my machine" dan menginginkan repositori yang terbuka langsung di dalam toolchain yang siap pakai.
- Engineer platform dan developer experience yang menstandarkan lingkungan lokal lintas tim dan sistem operasi.
- Pengembang tingkat menengah yang sudah menjalankan container dan menginginkan panduan praktis serta tegas tentang spesifikasi Development Containers.

## Prasyarat

- Docker Engine 24+ atau Docker Desktop, dengan daemon dapat dijangkau dari shell (`docker info` berhasil).
- Repositori Git berisi proyek Node.js atau TypeScript kecil, atau contoh yang nyaman untuk Anda adaptasi.
- Visual Studio Code dengan ekstensi Dev Containers, atau CLI mandiri yang dipasang dengan `npm install -g @devcontainers/cli` (Node.js 20+).
- Pemahaman dasar tentang Dockerfile, volume bernama, bind mount, dan definisi layanan Docker Compose.
- Opsional: akun GitHub dengan akses Codespaces untuk mencoba varian hosting.

## Tujuan Pembelajaran

Setelah menyelesaikan tutorial ini, Anda akan mampu:

- Menjelaskan apa itu dev container — dan bedanya dengan image produksi maupun file Compose yang hanya menjalankan layanan.
- Menulis `devcontainer.json` yang valid menggunakan image, build Dockerfile, dan penyiapan berbasis Compose.
- Menambahkan perkakas dengan fitur terkurasi alih-alih memelihara Dockerfile tulisan tangan yang panjang.
- Menggunakan hook siklus hidup dengan benar, menjaganya tetap idempoten dan cepat di setiap start container.
- Menjauhkan `node_modules` dan cache build dari bind mount yang lambat dengan volume bernama.
- Menjalankan lingkungan tanpa editor melalui CLI `devcontainer` dan membuktikannya berjalan di GitHub Actions.
- Menerapkan batas keamanan yang jelas untuk socket host, perintah siklus hidup, dan fitur pihak ketiga.

## Konteks dan Motivasi

Rekan baru meng-clone repositori lalu menghabiskan hari pertamanya memasang versi Node yang "benar", klien basis data, formatter, CLI yang terlupa di README, dan paket global yang bentrok dengan proyek lain. Semuanya berjalan di laptop orang yang terakhir menyiapkan proyek tahun lalu, dan tidak ada yang berjalan sama di mesin Windows, di CI, atau di lingkungan pratinjau hosting. Perbaikan yang biasa dilakukan — dokumen instalasi panjang — menjadi basi pada hari dokumen itu ditulis.

Dev container mengambil pendekatan berbeda: repositori mendeklarasikan lingkungan pengembangannya sebagai kode. Saat Anda membuka repositori, editor atau CLI menjalankan container Docker dari deklarasi tersebut, me-mount workspace ke dalamnya, memasang ekstensi editor yang dideklarasikan, dan memberikan terminal di dalam container. Lingkungan menjadi dapat ditinjau di pull request, reproduksibel di setiap laptop, dan dipakai bersama oleh editor, Codespaces, serta smoke test CI yang hanya-baca.

## Konten Inti

### Apa sebenarnya dev container

Dev container adalah container Docker yang tugasnya menghosting workspace dan perkakas pengembang. Ia didefinisikan oleh `.devcontainer/devcontainer.json` dan dapat merujuk image siap pakai, membangun dari Dockerfile, atau bergabung dengan sekumpulan layanan Compose. Container ini bukan artefak produksi: ia biasanya membawa compiler, linter, package manager, dan debugger yang tidak boleh disertakan di produksi.

Tiga bagian yang bergerak membuat pengalaman ini bekerja:

- **Container** menyediakan filesystem, pengguna, dan toolchain. Workspace di-bind-mount dari host sehingga perubahan kode bertahan saat container dibangun ulang.
- **Klien editor** (VS Code, IDE JetBrains, atau klien web seperti GitHub Codespaces) terhubung ke proses server yang berjalan di dalam container dan memasang ekstensi di sana alih-alih di host.
- **Spesifikasi** mendefinisikan properti `devcontainer.json`, variabel, dan urutan siklus hidup agar berbagai perkakas berperilaku konsisten.

### Anatomi devcontainer.json

File ini berada di `.devcontainer/devcontainer.json`. Properti yang paling sering dipakai terbagi menjadi empat kelompok.

**Sumber lingkungan**

- `image` — image dasar siap pakai, biasanya dari registry pribadi atau tim, atau dari namespace devcontainers milik Microsoft.
- `build.dockerfile` dan `build.context` — membangun secara lokal dari Dockerfile di dalam repositori.
- `dockerComposeFile`, `service`, `runServices`, dan `workspaceFolder` — bergabung dengan tumpukan Compose yang ada dan memilih layanan mana yang menjadi host pengembangan.
- `features` — pemasang perkakas berpaket OCI yang dilapisi di atas image dasar terpilih.

**Identitas dan mount**

- `remoteUser` dan `containerUser` — pengguna yang menjalankan terminal serta perintah siklus hidup Anda.
- `workspaceFolder` — lokasi repositori muncul di dalam container.
- `mounts` — volume tambahan, termasuk volume bernama untuk cache dan socket.
- `updateRemoteUserUID` — menyelaraskan UID pengguna container dengan pengguna host di Linux agar file hasil bind mount tetap dapat ditulis.

**Perkakas dan port**

- `customizations.vscode.extensions` dan `customizations.vscode.settings` — ekstensi dan setelan yang dipasang di container, bukan di host Anda.
- `forwardPorts` dan `portsAttributes` — port yang diteruskan klien dari container ke browser Anda, lengkap dengan label dan perilaku penerusan otomatis.
- `remoteEnv` dan `containerEnv` — variabel lingkungan untuk server atau untuk seluruh container.

**Siklus hidup**

- `initializeCommand` — berjalan di host sebelum container ada.
- `onCreateCommand`, `updateContentCommand`, dan `postCreateCommand` — pekerjaan saat pembuatan; yang terakhir berjalan sekali setelah container dibuat.
- `postStartCommand` — berjalan setiap kali container dinyalakan.
- `postAttachCommand` — berjalan saat sebuah perkakas terhubung ke container.

### Memilih image, Dockerfile, atau Compose

Mulailah dengan opsi paling ringan yang sesuai. Tim yang hanya membutuhkan Node.js dapat menggunakan image dasar dev container resmi beserta fitur, tanpa Dockerfile sama sekali. Ketika proyek membutuhkan paket sistem yang tidak disediakan fitur mana pun, beralihlah ke Dockerfile yang mewarisi image dasar dev container yang sama dan memasang paket-paket tersebut.

Pilih Compose hanya jika pengembang memerlukan layanan saudara berjalan bersama workspace, seperti basis data, cache, antrean, atau API tiruan. Dalam mode itu dev container adalah salah satu layanan dalam tumpukan; layanan lain menyala otomatis saat `runServices` menyertakannya. File Compose harus menjaga layanan dev tetap hidup dengan perintah berjalan lama seperti `sleep infinity`, dan harus me-mount repositori ke `workspaceFolder`.

### Fitur alih-alih Dockerfile tulisan tangan

Fitur adalah artefak OCI yang dipublikasikan dari registry seperti `ghcr.io/devcontainers/features`. Sebuah fitur tahu cara memasang GitHub CLI, Node.js, Python, Docker-in-Docker, AWS CLI, dan puluhan perkakas lain di atas image dasar yang didukung. Menambahkannya cukup satu entri JSON dan satu tag versi; implementasinya dibagi dan dipelihara di tempat lain.

Dua aturan menjaga fitur tetap aman dan reproduksibel. Kunci versi mayor dan, untuk lingkungan kritis, kunci digest persisnya alih-alih mengandalkan referensi tanpa versi. Kedua, utamakan namespace resmi dan tinjau fitur pihak ketiga sebelum dipakai — fitur adalah kode yang dapat dieksekusi saat image build.

### Hook siklus hidup dan idempotensi

Perintah siklus hidup adalah pembeda antara container yang menyala bersih dan container yang gagal separuh waktu. Perlakukan sebagai tiga kategori:

1. **Penyiapan proyek sekali jalan** masuk ke `postCreateCommand`: pasang dependensi, hasilkan kode, salin contoh file environment bila belum ada.
2. **Pekerjaan per-start** masuk ke `postStartCommand`: jalankan migrasi cepat, buat ulang sertifikat lokal, pastikan tunnel lokal menyala. Perintah ini berjalan setiap kali, jadi harus tahan dijalankan dua kali berturut-turut.
3. **Persiapan sisi host** masuk ke `initializeCommand`, yang berjalan di mesin Anda sebelum Docker dinyalakan. Jaga agar bebas dari tindakan merusak dan rahasia; ia dieksekusi di host, bukan di container.

Jaga `postCreateCommand` tetap cepat dan non-interaktif. Ia berjalan sebagai `remoteUser` di dalam folder workspace, dan exit non-nol membatalkan pembuatan lingkungan di sebagian besar klien, jadi tulis skrip dengan `set -euo pipefail` dan hindari prompt.

### Persistensi: cache, node_modules, dan bind mount

Bind mount menyinkronkan repositori dari host, ideal untuk file sumber tetapi lambat untuk direktori berisi ribuan file kecil. Memasang dependensi di dalam `node_modules` yang di-bind-mount juga menimbulkan masalah kepemilikan antara pengguna host dan pengguna container.

Perbaikan standarnya adalah volume bernama yang di-mount menimpa direktori dependensi. Docker menginisialisasi volume bernama kosong dari isi image di path tersebut, dan setelahnya host maupun container terhindar dari biaya sinkronisasi. Tempatkan cache package manager di volume bernama juga. Di Docker Desktop untuk macOS dan Windows, sinkronisasi file melalui bind mount adalah sumber terbesar lambatnya `npm install` atau `composer install`, jadi memindahkan `node_modules` ke volume sering menjadi optimasi pertama yang dilakukan.

### Pengguna, izin, dan pemetaan UID

Image dasar dev container modern menyertakan pengguna non-root bernama `node` atau `vscode` dengan UID 1000. Atur `remoteUser` ke pengguna itu agar perkakas tidak menulis file milik root ke workspace Anda. Di Linux, bawaan `updateRemoteUserUID: true` membuat ulang pengguna di dalam container dengan UID host Anda, yang mencegah error izin pada file bind mount. Di macOS dan Windows pemetaan UID host berperilaku berbeda karena Docker Desktop memediasi filesystem, jadi jangan menuliskan asumsi UID 1000 secara kaku di skrip.

### Port, penerusan, dan layanan

`forwardPorts` memberi tahu klien port container mana yang diekspos ke host. Mendeklarasikan `portsAttributes` dengan label dan pengaturan `onAutoForward` membuat pengalaman dapat diprediksi bagi rekan tim: aplikasi di port 3000 mendapat nama, port basis data dapat diatur untuk memberi notifikasi alih-alih terbuka otomatis, dan port debug dapat diatur untuk diabaikan. Layanan yang mendengarkan di `127.0.0.1` di dalam container tidak dapat dijangkau melalui penerusan; ikat ke `0.0.0.0` di container atau gunakan penerusan sisi klien untuk port tersebut.

Ketika tumpukan berbasis Compose, container lain dapat dijangkau berdasarkan nama layanan melalui jaringan Compose. Dari dev container, basis data adalah `db:5432`, bukan `localhost:5432`. Dari browser host Anda, port yang diteruskan adalah `localhost:3000`; nomor port yang sama dapat berarti hal berbeda tergantung dari mana klien berjalan.

### CLI Dev Containers dan GitHub Codespaces

CLI `devcontainer` mengekspos spesifikasi yang sama tanpa editor:

- `devcontainer up --workspace-folder .` membangun dan menyalakan lingkungan.
- `devcontainer exec --workspace-folder . bash` masuk ke shell.
- `devcontainer build --workspace-folder . --image-name registry.example.com/app-dev:1.4.0` menghasilkan image yang dapat digunakan ulang.
- `devcontainer read-configuration --workspace-folder .` mencetak konfigurasi hasil resolusi, berharga saat men-debug substitusi variabel.

GitHub Codespaces membaca direktori `.devcontainer` yang sama. Repositori dengan dev container dapat dibuka di browser, dan Codespaces dapat melakukan prebuild lingkungan sebelum pengembang memintanya. Prebuild menjalankan siklus hidup pembuatan selama image build, yang merupakan alasan lain `postCreateCommand` harus deterministik. Pengaturan khusus Codespaces seperti petunjuk ukuran mesin berada di `hostRequirements`, sementara rahasia disimpan di secret Codespaces atau repositori, bukan di dalam image.

### Batas keamanan yang harus dihormati

Tiga batas penting saat repositori membawa kode lingkungan yang dapat dieksekusi.

- **`initializeCommand` berjalan di host Anda.** Membuka repositori tak tepercaya di dev container dapat menjalankan perintah host sebelum isolasi container apa pun ada. Tinjau file ini sebelum memercayai repositori, dan jauhkan rahasia dari hook ini.
- **Socket Docker yang di-mount setara root.** Fitur seperti `docker-outside-of-docker` me-mount `/var/run/docker.sock`; proses di dalam container dapat mengendalikan daemon host. Gunakan hanya di repositori yang Anda percaya, dan utamakan `docker-in-docker` atau builder khusus saat isolasi penting.
- **Jangan ada rahasia di lapisan image.** Apa pun yang disalin ke image dapat dipulihkan. Teruskan token melalui variabel lingkungan, secret Codespaces, atau referensi `remoteEnv` ke variabel host saat runtime.

### Menguji lingkungan di CI

Lingkungan yang hanya berjalan di laptop satu pengembang adalah beban. Tambahkan job CI yang berjalan saat `.devcontainer` berubah dan membuktikan tiga hal: image terbangun dari awal, skrip siklus hidup berhasil, dan perintah smoke lolos di dalam container. Karena CLI adalah paket npm biasa dan runner GitHub-hosted menyertakan Docker, job ini tidak membutuhkan infrastruktur khusus. Cache lapisan Docker antar eksekusi jika waktu build mulai terasa.

### Daftar periksa pemecahan masalah

- **Daemon tak terjangkau**: pastikan Docker berjalan dan pengguna Anda dapat mengakses socket.
- **Izin ditolak saat menulis file**: periksa `remoteUser` dan, di Linux, apakah pemetaan UID aktif.
- **Instalasi lambat**: pindahkan direktori berat ke volume bernama; jangan mount `node_modules` milik host.
- **Port tak terjangkau**: pastikan layanan mengikat `0.0.0.0` dan port tercantum di `forwardPorts`.
- **Ekstensi hilang**: ekstensi dipasang saat attach; periksa log container dan blok `customizations`.
- **Pembaruan fitur mengubah perilaku**: kunci versi atau digest fitur dan image dasar.

## Contoh Kode

### Dev container TypeScript minimal

```json
{
  "name": "app-dev",
  "image": "mcr.microsoft.com/devcontainers/typescript-node:1-22-bookworm",
  "remoteUser": "node",
  "customizations": {
    "vscode": {
      "extensions": [
        "dbaeumer.vscode-eslint",
        "esbenp.prettier-vscode"
      ],
      "settings": {
        "editor.formatOnSave": true,
        "typescript.tsdk": "node_modules/typescript/lib"
      }
    }
  },
  "forwardPorts": [3000],
  "portsAttributes": {
    "3000": {
      "label": "Web app",
      "onAutoForward": "notify"
    }
  },
  "postCreateCommand": "npm ci",
  "postStartCommand": "npm run db:migrate"
}
```

### Dockerfile kustom dengan paket sistem

```dockerfile
# .devcontainer/Dockerfile
FROM mcr.microsoft.com/devcontainers/typescript-node:1-22-bookworm

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        postgresql-client \
        jq \
        ripgrep \
    && rm -rf /var/lib/apt/lists/*

# Jaga workspace tetap dimiliki pengguna non-root
RUN mkdir -p /workspace && chown -R node:node /workspace
USER node
```

```json
{
  "name": "app-dev",
  "build": {
    "dockerfile": "Dockerfile",
    "context": ".."
  },
  "remoteUser": "node",
  "workspaceFolder": "/workspace",
  "workspaceMount": "source=${localWorkspaceFolder},target=/workspace,type=bind",
  "mounts": [
    "source=app-node-modules,target=/workspace/node_modules,type=volume",
    "source=app-npm-cache,target=/home/node/.npm,type=volume"
  ],
  "postCreateCommand": "npm ci"
}
```

### Dev container berbasis Compose dengan Postgres

```json
{
  "name": "app-dev",
  "dockerComposeFile": ["../compose.yaml", "compose.yaml"],
  "service": "app",
  "runServices": ["app", "db"],
  "workspaceFolder": "/workspace",
  "shutdownAction": "stopCompose",
  "remoteUser": "node",
  "forwardPorts": [3000, 5432],
  "postCreateCommand": "npm ci"
}
```

```yaml
# .devcontainer/compose.yaml
services:
  app:
    build:
      context: ..
      dockerfile: .devcontainer/Dockerfile
    volumes:
      - ..:/workspace:cached
      - node-modules:/workspace/node_modules
    environment:
      DATABASE_URL: postgres://postgres:postgres@db:5432/app
    depends_on:
      db:
        condition: service_healthy
    command: sleep infinity

  db:
    image: postgres:17
    environment:
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: app
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d app"]
      interval: 5s
      timeout: 5s
      retries: 10

volumes:
  node-modules:
```

### Opsi fitur dengan versi terkunci

```json
{
  "name": "app-dev",
  "image": "mcr.microsoft.com/devcontainers/base:ubuntu-24.04",
  "features": {
    "ghcr.io/devcontainers/features/node:1": {
      "version": "22",
      "pnpmVersion": "9"
    },
    "ghcr.io/devcontainers/features/python:1": {
      "version": "3.12"
    },
    "ghcr.io/devcontainers/features/github-cli:1": {}
  },
  "postCreateCommand": "pnpm install --frozen-lockfile"
}
```

### Skrip siklus hidup

```bash
#!/usr/bin/env bash
# .devcontainer/post-create.sh
set -euo pipefail

npm ci
npm run prisma:generate

if [ ! -f .env ]; then
  cp .env.example .env
  echo "Membuat .env dari .env.example"
fi
```

```json
{
  "postCreateCommand": "bash .devcontainer/post-create.sh"
}
```

### Alur kerja CLI

```bash
# Pasang CLI mandiri sekali (Node.js 20+)
npm install --global @devcontainers/cli

# Bangun dan nyalakan lingkungan, lalu cetak konfigurasi hasil resolusi
devcontainer up --workspace-folder .
devcontainer read-configuration --workspace-folder .

# Jalankan perintah di dalam dev container tanpa editor
devcontainer exec --workspace-folder . node --version
devcontainer exec --workspace-folder . npm test

# Hasilkan image yang dapat digunakan ulang untuk rekan tim dan prebuild
devcontainer build --workspace-folder . --image-name registry.example.com/app-dev:1.4.0
docker push registry.example.com/app-dev:1.4.0
```

### Alur kerja smoke test CI

```yaml
# .github/workflows/devcontainer.yml
name: devcontainer

on:
  push:
    paths:
      - ".devcontainer/**"
  pull_request:
    paths:
      - ".devcontainer/**"

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: "20"

      - name: Pasang Dev Containers CLI
        run: npm install --global @devcontainers/cli

      - name: Nyalakan dev container
        run: devcontainer up --workspace-folder .

      - name: Uji asap di dalam container
        run: |
          devcontainer exec --workspace-folder . node --version
          devcontainer exec --workspace-folder . npm test
```

### Tata letak repositori

```text
repo/
├── .devcontainer/
│   ├── devcontainer.json
│   ├── Dockerfile
│   ├── compose.yaml
│   └── post-create.sh
├── compose.yaml
├── package.json
├── tsconfig.json
└── src/
```

## Insight Penting

- Commit `.devcontainer/` bersama sisa repositori dan tinjau perubahannya seperti kode; perubahan lingkungan adalah pull request dengan peninjau, bukan suntingan wiki.
- Gunakan `customizations.vscode.extensions` untuk ekstensi editor alih-alih memasangnya di host; ini menjaga laptop pribadi tetap bersih dan membuat perkakas tim identik.
- Jaga perintah siklus hidup tetap idempoten dan non-interaktif; `postStartCommand` berjalan setiap kali start, jadi ia harus tahan dijalankan berulang.
- Tempatkan `node_modules`, cache paket, dan keluaran build di volume bernama alih-alih bind mount; ini menghindari konflik kepemilikan dan mempercepat instalasi di Docker Desktop.
- Kunci versi image dasar dan fitur, serta tinjau pembaruan image dasar saat runtime dengan kesengajaan yang sama seperti pembaruan dependensi aplikasi.
- Jangan pernah menanam token di dalam image; gunakan variabel lingkungan atau secret Codespaces dan jauhkan `initializeCommand` dari rahasia serta tindakan merusak.
- Uji lingkungan di CI; dev container yang hanya terbangun di mesin penulisnya adalah bug dokumentasi dengan langkah tambahan.
- Untuk tim besar, bangun image siap pakai di CI dan arahkan `devcontainer.json` ke image itu berdasarkan digest; pengembang cukup menariknya alih-alih membangun dari awal.

## Langkah Berikutnya

- Baca spesifikasi Development Containers untuk daftar properti lengkap, substitusi variabel, dan urutan siklus hidup.
- Jelajahi repositori fitur resmi dan uji satu fitur kustom dengan `devcontainer features test`.
- Baca [Docker Compose untuk Pengembangan Lokal](docker-compose-for-local-development-tutorial_id.md) untuk pola tingkat layanan di balik contoh Compose.
- Baca tutorial [Pengujian Integrasi Docker dengan Testcontainers](docker-integration-testing-with-testcontainers_id.md) untuk menghubungkan lingkungan reproduksibel dengan pengujian integrasi deterministik.
- Lihat panduan Docker tentang [optimasi image](../guides/docker-image-optimization-guide_id.md) dan [caching lapisan BuildKit](../guides/docker-buildkit-layer-caching-guide_id.md) saat image dev Anda membesar.

## Kesimpulan

Anda kini memiliki bagian-bagian lingkungan pengembangan milik repositori: `devcontainer.json` yang dapat mulai dari image, membangun dari Dockerfile, atau bergabung dengan tumpukan Compose, fitur untuk perkakas, hook siklus hidup yang tetap idempoten, volume bernama yang menjaga cache tetap cepat, serta CLI dan job CI yang membuktikan lingkungan berjalan di luar laptop Anda. Hasilnya adalah onboarding dalam hitungan menit, lingkungan identik untuk editor, Codespaces, dan otomasi, serta perubahan lingkungan yang ditinjau seperti kode lainnya.
