---
title: "Membangun Antrean Job Latar Belakang dengan Elysia.js dan Redis Streams"
description: "Rancang antrean job yang tahan lama dan bersifat at-least-once untuk Elysia.js memakai consumer group Redis Streams, lengkap dengan idempotensi, retry backoff, dead letter, dan graceful shutdown."
category: "backend"
technology: "elysiajs"
difficulty: "advanced"
type: "tutorial"
locale: "id"
---

# Membangun Antrean Job Latar Belakang dengan Elysia.js dan Redis Streams

## Ringkasan

Tutorial ini membangun sistem job latar belakang lengkap untuk API Elysia.js dengan Redis Streams sebagai transport. Anda akan memodelkan envelope job yang bertipe, memasukkan pekerjaan ke antrean dari handler HTTP tanpa menahan respons, mengonsumsi job memakai consumer group, memulihkan job dari worker yang mati dengan `XAUTOCLAIM`, membuat handler idempoten, melakukan retry dengan exponential backoff, mengarahkan job yang gagal permanen ke dead letter stream, dan mematikan worker tanpa kehilangan pekerjaan yang sedang berjalan.

Di akhir Anda akan memiliki antrean berskala produksi dalam bentuk kecil: modul producer, plugin Elysia yang mengeksposnya, proses worker terpisah, serta perintah operasional untuk memeriksa dan memperbaiki antrean.

## Target Audiens

- Backend developer yang sudah mengirim API Elysia.js dan perlu memindahkan pekerjaan lambat keluar dari jalur request.
- Full-stack developer TypeScript yang berpindah dari satu proses Bun menjadi topologi worker.
- Engineer yang sedang menilai apakah layanan antrean terkelola benar-benar diperlukan sebelum menambah infrastruktur.

Tutorial ini mengasumsikan kenyamanan tingkat menengah hingga lanjut dengan TypeScript, alur async, dan dasar-dasar Redis.

## Prasyarat

- Bun 1.2 atau lebih baru terpasang (contoh memakai Redis client bawaan Bun dan test runner Bun).
- Redis 6.2 atau lebih baru berjalan di lokal. Redis 7 disarankan karena perilaku `XAUTOCLAIM` dan trimming stream lebih dapat diprediksi.
- Pemahaman tentang definisi route, plugin, dan `decorate` di Elysia.js.
- Proyek Elysia yang sudah berjalan dengan `elysia` dan `@elysiajs/cors` terpasang.
- Familiaritas dengan Docker Compose bila ingin menjalankan Redis lokal dari stack yang disediakan.

## Tujuan Pembelajaran

Setelah menyelesaikan tutorial ini, Anda akan mampu:

- Menjelaskan mengapa Redis Streams dengan consumer group lebih cocok daripada antrean berbasis list untuk konsumsi multi-worker.
- Menulis producer bertipe yang memasukkan job dari route Elysia dalam satu round trip.
- Mengonsumsi stream dengan consumer group bernama dan mengakui entri hanya setelah efek samping benar-benar tersimpan.
- Memulihkan job yatim dari consumer yang mati memakai inspeksi pending entry dan `XAUTOCLAIM`.
- Membuat handler job idempoten agar pengiriman at-least-once tidak menghasilkan efek samping ganda.
- Mengimplementasikan exponential backoff dengan sorted set tertunda dan mengarahkan job yang habis percobaan ke dead letter stream.
- Merangkai graceful shutdown agar `SIGTERM` menghentikan pembacaan baru sementara job yang sedang jalan tetap diselesaikan.

## Konteks dan Motivasi

Sebuah request HTTP punya anggaran waktu dalam hitungan puluhan milidetik, tetapi pekerjaan nyata — mengirim email, membuat PDF, menyinkronkan ke API eksternal, mengindeks ulang dokumen pencarian — rutin memakan waktu detik dan kadang gagal. Menjalankan pekerjaan itu di dalam handler berarti latensi pengguna bergantung pada hari terburuk pihak ketiga: satu provider yang lambat mengubah setiap request checkout menjadi timeout, dan satu restart proses diam-diam membuang pekerjaan yang setengah selesai.

Perbaikan pertama yang biasanya diambil adalah promise fire-and-forget di dalam handler. Itu menukar satu masalah dengan dua masalah baru: tidak ada catatan job setelah proses mati, dan tidak ada cara untuk retry, memeriksa, atau memutar ulang.

Antrean yang tahan lama menyelesaikan keduanya. Handler menulis record job lalu langsung kembali; proses worker terpisah mengonsumsi record itu, mencoba ulang saat gagal, dan meninggalkan jejak audit. Redis Streams menjadi transport menarik di sini karena bersifat append-only, mendukung beberapa consumer group independen, menyimpan pending list per consumer, dan biasanya sudah ada di stack yang memakai Redis untuk cache. Artinya satu komponen bergerak lebih sedikit dibanding menambah broker, namun tetap memberi jaminan pengiriman yang tidak dimiliki antrean berbasis list dengan `LPUSH`/`BRPOP`: pada list, worker yang mati di tengah job membawa job itu bersamanya karena `BRPOP` menghapus elemen sebelum pekerjaan selesai. Stream membiarkan entri berada di pending list milik group sampai entri tersebut secara eksplisit diakui, sehingga pekerjaan worker yang mati bisa dipulihkan.

## Konten Inti

### Mengapa Pekerjaan Berat Harus Keluar dari Handler

Handler route sebaiknya melakukan tiga hal: memvalidasi input, menyimpan niat, dan kembali dengan cepat. Sisanya adalah kandidat untuk antrean. Aturan keputusan yang terbukti tahan lama bukan soal durasi, melainkan soal reversibilitas: jika pekerjaan memanggil pihak ketiga, mengirim sesuatu ke manusia, atau menghasilkan artefak yang mahal untuk dihitung ulang, pekerjaan itu layak masuk job — bahkan ketika biasanya hanya butuh 80 milidetik. Justru operasi seperti itulah yang gagal pada saat paling buruk.

Antrean juga mengubah semantik kegagalan ke arah yang lebih baik. Email yang gagal tidak lagi berarti 500 untuk pelanggan; yang terjadi adalah penghitung retry bertambah sementara pelanggan melihat respons sukses. Ini pertukaran yang sengaja dipilih: Anda menerima konsistensi eventual pada efek samping demi latensi yang dapat diprediksi dan record yang bisa diputar ulang.

### Redis Streams sebagai Transport Job yang Tahan Lama

Stream adalah log entri yang hanya bisa ditambahkan, setiap entri punya ID otomatis dan peta field datar. Tiga kemampuan membuatnya menjadi antrean, bukan sekadar log.

- Consumer group memungkinkan beberapa worker berbagi satu stream. Setiap group melacak posisinya sendiri dan pending entry-nya sendiri, sehingga menambah worker tidak menduplikasi pekerjaan di dalam group.
- Pending entries list (PEL) mencatat apa yang sudah dibaca tetapi belum diakui oleh tiap consumer. Inilah perbedaan inti dengan list: pengiriman adalah sewa (lease), bukan penghapusan.
- Pembacaan blocking dengan `BLOCK` memberi latensi mirip push tanpa polling ketat, dan `COUNT` memungkinkan satu pembacaan mengambil satu batch sehingga round trip lebih efisien.

Konsekuensi praktisnya lebih penting daripada mekanismenya. Karena PEL bertahan saat worker mati, supervisor atau worker lain dapat mengambil alih entri yang terbengkalai. Karena posisi group eksplisit, memutar ulang stream dari ID tertentu adalah operasi yang didukung, bukan bedah data manual. Dan karena group bersifat independen, Anda bisa menambah group kedua untuk analitik tanpa mengganggu group worker utama.

Konsekuensi yang harus diterima adalah pengiriman at-least-once. Sebuah worker bisa menyelesaikan efek samping lalu mati sebelum mengakui, sehingga job akan dikirim lagi. Karena itu setiap handler dalam desain ini wajib idempoten, dan hal itu dibangun secara eksplisit pada bagian berikutnya.

### Memodelkan Envelope Job

Jangan menaruh payload mentah di dalam stream. Bungkus setiap job dalam envelope yang membawa metadata untuk keputusan routing: ID unik job, nama job, payload, jumlah percobaan, dan waktu masuk antrean. Dua field tambahan layak ditambahkan: `idempotencyKey` yang mengidentifikasi operasi bisnis, dan `traceId` agar log worker bisa digabungkan dengan request yang membuat job tersebut.

Menjaga envelope sebagai discriminated union pada `name` adalah yang membuat worker type-safe tanpa validasi skema runtime per job. Producer mempersempit tipe berdasarkan nama job, consumer melakukan switch pada nama yang sama, dan payload yang salah tipe gagal saat kompilasi alih-alih pukul tiga pagi.

### Memasukkan Job dari Route Elysia

Producer hanyalah satu `XADD` dengan trim `MAXLEN ~` agar stream tidak tumbuh tanpa batas. Trim aproksimasi (`~`) dipilih sengaja: trim eksak memakan CPU pada setiap penulisan, dan untuk antrean yang entrinya cepat diakui dan diambil alih, beberapa ribu entri tambahan tidak berbahaya.

Dua aturan menjaga producer tetap benar. Pertama, masukkan job setelah transaksi database commit, jangan di dalamnya — jika tidak, worker bisa mengambil job untuk baris yang sudah di-rollback. Kedua, perlakukan `XADD` yang gagal sebagai request yang gagal. Jika Redis tidak terjangkau, mengembalikan 200 ke pelanggan berarti kehilangan job secara diam-diam.

Ekspos producer melalui plugin Elysia, bukan dengan mengimpor modul langsung di setiap route. Plugin dengan `name` yang stabil memberi semantik dependency injection: route bergantung pada decorator `queue`, dan test dapat mengganti plugin dengan implementasi in-memory tanpa menyentuh kode route.

### Mengonsumsi Job dengan Consumer Group

Loop consumer adalah long-poll: `XREADGROUP` dengan `BLOCK` dan `COUNT`, proses batch, lalu acknowledge. Dua detail mudah salah.

- Gunakan `>` sebagai stream ID pada `XREADGROUP`. Token itu berarti "entri yang belum pernah dikirim ke group ini". Membaca dengan ID eksplisit akan mengembalikan entri milik Anda sendiri dari PEL dan menghasilkan loop pemutaran ulang yang membingungkan.
- Beri nama consumer sesuai pod atau instance, bukan konstanta. PEL dikunci per consumer, jadi semua worker yang memakai satu nama membuat deteksi entri yatim tidak bermakna.

Pemrosesan harus berurutan per batch dan tidak boleh berjalan paralel tanpa batas. Batch sepuluh adalah default yang wajar: cukup untuk menghemat round trip dan menjaga memori tetap datar ketika ada lonjakan. Jika handler bersifat I/O bound dan butuh throughput lebih, tambah proses worker alih-alih melakukan fan-out di dalam satu proses, karena konkurensi per proses memperlemah jaminan shutdown.

### Acknowledgment, Reclaim, dan Idempotensi

`XACK` adalah titik commit sebuah job. Akui setelah efek samping dan setelah penulisan state yang mencatatnya, tidak pernah sebelumnya. Mengakui lebih dulu lalu bekerja mengubah sistem at-least-once menjadi at-most-once, dan perbedaannya baru terlihat saat insiden.

Worker yang mati meninggalkan entri di PEL selamanya kecuali ada yang mengambil alihnya. Rutin pemulihan membaca ringkasan pending dengan `XPENDING`, dan untuk entri yang idle melewati ambang tertentu, ambil alih dengan `XAUTOCLAIM`. Pengambilalihan memindahkan entri ke consumer saat ini dan memulai ulang timer idle-nya, yang persis merupakan pembaruan lease yang diinginkan.

Reclaim saja tidak cukup, karena at-least-once berarti job yang diambil alih mungkin sudah setengah berjalan. Karena itu idempotensi harus berada di batas bisnis, bukan di antrean. Pola termurah yang andal adalah key Redis dengan `SET ... NX EX` memakai `idempotencyKey` dari envelope: pengiriman pertama memenangkan key dan mengerjakan pekerjaan, pengiriman ulang melihat key sudah ada lalu keluar sebagai no-op. Untuk penulisan yang menyentuh database, dukung ide yang sama dengan unique constraint pada idempotency key agar kebenaran tidak bergantung pada Redis yang selalu hidup.

### Retry dengan Backoff dan Routing Dead Letter

Job yang gagal tidak boleh langsung dibaca ulang. Retry langsung mengubah satu dependensi yang memburuk menjadi hot loop yang membakar CPU worker dan membebani dependensi. Sebagai gantinya, pindahkan job ke set tertunda: sorted set Redis dengan score berupa timestamp kapan job layak diproses lagi. Loop pump kecil membaca anggota yang sudah jatuh tempo dengan `ZRANGEBYSCORE` hingga `now`, menghapusnya dengan `ZREM`, lalu menambahkannya kembali ke stream dengan jumlah percobaan yang bertambah.

Exponential backoff dengan jitter muncul dari struktur itu. Percobaan pertama retry sekitar dua detik, kedua sekitar empat, ketiga sekitar delapan, dengan jitter acak agar kegagalan satu batch tidak menciptakan gelombang retry yang serempak. Batasi eksponennya supaya jeda tetap dalam rentang yang bisa dipahami operator.

Setelah jumlah percobaan yang dikonfigurasi, berhenti mencoba. Tambahkan job ke dead letter stream beserta pesan error terakhir dan riwayat percobaan. Dead letter stream adalah pembeda antara antrean yang bisa dioperasikan dan antrean yang diam-diam menelan pekerjaan: job gagal menjadi artefak yang bisa diperiksa, diperbaiki, dan dimainkan ulang dengan `XADD`, bukan baris log yang tidak dibaca siapa pun.

### Menjalankan Worker di Samping API

Worker adalah proses terpisah dengan entry point sendiri, bukan plugin di dalam web server. Menggabungkannya memang menggoda untuk deployment kecil, tetapi job yang berat CPU akan bersaing dengan penanganan request pada event loop yang sama, dan satu deploy me-restart keduanya sekaligus — kehilangan job yang sedang berjalan alih-alih mengurasnya lebih dulu.

Dua proses juga memberi penskalaan independen. Trafik web dan kedalaman antrean jarang bergerak bersamaan, jadi lonjakan pendaftaran tidak seharusnya memaksa Anda menambah replika API, dan job batch yang lambat tidak seharusnya menuntut kapasitas HTTP lebih.

Worker butuh sinyal kesehatan sendiri. Endpoint liveness yang hanya memeriksa proses hidup akan lolos meskipun worker macet pada pembacaan blocking terhadap koneksi rusak. Ekspos key heartbeat di Redis yang diperbarui setiap iterasi loop, dan biarkan health check platform gagal ketika heartbeat basi.

### Mengoperasikan Antrean di Produksi

Empat angka menutupi sebagian besar kebutuhan operasional: panjang stream (`XLEN`), jumlah pending per group, usia idle pending tertua, dan panjang dead letter. Tiga yang pertama mendeteksi consumer macet atau kekurangan throughput; yang keempat mendeteksi handler rusak yang ditutupi kebijakan retry.

Buat alert pada usia idle pending tertua, bukan pada jumlah pending. Jumlah pending stabil di angka lima puluh adalah hal normal saat ada lonjakan. Satu entri yang idle sepuluh menit berarti ada worker yang mengambilnya dan tidak pernah menyelesaikan — ciri khas crash, socket menggantung, atau job yang butuh timeout.

Trimming perlu kebijakan yang disengaja. Trim aproksimasi saat menulis cukup untuk stream hidup, tetapi sadari bahwa Anda melepas retensi eksak. Jika butuh jejak audit, simpan dead letter stream tanpa trim dan tuliskan ke penyimpanan tahan lama.

Terakhir, beri versi pada nama job. Begitu job berada di stream, ia akan dikonsumsi oleh kode worker apa pun yang sedang ter-deploy saat dibaca, termasuk versi sebelumnya selama rolling deploy. Menghapus handler ketika job lama masih ada adalah cara antrean mulai melempar error "unknown job" pukul dua pagi.

## Contoh Kode

Tata letak di bawah adalah bentuk lengkap dan dapat dijalankan untuk desain ini. Setiap blok adalah file terpisah.

### Struktur Proyek

```text
src/
  redis.ts            # klien Redis bersama
  queue/
    types.ts          # envelope job dan peta job
    producer.ts       # pembungkus XADD
    consumer.ts       # loop worker dengan reclaim dan retry
    plugin.ts         # plugin Elysia yang mengekspos producer
  routes/
    orders.ts         # route yang memasukkan pekerjaan
  worker.ts           # entry point worker
```

### Envelope Job Bertipe

```typescript
// src/queue/types.ts
export type JobName =
  | "order.confirmation"
  | "invoice.generate"
  | "search.reindex"

export type JobPayloads = {
  "order.confirmation": { orderId: string; email: string }
  "invoice.generate": { orderId: string; format: "pdf" | "csv" }
  "search.reindex": { productId: string }
}

export type JobEnvelope<K extends JobName = JobName> = {
  id: string
  name: K
  payload: JobPayloads[K]
  attempts: number
  enqueuedAt: string
  idempotencyKey: string
  traceId: string
}

export const STREAM = "jobs:ready"
export const GROUP = "jobs:workers"
export const DELAYED = "jobs:delayed"
export const DEAD = "jobs:dead"
export const MAX_ATTEMPTS = 5

export function isJobName(value: string): value is JobName {
  return ["order.confirmation", "invoice.generate", "search.reindex"].includes(value)
}
```

### Klien Redis

```typescript
// src/redis.ts
import { RedisClient } from "bun"

export const redis = new RedisClient(process.env.REDIS_URL ?? "redis://127.0.0.1:6379")

export async function ensureGroup() {
  try {
    await redis.send("XGROUP", "CREATE", "jobs:ready", "jobs:workers", "0", "MKSTREAM")
  } catch (error) {
    // BUSYGROUP berarti group sudah ada, dan itu kondisi normal
    if (!String(error).includes("BUSYGROUP")) throw error
  }
}
```

### Producer

```typescript
// src/queue/producer.ts
import { redis, ensureGroup } from "../redis"
import {
  type JobName,
  type JobPayloads,
  type JobEnvelope,
  STREAM,
} from "./types"

export async function enqueue<K extends JobName>(
  name: K,
  payload: JobPayloads[K],
  options: { idempotencyKey: string; traceId: string },
): Promise<string> {
  await ensureGroup()

  const envelope: JobEnvelope<K> = {
    id: crypto.randomUUID(),
    name,
    payload,
    attempts: 0,
    enqueuedAt: new Date().toISOString(),
    idempotencyKey: options.idempotencyKey,
    traceId: options.traceId,
  }

  const entryId = await redis.send(
    "XADD",
    STREAM,
    "MAXLEN",
    "~",
    "200000",
    "*",
    "job",
    JSON.stringify(envelope),
  )

  return String(entryId)
}
```

### Plugin Elysia

```typescript
// src/queue/plugin.ts
import { Elysia } from "elysia"
import { enqueue } from "./producer"

export const queuePlugin = new Elysia({ name: "queue" }).decorate("queue", {
  enqueue,
})
```

### Route yang Memasukkan Job

```typescript
// src/routes/orders.ts
import { Elysia, t } from "elysia"
import { queuePlugin } from "../queue/plugin"
import { db } from "../db"

export const orderRoutes = new Elysia({ prefix: "/orders" })
  .use(queuePlugin)
  .post(
    "/",
    async ({ body, queue, set }) => {
      // Tulis dulu, baru masukkan job: job untuk baris yang di-rollback tidak boleh ada
      const order = await db.orders.create({
        data: { email: body.email, total: body.total },
      })

      await queue.enqueue(
        "order.confirmation",
        { orderId: order.id, email: order.email },
        { idempotencyKey: `order-confirmation:${order.id}`, traceId: crypto.randomUUID() },
      )

      set.status = 202
      return { orderId: order.id, status: "queued" }
    },
    { body: t.Object({ email: t.String({ format: "email" }), total: t.Number() }) },
  )
```

### Loop Worker

```typescript
// src/queue/consumer.ts
import { redis } from "../redis"
import {
  type JobEnvelope,
  type JobName,
  GROUP,
  STREAM,
  DELAYED,
  MAX_ATTEMPTS,
  isJobName,
} from "./types"

type Handler<K extends JobName> = (payload: JobEnvelope<K>["payload"], job: JobEnvelope<K>) => Promise<void>

const handlers: { [K in JobName]: Handler<K> } = {
  "order.confirmation": async (payload) => {
    await sendConfirmationEmail(payload.email, payload.orderId)
  },
  "invoice.generate": async (payload) => {
    await renderInvoice(payload.orderId, payload.format)
  },
  "search.reindex": async (payload) => {
    await reindexProduct(payload.productId)
  },
}

export async function runBatch(consumer: string): Promise<number> {
  const response = (await redis.send(
    "XREADGROUP",
    "GROUP", GROUP, consumer,
    "COUNT", "10",
    "BLOCK", "5000",
    "STREAMS", STREAM, ">",
  )) as Array<[string, Array<[string, string[]]>]> | null

  if (!response) return 0

  const entries = response[0][1]
  for (const [entryId, fields] of entries) {
    const raw = fields[fields.indexOf("job") + 1]
    await handleEntry(consumer, entryId, raw)
  }

  return entries.length
}

async function handleEntry(consumer: string, entryId: string, raw: string) {
  const job = JSON.parse(raw) as JobEnvelope

  if (!isJobName(job.name)) {
    await redis.send("XACK", STREAM, GROUP, entryId)
    await redis.send("XADD", "jobs:dead", "*", "job", raw, "error", `nama job tidak dikenal: ${job.name}`)
    return
  }

  // Gerbang idempotensi: pengiriman pertama yang memenangkan key ini yang mengeksekusi
  const claimed = await redis.send(
    "SET", `jobs:done:${job.idempotencyKey}`, consumer, "NX", "EX", "86400",
  )

  if (claimed === null) {
    await redis.send("XACK", STREAM, GROUP, entryId)
    return
  }

  try {
    await (handlers[job.name] as Handler<JobName>)(job.payload, job)
    await redis.send("XACK", STREAM, GROUP, entryId)
  } catch (error) {
    await scheduleRetry(job, String(error))
    await redis.send("XACK", STREAM, GROUP, entryId)
  }
}

async function scheduleRetry(job: JobEnvelope, error: string) {
  const attempts = job.attempts + 1

  if (attempts >= MAX_ATTEMPTS) {
    await redis.send("XADD", "jobs:dead", "*", "job", JSON.stringify(job), "error", error)
    return
  }

  const backoffMs = Math.min(2 ** attempts * 1000, 60000)
  const jitterMs = Math.floor(Math.random() * 1000)
  const dueAt = Date.now() + backoffMs + jitterMs

  await redis.send(
    "ZADD", DELAYED, String(dueAt), JSON.stringify({ ...job, attempts }),
  )
}
```

### Pump Retry Tertunda

```typescript
// src/queue/delayed.ts
import { redis } from "../redis"
import { STREAM, DELAYED } from "./types"

export async function pumpDelayed(): Promise<number> {
  const due = (await redis.send(
    "ZRANGEBYSCORE", DELAYED, "-inf", String(Date.now()), "LIMIT", "0", "100",
  )) as string[]

  let promoted = 0
  for (const member of due) {
    const removed = await redis.send("ZREM", DELAYED, member)
    if (Number(removed) === 0) continue // pump lain sudah mengambilnya
    await redis.send("XADD", STREAM, "*", "job", member)
    promoted += 1
  }

  return promoted
}
```

### Reclaim Entri Yatim

```typescript
// src/queue/reclaim.ts
import { redis } from "../redis"
import { GROUP, STREAM } from "./types"

export async function reclaimIdle(consumer: string, idleMs = 60000): Promise<number> {
  const result = (await redis.send(
    "XAUTOCLAIM", STREAM, GROUP, consumer, String(idleMs), "0-0", "COUNT", "20",
  )) as [string, Array<[string, string[]]>, string[]]

  const claimed = result[1] ?? []
  // Entri yang diambil alih mempertahankan jumlah percobaan: proses seperti pengiriman biasa
  return claimed.length
}
```

### Rangkaian Graceful Shutdown

```typescript
// src/worker.ts
import { redis } from "./redis"
import { runBatch } from "./queue/consumer"
import { pumpDelayed } from "./queue/delayed"
import { reclaimIdle } from "./queue/reclaim"

const consumer = `worker-${process.env.HOSTNAME ?? crypto.randomUUID()}`
const abort = new AbortController()

for (const signal of ["SIGTERM", "SIGINT"] as const) {
  process.on(signal, () => {
    // Hentikan pembacaan entri baru; batch yang sedang jalan diselesaikan lebih dulu
    abort.abort()
  })
}

async function main() {
  while (!abort.signal.aborted) {
    try {
      await runBatch(consumer)
      await reclaimIdle(consumer)
      await pumpDelayed()
      // Heartbeat agar platform bisa membedakan worker macet dan worker sibuk
      await redis.send("SET", `jobs:heartbeat:${consumer}`, String(Date.now()), "EX", "30")
    } catch (error) {
      console.error("kesalahan loop worker", error)
      await Bun.sleep(1000)
    }
  }

  console.log("worker selesai dikuras, keluar")
  redis.close()
}

main()
```

### Stack Pengembangan Lokal

```bash
# Jalankan Redis dengan konfigurasi ramah stream
docker run --rm -p 6379:6379 redis:7-alpine \
  redis-server --appendonly yes --appendfsync everysec

# Jalankan API dan worker sebagai dua proses terpisah
bun run --watch src/index.ts
bun run --watch src/worker.ts
```

```bash
# Periksa kondisi antrean
redis-cli XLEN jobs:ready
redis-cli XPENDING jobs:ready jobs:workers
redis-cli XAUTOCLAIM jobs:ready jobs:workers worker-diagnostic 60000 0-0 COUNT 10
redis-cli ZCARD jobs:delayed
redis-cli XLEN jobs:dead
redis-cli XRANGE jobs:dead - + COUNT 3
```

## Insight Penting

- Acknowledge selalu paling akhir: `XACK` adalah titik commit job. Mengakui sebelum efek samping diam-diam menurunkan at-least-once menjadi at-most-once dan menyembunyikan kehilangan sampai terjadi insiden.
- Idempotensi adalah batasan bisnis, bukan fitur antrean: gerbang `SET ... NX EX` ditambah unique constraint database pada idempotency key adalah yang membuat pengiriman ulang aman.
- Beri nama consumer per instance: satu nama consumer bersama menggabungkan semua worker ke satu pending list, dan deteksi entri yatim menjadi mustahil.
- Retry sebaiknya lewat sorted set tertunda: pembacaan ulang langsung mengubah dependensi yang memburuk menjadi hot loop; set berbasis score memberi exponential backoff dengan jitter hampir tanpa kode tambahan.
- Masukkan job setelah commit, tidak di dalam transaksi: job yang merujuk baris yang di-rollback adalah insiden yang dijamin terjadi dengan stack trace membingungkan.
- Jalankan worker sebagai proses sendiri: berbagi event loop dengan handler HTTP mengaitkan throughput antrean pada beban request dan mengubah setiap deploy menjadi pekerjaan yang hilang.
- Pantau usia idle pending tertua: lonjakan jumlah pending normal saat ada burst, tetapi satu entri idle sepuluh menit berarti consumer macet atau mati.
- Batasi ukuran stream dengan trim aproksimasi: `MAXLEN ~` menjaga memori tetap datar sambil menerima bahwa retensi bersifat aproksimasi; simpan apa pun yang perlu diaudit di dead letter stream.

## Langkah Berikutnya

- Tambahkan timeout per job memakai `AbortSignal.timeout` di dalam handler agar dependensi yang menggantung tidak menahan pending entry selamanya.
- Terapkan prioritas dengan memisahkan dua stream (`jobs:high`, `jobs:default`) dan membaca prioritas tinggi lebih dulu pada setiap iterasi loop.
- Pindahkan antrean menjadi paket plugin Elysia tersendiri dengan test double in-memory agar test route tidak perlu Redis.
- Pelajari Elysia.js Production Patterns Guide untuk graceful shutdown, health check, dan topologi deployment di sekitar desain worker ini.
- Baca Elysia.js Performance Tuning and Benchmarking Guide sebelum menambah worker, supaya perubahan throughput didasarkan pada pengukuran, bukan asumsi.

## Kesimpulan

Antrean job yang tahan lama pada dasarnya adalah kumpulan keputusan eksplisit tentang kegagalan. Redis Streams menyediakan primitif yang membuat keputusan itu bisa dinyatakan — posisi group, pending list, perintah reclaim — tetapi jaminannya berasal dari cara Anda memakainya: masukkan setelah commit, akui setelah efek samping, kendalikan pengiriman ulang dengan idempotency key, tunda retry, dan arahkan job yang habis percobaan ke tempat yang akan dilihat manusia.

Sistem yang dihasilkan cukup kecil untuk berjalan di satu instance Redis dan cukup benar bentuknya untuk tumbuh: worker tambahan berarti proses tambahan dengan nama consumer unik, dan rutin reclaim yang sama adalah yang menjaga antrean tetap jujur ketika salah satunya mati.
