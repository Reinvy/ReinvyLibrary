---
title: "MongoDB Distributed Locking and Idempotent Writes"
description: "Build lease-based distributed locks and idempotent write paths on top of MongoDB using atomic findOneAndUpdate, fencing tokens, and unique idempotency keys."
category: "database"
technology: "mongodb"
difficulty: "advanced"
type: "tutorial"
locale: "en"
---

# MongoDB Distributed Locking and Idempotent Writes

## Summary

This tutorial shows how to coordinate work across multiple application instances using MongoDB itself as the coordination store. You will build a lease-based distributed lock with atomic acquisition and automatic expiry, add fencing tokens so a paused lock holder can never corrupt shared state, and implement an idempotent write path that makes retried API calls safe. Every mechanism relies on single-document atomicity, which MongoDB guarantees without transactions.

## Target Audience

- Backend and platform engineers who already write application code against MongoDB.
- Advanced developers designing systems where several workers or API replicas touch the same logical resource.
- Engineers who would otherwise reach for Redis or ZooKeeper purely to get a mutex.

## Prerequisites

- Working knowledge of the MongoDB Node.js driver (or an equivalent driver) and `mongosh`.
- Familiarity with MongoDB indexes, `findOneAndUpdate`, and write concerns.
- Understanding of what a single-document write guarantees and what it does not.
- Node.js 18 or newer with the `mongodb` package installed.

## Learning Objectives

By the end of this tutorial, you will be able to:

- Explain why single-document atomicity is the only primitive a lock implementation actually needs.
- Acquire and release a lease-based lock with a single atomic `findOneAndUpdate` call.
- Add fencing tokens so stale holders are rejected by the resource they protect.
- Build an idempotent write path using a unique index on an idempotency key.
- Reclaim abandoned locks and tune lease duration against real workload latency.

## Context and Motivation

A common architectural moment: you have a scheduled job, a webhook consumer, or a nightly reconciliation routine, and you are running more than one replica of the service. Without coordination, three replicas start the same reconciliation run at 00:00, each one writes the same derived documents, and your downstream counters are triple-counted. The instinct is to bolt on Redis or ZooKeeper just for a mutex.

That instinct is expensive. It adds a second stateful dependency, a second failure mode, and a second backup story. MongoDB is already in the stack, already replicated, and already has durable single-document writes. A lock built out of one atomic document update is not a toy — it is how a large number of production systems actually coordinate: a document per lock name, a lease expiry field, and a compare-and-set update.

The second half of the problem is just as important. Even with a perfect lock, networks retry. A client sends a payment, the response is lost, the client retries, and the payment is applied twice. Idempotency keys solve that, and MongoDB's unique index gives you idempotency for free if you model it correctly.

## Core Content

### Single-Document Atomicity Is the Whole Foundation

MongoDB guarantees that a write to a single document is atomic: no reader ever observes a half-applied update to one document. A lock is a state machine that lives in exactly one document, so a compare-and-set update on that document is a complete lock operation. There is no window where the lock is "partially held."

This is different from multi-document transactions, which are heavier, require replica sets, and hold locks on the server for the duration. A distributed lock implemented with transactions acquires the lock and keeps a transaction open, which is precisely the wrong shape. Keep the lock document independent and the critical section outside any transaction.

### The Lease Model: Locks That Expire

A lock that never expires will eventually deadlock. If a worker crashes mid-section, holds the lock, and never releases it, every other worker starves forever. The fix is a lease: the lock document carries an `expiresAt` timestamp, and any holder whose lease has passed is considered gone.

A lease changes the lock from "who owns this" into "who owns this right now, and until when." That reframing drives the schema:

```text
lock document
  _id         string   // logical lock name, e.g. "reconciliation:2026-12-05"
  owner       string   // unique per process attempt, e.g. hostname + pid + uuid
  fence       number   // monotonically increasing token
  expiresAt   date     // lease deadline
  acquiredAt  date     // audit trail
```

The `_id` is the lock name. Making the lock name the primary key means the uniqueness constraint that prevents two holders is enforced by the storage engine itself, not by application logic.

### Atomic Acquisition with findOneAndUpdate

Acquisition is one query: match a document whose `_id` matches the lock name and that is either absent, expired, or already owned by this caller, then set the new owner and a fresh expiry. MongoDB's `findOneAndUpdate` with `upsert: true` does the whole thing in a single round trip.

The subtlety is the filter. In a read-then-write implementation, two callers can both read "expired" and both write their own owner, and the second wins silently while the first believes it holds the lock. The atomic version has no such window: the filter is evaluated and the update applied as one operation, so exactly one caller's filter can match.

### Fencing Tokens: Protecting Against a Paused Holder

Leases introduce a new hazard. Suppose worker A acquires the lock with a 30 second lease, then its process is frozen by a stop-the-world garbage collection pause, a container scheduler stall, or a network partition. The lease expires. Worker B acquires the lock and starts writing. Then worker A resumes, still believing it holds the lock, and writes over B's work.

The standard defense is a fencing token: every successful acquisition increments a counter stored on the lock document. The token is passed to the protected resource, and the resource rejects any write carrying a token lower than the highest it has seen. A stale holder's token is by definition lower, so its write is rejected even though it never learns it lost the lease.

MongoDB can host the resource side of this too: store the highest accepted fence alongside the shared document and include `fence: { $gt: highestSeen }` in the update filter. The rejection is then atomic with the write.

### Idempotent Writes with Unique Idempotency Keys

Distributed locks protect scheduled work. Idempotency keys protect request handling. The two are independent problems and both are required.

An idempotency key is a client-supplied string that identifies one logical operation. The server records the key before performing the side effect, in a document that is `_id`-indexed by the key itself. If the client retries, the insert fails with a duplicate key error, which means "this operation already started" — the server returns the stored result instead of repeating the side effect.

The critical ordering detail: reserve the key first, then do the work, then mark the record complete. If you perform the side effect first and record the key afterward, a crash in between leaves the operation applied but unrecorded, and the retry applies it again. Reserve-then-execute is the only ordering that survives a crash.

```text
idempotency document
  _id          string    // the client-supplied idempotency key
  state        string    // "in_progress" | "completed" | "failed"
  requestHash  string    // hash of the request body, to detect key reuse
  response     object    // cached result, returned on replay
  createdAt    date
  expiresAt    date      // for TTL cleanup of old keys
```

`requestHash` guards against a client reusing one key for two different payloads, which is a client bug that should be surfaced as a 409 rather than silently returning the first payload's result.

### Handling Contention, Retries, and Backoff

Locks fail for normal reasons: the lock is held, the lease has not expired yet, and the caller should wait. But uncontrolled retry turns contention into a thundering herd, and every retry is a database round trip.

Three rules keep contention civilised. First, use jittered exponential backoff, not a fixed sleep — synchronised retries from many workers recreate the stampede the lock was meant to prevent. Second, cap total wait time and fail the operation explicitly rather than queueing indefinitely; a job that cannot start within its scheduling window should skip to the next window, not pile up. Third, prefer non-blocking acquisition where the work is genuinely optional: reporting jobs, cache warming, and compaction tasks can simply skip a cycle.

### When You Do Not Need a Lock at All

A lock is the most expensive way to solve a coordination problem, and it is often avoidable.

If the requirement is "only one worker processes each item," you do not need a lock per item — you need an atomic claim. Add a `claimedBy` and `claimedAt` field to the work item and use `findOneAndUpdate` with `{ claimedBy: null }` in the filter. Workers claim distinct items instead of serialising on one lock, which scales with the number of workers rather than against it.

If the requirement is "these derived documents must be recomputed exactly once per hour," use an upsert keyed on a deterministic `_id` (for example `reconciliation:2026-12-05T00:00`). Two workers running the same upsert converge to the same document; the write is naturally idempotent, and no lock is required.

Reserve the lock for genuinely serialised, genuinely shared work: a singleton schema migration, a single-writer external API quota, a global sequence allocation.

## Code Examples

### Collections and Indexes

```javascript
import { MongoClient } from 'mongodb';

const client = new MongoClient(process.env.MONGODB_URI);
await client.connect();

const db = client.db('coordination');
const locks = db.collection('locks');
const idempotency = db.collection('idempotency_keys');
const wallets = db.collection('wallets');

// Lease expiry queries scan by expiresAt; the TTL index is a safety net only.
await locks.createIndex({ expiresAt: 1 });

// Old idempotency keys must be pruned, but never while a client may still retry.
await idempotency.createIndex({ expiresAt: 1 }, { expireAfterSeconds: 0 });

// One wallet document per account; the version field is the resource-side fence.
await wallets.createIndex({ owner: 1 });
```

The TTL monitor deletes expired lock documents roughly once a minute, not instantly. Never rely on TTL deletion for correctness — the `expiresAt` filter in the acquisition query is what enforces the lease. TTL is bookkeeping.

### Acquiring and Releasing a Lease-Based Lock

```javascript
import { randomUUID } from 'node:crypto';

/**
 * Attempt to acquire one lock for a fixed lease duration.
 * Returns { acquired: true, owner, fence } or { acquired: false, owner: null }.
 */
async function acquireLock(locks, name, leaseMs) {
  const owner = `${process.env.HOSTNAME}:${process.pid}:${randomUUID()}`;
  const now = new Date();

  const result = await locks.findOneAndUpdate(
    {
      _id: name,
      $or: [
        { expiresAt: { $lte: now } },
        { owner: owner },
      ],
    },
    {
      $set: { owner, expiresAt: new Date(now.getTime() + leaseMs), acquiredAt: now },
      $inc: { fence: 1 },
    },
    {
      upsert: true,
      returnDocument: 'after',
      writeConcern: { w: 'majority' },
    }
  );

  // With upsert, lost races surface as a duplicate-key error, not a null result.
  if (result) {
    return { acquired: true, owner, fence: result.fence };
  }
  return { acquired: false, owner: null };
}
```

Note the duplicate-key path: when two processes race on a lock name that does not exist yet, both attempt an upsert, and MongoDB rejects the second insert with error code 11000. Callers must treat 11000 as "not acquired" rather than an unexpected failure. The function above handles this by catching it at the call site:

```javascript
async function tryAcquire(locks, name, leaseMs) {
  try {
    return await acquireLock(locks, name, leaseMs);
  } catch (error) {
    if (error.code === 11000) return { acquired: false, owner: null };
    throw error;
  }
}
```

Release is a narrowly scoped delete that refuses to remove someone else's lease:

```javascript
async function releaseLock(locks, name, owner) {
  const result = await locks.deleteOne({ _id: name, owner });
  return result.deletedCount === 1;
}
```

If the release is skipped because the lease was already reclaimed, that is correct behaviour — the caller lost the lease, and deleting the current holder's document would be a bug.

### Extending a Lease Without Losing It

Long critical sections need renewal. Renewal is a compare-and-set on the owner, so it fails safely if the lock changed hands:

```javascript
async function renewLease(locks, name, owner, leaseMs) {
  const result = await locks.updateOne(
    { _id: name, owner },
    { $set: { expiresAt: new Date(Date.now() + leaseMs) } }
  );
  return result.matchedCount === 1;
}
```

Call `renewLease` on a timer at roughly one third of the lease duration. If it returns `false`, stop working immediately — another process owns the lock, and continuing is exactly the corruption fencing exists to catch.

### A Fenced Write Against the Protected Resource

```javascript
/**
 * Apply a balance mutation only if the caller's fence is newer than any
 * previously accepted fence. Rejects stale holders automatically.
 */
async function applyFencedDebit(wallets, accountId, amount, fence) {
  const result = await wallets.updateOne(
    { _id: accountId, lastFence: { $lt: fence } },
    {
      $inc: { balance: -amount },
      $max: { lastFence: fence },
      $set: { updatedAt: new Date() },
    }
  );

  if (result.matchedCount === 0) {
    const exists = await wallets.findOne({ _id: accountId }, { projection: { lastFence: 1 } });
    if (!exists) throw new Error(`account ${accountId} does not exist`);
    throw new Error(
      `stale fence ${fence} rejected; current fence is ${exists.lastFence}`
    );
  }
  return result.modifiedCount === 1;
}
```

Seed `lastFence: 0` when creating the wallet document, otherwise the `$lt` filter matches nothing and the first legitimate write is rejected.

### An Idempotent Payment Endpoint

```javascript
async function handlePayment({ idempotencyKey, accountId, amount, requestBody }) {
  const requestHash = sha256(JSON.stringify(requestBody));
  const now = new Date();

  // Step 1: reserve the key. Duplicate key means the operation already exists.
  try {
    await idempotency.insertOne({
      _id: idempotencyKey,
      state: 'in_progress',
      requestHash,
      createdAt: now,
      expiresAt: new Date(now.getTime() + 24 * 60 * 60 * 1000),
    });
  } catch (error) {
    if (error.code !== 11000) throw error;

    const existing = await idempotency.findOne({ _id: idempotencyKey });
    if (existing.requestHash !== requestHash) {
      return { status: 409, body: { error: 'idempotency key reused with a different payload' } };
    }
    if (existing.state === 'completed') {
      return { status: 200, body: existing.response };
    }
    return { status: 409, body: { error: 'request already in progress' } };
  }

  // Step 2: perform the side effect exactly once, guarded by a fence.
  const lock = await tryAcquire(locks, `wallet:${accountId}`, 10_000);
  if (!lock.acquired) {
    await idempotency.updateOne(
      { _id: idempotencyKey },
      { $set: { state: 'failed' }, $unset: { expiresAt: 1 } }
    );
    return { status: 503, body: { error: 'account busy, retry' } };
  }

  try {
    await applyFencedDebit(wallets, accountId, amount, lock.fence);

    // Step 3: record the result so a replay returns it instead of re-charging.
    const response = { accountId, amount, status: 'settled' };
    await idempotency.updateOne(
      { _id: idempotencyKey },
      { $set: { state: 'completed', response } }
    );
    return { status: 200, body: response };
  } finally {
    await releaseLock(locks, `wallet:${accountId}`, lock.owner);
  }
}
```

If the process dies between steps 2 and 3, the key stays `in_progress` and the retry is rejected with a 409. That is intentional: a human or a background reconciliation must decide whether the debit landed, rather than the server guessing. Guessing is how double charges happen.

### Reclaiming Abandoned Locks and Inspecting Contention

```javascript
// Force-release a lock whose holder is known to be gone (operator action).
await locks.deleteOne({ _id: 'reconciliation:2026-12-05', expiresAt: { $lte: new Date() } });

// How often do callers fail to acquire? High counts mean the lease is too short
// for the real critical-section latency.
const contention = await locks.aggregate([
  { $match: { acquiredAt: { $gte: new Date(Date.now() - 86_400_000) } } },
  { $group: { _id: '$owner', acquisitions: { $sum: 1 }, maxFence: { $max: '$fence' } } },
  { $sort: { maxFence: -1 } },
]).toArray();
```

## Key Insights

- Single-document atomicity is the only primitive needed: a lock is one document, and one compare-and-set update is a complete lock transaction. Reaching for multi-document transactions to build a lock inverts the cost model.
- The `_id` is the lock name. Enforcing uniqueness at the primary key means MongoDB, not application code, prevents two holders — and lost upsert races surface as error 11000, which callers must map to "not acquired."
- A lease without a fencing token is not safe. Stop-the-world pauses and network partitions routinely outlive short leases, and only a monotonically increasing fence lets the protected resource reject a holder that resumed after losing its lease.
- Reserve the idempotency key before the side effect, never after. A crash between the effect and the key write is unrecoverable-by-retry; a crash between the key write and the effect is detectable and reconcilable.
- Reach for a lock only for genuinely serialised work. Per-item atomic claims (`{ claimedBy: null }` in the filter) and deterministic `_id` upserts both scale across workers where a single mutex would serialise them.

## Next Steps

- Study the MongoDB transactions and concurrency control guide for the multi-document case where locks are the wrong tool.
- Review the bulk writes and data ingestion cheatsheet for ordered versus unordered write semantics that interact with retry logic.
- Explore change streams to replace polling-based coordination entirely when workers only need to react to new data.
- Practice the schema design guide to decide which coordination state belongs on the work document rather than in a separate lock collection.

## Conclusion

Coordination on MongoDB reduces to two primitives you already have: atomic single-document writes and unique indexes. A lease-based lock document, updated with one `findOneAndUpdate` that matches only expired or self-owned leases, gives you mutual exclusion that survives crashes. A monotonically increasing fence on that same document lets the protected resource reject stale holders, closing the window that leases alone leave open. And a unique idempotency key, reserved before the side effect and completed after it, turns retries from a double-write hazard into a cached response.

Before adding either mechanism, ask whether the work needs serialisation at all. Atomic per-item claims and deterministic upserts handle most "only once" requirements without a lock, and they scale with your worker count instead of against it.
