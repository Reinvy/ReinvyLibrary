---
title: "Redis Client-Side Caching and CLIENT TRACKING Cheatsheet"
description: "Command reference for Redis tracking modes, RESP3 push invalidations, redirect routing, prefix broadcasting, and the memory and failure behaviour behind a coherent in-process cache."
category: "database"
technology: "redis"
difficulty: "advanced"
type: "cheatsheet"
locale: "en"
---

# Redis Client-Side Caching and CLIENT TRACKING Cheatsheet

Keyspace notifications push events to whoever subscribes — the server has no idea which client holds which key in its own memory. Client tracking inverts the relationship: the server remembers which keys each connection read, and when one of those keys changes it pushes an invalidation straight back to that connection. The result is a cache inside your process that stays coherent without polling, without a TTL guess, and without broadcasting every write to the whole fleet. This cheatsheet is the operational reference: the three tracking modes, what RESP3 changes, how to route invalidations when your client cannot speak RESP3, what the tracking table costs, and where the guarantee quietly stops holding.

## Quick Reference Table

| Action | Command | Description |
|--------|---------|-------------|
| Upgrade the connection to RESP3 | `HELLO 3` | Push frames become possible on this connection |
| Start tracking reads | `CLIENT TRACKING ON` | Default mode: remember every key this connection reads |
| Stop tracking | `CLIENT TRACKING OFF` | Discards this connection's table entries |
| Inspect the flags | `CLIENT TRACKINGINFO` | Mode flags, redirect target, registered prefixes |
| Track one read deliberately | `CLIENT CACHING YES` | Opt-in mode: affects the next command only |
| Skip one read | `CLIENT CACHING NO` | Opt-out mode: affects the next command only |
| Track by namespace | `CLIENT TRACKING ON BCAST PREFIX user:` | Invalidations for every key under the prefix |
| Route invalidations away | `CLIENT TRACKING ON REDIRECT 42` | Deliver them to connection 42 instead of this one |
| Find your own id | `CLIENT ID` | Numeric id that `REDIRECT` expects |
| Check the redirect target | `CLIENT GETREDIR` | Zero when no redirect is configured |
| Suppress echo | `CLIENT TRACKING ON NOLOOP` | No invalidation for keys this connection itself wrote |
| Read the table size | `INFO stats` | `tracking_total_keys`, `tracking_total_items`, `tracking_total_prefixes` |
| Cap the table | `CONFIG SET tracking-table-max-keys 1000000` | Per-node ceiling on remembered keys |
| Listen for redirected invalidations | `SUBSCRIBE __redis__:invalidate` | Fixed channel name used by the redirect path |

Two facts to internalise before writing any code: tracking is a property of a connection, not of a key and not of a database, and invalidations are pushed at-most-once — a client that was disconnected during the write never learns about it.

## Common Commands

### Handshake: RESP3 or a redirect connection

The invalidation has to reach the client asynchronously, and Redis only has two ways to do that: a push frame on a protocol-3 connection, or a Pub/Sub message on a second connection. Which one you get is decided by the handshake, not by the tracking command.

```bash
# RESP3 in one step. redis-cli prints push frames inline as they arrive.
redis-cli -3
> CLIENT TRACKING ON
OK
> GET user:42
"Bahrul"

# Meanwhile, in another terminal:
# redis-cli SET user:42 "someone else"
# The first session prints: 1) "invalidate" 2) 1) "user:42"
```

```bash
# RESP2 cannot carry pushes at all. Redirect instead: the server publishes
# invalidations to a Pub/Sub channel on a different connection.
redis-cli CLIENT ID
# (integer) 42
redis-cli SUBSCRIBE __redis__:invalidate
redis-cli CLIENT TRACKING ON REDIRECT 42
```

If you send `CLIENT TRACKING ON` on a RESP2 connection with no redirect, the server accepts it but has nowhere to deliver the invalidations. The cache will silently go stale, and nothing in `INFO` will tell you it is happening — a classic half-day debugging session.

### The three read-tracking modes

The default mode tracks every key the connection reads. `OPTIN` and `OPTOUT` narrow that to the reads you explicitly opt into, which is what you want when one connection serves both a local cache and a pass-through path.

```text
CLIENT TRACKING ON [REDIRECT <id>] [PREFIX p [p ...]] [BCAST] [OPTIN|OPTOUT] [NOLOOP]
```

```bash
# Default: everything read here is remembered for this connection.
redis-cli -3 CLIENT TRACKING ON

# Opt-in: only reads preceded by CLIENT CACHING YES are tracked.
redis-cli -3 CLIENT TRACKING ON OPTIN
redis-cli -3 CLIENT CACHING YES
redis-cli -3 GET product:9001

# Opt-out: everything is tracked unless you say otherwise.
redis-cli -3 CLIENT TRACKING ON OPTOUT
redis-cli -3 CLIENT CACHING NO
redis-cli -3 GET product:9002
```

The per-command flag applies to the next command only, and it is consumed even if that command fails. Wrapping it in a retry loop without re-sending it is a reliable way to end up with untracked entries in a cache you believe is protected.

### Broadcast mode and prefix rules

`BCAST` ignores reads entirely and invalidates by prefix. You trade memory for noise: there is no per-key table, so a connection that touches a million distinct keys costs the same as one that touches ten, but every matching write is delivered whether or not you cached that key.

```bash
# One prefix, registered on the server, no read tracking at all.
redis-cli -3 CLIENT TRACKING ON BCAST PREFIX session:

# Several prefixes: repeat the keyword. Only the first key of a command is
# checked, so commands with multiple keys are a poor fit for prefix tracking.
redis-cli -3 CLIENT TRACKING ON BCAST PREFIX session: PREFIX cart: PREFIX user:
```

```bash
# Confirm what the server thinks you registered.
redis-cli -3 CLIENT TRACKINGINFO
# flags: bcast
# redirect: -1
# prefixes: session:, cart:, user:
```

Prefixes are byte prefixes, not glob patterns. `PREFIX user` also matches `user:42` and `users:all`, which is usually a bug: pin the colon. Prefix matching also only inspects the first key in a multi-key command, so a `MGET` across two namespaces will not be fully covered by a prefix rule — another argument for reading and writing one key per round trip in cached code paths.

### Routing invalidations to a separate connection

Most production clients still speak RESP2, and even RESP3 clients often prefer a dedicated reader thread for push frames. `REDIRECT` covers both: the server publishes invalidations to `__redis__:invalidate` on the target connection.

```bash
# 1. The subscriber connection learns its own id and subscribes.
redis-cli CLIENT ID
# (integer) 42
redis-cli SUBSCRIBE __redis__:invalidate

# 2. The caching connection points at it.
redis-cli -3 CLIENT TRACKING ON REDIRECT 42

# 3. Verify. -1 means no redirect is configured.
redis-cli CLIENT GETREDIR
```

A redirect target can serve any number of caching connections, which is the inexpensive topology: one Pub/Sub reader per process, one tracking connection per worker thread. Remember that killing the subscriber (`CLIENT KILL ID 42`) silently disables invalidation delivery for every connection pointed at it — the tracking flags stay on, the messages disappear.

### NOLOOP and write-through avoidance

When the same connection both writes and invalidates, an invalidation for your own write is redundant work at best and a cache thrash at worst.

```bash
# Suppress invalidations for keys this connection modified itself.
redis-cli -3 CLIENT TRACKING ON NOLOOP

# Rewriting the same value still counts as a modification and still fires
# without NOLOOP. Use it on write paths that also own the local cache.
redis-cli -3 SET user:42 "Bahrul"
```

`NOLOOP` only suppresses the connection that performed the write. Another process writing the same key still invalidates you — which is exactly the case you must not mask, so never reach for `NOLOOP` as a way to reduce noise from the fleet.

### Reading the tracking table from the server side

The table is server memory, so the only way to know its cost is to ask the server.

```bash
# Keys remembered across all connections on this node, plus an item count
# that is higher than the key count when keys are shared between clients.
redis-cli INFO stats | grep tracking_
# tracking_total_keys:184213
# tracking_total_items:201944
# tracking_total_prefixes:3

# The per-connection view: mode flags, redirect, prefixes.
redis-cli -3 CLIENT TRACKINGINFO
```

Two numbers scale the cost: distinct keys outstanding in the table, and the number of connections sharing them. A service with 400 worker connections caching the same 50,000 catalogue keys costs roughly 20 million items, not 50,000. Broadcasting a hot namespace is often cheaper than tracking it per connection, which is the opposite of the intuition people bring from HTTP caching.

### Where tracking stops being trustworthy

The invalidation is delivered once, over a connection that can drop. Everything below follows from that single design decision.

- A reconnect starts with an empty table. Any keys cached before the disconnect are unproven: drop them rather than keeping a cache whose coherence you cannot argue for.
- The table is capped by `tracking-table-max-keys`. When the cap is hit the server evicts entries at random and sends an invalidation for each evicted key, so the failure mode is extra invalidations — safe, but it also means your hit rate quietly collapses rather than the server refusing new entries.
- Expiry counts as a change. A tracked key that expires invalidates, so TTL-driven staleness is covered; a key that is never touched and never expires is never re-validated, which is why every cached entry still needs a TTL as a backstop.
- Flushes are not diffable. `FLUSHDB` and `FLUSHALL` destroy the tracking table's meaning; treat any flush or failover as a cold-cache event and drop the local cache wholesale instead of trying to reconcile it key by key.
- Tracking state is per node. In Cluster mode a key is invalidated by the node that owns its slot — clients reading through a proxy or a replica topology must confirm that the tracking connection talks to the same node that serves the reads, or invalidation messages simply never arrive.
- Failover clears the table. A replica promoted after a failover knows nothing about what clients had cached, so plan for one cold pass after every promotion.

A local cache is a performance layer, never a source of truth. If a stale read is unacceptable even for one request, read from Redis and skip tracking entirely.

## Code Snippets

### Node.js: RESP2 tracking connection with a redirected subscriber

```javascript
const Redis = require('ioredis');

const client = new Redis(process.env.REDIS_URL);
const invalidations = client.duplicate();
const localCache = new Map();

async function enableTracking() {
  // The subscriber needs its own connection: a subscribed RESP2 connection
  // cannot run ordinary commands.
  const subscriberId = await invalidations.call('CLIENT', 'ID');
  await invalidations.subscribe('__redis__:invalidate');

  // Route every invalidation for this caching connection to the subscriber.
  await client.call('CLIENT', 'TRACKING', 'ON', 'REDIRECT', subscriberId);

  invalidations.on('message', (channel, payload) => {
    if (channel !== '__redis__:invalidate') return;

    // Payload is an array of key names; a nil element means "everything".
    const keys = Array.isArray(payload) ? payload : [payload];

    for (const key of keys) {
      if (key === null || key === undefined) {
        localCache.clear();
        continue;
      }
      localCache.delete(key);
    }

    metrics.increment('cache.invalidated', {}, keys.length);
  });

  // A dropped subscriber is a stale cache, not an idle one.
  invalidations.on('close', () => {
    localCache.clear();
    metrics.increment('cache.tracking.disconnected');
  });
}

async function readThrough(key, loader) {
  if (localCache.has(key)) return localCache.get(key);

  // Tracking was enabled before this read, so the key is now in the table.
  const value = await client.get(key);
  if (value !== null) localCache.set(key, value);
  return value;
}
```

### Python: opt-in tracking and inspection with redis-py

```python
import redis

# protocol=3 requires redis-py 5 or newer and enables push frames.
client = redis.Redis(host="localhost", port=6379, decode_responses=True, protocol=3)

# Opt in per read so pass-through traffic does not bloat the tracking table.
client.execute_command("CLIENT", "TRACKING", "ON", "OPTIN")

client.execute_command("CLIENT", "CACHING", "YES")
product = client.hgetall("product:9001")  # only this command is tracked

print(client.execute_command("CLIENT", "TRACKINGINFO"))
```

### Go-style manual check: what the invalidation actually looks like

```bash
# Two terminals, no library involved. This is the wire truth.
redis-cli -3
> CLIENT TRACKING ON OPTIN
> CLIENT CACHING YES
> GET invoice:77
"unpaid"

# Second terminal:
redis-cli SET invoice:77 paid
redis-cli DEL invoice:77

# The first session prints, unprompted:
# 1) "invalidate"
# 2) 1) "invoice:77"
```

### Batching invalidations before touching the local cache

```javascript
// A bulk write produces one invalidation per key. Coalesce them so the
// cache update is a single pass and the metrics are readable.
const pending = new Set();
let timer = null;

function queueInvalidation(key) {
  pending.add(key);
  if (timer) return;

  timer = setTimeout(() => {
    const keys = [...pending];
    pending.clear();
    timer = null;

    for (const key of keys) localCache.delete(key);
    metrics.increment('cache.invalidated.batch', {}, keys.length);
  }, 25);
}
```

### Verifying the whole path locally

```bash
# 1. Confirm the server version supports tracking (Redis 6+).
redis-cli INFO server | grep redis_version

# 2. Turn tracking on and prove a read registers.
redis-cli -3 CLIENT TRACKING ON
redis-cli -3 GET demo:key
redis-cli INFO stats | grep tracking_total_keys

# 3. Prove a write invalidates.
redis-cli SET demo:key changed
# The -3 session must print an invalidate frame.

# 4. Prove the cap is configured where you expect it.
redis-cli CONFIG GET tracking-table-max-keys
```

### Production checklist before shipping

- Pin one tracking connection per worker, and one shared Pub/Sub reader per process when you use `REDIRECT`.
- Clear the local cache on every reconnect, failover, and flush — never attempt a partial reconciliation.
- Keep a TTL on every cached entry; invalidations cover writes, they do not cover "nobody touched this in a week".
- Alert on `cache.tracking.disconnected` and on a rising `tracking_total_items`, since both precede staleness.
- Use byte-exact prefixes with a trailing separator, and remember only the first key of a multi-key command is checked.
- Benchmark broadcast mode against per-key tracking for hot namespaces; the cheaper option is not always the one you assumed.
