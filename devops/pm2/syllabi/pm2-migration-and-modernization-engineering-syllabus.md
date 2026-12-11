---
title: "PM2 Migration and Fleet Modernization Engineering Syllabus"
description: "A comprehensive 12-week advanced curriculum for engineers who move legacy supervised services onto PM2 and modernize aging PM2 fleets: supervisor inventories, systemd, supervisord, forever and nodemon translation, ecosystem file archaeology, Node runtime upgrades, PM2 major-version migrations, dual-supervisor cutovers with zero downtime, stateful and scheduled process handoff, logging and secrets continuity, parity verification, decommissioning, and exit paths off PM2."
category: "devops"
technology: "pm2"
difficulty: "advanced"
type: "syllabus"
locale: "en"
---

# PM2 Migration and Fleet Modernization Engineering Syllabus

## Overview

This 12-week advanced syllabus teaches engineers how to move an existing production fleet of processes onto PM2 — or move an aging PM2 installation onto a modern one — without losing requests, jobs, or sleep. Migration work is not greenfield work. The host is already running, the processes already have PIDs, the logs already go somewhere, the boot sequence already starts something, and the monitoring already pages someone. Every migration is therefore an exercise in replacing a running system in place: you must first learn what is actually running and who owns it, then translate the old configuration into PM2 semantics, then cut over in a way that is reversible within minutes.

The curriculum is organized in three phases. Weeks 1–4 build the inventory and translation skills: reading a live host to discover every supervised process and its true owner, then converting systemd units, supervisord programs, forever scripts, and nodemon watch loops into PM2 applications with equivalent restart, environment, and boot semantics. Weeks 5–9 handle the hard part — the cutover: turning years of imperative CLI state into a declarative ecosystem file, modernizing the Node runtime and package manager underneath the app, upgrading PM2 itself across major versions, executing dual-supervisor cutovers with zero downtime, and migrating stateful workers and scheduled jobs without double-processing or dropped work. Weeks 10–12 close the loop: log and secret continuity, parity verification against the pre-migration baseline, honest decommissioning of the old supervisor, and a capstone that migrates a real multi-service host inside a single maintenance window with a documented rollback.

The distinguishing skill this course teaches is evidence. A migration is finished when you can prove parity, not when PM2 reports the process as `online`. Each week's lab produces a measurement — a PID ownership check, a restart-count comparison, a boot-order trace, a job-duplication audit, a drain timeline — and the capstone requires the learner to defend every claim against the pre-migration baseline. Learners who finish this course can walk onto an unfamiliar legacy host, map its supervision topology, migrate it to a declarative PM2 fleet, and prove that nothing regressed.

This syllabus assumes working knowledge of Linux process management, systemd basics, and PM2 fundamentals (start, stop, reload, ecosystem files). It is the counterpart to the introductory process-management curriculum: where that course teaches PM2, this one teaches replacing something with PM2.

## Curriculum

### Module 1: The Legacy Supervisor Landscape (Week 1)

- **Why migrations fail**
  - The greenfield assumption: treating a running host as if it were empty and discovering conflicts at boot
  - The two failure modes that matter: dropped traffic during cutover and duplicated work during parallel run
  - Configuration drift as the real migration payload — the running state is not the committed state
- **The supervisor taxonomy and what each one owns**
  - systemd: PID 1, service units, socket activation, journald, restart policy, timers
  - supervisord: program blocks, `autorestart`, `numprocs`, its own XML-RPC control socket
  - forever and nodemon: single-process wrappers with watch loops and no fleet model
  - bare `node`, shell loops, `nohup`, and screen or tmux sessions — the informal supervisors
  - PM2 itself at older versions: v2, v3, and v4 installations still running in production
- **Overlap is the norm, not the exception**
  - Processes started twice: a systemd unit that also calls `pm2 start`, or a crontab that restarts what PM2 supervises
  - Portable supervisor ghost processes: `forever` still holding port 3000 while PM2 fails to bind
  - Useful commands: process tree inspection, listening-socket to PID mapping, cgroup ancestry
- **What PM2 changes about the contract**
  - PM2 daemonises by default and becomes the parent — boot integration must change owner, not just command
  - One daemon per user per `PM2_HOME`: the migration boundary is the home directory
  - Cluster mode is new capability, not translation: fork-mode parity comes first
- **Hands-on Lab**: On a provisioned legacy host, produce a supervision topology map listing every process, its true parent, its listening ports, and the mechanism that restarts it

### Module 2: Discovering the Running Fleet (Week 2)

- **Reading the host instead of the repository**
  - `ps` ancestry and `systemctl list-units --type=service` as the two authority sources
  - Listening sockets to PID correlation and what an unowned socket implies
  - Startup ordering evidence: `systemctl list-dependencies` versus actual observed boot order
- **The discovery register**
  - One row per process: name, command, cwd, user, ports, env source, log destination, restart mechanism, owner, criticality
  - Distinguishing long-running services from one-shot jobs that must not become supervised services
  - Finding the processes nobody documented: orphaned workers, debug builds, and forgotten cron callers
- **Configuration archaeology**
  - Where the real config lives: unit files, `/etc/supervisor/conf.d`, `.forever`, `nodemon.json`, shell wrappers, and inline `-e` environment flags
  - Environment variable provenance: systemd `Environment=`, `EnvironmentFile=`, `.env` files, shell profiles, and container entrypoints
  - Secrets found in the open during discovery and how to record them without copying them into the register
- **Baseline capture before touching anything**
  - Restart counts, uptimes, memory and CPU per process, and request rate per service
  - Log volume and format samples per service — the baseline you will diff against later
  - Capturing the baseline as a machine-readable artifact, not a wiki page
- **Hands-on Lab**: Build the discovery register and baseline artifact for a seven-process legacy host, then identify the three processes that would conflict at cutover

### Module 3: From systemd to PM2 (Week 3)

- **Translating the unit, not just the command**
  - `ExecStart` to `script` plus `args`, and why `ExecStartPre` has no direct PM2 equivalent
  - `Restart=always`, `RestartSec`, and `StartLimitBurst` mapped onto `autorestart`, `restart_delay`, `min_uptime`, and `max_restarts`
  - `Environment` and `EnvironmentFile` to `env` and `env_file`, including precedence between them
  - `WorkingDirectory`, `User`, `Group`, `LimitNOFILE`, and `KillSignal` to their ecosystem equivalents
- **Deciding what stays under systemd**
  - The one-PID-owner rule: a unit that starts PM2 supervises the daemon, not the applications
  - `pm2 startup` versus a hand-written unit that calls `pm2 resurrect` — the trade-offs at boot
  - Where socket activation, systemd timers, and journald integration should be kept rather than replaced
- **Boot semantics that silently break**
  - Daemon resurrection running as a different user with a different `PM2_HOME`
  - Boot-time environment differences: PATH from login shells, nvm shims missing under systemd
  - `After=` and `Wants=` dependencies that PM2 cannot express — moving them into application readiness
- **Signals, readiness, and shutdown**
  - `KillMode`, `TimeoutStopSec`, and `SendSIGKILL` versus `kill_timeout` and `listen_timeout`
  - Why `Type=notify` has no PM2 analogue and what `wait_ready` actually covers
  - Verifying that a graceful drain still runs when PM2, not systemd, sends the signal
- **Hands-on Lab**: Convert two systemd services to PM2 applications, keep one service under systemd for a legitimate reason, and document the boot-order trace for both paths

### Module 4: From supervisord, forever, and nodemon to PM2 (Week 4)

- **supervisord program translation**
  - `command`, `directory`, `user`, `environment` to `script`, `cwd`, `uid`, and `env`
  - `autostart`, `autorestart`, `startretries`, `startsecs` to `autorestart`, `max_restarts`, `min_uptime`, `restart_delay`
  - `numprocs` and `process_name` to `instances` and cluster mode — and why `%(process_num)` templating has no direct equivalent
  - `stdout_logfile` rotation settings that must not be lost when PM2 takes over logging
- **Retiring forever and nodemon**
  - `forever start --uid` to named PM2 applications; the port-hold problem when both run during cutover
  - nodemon watch loops to `--watch` with `ignore_watch`, and the production case for removing watch entirely
  - Removing the npm script that launched the wrapper, so nothing resurrects it after reboot
- **The informal supervisors**
  - `nohup node app.js &` and screen or tmux sessions: finding them, adopting them, and closing the gap
  - Shell `while true; do node app.js; done` loops that must be replaced rather than wrapped
  - Cron entries that duplicate a supervisor's job or restart what PM2 already owns
- **Parity checks for wrapper-to-supervisor moves**
  - Comparing restart behaviour under a deliberate crash and under a slow-start condition
  - Confirming the same environment reaches the process by comparing a runtime dump before and after
  - Verifying log line parity, including the wrapper's own prefix lines that operators grep for
- **Hands-on Lab**: Migrate a supervisord fleet and a forever-wrapped service to PM2, then crash each application and compare restart timelines against the pre-migration baseline

### Module 5: Ecosystem File Archaeology and Conversion (Week 5)

- **From imperative state to a declarative file**
  - Reconstructing `ecosystem.config.js` from `pm2 describe`, running processes, and the commands that started them
  - What PM2 does not preserve in the dump: `cwd` drift, relative script paths, and inherited environment
  - Choosing a committed config file over `pm2 dump` as the source of truth, and keeping `pm2 save` aligned with it
- **Naming and identity**
  - Application names as the migration contract: downstream scripts, dashboards, and log paths key off them
  - Renaming without orphaned entries, and the `pm2 delete` versus `pm2 restart` distinction during conversion
  - Namespaces and process files for grouping services by ownership or environment
- **Config schema details that bite on conversion**
  - `script` versus `args` splits for flags previously embedded in the command line
  - `instances`, `exec_mode`, and the decision to stay in fork mode during the first cutover
  - `watch`, `ignore_watch`, `max_memory_restart`, `exp_backoff_restart_delay`, and `cron_restart` set explicitly rather than inherited
- **Environment layering across environments**
  - The `env` block, `env_production`, `env_file`, and the precedence order between them
  - Making development, staging, and production files differ only in values, never in structure
  - Handling secrets: what goes in the committed file, what goes in `env_file`, and what stays in a system secret store
- **Hands-on Lab**: Convert a CLI-started multi-app fleet into a committed ecosystem file, then delete and resurrect the fleet from that file alone and prove every application came back identical

### Module 6: Runtime Modernization Under the Supervisor (Week 6)

- **Node version transitions**
  - Auditing supported Node versions per application and choosing a target rather than chasing latest
  - nvm and asdf shim paths versus an absolute `interpreter`, and why absolute paths survive reboot better
  - Running mixed Node versions across one ecosystem file with per-app interpreters
- **Module system changes**
  - CommonJS to ESM: `package.json` `"type": "module"`, changed entry-point semantics, and the flags that were needed before full support
  - `require` interop, dynamic import, and the wrapper scripts people used to bridge the gap
  - ESM and cluster mode interactions that only appear after the PM2 migration exposes them
- **Package manager and dependency modernization**
  - npm to pnpm or yarn: lockfile migration, hoisting differences, and native rebuild steps
  - Native modules (`node-gyp`, prebuilt binaries) and ABI mismatch failures that surface only on restart
  - Dev dependencies leaking into production installs, and what that changes about memory and startup time
- **Flag and runtime-option ownership**
  - `node_args` for heap size, `--enable-source-maps`, and experimental flags previously set in the unit file
  - V8 flags that conflict with `max_memory_restart`, and how to detect the interaction
  - Verifying the effective runtime configuration with a per-process dump rather than an assumption
- **Hands-on Lab**: Modernize one application across a Node major version and a package manager change under PM2, then prove the effective runtime, heap limit, and source-map behaviour match the intended target

### Module 7: PM2 Major-Version Upgrade Engineering (Week 7)

- **Why the supervisor itself needs a migration plan**
  - Daemon version skew: a v4 daemon managing a v5 CLI, or the reverse, and the confusing failures it produces
  - The `pm2 update` in-place path versus a clean stop, kill, and reinstall
  - Node version requirements per PM2 major release and the sequencing consequences
- **Deprecated and changed options across majors**
  - Config keys and CLI flags that were renamed, removed, or silently ignored between majors
  - Module API and `@pm2/io` compatibility, including agent-behaviour changes in newer releases
  - Keymetrics to PM2 Plus transitions and what that means for monitoring continuity
- **Upgrade rehearsal**
  - Cloning the fleet definition onto a non-production host and running the full upgrade there first
  - Restoring a real `pm2 dump` and proving resurrection across the version boundary
  - Writing the rollback: pinned global version, saved dump, and the exact sequence to return
- **Post-upgrade verification**
  - Comparing restart behaviour, log format, and metric endpoints against the pre-upgrade baseline
  - Detecting silent regressions: lost `max_memory_restart`, dropped `env` blocks, changed default `exec_mode`
  - Where to look when the daemon reports `online` but the application is unreachable
- **Hands-on Lab**: Perform a full PM2 major-version upgrade on a rehearsed fleet, execute the documented rollback, then upgrade again with the corrections the first attempt revealed

### Module 8: Cutover Without Downtime (Week 8)

- **Cutover strategies and when each applies**
  - Stop-start within a maintenance window: simplest, and honest about its cost
  - Dual-supervisor parallel run on a second port with traffic switching at the proxy
  - Blue-green by application name, with an atomic upstream switch and an instant reverse switch
  - Per-service sequencing so that a critical service cuts over last and alone
- **The port handoff problem**
  - Two supervisors cannot bind one port: the drain-then-rebind sequence and its unavoidable millisecond gap
  - Using a proxy in front to make the switch atomic, and the configuration that keeps it reversible
  - Socket handoff options where the runtime supports them, and their limits under a process manager
- **Traffic control during the window**
  - Draining the old process: reject new connections, finish in-flight requests, then stop
  - Readiness gates so the proxy only sends traffic to a PM2 application that is genuinely ready
  - Verifying from outside, not from `pm2 list`: real requests, real status codes, real latency
- **Rollback that has been tested**
  - The pre-cutover artifact set: dump, ecosystem file, unit files, environment, and the exact commands
  - Time-boxing the decision and defining the abort criteria before the window opens
  - Practising the rollback as a drill, because an untested rollback is a hope
- **Hands-on Lab**: Cut a multi-service host over to PM2 behind a proxy with zero failed requests, then execute a full rollback and cut over again without a second window

### Module 9: Stateful, Scheduled, and Queued Processes (Week 9)

- **Stateful workers during migration**
  - Long-lived consumers, in-flight jobs, and the drain deadline: what happens to work in progress at cutoff
  - Distributed locks so a parallel run does not double-consume from the same queue
  - Idempotency as the migration's safety net, and the cost of retrofitting it during the window
- **Scheduled jobs**
  - cron and systemd timers to `cron_restart` and external scheduling — and which jobs should not live in PM2 at all
  - Overlap windows: the double-fire risk when both the old crontab and PM2 run the same schedule
  - One-shot jobs, `autorestart: false`, and the crash-loop trap for tasks that are expected to exit
- **Queue consumers and backpressure**
  - Consumer groups, prefetch settings, and the visibility timeout that decides whether a migration loses work
  - Pausing consumption during the cutover instead of trying to hand off an active consumer
  - Verifying zero lost messages and zero duplicates with queue-level evidence rather than log inspection
- **Deployment and release behaviour after the move**
  - `pm2 reload` semantics for stateful processes: why a rolling reload is not always safe
  - `kill_timeout` tuned to the longest legitimate job, and the consequences of setting it too low
  - When a stateful service should be cut over with a full stop and a coordinated consumer pause instead
- **Hands-on Lab**: Migrate a queue consumer and two scheduled jobs to PM2 with a live queue, then prove zero message loss, zero duplicates, and no schedule overlap across the cutover

### Module 10: Logs, Disk, and Secrets Continuity (Week 10)

- **Log pipeline replacement**
  - journald, supervisord logfiles, and `forever` logs to PM2 log files: format, prefix, and rotation differences
  - pm2-logrotate configuration as a first-class migration step, not an afterthought
  - Preserving what operators grep for: timestamps, application prefixes, and structured fields
- **Disk pressure is a migration risk**
  - Duplicate writers during a parallel run doubling log volume on the same volume
  - Retention policy translation and the disk-space headroom required for the cutover window
  - What `pm2 flush` does and does not solve, and the audit trail it can destroy
- **Secrets continuity**
  - From systemd credentials and `EnvironmentFile` to `env_file`, with ownership and mode preserved
  - `.pm2` home directory permissions: the daemon reads the environment on behalf of every app
  - Rotating a secret after migration and proving every application picked it up
- **Observability continuity**
  - Re-pointing scrapers, tailers, and log-based alerts at the new paths before the old ones go quiet
  - Keeping process metrics comparable: same metric names, same labels, same aggregation
  - Alert coverage during transition — the window when nothing pages because nothing is wired
- **Hands-on Lab**: Migrate the logging and secrets pipeline for a running fleet, then prove that rotation, retention, and every existing alert still work without touching application code

### Module 11: Parity Verification and Decommissioning (Week 11)

- **The parity checklist**
  - PID ownership: exactly one supervisor restarts each process, verified by deliberate crash
  - Boot behaviour: a full reboot and a cold-start trace showing correct order and no duplicates
  - Resource limits: file descriptors, memory caps, and restart policies matching the baseline
  - Environment parity: a per-process runtime dump diffed against the pre-migration capture
- **Decommissioning the old supervisor safely**
  - Disabling, not deleting: masking systemd units and removing supervisord autostart before uninstalling
  - Removing crontab entries and npm scripts that would resurrect the old path after a reboot
  - The soak period: how long to keep the old configuration available, and what evidence ends it
- **Post-migration audit**
  - Comparing restart counts, uptimes, and error rates across a full week against the baseline
  - Reviewing the register for processes that were discovered but never migrated, and deciding honestly
  - Documenting the fleet as it now exists, including the parts deliberately left alone
- **When the right answer is to leave PM2**
  - Migrating PM2 to containers with `pm2-runtime`, and the supervisor overlap that creates
  - Migrating to Kubernetes or systemd directly: what PM2 gives up when it sits under an orchestrator
  - Choosing to stay on PM2 with a declarative ecosystem file and a documented upgrade path
- **Hands-on Lab**: Run the full parity checklist against a migrated host, reboot it cold, and execute the decommissioning sequence with evidence for each item

### Module 12: Capstone — The Single-Window Fleet Migration (Week 12)

- **Capstone scope**: migrate a provided multi-service legacy host — a mix of systemd units, supervisord programs, a nodemon dev leftover, a queue consumer, and two scheduled jobs — onto a declarative PM2 fleet inside one maintenance window
- **Required artifacts before the window**
  - The discovery register and baseline capture for every process
  - A committed ecosystem file with explicit `env`, restart, and resource settings per application
  - A written runbook with the cutover sequence, abort criteria, rollback steps, and named owners
- **Required evidence during the window**
  - A drain timeline per service proving zero failed external requests during cutover
  - Queue-level evidence for zero lost and zero duplicated work across the consumer migration
  - Proxy and application logs correlated into a single cutover timeline
- **Required evidence after the window**
  - The executed parity checklist plus a cold reboot trace
  - A decommissioning record for every old supervisor mechanism, with the proof it no longer starts anything
  - A rollback drill performed after the window to show the reverse path still works
- **Presentation**: defend the sequence, show the measurements, and explain every deviation from the runbook and why it was necessary

## Final Project

Learners migrate a real, previously supervised service fleet onto PM2 and prove the migration is complete. The deliverable is a migrated host plus the artifact set that justifies it: a discovery register covering every process and its true owner, a baseline capture including restart counts, resource usage, and log samples, a committed ecosystem file that is the single source of truth for the fleet, a runbook with a rehearsed cutover and a rehearsed rollback, and a parity report comparing the post-migration week against the baseline.

The migration must include at least one systemd-converted service, one supervisord or forever-converted service, one stateful queue consumer, and one scheduled job, because each of those carries a different failure mode — boot ownership, port handoff, in-flight work, and schedule overlap. The learner must also demonstrate a cold reboot that starts everything exactly once, and decommission the old supervision mechanisms with evidence that nothing resurrects them.

The final submission is the repository containing the ecosystem file and runbook, the register and baseline artifacts, the cutover timeline, the parity report, and a short written retrospective identifying what the runbook got wrong on the first attempt and how it was corrected.

## Assessment Criteria

- **Assignments**: Weekly labs are assessed on whether the migrated fleet actually runs under the intended supervisor (verified by deliberate crashes and reboots, not by `pm2 list` alone), on the quality of the evidence collected, and on the honesty of the register — a lab that reports a clean migration while an orphaned wrapper still holds a port fails regardless of how much documentation accompanies it. Lab 8's zero-failure cutover and Lab 9's zero-duplicate queue migration carry extra weight because they are the two measurements that separate a rehearsal from a real migration.
- **Final Project**: The capstone is validated against the artifact set (register, baseline, ecosystem file, runbook, parity report), the cutover evidence (a drain timeline with no failed external requests, queue-level proof of no lost or duplicated work), and the decommissioning record (every old mechanism proven inert after a cold reboot). A project that cannot demonstrate a rehearsed rollback, or whose parity report is not reproducible by the evaluator from the supplied artifacts, does not pass.

## References

- [PM2 official documentation](https://pm2.keymetrics.io/docs/usage/quick-start/) — process management, ecosystem files, cluster mode, and startup integration
- [PM2 ecosystem file reference](https://pm2.keymetrics.io/docs/usage/application-declaration/) — the full configuration schema and environment layering
- [PM2 startup and boot resurrection](https://pm2.keymetrics.io/docs/usage/startup/) — `pm2 startup`, `pm2 save`, and `pm2 resurrect` semantics
- [PM2 changelog and release notes](https://github.com/Unitech/pm2/releases) — major-version changes, deprecated options, and Node version requirements
- [PM2 runtime for containers](https://pm2.keymetrics.io/docs/usage/docker-pm2-nodejs/) — `pm2-runtime` and its supervision overlap with container orchestrators
- [systemd service unit reference](https://www.freedesktop.org/software/systemd/man/systemd.service.html) — `ExecStart`, `Restart`, `KillMode`, and `TimeoutStopSec` translation targets
- [systemd.exec environment and credentials](https://www.freedesktop.org/software/systemd/man/systemd.exec.html) — `Environment`, `EnvironmentFile`, and `LoadCredential`
- [Supervisor configuration reference](https://supervisord.org/configuration.html) — program blocks, `autorestart`, `numprocs`, and log rotation settings
- [Node.js ESM documentation](https://nodejs.org/api/esm.html) — module resolution, interop, and entry-point behaviour during runtime upgrades
- [pm2-logrotate](https://github.com/keymetrics/pm2-logrotate) — rotation configuration and retention during and after migration
- [@pm2/io documentation](https://github.com/keymetrics/pm2-io-apm) — custom metrics and their compatibility across PM2 majors
