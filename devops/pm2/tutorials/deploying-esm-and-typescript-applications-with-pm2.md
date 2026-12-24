---
title: "Deploying ESM and TypeScript Applications with PM2"
description: "Run ESM and TypeScript services under PM2: CommonJS ecosystem files, compile-first versus runtime loaders, cluster-mode flags, source maps, watch mode, and graceful shutdown."
category: "devops"
technology: "pm2"
difficulty: "advanced"
type: "tutorial"
locale: "en"
---

# Deploying ESM and TypeScript Applications with PM2

## Summary

PM2 was built around CommonJS assumptions that quietly break in a modern `"type": "module"` TypeScript project. This tutorial walks through the three places PM2 touches your module system — the ecosystem config file, the interpreter that starts your entry point, and the flags passed to cluster workers — and shows how to deploy an ESM TypeScript service with either a compile-first or a runtime-loader strategy, complete with source maps, readiness signaling, and graceful shutdown.

## Target Audience

- Platform engineers and backend developers who already operate Node.js services under PM2 and are moving a codebase to ESM and TypeScript (advanced).

## Prerequisites

- Node.js 20 or newer and PM2 5 (`npm install -g pm2@5`).
- A TypeScript HTTP service with a `src/` directory, plus familiarity with `pm2` ecosystem files and cluster mode.

## Learning Objectives

By the end of this tutorial, you will be able to:
- Explain which PM2 defaults assume CommonJS and what fails when `package.json` sets `"type": "module"`.
- Name the PM2 config file so that it loads inside an ESM package.
- Choose between compiling TypeScript ahead of time and running it through a runtime loader, and justify the trade-off per workload.
- Pass loader and source-map flags into cluster-mode workers through the ecosystem file instead of the command line.
- Wire readiness signaling, graceful shutdown, and readable stack traces into an ESM entry point.

## Context and Motivation

A Node.js project that adopts `"type": "module"` and TypeScript usually keeps working in development and then fails on the first `pm2 start`: the ecosystem file throws `ERR_REQUIRE_ESM`, a `.ts` entry point dies with a syntax error because PM2 handed it to plain `node`, or source maps disappear in production logs. None of these failures mean PM2 is incompatible with ESM — each one comes from a specific assumption in PM2 (config loaded with `require()`, interpreter guessed from the extension, flags taken from the CLI rather than the config) and each has one explicit fix.

## Core Content

### Why PM2 defaults assume CommonJS

PM2 predates native ESM. It reads its ecosystem file with `require()`, selects an interpreter based on the script's extension, and in cluster mode forks workers through its own wrapper process. An ESM package breaks all three assumptions in visible ways: `export default` in an ecosystem file is not loadable by `require()` on older Node releases, a `.ts` file is not runnable by the `node` interpreter at all, and flags typed on the `pm2 start` command line are not stored in the process list, so a later `pm2 resurrect` starts workers without them.

### The ecosystem file must be CommonJS

Because PM2 requires the config file, an ESM package needs a `.cjs` extension for it. PM2 5 resolves `ecosystem.config.cjs` by default; if your build does not pick it up, pass `--config ecosystem.config.cjs` explicitly. Keep the file in CommonJS syntax (`module.exports`) even though every other file in the repository uses `import` — the config is read by PM2, not by your application bundler or TypeScript compiler.

### Strategy 1: compile first, run JavaScript

The safest production shape: `tsc` emits to `dist/`, and PM2 starts `dist/server.js` with the plain `node` interpreter. Advantages are concrete — no transpiler runs inside each cluster worker, startup is fast, memory per worker stays low, and the artefact you tested is the artefact you run. The cost is a build step in the deploy pipeline and keeping `.map` files next to the emitted JavaScript so stack traces stay readable.

### Strategy 2: run TypeScript directly with a loader

When a build step is inconvenient, a loader such as `tsx` runs the source directly: `node --import tsx src/server.ts`. In PM2 the same thing is expressed with `interpreter: "node"`, `node_args: "--import tsx"`, and `script: "src/server.ts"`. Remember that `--loader tsx` is the older spelling and prints an `ExperimentalWarning` on Node 20 and later; `--import` is the stable form. A loader runs in-process in every worker, so startup time and resident memory grow with the instance count — acceptable for internal tools and small fork-mode services, rarely the right default for an eight-worker public API.

### Cluster mode and loader flags

In cluster mode PM2 forks workers from a wrapper process, and flags declared in `node_args` are forwarded to each worker as `execArgv`. That is why `--import tsx` and `--enable-source-maps` belong in the ecosystem file: they are replayed for every worker and survive `pm2 save` and `pm2 resurrect`. Flags passed only on the command line (`pm2 start src/server.ts --node-args="--import tsx"`) work for that start but are not part of the saved process description, which is a classic reason a service works after deployment and breaks after a host reboot. Compile-first remains the recommendation for cluster mode because it removes a transpiler from every worker.

### Source maps for readable stack traces

Set `"sourceMap": true` and `"inlineSources": true` in `tsconfig.json`, then start Node with `--enable-source-maps` (in `node_args`). Error logs under `~/.pm2/logs/` then point at `src/server.ts` line numbers instead of `dist/server.js`. Runtime loaders such as `tsx` register their own source-map support, so you can skip the flag on that path. Never ship `.map` files with secrets embedded in `inlineSources` if your build can inline environment values — keep build-time substitution explicit.

### Readiness and graceful shutdown in ESM

ESM gives you top-level `await`, which makes readiness honest: connect the database, warm the cache, start listening, and only then call `process.send("ready")` so `wait_ready` releases the worker. Keep `listen_timeout` larger than the slowest initialization path, otherwise PM2 declares the worker ready while it is still connecting. For shutdown, register `SIGINT` and `SIGTERM` handlers that close the HTTP server, drain in-flight requests, close database pools, and exit with code 0 — the same pattern works in both fork and cluster mode, and ESM changes nothing about `process` events.

### Watch mode during development

PM2's watcher restarts the whole process on change, which is slow for type-heavy code but fine for small services: `watch: ["src"]`, `ignore_watch: ["node_modules", "dist", "logs"]`, and `watch_delay: 500` to debounce editor writes. Pair it with `tsx` so a restart does not pay a `tsc` compilation, and keep the watcher disabled in production configs (`watch: false`) to avoid restarts triggered by log or upload directories.

### Native type stripping in modern Node

Recent Node releases (22.18+ and 23.6+) strip TypeScript types without any loader: `node src/server.ts` just works. The constraints matter for PM2 deployments: only erasable syntax is allowed (no `enum`, `namespace`, or constructor parameter properties unless you enable `--experimental-transform-types`), relative imports must carry explicit `.ts` extensions, `tsconfig.json` needs `allowImportingTsExtensions` with `noEmit`, and `paths` aliases are not resolved at runtime. When your code stays inside those limits, `interpreter: "node"` with a `.ts` script is a valid third strategy — verify the Node version on every host with `node --version` before relying on it.

## Code Examples

### Project layout

```text
ts-service/
├── ecosystem.config.cjs
├── package.json
├── tsconfig.json
├── src/
│   ├── db.ts
│   └── server.ts
└── dist/          # emitted by tsc, not committed
```

### package.json and tsconfig.json

```json
{
  "name": "ts-service",
  "private": true,
  "type": "module",
  "scripts": {
    "build": "tsc -p tsconfig.json",
    "start": "node --enable-source-maps dist/server.js"
  },
  "dependencies": {
    "express": "^4.19.2",
    "pg": "^8.12.0"
  },
  "devDependencies": {
    "@types/express": "^4.17.21",
    "@types/node": "^20.14.0",
    "typescript": "^5.5.0"
  }
}
```

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "outDir": "dist",
    "rootDir": "src",
    "sourceMap": true,
    "inlineSources": true,
    "strict": true,
    "skipLibCheck": true
  },
  "include": ["src"]
}
```

### The ecosystem file

```javascript
// ecosystem.config.cjs — CommonJS on purpose: PM2 loads it with require()
module.exports = {
  apps: [
    {
      name: "ts-api",
      script: "dist/server.js",
      instances: "max",
      exec_mode: "cluster",
      cwd: __dirname,
      node_args: "--enable-source-maps",
      env: {
        NODE_ENV: "production",
        PORT: 3000
      },
      wait_ready: true,
      listen_timeout: 15000,
      kill_timeout: 5000,
      max_memory_restart: "400M",
      watch: false
    }
  ]
};
```

For the runtime-loader strategy, swap only the script-related keys: `interpreter: "node"`, `node_args: "--import tsx --enable-source-maps"`, `script: "src/server.ts"`, and set `instances: 2` while you measure per-worker memory.

### The application entry point

```typescript
import express from "express";
import { pool } from "./db.js";

const app = express();
const port = Number(process.env.PORT ?? 3000);

app.get("/health", async (_req, res) => {
  try {
    await pool.query("SELECT 1");
    res.json({ status: "ok" });
  } catch (error) {
    res.status(503).json({ status: "degraded", error: String(error) });
  }
});

const server = app.listen(port);

async function shutdown(signal: string): Promise<void> {
  console.log(`${signal} received, draining connections`);
  server.close(async () => {
    await pool.end();
    process.exit(0);
  });
}

process.on("SIGTERM", () => void shutdown("SIGTERM"));
process.on("SIGINT", () => void shutdown("SIGINT"));

// Top-level await: initialization finishes before the worker claims readiness
await pool.query("SELECT 1");
if (process.send) {
  process.send("ready");
}
console.log(`listening on ${port}`);
```

### The deploy script

```bash
#!/usr/bin/env bash
set -euo pipefail

cd /srv/ts-service

git pull --ff-only
npm ci
npm run build

# startOrReload starts on first deploy and reloads afterwards
pm2 startOrReload ecosystem.config.cjs --env production
pm2 save

# Confirm the worker picked up the new build and its flags
pm2 describe ts-api | grep -E "script path|exec cwd|node args"
pm2 jlist > /tmp/pm2-state.json
```

### Compile-first Dockerfile

```dockerfile
FROM node:20-bookworm AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY tsconfig.json ./
COPY src ./src
RUN npm run build && npm prune --omit=dev

FROM node:20-bookworm-slim
WORKDIR /app
ENV NODE_ENV=production
COPY --from=build /app/node_modules ./node_modules
COPY --from=build /app/dist ./dist
COPY ecosystem.config.cjs ./
RUN npm install -g pm2@5
CMD ["pm2-runtime", "ecosystem.config.cjs"]
```

## Key Insights

- PM2 loads its ecosystem file with `require()`, so an ESM package needs `ecosystem.config.cjs`; a `.js` config using `export default` fails before your code even starts.
- Put loader and source-map flags in `node_args` inside the ecosystem file, not on the `pm2 start` command line, so `pm2 save` and `pm2 resurrect` reproduce the exact worker environment.
- Compile-first is the lower-risk default for cluster mode: no transpiler per worker, predictable memory, and stack traces that match the tested artefact once `--enable-source-maps` is enabled.
- Runtime loaders such as `tsx` are convenient but cost startup time and memory per instance — fine for fork-mode tools, questionable for `instances: "max"`.
- In ESM, top-level `await` makes readiness meaningful: complete database and cache initialization before `process.send("ready")` and size `listen_timeout` above the slowest path.
- Native type stripping works on current Node releases only under strict constraints (erasable syntax, explicit `.ts` extensions, no path aliases) — check `node --version` on each host before switching interpreters.

## Next Steps

- Review the [PM2 Production Deployment and Monitoring Guide](../guides/pm2-production-deployment-guide.md) to align logging, memory limits, and alerting with this setup.
- Extend the deploy script with the health-gated rollout from the [PM2 Zero-Downtime Deployment Tutorial](pm2-zero-downtime-deployment-tutorial.md).
- Work through the [PM2 Multi-Runtime Process Supervision Guide](../guides/pm2-multi-runtime-process-supervision-guide.md) if the same host also runs Python or Go services.

## Conclusion

TypeScript and ESM do not require abandoning PM2 — they require telling PM2 explicitly what CommonJS used to tell it implicitly. Name the config file `.cjs`, choose compile-first for cluster workloads or a loader for small services, carry Node flags in `node_args`, and finish the entry point with honest readiness and a clean shutdown. With those four decisions in place, `pm2 startOrReload` runs ESM TypeScript services as predictably as it runs CommonJS ones.
