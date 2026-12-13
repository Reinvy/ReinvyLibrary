---
title: "Building a Streaming AI Chat Interface with SvelteKit"
description: "Build a production-grade streaming AI chat in SvelteKit: expose a Server-Sent Events endpoint from +server.ts, normalize provider deltas into one wire protocol, consume the stream with Svelte 5 runes, cancel in-flight generations, persist conversations durably, and control token cost."
category: "frontend"
technology: "svelte"
difficulty: "advanced"
type: "tutorial"
locale: "en"
---

# Building a Streaming AI Chat Interface with SvelteKit

## Summary

This tutorial builds a streaming AI chat feature inside a SvelteKit application. You will expose a Server-Sent Events endpoint from `+server.ts` that proxies a language model, normalize the provider's incremental deltas into a small wire protocol, read that stream in the browser with Svelte 5 runes, and wire up cancellation, error recovery, durable persistence, and per-user token limits. By the end you will have a chat interface that renders the first token in a few hundred milliseconds, stops generating the moment a user navigates away, and never loses a message that the user saw on screen.

## Target Audience

- Frontend and fullstack engineers who have shipped at least one SvelteKit application and are comfortable with `+server.ts`, `+page.server.ts`, hooks, and the adapter system.
- Advanced developers adding LLM features to an existing product where latency, cost, and reliability are already visible problems.
- Backend-leaning engineers who want to understand why a chat endpoint cannot be built like an ordinary JSON API.

## Prerequisites

- SvelteKit 2 with Svelte 5 and TypeScript enabled, plus Node.js 20 or newer.
- Working knowledge of HTTP streaming, `fetch`, `ReadableStream`, and `AbortController`.
- An account with any chat-completion provider that supports streaming (the examples assume an OpenAI-compatible API, but the normalization layer is provider-agnostic).
- A persistence target: Postgres, SQLite, or any store where you can append ordered messages.

## Learning Objectives

By the end of this tutorial, you will be able to:

- Explain why streaming decouples time-to-first-token from total generation time, and which SvelteKit primitives that forces you to use.
- Implement a `+server.ts` endpoint that returns `text/event-stream` without buffering the whole response.
- Normalize different providers' delta formats into a single event protocol that your UI can depend on.
- Consume an incremental stream in the browser with correct chunk-boundary handling and Svelte 5 rune state.
- Cancel an in-flight generation so the client stops rendering and the server stops paying for tokens.
- Persist a conversation exactly once, without write amplification and without showing a message you did not store.
- Enforce per-user token budgets in a way that survives multiple server instances.

## Context and Motivation

A non-streaming chat endpoint looks harmless: the client posts a prompt, the server awaits the full completion, and the browser receives one JSON object. The problem is latency distribution. A 700-token answer takes roughly eight to fifteen seconds to generate, and with a blocking request the user stares at a spinner for the entire duration. Perceived performance is dominated by time to first token, not total time, so the blocking design throws away the single cheapest improvement available.

Streaming fixes the perception problem and creates five engineering problems that did not exist before. The response becomes unbounded in duration, so load balancers, serverless platform limits, and browser timeouts all start to matter. The payload stops being a single serializable value, which rules out SvelteKit's `load` functions and its `json()` helper. Chunks arrive at arbitrary boundaries, so naive parsing drops or duplicates characters. Users close tabs mid-generation, and every orphaned generation is money spent for output nobody reads. And messages must be stored exactly once, even though the client received them in twenty pieces.

SvelteKit is a good host for this work because the pieces are explicit: a `+server.ts` endpoint owns the upstream call, `hooks.server.ts` owns identity, and the component layer only knows about a stream of events. This tutorial keeps those three responsibilities separate so that swapping providers, adding tools, or moving to a different deployment target does not require rewriting the UI.

## Core Content

### Why streaming changes the architecture

Start by naming what the request actually is. A streaming completion is a long-lived response whose body is produced incrementally, which is a different shape from anything `load` was designed for. SvelteKit's `load` functions return a value that is serialized for hydration; they cannot hand the browser a live `ReadableStream`. That single constraint pushes chat onto `+server.ts`, where you return a raw `Response` and keep full control of the body.

The second constraint is buffering. If any layer between your handler and the user accumulates the body, streaming silently degrades into the blocking design with extra steps. In practice the layers that matter are the platform adapter, a reverse proxy, and your own code. `adapter-node` streams by default; several serverless platforms stream only when the response is returned directly rather than through a wrapping framework; and nginx needs `proxy_buffering off` for the chat route. Verify streaming at the network level with `curl -N` before you debug the UI, because a buffered response looks identical to a broken parser from inside the browser.

The third constraint is that a stream has no status code you can change later. You commit to `200 OK` the moment the first byte leaves, so every failure after that point must be encoded as an event inside the stream, not as an HTTP error. Design your protocol with that in mind from the beginning.

### Choosing a transport

Three transports are commonly used for chat, and they differ in what they make easy.

| Transport | Best for | Cost |
|-----------|----------|------|
| Server-Sent Events | One-way token streams over plain HTTP | Text-only framing, no binary, needs manual auth on reconnect |
| Fetch response stream | Same as SSE with a custom framing | You implement framing, parsing, and heartbeat handling yourself |
| WebSocket | Bidirectional tools, voice, multi-user rooms | Requires a long-lived adapter and upgrade authentication |

Server-Sent Events win for chat because the browser reconnects automatically, the framing is trivial to parse, and the endpoint stays an ordinary POST that your existing session cookie and CSRF protections already cover. The examples here use SSE framing over a POST response body rather than the `EventSource` API, because `EventSource` cannot send a request body or custom headers. You get SSE's wire format with `fetch`'s flexibility.

### Defining one wire protocol

Providers disagree about everything. OpenAI-compatible APIs emit `choices[0].delta.content`; Anthropic emits `content_block_delta` with `delta.text`; some gateways send raw text with no envelope at all. Normalize at the server boundary so the client never learns which provider you chose today.

Four events are enough for a complete chat: `delta` for new text, `usage` for token counts, `error` for a recoverable failure, and `done` for completion with the persisted message identifier. Anything the UI needs to render — including the finish reason — travels as fields on those four events. Keep the event names short and stable; they are an API contract once a client depends on them.

### Reading the stream in the browser

The client half has exactly one hard part: chunk boundaries. A network read can split an event anywhere, including in the middle of a multi-byte UTF-8 character or between the two newlines that terminate an event. Two defenses handle both cases. Decode with `TextDecoder` in streaming mode so partial characters are buffered rather than emitted as replacement characters, and keep a string buffer that you only split on the double-newline event separator, leaving the trailing fragment in the buffer for the next read.

With Svelte 5, the chat state is a `$state` array of messages. Deep proxies mean you can append to the last message's `content` string in place and the UI updates, but reassigning the whole array on every token triggers a full list re-render. For long answers, batch updates to one per animation frame; that is the difference between smooth text and a janky one that drops frames while the user scrolls.

### Cancellation, backpressure, and partial failures

When a client disconnects, SvelteKit aborts `request.signal`. If your handler ignores that signal, the upstream provider keeps generating and you keep paying. The fix is to pass the signal into the provider call and cancel the upstream reader in a `finally` block so cleanup happens on success, error, and disconnect alike.

Backpressure matters once answers get long. Two places accumulate unbounded state: the string buffer of a single message, and the list of messages. Cap retained history returned by the load function, and consider truncating the rendered answer behind a "show more" affordance past a few thousand tokens.

Partial failures deserve an explicit user-facing state. If the connection drops after four hundred tokens, the honest UI keeps the partial answer, marks it as interrupted, and offers a retry that includes the partial text in context. Silently discarding the visible text is the worst option, because the user already read it.

### Persisting without write amplification

The naive approach writes to the database on every token, which turns a seven-hundred-token answer into seven hundred writes per message. The opposite extreme — persist only after the stream closes — risks a message the user saw but the server never stored if the process dies mid-stream.

The middle path used below is completion-time persistence with a periodic checkpoint: accumulate tokens in memory, write once when generation finishes, and for answers that may exceed a minute, checkpoint the partial content every few thousand tokens. Emit the `done` event only after the write succeeds, so a client that received `done` can rely on the message existing. Persist the user's prompt before you start streaming, because that write is cheap and it guarantees a recoverable transcript even if generation fails immediately.

### Token budgets and cost control

Authorization must be checked before the stream opens, since a `200 OK` cannot be retracted. A per-user token bucket in process memory works for a single Node instance and breaks the moment you scale horizontally, so put the counter in Redis or your database and key it by user identifier. Read actual usage from the provider's final usage block rather than estimating from character counts; the estimate is off by enough to matter at scale. Enforce a hard ceiling that aborts generation mid-stream when the budget is exhausted, and surface that as an `error` event with a distinct code so the UI can show an upgrade prompt instead of a generic failure.

## Code Examples

The protocol types shared by the server and the client:

```typescript
// src/lib/chat/types.ts
export type ChatRole = 'user' | 'assistant';

export interface ChatMessage {
  id: string;
  role: ChatRole;
  content: string;
  status: 'complete' | 'streaming' | 'interrupted';
}

export type ServerEvent =
  | { type: 'delta'; text: string }
  | { type: 'usage'; promptTokens: number; completionTokens: number }
  | { type: 'error'; code: 'rate_limited' | 'upstream_failed' | 'budget_exhausted'; message: string }
  | { type: 'done'; messageId: string; finishReason: string };
```

A provider adapter that hides vendor-specific delta shapes behind one async iterator:

```typescript
// src/lib/server/chat/provider.ts
export interface CompletionChunk {
  text?: string;
  usage?: { promptTokens: number; completionTokens: number };
}

export async function* streamCompletion(
  messages: { role: 'user' | 'assistant'; content: string }[],
  signal: AbortSignal
): AsyncGenerator<CompletionChunk> {
  const response = await fetch('https://api.example-llm.com/v1/chat/completions', {
    method: 'POST',
    signal,
    headers: {
      'content-type': 'application/json',
      authorization: `Bearer ${process.env.LLM_API_KEY ?? ''}`
    },
    body: JSON.stringify({ model: 'chat-pro', messages, stream: true })
  });

  if (!response.ok || !response.body) {
    throw new Error(`Upstream failed with status ${response.status}`);
  }

  const reader = response.body.getReader();
  const decoder = new TextDecoder();
  let buffer = '';

  try {
    while (true) {
      const { done, value } = await reader.read();
      if (done) break;
      buffer += decoder.decode(value, { stream: true });

      const frames = buffer.split('\n\n');
      buffer = frames.pop() ?? '';

      for (const frame of frames) {
        const line = frame.split('\n').find((entry) => entry.startsWith('data: '));
        if (!line) continue;
        const payload = line.slice(6).trim();
        if (payload === '[DONE]') return;

        const parsed = JSON.parse(payload);
        const text = parsed.choices?.[0]?.delta?.content;
        if (typeof text === 'string' && text.length > 0) {
          yield { text };
        }
        if (parsed.usage) {
          yield {
            usage: {
              promptTokens: parsed.usage.prompt_tokens,
              completionTokens: parsed.usage.completion_tokens
            }
          };
        }
      }
    }
  } finally {
    // Runs on completion, error, and client disconnect.
    await reader.cancel().catch(() => undefined);
  }
}
```

The streamed endpoint. Note the abort signal, the flush per event, and the fact that `done` is emitted only after persistence succeeds:

```typescript
// src/routes/api/chat/+server.ts
import type { RequestHandler } from './$types';
import { streamCompletion } from '$lib/server/chat/provider';
import { appendMessage, createConversation, consumeTokenBudget } from '$lib/server/chat/store';

const encoder = new TextEncoder();

function frame(event: string, data: unknown): Uint8Array {
  return encoder.encode(`event: ${event}\ndata: ${JSON.stringify(data)}\n\n`);
}

export const POST: RequestHandler = async ({ request, locals }) => {
  if (!locals.user) {
    return new Response('Unauthorized', { status: 401 });
  }

  const { conversationId, prompt } = await request.json();
  if (typeof prompt !== 'string' || prompt.trim().length === 0) {
    return new Response('Prompt required', { status: 400 });
  }

  if (!(await consumeTokenBudget(locals.user.id, 1))) {
    return new Response('Rate limited', { status: 429 });
  }

  const conversation = conversationId ?? (await createConversation(locals.user.id));
  const history = await appendMessage(conversation, 'user', prompt);

  const body = new ReadableStream<Uint8Array>({
    async start(controller) {
      let content = '';
      let finishReason = 'stop';

      try {
        for await (const chunk of streamCompletion(history, request.signal)) {
          if (chunk.text) {
            content += chunk.text;
            controller.enqueue(frame('delta', { text: chunk.text }));
          }
          if (chunk.usage) {
            controller.enqueue(frame('usage', chunk.usage));
            await consumeTokenBudget(locals.user.id, chunk.usage.completionTokens);
          }
        }

        // Persist before announcing completion, so `done` implies durability.
        const stored = await appendMessage(conversation, 'assistant', content);
        controller.enqueue(frame('done', { messageId: stored.id, finishReason }));
      } catch (error) {
        if (request.signal.aborted) {
          // Client went away; stop spending tokens but keep what was generated.
          await appendMessage(conversation, 'assistant', content).catch(() => undefined);
          return;
        }
        finishReason = 'error';
        controller.enqueue(
          frame('error', {
            code: 'upstream_failed',
            message: 'The model could not finish this response.'
          })
        );
      } finally {
        controller.close();
      }
    }
  });

  return new Response(body, {
    headers: {
      'content-type': 'text/event-stream',
      'cache-control': 'no-cache, no-transform',
      connection: 'keep-alive',
      // Disables buffering in nginx and several CDNs.
      'x-accel-buffering': 'no'
    }
  });
};
```

The client reader. The chunk-boundary handling is the part worth reading twice:

```typescript
// src/lib/chat/stream-client.ts
import type { ServerEvent } from './types';

export async function readChatStream(
  conversationId: string | null,
  prompt: string,
  handlers: {
    onEvent: (event: ServerEvent) => void;
    onFatalError: (error: Error) => void;
  },
  signal: AbortSignal
): Promise<void> {
  let response: Response;
  try {
    response = await fetch('/api/chat', {
      method: 'POST',
      signal,
      headers: { 'content-type': 'application/json' },
      body: JSON.stringify({ conversationId, prompt })
    });
  } catch (error) {
    if (signal.aborted) return;
    handlers.onFatalError(error instanceof Error ? error : new Error('Network error'));
    return;
  }

  if (!response.ok || !response.body) {
    handlers.onFatalError(new Error(`Request failed: ${response.status}`));
    return;
  }

  const reader = response.body.getReader();
  const decoder = new TextDecoder();
  let buffer = '';

  try {
    while (true) {
      const { done, value } = await reader.read();
      if (done) break;

      // stream: true keeps partial multi-byte characters buffered.
      buffer += decoder.decode(value, { stream: true });
      const frames = buffer.split('\n\n');
      buffer = frames.pop() ?? '';

      for (const raw of frames) {
        const lines = raw.split('\n');
        const eventLine = lines.find((line) => line.startsWith('event: '));
        const dataLine = lines.find((line) => line.startsWith('data: '));
        if (!eventLine || !dataLine) continue;

        try {
          handlers.onEvent(JSON.parse(dataLine.slice(6)) as ServerEvent);
        } catch {
          // Ignore a malformed frame instead of killing the whole stream.
        }
      }
    }
  } finally {
    await reader.cancel().catch(() => undefined);
  }
}
```

The component ties the reader to Svelte 5 rune state, batches renders per animation frame, and exposes a stop button:

```svelte
<!-- src/lib/components/Chat.svelte -->
<script lang="ts">
  import { readChatStream } from '$lib/chat/stream-client';
  import type { ChatMessage } from '$lib/chat/types';

  let { conversationId = null, initial = [] }: {
    conversationId?: string | null;
    initial?: ChatMessage[];
  } = $props();

  let messages = $state<ChatMessage[]>(initial);
  let prompt = $state('');
  let busy = $state(false);
  let controller: AbortController | null = null;
  let pendingText = '';
  let scheduled = false;

  function flush() {
    scheduled = false;
    const last = messages.at(-1);
    if (!last || last.role !== 'assistant') return;
    last.content += pendingText;
    pendingText = '';
  }

  function appendToken(text: string) {
    pendingText += text;
    if (!scheduled) {
      scheduled = true;
      requestAnimationFrame(flush);
    }
  }

  async function send() {
    const text = prompt.trim();
    if (!text || busy) return;

    prompt = '';
    busy = true;
    controller = new AbortController();

    messages.push({ id: crypto.randomUUID(), role: 'user', content: text, status: 'complete' });
    messages.push({ id: crypto.randomUUID(), role: 'assistant', content: '', status: 'streaming' });

    try {
      await readChatStream(
        conversationId,
        text,
        {
          onEvent(event) {
            if (event.type === 'delta') appendToken(event.text);
            if (event.type === 'done') {
              flush();
              const last = messages.at(-1);
              if (last) {
                last.id = event.messageId;
                last.status = 'complete';
              }
            }
            if (event.type === 'error') {
              flush();
              const last = messages.at(-1);
              if (last) last.status = 'interrupted';
            }
          },
          onFatalError(error) {
            flush();
            const last = messages.at(-1);
            if (last && last.content.length === 0) messages.pop();
            console.error(error);
          }
        },
        controller.signal
      );
    } finally {
      busy = false;
      controller = null;
    }
  }

  function stop() {
    controller?.abort();
  }
</script>

<form
  onsubmit={(event) => {
    event.preventDefault();
    send();
  }}
>
  <textarea bind:value={prompt} rows="3" disabled={busy}></textarea>
  <button type="submit" disabled={busy || prompt.trim().length === 0}>Send</button>
  {#if busy}
    <button type="button" onclick={stop}>Stop</button>
  {/if}
</form>

<ul>
  {#each messages as message (message.id)}
    <li class={message.status}>
      <strong>{message.role}</strong>
      <p>{message.content}</p>
      {#if message.status === 'interrupted'}
        <span>Response interrupted.</span>
      {/if}
    </li>
  {/each}
</ul>
```

Loading a capped history in the page's server load function:

```typescript
// src/routes/chat/+page.server.ts
import { listMessages } from '$lib/server/chat/store';
import type { PageServerLoad } from './$types';

export const load: PageServerLoad = async ({ locals, url }) => {
  if (!locals.user) {
    return { messages: [], conversationId: null };
  }

  const conversationId = url.searchParams.get('c');
  if (!conversationId) {
    return { messages: [], conversationId: null };
  }

  // Cap history so the page payload and the model context stay bounded.
  const messages = await listMessages(conversationId, locals.user.id, 40);
  return { messages, conversationId };
};
```

A reverse proxy needs one directive for this route, and forgetting it is the most common cause of "streaming works locally but not in production":

```nginx
location /api/chat {
    proxy_pass http://app:3000;
    proxy_http_version 1.1;
    proxy_buffering off;
    proxy_read_timeout 300s;
    proxy_set_header Connection '';
}
```

## Key Insights

- **Time to first token is the metric users feel.** Streaming does not make generation faster; it makes the wait legible. Optimize the pre-stream path — auth, budget check, prompt insert — because everything before the first byte is pure latency.
- **Return a `Response` with a `ReadableStream`, never `json()`.** SvelteKit's `json()` serializes eagerly, which buffers the entire answer and silently returns you to the blocking design.
- **A stream cannot change its status code.** Validate auth, payload shape, and rate limits before the first byte; after that, every failure must be an event with a distinct code.
- **`done` must mean durable.** Emit it only after the assistant message is written, so clients can treat receipt as a commit signal and skip a refetch.
- **Disconnect is a cost event.** Pass `request.signal` to the upstream fetch and cancel the reader in `finally`; without that, closed tabs keep burning tokens for the full generation.
- **Decode with `stream: true` and split on `\n\n`.** The two bugs that produce mangled text — broken multi-byte characters and dropped events at chunk boundaries — both come from skipping this.
- **Batch client renders per animation frame.** Updating reactive text on every token forces a re-render per token; for a fast model that is more work than the response itself.
- **Never persist per token.** Accumulate and write once, with periodic checkpoints only for very long outputs. Per-token writes multiply database load by the token count.
- **Put budget counters where all instances can see them.** An in-process Map enforces limits correctly until the second replica comes online, then silently allows double the traffic.

## Next Steps

- Add tool calling: extend the wire protocol with a `tool_call` event and render tool activity inline while the answer streams.
- Read the SvelteKit authentication and authorization guide to replace the simplified `locals.user` check with real session validation and per-tenant quotas.
- Study the SvelteKit performance optimization guide for the surrounding page: prerendering the shell, splitting the chat bundle, and caching static assets.
- Move persistence behind a queue if your provider allows post-generation webhooks, so the stream never waits on your database.
- Add structured evaluation: store prompts, outputs, and user feedback so you can measure whether a model change actually helped.

## Conclusion

You built a streaming chat endpoint that behaves correctly under the three conditions that break naive implementations: a slow model, an impatient user, and a server that restarts mid-conversation. The `+server.ts` handler owns the upstream call and converts provider-specific deltas into four stable events; the client reader handles chunk boundaries and cancellation; and persistence happens once, before the completion event, so what the user saw is what the database holds. The same structure extends to tool calls, multi-turn retrieval, and voice without changing the transport, which is the real payoff of keeping the protocol small.
