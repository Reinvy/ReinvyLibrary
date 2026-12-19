---
title: "Cheat Sheet API GraphQL Elysia.js"
description: "Referensi cepat untuk menyajikan GraphQL dari Elysia.js dengan plugin GraphQL Yoga — schema dan resolver, context per request, batching DataLoader, subscription lewat SSE, batas kedalaman dan laju, caching respons, persisted operation, serta pengujian in-process."
category: "backend"
technology: "elysiajs"
difficulty: "advanced"
type: "cheatsheet"
locale: "id"
---

# Cheat Sheet API GraphQL Elysia.js

## Tabel Referensi Cepat

| Aksi | Kode | Deskripsi |
|------|------|-----------|
| Pasang plugin | `bun add elysia @elysia/graphql-yoga graphql` | Menambahkan plugin Yoga beserta peer `graphql`; plugin yang sama juga dipublikasikan sebagai `@elysiajs/graphql-yoga` |
| Mount GraphQL | `.use(yoga({ typeDefs, resolvers }))` | Mendaftarkan endpoint di `/graphql`, dengan GraphiQL dilayani pada GET |
| Pindahkan endpoint | `yoga({ path: '/api/graphql' })` | Melayani operasi dan GraphiQL dari path lain |
| Matikan GraphiQL | `yoga({ graphiql: false })` | Menghentikan IDE browser dari dilayani |
| Definisikan schema | `typeDefs: /* GraphQL */ \`type Query { ... }\`` | String SDL yang di-parse sekali saat startup |
| Pasang resolver | `resolvers: { Query: { ... } }` | Fungsi field yang dikunci berdasarkan nama tipe |
| Context per request | `context: ({ request }) => ({ ... })` | Berjalan sekali per request HTTP; satu-satunya tempat aman untuk state per request |
| Signature resolver | `(parent, args, ctx, info) => ...` | Empat argumen posisional, dalam urutan itu |
| Baca argumen | `args.id` | Nilai sudah di-coerce ke tipe skalar SDL |
| Batch lookup | `ctx.loaders.authorById.load(book.authorId)` | Batching DataLoader dengan cache per request |
| Tampilkan error | `throw new GraphQLError('...', { extensions: { code: 'BAD_USER_INPUT' } })` | `GraphQLError` sampai ke klien; exception lain di-mask |
| Masked error | `maskedErrors: true` (default) | Kegagalan tak terduga menjadi "Unexpected error." |
| Batas kedalaman | `plugins: [useDepthLimit({ maxDepth: 8 })]` | Menolak operasi bersarang dalam sebelum dieksekusi |
| Batas laju | `useRateLimiter({ identifyFn })` | Batas per field yang dikendalikan directive `@rateLimit` di SDL |
| Cache respons | `useResponseCache({ ttl, session })` | Meng-cache hasil per kunci sesi, TTL dalam milidetik |
| Persisted operation | `usePersistedOperations({ getPersistedOperation })` | Hanya mengeksekusi hash operasi yang ada di store Anda |
| Subscription | `resolvers: { Subscription: { ... } }` | Dikirim lewat SSE di endpoint yang sama |
| Request batch | POST array JSON berisi operasi ke `/graphql` | Yoga menjalankannya dalam satu round trip HTTP |
| Uji tanpa port | `app.handle(new Request(...))` | Menjalankan pipeline Elysia plus Yoga secara in-process |

## Perintah Umum

### Memasang dan Merangkai Plugin

```bash
# Elysia plus plugin GraphQL Yoga; paket peer `graphql` wajib ada
bun add elysia @elysia/graphql-yoga graphql

# Helper opsional yang dipakai pada potongan kode di bawah
bun add dataloader @envelop/depth-limit @envelop/rate-limiter @graphql-yoga/plugin-response-cache @graphql-yoga/plugin-persisted-operations

# Jalankan server dev dengan hot reload
bun run --watch src/index.ts
```

### Introspection dan Pemeriksaan Endpoint

```bash
# Jalankan operasi; GraphiQL dilayani pada GET di path yang sama
curl -s -X POST http://localhost:3000/graphql \
  -H 'content-type: application/json' \
  -d '{"query":"{ books { id title } }"}'

# Daftar semua tipe yang diekspos schema (introspection)
curl -s -X POST http://localhost:3000/graphql \
  -H 'content-type: application/json' \
  -d '{"query":"{ __schema { types { name } } }"}' > /tmp/schema-types.json

# Pastikan preflight CORS sampai ke endpoint melalui Elysia
curl -s -i -X OPTIONS http://localhost:3000/graphql \
  -H 'Origin: http://localhost:5173' \
  -H 'Access-Control-Request-Method: POST'
```

### Type-Check dan Pengujian

```bash
# Jalankan tes resolver dan schema tanpa menyalakan listener
bun test

# Tipe resolver diinferensi dari typeDefs, jadi type-check menangkap schema drift
bunx tsc --noEmit
```

## Potongan Kode

### Server Yoga Minimal dengan TypeDefs dan Resolver

```typescript
import { Elysia } from 'elysia'
import { yoga } from '@elysia/graphql-yoga'

const typeDefs = /* GraphQL */ `
  type Book {
    id: ID!
    title: String!
    authorId: ID!
  }

  type Query {
    books: [Book!]!
    book(id: ID!): Book
  }
`

const resolvers = {
  Query: {
    books: () => db.listBooks(),
    book: (_parent: unknown, args: { id: string }) => db.findBook(args.id)
  }
}

export const app = new Elysia()
  .get('/health', () => ({ ok: true }))
  .use(yoga({ typeDefs, resolvers }))
  .listen(3000)
```

Plugin mendaftarkan handler POST untuk operasi dan handler GET untuk GraphiQL di path yang sama. Tipe parameter resolver diinferensi dari `typeDefs` (plugin memakai Mobius), jadi tidak ada langkah code generation di sisi server. Route REST tetap berjalan berdampingan dengan endpoint — upload file, webhook, dan health check biasanya lebih cocok sebagai route Elysia biasa.

### Memindahkan Endpoint dan Mematikan GraphiQL

```typescript
const isProduction = process.env.NODE_ENV === 'production'

const app = new Elysia().use(
  yoga({
    typeDefs,
    resolvers,
    path: '/api/graphql',
    graphiql: !isProduction
  })
)
```

GraphiQL mengikuti `path`, jadi ia ikut berpindah bersama endpoint. Membiarkan IDE tetap aktif di produksi berarti memberi setiap pengunjung schema browser; matikan di sana, atau letakkan di balik guard Elysia yang terautentikasi. Introspection sendiri masih aktif ketika GraphiQL dimatikan, sehingga persisted operation adalah kontrol yang benar-benar mempersempit permukaan publik.

### Context per Request dengan Auth dan Loader

```typescript
import { GraphQLError } from 'graphql'

type GraphQLContext = {
  userId: string | null
  loaders: ReturnType<typeof createLoaders>
}

const requireUserId = (ctx: GraphQLContext): string => {
  if (!ctx.userId) {
    throw new GraphQLError('Authentication required', {
      extensions: { code: 'UNAUTHENTICATED' }
    })
  }
  return ctx.userId
}

const app = new Elysia()
  .use(cors())
  .use(
    yoga({
      typeDefs,
      resolvers,
      context: ({ request }): GraphQLContext => {
        const header = request.headers.get('authorization')
        const token = header?.startsWith('Bearer ') ? header.slice(7) : null
        const session = token ? verifySession(token) : null
        return {
          userId: session?.userId ?? null,
          loaders: createLoaders()
        }
      }
    })
  )
```

Fungsi context berjalan sekali per request HTTP, itulah sebabnya ia tempat yang tepat untuk user terautentikasi dan instance DataLoader yang segar. Jangan pernah membuat loader atau cache sesi di scope modul — itu mengubah cache per request menjadi kebocoran data lintas user. Daftarkan plugin CORS sebelum plugin yoga agar klien browser bisa menjangkau endpoint.

### DataLoader untuk Resolusi Field secara Batch

```typescript
import DataLoader from 'dataloader'

const createLoaders = () => ({
  authorById: new DataLoader<string, Author>(async (ids) => {
    const authors = await db.findAuthorsByIds([...ids])
    const byId = new Map(authors.map((author) => [author.id, author]))
    return ids.map((id) => byId.get(id) ?? new Error(`Author ${id} not found`))
  })
})

const resolvers = {
  Book: {
    author: (book: { authorId: string }, _args: unknown, ctx: GraphQLContext) =>
      ctx.loaders.authorById.load(book.authorId)
  }
}
```

Fungsi batch menerima setiap kunci yang masuk antrean pada tick yang sama dan harus mengembalikan satu hasil per kunci, sesuai urutan. Kembalikan `Error` untuk satu kunci yang hilang alih-alih melempar, supaya satu baris bermasalah tidak menggagalkan seluruh daftar. Karena loader dibuat di dalam `context`, cache-nya bertahan tepat satu request dan tidak pernah menyajikan author basi ke pemanggil berikutnya.

### Mutation dengan Input Type dan GraphQLError

```typescript
const typeDefs = /* GraphQL */ `
  input CreateBookInput {
    title: String!
    authorId: ID!
  }

  type Mutation {
    createBook(input: CreateBookInput!): Book!
  }
`

const resolvers = {
  Mutation: {
    createBook: async (
      _parent: unknown,
      args: { input: { title: string; authorId: string } },
      ctx: GraphQLContext
    ) => {
      const userId = requireUserId(ctx)
      const title = args.input.title.trim()
      if (title.length < 1 || title.length > 200) {
        throw new GraphQLError('Title must be between 1 and 200 characters', {
          extensions: { code: 'BAD_USER_INPUT', field: 'title' }
        })
      }
      return db.insertBook({
        title,
        authorId: args.input.authorId,
        createdBy: userId
      })
    }
  }
}
```

Input type menjaga signature mutation tetap ketat, sehingga field yang tidak dikenal ditolak saat validasi sebelum resolver berjalan. `GraphQLError` yang dilempar diekspos ke klien beserta `extensions`-nya, itulah cara Anda menyertakan `code` yang bisa dibaca mesin dan petunjuk field. Apa pun selain itu — error driver, null dereference — diperlakukan sebagai hal tak terduga dan dikembalikan sebagai "Unexpected error.", jadi catat error aslinya di server sebelum melempar ulang.

### Subscription lewat SSE

```typescript
import { EventEmitter, once } from 'node:events'

const bus = new EventEmitter()
bus.setMaxListeners(0)

const subscribe = (topic: string) =>
  (async function* () {
    while (true) {
      const [payload] = await once(bus, topic)
      yield payload
    }
  })()

const typeDefs = /* GraphQL */ `
  type Subscription {
    bookAdded: Book!
  }
`

const resolvers = {
  Subscription: {
    bookAdded: {
      subscribe: () => subscribe('book:added'),
      resolve: (book: Book) => book
    }
  }
}

// Publikasikan dari mutation atau bagian lain aplikasi
bus.emit('book:added', insertedBook)
```

Yoga melayani subscription lewat Server-Sent Events di endpoint `/graphql` yang sama, jadi tidak perlu server WebSocket atau port terpisah. Klien membutuhkan klien GraphQL yang mendukung SSE, karena `EventSource` biasa tidak bisa mengirim dokumen subscription. Bus `EventEmitter` hanya berlaku untuk satu proses: bila instance lebih dari satu, publikasikan lewat Redis atau NATS, dan pastikan fungsi subscribe membersihkan listener-nya saat klien terputus.

### Hardening dengan Batas Kedalaman, Laju, dan Persisted Operation

```typescript
import { useDepthLimit } from '@envelop/depth-limit'
import { useRateLimiter } from '@envelop/rate-limiter'
import { usePersistedOperations } from '@graphql-yoga/plugin-persisted-operations'

const persistedOperations: Record<string, string> = {
  'a1c4f0': /* GraphQL */ `
    query RecentBooks {
      books {
        id
        title
      }
    }
  `
}

const app = new Elysia().use(
  yoga({
    typeDefs: /* GraphQL */ `
      directive @rateLimit(max: Int!, window: String!) on FIELD_DEFINITION

      type Query {
        books: [Book!]! @rateLimit(max: 20, window: "60s")
      }

      type Book {
        id: ID!
        title: String!
        authorId: ID!
      }
    `,
    resolvers,
    maskedErrors: true,
    plugins: [
      useDepthLimit({ maxDepth: 8 }),
      useRateLimiter({
        identifyFn: (ctx: { request: Request }) =>
          ctx.request.headers.get('x-forwarded-for') ?? 'anonymous'
      }),
      usePersistedOperations({
        getPersistedOperation: (key: string) => persistedOperations[key] ?? null
      })
    ]
  })
)
```

Aktifkan ini secara bertahap. `useDepthLimit` dan `useRateLimiter` aman dinyalakan langsung — rate limiter hanya berlaku pada field yang membawa directive `@rateLimit`, dan directive itu harus dideklarasikan di SDL persis seperti di atas. `usePersistedOperations` mengubah kontrak klien: setelah aktif, request yang membawa teks dokumen alih-alih hash yang dikenal akan ditolak, jadi kirim manifest ke klien lebih dulu dan matikan GraphiQL pada saat yang sama.

### Menguji Operasi GraphQL dengan app.handle

```typescript
import { describe, expect, it } from 'bun:test'
import { app } from '../src/index'

const gql = async (query: string, variables?: Record<string, unknown>) => {
  const response = await app.handle(
    new Request('http://localhost/graphql', {
      method: 'POST',
      headers: { 'content-type': 'application/json' },
      body: JSON.stringify({ query, variables })
    })
  )
  return (await response.json()) as {
    data?: Record<string, unknown>
    errors?: unknown[]
  }
}

describe('graphql', () => {
  it('mengembalikan daftar book', async () => {
    const { data, errors } = await gql('query { books { id title } }')
    expect(errors).toBeUndefined()
    expect(Array.isArray(data?.books)).toBe(true)
  })

  it('menolak mutation tanpa autentikasi', async () => {
    const { errors } = await gql(
      'mutation { createBook(input: { title: "T", authorId: "a1" }) { id } }'
    )
    expect(errors?.[0]).toMatchObject({
      extensions: { code: 'UNAUTHENTICATED' }
    })
  })
})
```

`app.handle()` menjalankan hook Elysia dan pipeline Yoga yang sama seperti request sungguhan, tanpa port yang harus di-bind dan tanpa server yang bocor antar tes. Periksa `errors` berdasarkan kode, bukan string pesan, dan kirim nilai lewat variables alih-alih menyisipkannya ke teks query.

### Cache Respons per Sesi

```typescript
import { useResponseCache } from '@graphql-yoga/plugin-response-cache'

const app = new Elysia().use(
  yoga({
    typeDefs,
    resolvers,
    plugins: [
      useResponseCache({
        ttl: 60_000,
        session: (request: Request) => request.headers.get('authorization')
      })
    ]
  })
)
```

`ttl` dalam milidetik dan `session` mengembalikan kunci cache untuk pemanggil, sehingga pengunjung anonim berbagi satu bucket sementara setiap user terautentikasi mendapat bucket privat. Kembalikan `null` dari `session` hanya untuk data yang benar-benar publik. Jaga TTL tetap pendek untuk apa pun yang bisa diubah mutation, dan perlakukan cache ini sebagai tambahan — bukan pengganti — DataLoader per request.
