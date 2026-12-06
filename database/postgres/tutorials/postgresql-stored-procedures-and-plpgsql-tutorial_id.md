---
title: "Tutorial Stored Procedure dan PL/pgSQL PostgreSQL"
description: "Panduan mendalam pemrograman sisi server di PostgreSQL: perbedaan function dan procedure, alur kendali PL/pgSQL, cursor, penanganan exception, kendali transaksi dengan CALL, pengerasan SECURITY DEFINER, function trigger, serta batas performa antara SQL set-based dan loop baris per baris."
category: "database"
technology: "postgres"
difficulty: "advanced"
type: "tutorial"
locale: "id"
---

# Tutorial Stored Procedure dan PL/pgSQL PostgreSQL

## Ringkasan

PostgreSQL memungkinkan Anda memindahkan logika ke dalam basis data menggunakan PL/pgSQL — bahasa prosedural bawaan PostgreSQL. Tutorial ini membahas siklus lengkap kode sisi server: menulis function skalar maupun function yang mengembalikan himpunan baris, percabangan dan perulangan, mengembalikan hasil lewat `SETOF` dan `TABLE`, menangani error tanpa membatalkan transaksi pemanggil, membungkus alur kerja multi-langkah dalam procedure sungguhan dengan `CALL`, mengeraskan function `SECURITY DEFINER` terhadap serangan `search_path`, serta memasang function trigger pada event tabel. Bagian akhir membahas satu keputusan yang menentukan apakah semua ini membantu atau justru merugikan: kapan loop baris per baris adalah alat yang salah dan pernyataan set-based adalah pilihan yang benar.

## Target Audiens

- Backend dan platform engineer yang sudah menulis SQL di sisi aplikasi dan ingin memindahkan job batch, logika audit, serta aturan integritas data ke dalam basis data.
- Database administrator yang memelihara skrip migrasi, trigger, dan job pemeliharaan yang ditulis dalam PL/pgSQL.
- Ekspektasi tingkat kemampuan pembaca: **Mahir** (nyaman dengan join, transaksi, dan DDL).

## Prasyarat

- Instance PostgreSQL yang berjalan (diasumsikan versi 14 atau lebih baru; `CREATE PROCEDURE` butuh 11+, dan `GENERATED ALWAYS AS IDENTITY` butuh 10+).
- Klien `psql`, atau SQL editor apa pun yang terhubung ke basis data percobaan.
- Pengetahuan kerja tentang `CREATE TABLE`, `INSERT ... SELECT`, transaksi, dan indeks.
- Kemampuan menjalankan `EXPLAIN (ANALYZE, BUFFERS)` dan membaca bentuk keluaran dasarnya.

## Tujuan Pembelajaran

Setelah menyelesaikan tutorial ini, Anda akan dapat:

- Membedakan function dan procedure serta memilih yang tepat untuk suatu tugas.
- Menulis function PL/pgSQL dengan variabel yang dideklarasikan, `RETURN`, dan `RETURNS TABLE`.
- Menggunakan `IF`/`ELSIF`, `CASE`, dan tiga bentuk loop tanpa membocorkan baris maupun himpunan baris.
- Mendeklarasikan dan memakai cursor, serta memutuskan antara gaya pengembalian `SETOF`, `TABLE`, dan `refcursor`.
- Menangkap exception dengan blok `EXCEPTION` dan menjelaskan bagaimana savepoint implisit memengaruhi transaksi pemanggil.
- Mengendalikan transaksi dari dalam procedure memakai `COMMIT` dan `ROLLBACK` di bawah `CALL`.
- Mengeraskan function `SECURITY DEFINER` dengan `search_path` yang dipatok dan kepemilikan berprivilese minimum.
- Memasang function trigger pada event tingkat baris dan menghindari jebakan trigger rekursif yang klasik.
- Menulis ulang loop baris per baris menjadi satu pernyataan set-based ketika loop itulah yang menjadi hambatan.

## Konteks dan Motivasi

Kode aplikasi dan SQL saling menjauh seiring waktu. Sebuah job agregasi malam, skrip backfill, dan endpoint pelaporan masing-masing mengimplementasikan aturan bisnis yang sama dengan cara yang sedikit berbeda, dan basis data akhirnya memiliki tiga definisi tentang "pelanggan aktif". Kode sisi server memberi Anda satu definisi, satu target deployment, dan satu batas transaksi.

Ada juga argumen latensi. Proses batch yang mengambil 50.000 baris ke aplikasi, mentransformasinya di memori, lalu menuliskannya kembali akan menempuh perjalanan bolak-balik jaringan setara 50.000 kali pada kasus terburuk. Data tidak perlu meninggalkan server jika logikanya berjalan di dalam function atau procedure — perencana query melihat seluruh pekerjaan dan dapat memakai indeks, join, serta paralelisme yang tidak dapat diekspresikan versi sisi aplikasi.

Namun argumen ini berlaku dua arah. PL/pgSQL lebih sulit diuji daripada kode aplikasi, lebih sulit dikelola dengan rapi di version control, dan mudah ditulis dengan gaya baris per baris yang sepuluh hingga seratus kali lebih lambat dibanding `UPDATE ... FROM` yang setara. Tutorial ini mengajarkan mekanismenya *dan* batasnya: gunakan basis data untuk pekerjaan berbentuk data, dan simpan orkestrasi serta I/O eksternal di aplikasi.

## Konten Inti

### Function versus Procedure: Apa yang Sebenarnya Berbeda

Sebelum PostgreSQL 11 hanya ada function, dan orang memalsukan procedure dengan mengembalikan `void`. Sejak versi 11 ada dua objek yang berbeda, dan perbedaannya bukan sekadar kosmetik.

```text
| Aspek                 | FUNCTION                              | PROCEDURE                              |
|-----------------------|---------------------------------------|----------------------------------------|
| Cara dipanggil        | SELECT func(...) / dalam ekspresi     | CALL proc(...)                         |
| Mengembalikan nilai   | Wajib (boleh void)                    | Tidak ada                              |
| Kendali transaksi     | Dilarang — selalu dalam transaksi     | COMMIT / ROLLBACK diizinkan            |
| Dipakai di FROM/JOIN  | Ya, jika mengembalikan himpunan       | Tidak                                  |
| Mode argumen default  | IN                                    | IN, OUT, INOUT                         |
| Penggunaan tipikal    | Komputasi, himpunan baris, trigger    | Job multi-langkah, migrasi, batch      |
```

Aturan praktisnya: jika pemanggil membutuhkan hasilnya sebagai data, tulis function. Jika pekerjaannya berupa rangkaian langkah yang harus commit secara bertahap — backfill berbatch, job pemeliharaan yang tidak boleh menahan satu transaksi raksasa — tulis procedure.

```sql
-- Function adalah ekspresi: bisa dipakai di dalam query.
SELECT customer_id, calculate_lifetime_value(customer_id) AS ltv
FROM customers
WHERE created_at > now() - interval '90 days';

-- Procedure adalah perintah: dipanggil, bukan dipilih dari.
CALL rebuild_rollup_tables(date_trunc('month', now()));
```

### Anatomi Function PL/pgSQL

Function PL/pgSQL adalah literal string berisi body yang dibungkus dollar quoting, dengan blok `DECLARE`, blok `BEGIN ... END`, dan bagian `EXCEPTION` opsional.

```sql
CREATE OR REPLACE FUNCTION order_total_with_tax(
    p_order_id   bigint,
    p_tax_rate   numeric DEFAULT 0.11
)
RETURNS numeric
LANGUAGE plpgsql
STABLE
AS $$
DECLARE
    v_subtotal numeric(12, 2);
    v_total    numeric(12, 2);
BEGIN
    SELECT coalesce(sum(quantity * unit_price), 0)
      INTO v_subtotal
      FROM order_items
     WHERE order_id = p_order_id;

    v_total := round(v_subtotal * (1 + p_tax_rate), 2);

    RETURN v_total;
END;
$$;
```

Tiga detail penting di sini. `STABLE` memberi tahu perencana bahwa function tidak mengubah basis data dan mengembalikan hasil yang konsisten dalam satu pernyataan — ini memungkinkannya di-inline atau di-cache dengan cara yang tidak bisa dilakukan function `VOLATILE`. `SELECT ... INTO` menetapkan hasil query ke sebuah variabel dan memunculkan error jika query mengembalikan lebih dari satu baris. Dan `DEFAULT 0.11` membuat argumen kedua opsional, sehingga pemanggilan bisa memberi satu atau dua argumen.

Memberi awalan `p_` pada parameter dan `v_` pada variabel lokal bukan sekadar hiasan. PL/pgSQL menyelesaikan identifier tanpa kualifikasi ke *kolom* lebih dulu di dalam query, tetapi ke *variabel* lebih dulu pada pernyataan prosedural. Tanpa konvensi ini, `WHERE order_id = order_id` diam-diam membandingkan kolom dengan dirinya sendiri dan mengembalikan seluruh baris.

### Alur Kendali: Percabangan dan Perulangan

PL/pgSQL memiliki `IF`/`ELSIF`/`ELSE`, `CASE`, dan tiga bentuk loop: `LOOP`, `WHILE`, dan `FOR`. `RAISE NOTICE` adalah pernyataan cetaknya, dan `RAISE EXCEPTION` membatalkan blok.

```sql
CREATE OR REPLACE FUNCTION classify_order(p_total numeric)
RETURNS text
LANGUAGE plpgsql
IMMUTABLE
AS $$
BEGIN
    IF p_total IS NULL THEN
        RETURN 'unknown';
    ELSIF p_total >= 1000 THEN
        RETURN 'enterprise';
    ELSIF p_total >= 250 THEN
        RETURN 'business';
    ELSE
        RETURN 'starter';
    END IF;
END;
$$;
```

`FOR` atas sebuah query adalah loop yang benar-benar akan Anda pakai, karena ia mengiterasi result set tanpa mewujudkannya di klien:

```sql
CREATE OR REPLACE FUNCTION expire_stale_carts(p_days integer)
RETURNS integer
LANGUAGE plpgsql
AS $$
DECLARE
    v_cart   record;
    v_count  integer := 0;
BEGIN
    FOR v_cart IN
        SELECT id, customer_id
          FROM carts
         WHERE status = 'open'
           AND updated_at < now() - make_interval(days => p_days)
         FOR UPDATE SKIP LOCKED
    LOOP
        UPDATE carts SET status = 'expired' WHERE id = v_cart.id;
        v_count := v_count + 1;
    END LOOP;

    RETURN v_count;
END;
$$;
```

`FOR UPDATE SKIP LOCKED` inilah yang membuat operasi ini aman di bawah konkurensi: dua worker yang menjalankan function yang sama tidak akan saling memblokir, dan tidak satu pun akan mengakhiri keranjang yang sudah diklaim worker lain.

### Mengembalikan Himpunan Baris: SETOF, TABLE, dan Refcursor

Function yang mengembalikan `SETOF <tipe>` atau `RETURNS TABLE (...)` dapat dipakai di klausa `FROM`, di-join, difilter, dan dipaginasi seperti view. Ini adalah bentuk paling berguna untuk logika pelaporan.

```sql
CREATE OR REPLACE FUNCTION customer_revenue_ranking(
    p_since date,
    p_limit integer DEFAULT 10
)
RETURNS TABLE (
    customer_id   bigint,
    customer_name text,
    revenue       numeric,
    rank_position bigint
)
LANGUAGE sql
STABLE
AS $$
    SELECT c.id,
           c.name,
           sum(o.total)                        AS revenue,
           rank() OVER (ORDER BY sum(o.total) DESC) AS rank_position
      FROM customers c
      JOIN orders o ON o.customer_id = c.id
     WHERE o.placed_at >= p_since
       AND o.status = 'paid'
     GROUP BY c.id, c.name
     ORDER BY revenue DESC
     LIMIT p_limit;
$$;
```

Perhatikan `LANGUAGE sql` di sini: body-nya hanya satu query, sehingga SQL lebih cepat dan memungkinkan perencana meng-inline function ke dalam query pemanggil. Gunakan `plpgsql` hanya ketika Anda membutuhkan logika prosedural — percabangan, banyak pernyataan, atau penanganan exception.

`refcursor` adalah opsi ketiga dan ada untuk kasus ketika sebuah procedure perlu mengembalikan beberapa result set yang independen. Ini jarang menjadi pilihan default; pakai hanya jika pemanggil benar-benar membutuhkan beberapa cursor.

### Penanganan Exception dan Savepoint

Blok `EXCEPTION` menangkap error yang muncul di dalam `BEGIN ... END`-nya, dan — inilah bagian yang sering terlewat — memasukinya akan membentuk *savepoint implisit*. Ketika handler berjalan, semua yang dilakukan blok tersebut dibatalkan, termasuk penulisan yang sempat berhasil sebelum kegagalan.

```sql
CREATE OR REPLACE FUNCTION safe_insert_measurement(
    p_sensor_id  text,
    p_value      numeric,
    p_recorded_at timestamptz
)
RETURNS text
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO measurements (sensor_id, value, recorded_at)
    VALUES (p_sensor_id, p_value, p_recorded_at);
    RETURN 'inserted';
EXCEPTION
    WHEN unique_violation THEN
        RETURN 'duplicate';
    WHEN not_null_violation THEN
        RETURN 'missing_field';
    WHEN others THEN
        RAISE WARNING 'unexpected insert failure: % (%)', SQLERRM, SQLSTATE;
        RETURN 'failed';
END;
$$;
```

Di dalam handler, `SQLERRM` menyimpan pesan error dan `SQLSTATE` menyimpan kode lima karakternya. `WHEN others` harus diletakkan paling akhir dan sebaiknya mencatat log alih-alih menelan error — handler yang diam-diam mengembalikan sukses mengubah kegagalan nyata menjadi kehilangan data yang tidak terlihat.

Ada biayanya. Karena setiap blok dengan handler adalah savepoint, membungkus insert yang panas dengan `EXCEPTION WHEN others` menambah overhead subtransaksi pada setiap pemanggilan. Ketika konflik sudah diperkirakan, pilih upsert set-based (`INSERT ... ON CONFLICT DO NOTHING`) dan simpan blok exception untuk jalur yang benar-benar luar biasa.

### Procedure dan Kendali Transaksi

Procedure dapat melakukan commit. Kemampuan tunggal itulah yang membuatnya berguna untuk job panjang: alih-alih satu transaksi menahan lock dan membengkakkan WAL selama dua puluh menit, job tersebut commit setiap seribu baris dan tetap dapat dilanjutkan ulang.

```sql
CREATE OR REPLACE PROCEDURE backfill_order_totals(
    p_batch_size integer DEFAULT 5000
)
LANGUAGE plpgsql
AS $$
DECLARE
    v_processed integer := 0;
    v_batch     integer;
BEGIN
    LOOP
        WITH pending AS (
            SELECT id
              FROM orders
             WHERE total IS NULL
             ORDER BY id
             LIMIT p_batch_size
               FOR UPDATE SKIP LOCKED
        )
        UPDATE orders o
           SET total = (
               SELECT coalesce(sum(quantity * unit_price), 0)
                 FROM order_items i
                WHERE i.order_id = o.id
           )
          FROM pending p
         WHERE o.id = p.id;

        GET DIAGNOSTICS v_batch = ROW_COUNT;
        v_processed := v_processed + v_batch;

        COMMIT;
        RAISE NOTICE 'processed % rows (total %)', v_batch, v_processed;

        EXIT WHEN v_batch < p_batch_size;
    END LOOP;
END;
$$;

CALL backfill_order_totals(2000);
```

Transaksi tidak dapat dikendalikan di dalam function pada kedalaman nesting mana pun, di dalam loop `FOR` atas cursor yang masih terbuka, atau ketika konteks `SECURITY DEFINER` masih memiliki pekerjaan tertunda. Jika Anda mendapat pesan `invalid transaction termination`, salah satu dari tiga hal itu penyebabnya.

Procedure juga tidak dapat dipanggil dari dalam blok transaksi yang dibuka klien — `BEGIN; CALL ...; COMMIT;` gagal karena alasan yang sama. Jalankan dalam mode autocommit dan biarkan procedure yang memiliki batas transaksinya.

### SECURITY DEFINER: Eskalasi Hak Akses yang Benar

Secara default function berjalan dengan hak akses *pemanggil* (`SECURITY INVOKER`). `SECURITY DEFINER` membuatnya berjalan sebagai *pemilik*, yang merupakan cara mengekspos operasi sempit dan teraudit kepada role yang tidak memiliki akses tabel secara langsung.

Jebakannya adalah `search_path`. Penyerang yang dapat membuat schema dan menempatkannya lebih awal dalam path bisa menutupi referensi tabel atau function tanpa kualifikasi, dan function definer Anda akan dengan senang hati mengeksekusi versi mereka dengan hak akses pemilik.

```sql
CREATE ROLE app_reader NOLOGIN;
GRANT USAGE ON SCHEMA public TO app_reader;

CREATE OR REPLACE FUNCTION get_customer_contact(p_customer_id bigint)
RETURNS TABLE (email text, phone text)
LANGUAGE sql
STABLE
SECURITY DEFINER
SET search_path = pg_catalog, public
AS $$
    SELECT email, phone
      FROM public.customers
     WHERE id = p_customer_id;
$$;

REVOKE ALL ON FUNCTION get_customer_contact(bigint) FROM PUBLIC;
GRANT EXECUTE ON FUNCTION get_customer_contact(bigint) TO app_reader;
```

Tiga kebiasaan membuat ini aman: patok `search_path` pada definisi function dengan `SET search_path`, tetap beri kualifikasi schema pada setiap objek di dalam body, dan jalankan `REVOKE ALL ... FROM PUBLIC` sebelum memberikan grant ke role tertentu. PostgreSQL memberikan `EXECUTE` pada function baru kepada `PUBLIC` secara default — melupakan revoke itu berarti diam-diam menerbitkan function tersebut ke setiap role di klaster.

### Function Trigger: Kait Tingkat Baris

Function trigger tidak menerima argumen biasa dan mengembalikan `trigger`. Ia membaca `NEW` dan `OLD`, dan nilai kembaliannya menentukan apa yang terjadi selanjutnya: mengembalikan `NEW` melanjutkan operasi baris, mengembalikan `NULL` melewati operasi tersebut untuk trigger `BEFORE` tingkat baris.

```sql
CREATE TABLE audit_log (
    id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    table_name  text        NOT NULL,
    operation   text        NOT NULL,
    row_pk      bigint      NOT NULL,
    changed_by  text        NOT NULL DEFAULT current_user,
    changed_at  timestamptz NOT NULL DEFAULT now(),
    before_data jsonb,
    after_data  jsonb
);

CREATE OR REPLACE FUNCTION audit_customers()
RETURNS trigger
LANGUAGE plpgsql
SECURITY DEFINER
SET search_path = pg_catalog, public
AS $$
BEGIN
    INSERT INTO public.audit_log (table_name, operation, row_pk, before_data, after_data)
    VALUES (
        TG_TABLE_NAME,
        TG_OP,
        coalesce(NEW.id, OLD.id),
        CASE WHEN TG_OP IN ('UPDATE', 'DELETE') THEN to_jsonb(OLD) END,
        CASE WHEN TG_OP IN ('INSERT', 'UPDATE') THEN to_jsonb(NEW) END
    );
    RETURN coalesce(NEW, OLD);
END;
$$;

CREATE TRIGGER trg_customers_audit
AFTER INSERT OR UPDATE OR DELETE ON customers
FOR EACH ROW
EXECUTE FUNCTION audit_customers();
```

`TG_OP`, `TG_TABLE_NAME`, dan `TG_WHEN` disediakan oleh runtime, itulah sebabnya satu function dapat melayani banyak tabel. Jebakan rekursifnya: jika trigger menulis ke tabel yang sama dengan tempat ia menyala, ia akan menyala lagi dan berulang sampai stack habis. Lindungi dengan `pg_trigger_depth() > 0` atau simpan penulisan audit di tabel terpisah, seperti contoh di atas.

Trigger tingkat pernyataan (`FOR EACH STATEMENT`) menyala sekali per pernyataan dan jauh lebih murah untuk operasi massal, tetapi tidak memiliki `NEW`/`OLD` dan harus memakai transition table (`REFERENCING NEW TABLE AS ...`) untuk melihat baris yang terpengaruh.

### Set-Based versus Baris per Baris: Batas Performa

Sumber terbesar PL/pgSQL lambat di produksi adalah loop yang seharusnya menjadi satu pernyataan. Loop `FOR` atas 100.000 baris mengeksekusi 100.000 pernyataan, masing-masing dengan overhead perencanaan dan eksekusi sendiri, dan perencana tidak dapat melihat melintasi iterasi.

```sql
-- Baris per baris: satu pernyataan per baris, tanpa optimasi lintas baris.
FOR r IN SELECT id FROM orders WHERE total IS NULL LOOP
    UPDATE orders SET total = 0 WHERE id = r.id;
END LOOP;

-- Set-based: satu pernyataan, satu rencana, ramah indeks.
UPDATE orders SET total = 0 WHERE total IS NULL;
```

Sebagai panduan kasar, penulisan ulang set-based satu hingga dua orde besaran lebih cepat pada tabel di atas beberapa ribu baris. Pengecualiannya adalah ketika setiap iterasi harus memanggil sesuatu yang tidak dapat dilakukan mesin SQL — permintaan HTTP eksternal, advisory lock per baris, atau batas `COMMIT`. Itulah kasus loop yang sah, dan justru itulah alasan PL/pgSQL juga menyediakan procedure.

Dua batas lain yang perlu diketahui: function `VOLATILE` (default) tidak dapat di-inline dan dievaluasi ulang per baris, jadi tandai helper murni sebagai `IMMUTABLE` atau `STABLE`; dan function yang dipanggil di klausa `WHERE` dengan body yang tidak dapat di-inline memaksa sequential scan, karena perencana tidak dapat mendorong predikat ke dalamnya.

## Contoh Kode

Persiapan lengkap dan dapat dijalankan yang melatih semua materi di atas.

```sql
-- Skema
CREATE TABLE customers (
    id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name       text        NOT NULL,
    email      text        NOT NULL UNIQUE,
    phone      text,
    created_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE orders (
    id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id bigint      NOT NULL REFERENCES customers (id),
    status      text        NOT NULL DEFAULT 'pending',
    total       numeric(12, 2),
    placed_at   timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE order_items (
    id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    order_id   bigint  NOT NULL REFERENCES orders (id) ON DELETE CASCADE,
    quantity   integer NOT NULL CHECK (quantity > 0),
    unit_price numeric(12, 2) NOT NULL CHECK (unit_price >= 0)
);

CREATE INDEX orders_pending_total_idx ON orders (id) WHERE total IS NULL;
```

Helper skalar dengan alur kendali dan guard clause:

```sql
CREATE OR REPLACE FUNCTION order_tier(p_total numeric)
RETURNS text
LANGUAGE plpgsql
IMMUTABLE
AS $$
BEGIN
    IF p_total IS NULL OR p_total < 0 THEN
        RAISE EXCEPTION 'order_tier: total must be a non-negative number, got %', p_total
            USING ERRCODE = '22023';
    END IF;

    RETURN CASE
        WHEN p_total >= 1000 THEN 'enterprise'
        WHEN p_total >= 250  THEN 'business'
        ELSE 'starter'
    END;
END;
$$;
```

Function pengembali himpunan yang melaporkan pendapatan per pelanggan dan aman untuk di-join:

```sql
CREATE OR REPLACE FUNCTION customer_revenue(p_since date)
RETURNS TABLE (
    customer_id bigint,
    name        text,
    revenue     numeric,
    orders      bigint
)
LANGUAGE sql
STABLE
AS $$
    SELECT c.id,
           c.name,
           sum(o.total)  AS revenue,
           count(*)      AS orders
      FROM customers c
      JOIN orders o ON o.customer_id = c.id
     WHERE o.placed_at >= p_since
       AND o.status = 'paid'
     GROUP BY c.id, c.name
     ORDER BY revenue DESC;
$$;

-- Dipakai persis seperti view, dan perencana dapat mendorong filternya.
SELECT *
FROM customer_revenue(current_date - 30)
WHERE revenue > 500
LIMIT 20;
```

Procedure yang commit per batch dan melaporkan kemajuan:

```sql
CREATE OR REPLACE PROCEDURE recalculate_order_totals(p_batch_size integer DEFAULT 1000)
LANGUAGE plpgsql
AS $$
DECLARE
    v_rows integer;
BEGIN
    LOOP
        WITH pending AS (
            SELECT id FROM orders
             WHERE total IS NULL
             ORDER BY id
             LIMIT p_batch_size
               FOR UPDATE SKIP LOCKED
        )
        UPDATE orders o
           SET total = coalesce(
                   (SELECT sum(quantity * unit_price)
                      FROM order_items i
                     WHERE i.order_id = o.id), 0)
          FROM pending p
         WHERE o.id = p.id;

        GET DIAGNOSTICS v_rows = ROW_COUNT;
        COMMIT;
        RAISE NOTICE '% rows recalculated', v_rows;

        EXIT WHEN v_rows < p_batch_size;
    END LOOP;
END;
$$;

CALL recalculate_order_totals(500);
```

Wrapper penanganan exception untuk jalur ingestion yang tidak boleh berhenti karena satu baris buruk:

```sql
CREATE OR REPLACE FUNCTION ingest_order_event(p_payload jsonb)
RETURNS text
LANGUAGE plpgsql
AS $$
DECLARE
    v_customer_id bigint;
BEGIN
    v_customer_id := (p_payload ->> 'customer_id')::bigint;

    INSERT INTO orders (customer_id, status, total)
    VALUES (
        v_customer_id,
        coalesce(p_payload ->> 'status', 'pending'),
        (p_payload ->> 'total')::numeric
    );

    RETURN 'accepted';
EXCEPTION
    WHEN foreign_key_violation THEN
        RETURN 'unknown_customer';
    WHEN invalid_text_representation THEN
        RETURN 'malformed_payload';
    WHEN unique_violation THEN
        RETURN 'already_ingested';
END;
$$;
```

Memeriksa apa yang diketahui server tentang objek yang Anda buat:

```sql
SELECT p.proname,
       p.prokind,
       pg_get_function_identity_arguments(p.oid) AS args,
       p.provolatile,
       p.prosecdef
  FROM pg_proc p
  JOIN pg_namespace n ON n.oid = p.pronamespace
 WHERE n.nspname = 'public'
   AND p.proname LIKE '%order%';
```

`prokind` bernilai `f` untuk function, `p` untuk procedure, `a` untuk aggregate, `w` untuk window function. `prosecdef` bernilai true ketika `SECURITY DEFINER` diaktifkan — layak diaudit pada klaster yang dipakai bersama.

## Insight Penting

- **Function mengembalikan data, procedure memiliki transaksi.** Pilih berdasarkan apakah pemanggil membutuhkan himpunan hasil atau membutuhkan commit bertahap, bukan berdasarkan kebiasaan. `CREATE PROCEDURE` plus `CALL` ada justru untuk job multi-langkah yang tidak boleh menahan satu transaksi panjang.
- **Beri nama parameter dan variabel lokal secara berbeda.** Identifier tanpa kualifikasi diselesaikan ke kolom tabel di dalam query dan ke variabel pada pernyataan prosedural — bug senyap `WHERE order_id = order_id` menulis kode yang tampak benar tetapi menyentuh seluruh baris.
- **Blok `EXCEPTION` membentuk savepoint implisit, jadi tidak gratis.** Setiap blok yang ditangani menambah overhead subtransaksi di jalur panas. Gunakan `INSERT ... ON CONFLICT` untuk konflik yang diperkirakan dan sisakan handler untuk kegagalan yang benar-benar luar biasa.
- **`WHEN others` wajib mencatat log.** Handler yang mengembalikan nilai default menelan bug nyata. Tangkap `SQLERRM` dan `SQLSTATE`, keluarkan `WARNING` atau tulis ke tabel error, lalu kembalikan status yang dapat dibedakan.
- **Patok `search_path` pada setiap function `SECURITY DEFINER`.** Kombinasikan `SET search_path = pg_catalog, public` dengan referensi berkualifikasi schema, dan selalu jalankan `REVOKE ALL ON FUNCTION ... FROM PUBLIC` lebih dulu — grant `EXECUTE` default PostgreSQL kepada `PUBLIC` adalah kebocoran privilese paling umum di area ini.
- **Trigger akan menyala lagi jika menulis ke tabelnya sendiri.** Lindungi dengan `pg_trigger_depth()` atau arahkan penulisan audit ke tabel terpisah. Untuk jalur massal, utamakan trigger tingkat pernyataan dengan transition table.
- **Penulisan ulang set-based adalah default, bukan optimasi.** Loop baris per baris atas 100.000 baris satu hingga dua orde besaran lebih lambat daripada satu pernyataan yang menggantikannya. Loop dibenarkan oleh batas `COMMIT`, panggilan eksternal, atau penguncian per baris — tidak oleh alasan lain.
- **Tandai function murni sebagai `IMMUTABLE` atau `STABLE`.** `VOLATILE` adalah default dan menghalangi inlining, sehingga helper yang hanya membaca atau menghitung memaksa evaluasi per baris dan dapat mencegah pemakaian indeks di dalam klausa `WHERE`.

## Langkah Berikutnya

- Baca `database/postgres/guides/postgresql-zero-downtime-schema-migrations-guide.md` untuk sisi deployment — cara merilis function dan trigger baru tanpa mengunci tabel yang panas.
- Pelajari `database/postgres/cheatsheets/postgresql-transactions-concurrency-cheatsheet.md` untuk mendalami tingkat isolasi, `SKIP LOCKED`, dan advisory lock, yaitu primitif konkurensi yang diandalkan procedure.
- Kerjakan `database/postgres/syllabi/postgresql-internals-and-extension-development-syllabus.md` jika Anda ingin turun di bawah permukaan SQL ke penulisan extension tingkat C dan planner hook.
- Uji performa logika sisi server Anda sendiri dengan `EXPLAIN (ANALYZE, BUFFERS)` pada versi set-based dan bandingkan dengan versi loop — selisihnya pada data Anda adalah argumen paling meyakinkan untuk salah satu gaya.

## Kesimpulan

PL/pgSQL mengubah PostgreSQL dari sekadar penyimpan baris menjadi platform data yang dapat diprogram. Function memberi Anda komputasi yang dapat dipakai ulang dan sadar perencana yang muncul di dalam query seolah-olah tabel; procedure memberi Anda kendali transaksi yang memungkinkan job batch commit bertahap dan bertahan saat terputus; trigger memberi Anda titik penegakan yang tidak dapat dilewati jalur aplikasi mana pun. Masing-masing membawa bahaya spesifik — resolusi identifier, savepoint implisit, penutupan `search_path`, rekursi trigger — dan masing-masing dapat dihindari dengan sedikit kebiasaan.

Prinsip pemandunya sempit: letakkan pekerjaan berbentuk data di basis data, simpan I/O dan orkestrasi di aplikasi, dan ukur sebelum Anda melakukan loop. Kode yang berjalan di samping data dapat jauh lebih cepat daripada logika yang sama lewat jaringan. Kode yang melakukan loop baris per baris di samping data justru jauh lebih lambat daripada pernyataan yang digantikannya. Mengetahui yang mana sedang Anda tulis adalah keseluruhan keahliannya.
