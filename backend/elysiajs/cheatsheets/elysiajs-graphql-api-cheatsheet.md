---
title: "Elysia.js GraphQL API Cheatsheet"
description: "A quick reference for serving GraphQL from Elysia.js with the GraphQL Yoga plugin — schema and resolvers, per-request context, DataLoader batching, subscriptions over SSE, depth and rate limits, response caching, persisted operations, and in-process tests."
category: "backend"
technology: "elysiajs"
difficulty: "advanced"
type: "cheatsheet"
locale: "en"
---

# Elysia.js GraphQL API Cheatsheet

## Quick Reference Table

| Action | Code | Description |
|--------|------|-------------|
| Install the plugin | `bun add elysia @elysia/graphql-yoga graphql` | Adds the Yoga plugin and its `graphql` peer; the same plugin is also published as `@elysiajs/graphql-yoga` |
| Mount GraphQL | `.use(yoga({ typeDefs, resolvers }))` | Registers the endpoint at `/graphql`, with GraphiQL served on GET |
| Move the endpoint | `yoga({ path: '/api/graphql' })` | Serves operations and GraphiQL from another path |
| Disable GraphiQL | `yoga({ graphiql: false })` | Stops the browser IDE from being served |
| Define the schema | `typeDefs: /* GraphQL */ \`type Query { ... }\`` | SDL string parsed once at startup |
| Attach resolvers | `resolvers: { Query: { ... } }` | Field functions keyed by type name |
| Per-request context | `context: ({ request }) => ({ ... })` | Runs once per HTTP request; the only safe home for per-request state |
| Resolver signature | `(parent, args, ctx, info) => ...` | Four positional arguments, in that order |
| Read an argument | `args.id` | Values already coerced to the SDL scalar types |
| Batch lookups | `ctx.loaders.authorById.load(book.authorId)` | DataLoader batching with per-request cache |
| Expose an error | `throw new GraphQLError('...', { extensions: { code: 'BAD_USER_INPUT' } })` | `GraphQLError` reaches the client; other exceptions are masked |
| Masked errors | `maskedErrors: true` (default) | Unexpected failures become "Unexpected error." |
| Depth limit | `plugins: [useDepthLimit({ maxDepth: 8 })]` | Rejects deeply nested operations before execution |
| Rate limit | `useRateLimiter({ identifyFn })` | Per-field limits driven by the `@rateLimit` directive in the SDL |
| Response cache | `useResponseCache({ ttl, session })` | Caches results per session key, TTL in milliseconds |
| Persisted operations | `usePersistedOperations({ getPersistedOperation })` | Executes only operation hashes present in your store |
| Subscriptions | `resolvers: { Subscription: { ... } }` | Delivered over SSE on the same endpoint |
| Batched requests | POST a JSON array of operations to `/graphql` | Yoga runs them in one HTTP round trip |
| Test without a port | `app.handle(new Request(...))` | Drives the full Elysia plus Yoga pipeline in-process |

## Common Commands

### Installing and Wiring the Plugin

```bash
# Elysia plus the GraphQL Yoga plugin; the peer `graphql` package is required
bun add elysia @elysia/graphql-yoga graphql

# Optional helpers used in the snippets below
bun add dataloader @envelop/depth-limit @envelop/rate-limiter @graphql-yoga/plugin-response-cache @graphql-yoga/plugin-persisted-operations

# Start the dev server with hot reload
bun run --watch src/index.ts
```

### Introspection and Endpoint Checks

```bash
# Run an operation; GraphiQL is served on GET at the same path
curl -s -X POST http://localhost:3000/graphql \
  -H 'content-type: application/json' \
  -d '{"query":"{ books { id title } }"}'

# List every type the executable schema exposes (introspection)
curl -s -X POST http://localhost:3000/graphql \
  -H 'content-type: application/json' \
  -d '{"query":"{ __schema { types { name } } }"}' > /tmp/schema-types.json

# Check that a CORS preflight reaches the endpoint through Elysia
curl -s -i -X OPTIONS http://localhost:3000/graphql \
  -H 'Origin: http://localhost:5173' \
  -H 'Access-Control-Request-Method: POST'
```

### Type-Checking and Tests

```bash
# Run resolver and schema tests without starting a listener
bun test

# Resolver types are inferred from typeDefs, so a type-check catches schema drift
bunx tsc --noEmit
```

## Code Snippets

### Minimal Yoga Server with TypeDefs and Resolvers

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

The plugin registers a POST handler for operations and a GET handler for GraphiQL at the same path. Resolver parameter types are inferred from `typeDefs` (the plugin uses Mobius), so there is no code generation step on the server side. REST routes keep working alongside the endpoint — file uploads, webhooks and health checks are usually better as plain Elysia routes.

### Moving the Endpoint and Turning GraphiQL Off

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

GraphiQL follows `path`, so it moves with the endpoint. Leaving the IDE enabled in production hands every visitor a schema browser; turn it off there, or keep it behind an authenticated Elysia guard. Introspection itself is still enabled when GraphiQL is off, which is why persisted operations are the control that actually narrows the public surface.

### Per-Request Context with Auth and Loaders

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

The context function runs once per HTTP request, which is what makes it the right place for the authenticated user and for fresh DataLoader instances. Never build loaders or cache sessions at module scope — that turns a per-request cache into a cross-user data leak. Register the CORS plugin before the yoga plugin so browser clients can reach the endpoint.

### DataLoader for Batched Field Resolution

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

The batch function receives every key queued in the same tick and must return one result per key, in order. Return an `Error` for a single missing key instead of throwing, so one bad row does not fail the whole list. Because the loader is created in `context`, its cache lasts exactly one request and never serves stale authors to the next caller.

### Mutations with Input Types and GraphQLError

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

Input types keep the mutation signature strict, so unknown fields are rejected during validation before the resolver runs. A thrown `GraphQLError` is exposed to the client with its `extensions`, which is how you attach a machine-readable `code` and a field hint. Anything else — a driver error, a null dereference — is treated as unexpected and returned as "Unexpected error.", so log the original on the server before rethrowing.

### Subscriptions over SSE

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

// Publish from a mutation or elsewhere in the app
bus.emit('book:added', insertedBook)
```

Yoga serves subscriptions over Server-Sent Events on the same `/graphql` endpoint, so no separate WebSocket server or port is needed. Clients need an SSE-capable GraphQL client, because a plain `EventSource` cannot send the subscription document. The `EventEmitter` bus is single-process only: with more than one instance, publish through Redis or NATS instead, and make sure the subscribe function cleans up its listener when the client disconnects.

### Hardening with Depth, Rate, and Persisted Operation Limits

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

Enable these in stages. `useDepthLimit` and `useRateLimiter` are safe to turn on immediately — the rate limiter only applies to fields that carry the `@rateLimit` directive, and the directive must be declared in the SDL exactly as shown. `usePersistedOperations` changes the client contract: once active, a request carrying a document text instead of a known hash is rejected, so ship the manifest to your clients first and disable GraphiQL at the same time.

### Testing GraphQL Operations with app.handle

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
  it('returns the book list', async () => {
    const { data, errors } = await gql('query { books { id title } }')
    expect(errors).toBeUndefined()
    expect(Array.isArray(data?.books)).toBe(true)
  })

  it('rejects an unauthenticated mutation', async () => {
    const { errors } = await gql(
      'mutation { createBook(input: { title: "T", authorId: "a1" }) { id } }'
    )
    expect(errors?.[0]).toMatchObject({
      extensions: { code: 'UNAUTHENTICATED' }
    })
  })
})
```

`app.handle()` runs the same Elysia hooks and Yoga pipeline as a live request, with no port to bind and no server to leak between tests. Assert on `errors` codes rather than message strings, and pass variables instead of interpolating values into query text.

### Response Caching per Session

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

`ttl` is in milliseconds and `session` returns the cache key for the caller, so anonymous visitors share one bucket while each authenticated user gets a private one. Return `null` from `session` only for genuinely public data. Keep TTLs short for anything a mutation can change, and treat this cache as an addition to — never a replacement for — the per-request DataLoader.
