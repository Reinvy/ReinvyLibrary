---
title: "Instrumenting Go Services with OpenTelemetry"
description: "A practical tutorial for adding traces, metrics, and correlated logs to a Go HTTP service with the OpenTelemetry SDK, including collector configuration, sampling, and flush-on-shutdown."
category: "backend"
technology: "golang"
difficulty: "intermediate"
type: "tutorial"
locale: "en"
---

# Instrumenting Go Services with OpenTelemetry

## Summary

This tutorial instruments a small Go HTTP service end to end with OpenTelemetry: it bootstraps the tracer, meter, and logger providers, wraps `net/http` handlers and clients with the official instrumentation packages, creates business-level spans, records histogram metrics with explicit buckets, correlates `slog` output with trace identifiers, and runs an OpenTelemetry Collector that ships traces and metrics to local backends. By the end you will have a service whose failed checkout can be traced from the inbound request through the downstream payment call, with the matching log lines attached.

## Target Audience

- Backend developers who already ship Go services and now need production-grade telemetry.
- Engineers inheriting a Go codebase where "debugging in production" still means grepping unstructured logs.
- Platform or SRE-minded developers who want to understand what the OpenTelemetry SDK actually does between `otel.Tracer("x")` and a trace in the UI.

## Prerequisites

- Go 1.22 or later, with modules enabled.
- Working knowledge of `context.Context`, `net/http`, and HTTP middleware.
- Docker and Docker Compose (or Podman) for running the collector and backends locally.
- Familiarity with the difference between a span, a metric, and a log line. No prior OpenTelemetry experience is assumed.

## Learning Objectives

By the end of this tutorial, you will be able to:

- Construct tracer and meter providers with a resource that identifies the service, version, and environment.
- Wrap an existing `http.ServeMux` and an outbound `http.Client` so spans and propagation happen without touching business code.
- Create spans and attributes that describe a business operation rather than a function call, including error recording and status handling.
- Record counters and histograms with explicit bucket boundaries and attach exemplars to them.
- Emit `slog` records that carry the active `trace_id` and `span_id` so logs join traces in the backend.
- Choose a sampling strategy and flush all providers on shutdown without dropping the last batch of data.

## Context and Motivation

The first observability layer most Go services get is a log line per request and maybe a Prometheus counter. That works until an incident starts: a checkout returns a 500, and the log shows `error: context deadline exceeded` with no indication of which dependency timed out, which caller it belonged to, or whether it happened once or four thousand times.

The three signals answer different questions in that incident. Metrics tell you the rate and shape of the failure — the p99 latency of the payment call and the error ratio over the last hour. Traces tell you where inside one request the time went, including the downstream call and its parent. Logs tell you the specific values — the order id, the provider error code — that a span attribute should not carry because of cardinality limits.

OpenTelemetry gives those three signals a shared vocabulary (spans, attributes, resources, context propagation) and a vendor-neutral export path. Instrument once against the SDK, and the same code sends to a local Jaeger instance, a hosted APM, or an OTLP collector that fans out to several backends. The cost is a small amount of setup discipline, which is what this tutorial builds.

## Core Content

### Why One Pipeline for Traces, Metrics, and Logs

The value of OpenTelemetry is not that it can emit all three signal types — separate libraries could do that. The value is that all three share the same `context.Context`. A span in the request context carries a trace id; a metric recorded from that context can attach an exemplar pointing at the same trace; a log record built from that context can carry the same trace id. When the incident review starts from an alert on a metric, the exemplar links to the exact trace, and the trace links to the log lines.

Design your instrumentation around that continuity. Concretely: never create a span from `context.Background()` inside a request path, never log with the global logger when a request-scoped logger exists, and always pass `r.Context()` down.

### The SDK Object Graph: Providers, Processors, Exporters

The OpenTelemetry Go SDK has few moving parts, but the naming can obscure them:

- A `TracerProvider` owns span processors and the sampler. `otel.Tracer("name")` delegates to whatever provider is globally registered.
- A `SpanProcessor` decides what happens on span start and end. `BatchSpanProcessor` queues ended spans and exports them in batches; `SimpleSpanProcessor` exports synchronously and is only appropriate for tests and CLIs.
- A `MeterProvider` owns a `Reader`, which controls how often aggregated metrics are collected and where they go. `PeriodicReader` is the production default.
- An `Exporter` translates the SDK's internal model into OTLP and pushes it over gRPC or HTTP to a collector.
- A `Resource` describes the emitting process: service name, version, instance id, deployment environment. Every span and metric inherits it, which is how a backend knows what produced the data.

The global registration functions (`otel.SetTracerProvider`, `otel.SetMeterProvider`, `otel.SetTextMapPropagator`) are what let instrumentation libraries — `otelhttp`, `otelgrpc`, `otelsql` — work without you passing a provider into every call site. Call them exactly once, in `main`, before serving traffic.

### Bootstrapping the SDK at Process Start

A `Setup` function that returns a single shutdown closure keeps `main` readable and makes the "one provider per process" rule enforceable. Three details matter more than they appear:

1. Merge the default resource (which detects host and process attributes) with your service attributes instead of replacing it.
2. Set an OTel error handler, otherwise exporter failures are silently swallowed and you will believe telemetry is flowing when it is not.
3. Return a shutdown function that joins the errors from every provider, so a partially failed shutdown is visible.

### Wrapping net/http with the otelhttp Handler

`otelhttp.NewHandler` wraps an `http.Handler` and produces a server span per request using the semantic conventions: method, route, status code, and the propagated parent. Wrap the `ServeMux`, not the individual handlers — one wrap covers every route, including 404s and health checks you may later decide to filter in the collector.

For outbound calls, `otelhttp.NewTransport` wraps an `http.RoundTripper`. A client built on that transport creates a client span, injects the W3C `traceparent` header, and records the response status. This is where most teams get their first "aha": the downstream service needs no code change beyond propagation for the trace to continue, as long as its own SDK is set up.

One caveat worth internalizing early: span names should be low-cardinality. `otelhttp` derives the span name from the route pattern when available, but a raw `r.URL.Path` with an embedded id produces one span name per request, which destroys aggregation in the backend.

### Propagation Across Service Boundaries

Span context travels in HTTP headers, defaulting to the W3C `tracecontext` and `baggage` formats. On the server side, `otelhttp` extracts it; on the client side it injects. The propagator must be registered globally or nothing is extracted:

```go
otel.SetTextMapPropagator(propagation.NewCompositeTextMapPropagator(
    propagation.TraceContext{},
    propagation.Baggage{},
))
```

Two failure modes recur here. First, a service that sets up tracing but never registers the propagator produces traces that stop at its own edge — every downstream call starts a new trace. Second, a proxy or gateway that strips unknown headers (some do, for security reasons) breaks the chain even though both services are correctly instrumented. When a trace mysteriously ends mid-request, check the headers at the seam before touching the code.

Baggage is separate from trace context: it is arbitrary key-value data that propagates to every downstream hop. Use it sparingly and never for secrets or high-cardinality values; it travels on every request and, in most backends, is not indexed.

### Spans That Explain the Business Operation

Automatic instrumentation tells you that `POST /checkout` took 480ms. It does not tell you which provider was slow, whether retries happened, or which tenant the request belonged to. That requires manual spans around business operations, with attributes chosen for stable cardinality.

Use spans for units of work that can fail independently: a database query group, a payment provider call, a fan-out to three inventory services. Keep the span count per request in the tens, not the thousands, and name them for the operation (`charge-card`, `reserve-inventory`) rather than the function (`handler.checkout`).

Error handling has two distinct pieces in OpenTelemetry, and doing only one is a common mistake:

- `span.RecordError(err)` attaches the error as a span event with its type and message.
- `span.SetStatus(codes.Error, "...")` marks the span as failed so it is counted as an error by backends and alerting rules.

An expected business outcome — a declined card — is arguably not an error at the transport level; record it as an attribute plus a span event and leave the status unset. A timeout or a 500 is an error and needs both calls.

### Metrics with Histograms and Buckets

Counters answer "how many"; histograms answer "how slow", and latency is almost always what you need during an incident. Two rules make histograms useful:

- Choose explicit bucket boundaries aligned with your SLO. The SDK default bounds are generic; a service with a 150ms SLO needs buckets around 50ms, 100ms, 150ms, 250ms, and so on, or the p99 is interpolation noise.
- Keep attributes low-cardinality. `http.method`, `http.route`, and `status.code` are safe. `user.id` or a raw URL is not — each unique combination creates a new time series and will eventually take down the metrics backend.

Metrics are recorded against the `context.Context` so that exemplars can reference the active span. That link is what lets you jump from "the p99 spiked at 14:02" to the trace that was slow.

### Correlating Logs with Trace Identifiers

Structured logging and tracing overlap, and the pragmatic answer is to keep logs but attach identifiers. With `log/slog`, a request-scoped logger built from the span context gives every line the same `trace_id`, so a log query can pivot into the trace view.

Inject the ids at the request boundary (middleware), not at each call site: pass the derived `*slog.Logger` through the context, or use `slog.With` in the middleware and hand the result to handlers. Keep high-cardinality values (order ids, email addresses) in log attributes rather than span attributes — logs are indexed for search, span attributes are meant for aggregation.

Also resist the temptation to log everything twice. A span event and a log line covering the same retry is duplication that doubles cost and halves clarity; pick the signal that matches how you will query it.

### Sampling Strategy: Head Now, Tail Later

Head sampling decides at span creation, using only information available at the root. `ParentBased(TraceIDRatioBased(0.1))` keeps 10% of new traces and all traces whose parent was sampled — which is what preserves end-to-end coherence across services. The child services must respect the sampled flag; otherwise the trace breaks in the middle.

The limitation is obvious: head sampling cannot keep all errors, because it decides before it knows whether the request failed. That is what the collector's tail sampling processor solves — it buffers complete traces and keeps those with errors or high latency. Start with deterministic head sampling in the SDK (cheap, no extra infrastructure), then move the decision to the collector once you can afford to buffer traces there.

Never set `AlwaysSample` in a high-traffic service "temporarily". The bill and the collector backpressure arrive faster than the cleanup.

### Exporter Shutdown and Drain

Batched exporters hold data in memory. A process killed with `os.Exit`, or a `main` that returns without shutting down providers, drops the final batch — which is disproportionately likely to contain the spans from the crash you are investigating.

Call the shutdown function with a bounded timeout, after the HTTP server has stopped accepting new requests and before the process exits:

```go
ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
defer cancel()
if err := providers.Shutdown(ctx); err != nil {
    slog.Error("telemetry shutdown failed", "error", err)
}
```

The `error` case matters: a shutdown error usually means the collector was unreachable, which is itself a signal you want in the logs rather than silently discarded.

## Code Examples

### Project Layout

```text
checkout-api/
├── go.mod
├── main.go
├── internal/
│   ├── observability/
│   │   └── setup.go
│   ├── checkout/
│   │   └── handler.go
│   └── payments/
│       └── client.go
└── deploy/
    ├── collector.yaml
    └── docker-compose.yaml
```

### The Setup Package

```go
package observability

import (
    "context"
    "errors"
    "os"
    "time"

    "go.opentelemetry.io/otel"
    "go.opentelemetry.io/otel/exporters/otlp/otlpmetric/otlpmetricgrpc"
    "go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc"
    "go.opentelemetry.io/otel/propagation"
    "go.opentelemetry.io/otel/sdk/metric"
    "go.opentelemetry.io/otel/sdk/resource"
    sdktrace "go.opentelemetry.io/otel/sdk/trace"
    semconv "go.opentelemetry.io/otel/semconv/v1.26.0"
)

type Providers struct {
    shutdown []func(context.Context) error
}

func Setup(ctx context.Context) (*Providers, error) {
    res, err := resource.Merge(
        resource.Default(),
        resource.NewWithAttributes(
            semconv.SchemaURL,
            semconv.ServiceName("checkout-api"),
            semconv.ServiceVersion(os.Getenv("GIT_SHA")),
            semconv.DeploymentEnvironment("production"),
        ),
    )
    if err != nil {
        return nil, err
    }

    otel.SetErrorHandler(otel.ErrorHandlerFunc(func(err error) {
        // Exporter and processor failures are otherwise silent.
        slog.Error("otel error", "error", err)
    }))

    traceExporter, err := otlptracegrpc.New(ctx)
    if err != nil {
        return nil, err
    }

    tracerProvider := sdktrace.NewTracerProvider(
        sdktrace.WithResource(res),
        sdktrace.WithBatcher(traceExporter,
            sdktrace.WithBatchTimeout(5*time.Second),
            sdktrace.WithMaxExportBatchSize(512),
        ),
        sdktrace.WithSampler(sdktrace.ParentBased(
            sdktrace.TraceIDRatioBased(0.1),
        )),
    )
    otel.SetTracerProvider(tracerProvider)

    metricExporter, err := otlpmetricgrpc.New(ctx)
    if err != nil {
        return nil, err
    }

    meterProvider := metric.NewMeterProvider(
        metric.WithResource(res),
        metric.WithReader(metric.NewPeriodicReader(metricExporter,
            metric.WithInterval(15*time.Second),
        )),
    )
    otel.SetMeterProvider(meterProvider)

    otel.SetTextMapPropagator(propagation.NewCompositeTextMapPropagator(
        propagation.TraceContext{},
        propagation.Baggage{},
    ))

    return &Providers{
        shutdown: []func(context.Context) error{
            tracerProvider.Shutdown,
            meterProvider.Shutdown,
        },
    }, nil
}

func (p *Providers) Shutdown(ctx context.Context) error {
    var errs []error
    for _, fn := range p.shutdown {
        errs = append(errs, fn(ctx))
    }
    return errors.Join(errs...)
}
```

### The HTTP Handler

```go
package checkout

import (
    "encoding/json"
    "log/slog"
    "net/http"

    "go.opentelemetry.io/otel"
    "go.opentelemetry.io/otel/attribute"
    "go.opentelemetry.io/otel/codes"
    "go.opentelemetry.io/otel/metric"
    "go.opentelemetry.io/otel/trace"
)

var (
    tracer = otel.Tracer("checkout-api/checkout")
    meter  = otel.Meter("checkout-api/checkout")

    orderCounter, _ = meter.Int64Counter("checkout.orders",
        metric.WithDescription("Number of checkout attempts"),
        metric.WithUnit("{order}"),
    )

    chargeLatency, _ = meter.Float64Histogram("checkout.charge.duration",
        metric.WithDescription("Payment provider latency"),
        metric.WithUnit("s"),
        metric.WithExplicitBucketBoundaries(0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5),
    )
)

type Handler struct {
    payments *http.Client
}

func (h *Handler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()

    var req struct {
        OrderID string  `json:"order_id"`
        Amount  float64 `json:"amount"`
    }
    if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
        http.Error(w, "invalid payload", http.StatusBadRequest)
        return
    }

    ctx, span := tracer.Start(ctx, "checkout",
        trace.WithAttributes(
            attribute.String("order.id", req.OrderID),
            attribute.Float64("checkout.amount", req.Amount),
        ),
    )
    defer span.End()

    orderCounter.Add(ctx, 1, metric.WithAttributes(
        attribute.String("checkout.currency", "usd"),
    ))

    start := time.Now()
    err := h.charge(ctx, req.OrderID, req.Amount)
    chargeLatency.Record(ctx, time.Since(start).Seconds())

    if err != nil {
        span.RecordError(err)
        span.SetStatus(codes.Error, "payment charge failed")
        slog.ErrorContext(ctx, "charge failed",
            "order_id", req.OrderID, "error", err)
        http.Error(w, "payment failed", http.StatusBadGateway)
        return
    }

    w.WriteHeader(http.StatusOK)
}

func (h *Handler) charge(ctx context.Context, orderID string, amount float64) error {
    ctx, span := tracer.Start(ctx, "charge-card",
        trace.WithSpanKind(trace.SpanKindClient),
        trace.WithAttributes(
            attribute.String("payment.provider", "acme"),
            attribute.String("order.id", orderID),
        ),
    )
    defer span.End()
    _ = ctx

    // h.payments is built on otelhttp.NewTransport, so this call
    // produces its own client span and injects traceparent.
    resp, err := h.payments.Post("https://payments.internal/charge", "application/json", nil)
    if err != nil {
        return err
    }
    defer resp.Body.Close()

    if resp.StatusCode >= 500 {
        span.AddEvent("provider_error",
            trace.WithAttributes(attribute.Int("http.status_code", resp.StatusCode)))
        return fmt.Errorf("payment provider returned %d", resp.StatusCode)
    }
    return nil
}
```

### Instrumented Downstream Client

```go
func NewPaymentsClient() *http.Client {
    return &http.Client{
        Timeout: 3 * time.Second,
        Transport: otelhttp.NewTransport(http.DefaultTransport),
    }
}
```

Wiring the server and the client in `main`:

```go
func main() {
    ctx := context.Background()

    providers, err := observability.Setup(ctx)
    if err != nil {
        slog.Error("telemetry setup failed", "error", err)
        os.Exit(1)
    }

    mux := http.NewServeMux()
    mux.Handle("/checkout", &checkout.Handler{payments: NewPaymentsClient()})

    srv := &http.Server{
        Addr:              ":8080",
        Handler:           otelhttp.NewHandler(mux, "checkout-api"),
        ReadHeaderTimeout: 5 * time.Second,
    }

    go func() {
        if err := srv.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
            slog.Error("server failed", "error", err)
        }
    }()

    stop := make(chan os.Signal, 1)
    signal.Notify(stop, os.Interrupt, syscall.SIGTERM)
    <-stop

    shutdownCtx, cancel := context.WithTimeout(context.Background(), 15*time.Second)
    defer cancel()

    _ = srv.Shutdown(shutdownCtx)
    if err := providers.Shutdown(shutdownCtx); err != nil {
        slog.Error("telemetry shutdown failed", "error", err)
    }
}
```

### Collector Configuration

The collector receives OTLP, adds Kubernetes or host metadata, keeps every error trace plus a sample of the rest, and exports to Tempo and Prometheus:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:
    timeout: 5s
    send_batch_size: 1024
  memory_limiter:
    check_interval: 1s
    limit_mib: 512
  tail_sampling:
    decision_wait: 10s
    policies:
      - name: errors
        type: status_code
        status_code: { status_codes: [ERROR] }
      - name: slow
        type: latency
        latency: { threshold_ms: 500 }
      - name: baseline
        type: probabilistic
        probabilistic: { sampling_percentage: 5 }

exporters:
  otlp/tempo:
    endpoint: tempo:4317
    tls:
      insecure: true
  prometheus:
    endpoint: 0.0.0.0:9464

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, tail_sampling, batch]
      exporters: [otlp/tempo]
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [prometheus]
```

### Docker Compose Stack

```yaml
services:
  collector:
    image: otel/opentelemetry-collector-contrib:0.111.0
    command: ["--config=/etc/otel/collector.yaml"]
    volumes:
      - ./collector.yaml:/etc/otel/collector.yaml:ro
    ports:
      - "4317:4317"
      - "4318:4318"
      - "9464:9464"

  tempo:
    image: grafana/tempo:2.6.0
    command: ["-config.file=/etc/tempo.yaml"]
    volumes:
      - ./tempo.yaml:/etc/tempo.yaml:ro

  prometheus:
    image: prom/prometheus:v2.54.1
    volumes:
      - ./prometheus.yaml:/etc/prometheus/prometheus.yml:ro
    ports:
      - "9090:9090"
```

### Verifying a Trace End to End

Run the API with the collector endpoint configured, send a request, then confirm the span arrived:

```bash
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
export OTEL_SERVICE_NAME=checkout-api

go run ./... &
curl -s -X POST localhost:8080/checkout \
  -H 'Content-Type: application/json' \
  -d '{"order_id":"ord_123","amount":42.50}'
```

Query Tempo's API for the service's recent traces, with the trace id echoed back by the handler in a real deployment:

```bash
curl -s 'http://localhost:3200/api/search?tags=service.name%3Dcheckout-api' > /tmp/traces.json
python3 -m json.tool /tmp/traces.json | head -40
```

A healthy result shows a `checkout` server span whose child is `charge-card`, with `traceparent` visible on the outbound request in your proxy logs. If the child span is missing, the transport wrap is missing. If the child appears as a separate root trace, propagation is not registered. If nothing arrives at all, check the collector endpoint and the exporter error handler output first — the SDK will have logged it.

## Key Insights

- Instrument once at the boundary, then enrich. The `otelhttp` wrap and the propagator give you 80% of actionable telemetry; manual spans should describe business operations, not restate handler names.
- Cardinality is the real budget. Every unique attribute combination creates a time series; one `user.id` attribute on a histogram can multiply storage by the size of your user base. Keep span attributes to enums and routes, and put identifiers in logs.
- `RecordError` alone does not mark a span failed. Call `SetStatus(codes.Error, ...)` as well, or your error-rate dashboards will stay green while every request fails.
- Propagator registration is the single most common cause of broken traces. Register `TraceContext` and `Baggage` before the first request, and verify the headers at each network seam.
- Head sampling cannot keep all failures. Start with `ParentBased(TraceIDRatioBased(...))`, then move error- and latency-based decisions into a collector tail sampler where the full trace is visible.
- Flush on shutdown or lose the interesting data. A ten-second bounded shutdown that joins provider errors costs nothing and saves the final batch during crashes and deploys.
- Histogram bounds should mirror your SLO. Buckets at 10ms, 25ms, 50ms, 100ms, 250ms, 500ms, 1s, and 2.5s resolve a p99 near 150ms far better than the generic defaults.

## Next Steps

- Add database instrumentation with `otelsql` so connection pool waits show up as spans instead of mystery latency.
- Read the Go testing and benchmarking guide to assert on spans with an in-memory `tracetest.SpanRecorder` in unit tests.
- Explore the Go concurrency patterns guide for propagating context correctly through worker pools and fan-out, which is a prerequisite for coherent spans in concurrent code.
- Move sampling decisions to the collector's tail sampler and add span metrics so trace-derived latency data lands in Prometheus.

## Conclusion

You now have a Go service that emits a coherent picture of itself: one server span per request, child spans for the payment call and any other dependency, histograms with buckets that resolve your SLO, and logs carrying the trace id that ties them together. The instrumentation lives at three boundaries — the server handler, the outbound transport, and shutdown — which means business code stays readable while telemetry stays consistent.

The next step in maturity is not more instrumentation but better questions: which spans would you actually open during an incident, and which metrics would have paged you before a customer noticed? Instrument toward those, and let the rest stay sampled.
