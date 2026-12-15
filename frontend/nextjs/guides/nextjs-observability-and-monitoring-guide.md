---
title: "Next.js Production Observability and Monitoring Guide"
description: "A production-grade guide to instrumenting the App Router with OpenTelemetry: the instrumentation hook, request-scoped tracing across Server Components and Server Actions, structured logs, error capture with source maps, field Web Vitals, SLO burn-rate alerting, and bounding telemetry overhead."
category: "frontend"
technology: "nextjs"
difficulty: "advanced"
type: "guide"
locale: "en"
---

# Next.js Production Observability and Monitoring Guide

## Introduction

A Next.js App Router request is not one process doing one thing. The same URL can be handled by edge middleware, a React Server Component render on Node.js, a streamed Suspense boundary that flushes in several chunks, a Server Action posted back to the same route, and a data layer that talks to Postgres or an upstream API. When a page is slow or a user reports a failure, the framework gives you almost nothing to look at: no request id in the HTML, no timing breakdown, and stack traces that point into minified chunks.

Observability in Next.js is therefore a wiring problem, not a library problem. Once the wiring is right, the tools are ordinary OpenTelemetry: traces that follow a request from the proxy through the render into the data layer, structured logs that carry the same trace and span identifiers, metrics that answer "how often" rather than "how slow", field Web Vitals that describe what real users experienced, and alerts tied to a stated objective instead of a CPU percentage.

This guide covers Next.js 15 App Router deployments that are either self-hosted (a Node.js container behind a proxy) or running on a platform that accepts OTLP export. Everything that depends on the Node.js SDK is called out where it matters, because the edge runtime cannot run that SDK.

## Best Practices

- **Instrument the process once, not every page.** A single registration point (`instrumentation.ts`) opens spans for every inbound request; page and data-layer code only adds attributes and child spans. Per-page setup drifts and gets forgotten on new routes.
- **Give every request an identity.** A request id generated at the edge and echoed in a response header lets a user paste one string into a bug report and lets you join logs across middleware, render, and Server Actions.
- **Attach business attributes, but keep span names low-cardinality.** A span named `GET /products/[slug]` with a `product.id` attribute can be grouped; a span named `GET /products/9f3c...` produces one row per product and destroys every aggregation.
- **Keep high-cardinality values out of metric labels.** User ids, raw URLs, error messages, and free-text search terms belong in logs or span attributes. Metric labels should be limited to route pattern, method, status class, runtime, and tenant tier.
- **Log one JSON object per line, with `trace_id` and `span_id`.** A log line without the trace id cannot be pivoted into the trace that explains it. Redact `authorization`, `cookie`, and any token field at the logger, not at the call site.
- **Treat server timings and field Web Vitals as separate signals.** Server spans explain why the HTML was late; real-user metrics explain why a fast server still felt slow. Lab Lighthouse scores are a debugging aid, not a monitoring signal.
- **Sample at the head and never drop errors.** Exporting 100% of production traces usually costs more than the app; 5-10% head sampling plus tail sampling at the collector keeps every error trace and a representative slice of the rest.
- **Send telemetry asynchronously and bound its cost.** Batch spans, compress the export, filter static assets and health checks at the SDK, and drain the exporter on shutdown. A synchronous exporter in the request path converts an observability outage into an application outage.
- **Alert on symptoms and error-budget burn, not on causes.** A 5xx ratio, a p95 latency target, or an LCP p75 regression is actionable; a CPU spike may be a deploy that is working correctly under load.
- **Publish source maps to your error tracker, not to the public.** Stack traces from production are useless without maps and dangerous with them public. Generate hidden maps, upload them at build time, and keep them out of the served bundle.

## Implementation Steps

### Step 1: Choose the export path and install dependencies

Two paths are common. `@vercel/otel` registers the OpenTelemetry SDK for both the Node.js and edge runtimes in a few lines and exports over OTLP. A manual `NodeSDK` setup gives control over the resource, sampler, instrumentation list, and multiple exporters, but only works on Node.js.

```bash
npm install @vercel/otel @opentelemetry/api
# Only needed for the manual NodeSDK path
npm install @opentelemetry/sdk-node @opentelemetry/sdk-metrics \
  @opentelemetry/sdk-trace-base @opentelemetry/resources \
  @opentelemetry/exporter-trace-otlp-http @opentelemetry/exporter-metrics-otlp-http \
  @opentelemetry/auto-instrumentations-node
```

Configure the deployment with standard OpenTelemetry environment variables so the exporter configuration lives outside the code:

```bash
export OTEL_EXPORTER_OTLP_ENDPOINT="http://collector.internal:4318"
export OTEL_SERVICE_NAME="storefront-web"
export OTEL_RESOURCE_ATTRIBUTES="deployment.environment=production,service.version=${GIT_SHA}"
export OTEL_TRACES_SAMPLER="parentbased_traceidratio"
export OTEL_TRACES_SAMPLER_ARG="0.1"
export OTEL_EXPORTER_OTLP_COMPRESSION="gzip"
```

### Step 2: Register the instrumentation hook

`instrumentation.ts` at the project root (or inside `src/`) runs once per server process at startup. It is not per request, and it is compiled for both runtimes, so Node-only imports must not sit at module scope.

```typescript
// instrumentation.ts
import { registerOTel } from "@vercel/otel";

export function register() {
    registerOTel({
        serviceName: process.env.OTEL_SERVICE_NAME ?? "storefront-web",
        instrumentationConfig: {
            fetch: {
                // static chunks and image optimizer requests add noise, not signal
                ignoreUrls: [/\/_next\/static\//, /\/_next\/image/],
            },
        },
    });
}
```

The hook was experimental in Next.js 14 (`experimental.instrumentationHook`) and is stable in Next.js 15. If no spans appear at all, this is the first file to verify — a misplaced `instrumentation.ts` is silently skipped.

### Step 3: Take manual control with NodeSDK

Use this variant when you need a custom resource, a specific sampler, or the metrics pipeline. The runtime check matters: importing `@opentelemetry/sdk-node` during an edge build fails the build itself.

```typescript
// instrumentation.ts
export async function register() {
    // the edge runtime has no Node SDK; bail out before the dynamic imports
    if (process.env.NEXT_RUNTIME !== "nodejs") return;

    const { NodeSDK } = await import("@opentelemetry/sdk-node");
    const { BatchSpanProcessor } = await import("@opentelemetry/sdk-trace-base");
    const { PeriodicExportingMetricReader } = await import("@opentelemetry/sdk-metrics");
    const { resourceFromAttributes } = await import("@opentelemetry/resources");
    const { OTLPTraceExporter } = await import("@opentelemetry/exporter-trace-otlp-http");
    const { OTLPMetricExporter } = await import("@opentelemetry/exporter-metrics-otlp-http");
    const { getNodeAutoInstrumentations } = await import("@opentelemetry/auto-instrumentations-node");

    const sdk = new NodeSDK({
        resource: resourceFromAttributes({
            "service.name": process.env.OTEL_SERVICE_NAME ?? "storefront-web",
            "deployment.environment": process.env.NODE_ENV ?? "development",
        }),
        spanProcessors: [new BatchSpanProcessor(new OTLPTraceExporter())],
        metricReaders: [
            new PeriodicExportingMetricReader({
                exporter: new OTLPMetricExporter(),
                exportIntervalMillis: 60_000,
            }),
        ],
        instrumentations: [
            getNodeAutoInstrumentations({
                "@opentelemetry/instrumentation-fs": { enabled: false },
                "@opentelemetry/instrumentation-http": {
                    ignoreIncomingRequestHook: (req) => req.url === "/api/health",
                },
            }),
        ],
    });

    sdk.start();

    // flush before the orchestrator kills the container
    process.once("SIGTERM", () => {
        void sdk.shutdown().finally(() => process.exit(0));
    });
}
```

SDK 2.x accepts `spanProcessors` and `metricReaders`; SDK 1.x uses `traceExporter` and `metricReader` instead. Pick one style and do not mix them across upgrades.

### Step 4: Add a span helper and use it in the data layer

Application code should never call `tracer.startActiveSpan` directly in twenty places. One helper keeps span naming, error recording, and end-of-span handling consistent.

```typescript
// lib/telemetry.ts
import { SpanStatusCode, trace, type Span } from "@opentelemetry/api";

const tracer = trace.getTracer("storefront-web");

export async function withSpan<T>(
    name: string,
    attributes: Record<string, string | number | boolean>,
    fn: (span: Span) => Promise<T>,
): Promise<T> {
    return tracer.startActiveSpan(name, { attributes }, async (span) => {
        try {
            return await fn(span);
        } catch (error) {
            span.recordException(error as Error);
            span.setStatus({
                code: SpanStatusCode.ERROR,
                message: error instanceof Error ? error.message : "unknown error",
            });
            throw error;
        } finally {
            span.end();
        }
    });
}
```

```typescript
// lib/products.ts
import { withSpan } from "@/lib/telemetry";

export async function getProducts(tenantId: string) {
    return withSpan("db.query.products", { "app.tenant_id": tenantId }, async (span) => {
        const rows = await db.product.findMany({ where: { tenantId } });
        span.setAttribute("db.rows_returned", rows.length);
        return rows;
    });
}
```

Because `startActiveSpan` sets the span in the active context, the database driver's own span (created by auto-instrumentation) becomes a child of `db.query.products` automatically, and any log written inside the callback picks up the same `trace_id`.

### Step 5: Propagate a request id from middleware

Generate the id once in middleware and forward it through request headers so Server Components, Route Handlers, and Server Actions all see the same value. Also return it on the response so the browser and the proxy logs can join the same request.

```typescript
// middleware.ts
import { NextResponse, type NextRequest } from "next/server";

export function middleware(request: NextRequest) {
    const requestId = request.headers.get("x-request-id") ?? crypto.randomUUID();

    const requestHeaders = new Headers(request.headers);
    requestHeaders.set("x-request-id", requestId);

    const response = NextResponse.next({ request: { headers: requestHeaders } });
    response.headers.set("x-request-id", requestId);
    return response;
}

export const config = {
    matcher: ["/((?!_next/static|_next/image|favicon.ico).*)"],
};
```

Read it back where it is needed with `headers()` from `next/headers`. Mind the runtime boundary: by default middleware runs on the edge runtime, where the Node SDK cannot run, so do not expect the middleware to open the parent span of the server render. Newer Next.js releases allow opting middleware into the Node.js runtime, in which case the Node SDK instruments it and the trace connects end to end. On the default edge runtime, the request id is the correlation key that stitches the runtimes together.

### Step 6: Trace Route Handlers and Server Actions

The HTTP instrumentation already opens a span for every inbound request, including requests that end up in a Route Handler. Reuse it rather than creating a second one; add the route pattern and any routing attributes, then let the handler's own work become child spans.

```typescript
// app/api/orders/route.ts
import { trace } from "@opentelemetry/api";
import { withSpan } from "@/lib/telemetry";

export async function POST(request: Request) {
    const span = trace.getActiveSpan();
    span?.updateName("POST /api/orders");
    span?.setAttribute("http.route", "/api/orders");

    const body = await request.json();

    const order = await withSpan("orders.create", { "app.order_items": body.items.length }, async () => {
        return createOrder(body);
    });

    return Response.json({ id: order.id }, { status: 201 });
}
```

Server Actions do not have their own URL: every action is a `POST` to the current route distinguished by the `Next-Action` header. That means the incoming span's name is the page route, which is misleading during incident triage. Wrap the action body in its own span with the action name, and record validation failures as span events instead of exceptions, since a rejected form is not an application error.

```typescript
// app/checkout/actions.ts
"use server";

import { withSpan } from "@/lib/telemetry";

export async function submitOrder(formData: FormData) {
    return withSpan("server-action.submit-order", { "app.action": "submitOrder" }, async (span) => {
        const parsed = orderSchema.safeParse(Object.fromEntries(formData));
        if (!parsed.success) {
            span.addEvent("validation_failed", { issues: parsed.error.issues.length });
            return { ok: false, message: "Please check the highlighted fields." };
        }
        const order = await createOrder(parsed.data);
        span.setAttribute("app.order_id", order.id);
        return { ok: true, orderId: order.id };
    });
}
```

### Step 7: Write structured logs that carry the trace context

Structured logging is what turns a trace into an explanation. Have the logger read the active span on every call so no call site has to remember to pass identifiers, and redact credential-bearing fields once in the logger configuration.

```typescript
// lib/logger.ts
import pino from "pino";
import { trace } from "@opentelemetry/api";

export const logger = pino({
    level: process.env.LOG_LEVEL ?? "info",
    base: { service: process.env.OTEL_SERVICE_NAME ?? "storefront-web" },
    mixin() {
        const spanContext = trace.getActiveSpan()?.spanContext();
        return spanContext ? { trace_id: spanContext.traceId, span_id: spanContext.spanId } : {};
    },
    redact: {
        paths: ["req.headers.authorization", "req.headers.cookie", "*.password", "*.token"],
        censor: "[redacted]",
    },
});
```

```typescript
// app/products/[slug]/page.tsx
import { headers } from "next/headers";
import { logger } from "@/lib/logger";
import { getProducts } from "@/lib/products";

export default async function ProductPage({ params }: { params: Promise<{ slug: string }> }) {
    const requestId = (await headers()).get("x-request-id") ?? "unknown";
    const startedAt = performance.now();
    const product = await getProductBySlug((await params).slug);
    logger.info(
        { requestId, route: "/products/[slug]", durationMs: Math.round(performance.now() - startedAt) },
        "product page rendered",
    );
    return <ProductView product={product} />;
}
```

Two rules keep log volume sane: log one completion event per request rather than one line per function, and never log a line for a healthy static GET. If the volume still hurts, sample info-level logs at the logger and keep warn and error unsampled.

### Step 8: Capture errors where they are thrown and where they surface

Next.js 15 adds an `onRequestError` hook to `instrumentation.ts`. It fires for errors thrown in Server Components, Route Handlers, and Server Actions, and it receives the route path and route type, which is exactly the context you need to group failures by route.

```typescript
// instrumentation.ts
import { SpanStatusCode, trace } from "@opentelemetry/api";
import { logger } from "@/lib/logger";

export async function onRequestError(
    error: unknown,
    request: { path: string; method: string },
    context: { routerKind: string; routePath: string; routeType: string },
) {
    const span = trace.getActiveSpan();
    if (span && error instanceof Error) {
        span.recordException(error);
        span.setStatus({ code: SpanStatusCode.ERROR, message: error.message });
    }

    logger.error(
        { err: error, routePath: context.routePath, routeType: context.routeType, path: request.path },
        "request error",
    );
}
```

Client-rendered failures surface in `error.tsx`, which is a Client Component. Production builds redact the server message and expose only a `digest`; log that digest with the server-side error so the two records can be joined later.

```typescript
// app/error.tsx
"use client";

import { useEffect } from "react";

export default function ErrorBoundary({
    error,
    reset,
}: {
    error: Error & { digest?: string };
    reset: () => void;
}) {
    useEffect(() => {
        void fetch("/api/client-errors", {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({ message: error.message, digest: error.digest, path: location.pathname }),
            keepalive: true,
        });
    }, [error]);

    return (
        <div role="alert">
            <p>Something went wrong. Reference: {error.digest ?? "n/a"}</p>
            <button onClick={() => reset()}>Try again</button>
        </div>
    );
}
```

### Step 9: Ship source maps to the error tracker, not the browser

Stack traces from a production bundle point at `chunk-4f2a.js:1:88213`. Fixing that requires source maps generated at build time and uploaded to the tool that renders the trace, without serving them publicly. Setting `productionBrowserSourceMaps: true` publishes your source to anyone who opens dev tools.

```javascript
// next.config.mjs
const nextConfig = {
    webpack: (config, { isServer }) => {
        if (!isServer && process.env.UPLOAD_SOURCEMAPS === "true") {
            // no sourceMappingURL comment is emitted, so browsers cannot fetch the map
            config.devtool = "hidden-source-map";
        }
        return config;
    },
};

export default nextConfig;
```

Upload the generated `.map` files from the CI release job and key them by the release identifier, then tag spans and errors with that same identifier as a resource attribute (`service.version`). Without the version tag, a fixed error still looks broken on old deployments.

### Step 10: Turn field Web Vitals into a metric with bounded labels

The performance optimization guide wires the `useReportWebVitals` hook and posts samples to an endpoint. Here the concern is the shape of the data: record a histogram with route, metric name, and rating — never a user id or raw path — and sample the beacon so it does not become the largest traffic source in the app.

```typescript
// app/api/vitals/route.ts
import { metrics } from "@opentelemetry/api";

const vitals = metrics.getMeter("storefront-web").createHistogram("web.vitals.value", {
    description: "Field Core Web Vitals reported by real browsers",
    unit: "ms",
});

export async function POST(request: Request) {
    const body = await request.json();

    // CLS is unitless; record it in a separate instrument rather than mixing units
    if (body.name === "CLS") {
        return new Response(null, { status: 204 });
    }

    vitals.record(Number(body.value), {
        metric: String(body.name),
        rating: String(body.rating),
        route: String(body.route),
    });
    return new Response(null, { status: 204 });
}
```

Read these as percentiles per route and device class, because that is how users experience them: a p75 LCP of 2.5 seconds on mobile for `/products/[slug]` is the number that matters, not a site-wide average that hides it.

### Step 11: Derive latency metrics from spans before hand-instrumenting

Request rate, error rate, and duration per route can be derived from the spans you already emit, using the OpenTelemetry Collector's span metrics connector. That keeps a single source of truth: the route attribute on the span becomes the label on the metric, and no route is missed because somebody forgot a counter.

```yaml
# otel-collector.yaml (excerpt)
connectors:
  span_metrics:
    dimensions:
      - http.route
      - http.method
      - http.response.status_code
    histogram:
      explicit:
        buckets: [50ms, 100ms, 250ms, 500ms, 1s, 2s, 5s]

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlp/tempo, span_metrics]
    metrics:
      receivers: [otlp, span_metrics]
      exporters: [prometheus]
```

Reserve hand-written instruments for things spans cannot express: cache hit ratios, queue depth, upstream quota usage, and business counters such as orders created per minute.

### Step 12: Set SLOs and alert on burn rate

Decide the objective first, then derive the alert. A 99.9% availability objective over 30 days allows about 43 minutes of failure; a burn-rate alert fires when that budget is being consumed faster than a threshold, which is far more useful than alerting on a raw error count.

```text
| Objective                          | Target | Alert when                                  |
|------------------------------------|--------|---------------------------------------------|
| Availability (non-5xx responses)   | 99.9%  | 14.4x burn over 1h, or 6x burn over 6h      |
| Server latency p95                 | 400ms  | p95 stays above target for 10m              |
| LCP p75, mobile, per route         | 2.5s   | p75 above target for 24h on a route         |
| Server Action failure rate         | 1%     | failure rate above target for 2 windows     |
```

Route-level alerts should be per route pattern, not site-wide, so a broken `/checkout` does not hide behind a healthy homepage. Every alert needs a runbook entry that names the first dashboard to open and the first query to run.

### Step 13: Verify the pipeline end to end

Instrumentation that is not verified is decoration. Before trusting any dashboard, run the full round trip:

- Trigger a known slow path and find it in the trace backend by request id; confirm the spans form a tree from the inbound request through the server render into the data-layer span.
- Copy the `trace_id` from a log line and open the trace; the same id must resolve.
- Force an exception in a Server Component and confirm it appears once, with a status of error and a stack trace mapped to your source files.
- Check that the Web Vitals histogram has values with the expected route label after browsing a few pages.
- Deploy and confirm spans survive a rolling restart, which proves the SIGTERM flush works.
- Compare p95 latency with `OTEL_SDK_DISABLED=true` set and unset to confirm the overhead is inside the budget you agreed on.

### Step 14: Keep the overhead bounded

Telemetry has a cost in CPU, network, and storage, and it grows silently. Set explicit limits: head sampling at 5-10% with parent-based sampling, batch export with a schedule delay measured in seconds (not milliseconds), compression on the OTLP exporter, static asset and health-check filtering at the SDK, and a cap on the number of attributes per span. Set `OTEL_BSP_MAX_EXPORT_BATCH_SIZE` and `OTEL_BSP_SCHEDULE_DELAY` from the environment rather than hard-coding them, and never run the console exporter outside local development. If the collector is unreachable, the batch processor drops spans after its queue fills — which is the correct failure mode, as long as the app itself keeps serving.
