---
title: "Panduan Retensi dan Pengarsipan Data MongoDB"
description: "Panduan produksi untuk mengelola siklus hidup data MongoDB: kebijakan retensi, mekanisme dan batas indeks TTL, pipeline arsip-sebelum-hapus, legal hold, offload ke penyimpanan dingin, serta bukti penghapusan yang dapat diverifikasi."
category: "database"
technology: "mongodb"
difficulty: "advanced"
type: "guide"
locale: "id"
---

# Panduan Retensi dan Pengarsipan Data MongoDB

## Pendahuluan

Setiap deployment MongoDB menumpuk data yang tidak lagi melayani aplikasi tetapi tetap menimbulkan biaya: penyimpanan, jendela backup, memori working set, pemeliharaan indeks, dan — yang paling penting — eksposur regulasi. "Kami menghapus data lama pada akhirnya" bukanlah kebijakan retensi. Kebijakan retensi menyatakan koleksi mana yang tunduk pada aturan mana, berapa lama setiap kelas data hidup, apa yang terjadi pada batas waktunya (hapus atau arsipkan-lalu-hapus), dan bagaimana Anda membuktikan bahwa tindakan itu benar-benar terjadi.

Panduan ini membahas tiga lapisan agar retensi bekerja di produksi. **Lapisan kebijakan** memetakan koleksi ke periode retensi dan kewajiban hukum. **Lapisan mekanisme** menggabungkan indeks TTL untuk kedaluwarsa otomatis, job arsip terjadwal untuk data yang harus tetap terawetkan setelah dihapus, dan opsi penyimpanan dingin ketika arsip harus keluar dari cluster sepenuhnya. **Lapisan bukti** mencatat apa yang dihapus, kapan, dan berapa banyak — artefak yang akan diminta auditor atau permintaan perlindungan data.

Materi ini ditujukan bagi tim yang menjalankan replica set atau cluster Atlas dan sudah memakai MongoDB di produksi serta kini membutuhkan manajemen siklus hidup yang dapat dipertahankan. Cakupannya melewati tutorial TTL dasar: thread TTL adalah tugas latar belakang satu thread dengan jaminan waktu yang lentur dan anggaran penghapusan per pass, filter parsial membatasi dokumen mana yang kedaluwarsa, serta job arsip harus idempoten dan dapat dilanjutkan. Semua sifat itu mengubah cara Anda merancang kebijakan.

## Praktik Terbaik

### 1. Turunkan Retensi dari Matriks Klasifikasi Data

Retensi adalah properti kelas data, bukan nama koleksi yang dipilih pengembang. Tulis matriks sebelum menulis indeks apa pun: koleksi, kelas data (log audit, catatan pesanan, cache sesi, telemetri), alasan hukum atau bisnis, periode retensi, kebutuhan arsip, dan keterkenaan legal hold. Jika sebuah koleksi tidak punya kelas data yang teridentifikasi, tandai untuk ditinjau alih-alih mengarang angka. Matriks tertulis mengubah pertanyaan berikutnya — "bisakah sesi diturunkan ke 7 hari?" — menjadi pencarian, bukan debat.

Simpan matriks di version control berdampingan dengan aplikasi yang memiliki koleksi tersebut. Ketika periode retensi berubah, perubahan matriks dan perubahan kode dikirim dalam satu review yang sama, karena angka kebijakan di skrip infrastruktur yang tidak terhubung ke pemilik bisnis adalah cara penghapusan tak terlacak terjadi.

### 2. Jadikan `expireAt` Satu-satunya Field Kedaluwarsa

Indeks TTL tetap (`expireAfterSeconds` pada `createdAt`) memaksa satu periode retensi per koleksi, dan mengubah periodenya diam-diam mengklasifikasi ulang setiap dokumen historis. Field tanggal `expireAt` yang eksplisit memisahkan waktu penghapusan dari waktu pembuatan: aplikasi menghitungnya dari kebijakan saat menulis, dan indeks TTL cukup menghapus dokumen saat `expireAt` terlewati. Anda mendapatkan retensi per dokumen (sesi tamu berumur pendek berdampingan dengan sesi pelanggan 90 hari), perubahan kebijakan tanpa kode untuk dokumen baru, dan jalur arsip yang mudah karena Anda sudah mengetahui dokumen mana yang jatuh tempo.

Modelkan legal hold di field yang sama. Dokumen yang di-hold diberi `expireAt: null`, dan thread TTL MongoDB melewati dokumen yang field indeksnya tidak ada atau bukan tanggal BSON. Saat hold dilepas, hitung ulang `expireAt` dari matriks retensi. Hold pun terlihat di data itu sendiri, bukan tersembunyi di daftar pengecualian sebuah job.

### 3. Perlakukan TTL sebagai Pembersihan Latar, Bukan Penjadwal

Monitor TTL adalah satu thread latar di primary yang terbangun setiap 60 detik dan menghapus dokumen kedaluwarsa dari satu indeks demi satu indeks. Untuk setiap indeks ia menghapus sampai 50.000 dokumen, satu detik berlalu, atau kandidat habis; jeda singkat mengakhiri sub-pass dan thread lanjut ke indeks berikutnya. Desain itu efisien, tetapi berarti tiga hal bagi sistem Anda:

- Penghapusan **lentur dalam waktu**. Dokumen dapat hidup melewati `expireAt`-nya beberapa detik, menit, atau jam saat beban tinggi. Jangan bangun proses kepatuhan atau penagihan yang mengasumsikan data sudah hilang tepat pada cap waktu kedaluwarsa; baca dengan filter `expireAt` di interval tersebut dan serahkan reklamasi ke thread TTL.
- Penghapusan adalah **I/O foreground**. Penghapusan TTL direplikasi dan menghasilkan entri oplog seperti penghapusan biasa. Backlog besar — misalnya setelah backfill `expireAt` pada jutaan dokumen — adalah ledakan tulis. Lepaskan backlog secara bertahap atau pakai job arsip yang ukuran batch-nya Anda kendalikan.
- Penghapusan hanya terjadi **di primary**. Secondary menerapkan penghapusan hasil replikasi, jadi pembacaan dari secondary bisa sesaat masih melihat dokumen yang sudah kedaluwarsa.

### 4. Rancang Indeks TTL Mengikuti Batasannya

Indeks TTL adalah indeks satu field pada field tanggal (atau array tanggal). Indeks compound tidak bisa membawa opsi TTL, dan satu koleksi memiliki satu indeks TTL per kunci terindeks — jadi Anda tidak bisa punya dua jam TTL yang bersaing pada field yang sama. Indeks TTL parsial memungkinkan Anda membatasi cakupan kedaluwarsa dengan `partialFilterExpression`; filter ditetapkan saat pembuatan dan tidak bisa diubah kemudian, jadi pastikan benar sebelum indeks dibangun.

Karena `expireAt` ditulis eksplisit, `expireAfterSeconds: 0` adalah pilihan normal: dokumen kedaluwarsa tepat saat tanggal `expireAt`-nya tercapai. Jaga filter tetap sederhana dan eksplisit. Filter parsial tidak mendukung `$ne`, sehingga "tidak di-hold" harus dinyatakan sebagai kesetaraan pada field yang selalu ditulis, seperti `{ legalHold: false }`, bukan `{ legalHold: { $ne: true } }`. Dokumen tanpa field `legalHold` tidak akan cocok dengan filter dan karenanya tidak pernah kedaluwarsa — kebocoran data senyap yang baru ketahuan saat audit.

### 5. Arsipkan Sebelum Menghapus

Sebagian kelas data harus dihapus dari cluster panas tetapi disimpan di tempat lain: pesanan selesai yang bisa diminta regulator selama tujuh tahun, faktur, jejak audit lengkap. Untuk itu, penghapusan adalah paruh kedua dari job arsip. Job harus **arsip-dulu dan idempoten**: tulis dokumen ke koleksi arsip atau object store dengan kunci `_id` memakai upsert, cocokkan jumlah tulis dengan batch, baru hapus berdasarkan daftar `_id`. Jika proses mati di antara arsip dan hapus, menjalankan ulang aman karena upsert arsip mengganti alih-alih menduplikasi, dan penghapusan hanya menghapus yang sudah dikonfirmasi terarsip.

Jangan pernah menghapus dengan query rentang luas tanpa mencatat batch persisnya. Entri buku besar — nama job, koleksi, jumlah, cap waktu, dan identifier batch atau checksum — adalah yang memungkinkan Anda menjawab "apakah kita sudah menghapus arsip audit Q1?" dengan bukti, bukan dugaan. Dua aturan menyusul: job mengambil dokumen kunci sehingga dua instance tidak berlomba, dan job hanya menghapus dokumen yang `expireAt`-nya lebih tua dari jendela tenggang, sehingga ada ruang bagi manusia untuk membatalkan perubahan kebijakan yang ternyata salah.

### 6. Partisi Koleksi Berbasis Waktu yang Besar

Untuk data bervolume tinggi mirip time series (event, telemetri, log yang disimpan di MongoDB), penghapusan TTL meninggalkan halaman terfragmentasi dan ekor free-list yang panjang; pemakaian disk cluster sering tidak turun setelah penghapusan karena WiredTiger memakai ulang ruang. Jika periode retensi sejajar batas kalender, simpan tiap bulan atau minggu di koleksi sendiri (`events_2026_03`) dan drop koleksi utuh saat kedaluwarsa. Drop koleksi nyaris instan, mengembalikan ruang berkas, dan menghindari lalu lintas replikasi penghapusan.

Biayanya adalah kompleksitas query: pembacaan entah menyebar ke seluruh koleksi hidup atau lewat view yang dibangun dengan `$unionWith`, dan daftar koleksi menjadi dinamis. Pakai partisi saat volume penghapusan berat dan query memang berbatas waktu; tetap pakai satu koleksi dengan indeks TTL saat koleksi lebih kecil atau saat query lintas periode mendominasi. Jangan mencampur kedua mekanisme pada koleksi yang sama tanpa aturan jelas siapa yang memiliki kedaluwarsa.

### 7. Encode Legal Hold dan Permintaan Penghapusan Data ke Model Data

Legal hold bukan pengecualian cron job; ia adalah keadaan pada catatan. Simpan `legalHold: true` dan `holdCaseId` pada dokumen yang di-hold, set `expireAt: null`, dan buat indeks TTL parsial melewati dokumen tersebut lewat `{ legalHold: false }`. Aplikasi dan job arsip memeriksa field yang sama, jadi hold mengikuti data ke mana pun ia pergi.

Operasi sebaliknya — permintaan penghapusan data subjek — harus menjangkau setiap salinan: koleksi hidup, koleksi arsip, setiap ekspor arsip di object store, dan akhirnya backup yang bisa memulihkannya. Definisikan runbook penghapusan sebelum permintaan pertama datang: cari berdasarkan identifier subjek yang terindeks, hapus di penyimpanan hidup dan arsip, catat penyelesaian di buku besar, dan catat tanggal kedaluwarsa backup setelah salinan apa pun tidak tersisa. Menghapus hanya dari koleksi hidup lalu menganggapnya selesai adalah kegagalan kepatuhan paling umum di area ini.

### 8. Pantau Monitor TTL Itu Sendiri

Indeks TTL yang ada tetapi tidak menghapus terlihat sama dengan yang bekerja sampai disk penuh. `db.serverStatus()` menyediakan `metrics.ttl.deletedDocuments`, `metrics.ttl.passes`, dan `metrics.ttl.subPasses`. Deployment sehat menunjukkan `passes` naik sekitar satu per menit; penghitung `passes` yang datar saat `ttlMonitorEnabled` bernilai true berarti thread terblokir atau proses bukan primary. Beri peringatan untuk keduanya: pass yang macet, dan selisih antara jumlah dokumen yang melewati `expireAt` (hitungan terindeks yang murah) dengan nol.

Pasangkan peringatan itu dengan sinyal kapasitas. Pantau ukuran penyimpanan koleksi dari waktu ke waktu dan jumlah dokumen yang terlambat kedaluwarsa. Jika jumlah terlambat naik monoton sementara `deletedDocuments` nyaris tidak bergerak, thread TTL kelaparan karena beban kerja atau penghapusan besar masih menguras backlog.

### 9. Simpan Bukti Penghapusan

Regulator, tinjauan keamanan, dan pelanggan meminta bukti, bukan dokumen kebijakan. Simpan koleksi buku besar yang hanya bisa ditambah (atau sink audit di luar cluster) yang mencatat tiap peristiwa kedaluwarsa atau arsip: job atau mekanisme, namespace, jumlah, cap waktu, dan versi kebijakan yang mengesahkannya. Bersihkan buku besar dengan jadwal lebih panjang daripada data yang digambarkannya, dan kecualikan ia dari kedaluwarsa otomatis yang ia catat.

Bukti juga mencakup kasus negatif: query verifikasi yang menghitung dokumen melewati `expireAt` dan tidak di-hold, dijalankan harian, menunjukkan nol. Simpan hasilnya di samping buku besar. Itu mengubah "indeks TTL ada, jadi data terhapus" menjadi "kami sudah memeriksa, dan ini hasil hitungannya."

## Langkah Implementasi

### Langkah 1: Inventarisasi Pertumbuhan dan Konfigurasi Kedaluwarsa Saat Ini

Mulai dengan mengumpulkan fakta: setiap koleksi, jumlah dokumen, ukuran penyimpanan, dan apakah punya indeks TTL. Jalankan dari `mongosh` ke primary dan simpan hasilnya sebagai daftar periksa dasar.

```javascript
// Inventarisasi koleksi, penyimpanan, dan indeks TTL yang ada di seluruh database
const report = [];
db.getMongo().getDBNames().forEach((dbName) => {
  if (["admin", "local", "config"].includes(dbName)) return;
  const target = db.getSiblingDB(dbName);
  target.getCollectionInfos({ type: "collection" }).forEach((info) => {
    const coll = target.getCollection(info.name);
    const stats = coll.stats();
    const ttlIndexes = coll.getIndexes().filter(
      (ix) => ix.expireAfterSeconds !== undefined
    );
    report.push({
      namespace: `${dbName}.${info.name}`,
      documents: stats.count,
      storageMB: Number((stats.storageSize / (1024 * 1024)).toFixed(1)),
      ttlIndexes: ttlIndexes.map((ix) => ix.name)
    });
  });
});
printjson(report);
```

Bandingkan laporan dengan matriks retensi. Koleksi dengan jumlah bertambah dan tanpa indeks TTL adalah kandidat; indeks TTL yang `expireAfterSeconds`-nya tidak sesuai kebijakan terdokumentasi adalah salah konfigurasi; koleksi tanpa kebijakan maupun pemilik butuh keputusan sebelum ada perubahan kode.

### Langkah 2: Definisikan Matriks Retensi sebagai Data

Encode kebijakan dalam satu berkas yang dibaca aplikasi, job arsip, dan skrip infrastruktur. Jaga tetap kecil dan eksplisit agar reviewer dapat membandingkannya dengan kebutuhan bisnis.

```json
{
  "policyVersion": "2026-12",
  "collections": {
    "orders": { "retentionDays": 2557, "archive": true, "legalHold": true },
    "auditEvents": { "retentionDays": 365, "archive": true, "legalHold": true },
    "cartSnapshots": { "retentionDays": 30, "archive": false, "legalHold": false },
    "sessions": { "retentionDays": 7, "archive": false, "legalHold": false }
  }
}
```

Flag `archive` menentukan apakah kedaluwarsa berarti arsip-lalu-hapus atau hapus biasa. Flag `legalHold` menentukan apakah koleksi membawa field hold dan filter TTL parsial. Sisanya konsekuensi mekanis.

### Langkah 3: Stempel `expireAt` Saat Menulis

Hitung `expireAt` saat insert dari tabel kebijakan, dan jadikan helper satu-satunya tempat yang menulis field itu agar logikanya tidak melenceng.

```javascript
const RETENTION_MS = {
  orders: 2557 * 24 * 60 * 60 * 1000,
  auditEvents: 365 * 24 * 60 * 60 * 1000,
  cartSnapshots: 30 * 24 * 60 * 60 * 1000,
  sessions: 7 * 24 * 60 * 60 * 1000
};

function withExpiry(collectionName, doc, now = new Date()) {
  const retentionMs = RETENTION_MS[collectionName];
  if (!retentionMs) {
    throw new Error(`Tidak ada kebijakan retensi untuk ${collectionName}`);
  }
  const legalHold = doc.legalHold === true;
  return {
    ...doc,
    legalHold,
    expireAt: legalHold ? null : new Date(now.getTime() + retentionMs)
  };
}

// Pemakaian di lapisan repository
const sessionDoc = withExpiry("sessions", {
  userId,
  tokenHash,
  createdAt: new Date()
});
await db.collection("sessions").insertOne(sessionDoc);
```

Saat kebijakan berubah untuk dokumen yang sudah ada, lakukan backfill per batch alih-alih menulis ulang seluruh koleksi sekaligus. Baca periode baru dari matriks yang sama, ubah hanya dokumen yang `expireAt`-nya berbeda, dan catat jumlahnya.

```javascript
async function backfillExpiry(db, collectionName, retentionMs) {
  const coll = db.collection(collectionName);
  const cursor = coll.find(
    { legalHold: false },
    { projection: { _id: 1, createdAt: 1, expireAt: 1 } }
  );
  let updated = 0;
  let ops = [];
  for await (const doc of cursor) {
    const expected = new Date(doc.createdAt.getTime() + retentionMs);
    if (doc.expireAt && doc.expireAt.getTime() === expected.getTime()) continue;
    ops.push({
      updateOne: {
        filter: { _id: doc._id },
        update: { $set: { expireAt: expected } }
      }
    });
    if (ops.length === 500) {
      await coll.bulkWrite(ops, { ordered: false });
      updated += ops.length;
      ops = [];
    }
  }
  if (ops.length > 0) {
    await coll.bulkWrite(ops, { ordered: false });
    updated += ops.length;
  }
  return updated;
}
```

### Langkah 4: Buat Indeks TTL Parsial

Buat indeks TTL dengan `expireAfterSeconds: 0` pada `expireAt`, dibatasi filter parsial bila ada kemungkinan hold. Bangun indeks sebelum Anda mem-backfill `expireAt`, agar kedaluwarsa tidak pernah berjalan tanpa penjaganya, dan ingat filter harus berupa ekspresi yang didukung seperti kesetaraan pada boolean yang selalu ditulis.

```javascript
// Koleksi dengan legal hold: hanya dokumen non-hold yang boleh kedaluwarsa
db.auditEvents.createIndex(
  { expireAt: 1 },
  {
    name: "ttl_expireAt",
    expireAfterSeconds: 0,
    partialFilterExpression: { legalHold: false }
  }
);

// Koleksi tanpa hold: setiap dokumen dengan expireAt bertanggal memenuhi syarat
db.sessions.createIndex(
  { expireAt: 1 },
  { name: "ttl_expireAt", expireAfterSeconds: 0 }
);
```

Menyesuaikan periode untuk dokumen baru maupun lama tidak perlu menyentuh indeks — aplikasi yang menghitung `expireAt`. Jika suatu saat Anda perlu mengubah `expireAfterSeconds` itu sendiri, pakai `collMod`; `createIndex` akan menolak mengubah opsi pada indeks yang sudah ada, dan drop lalu buat ulang indeks TTL sempat menonaktifkan kedaluwarsa serta bisa memicu ledakan penghapusan saat kembali aktif.

```javascript
db.runCommand({
  collMod: "auditEvents",
  index: { keyPattern: { expireAt: 1 }, expireAfterSeconds: 0 }
});
```

### Langkah 5: Bangun Job Arsip-Sebelum-Hapus

Untuk koleksi bertanda `archive: true`, job membaca dokumen jatuh tempo berurutan `expireAt`, melakukan upsert ke koleksi arsip berkunci `_id`, menulis entri buku besar, lalu menghapus persis id yang sudah terarsip. Batch dibatasi ukuran; dokumen kunci mencegah dua proses berjalan bersamaan.

```javascript
const { MongoClient } = require("mongodb");

async function archiveAndDelete(db, { source, archive, ledger, batchSize = 1000, graceMs = 60 * 60 * 1000 }) {
  const lock = db.collection("retentionLocks");
  const lockId = `archive:${source}`;
  const now = new Date();

  try {
    await lock.insertOne({
      _id: lockId,
      acquiredAt: now,
      expiresAt: new Date(now.getTime() + 30 * 60 * 1000)
    });
  } catch (err) {
    if (err.code !== 11000) throw err;
    // Dokumen kunci sudah ada; ambil alih hanya jika lease run sebelumnya kedaluwarsa
    const takeover = await lock.updateOne(
      { _id: lockId, expiresAt: { $lt: now } },
      { $set: { acquiredAt: now, expiresAt: new Date(now.getTime() + 30 * 60 * 1000) } }
    );
    if (takeover.matchedCount === 0) return { skipped: "lock-held" };
  }

  const sourceColl = db.collection(source);
  const archiveColl = db.collection(archive);
  const ledgerColl = db.collection(ledger);
  const cutoff = new Date(now.getTime() - graceMs);
  const cursor = sourceColl
    .find({ expireAt: { $type: "date", $lte: cutoff }, legalHold: { $ne: true } })
    .sort({ expireAt: 1 })
    .batchSize(batchSize);

  let totalArchived = 0;
  let totalDeleted = 0;
  let batch = [];

  async function flush() {
    if (batch.length === 0) return;
    const ids = batch.map((doc) => doc._id);
    const result = await archiveColl.bulkWrite(
      batch.map((doc) => ({
        replaceOne: { filter: { _id: doc._id }, replacement: doc, upsert: true }
      })),
      { ordered: true }
    );
    await ledgerColl.insertOne({
      job: "archive-and-delete",
      source,
      batchSize: batch.length,
      matched: result.matchedCount,
      upserted: result.upsertedCount,
      ranAt: new Date()
    });
    const deleted = await sourceColl.deleteMany({ _id: { $in: ids } });
    totalArchived += batch.length;
    totalDeleted += deleted.deletedCount;
    batch = [];
  }

  for await (const doc of cursor) {
    batch.push(doc);
    if (batch.length >= batchSize) await flush();
  }
  await flush();

  await lock.updateOne(
    { _id: lockId },
    { $set: { expiresAt: new Date() } }
  );
  return { archived: totalArchived, deleted: totalDeleted };
}
```

Jadwalkan job (misalnya tiap 15 menit dari worker) dan pantau buku besar, bukan stdout skrip. Jika run mati setelah upsert arsip tetapi sebelum penghapusan, run berikutnya mengarsipkan ulang dokumen yang sama (upsert, aman) lalu menghapusnya; jika mati sebelum penulisan arsip, tidak ada yang terhapus. Urutan itu adalah invarian yang harus dijaga di penulisan ulang apa pun.

### Langkah 6: Offload Data Dingin ke Luar Cluster

Selama arsip masih tinggal di cluster yang sama, retensi hanya memindahkan data antar koleksi. Dua opsi mengeluarkannya:

- **Atlas Online Archive** (khusus Atlas) memindahkan dokumen keluar koleksi ke object storage terkelola sesuai jadwal yang Anda tetapkan lewat field tanggal, dan tetap dapat di-query melalui Data Federation. Pakai untuk koleksi historis besar yang sesekali masih perlu diakses, dan batasi koleksi hidup ke jendela aktif.
- **Ekspor ke object store** bisa dipakai di mana saja. Ekspor rentang jatuh tempo dengan `mongodump` ke arsip terkompresi, verifikasi checksum, catat manifes, baru biarkan job penghapusan membuang rentang itu dari MongoDB. Ekspor bulanan periode sebelumnya menjaga ekspor sejajar siklus penagihan dan membuat verifikasi mudah.

```bash
#!/usr/bin/env bash
set -euo pipefail

MONTH="2026-01"
OUT_DIR="/mnt/archive/orders/${MONTH}"
mkdir -p "${OUT_DIR}"

# Ekspor hanya dokumen yang melewati tanggal kedaluwarsa, lewat tenggang, di luar legal hold
cat > "${OUT_DIR}/query.json" <<EOF
{ "expireAt": { "$lt": { "$date": "2026-02-01T00:00:00Z" } }, "legalHold": false }
EOF

mongodump --uri="${ARCHIVE_URI}" \
  --collection=orders \
  --queryFile="${OUT_DIR}/query.json" \
  --gzip \
  --archive="${OUT_DIR}/orders.archive.gz"

sha256sum "${OUT_DIR}/orders.archive.gz" > "${OUT_DIR}/orders.sha256"
aws s3 cp "${OUT_DIR}/orders.archive.gz" \
  "s3://retention-archive/orders/${MONTH}/orders.archive.gz" \
  --sse aws:kms
aws s3 cp "${OUT_DIR}/orders.sha256" \
  "s3://retention-archive/orders/${MONTH}/orders.sha256"
```

Catat manifes (kunci objek, checksum, jumlah dokumen dari ekspor) di buku besar, lalu jalankan job penghapusan yang dibatasi ke rentang yang diekspor. Verifikasi berupa restore satu bulan sampel di lingkungan staging secara berkala, bukan sekadar checksum.

### Langkah 7: Siapkan Pemantauan dan Peringatan Kedaluwarsa

Penghitung thread TTL memberi tahu apakah reklamasi berjalan. Kumpulkan di setiap scrape dan beri peringatan pada kondisi turunannya.

```javascript
// Penghitung thread TTL di primary
const ttl = db.serverStatus().metrics.ttl;
printjson({
  deletedDocuments: ttl.deletedDocuments,
  passes: ttl.passes,
  subPasses: ttl.subPasses
});

// Pastikan monitor aktif dan seberapa lama ia tidur antar pass
printjson(db.adminCommand({ getParameter: 1, ttlMonitorEnabled: 1 }));
printjson(db.adminCommand({ getParameter: 1, ttlMonitorSleepSecs: 1 }));
```

Beri peringatan pada tiga sinyal: `passes` tidak naik dalam jendela 5 menit (thread macet atau node bukan primary), jumlah dokumen terlambat kedaluwarsa (query pada field `expireAt` terindeks) tumbuh melewati tenggang, dan pertumbuhan penyimpanan koleksi tidak merespons kedaluwarsa. Untuk pipeline arsip, beri peringatan pada jeda buku besar — tidak ada entri `archive-and-delete` di interval yang diharapkan — dan dokumen kunci yang tertahan lebih lama dari satu run.

```javascript
// Verifikasi harian: berapa dokumen terlambat melewati jendela tenggang 24 jam?
const overdue = db.auditEvents.countDocuments({
  expireAt: { $type: "date", $lt: new Date(Date.now() - 24 * 60 * 60 * 1000) },
  legalHold: false
});
print(`Audit event terlambat setelah tenggang 24 jam: ${overdue}`);
```

### Langkah 8: Buktikan Penghapusan dan Tangani Permintaan Penghapusan Data

Untuk setiap koleksi di matriks, jalankan hitungan verifikasi harian dan tulis hasilnya ke koleksi buku besar. Nol adalah buktinya; bukan nol adalah insiden. Ketika permintaan penghapusan data subjek datang, tangani setiap salinan secara eksplisit dan catat tiap langkah:

- Hapus dari koleksi hidup berdasarkan identifier subjek yang terindeks.
- Hapus dari koleksi arsip berdasarkan identifier yang sama.
- Temukan dan hapus catatan subjek di ekspor object store (query berdasarkan identifier, hasilkan versi ekspor baru, catat kedua manifes).
- Catat tanggal kedaluwarsa backup — backup menua mengikuti jadwalnya sendiri, dan entri buku besar harus menyatakan tanggal setelah salinan mana pun tidak tersisa.

Query verifikasi koleksi hidup biasanya berupa hitungan atas field subjek; pastikan field itu terindeks agar proses penghapusan tidak menjadi collection scan.

### Langkah 9: Luncurkan Perubahan Kebijakan Tanpa Kehilangan Data

Mengubah periode retensi adalah operasi data, bukan sunting konfigurasi. Perlebar dulu: perpanjang periode dan backfill `expireAt` untuk dokumen yang ada sebelum hal lainnya, sehingga tidak ada dokumen kedaluwarsa yang menurut kebijakan baru harus disimpan. Persempit hanya setelah jalur arsip untuk rentang terdampak terverifikasi: backfill `expireAt` yang lebih singkat, pastikan job arsip berjalan dan buku besarnya menunjukkan jumlah yang diharapkan, baru biarkan indeks TTL atau job menghapus.

Untuk setiap perubahan, urutkan operasi sebagai: berkas kebijakan, skrip backfill (hitung dry-run dulu), run job arsip untuk rentang terdampak, lalu query verifikasi. Simpan versi kebijakan sebelumnya di buku besar agar reviewer di masa depan dapat merekonstruksi aturan yang mengesahkan penghapusan tertentu. Jangan pernah drop lalu buat ulang indeks TTL sebagai jalan pintas perubahan periode — drop mematikan kedaluwarsa selama indeks absen, dan membuatnya kembali langsung memproses seluruh backlog dalam satu ledakan.
