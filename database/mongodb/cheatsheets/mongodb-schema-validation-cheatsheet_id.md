---
title: "Cheat Sheet Validasi Skema MongoDB"
description: "Referensi cepat untuk menegakkan bentuk dokumen di MongoDB: validator $jsonSchema, semantik validationLevel dan validationAction, pembaruan via collMod, audit dokumen lama, serta rollout bertahap dari warn ke error."
category: "database"
technology: "mongodb"
difficulty: "advanced"
type: "cheatsheet"
locale: "id"
---

# Cheat Sheet Validasi Skema MongoDB

Validasi skema memindahkan sebagian kontrak data dari lapisan aplikasi ke dalam server. Validator collection adalah dokumen query filter yang dievaluasi pada setiap write, dan server mengembalikan `DocumentValidationFailure` (kode error 121) ketika sebuah dokumen melanggar aturan. Cheat sheet ini membahas set keyword `$jsonSchema`, dua tombol yang mengatur kapan dan bagaimana validasi bekerja (`validationLevel` dan `validationAction`), serta pola operasional untuk memperkenalkan validasi pada collection yang sudah berisi data.

## Tabel Referensi Cepat

| Aksi | Perintah / Kode | Deskripsi |
|------|-----------------|-----------|
| Buat collection dengan validator | `db.createCollection("orders", { validator: S })` | Melampirkan validator `S` saat pembuatan |
| Tambah validator ke collection lama | `db.runCommand({ collMod: "orders", validator: S })` | Bekerja pada collection yang sudah berisi dokumen |
| Baca validator aktif | `db.getCollectionInfos({ name: "orders" })[0].options.validator` | Mengembalikan dokumen validator atau `undefined` |
| Aktifkan mode hanya peringatan | `{ validationAction: "warn" }` pada `collMod` | Write tetap berhasil, pelanggaran hanya dicatat di log |
| Tegakkan penolakan | `{ validationAction: "error" }` pada `collMod` | Aksi default; write yang melanggar gagal |
| Validasi semua write | `{ validationLevel: "strict" }` | Level default; insert dan semua update diperiksa |
| Lewati dokumen yang sudah tidak valid | `{ validationLevel: "moderate" }` | Update pada dokumen tidak valid tidak diperiksa ulang |
| Matikan validasi | `db.runCommand({ collMod: "orders", validationLevel: "off" })` | Dokumen validator tetap ada tetapi tidak dievaluasi |
| Hapus validator | `db.runCommand({ collMod: "orders", validator: {} })` | Validator kosong cocok dengan semua dokumen |
| Audit dokumen yang melanggar | `db.orders.find({ $nor: [{ $jsonSchema: S }] })` | Menjalankan skema sebagai query filter |
| Hitung pelanggaran sebelum menegakkan | `db.orders.countDocuments({ $nor: [{ $jsonSchema: S }] })` | Ukuran pekerjaan pembersihan yang menanti |
| Tulis satu dokumen melewati validasi | `db.orders.insertOne(doc, { bypassDocumentValidation: true })` | Butuh privilege `bypassDocumentValidation` |
| Daftar semua validator di database | `db.getCollectionInfos({ type: "collection" })` | Filter hasil pada `options.validator` |
| Kenali error di log aplikasi | `error.code === 121` | `DocumentValidationFailure` |

## Perintah Umum

### Membuat Collection dengan Validator

`createCollection` adalah satu-satunya cara melampirkan validator sebelum write pertama masuk ke collection baru. Perhatikan bahwa `jsonSchema` memvalidasi dokumen tingkat atas saja, sehingga setiap objek bersarang memerlukan array `required` sendiri — daftar `required` pada induk tidak melindungi field di dalam `lines`.

```javascript
db.createCollection("orders", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      title: "Kontrak pesanan",
      required: ["orderId", "customerId", "status", "total", "createdAt"],
      additionalProperties: false,
      properties: {
        _id: { bsonType: "objectId" },
        orderId: { bsonType: "string", minLength: 8, maxLength: 32 },
        customerId: { bsonType: "objectId" },
        status: { enum: ["pending", "paid", "shipped", "cancelled"] },
        total: { bsonType: "decimal", minimum: 0 },
        currency: { bsonType: "string", pattern: "^[A-Z]{3}$" },
        lines: {
          bsonType: "array",
          minItems: 1,
          items: {
            bsonType: "object",
            required: ["sku", "qty", "unitPrice"],
            additionalProperties: false,
            properties: {
              sku: { bsonType: "string", minLength: 1 },
              qty: { bsonType: "int", minimum: 1, maximum: 999 },
              unitPrice: { bsonType: "decimal", minimum: 0 }
            }
          }
        },
        createdAt: { bsonType: "date" }
      }
    }
  },
  validationLevel: "strict",
  validationAction: "error"
});
```

`additionalProperties: false` adalah setelan paling ketat yang masih berguna, tetapi artinya setiap field baru yang ditambahkan deployment berikutnya harus disertai pembaruan validator lebih dulu. Hilangkan opsi ini bila Anda menginginkan write yang kompatibel ke depan.

### Menambahkan Validator ke Collection yang Sudah Ada

`collMod` adalah perintah tingkat database — jalankan pada database yang memiliki collection tersebut. Mengubah validator tidak pernah menulis ulang dokumen lama: setiap dokumen baru diperiksa saat ia ditulis kembali.

```javascript
const validator = {
  $jsonSchema: {
    bsonType: "object",
    required: ["email", "tier"],
    properties: {
      email: { bsonType: "string", pattern: "^[^@]+@[^@]+\\.[a-z]{2,}$" },
      tier: { enum: ["free", "pro", "enterprise"] }
    }
  }
};

const result = db.runCommand({
  collMod: "customers",
  validator,
  validationLevel: "moderate",
  validationAction: "warn"
});

print(result.ok === 1 ? "validator terpasang" : "collMod gagal: " + tojson(result));
```

Menjalankan dengan `validationLevel: "moderate"` dan `validationAction: "warn"` lebih dulu adalah jalur pengenalan yang aman. Anda mendapatkan pelanggaran yang teramati di log server tanpa menolak trafik hidup, dan itulah satu-satunya cara mengukur besarnya pekerjaan pembersihan sebelum penegakan menjadi wajib.

### Mengubah Validation Level

`strict` memvalidasi setiap insert dan setiap update. `moderate` tetap memvalidasi insert, tetapi hanya memeriksa ulang update yang menyentuh dokumen yang saat ini valid — dokumen warisan yang sudah melanggar skema bisa ditambal tanpa harus dipaksa patuh dalam operasi yang sama. Itu membuat `moderate` menjadi level yang tepat selama migrasi pembersihan masih berjalan.

```javascript
// Amati pelanggaran selama satu periode, lalu ketatkan satu langkah demi satu.
db.runCommand({ collMod: "customers", validationLevel: "moderate", validationAction: "warn" });

// Setelah job pembersihan melaporkan nol pelanggaran, ubah aksinya lebih dulu.
db.runCommand({ collMod: "customers", validationAction: "error" });

// Baru kemudian pindah ke strict, yang juga memblokir update dokumen warisan.
db.runCommand({ collMod: "customers", validationLevel: "strict" });
```

### Membaca dan Membandingkan Validator Aktif

`getCollectionInfos` murah dan bekerja pada collection apa pun, termasuk yang bukan Anda buat. Bandingkan hasilnya dengan validator di source control untuk menangkap penyimpangan akibat `collMod` manual di produksi.

```javascript
const options = db.getCollectionInfos({ name: "customers" })[0].options;

if (!options.validator || Object.keys(options.validator).length === 0) {
  print("tidak ada validator terpasang");
} else {
  printjson({
    level: options.validationLevel || "strict",
    action: options.validationAction || "error",
    validator: options.validator
  });
}
```

### Mengaudit Dokumen yang Melanggar Skema

`jsonSchema` juga berfungsi sebagai operator query, sehingga dokumen yang sama bisa dipakai untuk menemukan pelanggar. `$nor` membalik pencocokan, memberi Anda himpunan dokumen yang saat ini akan ditolak validator.

```javascript
const schema = { $jsonSchema: { required: ["email", "tier"] } };

const broken = db.customers.countDocuments({ $nor: [schema] });
print(`dokumen yang akan gagal validasi: ${broken}`);

// Telusuri berurutan berdasarkan _id agar skrip backfill bisa melanjutkan dengan aman.
db.customers
  .find({ $nor: [schema] }, { _id: 1 })
  .sort({ _id: 1 })
  .limit(500)
  .forEach((doc) => print(doc._id));
```

Query ini tidak memakai index kecuali kondisi skema dapat diindeks, jadi jalankan perhitungan pada collection besar di jendela trafik rendah dan hentikan dengan `db.currentOp()` serta `db.killOp()` bila mulai bersaing dengan pembacaan produksi.

### Menonaktifkan dan Menghapus Validator

`validationLevel: "off"` menonaktifkan evaluasi sambil mempertahankan dokumen validator, berguna ketika Anda perlu menjalankan migrasi massal yang sementara menulis dokumen di luar kontrak. Memberikan validator kosong menghapus aturan sepenuhnya — collection lalu menerima bentuk apa pun.

```javascript
// Bypass sementara untuk migrasi massal.
db.runCommand({ collMod: "customers", validationLevel: "off" });

// ... jalankan migrasi, lalu kembalikan level sebelumnya.
db.runCommand({ collMod: "customers", validationLevel: "strict" });

// Penghapusan permanen.
db.runCommand({ collMod: "customers", validator: {} });
```

Mengembalikan level setelah migrasi tidak terjadi otomatis. Skripkan penonaktifan dan pengaktifan kembali dalam satu proses migrasi agar job yang terhenti tidak membiarkan collection produksi tanpa perlindungan dalam waktu lama.

### Melewati Validasi untuk Satu Write

`bypassDocumentValidation` adalah opsi per operasi yang tersedia pada `insert`, `update`, `findAndModify`, dan stage agregasi yang menulis (`$out`, `$merge`). Opsi ini membutuhkan aksi `bypassDocumentValidation` pada database collection tersebut, jadi berikan ke role migrasi khusus, bukan ke user aplikasi.

```javascript
db.orders.insertOne(
  { orderId: "legacy-0001", total: NumberDecimal("0") },
  { bypassDocumentValidation: true }
);
```

Karena opsi ini bersifat per operasi, bypass tidak pernah menjadi celah permanen — write biasa berikutnya dari koneksi yang sama akan divalidasi lagi.

### Mendaftar Validator di Seluruh Database

```javascript
db.getCollectionInfos({ type: "collection" })
  .filter((info) => info.options && info.options.validator
    && Object.keys(info.options.validator).length > 0)
  .forEach((info) => print(`${info.name} -> ${info.options.validationAction || "error"}`));
```

Menjalankan ini setelah rilis adalah cara cepat memastikan setiap collection yang seharusnya terlindungi benar-benar terlindungi. Collection yang tidak muncul di output diam-diam menerima dokumen dengan bentuk apa pun.

## Potongan Kode

### Keyword Tipe BSON

Keyword `bsonType` menerima satu nama tipe atau array nama. Tipe numerik berbeda pada level BSON, sehingga field yang ditulis sebagai `int` gagal terhadap aturan `long` dan sebaliknya — inilah kejutan paling umum ketika memvalidasi collection lama yang diisi oleh driver berbeda.

```text
object      Dokumen tertanam                 string      String UTF-8
array       Array nilai                      bool        Boolean
objectId    ObjectId                         date        Tanggal BSON
int         Integer bertanda 32-bit          long        Integer bertanda 64-bit
double      Double IEEE-754                  decimal     Desimal 128-bit
number      Semua tipe numerik (union)       null        Nilai null
regex       Ekspresi reguler BSON            binData     Data biner
timestamp   Timestamp BSON                   minKey      Sentinel kunci minimum
maxKey      Sentinel kunci maksimum
```

Utamakan `number` daripada `int` atau `double` ketika field mungkin ditulis oleh driver berbeda — driver Node.js menyimpan bilangan bulat sebagai `double` atau `int` tergantung besarnya, dan aturan `int` yang ketat akan menolak write yang sebenarnya wajar.

### Batasan Skalar: Pattern, Panjang, Rentang, Enum

```javascript
const profileSchema = {
  $jsonSchema: {
    bsonType: "object",
    required: ["username", "age", "country"],
    properties: {
      username: { bsonType: "string", minLength: 3, maxLength: 24, pattern: "^[a-z0-9_]+$" },
      age: { bsonType: "int", minimum: 13, exclusiveMaximum: 120 },
      country: { bsonType: "string", pattern: "^[A-Z]{2}$" },
      newsletter: { bsonType: "bool" },
      score: { bsonType: "double", minimum: 0, maximum: 1, multipleOf: 0.01 }
    }
  }
};
```

`pattern` memakai sintaks ekspresi reguler ECMAScript dan tidak berjangkar kecuali Anda menambahkan `^` dan `$`. `enum` tidak membutuhkan `bsonType` pendamping, tetapi menambahkannya mencegah koersi tipe yang tidak diinginkan membuat nilai numerik cocok dengan entri enum string.

### Objek Bersarang dan Array

```javascript
const shippingSchema = {
  $jsonSchema: {
    bsonType: "object",
    required: ["address"],
    properties: {
      address: {
        bsonType: "object",
        required: ["street", "city", "country"],
        additionalProperties: false,
        properties: {
          street: { bsonType: "string" },
          city: { bsonType: "string" },
          country: { bsonType: "string", pattern: "^[A-Z]{2}$" },
          postcode: { bsonType: "string" }
        }
      },
      tags: {
        bsonType: "array",
        maxItems: 12,
        uniqueItems: true,
        items: { bsonType: "string", minLength: 1 }
      }
    }
  }
};
```

`items` menerapkan satu skema ke setiap elemen bila diberikan sebagai objek, atau skema posisional bila diberikan sebagai array. `uniqueItems: true` membandingkan nilai secara utuh, sehingga tidak menangkap duplikasi kunci di dalam objek elemen — tegakkan itu di aplikasi.

### Komposisi Logika dengan `$and`, `$or`, `$not`, `$nor`

`$jsonSchema` tingkat atas tidak bisa digabung dengan operator lain dalam objek yang sama. Bungkus kondisi campuran dalam `$and`, dan modelkan polimorfisme dengan `$or`.

```javascript
const paymentSchema = {
  $and: [
    { $jsonSchema: { required: ["method", "amount"] } },
    {
      $or: [
        { $jsonSchema: { properties: { method: { enum: ["card"] }, cardLast4: { bsonType: "string" } } } },
        { $jsonSchema: { properties: { method: { enum: ["bank"] }, iban: { bsonType: "string" } } } }
      ]
    },
    { $nor: [{ $jsonSchema: { properties: { amount: { maximum: 0 } } } }] }
  ]
};
```

Setiap cabang `$jsonSchema` adalah asersi independen, yang membuat `$or` berperilaku sebagai union terdiskriminasi pada field `method`. Sertakan diskriminator dalam daftar `required` tersendiri agar dokumen tidak bisa melewati semua cabang dengan menghilangkan field tersebut.

### Rollout Bertahap: Warn, Perbaiki, Tegakkan

Urutan aman untuk collection dengan riwayat bertahun-tahun memakai validator yang sama pada tiga intensitas. Setiap langkah adalah satu `collMod`, jadi rollback hanya berjarak satu perintah.

```javascript
const validator = { $jsonSchema: { required: ["email", "tier"] } };

// Langkah 1 — amati. Tidak ada yang ditolak; pelanggaran muncul di log server.
db.runCommand({ collMod: "customers", validator, validationLevel: "moderate", validationAction: "warn" });

// Langkah 2 — ukur. Harus menurun ke nol seiring skrip backfill berjalan.
print("pelanggaran tersisa: " + db.customers.countDocuments({ $nor: [validator] }));

// Langkah 3 — tegakkan. Lakukan hanya ketika Langkah 2 melaporkan nol.
db.runCommand({ collMod: "customers", validator, validationLevel: "moderate", validationAction: "error" });

// Langkah 4 — ketatkan. Turut memblokir update pada dokumen warisan.
db.runCommand({ collMod: "customers", validationLevel: "strict" });
```

Langkah 3 dengan `moderate` sengaja dibedakan dari Langkah 4 dengan `strict`: yang pertama membiarkan dokumen yang baru sebagian termigrasi diperbarui tanpa penulisan ulang penuh, yang kedua menolak sampai dokumen itu patuh. Melewati `moderate` berarti write pertama ke dokumen warisan gagal, yang muncul sebagai lonjakan error 121 di aplikasi alih-alih sebagai migrasi yang terkendali.

### Menangani Kegagalan Validasi di Driver Node.js

```javascript
import { MongoServerError } from "mongodb";

async function insertOrder(collection, order) {
  try {
    await collection.insertOne(order);
  } catch (error) {
    if (error instanceof MongoServerError && error.code === 121) {
      // errInfo menyimpan keyword dan path yang gagal, itulah yang Anda butuhkan di log.
      const details = error.errInfo && error.errInfo.details;
      console.error("pesanan ditolak validator", JSON.stringify(details));
      throw new Error("Pesanan tidak sesuai kontrak collection");
    }
    throw error;
  }
}
```

`errInfo.details` menyebutkan keyword yang gagal (`required`, `bsonType`, `pattern`) beserta path instance, jadi catat apa adanya daripada menyusun pesan sendiri. Server tidak melaporkan semua pelanggaran sekaligus — ia melaporkan kegagalan pertama — sehingga dokumen yang sebagian benar mungkin perlu beberapa iterasi untuk diperbaiki.
