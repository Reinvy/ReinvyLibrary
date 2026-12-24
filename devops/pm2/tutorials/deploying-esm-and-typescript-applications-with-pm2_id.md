---
title: "Men-deploy Aplikasi ESM dan TypeScript dengan PM2"
description: "Menjalankan layanan ESM dan TypeScript di bawah PM2: file ecosystem CommonJS, compile-first versus runtime loader, flag cluster mode, source map, watch mode, dan graceful shutdown."
category: "devops"
technology: "pm2"
difficulty: "advanced"
type: "tutorial"
locale: "id"
---

# Men-deploy Aplikasi ESM dan TypeScript dengan PM2

## Ringkasan

PM2 dibangun di atas asumsi CommonJS yang diam-diam rusak pada proyek TypeScript modern dengan `"type": "module"`. Tutorial ini membahas tiga titik di mana PM2 menyentuh sistem modul Anda — file konfigurasi ecosystem, interpreter yang menjalankan entry point, dan flag yang diteruskan ke worker cluster — lalu menunjukkan cara men-deploy layanan TypeScript ESM dengan strategi compile-first atau runtime loader, lengkap dengan source map, sinyal kesiapan, dan graceful shutdown.

## Target Audiens

- Platform engineer dan backend developer yang sudah mengoperasikan layanan Node.js di bawah PM2 dan sedang memindahkan codebase ke ESM serta TypeScript (mahir).

## Prasyarat

- Node.js 20 atau lebih baru dan PM2 5 (`npm install -g pm2@5`).
- Layanan HTTP TypeScript dengan direktori `src/`, serta pemahaman tentang file ecosystem `pm2` dan cluster mode.

## Tujuan Pembelajaran

Setelah menyelesaikan tutorial ini, Anda akan dapat:
- Menjelaskan default PM2 mana yang mengasumsikan CommonJS dan apa yang gagal ketika `package.json` menetapkan `"type": "module"`.
- Menamai file konfigurasi PM2 agar dapat dimuat di dalam paket ESM.
- Memilih antara mengompilasi TypeScript lebih dulu atau menjalankannya lewat runtime loader, beserta alasan trade-off per workload.
- Meneruskan flag loader dan source map ke worker cluster mode melalui file ecosystem, bukan lewat command line.
- Memasang sinyal kesiapan, graceful shutdown, dan stack trace yang terbaca di entry point ESM.

## Konteks dan Motivasi

Proyek Node.js yang mengadopsi `"type": "module"` dan TypeScript biasanya tetap berjalan di pengembangan, lalu gagal pada `pm2 start` pertama: file ecosystem melempar `ERR_REQUIRE_ESM`, entry point `.ts` mati dengan syntax error karena PM2 memberikannya ke `node` biasa, atau source map hilang di log produksi. Tidak satu pun kegagalan itu berarti PM2 tidak kompatibel dengan ESM — masing-masing berasal dari asumsi spesifik PM2 (konfigurasi dimuat dengan `require()`, interpreter ditebak dari ekstensi, flag diambil dari CLI alih-alih config) dan masing-masing punya satu perbaikan eksplisit.

## Konten Inti

### Mengapa default PM2 mengasumsikan CommonJS

PM2 lahir sebelum ESM native. Ia membaca file ecosystem dengan `require()`, memilih interpreter berdasarkan ekstensi skrip, dan pada cluster mode mem-fork worker lewat proses wrapper miliknya sendiri. Paket ESM mematahkan ketiga asumsi itu secara terlihat: `export default` di file ecosystem tidak bisa dimuat `require()` pada rilis Node lama, file `.ts` sama sekali tidak dapat dijalankan interpreter `node`, dan flag yang diketik pada command line `pm2 start` tidak tersimpan di daftar proses sehingga `pm2 resurrect` berikutnya menjalankan worker tanpa flag tersebut.

### File ecosystem harus CommonJS

Karena PM2 memuat file konfigurasi dengan `require()`, paket ESM membutuhkan ekstensi `.cjs` untuk file itu. PM2 5 mengenali `ecosystem.config.cjs` secara default; jika versi Anda tidak menemukannya, teruskan `--config ecosystem.config.cjs` secara eksplisit. Tulis file tersebut dengan sintaks CommonJS (`module.exports`) meskipun semua file lain di repositori memakai `import` — konfigurasi dibaca oleh PM2, bukan oleh bundler atau compiler TypeScript Anda.

### Strategi 1: kompilasi dulu, jalankan JavaScript

Bentuk produksi yang paling aman: `tsc` mengeluarkan hasil ke `dist/`, dan PM2 menjalankan `dist/server.js` dengan interpreter `node` biasa. Keuntungannya konkret — tidak ada transpiler di dalam setiap worker cluster, startup cepat, memori per worker rendah, dan artefak yang Anda uji adalah artefak yang Anda jalankan. Biayanya adalah langkah build di pipeline deploy dan menjaga file `.map` tetap di sebelah JavaScript hasil kompilasi agar stack trace tetap terbaca.

### Strategi 2: jalankan TypeScript langsung dengan loader

Ketika langkah build tidak praktis, loader seperti `tsx` dapat menjalankan sumber secara langsung: `node --import tsx src/server.ts`. Di PM2 hal yang sama dinyatakan lewat `interpreter: "node"`, `node_args: "--import tsx"`, dan `script: "src/server.ts"`. Ingat bahwa `--loader tsx` adalah penulisan lama yang mencetak `ExperimentalWarning` di Node 20 ke atas; `--import` adalah bentuk yang stabil. Loader berjalan di dalam proses setiap worker, jadi waktu startup dan memori residen tumbuh seiring jumlah instance — wajar untuk tool internal dan layanan fork-mode kecil, jarang menjadi default tepat untuk API publik delapan worker.

### Cluster mode dan flag loader

Pada cluster mode PM2 mem-fork worker dari proses wrapper, dan flag yang dideklarasikan di `node_args` diteruskan ke setiap worker sebagai `execArgv`. Karena itu `--import tsx` dan `--enable-source-maps` harus berada di file ecosystem: keduanya diputar ulang untuk setiap worker dan bertahan melewati `pm2 save` serta `pm2 resurrect`. Flag yang hanya diketik di command line (`pm2 start src/server.ts --node-args="--import tsx"`) bekerja untuk start itu saja dan tidak menjadi bagian dari deskripsi proses yang tersimpan — ini penyebab klasik layanan berjalan setelah deploy tetapi rusak setelah reboot host. Compile-first tetap rekomendasi untuk cluster mode karena menghapus transpiler dari setiap worker.

### Source map agar stack trace terbaca

Atur `"sourceMap": true` dan `"inlineSources": true` di `tsconfig.json`, lalu jalankan Node dengan `--enable-source-maps` (di `node_args`). Log error di `~/.pm2/logs/` kemudian menunjuk ke nomor baris `src/server.ts`, bukan `dist/server.js`. Runtime loader seperti `tsx` mendaftarkan dukungan source map-nya sendiri, jadi flag tersebut bisa dilewati pada jalur ini. Jangan pernah mengirim file `.map` yang menyimpan rahasia lewat `inlineSources` bila build Anda bisa menginline nilai environment — pertahankan substitusi build-time secara eksplisit.

### Kesiapan dan graceful shutdown di ESM

ESM memberi Anda top-level `await`, yang membuat kesiapan jujur: hubungkan database, panaskan cache, mulai mendengarkan, baru panggil `process.send("ready")` agar `wait_ready` melepas worker. Pertahankan `listen_timeout` lebih besar dari jalur inisialisasi paling lambat, jika tidak PM2 menyatakan worker siap saat ia masih terhubung. Untuk shutdown, daftarkan handler `SIGINT` dan `SIGTERM` yang menutup server HTTP, menuntaskan request yang sedang berjalan, menutup pool database, lalu keluar dengan kode 0 — pola yang sama bekerja di fork maupun cluster mode, dan ESM tidak mengubah apa pun soal event `process`.

### Watch mode saat pengembangan

Watcher PM2 me-restart seluruh proses saat ada perubahan, yang lambat untuk kode berat tipe namun cukup untuk layanan kecil: `watch: ["src"]`, `ignore_watch: ["node_modules", "dist", "logs"]`, dan `watch_delay: 500` untuk meredam penulisan editor. Padukan dengan `tsx` agar restart tidak membayar kompilasi `tsc`, dan matikan watcher di konfigurasi produksi (`watch: false`) untuk menghindari restart yang dipicu direktori log atau unggahan.

### Type stripping native di Node modern

Rilis Node terbaru (22.18+ dan 23.6+) membuang tipe TypeScript tanpa loader apa pun: `node src/server.ts` langsung berjalan. Batasannya penting untuk deployment PM2: hanya sintaks yang dapat dihapus yang diizinkan (tanpa `enum`, `namespace`, atau parameter property konstruktor kecuali Anda mengaktifkan `--experimental-transform-types`), import relatif harus memuat ekstensi `.ts` eksplisit, `tsconfig.json` membutuhkan `allowImportingTsExtensions` dengan `noEmit`, dan alias `paths` tidak diselesaikan saat runtime. Bila kode Anda tetap di dalam batasan itu, `interpreter: "node"` dengan skrip `.ts` adalah strategi ketiga yang sah — verifikasi versi Node di setiap host dengan `node --version` sebelum mengandalkannya.

## Contoh Kode

### Struktur proyek

```text
ts-service/
├── ecosystem.config.cjs
├── package.json
├── tsconfig.json
├── src/
│   ├── db.ts
│   └── server.ts
└── dist/          # dihasilkan tsc, tidak di-commit
```

### package.json dan tsconfig.json

```json
{
  "name": "ts-service",
  "private": true,
  "type": "module",
  "scripts": {
    "build": "tsc -p tsconfig.json",
    "start": "node --enable-source-maps dist/server.js"
  },
  "dependencies": {
    "express": "^4.19.2",
    "pg": "^8.12.0"
  },
  "devDependencies": {
    "@types/express": "^4.17.21",
    "@types/node": "^20.14.0",
    "typescript": "^5.5.0"
  }
}
```

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "outDir": "dist",
    "rootDir": "src",
    "sourceMap": true,
    "inlineSources": true,
    "strict": true,
    "skipLibCheck": true
  },
  "include": ["src"]
}
```

### File ecosystem

```javascript
// ecosystem.config.cjs — sengaja CommonJS: PM2 memuatnya dengan require()
module.exports = {
  apps: [
    {
      name: "ts-api",
      script: "dist/server.js",
      instances: "max",
      exec_mode: "cluster",
      cwd: __dirname,
      node_args: "--enable-source-maps",
      env: {
        NODE_ENV: "production",
        PORT: 3000
      },
      wait_ready: true,
      listen_timeout: 15000,
      kill_timeout: 5000,
      max_memory_restart: "400M",
      watch: false
    }
  ]
};
```

Untuk strategi runtime loader, ganti hanya kunci terkait skrip: `interpreter: "node"`, `node_args: "--import tsx --enable-source-maps"`, `script: "src/server.ts"`, dan tetapkan `instances: 2` sementara Anda mengukur memori per worker.

### Entry point aplikasi

```typescript
import express from "express";
import { pool } from "./db.js";

const app = express();
const port = Number(process.env.PORT ?? 3000);

app.get("/health", async (_req, res) => {
  try {
    await pool.query("SELECT 1");
    res.json({ status: "ok" });
  } catch (error) {
    res.status(503).json({ status: "degraded", error: String(error) });
  }
});

const server = app.listen(port);

async function shutdown(signal: string): Promise<void> {
  console.log(`${signal} received, draining connections`);
  server.close(async () => {
    await pool.end();
    process.exit(0);
  });
}

process.on("SIGTERM", () => void shutdown("SIGTERM"));
process.on("SIGINT", () => void shutdown("SIGINT"));

// Top-level await: inisialisasi selesai sebelum worker mengklaim kesiapan
await pool.query("SELECT 1");
if (process.send) {
  process.send("ready");
}
console.log(`listening on ${port}`);
```

### Skrip deploy

```bash
#!/usr/bin/env bash
set -euo pipefail

cd /srv/ts-service

git pull --ff-only
npm ci
npm run build

# startOrReload memulai saat deploy pertama dan me-reload setelahnya
pm2 startOrReload ecosystem.config.cjs --env production
pm2 save

# Pastikan worker memakai build baru beserta flag-nya
pm2 describe ts-api | grep -E "script path|exec cwd|node args"
pm2 jlist > /tmp/pm2-state.json
```

### Dockerfile compile-first

```dockerfile
FROM node:20-bookworm AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY tsconfig.json ./
COPY src ./src
RUN npm run build && npm prune --omit=dev

FROM node:20-bookworm-slim
WORKDIR /app
ENV NODE_ENV=production
COPY --from=build /app/node_modules ./node_modules
COPY --from=build /app/dist ./dist
COPY ecosystem.config.cjs ./
RUN npm install -g pm2@5
CMD ["pm2-runtime", "ecosystem.config.cjs"]
```

## Insight Penting

- PM2 memuat file ecosystem dengan `require()`, jadi paket ESM membutuhkan `ecosystem.config.cjs`; konfigurasi `.js` dengan `export default` gagal sebelum kode Anda berjalan.
- Letakkan flag loader dan source map di `node_args` di dalam file ecosystem, bukan di command line `pm2 start`, agar `pm2 save` dan `pm2 resurrect` mereproduksi environment worker yang persis sama.
- Compile-first adalah default berisiko lebih rendah untuk cluster mode: tanpa transpiler per worker, memori prediktabel, dan stack trace cocok dengan artefak yang diuji begitu `--enable-source-maps` aktif.
- Runtime loader seperti `tsx` praktis tetapi membebani waktu startup dan memori per instance — wajar untuk tool fork-mode, patut dipertanyakan untuk `instances: "max"`.
- Di ESM, top-level `await` membuat kesiapan bermakna: selesaikan inisialisasi database dan cache sebelum `process.send("ready")`, dan tetapkan `listen_timeout` di atas jalur paling lambat.
- Type stripping native hanya bekerja di rilis Node terkini dengan batasan ketat (sintaks yang dapat dihapus, ekstensi `.ts` eksplisit, tanpa alias path) — periksa `node --version` di setiap host sebelum berganti interpreter.

## Langkah Berikutnya

- Tinjau [Panduan Deployment dan Monitoring Produksi PM2](../guides/pm2-production-deployment-guide_id.md) untuk menyelaraskan logging, batas memori, dan alerting dengan setup ini.
- Lengkapi skrip deploy dengan rollout berpenjaga health check dari [Tutorial Deployment Zero-Downtime dengan PM2](pm2-zero-downtime-deployment-tutorial_id.md).
- Pelajari [Panduan Supervisi Proses Multi-Runtime PM2](../guides/pm2-multi-runtime-process-supervision-guide_id.md) bila host yang sama juga menjalankan layanan Python atau Go.

## Kesimpulan

TypeScript dan ESM tidak menuntut Anda meninggalkan PM2 — keduanya menuntut Anda memberi tahu PM2 secara eksplisit apa yang dulu disampaikan CommonJS secara implisit. Namai file konfigurasi `.cjs`, pilih compile-first untuk workload cluster atau loader untuk layanan kecil, bawa flag Node di `node_args`, dan tutup entry point dengan kesiapan yang jujur serta shutdown yang bersih. Dengan empat keputusan itu, `pm2 startOrReload` menjalankan layanan TypeScript ESM sama prediktabelnya dengan layanan CommonJS.
