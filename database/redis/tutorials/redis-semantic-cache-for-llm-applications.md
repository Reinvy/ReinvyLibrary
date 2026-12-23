---
title: "Building a Semantic Cache for LLM Applications with Redis"
description: "A production-focused tutorial on caching LLM responses by meaning: a Redis vector index over embeddings, similarity-threshold calibration, tenant and model namespacing, freshness limits, and hit-rate instrumentation."
category: "database"
technology: "redis"
difficulty: "advanced"
type: "tutorial"
locale: "en"
---

# Building a Semantic Cache for LLM Applications with Redis

## Summary

When your application asks a language model the same question in three slightly different wordings, an exact-match cache stores three separate answers and pays for three completions. This tutorial builds a semantic cache on Redis that answers by meaning instead of by string equality: it embeds the incoming prompt, searches a Redis vector index for a previously answered prompt that is close enough, and returns the stored answer while reporting the similarity that justified the hit. Along the way you will create the index schema, calibrate a similarity threshold against a labelled probe set, scope entries by tenant, model, and prompt version, bound staleness, and instrument the hit rate so the cache proves its own value.

## Target Audience

- Backend engineers adding a caching layer in front of an LLM API and tired of exact-match coincidences.
- Platform engineers who want to cut completion spend without re-architecting the application.
- Intermediate to advanced developers comfortable with Node.js, TypeScript, async/await, and basic Redis commands.

## Prerequisites

- Working knowledge of Redis hashes and key expiry (`HSET`, `EXPIRE`, `SCAN`).
- A Redis 8 instance (or Redis Stack) with the query engine available: `docker run --rm -p 6379:6379 redis:8-alpine`.
- Node.js 20 or newer with the `redis` (node-redis v4) and `express` packages.
- An embeddings provider, for example an OpenAI API key with access to `text-embedding-3-small` (1536 dimensions).
- Familiarity with vectors, cosine similarity, and the idea of nearest-neighbour search.

## Learning Objectives

By the end of this tutorial, you will be able to:

- Explain why exact-match caching hits a low ceiling on natural-language traffic and quantify what a semantic cache adds.
- Create a Redis vector index over hash documents with tag, numeric, and vector fields.
- Write a KNN query that filters by tenant, model, and prompt version before ranking by distance.
- Calibrate a similarity threshold from a labelled probe set instead of guessing a number.
- Bound staleness with both key expiry and a freshness filter, and invalidate entries per tenant without scanning keys.
- Instrument hits, misses, distance distribution, and estimated savings, and degrade gracefully when the cache is unavailable.

## Context and Motivation

A single LLM completion costs orders of magnitude more than a Redis round trip, and a large share of production questions are repeats with different surface wording. "How do I reset my password?", "how can I reset my password" and "I forgot my password, how to reset it" are three distinct keys for a string cache and one intent for a human reader. On support, documentation, and internal knowledge-assistant traffic, the same handful of intents arrives thousands of times a day.

The obvious remedy, exact-match caching keyed on the prompt, is trivial to build and nearly useless on its own: it captures only byte-identical repetition, which is a small fraction of real traffic. The stronger remedy is to store the prompt's embedding next to the answer and retrieve by vector similarity — but a semantic cache brings its own failure mode: retrieving the answer to a *similar-sounding* question that needed a different answer. "What is my current plan?" and "What is the price of the Pro plan?" sit close together in embedding space and must not share a cached answer.

So the engineering problem is not "add a vector index". It is: build the index, then make the decision to serve a cached answer conservative, measurable, and reversible. This tutorial treats the threshold, the namespacing, and the metrics as first-class components rather than afterthoughts.

## Core Content

### Why Exact-Match Caching Fails for LLM Traffic

An exact-match cache is a dictionary lookup on the prompt string. Its hit rate is bounded by the fraction of traffic that repeats a prompt verbatim. In practice three effects keep that fraction low:

- **Surface variation**: case, punctuation, filler words, typos, and word order change the key without changing the intent.
- **Template drift**: a prompt template edited last week misses every entry created before the edit, even though the question underneath is the same.
- **Multi-turn context**: the same question inside a longer conversation arrives with a different prefix and never matches.

Semantic caching trades a bounded amount of accuracy for a large gain in hit rate: instead of asking "is this the same string?", it asks "is this close enough in meaning, and did it come from the same context?" The second question needs guardrails — a distance cutoff, namespace filters, and a freshness window — because "close enough" is a tunable decision, not a fact.

### How a Semantic Cache Decides to Hit

The lookup path has four stages, each of which can reject a candidate. All four must accept before an answer is served:

- **Embedding**: turn the incoming prompt into a fixed-length float vector using the same model that produced the cached vectors.
- **Prefilter**: restrict the candidate set to documents whose tags match the caller's tenant, model, and prompt version, and whose creation time is inside the freshness window.
- **Nearest neighbour**: rank the surviving candidates by cosine distance using the index's KNN search, requesting a small `k` (three is usually enough to inspect a few candidates).
- **Threshold gate**: accept the closest candidate only if its distance is at or below the calibrated cutoff; otherwise treat the request as a miss and call the model.

The last stage is where most semantic cache implementations go wrong. A vector index always returns *something*; the nearest neighbour of an unrelated question is still a neighbour, just far away. Without an explicit distance gate, the cache silently serves wrong answers at a high rate, and the failure is invisible because response latencies look fine.

### The Index Schema: Hashes, Tags, and One Vector Field

The Redis query engine indexes hashes (or JSON documents) that share a key prefix. Each document holds the prompt, the answer, the metadata used for filtering, and the embedding as a raw `FLOAT32` blob. The schema matters more than the query, because field types determine what can be filtered:

- `TEXT` for the original prompt, useful for debugging and for hybrid keyword checks.
- `NOINDEX` for the stored answer text: you retrieve it, you never filter on it, and skipping indexing saves memory.
- `TAG` for `tenant`, `model`, and `promptVersion` — tag fields support exact-match filters such as `@tenant:{acme}` inside a KNN query.
- `NUMERIC` with `SORTABLE` for `createdAt`, so a range filter can enforce a hard staleness ceiling.
- `VECTOR` with `TYPE FLOAT32`, a fixed dimension matching your embedding model, and `DISTANCE_METRIC COSINE`.

Cosine distance in Redis is reported as `1 - cosine similarity`, so a distance of `0` means identical direction and `2` means opposite. That is why the threshold in the code below reads as "accept at most 0.10", which corresponds to a cosine similarity of at least 0.90.

Choose the algorithm deliberately: `FLAT` gives exact recall by scanning every vector, which is fine up to a few tens of thousands of entries and is the right default for a probe or staging environment; `HNSW` builds a graph for sub-millisecond lookups at millions of entries, at the cost of approximate recall and extra memory. Both support a runtime `EF_RUNTIME` parameter inside the KNN clause to trade recall for latency per query.

### Embedding Dimensions Drive the Memory Budget

Every cached entry stores a full embedding, so dimensions dominate the memory footprint. A 1536-dimension `float32` vector is 6,144 bytes — about 6 KB — before the stored answer text. One million entries is therefore roughly 6 GB of vectors alone, plus the HNSW graph and the answer strings.

Two levers keep this honest. First, pick a smaller embedding model when the domain tolerates it: a 384-dimension model uses 1.5 KB per entry, a fourfold reduction. Second, some hosted models accept a `dimensions` argument (the `text-embedding-3` family does) that truncates the output. If you change the dimension, you must rebuild the index, because the `DIM` attribute is fixed at index creation time — plan the dimension before the first entry, not after the first million.

### Calibrating the Threshold With a Labelled Probe Set

A threshold picked by feel is either too loose (wrong answers from similar-sounding questions) or too tight (few hits, wasted index). Calibration is a small offline exercise that pays for itself in the first hour:

- Assemble a probe set of 100 to 300 real queries, each labelled with the intent cluster it belongs to.
- For every probe, run the KNN query against entries from *other* clusters to collect negative distances, and against entries from its own cluster to collect positive distances.
- Sweep candidate thresholds from 0.02 to 0.40 and compute the false-hit rate (negatives accepted) and the recall (positives accepted) at each step.
- Pick the largest threshold whose false-hit rate stays under your tolerance — for a customer-facing answer cache that is often under one percent, for internal documentation search perhaps five percent.
- Re-run calibration whenever the embedding model, the prompt template, or the document corpus changes materially.

Two lessons from real runs: the safe threshold depends on the embedding model, not on the domain, so never copy a number between models; and the false-hit cost is asymmetric — a miss costs one completion, a false hit costs a wrong answer shipped to a user, so tune on precision first.

### Namespacing: Tenants, Models, and Prompt Versions

Distance measures meaning, not entitlement. Without filters, a cache shared by two customers would happily answer tenant A's question with tenant B's stored answer, which is both a correctness bug and a data leak. The `tenant` tag is therefore a required part of the query, not optional.

The same reasoning applies to `model` and `promptVersion`. An answer produced by a cheaper model is often shorter than what the current configuration promises, and an answer produced by yesterday's prompt template may contradict today's instructions. Tag both, filter on both, and treat a template edit as a new namespace rather than as an invalidation event — old entries simply stop matching and expire naturally.

Filtering inside the KNN query, as opposed to post-filtering the returned neighbours, matters for correctness at scale: with post-filtering, the top `k` results may all belong to another tenant and you would wrongly conclude a miss, or worse, you would relax the filter and leak.

### Freshness, Expiry, and Invalidation

A semantic cache is a cache, not a system of record, but LLM answers still have a shelf life. Two independent controls bound staleness:

- **Key expiry**: set `EXPIRE` on each hash so Redis reclaims memory and the entry disappears from the index. Expired keys are excluded from query results, though the index accounting catches up asynchronously, so monitor index size rather than assuming instant reclamation.
- **Freshness filter**: a `@createdAt:[<since> +inf]` clause in the query enforces a hard maximum age even if the key's TTL is longer, which lets you shorten the effective window at read time without rewriting TTLs on millions of keys.

Invalidation for a single tenant is a tag filter away: run a delete over `@tenant:{acme}` matches (paged with `LIMIT`), or write new entries under a bumped `promptVersion` tag. Do not use `KEYS`; a `SCAN` loop with a `MATCH` on the tenant prefix is acceptable for an admin endpoint, and `DEL` by key is always cheaper than reindexing. If tenants occasionally need a full purge, keep the prefix layout `semcache:<tenant>:<uuid>` so a scan is cheap and reversible.

### What Not to Cache

The cache becomes dangerous when the answer depends on state the cache cannot see. Exclude these categories explicitly rather than hoping the threshold saves you:

- **Personalised or account-scoped answers** — balance, order status, anything computed from the caller's own data. Even with tenant tags, the same tenant has many users; tag by user hash if you must cache, or skip it.
- **Time-sensitive answers** — "what is the price today", "is the service down", anything whose truth changes faster than the TTL.
- **Generative outputs with side effects** — tool calls, code execution plans, or anything a caller may act on irreversibly.
- **Refusals, errors, and truncated completions** — caching a failed generation turns a transient fault into a persistent one.

A simple and reliably correct pattern is a client-supplied `bypassCache` flag plus a server-side deny list for prompts matching sensitive patterns, and an exact-match fast path (normalised prompt in a plain string key) checked before the vector search — exact hits are free and should never be answered by a fuzzy lookup.

### Failure Behaviour and the Latency Budget

A cache lookup that embeds the prompt adds a network call to the miss path. Measure it: a hosted embedding endpoint typically adds 50 to 150 ms, while a local ONNX model can land under 15 ms. Against a completion of 800 to 3,000 ms the lookup is cheap, but against a fast cached hit path it is the dominant cost, so time-box it.

Treat the cache as strictly optional infrastructure: wrap lookup and store in `try/catch`, race the lookup against a timeout (100 ms is a reasonable budget), and on any failure treat the request as a miss and increment an error counter. A cache that can take down the request path is worse than no cache, and the fail-open behaviour is what keeps a Redis restart from becoming an outage. Note also that streamed completions cannot be served from a cache mid-stream: accumulate the final text, store it after completion, and only serve cached hits as a whole response.

## Code Examples

### Project Setup

The examples use node-redis v4 with TypeScript. The `redis` package ships the `ft` sub-client used for index management and search; no extra package is required.

```bash
mkdir semcache && cd semcache
npm init -y
npm install redis express
npm install -D typescript tsx @types/node @types/express
docker run --rm -d --name semcache-redis -p 6379:6379 redis:8-alpine
```

```typescript
// src/redis.ts
import { createClient } from 'redis';

export const redis = await createClient({
  url: process.env.REDIS_URL ?? 'redis://localhost:6379',
})
  .on('error', (err) => console.error('redis error', err))
  .connect();

export type CacheClient = typeof redis;
```

### Embedding Client

A minimal wrapper over the embeddings endpoint. Note that the vector is returned as a `Float32Array` and converted to a `Buffer` only at the boundary with Redis, so nothing else in the code has to think about byte order.

```typescript
// src/embed.ts
const EMBED_MODEL = process.env.EMBED_MODEL ?? 'text-embedding-3-small';

export async function embed(text: string): Promise<Float32Array> {
  const res = await fetch('https://api.openai.com/v1/embeddings', {
    method: 'POST',
    headers: {
      'content-type': 'application/json',
      authorization: `Bearer ${process.env.OPENAI_API_KEY}`,
    },
    body: JSON.stringify({ model: EMBED_MODEL, input: text, dimensions: 1024 }),
  });
  if (!res.ok) throw new Error(`embedding failed: ${res.status} ${await res.text()}`);
  const json = (await res.json()) as { data: { embedding: number[] }[] };
  return new Float32Array(json.data[0].embedding);
}
```

### The Semantic Cache Module

The module keeps the index definition, the tag escaper, and the two operations — lookup and store — in one place. Dimension is passed to the index creation from the embedding configuration; changing it later requires dropping and rebuilding the index.

```typescript
// src/semantic-cache.ts
import { randomUUID } from 'node:crypto';
import { SchemaFieldTypes, VectorAlgorithms } from 'redis';
import { redis, type CacheClient } from './redis';
import { embed } from './embed';

const INDEX = 'idx:semcache';
const PREFIX = 'semcache:';
const DIMENSIONS = 1024;

export interface CacheScope {
  tenant: string;
  model: string;
  promptVersion: string;
}

export async function ensureIndex(client: CacheClient): Promise<void> {
  try {
    await client.ft.create(
      INDEX,
      {
        prompt: { type: SchemaFieldTypes.TEXT },
        response: { type: SchemaFieldTypes.TEXT, NOINDEX: true },
        model: { type: SchemaFieldTypes.TAG },
        tenant: { type: SchemaFieldTypes.TAG },
        promptVersion: { type: SchemaFieldTypes.TAG },
        createdAt: { type: SchemaFieldTypes.NUMERIC, SORTABLE: true },
        embedding: {
          type: SchemaFieldTypes.VECTOR,
          ALGORITHM: VectorAlgorithms.HNSW,
          TYPE: 'FLOAT32',
          DIM: DIMENSIONS,
          DISTANCE_METRIC: 'COSINE',
          M: 16,
          EF_CONSTRUCTION: 200,
        },
      },
      { ON: 'HASH', PREFIX: PREFIX },
    );
  } catch (err) {
    if (!String(err).includes('Index already exists')) throw err;
  }
}

export function escapeTag(value: string): string {
  return value.replace(/[\\,.<>{}[\]"':;!@#$%^&*()\-+=~ ]/g, (ch) => `\\${ch}`);
}

function toVectorBuffer(vec: Float32Array): Buffer {
  return Buffer.from(vec.buffer, vec.byteOffset, vec.byteLength);
}

export interface LookupOptions extends CacheScope {
  question: string;
  maxDistance: number;
  maxAgeSeconds: number;
  k?: number;
}

export interface CachedAnswer {
  response: string;
  distance: number;
  similarity: number;
  key: string;
}

export async function lookup(
  client: CacheClient,
  opts: LookupOptions,
): Promise<CachedAnswer | null> {
  const k = opts.k ?? 3;
  const since = Math.floor(Date.now() / 1000) - opts.maxAgeSeconds;
  const vector = toVectorBuffer(await embed(opts.question));

  const query =
    `(@tenant:{${escapeTag(opts.tenant)}} ` +
    `@model:{${escapeTag(opts.model)}} ` +
    `@promptVersion:{${escapeTag(opts.promptVersion)}} ` +
    `@createdAt:[${since} +inf]) ` +
    `=> [KNN ${k} @embedding $vec AS score]`;

  const res = await client.ft.search(INDEX, query, {
    PARAMS: { vec: vector },
    RETURN: ['response', 'score', 'createdAt'],
    SORTBY: 'score',
    DIALECT: 2,
    LIMIT: { from: 0, size: k },
  });

  for (const doc of res.documents) {
    const distance = Number(doc.value.score);
    if (distance <= opts.maxDistance) {
      return {
        response: doc.value.response,
        distance,
        similarity: 1 - distance,
        key: doc.id,
      };
    }
  }
  return null;
}

export interface StoreOptions extends CacheScope {
  question: string;
  answer: string;
  ttlSeconds: number;
}

export async function store(client: CacheClient, opts: StoreOptions): Promise<string> {
  const key = `${PREFIX}${opts.tenant}:${randomUUID()}`;
  const vector = toVectorBuffer(await embed(opts.question));

  await client.hSet(key, {
    prompt: opts.question,
    response: opts.answer,
    model: opts.model,
    tenant: opts.tenant,
    promptVersion: opts.promptVersion,
    createdAt: String(Math.floor(Date.now() / 1000)),
    embedding: vector,
  });
  await client.expire(key, opts.ttlSeconds);
  return key;
}
```

If your Redis client version stringifies buffers on `HSET`, write the embedding with a raw command instead — the field must arrive as binary-safe bytes, and a UTF-8 encoded vector silently corrupts the index:

```typescript
await client.sendCommand([
  'HSET', key, 'embedding', toVectorBuffer(vector) as unknown as string,
]);
```

### Wiring It Into an Express Handler

The handler keeps the cache off the critical path: it checks the exact-match fast path first, then the vector lookup under a timeout, and falls through to the model on any miss or error. Only completed, non-empty answers are stored.

```typescript
// src/server.ts
import express from 'express';
import { redis } from './redis';
import { ensureIndex, lookup, store, type CacheScope } from './semantic-cache';

const app = express();
app.use(express.json());

const MODEL = 'gpt-4o-mini';
const PROMPT_VERSION = 'faq-v3';
const MAX_DISTANCE = 0.11; // cosine similarity >= 0.89
const MAX_AGE_SECONDS = 24 * 60 * 60;
const TTL_SECONDS = 7 * 24 * 60 * 60;

await ensureIndex(redis);

function withTimeout<T>(p: Promise<T>, ms: number): Promise<T> {
  return Promise.race([
    p,
    new Promise<T>((_, reject) => setTimeout(() => reject(new Error('timeout')), ms)),
  ]);
}

app.post('/answer', async (req, res) => {
  const { question, tenant, bypassCache } = req.body as {
    question: string;
    tenant: string;
    bypassCache?: boolean;
  };
  const scope: CacheScope = { tenant, model: MODEL, promptVersion: PROMPT_VERSION };

  if (!bypassCache) {
    try {
      const hit = await withTimeout(
        lookup(redis, {
          ...scope,
          question,
          maxDistance: MAX_DISTANCE,
          maxAgeSeconds: MAX_AGE_SECONDS,
        }),
        100,
      );
      if (hit) {
        await redis.incr('semcache:stats:hit');
        res.setHeader('x-cache', 'HIT');
        res.setHeader('x-cache-similarity', hit.similarity.toFixed(3));
        return res.json({ answer: hit.response });
      }
    } catch (err) {
      await redis.incr('semcache:stats:error');
      console.warn('cache lookup failed, falling through', err);
    }
  }

  const answer = await generate(question); // your completion call, non-streaming
  res.setHeader('x-cache', 'MISS');
  await redis.incr('semcache:stats:miss');

  if (answer.trim().length > 0) {
    try {
      await store(redis, { ...scope, question, answer, ttlSeconds: TTL_SECONDS });
    } catch (err) {
      console.warn('cache store failed', err);
    }
  }
  res.json({ answer });
});

app.listen(3000, () => console.log('listening on :3000'));
```

### Calibrating the Threshold From Probes

Run the sweep offline against a labelled probe set. The script below assumes `probes` is an array of `{ question, cluster }` entries, with `cluster` identifying the intent; positives come from the same cluster and negatives from different clusters. The output is a table you read top to bottom, picking the last row that stays under your false-hit budget.

```typescript
// src/calibrate.ts
import { redis } from './redis';
import { lookup, store } from './semantic-cache';

interface Probe {
  question: string;
  cluster: string;
}

export async function calibrate(probes: Probe[], scope: { tenant: string; model: string; promptVersion: string }) {
  // Seed the cache with one representative question per cluster.
  const seen = new Set<string>();
  for (const p of probes) {
    if (seen.has(p.cluster)) continue;
    seen.add(p.cluster);
    await store(redis, { ...scope, question: p.question, answer: `[${p.cluster}]`, ttlSeconds: 3600 });
  }

  const rows: string[] = [];
  for (const threshold of [0.05, 0.08, 0.11, 0.14, 0.18, 0.22, 0.28]) {
    let truePositives = 0;
    let falsePositives = 0;
    let positives = 0;
    let negatives = 0;

    for (const p of probes) {
      const match = await lookup(redis, {
        ...scope,
        question: p.question,
        maxDistance: threshold,
        maxAgeSeconds: 3600,
        k: 3,
      });
      const sameCluster = match?.response === `[${p.cluster}]`;
      if (sameCluster) truePositives += 1;
      else if (match) falsePositives += 1;

      // Classification of the probe itself is used for recall accounting.
      // Probes that belong to the seeded cluster count as positives.
      if (seen.has(p.cluster)) positives += 1;
      else negatives += 1;
    }

    const recall = positives === 0 ? 0 : truePositives / positives;
    const falseHitRate = negatives === 0 ? 0 : falsePositives / negatives;
    rows.push(
      `threshold=${threshold.toFixed(2)} precision=${(truePositives / Math.max(1, truePositives + falsePositives)).toFixed(3)} ` +
        `recall=${recall.toFixed(3)} falseHitRate=${falseHitRate.toFixed(3)}`,
    );
  }
  console.log(['threshold sweep', ...rows].join('\n'));
}
```

### Verifying the Index and Hit Rate

Operational checks belong in a runbook, not in a debugging session at 2 a.m. These commands cover the four questions you will actually ask: is the index healthy, how much memory is it using, are writes landing, and is the hit rate what the spend model promised.

```bash
# Index health: document count, percent indexed, memory footprint
redis-cli FT.INFO idx:semcache

# Raw KNN query for a known vector payload (binary blob omitted here)
redis-cli FT.SEARCH idx:semcache "@tenant:{acme} => [KNN 3 @embedding \$vec AS score]" \
  PARAMS 2 vec "<binary>" DIALECT 2

# Cache population and hit/miss counters
redis-cli --scan --pattern 'semcache:acme:*' | wc -l
redis-cli MGET semcache:stats:hit semcache:stats:miss semcache:stats:error

# Vector memory versus answer text, and eviction pressure
redis-cli INFO memory | grep -E "used_memory_human|maxmemory_human"
redis-cli INFO stats | grep evicted_keys
```

## Key Insights

- **A vector index always returns a neighbour, so the threshold is the cache**: without a distance gate the cache serves wrong answers while looking perfectly healthy. Gate on distance, and pick the number from a labelled sweep rather than intuition.
- **Filter inside the KNN clause, never after it**: post-filtering top `k` neighbours breaks tenant isolation and turns a legitimate hit into a false miss. Tag `tenant`, `model`, and `promptVersion` and put all three in the query.
- **Dimension is a memory decision made once**: 1536 dimensions cost about 6 KB per entry, 1024 about 4 KB, 384 about 1.5 KB. `DIM` is fixed at index creation, so changing embedding models later means a parallel index and a backfill, not an `ALTER`.
- **Keep exact-match and semantic paths separate**: normalised string equality is free and exact; check it first so the fuzzy path never answers a question the exact path could have answered.
- **Bound staleness twice**: TTL reclaims memory, the `createdAt` filter bounds answer age at read time. Both are cheap; either alone leaves a failure mode open.
- **Never cache personalised, time-sensitive, or side-effecting answers**: a semantic cache cannot see the caller's account state, and a cached refusal or truncated completion turns a transient fault into a permanent one.
- **Fail open, and time-box the lookup**: race the lookup against a 100 ms budget, count errors, and fall through to the model. The embedding call, not Redis, dominates the miss path — a local embedding model is worth it when hit-path latency matters.
- **Prove the cache with metrics, not assertions**: track hit, miss, error, the distance distribution of served hits, and a thumbs-down rate on cached answers. If the false-hit budget is breached, the fix is a tighter threshold or a narrower namespace, not a code rewrite.
- **Streaming and caching do not mix mid-flight**: accumulate the completed answer and store it after the stream closes; serve hits as whole responses only.

## Next Steps

- Read the [Redis Caching Patterns Guide](../guides/redis-caching-patterns-guide.md) for the invalidation and stampede-protection vocabulary that applies unchanged to semantic caches.
- Work through the [Redis Search Engineering Syllabus](../syllabi/redis-search-engineering-syllabus.md) to go deeper on hybrid search, analyzers, and query-time ranking.
- Keep the index healthy with the [Redis Observability Cheatsheet](../cheatsheets/redis-observability-cheatsheet.md) and the memory guidance in the [Redis Performance Tuning Guide](../guides/redis-performance-tuning-guide.md).
- Review the [Redis Modules Cheatsheet](../cheatsheets/redis-modules-cheatsheet.md) for the command-level reference behind the vector and search types used here.
- Explore the [Redis Microservices Patterns Syllabus](../syllabi/redis-microservices-patterns-syllabus.md) for placing a shared cache tier between services.

## Conclusion

A semantic cache turns an LLM endpoint's repeat traffic into Redis reads, and the reason it works is also the reason it needs discipline: similarity is a gradient, and somewhere on that gradient a cached answer stops being the right answer. The build in this tutorial keeps that decision explicit — a vector index over hashes with tag fields for tenant, model, and prompt version; a KNN query that filters before it ranks; a threshold derived from a labelled sweep; and two independent bounds on staleness. Around that core sit the operational habits that keep it sane: an exact-match fast path, an explicit list of things never to cache, a fail-open lookup with a hard timeout, and counters that let the hit rate and the false-hit rate argue with each other in a dashboard instead of in an incident review. Get those right and the cache pays for itself in the first day; skip them and it quietly ships wrong answers at impressive latency.
