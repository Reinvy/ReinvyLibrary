---
title: "Bun Worker Threads and Parallelism Guide"
description: "Architectural guidance for offloading CPU-bound work from Bun's event loop using worker threads, worker pools, shared memory, and multi-process scaling with reusePort."
category: "backend"
technology: "bun"
difficulty: "advanced"
type: "guide"
locale: "en"
---

# Bun Worker Threads and Parallelism Guide

## Introduction

Bun makes a single JavaScript thread look extremely fast: it starts in milliseconds, serves tens of thousands of requests per second, and offloads network and filesystem I/O to the operating system. That speed hides a hard limit — one process executes JavaScript on exactly one thread. Every millisecond spent parsing a 200 MB CSV export, hashing passwords with a synchronous digest, or rendering a thousand-page PDF is a millisecond the event loop cannot accept a new connection.

Async `await` does not fix this. Awaiting a promise yields the thread back only while the work is genuinely waiting on I/O. A loop that sorts 500,000 records holds the thread for its entire duration, no matter how many times you sprinkle `await` inside it. Parallelism requires more than one thread of execution, and in Bun that means one of three tools:

- **Worker threads** (`node:worker_threads` or the Web Worker API) for CPU-bound JavaScript that belongs to the same application and the same deployment.
- **Subprocesses** (`Bun.spawn`) for work best handled by a native binary — `ffmpeg`, `imagemagick`, `ripgrep`, a Python model server.
- **Multiple processes with `reusePort`** when the bottleneck is HTTP throughput rather than a specific job, because each Bun process is single-threaded and the kernel can distribute connections across them.

This guide covers when each option applies, how to build a production-grade worker pool in Bun without a build step, and how to keep that pool observable, bounded, and safe to shut down. It assumes you already run Bun in production and have hit a wall where response times spike under load even though CPU graphs show a machine that is nowhere near saturated — the classic signature of one hot core doing all the work.

## Best Practices

### 1. Keep the main thread for orchestration, not computation

The main thread owns the event loop, and the event loop owns every open connection, timer, and promise in your service. Treat it as a scheduler. Anything that can run for more than a few milliseconds of pure CPU time — aggregation over large result sets, Markdown or PDF rendering, image transforms, compression, cryptography with synchronous APIs, template compilation, large JSON serialization — belongs in a worker. A useful heuristic: if you cannot state the worst-case runtime of a function in microseconds, it is a candidate for offloading.

This matters more in Bun than in Node because Bun's I/O performance is high enough that a busy loop is the *only* thing that can stall a healthy server. A 300 ms synchronous render on a server handling 2,000 requests per second does not add 300 ms of latency; it adds a queue.

### 2. Size the pool to the machine, not to the request rate

A worker thread is a full JavaScript VM with its own heap. Spawning one per request gives you startup cost, memory churn, and a garbage collector fighting itself. Spawning one per core is usually right. Use `availableParallelism()` from `node:os` rather than `os.cpus().length`, because it respects cgroup CPU quotas inside containers — the number that matters when your pod is limited to two cores.

Reserve at least one core for the main thread if it is serving traffic. On a four-core container, a three-worker pool leaves room for the event loop, the HTTP parser, and the runtime's own housekeeping threads. If the workload is entirely batch (a report job, a migration), use every core minus a small margin.

### 3. Send messages, not closures — design a narrow protocol

Threads do not share a heap. Everything crossing a `postMessage` boundary is structured-cloned, which means no functions, no class instances with methods, no database handles, no open file descriptors. Design the protocol as explicit, serializable request and response shapes with a discriminator field and a correlation id. A narrow protocol gives you three things at once: type safety at the call site, a payload you can log and replay, and the ability to run the same task in-process during tests.

Keep the protocol versioned and in one file that both the pool and the worker import. When the payload shape drifts, TypeScript fails the build instead of production failing at 3 a.m. with `undefined is not a function`.

### 4. Use transferables and `SharedArrayBuffer` for large payloads

Structured clone copies. A 40 MB `Uint8Array` sent to a worker is 40 MB allocated twice plus the copy time, which can easily exceed the work you were trying to offload. For buffers you no longer need on the sending side, pass the underlying `ArrayBuffer` in the transfer list so ownership moves instead of duplicating. For data that must stay visible to both sides — progress counters, ring buffers, pre-parsed indexes — use `SharedArrayBuffer` with `Atomics` for synchronization.

`Atomics.wait` blocks the calling thread, and blocking the main thread is exactly what this guide exists to prevent. Only workers should call `Atomics.wait`; the main thread should use `Atomics.waitAsync` or poll on a promise. Treat shared memory as an optimization of last resort, introduced after measurement, because it reintroduces the data races that message passing was designed to eliminate.

### 5. Bound the queue and apply backpressure

A pool with an unbounded queue is a memory leak with extra steps. When arrival rate exceeds processing rate, the queue grows until the process dies — and it dies slowly, with degrading latency, which is the hardest failure mode to diagnose. Cap the queue at a multiple of the pool size, reject or shed immediately with a `503` when the cap is reached, and expose the queue depth as a metric.

Backpressure is a product decision disguised as an engineering one. Decide explicitly whether an arriving task should wait, fail fast, be dropped, or be durably enqueued in Redis for later. In an HTTP handler, failing fast with a retryable status is almost always better than accepting a task that will time out anyway.

### 6. Make every task cancellable and time-boxed

Workers can be stuck on a task that is pathological — an input that triggers quadratic behavior, a regexp with catastrophic backtracking, a `while` loop waiting for a condition that never comes. Without a timeout, that worker is lost for the lifetime of the process, and if enough tasks are pathological, you lose the pool. Attach a deadline to every task at dispatch time and treat expiry as a hard failure: reject the caller's promise, mark the worker unhealthy, and terminate it rather than trying to reason about its state. A fresh worker is cheap; a wedged one is expensive.

### 7. Fail loudly: propagate errors and worker exits

A worker that throws rejects nobody unless you wire it up. Listen for `error` and `exit` on every worker, convert both into rejection of the in-flight task, and respawn the worker so capacity returns. Log the worker's stderr context, the task kind, and the input size — not the full input. Silent task loss is the single most common bug in hand-rolled pools: the request hangs until the client gives up, and the dashboard shows a healthy process.

### 8. Never share mutable state across threads — isolate or use `Atomics`

Configuration objects, caches, connection pools, and feature flags must not be mutated from a worker. Each thread has its own copy of the module graph, initialized when the worker starts. This isolation is a feature: a worker cannot corrupt the main thread's state, and a crash in one worker cannot take down the server. Load configuration from `process.env` or a file inside the worker rather than assuming it inherits the main thread's mutated objects, and design caches to be either per-worker (cheap, duplicated, warm on first use) or external (Redis, a shared memory segment) — not accidentally both.

### 9. Prefer `reusePort` processes for HTTP scale-out, workers for CPU offload

Workers do not make an HTTP server handle more concurrent connections. Bun's HTTP server already handles concurrency well on one thread; what it cannot do is run two CPU tasks at once. If the bottleneck is request throughput and the handler is I/O-bound, adding worker threads buys nothing — run more processes. `Bun.serve({ reusePort: true })` lets several processes bind the same port and lets the kernel distribute incoming connections across them, which is Bun's answer to the `cluster` module and requires no code changes beyond the flag and a process supervisor.

Combine both only when both problems exist: N processes for connection throughput, each with a small worker pool for its CPU-bound tasks. That combination multiplies memory fast, so verify the container limit before doubling anything.

### 10. Instrument workers like any other service

A worker pool is a distributed system in miniature. Emit per-task latency histograms by task kind, queue depth, pool utilisation, worker restarts, and task timeouts. Propagate the request id and trace context into the task payload so one slow job can be traced end to end. Without these signals, you cannot tell a saturated pool from a slow task, and you will size the wrong resource.

## Implementation Steps

### Step 1: Establish the baseline and prove the bottleneck

Before adding threads, measure. Confirm that latency degrades while CPU sits on a single core and that the degradation tracks a specific code path. A quick probe that runs the suspect function under load and logs event loop responsiveness is usually enough to make the decision objective.

```typescript
// scripts/probe.ts
import { buildReport } from "../src/jobs/report";

const rows = Array.from({ length: 200_000 }, (_, i) => ({
  account: `acct-${i % 500}`,
  amount: (i * 37) % 10_000,
}));

let maxDelay = 0;
const timer = setInterval(() => {
  maxDelay = Math.max(maxDelay, performance.now() - last);
}, 10);
let last = performance.now();

const started = performance.now();
buildReport(rows);
const duration = performance.now() - started;
clearInterval(timer);

console.log(`report: ${duration.toFixed(0)}ms, worst event loop delay: ${maxDelay.toFixed(0)}ms`);
```

Run it with `bun scripts/probe.ts`. A worst-case loop delay close to the total duration means the work is fully blocking and the event loop was frozen for its whole extent — that is your green light to offload. A small delay with a long duration means the function awaits internally and the problem is elsewhere.

### Step 2: Move one CPU-bound function into a Bun worker

Bun runs a worker's TypeScript entry directly — no bundling, no `ts-node`, no loader flags. The worker files sit next to the code they serve and import the same modules as the main thread.

```typescript
// src/jobs/report.worker.ts
import { parentPort } from "node:worker_threads";
import { buildReport, type Row } from "./report";

parentPort?.on("message", (message: { id: string; rows: Row[] }) => {
  try {
    parentPort?.postMessage({ id: message.id, ok: true, value: buildReport(message.rows) });
  } catch (error) {
    parentPort?.postMessage({
      id: message.id,
      ok: false,
      error: error instanceof Error ? error.message : String(error),
    });
  }
});
```

The parent side resolves the worker path with `import.meta.url`, which works identically in a source checkout and in a compiled binary:

```typescript
// scripts/one-off.ts
import { Worker } from "node:worker_threads";

const worker = new Worker(new URL("../src/jobs/report.worker.ts", import.meta.url));

worker.on("message", (result) => {
  console.log(`ok=${result.ok}`);
  worker.terminate();
});

worker.postMessage({ id: crypto.randomUUID(), rows: [{ account: "a", amount: 1 }] });
```

At this point the work is genuinely off the event loop, but the lifecycle is hand-managed. Step 4 replaces this with a pool.

### Step 3: Design a typed message protocol

Put the contract in one module and import it from both sides. The discriminator makes routing explicit and keeps the payloads structured-clone-safe.

```typescript
// src/workers/protocol.ts
export type TaskRequest =
  | { kind: "render-report"; id: string; rows: ReportRow[] }
  | { kind: "hash-verify"; id: string; password: string; hash: string }
  | { kind: "thumbnail"; id: string; bytes: Uint8Array; width: number };

export type TaskKind = TaskRequest["kind"];

export type TaskResult =
  | { id: string; ok: true; value: unknown; durationMs: number }
  | { id: string; ok: false; error: string; stack?: string };

export interface ReportRow {
  account: string;
  amount: number;
}
```

Notice what is absent: no database clients, no `Request` objects, no logger instances. Everything the worker needs to do its job is either in the payload or loaded from the environment inside the worker. That constraint is what makes the pool testable and the protocol replayable.

### Step 4: Build a fixed-size worker pool

The pool owns worker lifecycle, dispatch, correlation, and result routing. Workers are created once, stay warm, and take one task at a time.

```typescript
// src/workers/pool.ts
import { Worker } from "node:worker_threads";
import { availableParallelism } from "node:os";
import type { TaskRequest, TaskResult } from "./protocol";

interface Pending {
  resolve: (value: unknown) => void;
  reject: (error: Error) => void;
}

export class WorkerPool {
  #workers: Worker[] = [];
  #idle: Worker[] = [];
  #queue: Array<{ task: TaskRequest; pending: Pending }> = [];
  #inFlight = new Map<string, Pending>();
  #closed = false;

  constructor(
    private readonly script: URL,
    private readonly size = Math.max(1, availableParallelism() - 1),
    private readonly maxQueue = 200,
  ) {
    for (let i = 0; i < this.size; i += 1) this.#spawn();
  }

  #spawn(): void {
    const worker = new Worker(this.script);
    worker.on("message", (message: TaskResult) => {
      const pending = this.#inFlight.get(message.id);
      this.#inFlight.delete(message.id);
      if (message.ok) pending?.resolve(message.value);
      else pending?.reject(new Error(message.error));
      this.#idle.push(worker);
      this.#drain();
    });
    worker.on("error", (error: Error) => this.#retire(worker, error));
    worker.on("exit", (code: number) => {
      if (code !== 0) this.#retire(worker, new Error(`worker exited with code ${code}`));
    });
    this.#workers.push(worker);
    this.#idle.push(worker);
  }

  #drain(): void {
    while (this.#queue.length > 0 && this.#idle.length > 0) {
      const worker = this.#idle.pop() as Worker;
      const next = this.#queue.shift() as { task: TaskRequest; pending: Pending };
      worker.postMessage(next.task);
    }
  }

  #retire(worker: Worker, error: Error): void {
    this.#workers = this.#workers.filter((candidate) => candidate !== worker);
    this.#idle = this.#idle.filter((candidate) => candidate !== worker);
    for (const [id, pending] of this.#inFlight) {
      pending.reject(new Error(`worker failed while running ${id}: ${error.message}`));
      this.#inFlight.delete(id);
    }
    if (!this.#closed) this.#spawn();
  }
}
```

One subtlety worth calling out: `#retire` rejects every in-flight task on that worker. Since a worker handles one task at a time, the map normally holds a single entry per worker, but rejecting all of them is the safe superset — a crashed worker must not leave a caller hanging.

### Step 5: Add backpressure, timeouts, and cancellation

Dispatch enforces the queue cap and the deadline. Timeout handling terminates the worker rather than waiting, because a task that has blown its budget is untrustworthy by definition.

```typescript
  run<T>(task: TaskRequest, timeoutMs = 15_000): Promise<T> {
    if (this.#closed) return Promise.reject(new Error("pool is closed"));
    if (this.#queue.length >= this.maxQueue) {
      return Promise.reject(new Error(`pool saturated at ${this.maxQueue} queued tasks`));
    }

    return new Promise<T>((resolve, reject) => {
      const timer = setTimeout(() => {
        this.#inFlight.delete(task.id);
        reject(new Error(`task ${task.kind} exceeded ${timeoutMs}ms`));
      }, timeoutMs);

      const pending: Pending = {
        resolve: (value) => {
          clearTimeout(timer);
          resolve(value as T);
        },
        reject: (error) => {
          clearTimeout(timer);
          reject(error);
        },
      };

      this.#inFlight.set(task.id, pending);
      this.#queue.push({ task, pending });
      this.#drain();
    });
  }
```

Callers now get a fast, typed rejection instead of a hung request. Map the saturation error to `503 Service Unavailable` with `Retry-After` in the HTTP layer, and the timeout error to `504`, so upstream retries behave sensibly.

### Step 6: Share large buffers without copying

For a HTTP upload pipeline that produces thumbnails, transfer the buffer instead of cloning it. The transfer list is the second argument to `postMessage`; the sending side loses access, which is exactly what you want for a one-shot buffer.

```typescript
// src/routes/thumbnail.ts
export async function handleUpload(request: Request, pool: WorkerPool): Promise<Response> {
  const bytes = new Uint8Array(await request.arrayBuffer());
  if (bytes.byteLength > 25 * 1024 * 1024) {
    return new Response("payload too large", { status: 413 });
  }

  const id = crypto.randomUUID();
  try {
    const value = await pool.run<Uint8Array>(
      { kind: "thumbnail", id, bytes, width: 320 },
      10_000,
    );
    return new Response(value, {
      headers: { "content-type": "image/webp", "content-length": String(value.byteLength) },
    });
  } catch (error) {
    return new Response((error as Error).message, { status: 503 });
  }
}
```

Inside the pool's `#drain`, pass the transfer list when the task carries a buffer:

```typescript
const transfer: Transferable[] = "bytes" in next.task ? [next.task.bytes.buffer] : [];
worker.postMessage(next.task, transfer);
```

For progress reporting on long tasks, a `SharedArrayBuffer` counter plus `Atomics.add` from the worker and `Atomics.load` from the main thread avoids a message per progress tick:

```typescript
const progress = new Int32Array(new SharedArrayBuffer(4));
const percent = Math.round((Atomics.load(progress, 0) / total) * 100);
// Inside the worker: Atomics.add(progressView, 0, chunk.length)
```

### Step 7: Propagate errors and recover from worker crashes

Handle three failure classes explicitly: task-level exceptions (the worker caught it and returned `ok: false`), runtime-level errors (an unhandled rejection or a native crash in the worker), and exits with a non-zero code. The pool in Step 4 listens for all three. Add one more layer at the call site so a repeatedly failing task kind does not consume the whole pool:

```typescript
// src/workers/guard.ts
const failures = new Map<string, number>();

export function shouldAttempt(kind: string): boolean {
  return (failures.get(kind) ?? 0) < 20;
}

export function recordFailure(kind: string): void {
  failures.set(kind, (failures.get(kind) ?? 0) + 1);
}

export function recordSuccess(kind: string): void {
  failures.delete(kind);
}
```

A simple consecutive-failure breaker is enough for most services: it stops a poison payload from spinning through every worker while leaving the pool available for healthy task kinds.

### Step 8: Drain and shut down gracefully

On `SIGTERM`, stop accepting work, let in-flight tasks finish within a bounded window, then terminate the workers. `worker.terminate()` resolves a promise, so shutdown is awaitable and safe to place in a signal handler.

```typescript
  async close(graceMs = 10_000): Promise<void> {
    this.#closed = true;
    const deadline = Date.now() + graceMs;

    while (this.#inFlight.size > 0 && Date.now() < deadline) {
      await Bun.sleep(50);
    }

    for (const queued of this.#queue) {
      queued.pending.reject(new Error("pool shutting down"));
    }
    this.#queue = [];

    await Promise.all(this.#workers.map((worker) => worker.terminate()));
    this.#workers = [];
    this.#idle = [];
  }
```

Wire it into the process lifecycle next to the HTTP server's own shutdown so connections and tasks drain together:

```typescript
// src/server.ts
const pool = new WorkerPool(new URL("./workers/task.worker.ts", import.meta.url));

process.on("SIGTERM", async () => {
  await server.stop();
  await pool.close();
  process.exit(0);
});
```

Queued-but-unstarted tasks are rejected immediately: they have not begun, so there is nothing to lose by failing them, and pretending to finish them would extend the shutdown past the orchestrator's kill window.

### Step 9: Scale HTTP across cores with `reusePort`

Workers do not increase connection throughput. When the bottleneck is request rate rather than a specific job, run several Bun processes on the same port and let the kernel balance them:

```typescript
// src/server.ts
const server = Bun.serve({
  port: Number(process.env.PORT ?? 3000),
  reusePort: true,
  async fetch(request) {
    const url = new URL(request.url);
    if (url.pathname === "/health") return Response.json({ ok: true });
    return new Response("not found", { status: 404 });
  },
});

console.log(`listening on ${server.port} with reusePort, pid ${process.pid}`);
```

Every process must set `reusePort: true` and run as the same user; `SO_REUSEPORT` refuses cross-user binding. A supervisor — PM2 in `cluster` mode, systemd template units, or one Kubernetes replica per core — starts N processes. Verify distribution rather than assuming it:

```bash
for i in 1 2 3 4; do bun run src/server.ts & done
hey -z 10s -c 200 http://127.0.0.1:3000/health
```

Use `Bun.isMainThread` when a module is imported by both server and worker code and must behave differently — for example, only the main thread should open the HTTP listener:

```typescript
if (Bun.isMainThread && process.env.ROLE !== "worker") {
  Bun.serve({ port: 3000, reusePort: true, fetch: handleRequest });
}
```

Remember that each process carries its own heap. Four processes on a 512 MB container will be killed by the OOM killer long before they saturate four cores; `bun --smol` reduces per-process footprint at some throughput cost, and is worth measuring when the container limit is tight.

### Step 10: Benchmark, then wire the guardrail into CI

Compare the serial path and the pooled path under identical inputs, and assert on the property you actually care about — event loop responsiveness, not raw throughput alone.

```typescript
// bench/pool.bench.ts
import { WorkerPool } from "../src/workers/pool";

const pool = new WorkerPool(new URL("../src/workers/task.worker.ts", import.meta.url), 3);
const rows = Array.from({ length: 200_000 }, (_, i) => ({ account: `a-${i % 500}`, amount: i }));

let worstDelay = 0;
let tick = performance.now();
const timer = setInterval(() => {
  const now = performance.now();
  worstDelay = Math.max(worstDelay, now - tick);
  tick = now;
}, 10);

const started = performance.now();
await Promise.all(
  Array.from({ length: 4 }, (_, i) => pool.run({ kind: "render-report", id: `t-${i}`, rows })),
);
clearInterval(timer);

console.log(`wall: ${(performance.now() - started).toFixed(0)}ms, worst delay: ${worstDelay.toFixed(0)}ms`);
await pool.close();
```

Run it with `bun bench/pool.bench.ts`. The expected shape is four report renders completing in roughly the time of two serial renders on three workers, with worst event loop delay staying in the low tens of milliseconds. If delay stays high, the payload copy is the bottleneck — move to transfers from Step 6. If wall time barely improves, the tasks are not CPU-bound and you are solving the wrong problem. Record both numbers as a baseline and re-run the benchmark in CI on payload-shape changes, so a regression in the protocol surfaces as a failed check rather than as a production incident.

## Conclusion

Bun's single-threaded model is the source of both its speed and its ceiling. Worker threads raise that ceiling for CPU-bound work, `Bun.spawn` handles work that belongs to native tools, and `reusePort` processes scale connection throughput across cores. The pool in this guide is deliberately small — a fixed set of warm workers, a typed protocol, a bounded queue, hard deadlines, error propagation, and an awaitable shutdown. Those six properties are what separate a pool that survives traffic spikes from one that turns a slow endpoint into an outage.
