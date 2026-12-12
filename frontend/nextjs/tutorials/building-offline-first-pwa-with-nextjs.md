---
title: "Building an Offline-First PWA with Next.js"
description: "A hands-on tutorial for turning an App Router application into an installable, offline-capable PWA: shipping a versioned service worker that respects Next.js build hashes, choosing cache strategies per render model, serving a static offline route, and replaying queued mutations with idempotency keys so field users never lose work."
category: "frontend"
technology: "nextjs"
difficulty: "advanced"
type: "tutorial"
locale: "en"
---

# Building an Offline-First PWA with Next.js

## Summary

Next.js renders on the server, but the browser's cache is what decides whether your app opens on a train with no signal. This tutorial adds a service worker that sits outside the App Router, precaches only what survives a deploy, applies a different cache strategy to each kind of request the framework emits, and hands navigations a static offline route when the network is gone. You will then close the harder gap — writes — with an IndexedDB outbox that replays mutations through the Background Sync API using idempotency keys, so a double flush cannot create duplicate records.

## Target Audience

- Full-stack developers who already ship an App Router application and now need it to survive flaky networks.
- Engineers supporting field workers, point-of-sale terminals, or inspection apps where connectivity is intermittent by design.
- Expected level: advanced. You should be comfortable reading the build output and reasoning about request types.

## Prerequisites

- Node.js 20+ and a Next.js 14/15 project using the App Router.
- One page that reads data server-side and one mutation (a Server Action or a route handler) that writes it.
- Chrome or Edge for testing — Background Sync is Chromium-only, and the tutorial includes a fallback for the rest.
- Basic familiarity with the Cache API and IndexedDB, or willingness to read the code examples closely.

## Learning Objectives

By the end of this tutorial you will be able to:

- Ship a service worker that lives in `public/` and survives framework upgrades without being bundled.
- Classify every request Next.js emits — navigations, hashed chunks, RSC payloads, API calls — and assign each an appropriate cache policy.
- Prevent the classic post-deploy white screen caused by stale HTML pointing at deleted chunk files.
- Serve a statically rendered offline route for failed navigations.
- Queue mutations in IndexedDB and replay them reliably, with idempotency keys, once connectivity returns.

## Context and Motivation

A Next.js application looks offline-hostile for a simple reason: its HTML names chunk files with content hashes that change on every deploy. Cache the HTML and skip the chunks and you get a page that references files that no longer exist. Cache everything and the app becomes a museum of an old release. Getting offline right is mostly an exercise in deciding, per request type, whether the network or the cache is the source of truth.

Reads are the easy half, and they are also where most tutorials stop. The half that actually loses users' work is writes. A technician filling a form in a basement does not care that the POST failed; they care that their forty minutes of typing is gone. Server Actions and route handlers both fail predictably when there is no network, so the app needs a durable local queue and a replay path. That is a design decision about data, not a caching trick, and it deserves the same care as the server-side validation you already wrote.

## Core Content

### Why the service worker must live in public

Anything under `app/` is compiled by the bundler. A service worker cannot be: it needs a stable top-level scope, it must run before your application code does, and it must never be code-split. Place it at `public/sw.js` and register it with `scope: '/'` so it controls navigations, not just a subpath.

The corollary is that `public/sw.js` is copied verbatim, so it cannot import from your `lib/` directory. Duplicate the two or three constants you need, or generate the file from a small script at build time. Keeping it dependency-free is a feature: it is the one file in your repository that must work when every other file fails to load.

### Serving the worker uncached

Browsers now rate-limit how aggressively they re-check a service worker script, and an HTTP-cached `sw.js` can pin users to an old worker for a day. Add an explicit header so the file is always revalidated:

```typescript
// next.config.ts
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  async headers() {
    return [
      {
        source: '/sw.js',
        headers: [
          { key: 'Cache-Control', value: 'no-cache, no-store, must-revalidate' },
          { key: 'Service-Worker-Allowed', value: '/' },
        ],
      },
    ]
  },
}

export default nextConfig
```

### Classifying the requests Next.js actually emits

Four distinct shapes reach the network, and they want four different policies.

```text
Request                          Cache policy        Reason
----------------------------------------------------------------------------------
navigate (document)              network-first       HTML names hashed chunks
/_next/static/**                 cache-first, long   filenames are content-hashed
/_rsc (?_rsc=... payload)        network-only        references build-specific ids
/api/**                          network-first       fresh when possible, stale ok
```

The RSC row is the one people miss. Client-side navigation in the App Router fetches a flight payload with an `RSC: 1` header and a `_rsc` query parameter. Those payloads embed component identifiers that are tied to a specific build. Store one in the cache, deploy, and the next navigation hydrates a component tree the current build cannot resolve. Letting RSC requests fall through to the network — no `respondWith` at all — keeps navigation correctness and costs you nothing, because React's router already retries and falls back to a full document load when offline.

### Versioning caches to match a deploy

Derive cache names from a version string you bump with each release, then delete every cache that does not match during `activate`. Because chunks are content-hashed, old chunk entries are dead weight after a deploy — they can never be requested again.

The one entry that must never be precached is a rendered HTML page. If `/dashboard` is cached at build time and the next release renames a chunk, the cached document breaks. Precache only build-stable assets: the offline route, the manifest, and icons. Everything else enters the cache at runtime, where it is always accompanied by the response that requested it.

### The offline route

Give failed navigations somewhere to land. A statically rendered page with no data dependencies is the only thing you can guarantee is in the cache:

```typescript
// app/offline/page.tsx
export const dynamic = 'force-static'

export default function OfflinePage() {
  return (
    <main style={{ padding: '2rem', fontFamily: 'system-ui' }}>
      <h1>You are offline</h1>
      <p>Your pending changes are saved on this device and will sync automatically.</p>
    </main>
  )
}
```

### The write path: an outbox with idempotency keys

A mutation that must survive a dead network needs three properties. It has to be persisted before the request is attempted, it has to carry a client-generated key so the server can deduplicate a replay, and it has to be removed only after the server confirms it — including the "already applied" case.

Generate the key on the client, store it with the payload, and send it as a header. The server keeps a unique index on that header value; a second attempt with the same key returns success rather than creating a second row. This turns an at-least-once transport into an exactly-once effect, which is the only honest way to promise users that replay is safe.

The queue itself is deliberately dumb: an auto-incrementing IndexedDB object store, drained in insertion order, stopping at the first failure so ordering is preserved per device.

### Replaying without Background Sync

Background Sync is the ideal trigger — the browser retries when connectivity returns, even if the tab is closed. It is Chromium-only, so treat it as an enhancement and always keep an `online` event listener as the baseline. Both paths call the same `drain()` function, and `drain()` is written so that concurrent callers cannot double-send: it takes a lock flag in memory and returns early if another drain is in flight.

## Code Examples

### The manifest

```typescript
// app/manifest.ts
import type { MetadataRoute } from 'next'

export default function manifest(): MetadataRoute.Manifest {
  return {
    name: 'Field Console',
    short_name: 'Field',
    start_url: '/dashboard',
    display: 'standalone',
    background_color: '#0b0b0f',
    theme_color: '#0b0b0f',
    icons: [
      { src: '/icons/192.png', sizes: '192x192', type: 'image/png' },
      { src: '/icons/512.png', sizes: '512x512', type: 'image/png' },
      { src: '/icons/maskable-512.png', sizes: '512x512', type: 'image/png', purpose: 'maskable' },
    ],
  }
}
```

### The service worker

```javascript
// public/sw.js — copied verbatim by Next.js, so keep it dependency-free.
const VERSION = 'v7'
const SHELL_CACHE = `shell-${VERSION}`
const API_CACHE = `api-${VERSION}`
const PRECACHE = ['/offline', '/manifest.webmanifest', '/icons/192.png']

self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(SHELL_CACHE).then((cache) => cache.addAll(PRECACHE))
  )
})

self.addEventListener('activate', (event) => {
  event.waitUntil(
    (async () => {
      const keep = new Set([SHELL_CACHE, API_CACHE])
      const names = await caches.keys()
      await Promise.all(names.filter((name) => !keep.has(name)).map((name) => caches.delete(name)))
      await self.clients.claim()
    })()
  )
})

self.addEventListener('fetch', (event) => {
  const { request } = event
  if (request.method !== 'GET') return

  const url = new URL(request.url)
  if (url.origin !== self.location.origin) return

  // Flight payloads embed build-specific ids. Never cache them.
  if (url.searchParams.has('_rsc') || request.headers.get('RSC') === '1') return

  if (request.mode === 'navigate') {
    event.respondWith(networkFirst(request, SHELL_CACHE, true))
    return
  }
  if (url.pathname.startsWith('/_next/static/') || url.pathname.startsWith('/icons/')) {
    event.respondWith(cacheFirst(request, SHELL_CACHE))
    return
  }
  if (url.pathname.startsWith('/api/')) {
    event.respondWith(networkFirst(request, API_CACHE, false))
  }
})

async function cacheFirst(request, cacheName) {
  const cache = await caches.open(cacheName)
  const hit = await cache.match(request)
  if (hit) return hit
  const response = await fetch(request)
  if (response.ok) await cache.put(request, response.clone())
  return response
}

async function networkFirst(request, cacheName, isNavigation) {
  const cache = await caches.open(cacheName)
  try {
    const response = await fetch(request)
    if (response.ok) await cache.put(request, response.clone())
    return response
  } catch (error) {
    const hit = await cache.match(request)
    if (hit) return hit
    if (isNavigation) return (await caches.match('/offline')) ?? Response.error()
    return new Response('{"error":"offline"}', {
      status: 503,
      headers: { 'content-type': 'application/json' },
    })
  }
}

self.addEventListener('sync', (event) => {
  if (event.tag === 'outbox-sync') event.waitUntil(self.drainOutbox())
})
```

### The client-side outbox

```typescript
// lib/outbox.ts
const DB_NAME = 'field-console'
const STORE = 'outbox'

type PendingWrite = {
  id?: number
  url: string
  method: 'POST' | 'PATCH' | 'DELETE'
  body: unknown
  idempotencyKey: string
  createdAt: number
}

function openDb(): Promise<IDBDatabase> {
  return new Promise((resolve, reject) => {
    const request = indexedDB.open(DB_NAME, 1)
    request.onupgradeneeded = () => {
      request.result.createObjectStore(STORE, { keyPath: 'id', autoIncrement: true })
    }
    request.onsuccess = () => resolve(request.result)
    request.onerror = () => reject(request.error)
  })
}

export async function enqueue(write: Omit<PendingWrite, 'id' | 'idempotencyKey' | 'createdAt'>) {
  const db = await openDb()
  const record: PendingWrite = {
    ...write,
    idempotencyKey: crypto.randomUUID(),
    createdAt: Date.now(),
  }
  await new Promise<void>((resolve, reject) => {
    const tx = db.transaction(STORE, 'readwrite')
    tx.objectStore(STORE).add(record)
    tx.oncomplete = () => resolve()
    tx.onerror = () => reject(tx.error)
  })
  const registration = await navigator.serviceWorker.ready
  const sync = registration as ServiceWorkerRegistration & { sync?: { register(tag: string): Promise<void> } }
  await sync.sync?.register('outbox-sync')
  return record.idempotencyKey
}

let draining = false

export async function drain(): Promise<{ sent: number; remaining: number }> {
  if (draining) return { sent: 0, remaining: -1 }
  draining = true
  let sent = 0
  try {
    const db = await openDb()
    const pending = await new Promise<PendingWrite[]>((resolve, reject) => {
      const tx = db.transaction(STORE, 'readonly')
      const request = tx.objectStore(STORE).getAll()
      request.onsuccess = () => resolve(request.result)
      request.onerror = () => reject(request.error)
    })

    for (const item of pending) {
      let response: Response
      try {
        response = await fetch(item.url, {
          method: item.method,
          headers: {
            'content-type': 'application/json',
            'idempotency-key': item.idempotencyKey,
          },
          body: JSON.stringify(item.body),
        })
      } catch {
        break // Offline again: keep the rest queued, preserve order.
      }
      // 409 means the server already applied this key on an earlier attempt.
      if (!response.ok && response.status !== 409) break
      await new Promise<void>((resolve, reject) => {
        const tx = db.transaction(STORE, 'readwrite')
        tx.objectStore(STORE).delete(item.id)
        tx.oncomplete = () => resolve()
        tx.onerror = () => reject(tx.error)
      })
      sent += 1
    }

    const remaining = await new Promise<number>((resolve, reject) => {
      const tx = db.transaction(STORE, 'readonly')
      const request = tx.objectStore(STORE).count()
      request.onsuccess = () => resolve(request.result)
      request.onerror = () => reject(request.error)
    })
    return { sent, remaining }
  } finally {
    draining = false
  }
}
```

### Registration and the non-Chromium fallback

```tsx
// app/_components/service-worker-registrar.tsx
'use client'

import { useEffect } from 'react'
import { drain } from '@/lib/outbox'

export function ServiceWorkerRegistrar() {
  useEffect(() => {
    if (!('serviceWorker' in navigator)) return

    const register = async () => {
      const registration = await navigator.serviceWorker.register('/sw.js', { scope: '/' })
      if (registration.waiting) registration.waiting.postMessage({ type: 'SKIP_WAITING' })
    }

    void register()
    void drain()

    const onOnline = () => void drain()
    const onVisible = () => {
      if (document.visibilityState === 'visible') void drain()
    }

    window.addEventListener('online', onOnline)
    document.addEventListener('visibilitychange', onVisible)
    return () => {
      window.removeEventListener('online', onOnline)
      document.removeEventListener('visibilitychange', onVisible)
    }
  }, [])

  return null
}
```

### Deduplicating on the server

```typescript
// app/api/visits/route.ts
import { NextResponse } from 'next/server'
import { db } from '@/lib/db'

export async function POST(request: Request) {
  const key = request.headers.get('idempotency-key')
  if (!key) return NextResponse.json({ error: 'missing idempotency key' }, { status: 400 })

  const existing = await db.visit.findUnique({ where: { idempotencyKey: key } })
  if (existing) return NextResponse.json({ id: existing.id }, { status: 409 })

  const payload = await request.json()
  const visit = await db.visit.create({ data: { ...payload, idempotencyKey: key } })
  return NextResponse.json({ id: visit.id }, { status: 201 })
}
```

`idempotencyKey` needs a unique index in the schema. Without it the race between two concurrent replays leaves duplicates behind.

## Key Insights

- Cache names must be versioned per release, and `activate` must delete anything that does not match. Content-hashed chunk URLs mean stale entries are never reused, only deleted.
- Never precache a server-rendered HTML page. Cache it at runtime from a live navigation instead, so the document and the chunks it references are always captured together.
- RSC flight requests are build-coupled. Excluding them from `respondWith` is safer than any cache policy you can invent for them.
- Persist before sending, not after. If the outbox write and the network call are not ordered, a network failure mid-flight silently drops the user's work.
- An idempotency key turns at-least-once delivery into exactly-once effect. Treat the "already applied" response as success — a 409 that keeps the item queued creates an infinite replay loop.
- Drain must be single-flight. Two concurrent callers — the `online` event and the sync event firing together — will otherwise send the same record twice.
- Absence of Background Sync is not a failure mode. The `online` and `visibilitychange` listeners cover Safari and Firefox, and they cost ten lines.
- Resist caching authenticated API GETs indefinitely. Prefer network-first with a short cache, and clear the API cache on sign-out so one user's data never renders for another on a shared device.

## Next Steps

- Add a visible sync indicator driven by the outbox count, so users can see their pending writes rather than guessing.
- Extend the queue with per-record retry counters and exponential backoff instead of stopping at the first failure.
- Read the repository's Next.js caching and revalidation cheatsheet for the server-side half of this picture, and the self-hosting syllabus for the deployment side.
- Measure with Lighthouse's PWA audit and the Application panel's Cache Storage and Background Sync sections before trusting any of this in production.

## Conclusion

Offline support in Next.js is two separate problems wearing one name. The read path is a cache-policy question: classify each request, precache only build-stable assets, version every cache name, and let flight payloads go straight to the network. The write path is a durability question: persist the mutation locally, tag it with a client-generated idempotency key, replay it from a single-flight drain, and only remove it once the server has confirmed or deduplicated it. Get both halves right and the app opens on a train, accepts work without a signal, and syncs without creating a single duplicate row.
