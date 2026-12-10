---
title: "Cheatsheet Tipe Data dan Konversi Tipe PostgreSQL"
description: "Referensi cepat untuk memilih tipe data PostgreSQL, melakukan cast antar tipe secara aman, dan menghindari bug pembulatan, zona waktu, serta presisi yang ditimbulkan tipe data di produksi."
category: "database"
technology: "postgres"
difficulty: "intermediate"
type: "cheatsheet"
locale: "id"
---

# Cheatsheet Tipe Data dan Konversi Tipe PostgreSQL

## Tabel Referensi Cepat

| Aksi | Perintah / Kode | Deskripsi |
|------|-----------------|-----------|
| Desimal eksak | `numeric(12,2)` | Presisi arbitrer; satu-satunya tipe aman untuk uang |
| Auto-increment | `GENERATED ALWAYS AS IDENTITY` | Lebih disarankan daripada `serial` di PostgreSQL modern |
| Teks tanpa batas | `text` | Performa sama dengan `varchar`, tanpa cek panjang |
| Timestamp berzona | `timestamptz` | Menyimpan UTC, ditampilkan sesuai zona sesi |
| Membuat UUID | `gen_random_uuid()` | Sudah bawaan sejak PostgreSQL 13 |
| UUID terurut waktu | `uuidv7()` | UUID yang dapat diurutkan, tersedia di PostgreSQL 18 ke atas |
| Kolom array | `integer[]` | Indeks mulai dari satu, bisa diindeks GIN |
| Kolom rentang | `tstzrange` | Mendukung operator overlap dan containment |
| Himpunan enumerasi | `CREATE TYPE ... AS ENUM` | Terurut, terketik, sulit diubah |
| Subtipe berbatas | `CREATE DOMAIN` | Aturan `CHECK` plus `NOT NULL` yang dapat dipakai ulang |
| Memeriksa tipe nilai | `SELECT pg_typeof(expr);` | Mengembalikan nama tipe hasil resolusi |
| Cast sebuah nilai | `expr::target_type` | Bentuk singkat `CAST` di PostgreSQL |
| Cast lewat fungsi | `CAST(expr AS target_type)` | Bentuk standar SQL, hasil identik |
| Memotong, bukan membulatkan | `trunc(numeric, scale)` | `round` membulatkan, `trunc` memotong digit |
| Memformat timestamp | `to_char(ts, 'YYYY-MM-DD')` | Format keluaran yang stabil terhadap locale |
| Mengurai teks menjadi tanggal | `to_date('2026-02-14', 'YYYY-MM-DD')` | Format eksplisit lebih baik daripada parsing implisit |
| Mengubah tipe kolom | `ALTER TABLE ... ALTER COLUMN ... TYPE` | Menulis ulang tabel kecuali cast-nya binary-coercible |

## Perintah Umum

### Tipe Numerik

```sql
-- Keluarga integer: 2, 4, dan 8 byte. Overflow memicu 22003, bukan wrap-around.
CREATE TABLE counters (
  id        integer PRIMARY KEY,
  hits      bigint  NOT NULL DEFAULT 0,
  ratio     real,
  latitude  double precision,
  amount    numeric(14,2) NOT NULL
);

-- Pembagian integer memotong desimal; cast salah satu operand sebelum membagi
SELECT 7 / 2;                    -- 3
SELECT 7::numeric / 2;           -- 3.5
SELECT round(7::numeric / 2, 2); -- 3.50

-- numeric membulatkan setengah menjauhi nol; float8 mengikuti representasi biner
SELECT round(2.5::numeric);      -- 3
SELECT round(2.5::float8);       -- 3
SELECT 0.1::float8 + 0.2::float8 = 0.3::float8;  -- false

-- JANGAN memakai money untuk penyimpanan: pembulatan mengikuti lc_monetary
-- Gunakan numeric(14,2) plus kolom kode mata uang terpisah.
```

### Tipe Karakter dan Teks

```sql
-- text dan varchar(n) sama secara internal; varchar hanya menambah cek panjang
CREATE TABLE labels (
  slug     text        NOT NULL UNIQUE,
  title    varchar(200) NOT NULL,
  code     char(4)     NOT NULL   -- diisi spasi, sebaiknya dihindari
);

-- char(n) mengisi spasi dan mengabaikannya saat perbandingan
SELECT length('ab'::char(4));    -- 4
SELECT 'ab'::char(4) = 'ab';     -- true, spasi di belakang diabaikan

-- Cek panjang memang murah, tetapi menghalangi fleksibilitas di masa depan
ALTER TABLE labels ALTER COLUMN title TYPE text;  -- hanya ubah metadata

-- Fungsi string yang layak dihafal
SELECT left('postgresql', 4);            -- post
SELECT split_part('a.b.c', '.', 2);      -- b
SELECT regexp_replace('v1.2.3', '\d+$', 'x');  -- v1.2.x
SELECT string_agg(slug, ', ' ORDER BY slug) FROM labels;
```

### Tipe Tanggal dan Waktu

```sql
-- timestamptz menyimpan UTC mikrodetik; timestamp menyimpan jam dinding tanpa zona
CREATE TABLE events (
  id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  happened_at timestamptz NOT NULL DEFAULT now(),
  local_date  date        NOT NULL,
  duration    interval    NOT NULL DEFAULT '0 minutes'
);

-- Instan yang sama, ditampilkan pada dua sesi berbeda
SET TIME ZONE 'Asia/Jakarta';
SELECT '2026-03-01 09:00:00+00'::timestamptz;  -- 2026-03-01 16:00:00+07
SET TIME ZONE 'UTC';
SELECT '2026-03-01 09:00:00+00'::timestamptz;  -- 2026-03-01 09:00:00+00

-- now() adalah waktu mulai transaksi; clock_timestamp() membaca jam sebenarnya
SELECT now(), clock_timestamp(), statement_timestamp();

-- Potong untuk pengelompokan, ekstrak untuk pelaporan
SELECT date_trunc('hour', happened_at) AS bucket, count(*)
FROM events GROUP BY 1 ORDER BY 1 DESC;

SELECT extract(epoch FROM happened_at) AS unix_seconds,
       extract(isodow FROM local_date)  AS iso_weekday
FROM events;

-- Aritmetika interval mengikuti aturan kalender, bukan detik tetap
SELECT '2026-01-31'::date + interval '1 month';  -- 2026-02-28
```

### Tipe UUID, Boolean, dan Jaringan

```sql
CREATE TABLE api_keys (
  id         uuid        PRIMARY KEY DEFAULT gen_random_uuid(),
  active     boolean     NOT NULL DEFAULT true,
  issued_ip  inet,
  subnet     cidr,
  hardware   macaddr
);

-- Boolean menerima literal teks berikut; tetap pakai boolean asli di kode
SELECT 'yes'::boolean, 'off'::boolean, 't'::boolean;

-- Tipe jaringan memvalidasi input dan mendukung operator containment
SELECT '10.0.0.5'::inet << '10.0.0.0/24'::cidr;  -- true
SELECT '10.0.0.5/24'::inet;                      -- 10.0.0.5/24
SELECT host('10.0.0.5/24'::inet);                -- 10.0.0.5
SELECT network('10.0.0.5/24'::inet);             -- 10.0.0.0/24

-- Muatan biner: bytea memakai input/output hex secara default
SELECT encode(decode('deadbeef', 'hex'), 'base64');
```

### Tipe Array, Rentang, dan Komposit

```sql
-- Array: indeks mulai dari satu, berbentuk persegi, dapat diindeks GIN
CREATE TABLE articles (
  id    bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  tags  text[] NOT NULL DEFAULT '{}'
);

INSERT INTO articles (tags) VALUES (ARRAY['sql', 'types']), ('{indexing}');

SELECT id, tags[1] AS first_tag, array_length(tags, 1) AS tag_count
FROM articles;

SELECT id FROM articles WHERE tags @> ARRAY['sql'];      -- mengandung
SELECT id FROM articles WHERE 'sql' = ANY (tags);        -- keanggotaan
SELECT id, unnest(tags) AS tag FROM articles;            -- dipecah per elemen

CREATE INDEX articles_tags_gin ON articles USING gin (tags);

-- Rentang: pas untuk pemesanan, jendela harga, dan masa berlaku
CREATE TABLE reservations (
  id     bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  room   text NOT NULL,
  during tstzrange NOT NULL,
  EXCLUDE USING gist (room WITH =, during WITH &&)  -- cegah pemesanan ganda
);

SELECT '[2026-05-01, 2026-05-04)'::tstzrange && '[2026-05-03, 2026-05-06)'::tstzrange;  -- true
SELECT lower(during), upper(during) FROM reservations;

-- Tipe komposit dan domain membawa validasi ke setiap tabel yang memakainya
CREATE TYPE money_amount AS (currency char(3), value numeric(14,2));
CREATE DOMAIN email_address AS text
  CHECK (VALUE ~ '^[^@\s]+@[^@\s]+\.[^@\s]+$');
```

### Sintaks Cast dan Presedensinya

```sql
-- Tiga bentuk eksplisit yang setara
SELECT '42'::integer, CAST('42' AS integer), integer '42';

-- Operator :: mengikat kuat; beri tanda kurung pada ekspresi majemuk
SELECT (1 + 2)::text;      -- '3'
SELECT (amount * 1.1)::numeric(14,2) FROM counters;

-- Cast berantai melewati tipe perantara
SELECT '  42 '::text::integer;   -- 42, spasi dipangkas oleh fungsi input integer
SELECT '42abc'::integer;         -- ERROR: invalid input syntax for type integer

-- Konversi aman tanpa melempar exception
SELECT CASE WHEN v ~ '^[0-9]+$' THEN v::integer END
FROM (VALUES ('42'), ('x7')) AS t(v);           -- 42, NULL

-- Teks ke nilai temporal: selalu sebutkan formatnya
SELECT to_date('14/02/2026', 'DD/MM/YYYY');
SELECT to_timestamp('2026-02-14 08:30', 'YYYY-MM-DD HH24:MI');
SELECT to_number('1.234,56', '9G999D99');       -- 1234.56 dengan locale yang cocok
```

### Memeriksa dan Mengubah Tipe Kolom

```sql
-- Tipe apa yang sebenarnya diresolusi perencana query?
SELECT pg_typeof(1), pg_typeof(1.0), pg_typeof('1'::text), pg_typeof(now());

-- Inventarisasi kolom sebuah tabel
SELECT column_name, data_type, numeric_precision, numeric_scale,
       character_maximum_length, is_nullable
FROM information_schema.columns
WHERE table_schema = 'public' AND table_name = 'counters'
ORDER BY ordinal_position;

-- Ubah tipe dengan konversi eksplisit untuk data yang memerlukannya
ALTER TABLE counters
  ALTER COLUMN ratio TYPE numeric(6,3) USING round(ratio::numeric, 3);

-- Melebarkan varchar tanpa tulis ulang; menyempitkan selalu menulis ulang
ALTER TABLE labels ALTER COLUMN title TYPE varchar(400);
```

## Potongan Kode

### Mencegah Bug Pembulatan Numerik

```sql
-- Simpan nominal sebagai numeric dan lakukan aritmetika hanya dalam numeric
CREATE TABLE invoices (
  id     bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  total  numeric(14,2) NOT NULL CHECK (total >= 0),
  tax    numeric(14,2) NOT NULL
);

-- Hitung pajak sekali, dalam numeric, dan bulatkan eksplisit di batas akhir
INSERT INTO invoices (total, tax)
VALUES (99.99, round(99.99::numeric * 0.11, 2));

-- Jangan pernah membandingkan float dengan sama-dengan; pakai toleransi
SELECT abs(a - b) < 1e-9 AS equal_enough FROM (VALUES (0.1 + 0.2, 0.3)) AS t(a, b);

-- Agregasi jumlah besar dalam numeric; float8 kehilangan sen setelah miliaran baris
SELECT sum(total::numeric) AS revenue FROM invoices;
```

### Penanganan Timestamp yang Aman terhadap Zona Waktu

```sql
-- Aturan: simpan timestamptz, jangan timestamp, dan biarkan klien menentukan tampilan
CREATE TABLE sessions (
  id         uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  started_at timestamptz NOT NULL DEFAULT now(),
  ended_at   timestamptz
);

-- Kelompokkan per hari lokal tanpa merusak instan yang tersimpan
SELECT (started_at AT TIME ZONE 'Asia/Jakarta')::date AS local_day, count(*)
FROM sessions
GROUP BY 1
ORDER BY 1 DESC;

-- Ubah tanggal bisnis naif menjadi instan yang sebenarnya
SELECT ('2026-06-01 00:00'::timestamp AT TIME ZONE 'Asia/Jakarta');

-- Jaga agar interval tidak aneh ketika waktu selesai masih kosong
SELECT id, coalesce(ended_at, now()) - started_at AS duration FROM sessions;
```

### Siklus Hidup Tipe Enum dan Domain

```sql
-- Enum ringkas dan terurut, tetapi nilai hanya bisa ditambah, tidak dihapus
CREATE TYPE order_status AS ENUM ('pending', 'paid', 'shipped', 'cancelled');

CREATE TABLE orders (
  id     bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  status order_status NOT NULL DEFAULT 'pending'
);

SELECT * FROM orders WHERE status >= 'paid';   -- urutan enum mengikuti deklarasi

ALTER TYPE order_status ADD VALUE IF NOT EXISTS 'refunded' AFTER 'shipped';

-- Domain memusatkan validasi lintas tabel
CREATE DOMAIN positive_qty AS integer CHECK (VALUE > 0);
CREATE TABLE order_items (
  order_id bigint       NOT NULL REFERENCES orders (id),
  quantity positive_qty NOT NULL
);

-- Periksa dan hapus dengan kesadaran akan dependensi
SELECT t.typname, t.typtype, e.enumlabel
FROM pg_type t LEFT JOIN pg_enum e ON e.enumtypid = t.oid
WHERE t.typname = 'order_status'
ORDER BY e.enumsortorder;
```

### Mengonversi Field JSONB dengan Aman

```sql
-- json menyimpan teks apa adanya; jsonb menormalkan kunci dan bisa diindeks
CREATE TABLE shipments (
  id      bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  payload jsonb NOT NULL
);

INSERT INTO shipments (payload)
VALUES ('{"weight": 2.5, "units": "kg", "stops": [{"city": "Bandung"}]}');

-- Ekstrak sebagai teks dulu, lalu cast ke tipe yang benar-benar dibutuhkan
SELECT (payload ->> 'weight')::numeric(8,2) AS weight,
       payload ->> 'units'                 AS units,
       payload #>> '{stops,0,city}'        AS first_city
FROM shipments;

-- Lindungi diri dari nilai cacat yang dikirim sistem hulu
SELECT (payload ->> 'weight')::numeric(8,2)
FROM shipments
WHERE jsonb_typeof(payload -> 'weight') = 'number';

-- Query containment bisa memakai indeks GIN
CREATE INDEX shipments_payload_gin ON shipments USING gin (payload);
SELECT id FROM shipments WHERE payload @> '{"units": "kg"}';
```

### Perubahan Tipe Kolom Tanpa Downtime

```sql
-- ALTER TYPE langsung menulis ulang tabel di bawah ACCESS EXCLUSIVE. Untuk tabel
-- besar, lakukan bertahap: kolom baru, backfill berbatch, dual write, lalu tukar.
ALTER TABLE invoices ADD COLUMN total_cents bigint;

-- Backfill dalam batch terbatas agar vacuum dan replika tetap mengejar
UPDATE invoices SET total_cents = round(total * 100)::bigint
WHERE total_cents IS NULL AND id IN (
  SELECT id FROM invoices WHERE total_cents IS NULL LIMIT 5000
);

-- Setelah aplikasi menulis kedua kolom, alihkan jalur baca lalu hapus
ALTER TABLE invoices RENAME COLUMN total TO total_legacy;
ALTER TABLE invoices RENAME COLUMN total_cents TO total;
-- Validasi jumlah baris sebelum menghapus kolom lama:
SELECT count(*) FROM invoices WHERE total IS NULL;
```
