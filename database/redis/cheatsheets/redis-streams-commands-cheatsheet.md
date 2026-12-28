---
title: "Redis Streams Commands and Consumer Group Cheatsheet"
description: "Command reference for Redis Streams — appending and reading entries, consumer group lifecycle, pending entry lists, claiming and autoclaiming, trimming and retention, and the introspection commands used for triage."
category: "database"
technology: "redis"
difficulty: "advanced"
type: "cheatsheet"
locale: "en"
---

# Redis Streams Commands and Consumer Group Cheatsheet

A stream is an append-only log with a group layer on top: entries carry `<milliseconds>-<sequence>` IDs, every consumer group keeps its own cursor, and every consumer inside a group keeps a pending entries list (PEL) of what it was handed but has not acknowledged. Most production incidents in this data type come from the group layer rather than from the log itself — a stalled consumer leaves entries pending forever, a trim removes an entry that a retry still points at, or a group cursor gets moved somewhere nobody can explain. This cheatsheet is the command-level reference for that layer: the syntax of every X-prefixed command, the flags that change delivery semantics, and the introspection calls that explain why a lag number keeps climbing.

## Quick Reference Table

| Action | Command | Description |
|--------|---------|-------------|
| Append an entry | `XADD orders * event order.created` | Auto-generate the ID and append one entry |
| Append with an explicit ID | `XADD orders 1735689600000-0 event order.created` | Your own ID, which must exceed the current last ID |
| Append with a length cap | `XADD orders MAXLEN ~ 100000 * event order.created` | Trim approximately to 100k entries in the same call |
| Append without creating | `XADD orders NOMKSTREAM * event order.created` | Fail instead of creating a missing stream key |
| Count entries | `XLEN orders` | Entries currently stored in the stream |
| Read a range | `XRANGE orders - + COUNT 10` | Oldest to newest, bounded by a count |
| Read a range backwards | `XREVRANGE orders + - COUNT 10` | Newest first |
| Read from a timestamp | `XRANGE orders 1735689600000 +` | Start at the first entry at or after that millisecond |
| Exclusive boundary | `XRANGE orders (1735689600000-0 +` | Skip the boundary ID itself |
| Read new entries, blocking | `XREAD BLOCK 5000 STREAMS orders $` | Wait up to five seconds for entries after the current tail |
| Read from the beginning | `XREAD STREAMS orders 0` | Replay the whole log, no blocking |
| Create a group at the tail | `XGROUP CREATE orders workers $ MKSTREAM` | Only new entries are deliverable; create the key if missing |
| Create a group at the head | `XGROUP CREATE orders workers 0` | Existing history is deliverable too |
| Move a group cursor | `XGROUP SETID orders workers 0` | Rewind or skip, leaving pending entries untouched |
| Register a consumer | `XGROUP CREATECONSUMER orders workers worker-2` | Create an idle consumer before its first read |
| Remove a consumer | `XGROUP DELCONSUMER orders workers worker-2` | Drops the consumer; its pending entries become unclaimable |
| Destroy a group | `XGROUP DESTROY orders workers` | Remove the group and its pending entries list |
| Read as a consumer | `XREADGROUP GROUP workers c1 COUNT 10 STREAMS orders >` | Deliver entries never delivered to any consumer in the group |
| Read own pending history | `XREADGROUP GROUP workers c1 STREAMS orders 0` | Re-read what is already in this consumer's PEL |
| Read without the PEL | `XREADGROUP GROUP workers c1 NOACK STREAMS orders >` | At-most-once delivery; nothing to acknowledge |
| Acknowledge entries | `XACK orders workers 1735689600000-0` | Remove delivered entries from the group PEL |
| Pending summary | `XPENDING orders workers` | Count, ID range and per-consumer split |
| Pending detail | `XPENDING orders workers - + 10` | Oldest ten pending entries with owner and delivery count |
| Pending, idle filter | `XPENDING orders workers IDLE 60000 - + 10` | Only entries idle for at least 60 seconds |
| Claim a stuck entry | `XCLAIM orders workers c2 60000 1735689600000-0` | Transfer ownership after a minimum idle time |
| Claim, IDs only | `XCLAIM orders workers c2 60000 1735689600000-0 JUSTID` | No field payload and no delivery-count increment |
| Auto-claim a batch | `XAUTOCLAIM orders workers c2 60000 0-0 COUNT 100` | Scan the PEL and take every stale entry up to 100 |
| Trim by length | `XTRIM orders MAXLEN ~ 100000` | Approximate entry cap, trims whole macro nodes |
| Trim by ID | `XTRIM orders MINID ~ 1735689600000` | Drop everything older than an ID |
| Delete specific entries | `XDEL orders 1735689600000-0` | Remove an entry without moving the last-generated ID |
| Re-align a stream | `XSETID orders 1735689600000-0` | Restore the ID counter on a rebuilt stream |
| Stream summary | `XINFO STREAM orders` | Length, IDs, first and last entry, group count |
| Deep stream view | `XINFO STREAM orders FULL COUNT 5` | Every group's PEL and consumer state |
| Group view | `XINFO GROUPS orders` | Cursor, pending count, entries-read and lag per group |
| Consumer view | `XINFO CONSUMERS orders workers` | Pending count and idle time per consumer |
| Acknowledge and delete | `XACKDEL orders workers ACKED IDS 1 1735689600000-0` | Redis 8.2+: ack and delete once every group has acked |
| Conditional delete | `XDELEX orders DELREF IDS 1 1735689600000-0` | Redis 8.2+: delete and strip PEL references |

## Common Commands

### Appending entries

```bash
# Auto-generated ID — "<milliseconds>-<sequence>"; quote * so the shell does not glob it
redis-cli XADD orders '*' event order.created total 4200

# Explicit ID — must be greater than the current last-generated ID
redis-cli XADD orders 1735689600000-0 event order.created total 4200

# Cap and append in one call; MAXLEN ~ trims whole nodes, so the length is approximate
redis-cli XADD orders MAXLEN '~' 100000 '*' event order.created total 4200

# Do not create the key if it is missing
redis-cli XADD orders NOMKSTREAM '*' event order.created total 4200

# Out-of-order IDs are rejected — this is what a backwards clock looks like
redis-cli XADD orders 1-1 event test
# => ERR The ID specified in XADD is equal or smaller than the target stream top item
```

### Range reads

```bash
# Oldest first, bounded
redis-cli XRANGE orders - + COUNT 10

# Newest first
redis-cli XREVRANGE orders + - COUNT 5

# A bare millisecond ID means "<ms>-0"
redis-cli XRANGE orders 1735689600000 +

# Exclusive boundary — the ID itself is skipped
redis-cli XRANGE orders '(1735689600000-0' +

# Entries currently stored
redis-cli XLEN orders
```

### Blocking and non-blocking reads

```bash
# Wait up to five seconds for entries appended after this call ($ = current tail)
redis-cli XREAD COUNT 50 BLOCK 5000 STREAMS orders '$'

# Replay the whole log without blocking
redis-cli XREAD STREAMS orders 0

# Two streams in one call — one ID per key, positionally
redis-cli XREAD BLOCK 5000 STREAMS orders payments '$' '$'

# Block until something arrives (use a timeout in workers so shutdown stays responsive)
redis-cli XREAD BLOCK 0 STREAMS orders '$'
```

### Consumer group lifecycle

```bash
# Tail cursor, creating the key if it does not exist
redis-cli XGROUP CREATE orders workers '$' MKSTREAM

# Head cursor — every entry already in the stream is deliverable
redis-cli XGROUP CREATE orders workers 0

# Move the cursor without touching pending entries
redis-cli XGROUP SETID orders workers 0

# Pre-register a consumer
redis-cli XGROUP CREATECONSUMER orders workers worker-2

# Remove a consumer — its pending entries become unclaimable, so drain or claim them first
redis-cli XGROUP DELCONSUMER orders workers worker-2

# Remove the group and its pending entries list
redis-cli XGROUP DESTROY orders workers
```

### Consumer reads

```bash
# ">" means entries that were never delivered to any consumer in this group
redis-cli XREADGROUP GROUP workers worker-1 COUNT 10 BLOCK 5000 STREAMS orders '>'

# Any other ID returns this consumer's own pending history, not new entries
redis-cli XREADGROUP GROUP workers worker-1 STREAMS orders 0

# At-most-once: delivered without entering the PEL, so there is nothing to acknowledge
redis-cli XREADGROUP GROUP workers worker-1 NOACK STREAMS orders '>'
```

### Acknowledging and inspecting the pending list

```bash
# Returns how many entries left the PEL
redis-cli XACK orders workers 1735689600000-0
redis-cli XACK orders workers 1735689600000-0 1735689600001-0

# Summary form: total pending, smallest and largest pending ID, per-consumer counts
redis-cli XPENDING orders workers

# Extended form: oldest ten pending entries, any consumer
redis-cli XPENDING orders workers - + 10

# Only entries that have been idle at least 60 seconds
redis-cli XPENDING orders workers IDLE 60000 - + 10

# Restricted to one consumer
redis-cli XPENDING orders workers - + 10 worker-1

# Page through the PEL with an exclusive start ID
redis-cli XPENDING orders workers '(1735689600000-0' + 10
```

### Claiming and autoclaiming

```bash
# Take ownership of entries idle for at least 60 seconds
redis-cli XCLAIM orders workers worker-2 60000 1735689600000-0

# IDs only — cheaper, and the delivery counter is not incremented
redis-cli XCLAIM orders workers worker-2 60000 1735689600000-0 JUSTID

# Claim an entry whose payload was already trimmed or deleted
redis-cli XCLAIM orders workers worker-2 60000 1735689600000-0 FORCE JUSTID

# Walk the PEL from the start, claiming anything idle 60 seconds or more
redis-cli XAUTOCLAIM orders workers worker-2 60000 0-0 COUNT 100

# Reply shape: [next-cursor, entries, deleted-ids]; stop when the cursor returns to 0-0
redis-cli XAUTOCLAIM orders workers worker-2 60000 0-0 COUNT 100 JUSTID
```

### Trimming, deletion and ID management

```bash
# Approximate cap — trims whole macro nodes, cheap, may overshoot the threshold
redis-cli XTRIM orders MAXLEN '~' 100000

# Exact cap — rewrites nodes, noticeably more expensive under write load
redis-cli XTRIM orders MAXLEN 100000

# Bound the work per call; LIMIT is only accepted together with ~
redis-cli XTRIM orders MAXLEN '~' 100000 LIMIT 1000

# Drop everything below an ID
redis-cli XTRIM orders MINID '~' 1735689600000

# Delete individual entries — XLEN falls, last-generated-id does not move
redis-cli XDEL orders 1735689600000-0 1735689600001-0

# Push the last-generated-id forward after a restore or an ID repair
redis-cli XSETID orders 1735689600000-0
```

### Introspection and triage

```bash
# length, last-generated-id, max-deleted-entry-id, entries-added, first and last entry
redis-cli XINFO STREAM orders

# Full view: every group's PEL and consumers (bounded by COUNT)
redis-cli XINFO STREAM orders FULL COUNT 10

# Per group: consumers, pending, last-delivered-id, entries-read, lag
redis-cli XINFO GROUPS orders

# Per consumer: pending count and idle time in milliseconds
redis-cli XINFO CONSUMERS orders workers

# Every stream key in the database
redis-cli --scan --pattern 'orders:*'

# Memory held by one stream key
redis-cli MEMORY USAGE orders
```

### Version-specific helpers

```bash
# Redis 8.2+: acknowledge and delete in one call; ACKED deletes only once every group acked
redis-cli XACKDEL orders workers ACKED IDS 1 1735689600000-0

# Redis 8.2+: delete and strip the PEL references (KEEPREF is the XDEL-equivalent default)
redis-cli XDELEX orders DELREF IDS 1 1735689600000-0

# Redis 8.2+: delete only entries acknowledged by every group
redis-cli XDELEX orders ACKED IDS 1 1735689600000-0
```

## Code Snippets

### Bounded producer (Node.js, ioredis)

```javascript
const Redis = require('ioredis');
const redis = new Redis({ host: '127.0.0.1', port: 6379 });

const STREAM = 'orders';
const MAXLEN = 200000;

async function publish(payload) {
  // MAXLEN ~ keeps the stream bounded without blocking on exact trimming
  return redis.xadd(
    STREAM,
    'MAXLEN', '~', MAXLEN,
    '*',
    'event', payload.type,
    'data', JSON.stringify(payload)
  );
}
```

### Idempotent group bootstrap

```javascript
async function ensureGroup(stream, group, from = '0') {
  try {
    // '0' replays existing history, '$' starts at the tail, MKSTREAM creates the key
    await redis.xgroup('CREATE', stream, group, from, 'MKSTREAM');
  } catch (err) {
    // BUSYGROUP means the group already exists — the only error worth swallowing
    if (!err.message.includes('BUSYGROUP')) throw err;
  }
}
```

### Consumer loop with blocking reads

```javascript
const GROUP = 'workers';
const CONSUMER = `worker-${process.pid}`;
let stopping = false;

async function consume() {
  while (!stopping) {
    const reply = await redis.xreadgroup(
      'GROUP', GROUP, CONSUMER,
      'COUNT', 50,
      'BLOCK', 5000,
      'STREAMS', STREAM, '>'
    );

    // A null reply means the block expired — the place to check the shutdown flag
    if (!reply) continue;

    for (const [, entries] of reply) {
      for (const [id, fields] of entries) {
        await handle(id, fields);
        await redis.xack(STREAM, GROUP, id);
      }
    }
  }
}
```

### Reaper with XAUTOCLAIM

```javascript
async function reap(minIdleMs = 60000) {
  // Cursor walk: XAUTOCLAIM resumes from a start ID, so loop until it settles on 0-0
  let cursor = '0-0';
  do {
    const [next, entries, deleted] = await redis.xautoclaim(
      'orders', 'workers', `reaper-${process.pid}`,
      minIdleMs, cursor,
      'COUNT', 100
    );

    for (const [id, fields] of entries) {
      await handle(id, fields);
      await redis.xack('orders', 'workers', id);
    }

    // deleted-ids lists pending entries whose payload no longer exists in the stream
    if (deleted.length) console.log('pending entries with no payload', deleted.length);
    cursor = next;
  } while (cursor !== '0-0');
}
```

### Dead-letter detection from pending detail

```javascript
const DEAD_LETTER_AFTER = 5;

async function deadLetterPoison() {
  // Extended XPENDING rows: [id, consumer, idle-ms, delivery-count]
  const pending = await redis.xpending('orders', 'workers', '-', '+', 100);

  for (const [id, owner, idleMs, deliveries] of pending) {
    if (deliveries < DEAD_LETTER_AFTER) continue;

    await redis.xadd(
      'orders:dead-letter', '*',
      'id', id,
      'owner', owner,
      'idle_ms', String(idleMs),
      'deliveries', String(deliveries)
    );
    await redis.xack('orders', 'workers', id);
  }
}
```

### Group lag snapshot across every group

```javascript
function toObject(pairs) {
  const out = {};
  for (let i = 0; i < pairs.length; i += 2) out[pairs[i]] = pairs[i + 1];
  return out;
}

async function groupLag(stream) {
  // Raw call so the flat key/value reply is parsed explicitly, independent of client version
  const rows = await redis.call('XINFO', 'GROUPS', stream);

  return rows.map((row) => {
    const group = toObject(row);
    return {
      name: group.name,
      pending: Number(group.pending),
      // lag is null when the cursor was moved past deleted or trimmed entries
      lag: group.lag === null ? null : Number(group.lag),
      cursor: group['last-delivered-id']
    };
  });
}
```

### Server-side stream node tuning

```text
# redis.conf — how many entries fit in one stream macro node (defaults shown)
stream-node-max-entries 100
stream-node-max-bytes 4096

# Approximate trimming frees whole nodes, so smaller nodes reclaim memory in finer
# steps; the cost is more radix-tree nodes held per stream.
```

### ACL scope for a stream namespace

```bash
# Producer: append and read only, restricted to the orders namespace
redis-cli ACL SETUSER stream-producer on '>producerpass' '~orders:*' +@stream -@dangerous

# Worker: needs the same plus XGROUP, XACK, XCLAIM and XAUTOCLAIM, all inside @stream
redis-cli ACL SETUSER stream-worker on '>workerpass' '~orders:*' +@stream -@dangerous
```
