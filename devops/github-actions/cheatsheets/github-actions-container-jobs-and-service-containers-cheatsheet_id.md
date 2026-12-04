---
title: "Cheat Sheet Container Job dan Service Container GitHub Actions"
description: "Referensi cepat untuk menjalankan langkah workflow di dalam container Docker, menghubungkan service container seperti PostgreSQL dan Redis, health check, kredensial registry, serta men-debug job yang tercontainerisasi."
category: "devops"
technology: "github-actions"
difficulty: "advanced"
type: "cheatsheet"
locale: "id"
---

# Cheat Sheet Container Job dan Service Container GitHub Actions

## Tabel Referensi Cepat

| Aksi | Perintah / Kode | Deskripsi |
|------|-----------------|-----------|
| Menjalankan semua langkah di dalam container | `jobs.<id>.container.image: node:22-bookworm` | Seluruh job dieksekusi di image ini, bukan langsung di runner |
| Memberi environment ke container job | `container.env: { NODE_ENV: test }` | Nilai terlihat oleh setiap langkah di dalam container |
| Me-mount direktori host | `container.volumes: ["/opt/cache:/cache"]` | Sumber harus path absolut atau named volume |
| Memberi Docker CLI ke job | `container.volumes: ["/var/run/docker.sock:/var/run/docker.sock"]` | Image harus sudah berisi binary docker |
| Autentikasi image privat | `container.credentials.username` + `password: ${{ secrets.REGISTRY_TOKEN }}` | Berupa username dan token, bukan login interaktif |
| Menambah database sidecar | `services.postgres.image: postgres:16` | Dijalankan sebelum langkah pertama, dihentikan setelah langkah terakhir |
| Membuka port service ke runner | `services.postgres.ports: ["5432:5432"]` | Hanya perlu bila langkah berjalan langsung di runner |
| Menghubungi service dari container job | `postgres:5432` | Label service menjadi hostname pada jaringan job |
| Menghubungi service dari job di runner | `localhost:5432` | Memakai port host yang dipublikasikan lewat `ports` |
| Menunggu service siap | `services.postgres.options: --health-cmd "pg_isready -U postgres"` | Tanpa health check, runner hanya menunggu proses hidup |
| Mengisi kredensial service | `services.postgres.env.POSTGRES_PASSWORD` | Environment container, bukan environment job |
| Mengunci image secara permanen | `image: postgres@sha256:<digest>` | Tag bisa berubah, digest tidak |
| Menentukan platform runner | `runs-on: ubuntu-latest` | Container job hanya tersedia di Linux |
| Menolak flag Docker yang tidak didukung | `container.options` | `--network` dan `--entrypoint` diabaikan atau ditolak |
| Memeriksa job yang gagal | `gh run view <run-id> --log-failed` | Menampilkan output langkah yang merusak container |

## Perintah Umum

### Memvalidasi Sintaks Container Job

```bash
# actionlint menangkap key container dan service yang salah sebelum di-push
actionlint .github/workflows/ci.yml

# Uji parse YAML tanpa mengeksekusi apa pun
python3 -c 'import yaml,sys; yaml.safe_load(open(sys.argv[1]))' .github/workflows/ci.yml
```

### Mereproduksi Service Secara Lokal

```bash
# Meniru service container workflow di laptop
docker run --rm -d --name pg-test \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=app_test \
  -p 5432:5432 \
  --health-cmd "pg_isready -U postgres" \
  --health-interval 10s \
  --health-retries 5 \
  postgres:16

# Pastikan statusnya healthy sebelum mencoba koneksi
docker inspect --format '{{.State.Health.Status}}' pg-test
```

### Memeriksa Run Tercontainerisasi dari CLI

```bash
# Menampilkan daftar run terbaru untuk satu workflow
gh run list --workflow ci.yml --limit 10

# Mencetak hanya log langkah yang gagal
gh run view <run-id> --log-failed

# Mengikuti run secara langsung, termasuk output startup service container
gh run watch <run-id>

# Mengunduh arsip log penuh ketika tampilan web memotong output
gh run download <run-id> --name logs
```

### Membaca Docker Daemon di Runner

```bash
# Di dalam langkah pada ubuntu-latest, tampilkan container yang dibuat job
docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}'

# Membaca log service container berdasarkan nama yang dihasilkan
docker logs "$(docker ps --filter label=com.github.actions.service -q | head -n1)" 2>&1 | tail -n 50
```

### Membersihkan Sebelum Run di Self-Hosted Runner

```bash
# Runner self-hosted menumpuk container berhenti dan layer menggantung
docker container prune -f
docker image prune -f --filter "until=24h"

# Periksa sisa ruang disk, karena disk penuh menggagalkan job sebelum langkah pertama
df -h /var/lib/docker
```

## Potongan Kode

### Container Job dengan Image Terkunci dan Environment

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    container:
      image: node:22-bookworm
      env:
        NODE_ENV: test
        CI: "true"
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm test
```

### Service Container untuk Integration Test

```yaml
jobs:
  integration:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_USER: app
          POSTGRES_PASSWORD: postgres
          POSTGRES_DB: app_test
        ports:
          - 5432:5432
        options: >-
          --health-cmd "pg_isready -U app"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
      redis:
        image: redis:7-alpine
        ports:
          - 6379:6379
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s
          --health-retries 5
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run test:integration
        env:
          DATABASE_URL: postgres://app:postgres@localhost:5432/app_test
          REDIS_URL: redis://localhost:6379
```

### Service Container yang Diakses dari Container Job

```yaml
jobs:
  integration:
    runs-on: ubuntu-latest
    container:
      image: node:22-bookworm
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_PASSWORD: postgres
        # Tanpa pemetaan ports: container job berbagi jaringan dengan service
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run test:integration
        env:
          # Label service menjadi hostname di dalam jaringan job
          DATABASE_URL: postgres://postgres:postgres@postgres:5432/postgres
```

### Health Check yang Benar-Benar Menahan Job

```yaml
services:
  mysql:
    image: mysql:8.4
    env:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: app_test
    ports:
      - 3306:3306
    options: >-
      --health-cmd "mysqladmin ping -h 127.0.0.1 -uroot -proot"
      --health-interval 10s
      --health-timeout 5s
      --health-retries 10
      --health-start-period 30s
```

### Kredensial Registry Privat

```yaml
container:
  image: ghcr.io/acme/ci-base:1.8.2
  credentials:
    username: ${{ github.actor }}
    password: ${{ secrets.GITHUB_TOKEN }}
services:
  registry-cache:
    image: ghcr.io/acme/redis-cache:7.2
    credentials:
      username: ${{ github.actor }}
      password: ${{ secrets.GITHUB_TOKEN }}
```

### Docker CLI di Dalam Container Job

```yaml
jobs:
  image-test:
    runs-on: ubuntu-latest
    container:
      image: docker:27-cli
      volumes:
        - /var/run/docker.sock:/var/run/docker.sock
    steps:
      - run: docker version
      - run: docker build -t app:ci .
      - run: docker run --rm app:ci npm run smoke
```

### Matriks Lintas Versi Database

```yaml
jobs:
  compat:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        pg: ["14", "15", "16", "17"]
    services:
      postgres:
        image: postgres:${{ matrix.pg }}
        env:
          POSTGRES_PASSWORD: postgres
        ports:
          - 5432:5432
        options: >-
          --health-cmd "pg_isready -U postgres"
          --health-retries 5
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run test:integration
        env:
          DATABASE_URL: postgres://postgres:postgres@localhost:5432/postgres
```

### Mendiagnosis Service yang Tidak Kunjung Sehat

```text
Gejala                            Penyebab umum                    Tindakan
--------------------------------- -------------------------------- ------------------------------
Job menggantung lalu gagal        Tidak ada health check           Tambahkan --health-cmd dan --health-retries
"connection refused" pada langkah Service masih inisialisasi       Pasang health check atau skrip wait-for
"could not translate host name"   Container job memakai localhost  Pakai label service sebagai hostname
Image pull 401/403                Kredensial registry belum diisi  Tambahkan credentials.username/password
"git: command not found"          Image container tanpa git        Pasang git di dalam image
"node: not found" saat menjalankan action  Image tanpa runtime Node  Gunakan varian slim/full
Langkah cache gagal karena zstd   Image Alpine tanpa zstd          Pasang zstd atau ganti base image
```

### Aturan Praktis yang Perlu Diingat

- Container job dan service container sama-sama membutuhkan runner Linux dengan daemon Docker yang berjalan. Runner Windows dan macOS tidak mendukung container job, sehingga matriks yang mencampur `ubuntu-latest` dengan `windows-latest` harus membuat blok container bersyarat.
- Hostname yang dipakai berubah tergantung bentuk job. Langkah di level runner menghubungi service lewat `localhost:<port-terpublikasi>`. Langkah di dalam container job menghubunginya lewat label service pada port `5432`, bukan `localhost`, karena `localhost` adalah container job itu sendiri. Perbedaan tunggal inilah penyebab sebagian besar laporan "berjalan lokal tetapi gagal di CI".
- Tanpa health check, runner menjalankan service, melihat prosesnya hidup, lalu langsung menjalankan langkah pertama. Database butuh beberapa detik untuk menerima koneksi, jadi pasang `--health-cmd` dengan retry atau tambahkan loop tunggu eksplisit.
- Publikasikan port hanya bila memang perlu. Pemetaan `ports` diabaikan untuk lalu lintas container ke service dan menambah rebutan port di host ketika banyak job matriks berjalan pada runner yang sama.
- Kunci image service ke patch atau digest tertentu. `postgres:16` bisa naik versi di tengah minggu dan merusak pipeline yang tadinya hijau; `postgres@sha256:...` tidak bisa berubah.
- `container.options` bukan `docker run` penuh. `--network` dan `--entrypoint` tidak didukung, dan setiap job sudah mendapat jaringan terisolasi sendiri, jadi jangan mencoba menempelkan service ke jaringan secara manual.
- Action JavaScript pihak ketiga dieksekusi di dalam container job dan membutuhkan runtime Node serta image berbasis glibc. Image Alpine dan distroless adalah penyebab umum kegagalan "node: not found" di tengah pipeline.
- Me-mount `/var/run/docker.sock` memberi job kendali setara root atas runner. Jangan lakukan pada runner self-hosted yang mengeksekusi pull request tidak tepercaya, dan gunakan grup runner ephemeral khusus untuk build image.

### Mode Kegagalan yang Perlu Diperiksa Lebih Dulu

- `actions/checkout` langsung gagal ketika image container tidak punya binary `git`. Pasang git di dalam image atau gunakan varian `-bookworm` / `-slim` yang sudah menyertakannya.
- Container job berjalan sebagai root secara default, sehingga berkas yang ditulis selama build dimiliki root pada workspace yang di-mount dan langkah berikutnya di runner bisa gagal membersihkannya.
- Service dengan `--health-cmd` yang merujuk user atau database yang tidak ada tidak akan pernah sehat dan menahan job sampai timeout. Pastikan perintah health check memakai environment variable yang sama dengan yang diberikan ke service.
- Blok `services` bersifat per job. Job matriks mendapat set container terisolasi untuk setiap kombinasi, sehingga port host tetap seperti `5432` aman hanya karena setiap leg matriks berjalan di runner terpisah.
