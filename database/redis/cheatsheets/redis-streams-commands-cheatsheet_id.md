---
title: "Cheat Sheet Perintah Redis Streams dan Consumer Group"
description: "Referensi perintah Redis Streams — menambah dan membaca entri, siklus hidup consumer group, pending entries list, klaim dan autoclaim, trimming dan retensi, serta perintah introspeksi yang dipakai saat triage."
category: "database"
technology: "redis"
difficulty: "advanced"
type: "cheatsheet"
locale: "id"
---

# Cheat Sheet Perintah Redis Streams dan Consumer Group

Stream adalah log append-only dengan lapisan group di atasnya: entri membawa ID `<milidetik>-<urutan>`, setiap consumer group punya kursor sendiri, dan setiap consumer di dalam group menyimpan pending entries list (PEL) berisi entri yang sudah diserahkan tetapi belum diakui. Sebagian besar insiden produksi pada tipe data ini terjadi di lapisan group, bukan di log-nya — consumer yang macet membuat entri menggantung selamanya, trimming menghapus entri yang masih ditunjuk retry, atau kursor group berpindah ke posisi yang tidak bisa dijelaskan siapa pun. Cheat sheet ini adalah referensi tingkat perintah untuk lapisan tersebut: sintaks setiap perintah berawalan X, flag yang mengubah semantik pengiriman, dan panggilan introspeksi yang menjelaskan kenapa angka lag terus naik.

## Tabel Referensi Cepat

| Aksi | Perintah | Deskripsi |
|------|----------|-----------|
| Tambah entri | `XADD orders * event order.created` | ID dibuat otomatis, satu entri ditambahkan |
| Tambah dengan ID eksplisit | `XADD orders 1735689600000-0 event order.created` | ID sendiri, harus lebih besar dari ID terakhir |
| Tambah sekaligus batasi panjang | `XADD orders MAXLEN ~ 100000 * event order.created` | Trim kira-kira ke 100 ribu entri dalam satu panggilan |
| Tambah tanpa membuat key | `XADD orders NOMKSTREAM * event order.created` | Gagal jika stream belum ada, bukan membuatnya |
| Hitung entri | `XLEN orders` | Jumlah entri yang tersimpan sekarang |
| Baca rentang | `XRANGE orders - + COUNT 10` | Dari terlama ke terbaru, dibatasi jumlah |
| Baca rentang terbalik | `XREVRANGE orders + - COUNT 10` | Terbaru lebih dulu |
| Baca mulai dari timestamp | `XRANGE orders 1735689600000 +` | Mulai dari entri pertama pada atau setelah milidetik itu |
| Batas eksklusif | `XRANGE orders (1735689600000-0 +` | ID batasnya sendiri dilewati |
| Baca entri baru, blocking | `XREAD BLOCK 5000 STREAMS orders $` | Tunggu sampai lima detik untuk entri setelah ujung sekarang |
| Baca dari awal | `XREAD STREAMS orders 0` | Putar ulang seluruh log, tanpa blocking |
| Buat group di ujung | `XGROUP CREATE orders workers $ MKSTREAM` | Hanya entri baru yang bisa dikirim; key dibuat jika belum ada |
| Buat group di awal | `XGROUP CREATE orders workers 0` | Riwayat yang sudah ada juga bisa dikirim |
| Geser kursor group | `XGROUP SETID orders workers 0` | Mundur atau lompat, entri pending tidak tersentuh |
| Daftarkan consumer | `XGROUP CREATECONSUMER orders workers worker-2` | Consumer idle dibuat sebelum pembacaan pertamanya |
| Hapus consumer | `XGROUP DELCONSUMER orders workers worker-2` | Consumer hilang; entri pending-nya jadi tidak bisa diklaim |
| Hancurkan group | `XGROUP DESTROY orders workers` | Group beserta pending entries list-nya dihapus |
| Baca sebagai consumer | `XREADGROUP GROUP workers c1 COUNT 10 STREAMS orders >` | Kirim entri yang belum pernah dikirim ke consumer mana pun |
| Baca riwayat pending sendiri | `XREADGROUP GROUP workers c1 STREAMS orders 0` | Baca ulang isi PEL consumer ini |
| Baca tanpa PEL | `XREADGROUP GROUP workers c1 NOACK STREAMS orders >` | Pengiriman at-most-once; tidak ada yang perlu diakui |
| Akui entri | `XACK orders workers 1735689600000-0` | Keluarkan entri dari PEL group |
| Ringkasan pending | `XPENDING orders workers` | Jumlah, rentang ID, dan pembagian per consumer |
| Detail pending | `XPENDING orders workers - + 10` | Sepuluh entri pending tertua dengan pemilik dan hitungan pengiriman |
| Filter idle pending | `XPENDING orders workers IDLE 60000 - + 10` | Hanya entri yang idle minimal 60 detik |
| Klaim entri macet | `XCLAIM orders workers c2 60000 1735689600000-0` | Pindahkan kepemilikan setelah idle minimum |
| Klaim, hanya ID | `XCLAIM orders workers c2 60000 1735689600000-0 JUSTID` | Tanpa payload field dan tanpa menambah hitungan pengiriman |
| Autoclaim satu batch | `XAUTOCLAIM orders workers c2 60000 0-0 COUNT 100` | Pindai PEL dan ambil tiap entri basi, maksimal 100 |
| Trim berdasarkan panjang | `XTRIM orders MAXLEN ~ 100000` | Batas entri kira-kira, memangkas seluruh macro node |
| Trim berdasarkan ID | `XTRIM orders MINID ~ 1735689600000` | Buang semua yang lebih tua dari sebuah ID |
| Hapus entri tertentu | `XDEL orders 1735689600000-0` | Hapus entri tanpa menggeser last-generated-id |
| Selaraskan stream | `XSETID orders 1735689600000-0` | Pulihkan penghitung ID pada stream yang dibangun ulang |
| Ringkasan stream | `XINFO STREAM orders` | Panjang, ID, entri pertama dan terakhir, jumlah group |
| Tampilan stream mendalam | `XINFO STREAM orders FULL COUNT 5` | PEL dan state consumer setiap group |
| Tampilan group | `XINFO GROUPS orders` | Kursor, jumlah pending, entries-read, dan lag per group |
| Tampilan consumer | `XINFO CONSUMERS orders workers` | Jumlah pending dan waktu idle per consumer |
| Akui dan hapus | `XACKDEL orders workers ACKED IDS 1 1735689600000-0` | Redis 8.2+: akui lalu hapus setelah semua group mengakui |
| Hapus bersyarat | `XDELEX orders DELREF IDS 1 1735689600000-0` | Redis 8.2+: hapus sekaligus buang referensi PEL |

## Perintah Umum

### Menambahkan entri

```bash
# ID otomatis — "<milidetik>-<urutan>"; kutip * agar shell tidak mengekspansinya
redis-cli XADD orders '*' event order.created total 4200

# ID eksplisit — harus lebih besar dari last-generated-id saat ini
redis-cli XADD orders 1735689600000-0 event order.created total 4200

# Batasi dan tambah dalam satu panggilan; MAXLEN ~ memangkas node utuh, jadi panjangnya kira-kira
redis-cli XADD orders MAXLEN '~' 100000 '*' event order.created total 4200

# Jangan membuat key bila belum ada
redis-cli XADD orders NOMKSTREAM '*' event order.created total 4200

# ID yang lebih kecil dari entri terakhir ditolak — ini yang terlihat saat jam mundur
redis-cli XADD orders 1-1 event test
# => ERR The ID specified in XADD is equal or smaller than the target stream top item
```

### Membaca rentang

```bash
# Terlama lebih dulu, dibatasi
redis-cli XRANGE orders - + COUNT 10

# Terbaru lebih dulu
redis-cli XREVRANGE orders + - COUNT 5

# ID milidetik tanpa urutan berarti "<ms>-0"
redis-cli XRANGE orders 1735689600000 +

# Batas eksklusif — ID itu sendiri dilewati
redis-cli XRANGE orders '(1735689600000-0' +

# Entri yang tersimpan sekarang
redis-cli XLEN orders
```

### Bacaan blocking dan non-blocking

```bash
# Tunggu sampai lima detik untuk entri yang masuk setelah panggilan ini ($ = ujung sekarang)
redis-cli XREAD COUNT 50 BLOCK 5000 STREAMS orders '$'

# Putar ulang seluruh log tanpa blocking
redis-cli XREAD STREAMS orders 0

# Dua stream dalam satu panggilan — satu ID per key, sesuai urutan
redis-cli XREAD BLOCK 5000 STREAMS orders payments '$' '$'

# Blocking tanpa batas waktu (di worker, pakai timeout agar shutdown tetap responsif)
redis-cli XREAD BLOCK 0 STREAMS orders '$'
```

### Siklus hidup consumer group

```bash
# Kursor di ujung, key dibuat bila belum ada
redis-cli XGROUP CREATE orders workers '$' MKSTREAM

# Kursor di awal — semua entri yang sudah ada bisa dikirim
redis-cli XGROUP CREATE orders workers 0

# Geser kursor tanpa menyentuh entri pending
redis-cli XGROUP SETID orders workers 0

# Daftarkan consumer lebih dulu
redis-cli XGROUP CREATECONSUMER orders workers worker-2

# Hapus consumer — entri pending-nya jadi tidak bisa diklaim, jadi kuras atau klaim dulu
redis-cli XGROUP DELCONSUMER orders workers worker-2

# Hapus group beserta pending entries list-nya
redis-cli XGROUP DESTROY orders workers
```

### Bacaan consumer

```bash
# ">" berarti entri yang belum pernah dikirim ke consumer mana pun di group ini
redis-cli XREADGROUP GROUP workers worker-1 COUNT 10 BLOCK 5000 STREAMS orders '>'

# ID lain mengembalikan riwayat pending consumer ini sendiri, bukan entri baru
redis-cli XREADGROUP GROUP workers worker-1 STREAMS orders 0

# At-most-once: dikirim tanpa masuk PEL, jadi tidak ada yang perlu diakui
redis-cli XREADGROUP GROUP workers worker-1 NOACK STREAMS orders '>'
```

### Mengakui dan memeriksa pending list

```bash
# Mengembalikan berapa entri yang keluar dari PEL
redis-cli XACK orders workers 1735689600000-0
redis-cli XACK orders workers 1735689600000-0 1735689600001-0

# Bentuk ringkasan: total pending, ID terkecil dan terbesar, hitungan per consumer
redis-cli XPENDING orders workers

# Bentuk panjang: sepuluh entri pending tertua, consumer mana pun
redis-cli XPENDING orders workers - + 10

# Hanya entri yang idle minimal 60 detik
redis-cli XPENDING orders workers IDLE 60000 - + 10

# Dibatasi satu consumer
redis-cli XPENDING orders workers - + 10 worker-1

# Telusuri PEL dengan ID awal eksklusif
redis-cli XPENDING orders workers '(1735689600000-0' + 10
```

### Klaim dan autoclaim

```bash
# Ambil alih entri yang idle minimal 60 detik
redis-cli XCLAIM orders workers worker-2 60000 1735689600000-0

# Hanya ID — lebih murah, dan hitungan pengiriman tidak bertambah
redis-cli XCLAIM orders workers worker-2 60000 1735689600000-0 JUSTID

# Klaim entri yang payload-nya sudah dibuang trimming atau XDEL
redis-cli XCLAIM orders workers worker-2 60000 1735689600000-0 FORCE JUSTID

# Telusuri PEL dari awal, klaim apa pun yang idle 60 detik atau lebih
redis-cli XAUTOCLAIM orders workers worker-2 60000 0-0 COUNT 100

# Bentuk balasan: [kursor-berikutnya, entri, deleted-ids]; berhenti saat kursor kembali 0-0
redis-cli XAUTOCLAIM orders workers worker-2 60000 0-0 COUNT 100 JUSTID
```

### Trimming, penghapusan, dan manajemen ID

```bash
# Batas kira-kira — memangkas macro node utuh, murah, bisa melewati ambang
redis-cli XTRIM orders MAXLEN '~' 100000

# Batas tepat — menulis ulang node, jauh lebih mahal saat beban tulis tinggi
redis-cli XTRIM orders MAXLEN 100000

# Batasi pekerjaan per panggilan; LIMIT hanya diterima bersama ~
redis-cli XTRIM orders MAXLEN '~' 100000 LIMIT 1000

# Buang semua yang lebih tua dari sebuah ID
redis-cli XTRIM orders MINID '~' 1735689600000

# Hapus entri tertentu — XLEN turun, last-generated-id tidak bergeser
redis-cli XDEL orders 1735689600000-0 1735689600001-0

# Majukan last-generated-id setelah restore atau perbaikan ID
redis-cli XSETID orders 1735689600000-0
```

### Introspeksi dan triage

```bash
# length, last-generated-id, max-deleted-entry-id, entries-added, entri pertama dan terakhir
redis-cli XINFO STREAM orders

# Tampilan penuh: PEL dan consumer setiap group (dibatasi COUNT)
redis-cli XINFO STREAM orders FULL COUNT 10

# Per group: consumers, pending, last-delivered-id, entries-read, lag
redis-cli XINFO GROUPS orders

# Per consumer: jumlah pending dan waktu idle dalam milidetik
redis-cli XINFO CONSUMERS orders workers

# Semua key stream di database
redis-cli --scan --pattern 'orders:*'

# Memori yang dipakai satu key stream
redis-cli MEMORY USAGE orders
```

### Helper khusus versi

```bash
# Redis 8.2+: akui dan hapus dalam satu panggilan; ACKED hanya menghapus setelah semua group mengakui
redis-cli XACKDEL orders workers ACKED IDS 1 1735689600000-0

# Redis 8.2+: hapus sekaligus buang referensi PEL (KEEPREF adalah default setara XDEL)
redis-cli XDELEX orders DELREF IDS 1 1735689600000-0

# Redis 8.2+: hapus hanya entri yang sudah diakui semua group
redis-cli XDELEX orders ACKED IDS 1 1735689600000-0
```

## Potongan Kode

### Producer dengan batas ukuran (Node.js, ioredis)

```javascript
const Redis = require('ioredis');
const redis = new Redis({ host: '127.0.0.1', port: 6379 });

const STREAM = 'orders';
const MAXLEN = 200000;

async function publish(payload) {
  // MAXLEN ~ menjaga stream tetap terbatas tanpa menunggu trimming yang tepat
  return redis.xadd(
    STREAM,
    'MAXLEN', '~', MAXLEN,
    '*',
    'event', payload.type,
    'data', JSON.stringify(payload)
  );
}
```

### Bootstrap group yang idempoten

```javascript
async function ensureGroup(stream, group, from = '0') {
  try {
    // '0' memutar ulang riwayat, '$' mulai di ujung, MKSTREAM membuat key bila belum ada
    await redis.xgroup('CREATE', stream, group, from, 'MKSTREAM');
  } catch (err) {
    // BUSYGROUP berarti group sudah ada — satu-satunya error yang layak diabaikan
    if (!err.message.includes('BUSYGROUP')) throw err;
  }
}
```

### Loop consumer dengan blocking read

```javascript
const GROUP = 'workers';
const CONSUMER = `worker-${process.pid}`;
let stopping = false;

async function consume() {
  while (!stopping) {
    const reply = await redis.xreadgroup(
      'GROUP', GROUP, CONSUMER,
      'COUNT', 50,
      'BLOCK', 5000,
      'STREAMS', STREAM, '>'
    );

    // Balasan null berarti blok waktunya habis — di sinilah flag shutdown diperiksa
    if (!reply) continue;

    for (const [, entries] of reply) {
      for (const [id, fields] of entries) {
        await handle(id, fields);
        await redis.xack(STREAM, GROUP, id);
      }
    }
  }
}
```

### Reaper dengan XAUTOCLAIM

```javascript
async function reap(minIdleMs = 60000) {
  // Penelusuran kursor: XAUTOCLAIM melanjutkan dari sebuah ID, jadi ulangi sampai 0-0
  let cursor = '0-0';
  do {
    const [next, entries, deleted] = await redis.xautoclaim(
      'orders', 'workers', `reaper-${process.pid}`,
      minIdleMs, cursor,
      'COUNT', 100
    );

    for (const [id, fields] of entries) {
      await handle(id, fields);
      await redis.xack('orders', 'workers', id);
    }

    // deleted-ids berisi entri pending yang payload-nya sudah tidak ada di stream
    if (deleted.length) console.log('entri pending tanpa payload', deleted.length);
    cursor = next;
  } while (cursor !== '0-0');
}
```

### Deteksi dead-letter dari detail pending

```javascript
const DEAD_LETTER_AFTER = 5;

async function deadLetterPoison() {
  // Baris XPENDING bentuk panjang: [id, consumer, idle-ms, hitungan-pengiriman]
  const pending = await redis.xpending('orders', 'workers', '-', '+', 100);

  for (const [id, owner, idleMs, deliveries] of pending) {
    if (deliveries < DEAD_LETTER_AFTER) continue;

    await redis.xadd(
      'orders:dead-letter', '*',
      'id', id,
      'owner', owner,
      'idle_ms', String(idleMs),
      'deliveries', String(deliveries)
    );
    await redis.xack('orders', 'workers', id);
  }
}
```

### Snapshot lag untuk setiap group

```javascript
function toObject(pairs) {
  const out = {};
  for (let i = 0; i < pairs.length; i += 2) out[pairs[i]] = pairs[i + 1];
  return out;
}

async function groupLag(stream) {
  // Panggilan mentah agar balasan pasangan key/value diurai eksplisit, lepas dari versi klien
  const rows = await redis.call('XINFO', 'GROUPS', stream);

  return rows.map((row) => {
    const group = toObject(row);
    return {
      name: group.name,
      pending: Number(group.pending),
      // lag bernilai null bila kursor digeser melewati entri yang sudah dihapus atau di-trim
      lag: group.lag === null ? null : Number(group.lag),
      cursor: group['last-delivered-id']
    };
  });
}
```

### Tuning node stream di sisi server

```text
# redis.conf — berapa entri yang muat dalam satu macro node stream (nilai bawaan)
stream-node-max-entries 100
stream-node-max-bytes 4096

# Trimming kira-kira membebaskan node utuh, jadi node lebih kecil membebaskan memori
# dalam langkah lebih halus; harganya lebih banyak radix-tree node per stream.
```

### Scope ACL untuk namespace stream

```bash
# Producer: hanya append dan baca, dibatasi namespace orders
redis-cli ACL SETUSER stream-producer on '>producerpass' '~orders:*' +@stream -@dangerous

# Worker: sama ditambah XGROUP, XACK, XCLAIM dan XAUTOCLAIM, semuanya di dalam @stream
redis-cli ACL SETUSER stream-worker on '>workerpass' '~orders:*' +@stream -@dangerous
```
