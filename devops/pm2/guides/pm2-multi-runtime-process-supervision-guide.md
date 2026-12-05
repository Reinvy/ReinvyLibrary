---
title: "PM2 Multi-Runtime Process Supervision Guide"
description: "How to supervise Go binaries, Python workers, PHP queue consumers, and shell jobs with PM2: interpreter overrides, per-runtime signal handling, unbuffered logging, memory budgeting, and health probes that work without wait_ready."
category: "devops"
technology: "pm2"
difficulty: "intermediate"
type: "guide"
locale: "en"
---

# PM2 Multi-Runtime Process Supervision Guide

## Introduction

PM2 is introduced as a Node.js process manager, but nothing in its supervisor is Node-specific. It forks a child process, captures its stdout and stderr, watches the exit code, restarts it when it dies, and exposes the whole set through one `pm2 list`. That contract applies equally to a compiled Go service, a Python consumer pulling from a queue, a PHP worker, or a shell job that reshuffles files.

Teams converge on this because the alternative is a different supervisor per runtime: systemd for the Go binary, supervisord for the Python worker, a hand-rolled `while true` loop for the PHP consumer. Each has its own log format, its own restart policy, and its own way of being seeded at boot. Consolidating them under PM2 gives one status surface, one log pipeline, one `pm2 save` boot story, and one reload primitive.

The cost is that PM2's defaults assume Node. An `interpreter` guess made from a file extension, cluster mode that silently does nothing outside Node, `wait_ready` that no non-Node app can ever call, and Python's block-buffered stdout are all failure modes that look like "PM2 is broken" and are actually misconfiguration. This guide covers the configuration each runtime needs, and the supervisory patterns that replace the Node-only features.

## Best Practices

### 1. Declare the Interpreter Explicitly, Never Rely on the Guess

When you run `pm2 start ./bin/worker`, PM2 infers an interpreter from the script's extension and falls back to `node` when the extension is unfamiliar. A compiled binary with no extension, a `.php` consumer, or a Python script started with the wrong flag will therefore be handed to Node, which fails instantly and enters a restart loop that `pm2 list` reports only as a rising restart counter.

Set `interpreter` for every non-Node app. Use `"none"` for compiled binaries and for scripts whose shebang already selects the runtime.

```javascript
{
  name: "ingest-go",
  script: "./bin/ingest",
  interpreter: "none",
  exec_mode: "fork",
}
```

`"none"` means "exec this file directly". It is the correct setting for Go, Rust, and C binaries, and for anything with a valid shebang line.

### 2. Force `exec_mode: "fork"` Outside Node

`instances` and cluster mode exist because Node runs one event loop per process, so PM2 wraps the built-in `cluster` module to fork workers that share a listening socket. Go, Python, and PHP have no such module. Setting `instances: 4` on a Go binary does not give you four workers sharing a port; depending on version and configuration it either starts four independent processes that all bind the same port and fight, or it ignores the setting.

Run one PM2 process per OS process for non-Node apps and scale with `pm2 scale` only when each instance binds its own port or consumes from a shared queue. Both patterns are shown in Step 2.

### 3. Handle Signals the Way Each Runtime Expects

PM2's graceful path is `SIGINT` on `pm2 reload` and `stop`, followed by `SIGKILL` after `kill_timeout`, which defaults to 1600 ms. A Node app that listens for `SIGINT` drains cleanly. The same default in other runtimes is destructive in different ways:

- A Go program with no signal handler dies immediately, dropping in-flight requests and leaving the TCP port in `TIME_WAIT`.
- A Python worker without a handler raises `KeyboardInterrupt` wherever it happens to be executing, which can interrupt a message acknowledgement and duplicate work.
- A PHP consumer without `pcntl_signal` keeps looping until the kernel reaps it, and never flushes its current message.

Every runtime needs its own drain routine, and `kill_timeout` must exceed the longest drain the app is allowed to take. Best Practice 3 becomes Step 4 in practice.

### 4. Replace `wait_ready` with an External Probe

`wait_ready: true` makes PM2 hold the "online" state until the app calls `process.send('ready')`. That is an IPC message only a Node process can send. A non-Node app never sends it, so PM2 waits out `listen_timeout` and then decides the app is online anyway, which defeats the purpose and delays every reload by a fixed penalty.

For non-Node runtimes, drop `wait_ready` and probe readiness from outside: a local HTTP endpoint, a Unix socket check, or a heartbeat file the worker touches after initialization. Step 5 builds a probe script that works for all four.

### 5. Pass Runtime Flags Through `interpreter_args` or a Wrapper

Arguments for the program go in `args`, arguments for the interpreter go in `interpreter_args`. Mixing them up is a common error: `args: "-u"` on a Python app passes `-u` to your script's argv, not to the interpreter, so buffering is never disabled.

```javascript
{
  name: "queue-python",
  script: "worker.py",
  interpreter: "python3",
  interpreter_args: "-u",
  args: "--queue emails --concurrency 4",
}
```

When the flag set grows past two or three items, use a small wrapper script instead. A wrapper keeps the ecosystem file readable and gives you one place to add `exec` so the runtime replaces the shell rather than becoming a child that PM2 cannot signal.

### 6. Budget Memory Per Process, and Remember What the Number Excludes

`max_memory_restart` watches the resident set size of the supervised process. For a Go binary that is the whole app, since goroutines live in one process. For Python, the number excludes anything forked with `multiprocessing`, and for PHP it excludes children spawned by a supervisor loop. Those children keep the memory even after PM2 restarts the parent, which is how a host runs out of memory while every PM2 app reads 180 MB.

Budget the whole tree, not the monitored process: set `max_memory_restart` to roughly 60-70 percent of the per-app cgroup or container limit and enforce the rest at the cgroup level.

### 7. Make Every Runtime Write Unbuffered to stdout

PM2 captures stdout and stderr by piping them into log files. Pipes are not terminals, so runtimes that line-buffer on a TTY switch to block buffering on a pipe. Python is the classic offender: `pm2 logs` shows nothing for minutes and then a 4 KB burst. PHP output buffering and Go's `bufio` writers behave the same way.

Set the runtime's unbuffered mode (`python3 -u` or `PYTHONUNBUFFERED=1`), flush explicitly in long-running loops, and never write PM2's log files from the app itself. One writer per file, and it is PM2.

### 8. Let PM2 Own the PID, Not systemd

A process supervised by both systemd and PM2 restarts twice as fast and logs to two places, because two supervisors each believe they own the exit code. Pick one owner per process. The usual split is: systemd starts the PM2 daemon once at boot (`pm2 startup` plus `pm2 save`), and PM2 starts every application — including the systemd-written unit for a Go binary that should now be managed by PM2 instead.

Delete the old unit when you migrate a process under PM2. Two supervisors on one PID is worse than either alone.

### 9. Keep One-Shot Work Out of the Supervisor

PM2 expects long-lived processes. A script that exits after doing its job will be restarted forever, and `restart_delay` only makes the loop slower and noisier. Set `autorestart: false` for genuine one-shots, or leave cron-shaped work with systemd timers where it belongs. A supervised process should answer the question "what does it mean for this to be up?" — a nightly job cannot.

### 10. Reload Replaces Restart for Everything, Including Non-Node

`pm2 reload` sends `SIGINT`, waits `kill_timeout`, then starts a replacement. In fork mode there is no socket handoff, so a reload still means a brief gap; but it does give the old process a chance to drain, which a `restart` does not. Use `reload` for queue consumers and Go services that hold connections, and pair it with a readiness probe so orchestrators and load balancers stop sending traffic before the gap opens.

## Implementation Steps

### Step 1: Inventory the Processes and Choose the Boundary

List what actually runs on the host before writing any configuration: the runtime, the start command, whether it binds a port, what it writes, and who restarts it today. Migrate one runtime per deploy cycle instead of swapping everything at once, so a failure is attributable.

```bash
# What is running, and under which supervisor?
systemctl list-units --type=service --state=running | grep -v systemd
ps -eo pid,ppid,comm,rss,args --sort=-rss | head -20
pm2 list
```

Record for each process whether it is long-lived, whether duplicate instances are safe (queue consumers yes, port-binding servers no), and how long a clean shutdown takes. The drain time becomes `kill_timeout`.

### Step 2: Write a Multi-Runtime Ecosystem File

Each app declares its interpreter, execution mode, drain budget, and memory ceiling. Note that the two queue consumers scale by instance because their broker hands each worker a different message; the Go API does not, because it binds a port.

```javascript
// ecosystem.config.js
module.exports = {
  apps: [
    {
      name: "ingest-go",
      script: "./bin/ingest",
      interpreter: "none",
      exec_mode: "fork",
      instances: 1,
      kill_timeout: 15000,
      max_memory_restart: "400M",
      env: { APP_ENV: "production", HTTP_ADDR: ":8080" },
    },
    {
      name: "queue-python",
      script: "worker.py",
      interpreter: "python3",
      interpreter_args: "-u",
      args: "--queue emails --concurrency 4",
      exec_mode: "fork",
      instances: 2,
      kill_timeout: 30000,
      max_memory_restart: "700M",
      exp_backoff_restart_delay: 200,
      min_uptime: "20s",
      max_restarts: 15,
      env: { PYTHONUNBUFFERED: "1", APP_ENV: "production" },
    },
    {
      name: "billing-php",
      script: "bin/consumer.php",
      interpreter: "php",
      args: "--queue billing --max-messages=0",
      exec_mode: "fork",
      instances: 1,
      kill_timeout: 20000,
      max_memory_restart: "300M",
      env: { APP_ENV: "production" },
    },
    {
      name: "report-sweeper",
      script: "scripts/sweep-reports.sh",
      interpreter: "bash",
      exec_mode: "fork",
      autorestart: false,
      cron_restart: "0 3 * * *",
      env: { APP_ENV: "production" },
    },
  ],
};
```

`cron_restart` on a one-shot app means PM2 runs it on schedule and leaves it stopped in between when `autorestart` is false. That covers the "nightly job" case without a separate timer unit, and the log ends up in the same place as everything else.

### Step 3: Make Each Runtime Flush Its Output

Verify per runtime rather than assuming. A log line that appears within a second of the event is the acceptance test.

```bash
# Python: -u comes from interpreter_args above; confirm it took effect
pm2 restart queue-python --update-env
pm2 logs queue-python --lines 5 --nostream

# A one-line check that buffering is off, run outside PM2 for comparison
python3 -c "import sys; print(sys.stdout.isatty())"
```

For Go, flush explicit buffers by using `log` or `fmt.Fprintln(os.Stdout, ...)` in the hot path, or call `bufio.Writer.Flush()` at the end of each unit of work. For PHP, call `flush()` after writes when `ob_start()` is in play, and set `output_buffering = 0` in the CLI config. A worker that batches logs for performance should flush on an interval measured in seconds, not on buffer fill.

### Step 4: Implement a Drain Routine in Every Runtime

Each runtime needs the same three-phase shutdown: stop accepting new work, finish what is in flight, exit zero. The Go version ties the HTTP server's `Shutdown` to the signal context.

```go
// ingest-go: graceful drain on SIGINT/SIGTERM
ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
defer stop()

srv := &http.Server{Addr: os.Getenv("HTTP_ADDR"), Handler: mux}

go func() {
    if err := srv.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
        log.Fatalf("listen: %v", err)
    }
}()

<-ctx.Done()
log.Println("draining")

shutdownCtx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
defer cancel()

if err := srv.Shutdown(shutdownCtx); err != nil {
    log.Printf("forced close: %v", err)
}
log.Println("stopped")
```

The Python worker acknowledges the current message before exiting, so a killed pod does not duplicate it.

```python
# worker.py: finish the current message, then exit
import signal
import sys
import threading

stopping = threading.Event()


def handle_signal(signum, frame):
    print(f"signal {signum} received, finishing current message", flush=True)
    stopping.set()


signal.signal(signal.SIGINT, handle_signal)
signal.signal(signal.SIGTERM, handle_signal)

while not stopping.is_set():
    message = broker.fetch(timeout=5)
    if message is None:
        continue
    try:
        process(message)
        broker.ack(message)
    except Exception as exc:
        print(f"failed message {message.id}: {exc}", flush=True)
        broker.nack(message, requeue=True)

print("drained", flush=True)
sys.exit(0)
```

The PHP consumer uses `pcntl_async_signals` so the signal is dispatched between statements rather than at the next blocking call, which may never come.

```php
<?php
// bin/consumer.php
declare(strict_types=1);

$running = true;

pcntl_async_signals(true);
pcntl_signal(SIGINT, function () use (&$running): void {
    fwrite(STDOUT, "signal received, finishing current message\n");
    $running = false;
});
pcntl_signal(SIGTERM, function () use (&$running): void {
    $running = false;
});

while ($running) {
    $message = $broker->reserve(5);
    if ($message === null) {
        continue;
    }
    try {
        $handler->handle($message);
        $broker->ack($message);
    } catch (Throwable $e) {
        fwrite(STDERR, "failed message: {$e->getMessage()}\n");
        $broker->release($message);
    }
}

fwrite(STDOUT, "drained\n");
exit(0);
```

Set `kill_timeout` above each drain budget: Go 15 s against a 10 s server shutdown, Python 30 s against a 5 s fetch plus processing, PHP 20 s against a 5 s reserve. PM2 sends `SIGKILL` when the budget is exhausted, and that kill is what produces half-processed work.

### Step 5: Probe Readiness From Outside

Since `wait_ready` is unavailable, expose a probe that any runtime can satisfy and let PM2's own state feed it. For HTTP services the probe is the health endpoint. For queue consumers, liveness means the process exists and its log has moved recently.

```bash
#!/usr/bin/env bash
# scripts/pm2-health.sh — exit 0 when every app is online and fresh
set -euo pipefail

FAILED=0

# PM2 emits JSON; no pipe needed to read it
pm2 jlist > /tmp/pm2-state.json

python3 - <<'PY'
import json
import sys
import time

state = json.load(open("/tmp/pm2-state.json"))
now = time.time() * 1000
bad = []

for app in state:
    env = app.get("pm2_env", {})
    name = env.get("name", "?")
    status = env.get("status")
    restarts = env.get("restart_time", 0)
    if status != "online":
        bad.append(f"{name}: status={status}")
        continue
    if restarts > 20:
        bad.append(f"{name}: restart_time={restarts}")
    uptime_start = env.get("pm_uptime")
    if uptime_start and now - uptime_start > 0:
        pass  # uptime is informational here, not a health signal

if bad:
    print("unhealthy:", "; ".join(bad))
    sys.exit(1)

print("all apps online")
PY
```

Run the probe from your monitoring system on a one-minute interval and alert on exit code 1. A restart counter that keeps climbing after a deploy is the earliest reliable signal that an app is crash-looping under a runtime it does not understand.

For a queue consumer that should be busy, add a staleness check against the last log line rather than process existence:

```bash
# Alert when a consumer has produced no output for 10 minutes while the queue has depth
LAST=$(stat -c %Y /opt/data/logs/queue-python-out.log 2>/dev/null || echo 0)
AGE=$(( $(date +%s) - LAST ))
if [ "$AGE" -gt 600 ]; then
  echo "queue-python silent for ${AGE}s" >&2
  exit 1
fi
```

### Step 6: Tune Restart Policy Per Runtime

The default restart behaviour treats a fast crash like a normal event and restarts immediately, which turns a bad interpreter into a tight loop that fills the disk with stack traces. Each runtime gets a policy matched to how long it takes to become useful.

```javascript
{
  name: "queue-python",
  min_uptime: "20s",
  max_restarts: 15,
  restart_delay: 0,
  exp_backoff_restart_delay: 200,
}
```

`min_uptime` defines what counts as a successful start, `max_restarts` caps how many failures inside that window PM2 tolerates before marking the app `errored`, and `exp_backoff_restart_delay` makes retries progressively slower instead of hammering a dead dependency. For a Go binary that loads a large model at boot, raise `min_uptime` to 60 s so a slow-but-working start is not counted as a crash.

### Step 7: Wire Boot Persistence and Log Rotation

PM2's boot story is a systemd unit that starts the daemon and replays the saved process list. Nothing else on the host should start these processes.

```bash
pm2 start ecosystem.config.js
pm2 save
pm2 startup systemd -u app --hp /home/app
# Install pm2-logrotate once per host, then set policies
pm2 install pm2-logrotate
pm2 set pm2-logrotate:max_size 50M
pm2 set pm2-logrotate:retain 10
pm2 set pm2-logrotate:compress true
```

Rotate by size for chatty consumers and by time for quiet ones. A PHP worker that logs a line per message can produce gigabytes in a day, and size-based rotation is the only policy that reacts fast enough.

### Step 8: Run a Reload Drill Before Trusting the Setup

A drain routine that has never been exercised is a guess. Force a reload under load and watch what the app actually does: whether in-flight work completes, whether the port is released, and whether the log shows the drain message rather than a stack trace.

```bash
# Start a reload while the app has work in flight
pm2 reload ingest-go --wait-ready

# Confirm the old process drained instead of dying
pm2 logs ingest-go --lines 20 --nostream

# Verify no orphans are holding the port or the queue reservation
ss -lntp | grep 8080
ps -eo pid,ppid,etime,args | grep -E "ingest|worker.py|consumer.php" | grep -v grep
```

Do the same for `pm2 stop` and a `SIGKILL`-only path (`kill -9` on the child) to see what the supervisor does when grace is not available. Expect the restart counter to move; confirm the app comes back without a manual `pm2 delete`.

With the drill passing, the setup is done. PM2 supervises any executable, but it configures itself as though every executable were Node — declaring `interpreter` and `exec_mode` explicitly, implementing a drain routine in each runtime's idiom, killing output buffering, and replacing `wait_ready` with an external probe covers the four gaps that make multi-runtime supervision look unreliable. Once the runtimes share one ecosystem file, `pm2 list` becomes a real inventory of the host and `pm2 reload` becomes a single drain primitive instead of four different shutdown behaviours.
