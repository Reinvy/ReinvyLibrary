---
title: "Locking Terdistribusi dan Penulisan Idempoten di MongoDB"
description: "Membangun lock terdistribusi berbasis lease dan jalur penulisan idempoten di atas MongoDB dengan findOneAndUpdate atomik, fencing token, dan idempotency key unik."
category: "database"
technology: "mongodb"
difficulty: "advanced"
type: "tutorial"
locale: "id"
---

# Locking Terdistribusi dan Penulisan Idempoten di MongoDB

## Ringkasan

Tutorial ini menunjukkan cara mengoordinasikan pekerjaan di antara beberapa instans aplikasi dengan MongoDB sebagai penyimpan koordinasi. Anda akan membangun lock terdistribusi berbasis lease dengan akuisisi atomik dan kedaluwarsa otomatis, menambahkan fencing token agar pemegang lock yang sempat terhenti tidak pernah merusak state bersama, serta mengimplementasikan jalur penulisan idempoten sehingga pemanggilan API yang diulang tetap aman. Seluruh mekanisme hanya bergantung pada atomisitas satu dokumen, yang dijamin MongoDB tanpa memerlukan transaksi.

## Target Audiens

- Backend dan platform engineer yang sudah menulis kode aplikasi terhadap MongoDB.
- Developer mahir yang mendesain sistem di mana beberapa worker atau replika API menyentuh sumber daya logis yang sama.
- Engineer yang biasanya langsung mengambil Redis atau ZooKeeper hanya untuk mendapatkan mutex.

## Prasyarat

- Pemahaman kerja MongoDB Node.js driver (atau driver setara) dan `mongosh`.
- Familiar dengan index MongoDB, `findOneAndUpdate`, dan write concern.
- Memahami apa yang dijamin oleh penulisan satu dokumen dan apa yang tidak.
- Node.js 18 atau lebih baru dengan paket `mongodb` terpasang.

## Tujuan Pembelajaran

Setelah menyelesaikan tutorial ini, Anda akan dapat:

- Menjelaskan mengapa atomisitas satu dokumen adalah satu-satunya primitif yang benar-benar dibutuhkan sebuah lock.
- Mengakuisisi dan melepaskan lock berbasis lease dengan satu panggilan `findOneAndUpdate` atomik.
- Menambahkan fencing token sehingga pemegang lock yang basi ditolak oleh sumber daya yang dilindunginya.
- Membangun jalur penulisan idempoten memakai index unik pada idempotency key.
- Mengambil kembali lock terbengkalai dan menyetel durasi lease sesuai latensi beban kerja nyata.

## Konteks dan Motivasi

Momen arsitektural yang umum: Anda punya cron job, konsumen webhook, atau rutinitas rekonsiliasi malam, dan Anda menjalankan lebih dari satu replika layanan. Tanpa koordinasi, tiga replika memulai rekonsiliasi yang sama pada pukul 00:00, masing-masing menulis dokumen turunan yang sama, dan penghitung hilir Anda terhitung tiga kali. Naluri pertama adalah menambahkan Redis atau ZooKeeper hanya untuk satu mutex.

Naluri itu mahal. Ia menambah dependensi stateful kedua, mode kegagalan kedua, dan cerita backup kedua. MongoDB sudah ada di stack, sudah direplikasi, dan sudah memiliki penulisan satu dokumen yang durable. Lock yang dibangun dari satu update dokumen atomik bukan mainan — begitulah banyak sistem produksi benar-benar berkoordinasi: satu dokumen per nama lock, satu field kedaluwarsa lease, dan satu update compare-and-set.

Separuh masalah kedua sama pentingnya. Bahkan dengan lock yang sempurna, jaringan tetap mengulang permintaan. Klien mengirim pembayaran, respons hilang, klien mengulang, dan pembayaran diterapkan dua kali. Idempotency key menyelesaikan itu, dan index unik MongoDB memberi Anda idempotensi secara gratis jika modelnya benar.

## Konten Inti

### Atomisitas Satu Dokumen Adalah Seluruh Fondasinya

MongoDB menjamin penulisan ke satu dokumen bersifat atomik: tidak ada pembaca yang pernah melihat update setengah jadi pada satu dokumen. Lock adalah state machine yang hidup tepat di satu dokumen, sehingga update compare-and-set pada dokumen itu merupakan operasi lock yang utuh. Tidak ada jendela waktu di mana lock "setengah dipegang".

Ini berbeda dari transaksi multi-dokumen yang lebih berat, memerlukan replica set, dan menahan lock di server selama transaksi berlangsung. Lock terdistribusi yang diimplementasikan dengan transaksi akan mengakuisisi lock lalu membiarkan transaksi terbuka — bentuk yang justru salah. Jaga dokumen lock tetap independen dan jalankan critical section di luar transaksi apa pun.

### Model Lease: Lock yang Kedaluwarsa

Lock yang tidak pernah kedaluwarsa pada akhirnya akan deadlock. Jika sebuah worker crash di tengah section, memegang lock, dan tidak pernah melepaskannya, semua worker lain kelaparan selamanya. Solusinya adalah lease: dokumen lock membawa timestamp `expiresAt`, dan pemegang yang lease-nya sudah lewat dianggap hilang.

Lease mengubah makna lock dari "siapa pemilik ini" menjadi "siapa pemilik ini sekarang, dan sampai kapan". Pergeseran itu menentukan skemanya:

```text
dokumen lock
  _id         string   // nama lock logis, mis. "reconciliation:2026-12-05"
  owner       string   // unik per percobaan proses, mis. hostname + pid + uuid
  fence       number   // token yang naik monoton
  expiresAt   date     // batas akhir lease
  acquiredAt  date     // jejak audit
```

`_id` adalah nama lock. Menjadikan nama lock sebagai primary key berarti batasan keunikan yang mencegah dua pemegang ditegakkan oleh storage engine itu sendiri, bukan oleh logika aplikasi.

### Akuisisi Atomik dengan findOneAndUpdate

Akuisisi adalah satu query: cocokkan dokumen yang `_id`-nya sama dengan nama lock dan yang tidak ada, sudah kedaluwarsa, atau sudah dimiliki pemanggil ini, lalu set owner baru dan masa berlaku baru. `findOneAndUpdate` dengan `upsert: true` melakukan seluruhnya dalam satu round trip.

Yang halus adalah filter-nya. Pada implementasi baca-lalu-tulis, dua pemanggil bisa sama-sama membaca "kedaluwarsa" dan sama-sama menulis owner masing-masing; yang kedua menang diam-diam sementara yang pertama mengira memegang lock. Versi atomik tidak punya jendela seperti itu: filter dievaluasi dan update diterapkan sebagai satu operasi, sehingga filter tepat satu pemanggil yang bisa cocok.

### Fencing Token: Melindungi dari Pemegang yang Terhenti

Lease memunculkan bahaya baru. Misalkan worker A mengakuisisi lock dengan lease 30 detik, lalu prosesnya dibekukan oleh jeda garbage collection stop-the-world, penundaan container scheduler, atau partisi jaringan. Lease kedaluwarsa. Worker B mengakuisisi lock dan mulai menulis. Kemudian worker A bangun, masih percaya memegang lock, dan menimpa pekerjaan B.

Pertahanan standarnya adalah fencing token: setiap akuisisi yang berhasil menaikkan penghitung yang tersimpan di dokumen lock. Token tersebut diteruskan ke sumber daya yang dilindungi, dan sumber daya menolak penulisan apa pun yang membawa token lebih rendah dari yang tertinggi yang pernah dilihatnya. Token pemegang basi menurut definisi lebih rendah, sehingga penulisannya ditolak meski ia tidak pernah tahu telah kehilangan lease.

MongoDB juga bisa menjadi sisi sumber daya untuk ini: simpan fence tertinggi yang diterima bersama dokumen bersama, dan sertakan `fence: { $gt: highestSeen }` pada filter update. Penolakan pun menjadi atomik bersama penulisannya.

### Penulisan Idempoten dengan Idempotency Key Unik

Lock terdistribusi melindungi pekerjaan terjadwal. Idempotency key melindungi penanganan request. Keduanya masalah independen dan keduanya dibutuhkan.

Idempotency key adalah string yang dikirim klien untuk mengidentifikasi satu operasi logis. Server mencatat key itu sebelum menjalankan efek samping, dalam dokumen yang di-index `_id` oleh key tersebut. Jika klien mengulang, insert gagal dengan duplicate key error, yang berarti "operasi ini sudah dimulai" — server mengembalikan hasil tersimpan alih-alih mengulang efek sampingnya.

Detail urutan yang kritis: reservasi key dulu, lalu kerjakan, lalu tandai selesai. Jika Anda menjalankan efek samping dulu dan mencatat key belakangan, crash di antaranya meninggalkan operasi sudah diterapkan tetapi tidak tercatat, dan pengulangan akan menerapkannya lagi. Reservasi-dulu-baru-eksekusi adalah satu-satunya urutan yang selamat dari crash.

```text
dokumen idempotency
  _id          string    // idempotency key yang dikirim klien
  state        string    // "in_progress" | "completed" | "failed"
  requestHash  string    // hash body request, untuk mendeteksi pemakaian ulang key
  response     object    // hasil yang di-cache, dikembalikan saat replay
  createdAt    date
  expiresAt    date      // untuk pembersihan key lama via TTL
```

`requestHash` mencegah klien memakai satu key untuk dua payload berbeda — bug klien yang harus dilaporkan sebagai 409, bukan diam-diam mengembalikan hasil payload pertama.

### Menangani Kontensi, Retry, dan Backoff

Lock gagal karena alasan normal: lock sedang dipegang, lease belum kedaluwarsa, dan pemanggil harus menunggu. Namun retry tanpa kendali mengubah kontensi menjadi thundering herd, dan setiap retry adalah satu round trip ke database.

Tiga aturan menjaga kontensi tetap wajar. Pertama, gunakan exponential backoff dengan jitter, bukan sleep tetap — retry yang tersinkronisasi dari banyak worker akan menciptakan kembali stampede yang justru ingin dicegah lock. Kedua, batasi total waktu tunggu dan gagalkan operasi secara eksplisit alih-alih mengantre tanpa batas; job yang tidak bisa mulai dalam jendela jadwalnya sebaiknya melewati jendela itu, bukan menumpuk. Ketiga, utamakan akuisisi non-blocking saat pekerjaannya memang opsional: job laporan, pemanasan cache, dan tugas kompaksi bisa langsung melewati satu siklus.

### Kapan Anda Tidak Perlu Lock Sama Sekali

Lock adalah cara termahal untuk menyelesaikan masalah koordinasi, dan sering bisa dihindari.

Jika kebutuhannya "hanya satu worker memproses setiap item", Anda tidak perlu lock per item — Anda perlu klaim atomik. Tambahkan field `claimedBy` dan `claimedAt` pada dokumen pekerjaan dan gunakan `findOneAndUpdate` dengan `{ claimedBy: null }` pada filter. Worker mengklaim item yang berbeda alih-alih menyerialkan diri pada satu lock, sehingga skalanya sebanding dengan jumlah worker, bukan berlawanan.

Jika kebutuhannya "dokumen turunan ini harus dihitung ulang tepat sekali per jam", gunakan upsert dengan `_id` deterministik (misalnya `reconciliation:2026-12-05T00:00`). Dua worker yang menjalankan upsert yang sama akan konvergen ke dokumen yang sama; penulisannya idempoten secara alami, dan tidak perlu lock.

Sisakan lock untuk pekerjaan yang benar-benar terserialisasi dan benar-benar bersama: migrasi skema singleton, kuota API eksternal dengan penulis tunggal, alokasi sequence global.

## Contoh Kode

### Koleksi dan Index

```javascript
import { MongoClient } from 'mongodb';

const client = new MongoClient(process.env.MONGODB_URI);
await client.connect();

const db = client.db('coordination');
const locks = db.collection('locks');
const idempotency = db.collection('idempotency_keys');
const wallets = db.collection('wallets');

// Query kedaluwarsa lease memindai lewat expiresAt; index TTL hanya jaring pengaman.
await locks.createIndex({ expiresAt: 1 });

// Key idempotensi lama harus dibersihkan, tapi tidak saat klien masih mungkin retry.
await idempotency.createIndex({ expiresAt: 1 }, { expireAfterSeconds: 0 });

// Satu dokumen wallet per akun; field version adalah fence di sisi sumber daya.
await wallets.createIndex({ owner: 1 });
```

Monitor TTL menghapus dokumen lock kedaluwarsa kira-kira sekali semenit, bukan seketika. Jangan pernah mengandalkan penghapusan TTL untuk kebenaran — filter `expiresAt` pada query akuisisi yang menegakkan lease. TTL hanyalah pembukuan.

### Mengakuisisi dan Melepaskan Lock Berbasis Lease

```javascript
import { randomUUID } from 'node:crypto';

/**
 * Coba akuisisi satu lock untuk durasi lease tetap.
 * Mengembalikan { acquired: true, owner, fence } atau { acquired: false, owner: null }.
 */
async function acquireLock(locks, name, leaseMs) {
  const owner = `${process.env.HOSTNAME}:${process.pid}:${randomUUID()}`;
  const now = new Date();

  const result = await locks.findOneAndUpdate(
    {
      _id: name,
      $or: [
        { expiresAt: { $lte: now } },
        { owner: owner },
      ],
    },
    {
      $set: { owner, expiresAt: new Date(now.getTime() + leaseMs), acquiredAt: now },
      $inc: { fence: 1 },
    },
    {
      upsert: true,
      returnDocument: 'after',
      writeConcern: { w: 'majority' },
    }
  );

  // Dengan upsert, balapan yang kalah muncul sebagai duplicate-key error, bukan hasil null.
  if (result) {
    return { acquired: true, owner, fence: result.fence };
  }
  return { acquired: false, owner: null };
}
```

Perhatikan jalur duplicate-key: ketika dua proses berbalapan pada nama lock yang belum ada, keduanya mencoba upsert, dan MongoDB menolak insert kedua dengan error code 11000. Pemanggil harus memperlakukan 11000 sebagai "tidak terakuisisi", bukan kegagalan tak terduga. Fungsi di atas menanganinya di sisi pemanggil:

```javascript
async function tryAcquire(locks, name, leaseMs) {
  try {
    return await acquireLock(locks, name, leaseMs);
  } catch (error) {
    if (error.code === 11000) return { acquired: false, owner: null };
    throw error;
  }
}
```

Pelepasan adalah delete berskup sempit yang menolak menghapus lease milik orang lain:

```javascript
async function releaseLock(locks, name, owner) {
  const result = await locks.deleteOne({ _id: name, owner });
  return result.deletedCount === 1;
}
```

Jika pelepasan dilewati karena lease sudah diambil alih, itu perilaku yang benar — pemanggil kehilangan lease, dan menghapus dokumen pemegang saat ini justru sebuah bug.

### Memperpanjang Lease Tanpa Kehilangannya

Critical section yang panjang perlu perpanjangan. Perpanjangan adalah compare-and-set pada owner, sehingga gagal secara aman jika lock berpindah tangan:

```javascript
async function renewLease(locks, name, owner, leaseMs) {
  const result = await locks.updateOne(
    { _id: name, owner },
    { $set: { expiresAt: new Date(Date.now() + leaseMs) } }
  );
  return result.matchedCount === 1;
}
```

Panggil `renewLease` pada timer sekitar sepertiga durasi lease. Jika mengembalikan `false`, segera hentikan pekerjaan — proses lain memiliki lock, dan melanjutkan adalah persis korupsi yang ingin dicegah fencing.

### Penulisan Ber-fence Terhadap Sumber Daya yang Dilindungi

```javascript
/**
 * Terapkan mutasi saldo hanya jika fence pemanggil lebih baru dari fence
 * mana pun yang pernah diterima. Menolak pemegang basi secara otomatis.
 */
async function applyFencedDebit(wallets, accountId, amount, fence) {
  const result = await wallets.updateOne(
    { _id: accountId, lastFence: { $lt: fence } },
    {
      $inc: { balance: -amount },
      $max: { lastFence: fence },
      $set: { updatedAt: new Date() },
    }
  );

  if (result.matchedCount === 0) {
    const exists = await wallets.findOne({ _id: accountId }, { projection: { lastFence: 1 } });
    if (!exists) throw new Error(`akun ${accountId} tidak ada`);
    throw new Error(
      `fence basi ${fence} ditolak; fence saat ini ${exists.lastFence}`
    );
  }
  return result.modifiedCount === 1;
}
```

Isi `lastFence: 0` saat membuat dokumen wallet, jika tidak filter `$lt` tidak cocok dengan apa pun dan penulisan sah pertama akan ditolak.

### Endpoint Pembayaran yang Idempoten

```javascript
async function handlePayment({ idempotencyKey, accountId, amount, requestBody }) {
  const requestHash = sha256(JSON.stringify(requestBody));
  const now = new Date();

  // Langkah 1: reservasi key. Duplicate key berarti operasi sudah ada.
  try {
    await idempotency.insertOne({
      _id: idempotencyKey,
      state: 'in_progress',
      requestHash,
      createdAt: now,
      expiresAt: new Date(now.getTime() + 24 * 60 * 60 * 1000),
    });
  } catch (error) {
    if (error.code !== 11000) throw error;

    const existing = await idempotency.findOne({ _id: idempotencyKey });
    if (existing.requestHash !== requestHash) {
      return { status: 409, body: { error: 'idempotency key dipakai ulang dengan payload berbeda' } };
    }
    if (existing.state === 'completed') {
      return { status: 200, body: existing.response };
    }
    return { status: 409, body: { error: 'request sedang diproses' } };
  }

  // Langkah 2: jalankan efek samping tepat sekali, dijaga fence.
  const lock = await tryAcquire(locks, `wallet:${accountId}`, 10_000);
  if (!lock.acquired) {
    await idempotency.updateOne(
      { _id: idempotencyKey },
      { $set: { state: 'failed' }, $unset: { expiresAt: 1 } }
    );
    return { status: 503, body: { error: 'akun sedang sibuk, ulangi' } };
  }

  try {
    await applyFencedDebit(wallets, accountId, amount, lock.fence);

    // Langkah 3: catat hasilnya agar replay mengembalikannya, bukan menagih ulang.
    const response = { accountId, amount, status: 'settled' };
    await idempotency.updateOne(
      { _id: idempotencyKey },
      { $set: { state: 'completed', response } }
    );
    return { status: 200, body: response };
  } finally {
    await releaseLock(locks, `wallet:${accountId}`, lock.owner);
  }
}
```

Jika proses mati antara langkah 2 dan 3, key tetap `in_progress` dan pengulangan ditolak dengan 409. Itu disengaja: manusia atau rekonsiliasi latar harus memutuskan apakah debit sudah terjadi, bukan server menebak. Menebak adalah cara tagihan ganda terjadi.

### Mengambil Kembali Lock Terbengkalai dan Memeriksa Kontensi

```javascript
// Paksa lepaskan lock yang pemegangnya diketahui sudah hilang (aksi operator).
await locks.deleteOne({ _id: 'reconciliation:2026-12-05', expiresAt: { $lte: new Date() } });

// Seberapa sering pemanggil gagal mengakuisisi? Angka tinggi berarti lease
// terlalu pendek untuk latensi critical section yang sebenarnya.
const contention = await locks.aggregate([
  { $match: { acquiredAt: { $gte: new Date(Date.now() - 86_400_000) } } },
  { $group: { _id: '$owner', acquisitions: { $sum: 1 }, maxFence: { $max: '$fence' } } },
  { $sort: { maxFence: -1 } },
]).toArray();
```

## Insight Penting

- Atomisitas satu dokumen adalah satu-satunya primitif yang dibutuhkan: lock adalah satu dokumen, dan satu update compare-and-set adalah transaksi lock yang utuh. Mengambil transaksi multi-dokumen untuk membangun lock membalik model biayanya.
- `_id` adalah nama lock. Menegakkan keunikan di primary key berarti MongoDB, bukan kode aplikasi, yang mencegah dua pemegang — dan balapan upsert yang kalah muncul sebagai error 11000, yang wajib dipetakan pemanggil menjadi "tidak terakuisisi".
- Lease tanpa fencing token tidak aman. Jeda stop-the-world dan partisi jaringan rutin melewati lease pendek, dan hanya fence yang naik monoton membuat sumber daya yang dilindungi bisa menolak pemegang yang bangun setelah kehilangan lease.
- Reservasi idempotency key sebelum efek samping, jangan sesudahnya. Crash antara efek dan pencatatan key tidak bisa dipulihkan dengan retry; crash antara pencatatan key dan efek bisa dideteksi dan direkonsiliasi.
- Ambil lock hanya untuk pekerjaan yang benar-benar terserialisasi. Klaim atomik per item (`{ claimedBy: null }` pada filter) dan upsert dengan `_id` deterministik sama-sama diskalakan lintas worker, sementara satu mutex justru menyerialkannya.

## Langkah Berikutnya

- Pelajari panduan transaksi dan kontrol konkurensi MongoDB untuk kasus multi-dokumen di mana lock bukan alat yang tepat.
- Tinjau cheatsheet bulk writes dan data ingestion untuk semantik penulisan ordered versus unordered yang berinteraksi dengan logika retry.
- Jelajahi change streams untuk menggantikan koordinasi berbasis polling sepenuhnya ketika worker hanya perlu bereaksi terhadap data baru.
- Latih panduan schema design untuk memutuskan state koordinasi mana yang layak berada di dokumen pekerjaan alih-alih di koleksi lock terpisah.

## Kesimpulan

Koordinasi di MongoDB tereduksi menjadi dua primitif yang sudah Anda miliki: penulisan satu dokumen yang atomik dan index unik. Dokumen lock berbasis lease, yang diperbarui dengan satu `findOneAndUpdate` yang hanya cocok dengan lease kedaluwarsa atau milik sendiri, memberi Anda mutual exclusion yang selamat dari crash. Fence yang naik monoton pada dokumen yang sama membuat sumber daya yang dilindungi bisa menolak pemegang basi, menutup celah yang ditinggalkan lease. Dan idempotency key unik, direservasi sebelum efek samping dan diselesaikan sesudahnya, mengubah retry dari bahaya penulisan ganda menjadi respons yang di-cache.

Sebelum menambahkan salah satu mekanisme, tanyakan apakah pekerjaannya memang perlu diserialisasi. Klaim atomik per item dan upsert deterministik menangani sebagian besar kebutuhan "tepat sekali" tanpa lock, dan skalanya sebanding dengan jumlah worker Anda, bukan berlawanan.
