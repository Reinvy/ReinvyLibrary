---
title: "Calling Native Libraries with Bun FFI"
description: "A project-based tutorial on calling native code from Bun with bun:ffi — loading a prebuilt shared library through dlopen, compiling C at runtime with cc(), mapping FFIType descriptors, exchanging structs through out-params, streaming progress through JSCallback, and keeping the boundary measured, tested, and crash-aware."
category: "backend"
technology: "bun"
difficulty: "advanced"
type: "tutorial"
locale: "en"
---

# Calling Native Libraries with Bun FFI

## Summary

In this project-based tutorial you will build **nativekit**, a byte-scanning service whose hot loop lives in C. You write the C yourself, then bind it two different ways — compiled at runtime with `cc()` and compiled ahead of time into a shared library loaded through `dlopen()` — behind one TypeScript API. The tutorial concentrates on the parts that actually bite: FFIType descriptors, 64-bit values that arrive as BigInt, null-terminated strings, structs that can only travel through out-params, JavaScript callbacks invoked from C, and the fact that a bad pointer kills the process instead of throwing. The finished project serves byte, line, match, and CRC-32 statistics over `Bun.serve()` and ships with tests that pin the C memory layout to the TypeScript reader.

## Target Audience

- Backend and systems developers who need to reuse a C library, a Rust or Zig static library, or a hot loop that plain JavaScript cannot afford.
- Bun developers who want to understand what `bun:ffi` does at the ABI level and where its edges are.
- Engineers comfortable with pointers, `size_t`, and manual memory management in C — this is not an introduction to C.

## Prerequisites

- Bun installed (`bun --version`) with `bun:ffi` available, plus `clang` or `gcc` for the `dlopen()` half of the tutorial.
- Working C knowledge: pointer arithmetic, `uint8_t *` buffers, `sizeof`, and the idea that the caller owns the length.
- TypeScript fluency with `ArrayBuffer`, `TypedArray`, and `DataView`.
- Familiarity with `bun test` and a healthy skepticism about benchmarks.

## Learning Objectives

By the end of this tutorial, you will be able to:

- Describe what `bun:ffi` exposes and decide when a Node-API addon is the better choice.
- Load a prebuilt shared library with `dlopen()` and declare every symbol explicitly.
- Compile C at runtime with `cc()` and explain the trade-offs that buys.
- Translate a C signature into an `FFIType` descriptor, including which types become BigInt.
- Pass a JavaScript string into C and read a C string back without creating dangling references.
- Exchange a C struct through an out-param and read its fields at the correct byte offsets.
- Hand a JavaScript function to C with `JSCallback` and release it when the call finishes.
- Measure the per-call cost of the boundary and move blocking native work off the event loop.

## Context and Motivation

Most of the libraries worth calling are C ABI: compression codecs, image resizers, SQLite, cryptographic primitives, protocol parsers. A tight byte loop with a predictable cost model is exactly what JavaScript engines cannot express, so the boundary is not a curiosity — it is the escape hatch every serious backend runtime needs.

Node's answer is a Node-API addon: a C++ file, a compile step, a rebuild whenever the ABI moves, and boilerplate around argument extraction and reference counting. `bun:ffi` removes the middle layer. JavaScriptCore implements `dlopen`, `linkSymbols`, `CFunction`, and `JSCallback` natively, argument conversion and result boxing happen inside the engine, and hot call sites compile down through the DFG and FTL JIT tiers into direct native calls. Bun's own benchmark puts this path at roughly two to six times faster than Node's FFI route.

That speed comes with an explicit asterisk: `bun:ffi` is **experimental**, with known bugs, and the Bun documentation's own advice is not to rely on it in production — it recommends a Node-API module as the most stable way to reach native code. A useful mental model: FFI is a sharp, fast tool for internal tools, batch pipelines, and performance-critical leaf functions that you can test hard; Node-API is the durable contract when the native module is an API other people depend on. This tutorial teaches the sharp tool and treats its edges as first-class content.

The happy path — calling `add(1, 2)` — takes five lines. The work is in the boundary: strings that are not strings, structs that cannot be returned by value, 64-bit integers that turn into BigInt, callbacks you must free, and pointers that convert a bug into a segmentation fault rather than an exception. That is where this tutorial spends its time.

## Core Content

### What bun:ffi actually exposes

The module is small enough to hold in your head:

- `dlopen(name, symbols)` — loads an existing shared library (`.so`, `.dylib`, `.dll`) and resolves each named symbol with `dlsym`. Returns an object with `symbols` and `close()`.
- `cc(options)` — compiles ISO C11 source with Bun's embedded TinyCC at runtime, links it into the process, and returns the same `symbols` plus `close()` shape.
- `linkSymbols(symbols)` — builds a library object out of function pointers you already hold, without name lookup.
- `CFunction` — wraps a single raw function pointer into a callable JavaScript function.
- `JSCallback` — wraps a JavaScript function so it can be passed to C as a function pointer.
- `CString` — reads a UTF-8 C string at a pointer into a JavaScript string, optionally bounded by a byte length.
- `ptr`, `read`, `toArrayBuffer`, `toBuffer` — pointer extraction and memory reads.
- `suffix`, `FFIType` — the platform library extension and the type enum.

Two design rules follow from that list. First, nothing is reflected: every symbol you want has to be declared, and the key must be the exact C symbol name. Second, nothing is managed: Bun converts values at the call boundary but never allocates or frees your buffers for you.

### Loading a prebuilt library with dlopen

`dlopen()` takes a library name or a file path, plus a dictionary of symbol descriptors. The library name can be a bare name the OS loader resolves (`"libz"`, `"sqlite3"`) or an explicit path like `./libfastscan.so`. Because the extension differs per platform, the module exports `suffix`, which is `"so"`, `"dylib"`, or `"dll"` depending on the system you are on.

Every symbol needs its own descriptor — there is no default for arguments, and a missing entry means the symbol simply is not on `symbols`. Types can be written as `FFIType` enum members or as plain strings, and the string form is the one most codebases use because it reads like the C prototype.

A quick smoke test against the system C library shows the whole shape, including two details worth internalizing: a `usize` return arrives as a BigInt, and a `cstring` argument accepts a JavaScript string directly.

```typescript
import { dlopen, suffix } from "bun:ffi";

const libc = dlopen(suffix === "dylib" ? "libSystem.B.dylib" : "libc.so.6", {
  strlen: { args: ["cstring"], returns: "usize" },
});

console.log(libc.symbols.strlen("hello")); // 5n — a BigInt, not a number
libc.close();
```

If a symbol is missing or the library cannot be loaded, `dlopen()` throws. `close()` releases the handle; calling a symbol after `close()` is undefined behavior, so treat the handle as request-scoped or module-scoped and never hold both a handle and a function reference past its lifetime without reason.

### Compiling C at runtime with cc()

`cc()` compiles C11 source with TinyCC and links it into the running process, which means you can ship a project with no build step at all: edit the C file, rerun `bun run`, and the new code is live. The source can be a path string, a `BunFile`, or a URL — in a bundled project the idiomatic form is an import with the `file` type attribute, which tells Bun to treat the file as an asset instead of trying to parse C as JavaScript:

```typescript
import source from "../fastscan.c" with { type: "file" };
```

The default compiler flags are `-std=c11 -Wl,--export-all-symbols -g -O2`. The `library` option maps to `-l` and links system libraries (`library: ["sqlite3"]`), `flags` passes raw compiler flags (include directories and frameworks), and `define` injects preprocessor definitions such as `NDEBUG`.

Three trade-offs decide when `cc()` is the right tool:

- **Startup cost.** Compilation happens on first import. Small sources compile in milliseconds; a few thousand lines of C will be felt every time the process starts.
- **Code quality.** TinyCC is a fast single-pass compiler, not a vectorizing optimizer. Auto-vectorized loops and heavy math compiled by `clang -O3` are noticeably faster than the same source compiled by TinyCC.
- **Language coverage.** It is C11, not C++ and not every GCC extension. If your code includes `immintrin.h` intrinsics or C++ templates, TinyCC will not save you.

The practical pattern, used for the rest of this tutorial, is to develop against `cc()` and ship a `clang`-built shared library loaded by `dlopen()` — the TypeScript descriptors stay identical, which is exactly why the two should live behind one wrapper module.

Two capability differences are worth memorizing: `buffer_length` works with `dlopen()` and `linkSymbols()` but not with `cc()`, while `napi_env` and `napi_value` work only with `cc()`.

### Mapping C types onto FFIType

The type table is short, but the JavaScript side of it is where surprises live.

| FFIType | C type | JavaScript value |
|---|---|---|
| `char` | `char` | number |
| `i8`, `u8` | `int8_t`, `uint8_t` | number |
| `i16`, `u16` | `int16_t`, `uint16_t` | number |
| `i32`, `u32` | `int32_t`, `uint32_t` | number |
| `i64`, `u64` | `int64_t`, `uint64_t`, `size_t` | BigInt |
| `f32`, `f64` | `float`, `double` | number |
| `bool` | `bool` | boolean |
| `ptr` | `void *` | number |
| `buffer` | `char *` | TypedArray or DataView |
| `cstring` | `char *` | string, or a pointer |
| `function` | function pointer | function or `JSCallback` |

Five rules cover almost every bug you will hit:

1. **64-bit integers are BigInt in both directions.** Passing a plain number where `u64` or `usize` is declared either throws or silently truncates depending on the path; write `3n`. Converting back with `Number()` is fine up to 2^53 and wrong above it.
2. **`buffer` needs the length separately.** The type only passes a pointer; the C function's `size_t len` argument is a separate descriptor entry you must supply. In `dlopen()` you can declare `buffer_length` instead, which fills an unsigned 64-bit length from the same argument — the same TypedArray is passed twice, once as the pointer and once as the length.
3. **Pointers are numbers.** JavaScript numbers hold 53 bits of integer precision, which comfortably covers 48-bit user-space addresses. `ptr` arguments also accept a TypedArray directly, in which case Bun converts the view to its address and keeps it alive until the calling function returns.
4. **`bool` does not coerce.** Pass `true` or `false`; `1` and `0` are rejected.
5. **`buffer` rejects plain strings and `ArrayBuffer`.** It wants a `TypedArray` or `DataView`. When you need a byte view, encode explicitly with `new TextEncoder().encode(text)`.

### Strings are not JavaScript strings

A JavaScript string is UTF-16 or latin1, immutable, and carries its length. A C string is UTF-8, mutable, and ends at the first `\0` byte. `bun:ffi` bridges the two but the lifetimes matter:

- **Returning a string.** `returns: "cstring"` has Bun copy the bytes into a new JavaScript string before the call returns. The native memory stays the native side's problem, so the returned string is safe to keep — and it costs a copy on every call.
- **Passing a string.** `args: ["cstring"]` accepts a JavaScript string *or* a pointer. When you pass a string, Bun transcodes it into a temporary null-terminated UTF-8 buffer that lives only for the duration of the call. So if you declare a function that returns a pointer into its own argument — `strchr` returning `char *` — declare the return as `cstring`, not `ptr`. A `ptr` return would point into a buffer that is freed the moment the call ends.
- **Reading a pointer you own.** `new CString(ptr, byteOffset, byteLength)` reads a UTF-8 string at an address and returns a clone, so it remains valid after the source memory is freed. Omit the length to read to the first null byte; supply it when the C side gives you a length and the buffer may not be terminated.
- **Bytes are not text.** Everything on the wire is UTF-8. If you need exact bytes — arbitrary binary, protocol headers — encode to a `Uint8Array` and pass it as `buffer`, not as a string.

### Structs travel through out-params

`FFIType` has no struct member, and that is not an oversight you can work around with a clever descriptor: struct-by-value return conventions differ between ABIs, so `bun:ffi` does not model them. Every struct crossing the boundary travels through memory instead.

The pattern has three steps:

1. Ask C how big the struct is. Export a tiny function that returns `sizeof(YourStruct)` and allocate exactly that many bytes in JavaScript.
2. Allocate the buffer in JavaScript (`new Uint8Array(size)`), pass it where the C function expects a pointer, and let C write the fields in place. This is the pleasant part of the pattern: no `malloc`, no `free`, no leak, because the memory belongs to a JavaScript object the garbage collector already tracks.
3. Read the fields back with a `DataView` over the same buffer, at the offsets the C compiler chose.

Those offsets require care. On 64-bit platforms (`x86_64`, `arm64`) with the usual ABI rules, an 8-byte field must start at an offset divisible by 8, and the total size is padded to the largest alignment. A struct of three `uint64_t` values followed by a `uint32_t` is 28 bytes of fields plus 4 bytes of tail padding, so offsets 0, 8, 16, and 24 — and `sizeof` returns 32. Write the offsets in a comment next to the C definition, read them little-endian (`true` as the `DataView` argument on every mainstream target), and pin the total size in a test so a new field cannot silently shift everything.

Two lower-level options exist when the pointer is not yours. `read.u32(ptr, offset)` and its siblings read a primitive at an address without creating a `DataView`, which is faster for one-off reads from a native pointer. `toArrayBuffer(ptr, offset, length)` wraps native memory in an `ArrayBuffer`, optionally with a deallocator callback that Bun invokes when the JavaScript object is collected — that callback may run on a GC thread, so it must not call back into JavaScript.

### Calling back into JavaScript with JSCallback

C code that reports progress, compares with a comparator, or decides to cancel needs to call into JavaScript. `new JSCallback(fn, { args, returns })` builds a native function pointer whose trampoline calls your function:

```typescript
import { JSCallback } from "bun:ffi";

const onChunk = new JSCallback(
  (done: bigint, total: bigint) => (done === total ? 1 : 0),
  { args: ["u64", "u64"], returns: "i32" },
);
```

Four details make the difference between a working callback and a leak:

- **BigInt again.** `i64`, `u64`, and `usize` arguments arrive in the callback as BigInt. Convert with `Number()` when you need arithmetic you can print.
- **Close it.** A `JSCallback` allocates a trampoline that the garbage collector does not reclaim for you; call `close()` when the native call is finished. Its `ptr` property becomes `null` afterwards, and using a freed callback pointer is undefined behavior. Create it per call or per request and close it in a `finally` block.
- **It runs synchronously on the JavaScript thread.** The native function blocks until your callback returns, and your callback blocks the whole event loop while it runs. Keep callbacks short; never `await` inside one — async functions are not supported.
- **`.ptr` skips a hop.** Passing `onChunk.ptr` instead of the wrapper object is slightly faster, at the cost of losing the object's lifetime tracking.

When native code calls you from a thread it created, the ordinary callback will crash or warn: the callback belongs to the JavaScript thread that made it. `JSCallback` has experimental thread-safe mode (`threadsafe: true`) for this. In that mode the call from C is asynchronous and the return value is unspecified, so the C side must treat the callback as returning `void` regardless of what you declared.

### Memory ownership, crashes, and the event loop

`bun:ffi` does not manage memory. Whoever allocated frees, and the boundary is where that sentence becomes hard:

- **Buffers you pass in.** JavaScript-owned TypedArrays are passed by address and stay alive for the call — Bun keeps the view alive until the calling function returns, awaits, or yields. A pointer number obtained with `ptr(view)` does not extend that lifetime by itself, so never store the number and use it in a later turn.
- **Buffers C allocates.** If a native function returns memory from `malloc`, wrap it with `toArrayBuffer(ptr, offset, length)` and free it either explicitly in a `finally` or through the deallocator callback. The callback runs on a garbage-collection thread and must not touch JavaScript state.
- **Callbacks.** Every `JSCallback` needs its `close()`, as described above.
- **Pointers have no bounds checks.** Passing a `Uint8Array` of four bytes with a declared length of a billion is valid TypeScript and undefined behavior in C. Bun catches some invalid pointers, not all: the typical outcome is a segmentation fault, which takes down the entire process — every in-flight request, every open connection, the whole server.

That last point is an architectural fact, not a style note. A `try`/`catch` cannot see a segfault, and no amount of defensive JavaScript around the call will help. The defenses are structural:

- Validate every length that crosses the boundary, and derive it from the buffer rather than from client input.
- Prefer the `buffer_length` descriptor in `dlopen()` bindings, where the pointer and the length are read from the same TypedArray at the moment of the call — they cannot disagree.
- Run untrusted native work in a subprocess, where a crash is an exit code instead of an outage.
- Run trusted-but-crash-prone native work in a `Worker`, where a crash kills the worker and the server can spawn another.
- Hardening flags exist: `--no-ffi-cc` disables `cc()` entirely for a process (calls throw with code `ERR_FFI_CC_DISABLED`), and workers inherit the setting or can set it with `execArgv`. The Bun documentation also notes that a future release may add a flag to disable `bun:ffi` altogether.

The final constraint is the event loop. A native call holds the thread it runs on; Bun's HTTP server runs handlers on the main thread. A 200 ms scan is a 200 ms stall for every other request. Anything longer than a few milliseconds belongs in a `Worker`, and the worker boundary is also the crash boundary, so the two concerns are solved by the same move.

## Code Examples

### Project layout

```text
nativekit/
├── fastscan.c
├── package.json
├── src/
│   ├── native.ts
│   ├── scan-worker.ts
│   └── server.ts
├── scripts/
│   ├── build.sh
│   └── crash-probe.ts
└── tests/
    └── fastscan.test.ts
```

### The C source: fastscan.c

The C side is a single file: a stats struct, a CRC-32 routine, a byte counter, a pattern finder, and one function that ties them together and reports progress through a callback.

```c
#include <stddef.h>
#include <stdint.h>
#include <string.h>

/* Mirrored in TypeScript as offsets 0, 8, 16, 24 (little-endian).
   8 + 8 + 8 + 4 bytes of fields, plus 4 bytes of tail padding = 32. */
typedef struct {
  uint64_t bytes;
  uint64_t lines;
  uint64_t matches;
  uint32_t crc;
  uint32_t _pad;
} ScanStats;

typedef int (*progress_cb)(uint64_t done, uint64_t total);

static uint32_t crc32_update(uint32_t crc, const uint8_t *buf, size_t len) {
  crc = ~crc;
  for (size_t i = 0; i < len; i++) {
    crc ^= (uint32_t)buf[i];
    for (int bit = 0; bit < 8; bit++) {
      uint32_t mask = (uint32_t)(-(int32_t)(crc & 1u));
      crc = (crc >> 1) ^ (0xEDB88320u & mask);
    }
  }
  return ~crc;
}

size_t scan_stats_size(void) {
  return sizeof(ScanStats);
}

uint64_t scan_count(const uint8_t *buf, size_t len, uint8_t needle) {
  uint64_t count = 0;
  for (size_t i = 0; i < len; i++) {
    if (buf[i] == needle) count++;
  }
  return count;
}

/* Same work, with the length filled in by bun:ffi's buffer_length type. */
uint64_t scan_count_auto(const uint8_t *buf, uint64_t len, uint8_t needle) {
  return scan_count(buf, (size_t)len, needle);
}

int64_t scan_find(const uint8_t *hay, size_t haylen, const uint8_t *needle, size_t needlelen) {
  if (needlelen == 0 || needlelen > haylen) return -1;
  uint8_t first = needle[0];
  size_t limit = haylen - needlelen;
  for (size_t i = 0; i <= limit; ) {
    const uint8_t *p = memchr(hay + i, first, limit - i + 1);
    if (p == NULL) return -1;
    size_t pos = (size_t)(p - hay);
    if (needlelen == 1 || memcmp(hay + pos + 1, needle + 1, needlelen - 1) == 0) {
      return (int64_t)pos;
    }
    i = pos + 1;
  }
  return -1;
}

int scan_stats(const uint8_t *buf, size_t len, uint8_t needle, progress_cb on_progress, ScanStats *out) {
  if (out == NULL) return -1;
  uint32_t crc = crc32_update(0, buf, len);
  uint64_t matches = 0;
  uint64_t lines = 0;
  const size_t step = 4u * 1024u * 1024u;
  for (size_t i = 0; i < len; i++) {
    uint8_t b = buf[i];
    if (b == needle) matches++;
    if (b == (uint8_t)'\n') lines++;
    if (on_progress != NULL && ((i + 1) % step) == 0) {
      if (on_progress((uint64_t)(i + 1), (uint64_t)len) != 0) return 1;
    }
  }
  if (on_progress != NULL) {
    if (on_progress((uint64_t)len, (uint64_t)len) != 0) return 1;
  }
  out->bytes = (uint64_t)len;
  out->lines = lines;
  out->matches = matches;
  out->crc = crc;
  return 0;
}
```

Note the three return conventions deliberately in one file: `scan_stats` returns an `int` status with the payload written through `out`; `scan_find` returns `int64_t` with `-1` as a sentinel; `scan_count` returns an unsigned 64-bit count. They map to `i32`, `i64`, and `u64` — three different JavaScript result types.

### Binding the library with cc()

The wrapper module declares every symbol once and re-exports a typed API:

```typescript
import { cc, FFIType, JSCallback } from "bun:ffi";
import source from "../fastscan.c" with { type: "file" };

export const native = cc({
  source,
  define: { NDEBUG: "1" },
  symbols: {
    scan_stats_size: { args: [], returns: "u64" },
    scan_count: { args: ["buffer", "u64", "u8"], returns: "u64" },
    scan_find: { args: ["buffer", "u64", "buffer", "u64"], returns: "i64" },
    scan_stats: {
      args: ["buffer", "u64", "u8", "function", "ptr"],
      returns: "i32",
    },
  },
});
```

Read the descriptors against the C prototypes: `scan_count` takes `const uint8_t *` as `buffer`, `size_t` as `u64`, `uint8_t` as `u8`, and returns `u64`. `scan_stats` takes the progress callback as `function` and the out-param as `ptr`, because a `Uint8Array` passed to a `ptr` argument is converted to its address automatically.

Compile and smoke-test it:

```bash
bun -e 'const { native } = await import("./src/native.ts"); const bytes = new TextEncoder().encode("banana"); console.log(native.symbols.scan_count(bytes, bytes.byteLength, 0x61));'
```

The output is `3n` — a BigInt, matching the `u64` return type.

### Binding the same C with dlopen and buffer_length

Compile the identical source into a shared library:

```bash
#!/usr/bin/env bash
set -euo pipefail

cc_bin="${CC:-clang}"
if [ "$(uname -s)" = "Darwin" ]; then
  "$cc_bin" -O3 -shared -fPIC -Wall -Wextra -o libfastscan.dylib fastscan.c
else
  "$cc_bin" -O3 -shared -fPIC -Wall -Wextra -o libfastscan.so fastscan.c
fi
```

Then bind it, adding the one descriptor `cc()` cannot express:

```typescript
import { dlopen, suffix } from "bun:ffi";

export const fastscan = dlopen(`./libfastscan.${suffix}`, {
  scan_stats_size: { args: [], returns: "u64" },
  scan_count: { args: ["buffer", "u64", "u8"], returns: "u64" },
  scan_count_auto: { args: ["buffer", "buffer_length", "u8"], returns: "u64" },
  scan_find: { args: ["buffer", "u64", "buffer", "u64"], returns: "i64" },
  scan_stats: {
    args: ["buffer", "u64", "u8", "function", "ptr"],
    returns: "i32",
  },
});
```

`scan_count_auto` declares `buffer_length` instead of `u64` for its second argument, so the length is read from the buffer at the moment of the call and the two cannot drift apart. The JavaScript call passes the same view twice:

```typescript
const bytes = new TextEncoder().encode("banana");
console.log(fastscan.symbols.scan_count_auto(bytes, bytes, 0x61)); // 3n
```

Both bindings expose the same four functions, so `src/native.ts` can pick between them at startup — `cc()` when no build step has run, the shared library when one has. Keeping the descriptors identical is what makes that swap mechanical.

### Reading the stats struct without copying

Now the TypeScript API, with the out-param, the callback, and the struct read in one place:

```typescript
import { JSCallback } from "bun:ffi";
import { native } from "./native";

const STATS_SIZE = Number(native.symbols.scan_stats_size());

export interface ScanStats {
  bytes: number;
  lines: number;
  matches: number;
  crc: number;
}

export function scanStats(
  input: Uint8Array,
  needle: number,
  onProgress?: (done: number, total: number) => boolean,
): ScanStats {
  const out = new Uint8Array(STATS_SIZE);
  const callback = new JSCallback(
    (done: bigint, total: bigint) =>
      onProgress && onProgress(Number(done), Number(total)) ? 1 : 0,
    { args: ["u64", "u64"], returns: "i32" },
  );

  try {
    const status = native.symbols.scan_stats(
      input,
      input.byteLength,
      needle,
      callback,
      out,
    );
    if (status !== 0) {
      throw new Error(status === 1 ? "scan cancelled" : "native call failed");
    }

    const view = new DataView(out.buffer, out.byteOffset, out.byteLength);
    return {
      bytes: Number(view.getBigUint64(0, true)),
      lines: Number(view.getBigUint64(8, true)),
      matches: Number(view.getBigUint64(16, true)),
      crc: view.getUint32(24, true),
    };
  } finally {
    callback.close();
  }
}
```

Three things to notice. The output buffer is a plain `Uint8Array` — C writes into JavaScript heap memory, and the `DataView` reads the result without any copy. The byte length is derived from `input.byteLength` on the JavaScript side, so the C loop can never be told to read more than the view holds. And `callback.close()` sits in a `finally` so a thrown exception cannot leak the trampoline.

### Streaming progress with a JSCallback

With the wrapper in place, progress and cancellation are just a function argument:

```typescript
const input = new Uint8Array(await Bun.file("access.log").arrayBuffer());

let reported = 0;
const stats = scanStats(input, "4".charCodeAt(0), (done, total) => {
  const percent = total === 0 ? 100 : Math.floor((done / total) * 100);
  if (percent >= reported + 25) {
    reported = percent;
    console.log(`scanned ${percent}%`);
  }
  return false; // return true to cancel: C returns 1 and scanStats throws
});

console.log(`${stats.matches} matches, crc32 ${stats.crc.toString(16)}`);
```

The callback fires after every 4 MiB chunk and once at the end. Because the callback runs on the JavaScript thread inside the native call, those `console.log` lines are the only thing the event loop gets to do during the scan — which is the reason the next section moves the work to a worker.

### Serving scans over HTTP with Bun.serve()

The server accepts a body, derives the needle from the query string, and returns the stats with timing:

```typescript
import { scanStats } from "./native";

export default {
  port: Number(Bun.env.PORT ?? 3000),
  async fetch(req: Request): Promise<Response> {
    const url = new URL(req.url);
    if (req.method !== "POST" || url.pathname !== "/scan") {
      return new Response("POST /scan?needle=a with a request body", { status: 404 });
    }

    const param = url.searchParams.get("needle") ?? "a";
    const needle = param.charCodeAt(0) & 0xff;
    const body = new Uint8Array(await req.arrayBuffer());

    const started = Bun.nanoseconds();
    const stats = scanStats(body, needle);
    const elapsedMs = (Bun.nanoseconds() - started) / 1_000_000;

    return Response.json({ ...stats, ms: elapsedMs });
  },
};
```

Run it with `bun run src/server.ts` and exercise it:

```bash
curl -s -X POST "http://localhost:3000/scan?needle=a" --data-binary @access.log
```

This works, and it has a flaw worth fixing before it leaves your laptop: the scan blocks the HTTP thread. A large upload freezes every other request for the duration. The fix is a worker, and it is small:

```typescript
// src/scan-worker.ts
import { scanStats } from "./native";

self.onmessage = (event: MessageEvent<{ bytes: Uint8Array; needle: number }>) => {
  const { bytes, needle } = event.data;
  self.postMessage(scanStats(bytes, needle));
};
```

```typescript
// inside the fetch handler
const worker = new Worker(new URL("./scan-worker.ts", import.meta.url));

function scanInWorker(bytes: Uint8Array, needle: number): Promise<unknown> {
  return new Promise((resolve, reject) => {
    worker.onmessage = (event) => resolve(event.data);
    worker.onerror = (event) => reject(new Error(event.message));
    worker.postMessage({ bytes, needle }, [bytes.buffer]);
  });
}
```

The transfer list moves the buffer instead of copying it, and a segfault inside the worker takes down the worker rather than the server — the crash boundary and the event-loop boundary are the same boundary.

### Measuring the boundary cost

Before optimizing, measure what a call costs when it does almost nothing:

```typescript
import { native } from "./native";

const one = new Uint8Array([0x61]);

function bench(label: string, iterations: number, fn: () => void): void {
  const start = Bun.nanoseconds();
  for (let i = 0; i < iterations; i++) fn();
  const ms = (Bun.nanoseconds() - start) / 1_000_000;
  console.log(`${label}: ${ms.toFixed(2)} ms for ${iterations} calls`);
}

bench("native scan_count on 1 byte", 1_000_000, () => {
  native.symbols.scan_count(one, 1, 0x61);
});

bench("javascript loop on 1 byte", 1_000_000, () => {
  let count = 0;
  for (let i = 0; i < one.length; i++) if (one[i] === 0x61) count++;
});
```

The native version loses badly at one byte per call — the per-call overhead, including the BigInt allocation for the `u64` return, dwarfs a single comparison. Now run the same experiment on a megabyte buffer and the picture inverts completely. That is the only benchmark result that matters here: **the boundary is cheap per call and expensive per crossing**, so the design rule is to cross once with a big buffer, never once per element.

### Tests that hold the ABI together

The C layout and the TypeScript reader are two independent descriptions of the same memory. A test is what keeps them from drifting:

```typescript
import { describe, expect, test } from "bun:test";
import { native, scanStats } from "../src/native";

const STATS_SIZE = Number(native.symbols.scan_stats_size());

describe("fastscan", () => {
  test("C struct size matches the offsets the reader uses", () => {
    expect(STATS_SIZE).toBe(32);
  });

  test("counts matches and newlines", () => {
    const input = new TextEncoder().encode("banana\nbandana\n");
    const stats = scanStats(input, 0x61);
    expect(stats.bytes).toBe(input.byteLength);
    expect(stats.lines).toBe(2);
    expect(stats.matches).toBe(6);
  });

  test("crc32 agrees with Bun.hash.crc32", () => {
    const input = new TextEncoder().encode("the quick brown fox");
    expect(scanStats(input, 0x20).crc).toBe(Bun.hash.crc32(input));
  });

  test("scan_find returns -1 when the needle is absent", () => {
    const hay = new TextEncoder().encode("banana");
    const needle = new TextEncoder().encode("xyz");
    const at = native.symbols.scan_find(hay, hay.byteLength, needle, needle.byteLength);
    expect(at).toBe(-1n);
  });

  test("cancelling from the callback surfaces as an error", () => {
    const input = new TextEncoder().encode("banana");
    expect(() => scanStats(input, 0x61, () => true)).toThrow("scan cancelled");
  });
});
```

The second test is the one that earns its keep. Adding a field to `ScanStats` changes `sizeof` and shifts every offset; the size assertion fails immediately instead of letting the reader return a plausible but wrong number in production.

### Isolating a crash in a subprocess

Because a native crash cannot be caught in-process, the way to test the failure mode is to run it somewhere else:

```typescript
// scripts/crash-probe.ts
import { dlopen, suffix } from "bun:ffi";

const lib = dlopen(`./libfastscan.${suffix}`, {
  scan_count: { args: ["buffer", "u64", "u8"], returns: "u64" },
});

const buffer = new Uint8Array(4);
// Valid TypeScript, undefined behavior in C: the length claims a gigabyte.
lib.symbols.scan_count(buffer, 1_000_000_000, 0x61);
console.log("survived");
```

```typescript
// run it from a test or a script
const proc = Bun.spawn([process.execPath, "scripts/crash-probe.ts"], {
  stderr: "pipe",
});

const code = await proc.exited;
console.log(code === 0 ? "native call survived" : `process died with exit code ${code}`);
```

Whether the probe actually dies depends on whether the over-read lands in mapped memory, which is precisely why this is a subprocess and not a unit test. On a typical Linux box the process dies with a non-zero code and stderr carries a segmentation fault; the printing process stays alive and the report is data it can act on.

## Key Insights

- **Amortize the crossing, not the call.** The boundary costs tens of nanoseconds per invocation and a BigInt allocation for 64-bit returns; a native loop wins only when one call does enough work. Pass the whole buffer.
- **A descriptor mismatch is silent corruption.** Nothing validates that your `u32` matches the C `uint64_t`, or that the length argument is paired with the right buffer. The type table is the contract, and a test pinned to `sizeof` is the enforcement.
- **BigInt is the price of 64-bit.** `u64`, `i64`, and `usize` return BigInts. For hot paths, return `u32` and promote only when the data genuinely needs 64 bits.
- **Strings are copies, not references.** A `cstring` return is cloned, so it is safe to keep; a JavaScript string passed as a `cstring` argument is a temporary that dies with the call, so never return a pointer into it as `ptr`.
- **Structs only move through memory you own.** Allocate in JavaScript, pass a pointer, read with a `DataView` at offsets that the C compiler chose — and expose `sizeof` from C instead of hardcoding it.
- **Every `JSCallback` must be closed.** The trampoline is not garbage collected; create it per call and close it in a `finally`, or leak a little native memory on every request.
- **Crashes are an architectural concern.** A bad pointer is a segfault, not an exception. Validate lengths on the JavaScript side, prefer `buffer_length` where available, and put risky native work in a worker or a subprocess so the blast radius is one worker or one exit code.
- **The event loop does not get an exception either.** Any native call longer than a few milliseconds belongs in a worker; the same move also isolates crashes, so it solves two problems at once.
- **`bun:ffi` is experimental by the documentation's own admission.** Reach for it where you can test hard and deploy narrowly; reach for a Node-API module when the native boundary is a contract for other people.

## Next Steps

- Add a second binding to a library you did not write — `libz` for compression or `libsqlite3` for a real database version check — and compare `dlopen()` against the `cc()` path on the same machine.
- Move the scanner into `cc()`-compiled SIMD-free C, then compare it against a `clang -O3` build of the same source loaded with `dlopen()` to see what TinyCC costs.
- Replace the progress callback with a cancel flag written into the out-param struct so the C loop can read a shared byte instead of calling back for every chunk.
- Study the Bun worker threads and parallelism guide in this repository to design the worker pool this project needs.
- Read the advanced Bun syllabus for the runtime internals that sit under this boundary — the JSC engine bindings, memory management, and native addons.
- Read the Bun performance optimization guide in this repository for profiling the native call path with `bun --inspect` and the CPU profiler.

## Conclusion

You built a byte scanner in C, bound it twice — once compiled at runtime with `cc()`, once as a shared library opened with `dlopen()` — and served it from `Bun.serve()` with statistics that stay honest because a test pins the C struct layout to the TypeScript reader. Along the way you handled the four things that make FFI work: explicit FFIType descriptors, BigInt at 64 bits, strings that are copied rather than referenced, and structs that must travel through memory you own.

The habit worth keeping is the one about the boundary: cross it once with a large buffer, validate every length on this side, close every callback, and put anything that could crash or stall into a worker. Those four rules turn a sharp experimental API into a component you can reason about. From here, the natural next step is deciding whether your native boundary is a private performance trick or a published contract — the first stays on `bun:ffi`, and the second belongs in a Node-API addon.
