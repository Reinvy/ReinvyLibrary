---
title: "Go Storage Engine Engineering Syllabus"
description: "A comprehensive 12-week advanced curriculum for Go engineers who want to build database storage engines from first principles — page formats and buffer pools, B-tree and LSM-tree indexing, write-ahead logging and crash recovery, MVCC and transaction isolation, compaction and space amplification control, durability semantics, and correctness testing with fault injection and model checking."
category: "backend"
technology: "golang"
difficulty: "advanced"
type: "syllabus"
locale: "en"
---

# Go Storage Engine Engineering Syllabus

## Overview

This 12-week advanced syllabus is written for Go engineers who already build services and now want to understand — by building one — what sits underneath a database: the component that turns `Put` and `Get` into bytes on a page, a page into a file, a file into a crash-consistent structure, and concurrent readers and writers into a correct sequence of committed states. The course is deliberately low-level. Everything is implemented in Go, on top of the standard library, with no dependency on an existing embedded database, because the point of the exercise is to make the decisions that a query planner, a page cache, or a log manager would otherwise hide from you.

The curriculum follows the construction order of a real storage engine. Learners begin with the cost model — sequential versus random I/O, page granularity, why `fsync` is the unit of durability, and what an SSD actually penalizes — then build a page-oriented buffer pool, a B-tree over those pages, a write-ahead log with an ARIES-style recovery pass, an MVCC layer on top of both, and finally an LSM-tree engine with a compaction scheduler so the two major families of storage architecture can be compared with hands-on evidence rather than folklore. Later modules cover the parts that separate a school project from an engine you could ship: secondary indexes and catalog evolution, a lock manager with deadlock detection, durability under real filesystem semantics, and verification that a crash at any point leaves a recoverable state.

By the end of the course, learners will be able to design an on-disk format with a documented stability contract, implement and reason about B-tree and LSM-tree structures, prove to themselves — with fault injection and property-based tests — that recovery is correct, choose between storage architectures with a defensible cost model, and explain the latency, throughput, and space-amplification trade-offs of their design in terms a database user would recognize.

## Curriculum

### Module 1: Storage Engine Foundations and the Cost Model (Week 1)

- **What a storage engine actually is**
  - Separation of concerns: access methods, buffer management, logging, and transactions
  - Row store versus column store, in-place update versus log-structured
  - The embedded engine contract: `Put`, `Get`, `Delete`, `Scan`, `Commit`
  - Where the engine ends and the SQL layer, planner, and cache begin
- **The hardware cost model**
  - Sequential versus random reads on HDD and SSD, and the numbers that matter
  - Page granularity: why 4 KiB or 8 KiB is the unit of everything
  - `fsync` as the atomic durability boundary, and the cost of one call
  - Write amplification, read amplification, and space amplification as the three budgets
  - Fsync coalescing, group commit, and why batching changes the whole design
- **Anatomy of the engines we will build**
  - A page-oriented B-tree engine (inspired by classic in-place-update designs)
  - A log-structured merge engine (memtable, SSTables, compaction)
  - An append-only log as the simplest correct durable structure
  - Which design wins under which workload, and how to measure it
- **Setting up the lab and the discipline of a format contract**
  - Repository layout: `pager`, `wal`, `btree`, `lsm`, `txn`, `internal/...`
  - Declaring the on-disk format version and what is allowed to change
  - Golden-file tests for binary formats and a rule: never change the format silently

### Module 2: Page Formats, Slotted Pages, and the Buffer Pool (Week 2)

- **Designing a page format**
  - Page header fields: page id, type, version, LSN, checksum, free space pointer
  - Slotted pages: header slot array growing from the front, records from the back
  - Variable-length records, null bitmaps, and record overflow to a secondary page
  - Free space fragmentation and when to compact a page in place
- **Encoding primitives and endianness**
  - Little-endian vs `encoding/binary`, varints, and fixed-width integers
  - Checksums: CRC32C versus xxHash and the cost of verifying every read
  - Zero-copy reading with `[]byte` slices, and the aliasing rule that follows
  - A small serialization layer with no reflection on the hot path
- **The buffer pool**
  - Frames, page table, and pin counts — the three-part contract
  - Reading a page: lookup, I/O if absent, pin, hand out a view
  - Eviction policy: LRU, clock, and the scan-resistance problem of naive LRU
  - Dirty pages, write-back, and LSN-gated flushing
  - Concurrency: per-frame latches, page-table latching, and avoiding lock order inversions
  - Memory accounting: a page cache that respects a byte budget instead of growing until OOM
- **Lab: a durable page manager**
  - `ReadPage`, `WritePage`, `AllocatePage`, `FreePage` over a sparse file
  - Crash-safe allocation and a free-page list that survives restart
  - Test: randomized allocate/free sequence, reopen the file, assert the page map is intact

### Module 3: B-Tree Implementation over Pages (Week 3)

- **Structure and invariants**
  - Node layout: leaf versus internal, key count, child pointers, sibling links
  - Order selection: keys per node, fan-out, and the height it implies for a million keys
  - Search path from root to leaf, and the cost of a point lookup in page reads
  - Range scans via sibling links and the fake-key convention for end-of-scan
- **Mutation**
  - Insert into a leaf: in-place slot shift versus node rebuild
  - Split: variant A (midpoint), variant B (append-max), and the 5/8 rule
  - Delete, underflow, borrow from sibling, merge, and the root collapse case
  - Rebalancing as an explicit function so tests can call it directly
- **Persistence and durability hooks**
  - Writing a split safely: which pages change, in what order, and why
  - Copy-on-write B-trees as the alternative — simpler recovery, more allocate/free churn
  - Log sequence numbers attached to every modified page
  - A documented page write order that recovery can rely on
- **Lab: a persistent ordered map**
  - `Open`, `Put`, `Get`, `Delete`, `Scan(lo, hi)` over the page manager
  - Property test: a randomized operation log applied to both the B-tree and a Go map must agree
  - Metric: count of page reads per lookup as the tree grows past one million keys

### Module 4: Write-Ahead Logging and Crash Recovery (Week 4)

- **Why logging is the whole game**
  - In-place update plus a log: the write-ahead rule and what a torn write means
  - Log records: type, transaction id, page id, before image, after image, LSN
  - Physical vs logical vs physiological logging, and which one this engine uses
- **Log file design**
  - Records in a circular or segmented log with a monotonic LSN
  - Framing: length prefix, header checksum, per-record checksum
  - Group commit: batching concurrent commits behind one `fsync`
  - Log truncation and checkpointing: where a restart can begin reading
- **ARIES recovery in three passes**
  - Analysis: rebuild the transaction table and dirty page table from the checkpoint
  - Redo: repeat history from the minimum recovery LSN, including repeating the losers
  - Undo: roll back uncommitted transactions in reverse LSN order with CLRs
  - Fuzzy checkpoints and why a non-fuzzy checkpoint stalls the whole engine
- **Lab: crash recovery harness**
  - Log writer with group commit, log reader that tolerates a torn tail record
  - Recover a page file from a log after simulated power loss
  - Fault matrix: kill the process at every write/fsync boundary, then assert the recovered state is one of the legal ones

### Module 5: Durability Under Real Filesystem Semantics (Week 5)

- **What the operating system does and does not promise**
  - Page cache versus durable storage, and why `write` returning is not durability
  - Directory `fsync` for file creation, rename atomicity, and preallocated files
  - `fdatasync`, `O_DSYNC`, and the cost difference measured rather than assumed
  - Torn pages and why a checksum on every page is non-negotiable
- **Failure model of the engine**
  - Fail-stop crashes, partial writes, stale data reappearing after power loss
  - What the engine promises: no committed transaction is lost, no uncommitted one survives
  - Filesystem caveats on Linux container volumes and what changes on macOS
- **Doublewrite and shadow paging**
  - Torn page protection by writing pages to a side file first
  - Atomic page replacement via two region headers and a generation number
  - Cost comparison with full-page WAL records
- **Lab: durability measurement**
  - A benchmark that reports commits per second for group sizes 1, 8, 64
  - A test that kills the process with a signal after a random number of writes
  - Report: observed commit loss under each group size and how it maps to the promise

### Module 6: MVCC and Transaction Isolation (Week 6)

- **Versioning rows**
  - Tuple header: creator transaction id, deleter transaction id, commit timestamp or sequence
  - Visibility rules for READ COMMITTED, REPEATABLE READ, and SNAPSHOT ISOLATION
  - Keeping a transaction snapshot and the oldest active transaction id
  - Why the oldest snapshot blocks vacuum — and how to explain that to a user
- **Write conflicts and isolation anomalies**
  - Lost update, write skew, phantom reads, and the first-updater-wins rule
  - Detecting a write-write conflict on the same key from two long transactions
  - Serializable snapshot isolation as an optional refinement
  - Lockless readers and the memory ordering problem Go's race detector will find for you
- **Garbage collection of dead versions**
  - Vacuum driven by the oldest active snapshot, per page
  - Bloat, empty-space reclamation inside pages, and the visibility-map alternative
  - Long-running reader pathological cases and a defensive transaction timeout
- **Lab: MVCC on top of the B-tree**
  - Multi-version keys (key, transaction id) or version chains per key — pick one and defend it
  - Scenario tests: two readers and one writer; one writer committing while a snapshot reads
  - A test that proves a long reader sees a stable snapshot across concurrent commits

### Module 7: LSM-Tree Foundations (Week 7)

- **Log-structured design**
  - The write path: append to WAL, insert into an in-memory memtable, freeze, flush
  - Sorted string tables: data blocks, index block, bloom filter, footer
  - Levels, sorted runs, and the invariant that each level holds disjoint key ranges
  - Deletes as tombstones, and why a delete is a write
- **Structures you implement**
  - Memtable: a concurrent skip list or a sorted slice with a lock, and the trade-off
  - SSTable writer and reader with restart points for prefix-compressed keys
  - Bloom filters: bits per key, k hash functions, false positive math, and the read savings
  - Sparse index blocks and binary search within a block
- **Read amplification**
  - The multi-level merge read: memtable, then every level that may contain the key
  - Leveled versus tiered compaction, stated as a read/write/space trade-off
  - Caching index blocks and bloom filters, and the budget they consume
- **Lab: a working LSM engine**
  - `Put`, `Get`, `Delete`, `Scan` with tombstones and a minimum-level seek
  - Crash test: replay the WAL to rebuild the memtable after an unclean shutdown
  - Metric: bytes written per put as the level count grows

### Module 8: Compaction, Space Amplification, and Scheduling (Week 8)

- **Compaction mechanics**
  - Choosing inputs: one file from level N plus its overlapping files in level N+1
  - Merge-iterate, dropping overwritten keys and expired tombstones
  - Tombstone safety: you may drop a delete only when it cannot resurrect older data
  - Atomicity via manifest edits and an in-memory version set
- **Scheduling and backpressure**
  - Write stalls: when to throttle writers instead of queueing unboundedly
  - Compaction debt, score per level, and prioritizing which file to compact
  - Throughput throttling so compaction does not starve foreground reads
  - Manual compaction and a compaction filter for expiring keys
- **Space and durability concerns**
  - Estimating space amplification from level sizes and fan-out
  - Snapshot retention in an LSM — why a snapshot pins files, not rows
  - Manifest durability: replace the version, fsync the directory, then delete old files
  - Repair procedure when a manifest edit was torn mid-crash
- **Lab: compaction under load**
  - Run a mixed read/write workload while compaction runs, record p99 latency
  - Tune fan-out, level multiplier, and write buffer size against the same workload
  - Write a one-page report defending your configuration with measurements

### Module 9: Secondary Indexes, Catalog, and Schema Evolution (Week 9)

- **Keys beyond the primary key**
  - Encoding composite keys for prefix range scans
  - Index entries pointing at a tuple id versus duplicating the row
  - Index maintenance inside the same transaction as the row change
  - Unordered secondary indexes and the deferred-update problem
- **Catalog and metadata**
  - Storing table, column, and index definitions as records in the engine itself
  - Bootstrap: the first page, the catalog root, the schema version
  - DDL as a transaction: creating an index that a crash can roll back cleanly
- **Format evolution**
  - Adding a column with a default, adding an index, changing a type
  - The catalog version gate and refusing to open a newer format than you know
  - Online index build: backfill, catch-up from the log, and swap
  - Migration scripts as tested, resumable, idempotent programs
- **Lab: a tiny table layer**
  - A row encoding with a schema-aware decoder and a null bitmap
  - Secondary index on a string column, with a range scan asserted against a brute-force filter
  - DDL test: create index, crash mid-build, reopen, and verify no partial index is visible

### Module 10: Concurrency Control, Latching, and Deadlocks (Week 10)

- **Two kinds of concurrency problems**
  - Latches: short-lived, physical, protect pages and index structures
  - Locks: transaction-scoped, logical, protect keys and ranges
  - Lock ordering discipline, latch crabbing, and latch coupling for B-tree descent
- **Lock manager**
  - Lock modes: shared, exclusive, intention share, intention exclusive
  - Compatibility matrix, wait-for graph, and cycle detection to choose a deadlock victim
  - Lock escalation, timeouts, and aborting a transaction that holds locks
  - Range locks or predicate locks for phantom protection, and their cost
- **Concurrent data structures in Go**
  - `sync.RWMutex` per page versus sharded lock tables: the contention cliff
  - Atomics, `sync.Pool` for page buffers, and the aliasing bug they invite
  - `-race` in CI, and stress tests that actually produce interleavings
  - Goroutine-per-connection cleanup and context-driven cancellation of a waiting lock
- **Lab: a concurrent workload**
  - 32 concurrent writers doing transfers between accounts, invariant: the sum never changes
  - Inject a deadlock scenario deliberately and assert exactly one transaction aborts
  - Compare throughput of one global lock, per-page latches, and MVCC-only reads

### Module 11: Verifying a Storage Engine (Week 11)

- **Correctness beyond static analysis**
  - This module is about persistence-level verification, not linting or type checking
  - The three claims to prove: no lost committed writes, no torn structures, linearizable reads
  - Specifying the model: treat the engine as a map with transactions and compare against it
- **Fault injection and crash testing**
  - Intercept every write and fsync through an interface you can fake
  - Enumerate crash points exhaustively for a small workload, then sample for larger ones
  - Simulate torn writes by truncating a record or flipping a byte, then assert recovery rejects or repairs it
  - Deterministic replay of a failing seed so a crash test is reproducible
- **Property, model, and differential testing**
  - Linearizability checking of the key-value API with a history checker (for example porcupine)
  - Randomized workload generation with a shadow Go map and a shrinking failure case
  - Differential testing against an existing engine (for example SQLite or BoltDB) on the same operations
  - Benchmarks as regression tests: guard against a format change that doubles write amplification
- **Lab: a verification suite**
  - A crash-point enumerator over a 50-operation workload with a recovery assertion per point
  - A linearizability test for 8 concurrent clients with mixed reads, writes, and deletes
  - A CI job that runs the whole suite with `-race` and a fixed seed set

### Module 12: Capstone Project — A Complete Embedded Storage Engine (Week 12)

- **Project scope**
  - Deliver one engine end to end: pager, log, index, transactions, recovery, and a CLI
  - Choose the architecture: B-tree with WAL, LSM-tree with manifest, or a documented hybrid
  - Write an architecture document that states the format contract and the guarantees
- **Required deliverables**
  - A documented on-disk format with version, page layout, and log record diagram
  - Durable `Put`, `Get`, `Delete`, `Scan` with configurable isolation level
  - Recovery proven by the crash-point test suite, not by a single manual test
  - A metrics endpoint or benchmark command reporting read/write/space amplification
  - A compatibility rule: a format change requires a migration and a golden-file test
  - A README that states the promise precisely: what survives a crash and what may not
- **Evaluation focus**
  - Correctness under fault injection at every fsync boundary
  - Honest documentation of trade-offs and known limits
  - Measured performance on a workload you define, with the numbers you predicted
  - Clean layering: an index you could swap without touching the log or the pager

## Final Project

The final project is a complete embedded storage engine, built progressively across the twelve weeks and finished in the capstone. Learners pick one architecture — a page-oriented B-tree with write-ahead logging, a log-structured merge engine with a manifest, or a documented hybrid — and deliver an engine with a stated format contract, durable key-value operations, configurable transaction isolation, and a recovery path that is verified rather than asserted. The submission includes the engine, its verification suite, and an architecture document whose diagrams match the bytes on disk: page layout, log record layout, checkpoint structure, and the crash-recovery sequence. A benchmark command must report read amplification, write amplification, and space amplification for a workload the learner defines and predicts in advance; the evaluation compares the prediction with the measurement. Learners demo three things live: a crash injected at an arbitrary fsync boundary followed by a successful recovery, eight concurrent clients passing a linearizability check, and a compaction or vacuum pass that reclaims space without violating a reader's snapshot. The README is part of the deliverable and must state, in plain language, what the engine promises after a crash and where those promises stop.

## Assessment Criteria

- **Assignments**: Eleven lab assignments (one per module from Week 1 to Week 11), each graded on whether the implementation satisfies its invariants under the provided test harness, whether failures are reproducible from a recorded seed, and whether the learner can explain the observed cost numbers (page reads per lookup, bytes written per put, commits per second by group size).
- **Final Project**: Graded on correctness under the crash-point enumerator, clean layering between pager, log, index, and transaction layers, the accuracy of the documented format contract, the difference between predicted and measured amplification numbers, and the clarity of the README's durability statement.
- **Participation**: Review of one other learner's engine: the reviewer must be able to read the architecture document, open a data file with the documented tools, and identify at least one gap between the stated guarantee and the tests that support it.

## References

- Go Documentation: standard library packages `encoding/binary`, `hash/crc32`, `os`, `syscall` — https://pkg.go.dev/std
- Go Documentation: The Go Memory Model — https://go.dev/ref/mem
- Go Blog: Profiling Go Programs — https://go.dev/blog/pprof
- Go Documentation: Data Race Detector — https://go.dev/doc/articles/race_detector
- Go Documentation: Fuzzing — https://go.dev/doc/fuzz/
- ARIES paper: Mohan et al., "ARIES: A Transaction Recovery Method Supporting Fine-Granularity Locking and Partial Rollbacks Using Write-Ahead Logging" — https://doi.org/10.1145/128765.128770
- Architecture of a Database System, Hellerstein, Stonebraker, Hamilton — https://doi.org/10.1561/1900000002
- Database Internals, Alex Petrov (O'Reilly) — https://www.databasedev.internals.org/
- Readings in Database Systems (Red Book), 5th edition — http://www.redbook.io/
- SQLite: Atomic Commit In SQLite — https://www.sqlite.org/atomiccommit.html
- SQLite: Write-Ahead Logging — https://www.sqlite.org/wal.html
- RocksDB Wiki: Leveled Compaction and Write Amplification — https://github.com/facebook/rocksdb/wiki/Leveled-Compaction
- LMDB: MDB Technical Information — https://www.lmdb.tech/doc/
- Porcupine: a linearizability checker for Go — https://github.com/anishathalye/porcupine
- BoltDB (bbolt): an embedded B+tree key/value store in Go — https://github.com/etcd-io/bbolt
