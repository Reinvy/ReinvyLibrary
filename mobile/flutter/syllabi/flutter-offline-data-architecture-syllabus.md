---
title: "Flutter Offline Data and Sync Architecture Syllabus"
description: "An advanced curriculum for building local-first Flutter applications — storage engine selection, Drift and SQLite internals, schema migrations, encrypted storage, sync engines, conflict resolution, background syncing, and sync reliability testing."
category: "mobile"
technology: "flutter"
difficulty: "advanced"
type: "syllabus"
locale: "en"
---

# Flutter Offline Data and Sync Architecture Syllabus

## Overview

This syllabus trains Flutter engineers to build local-first applications where the on-device database is the source of truth and the network is an unreliable peer. Rather than treating persistence as a cache bolted onto API calls, the curriculum treats it as an architecture: storage engine selection, type-safe SQL with Drift, schema evolution on devices you cannot reach, encryption of data at rest, outbox-based sync engines, deterministic conflict resolution, background execution under OS constraints, and the test and telemetry practices that keep a sync engine trustworthy. Every module couples a design decision with the failure mode it prevents, so learners can reason about data loss, duplicate writes, and silent divergence in production.

## Curriculum

### Module 1: Storage Engine Landscape and Selection
- **Storage Taxonomy**: Key-value stores (`shared_preferences`, Hive), relational engines (sqflite, Drift), object databases (Isar, ObjectBox), and plain files — what each is optimized for and where each degrades.
- **Query and Scale Requirements**: Estimating row counts, query patterns, and aggregation needs before choosing an engine, and recognizing when a key-value store is no longer enough.
- **Platform Storage Locations**: Application documents, support, cache, and temporary directories through `path_provider`, plus Android backup rules and iOS iCloud backup exclusions.
- **Decision Matrix**: Comparing engines on type safety, migration support, encryption, reactive queries, binary size, and maintenance risk.

### Module 2: Drift and SQLite Foundations
- **Tables and Schemas**: Declaring Dart tables, column types and type converters, generated data classes, and composite primary keys.
- **Queries and DAOs**: Type-safe select, insert, update, and delete operations, custom SQL escape hatches, joins, and organizing access behind DAO classes.
- **Reactive Streams**: Watching queries, stream granularity, and avoiding unnecessary widget rebuilds when a watch emits.
- **Transactions and Batches**: Atomic multi-table writes, batch inserts, and isolated transactions that keep sync bookkeeping consistent with domain data.

### Module 3: Schema Evolution and Migrations
- **Versioned Migrations**: `MigrationStrategy` with `onCreate` and `onUpgrade`, and step-by-step `from`/`to` migration steps instead of a single jump.
- **Schema Snapshots and Tests**: Capturing schema dumps per version, writing migration tests that upgrade from every prior version, and asserting data preservation.
- **Backfills and Transformations**: Migrating rows in bounded batches, deriving new columns, and handling a failure mid-migration without corrupting device state.
- **Forward-Only Recovery**: Add-column-then-copy patterns, safe defaults for old rows, and a recovery path when an upgrade fails on a user's device.

### Module 4: Query Performance, Indexing, and Search
- **Query Planning**: Reading `EXPLAIN QUERY PLAN` output, spotting full table scans, and adding covering indexes where they pay off.
- **Indexing Strategy**: Single-column, composite, and partial indexes, the write cost of each index, and column ordering for range queries.
- **Full-Text Search**: FTS5 virtual tables, tokenizers, ranking with `bm25`, snippet highlighting, and trigger-driven index synchronization.
- **Large Data Volumes**: Keyset pagination, chunked reads, `PRAGMA` tuning such as WAL mode and cache size, and profiling with the DevTools database inspector.

### Module 5: Encryption, Privacy, and the Data Lifecycle
- **Encrypted Databases**: SQLCipher with Drift and sqflite, key derivation, and why the database key must never live next to the database file.
- **Key Management**: Platform keystore and keychain access through `flutter_secure_storage`, biometric-gated keys, and key rotation procedures.
- **Field-Level Protection**: Encrypting sensitive columns, tokenizing identifiers, and redacting personal data from logs and crash reports.
- **Retention and Deletion**: User-initiated export and deletion, per-account purge, cache expiry, and regulatory expectations for local storage.

### Module 6: Local-First Architecture and Reactive UI
- **Layering the Data Stack**: Domain repositories over DAOs, the local database as the single source of truth, and remote APIs treated as sync peers rather than the render path.
- **Optimistic Updates**: Writing locally first, marking rows as pending, and reconciling when the server acknowledges or rejects the change.
- **State Propagation**: Exposing watched queries through Riverpod providers or `StreamBuilder`, and handling loading, empty, and stale states without flicker.
- **Failure Surfaces**: Showing offline mode, retry state, and sync errors without blocking user interaction.

### Module 7: Sync Engine Design
- **Outbox Pattern**: An append-only outbox table storing operation type, entity id, payload, dependency order, and attempt counters.
- **Change Tracking and Cursors**: Server-issued sequence numbers or updated-at cursors for delta pulls, tombstones for deletes, and consistent snapshot boundaries.
- **Push and Pull Cycles**: Ordering, batching, and dependency handling across queued operations, plus idempotency keys so a retry is never a duplicate.
- **Idempotency and Ordering**: Client-generated identifiers (UUID v7 or ULID), conflict-safe upserts, and a dead-letter queue for operations that can never succeed.

### Module 8: Conflict Resolution and Convergent Data
- **Conflict Detection**: Detecting divergent writes with version vectors, per-field timestamps, or server revision checks.
- **Merge Strategies**: Last-write-wins, field-level merge, server-authoritative resolution, and user-prompted manual merging.
- **CRDT Foundations**: Counters, sets, and sequence CRDTs, their metadata overhead, and when a CRDT is worth the complexity.
- **Audit and Recovery**: Keeping a local change log, exposing sync history in the UI, and reconstructing state when a merge goes wrong.

### Module 9: Background Sync, Connectivity, and Battery
- **Connectivity Awareness**: Reacting to network changes with `connectivity_plus`, distinguishing "has a network interface" from "has working internet", and pausing on metered connections.
- **Background Execution**: `workmanager` on Android and `BGTaskScheduler` on iOS, execution windows, OS-imposed limits, and which work is actually permitted to run.
- **Retry Policies**: Exponential backoff with jitter, honoring retry-after headers, circuit breaking after repeated failures, and persisting retry schedules across app restarts.
- **Resumable Transfers**: Chunked uploads with resumable offsets, persisted progress, and cancellation of superseded operations.

### Module 10: Blobs, Media, and Cache Management
- **Binary Storage**: Keeping large files out of SQLite, content-addressed file stores, and integrity checks on read.
- **Media Pipeline**: Downscaling and compressing images before upload, generating thumbnails for lists, and lazy loading from disk.
- **Upload Queues**: Tracking blob references from the outbox, cleaning up orphaned files, and recovering from partial uploads.
- **Eviction and Quotas**: LRU eviction, disk space budgeting, detecting low-storage conditions, and clearing caches without discarding unsynced data.

### Module 11: Multi-Account, Multi-Device, and Sync Identity
- **Account Isolation**: Per-user database files or scoped tables, switching accounts without leaking data, and wiping on logout.
- **Device Registration**: Identifying devices, managing sync sessions, and revoking a lost device's access to synced data.
- **Cross-Device Convergence**: Handling the same record edited offline on two devices, and choosing conflict policies per entity type.
- **End-to-End Encryption**: Encrypting sync payloads on the client, key backup and recovery, and the trade-offs for server-side search and merging.

### Module 12: Testing, Observability, and Data Integrity
- **Database Tests**: In-memory Drift databases for DAO and repository tests, fixtures, and injected clocks for deterministic timestamps.
- **Migration Test Suite**: Automated upgrade tests from every released schema version, seeded with production-like data.
- **Sync Simulation**: A fake server that drops responses, reorders operations, and duplicates deliveries, driven by repeatable scenarios.
- **Production Telemetry**: Metrics for sync latency, queue depth, failure rate, and conflict frequency, plus integrity checks on row counts and checksums.

## Final Project

Learners build an offline-first Flutter application that stays correct before, during, and after connectivity loss. Recommended project scope:

- **Local Data Layer**: A Drift schema with at least four related tables, an FTS5 index, an encrypted database, and a tested migration path from a seeded older schema version.
- **Sync Engine**: Outbox-based push and pull with client-generated identifiers, cursor-based delta pulls, retry with backoff, and a dead-letter queue for failed operations.
- **Conflict Handling**: A documented conflict policy per entity, at least one field-level merge case, and a sync history the user can inspect.
- **Background and Offline UX**: Scheduled background sync, queued media uploads with a blob cache, and UI states that clearly distinguish pending, synced, and failed changes.
- **Test Suite**: DAO unit tests, migration tests, and a deterministic sync simulation covering offline edits, duplicate deliveries, and conflicting writes.

## Assessment Criteria

- **Assignments**: 40% — weekly exercises covering storage selection rationale, Drift schema design, migration tests, query plan analysis, sync engine milestones, and a conflict resolution matrix.
- **Final Project**: 60% — evaluated on data integrity after forced crashes mid-sync, convergence after concurrent offline edits, migration correctness, sync latency and queue depth under simulated flaky networks, encryption coverage, and the depth of tests and documentation.

## References

- **Flutter Documentation**: [https://docs.flutter.dev](https://docs.flutter.dev) — platform storage, background execution, and platform channel guidance.
- **Drift**: [https://drift.simonbinder.eu](https://drift.simonbinder.eu) — tables, migrations, reactive queries, and testing.
- **SQLite**: [https://sqlite.org/docs.html](https://sqlite.org/docs.html) — FTS5, WAL mode, query planning, and pragma reference.
- **SQLCipher**: [https://www.zetetic.net/sqlcipher](https://www.zetetic.net/sqlcipher) — encrypted SQLite configuration and key handling.
- **Local-First Software**: Kleppmann, Wiggins, van Hardenberg, and McGranaghan — "Local-first software: you own your data, in spite of the cloud" (2019).
- **CRDTs**: Shapiro, Preguiça, Baquero, and Zawirski — "Conflict-free Replicated Data Types" (2011).
- **Ecosystem Packages**: `connectivity_plus`, `workmanager`, `flutter_secure_storage`, `path_provider`, and `sqlite3_flutter_libs` on pub.dev.
