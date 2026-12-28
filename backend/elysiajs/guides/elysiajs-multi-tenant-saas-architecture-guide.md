---
title: "Elysia.js Multi-Tenant SaaS Architecture Guide"
description: "An advanced architecture guide for multi-tenant SaaS on Elysia.js — tenant resolution before business logic, row-level isolation in PostgreSQL, tenant-scoped plugins and caching, per-tenant quotas, tenant-aware background jobs, provisioning, and isolation testing."
category: "backend"
technology: "elysiajs"
difficulty: "advanced"
type: "guide"
locale: "en"
---

# Elysia.js Multi-Tenant SaaS Architecture Guide

## Introduction

A multi-tenant SaaS serves many customers from a single deployment: one codebase, one runtime, one database cluster. The commercial win is obvious, and so is the engineering risk. Every query, cache key, background job, log line, and webhook is now a potential leak path. A missing `where tenant_id = ...` clause is not a bug that annoys one user — it is a cross-customer data breach that has to be disclosed. Teams that treat tenancy as an afterthought usually discover this at the worst possible moment: when support creates a second workspace for the same customer, or when a shared cache returns the previous tenant's dashboard payload.

Elysia.js is a good fit for this problem because its lifecycle is explicit. `onRequest`, `derive`, `resolve`, `beforeHandle`, and the handler itself run in a deterministic order, so tenant identity can be established once, carried in typed context, and enforced by plugins that fail closed. Combined with Bun's native SQL client, Redis client, and Web Crypto primitives, you can build the three things multi-tenancy actually requires: a trustworthy tenant context, a data layer that cannot run unscoped, and operational machinery (quotas, metering, provisioning, background work) that knows which tenant it is acting for.

This guide is for teams that already ship an Elysia.js service and now need to take it from a single-workspace application to a multi-tenant product. It covers the tenancy models available and how to choose one, how to resolve a tenant from the request before any routing or validation work happens, how to make PostgreSQL row-level security the last line of defense instead of the only one, how to scope plugins and caches so two tenants never share a key, how to meter usage and enforce plan quotas, how to run background jobs safely across tenants, how to provision and migrate tenants without downtime, how to test isolation with negative tests, and what to log so a suspected leak can be proven or ruled out quickly. Code samples use Bun's built-in `SQL` and `RedisClient`, but the patterns port to any driver.

## Best Practices

### 1. Resolve the Tenant Before Any Business Logic Runs

Tenant identity is an input, not an afterthought. Resolve it in `onRequest` or `derive` on a plugin that every route mounts, and throw immediately when resolution fails. If a handler can run without a tenant in context, then one day it will — usually in a new route someone added on a Friday. The resolution step should be the single place where the hostname, header, or path segment is turned into a `Tenant` record, and it should reject suspended and unknown tenants before touching the database for anything else.

```typescript
import { Elysia } from 'elysia'

export const tenantResolver = new Elysia({ name: 'tenant-resolver' })
  .derive({ as: 'scoped' }, async ({ request }) => {
    const slug = new URL(request.url).hostname.split('.')[0] ?? ''
    const tenant = await findTenantBySlug(slug) // cached lookup, see Step 2
    if (!tenant) throw new TenantNotFound(slug)
    if (tenant.status !== 'active') throw new TenantSuspended(tenant.id)
    return { tenant }
  })
```

### 2. Bind the Token to the Tenant, Not Just to the User

Authentication answers "who is this user"; tenancy answers "which workspace are they acting in". A JWT issued for tenant A must not be replayable against tenant B's subdomain. Put the tenant id in a `tid` claim at login and compare it with the resolved tenant in the authentication plugin. Reject mismatches with the same status code you use for a bad token so you do not confirm that the other tenant exists.

```typescript
if (payload.tid !== tenant.id) throw new UnauthorizedError('token/tenant mismatch')
```

### 3. Make Every Query Tenant-Scoped by Construction

Do not rely on reviewers to spot a missing predicate. Pass a transaction handle that has already set the tenant context (Step 5), and expose only repository functions whose signature requires a `tenantId`. If a raw `sql` client is reachable from a route handler, the guarantee is gone. A useful convention: the unscoped client lives in one module (`db/client.ts`), and every other module imports a helper that demands a tenant id.

### 4. Treat Row-Level Security as the Last Line of Defense

Application-level filtering is your first line; PostgreSQL row-level security (RLS) is the second. With RLS enabled and forced, a query that forgets its tenant predicate returns zero rows instead of everyone's rows. The application role must not own the tables and must not have `BYPASSRLS`, otherwise the policies are decorative.

```sql
alter table projects enable row level security;
alter table projects force row level security;

create policy tenant_isolation on projects
  using (tenant_id = current_setting('app.tenant_id', true)::uuid)
  with check (tenant_id = current_setting('app.tenant_id', true)::uuid);
```

### 5. Derive Tenant Context; Never Thread It Through Function Arguments

Elysia's `derive` puts the tenant into the handler context with full type inference. That means handlers read `tenant.id` directly and helpers receive a scoped transaction, not a string identifier they might forget to use. Keep the derived object minimal — id, slug, plan, status — and resolve anything heavier (feature flags, entitlements) in a separate cached lookup so tenant resolution stays cheap on every request.

### 6. Scope Redis Keys with a Tenant Prefix and a Shared Helper

Two tenants writing to `project:123` is the most common cache bug in SaaS. Centralize key construction in one function so the prefix cannot be omitted, and include the tenant id in the *value* envelope as well, so a mis-built key still fails a defensive check on read.

```typescript
export const key = (tenantId: string, ...parts: string[]) =>
  `t:${tenantId}:${parts.join(':')}`
```

### 7. Meter Usage per Tenant and Enforce Plan Quotas at the Edge

Quotas are not just billing. They are the mechanism that stops one tenant's runaway job from degrading every other tenant on shared infrastructure. Enforce request-rate limits in an `onBeforeHandle` hook with a Redis counter, enforce entity limits (projects, seats, storage) in the write path, and return a structured `429` or `402` with the plan name and the limit so the client can render an upgrade prompt.

### 8. Keep Background Jobs Tenant-Scoped and Idempotent

A worker that picks up a job from a shared queue must restore the tenant context before doing anything. Claim jobs with `for update skip locked`, store `tenant_id` on the job row, wrap the execution in the same `withTenant` transaction helper the HTTP path uses, and key idempotency on `(tenant_id, job_key)` rather than a global key.

### 9. Avoid Unbounded Tenant Cardinality in Metrics

Tenant ids belong in logs and traces, where you look them up by id. They must not become a label on a Prometheus counter or histogram: a few thousand tenants multiplied by route, method, and status is a cardinality explosion that takes down your monitoring. Aggregate metrics by `plan` and `route`, and attach the tenant id as a structured log field instead.

### 10. Provision and Migrate Tenants as Code, Not by Hand

New tenants should be created by a provisioning routine that runs in a transaction: insert the tenant row, create default settings, seed reference data, and enqueue a welcome job. Schema changes should apply to all tenants in one migration, and schema-per-tenant designs need a migration runner that iterates tenants in batches and records progress per tenant.

## Implementation Steps

### Step 1: Choose a Tenancy Model

Three models cover almost every SaaS. Pick deliberately, because switching later is expensive.

```text
| Model                | Isolation            | Cost per tenant | Best for                                |
|----------------------|----------------------|-----------------|-----------------------------------------|
| Shared schema        | Approved by RLS      | Lowest          | Most B2B SaaS, thousands of tenants     |
| Schema per tenant    | Strong (schema)      | Medium          | Regulated customers, per-tenant restore |
| Database per tenant  | Strongest            | Highest         | Enterprise contracts, data residency    |
```

The rest of this guide assumes the shared-schema model with RLS, which is the right default for teams that expect more than a handful of tenants. If a single enterprise customer requires physical separation, you can run the same code against a dedicated database by swapping the tenant's connection string in the resolver — the context contract stays identical.

### Step 2: Build Tenant Resolution with a Cache

Subdomain resolution is the usual pattern. Because it runs on every request, cache the lookup in Redis (or in-process with a short TTL) and keep the positive cache short enough that a suspension takes effect quickly.

```typescript
// tenants.repository.ts
import { RedisClient } from 'bun'
import { sql } from './client'

const redis = new RedisClient(process.env.REDIS_URL!)

export type Tenant = {
  id: string
  slug: string
  plan: 'free' | 'pro' | 'enterprise'
  status: 'active' | 'suspended'
}

export async function findTenantBySlug(slug: string): Promise<Tenant | null> {
  const cacheKey = `tenant:slug:${slug}`
  const cached = await redis.get(cacheKey)
  if (cached) return JSON.parse(cached) as Tenant

  const rows = await sql<Tenant[]>`
    select id, slug, plan, status from tenants where slug = ${slug} limit 1
  `
  const tenant = rows[0] ?? null
  if (tenant) {
    await redis.set(cacheKey, JSON.stringify(tenant), 'EX', 60)
  }
  return tenant
}
```

Invalidate `tenant:slug:<slug>` from the admin endpoint that suspends a tenant or changes its plan. A 60-second TTL is a reasonable backstop when invalidation is missed; it is also why the suspension check exists in the resolver rather than only at login.

### Step 3: Wire the Resolver and the Authentication Plugin

Mount the resolver as a scoped plugin on the root application, then have the auth plugin consume the resolved tenant. Deriving `tenant` before `user` keeps the dependency direction obvious: you know which workspace you are in, then you verify who is asking.

```typescript
// app.ts
import { Elysia } from 'elysia'
import { tenantResolver } from './plugins/tenant-resolver'
import { auth } from './plugins/auth'
import { projects } from './modules/projects'

export const app = new Elysia()
  .use(tenantResolver)
  .use(auth)          // verifies JWT and payload.tid === tenant.id
  .use(projects)
  .onError(({ code, error, set }) => {
    if (code === 'TENANT_NOT_FOUND') {
      set.status = 404
      return { error: 'workspace_not_found' }
    }
    if (code === 'TENANT_SUSPENDED') {
      set.status = 402
      return { error: 'workspace_suspended' }
    }
  })
```

Subdomain resolution requires wildcard DNS and TLS for `*.yourdomain.com`. If you cannot provision wildcard certificates, resolve from the first path segment instead and keep the same plugin interface — the rest of the system does not need to know which scheme you chose.

### Step 4: Create the Scoped Transaction Helper

This helper is the hinge of the whole design. It opens a transaction, sets `app.tenant_id` locally for that transaction only, and hands the transaction to the caller. Because the setting is `is_local`, pooled connections never leak one tenant's context into the next request.

```typescript
// db/tenant.ts
import { type TransactionSQL } from 'bun'
import { sql } from './client'

export async function withTenant<T>(
  tenantId: string,
  fn: (tx: TransactionSQL) => Promise<T>,
): Promise<T> {
  return sql.begin(async (tx) => {
    await tx`select set_config('app.tenant_id', ${tenantId}, true)`
    return fn(tx)
  }) as Promise<T>
}
```

Two rules follow from this: everything that reads tenant data takes a `TransactionSQL`, and nothing else exposes the raw `sql` object. In TypeScript, you can enforce the first rule by exporting only `withTenant` from `db/tenant.ts` and importing the client exclusively inside that file and the migration scripts.

### Step 5: Add Row-Level Security and Verify It

Enable RLS on every tenant-owned table, add the policy from Best Practice 4, and make sure the application connects as a role that does not own the tables.

```sql
create role app_rw login password 'change-me';
grant select, insert, update, delete on all tables in schema public to app_rw;
grant usage on schema public to app_rw;
alter default privileges in schema public
  grant select, insert, update, delete on tables to app_rw;
```

Then prove the policy works with a test that runs as `app_rw`:

```sql
-- As app_rw, with no tenant setting: must return 0 rows
select count(*) from projects;

-- Inside the scoped transaction helper the same query returns only this tenant's rows
begin;
select set_config('app.tenant_id', '6f6a1f2e-5c1b-4f0e-9d5a-2a9c1b7e4d10', true);
select count(*) from projects;
commit;
```

If either read returns rows it should not, stop and fix the role grants before writing more application code. A superuser or table-owner role bypasses RLS, and a test run as that role will give you false confidence.

### Step 6: Write Repositories That Require a Tenant

Give every repository function an explicit `tenancy` argument or pass the scoped transaction plus tenant id as a pair. Avoid helpers that accept "an optional tenant filter" — optional filters become omitted filters.

```typescript
// modules/projects/projects.repository.ts
import type { TransactionSQL } from 'bun'

export function createProjectRepository(tx: TransactionSQL, tenantId: string) {
  return {
    async list(limit = 50) {
      return tx`
        select id, name, created_at from projects
        where tenant_id = ${tenantId}
        order by created_at desc
        limit ${limit}
      `
    },
    async findById(id: string) {
      const rows = await tx`
        select id, name, created_at from projects
        where tenant_id = ${tenantId} and id = ${id}
        limit 1
      `
      return rows[0] ?? null
    },
    async create(name: string) {
      const [row] = await tx`
        insert into projects (tenant_id, name)
        values (${tenantId}, ${name})
        returning id, name, created_at
      `
      return row
    },
  }
}
```

Returning `null` for a record that exists in another tenant keeps the API honest: a `404 Not Found` is indistinguishable from "belongs to someone else", which is what you want.

### Step 7: Scope Caches and Invalidation to the Tenant

With a key helper in place, a cache read is boring and safe. The subtle part is invalidation: a plan change, a suspension, or a bulk import can invalidate derived values for a whole tenant, so keep those derived keys under a single namespace that you can scan or version.

```typescript
import { RedisClient } from 'bun'

const redis = new RedisClient(process.env.REDIS_URL!)

export const key = (tenantId: string, ...parts: string[]) =>
  `t:${tenantId}:${parts.join(':')}`

export async function cachedProject(
  tenantId: string,
  projectId: string,
  load: () => Promise<Project | null>,
) {
  const cacheKey = key(tenantId, 'project', projectId)
  const hit = await redis.get(cacheKey)
  if (hit) {
    const envelope = JSON.parse(hit) as { tenantId: string; data: Project }
    if (envelope.tenantId === tenantId) return envelope.data
  }
  const project = await load()
  if (project) {
    await redis.set(
      cacheKey,
      JSON.stringify({ tenantId, data: project }),
      'EX',
      300,
    )
  }
  return project
}
```

If you prefer per-tenant namespaces you can also version them: store the tenant's cache epoch in `t:<tenantId>:epoch` and include it in the key. Incrementing the epoch invalidates every derived entry for that tenant at once, which is exactly what "clear this workspace's cache" should do.

### Step 8: Enforce Request Quotas with Redis Counters

A fixed-window counter is enough for plan-level throttling and costs one `INCR` plus one `EXPIRE`. Apply it in `onBeforeHandle` so validation and database work never run for requests that are already over budget, and key the counter by tenant *and* route class so an expensive report endpoint cannot drain the whole allowance.

```typescript
import { Elysia } from 'elysia'
import { RedisClient } from 'bun'

const redis = new RedisClient(process.env.REDIS_URL!)

const limits = { free: 60, pro: 600, enterprise: 6000 } as const
const costs = { read: 1, write: 2, export: 10 } as const

export const quota = new Elysia({ name: 'quota' }).onBeforeHandle(
  { as: 'scoped' },
  async ({ tenant, request, set }) => {
    const minute = Math.floor(Date.now() / 60_000)
    const routeClass = request.headers.get('x-route-class') ?? 'read'
    const cost = costs[routeClass as keyof typeof costs] ?? 1
    const counterKey = `quota:${tenant.id}:${routeClass}:${minute}`
    const used = await redis.incrby(counterKey, cost)
    if (used === cost) await redis.expire(counterKey, 120)
    const budget = limits[tenant.plan] ?? limits.free
    if (used > budget) {
      set.status = 429
      set.headers['retry-after'] = String(60 - Math.floor((Date.now() % 60_000) / 1000))
      return {
        error: 'quota_exceeded',
        plan: tenant.plan,
        limit: budget,
        retryAfterSeconds: Number(set.headers['retry-after']),
      }
    }
  },
)
```

For entity quotas (projects per plan, seats, storage), count inside the write transaction and reject with `402` before the insert. Keeping entity quotas in the same transaction as the write avoids the race where two concurrent creates both pass the limit check.

### Step 9: Run Background Jobs in a Tenant Context

Use an outbox table so job state lives next to the data that produced it, and let a single worker loop claim work with `skip locked`. The worker must re-enter `withTenant` for each job; it must never reuse one transaction across tenants.

```typescript
export async function runOutboxBatch(batchSize = 20) {
  const jobs = await sql<Job[]>`
    select id, tenant_id, kind, payload, attempts
    from outbox
    where status = 'pending' and run_at <= now()
    order by run_at
    limit ${batchSize}
    for update skip locked
  `

  for (const job of jobs) {
    await withTenant(job.tenant_id, async (tx) => {
      await handlers[job.kind](tx, job.payload)
      await tx`update outbox set status = 'done', attempts = attempts + 1 where id = ${job.id}`
    }).catch(async (error) => {
      await withTenant(job.tenant_id, async (tx) => {
        await tx`
          update outbox
          set attempts = attempts + 1,
              status = ${job.attempts + 1 >= 5 ? 'failed' : 'pending'},
              run_at = now() + interval '1 minute'
          where id = ${job.id}
        `
      })
      console.error({ jobId: job.id, tenantId: job.tenant_id, error })
    })
  }
}
```

Two details matter here. First, the failure handler runs in its own tenant-scoped transaction so the failed state update is itself subject to RLS. Second, idempotency keys belong inside the handler and should include the tenant id, because "welcome email sent" for tenant A says nothing about tenant B.

### Step 10: Provision New Tenants Transactionally

Provisioning is a workflow, not a single insert. Do it in one transaction so a half-created workspace is impossible, then enqueue follow-up work (seeding, welcome email, analytics backfill) through the outbox.

```typescript
export async function provisionTenant(input: { slug: string; name: string }) {
  return sql.begin(async (tx) => {
    const [tenant] = await tx<Tenant[]>`
      insert into tenants (slug, name, plan, status)
      values (${input.slug}, ${input.name}, 'free', 'active')
      returning id, slug, plan, status
    `
    await tx`insert into tenant_settings (tenant_id) values (${tenant.id})`
    await tx`
      insert into outbox (tenant_id, kind, payload)
      values (${tenant.id}, 'tenant.seed', ${JSON.stringify({ slug: input.slug })}::jsonb)
    `
    return tenant
  }) as Promise<Tenant>
}
```

Enforce uniqueness on `tenants.slug` so two simultaneous signups cannot both claim a subdomain; the second insert fails cleanly and you can return a friendly validation error.

### Step 11: Test Isolation with Negative Tests

Positive tests prove features work. Isolation is proven by tests that assert a tenant *cannot* reach another tenant's data. Build the fixtures as two independent tenants with one user each, and assert `404` (not `403`) on cross-tenant reads, updates, and deletes.

```typescript
import { describe, expect, it, beforeAll } from 'bun:test'
import { app } from '../src/app'

describe('tenant isolation', () => {
  let projectA: string
  let tokenB: string

  beforeAll(async () => {
    const res = await app.handle(
      new Request('http://acme.localhost/projects', {
        method: 'POST',
        headers: {
          'content-type': 'application/json',
          authorization: `Bearer ${process.env.TEST_TOKEN_A}`,
        },
        body: JSON.stringify({ name: 'Acme roadmap' }),
      }),
    )
    projectA = (await res.json()).id

    const login = await app.handle(
      new Request('http://globex.localhost/auth/login', {
        method: 'POST',
        headers: { 'content-type': 'application/json' },
        body: JSON.stringify({ email: process.env.TEST_USER_B, password: process.env.TEST_PASS_B }),
      }),
    )
    tokenB = (await login.json()).accessToken
  })

  it('rejects cross-tenant reads with 404', async () => {
    const res = await app.handle(
      new Request(`http://globex.localhost/projects/${projectA}`, {
        headers: { authorization: `Bearer ${tokenB}` },
      }),
    )
    expect(res.status).toBe(404)
  })

  it('does not allow a tenant B token on tenant A subdomain', async () => {
    const res = await app.handle(
      new Request('http://acme.localhost/projects', {
        headers: { authorization: `Bearer ${tokenB}` },
      }),
    )
    expect(res.status).toBe(401)
  })
})
```

Run this suite against a database where the application role is subject to RLS, not as a superuser. Then add one test that deliberately bypasses the application predicate (a raw query inside `withTenant`) and confirms RLS still scopes the result — that is the test that catches a policy that was never applied to a new table.

### Step 12: Log Tenant Context and Audit Cross-Tenant Attempts

Attach the tenant id to every structured log line and span, and emit an audit event whenever a request's token tenant and resolved tenant disagree, or when a lookup misses inside the tenant's own scope. Those are the two signals that precede a leak report.

```typescript
export const requestLog = new Elysia({ name: 'request-log' }).onAfterHandle(
  { as: 'scoped' },
  ({ tenant, request, set }) => {
    console.log(
      JSON.stringify({
        msg: 'request',
        tenantId: tenant.id,
        plan: tenant.plan,
        method: request.method,
        path: new URL(request.url).pathname,
        status: set.status ?? 200,
        requestId: request.headers.get('x-request-id'),
      }),
    )
  },
)
```

Keep `tenantId` out of metric labels (Best Practice 9) and out of anything the tenant itself can read. When you need a per-tenant dashboard, aggregate from an append-only analytics store where the tenant id is a query filter, not a stream name.

## Conclusion

Multi-tenancy is a data-integrity problem wearing an architecture costume. The patterns in this guide stack defenses so that a single mistake does not become a breach: tenant resolution happens before routing, the token is bound to the tenant, repositories cannot run unscoped, PostgreSQL RLS refuses to return another tenant's rows, cache keys are built by one helper, quotas isolate noisy neighbors, background jobs re-enter tenant context, and negative tests keep the whole chain honest. Adopt them in that order; each one narrows the blast radius of everything that comes after it.
