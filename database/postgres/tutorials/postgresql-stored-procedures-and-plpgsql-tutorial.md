---
title: "PostgreSQL Stored Procedures and PL/pgSQL Tutorial"
description: "A practical deep dive into server-side programming in PostgreSQL: functions versus procedures, PL/pgSQL control flow, cursors, exception handling, transaction control with CALL, SECURITY DEFINER hardening, trigger functions, and the performance boundary between set-based SQL and row-by-row loops."
category: "database"
technology: "postgres"
difficulty: "advanced"
type: "tutorial"
locale: "en"
---

# PostgreSQL Stored Procedures and PL/pgSQL Tutorial

## Summary

PostgreSQL lets you move logic into the database itself using PL/pgSQL — its built-in procedural language. This tutorial covers the full lifecycle of server-side code: writing scalar and set-returning functions, branching and looping, returning row sets via `SETOF` and `TABLE`, handling errors without aborting the caller's transaction, wrapping multi-statement workflows in real procedures with `CALL`, hardening `SECURITY DEFINER` functions against `search_path` attacks, and wiring trigger functions onto table events. It closes with the one decision that determines whether any of this helps or hurts: when a row-by-row loop is the wrong tool and a set-based statement is the right one.

## Target Audience

- Backend and platform engineers who already write application-side SQL and want to push batch jobs, audit logic, and data-integrity rules into the database.
- Database administrators who maintain migration scripts, triggers, and maintenance jobs written in PL/pgSQL.
- Expected developer level: **Advanced** (comfortable with joins, transactions, and DDL).

## Prerequisites

- A running PostgreSQL instance (version 14 or newer is assumed; `CREATE PROCEDURE` needs 11+, and `GENERATED ALWAYS AS IDENTITY` needs 10+).
- The `psql` client, or any SQL editor connected to a scratch database.
- Working knowledge of `CREATE TABLE`, `INSERT ... SELECT`, transactions, and indexes.
- The ability to run `EXPLAIN (ANALYZE, BUFFERS)` and read the basic output shape.

## Learning Objectives

By the end of this tutorial, you will be able to:

- Distinguish functions from procedures and choose the right one for a task.
- Write PL/pgSQL functions with declared variables, `RETURN`, and `RETURNS TABLE`.
- Use `IF`/`ELSIF`, `CASE`, and the three loop forms without leaking rows or rowsets.
- Declare and consume cursors, and decide between `SETOF`, `TABLE`, and `refcursor` return styles.
- Catch exceptions with `EXCEPTION` blocks and explain how implicit savepoints affect the caller's transaction.
- Control transactions from inside a procedure using `COMMIT` and `ROLLBACK` under `CALL`.
- Harden `SECURITY DEFINER` functions with a pinned `search_path` and least-privilege ownership.
- Attach trigger functions to row-level events and avoid the classic recursive-trigger trap.
- Rewrite a row-by-row loop into a single set-based statement when the loop is the bottleneck.

## Context and Motivation

Application code and SQL drift apart over time. A nightly aggregation job, a backfill script, and a reporting endpoint each reimplement the same business rule in a slightly different way, and the database ends up with three definitions of "active customer". Server-side code gives you one definition, one deployment target, and one transaction boundary.

There is also a latency argument. A batch process that fetches 50,000 rows to the application, transforms them in memory, and writes them back makes 50,000 network round trips' worth of work in the worst case. The data never leaves the server if the logic runs inside a function or procedure — the planner sees the whole job and can use indexes, joins, and parallelism that the application-side version cannot express.

The argument cuts both ways, though. PL/pgSQL is harder to test than application code, harder to version-control cleanly, and easy to write in a row-by-row style that is ten to a hundred times slower than the equivalent `UPDATE ... FROM`. This tutorial teaches the mechanics *and* the boundary: use the database for data-shaped work, keep orchestration and external I/O in the application.

## Core Content

### Functions vs Procedures: What Actually Differs

Before PostgreSQL 11 there were only functions, and people faked procedures by returning `void`. Since 11 there are two distinct objects, and the differences are not cosmetic.

```text
| Aspect                | FUNCTION                              | PROCEDURE                              |
|-----------------------|---------------------------------------|----------------------------------------|
| Invoked with          | SELECT func(...) / in an expression   | CALL proc(...)                         |
| Returns a value       | Required (can be void)                | Nothing                                |
| Transaction control   | Forbidden — always in caller's txn    | COMMIT / ROLLBACK allowed              |
| Usable in FROM / JOIN | Yes, if it returns a set               | No                                     |
| Default argument mode | IN                                    | IN, OUT, INOUT                         |
| Typical use           | Computation, row sets, triggers       | Multi-step jobs, migrations, batches   |
```

The rule of thumb: if the caller needs the result as data, write a function. If the work is a sequence of steps that must commit incrementally — a batched backfill, a maintenance job that must not hold one giant transaction — write a procedure.

```sql
-- A function is an expression: it can be used in a query.
SELECT customer_id, calculate_lifetime_value(customer_id) AS ltv
FROM customers
WHERE created_at > now() - interval '90 days';

-- A procedure is a command: it is invoked, not selected from.
CALL rebuild_rollup_tables(date_trunc('month', now()));
```

### Anatomy of a PL/pgSQL Function

A PL/pgSQL function is a string literal body wrapped in dollar quoting, with a `DECLARE` block, a `BEGIN ... END` block, and an optional `EXCEPTION` section.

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

Three details matter here. `STABLE` tells the planner the function will not modify the database and returns consistent results within a single statement — this lets it be inlined or cached in ways a `VOLATILE` function cannot. `SELECT ... INTO` assigns a query result to a variable and raises an error if the query returns more than one row. And `DEFAULT 0.11` makes the second argument optional, which is why calls can pass one argument or two.

Naming parameters with a `p_` prefix and locals with `v_` is not decoration. PL/pgSQL resolves an unqualified identifier to the *column* first inside a query and to the *variable* first in procedural statements. Without a convention, `WHERE order_id = order_id` silently compares a column to itself and returns every row.

### Control Flow: Branching and Loops

PL/pgSQL has `IF`/`ELSIF`/`ELSE`, `CASE`, and three loop forms: `LOOP`, `WHILE`, and `FOR`. `RAISE NOTICE` is the print statement, and `RAISE EXCEPTION` aborts the block.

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

`FOR` over a query is the loop you will actually use, because it iterates a result set without materializing it in the client:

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

`FOR UPDATE SKIP LOCKED` is what makes this safe under concurrency: two workers running the same function will not block each other, and neither will expire a cart the other has already claimed.

### Returning Row Sets: SETOF, TABLE, and Refcursors

A function that returns `SETOF <type>` or `RETURNS TABLE (...)` can be used in the `FROM` clause, joined, filtered, and paginated like a view. This is the most useful shape for reporting logic.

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

Note the `LANGUAGE sql` here: the body is a single query, so SQL is faster and lets the planner inline the function into the calling query. Reach for `plpgsql` only when you need procedural logic — branching, multiple statements, or exception handling.

`refcursor` is the third option and exists for the case where a procedure needs to hand back several independent result sets. It is rarely the right default; use it only when the caller genuinely needs multiple cursors.

### Exception Handling and Savepoints

An `EXCEPTION` block catches errors raised inside its `BEGIN ... END`, and — this is the part people miss — entering one establishes an *implicit savepoint*. When a handler runs, everything the block did is rolled back, including writes that succeeded before the failure.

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

Inside a handler, `SQLERRM` holds the message and `SQLSTATE` the five-character code. `WHEN others` should be last and should log rather than swallow — a handler that silently returns success turns real failures into invisible data loss.

There is a cost. Because each block with a handler is a savepoint, wrapping a hot insert in `EXCEPTION WHEN others` adds subtransaction overhead on every call. When you expect the conflict, prefer a set-based upsert (`INSERT ... ON CONFLICT DO NOTHING`) and keep exception blocks for genuinely exceptional paths.

### Procedures and Transaction Control

A procedure can commit. That single capability is what makes it useful for long jobs: instead of one transaction holding locks and bloating the WAL for twenty minutes, the job commits every thousand rows and stays restartable.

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

Transactions cannot be controlled inside a function at any nesting depth, inside a `FOR` loop over a cursor that is still open, or while a `SECURITY DEFINER` context has pending work. If you get `invalid transaction termination`, one of those three is the cause.

A procedure also cannot be called from inside a transaction block opened by the client — `BEGIN; CALL ...; COMMIT;` fails for the same reason. Run it in autocommit mode and let the procedure own its boundaries.

### SECURITY DEFINER: Privilege Escalation Done Right

By default a function runs with the privileges of the *caller* (`SECURITY INVOKER`). `SECURITY DEFINER` makes it run as the *owner* instead, which is how you expose a narrow, audited operation to a role that has no direct table access.

The trap is `search_path`. An attacker who can create a schema and get it earlier in the path can shadow an unqualified table or function reference, and your definer function will happily execute their version with the owner's privileges.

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

Three habits make this safe: pin `search_path` in the function definition with `SET search_path`, schema-qualify every object inside the body anyway, and `REVOKE ALL ... FROM PUBLIC` before granting the specific role. PostgreSQL grants `EXECUTE` on new functions to `PUBLIC` by default — forgetting that revoke quietly publishes the function to every role in the cluster.

### Trigger Functions: The Row-Level Hook

A trigger function takes no ordinary arguments and returns `trigger`. It reads `NEW` and `OLD`, and its return value decides what happens next: returning `NEW` proceeds with the row, returning `NULL` skips the operation for row-level `BEFORE` triggers.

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

`TG_OP`, `TG_TABLE_NAME`, and `TG_WHEN` are supplied by the runtime, which is why one function can serve many tables. The recursive trap: if the trigger writes to the same table it fires on, it re-fires and recurses until the stack dies. Guard with `pg_trigger_depth() > 0` or keep audit writes in a separate table, as above.

Statement-level triggers (`FOR EACH STATEMENT`) fire once per statement and are much cheaper for bulk operations, but they have no `NEW`/`OLD` and must use transition tables (`REFERENCING NEW TABLE AS ...`) to see affected rows.

### Set-Based vs Row-by-Row: The Performance Boundary

The single largest source of slow PL/pgSQL in production is a loop that should have been one statement. A `FOR` loop over 100,000 rows executes 100,000 statements, each with its own planning and execution overhead, and the planner cannot see across iterations.

```sql
-- Row-by-row: one statement per row, no cross-row optimization.
FOR r IN SELECT id FROM orders WHERE total IS NULL LOOP
    UPDATE orders SET total = 0 WHERE id = r.id;
END LOOP;

-- Set-based: one statement, one plan, index-friendly.
UPDATE orders SET total = 0 WHERE total IS NULL;
```

As a rough guide, a set-based rewrite is between one and two orders of magnitude faster on tables above a few thousand rows. The exception is when each iteration must call something the SQL engine cannot do — an external HTTP request, a per-row advisory lock, or a `COMMIT` boundary. Those are the legitimate loop cases, and they are exactly why PL/pgSQL also exposes procedures.

Two more boundaries worth knowing: `VOLATILE` functions (the default) cannot be inlined and are re-evaluated per row, so mark pure helpers `IMMUTABLE` or `STABLE`; and a function called in a `WHERE` clause with a non-inlinable body forces a sequential scan, because the planner cannot push the predicate inside it.

## Code Examples

A complete, runnable setup that exercises everything above.

```sql
-- Schema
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

A scalar helper with control flow and a guard clause:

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

A set-returning function that reports revenue per customer and is safe to join:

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

-- Used exactly like a view, and the planner can push the filter down.
SELECT *
FROM customer_revenue(current_date - 30)
WHERE revenue > 500
LIMIT 20;
```

A procedure that commits per batch and reports progress:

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

An exception-handling wrapper for an ingestion path that must not stop on one bad row:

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

Inspecting what the server knows about the objects you created:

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

`prokind` is `f` for function, `p` for procedure, `a` for aggregate, `w` for window function. `prosecdef` is true when `SECURITY DEFINER` is set — worth auditing on any shared cluster.

## Key Insights

- **Functions return data, procedures own transactions.** Pick by whether the caller needs a result set or needs incremental commits, not by habit. `CREATE PROCEDURE` plus `CALL` exists precisely for multi-step jobs that cannot hold one long transaction.
- **Name parameters and locals distinctly.** An unqualified identifier resolves to a table column inside a query and to a variable in procedural statements — the silent `WHERE order_id = order_id` bug writes correct-looking code that touches every row.
- **`EXCEPTION` blocks create implicit savepoints, so they are not free.** Every handled block adds subtransaction overhead on the hot path. Use `INSERT ... ON CONFLICT` for expected conflicts and reserve handlers for genuinely exceptional failures.
- **`WHEN others` must log.** A handler that returns a default value swallows real bugs. Capture `SQLERRM` and `SQLSTATE`, emit a `WARNING` or write to an error table, then return a distinguishable status.
- **Pin `search_path` on every `SECURITY DEFINER` function.** Combine `SET search_path = pg_catalog, public` with schema-qualified references, and always `REVOKE ALL ON FUNCTION ... FROM PUBLIC` first — PostgreSQL's default `EXECUTE` grant to `PUBLIC` is the most common privilege leak in this area.
- **Triggers fire again if they write to their own table.** Guard with `pg_trigger_depth()` or route audit writes to a separate table. Prefer statement-level triggers with transition tables for bulk paths.
- **The set-based rewrite is the default, not the optimization.** A row-by-row loop over 100,000 rows is one to two orders of magnitude slower than the single statement it replaces. Loops are justified by `COMMIT` boundaries, external calls, or per-row locking — nothing else.
- **Mark pure functions `IMMUTABLE` or `STABLE`.** `VOLATILE` is the default and blocks inlining, so a helper that only reads or computes forces per-row evaluation and can prevent index use inside a `WHERE` clause.

## Next Steps

- Read `database/postgres/guides/postgresql-zero-downtime-schema-migrations-guide.md` for the deployment side — how to ship new functions and triggers without locking a hot table.
- Study `database/postgres/cheatsheets/postgresql-transactions-concurrency-cheatsheet.md` to go deeper on isolation levels, `SKIP LOCKED`, and advisory locks, which are the concurrency primitives procedures rely on.
- Work through `database/postgres/syllabi/postgresql-internals-and-extension-development-syllabus.md` if you want to go below the SQL surface into C-level extension authoring and planner hooks.
- Benchmark your own server-side logic with `EXPLAIN (ANALYZE, BUFFERS)` on the set-based version and compare against the loop — the gap on your data is the most convincing argument for either style.

## Conclusion

PL/pgSQL turns PostgreSQL from a store of rows into a programmable data platform. Functions give you reusable, planner-aware computations that appear in queries as if they were tables; procedures give you transactional control that lets a batch job commit incrementally and survive interruption; triggers give you an enforcement point that no application path can bypass. Each comes with a specific hazard — identifier resolution, implicit savepoints, `search_path` shadowing, trigger recursion — and each hazard is avoidable with a small number of habits.

The governing principle is narrow: put data-shaped work in the database, keep I/O and orchestration in the application, and measure before you loop. Code that runs next to the data can be dramatically faster than the same logic over the network. Code that loops row by row next to the data is dramatically slower than the statement it replaced. Knowing which one you are writing is the entire skill.
