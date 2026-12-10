---
title: "PostgreSQL Data Types and Type Conversion Cheatsheet"
description: "A quick reference for choosing PostgreSQL data types, casting between them safely, and avoiding the rounding, timezone, and precision bugs that data types cause in production."
category: "database"
technology: "postgres"
difficulty: "intermediate"
type: "cheatsheet"
locale: "en"
---

# PostgreSQL Data Types and Type Conversion Cheatsheet

## Quick Reference Table

| Action | Command / Code | Description |
|--------|----------------|-------------|
| Exact decimal | `numeric(12,2)` | Arbitrary precision; the only safe type for money |
| Auto-increment | `GENERATED ALWAYS AS IDENTITY` | Preferred over `serial` in modern PostgreSQL |
| Unbounded text | `text` | Same performance as `varchar`, no length check |
| Zoned timestamp | `timestamptz` | Stores UTC, renders in the session time zone |
| Generate UUID | `gen_random_uuid()` | Built in since PostgreSQL 13 |
| Time-ordered UUID | `uuidv7()` | Sortable UUID, available in PostgreSQL 18 and later |
| Array column | `integer[]` | One-based indexing, GIN-indexable |
| Range column | `tstzrange` | Supports overlap and containment operators |
| Enumerable set | `CREATE TYPE ... AS ENUM` | Ordered, type-checked, hard to alter |
| Constrained subtype | `CREATE DOMAIN` | Reusable `CHECK` plus `NOT NULL` rules |
| Inspect a value type | `SELECT pg_typeof(expr);` | Returns the resolved type name |
| Cast a value | `expr::target_type` | PostgreSQL shorthand for `CAST` |
| Cast with a function | `CAST(expr AS target_type)` | SQL-standard form, identical result |
| Truncate instead of round | `trunc(numeric, scale)` | `round` rounds, `trunc` cuts digits |
| Format a timestamp | `to_char(ts, 'YYYY-MM-DD')` | Locale-stable output formatting |
| Parse text into a date | `to_date('2026-02-14', 'YYYY-MM-DD')` | Explicit format beats implicit parsing |
| Change a column type | `ALTER TABLE ... ALTER COLUMN ... TYPE` | Rewrites the table unless the cast is binary-coercible |

## Common Commands

### Numeric Types

```sql
-- Integer family: 2, 4, and 8 bytes. Overflow raises 22003, it does not wrap.
CREATE TABLE counters (
  id        integer PRIMARY KEY,
  hits      bigint  NOT NULL DEFAULT 0,
  ratio     real,
  latitude  double precision,
  amount    numeric(14,2) NOT NULL
);

-- Integer division truncates; cast one operand before dividing
SELECT 7 / 2;                    -- 3
SELECT 7::numeric / 2;           -- 3.5
SELECT round(7::numeric / 2, 2); -- 3.50

-- numeric rounds half away from zero; float8 follows binary representation
SELECT round(2.5::numeric);      -- 3
SELECT round(2.5::float8);       -- 3
SELECT 0.1::float8 + 0.2::float8 = 0.3::float8;  -- false

-- NEVER use money for storage: rounding follows lc_monetary
-- Prefer numeric(14,2) plus a separate currency code column.
```

### Character and Text Types

```sql
-- text and varchar(n) are the same type internally; varchar only adds a length check
CREATE TABLE labels (
  slug     text        NOT NULL UNIQUE,
  title    varchar(200) NOT NULL,
  code     char(4)     NOT NULL   -- blank padded, avoid
);

-- char(n) pads with spaces and ignores them in comparisons
SELECT length('ab'::char(4));    -- 4
SELECT 'ab'::char(4) = 'ab';     -- true, trailing spaces ignored

-- Length checks are cheaper than you think, but they block future flexibility
ALTER TABLE labels ALTER COLUMN title TYPE text;  -- metadata-only change

-- String functions worth memorising
SELECT left('postgresql', 4);            -- post
SELECT split_part('a.b.c', '.', 2);      -- b
SELECT regexp_replace('v1.2.3', '\d+$', 'x');  -- v1.2.x
SELECT string_agg(slug, ', ' ORDER BY slug) FROM labels;
```

### Date and Time Types

```sql
-- timestamptz stores UTC microseconds; timestamp stores a wall clock with no zone
CREATE TABLE events (
  id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  happened_at timestamptz NOT NULL DEFAULT now(),
  local_date  date        NOT NULL,
  duration    interval    NOT NULL DEFAULT '0 minutes'
);

-- The same instant, rendered in two sessions
SET TIME ZONE 'Asia/Jakarta';
SELECT '2026-03-01 09:00:00+00'::timestamptz;  -- 2026-03-01 16:00:00+07
SET TIME ZONE 'UTC';
SELECT '2026-03-01 09:00:00+00'::timestamptz;  -- 2026-03-01 09:00:00+00

-- now() is the transaction start time; clock_timestamp() reads the real clock
SELECT now(), clock_timestamp(), statement_timestamp();

-- Truncate for grouping, extract for reporting
SELECT date_trunc('hour', happened_at) AS bucket, count(*)
FROM events GROUP BY 1 ORDER BY 1 DESC;

SELECT extract(epoch FROM happened_at) AS unix_seconds,
       extract(isodow FROM local_date)  AS iso_weekday
FROM events;

-- Interval maths follows calendar rules, not fixed seconds
SELECT '2026-01-31'::date + interval '1 month';  -- 2026-02-28
```

### UUID, Boolean, and Network Types

```sql
CREATE TABLE api_keys (
  id         uuid        PRIMARY KEY DEFAULT gen_random_uuid(),
  active     boolean     NOT NULL DEFAULT true,
  issued_ip  inet,
  subnet     cidr,
  hardware   macaddr
);

-- Boolean accepts these text literals; prefer real booleans in code
SELECT 'yes'::boolean, 'off'::boolean, 't'::boolean;

-- Network types validate and support containment operators
SELECT '10.0.0.5'::inet << '10.0.0.0/24'::cidr;  -- true
SELECT '10.0.0.5/24'::inet;                      -- 10.0.0.5/24
SELECT host('10.0.0.5/24'::inet);                -- 10.0.0.5
SELECT network('10.0.0.5/24'::inet);             -- 10.0.0.0/24

-- Binary payloads: bytea uses hex input/output by default
SELECT encode(decode('deadbeef', 'hex'), 'base64');
```

### Arrays, Ranges, and Composite Types

```sql
-- Arrays: one-based, rectangular, and indexable with GIN
CREATE TABLE articles (
  id    bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  tags  text[] NOT NULL DEFAULT '{}'
);

INSERT INTO articles (tags) VALUES (ARRAY['sql', 'types']), ('{indexing}');

SELECT id, tags[1] AS first_tag, array_length(tags, 1) AS tag_count
FROM articles;

SELECT id FROM articles WHERE tags @> ARRAY['sql'];      -- contains
SELECT id FROM articles WHERE 'sql' = ANY (tags);        -- membership
SELECT id, unnest(tags) AS tag FROM articles;            -- explode

CREATE INDEX articles_tags_gin ON articles USING gin (tags);

-- Ranges: perfect for bookings, price windows, and validity periods
CREATE TABLE reservations (
  id     bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  room   text NOT NULL,
  during tstzrange NOT NULL,
  EXCLUDE USING gist (room WITH =, during WITH &&)  -- no double booking
);

SELECT '[2026-05-01, 2026-05-04)'::tstzrange && '[2026-05-03, 2026-05-06)'::tstzrange;  -- true
SELECT lower(during), upper(during) FROM reservations;

-- Composite and domain types carry validation into every table that uses them
CREATE TYPE money_amount AS (currency char(3), value numeric(14,2));
CREATE DOMAIN email_address AS text
  CHECK (VALUE ~ '^[^@\s]+@[^@\s]+\.[^@\s]+$');
```

### Casting Syntax and Precedence

```sql
-- Three equivalent explicit forms
SELECT '42'::integer, CAST('42' AS integer), integer '42';

-- The :: operator binds tightly; parenthesise compound expressions
SELECT (1 + 2)::text;      -- '3'
SELECT (amount * 1.1)::numeric(14,2) FROM counters;

-- Chained casts go through the intermediate type
SELECT '  42 '::text::integer;   -- 42, text trimmed by the integer input function
SELECT '42abc'::integer;         -- ERROR: invalid input syntax for type integer

-- Safe conversion without exceptions
SELECT CASE WHEN v ~ '^[0-9]+$' THEN v::integer END
FROM (VALUES ('42'), ('x7')) AS t(v);           -- 42, NULL

-- Text to temporal values: always name the format
SELECT to_date('14/02/2026', 'DD/MM/YYYY');
SELECT to_timestamp('2026-02-14 08:30', 'YYYY-MM-DD HH24:MI');
SELECT to_number('1.234,56', '9G999D99');       -- 1234.56 with matching locale
```

### Inspecting and Changing Column Types

```sql
-- What type did the planner actually resolve?
SELECT pg_typeof(1), pg_typeof(1.0), pg_typeof('1'::text), pg_typeof(now());

-- Inventory the columns of a table
SELECT column_name, data_type, numeric_precision, numeric_scale,
       character_maximum_length, is_nullable
FROM information_schema.columns
WHERE table_schema = 'public' AND table_name = 'counters'
ORDER BY ordinal_position;

-- Change a type, with an explicit conversion for data that needs one
ALTER TABLE counters
  ALTER COLUMN ratio TYPE numeric(6,3) USING round(ratio::numeric, 3);

-- Widen a varchar without a rewrite; narrowing always rewrites
ALTER TABLE labels ALTER COLUMN title TYPE varchar(400);
```

## Code Snippets

### Preventing Numeric Rounding Bugs

```sql
-- Store amounts as numeric and do arithmetic in numeric only
CREATE TABLE invoices (
  id     bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  total  numeric(14,2) NOT NULL CHECK (total >= 0),
  tax    numeric(14,2) NOT NULL
);

-- Compute tax once, in numeric, and round explicitly at the boundary
INSERT INTO invoices (total, tax)
VALUES (99.99, round(99.99::numeric * 0.11, 2));

-- Never compare floats for equality; compare within a tolerance
SELECT abs(a - b) < 1e-9 AS equal_enough FROM (VALUES (0.1 + 0.2, 0.3)) AS t(a, b);

-- Aggregate big sums in numeric; float8 loses cents past a few billion rows
SELECT sum(total::numeric) AS revenue FROM invoices;
```

### Timezone-Safe Timestamp Handling

```sql
-- Rule: store timestamptz, never timestamp, and let the client decide display
CREATE TABLE sessions (
  id         uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  started_at timestamptz NOT NULL DEFAULT now(),
  ended_at   timestamptz
);

-- Group by local day without corrupting stored instants
SELECT (started_at AT TIME ZONE 'Asia/Jakarta')::date AS local_day, count(*)
FROM sessions
GROUP BY 1
ORDER BY 1 DESC;

-- Convert a naive business date into a true instant
SELECT ('2026-06-01 00:00'::timestamp AT TIME ZONE 'Asia/Jakarta');

-- Guard against absurd intervals when ends are missing
SELECT id, coalesce(ended_at, now()) - started_at AS duration FROM sessions;
```

### Enum and Domain Type Lifecycle

```sql
-- Enums are compact and ordered, but values can only be added, never removed
CREATE TYPE order_status AS ENUM ('pending', 'paid', 'shipped', 'cancelled');

CREATE TABLE orders (
  id     bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  status order_status NOT NULL DEFAULT 'pending'
);

SELECT * FROM orders WHERE status >= 'paid';   -- enum ordering follows declaration

ALTER TYPE order_status ADD VALUE IF NOT EXISTS 'refunded' AFTER 'shipped';

-- Domains centralise validation across tables
CREATE DOMAIN positive_qty AS integer CHECK (VALUE > 0);
CREATE TABLE order_items (
  order_id bigint       NOT NULL REFERENCES orders (id),
  quantity positive_qty NOT NULL
);

-- Inspect and drop with awareness of dependants
SELECT t.typname, t.typtype, e.enumlabel
FROM pg_type t LEFT JOIN pg_enum e ON e.enumtypid = t.oid
WHERE t.typname = 'order_status'
ORDER BY e.enumsortorder;
```

### Converting JSONB Fields Safely

```sql
-- json keeps text verbatim; jsonb normalises keys and is indexable
CREATE TABLE shipments (
  id      bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  payload jsonb NOT NULL
);

INSERT INTO shipments (payload)
VALUES ('{"weight": 2.5, "units": "kg", "stops": [{"city": "Bandung"}]}');

-- Extract as text first, then cast to the type you actually need
SELECT (payload ->> 'weight')::numeric(8,2) AS weight,
       payload ->> 'units'                 AS units,
       payload #>> '{stops,0,city}'        AS first_city
FROM shipments;

-- Guard against malformed values from upstream systems
SELECT (payload ->> 'weight')::numeric(8,2)
FROM shipments
WHERE jsonb_typeof(payload -> 'weight') = 'number';

-- Containment queries can use a GIN index
CREATE INDEX shipments_payload_gin ON shipments USING gin (payload);
SELECT id FROM shipments WHERE payload @> '{"units": "kg"}';
```

### Zero-Downtime Column Type Change

```sql
-- A direct ALTER TYPE rewrites the table under ACCESS EXCLUSIVE. For large
-- tables, do it in stages: new column, batched backfill, dual write, swap.
ALTER TABLE invoices ADD COLUMN total_cents bigint;

-- Backfill in bounded batches so vacuum and replicas keep up
UPDATE invoices SET total_cents = round(total * 100)::bigint
WHERE total_cents IS NULL AND id IN (
  SELECT id FROM invoices WHERE total_cents IS NULL LIMIT 5000
);

-- Then, once the application writes both columns, flip the read path and drop
ALTER TABLE invoices RENAME COLUMN total TO total_legacy;
ALTER TABLE invoices RENAME COLUMN total_cents TO total;
-- Validate counts before dropping the legacy column:
SELECT count(*) FROM invoices WHERE total IS NULL;
```
