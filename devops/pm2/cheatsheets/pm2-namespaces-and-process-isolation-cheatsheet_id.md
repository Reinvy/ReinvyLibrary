---
title: "Cheat Sheet Namespace dan Isolasi Proses PM2"
description: "Referensi cepat untuk mengelompokkan aplikasi PM2 dengan namespace, menargetkan satu grup dari CLI, dan mengisolasi armada tenant lewat daemon PM2_HOME yang terpisah."
category: "devops"
technology: "pm2"
difficulty: "intermediate"
type: "cheatsheet"
locale: "id"
---

# Cheat Sheet Namespace dan Isolasi Proses PM2

## Tabel Referensi Cepat

| Aksi | Perintah / Kode | Deskripsi |
|------|-----------------|-----------|
| Menjalankan aplikasi di dalam namespace | `pm2 start api.js --namespace backend` | `--namespace <ns>` menempatkan proses ke sebuah grup; tanpa flag, aplikasi masuk ke `default` |
| Mendeklarasikan namespace di file ecosystem | `namespace: "backend"` | Nama field sama dengan flag CLI, diterapkan per entri aplikasi |
| Menargetkan semua aplikasi dalam namespace | `pm2 restart backend` | `stop`, `restart`, `reload`, `delete`, `logs`, dan `trigger` semuanya menerima namespace sebagai target |
| Menghentikan satu grup | `pm2 stop backend` | Proses tetap di daftar dengan status `stopped` |
| Menghapus satu grup | `pm2 delete backend` | Menghentikan dan menghapus setiap proses yang membawa namespace tersebut |
| Mengalirkan log satu grup | `pm2 logs backend` | Mengalirkan stdout dan stderr dari setiap aplikasi di namespace |
| Menampilkan kolom namespace | `pm2 list` | Tampil di terminal lebar dan disembunyikan pada mode ringkas |
| Mengelompokkan baris per namespace | `pm2 list --sort namespace:asc` | `pm2 list` tidak punya filter namespace; pengurutan adalah tampilan bawaan terdekat |
| Membaca namespace sebagai JSON | `pm2 jlist` | Setiap entri membawa `pm2_env.namespace` untuk penyaringan eksternal |
| Memeriksa satu aplikasi | `pm2 describe api` | `describe` hanya menerima nama atau id, tidak pernah namespace |
| Mereset penghitung restart | `pm2 reset api` | `reset` hanya menerima `<name/id/all>`, jadi lakukan loop nama untuk satu grup |
| Menskalakan aplikasi cluster | `pm2 scale api 4` | `scale` juga hanya menerima nama aplikasi |
| Mengisolasi armada dalam daemon sendiri | `PM2_HOME=/srv/acme/.pm2 pm2 start app.js` | Setiap `PM2_HOME` adalah daemon terpisah dengan soket, dump, log, dan unit startup sendiri |
| Menyimpan daftar proses untuk reboot | `pm2 save` | Dump mencakup semua namespace yang dikelola daemon tersebut |
| Mematikan daemon | `pm2 kill` | Menghentikan setiap proses di semua namespace `PM2_HOME` itu |

## Perintah Umum

### Menjalankan Aplikasi di Dalam Namespace

```bash
# Tempatkan setiap tier di namespace-nya sendiri saat start
pm2 start api.js --namespace backend --name api
pm2 start worker.js --namespace backend --name queue-worker
pm2 start web.js --namespace frontend --name web

# Tanpa flag berarti namespace implisit "default"
pm2 start nightly-report.js --name nightly-report

# Konfirmasi penempatan (kolom namespace butuh terminal yang lebar)
pm2 list
```

Namespace disimpan pada proses saat proses dijalankan, sehingga mengubahnya nanti berarti menghapus aplikasi lalu menjalankannya lagi dengan nilai baru. Rencanakan namespace sebelum start pertama agar daftar proses tetap konsisten.

### Menargetkan Namespace dari CLI

```bash
# Semua perintah yang targetnya <name|id|namespace> menerima nama grup
pm2 restart backend
pm2 reload backend
pm2 stop backend
pm2 delete backend
pm2 logs backend
pm2 trigger backend <action>

# Perintah yang hanya menerima nama perlu loop atas nama aplikasi di grup
for app in $(pm2 jlist | jq -r '.[] | select(.pm2_env.namespace == "backend") | .name'); do
  pm2 reset "$app"
done
```

`pm2 reload <namespace>` melakukan reload tanpa downtime untuk aplikasi mode cluster di grup itu dan restart biasa untuk aplikasi mode fork. Perintah lain tidak punya flag `--namespace` — namespace menempati slot argumen yang sama dengan nama aplikasi.

### Menampilkan Daftar dan Menyaring per Namespace

```bash
# Jaga agar grup namespace tetap berdekatan di tabel
pm2 list --sort namespace:asc

# pm2 list tidak punya filter namespace, jadi saring JSON-nya
pm2 jlist | jq -r '.[] | select(.pm2_env.namespace == "backend") | "\(.pm_id)\t\(.name)\t\(.pm2_env.status)"'

# Hitung jumlah proses per namespace
pm2 jlist | jq -r '.[] | .pm2_env.namespace' | sort | uniq -c

# Namespace yang saat ini memiliki setidaknya satu proses errored
pm2 jlist | jq -r '.[] | select(.pm2_env.status == "errored") | .pm2_env.namespace' | sort -u
```

Bentuk JSON cukup stabil untuk skrip: `pm2_env.namespace` menyimpan label grup, `pm2_env.status` menyimpan status runtime, dan `pm_id` menyimpan id numerik yang bisa dikembalikan ke perintah apa pun.

### Mengalirkan Log untuk Sebuah Namespace

```bash
# Alirkan semua proses di namespace sekaligus
pm2 logs backend

# Hanya error, dengan timestamp
pm2 logs backend --err --timestamp

# Baris JSON untuk pengirim log
pm2 logs backend --json
```

Cakupan namespace berlaku pada aliran log, bukan pada file di disk. Path log bawaan tetap `~/.pm2/logs/<app name>-out.log` dan `<app name>-error.log`, jadi mengekori file tetap membutuhkan nama aplikasi. Mode file-tail `--nostream` juga diselesaikan per nama aplikasi; gunakan bentuk streaming bila ingin menargetkan namespace.

### Membubarkan Sebuah Namespace

```bash
# Hentikan grup tetapi pertahankan definisinya di daftar proses
pm2 stop backend

# Hapus setiap proses di grup
pm2 delete backend

# Pastikan tidak ada yang masih mengklaim namespace tersebut
pm2 jlist | jq -r '.[] | select(.pm2_env.namespace == "backend") | .name'
```

Menghapus namespace berarti menghapus proses-prosesnya; PM2 tidak membuat catatan namespace kosong, dan label hilang dari `pm2 list` begitu aplikasi terakhir lenyap.

### Menjalankan Daemon Terpisah per Tenant

```bash
# Setiap PM2_HOME adalah daemon sendiri: soket, dump.pm2, dan log sendiri
PM2_HOME=/srv/acme/.pm2 pm2 start /srv/acme/app.js --name acme-api
PM2_HOME=/srv/globex/.pm2 pm2 start /srv/globex/app.js --name globex-api

# Perintah PM2 hanya melihat daemon yang cocok dengan PM2_HOME-nya
PM2_HOME=/srv/acme/.pm2 pm2 list
PM2_HOME=/srv/globex/.pm2 pm2 list

# Simpan dan boot setiap daemon secara independen
PM2_HOME=/srv/acme/.pm2 pm2 save
PM2_HOME=/srv/acme/.pm2 pm2 startup systemd
```

Jalankan `pm2 startup` dari shell yang sudah mengekspor `PM2_HOME`: perintah itu menangkap environment saat ini ke dalam unit yang dihasilkan, dan path yang tertangkap itulah yang membuat resurrect saat boot menargetkan daemon yang benar. Daemon yang dijalankan tanpa variabel tersebut memakai bawaan `$HOME/.pm2`.

### Memilih antara Namespace dan Daemon Terpisah

```text
| Aspek                | Pengelompokan namespace     | PM2_HOME terpisah            |
|----------------------|-----------------------------|------------------------------|
| Daemon               | dibagi bersama              | satu per home                |
| dump.pm2 dan save    | dibagi, mencakup semua grup | per home                     |
| pm2 kill             | mematikan semua namespace   | hanya mematikan daemon itu   |
| File log di disk     | dibagi ~/.pm2/logs          | per home                     |
| Unit startup boot    | dibagi bersama              | satu unit per home           |
| Path sinyal dan IPC  | dibagi bersama              | terisolasi per home          |
| Penargetan CLI       | pm2 restart <namespace>     | env terpisah per perintah    |
| Biaya start          | tidak ada                   | satu proses daemon tambahan  |
```

Namespace adalah kemudahan pengelompokan CLI di dalam satu daemon. Gunakan namespace bila operator yang sama dan pipeline deploy yang sama memiliki semua aplikasi. Pilih `PM2_HOME` terpisah bila butuh isolasi nyata — pengguna berbeda, ritme rilis berbeda, atau radius dampak yang tidak boleh mencakup tenant lain.

### Aturan Penamaan agar Grup Tidak Ambigu

- Buat nama aplikasi unik di seluruh daemon. File log dan pid bawaan memakai nama aplikasi sebagai kunci, sehingga dua aplikasi `api` di namespace berbeda akan bertabrakan di `~/.pm2/logs`.
- Jangan pernah memakai nama aplikasi sebagai nama namespace. `pm2 restart backend` tidak bisa menyatakan apakah yang dimaksud aplikasi atau grup.
- Utamakan nama namespace huruf kecil berbasis peran (`backend`, `frontend`, `ops`, `billing`) agar kolom `pm2 list` terbaca sebagai pengelompokan, bukan skema penamaan kedua.
- Beri namespace eksplisit pada setiap aplikasi produksi. `default` menampung semua yang tanpa label, sehingga `pm2 restart default` yang tak sengaja menjadi terlalu luas.
- Perlakukan namespace sebagai unit deployment: satu namespace per tier atau per tenant berarti satu perintah reload per rilis.

## Potongan Kode

### File Ecosystem dengan Namespace per Tier

```javascript
module.exports = {
  apps: [
    {
      name: 'api',
      script: './dist/api.js',
      namespace: 'backend',
      instances: 'max',
      exec_mode: 'cluster',
      env: { NODE_ENV: 'production' }
    },
    {
      name: 'queue-worker',
      script: './dist/worker.js',
      namespace: 'backend',
      instances: 2,
      exec_mode: 'fork'
    },
    {
      name: 'web',
      script: './node_modules/next/dist/bin/next',
      args: 'start',
      namespace: 'frontend',
      instances: 1,
      exec_mode: 'fork'
    },
    {
      name: 'report-scheduler',
      script: './dist/scheduler.js',
      namespace: 'ops',
      cron_restart: '0 3 * * *',
      autorestart: false
    }
  ]
};
```

```bash
# Terapkan seluruh file, lalu operasikan satu tier sekaligus
pm2 startOrReload ecosystem.config.js --update-env
pm2 reload backend
pm2 logs ops --lines 100
```

### Factory Ecosystem untuk Banyak Tenant

```javascript
// build-ecosystem.js — satu namespace per tenant, nama diberi prefix untuk isolasi log
const tenants = ['acme', 'globex', 'initech'];

module.exports = {
  apps: tenants.flatMap((tenant) => [
    {
      name: `${tenant}-api`,
      script: './dist/api.js',
      namespace: tenant,
      instances: 2,
      exec_mode: 'cluster',
      env: { TENANT: tenant }
    },
    {
      name: `${tenant}-worker`,
      script: './dist/worker.js',
      namespace: tenant,
      instances: 1,
      exec_mode: 'fork',
      env: { TENANT: tenant }
    }
  ])
};
```

```bash
# Hasilkan ulang file pada setiap deploy, lalu rolling satu tenant saja
node build-ecosystem.js > ecosystem.config.js
pm2 startOrReload ecosystem.config.js --update-env
pm2 reload acme
```

### Path Log Eksplisit per Namespace

```javascript
// Path log bawaan mengabaikan namespace, jadi arahkan ke folder per grup
const baseLog = (ns, name) => `/var/log/pm2/${ns}/${name}`;

module.exports = {
  apps: [
    {
      name: 'acme-api',
      namespace: 'acme',
      script: './dist/api.js',
      out_file: `${baseLog('acme', 'api')}-out.log`,
      error_file: `${baseLog('acme', 'api')}-error.log`,
      merge_logs: true,
      time: true
    }
  ]
};
```

### Skrip Deploy Satu Namespace

```bash
#!/usr/bin/env bash
# deploy-namespace.sh — reload satu namespace dan pastikan kembali online
set -euo pipefail

NS="${1:?usage: deploy-namespace.sh <namespace>}"

# Tolak bertindak pada namespace yang tidak memiliki proses
count=$(pm2 jlist | jq --arg ns "$NS" '[.[] | select(.pm2_env.namespace == $ns)] | length')
if [ "$count" -eq 0 ]; then
  echo "namespace '$NS' tidak memiliki proses" >&2
  exit 1
fi

# Aplikasi cluster reload tanpa memutus koneksi; aplikasi fork restart di tempat
pm2 reload "$NS"

# Gagalkan deploy bila masih ada yang tidak online setelahnya
pm2 jlist | jq -e --arg ns "$NS" \
  '[.[] | select(.pm2_env.namespace == $ns and .pm2_env.status != "online")] | length == 0' > /dev/null
echo "namespace '$NS' selesai di-reload ($count proses)"
```

### Resep jq untuk Inventaris Namespace

```bash
# Namespace, nama, status, jumlah restart sebagai tabel dipisah tab
pm2 jlist | jq -r '.[] | [.pm2_env.namespace, .name, .pm2_env.status, .pm2_env.restart_time] | @tsv'

# Jumlahkan restart per namespace untuk mendeteksi grup yang flapping
pm2 jlist | jq -r '.[] | [.pm2_env.namespace, .pm2_env.restart_time] | @tsv' \
  | awk '{ sum[$1] += $2 } END { for (ns in sum) print ns, sum[ns] }'

# Id proses dalam satu namespace, siap untuk loop tertarget
pm2 jlist | jq -r '.[] | select(.pm2_env.namespace == "ops") | .pm_id'
```

### Unit systemd per PM2_HOME

```ini
[Unit]
Description=PM2 daemon untuk tenant acme
After=network.target

[Service]
Type=forking
User=acme
Environment=PM2_HOME=/srv/acme/.pm2
Environment=PATH=/usr/local/bin:/usr/bin:/bin
ExecStart=/usr/local/bin/pm2 resurrect
ExecReload=/usr/local/bin/pm2 reload all
ExecStop=/usr/local/bin/pm2 kill
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

`pm2 startup systemd` menulis unit dengan bentuk seperti ini untuk Anda; baris yang penting di host multi-tenant adalah `Environment=PM2_HOME=...`. Periksa dengan `systemctl cat pm2-acme` setelah pembuatan, karena unit tanpa variabel itu akan me-resurrect daftar tersimpan milik daemon yang salah saat boot.

### Skrip Wrapper Daemon Tenant

```bash
#!/usr/bin/env bash
# tenant-pm2.sh — jalankan perintah PM2 apa pun pada daemon privat satu tenant
set -euo pipefail

tenant="${1:?usage: tenant-pm2.sh <tenant> <pm2 args...>}"
shift

export PM2_HOME="/srv/${tenant}/.pm2"
if [ ! -d "$PM2_HOME" ]; then
  echo "tidak ada PM2_HOME untuk tenant '$tenant' di $PM2_HOME" >&2
  exit 1
fi

exec pm2 "$@"
```

```bash
# Semua perintah sekarang menargetkan daemon milik tenant itu
./tenant-pm2.sh acme list
./tenant-pm2.sh acme reload acme-api
./tenant-pm2.sh acme save
```

### Gerbang Kesehatan Namespace di CI

```bash
# Gagalkan pipeline bila ada proses di namespace target yang tidak online
NS="backend"
pm2 jlist > /tmp/pm2-state.json
jq -e --arg ns "$NS" \
  '[.[] | select(.pm2_env.namespace == $ns)] | length > 0' /tmp/pm2-state.json > /dev/null

jq -e --arg ns "$NS" \
  '[.[] | select(.pm2_env.namespace == $ns and .pm2_env.status == "online")] | length
   == ([.[] | select(.pm2_env.namespace == $ns)] | length)' /tmp/pm2-state.json > /dev/null

echo "namespace $NS sepenuhnya online"
```
