---
title: "GitHub Actions Workflow Observability and Telemetry Guide"
description: "Instrument GitHub Actions as a production system: job summaries, annotations, run and job metrics from the REST API, workflow_job webhooks, OpenTelemetry traces, dashboards, and alerts that catch degradation before it becomes an outage."
category: "devops"
technology: "github-actions"
difficulty: "advanced"
type: "guide"
locale: "en"
---

# GitHub Actions Workflow Observability and Telemetry Guide

## Introduction

A red build is loud. A pipeline that quietly got forty percent slower, started queuing for eleven minutes before a runner picked it up, and flakes one run in nine is silent — nothing failed, so nobody looks. The cost shows up months later as engineers re-running jobs out of habit, releases that slip a day, and a runner bill that doubled without any change in workload.

Observability for CI means answering four questions without opening the Actions tab and scrolling through runs:

1. Is every workflow doing what it should, right now?
2. Which parts are getting slower, and where is the time going — queue, install, test, upload?
3. What does it cost in minutes, and which failures are chronic rather than incidental?
4. Which commit and which run put this artifact into production?

GitHub Actions exposes several different telemetry surfaces, and each answers a different question. Most teams use exactly one of them (the red X on a pull request) and assume the rest is unavailable. The table below is the map.

| Surface | What it gives you | Freshness | Where it lives |
| --- | --- | --- | --- |
| Job summary | Human-readable report rendered on the run page | Immediate | `$GITHUB_STEP_SUMMARY` |
| Workflow commands | Annotations, log groups, collapsible sections | Immediate | Step output |
| Step logs | Full stdout/stderr per step | After completion | Log archive, bounded retention |
| REST API runs and jobs | Status, conclusion, timestamps, per-step durations | On poll | `actions/runs`, `actions/runs/{id}/jobs` |
| `workflow_job` webhook | Queue time, runner identity, per-step start and end | Seconds after each transition | Webhook delivery |
| Timing API | Billable milliseconds per operating system | After run | `actions/runs/{id}/timing` |
| OpenTelemetry traces | Spans per run, job, step, and queue wait | Near real time | Your tracing backend |

Three properties make CI telemetry awkward and shape everything in this guide. First, step logs are ephemeral: they expire after a bounded retention window (90 days by default, configurable down to one day on private repositories), so anything you want to trend must be extracted while the run is fresh. Second, queue time does not exist in the REST API at all — only the `workflow_job` webhook tells you when a job was created versus when a runner actually started it. Third, the interesting unit is not a single run but a distribution: p95 duration, success rate over a hundred runs, failure rate per step name.

## Best Practices

### 1. Separate the Human Report From the Machine Record

The job summary and the metrics pipeline serve different readers. The summary is a one-screen report for the engineer who just saw red: what ran, what failed, what to click next. The machine record is a numeric time series that survives the run. Writing the summary does not give you trends, and scraping summaries for metrics is fragile. Emit both, from the same step, and never let the summary become the only place a number exists.

### 2. Emit From a Single `always()` Step

Telemetry written by mid-pipeline steps disappears exactly when it matters most: on the failure path. Put collection in one final step guarded by `if: always()` so cancelled, failed, and successful runs all produce a record, and pass earlier outcomes in through step outputs. This also keeps the payload shape identical across workflows, which is what makes a shared dashboard possible.

### 3. Use UTC, and Derive Durations Instead of Trusting Wall Clocks

Every timestamp in the payloads is ISO 8601 UTC. Convert at the point of display, never in the pipeline. Store start and end, compute duration in the collector, and never sum durations from different jobs to estimate wall-clock time — parallel jobs overlap. If a step needs a duration it cannot see, have the step write epoch seconds to `$GITHUB_OUTPUT` and let the report step subtract.

### 4. Instrument the Queue, Not Just the Run

Queue wait is the most under-measured number in CI. A test suite that takes four minutes but waits nine for a runner is a fourteen-minute feedback loop, and optimizing the tests changes nothing. The `workflow_job` webhook's `created_at` and `started_at` are the only reliable source; the `queued` and `in_progress` transitions arrive seconds apart, so you can compute waiting time per runner label and per runner group without polling anything.

### 5. Keep Metric Labels Low-Cardinality

Never label a metric with `run_id`, `sha`, `head_branch`, `actor`, or `runner_name` if the label is going into a time series database — a label like that creates a new series per run and destroys both cardinality and query cost. Allowed dimensions are the small, bounded ones: repository, workflow, job name, event, conclusion, runner label. Identifiers belong in traces and logs, where each record is stored on its own and can be looked up rather than aggregated.

### 6. Alert on Symptoms, Not on Every Red Run

A pull-request failure is the system working. The incidents worth a page are structural: the success rate for a workflow has dropped below its SLO, p95 duration has grown past its budget, queue wait is sustained, or — the one that catches everything else — a workflow that should have run has not reported in its expected window. Red-run alerts train people to ignore alerts; burn-rate and staleness alerts do not.

### 7. Cap Annotations and Make Them Actionable

Workflow commands are powerful and easy to overuse. Ten annotations on one job collapse into a wall of noise, and annotations without `file=` and `line=` force the reader to go hunting. Emit the few findings that a person can act on, point them at the exact location, and push the exhaustive list into an artifact instead. If your annotation text can contain untrusted content, wrap that step in `::stop-commands::` so a crafted string cannot inject further commands.

### 8. Upload Artifacts on Failure Only, With Short Retention

Artifacts cost storage and are billed, and a pipeline that uploads a full build output on every green run pays for it forever. Gate uploads on `if: failure()` or `if: always() && steps.test.outcome == 'failure'`, set an explicit `retention-days` of three to seven, and give the artifact a name that encodes run id and attempt so a download is unambiguous. The report step should link to it rather than dump its contents into the summary.

### 9. Trace Across the CI-to-Deploy Boundary

If a job deploys, the deploy record should carry the identifiers that make it findable: `github.run_id`, `github.run_attempt`, and the commit SHA. That is what turns "we shipped a bad build at 14:02" into a specific run page. When you emit OpenTelemetry, the GitHub receiver derives trace and span IDs deterministically from `run_id`, `run_attempt`, and the job's `check_run_id`, so spans emitted from inside a step land in the same trace as the platform's own job spans without any ID coordination.

### 10. Watch the Watcher

The telemetry pipeline is itself a service, and it fails silently by construction: if an exporter token expires, or a webhook secret rotates, or the collector drops a queue, dashboards simply go flat and everyone reads "quiet week". Alert on ingest lag and on webhook delivery failures, and keep a freshness metric for the newest record per workflow. A dashboard with no data must look different from a dashboard with good data.

## Implementation Steps

### Step 1: Inventory Workflows and Write the Signal Contract

Start by writing down what should be measured before measuring anything. For each workflow, record the owner, the trigger, the expected cadence, the duration budget, and the failure that would go unnoticed today.

```text
.github/workflows/ci.yml
  owner:     platform
  triggers:  pull_request, push(main)
  cadence:   every PR, on merge
  budget:    p95 under 8 min, success rate above 97%
  silent failure: none — red is visible

.github/workflows/release.yml
  owner:     release
  triggers:  workflow_dispatch, tag
  cadence:   on demand (expect 2-5 per week)
  budget:    p95 under 15 min
  silent failure: nobody notices a release that never ran
```

The "silent failure" column is the important one: it decides which workflows get a staleness alert in Step 8 and which only need trend dashboards. Commit this file next to the workflows so the contract is reviewed with them.

### Step 2: Publish a Structured Job Summary From an `always()` Step

Report the facts a person needs in one screen, using the run's own context and outputs captured earlier in the job. Keep it a table of measured values, not prose.

```yaml
      - name: Record test outcome
        id: test
        run: |
          START_EPOCH=$(date +%s)
          echo "start_epoch=${START_EPOCH}" >> "$GITHUB_OUTPUT"
          set +e
          npm test -- --reporter=json --outputFile=test-results.json
          STATUS=$?
          echo "status=${STATUS}" >> "$GITHUB_OUTPUT"
          echo "end_epoch=$(date +%s)" >> "$GITHUB_OUTPUT"
          exit $STATUS

      - name: Publish summary
        if: always()
        run: |
          DURATION=$(( ${{ steps.test.outputs.end_epoch || 0 }} - ${{ steps.test.outputs.start_epoch || 0 }} ))
          {
            echo "### CI report"
            echo ""
            echo "| Field | Value |"
            echo "| --- | --- |"
            echo "| Workflow | ${GITHUB_WORKFLOW} |"
            echo "| Job | ${GITHUB_JOB} |"
            echo "| Event | ${GITHUB_EVENT_NAME} |"
            echo "| Commit | ${GITHUB_SHA::12} |"
            echo "| Test duration | ${DURATION}s |"
            echo "| Outcome | ${{ steps.test.outputs.status }} |"
            echo "| Run | [${GITHUB_RUN_ID}](${GITHUB_SERVER_URL}/${GITHUB_REPOSITORY}/actions/runs/${GITHUB_RUN_ID}) |"
          } >> "$GITHUB_STEP_SUMMARY"
```

Two details matter. The summary must still render when the test step failed, which is why the report step is gated on `always()` and reads the captured status instead of `$?`. And each step can append at most 1 MiB to the summary — large enough for tables, far too small for logs, which is another reason to keep the exhaustive output in an artifact.

### Step 3: Emit High-Signal Annotations and Log Groups

Use workflow commands for the handful of findings that deserve a pointer on the pull request, and wrap long output in collapsible groups so a failed job is readable.

```bash
# Group the noisy section so the failure above it stays visible
echo "::group::Dependency install"
npm ci --no-audit --no-fund
echo "::endgroup::"

# Annotations: few, precise, actionable
echo "::error file=src/api/client.ts,line=42,col=7,title=Type error::Property 'retry' does not exist on ClientConfig"
echo "::warning file=src/api/client.ts,line=118::Retry loop has no backoff; see docs/ci-telemetry.md"
echo "::notice title=CI report::Full report in the job summary and ci-report artifact"
```

If any of those messages is built from commit content, API responses, or user input, run the step with command processing disabled around the untrusted interpolation, then re-enable it:

```yaml
      - name: Print untrusted output
        run: |
          echo "::stop-commands::${TOKEN}"
          cat untrusted.log
          echo "::${TOKEN}::"
        env:
          TOKEN: ${{ github.run_id }}-${{ github.run_attempt }}
```

### Step 4: Export Run Metrics From the Post-Job Step

Send one record per job to your collector over HTTP. Keep the payload flat and numeric; send labels as strings and durations as seconds. The following is a minimal, dependency-free exporter that runs after every workflow.

```yaml
      - name: Export telemetry
        if: always()
        env:
          TELEMETRY_URL: ${{ secrets.CI_TELEMETRY_URL }}
          TELEMETRY_TOKEN: ${{ secrets.CI_TELEMETRY_TOKEN }}
        run: |
          python3 .github/scripts/ci_telemetry.py \
            --repo "$GITHUB_REPOSITORY" \
            --workflow "$GITHUB_WORKFLOW" \
            --job "$GITHUB_JOB" \
            --event "$GITHUB_EVENT_NAME" \
            --conclusion "${{ job.status }}" \
            --run-id "$GITHUB_RUN_ID" \
            --attempt "$GITHUB_RUN_ATTEMPT" \
            --sha "$GITHUB_SHA" \
            --endpoint "$TELEMETRY_URL" \
            --token "$TELEMETRY_TOKEN"
```

The script itself should be boring and defensive: build the record, add `timestamp`, `started_at`, `completed_at` and durations from the values Step 2 captured, then post it with a short timeout and a retry. A telemetry failure must never fail the job — wrap the POST so a non-2xx logs a warning and exits zero.

```python
#!/usr/bin/env python3
"""Minimal CI telemetry exporter: one POST per job, never fails the build."""
import json
import os
import sys
import time
import urllib.error
import urllib.request


def post(url, token, record, attempts=3):
    payload = json.dumps(record).encode()
    for attempt in range(attempts):
        req = urllib.request.Request(
            url,
            data=payload,
            headers={
                "Content-Type": "application/json",
                "Authorization": f"Bearer {token}",
            },
            method="POST",
        )
        try:
            with urllib.request.urlopen(req, timeout=5) as resp:
                if 200 <= resp.status < 300:
                    return True
        except (urllib.error.URLError, TimeoutError, OSError) as exc:
            print(f"telemetry attempt {attempt + 1} failed: {exc}", file=sys.stderr)
            time.sleep(2 ** attempt)
    return False


def main():
    record = {
        "name": "gha_job_completed",
        "repo": os.environ.get("GITHUB_REPOSITORY", ""),
        "workflow": os.environ.get("GITHUB_WORKFLOW", ""),
        "job": os.environ.get("GITHUB_JOB", ""),
        "event": os.environ.get("GITHUB_EVENT_NAME", ""),
        "conclusion": os.environ.get("JOB_CONCLUSION", "unknown"),
        "run_id": os.environ.get("GITHUB_RUN_ID", ""),
        "attempt": os.environ.get("GITHUB_RUN_ATTEMPT", ""),
        "sha": os.environ.get("GITHUB_SHA", ""),
        "runner_label": os.environ.get("RUNNER_LABEL", "unknown"),
    }
    ok = post(
        os.environ["TELEMETRY_URL"],
        os.environ.get("TELEMETRY_TOKEN", ""),
        record,
    )
    if not ok:
        print("::warning title=Telemetry::job record was not accepted", file=sys.stderr)
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

### Step 5: Normalize in the Collector, Not in the Workflow

Normalization belongs in one place: the collector or ingest function that receives the records. Rename to a consistent metric scheme, drop identifiers, bucket history, and enforce cardinality there so a new workflow cannot accidentally create a thousand series.

```text
ingest record       ->  metric                      labels
--------------------    -------------------------     ------------------------------------
gha_job_completed   ->  gha_job_duration_seconds    repo, workflow, job, event, conclusion
gha_job_completed   ->  gha_job_success             repo, workflow, job, event
workflow_job event  ->  gha_job_queue_seconds       repo, workflow, job, runner_label
workflow_job event  ->  gha_job_runner_seconds      repo, workflow, runner_group_name
```

Store per-step durations from the webhook's `steps[]` array as a separate histogram labelled by step name. Step names are bounded if you name them deliberately (`Run unit tests`, not `Run npm test --runInBand --reporter...`), which is a reason to keep step names short and stable in the workflow YAML. Anything that must keep an identifier — a run link, a commit — goes on a trace or log line, not on a metric.

### Step 6: Subscribe to `workflow_job` for Queue Time and Step Timing

The webhook fires on `queued`, `in_progress`, `waiting`, and `completed`. The payload carries `created_at` and `started_at` for queue wait, `completed_at` for run time, runner identity (`runner_name`, `runner_group_name`, `labels`), and a `steps[]` array with per-step timestamps. Verify the signature before parsing, and deduplicate on the delivery ID.

```python
import hashlib
import hmac
import json

from flask import Flask, request, abort  # example handler, any framework works

app = Flask(__name__)
SECRET = b"replace-with-the-webhook-secret"


@app.post("/hooks/github")
def github_hook():
    signature = request.headers.get("X-Hub-Signature-256", "")
    digest = "sha256=" + hmac.new(SECRET, request.get_data(), hashlib.sha256).hexdigest()
    if not hmac.compare_digest(signature, digest):
        abort(401)

    delivery = request.headers.get("X-GitHub-Delivery", "")
    if request.headers.get("X-GitHub-Event") != "workflow_job":
        return "", 204

    payload = json.loads(request.get_data())
    job = payload["workflow_job"]
    if job["status"] != "completed":
        return "", 204  # queued/in_progress carry no final duration

    record = {
        "delivery": delivery,
        "repo": payload["repository"]["full_name"],
        "workflow": job.get("workflow_name"),
        "job": job["name"],
        "conclusion": job["conclusion"],
        "runner_label": (job.get("labels") or ["unknown"])[0],
        "runner_group": job.get("runner_group_name") or "default",
        "queue_seconds": _epoch(job["started_at"]) - _epoch(job["created_at"]),
        "run_seconds": _epoch(job["completed_at"]) - _epoch(job["started_at"]),
        "steps": [
            {
                "name": step["name"],
                "conclusion": step["conclusion"],
                "seconds": _epoch(step["completed_at"]) - _epoch(step["started_at"])
                if step.get("started_at")
                else 0,
            }
            for step in job.get("steps", [])
        ],
    }
    store(record)  # idempotent on `delivery`
    return "", 204
```

Three operational notes. Cancelled jobs have a non-null `completed_at` but may have a null `started_at`, so guard for that case before subtracting. Webhooks are delivered at least once and can be delayed or retried, so make `store()` idempotent on the delivery GUID. And a webhook endpoint must respond quickly — enqueue the record and return 204 rather than aggregating inline.

### Step 7: Turn the Same Events Into OpenTelemetry Traces

The OpenTelemetry Collector contrib distribution ships a GitHub receiver that consumes `workflow_job` and `workflow_run` deliveries and emits spans for the workflow, each job, each step, and the queue wait. Because the trace and span IDs are derived deterministically from `run_id`, `run_attempt`, and the job's `check_run_id`, spans emitted from inside a step join the same trace as the platform's spans with no extra configuration.

```yaml
receivers:
  github:
    webhook:
      endpoint: 0.0.0.0:19418
      secret: replace-with-the-webhook-secret
      path: /events
    api:
      token: ${env:GITHUB_TOKEN}

processors:
  batch: {}

exporters:
  otlp:
    endpoint: tempo:4317
    tls:
      insecure: true

service:
  pipelines:
    traces:
      receivers: [github]
      processors: [batch]
      exporters: [otlp]
```

Point the repository webhook at the collector's listener, subscribe to both `workflow_job` and `workflow_run`, and the queue wait becomes a real span rather than an arithmetic step. From there, a deploy job can create a child span carrying the commit SHA and the run link, which is what makes "which run deployed this" a single trace lookup.

### Step 8: Dashboards, SLOs, and Alerts That Fire on the Right Thing

Three panels cover most of what anyone asks: success rate per workflow over 30 days, duration quantiles per job, and queue wait per runner label. Define the SLO as a number with a window and put it on the dashboard, not in a document.

```text
panel                    query                                                                  alert
-----------------------  ---------------------------------------------------------------------  ---------------------------------
Workflow success rate    sum(rate(gha_job_success{workflow="ci"}[1h]))                          below 95% for 6h (SLO)
                         / sum(rate(gha_job_completed_total{workflow="ci"}[1h]))                  burn-rate fast window
Job p95 duration         histogram_quantile(0.95, sum by (le, job)                             above budget for 1h
                         (rate(gha_job_duration_seconds_bucket[1h])))                            (ticket, not page)
Queue p95                histogram_quantile(0.95, sum by (le, runner_label)                      above 120s for 30m
                         (rate(gha_job_queue_seconds_bucket[15m])))
Stale workflow           time() - max(gha_job_last_completed_timestamp{workflow="release"})     above 7d (page)
```

The staleness alert is the one that pays for the whole pipeline: it catches the scheduler drop, the rotated secret, the deleted workflow, and the typo in a cron expression with the same rule. Give every workflow with a "silent failure" row in Step 1 a max-age and check it on a timer.

```yaml
name: CI Telemetry Watchdog

on:
  schedule:
    - cron: "41 */4 * * *"
  workflow_dispatch:

permissions:
  actions: read
  issues: write

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - name: Query last completed run per workflow
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          for wf in ci.yml release.yml nightly-reconciliation.yml; do
            gh api "repos/${GITHUB_REPOSITORY}/actions/workflows/${wf}/runs?status=completed&per_page=1" \
              --jq "[.workflow_runs[0].conclusion, .workflow_runs[0].updated_at] | @tsv"
          done
```

Compare each result against the contract from Step 1 and open a single tracking issue when a workflow has gone quiet, closing it when the next successful run appears. That keeps alert volume proportional to actual problems.

### Step 9: Reconcile Cost and Close the Loop

Metrics that never change a decision are decoration. Close the loop with a weekly review that reads the same data: top three slowest jobs by p95, top three failing steps, queue wait by label, and billable minutes from the timing API.

```bash
# Per-run billable time, broken down by operating system
gh api "repos/${GITHUB_REPOSITORY}/actions/runs/${RUN_ID}/timing" \
  --jq '.billable | to_entries[] | "\(.key): \(.value.total_ms / 1000)s"'

# Org-level usage for the month, to catch a runaway workflow
gh api "orgs/${ORG}/settings/billing/actions" \
  --jq '{used: .total_minutes_used, included: .included_minutes, breakdown: .minutes_used_breakdown}'
```

Each finding becomes an action with an owner: a step that is failing ten percent of the time gets quarantined or fixed, a job whose p95 doubled gets profiled or cached, a runner label with sustained queue wait gets capacity. Then re-measure after a week — the review is only useful if the previous week's item is visibly closed.

## Conclusion

Workflow observability is less about exotic tooling than about collecting four numbers consistently: outcome, duration, queue wait, and cost — per workflow, per job, per runner pool. Emit them from one `always()` step, keep identifiers out of metric labels, take queue time from the `workflow_job` webhook because nothing else has it, and alert on stale or degraded signals rather than on every red run. Twelve lines of YAML plus a script that never fails the build gets you a pipeline where "is CI healthy?" is a dashboard, not a scroll through ninety runs.
