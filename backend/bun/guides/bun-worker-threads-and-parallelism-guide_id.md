---
title: "Panduan Worker Threads dan Paralelisme Bun"
description: "Pedoman arsitektur untuk memindahkan pekerjaan CPU-bound dari event loop Bun menggunakan worker thread, worker pool, memori bersama, dan penskalaan multi-proses dengan reusePort."
category: "backend"
technology: "bun"
difficulty: "advanced"
type: "guide"
locale: "id"
---

# Panduan Worker Threads dan Paralelisme Bun

## Pendahuluan

Bun membuat satu thread JavaScript terasa sangat cepat: waktu start dalam hitungan milidetik, mampu melayani puluhan ribu request per detik, dan menyerahkan I/O jaringan serta filesystem ke sistem operasi. Kecepatan itu menyembunyikan satu batas keras — satu proses mengeksekusi JavaScript tepat pada satu thread. Setiap milidetik yang dihabiskan untuk mem-parsing ekspor CSV 200 MB, melakukan hash password dengan digest sinkron, atau merender seribu halaman PDF adalah milidetik di mana event loop tidak dapat menerima koneksi baru.

`await` asinkron tidak menyelesaikan ini. Menunggu sebuah promise hanya mengembalikan thread saat pekerjaan benar-benar menunggu I/O. Sebuah loop yang mengurutkan 500.000 record menahan thread selama seluruh durasinya, tidak peduli berapa banyak `await` yang Anda sisipkan di dalamnya. Paralelisme membutuhkan lebih dari satu thread eksekusi, dan di Bun itu berarti salah satu dari tiga alat:

- **Worker thread** (`node:worker_threads` atau API Web Worker) untuk pekerjaan JavaScript CPU-bound yang merupakan bagian dari aplikasi dan deployment yang sama.
- **Subproses** (`Bun.spawn`) untuk pekerjaan yang lebih baik ditangani oleh biner native — `ffmpeg`, `imagemagick`, `ripgrep`, server model Python.
- **Beberapa proses dengan `reusePort`** ketika bottleneck-nya adalah throughput HTTP, bukan pekerjaan tertentu, karena setiap proses Bun bersifat single-threaded dan kernel dapat mendistribusikan koneksi ke seluruh proses tersebut.

Panduan ini membahas kapan setiap opsi berlaku, cara membangun worker pool siap produksi di Bun tanpa langkah build, serta cara menjaga pool tersebut tetap teramati, terbatas, dan aman untuk dimatikan. Panduan ini mengasumsikan Anda sudah menjalankan Bun di produksi dan telah mencapai dinding di mana waktu respons melonjak di bawah beban meski grafik CPU menunjukkan mesin yang jauh dari jenuh — tanda khas satu core panas mengerjakan seluruh beban.

## Praktik Terbaik

### 1. Sisakan main thread untuk orkestrasi, bukan komputasi

Main thread memiliki event loop, dan event loop memiliki setiap koneksi terbuka, timer, serta promise di dalam layanan Anda. Perlakukan main thread sebagai penjadwal. Apa pun yang dapat berjalan lebih dari beberapa milidetik waktu CPU murni — agregasi atas result set besar, rendering Markdown atau PDF, transformasi gambar, kompresi, kriptografi dengan API sinkron, kompilasi template, serialisasi JSON besar — layak dipindahkan ke worker. Heuristik yang berguna: jika Anda tidak dapat menyatakan waktu berjalan terburuk sebuah fungsi dalam mikrodetik, fungsi itu kandidat untuk di-offload.

Ini lebih penting di Bun daripada di Node karena performa I/O Bun cukup tinggi sehingga busy loop adalah *satu-satunya* hal yang bisa membuat server sehat tersendat. Render sinkron 300 ms pada server yang melayani 2.000 request per detik tidak menambah latensi 300 ms; ia menambah antrean.

### 2. Ukur ukuran pool berdasarkan mesin, bukan laju request

Worker thread adalah VM JavaScript penuh dengan heap sendiri. Membuatnya per request memberi Anda biaya startup, churn memori, dan garbage collector yang saling bertabrakan. Membuatnya per core biasanya tepat. Gunakan `availableParallelism()` dari `node:os`, bukan `os.cpus().length`, karena fungsi tersebut menghormati kuota CPU cgroup di dalam container — angka yang benar-benar berlaku ketika pod Anda dibatasi dua core.

Sisakan setidaknya satu core untuk main thread jika main thread melayani trafik. Pada container empat core, pool tiga worker menyisakan ruang untuk event loop, parser HTTP, dan thread housekeeping runtime itu sendiri. Jika beban kerjanya sepenuhnya batch (job laporan, migrasi), gunakan semua core dikurangi margin kecil.

### 3. Kirim pesan, bukan closure — rancang protokol yang sempit

Thread tidak berbagi heap. Semua yang melewati batas `postMessage` di-structured-clone, artinya tidak ada fungsi, tidak ada instance class dengan method, tidak ada handle database, tidak ada file descriptor terbuka. Rancang protokol sebagai bentuk request dan response yang eksplisit dan dapat diserialisasi dengan field diskriminator dan id korelasi. Protokol sempit memberi Anda tiga hal sekaligus: type safety di sisi pemanggil, payload yang dapat di-log dan diputar ulang, serta kemampuan menjalankan tugas yang sama secara in-process selama pengujian.

Jaga protokol tetap berversi dan berada dalam satu file yang diimpor baik oleh pool maupun worker. Ketika bentuk payload bergeser, TypeScript menggagalkan build alih-alih produksi gagal pukul 3 pagi dengan `undefined is not a function`.

### 4. Gunakan transferable dan `SharedArrayBuffer` untuk payload besar

Structured clone menyalin. `Uint8Array` 40 MB yang dikirim ke worker berarti 40 MB dialokasikan dua kali ditambah waktu penyalinan, yang dapat dengan mudah melebihi pekerjaan yang ingin Anda offload. Untuk buffer yang tidak lagi Anda butuhkan di sisi pengirim, kirim `ArrayBuffer` yang mendasarinya dalam transfer list agar kepemilikannya berpindah alih-alih diduplikasi. Untuk data yang harus tetap terlihat oleh kedua sisi — penghitung progres, ring buffer, indeks yang sudah diparse — gunakan `SharedArrayBuffer` dengan `Atomics` untuk sinkronisasi.

`Atomics.wait` memblokir thread pemanggil, dan memblokir main thread adalah hal yang justru ingin dicegah panduan ini. Hanya worker yang boleh memanggil `Atomics.wait`; main thread harus menggunakan `Atomics.waitAsync` atau melakukan polling pada sebuah promise. Perlakukan memori bersama sebagai optimasi pilihan terakhir, yang diperkenalkan setelah pengukuran, karena ia menghadirkan kembali data race yang justru ingin dihilangkan oleh message passing.

### 5. Batasi antrean dan terapkan backpressure

Pool dengan antrean tanpa batas adalah kebocoran memori dengan langkah tambahan. Ketika laju kedatangan melebihi laju pemrosesan, antrean tumbuh sampai proses mati — dan mati perlahan dengan latensi yang memburuk, mode kegagalan yang paling sulit didiagnosis. Batasi antrean pada kelipatan ukuran pool, tolak atau shed segera dengan `503` ketika batas tercapai, dan ekspos kedalaman antrean sebagai metrik.

Backpressure adalah keputusan produk yang menyamar sebagai keputusan rekayasa. Putuskan secara eksplisit apakah tugas yang datang harus menunggu, gagal cepat, dibuang, atau dimasukkan secara durable ke Redis untuk diproses kemudian. Di handler HTTP, gagal cepat dengan status yang dapat di-retry hampir selalu lebih baik daripada menerima tugas yang ujungnya akan timeout juga.

### 6. Buat setiap tugas dapat dibatalkan dan dibatasi waktu

Worker dapat tersangkut pada tugas yang patologis — input yang memicu perilaku kuadratik, regexp dengan backtracking katastrofik, loop `while` yang menunggu kondisi yang tidak pernah datang. Tanpa timeout, worker itu hilang selama umur proses, dan jika cukup banyak tugas yang patologis, Anda kehilangan pool. Lampirkan tenggat waktu pada setiap tugas saat dispatch dan perlakukan kedaluwarsa sebagai kegagalan keras: tolak promise pemanggil, tandai worker tidak sehat, dan terminasi alih-alih mencoba menalar keadaannya. Worker baru itu murah; worker yang macet itu mahal.

### 7. Gagal dengan berisik: propagasikan error dan exit worker

Worker yang melempar error tidak menolak siapa pun kecuali Anda menyambungkannya. Dengarkan `error` dan `exit` pada setiap worker, ubah keduanya menjadi penolakan tugas yang sedang berjalan, dan spawn ulang worker agar kapasitas kembali. Log konteks stderr worker, jenis tugas, dan ukuran input — bukan input lengkapnya. Kehilangan tugas secara senyap adalah bug paling umum pada pool yang dibuat sendiri: request menggantung sampai klien menyerah, dan dashboard menampilkan proses yang sehat.

### 8. Jangan pernah berbagi state yang mutable antar thread — isolasi atau gunakan `Atomics`

Objek konfigurasi, cache, connection pool, dan feature flag tidak boleh dimutasi dari worker. Setiap thread memiliki salinan sendiri atas module graph, yang diinisialisasi saat worker start. Isolasi ini adalah fitur: worker tidak dapat merusak state main thread, dan crash pada satu worker tidak dapat menjatuhkan server. Muat konfigurasi dari `process.env` atau file di dalam worker alih-alih mengasumsikan ia mewarisi objek yang sudah dimutasi milik main thread, dan rancang cache agar bersifat per-worker (murah, terduplikasi, hangat pada penggunaan pertama) atau eksternal (Redis, segmen memori bersama) — bukan keduanya secara tidak sengaja.

### 9. Utamakan proses `reusePort` untuk scale-out HTTP, worker untuk offload CPU

Worker tidak membuat server HTTP menangani lebih banyak koneksi konkuren. Server HTTP Bun sudah menangani konkurensi dengan baik pada satu thread; yang tidak bisa dilakukannya adalah menjalankan dua tugas CPU secara bersamaan. Jika bottleneck-nya adalah throughput request dan handler bersifat I/O-bound, menambah worker thread tidak memberi apa pun — jalankan lebih banyak proses. `Bun.serve({ reusePort: true })` memungkinkan beberapa proses mengikat port yang sama dan membiarkan kernel mendistribusikan koneksi masuk ke seluruhnya; inilah jawaban Bun atas modul `cluster` dan tidak memerlukan perubahan kode selain flag tersebut plus sebuah process supervisor.

Kombinasikan keduanya hanya ketika kedua masalah memang ada: N proses untuk throughput koneksi, masing-masing dengan worker pool kecil untuk tugas CPU-bound-nya. Kombinasi itu melipatgandakan memori dengan cepat, jadi verifikasi batas container sebelum menggandakan apa pun.

### 10. Instrumentasikan worker seperti layanan lain

Worker pool adalah sistem terdistribusi dalam skala mini. Emit histogram latensi per tugas berdasarkan jenis tugas, kedalaman antrean, utilisasi pool, restart worker, dan timeout tugas. Propagasikan request id dan trace context ke dalam payload tugas agar satu job lambat dapat ditelusuri dari ujung ke ujung. Tanpa sinyal ini, Anda tidak dapat membedakan pool yang jenuh dari tugas yang lambat, dan Anda akan salah menentukan ukuran resource.

## Langkah Implementasi

### Langkah 1: Tetapkan baseline dan buktikan bottleneck-nya

Sebelum menambahkan thread, ukurlah. Pastikan latensi memburuk sementara CPU hanya terpakai pada satu core dan bahwa pemburukan itu mengikuti jalur kode tertentu. Probe cepat yang menjalankan fungsi yang dicurigai di bawah beban dan mencatat responsivitas event loop biasanya cukup untuk membuat keputusan menjadi objektif.

```typescript
// scripts/probe.ts
import { buildReport } from "../src/jobs/report";

const rows = Array.from({ length: 200_000 }, (_, i) => ({
  account: `acct-${i % 500}`,
  amount: (i * 37) % 10_000,
}));

let maxDelay = 0;
const timer = setInterval(() => {
  maxDelay = Math.max(maxDelay, performance.now() - last);
}, 10);
let last = performance.now();

const started = performance.now();
buildReport(rows);
const duration = performance.now() - started;
clearInterval(timer);

console.log(`report: ${duration.toFixed(0)}ms, worst event loop delay: ${maxDelay.toFixed(0)}ms`);
```

Jalankan dengan `bun scripts/probe.ts`. Delay loop terburuk yang mendekati durasi total berarti pekerjaan sepenuhnya memblokir dan event loop membeku selama seluruh rentangnya — itulah lampu hijau untuk melakukan offload. Delay kecil dengan durasi panjang berarti fungsi tersebut melakukan await di dalam dan masalahnya ada di tempat lain.

### Langkah 2: Pindahkan satu fungsi CPU-bound ke worker Bun

Bun menjalankan entry TypeScript milik worker secara langsung — tanpa bundling, tanpa `ts-node`, tanpa flag loader. File worker berada di samping kode yang dilayaninya dan mengimpor modul yang sama dengan main thread.

```typescript
// src/jobs/report.worker.ts
import { parentPort } from "node:worker_threads";
import { buildReport, type Row } from "./report";

parentPort?.on("message", (message: { id: string; rows: Row[] }) => {
  try {
    parentPort?.postMessage({ id: message.id, ok: true, value: buildReport(message.rows) });
  } catch (error) {
    parentPort?.postMessage({
      id: message.id,
      ok: false,
      error: error instanceof Error ? error.message : String(error),
    });
  }
});
```

Sisi induk menyelesaikan path worker dengan `import.meta.url`, yang bekerja identik pada checkout sumber maupun pada biner hasil kompilasi:

```typescript
// scripts/one-off.ts
import { Worker } from "node:worker_threads";

const worker = new Worker(new URL("../src/jobs/report.worker.ts", import.meta.url));

worker.on("message", (result) => {
  console.log(`ok=${result.ok}`);
  worker.terminate();
});

worker.postMessage({ id: crypto.randomUUID(), rows: [{ account: "a", amount: 1 }] });
```

Pada titik ini pekerjaan benar-benar sudah keluar dari event loop, tetapi siklus hidupnya masih dikelola manual. Langkah 4 menggantinya dengan sebuah pool.

### Langkah 3: Rancang protokol pesan bertipe

Letakkan kontrak dalam satu modul dan impor dari kedua sisi. Diskriminator membuat routing eksplisit dan menjaga payload tetap aman untuk structured clone.

```typescript
// src/workers/protocol.ts
export type TaskRequest =
  | { kind: "render-report"; id: string; rows: ReportRow[] }
  | { kind: "hash-verify"; id: string; password: string; hash: string }
  | { kind: "thumbnail"; id: string; bytes: Uint8Array; width: number };

export type TaskKind = TaskRequest["kind"];

export type TaskResult =
  | { id: string; ok: true; value: unknown; durationMs: number }
  | { id: string; ok: false; error: string; stack?: string };

export interface ReportRow {
  account: string;
  amount: number;
}
```

Perhatikan apa yang tidak ada di sana: tidak ada client database, tidak ada objek `Request`, tidak ada instance logger. Segala yang dibutuhkan worker untuk melakukan tugasnya ada di dalam payload atau dimuat dari environment di dalam worker. Batasan itulah yang membuat pool dapat diuji dan protokolnya dapat diputar ulang.

### Langkah 4: Bangun worker pool berukuran tetap

Pool memiliki siklus hidup worker, dispatch, korelasi, dan routing hasil. Worker dibuat sekali, tetap hangat, dan mengambil satu tugas pada satu waktu.

```typescript
// src/workers/pool.ts
import { Worker } from "node:worker_threads";
import { availableParallelism } from "node:os";
import type { TaskRequest, TaskResult } from "./protocol";

interface Pending {
  resolve: (value: unknown) => void;
  reject: (error: Error) => void;
}

export class WorkerPool {
  #workers: Worker[] = [];
  #idle: Worker[] = [];
  #queue: Array<{ task: TaskRequest; pending: Pending }> = [];
  #inFlight = new Map<string, Pending>();
  #closed = false;

  constructor(
    private readonly script: URL,
    private readonly size = Math.max(1, availableParallelism() - 1),
    private readonly maxQueue = 200,
  ) {
    for (let i = 0; i < this.size; i += 1) this.#spawn();
  }

  #spawn(): void {
    const worker = new Worker(this.script);
    worker.on("message", (message: TaskResult) => {
      const pending = this.#inFlight.get(message.id);
      this.#inFlight.delete(message.id);
      if (message.ok) pending?.resolve(message.value);
      else pending?.reject(new Error(message.error));
      this.#idle.push(worker);
      this.#drain();
    });
    worker.on("error", (error: Error) => this.#retire(worker, error));
    worker.on("exit", (code: number) => {
      if (code !== 0) this.#retire(worker, new Error(`worker exited with code ${code}`));
    });
    this.#workers.push(worker);
    this.#idle.push(worker);
  }

  #drain(): void {
    while (this.#queue.length > 0 && this.#idle.length > 0) {
      const worker = this.#idle.pop() as Worker;
      const next = this.#queue.shift() as { task: TaskRequest; pending: Pending };
      worker.postMessage(next.task);
    }
  }

  #retire(worker: Worker, error: Error): void {
    this.#workers = this.#workers.filter((candidate) => candidate !== worker);
    this.#idle = this.#idle.filter((candidate) => candidate !== worker);
    for (const [id, pending] of this.#inFlight) {
      pending.reject(new Error(`worker failed while running ${id}: ${error.message}`));
      this.#inFlight.delete(id);
    }
    if (!this.#closed) this.#spawn();
  }
}
```

Satu detail halus layak disebut: `#retire` menolak setiap tugas yang sedang berjalan pada worker tersebut. Karena worker menangani satu tugas pada satu waktu, map biasanya hanya menyimpan satu entri per worker, tetapi menolak semuanya adalah superset yang aman — worker yang crash tidak boleh membiarkan pemanggil menggantung.

### Langkah 5: Tambahkan backpressure, timeout, dan pembatalan

Dispatch menegakkan batas antrean dan tenggat waktu. Penanganan timeout melakukan terminasi worker alih-alih menunggu, karena tugas yang melewati anggarannya tidak dapat dipercaya menurut definisi.

```typescript
  run<T>(task: TaskRequest, timeoutMs = 15_000): Promise<T> {
    if (this.#closed) return Promise.reject(new Error("pool is closed"));
    if (this.#queue.length >= this.maxQueue) {
      return Promise.reject(new Error(`pool saturated at ${this.maxQueue} queued tasks`));
    }

    return new Promise<T>((resolve, reject) => {
      const timer = setTimeout(() => {
        this.#inFlight.delete(task.id);
        reject(new Error(`task ${task.kind} exceeded ${timeoutMs}ms`));
      }, timeoutMs);

      const pending: Pending = {
        resolve: (value) => {
          clearTimeout(timer);
          resolve(value as T);
        },
        reject: (error) => {
          clearTimeout(timer);
          reject(error);
        },
      };

      this.#inFlight.set(task.id, pending);
      this.#queue.push({ task, pending });
      this.#drain();
    });
  }
```

Pemanggil kini mendapat penolakan bertipe yang cepat, bukan request yang menggantung. Petakan error saturasi ke `503 Service Unavailable` dengan `Retry-After` di lapisan HTTP, dan error timeout ke `504`, agar retry dari upstream berperilaku wajar.

### Langkah 6: Bagikan buffer besar tanpa penyalinan

Untuk pipeline unggah HTTP yang menghasilkan thumbnail, transfer buffer alih-alih meng-clone-nya. Transfer list adalah argumen kedua `postMessage`; sisi pengirim kehilangan akses, yang justru Anda inginkan untuk buffer sekali pakai.

```typescript
// src/routes/thumbnail.ts
export async function handleUpload(request: Request, pool: WorkerPool): Promise<Response> {
  const bytes = new Uint8Array(await request.arrayBuffer());
  if (bytes.byteLength > 25 * 1024 * 1024) {
    return new Response("payload too large", { status: 413 });
  }

  const id = crypto.randomUUID();
  try {
    const value = await pool.run<Uint8Array>(
      { kind: "thumbnail", id, bytes, width: 320 },
      10_000,
    );
    return new Response(value, {
      headers: { "content-type": "image/webp", "content-length": String(value.byteLength) },
    });
  } catch (error) {
    return new Response((error as Error).message, { status: 503 });
  }
}
```

Di dalam `#drain` milik pool, kirimkan transfer list ketika tugas membawa buffer:

```typescript
const transfer: Transferable[] = "bytes" in next.task ? [next.task.bytes.buffer] : [];
worker.postMessage(next.task, transfer);
```

Untuk pelaporan progres pada tugas panjang, penghitung `SharedArrayBuffer` plus `Atomics.add` dari worker dan `Atomics.load` dari main thread menghindari satu pesan per tick progres:

```typescript
const progress = new Int32Array(new SharedArrayBuffer(4));
const percent = Math.round((Atomics.load(progress, 0) / total) * 100);
// Di dalam worker: Atomics.add(progressView, 0, chunk.length)
```

### Langkah 7: Propagasikan error dan pulihkan dari crash worker

Tangani tiga kelas kegagalan secara eksplisit: exception tingkat tugas (worker menangkapnya dan mengembalikan `ok: false`), error tingkat runtime (unhandled rejection atau crash native di dalam worker), dan exit dengan kode non-nol. Pool pada Langkah 4 mendengarkan ketiganya. Tambahkan satu lapisan lagi di sisi pemanggil agar jenis tugas yang terus gagal tidak menghabiskan seluruh pool:

```typescript
// src/workers/guard.ts
const failures = new Map<string, number>();

export function shouldAttempt(kind: string): boolean {
  return (failures.get(kind) ?? 0) < 20;
}

export function recordFailure(kind: string): void {
  failures.set(kind, (failures.get(kind) ?? 0) + 1);
}

export function recordSuccess(kind: string): void {
  failures.delete(kind);
}
```

Circuit breaker berbasis kegagalan berurutan sederhana sudah cukup untuk sebagian besar layanan: ia menghentikan payload beracun berputar melalui setiap worker sementara tetap menyediakan pool untuk jenis tugas yang sehat.

### Langkah 8: Drain dan matikan secara graceful

Pada `SIGTERM`, berhenti menerima pekerjaan, biarkan tugas yang sedang berjalan selesai dalam jendela terbatas, lalu terminasi worker. `worker.terminate()` mengembalikan promise, sehingga shutdown dapat di-await dan aman diletakkan di signal handler.

```typescript
  async close(graceMs = 10_000): Promise<void> {
    this.#closed = true;
    const deadline = Date.now() + graceMs;

    while (this.#inFlight.size > 0 && Date.now() < deadline) {
      await Bun.sleep(50);
    }

    for (const queued of this.#queue) {
      queued.pending.reject(new Error("pool shutting down"));
    }
    this.#queue = [];

    await Promise.all(this.#workers.map((worker) => worker.terminate()));
    this.#workers = [];
    this.#idle = [];
  }
```

Sambungkan ke siklus hidup proses di samping shutdown server HTTP agar koneksi dan tugas terkuras bersamaan:

```typescript
// src/server.ts
const pool = new WorkerPool(new URL("./workers/task.worker.ts", import.meta.url));

process.on("SIGTERM", async () => {
  await server.stop();
  await pool.close();
  process.exit(0);
});
```

Tugas yang masih dalam antrean dan belum dimulai langsung ditolak: ia belum berjalan, jadi tidak ada yang hilang dengan menggagalkannya, dan berpura-pura menyelesaikannya hanya akan memperpanjang shutdown melewati jendela kill milik orkestrator.

### Langkah 9: Skalakan HTTP antar core dengan `reusePort`

Worker tidak menambah throughput koneksi. Ketika bottleneck-nya adalah laju request, bukan pekerjaan tertentu, jalankan beberapa proses Bun pada port yang sama dan biarkan kernel menyeimbangkannya:

```typescript
// src/server.ts
const server = Bun.serve({
  port: Number(process.env.PORT ?? 3000),
  reusePort: true,
  async fetch(request) {
    const url = new URL(request.url);
    if (url.pathname === "/health") return Response.json({ ok: true });
    return new Response("not found", { status: 404 });
  },
});

console.log(`listening on ${server.port} with reusePort, pid ${process.pid}`);
```

Setiap proses harus menetapkan `reusePort: true` dan berjalan sebagai user yang sama; `SO_REUSEPORT` menolak binding antar user. Sebuah supervisor — PM2 dalam mode `cluster`, unit template systemd, atau satu replica Kubernetes per core — menjalankan N proses. Verifikasi distribusinya, jangan diasumsikan:

```bash
for i in 1 2 3 4; do bun run src/server.ts & done
hey -z 10s -c 200 http://127.0.0.1:3000/health
```

Gunakan `Bun.isMainThread` ketika sebuah modul diimpor baik oleh kode server maupun worker dan harus berperilaku berbeda — misalnya, hanya main thread yang boleh membuka listener HTTP:

```typescript
if (Bun.isMainThread && process.env.ROLE !== "worker") {
  Bun.serve({ port: 3000, reusePort: true, fetch: handleRequest });
}
```

Ingat bahwa setiap proses membawa heap sendiri. Empat proses pada container 512 MB akan dibunuh OOM killer jauh sebelum menjenuhkan empat core; `bun --smol` menurunkan jejak memori per proses dengan biaya throughput tertentu, dan layak diukur ketika batas container ketat.

### Langkah 10: Benchmark, lalu jadikan penjaga di CI

Bandingkan jalur serial dan jalur pooled dengan input yang identik, dan buat asersi pada properti yang benar-benar Anda pedulikan — responsivitas event loop, bukan hanya throughput mentah.

```typescript
// bench/pool.bench.ts
import { WorkerPool } from "../src/workers/pool";

const pool = new WorkerPool(new URL("../src/workers/task.worker.ts", import.meta.url), 3);
const rows = Array.from({ length: 200_000 }, (_, i) => ({ account: `a-${i % 500}`, amount: i }));

let worstDelay = 0;
let tick = performance.now();
const timer = setInterval(() => {
  const now = performance.now();
  worstDelay = Math.max(worstDelay, now - tick);
  tick = now;
}, 10);

const started = performance.now();
await Promise.all(
  Array.from({ length: 4 }, (_, i) => pool.run({ kind: "render-report", id: `t-${i}`, rows })),
);
clearInterval(timer);

console.log(`wall: ${(performance.now() - started).toFixed(0)}ms, worst delay: ${worstDelay.toFixed(0)}ms`);
await pool.close();
```

Jalankan dengan `bun bench/pool.bench.ts`. Bentuk hasil yang diharapkan adalah empat render laporan selesai dalam waktu sekitar dua render serial pada tiga worker, dengan delay event loop terburuk tetap di kisaran puluhan milidetik rendah. Jika delay tetap tinggi, penyalinan payload adalah bottleneck-nya — beralihlah ke transfer dari Langkah 6. Jika wall time hampir tidak membaik, tugasnya bukan CPU-bound dan Anda sedang menyelesaikan masalah yang salah. Catat kedua angka sebagai baseline dan jalankan ulang benchmark di CI setiap kali bentuk payload berubah, agar regresi pada protokol muncul sebagai check yang gagal alih-alih sebagai insiden produksi.

## Kesimpulan

Model single-threaded Bun adalah sumber kecepatan sekaligus batas atasnya. Worker thread menaikkan batas itu untuk pekerjaan CPU-bound, `Bun.spawn` menangani pekerjaan yang memang milik alat native, dan proses `reusePort` menskalakan throughput koneksi antar core. Pool dalam panduan ini sengaja dibuat kecil — sekumpulan worker hangat berukuran tetap, protokol bertipe, antrean terbatas, tenggat waktu keras, propagasi error, dan shutdown yang dapat di-await. Enam properti itulah yang membedakan pool yang bertahan saat trafik melonjak dari pool yang mengubah endpoint lambat menjadi gangguan layanan.
