---
title: "PostgreSQL Horizontal Sharding with Citus Guide"
description: "A production guide to horizontally sharding PostgreSQL with Citus — choosing a distribution column, co-locating tables, routing queries to shards, budgeting for two-phase commits, isolating hot tenants, and rebalancing as the cluster grows."
category: "database"
technology: "postgres"
difficulty: "advanced"
type: "guide"
locale: "en"
---

# PostgreSQL Horizontal Sharding with Citus Guide

## Introduction

Every PostgreSQL deployment eventually meets the same wall. One table — usually events, orders, or messages — grows faster than everything around it, its indexes stop fitting in memory, autovacuum never catches up, and the only lever left on a 64-core server is a 128-core server. Declarative partitioning buys time inside a single machine, but it does not add CPU, memory, or write throughput: all partitions still share one WAL writer, one buffer pool, and one set of disks.

Sharding removes that ceiling by spreading the rows of one logical table across several PostgreSQL servers. **Citus** is the most direct way to do this on PostgreSQL because it is an extension rather than a middleware proxy: the coordinator speaks the normal PostgreSQL protocol, holds a small metadata schema describing where every shard lives, and rewrites each incoming query into tasks that workers execute in parallel.

```text
                     ┌────────────────────────────────────┐
     application ───▶│ coordinator                        │
                     │  metadata: pg_dist_shard,          │
                     │  pg_dist_placement, pg_dist_node   │
                     └───────┬──────────┬──────────┬──────┘
                             │          │          │
                      ┌──────▼───┐ ┌────▼─────┐ ┌──▼───────┐
                      │ worker-1 │ │ worker-2 │ │ worker-3 │
                      │  shards  │ │  shards  │ │  shards  │
                      └──────────┘ └──────────┘ └──────────┘
```

Citus offers several ways to spread data. **Hash-distributed tables** shard rows by a distribution column and are the workhorse for multi-tenant SaaS and time-series workloads. **Reference tables** replicate a small table to every node so it can be joined freely. **Schema-based sharding**, added in Citus 12, distributes whole schemas for simpler but coarser isolation. This guide builds the first two, because the decisions that bite teams in production — the wrong distribution column, accidental colocation, cross-shard transactions on a hot path — are all row-based sharding decisions.

What this guide does not claim: sharding is not a substitute for indexing, a substitute for vacuum tuning, or a free win. It multiplies the resources available to a table and, in exchange, makes cross-shard joins and multi-shard writes expensive and makes schema changes and backups a cluster-level operation instead of a single-node one. The guide is written for teams who have already exhausted the single-node options and want a cluster they can operate rather than a cluster they can demo.

## Best Practices

### 1. Choose the Distribution Column from the Query Pattern

The distribution column decides which queries can be answered inside one shard and which must be fanned out to all of them. List the ten most frequent and the ten most expensive queries, find the column they filter on, and shard by that column. For a multi-tenant application this is almost always `tenant_id`; for an IoT or analytics pipeline it is often `device_id` or `account_id`.

Do not shard by a timestamp, an auto-incrementing ID, or a UUID unless every hot query filters on it. A table sharded by `created_at` can serve "last hour for tenant 42" only by scanning every shard that holds that hour, and a UUID primary key gives perfect write distribution but no locality at all — every read becomes a scatter across the cluster.

### 2. Co-Locate Tables That Join, and Isolate the Ones That Do Not

Two hash-distributed tables are colocated when they share a colocation group, which means their shards are placed on the same node in matching pairs. A join on the distribution column between colocated tables is pushed down to the workers and runs at local-memory speed, with no data movement.

Citus colocated tables implicitly when they share a distribution column type and shard count through `colocate_with => 'default'`. That default is convenient and occasionally wrong: two unrelated tables that happen to use `bigint` will end up in the same group, and every rebalance will then move them together as a cascade. Pass an explicit `colocate_with` naming a parent table when the join is real, and `colocate_with => 'none'` when it is not.

### 3. Keep Reference Tables Small

Reference tables are replicated as a single shard to every node, so a join between a distributed table and a reference table is also pushdown — the small table is already there. This is what makes lookup data (currencies, countries, plan definitions, feature flags) usable in a sharded schema.

The cost is that every write to a reference table is a distributed two-phase commit and every node addition copies the entire table. Keep reference tables to a few thousand rows and few writes; if "reference" data grows or changes hourly, it is a distributed table, not a reference table.

### 4. Route Hot Queries Through the Distribution Column

A query that filters on the distribution column touches one shard. The same query without that filter touches every shard, multiplies the work by the shard count, and pushes the coordinator into multiplexing results. The application must include the tenant identifier on every repository method — not only for security, but so the planner can pick a single task.

This is an application architecture decision as much as a database one: helper functions, background jobs, and admin screens all need the tenant ID threaded through them. Retrofitting this after sharding is far more painful than designing it in.

### 5. Treat Two-Phase Commit as a Budgeted Cost

Any statement that writes to more than one shard — a multi-tenant `UPDATE`, a `COPY` into a hash-distributed table, a write to a reference table — uses PostgreSQL two-phase commit across the workers. It is correct and it is slow relative to a single-node commit: extra round trips, prepared transactions, and a coordinator that must wait for every worker.

Two consequences follow. First, raise `max_prepared_transactions` on every worker (typically to the same order as `max_connections`); the default of `0` will make multi-shard writes fail outright. Second, design high-volume paths to write within a single tenant/shard (batch by tenant, or use `COPY` with a tenant-sorted file) so the steady-state workload avoids 2PC entirely.

### 6. Size Shards for the Cluster You Will Have

`citus.shard_count` defaults to 32. Shard count is cheap to change only up front — later changes require `alter_distributed_table`, which rewrites and moves data. Choose a count that divides evenly across the nodes you expect at peak, roughly 2–4 shards per worker core, and keep it identical across a colocation group.

Too few shards means every node holds a handful of large shards, which limits how evenly you can rebalance when one tenant or one time range grows. Too many shards means metadata overhead, more connections per query, and longer planning time. A count in the range of 32–128 covers most clusters that fit on a dozen workers.

### 7. Plan for Zipfian Skew

Tenants are rarely evenly sized. A handful of customers usually own most of the rows, and hashing will not split a single tenant across shards — a tenant is one hash value and lands on one shard. When one tenant is too large, its shard becomes as big as all the others combined, and both performance and rebalancing suffer.

Citus provides `isolate_tenant_to_new_shard()` to split that tenant into its own shard (Citus 11.1 and later do this without blocking writes). Run it for the tenants that dominate size or traffic, then move that shard to a dedicated node with `citus_move_shard_placement()` if needed.

### 8. Rebalance on a Schedule, Not on an Outage

Adding a worker does not move existing shards: the new node only receives shards of newly created tables. Every cluster therefore drifts out of balance from the moment it is provisioned unless someone calls `rebalance_table_shards()`.

Rebalance proactively as part of capacity planning, with the explicit `by_disk_size` strategy, and verify the plan first with `get_rebalance_table_shards_plan()`. Rebalancing moves data over logical replication and requires `wal_level = logical` on the workers.

### 9. Accept the Relational Trade-Offs Up Front

Citus enforces relational rules where it can and refuses them where it cannot, and the refusals shape schema design:

- Primary keys and unique constraints must include the distribution column, so uniqueness is only enforced per shard.
- Foreign keys work between colocated distributed tables only when the key includes the distribution column, and from a distributed table to a reference table. A foreign key from a reference table to a distributed table is not supported.
- Sequences are not coordinated across shards; a globally ordered ID needs a different scheme (UUID, snowflake-style composite, or a per-tenant counter that includes the tenant ID).
- Cross-shard `JOIN`s that do not include the distribution column fall back to repartition joins, which shuffle large amounts of data; cross-shard aggregations always carry coordinator overhead.

None of these are blockers, but discovering them during the schema migration is expensive. Model them in the design phase.

### 10. Prove the Plan with EXPLAIN Before Migrating Data

Before moving production data, run representative queries through the coordinator with `citus.explain_all_tasks` enabled and read the task counts. A well-routed tenant query should show one task; a cross-tenant report should show as many tasks as there are shards, with the plan visible per task. If a query that should be single-shard shows dozens of tasks, the distribution column is wrong or the query is missing a predicate — cheaper to fix on an empty cluster than on a live one.

## Implementation Steps

### Step 1: Provision a Coordinator and Three Workers

Use the official Citus image so coordinator and workers share the same PostgreSQL and extension versions. In development one `docker-compose.yml` is enough; in production the same topology applies with each node on its own host.

```yaml
services:
  coordinator:
    image: citusdata/citus:12.1
    environment:
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: app
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d app"]
      interval: 5s
      retries: 10

  worker-1:
    image: citusdata/citus:12.1
    environment:
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: app
    ports:
      - "5433:5432"

  worker-2:
    image: citusdata/citus:12.1
    environment:
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: app
    ports:
      - "5434:5432"

  worker-3:
    image: citusdata/citus:12.1
    environment:
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: app
    ports:
      - "5435:5432"
```

Start the stack and confirm the extension is present on the coordinator:

```bash
docker compose up -d
docker compose wait coordinator
docker compose exec coordinator psql -U postgres -d app -c "SELECT extversion FROM pg_extension WHERE extname = 'citus';"
```

Each container listens on 5432 internally. The published ports are for your client; the coordinator talks to workers over the compose network, so nodes are registered with port 5432.

### Step 2: Register the Workers

On a cluster started as a single node, register the coordinator's own address first, then add workers. Both commands run on the coordinator as a superuser.

```sql
-- Tell workers how to reach the coordinator (run once, on a single-node cluster)
SELECT citus_set_coordinator_host('coordinator', 5432);

-- Register each worker; the coordinator stores these in pg_dist_node
SELECT * FROM citus_add_node('worker-1', 5432);
SELECT * FROM citus_add_node('worker-2', 5432);
SELECT * FROM citus_add_node('worker-3', 5432);

-- Verify: three active workers, plus the coordinator
SELECT nodename, nodeport, isactive
FROM citus_get_active_worker_nodes()
ORDER BY nodename;
```

Check the commit settings on every worker now rather than during the first multi-shard write:

```sql
SHOW max_prepared_transactions;
SHOW max_connections;
```

If `max_prepared_transactions` is `0`, set it to at least the expected number of concurrent multi-shard writers (a common starting point is the same value as `max_connections`) and restart the worker.

### Step 3: Design the Schema Around the Shard Key

The schema below is a small multi-tenant billing model. Note three design choices: every distributed table carries `tenant_id`, every primary key includes it, and the foreign key between `order_items` and `orders` is composite so it includes the distribution column.

```sql
CREATE TABLE tenants (
    tenant_id  bigint PRIMARY KEY,
    name       text NOT NULL,
    plan       text NOT NULL DEFAULT 'free',
    created_at timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE orders (
    tenant_id   bigint NOT NULL REFERENCES tenants (tenant_id),
    order_id    bigint NOT NULL,
    status      text NOT NULL,
    total_cents bigint NOT NULL CHECK (total_cents >= 0),
    created_at  timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (tenant_id, order_id)
);

CREATE TABLE order_items (
    tenant_id bigint NOT NULL,
    order_id  bigint NOT NULL,
    line_no   integer NOT NULL,
    sku       text NOT NULL,
    quantity  integer NOT NULL CHECK (quantity > 0),
    PRIMARY KEY (tenant_id, order_id, line_no),
    FOREIGN KEY (tenant_id, order_id)
        REFERENCES orders (tenant_id, order_id)
);

CREATE TABLE usage_events (
    tenant_id   bigint NOT NULL,
    event_id    bigint NOT NULL,
    event_type  text NOT NULL,
    payload     jsonb NOT NULL DEFAULT '{}',
    recorded_at timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (tenant_id, event_id)
);

CREATE TABLE currencies (
    code   char(3) PRIMARY KEY,
    name   text NOT NULL,
    symbol text NOT NULL
);
```

`usage_events` deliberately has no foreign key to `tenants`. It is the high-volume table; keeping it out of the tenant colocation group means a rebalance of the billing tables will not drag terabytes of events along with it.

### Step 4: Distribute Tables in Dependency Order

A table must exist before it can be distributed, and a referenced table must be distributed before the table that points at it. The order below follows the foreign keys: `tenants`, then `orders`, then `order_items`. Reference tables are created with their own function.

```sql
-- Cluster-wide defaults for tables created in this session
SET citus.shard_count = 32;
SET citus.shard_replication_factor = 1;

SELECT create_distributed_table('tenants', 'tenant_id');
SELECT create_distributed_table('orders', 'tenant_id', colocate_with => 'tenants');
SELECT create_distributed_table('order_items', 'tenant_id', colocate_with => 'tenants');

-- A separate colocation group: not joined with billing, rebalanced independently
SELECT create_distributed_table('usage_events', 'tenant_id', colocate_with => 'none');

-- Replicated to every node so joins and lookups stay pushdown
SELECT create_reference_table('currencies');
```

If a table already held rows before distribution, Citus copies them to shards but leaves the originals behind on the coordinator. Those leftovers are invisible to queries and can trigger confusing constraint violations, so remove them explicitly:

```sql
SELECT truncate_local_data_after_distributing_table('orders');
```

### Step 5: Confirm Placement, Colocation, and Skew

`citus_tables` gives one row per Citus-managed table; `citus_shards` gives one row per shard placement with its node, port, and size.

```sql
SELECT table_name,
       citus_table_type,
       distribution_column,
       colocation_id,
       shard_count
FROM citus_tables
ORDER BY table_name;
```

Then check that the largest shards are not concentrated on one node:

```sql
SELECT table_name,
       nodename,
       nodeport,
       count(*)                       AS shards,
       pg_size_pretty(sum(shard_size)) AS total_size
FROM citus_shards
WHERE table_name IN ('orders'::regclass, 'usage_events'::regclass)
GROUP BY table_name, nodename, nodeport
ORDER BY table_name, nodename;
```

At this point every table is empty, so sizes are meaningless — the value of this query shows up after production load, when a node holding a disproportionate share of `usage_events` is the first sign that a hot tenant needs isolation.

### Step 6: Verify Query Pushdown with EXPLAIN

Turn on per-task plans and compare a routed query with a scattered one.

```sql
SET citus.explain_all_tasks = on;

-- Routed: the predicate contains the distribution column
EXPLAIN (COSTS OFF)
SELECT order_id, total_cents
FROM orders
WHERE tenant_id = 42
  AND status = 'paid'
ORDER BY created_at DESC
LIMIT 20;

-- Scattered: no distribution column, so every shard is queried
EXPLAIN (COSTS OFF)
SELECT status, count(*)
FROM orders
GROUP BY status;
```

The first plan reports a single task; the second reports one task per shard (32 with the defaults above). Read the task count, not the estimated cost: Citus pushes the cost of each task to the worker that runs it, so coordinator-level numbers are not comparable to single-node plans.

If a query that should be routed shows many tasks, check for a predicate that was applied after a subquery or a cast that hides `tenant_id`, and check that the join partner is in the same colocation group.

### Step 7: Isolate Hot Tenants and Scale Out

When one tenant grows out of proportion, split it into its own shard and then move that shard to a node of its own.

```sql
-- Split the tenant's hash range into a dedicated shard (Citus 11.1+: online)
SELECT isolate_tenant_to_new_shard('usage_events', 42, 'CASCADE') AS new_shard_id;

-- Inspect where the isolated shard landed
SELECT shardid, nodename, nodeport, pg_size_pretty(shard_size)
FROM citus_shards
WHERE table_name = 'usage_events'::regclass
ORDER BY shard_size DESC
LIMIT 5;

-- Move that shard to a chosen worker (requires wal_level = logical)
SELECT citus_move_shard_placement(
    102411,
    'worker-1', 5432,
    'worker-3', 5432
);
```

To grow the cluster, register the new node and rebalance existing shards onto it. Review the plan before moving anything; the `by_disk_size` strategy balances storage, while `by_shard_count` balances shard numbers regardless of size.

```sql
SELECT * FROM citus_add_node('worker-4', 5432);

SELECT * FROM get_rebalance_table_shards_plan('orders', strategy => 'by_disk_size') LIMIT 10;

SELECT rebalance_table_shards('orders', strategy => 'by_disk_size');
```

To decommission a node, drain it first — `drain_only => true` moves every shard off it without rebalancing the rest of the cluster — then remove it.

```sql
SELECT rebalance_table_shards(drain_only => true);
SELECT citus_remove_node('worker-4', 5432);
```

### Step 8: Change Schema and Shard Count Without Downtime

Two operations deserve a planned approach: distributing a table that already holds production data, and changing a colocation group's shard count.

For an existing regular table, `create_distributed_table_concurrently()` copies rows to shards using logical replication while reads and writes continue, briefly blocking writes at the end to switch over. It requires `wal_level = logical`, replication slots, the `citus` output plugin, and a primary key (or replica identity) — and it must run on the coordinator outside a transaction block.

```sql
-- Prerequisites: logical replication configured on all nodes,
-- wal_level = logical, and citus added to the output plugin allowlist
SELECT create_distributed_table_concurrently(
    'device_logs',
    'device_id',
    colocate_with => 'none',
    shard_count => 32
);
```

Changing the shard count of an established group rewrites and moves data. Apply it to the whole colocation group at once, and schedule it in a maintenance window even though the rewrite is online:

```sql
SELECT alter_distributed_table(
    'tenants',
    shard_count := 64,
    cascade_to_colocated := true
);
```

Distributed DDL propagates to every worker and needs locks there, so treat schema migrations with the same care as on a single node: set `lock_timeout`, run DDL outside transactions that also write data, and remember that a long-running migration on a worker blocks queries on that shard.

```sql
BEGIN;
SET LOCAL lock_timeout = '5s';
ALTER TABLE orders ADD COLUMN IF NOT EXISTS currency char(3);
COMMIT;
```

### Step 9: Operate Backups, Failover, and Upgrades

Backup tooling sees a Citus cluster as independent PostgreSQL instances. Each node — coordinator and every worker — needs its own backup and its own WAL archive if you want point-in-time recovery. `pgBackRest` and similar tools work per node; they are not cluster-aware.

```bash
# Per-node physical base backup + WAL archiving (example for one node)
pgbackrest --stanza=citus-worker-1 --type=full backup
pgbackrest --stanza=citus-worker-1 --type=incr backup
```

The coordinator's metadata (`pg_dist_node`, `pg_dist_placement`, `pg_dist_shard`) is small and can be dumped separately, which is what makes a restore possible: after restoring workers to a consistent point in time, restore the coordinator and confirm `pg_dist_node` still points at the correct hostnames and ports.

On Citus 13.3 and 14.1 and later, `citus_cluster_changes_block()` pauses multi-node commits and topology changes cluster-wide so disk snapshots across nodes are consistent; reads and single-shard writes continue while the block is held.

```sql
-- Coordinate cluster-wide snapshots
SELECT citus_cluster_changes_block();
-- take node snapshots here, outside SQL
SELECT citus_cluster_changes_unblock();
```

For the coordinator, use PostgreSQL streaming replication to a hot standby and promote it on failure — the metadata is small, so this is inexpensive. For workers, protect shards with streaming replicas inside each node group, and verify that `citus_get_active_worker_nodes()` reports the expected state after any failover, since Citus tracks node health in metadata.

Upgrades go in order: extension and PostgreSQL versions on workers first, then the coordinator, then `ALTER EXTENSION citus UPDATE` on the coordinator. Keep all nodes on the same Citus version before and after the upgrade window.

### Step 10: Load Test and Sign Off the Sharding Plan

Sharding decisions are much cheaper to change before the data lands. Run a representative load before migrating and check four numbers: the ratio of cross-shard tasks to total tasks, the p99 per-shard write latency, the largest-to-smallest shard size ratio, and the share of 2PC commits in the workload.

```bash
# Single-tenant mix: should exercise one shard per transaction
pgbench -h localhost -U postgres -d app \
  -f /tmp/tenant_reads.sql -c 32 -j 4 -T 120

# Cross-tenant reporting: observe fan-out cost and coordinator CPU
pgbench -h localhost -U postgres -d app \
  -f /tmp/report_queries.sql -c 8 -j 2 -T 60
```

Track the same numbers after changes to shard count or colocation. A plan passes when tenant-scoped queries stay single-task, no node holds more than roughly its fair share of shard bytes, and multi-shard writes are confined to background jobs rather than request paths.

## Conclusion

Sharding PostgreSQL with Citus is mostly a design exercise that happens before the first row lands. The distribution column decides which queries are local; colocation decides which joins are cheap; the shard count and colocation groups decide how well the cluster will rebalance later; and 2PC decides how much of the workload pays a cross-node tax. Get those four right and Citus behaves like a single PostgreSQL server that happens to have more cores, more memory, and more disks behind it.

Operationally, treat the cluster as a set of independent PostgreSQL instances that share a metadata catalog: back up each node separately, raise `max_prepared_transactions` before the first distributed write, rebalance on a schedule instead of after an incident, and isolate hot tenants before they distort the whole placement map. Validate with `EXPLAIN` task counts early — before production load — because that is the cheapest moment to discover that the hot query never included the shard key.
