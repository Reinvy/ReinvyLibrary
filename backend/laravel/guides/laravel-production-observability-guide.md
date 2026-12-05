---
title: "Laravel Production Observability and Monitoring Guide"
description: "A production guide to instrumenting Laravel applications — structured JSON logging with correlation IDs, guarded Pulse and Telescope deployments, OpenTelemetry tracing across HTTP and queue boundaries, health and readiness endpoints, SLO-driven alerting, and keeping telemetry cardinality and cost under control."
category: "backend"
technology: "laravel"
difficulty: "advanced"
type: "guide"
locale: "en"
---

# Laravel Production Observability and Monitoring Guide

## Introduction

Most Laravel applications are instrumented for development, not for production. `APP_DEBUG=true` plus Telescope plus a log file per day is a perfectly good setup on a laptop, and a liability on a fleet: the logs are unstructured so you cannot query them, the debugging tool is either disabled entirely in production or accidentally exposed to the internet, nothing connects a failed HTTP request to the queued job it dispatched, and the only alert is the one your uptime monitor gives you when the whole site is already down.

Observability is the ability to ask new questions about a running system without shipping new code. For a Laravel application that means four signal types, each doing a job the others cannot do. Logs explain a single event in detail. Metrics tell you *how often* something happens, cheaply and over time. Traces show *where the time went* across service and queue boundaries. Business counters tell you whether users are succeeding, which is the only question that actually matters to the business.

This guide covers how to wire all four into a Laravel application without turning your observability bill into your second-largest infrastructure line item. It assumes a reasonably modern stack — Laravel 11 or later, PHP 8.2 or later — and treats the built-in tooling (Pulse, Telescope, the `Context` facade, Monolog) as components of a pipeline rather than as features to switch on.

## Best Practices

### 1. Instrument the Request Lifecycle at the Edges, Not Everywhere

Put instrumentation where responsibility changes: at the HTTP boundary, at the job boundary, at the scheduler boundary, and at the outbound HTTP or database boundary. Do not sprinkle `Log::info()` through controllers and services to reconstruct what happened. A handful of well-placed boundary instruments produce a coherent story; a hundred scattered log lines produce noise that costs money to store and seconds to `grep`.

**Why it matters**: every log line, span, and metric label has a recurring cost in storage, ingest, and query time. Instrumentation added at the boundary is written once and covers every code path behind it, including the ones future developers add.

### 2. Emit Structured JSON Logs with Correlation IDs

A plain-text log line such as `Order failed for user 4821` cannot be filtered by order ID, aggregated by error class, or joined to anything. A JSON line carrying `order_id`, `tenant_id`, `request_id`, `trace_id`, `duration_ms`, and `outcome` can do all of that. Configure a JSON formatter once and stop thinking about log parsing forever.

**Why it matters**: structured logs turn log search from text grepping into a query language. The correlation ID is what makes the log line findable in the first place — without it you cannot get from "the customer reported an error at 14:32" to the specific request.

### 3. Separate Debugging Tools from Production Telemetry

Pulse and Telescope are development and diagnostic tools. Pulse is a sampling aggregate dashboard that is safe to run in production at modest scale. Telescope records every request, query, job, and mail payload in full — it is a firehose that belongs behind an authorization gate and a retention limit, or better, disabled in production and enabled deliberately during an incident.

**Why it matters**: an exposed Telescope instance in production leaks request payloads, session identifiers, and database queries to anyone who guesses the path. This is one of the most common Laravel-specific security findings in the wild.

### 4. Trace Across Queues and Schedulers, Not Just HTTP

The most expensive incidents in a Laravel application span a boundary: the request took 40 ms and returned `202 Accepted`, and the job that was supposed to do the work never ran, ran twice, or took eleven minutes. An HTTP-only trace ends at the dispatch call and tells you nothing about the outcome.

**Why it matters**: queue lag and duplicate job execution are invisible to request-level metrics. Only a trace that carries context into the worker, or a metric that measures queue latency, will surface them before a customer does.

### 5. Expose Liveness and Readiness as Different Questions

Liveness asks "is this process broken and should be restarted?" Readiness asks "should this process receive traffic right now?" They have different answers. A process whose database connection pool is exhausted is alive but not ready. A process with a corrupted opcache is neither. Collapsing both into one `/health` endpoint forces your orchestrator to choose between restart loops and routing traffic to a broken instance.

**Why it matters**: Kubernetes, ECS, and every load balancer distinguish the two. A readiness endpoint that only checks that PHP is running will keep sending traffic to an instance that cannot reach Redis.

### 6. Alert on User-Facing Symptoms, Not on Infrastructure Graphs

Alert on error rate, latency at the 95th or 99th percentile, queue age, and failed business transactions. Do not page a human because a CPU graph crossed 70 percent — high CPU with healthy latency is a successfully utilized server, and paging on it trains your team to ignore pages.

**Why it matters**: every alert that does not require action erodes trust in the alerting system. The goal is a page that always means "a user is being harmed right now."

### 7. Bound Cardinality Before It Bounds You

A metric labelled with the raw request path (`/orders/84721`) creates one time series per order. A metric labelled with the *route pattern* (`orders.show`) creates one. Label with user IDs and your metrics backend will fall over, your bill will multiply, and your queries will time out.

**Why it matters**: cardinality explosions are the single most common way a Prometheus or hosted metrics bill goes from hundreds to tens of thousands of dollars per month. Unbounded labels are the cause.

### 8. Sample Deliberately and Keep Every Error

Sample successful requests aggressively — one in ten or one in a hundred is plenty for latency percentiles. Never sample errors. Tail sampling (keep everything with a 5xx status or an exception) gives you complete failure data at a fraction of the volume.

**Why it matters**: the trace you need during an incident is always the one you sampled away. Error-biased retention keeps the useful half of the data.

### 9. Instrument Business Outcomes Alongside Infrastructure

Track domain events, not only HTTP responses: orders placed per minute, payments declined by reason, signups completed, jobs dead-lettered. A dashboard showing 100 percent availability and zero orders is a useful dashboard; a dashboard showing only green infrastructure tiles is a false comfort.

**Why it matters**: availability is necessary but not sufficient. The failure mode that survives all infrastructure checks is "the code runs and produces wrong results."

### 10. Treat Telemetry as a Cost Center with a Budget

Decide up front how much log volume, trace volume, and metric cardinality you are willing to pay for, then enforce it with sampling, retention tiers, and log levels. Telemetry that grows unbounded eventually gets cut entirely, and the cut always happens after an incident.

**Why it matters**: teams that cannot state their telemetry budget end up with a $4,000 log bill and, paradoxically, worse visibility than a disciplined team spending $200.

## Implementation Steps

### Step 1: Define the Signals You Actually Need

Start by writing down the questions you need to answer, then map each to a signal type. This prevents both under- and over-instrumentation.

```text
Question                                      Signal
--------------------------------------------  ------------------------------
Are requests failing right now?               Metric: 5xx rate by route
Which route is slow?                          Metric: p95 latency by route
Why did this specific request fail?           Log: structured entry + request_id
Where did this request spend its time?        Trace: HTTP span -> DB/Redis spans
Did the dispatched job actually succeed?      Trace: job span linked to request
Is the queue falling behind?                  Metric: oldest job age, depth
Are users completing checkout?                Metric: business counter by outcome
Which tenant is generating the errors?        Log field: tenant_id (not a label)
```

Note the asymmetry in the last two rows: tenant is a log field but not a metric label, because tenant counts grow with your customer base.

### Step 2: Standardize Structured Logging

Configure a JSON formatter for the production stack so every log record is machine-parseable. Keep the human-readable single-line formatter for local development.

```php
// config/logging.php
return [
    'default' => env('LOG_CHANNEL', 'stack'),

    'channels' => [
        'stack' => [
            'driver' => 'stack',
            'channels' => ['json'],
            'ignore_exceptions' => false,
        ],

        'json' => [
            'driver' => 'monolog',
            'handler' => Monolog\Handler\StreamHandler::class,
            'handler_with' => [
                'stream' => 'php://stdout',
            ],
            'formatter' => Monolog\Formatter\JsonFormatter::class,
            'formatter_with' => [
                'includeStacktraces' => true,
            ],
            'level' => env('LOG_LEVEL', 'info'),
        ],
    ],
];
```

Writing to `php://stdout` rather than to a rotated file is deliberate. A container's stdout is collected by the platform (Docker, ECS, Kubernetes) and shipped off-box, which means a log line survives the death of the instance that produced it. A file on the container's ephemeral disk does not.

Then make sure your log calls carry data rather than prose:

```php
// Weak: the fields are trapped inside a sentence
Log::warning("Payment declined for order {$order->id}: {$reason}");

// Strong: the fields are queryable
Log::warning('payment.declined', [
    'order_id' => $order->id,
    'tenant_id' => $order->tenant_id,
    'gateway' => $order->gateway,
    'reason' => $reason,
    'amount_cents' => $order->amount_cents,
    'currency' => $order->currency,
]);
```

Using a stable, dotted message key (`payment.declined`) as the first argument gives you a low-cardinality dimension to group by, while the context array carries the high-cardinality detail that belongs in the log but never in a metric label.

### Step 3: Add Correlation IDs to HTTP and Queue Boundaries

Generate a request ID at the edge, honour an inbound one when a trusted proxy or upstream service supplies it, and attach it to Laravel's `Context` facade. Laravel automatically includes `Context` data in log records, so every subsequent log line in the request carries it without further plumbing.

```php
namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Context;
use Illuminate\Support\Str;
use Symfony\Component\HttpFoundation\Response;

class AssignRequestContext
{
    public function handle(Request $request, Closure $next): Response
    {
        $requestId = $request->headers->get('X-Request-Id') ?: (string) Str::uuid();

        Context::add([
            'request_id' => $requestId,
            'route' => optional($request->route())->getName() ?? 'unmatched',
            'method' => $request->method(),
        ]);

        if ($user = $request->user()) {
            Context::add('user_id', $user->getAuthIdentifier());
        }

        $response = $next($request);

        // Echo it back so a client or upstream can quote it in a bug report.
        $response->headers->set('X-Request-Id', $requestId);

        return $response;
    }
}
```

Queue payloads are a separate process, so context must be serialized into the job. `Queue::createPayloadUsing` runs when the payload is built and gives you a place to stamp it:

```php
// app/Providers/AppServiceProvider.php
use Illuminate\Queue\Events\JobProcessing;
use Illuminate\Support\Facades\Context;
use Illuminate\Support\Facades\Queue;

public function boot(): void
{
    Queue::createPayloadUsing(function () {
        return ['request_id' => Context::get('request_id')];
    });

    Queue::before(function (JobProcessing $event) {
        $requestId = $event->job->payload()['request_id'] ?? null;

        if ($requestId) {
            Context::add('request_id', $requestId);
        }
    });
}
```

With this in place, a job's log lines share the request ID of the HTTP request that dispatched it, and you can pivot from the request to the job and back in one query.

### Step 4: Install and Guard Laravel Pulse

Pulse gives you an aggregate view of slow requests, slow queries, queue throughput, cache hit rates, and server metrics without recording individual payloads. Install it, then restrict it explicitly.

```bash
composer require laravel/pulse
php artisan vendor:publish --provider="Laravel\Pulse\PulseServiceProvider"
php artisan migrate
```

```php
// app/Providers/AppServiceProvider.php
use Laravel\Pulse\Facades\Pulse;

public function boot(): void
{
    Pulse::user(fn ($user) => [
        'name' => $user->name,
        'extra' => $user->email,
        'avatar' => $user->avatar_url,
    ]);

    // Only staff may see the dashboard, and never in a public path space.
    Pulse::authorize(fn ($request) => $request->user()?->isStaff() ?? false);
}
```

```php
// config/pulse.php (excerpt)
'enabled' => env('PULSE_ENABLED', true),

'recorders' => [
    \Laravel\Pulse\Recorders\SlowRequests::class => [
        'threshold' => 1000, // milliseconds
        'sample_rate' => 1,
    ],
    \Laravel\Pulse\Recorders\Queues::class => [
        'sample_rate' => 0.1, // 1 in 10 jobs is enough for throughput
    ],
],
```

Run the two daemons that keep Pulse useful: `php artisan pulse:check` for server-level metrics and `php artisan pulse:work` if you are using queued cards (slow queries, slow jobs, slow outgoing requests). Both belong under a supervisor such as Horizon's supervisor configuration or a systemd unit, not in the request path.

Sampling is configured per recorder through `sample_rate`, which is the cheapest lever you have against Pulse's own storage growth. Start at 1 for slow requests and errors, and drop to 0.1 or lower for high-volume recorders like queries and jobs.

### Step 5: Wire OpenTelemetry Tracing

Tracing is what connects an HTTP request to the queries it ran and the jobs it dispatched. The PHP auto-instrumentation extension handles Laravel, PDO, Redis, and Guzzle out of the box, which is why the configuration is almost entirely environment variables.

```bash
composer require open-telemetry/sdk \
    open-telemetry/exporter-otlp \
    open-telemetry/opentelemetry-auto-laravel

pecl install opentelemetry
```

```text
# .env (production)
OTEL_PHP_AUTOLOAD_ENABLED=true
OTEL_SERVICE_NAME=laravel-api
OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4318
OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
OTEL_TRACES_SAMPLER=parentbased_traceidratio
OTEL_TRACES_SAMPLER_ARG=0.1
OTEL_RESOURCE_ATTRIBUTES=deployment.environment=production,service.version=2.14.0
```

The `parentbased_traceidratio` sampler is the important part: it samples ten percent of *root* requests but keeps every child span of a sampled trace, so a trace is never half-recorded. The `parentbased_` prefix also means that when an upstream service that already sampled the request calls you, you continue its decision instead of rolling your own.

Point the exporter at a collector, never directly at a vendor endpoint. The collector is where you add tail sampling, attribute scrubbing, batching, and a second exporter — all of which you will want within a month and none of which you can express in an application-level environment variable.

### Step 6: Instrument Queue Jobs and Scheduled Tasks

Auto-instrumentation covers the job's execution but not the two things that actually go wrong on queues: how long the job waited before it started, and whether it succeeded. Record both explicitly.

```php
namespace App\Jobs\Concerns;

use Illuminate\Support\Facades\Log;
use Throwable;

trait ObservesJobLifecycle
{
    public function middleware(): array
    {
        return [new \Illuminate\Queue\Middleware\WithoutOverlapping($this->uniqueId())];
    }

    public function handleObserved(callable $work): void
    {
        $startedAt = microtime(true);
        $enqueuedAt = $this->enqueuedAtTimestamp();

        Log::info('job.started', [
            'job' => static::class,
            'queue' => $this->queue,
            'attempt' => $this->attempts(),
            'wait_ms' => $enqueuedAt ? (int) (($startedAt - $enqueuedAt) * 1000) : null,
        ]);

        try {
            $work();
        } catch (Throwable $e) {
            Log::error('job.failed', [
                'job' => static::class,
                'exception' => $e::class,
                'message' => $e->getMessage(),
                'duration_ms' => (int) ((microtime(true) - $startedAt) * 1000),
            ]);

            throw $e;
        }

        Log::info('job.completed', [
            'job' => static::class,
            'duration_ms' => (int) ((microtime(true) - $startedAt) * 1000),
        ]);
    }

    abstract protected function enqueuedAtTimestamp(): ?float;
}
```

For scheduled tasks, wrap `Schedule::run` in an event listener rather than duplicating logging in every command. `ScheduledTaskFinished` and `ScheduledTaskFailed` both carry the task's command and exit code, which is precisely what a "did the nightly reconciliation run" alert needs.

Two operational rules complement the instrumentation. First, always configure `retry_after` on the queue connection strictly greater than the job's `$timeout`; a worker that reclaims a job mid-flight produces duplicate side effects that look exactly like a code bug. Second, monitor the *age of the oldest job*, not only the queue depth — a queue with ten jobs where the oldest is two hours old is worse than a queue with a thousand jobs that are draining normally.

### Step 7: Build Health and Readiness Endpoints

Split the two endpoints and make each one answer its own question. Register them outside the `web` middleware group so they are not affected by sessions, cookies, or CSRF.

```php
// routes/health.php
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Redis;
use Illuminate\Support\Facades\Route;
use Illuminate\Support\Facades\Cache;

Route::get('/healthz', function () {
    // Liveness: is the PHP process able to serve at all?
    return response()->json(['status' => 'ok']);
});

Route::get('/readyz', function () {
    $checks = [];

    try {
        DB::select('select 1');
        $checks['database'] = 'ok';
    } catch (\Throwable $e) {
        $checks['database'] = 'fail';
    }

    try {
        Redis::connection()->ping();
        $checks['redis'] = 'ok';
    } catch (\Throwable $e) {
        $checks['redis'] = 'fail';
    }

    try {
        Cache::store('redis')->put('health:probe', '1', 5);
        $checks['cache'] = Cache::store('redis')->get('health:probe') === '1' ? 'ok' : 'fail';
    } catch (\Throwable $e) {
        $checks['cache'] = 'fail';
    }

    // A worker backlog is a readiness problem for queue-backed endpoints.
    $checks['queue'] = (bool) Cache::get('health:queue-stale', false) ? 'fail' : 'ok';

    $healthy = ! in_array('fail', $checks, true);

    return response()->json(
        ['status' => $healthy ? 'ok' : 'degraded', 'checks' => $checks],
        $healthy ? 200 : 503,
    );
});
```

```text
# Kubernetes probe wiring
livenessProbe:
  httpGet: { path: /healthz, port: 8080 }
  periodSeconds: 10
  failureThreshold: 3
readinessProbe:
  httpGet: { path: /readyz, port: 8080 }
  periodSeconds: 5
  failureThreshold: 2
```

Keep the readiness check cheap. A readiness probe runs every few seconds on every pod; if it runs three aggregate queries and a cache write, you have added a permanent load source that scales with your replica count. The cache read-write above is at the edge of acceptable — replace it with a `PING` if your Redis client supports one cheaply.

### Step 8: Define SLOs and Route Alerts

Write the objectives down before writing alert rules, because an alert is only meaningful relative to an objective. A reasonable starting set for a Laravel API:

```text
Objective                       Target        Window    Alert when
------------------------------  ------------  --------  -----------------------------
Availability (non-5xx)          99.9%         30 days   Burn rate > 14x over 1h
Latency p95 < 400 ms            99% of 5 min  30 days   p95 > 400 ms for 10 min
Queue age < 60 s                99%           7 days    oldest job age > 300 s
Payment success rate            > 98%         1 day     rate < 97% for 15 min
```

Express the alerts against the objectives rather than against raw infrastructure:

```yaml
# prometheus/rules/laravel.yml
groups:
  - name: laravel-api
    rules:
      - alert: HighErrorRate
        expr: |
          sum(rate(http_requests_total{service="laravel-api",status=~"5.."}[5m]))
            /
          sum(rate(http_requests_total{service="laravel-api"}[5m])) > 0.01
        for: 10m
        labels:
          severity: page
        annotations:
          summary: "5xx rate above 1% for 10 minutes"
          runbook: "https://runbooks.internal/laravel/high-error-rate"

      - alert: QueueAgeHigh
        expr: laravel_queue_oldest_job_age_seconds{queue="default"} > 300
        for: 5m
        labels:
          severity: page
        annotations:
          summary: "Default queue is more than 5 minutes behind"

      - alert: QueueWorkersDown
        expr: sum(laravel_queue_workers_running) by (queue) == 0
        for: 2m
        labels:
          severity: page
        annotations:
          summary: "No workers running for a queue with a backlog"
```

Every alert needs a runbook link and a named owner. An alert without an owner becomes everyone's problem and therefore no one's.

### Step 9: Verify the Pipeline End to End

Instrumentation that is not verified is decoration. After wiring everything, prove each path works by breaking it deliberately in a staging environment:

```bash
# 1. Structured logs with correlation ID
curl -s -H "X-Request-Id: verify-123" https://staging.example.com/api/v1/orders/1 \
  -o /dev/null -D - | grep -i x-request-id

# 2. The log line should be JSON and carry the same request_id
kubectl logs -l app=laravel-api --tail=100 | grep 'verify-123'

# 3. Readiness must fail when a dependency is down
kubectl exec deploy/redis -- redis-cli SHUTDOWN NOSAVE || true
curl -s -o /dev/null -w '%{http_code}\n' https://staging.example.com/readyz

# 4. Trace should span the job boundary
artisan tinker --execute="dispatch(new App\Jobs\ReconcileLedger);"
```

Each check has a specific failure to look for. If `X-Request-Id` is echoed but absent from the logs, the `Context` middleware is registered after the logging channel is resolved, or the middleware group is missing. If `/readyz` returns 200 with Redis stopped, the probe is cached somewhere or bypasses the store. If the job produces no span, the OpenTelemetry extension is not actually loaded in the worker container — a different image from the web container is the usual cause.

Finally, add these checks to CI as contract tests against a compose stack. Observability regressions are silent by nature; a test that asserts "a request produces exactly one JSON log line containing a request_id and one trace" is cheap insurance against a refactor that quietly removes both.

### Step 10: Review the Signal Budget Every Quarter

Observability drifts. Routes get renamed and leave orphaned metric series behind, a temporary debug log line survives into production, and a recorder that was useful during an incident keeps writing 40 GB a month. Put a recurring review on the calendar with three questions: which alerts fired and were any of them noise, which log fields are never queried, and which metric labels grew in cardinality since last quarter.

Treat the outcome as code changes in the repository — delete the dead log line, drop the unused label, lower the sample rate — so the review produces diffs rather than opinions. The tooling covered here — Monolog, `Context`, Pulse, OpenTelemetry — is largely interchangeable. The discipline of asking "what question will this let me answer at 3 a.m." is what actually keeps a Laravel application legible under load.
