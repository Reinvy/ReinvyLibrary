---
title: "Membangun Semantic Cache untuk Aplikasi LLM dengan Redis"
description: "Tutorial yang berfokus pada produksi untuk meng-cache respons LLM berdasarkan makna: indeks vektor Redis di atas embedding, kalibrasi ambang kesamaan, namespace per tenant dan model, batas kesegaran data, serta instrumentasi hit rate."
category: "database"
technology: "redis"
difficulty: "advanced"
type: "tutorial"
locale: "id"
---

# Membangun Semantic Cache untuk Aplikasi LLM dengan Redis

## Ringkasan

Ketika aplikasi Anda bertanya hal yang sama kepada model bahasa dalam tiga susunan kata yang sedikit berbeda, cache exact-match menyimpan tiga jawaban terpisah dan Anda membayar tiga kali. Tutorial ini membangun semantic cache di Redis yang menjawab berdasarkan makna, bukan kesamaan string: ia melakukan embedding pada prompt yang masuk, mencari di indeks vektor Redis untuk prompt yang pernah dijawab dan cukup dekat, lalu mengembalikan jawaban tersimpan sambil melaporkan tingkat kesamaan yang menjadi dasar hit tersebut. Sepanjang jalan Anda akan membuat skema indeks, mengalibrasi ambang kesamaan terhadap kumpulan probe berlabel, membatasi entri berdasarkan tenant, model, dan versi prompt, membatasi umur data, serta menginstrumentasi hit rate agar cache mampu membuktikan nilainya sendiri.

## Target Audiens

- Backend engineer yang menambahkan lapisan cache di depan API LLM dan lelah dengan kebetulan exact-match.
- Platform engineer yang ingin menekan biaya completion tanpa merancang ulang aplikasi.
- Developer tingkat menengah hingga mahir yang nyaman dengan Node.js, TypeScript, async/await, dan perintah Redis dasar.

## Prasyarat

- Pengetahuan kerja tentang hash Redis dan kedaluwarsa key (`HSET`, `EXPIRE`, `SCAN`).
- Instance Redis 8 (atau Redis Stack) dengan query engine tersedia: `docker run --rm -p 6379:6379 redis:8-alpine`.
- Node.js 20 atau lebih baru dengan paket `redis` (node-redis v4) dan `express`.
- Penyedia embedding, misalnya kunci API OpenAI dengan akses ke `text-embedding-3-small` (1536 dimensi).
- Keterbiasaan dengan vektor, cosine similarity, dan gagasan pencarian tetangga terdekat.

## Tujuan Pembelajaran

Setelah menyelesaikan tutorial ini, Anda akan dapat:

- Menjelaskan mengapa exact-match cache memiliki batas atas yang rendah pada trafik bahasa alami dan mengukur tambahan nilai dari semantic cache.
- Membuat indeks vektor Redis di atas dokumen hash dengan field tag, numerik, dan vektor.
- Menulis query KNN yang memfilter tenant, model, dan versi prompt sebelum memperingkat berdasarkan jarak.
- Mengalibrasi ambang kesamaan dari kumpulan probe berlabel alih-alih menebak sebuah angka.
- Membatasi umur data dengan kedaluwarsa key sekaligus filter kesegaran, dan menginvalidasi entri per tenant tanpa memindai key.
- Menginstrumentasi hit, miss, distribusi jarak, dan estimasi penghematan, serta menurunkan kualitas layanan secara anggun ketika cache tidak tersedia.

## Konteks dan Motivasi

Satu completion LLM berbiaya jauh lebih besar daripada satu perjalanan pulang-pergi Redis, dan sebagian besar pertanyaan produksi adalah pengulangan dengan susunan kata yang berbeda. "Bagaimana cara reset password?", "cara reset password gimana" dan "saya lupa password, cara resetnya bagaimana" adalah tiga key berbeda untuk cache string dan satu maksud yang sama bagi pembaca manusia. Pada trafik dukungan, dokumentasi, dan asisten pengetahuan internal, segelintir maksud yang sama datang ribuan kali sehari.

Obat yang jelas — exact-match cache ber-key prompt — mudah dibuat dan hampir tidak berguna sendirian: ia hanya menangkap pengulangan yang identik byte demi byte, yaitu sebagian kecil dari trafik nyata. Obat yang lebih kuat adalah menyimpan embedding prompt di samping jawabannya dan mengambil berdasarkan kesamaan vektor — tetapi semantic cache membawa mode kegagalannya sendiri: mengambil jawaban untuk pertanyaan yang *terdengar mirip* padahal membutuhkan jawaban berbeda. "Berapa paket saya sekarang?" dan "Berapa harga paket Pro?" berdekatan di ruang embedding dan tidak boleh berbagi jawaban cache.

Jadi masalah rekayasanya bukan "menambahkan indeks vektor". Masalahnya: bangun indeksnya, lalu buat keputusan untuk menyajikan jawaban cache menjadi konservatif, terukur, dan dapat dikembalikan. Tutorial ini memperlakukan ambang, namespace, dan metrik sebagai komponen kelas satu, bukan pemikiran belakangan.

## Konten Inti

### Mengapa Exact-Match Caching Gagal pada Trafik LLM

Exact-match cache adalah pencarian kamus atas string prompt. Hit rate-nya dibatasi oleh porsi trafik yang mengulang prompt secara verbatim. Dalam praktiknya tiga efek membuat porsi itu rendah:

- **Variasi permukaan**: kapitalisasi, tanda baca, kata pengisi, salah ketik, dan urutan kata mengubah key tanpa mengubah maksud.
- **Pergeseran template**: template prompt yang diedit minggu lalu membuat semua entri sebelum editan itu tidak pernah cocok, padahal pertanyaan di bawahnya sama.
- **Konteks multi-giliran**: pertanyaan yang sama di dalam percakapan panjang datang dengan prefiks berbeda dan tidak pernah cocok.

Semantic caching menukar sejumlah akurasi terbatas dengan lonjakan hit rate: alih-alih bertanya "apakah string ini sama?", ia bertanya "apakah ini cukup dekat secara makna, dan apakah berasal dari konteks yang sama?" Pertanyaan kedua membutuhkan pagar pengaman — batas jarak, filter namespace, dan jendela kesegaran — karena "cukup dekat" adalah keputusan yang dapat disetel, bukan fakta.

### Bagaimana Semantic Cache Memutuskan untuk Hit

Jalur lookup memiliki empat tahap, dan masing-masing dapat menolak kandidat. Keempatnya harus menerima sebelum sebuah jawaban disajikan:

- **Embedding**: ubah prompt yang masuk menjadi vektor float dengan panjang tetap menggunakan model yang sama yang menghasilkan vektor tersimpan.
- **Prafilter**: batasi kumpulan kandidat ke dokumen yang tag-nya cocok dengan tenant, model, dan versi prompt pemanggil, serta waktu pembuatannya berada di dalam jendela kesegaran.
- **Tetangga terdekat**: peringkat kandidat yang lolos berdasarkan cosine distance menggunakan pencarian KNN indeks, dengan meminta `k` kecil (tiga biasanya cukup untuk memeriksa beberapa kandidat).
- **Gerbang ambang**: terima kandidat terdekat hanya jika jaraknya pada atau di bawah batas terkalibrasi; jika tidak, anggap permintaan sebagai miss dan panggil model.

Tahap terakhir adalah tempat sebagian besar implementasi semantic cache salah. Indeks vektor selalu mengembalikan *sesuatu*; tetangga terdekat dari pertanyaan yang tidak berkaitan tetap tetangga, hanya jauh. Tanpa gerbang jarak eksplisit, cache diam-diam menyajikan jawaban salah pada tingkat tinggi, dan kegagalannya tak terlihat karena latensi respons tampak normal.

### Skema Indeks: Hash, Tag, dan Satu Field Vektor

Query engine Redis mengindeks hash (atau dokumen JSON) yang berbagi prefiks key. Setiap dokumen menyimpan prompt, jawaban, metadata untuk pemfilteran, dan embedding sebagai blob `FLOAT32` mentah. Skema lebih penting daripada query-nya, karena tipe field menentukan apa yang bisa difilter:

- `TEXT` untuk prompt asli, berguna untuk debugging dan pemeriksaan kata kunci hibrida.
- `NOINDEX` untuk teks jawaban yang disimpan: Anda mengambilnya, tidak pernah memfilternya, dan tidak mengindeksnya menghemat memori.
- `TAG` untuk `tenant`, `model`, dan `promptVersion` — field tag mendukung filter exact-match seperti `@tenant:{acme}` di dalam query KNN.
- `NUMERIC` dengan `SORTABLE` untuk `createdAt`, sehingga filter rentang dapat menegakkan batas umur keras.
- `VECTOR` dengan `TYPE FLOAT32`, dimensi tetap yang sesuai model embedding Anda, dan `DISTANCE_METRIC COSINE`.

Cosine distance di Redis dilaporkan sebagai `1 - cosine similarity`, jadi jarak `0` berarti arahnya identik dan `2` berarti berlawanan. Itulah sebabnya ambang pada kode di bawah terbaca "terima paling besar 0.10", yang berarti cosine similarity minimal 0.90.

Pilih algoritma secara sengaja: `FLAT` memberi recall eksak dengan memindai setiap vektor, cocok hingga beberapa puluhan ribu entri dan menjadi default yang tepat untuk lingkungan probe atau staging; `HNSW` membangun graf untuk lookup sub-milidetik pada jutaan entri, dengan konsekuensi recall perkiraan dan memori tambahan. Keduanya mendukung parameter `EF_RUNTIME` saat query di dalam klausa KNN untuk menukar recall dengan latensi per permintaan.

### Dimensi Embedding Menentukan Anggaran Memori

Setiap entri cache menyimpan embedding penuh, jadi dimensi mendominasi jejak memori. Vektor `float32` 1536 dimensi adalah 6.144 byte — sekitar 6 KB — sebelum teks jawaban disimpan. Satu juta entri karenanya sekitar 6 GB hanya untuk vektor, ditambah graf HNSW dan string jawaban.

Ada dua tuas untuk menjaga ini tetap wajar. Pertama, pilih model embedding yang lebih kecil bila domainnya memaafkan: model 384 dimensi memakai 1,5 KB per entri, seperempatnya. Kedua, sebagian model hosted menerima argumen `dimensions` (keluarga `text-embedding-3` menerimanya) yang memotong keluarannya. Jika Anda mengubah dimensi, Anda harus membangun ulang indeks, karena atribut `DIM` ditetapkan saat indeks dibuat — rencanakan dimensi sebelum entri pertama, bukan setelah sejuta entri.

### Mengalibrasi Ambang dengan Kumpulan Probe Berlabel

Ambang yang dipilih berdasarkan perasaan entah terlalu longgar (jawaban salah dari pertanyaan yang terdengar mirip) atau terlalu ketat (hit sedikit, indeks jadi sia-sia). Kalibrasi adalah latihan offline kecil yang cepat membayar dirinya dalam jam pertama:

- Susun kumpulan probe berisi 100 sampai 300 query nyata, masing-masing diberi label klaster maksud tempatnya berada.
- Untuk setiap probe, jalankan query KNN terhadap entri dari klaster *lain* untuk mengumpulkan jarak negatif, dan terhadap entri dari klasternya sendiri untuk mengumpulkan jarak positif.
- Sapu kandidat ambang dari 0.02 sampai 0.40 dan hitung false-hit rate (negatif yang diterima) serta recall (positif yang diterima) pada setiap langkah.
- Pilih ambang terbesar yang false-hit rate-nya tetap di bawah toleransi Anda — untuk cache jawaban yang dihadapi pelanggan sering kali di bawah satu persen, untuk pencarian dokumentasi internal mungkin lima persen.
- Jalankan ulang kalibrasi setiap kali model embedding, template prompt, atau korpus dokumen berubah secara berarti.

Dua pelajaran dari jalannya nyata: ambang yang aman bergantung pada model embedding, bukan pada domainnya, jadi jangan pernah menyalin angka antar model; dan biaya false hit bersifat asimetris — miss berbiaya satu completion, false hit berbiaya satu jawaban salah yang dikirim ke pengguna, jadi setel berdasarkan presisi lebih dulu.

### Namespace: Tenant, Model, dan Versi Prompt

Jarak mengukur makna, bukan hak akses. Tanpa filter, cache yang dipakai bersama dua pelanggan akan dengan senang hati menjawab pertanyaan tenant A dengan jawaban tersimpan milik tenant B, yang merupakan bug kebenaran sekaligus kebocoran data. Tag `tenant` karenanya adalah bagian wajib dari query, bukan opsional.

Alasan yang sama berlaku untuk `model` dan `promptVersion`. Jawaban yang dihasilkan model lebih murah sering lebih pendek daripada yang dijanjikan konfigurasi saat ini, dan jawaban dari template kemarin bisa bertentangan dengan instruksi hari ini. Beri tag keduanya, filter keduanya, dan perlakukan perubahan template sebagai namespace baru alih-alih peristiwa invalidasi — entri lama berhenti cocok dengan sendirinya dan kedaluwarsa secara alami.

Memfilter di dalam query KNN, bukan setelahnya, penting untuk kebenaran pada skala besar: dengan post-filtering, `k` hasil teratas bisa semuanya milik tenant lain dan Anda keliru menyimpulkan miss, atau lebih buruk, Anda melonggarkan filter dan membocorkan data.

### Kesegaran, Kedaluwarsa, dan Invalidasi

Semantic cache adalah cache, bukan sistem pencatatan, tetapi jawaban LLM tetap punya masa simpan. Dua kendali independen membatasi umur data:

- **Kedaluwarsa key**: tetapkan `EXPIRE` pada setiap hash agar Redis mengambil kembali memori dan entri hilang dari indeks. Key yang kedaluwarsa tidak diikutkan dalam hasil query, meskipun penghitungan indeks menyusul secara asinkron, jadi pantau ukuran indeks alih-alih mengasumsikan pemulihan instan.
- **Filter kesegaran**: klausa `@createdAt:[<since> +inf]` di query menegakkan umur maksimum keras meski TTL key lebih panjang, sehingga Anda dapat mempersingkat jendela efektif saat baca tanpa menulis ulang TTL pada jutaan key.

Invalidasi untuk satu tenant berjarak satu filter tag: jalankan penghapusan atas kecocokan `@tenant:{acme}` (dipaginasi dengan `LIMIT`), atau tulis entri baru di bawah tag `promptVersion` yang dinaikkan. Jangan gunakan `KEYS`; loop `SCAN` dengan `MATCH` pada prefiks tenant dapat diterima untuk endpoint admin, dan `DEL` per key selalu lebih murah daripada mengindeks ulang. Jika tenant sesekali butuh pembersihan penuh, pertahankan tata letak prefiks `semcache:<tenant>:<uuid>` agar pemindaian murah dan dapat dikembalikan.

### Apa yang Tidak Boleh Di-cache

Cache menjadi berbahaya ketika jawabannya bergantung pada keadaan yang tidak bisa dilihat cache. Kecualikan kategori berikut secara eksplisit alih-alih berharap ambang menyelamatkan Anda:

- **Jawaban personal atau terikat akun** — saldo, status pesanan, apa pun yang dihitung dari data pemanggil. Bahkan dengan tag tenant, satu tenant punya banyak pengguna; beri tag hash pengguna jika memang harus, atau lewati saja.
- **Jawaban sensitif waktu** — "berapa harga hari ini", "apakah layanan sedang gangguan", apa pun yang kebenarannya berubah lebih cepat daripada TTL.
- **Keluaran generatif dengan efek samping** — pemanggilan tool, rencana eksekusi kode, atau apa pun yang mungkin ditindaklanjuti pemanggil secara tak terbalikkan.
- **Penolakan, error, dan completion terpotong** — meng-cache generasi yang gagal mengubah gangguan sementara menjadi permanen.

Pola yang sederhana dan andal benar adalah flag `bypassCache` dari klien ditambah daftar larangan di sisi server untuk prompt yang cocok pola sensitif, serta jalur cepat exact-match (prompt ternormalisasi dalam key string biasa) yang diperiksa sebelum pencarian vektor — hit eksak gratis dan tidak boleh dijawab oleh lookup fuzzy.

### Perilaku Kegagalan dan Anggaran Latensi

Lookup cache yang melakukan embedding pada prompt menambahkan satu panggilan jaringan pada jalur miss. Ukurlah: endpoint embedding hosted biasanya menambah 50 sampai 150 ms, sedangkan model ONNX lokal bisa di bawah 15 ms. Terhadap completion 800 sampai 3.000 ms lookup itu murah, tetapi terhadap jalur hit cache yang cepat ia adalah biaya dominan, jadi beri batas waktu.

Perlakukan cache sebagai infrastruktur yang sepenuhnya opsional: bungkus lookup dan store dalam `try/catch`, balapkan lookup dengan timeout (100 ms adalah anggaran yang wajar), dan pada kegagalan apa pun anggap permintaan sebagai miss lalu naikkan penghitung error. Cache yang bisa menjatuhkan jalur permintaan lebih buruk daripada tanpa cache, dan perilaku fail-open itulah yang mencegah restart Redis menjadi gangguan layanan. Perhatikan juga bahwa completion yang di-streaming tidak bisa disajikan dari cache di tengah aliran: akumulasikan teks akhir, simpan setelah selesai, dan sajikan hit hanya sebagai respons utuh.

## Contoh Kode

### Persiapan Proyek

Contoh menggunakan node-redis v4 dengan TypeScript. Paket `redis` menyertakan sub-klien `ft` yang dipakai untuk manajemen indeks dan pencarian; tidak ada paket tambahan yang diperlukan.

```bash
mkdir semcache && cd semcache
npm init -y
npm install redis express
npm install -D typescript tsx @types/node @types/express
docker run --rm -d --name semcache-redis -p 6379:6379 redis:8-alpine
```

```typescript
// src/redis.ts
import { createClient } from 'redis';

export const redis = await createClient({
  url: process.env.REDIS_URL ?? 'redis://localhost:6379',
})
  .on('error', (err) => console.error('redis error', err))
  .connect();

export type CacheClient = typeof redis;
```

### Klien Embedding

Pembungkus minimal di atas endpoint embedding. Perhatikan bahwa vektor dikembalikan sebagai `Float32Array` dan dikonversi ke `Buffer` hanya di batas dengan Redis, sehingga bagian kode lain tidak perlu memikirkan urutan byte.

```typescript
// src/embed.ts
const EMBED_MODEL = process.env.EMBED_MODEL ?? 'text-embedding-3-small';

export async function embed(text: string): Promise<Float32Array> {
  const res = await fetch('https://api.openai.com/v1/embeddings', {
    method: 'POST',
    headers: {
      'content-type': 'application/json',
      authorization: `Bearer ${process.env.OPENAI_API_KEY}`,
    },
    body: JSON.stringify({ model: EMBED_MODEL, input: text, dimensions: 1024 }),
  });
  if (!res.ok) throw new Error(`embedding failed: ${res.status} ${await res.text()}`);
  const json = (await res.json()) as { data: { embedding: number[] }[] };
  return new Float32Array(json.data[0].embedding);
}
```

### Modul Semantic Cache

Modul ini menyimpan definisi indeks, escaper tag, dan dua operasi — lookup dan store — di satu tempat. Dimensi diteruskan ke pembuatan indeks dari konfigurasi embedding; mengubahnya kelak mengharuskan indeks dihapus dan dibangun ulang.

```typescript
// src/semantic-cache.ts
import { randomUUID } from 'node:crypto';
import { SchemaFieldTypes, VectorAlgorithms } from 'redis';
import { redis, type CacheClient } from './redis';
import { embed } from './embed';

const INDEX = 'idx:semcache';
const PREFIX = 'semcache:';
const DIMENSIONS = 1024;

export interface CacheScope {
  tenant: string;
  model: string;
  promptVersion: string;
}

export async function ensureIndex(client: CacheClient): Promise<void> {
  try {
    await client.ft.create(
      INDEX,
      {
        prompt: { type: SchemaFieldTypes.TEXT },
        response: { type: SchemaFieldTypes.TEXT, NOINDEX: true },
        model: { type: SchemaFieldTypes.TAG },
        tenant: { type: SchemaFieldTypes.TAG },
        promptVersion: { type: SchemaFieldTypes.TAG },
        createdAt: { type: SchemaFieldTypes.NUMERIC, SORTABLE: true },
        embedding: {
          type: SchemaFieldTypes.VECTOR,
          ALGORITHM: VectorAlgorithms.HNSW,
          TYPE: 'FLOAT32',
          DIM: DIMENSIONS,
          DISTANCE_METRIC: 'COSINE',
          M: 16,
          EF_CONSTRUCTION: 200,
        },
      },
      { ON: 'HASH', PREFIX: PREFIX },
    );
  } catch (err) {
    if (!String(err).includes('Index already exists')) throw err;
  }
}

export function escapeTag(value: string): string {
  return value.replace(/[\\,.<>{}[\]"':;!@#$%^&*()\-+=~ ]/g, (ch) => `\\${ch}`);
}

function toVectorBuffer(vec: Float32Array): Buffer {
  return Buffer.from(vec.buffer, vec.byteOffset, vec.byteLength);
}

export interface LookupOptions extends CacheScope {
  question: string;
  maxDistance: number;
  maxAgeSeconds: number;
  k?: number;
}

export interface CachedAnswer {
  response: string;
  distance: number;
  similarity: number;
  key: string;
}

export async function lookup(
  client: CacheClient,
  opts: LookupOptions,
): Promise<CachedAnswer | null> {
  const k = opts.k ?? 3;
  const since = Math.floor(Date.now() / 1000) - opts.maxAgeSeconds;
  const vector = toVectorBuffer(await embed(opts.question));

  const query =
    `(@tenant:{${escapeTag(opts.tenant)}} ` +
    `@model:{${escapeTag(opts.model)}} ` +
    `@promptVersion:{${escapeTag(opts.promptVersion)}} ` +
    `@createdAt:[${since} +inf]) ` +
    `=> [KNN ${k} @embedding $vec AS score]`;

  const res = await client.ft.search(INDEX, query, {
    PARAMS: { vec: vector },
    RETURN: ['response', 'score', 'createdAt'],
    SORTBY: 'score',
    DIALECT: 2,
    LIMIT: { from: 0, size: k },
  });

  for (const doc of res.documents) {
    const distance = Number(doc.value.score);
    if (distance <= opts.maxDistance) {
      return {
        response: doc.value.response,
        distance,
        similarity: 1 - distance,
        key: doc.id,
      };
    }
  }
  return null;
}

export interface StoreOptions extends CacheScope {
  question: string;
  answer: string;
  ttlSeconds: number;
}

export async function store(client: CacheClient, opts: StoreOptions): Promise<string> {
  const key = `${PREFIX}${opts.tenant}:${randomUUID()}`;
  const vector = toVectorBuffer(await embed(opts.question));

  await client.hSet(key, {
    prompt: opts.question,
    response: opts.answer,
    model: opts.model,
    tenant: opts.tenant,
    promptVersion: opts.promptVersion,
    createdAt: String(Math.floor(Date.now() / 1000)),
    embedding: vector,
  });
  await client.expire(key, opts.ttlSeconds);
  return key;
}
```

Jika versi klien Redis Anda mengubah buffer menjadi string pada `HSET`, tulis embedding dengan perintah mentah saja — field harus tiba sebagai byte aman-biner, dan vektor yang ter-encode UTF-8 merusak indeks secara diam-diam:

```typescript
await client.sendCommand([
  'HSET', key, 'embedding', toVectorBuffer(vector) as unknown as string,
]);
```

### Memasangnya ke Handler Express

Handler menjaga cache tetap di luar jalur kritis: ia memeriksa jalur cepat exact-match lebih dulu, lalu lookup vektor dengan timeout, dan jatuh ke model pada miss atau error apa pun. Hanya jawaban yang selesai dan tidak kosong yang disimpan.

```typescript
// src/server.ts
import express from 'express';
import { redis } from './redis';
import { ensureIndex, lookup, store, type CacheScope } from './semantic-cache';

const app = express();
app.use(express.json());

const MODEL = 'gpt-4o-mini';
const PROMPT_VERSION = 'faq-v3';
const MAX_DISTANCE = 0.11; // cosine similarity >= 0.89
const MAX_AGE_SECONDS = 24 * 60 * 60;
const TTL_SECONDS = 7 * 24 * 60 * 60;

await ensureIndex(redis);

function withTimeout<T>(p: Promise<T>, ms: number): Promise<T> {
  return Promise.race([
    p,
    new Promise<T>((_, reject) => setTimeout(() => reject(new Error('timeout')), ms)),
  ]);
}

app.post('/answer', async (req, res) => {
  const { question, tenant, bypassCache } = req.body as {
    question: string;
    tenant: string;
    bypassCache?: boolean;
  };
  const scope: CacheScope = { tenant, model: MODEL, promptVersion: PROMPT_VERSION };

  if (!bypassCache) {
    try {
      const hit = await withTimeout(
        lookup(redis, {
          ...scope,
          question,
          maxDistance: MAX_DISTANCE,
          maxAgeSeconds: MAX_AGE_SECONDS,
        }),
        100,
      );
      if (hit) {
        await redis.incr('semcache:stats:hit');
        res.setHeader('x-cache', 'HIT');
        res.setHeader('x-cache-similarity', hit.similarity.toFixed(3));
        return res.json({ answer: hit.response });
      }
    } catch (err) {
      await redis.incr('semcache:stats:error');
      console.warn('cache lookup failed, falling through', err);
    }
  }

  const answer = await generate(question); // panggilan completion Anda, non-streaming
  res.setHeader('x-cache', 'MISS');
  await redis.incr('semcache:stats:miss');

  if (answer.trim().length > 0) {
    try {
      await store(redis, { ...scope, question, answer, ttlSeconds: TTL_SECONDS });
    } catch (err) {
      console.warn('cache store failed', err);
    }
  }
  res.json({ answer });
});

app.listen(3000, () => console.log('listening on :3000'));
```

### Mengalibrasi Ambang dari Probe

Jalankan sapuan secara offline terhadap kumpulan probe berlabel. Skrip di bawah mengasumsikan `probes` adalah array berisi `{ question, cluster }`, dengan `cluster` mengidentifikasi maksud; positif berasal dari klaster yang sama dan negatif dari klaster berbeda. Keluarannya adalah tabel yang Anda baca dari atas ke bawah, memilih baris terakhir yang masih berada di bawah anggaran false hit Anda.

```typescript
// src/calibrate.ts
import { redis } from './redis';
import { lookup, store } from './semantic-cache';

interface Probe {
  question: string;
  cluster: string;
}

export async function calibrate(probes: Probe[], scope: { tenant: string; model: string; promptVersion: string }) {
  // Isi cache dengan satu pertanyaan perwakilan tiap klaster.
  const seen = new Set<string>();
  for (const p of probes) {
    if (seen.has(p.cluster)) continue;
    seen.add(p.cluster);
    await store(redis, { ...scope, question: p.question, answer: `[${p.cluster}]`, ttlSeconds: 3600 });
  }

  const rows: string[] = [];
  for (const threshold of [0.05, 0.08, 0.11, 0.14, 0.18, 0.22, 0.28]) {
    let truePositives = 0;
    let falsePositives = 0;
    let positives = 0;
    let negatives = 0;

    for (const p of probes) {
      const match = await lookup(redis, {
        ...scope,
        question: p.question,
        maxDistance: threshold,
        maxAgeSeconds: 3600,
        k: 3,
      });
      const sameCluster = match?.response === `[${p.cluster}]`;
      if (sameCluster) truePositives += 1;
      else if (match) falsePositives += 1;

      // Klasifikasi probe itu sendiri dipakai untuk akuntansi recall.
      // Probe yang termasuk klaster yang diisi dihitung sebagai positif.
      if (seen.has(p.cluster)) positives += 1;
      else negatives += 1;
    }

    const recall = positives === 0 ? 0 : truePositives / positives;
    const falseHitRate = negatives === 0 ? 0 : falsePositives / negatives;
    rows.push(
      `threshold=${threshold.toFixed(2)} precision=${(truePositives / Math.max(1, truePositives + falsePositives)).toFixed(3)} ` +
        `recall=${recall.toFixed(3)} falseHitRate=${falseHitRate.toFixed(3)}`,
    );
  }
  console.log(['threshold sweep', ...rows].join('\n'));
}
```

### Memverifikasi Indeks dan Hit Rate

Pemeriksaan operasional tempatnya di runbook, bukan di sesi debugging pukul dua pagi. Perintah berikut mencakup empat pertanyaan yang sesungguhnya akan Anda ajukan: apakah indeks sehat, berapa memori yang dipakainya, apakah penulisan masuk, dan apakah hit rate sesuai janji model penghematan biaya.

```bash
# Kesehatan indeks: jumlah dokumen, persen terindeks, jejak memori
redis-cli FT.INFO idx:semcache

# Query KNN mentah untuk payload vektor yang diketahui (blob biner tidak ditampilkan)
redis-cli FT.SEARCH idx:semcache "@tenant:{acme} => [KNN 3 @embedding \$vec AS score]" \
  PARAMS 2 vec "<binary>" DIALECT 2

# Populasi cache dan penghitung hit/miss
redis-cli --scan --pattern 'semcache:acme:*' | wc -l
redis-cli MGET semcache:stats:hit semcache:stats:miss semcache:stats:error

# Memori vektor versus teks jawaban, serta tekanan eviction
redis-cli INFO memory | grep -E "used_memory_human|maxmemory_human"
redis-cli INFO stats | grep evicted_keys
```

## Insight Penting

- **Indeks vektor selalu mengembalikan tetangga, jadi ambang adalah cache-nya**: tanpa gerbang jarak, cache menyajikan jawaban salah sambil tampak sehat. Pasang gerbang berdasarkan jarak, dan ambil angkanya dari sapuan berlabel bukan intuisi.
- **Filter di dalam klausa KNN, jangan setelahnya**: post-filtering pada `k` tetangga teratas merusak isolasi tenant dan mengubah hit yang sah menjadi miss palsu. Beri tag `tenant`, `model`, dan `promptVersion` lalu masukkan ketiganya ke query.
- **Dimensi adalah keputusan memori yang diambil sekali**: 1536 dimensi berbiaya sekitar 6 KB per entri, 1024 sekitar 4 KB, 384 sekitar 1,5 KB. `DIM` ditetapkan saat indeks dibuat, jadi mengganti model embedding kelak berarti indeks paralel dan pengisian ulang, bukan `ALTER`.
- **Pisahkan jalur exact-match dan semantik**: kesamaan string ternormalisasi itu gratis dan eksak; periksa lebih dulu agar jalur fuzzy tidak pernah menjawab pertanyaan yang bisa dijawab jalur eksak.
- **Batasi umur data dua kali**: TTL mengambil kembali memori, filter `createdAt` membatasi umur jawaban saat baca. Keduanya murah; salah satu saja menyisakan mode kegagalan terbuka.
- **Jangan pernah meng-cache jawaban personal, sensitif waktu, atau berefek samping**: semantic cache tidak bisa melihat keadaan akun pemanggil, dan penolakan atau completion terpotong yang di-cache mengubah gangguan sementara menjadi permanen.
- **Fail open, dan beri batas waktu pada lookup**: balapkan lookup dengan anggaran 100 ms, hitung error, lalu jatuh ke model. Panggilan embedding, bukan Redis, yang mendominasi jalur miss — model embedding lokal layak dipertimbangkan bila latensi jalur hit penting.
- **Buktikan cache dengan metrik, bukan klaim**: lacak hit, miss, error, distribusi jarak dari hit yang disajikan, dan tingkat jempol-bawah pada jawaban cache. Jika anggaran false hit terlampaui, perbaikannya adalah ambang lebih ketat atau namespace lebih sempit, bukan menulis ulang kode.
- **Streaming dan caching tidak bercampur di tengah jalan**: akumulasikan jawaban yang selesai dan simpan setelah aliran ditutup; sajikan hit hanya sebagai respons utuh.

## Langkah Berikutnya

- Baca [Panduan Pola Caching Redis](../guides/redis-caching-patterns-guide.md) untuk kosakata invalidasi dan perlindungan stampede yang berlaku tanpa perubahan pada semantic cache.
- Kerjakan [Silabus Rekayasa Pencarian Redis](../syllabi/redis-search-engineering-syllabus.md) untuk mendalami pencarian hibrida, analyzer, dan peringkat saat query.
- Jaga indeks tetap sehat dengan [Cheatsheet Observabilitas Redis](../cheatsheets/redis-observability-cheatsheet.md) dan panduan memori di [Panduan Penyetelan Performa Redis](../guides/redis-performance-tuning-guide.md).
- Tinjau [Cheatsheet Modul Redis](../cheatsheets/redis-modules-cheatsheet.md) untuk rujukan tingkat perintah di balik tipe vektor dan pencarian yang dipakai di sini.
- Jelajahi [Silabus Pola Microservices Redis](../syllabi/redis-microservices-patterns-syllabus.md) untuk menempatkan lapisan cache bersama di antara layanan.

## Kesimpulan

Semantic cache mengubah trafik berulang pada endpoint LLM menjadi pembacaan Redis, dan alasan ia bekerja juga alasan ia butuh disiplin: kesamaan adalah gradien, dan di suatu titik pada gradien itu jawaban cache berhenti menjadi jawaban yang benar. Bangunan dalam tutorial ini menjaga keputusan itu tetap eksplisit — indeks vektor di atas hash dengan field tag untuk tenant, model, dan versi prompt; query KNN yang memfilter sebelum memperingkat; ambang yang diturunkan dari sapuan berlabel; dan dua batas umur data yang independen. Di sekeliling inti itu ada kebiasaan operasional yang menjaganya waras: jalur cepat exact-match, daftar eksplisit hal yang tidak boleh di-cache, lookup fail-open dengan timeout keras, dan penghitung yang membiarkan hit rate serta false-hit rate berdebat di dasbor alih-alih di tinjauan insiden. Jika semua itu benar, cache membayar dirinya di hari pertama; jika dilewati, ia diam-diam mengirim jawaban salah dengan latensi yang mengesankan.
