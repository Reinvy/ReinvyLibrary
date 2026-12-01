---
title: "Kubernetes Jobs and CronJobs Cheatsheet"
description: "A quick reference for batch workloads on Kubernetes: Job completion modes, parallelism and work queues, backoff and deadlines, Indexed Jobs, pod failure policies, CronJob concurrency rules, and diagnosing stuck or failed runs."
category: "devops"
technology: "kubernetes"
difficulty: "advanced"
type: "cheatsheet"
locale: "en"
---

# Kubernetes Jobs and CronJobs Cheatsheet

## Quick Reference Table

| Action | Command / Code | Description |
|--------|----------------|-------------|
| List jobs with completion state | `kubectl get jobs -n <ns>` | Columns show COMPLETIONS as succeeded/total plus AGE and duration |
| Watch a job until it finishes | `kubectl wait --for=condition=complete job/<job> -n <ns> --timeout=600s` | Blocks in scripts; use `condition=failed` to wait on the error path |
| Inspect why a job never completes | `kubectl describe job <job> -n <ns>` | Events carry the controller's decisions: too many pod failures, deadline exceeded |
| List pods owned by a job | `kubectl get pods -n <ns> -l job-name=<job>` | Pod labels are the reliable selector; `controller-uid` works too |
| Read a pod's exit code and reason | `kubectl get pod <pod> -n <ns> -o jsonpath='{.status.containerStatuses[0].state.terminated}'` | Distinguishes a clean exit 0 from a crash or an OOM kill |
| Count succeeded and failed pods | `kubectl get pods -n <ns> -l job-name=<job> --field-selector=status.phase=Failed` | Swap the phase for `Succeeded` to count the other side |
| Show retry budget and deadline | `kubectl get job <job> -n <ns> -o jsonpath='{.spec.backoffLimit}{" "}{.spec.activeDeadlineSeconds}'` | Empty deadline means the job may retry forever within its limit |
| Retry a failed job | `kubectl delete job <job> -n <ns> --cascade=foreground` | A Job spec is mostly immutable; recreate it instead of editing |
| Suspend a running job | `kubectl patch job <job> -n <ns> -p '{"spec":{"suspend":true}}'` | Suspending deletes active pods and keeps the job object for later |
| Resume a suspended job | `kubectl patch job <job> -n <ns> -p '{"spec":{"suspend":false}}'` | The controller recreates pods up to the remaining completion count |
| List cronjobs with schedule and suspend state | `kubectl get cronjobs -n <ns>` | Columns show SCHEDULE, SUSPEND, ACTIVE, LAST SCHEDULE |
| Trigger a cronjob immediately | `kubectl create job --from=cronjob/<cronjob> <manual-name> -n <ns>` | Runs the same pod template without waiting for the next tick |
| Show the last run a cronjob produced | `kubectl get jobs -n <ns> --sort-by=.metadata.creationTimestamp` | CronJob-owned jobs carry an `ownerReferences` entry back to the schedule |
| Pause all schedules in a namespace | `kubectl patch cronjob <cronjob> -n <ns> -p '{"spec":{"suspend":true}}'` | Preferred over deleting during maintenance windows |
| Find jobs that leaked their pods | `kubectl get pods -n <ns> -l job-name --field-selector=status.phase=Succeeded` | Jobs without `ttlSecondsAfterFinished` keep completed pods forever |
| Show a cronjob's next runs | `kubectl get cronjob <cronjob> -n <ns> -o jsonpath='{.status.lastScheduleTime}'` | Compare with the current time to confirm the schedule is still firing |

## Common Commands

### Job Lifecycle Inspection

```bash
# Every job in the namespace with completion progress
kubectl get jobs -n batch -o custom-columns=NAME:.metadata.name,COMPLETIONS:.status.succeeded,ACTIVE:.status.active,FAILED:.status.failed,AGE:.metadata.creationTimestamp

# Full status block for one job, including the failure counters
kubectl get job report-builder -n batch -o yaml

# Pods belonging to a job, with their phase and node
kubectl get pods -n batch -l job-name=report-builder -o wide

# Which containers already finished inside a multi-container pod
kubectl get pod report-builder-x7k2p -n batch -o jsonpath='{range .status.containerStatuses[*]}{.name}{" "}{.state.terminated.exitCode}{"\n"}{end}'

# Block a pipeline until the job reaches a terminal state
kubectl wait --for=condition=complete job/report-builder -n batch --timeout=900s

# Confirm a job was garbage collected by its TTL
kubectl get job report-builder -n batch
```

### Failure and Retry Diagnosis

```bash
# Why the controller stopped retrying
kubectl describe job report-builder -n batch | sed -n '/Events/,$p'

# Logs from the most recent failed attempt only
kubectl logs -n batch -l job-name=report-builder --tail=80 --previous

# Exit codes across every pod the job created
kubectl get pods -n batch -l job-name=report-builder -o jsonpath='{range .items[*]}{.metadata.name}{" "}{.status.containerStatuses[0].state.terminated.exitCode}{" "}{.status.containerStatuses[0].state.terminated.reason}{"\n"}{end}'

# Detect OOM kills masquerading as application failures
kubectl get pods -n batch -l job-name=report-builder -o jsonpath='{range .items[*]}{.metadata.name}{" "}{.status.containerStatuses[0].lastState.terminated.reason}{"\n"}{end}'

# Check whether the deadline fired before the work finished
kubectl get job report-builder -n batch -o jsonpath='{.status.conditions[?(@.type=="Failed")].reason}'
```

### CronJob Scheduling Operations

```bash
# Schedules with suspend state and the timestamp of the last run
kubectl get cronjobs -n batch -o custom-columns=NAME:.metadata.name,SCHEDULE:.spec.schedule,SUSPEND:.spec.suspend,ACTIVE:.status.active,LAST:.status.lastScheduleTime

# Full history of jobs created by one schedule
kubectl get jobs -n batch -o jsonpath='{range .items[?(@.metadata.ownerReferences[0].name=="nightly-etl")]}{.metadata.name}{" "}{.status.succeeded}{" "}{.metadata.creationTimestamp}{"\n"}{end}'

# Fire the schedule once, right now, for debugging
kubectl create job --from=cronjob/nightly-etl nightly-etl-manual-01 -n batch

# Validate a cron expression against the cluster's parser
kubectl get cronjob nightly-etl -n batch -o jsonpath='{.spec.schedule}{"\n"}{.status.lastScheduleTime}{"\n"}'

# Stop a schedule without losing its definition
kubectl patch cronjob nightly-etl -n batch -p '{"spec":{"suspend":true}}'

# Restore it after the maintenance window
kubectl patch cronjob nightly-etl -n batch -p '{"spec":{"suspend":false}}'
```

### Cleanup and Retention

```bash
# Jobs that completed but were never reaped
kubectl get jobs -A -o custom-columns=NS:.metadata.namespace,NAME:.metadata.name,COMPLETIONS:.status.succeeded,TTL:.spec.ttlSecondsAfterFinished

# Delete a job and its pods in the foreground
kubectl delete job report-builder -n batch --cascade=foreground

# Remove every successful job in a namespace, keeping failures for inspection
kubectl delete jobs -n batch --field-selector=status.successful=1

# Drop a specific cronjob history while leaving the schedule intact
kubectl delete job -n batch -l cronjob-name=nightly-etl

# Audit which cronjobs share a schedule (useful for burst contention)
kubectl get cronjobs -n batch -o jsonpath='{range .items[*]}{.spec.schedule}{" "}{.metadata.name}{"\n"}{end}' | sort
```

## Code Snippets

### Single-Shot Job Manifest

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: report-builder
  namespace: batch
spec:
  backoffLimit: 4
  activeDeadlineSeconds: 1800
  ttlSecondsAfterFinished: 3600
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: builder
          image: registry.example.com/reports:2.4.1
          command: ["/bin/sh", "-c", "generate-report --month=$(MONTH)"]
          env:
            - name: MONTH
              value: "2026-11"
          resources:
            requests:
              cpu: 500m
              memory: 512Mi
            limits:
              memory: 1Gi
```

`restartPolicy: Never` gives each attempt its own pod, which keeps exit codes readable. `OnFailure` restarts inside the same pod and hides attempt boundaries.

### Parallel Job with a Work Queue

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: thumbnail-backfill
  namespace: batch
spec:
  completions: 200
  parallelism: 10
  completionMode: NonIndexed
  backoffLimit: 6
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: worker
          image: registry.example.com/thumbs:1.8.0
          command: ["/app/worker"]
          env:
            - name: QUEUE_URL
              value: "redis://cache.batch.svc.cluster.local:6379/0"
```

Each worker pops items until the queue is empty and exits 0. The controller only counts successful pod exits, so an empty queue must still produce a clean exit or the job stalls at its completion count.

### Indexed Job for Sharded Work

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: table-vacuum
  namespace: batch
spec:
  completions: 8
  parallelism: 4
  completionMode: Indexed
  backoffLimitPerIndex: 2
  maxFailedIndexes: 1
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: vacuum
          image: registry.example.com/db-tools:5.2.0
          command: ["/app/vacuum-shard", "--shard=$(JOB_COMPLETION_INDEX)"]
```

The controller injects `JOB_COMPLETION_INDEX` from 0 to completions minus one, so each pod owns a fixed slice. `backoffLimitPerIndex` and `maxFailedIndexes` keep one bad shard from burning the whole job's retry budget.

### CronJob with Concurrency Policy

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: nightly-etl
  namespace: batch
spec:
  schedule: "15 2 * * *"
  timeZone: "Asia/Jakarta"
  concurrencyPolicy: Forbid
  startingDeadlineSeconds: 900
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 3
  jobTemplate:
    spec:
      backoffLimit: 2
      activeDeadlineSeconds: 5400
      ttlSecondsAfterFinished: 86400
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: etl
              image: registry.example.com/etl:3.1.0
              args: ["--window=yesterday"]
```

`Forbid` skips a tick when the previous run is still active, which is the correct default for pipelines that must not overlap. `Replace` kills the in-flight run instead, and `Allow` lets them stack.

### Pod Failure Policy

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: media-transcode
  namespace: batch
spec:
  backoffLimit: 10
  podFailurePolicy:
    rules:
      - action: Ignore
        onPodConditions:
          - type: DisruptionTarget
      - action: FailJob
        onExitCodes:
          operator: In
          values: [42]
      - action: FailIndex
        onExitCodes:
          operator: In
          values: [43]
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: transcode
          image: registry.example.com/transcode:2.0.0
```

Evictions caused by node drains are ignored rather than counted as application failures, a deliberate bad-input exit code fails the whole job immediately, and a per-shard error code fails only that index.

### Suspending and Resuming a CronJob

```bash
# Pause the schedule for a maintenance window
kubectl patch cronjob nightly-etl -n batch -p '{"spec":{"suspend":true}}'

# Confirm no new jobs appear while suspended
kubectl get jobs -n batch -l cronjob-name=nightly-etl

# Resume and verify the next tick lands
kubectl patch cronjob nightly-etl -n batch -p '{"spec":{"suspend":false}}'
kubectl get cronjob nightly-etl -n batch -o jsonpath='{.status.lastScheduleTime}{"\n"}'
```

Suspending a CronJob does not stop jobs it already created. Delete those separately if the window requires a quiet namespace.
