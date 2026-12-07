---
title: "Redis Zero-Downtime Migration and Upgrade Guide"
description: "Move and upgrade Redis in production without dropping the write path: rolling replica-first version upgrades, standalone-to-cluster moves, replication-based data transfer, measured cutovers, data equivalence checks, and rehearsed rollback."
category: "database"
technology: "redis"
difficulty: "advanced"
type: "guide"
locale: "en"
---

# Redis Zero-Downtime Migration and Upgrade Guide

## Introduction

Every Redis deployment eventually has to move: a major version upgrade for a security fix, a standalone instance that has outgrown one machine, a managed-service change, or a datastore consolidation. These are the operations with the highest blast radius, because the failure mode is not a slow query — it is an empty cache at peak traffic, a split write path with two divergent datasets, or a target node that loads an RDB file its server version cannot read.

A migration is not a single event. It is four separate risks that are often conflated: the data transfer, the topology change, the version change, and the client switchover. This guide treats them as independent stages, each with its own success signal and abort criterion, and it insists on one property throughout: at every moment there is exactly one authoritative writer, and there is always a path back.

The strategies here assume you control both source and target. Managed services that block `REPLICAOF`, `DEBUG`, or admin commands need the dual-write strategy in Step 5 instead of replication, and that constraint should be discovered in the inventory step, not during cutover.

## Best Practices

### 1. Write the migration contract before touching a node

State the recovery objectives and the abort criteria in writing: acceptable write-freeze duration (often under five seconds), maximum tolerable data loss (minutes of writes), the soak period before decommissioning, and the exact signals that mean "abort and roll back". A migration without a written rollback trigger degrades into improvisation at 02:00.

### 2. Upgrade replicas before masters, one node at a time

A rolling upgrade works because a replica can rejoin a master running an older version — replication protocol compatibility is more forgiving than RDB file compatibility. Upgrade every replica, verify replication health, force a failover so an upgraded replica becomes master, then upgrade the old master and rejoin it as a replica. Never take down the only master first.

### 3. Check RDB version compatibility direction explicitly

RDB files are forward-compatible only: a newer server can usually read an older file, but an older server cannot read a newer file. Copying an RDB from a 7.x node to a 6.2 node produces a load failure at the worst possible moment. Load a production RDB into a scratch node of the target version and run `redis-check-rdb` on it before planning anything else.

### 4. Audit command and module compatibility up front

Version upgrades remove deprecated commands, change default `CONFIG` values, and rename options. Capture the current surface with `COMMAND DOCS` and `MODULE LIST`, then diff against the target version's expectations. A module compiled against an older ABI will refuse to load after an upgrade and take the dataset with it — module binaries must be rebuilt for the exact target version.

### 5. Move data with replication, not with a copy loop

Any loop that reads keys and writes them elsewhere is lossy under concurrent writes and adds latency proportional to dataset size. Use the server's own mechanisms: `REPLICAOF` for same-version moves, `redis-cli --cluster import` for standalone-to-cluster, and an established shard-level tool for cross-version cluster moves. These stream a consistent snapshot and then apply the live command stream, which is the only way to converge on a moving dataset.

### 6. Verify convergence with measurable signals

"The replica says it is connected" is not verification. Require three independent checks: replication offset equality between master and target, per-database key counts matching (`DBSIZE` per DB, or per-slot counts for cluster), and sampled value equality — take a few hundred random keys by `SCAN` and compare serialized values with `DUMP`. Dump comparison is exact and catches encoding drift that key counts hide.

### 7. Cut over with a freeze, not with hope

The switchover window should be a deliberate pause in writes, not a race. `CLIENT PAUSE WRITE` on the source stops writes while letting reads continue; a short pause (a few seconds) lets the target finish applying the stream, at which point you promote it and repoint clients. Know the semantics before you rely on them: the pause is time-bounded, clients whose commands exceed the pause window receive errors, and clients must have retry logic that can tolerate a brief error burst.

### 8. Dual-write and shadow-read when replication is impossible

If the source cannot be a replication source — a managed service that forbids `REPLICAOF`, or a non-Redis datastore — migrate through the application. Write to both stores, read from the old one, and compare hits and misses in the background. Then shift reads, then writes. This is slower and requires careful handling of writes that succeed in one store and fail in the other, which is why the write path should tolerate a single-store failure during the transition.

### 9. Keep a reverse path open until the soak ends

For the whole soak period, the old instance should be able to receive data back. In the replication approach that means re-pointing the old master as a replica of the new one, so a rollback is a promotion rather than a restore. Test the reverse path in rehearsal — an untested rollback is not a rollback.

### 10. Migrate configuration, not just keys

`maxmemory`, eviction policy, `appendonly` and fsync policy, ACLs, keyspace-notification flags, `notify-keyspace-events`, `timeout`, client-output-buffer limits, and cluster-specific settings all change behaviour. A migration that copies data but leaves the target on default configuration will pass every data check and then silently evict the wrong keys. Produce a diff of effective configuration and resolve every line deliberately.

### 11. Make clients aware of the switch

DNS with a long TTL turns a five-second cutover into a five-minute outage. Prefer a proxy or service-discovery layer, or lower the TTL well before the window. Connection pools hold sockets to the old node — drain and rebuild them rather than letting them limp. Cluster clients must be able to refresh topology; standalone clients pointed at a cluster will fail on the first `MOVED`.

### 12. Budget memory headroom at the target, per node

Cluster mode changes memory accounting: each node holds only its slot range, but per-node overhead, replication buffers, and fragmentation differ by version. Encoding changes between versions can enlarge the same logical dataset. Size the target so that after import it sits below roughly 60-70 percent of `maxmemory`, leaving room for fork-based persistence and failover promotion.

### 13. Soak, then decommission on a schedule

Keep the source read-only for a defined period — a week is typical for caches, longer for anything authoritative — and watch for errors that reference the old endpoint. Decommission only after the soak window closes cleanly, and keep a final backup of the source RDB outside both clusters.

## Implementation Steps

### Step 1: Inventory the workload

Record dataset size, key counts per database, command mix, and the operational surface before deciding anything.

```bash
redis-cli -h source.internal INFO keyspace
redis-cli -h source.internal INFO memory | grep -E "used_memory_human|maxmemory|mem_fragmentation_ratio"
redis-cli -h source.internal DBSIZE
redis-cli -h source.internal CONFIG GET maxmemory-policy appendonly appendfsync notify-keyspace-events timeout
redis-cli -h source.internal COMMAND DOCS > /tmp/command-docs.txt
redis-cli -h source.internal MODULE LIST
redis-cli -h source.internal INFO server | grep -E "redis_version|os|config_file"
```

Then sample the largest keys, because they drive both migration time and memory headroom:

```bash
redis-cli -h source.internal --scan --pattern '*' --count 1000 \
  | head -n 200 \
  > /tmp/sample-keys.txt
```

For each key in that sample, record `MEMORY USAGE` and `TYPE`. A dataset that is mostly small strings behaves very differently from one dominated by a handful of large sorted sets.

### Step 2: Choose the migration strategy

The strategy follows from the source's constraints and the allowed freeze, not from preference.

```text
| Strategy            | Use when                                  | Freeze    | Main risk                        |
|---------------------|-------------------------------------------|-----------|----------------------------------|
| Replication move    | Same family, admin commands allowed       | Seconds   | Config drift, missed slow clients|
| Cluster import      | Standalone or cluster to Redis Cluster    | Seconds   | Cross-slot assumptions in app    |
| Rolling upgrade     | Same topology, new major version          | Seconds   | Module ABI, removed commands     |
| Dual write          | Managed source or non-Redis source        | None-long | Divergent stores, double writes  |
| Backup and restore  | Small dataset, outage accepted            | Minutes   | Stale file, restore surprises    |
```

Document the choice with its justification. If the answer is "backup and restore", confirm that an outage of that length is genuinely acceptable.

### Step 3: Build a rehearsal environment

Rehearse with real data and the real target version. This is where RDB compatibility and module problems surface cheaply.

```bash
# Load a production snapshot into a scratch node of the target version
redis-server --port 6390 --dbfilename dump.rdb --dir /tmp/rehearsal &
redis-check-rdb /tmp/rehearsal/dump.rdb
redis-cli -p 6390 DBSIZE
redis-cli -p 6390 INFO memory | grep used_memory_human
```

Compare the rehearsed key count and memory footprint with the source. A large memory delta means the target version encodes the same dataset differently — a real capacity problem, not a rounding error.

### Step 4: Prepare the target and reconcile configuration

Build the target topology (standalone, cluster, or replicated pair), then diff effective configuration against the source.

```bash
redis-cli -h source.internal CONFIG GET '*' | paste - - | sort > /tmp/source-config.txt
redis-cli -h target.internal CONFIG GET '*' | paste - - | sort > /tmp/target-config.txt
diff /tmp/source-config.txt /tmp/target-config.txt > /tmp/config-diff.txt
```

Resolve each difference explicitly. Persistence-related keys usually differ by design during the move — decide and record why, then set the production value before cutover:

```bash
redis-cli -h target.internal CONFIG SET maxmemory 12gb
redis-cli -h target.internal CONFIG SET maxmemory-policy allkeys-lfu
redis-cli -h target.internal CONFIG SET appendonly yes
redis-cli -h target.internal CONFIG REWRITE
```

`CONFIG REWRITE` matters: values set only at runtime are lost on the next restart, which is precisely the restart that happens during a failover.

### Step 5: Establish replication from source to target

For a same-version move, make the target a replica of the source and let the engines do the transfer.

```bash
redis-cli -h target.internal REPLICAOF source.internal 6379
redis-cli -h target.internal INFO replication
```

Watch three fields: `master_link_status` must be `up`, `master_last_io_seconds_ago` must stay near zero, and `slave_repl_offset` must track `master_repl_offset` on the source. For a large dataset the initial sync takes time and the target will report `master_link_status: down` until the full transfer completes — that is expected, not a failure.

If the target is a cluster, replicate per shard: each cluster master becomes a replica of the source, and slot assignment is applied after the sync completes rather than before.

For a source that forbids replication, implement dual writes in the application with a feature flag, then compare stores:

```python
def read_through(key):
    primary = old_store.get(key)
    shadow = new_store.get(key)
    if primary != shadow:
        metrics.increment("migration.value_mismatch")
    return primary
```

Mismatch counters must fall to zero before the read path shifts.

### Step 6: Validate data equivalence

Run all three checks and require all three to pass. Key counts catch missing writes, offsets catch lag, and dump comparison catches silent value differences.

```bash
# 1. Key counts per database
for db in 0 1 2; do
  echo "db${db} source: $(redis-cli -h source.internal -n $db DBSIZE)"
  echo "db${db} target: $(redis-cli -h target.internal -n $db DBSIZE)"
done
```

Then compare the serialized values of a random sample. `DUMP` output is version-tagged, so run this comparison between nodes of the same version; for cross-version moves compare a typed projection instead:

```bash
while read -r key; do
  src=$(redis-cli -h source.internal --no-raw DUMP "$key" | md5sum | cut -d' ' -f1)
  dst=$(redis-cli -h target.internal --no-raw DUMP "$key" | md5sum | cut -d' ' -f1)
  [ "$src" = "$dst" ] || echo "MISMATCH $key"
done < /tmp/sample-keys.txt
```

Any mismatch is a stop condition. Investigate before cutover — the usual causes are a key that expires during sampling, a write that reached the source after the sample, and a data type the target version encodes differently.

### Step 7: Execute the cutover window

The window has a fixed order: pause writes, confirm convergence, promote, repoint, release. Each step has an explicit check.

- Announce the window and confirm monitoring is live for both nodes.
- Pause writes on the source with a duration that bounds the worst case.

```bash
redis-cli -h source.internal CLIENT PAUSE 10000 WRITE
```

- Immediately compare offsets and require them to be equal or within a few bytes.

```bash
redis-cli -h source.internal INFO replication | grep master_repl_offset
redis-cli -h target.internal INFO replication | grep slave_repl_offset
```

- Promote the target so it becomes an independent master.

```bash
redis-cli -h target.internal REPLICAOF NO ONE
redis-cli -h target.internal CONFIG SET replica-read-only yes
```

- Repoint clients: update the proxy target, service discovery record, or connection string, then drain existing pools so new connections land on the target.
- Verify that writes succeed on the target and that the application error rate is back to baseline before the pause expires. If promotion or repointing fails, keep the source as the writer — the pause expires on its own and traffic resumes there.

```bash
redis-cli -h target.internal INFO keyspace
redis-cli -h target.internal MONITOR --count 20
```

### Step 8: Run a rolling major version upgrade

For an in-place version change with no topology move, the loop is: upgrade replica, verify, fail over, upgrade old master, rejoin.

```bash
# On one replica: install the new version, then confirm it rejoined and is in sync
redis-cli -h replica-1.internal INFO server | grep redis_version
redis-cli -h replica-1.internal INFO replication | grep master_link_status
```

Then trigger a controlled failover from the master so the upgraded node takes over. `FAILOVER` is the safest mechanism on 6.2 and later because it coordinates the handoff with the replicas:

```bash
redis-cli -h master.internal FAILOVER TO replica-1.internal 6379 TIMEOUT 5000
redis-cli -h master.internal INFO replication | grep role
```

After the former master has been upgraded and rejoins as a replica, repeat for the next node. Keep the upgrade order documented so an interrupted run leaves a known state — a half-upgraded cluster with an un-upgraded master is recoverable, a half-upgraded cluster with no replicas in sync is not.

### Step 9: Verify post-cutover health

Data equivalence proves the dataset arrived; these checks prove the system works.

```bash
redis-cli -h target.internal INFO stats | grep -E "instantaneous_ops_per_sec|keyspace_hits|keyspace_misses|evicted_keys"
redis-cli -h target.internal INFO commandstats | sort -t= -k4 -rn | head -20
redis-cli -h target.internal SLOWLOG GET 20
redis-cli -h target.internal LATENCY HISTORY command
redis-cli -h target.internal INFO persistence | grep -E "rdb_last_bgsave_status|aof_last_write_status"
```

Two signals deserve special attention in the first hour. `evicted_keys` rising means the target is under-provisioned relative to the source's `maxmemory`, and cache hit rate falling means the dataset is incomplete or the eviction policy changed. Both look like application problems and neither is.

### Step 10: Keep rollback armed through the soak

Rollback is the same mechanism run in reverse: make the old node a replica of the new one, verify convergence, then reverse the cutover. Practise it in the rehearsal environment so the commands are not improvised.

```bash
redis-cli -h old.internal REPLICAOF target.internal 6379
redis-cli -h old.internal INFO replication | grep -E "master_link_status|slave_repl_offset"
```

Keep the old node reachable and monitored for the soak period. A rollback that requires restoring from backup is not a rollback plan — it is a data-loss plan with extra steps, and the writes that landed on the target after cutover would be discarded.

### Step 11: Decommission on a written schedule

When the soak window closes with no errors referencing the old endpoint, shut the old topology down in stages: revoke client access, keep one final RDB copy off-cluster, remove monitoring for the retired node, then reclaim the infrastructure. Delete the migration runbook's feature flags in the same change set — a dual-write path left enabled after a migration keeps writing to a decommissioned store, and the failure arrives quietly, months later, as connection errors to a host that no longer exists.
