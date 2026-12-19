---
title: "MongoDB Data Retention and Archival Guide"
description: "A production guide to MongoDB data lifecycle management: retention policies, TTL index mechanics and limits, archive-before-delete pipelines, legal holds, cold storage offloading, and verifiable deletion evidence."
category: "database"
technology: "mongodb"
difficulty: "advanced"
type: "guide"
locale: "en"
---

# MongoDB Data Retention and Archival Guide

## Introduction

Every MongoDB deployment accumulates data that no longer serves the application but still costs something: storage, backup windows, working set memory, index maintenance, and — most importantly — regulatory exposure. "We delete old data eventually" is not a retention policy. A retention policy states which collections are subject to which rule, how long each class of data lives, what happens to it at the boundary (delete or archive-then-delete), and how you prove the action happened.

This guide covers the three layers that make retention work in production. The **policy layer** maps collections to retention periods and legal obligations. The **mechanism layer** combines TTL indexes for automatic expiry, scheduled archive jobs for data that must survive deletion, and cold storage options when the archive should leave the cluster entirely. The **evidence layer** records what was deleted, when, and in what quantity — the artifact an auditor or a data-protection request will ask for.

The content targets teams running replica sets or Atlas clusters that already use MongoDB in production and now need defensible lifecycle management. It goes past the basic TTL tutorial: TTL threads are single-threaded background tasks with soft timing guarantees and a per-pass deletion budget, partial filters restrict which documents expire, and archive jobs must be idempotent and resumable. Each of those properties changes how you design the policy.

## Best Practices

### 1. Derive Retention from a Data Classification Matrix

Retention is a property of the data class, not of a collection name chosen by a developer. Write the matrix before writing any index: collection, data class (audit log, order record, session cache, telemetry), legal or business driver, retention period, archive requirement, and legal-hold applicability. If a collection has no identifiable data class, flag it for review instead of inventing a number. A written matrix turns later questions — "can we lower sessions to 7 days?" — into a lookup instead of a debate.

Keep the matrix in version control next to the application that owns the collection. When the retention period changes, the matrix change and the code change ship in the same review, because a policy number in an infrastructure script that nobody connects to a business owner is how untracked deletions happen.

### 2. Make `expireAt` the Single Expiry Field

Fixed-TTL indexes (`expireAfterSeconds` on `createdAt`) force one retention period per collection, and changing the period silently reclassifies every historical document. An explicit `expireAt` date field decouples the deletion time from the creation time: the application computes it from the policy at write time, and the TTL index simply expires documents when `expireAt` passes. You get per-document retention (short-lived guest sessions next to 90-day customer sessions), zero-code policy changes for new documents, and a straightforward path to archival because you already know which documents are due.

Model legal holds in the same field. A document on hold gets `expireAt: null`, and MongoDB's TTL thread skips any document whose indexed field is missing or not a BSON date. Releasing the hold recomputes `expireAt` from the retention matrix. The hold is then visible in the data itself, not hidden in a job's exclusion list.

### 3. Treat TTL as Background Cleanup, Not a Scheduler

The TTL monitor is a single background thread on the primary that wakes every 60 seconds and deletes expired documents from one index at a time. For each index it deletes until it has removed 50,000 documents, spent one second, or exhausted candidates; a short pause ends the sub-pass and the thread moves on. That design is efficient, but it means three things for your system:

- Deletion is **soft on time**. Documents can outlive their `expireAt` by seconds, minutes, or hours under load. Never build a compliance or billing process that assumes the data is gone at the exact expiry timestamp; read with `expireAt` filters in the interval and rely on the TTL thread for reclamation.
- Deletion is **foreground I/O**. TTL deletes replicate and generate oplog entries like normal deletes. A large backlog — for example after backfilling `expireAt` on millions of documents — is a write burst. Release backlogs gradually or use an archive job whose batch size you control.
- Deletion happens **on the primary** only. Secondaries apply replicated deletes, so a secondary read can briefly see an expired document.

### 4. Design TTL Indexes Around Their Limits

A TTL index is a single-field index on a date field (or an array of dates). Compound indexes cannot carry the TTL option, and a collection can have one TTL index per indexed key — so you cannot have two competing TTL clocks on the same field. Partial TTL indexes let you scope expiry with a `partialFilterExpression`; the filter is fixed at creation and cannot be modified later, so get it right before building the index.

Because `expireAt` is written explicitly, `expireAfterSeconds: 0` is the normal setting: the document expires exactly when its `expireAt` date is reached. Keep the filter simple and explicit. Partial filters do not support `$ne`, so "not on legal hold" must be expressed as an equality on a field that is always written, such as `{ legalHold: false }`, never as `{ legalHold: { $ne: true } }`. A document missing `legalHold` will not match the filter and therefore never expires — a silent data leak that only shows up during an audit.

### 5. Archive Before You Delete

Some data classes must be deleted from the hot cluster and retained elsewhere: closed orders that a regulator can request for seven years, invoices, completed audit trails. For those, deletion is the second half of an archive job. The job must be **archive-first and idempotent**: write the documents to the archive collection or object store keyed by `_id` with upserts, verify the write count against the batch, then delete by `_id` list. If the process dies between archive and delete, re-running it is harmless because the archive upsert replaces rather than duplicates, and the delete removes only what the job has confirmed archived.

Never delete by a broad range query without recording the exact batch. The ledger entry — job name, collection, count, timestamp, and batch identifiers or checksum — is what lets you answer "did we delete the Q1 audit records?" with evidence and not a guess. Two rules follow: the job acquires a lock document so two instances cannot race, and it only deletes documents whose `expireAt` is older than a grace window, which leaves room for a human to cancel a policy change that was about to go wrong.

### 6. Partition Large Time-Based Collections

For high-volume time-series-like data (events, telemetry, logs stored in MongoDB), TTL deletes leave fragmented pages and a long free-list tail; the cluster's disk usage often does not drop after deletion because WiredTiger reuses space. If the retention period lines up with calendar boundaries, store each month or week in its own collection (`events_2026_03`) and drop the whole collection when it expires. A collection drop is near-instant, reclaims files, and avoids delete replication traffic.

The cost is query complexity: reads either fan out across the live collections or go through a view built with `$unionWith`, and the collection list becomes dynamic. Use partitioning when deletion volume is heavy and queries are naturally time-scoped; keep a single collection with a TTL index when the collection is smaller or when cross-period queries dominate. Do not mix both mechanisms on the same collection without a clear rule for which one owns expiry.

### 7. Encode Legal Holds and Erasure Requests in the Data Model

A legal hold is not a cron job exclusion; it is a state on the record. Store `legalHold: true` and `holdCaseId` on held documents, set `expireAt: null`, and make the partial TTL index skip them through `{ legalHold: false }`. Both the application and the archive job check the same fields, so the hold follows the data wherever it goes.

The opposite operation — a data-subject erasure request — must reach every copy: the live collection, the archive collection, any object-store archive export, and eventually the backup that would restore it. Define the erasure runbook before the first request arrives: locate by indexed subject identifier, delete in live and archive stores, record the completion in the ledger, and note the backup expiry date after which no copy remains. Deleting only from the live collection and calling it done is the most common compliance failure in this area.

### 8. Monitor the TTL Monitor Itself

A TTL index that is present but not deleting looks identical to a working one until the disk fills. `db.serverStatus()` exposes `metrics.ttl.deletedDocuments`, `metrics.ttl.passes`, and `metrics.ttl.subPasses`. A healthy deployment shows `passes` climbing by roughly one per minute; a flat `passes` counter while `ttlMonitorEnabled` is true means the thread is blocked or the process is not the primary. Alert on both: stalled passes, and the gap between the number of documents past `expireAt` (a cheap indexed count) and zero.

Pair the alerts with capacity signals. Watch collection storage size over time and the count of overdue documents. If the overdue count grows monotonically while `deletedDocuments` barely moves, the TTL thread is starved by workload or a large delete is still working through a backlog.

### 9. Keep Deletion Evidence

Regulators, security reviews, and customers ask for proof, not policy documents. Keep an append-only ledger collection (or audit sink outside the cluster) that records each expiry or archive event: job or mechanism, namespace, count, timestamp, and the policy version that authorized it. Purge the ledger on a longer schedule than the data it describes, and exclude it from the automatic expiry it records.

Evidence also covers the negative case: a verification query that counts documents past their `expireAt` and not on hold, run daily, showing zero. Store its result next to the ledger. That turns "the TTL index exists, so data is deleted" into "we checked, and here is the count."

## Implementation Steps

### Step 1: Inventory Current Growth and Expiry Configuration

Start by collecting the facts: every collection, its document count, storage size, and whether it has a TTL index. Run this from `mongosh` against the primary and save the output as the baseline checklist.

```javascript
// Inventory collections, storage, and existing TTL indexes across every database
const report = [];
db.getMongo().getDBNames().forEach((dbName) => {
  if (["admin", "local", "config"].includes(dbName)) return;
  const target = db.getSiblingDB(dbName);
  target.getCollectionInfos({ type: "collection" }).forEach((info) => {
    const coll = target.getCollection(info.name);
    const stats = coll.stats();
    const ttlIndexes = coll.getIndexes().filter(
      (ix) => ix.expireAfterSeconds !== undefined
    );
    report.push({
      namespace: `${dbName}.${info.name}`,
      documents: stats.count,
      storageMB: Number((stats.storageSize / (1024 * 1024)).toFixed(1)),
      ttlIndexes: ttlIndexes.map((ix) => ix.name)
    });
  });
});
printjson(report);
```

Read the report against the retention matrix. Collections with growing counts and no TTL index are candidates; TTL indexes whose `expireAfterSeconds` disagrees with the documented policy are misconfigurations; collections with neither policy nor owner need a decision before any code changes.

### Step 2: Define the Retention Matrix as Data

Encode the policy in a single file the application, the archive job, and the infrastructure scripts all read. Keep it small and explicit so a reviewer can compare it to the business requirements.

```json
{
  "policyVersion": "2026-12",
  "collections": {
    "orders": { "retentionDays": 2557, "archive": true, "legalHold": true },
    "auditEvents": { "retentionDays": 365, "archive": true, "legalHold": true },
    "cartSnapshots": { "retentionDays": 30, "archive": false, "legalHold": false },
    "sessions": { "retentionDays": 7, "archive": false, "legalHold": false }
  }
}
```

The `archive` flag determines whether expiry means archive-then-delete or plain delete. The `legalHold` flag determines whether the collection carries the hold fields and the partial TTL filter. Everything else is a mechanical consequence.

### Step 3: Stamp `expireAt` on Write

Compute `expireAt` at insert time from the policy table, and make the helper the only place that writes the field so the logic cannot drift.

```javascript
const RETENTION_MS = {
  orders: 2557 * 24 * 60 * 60 * 1000,
  auditEvents: 365 * 24 * 60 * 60 * 1000,
  cartSnapshots: 30 * 24 * 60 * 60 * 1000,
  sessions: 7 * 24 * 60 * 60 * 1000
};

function withExpiry(collectionName, doc, now = new Date()) {
  const retentionMs = RETENTION_MS[collectionName];
  if (!retentionMs) {
    throw new Error(`No retention policy configured for ${collectionName}`);
  }
  const legalHold = doc.legalHold === true;
  return {
    ...doc,
    legalHold,
    expireAt: legalHold ? null : new Date(now.getTime() + retentionMs)
  };
}

// Usage inside a repository layer
const sessionDoc = withExpiry("sessions", {
  userId,
  tokenHash,
  createdAt: new Date()
});
await db.collection("sessions").insertOne(sessionDoc);
```

When the policy changes for existing documents, backfill in batches rather than rewriting the collection at once. Read the new period from the same matrix, update only documents whose current `expireAt` differs, and log the count.

```javascript
async function backfillExpiry(db, collectionName, retentionMs) {
  const coll = db.collection(collectionName);
  const cursor = coll.find(
    { legalHold: false },
    { projection: { _id: 1, createdAt: 1, expireAt: 1 } }
  );
  let updated = 0;
  let ops = [];
  for await (const doc of cursor) {
    const expected = new Date(doc.createdAt.getTime() + retentionMs);
    if (doc.expireAt && doc.expireAt.getTime() === expected.getTime()) continue;
    ops.push({
      updateOne: {
        filter: { _id: doc._id },
        update: { $set: { expireAt: expected } }
      }
    });
    if (ops.length === 500) {
      await coll.bulkWrite(ops, { ordered: false });
      updated += ops.length;
      ops = [];
    }
  }
  if (ops.length > 0) {
    await coll.bulkWrite(ops, { ordered: false });
    updated += ops.length;
  }
  return updated;
}
```

### Step 4: Create Partial TTL Indexes

Create the TTL index with `expireAfterSeconds: 0` on `expireAt`, scoped by the partial filter where holds are possible. Build the index before you backfill `expireAt`, so expiry never runs without its guard, and remember that the filter must be a supported expression such as equality on an always-written boolean.

```javascript
// Collections with legal holds: only non-held documents may expire
db.auditEvents.createIndex(
  { expireAt: 1 },
  {
    name: "ttl_expireAt",
    expireAfterSeconds: 0,
    partialFilterExpression: { legalHold: false }
  }
);

// Collections without holds: every document with a date expireAt is eligible
db.sessions.createIndex(
  { expireAt: 1 },
  { name: "ttl_expireAt", expireAfterSeconds: 0 }
);
```

Adjusting the period for new and existing documents does not require touching the index — the application computes `expireAt`. If you ever need to change `expireAfterSeconds` itself, use `collMod`; `createIndex` will refuse to change the option on an existing index, and dropping and recreating a TTL index momentarily disables expiry and can trigger an immediate deletion burst when it returns.

```javascript
db.runCommand({
  collMod: "auditEvents",
  index: { keyPattern: { expireAt: 1 }, expireAfterSeconds: 0 }
});
```

### Step 5: Build the Archive-Before-Delete Job

For collections flagged `archive: true`, the job reads due documents in `expireAt` order, upserts them into an archive collection keyed by `_id`, writes a ledger entry, and deletes exactly the archived ids. Batches are bounded by size; a lock document prevents overlapping runs.

```javascript
const { MongoClient } = require("mongodb");

async function archiveAndDelete(db, { source, archive, ledger, batchSize = 1000, graceMs = 60 * 60 * 1000 }) {
  const lock = db.collection("retentionLocks");
  const lockId = `archive:${source}`;
  const now = new Date();

  try {
    await lock.insertOne({
      _id: lockId,
      acquiredAt: now,
      expiresAt: new Date(now.getTime() + 30 * 60 * 1000)
    });
  } catch (err) {
    if (err.code !== 11000) throw err;
    // A lock document exists; take it over only if the previous run's lease expired
    const takeover = await lock.updateOne(
      { _id: lockId, expiresAt: { $lt: now } },
      { $set: { acquiredAt: now, expiresAt: new Date(now.getTime() + 30 * 60 * 1000) } }
    );
    if (takeover.matchedCount === 0) return { skipped: "lock-held" };
  }

  const sourceColl = db.collection(source);
  const archiveColl = db.collection(archive);
  const ledgerColl = db.collection(ledger);
  const cutoff = new Date(now.getTime() - graceMs);
  const cursor = sourceColl
    .find({ expireAt: { $type: "date", $lte: cutoff }, legalHold: { $ne: true } })
    .sort({ expireAt: 1 })
    .batchSize(batchSize);

  let totalArchived = 0;
  let totalDeleted = 0;
  let batch = [];

  async function flush() {
    if (batch.length === 0) return;
    const ids = batch.map((doc) => doc._id);
    const result = await archiveColl.bulkWrite(
      batch.map((doc) => ({
        replaceOne: { filter: { _id: doc._id }, replacement: doc, upsert: true }
      })),
      { ordered: true }
    );
    await ledgerColl.insertOne({
      job: "archive-and-delete",
      source,
      batchSize: batch.length,
      matched: result.matchedCount,
      upserted: result.upsertedCount,
      ranAt: new Date()
    });
    const deleted = await sourceColl.deleteMany({ _id: { $in: ids } });
    totalArchived += batch.length;
    totalDeleted += deleted.deletedCount;
    batch = [];
  }

  for await (const doc of cursor) {
    batch.push(doc);
    if (batch.length >= batchSize) await flush();
  }
  await flush();

  await lock.updateOne(
    { _id: lockId },
    { $set: { expiresAt: new Date() } }
  );
  return { archived: totalArchived, deleted: totalDeleted };
}
```

Schedule the job (for example every 15 minutes from a worker) and monitor the ledger, not the script's stdout. If a run crashes after the archive upsert but before the delete, the next run re-archives the same documents (harmless upsert) and deletes them; if it crashes before the archive write, nothing was deleted. That ordering is the invariant to preserve in any rewrite.

### Step 6: Offload Cold Data Beyond the Cluster

When the archive still lives in the same cluster, retention only moves data between collections. Two options push it out:

- **Atlas Online Archive** (Atlas-only) migrates documents out of a collection into managed object storage on a schedule you define by a date field, and keeps them queryable through Data Federation. Use it for large historical collections where occasional query access is still needed, and keep the live collection bounded to the active window.
- **Object-store export** works anywhere. Export the due range with `mongodump` to a compressed archive, verify its checksum, record a manifest, and only then let the delete job remove the range from MongoDB. A monthly export of the previous month keeps exports aligned with billing cycles and makes verification trivial.

```bash
#!/usr/bin/env bash
set -euo pipefail

MONTH="2026-01"
OUT_DIR="/mnt/archive/orders/${MONTH}"
mkdir -p "${OUT_DIR}"

# Export only the documents past their expiry date, past grace, outside legal hold
cat > "${OUT_DIR}/query.json" <<EOF
{ "expireAt": { "$lt": { "$date": "2026-02-01T00:00:00Z" } }, "legalHold": false }
EOF

mongodump --uri="${ARCHIVE_URI}" \
  --collection=orders \
  --queryFile="${OUT_DIR}/query.json" \
  --gzip \
  --archive="${OUT_DIR}/orders.archive.gz"

sha256sum "${OUT_DIR}/orders.archive.gz" > "${OUT_DIR}/orders.sha256"
aws s3 cp "${OUT_DIR}/orders.archive.gz" \
  "s3://retention-archive/orders/${MONTH}/orders.archive.gz" \
  --sse aws:kms
aws s3 cp "${OUT_DIR}/orders.sha256" \
  "s3://retention-archive/orders/${MONTH}/orders.sha256"
```

Record the manifest (object key, checksum, document count from the export) in the ledger, then run a delete job restricted to the exported range. Verification is a restore of one sample month in a staging environment on a schedule, not just a checksum.

### Step 7: Set Up Expiry Monitoring and Alerts

The TTL thread's counters tell you whether reclamation is happening. Collect them on every scrape and alert on the derived conditions.

```javascript
// TTL thread counters on the primary
const ttl = db.serverStatus().metrics.ttl;
printjson({
  deletedDocuments: ttl.deletedDocuments,
  passes: ttl.passes,
  subPasses: ttl.subPasses
});

// Confirm the monitor is enabled and how long it sleeps between passes
printjson(db.adminCommand({ getParameter: 1, ttlMonitorEnabled: 1 }));
printjson(db.adminCommand({ getParameter: 1, ttlMonitorSleepSecs: 1 }));
```

Alert on three signals: `passes` not increasing over a 5-minute window (thread stalled or node is not primary), the overdue-document count (a query on the indexed `expireAt` field) growing beyond the grace window, and collection storage growth that does not respond to expiry. For the archive pipeline, alert on ledger gaps — no `archive-and-delete` entry in the expected interval — and on lock documents that stay held longer than one run.

```javascript
// Daily verification: how many documents are overdue beyond the 24h grace window?
const overdue = db.auditEvents.countDocuments({
  expireAt: { $type: "date", $lt: new Date(Date.now() - 24 * 60 * 60 * 1000) },
  legalHold: false
});
print(`Overdue audit events after 24h grace: ${overdue}`);
```

### Step 8: Prove Deletion and Handle Erasure Requests

For each collection in the matrix, run the verification count daily and write the result to the ledger collection. A zero is the evidence; a non-zero is an incident. When a data-subject erasure request arrives, handle every copy explicitly and record each step:

- Delete from the live collection by the indexed subject identifier.
- Delete from the archive collection by the same identifier.
- Find and delete the subject's records in object-store exports (query by identifier, produce a new export version, record both manifests).
- Note the backup expiry date — backups age out on their own schedule, and the ledger entry should state the date after which no copy exists.

The verification query for the live collection usually looks like a count over the subject field; make sure that field is indexed so an erasure run is not a collection scan.

### Step 9: Roll Out Policy Changes Without Data Loss

Changing a retention period is a data operation, not a config edit. Widen first: extend the period and backfill `expireAt` for existing documents before anything else, so no document expires that the new policy intends to keep. Narrow only after the archive path for the affected range is verified: backfill the shorter `expireAt`, confirm that the archive job runs and that its ledger shows the expected count, and only then let the TTL index or job delete.

For any change, order the operations as: policy file, backfill script (dry-run count first), archive job run for the affected range, then verification query. Keep the previous policy version in the ledger so a future reviewer can reconstruct which rule authorized which deletion. Never drop and recreate a TTL index as a shortcut for a period change — dropping disables expiry while the index is absent, and recreating it immediately processes the entire backlog in one burst.
