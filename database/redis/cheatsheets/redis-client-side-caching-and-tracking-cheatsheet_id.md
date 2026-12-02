---
title: "Cheat Sheet Caching Sisi Klien dan CLIENT TRACKING Redis"
description: "Referensi perintah untuk mode tracking Redis, invalidasi push RESP3, perutean redirect, broadcast per prefix, serta perilaku memori dan kegagalannya di balik cache in-process yang koheren."
category: "database"
technology: "redis"
difficulty: "advanced"
type: "cheatsheet"
locale: "id"
---

# Cheat Sheet Caching Sisi Klien dan CLIENT TRACKING Redis

Notifikasi keyspace mengirim event ke siapa pun yang berlangganan — server tidak tahu klien mana yang menyimpan key apa di memorinya sendiri. Client tracking membalik hubungan itu: server mengingat key mana yang dibaca oleh setiap koneksi, dan ketika salah satu key tersebut berubah, server mengirim invalidasi langsung ke koneksi itu. Hasilnya adalah cache di dalam proses aplikasi yang tetap koheren tanpa polling, tanpa menebak TTL, dan tanpa menyiarkan setiap penulisan ke seluruh armada. Cheat sheet ini adalah referensi operasionalnya: tiga mode tracking, apa yang diubah RESP3, cara merutekan invalidasi ketika klien Anda belum bisa bicara RESP3, berapa biaya tabel tracking, dan di titik mana jaminan koherensinya diam-diam berhenti berlaku.

## Tabel Referensi Cepat

| Aksi | Perintah | Deskripsi |
|------|----------|-----------|
| Naikkan koneksi ke RESP3 | `HELLO 3` | Push frame menjadi mungkin di koneksi ini |
| Mulai melacak pembacaan | `CLIENT TRACKING ON` | Mode default: ingat setiap key yang dibaca koneksi ini |
| Hentikan pelacakan | `CLIENT TRACKING OFF` | Membuang entri tabel milik koneksi ini |
| Periksa flag aktif | `CLIENT TRACKINGINFO` | Flag mode, target redirect, prefix terdaftar |
| Lacak satu pembacaan secara sengaja | `CLIENT CACHING YES` | Mode opt-in: hanya berlaku untuk perintah berikutnya |
| Lewatkan satu pembacaan | `CLIENT CACHING NO` | Mode opt-out: hanya berlaku untuk perintah berikutnya |
| Lacak per namespace | `CLIENT TRACKING ON BCAST PREFIX user:` | Invalidasi untuk semua key di bawah prefix tersebut |
| Rutekan invalidasi ke koneksi lain | `CLIENT TRACKING ON REDIRECT 42` | Kirim ke koneksi 42, bukan ke koneksi ini |
| Cari id koneksi sendiri | `CLIENT ID` | Id numerik yang dipakai `REDIRECT` |
| Cek target redirect | `CLIENT GETREDIR` | Bernilai nol jika tidak ada redirect |
| Matikan gema penulisan sendiri | `CLIENT TRACKING ON NOLOOP` | Tidak ada invalidasi untuk key yang ditulis koneksi ini |
| Baca ukuran tabel | `INFO stats` | `tracking_total_keys`, `tracking_total_items`, `tracking_total_prefixes` |
| Batasi ukuran tabel | `CONFIG SET tracking-table-max-keys 1000000` | Plafon per node untuk key yang diingat |
| Dengarkan invalidasi hasil redirect | `SUBSCRIBE __redis__:invalidate` | Nama channel tetap yang dipakai jalur redirect |

Dua fakta yang harus dipahami sebelum menulis kode apa pun: tracking adalah properti sebuah koneksi, bukan properti sebuah key dan bukan properti sebuah database, dan invalidasi dikirim at-most-once — klien yang sedang terputus saat penulisan terjadi tidak akan pernah tahu perubahan itu.

## Perintah Umum

### Handshake: RESP3 atau koneksi redirect

Invalidasi harus sampai ke klien secara asinkron, dan Redis hanya punya dua cara: push frame pada koneksi protocol 3, atau pesan Pub/Sub pada koneksi kedua. Yang Anda dapatkan ditentukan oleh handshake, bukan oleh perintah tracking-nya.

```bash
# RESP3 dalam satu langkah. redis-cli mencetak push frame langsung saat datang.
redis-cli -3
> CLIENT TRACKING ON
OK
> GET user:42
"Bahrul"

# Sementara itu, di terminal lain:
# redis-cli SET user:42 "orang lain"
# Sesi pertama mencetak: 1) "invalidate" 2) 1) "user:42"
```

```bash
# RESP2 tidak bisa membawa push sama sekali. Gunakan redirect: server
# mempublikasikan invalidasi ke channel Pub/Sub pada koneksi lain.
redis-cli CLIENT ID
# (integer) 42
redis-cli SUBSCRIBE __redis__:invalidate
redis-cli CLIENT TRACKING ON REDIRECT 42
```

Jika Anda mengirim `CLIENT TRACKING ON` pada koneksi RESP2 tanpa redirect, server menerimanya tetapi tidak punya tempat untuk mengantar invalidasi. Cache akan basi tanpa suara, dan tidak ada apa pun di `INFO` yang memberi tahu bahwa itu sedang terjadi — sesi debugging setengah hari yang klasik.

### Tiga mode pelacakan pembacaan

Mode default melacak setiap key yang dibaca koneksi. `OPTIN` dan `OPTOUT` mempersempitnya ke pembacaan yang Anda pilih secara eksplisit, dan itulah yang Anda butuhkan ketika satu koneksi melayani cache lokal sekaligus jalur pass-through.

```text
CLIENT TRACKING ON [REDIRECT <id>] [PREFIX p [p ...]] [BCAST] [OPTIN|OPTOUT] [NOLOOP]
```

```bash
# Default: semua yang dibaca di sini diingat untuk koneksi ini.
redis-cli -3 CLIENT TRACKING ON

# Opt-in: hanya pembacaan yang didahului CLIENT CACHING YES yang dilacak.
redis-cli -3 CLIENT TRACKING ON OPTIN
redis-cli -3 CLIENT CACHING YES
redis-cli -3 GET product:9001

# Opt-out: semua dilacak kecuali Anda menyatakan sebaliknya.
redis-cli -3 CLIENT TRACKING ON OPTOUT
redis-cli -3 CLIENT CACHING NO
redis-cli -3 GET product:9002
```

Flag per perintah hanya berlaku untuk perintah berikutnya, dan flag itu tetap terpakai walaupun perintah tersebut gagal. Membungkusnya dalam loop retry tanpa mengirim ulang flag adalah cara paling andal untuk berakhir dengan entri yang tidak terlacak di cache yang Anda yakini sudah terlindungi.

### Mode broadcast dan aturan prefix

`BCAST` mengabaikan pembacaan sepenuhnya dan melakukan invalidasi berdasarkan prefix. Anda menukar memori dengan kebisingan: tidak ada tabel per key, sehingga koneksi yang menyentuh sejuta key berbeda berbiaya sama dengan koneksi yang menyentuh sepuluh key, tetapi setiap penulisan yang cocok akan dikirim apakah Anda meng-cache key itu atau tidak.

```bash
# Satu prefix, terdaftar di server, tanpa pelacakan pembacaan sama sekali.
redis-cli -3 CLIENT TRACKING ON BCAST PREFIX session:

# Beberapa prefix: ulangi kata kuncinya. Hanya key pertama dalam sebuah perintah
# yang diperiksa, jadi perintah multi-key kurang cocok untuk prefix tracking.
redis-cli -3 CLIENT TRACKING ON BCAST PREFIX session: PREFIX cart: PREFIX user:
```

```bash
# Konfirmasi apa yang dianggap terdaftar oleh server.
redis-cli -3 CLIENT TRACKINGINFO
# flags: bcast
# redirect: -1
# prefixes: session:, cart:, user:
```

Prefix adalah prefix byte, bukan pola glob. `PREFIX user` juga cocok dengan `user:42` dan `users:all`, yang biasanya adalah bug: pin pemisahnya, termasuk titik duanya. Pencocokan prefix juga hanya memeriksa key pertama dalam perintah multi-key, sehingga `MGET` lintas dua namespace tidak akan tercakup penuh oleh aturan prefix — satu alasan lagi untuk membaca dan menulis satu key per perjalanan pulang-pergi di jalur kode yang memakai cache.

### Merutekan invalidasi ke koneksi terpisah

Sebagian besar klien produksi masih berbicara RESP2, dan bahkan klien RESP3 sering lebih suka memiliki thread pembaca khusus untuk push frame. `REDIRECT` menangani keduanya: server mempublikasikan invalidasi ke `__redis__:invalidate` pada koneksi target.

```bash
# 1. Koneksi subscriber mencari id-nya sendiri lalu berlangganan.
redis-cli CLIENT ID
# (integer) 42
redis-cli SUBSCRIBE __redis__:invalidate

# 2. Koneksi caching mengarah ke sana.
redis-cli -3 CLIENT TRACKING ON REDIRECT 42

# 3. Verifikasi. Nilai -1 berarti tidak ada redirect yang dikonfigurasi.
redis-cli CLIENT GETREDIR
```

Satu target redirect dapat melayani berapa pun koneksi caching, dan itulah topologi yang murah: satu pembaca Pub/Sub per proses, satu koneksi tracking per thread worker. Ingat bahwa mematikan subscriber (`CLIENT KILL ID 42`) akan mematikan pengantaran invalidasi secara diam-diam untuk semua koneksi yang mengarah padanya — flag tracking tetap menyala, pesannya hilang.

### NOLOOP dan penghindaran write-through berlebih

Ketika koneksi yang sama menulis sekaligus mengurusi invalidasi, invalidasi atas penulisan Anda sendiri paling banter adalah pekerjaan sia-sia, dan paling buruk memicu cache thrash.

```bash
# Redam invalidasi untuk key yang dimodifikasi koneksi ini sendiri.
redis-cli -3 CLIENT TRACKING ON NOLOOP

# Menulis ulang nilai yang sama tetap dihitung sebagai modifikasi dan tetap
# memicu invalidasi tanpa NOLOOP. Pakai ini di jalur tulis yang juga memiliki cache lokal.
redis-cli -3 SET user:42 "Bahrul"
```

`NOLOOP` hanya meredam koneksi yang melakukan penulisan itu. Proses lain yang menulis key yang sama tetap menginvalidasi Anda — justru kasus yang tidak boleh disamarkan, jadi jangan pernah memakai `NOLOOP` sebagai cara mengurangi kebisingan dari seluruh armada.

### Membaca tabel tracking dari sisi server

Tabel itu adalah memori server, jadi satu-satunya cara mengetahui biayanya adalah bertanya pada server.

```bash
# Key yang diingat di seluruh koneksi pada node ini, plus jumlah item yang
# lebih tinggi dari jumlah key ketika key dibagi antar klien.
redis-cli INFO stats | grep tracking_
# tracking_total_keys:184213
# tracking_total_items:201944
# tracking_total_prefixes:3

# Tampilan per koneksi: flag mode, redirect, prefix.
redis-cli -3 CLIENT TRACKINGINFO
```

Ada dua angka yang menentukan skala biaya: jumlah key unik yang tersisa di tabel, dan jumlah koneksi yang membaginya. Layanan dengan 400 koneksi worker yang meng-cache 50.000 key katalog yang sama berbiaya sekitar 20 juta item, bukan 50.000. Melakukan broadcast pada namespace yang panas sering lebih murah daripada melacaknya per koneksi, dan itu kebalikan dari intuisi yang orang bawa dari HTTP caching.

### Di titik mana tracking berhenti bisa dipercaya

Invalidasi dikirim satu kali, melalui koneksi yang bisa putus. Semua poin berikut mengalir dari satu keputusan desain itu.

- Sambungan ulang dimulai dengan tabel kosong. Key apa pun yang di-cache sebelum putus statusnya tidak terbukti: buang, jangan pertahankan cache yang koherensinya tidak bisa Anda argumentasikan.
- Tabel dibatasi oleh `tracking-table-max-keys`. Saat batas tercapai, server membuang entri secara acak dan mengirim invalidasi untuk setiap key yang dibuang, sehingga mode kegagalannya berupa invalidasi tambahan — aman, tetapi hit rate Anda turun diam-diam alih-alih server menolak entri baru.
- Kedaluwarsa dihitung sebagai perubahan. Key terlacak yang kedaluwarsa akan menginvalidasi, jadi kebasian berbasis TTL tercakup; key yang tidak pernah disentuh dan tidak pernah kedaluwarsa tidak pernah divalidasi ulang, karena itu setiap entri cache tetap butuh TTL sebagai jaring pengaman.
- Flush tidak bisa didiff. `FLUSHDB` dan `FLUSHALL` menghapus makna tabel tracking; perlakukan setiap flush atau failover sebagai peristiwa cache dingin dan buang cache lokal secara keseluruhan alih-alih mencoba merekonsiliasinya per key.
- Status tracking bersifat per node. Di mode Cluster, sebuah key diinvalidasi oleh node yang memiliki slot-nya — klien yang membaca lewat proxy atau topologi replika harus memastikan koneksi tracking-nya berbicara ke node yang sama yang melayani pembacaan, kalau tidak pesan invalidasi tidak akan pernah datang.
- Failover mengosongkan tabel. Replika yang dipromosikan setelah failover tidak tahu apa pun tentang isi cache klien, jadi siapkan satu lintasan dingin setelah setiap promosi.

Cache lokal adalah lapisan performa, bukan sumber kebenaran. Jika pembacaan basi tidak dapat diterima bahkan untuk satu permintaan, baca dari Redis dan lewati tracking sepenuhnya.

## Potongan Kode

### Node.js: koneksi tracking RESP2 dengan subscriber hasil redirect

```javascript
const Redis = require('ioredis');

const client = new Redis(process.env.REDIS_URL);
const invalidations = client.duplicate();
const localCache = new Map();

async function enableTracking() {
  // Subscriber butuh koneksi sendiri: koneksi RESP2 yang sudah subscribe
  // tidak bisa menjalankan perintah biasa.
  const subscriberId = await invalidations.call('CLIENT', 'ID');
  await invalidations.subscribe('__redis__:invalidate');

  // Arahkan setiap invalidasi untuk koneksi caching ini ke subscriber.
  await client.call('CLIENT', 'TRACKING', 'ON', 'REDIRECT', subscriberId);

  invalidations.on('message', (channel, payload) => {
    if (channel !== '__redis__:invalidate') return;

    // Payload adalah array nama key; elemen nil berarti "semuanya".
    const keys = Array.isArray(payload) ? payload : [payload];

    for (const key of keys) {
      if (key === null || key === undefined) {
        localCache.clear();
        continue;
      }
      localCache.delete(key);
    }

    metrics.increment('cache.invalidated', {}, keys.length);
  });

  // Subscriber yang putus berarti cache basi, bukan cache yang sedang menganggur.
  invalidations.on('close', () => {
    localCache.clear();
    metrics.increment('cache.tracking.disconnected');
  });
}

async function readThrough(key, loader) {
  if (localCache.has(key)) return localCache.get(key);

  // Tracking sudah aktif sebelum pembacaan ini, jadi key masuk ke tabel.
  const value = await client.get(key);
  if (value !== null) localCache.set(key, value);
  return value;
}
```

### Python: tracking opt-in dan inspeksi dengan redis-py

```python
import redis

# protocol=3 memerlukan redis-py 5 atau lebih baru dan mengaktifkan push frame.
client = redis.Redis(host="localhost", port=6379, decode_responses=True, protocol=3)

# Opt-in per pembacaan agar lalu lintas pass-through tidak membengkakkan tabel tracking.
client.execute_command("CLIENT", "TRACKING", "ON", "OPTIN")

client.execute_command("CLIENT", "CACHING", "YES")
product = client.hgetall("product:9001")  # hanya perintah ini yang dilacak

print(client.execute_command("CLIENT", "TRACKINGINFO"))
```

### Pemeriksaan manual: seperti apa invalidasi sebenarnya di wire

```bash
# Dua terminal, tanpa library. Ini kebenaran di level wire.
redis-cli -3
> CLIENT TRACKING ON OPTIN
> CLIENT CACHING YES
> GET invoice:77
"unpaid"

# Terminal kedua:
redis-cli SET invoice:77 paid
redis-cli DEL invoice:77

# Sesi pertama mencetak, tanpa diminta:
# 1) "invalidate"
# 2) 1) "invoice:77"
```

### Menggabungkan invalidasi sebelum menyentuh cache lokal

```javascript
// Penulisan massal menghasilkan satu invalidasi per key. Gabungkan agar
// pembaruan cache hanya satu lintasan dan metriknya mudah dibaca.
const pending = new Set();
let timer = null;

function queueInvalidation(key) {
  pending.add(key);
  if (timer) return;

  timer = setTimeout(() => {
    const keys = [...pending];
    pending.clear();
    timer = null;

    for (const key of keys) localCache.delete(key);
    metrics.increment('cache.invalidated.batch', {}, keys.length);
  }, 25);
}
```

### Memverifikasi seluruh jalur secara lokal

```bash
# 1. Pastikan versi server mendukung tracking (Redis 6+).
redis-cli INFO server | grep redis_version

# 2. Nyalakan tracking dan buktikan sebuah pembacaan tercatat.
redis-cli -3 CLIENT TRACKING ON
redis-cli -3 GET demo:key
redis-cli INFO stats | grep tracking_total_keys

# 3. Buktikan penulisan menginvalidasi.
redis-cli SET demo:key changed
# Sesi -3 harus mencetak frame invalidate.

# 4. Buktikan batas tabel dikonfigurasi sesuai harapan.
redis-cli CONFIG GET tracking-table-max-keys
```

### Checklist produksi sebelum rilis

- Pin satu koneksi tracking per worker, dan satu pembaca Pub/Sub bersama per proses saat memakai `REDIRECT`.
- Bersihkan cache lokal pada setiap sambungan ulang, failover, dan flush — jangan pernah mencoba rekonsiliasi parsial.
- Pertahankan TTL pada setiap entri cache; invalidasi mencakup penulisan, bukan kasus "tidak ada yang menyentuh key ini selama sepekan".
- Pasang alert pada `cache.tracking.disconnected` dan pada `tracking_total_items` yang naik terus, karena keduanya mendahului kebasian.
- Gunakan prefix byte yang persis dengan pemisah di akhir, dan ingat hanya key pertama dari perintah multi-key yang diperiksa.
- Bandingkan mode broadcast dengan tracking per key untuk namespace panas; opsi yang lebih murah tidak selalu yang Anda duga.
