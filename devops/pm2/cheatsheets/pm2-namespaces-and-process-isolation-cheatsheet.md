---
title: "PM2 Namespaces and Process Isolation Cheatsheet"
description: "A quick reference for grouping PM2 applications with namespaces, targeting a whole group from the CLI, and isolating tenant fleets across separate PM2_HOME daemons."
category: "devops"
technology: "pm2"
difficulty: "intermediate"
type: "cheatsheet"
locale: "en"
---

# PM2 Namespaces and Process Isolation Cheatsheet

## Quick Reference Table

| Action | Command / Code | Description |
|--------|----------------|-------------|
| Start an app inside a namespace | `pm2 start api.js --namespace backend` | `--namespace <ns>` assigns the process to a group; without the flag the app lands in `default` |
| Declare a namespace in the ecosystem file | `namespace: "backend"` | Same field name as the CLI flag, applied per app entry |
| Act on every app in a namespace | `pm2 restart backend` | `stop`, `restart`, `reload`, `delete`, `logs`, and `trigger` all accept a namespace as the target |
| Stop a whole group | `pm2 stop backend` | Processes stay in the list with status `stopped` |
| Remove a whole group | `pm2 delete backend` | Stops and deletes every process that carries the namespace |
| Stream logs for a group | `pm2 logs backend` | Streams stdout and stderr from every app in the namespace |
| Show the namespace column | `pm2 list` | Rendered in wide terminals and hidden in compact mode |
| Group rows by namespace | `pm2 list --sort namespace:asc` | `pm2 list` has no namespace filter; sorting is the closest built-in view |
| Read namespaces as JSON | `pm2 jlist` | Every entry carries `pm2_env.namespace` for external filtering |
| Inspect one app | `pm2 describe api` | `describe` resolves by name or id, never by namespace |
| Reset restart counters | `pm2 reset api` | `reset` accepts `<name/id/all>` only, so loop over names for a group |
| Scale a clustered app | `pm2 scale api 4` | `scale` also resolves by app name only |
| Isolate a fleet in its own daemon | `PM2_HOME=/srv/acme/.pm2 pm2 start app.js` | Each `PM2_HOME` is a separate daemon with its own sockets, dump, logs, and startup unit |
| Persist the process list for reboot | `pm2 save` | The dump covers every namespace managed by that daemon |
| Kill a daemon | `pm2 kill` | Stops every process in every namespace of that `PM2_HOME` |

## Common Commands

### Starting Applications in a Namespace

```bash
# Assign each tier to its own namespace at start time
pm2 start api.js --namespace backend --name api
pm2 start worker.js --namespace backend --name queue-worker
pm2 start web.js --namespace frontend --name web

# No flag means the implicit "default" namespace
pm2 start nightly-report.js --name nightly-report

# Confirm the assignment (the namespace column needs a wide terminal)
pm2 list
```

A namespace is stored on the process when it is started, so changing it later means deleting the app and starting it again with the new value. Plan namespaces before the first start so the process list stays consistent.

### Targeting a Namespace from the CLI

```bash
# Every command whose target is <name|id|namespace> accepts the group name
pm2 restart backend
pm2 reload backend
pm2 stop backend
pm2 delete backend
pm2 logs backend
pm2 trigger backend <action>

# Name-only commands need a loop over the group's app names
for app in $(pm2 jlist | jq -r '.[] | select(.pm2_env.namespace == "backend") | .name'); do
  pm2 reset "$app"
done
```

`pm2 reload <namespace>` performs a zero-downtime reload for cluster-mode apps in the group and a plain restart for fork-mode apps. There is no `--namespace` flag on the other commands — the namespace simply occupies the same argument slot as an app name.

### Listing and Filtering by Namespace

```bash
# Keep namespace groups adjacent in the table
pm2 list --sort namespace:asc

# pm2 list has no namespace filter, so filter the JSON instead
pm2 jlist | jq -r '.[] | select(.pm2_env.namespace == "backend") | "\(.pm_id)\t\(.name)\t\(.pm2_env.status)"'

# Count processes per namespace
pm2 jlist | jq -r '.[] | .pm2_env.namespace' | sort | uniq -c

# Namespaces that currently own at least one errored process
pm2 jlist | jq -r '.[] | select(.pm2_env.status == "errored") | .pm2_env.namespace' | sort -u
```

The JSON form is stable enough for scripts: `pm2_env.namespace` holds the group label, `pm2_env.status` the runtime state, and `pm_id` the numeric id you can pass back to any command.

### Streaming Logs for a Namespace

```bash
# Stream every process in the namespace at once
pm2 logs backend

# Errors only, with timestamps
pm2 logs backend --err --timestamp

# JSON lines for a log shipper
pm2 logs backend --json
```

Namespace scoping applies to the stream, not to the files on disk. Default log paths remain `~/.pm2/logs/<app name>-out.log` and `<app name>-error.log`, so tailing files still requires app names. The `--nostream` file-tail mode also resolves per app name; use the streaming form when you want to target a namespace.

### Dissolving a Namespace

```bash
# Stop the group but keep the definitions in the process list
pm2 stop backend

# Remove every process in the group
pm2 delete backend

# Confirm nothing still claims the namespace
pm2 jlist | jq -r '.[] | select(.pm2_env.namespace == "backend") | .name'
```

Deleting a namespace deletes its processes; it does not create an empty namespace record, and the label disappears from `pm2 list` once the last app is gone.

### Running Separate Daemons per Tenant

```bash
# Each PM2_HOME is its own daemon: own socket, own dump.pm2, own logs
PM2_HOME=/srv/acme/.pm2 pm2 start /srv/acme/app.js --name acme-api
PM2_HOME=/srv/globex/.pm2 pm2 start /srv/globex/app.js --name globex-api

# A PM2 command only sees the daemon that matches its PM2_HOME
PM2_HOME=/srv/acme/.pm2 pm2 list
PM2_HOME=/srv/globex/.pm2 pm2 list

# Persist and boot each daemon independently
PM2_HOME=/srv/acme/.pm2 pm2 save
PM2_HOME=/srv/acme/.pm2 pm2 startup systemd
```

Run `pm2 startup` from a shell where `PM2_HOME` is already exported: the command captures the current environment into the generated unit, and that captured path is what makes the boot-time resurrect target the right daemon. A daemon started without the variable defaults to `$HOME/.pm2`.

### Choosing Between a Namespace and a Separate Daemon

```text
| Concern              | Namespace grouping          | Separate PM2_HOME            |
|----------------------|-----------------------------|------------------------------|
| Daemon               | shared                      | one per home                 |
| dump.pm2 and save    | shared, covers all groups   | per home                     |
| pm2 kill             | kills every namespace       | kills only that daemon       |
| Log files on disk    | shared ~/.pm2/logs          | per home                     |
| Boot startup unit    | shared                      | one unit per home            |
| Signal and IPC path  | shared                      | isolated per home            |
| CLI targeting        | pm2 restart <namespace>     | separate env per command     |
| Startup cost         | none                        | one more daemon process      |
```

Namespaces are a CLI grouping convenience inside one daemon. Use them when the same operator and the same deploy pipeline own every app. Reach for a separate `PM2_HOME` when you need real isolation — different users, different release cadence, or a blast radius that must not include other tenants.

### Naming Rules That Keep Groups Unambiguous

- Keep app names unique across the entire daemon. Default log files and pid files are keyed on the app name, so two `api` apps in different namespaces collide in `~/.pm2/logs`.
- Never reuse an app name as a namespace name. `pm2 restart backend` cannot express whether you meant the app or the group.
- Prefer lowercase, role-based namespace names (`backend`, `frontend`, `ops`, `billing`) so the `pm2 list` column reads as a grouping rather than a second naming scheme.
- Assign every production app an explicit namespace. `default` collects everything unlabelled, which makes a stray `pm2 restart default` far too broad.
- Treat a namespace as a deployment unit: one namespace per tier or per tenant means one reload command per release.

## Code Snippets

### Ecosystem File with Namespaces per Tier

```javascript
module.exports = {
  apps: [
    {
      name: 'api',
      script: './dist/api.js',
      namespace: 'backend',
      instances: 'max',
      exec_mode: 'cluster',
      env: { NODE_ENV: 'production' }
    },
    {
      name: 'queue-worker',
      script: './dist/worker.js',
      namespace: 'backend',
      instances: 2,
      exec_mode: 'fork'
    },
    {
      name: 'web',
      script: './node_modules/next/dist/bin/next',
      args: 'start',
      namespace: 'frontend',
      instances: 1,
      exec_mode: 'fork'
    },
    {
      name: 'report-scheduler',
      script: './dist/scheduler.js',
      namespace: 'ops',
      cron_restart: '0 3 * * *',
      autorestart: false
    }
  ]
};
```

```bash
# Apply the whole file, then operate one tier at a time
pm2 startOrReload ecosystem.config.js --update-env
pm2 reload backend
pm2 logs ops --lines 100
```

### Ecosystem Factory for Multiple Tenants

```javascript
// build-ecosystem.js — one namespace per tenant, names prefixed for log isolation
const tenants = ['acme', 'globex', 'initech'];

module.exports = {
  apps: tenants.flatMap((tenant) => [
    {
      name: `${tenant}-api`,
      script: './dist/api.js',
      namespace: tenant,
      instances: 2,
      exec_mode: 'cluster',
      env: { TENANT: tenant }
    },
    {
      name: `${tenant}-worker`,
      script: './dist/worker.js',
      namespace: tenant,
      instances: 1,
      exec_mode: 'fork',
      env: { TENANT: tenant }
    }
  ])
};
```

```bash
# Regenerate the file on every deploy, then roll one tenant only
node build-ecosystem.js > ecosystem.config.js
pm2 startOrReload ecosystem.config.js --update-env
pm2 reload acme
```

### Explicit Log Paths per Namespace

```javascript
// Default log paths ignore the namespace, so point them at a per-group folder
const baseLog = (ns, name) => `/var/log/pm2/${ns}/${name}`;

module.exports = {
  apps: [
    {
      name: 'acme-api',
      namespace: 'acme',
      script: './dist/api.js',
      out_file: `${baseLog('acme', 'api')}-out.log`,
      error_file: `${baseLog('acme', 'api')}-error.log`,
      merge_logs: true,
      time: true
    }
  ]
};
```

### Single-Namespace Deploy Script

```bash
#!/usr/bin/env bash
# deploy-namespace.sh — reload one namespace and confirm it came back online
set -euo pipefail

NS="${1:?usage: deploy-namespace.sh <namespace>}"

# Refuse to act on a namespace that owns nothing
count=$(pm2 jlist | jq --arg ns "$NS" '[.[] | select(.pm2_env.namespace == $ns)] | length')
if [ "$count" -eq 0 ]; then
  echo "namespace '$NS' has no processes" >&2
  exit 1
fi

# Cluster apps reload without dropping connections; fork apps restart in place
pm2 reload "$NS"

# Fail the deploy if anything in the group is not online afterwards
pm2 jlist | jq -e --arg ns "$NS" \
  '[.[] | select(.pm2_env.namespace == $ns and .pm2_env.status != "online")] | length == 0' > /dev/null
echo "namespace '$NS' reloaded ($count processes)"
```

### jq Recipes for Namespace Inventory

```bash
# Namespace, name, status, restart count as a tab-separated table
pm2 jlist | jq -r '.[] | [.pm2_env.namespace, .name, .pm2_env.status, .pm2_env.restart_time] | @tsv'

# Sum restart counts per namespace to spot a flapping group
pm2 jlist | jq -r '.[] | [.pm2_env.namespace, .pm2_env.restart_time] | @tsv' \
  | awk '{ sum[$1] += $2 } END { for (ns in sum) print ns, sum[ns] }'

# Process ids in one namespace, ready for a targeted loop
pm2 jlist | jq -r '.[] | select(.pm2_env.namespace == "ops") | .pm_id'
```

### systemd Unit per PM2_HOME

```ini
[Unit]
Description=PM2 daemon for tenant acme
After=network.target

[Service]
Type=forking
User=acme
Environment=PM2_HOME=/srv/acme/.pm2
Environment=PATH=/usr/local/bin:/usr/bin:/bin
ExecStart=/usr/local/bin/pm2 resurrect
ExecReload=/usr/local/bin/pm2 reload all
ExecStop=/usr/local/bin/pm2 kill
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

`pm2 startup systemd` writes a unit of this shape for you; the line that matters on a multi-tenant host is `Environment=PM2_HOME=...`. Check it with `systemctl cat pm2-acme` after generation, because a unit missing that variable will resurrect the wrong daemon's saved list at boot.

### Tenant Daemon Wrapper Script

```bash
#!/usr/bin/env bash
# tenant-pm2.sh — run any PM2 command against one tenant's private daemon
set -euo pipefail

tenant="${1:?usage: tenant-pm2.sh <tenant> <pm2 args...>}"
shift

export PM2_HOME="/srv/${tenant}/.pm2"
if [ ! -d "$PM2_HOME" ]; then
  echo "no PM2_HOME for tenant '$tenant' at $PM2_HOME" >&2
  exit 1
fi

exec pm2 "$@"
```

```bash
# Every command now targets the tenant's own daemon
./tenant-pm2.sh acme list
./tenant-pm2.sh acme reload acme-api
./tenant-pm2.sh acme save
```

### Namespace Health Gate in CI

```bash
# Fail a pipeline when any process in the target namespace is not online
NS="backend"
pm2 jlist > /tmp/pm2-state.json
jq -e --arg ns "$NS" \
  '[.[] | select(.pm2_env.namespace == $ns)] | length > 0' /tmp/pm2-state.json > /dev/null

jq -e --arg ns "$NS" \
  '[.[] | select(.pm2_env.namespace == $ns and .pm2_env.status == "online")] | length
   == ([.[] | select(.pm2_env.namespace == $ns)] | length)' /tmp/pm2-state.json > /dev/null

echo "namespace $NS is fully online"
```
