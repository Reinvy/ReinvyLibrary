---
title: "Building a Background Job Queue with Elysia.js and Redis Streams"
description: "Design a durable, at-least-once job queue for Elysia.js using Redis Streams consumer groups, with idempotency, backoff retries, dead letter routing, and graceful shutdown."
category: "backend"
technology: "elysiajs"
difficulty: "advanced"
type: "tutorial"
locale: "en"
---

# Building a Background Job Queue with Elysia.js and Redis Streams

## Summary

This tutorial builds a complete background job system for an Elysia.js API backed by Redis Streams. You will model a typed job envelope, enqueue work from HTTP handlers without blocking the response, consume jobs with consumer groups, recover jobs from crashed workers using `XAUTOCLAIM`, make handlers idempotent, retry with exponential backoff, route exhausted jobs to a dead letter stream, and shut workers down without losing in-flight work.

By the end you will have a small but production-shaped queue: a producer module, an Elysia plugin that exposes it, a standalone worker process, and the operational commands to inspect and repair the queue.

## Target Audience

- Backend developers who already ship Elysia.js APIs and need to move slow work off the request path.
- Full-stack TypeScript developers moving from a single Bun process to a worker topology.
- Engineers evaluating whether a managed queue service is necessary before adding infrastructure.

This tutorial assumes an intermediate-to-advanced comfort level with TypeScript, async control flow, and Redis basics.

## Prerequisites

- Bun 1.2 or newer installed (the examples use Bun's native Redis client and Bun's test runner).
- Redis 6.2 or newer running locally. Redis 7 is recommended because `XAUTOCLAIM` behavior and stream trimming are more predictable.
- Working knowledge of Elysia.js route definitions, plugins, and `decorate`.
- A running Elysia project with `elysia` and `@elysiajs/cors` already installed.
- Familiarity with Docker Compose if you want to run the local Redis instance from the provided stack.

## Learning Objectives

By the end of this tutorial, you will be able to:

- Explain why Redis Streams with consumer groups is a better fit than a list-based queue for multi-worker consumption.
- Write a typed producer that enqueues jobs from an Elysia route with a single round trip.
- Consume a stream with a named consumer group and correctly acknowledge only after the side effect commits.
- Recover orphaned jobs from dead consumers using pending entry inspection and `XAUTOCLAIM`.
- Make job handlers idempotent so at-least-once delivery does not produce duplicated side effects.
- Implement exponential backoff with a delayed sorted set and route exhausted jobs to a dead letter stream.
- Wire graceful shutdown so `SIGTERM` stops new reads while in-flight jobs finish.

## Context and Motivation

An HTTP request has a budget measured in tens of milliseconds, but real work — sending email, generating a PDF, syncing to an external API, reindexing a search document — routinely takes seconds and sometimes fails. Doing that work inside the route handler couples user latency to a third-party's worst day: one slow provider turns every checkout request into a timeout, and a process restart silently drops whatever was half-finished.

The usual first fix is a fire-and-forget promise inside the handler. That trades one problem for two: there is no record of the job once the process dies, and there is no way to retry, inspect, or replay it.

A durable queue fixes both. The handler writes a job record and returns; a separate worker consumes the record, retries it on failure, and leaves an audit trail. Redis Streams are an attractive transport for this because they are append-only, support multiple independent consumer groups, keep per-consumer pending lists, and are already present in most stacks that cache anything. That means one less moving part than adding a broker, while still giving you the delivery guarantees a list-based `LPUSH`/`BRPOP` queue cannot: with a list, a worker that crashes mid-job takes the job with it, because `BRPOP` removes the element before the work is done. Streams leave the entry in the group's pending list until it is explicitly acknowledged, so a crashed worker's work is recoverable.

## Core Content

### Why Heavy Work Belongs Outside the Request Handler

A route handler should do three things: validate input, persist the intent, and return quickly. Everything else is a candidate for the queue. The decision rule that holds up in practice is about reversibility rather than duration: if the work calls a third party, sends something to a human, or produces an artifact that is expensive to recompute, it belongs in a job, even when it usually takes 80 milliseconds. Those are exactly the operations that fail at the worst moment.

Queuing also changes your failure semantics for the better. A failed email no longer means a 500 to the customer; it means a retry counter that increments while the customer sees a successful response. That is a deliberate trade: you accept eventual consistency on the side effect in exchange for predictable latency and a replayable record.

### Redis Streams as a Durable Job Transport

A stream is an append-only log of entries, each with an auto-generated ID and a flat field map. Three capabilities make it a queue rather than just a log.

- Consumer groups let several workers share one stream. Each group tracks its own position and its own pending entries, so adding a worker never duplicates work across the group.
- The pending entries list (PEL) records what each consumer has read but not acknowledged. This is the core difference from a list: delivery is a lease, not a deletion.
- Blocking reads with `BLOCK` give you push-like latency without polling in a tight loop, and `COUNT` lets a single read fetch a batch for amortized round trips.

The practical consequences matter more than the mechanics. Because the PEL survives a worker crash, a supervisor or a sibling worker can reclaim the abandoned entries. Because a group position is explicit, replaying a stream from a chosen ID is a supported operation rather than a manual data surgery. And because groups are independent, you can add a second group later for analytics without disturbing the primary worker group.

The trade-off is at-least-once delivery. A worker can finish a side effect and then crash before acknowledging, so the job will be delivered again. Every handler in this design must therefore be idempotent, which the next sections build in explicitly.

### Modeling the Job Envelope

Do not put raw payloads into the stream. Wrap every job in an envelope that carries the metadata the worker needs to make routing decisions: a unique job ID, the job name, the payload, the attempt count, and the enqueue timestamp. Two extra fields are worth the bytes: an `idempotencyKey` that identifies the business operation, and a `traceId` so worker logs can be joined to the request that created the job.

Keeping the envelope a discriminated union on `name` is what makes the worker type-safe without runtime schema validation per job. The producer narrows on the job name, the consumer switches on the same name, and a mistyped payload fails at compile time instead of at 3 a.m.

### Producing Jobs from Elysia Routes

The producer is a single `XADD` with a `MAXLEN ~` trim so the stream does not grow without bound. The approximate trim (`~`) is intentional: exact trimming costs CPU on every write, and for a queue whose entries are acknowledged and reclaimed quickly, a few thousand extra entries are harmless.

Two rules keep the producer honest. First, enqueue after the database transaction commits, never inside it — otherwise a worker can pick up a job for a row that was rolled back. Second, treat a failed `XADD` as a failed request. If Redis is unreachable, returning 200 to the customer means silently losing the job.

Expose the producer through an Elysia plugin rather than importing a module directly into every route. A plugin with a stable `name` gives you dependency injection semantics: the route depends on a `queue` decorator, and tests can replace the plugin with an in-memory implementation without touching the route code.

### Consuming Jobs with Consumer Groups

The consumer loop is a long-poll: `XREADGROUP` with `BLOCK` and `COUNT`, process the batch, acknowledge. Two details are easy to get wrong.

- Use `>` as the stream ID in `XREADGROUP`. That token means "entries never delivered to this group". Reading with an explicit ID returns your own already-delivered entries from the PEL instead, which produces a confusing replay loop.
- Name the consumer after the pod or instance, not a constant. The PEL is keyed per consumer, so every worker sharing one name makes orphan detection meaningless.

Processing must be sequential per batch and must not run unbounded in parallel. A batch of ten is a reasonable default: it amortizes the round trip and keeps memory flat when a burst arrives. If handlers are I/O bound and you need more throughput, scale out with more worker processes rather than fanning out inside one process, because per-process concurrency weakens the shutdown guarantee.

### Acknowledgment, Reclaim, and Idempotency

`XACK` is the commit point of a job. Acknowledge after the side effect and after any state write that records it, never before. Acknowledging first and working second converts an at-least-once system into an at-most-once one, and the difference only shows up during incidents.

Crashed workers leave entries in the PEL forever unless something reclaims them. The recovery routine reads the pending summary with `XPENDING`, and for any entry idle longer than a threshold, claims it with `XAUTOCLAIM`. Claiming transfers the entry to the current consumer and restarts its idle timer, which is exactly the lease renewal you want.

Reclaim alone is not sufficient, because at-least-once means a claimed job may already have half-run. That is why idempotency belongs at the business boundary, not in the queue. The cheapest reliable pattern is a Redis key set with `SET ... NX EX` keyed on the envelope's `idempotencyKey`: the first delivery wins the key and does the work, a redelivery sees the key already present and exits as a no-op. For writes that touch a database, back the same idea with a unique constraint on the idempotency key so correctness does not depend on Redis staying up.

### Retries with Backoff and Dead Letter Routing

A failing job should not be re-read immediately. Immediate retries turn one degraded dependency into a hot loop that burns CPU on the worker and load on the dependency. Instead, move the job to a delayed set: a Redis sorted set where the score is the timestamp at which the job becomes eligible again. A small pump loop reads due members with `ZRANGEBYSCORE` up to `now`, removes them with `ZREM`, and re-adds them to the stream with the attempt count incremented.

Exponential backoff with jitter follows from that structure. Attempt one retries in about two seconds, attempt two in about four, attempt three in about eight, with random jitter added so a batch failure does not create a synchronized retry wave. Cap the exponent so the delays stay in a range operators can reason about.

After a configured number of attempts, stop retrying. Append the job to a dead letter stream with the final error message and the attempt history. The dead letter stream is the difference between a queue you can operate and a queue that quietly eats work: a failed job is a visible artifact you can inspect, fix, and replay with `XADD`, rather than a log line nobody reads.

### Running the Worker Beside the API

The worker is a separate process with its own entry point, not a plugin inside the web server. Colocating them is tempting for small deployments, but a CPU-heavy job then competes with request handling for the same event loop, and a deploy restarts both at once — losing in-flight jobs instead of draining them.

Two processes also give you independent scaling. Web traffic and queue depth rarely move together, so a burst of signups should not force you to add API replicas, and a slow batch job should not require more HTTP capacity.

The worker needs its own health signal. A liveness endpoint that only checks the process is alive will pass while the worker is stuck in a blocking read against a broken connection. Expose a heartbeat key in Redis refreshed after every loop iteration, and let your platform's health check fail when the heartbeat goes stale.

### Operating the Queue in Production

Four numbers cover most operational needs: stream length (`XLEN`), pending count per group, oldest pending idle time, and dead letter length. The first three detect a stuck consumer or a throughput shortfall; the fourth detects a broken handler that the retry policy is hiding.

Alert on the oldest pending idle time rather than on pending count. A steady pending count of fifty is normal during a burst. A single entry idle for ten minutes means a worker claimed it and never finished — the signature of a crash, a hung socket, or a job that needs a timeout.

Trimming deserves a deliberate policy. Approximate trimming on write is fine for the live stream, but acknowledge that you are giving up exact retention. If you need an audit trail, keep the dead letter stream untrimmed and written to durable storage instead.

Finally, version your job names. Once a job is in the stream it will be consumed by whatever worker code is deployed when it is read, including the previous version during a rolling deploy. Removing a handler while old jobs still exist is how queues start throwing "unknown job" errors at 2 a.m.

## Code Examples

The layout below is a complete, runnable shape for the design. Each block is a separate file.

### Project Layout

```text
src/
  redis.ts            # shared Redis client
  queue/
    types.ts          # job envelope and job map
    producer.ts       # XADD wrapper
    consumer.ts       # worker loop with reclaim and retry
    plugin.ts         # Elysia plugin exposing the producer
  routes/
    orders.ts         # route that enqueues work
  worker.ts           # worker entry point
```

### Typed Job Envelope

```typescript
// src/queue/types.ts
export type JobName =
  | "order.confirmation"
  | "invoice.generate"
  | "search.reindex"

export type JobPayloads = {
  "order.confirmation": { orderId: string; email: string }
  "invoice.generate": { orderId: string; format: "pdf" | "csv" }
  "search.reindex": { productId: string }
}

export type JobEnvelope<K extends JobName = JobName> = {
  id: string
  name: K
  payload: JobPayloads[K]
  attempts: number
  enqueuedAt: string
  idempotencyKey: string
  traceId: string
}

export const STREAM = "jobs:ready"
export const GROUP = "jobs:workers"
export const DELAYED = "jobs:delayed"
export const DEAD = "jobs:dead"
export const MAX_ATTEMPTS = 5

export function isJobName(value: string): value is JobName {
  return ["order.confirmation", "invoice.generate", "search.reindex"].includes(value)
}
```

### Redis Client

```typescript
// src/redis.ts
import { RedisClient } from "bun"

export const redis = new RedisClient(process.env.REDIS_URL ?? "redis://127.0.0.1:6379")

export async function ensureGroup() {
  try {
    await redis.send("XGROUP", "CREATE", "jobs:ready", "jobs:workers", "0", "MKSTREAM")
  } catch (error) {
    // BUSYGROUP means the group already exists, which is the normal steady state
    if (!String(error).includes("BUSYGROUP")) throw error
  }
}
```

### Producer

```typescript
// src/queue/producer.ts
import { redis, ensureGroup } from "../redis"
import {
  type JobName,
  type JobPayloads,
  type JobEnvelope,
  STREAM,
} from "./types"

export async function enqueue<K extends JobName>(
  name: K,
  payload: JobPayloads[K],
  options: { idempotencyKey: string; traceId: string },
): Promise<string> {
  await ensureGroup()

  const envelope: JobEnvelope<K> = {
    id: crypto.randomUUID(),
    name,
    payload,
    attempts: 0,
    enqueuedAt: new Date().toISOString(),
    idempotencyKey: options.idempotencyKey,
    traceId: options.traceId,
  }

  const entryId = await redis.send(
    "XADD",
    STREAM,
    "MAXLEN",
    "~",
    "200000",
    "*",
    "job",
    JSON.stringify(envelope),
  )

  return String(entryId)
}
```

### Elysia Plugin

```typescript
// src/queue/plugin.ts
import { Elysia } from "elysia"
import { enqueue } from "./producer"

export const queuePlugin = new Elysia({ name: "queue" }).decorate("queue", {
  enqueue,
})
```

### Enqueue Route

```typescript
// src/routes/orders.ts
import { Elysia, t } from "elysia"
import { queuePlugin } from "../queue/plugin"
import { db } from "../db"

export const orderRoutes = new Elysia({ prefix: "/orders" })
  .use(queuePlugin)
  .post(
    "/",
    async ({ body, queue, set }) => {
      // Write first, then enqueue: a job for a rolled-back row must never exist
      const order = await db.orders.create({
        data: { email: body.email, total: body.total },
      })

      await queue.enqueue(
        "order.confirmation",
        { orderId: order.id, email: order.email },
        { idempotencyKey: `order-confirmation:${order.id}`, traceId: crypto.randomUUID() },
      )

      set.status = 202
      return { orderId: order.id, status: "queued" }
    },
    { body: t.Object({ email: t.String({ format: "email" }), total: t.Number() }) },
  )
```

### Worker Loop

```typescript
// src/queue/consumer.ts
import { redis } from "../redis"
import {
  type JobEnvelope,
  type JobName,
  GROUP,
  STREAM,
  DELAYED,
  MAX_ATTEMPTS,
  isJobName,
} from "./types"

type Handler<K extends JobName> = (payload: JobEnvelope<K>["payload"], job: JobEnvelope<K>) => Promise<void>

const handlers: { [K in JobName]: Handler<K> } = {
  "order.confirmation": async (payload) => {
    await sendConfirmationEmail(payload.email, payload.orderId)
  },
  "invoice.generate": async (payload) => {
    await renderInvoice(payload.orderId, payload.format)
  },
  "search.reindex": async (payload) => {
    await reindexProduct(payload.productId)
  },
}

export async function runBatch(consumer: string): Promise<number> {
  const response = (await redis.send(
    "XREADGROUP",
    "GROUP", GROUP, consumer,
    "COUNT", "10",
    "BLOCK", "5000",
    "STREAMS", STREAM, ">",
  )) as Array<[string, Array<[string, string[]]>]> | null

  if (!response) return 0

  const entries = response[0][1]
  for (const [entryId, fields] of entries) {
    const raw = fields[fields.indexOf("job") + 1]
    await handleEntry(consumer, entryId, raw)
  }

  return entries.length
}

async function handleEntry(consumer: string, entryId: string, raw: string) {
  const job = JSON.parse(raw) as JobEnvelope

  if (!isJobName(job.name)) {
    await redis.send("XACK", STREAM, GROUP, entryId)
    await redis.send("XADD", "jobs:dead", "*", "job", raw, "error", `unknown job name: ${job.name}`)
    return
  }

  // Idempotency gate: the first delivery to win this key performs the side effect
  const claimed = await redis.send(
    "SET", `jobs:done:${job.idempotencyKey}`, consumer, "NX", "EX", "86400",
  )

  if (claimed === null) {
    await redis.send("XACK", STREAM, GROUP, entryId)
    return
  }

  try {
    await (handlers[job.name] as Handler<JobName>)(job.payload, job)
    await redis.send("XACK", STREAM, GROUP, entryId)
  } catch (error) {
    await scheduleRetry(job, String(error))
    await redis.send("XACK", STREAM, GROUP, entryId)
  }
}

async function scheduleRetry(job: JobEnvelope, error: string) {
  const attempts = job.attempts + 1

  if (attempts >= MAX_ATTEMPTS) {
    await redis.send("XADD", "jobs:dead", "*", "job", JSON.stringify(job), "error", error)
    return
  }

  const backoffMs = Math.min(2 ** attempts * 1000, 60000)
  const jitterMs = Math.floor(Math.random() * 1000)
  const dueAt = Date.now() + backoffMs + jitterMs

  await redis.send(
    "ZADD", DELAYED, String(dueAt), JSON.stringify({ ...job, attempts }),
  )
}
```

### Delayed Retry Pump

```typescript
// src/queue/delayed.ts
import { redis } from "../redis"
import { STREAM, DELAYED } from "./types"

export async function pumpDelayed(): Promise<number> {
  const due = (await redis.send(
    "ZRANGEBYSCORE", DELAYED, "-inf", String(Date.now()), "LIMIT", "0", "100",
  )) as string[]

  let promoted = 0
  for (const member of due) {
    const removed = await redis.send("ZREM", DELAYED, member)
    if (Number(removed) === 0) continue // another pump already claimed it
    await redis.send("XADD", STREAM, "*", "job", member)
    promoted += 1
  }

  return promoted
}
```

### Orphan Reclaim

```typescript
// src/queue/reclaim.ts
import { redis } from "../redis"
import { GROUP, STREAM } from "./types"

export async function reclaimIdle(consumer: string, idleMs = 60000): Promise<number> {
  const result = (await redis.send(
    "XAUTOCLAIM", STREAM, GROUP, consumer, String(idleMs), "0-0", "COUNT", "20",
  )) as [string, Array<[string, string[]]>, string[]]

  const claimed = result[1] ?? []
  // Claimed entries keep their original attempt count: process them like a fresh delivery
  return claimed.length
}
```

### Graceful Shutdown Wiring

```typescript
// src/worker.ts
import { redis } from "./redis"
import { runBatch } from "./queue/consumer"
import { pumpDelayed } from "./queue/delayed"
import { reclaimIdle } from "./queue/reclaim"

const consumer = `worker-${process.env.HOSTNAME ?? crypto.randomUUID()}`
const abort = new AbortController()

for (const signal of ["SIGTERM", "SIGINT"] as const) {
  process.on(signal, () => {
    // Stop reading new entries; the current batch finishes before exit
    abort.abort()
  })
}

async function main() {
  while (!abort.signal.aborted) {
    try {
      await runBatch(consumer)
      await reclaimIdle(consumer)
      await pumpDelayed()
      // Heartbeat so the platform can tell a hung worker from a busy one
      await redis.send("SET", `jobs:heartbeat:${consumer}`, String(Date.now()), "EX", "30")
    } catch (error) {
      console.error("worker loop error", error)
      await Bun.sleep(1000)
    }
  }

  console.log("worker drained, exiting")
  redis.close()
}

main()
```

### Local Development Stack

```bash
# Start Redis with stream-friendly defaults
docker run --rm -p 6379:6379 redis:7-alpine \
  redis-server --appendonly yes --appendfsync everysec

# Run the API and the worker as separate processes
bun run --watch src/index.ts
bun run --watch src/worker.ts
```

```bash
# Inspect the queue
redis-cli XLEN jobs:ready
redis-cli XPENDING jobs:ready jobs:workers
redis-cli XAUTOCLAIM jobs:ready jobs:workers worker-diagnostic 60000 0-0 COUNT 10
redis-cli ZCARD jobs:delayed
redis-cli XLEN jobs:dead
redis-cli XRANGE jobs:dead - + COUNT 3
```

## Key Insights

- Acknowledge last, always: `XACK` is the job's commit point. Acknowledging before the side effect silently downgrades at-least-once delivery into at-most-once and hides losses until an incident.
- Idempotency is a business constraint, not a queue feature: the `SET ... NX EX` gate plus a database unique constraint on the idempotency key is what makes redelivery safe.
- Name consumers per instance: a shared consumer name collapses every worker into one pending entry list, which makes orphan detection impossible.
- Retries belong in a delayed sorted set: immediate re-reads turn a degraded dependency into a hot loop; a score-based set gives exponential backoff with jitter for almost no code.
- Enqueue after commit, never inside the transaction: a job referencing a rolled-back row is a guaranteed incident with a confusing stack trace.
- Run the worker as its own process: sharing an event loop with HTTP handlers couples queue throughput to request load and turns every deploy into dropped in-flight work.
- Watch the oldest pending idle time: pending count spikes are normal during bursts, but one entry idle for ten minutes is a stuck or crashed consumer.
- Bound the stream with approximate trimming: `MAXLEN ~` keeps memory flat while accepting that retention is approximate; store anything you need to audit in the dead letter stream instead.

## Next Steps

- Add per-job timeouts with `AbortSignal.timeout` inside handlers so a hung dependency cannot hold a pending entry forever.
- Layer priority by splitting into two streams (`jobs:high`, `jobs:default`) and reading high priority first in each loop iteration.
- Move the queue into its own Elysia plugin package with an in-memory test double so route tests never need Redis.
- Explore the Elysia.js Production Patterns Guide for graceful shutdown, health checks, and deployment topology around this worker design.
- Study the Elysia.js Performance Tuning and Benchmarking Guide before scaling workers, so you change throughput based on measurement rather than assumption.

## Conclusion

A durable job queue is mostly a set of explicit decisions about failure. Redis Streams give you the primitives that make those decisions expressible — a group position, a pending list, a reclaim verb — but the guarantees come from how you use them: enqueue after commit, acknowledge after the side effect, gate redelivery with an idempotency key, delay retries, and route exhausted jobs somewhere a human will see them.

The resulting system is small enough to run on one Redis instance and shaped correctly enough to grow: more workers means more processes with unique consumer names, and the same reclaim routine is what keeps the queue honest when any of them dies.
