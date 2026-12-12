---
title: "Redis Server-Side Programming Engineering Syllabus"
description: "A 12-week advanced curriculum on code that runs inside Redis: the single-threaded execution model and atomicity contract, Lua scripting, determinism and replication semantics, script performance limits, Redis Functions libraries, event-driven patterns, C module internals, and the testing, security, and rollout work needed to operate server-side code in production."
category: "database"
technology: "redis"
difficulty: "advanced"
type: "syllabus"
locale: "en"
---

# Redis Server-Side Programming Engineering Syllabus

## Overview

Most Redis knowledge stops at the command line: `GET`, `INCR`, `ZADD`, maybe a pipeline. The interesting engineering starts one level lower, when logic has to execute *inside* the server. A quota check that must read three keys and write two without a race. A counter that must increment and expire in the same breath. A hot path where three network round-trips cost more than the work itself. A leaderboard update that must be consistent with a stream append. Redis answers all of these with three different tools — Lua scripts, Functions libraries, and native modules — and each carries a different correctness contract, deployment story, and failure mode. Choosing the wrong one is rarely a performance problem; it is usually a data-integrity problem discovered a month later.

This curriculum treats server-side code as production software rather than as a trick to save a round-trip. The market is flooded with content that shows a five-line `EVAL` and stops precisely where the questions begin: what happens when the script runs long, what actually gets replicated to replicas, what the AOF contains after a restart, how a library is versioned and rolled back, how a module persists its data type, and who reviews the code that now executes on the same thread as every other client in the instance. Those questions are the curriculum.

The arc is deliberate and non-negotiable in order. Weeks 1 through 3 establish the execution model: how the event loop serializes commands, what "atomic" really means compared with `MULTI`/`EXEC`, how errors surface, and why determinism still matters in an age of effects replication. Weeks 4 and 5 move to performance and the modern API surface — the script cache, complexity limits, blocking risk, and Redis Functions as the deployment-friendly replacement for loose scripts. Weeks 6 through 8 go deeper than most teams ever need to go and therefore skip: keyspace notifications as an event source, the module API, and a working C module with its own persisted data type. Weeks 9 through 11 are the engineering disciplines that decide whether any of this survives contact with production: testing and benchmarking, security of code that runs with full data access, and rollout with rollback. Week 12 is a capstone that ships a real library and module, not a notebook.

Learners arrive already operating Redis: they have configured `maxmemory`, have read a `SLOWLOG`, and understand replication at the level of "replica lags." Comfort with Lua or any small scripting language is expected, and the module weeks assume the ability to read C and debug a build. No prior experience writing server-side Redis code is required — that is the point of Week 1.

## Curriculum

### Module 1: The Execution Model and Atomicity Contract (Week 1)

- **How Redis Executes Anything**
  - The single-threaded event loop: command parsing, execution, and reply writing on one thread
  - Why a slow script blocks every other client, including health checks and replication ACKs
  - The I/O threads (6.0+) and what they do and do not parallelize — command execution is still serial
  - Background threads that *do* exist: `fsync`, `lazyfree`, AOF rewrite, and why they do not save a blocking script
- **What Atomicity Actually Means**
  - A script as one uninterruptible unit: no other command interleaves between its first and last write
  - Scripts versus `MULTI`/`EXEC`: no `WATCH` abort, no queuing, no partial execution on error
  - Scripts versus `WATCH`-based optimistic locking: when optimistic retry is cheaper than server-side code
  - Isolation guarantees Redis does *not* provide: no rollback of earlier writes when a later command in the script fails
- **Error Semantics**
  - Compile-time errors (script never runs) versus runtime errors (earlier writes already applied)
  - `redis.call` raising versus `redis.pcall` returning an error table
  - How a raised error propagates to the client and what the caller can safely retry
  - The `redis.setresp` interaction with error shapes in RESP3
- **The Kill Switch and Its Limits**
  - `lua-time-limit`: what it actually does (reject writes and answer `BUSY`) and what it does not do (stop the script)
  - `SCRIPT KILL` only works for scripts that have not written; after the first write, only `SHUTDOWN NOSAVE` remains
  - `FUNCTION KILL` and the same write-based restriction for function calls
- **When Server-Side Code Is the Wrong Answer**
  - Fan-out joins across thousands of keys, and the `KEYS`/`SCAN` temptation inside a script
  - Anything that needs external I/O: network calls, disk reads, clock-dependent branching
  - Logic that changes weekly and needs a code review per change — put it in the application instead
- **Hands-on Lab**: Reproduce a blocked instance deliberately. Run a 20-second loop script against a test instance, observe other clients receiving `BUSY`, attempt `SCRIPT KILL`, then explain in writing why it failed and which command was the only remaining option

### Module 2: Lua Scripting Foundations (Week 2)

- **The Script Lifecycle**
  - `EVAL script numkeys key... arg...` and why `numkeys` is a correctness feature, not paperwork
  - `SCRIPT LOAD` and `EVALSHA`: the script cache as a content-addressed store
  - `SCRIPT EXISTS` before dispatch, and the `NOSCRIPT` error every production client must handle
  - `SCRIPT FLUSH` (with `ASYNC`/`SYNC`) and what a flush does to in-flight retries
- **Keys and Arguments Discipline**
  - `KEYS` for keys the script touches, `ARGV` for everything else
  - Why a hardcoded key name inside a script breaks in Redis Cluster: the server cannot route or validate it
  - Hash tags in key names to force co-location when a script must touch several keys
  - `EVAL_RO` and `FCALL_RO` for read-only paths that can run on replicas
- **The Lua-Plus-Redis API**
  - `redis.call` and `redis.pcall` with multi-argument command form
  - Type mapping: Lua string and number to bulk string, `nil` to null, tables to multi-bulk arrays
  - The truncation trap: Redis numbers become Lua floats, so large counters lose precision when round-tripped
  - `redis.status_reply`, `redis.error_reply`, and building well-shaped responses for clients
- **The Sandbox**
  - Blocked globals: no `os`, `io`, `require`, `loadfile`, no filesystem or network access
  - What remains: `cjson`, `cmsgpack`, `struct`, `bit`, `string`, `math`, `table`
  - `math.random` and `redis.randomseed` — usable, but only defensible under effects replication
  - A minimal script that returns a stable structure for a client to consume
- **Hands-on Lab**: Implement a `CHECK_AND_SET` script that compares a stored version string and swaps a payload in one step, including `NOSCRIPT` handling and a `SCRIPT LOAD` warm-up path in the client

### Module 3: Determinism, Replication, and Correctness (Week 3)

- **How Effects Reach Replicas**
  - Verbatim replication (historical) versus effects replication (`redis.replicate_commands()` and the default since 5.0)
  - Why effects replication legitimized `TIME`, `SRANDMEMBER`, and iteration order inside scripts
  - The AOF consequence: what gets persisted is the effects, not the script
  - `redis.set_repl` to suppress or force propagation, and the replication holes it can open
- **Writing Scripts That Stay Correct**
  - Idempotent operations and why at-least-once delivery demands them
  - Avoiding reads of wall-clock time where the result must be reproducible across failover
  - Ordering hazards: `SMEMBERS` and hash iteration order are not guarantees to build logic on
  - Partial-failure modelling: deciding, per command, whether an error means abort or repair
- **Deadline and Expiry Interactions**
  - `PEXPIRE` inside a script versus `SET ... PX`: both atomic, different observability
  - Expired keys encountered mid-script: what the script sees and how active expiry interacts
  - Using `TIME` for windowed counters and the clock-skew story across replicas
- **Reply Shape Stability**
  - RESP2 versus RESP3 reply differences for maps, sets, and doubles
  - Wrapping results so a client library upgrade does not break parsing
  - Error message text as an implicit API — versioning it deliberately
- **Hands-on Lab**: Take a script that used `TIME` and `SMEMBERS` ordering, make it deterministic without changing its external behaviour, then prove equivalence by replaying a recorded command stream against primary and replica and diffing results

### Module 4: Script Performance Engineering (Week 4)

- **The Cache and Its Failure Mode**
  - Why `EVALSHA` is the default production path, and the network cost of `EVAL` with a full body
  - The `NOSCRIPT` storm after a failover to a fresh node or a `SCRIPT FLUSH`: retry with backoff, not a tight loop
  - Preloading scripts at application start; keeping bodies small and stable
  - The cache's cost after removing the script — flushing when a version is retired
- **Complexity Is the Real Budget**
  - Per-key work must stay O(1) or O(log N); almost nothing else is defensible on a shared thread
  - The commands that must never appear in a script: `KEYS`, `SCAN`, `HGETALL` on a large hash, unbounded `SMEMBERS`
  - Bounding result sets with `LIMIT`-style arguments passed from the client
  - Estimating the latency of a script from command complexity before ever deploying it
- **Measuring Instead of Guessing**
  - `redis-benchmark` with `EVALSHA` and a warm cache, under a realistic pipeline depth
  - `SLOWLOG` and `LATENCY HISTORY` around the script's execution window
  - Comparing a script against the equivalent three-round-trip client code on the same hardware
  - Interpreting the crossover: when the round-trips are no longer the bottleneck
- **Debugging Server-Side Code**
  - `redis.log` levels and why logs are the only durable debugging channel in production
  - `redis-cli --ldb` and `--ldb-sync-mode`: breakpoints, stepping, and the safety of sync mode
  - `redis.breakpoint` and `redis.debug` as temporary aids that never ship
- **Hands-on Lab**: Take a naive `HGETALL`-based aggregation script, bound it, then benchmark both versions at 5,000 requests per second and report the p99 delta alongside the correctness change that bounding forced

### Module 5: Redis Functions — Libraries as Deployable Code (Week 5)

- **The Model Change**
  - Functions as named, persistent, versioned code rather than a body cached by hash
  - Library source with a shebang: `#!lua name=quotas` and `redis.register_function`
  - `FCALL` and `FCALL_RO` versus `EVAL`: named entry points, explicit key declaration
  - Why a library survives a restart while the script cache does not
- **Lifecycle and Distribution**
  - `FUNCTION LOAD` (with `REPLACE`), `FUNCTION LIST`, `FUNCTION DUMP`, `FUNCTION RESTORE`
  - Persistence: the library payload lives in the RDB and in the AOF, so a restart restores it
  - Versioning strategies: replace in place versus new library names with dual-running windows
  - `FUNCTION STATS` for per-function call counts and running-script visibility
- **Flags That Encode Intent**
  - `no-writes` and `allow-oom`, `allow-stale`, `no-cluster` — and the class of bug each one prevents
  - Declaring keys properly so `FCALL_RO` runs on replicas and cluster routing works
  - What happens when a function with `no-writes` attempts a write
- **The JavaScript Engine (7.2+)**
  - `V8_SCRIPT` as an alternative engine and the API surface differences worth knowing
  - Where Lua remains the safer default: footprint, tooling, and community patterns
  - Mixing engines across libraries in one instance
- **Migration from Loose Scripts**
  - Mapping existing `EVALSHA` call sites onto named functions without changing client behaviour
  - The dual-write window: running script and function implementation side by side
  - Deleting the old script path only after the function proves equivalent in production
- **Hands-on Lab**: Convert the Week 2 script into a library with two registered functions, one read-only, then demonstrate replica reads through `FCALL_RO`, a `FUNCTION DUMP`/`RESTORE` round trip, and a full restart with the library intact

### Module 6: Event-Driven Server-Side Patterns (Week 6)

- **The Boundary of What Exists**
  - No user callbacks inside the server: Redis does not invoke your code on a key change
  - Keyspace notifications as the supported event source, and their at-most-once delivery
  - Streams as the durable complement when an event must not be lost
  - Why "trigger" designs must be consumer-based, and what that implies for ordering
- **Keyspace and Keyevent Notifications**
  - `notify-keyspace-events` flag composition (`K`, `E`, `g`, `$`, `l`, `s`, `h`, `z`, `x`, `e`, `m`, `n`, `A`)
  - Subscribing to `__keyspace@0__:orders:*` versus `__keyevent@0__:expired`
  - Expired and evicted events as the basis of expiry-driven workflows
  - Cluster-wide subscription: sharded Pub/Sub and the node-scoped reality
- **Making Event Flows Reliable**
  - At-least-once handling with idempotent consumers and dedupe keys
  - Ordering: per-key ordering is not guaranteed across shards — design for it or fail loudly
  - Backpressure: when the consumer lags, and the lag metric that must exist
  - Reconciling lost events with a periodic sweep instead of pretending notifications are reliable
- **Canonical Server-Side Patterns**
  - Sliding-window and token-bucket rate limiting with atomic read-modify-write
  - Distributed locks with fencing tokens, and the failover race every tutorial omits
  - Deduplication and exactly-once-ish write paths with a set plus TTL
  - Priority queues and delayed jobs via sorted sets with atomic claiming
- **Hands-on Lab**: Build an expiry-driven reservation system — server-side atomic claim, keyspace-notification consumer for release on expiry, and a reconciliation sweep — then kill the consumer mid-flight and show the system self-heals

### Module 7: Modules — Extending the Server Itself (Week 7)

- **What a Module Can Do That Scripts Cannot**
  - New commands with their own arity, flags, and ACL categories
  - New data types with custom encodings and native persistence
  - Blocking commands, keyspace event emission, and cluster-aware hooks
  - The cost: a native binary in the server process, with native crash potential
- **The API Surface**
  - `RedisModule_OnLoad`: registering commands, types, and event handlers
  - Argument parsing: `RedisModule_StringPtrLen`, `RedisModule_LongLong`, and type-safe replies
  - `RedisModule_ReplyWith*` family and RESP2/RESP3 dual rendering
  - Keyspace notification emission and `RedisModule_SubscribeToKeyspaceEvents`
- **Custom Data Types**
  - `RedisModuleTypeMethods`: free, free_effort, mem_usage, digest, and the RDB/AOF callbacks
  - `rdb_load`, `rdb_save`, `aof_rewrite` — a type without these is a data-loss bug
  - Memory accounting discipline: `RedisModule_Alloc`/`Calloc`/`Free` so `MEMORY USAGE` stays truthful
  - Digest for replication consistency checks
- **Threads, Blocking, and Cluster**
  - Thread-safe contexts and the rules for touching keys off the main thread
  - Blocking commands and the reply-later contract
  - Cluster hooks for slot migration and cross-slot command rejection
- **Choosing the Right Tool**
  - Decision matrix across script, function, and module on deployment cost, capability, and blast radius
  - Why most teams should stop at functions and only reach for modules with a data-structure need
  - Ecosystem survey: how RediSearch, JSON, TimeSeries, and vector sets are built on this API
- **Hands-on Lab**: Read the type-method contract for an existing open-source module, then write a one-page design note justifying module versus function for three proposed features, with the persistence and upgrade consequences spelled out

### Module 8: Building and Persisting a C Module (Week 8)

- **Project Skeleton**
  - Repository layout, `CMakeLists.txt`, and linking against `redismodule.h` only
  - Symbols and ABI discipline: the module API is a function table, not a linked library
  - Loading with `loadmodule` in `redis.conf` and verifying with `MODULE LIST`
  - Build flags that matter: no `-march=native` in artifacts you ship to production
- **A First Command**
  - `RedisModule_CreateCommand` with name, entry point, arity, and flags
  - Parsing keys versus arguments correctly so cluster routing and ACLs work
  - Emitting errors with `RedisModule_ReplyWithError` and stable error codes
  - Registering ACL categories so operators can grant the command narrowly
- **A C Data Type, End to End**
  - Allocating the type and creating keys with `RedisModule_OpenKey`/`ModuleTypeSetValue`
  - Encapsulated struct with counters, TTL rollover, and bounded growth
  - `mem_usage` implementation, since an under-reporting type defeats eviction accuracy
  - `rdb_save`/`rdb_load` round trip and `aof_rewrite` for persistence correctness
- **Hardening the Native Code**
  - Every allocation checked; no unbounded recursion; input lengths validated before use
  - Avoiding blocking work on the main thread, and the locks required if you must
  - Fuzzing argument parsing and persistence paths in CI
  - Defence against the classic module bug: freeing a value still referenced by another key
- **Hands-on Lab**: Implement a module data type `quota.counter` with `QC.INCRBY`, a TTL-independent window rollover, RDB persistence, and a passing restart test that proves the value, window boundary, and TTL all survive `DEBUG RELOAD`

### Module 9: Testing, Benchmarking, and Continuous Integration (Week 9)

- **Deterministic Test Harnesses**
  - A disposable Redis per suite: containers, ephemeral ports, `FLUSHALL` between cases
  - Loading libraries and modules as part of test setup, not as a manual step
  - Testing error paths: wrong arity, wrong type, OOM, and `NOSCRIPT`
  - Asserting reply *shapes*, not just values, so a RESP3 change is caught
- **Concurrency and Atomicity Tests**
  - Proving atomicity with N concurrent clients hammering one hot key and a counter invariant
  - Testing the failover path: promote a replica, replay the workload, verify invariants hold
  - Testing replica reads through `FCALL_RO` and accepting bounded staleness explicitly
  - Clock manipulation for window rollover: inject time where the design allows it
- **Benchmarking Honestly**
  - `redis-benchmark` custom commands and `memtier_benchmark` for mixed workloads
  - Isolating the script's contribution: same keyspace, same payloads, warm cache
  - Latency percentiles over throughput as the primary metric on a single-threaded server
  - What a benchmark must state to be believable: instance size, pipeline depth, payload, and keyspace cardinality
- **CI Gates**
  - Lint for Lua and C, plus a check that no script contains `KEYS` or `SCAN`
  - A complexity budget test with a timing assertion and a generous margin
  - Module tests against every supported Redis major version, since the API grows and never shrinks
  - Artifact provenance: signing, checksums, and a reproducible build
- **Hands-on Lab**: Ship a CI pipeline for the Week 8 module that builds reproducibly, runs the persistence and atomicity suites against two Redis versions, publishes a signed artifact, and fails the build when a timing budget is exceeded

### Module 10: Security of Code That Runs Inside the Server (Week 10)

- **What the Sandbox Protects and What It Does Not**
  - Lua's blocked globals stop filesystem and network access — they do not stop reading every key you can name
  - A script is a privilege boundary you invented; Redis has no per-script key scoping by default
  - Modules have no sandbox at all: a module is native code with full process authority
- **Access Control That Actually Applies**
  - ACL categories and per-command grants for `EVAL`, `EVALSHA`, `FCALL`
  - Key-pattern selectors to confine a caller to its prefix, and the leakage paths that bypass them
  - Disabling `EVAL` entirely where functions provide the only approved surface
  - Per-tenant users, and why shared credentials make every script a cross-tenant reader
- **Treating Scripts as Reviewed Code**
  - Mandatory review for anything deployed into the server, with the diff in the repository
  - Never assembling keys from `ARGV`: that turns user input into data access
  - Bounding inputs (max key count, max payload) before the script allocates anything
  - Provenance of what is actually loaded: `FUNCTION LIST WITHCODE` in production audits
- **Denial of Service and Stuck-Server Scenarios**
  - Unbounded loops, quadratic string work, and huge return payloads as availability bugs
  - `lua-time-limit`, `BUSY`, and the operator's real options once a write has occurred
  - AOF and RDB payloads as supply-chain surfaces: restoring a library you did not review
  - Runbook entries for stuck script, OOM inside a script, and a runaway module command
- **Hands-on Lab**: Conduct an adversarial review of a deliberately vulnerable quota library — find the key-assembly injection, the unbounded loop, and the missing ACL boundary — then ship a hardened version with tests that fail on the original defects

### Module 11: Deployment, Lifecycle, and Operations (Week 11)

- **Shipping Server-Side Code**
  - Boot-time loading: ordering in `redis.conf`, failure semantics when a library will not load
  - Idempotent deployment: `FUNCTION LOAD REPLACE` versus creating versioned libraries
  - Coordinating rollout with application deploys so no client calls a function that is not there
  - Configuration as code, and the environment parity rule that keeps staging honest
- **Rollout and Rollback**
  - Dual-running versions behind distinct names, with a server-side switch key
  - Rollback a library without restarting the instance: delete, reload the previous source
  - Rollback a module: restart required, so plan the maintenance window before you ship
  - Data-format compatibility: a downgraded module must still read what the newer one wrote
- **Cluster and Scale**
  - Distributing libraries and modules across every node, and verifying with `FUNCTION LIST`
  - Key co-location through hash tags as a design constraint, not an afterthought
  - Slot migration behaviour when a script or function touches multiple keys
  - Capacity checkpoints: verifying every new node boots with the same code
- **Observability**
  - `FUNCTION STATS`, `INFO commandstats`, and per-command latency from `LATENCY HISTORY`
  - Error-rate dashboards keyed on stable error codes rather than message text
  - Alerting on `BUSY` responses, `SCRIPT KILL` attempts, and module command latency
  - Correlating a latency regression with a library version change using deploy markers
- **Runbooks and On-Call**
  - The four incidents every team meets: stuck script, OOM during script, `NOSCRIPT` storm, runaway module command
  - Decision tables for kill versus failover versus restart, with the data-loss consequence of each
  - Post-incident review questions specific to server-side code
  - Documenting what the code does to the data model, for the engineer who inherits it
- **Hands-on Lab**: Rehearse a bad library rollout on a three-node cluster — deploy a version with a blocking loop, detect it from `FUNCTION STATS` and alerts, roll back without downtime, and produce the incident timeline with the metric that caught it first

### Module 12: Capstone — A Server-Side Extension Platform (Week 12)

- **Requirements and Design Review**
  - Functional requirements: atomic quota allocation, window rollover, read-only reporting path
  - Non-functional requirements: p99 overhead budget, zero unplanned restarts, restart-safe persistence
  - Tooling decisions: which logic belongs in a function library, which in a module, which in the application
  - Failure modes and the runbook each one needs before a line of code is written
- **Build and Harden**
  - Lua library with named functions, declared keys, `no-writes` on the reporting path
  - C module providing the compact counter type with RDB/AOF persistence and accurate memory accounting
  - Client layer with `NOSCRIPT`/`NOLOGS` handling, bounded inputs, and structured error codes
  - Test suite covering atomicity under concurrency, replica reads, restart, and OOM paths
- **Present and Defend**
  - The measured overhead of each entry point against the bare-command baseline
  - A live rollback demonstration, library and module
  - The security review findings and how each was closed
  - A one-page runbook an on-call engineer could follow without the author present

## Final Project

Learners build and operate **QuotaGuard**, a server-side extension that provides atomic, per-tenant quota enforcement for a multi-tenant API. It ships in two halves. The first is a Redis Functions library `#!lua name=quotaguard` exposing `quota.consume` (atomic multi-key check-and-decrement with window rollover), `quota.inspect` (read-only, replica-safe), and `quota.reset` (administrative, ACL-restricted). The second is a small C module `quota.counter` that stores a compact fixed-window counter with its own encoding, accurate memory reporting, TTL-independent rollover, and correct RDB and AOF persistence so the window boundary survives a restart.

The deliverable is a deployed system, not a repository of scripts. It must include: a benchmark report comparing every entry point against the equivalent client-side round-trip implementation, with p50 and p99 at a stated load; a concurrency test that runs an invariant across at least fifty simultaneous clients and proves the quota can never be overdrawn; a restart test showing values, window boundaries, and expiry all intact after `DEBUG RELOAD` and after a failover to a replica; a security review documenting the ACL boundary per tenant and the rejected design that would have assembled keys from user input; a rollback rehearsal recorded end to end; and a dashboard with `FUNCTION STATS`, `BUSY` counts, command latency, and module memory.

Tenancy must be real: at least three simulated tenants on one instance, confined by ACL key patterns, with a demonstrated attempt to escape the prefix that fails and is logged. Grading weights the operational artifacts heavily — a fast, correct quota that cannot be rolled back or whose type corrupts on reload does not pass, regardless of benchmark numbers.

## Assessment Criteria

- **Weekly Labs (40%)**: Twelve labs, each graded on whether the stated measurement or demonstration was actually produced. A lab that reports that code is fast without a percentile from a stated load, or claims persistence works without a restart test, earns no credit. Labs 3, 8, and 10 (determinism, module persistence, adversarial review) carry double weight because they are where the expensive production mistakes live.
- **Design Review — Tool Selection (15%)**: A written defence of which logic went into a script, which into a function, and which into native code, with the deployment cost and blast radius of each choice stated explicitly. Reviewers probe the decisions made by default; "we used a module because it is faster" without a measurement fails.
- **Operational Readiness (20%)**: Rollback demonstrated for both library and module, alert coverage for `BUSY` and error rates, restart-safe persistence proven by test, and a runbook a reviewer can follow unattended. Graded on the live demonstration, not the document.
- **Final Project (20%)**: Correctness of atomic quota enforcement under concurrency, tenant isolation verified by an attempted escape, persistence verified across restart and failover, measured overhead against the baseline, and a clean rollback with zero failed requests.
- **Code Quality and Security (5%)**: No keys assembled from arguments, bounded inputs, checked allocations in C, declared keys on every function, and no `KEYS`/`SCAN` inside server-side code.

## References

- Redis documentation — Programmability: <https://redis.io/docs/latest/develop/programmability/>
- Redis documentation — Scripting with Lua: `EVAL`, `EVALSHA`, `SCRIPT LOAD`, `SCRIPT KILL`, `redis.call`, `redis.pcall`
- Redis documentation — Functions: `FUNCTION LOAD`, `FCALL`, `FUNCTION DUMP`, `FUNCTION RESTORE`, `FUNCTION STATS`
- Redis documentation — Modules API reference: <https://redis.io/docs/latest/develop/reference/modules/>
- Redis documentation — Keyspace notifications and `notify-keyspace-events`
- Redis documentation — Replication, effects replication, and the AOF format
- Redis source — `scripting.c`, `function_lua.c`, `module.c` (the authoritative behaviour when the docs are thin)
- Redis Modules SDK examples and the `redismodule.h` header, including the type-methods contract
- Redis University — RU202 (Redis Streams) and RU102 (Redis for developers) programmability units
- Kleppmann, *Designing Data-Intensive Applications* — atomicity, idempotency, and at-least-once delivery
- Redis blog — production notes on scripting performance, module development, and failure postmortems
