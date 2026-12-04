---
title: "GitHub Actions Container Jobs and Service Containers Cheat Sheet"
description: "Quick reference for running workflow steps inside Docker containers, wiring service containers such as PostgreSQL and Redis, health checks, registry credentials, and debugging containerized jobs."
category: "devops"
technology: "github-actions"
difficulty: "advanced"
type: "cheatsheet"
locale: "en"
---

# GitHub Actions Container Jobs and Service Containers Cheat Sheet

## Quick Reference Table

| Action | Command / Code | Description |
|--------|----------------|-------------|
| Run every step inside a container | `jobs.<id>.container.image: node:22-bookworm` | The whole job executes in this image instead of directly on the runner |
| Pass environment into the job container | `container.env: { NODE_ENV: test }` | Values are visible to every step inside the container |
| Mount a host directory | `container.volumes: ["/opt/cache:/cache"]` | Source must be an absolute path or a named volume |
| Give the job a Docker CLI | `container.volumes: ["/var/run/docker.sock:/var/run/docker.sock"]` | Image must already contain the docker binary |
| Authenticate a private image | `container.credentials.username` + `password: ${{ secrets.REGISTRY_TOKEN }}` | Username and token, not an interactive login |
| Add a sidecar database | `services.postgres.image: postgres:16` | Started before the first step, stopped after the last |
| Publish a service port to the runner | `services.postgres.ports: ["5432:5432"]` | Only needed when steps run on the runner itself |
| Reach a service from a container job | `postgres:5432` | Service label becomes the hostname on the job network |
| Reach a service from a runner job | `localhost:5432` | Uses the published host port from `ports` |
| Wait until a service is ready | `services.postgres.options: --health-cmd "pg_isready -U postgres"` | Without a health check the runner only waits for the process to start |
| Seed service credentials | `services.postgres.env.POSTGRES_PASSWORD` | Container env, not job env |
| Pin an image immutably | `image: postgres@sha256:<digest>` | Tags move; digests do not |
| Set runner platform | `runs-on: ubuntu-latest` | Container jobs are Linux-only |
| Reject unsupported Docker flags | `container.options` | `--network` and `--entrypoint` are ignored or rejected |
| Inspect a failing job | `gh run view <run-id> --log-failed` | Shows the step output that broke the container |

## Common Commands

### Validate Container Job Syntax

```bash
# actionlint catches invalid container and service keys before you push
actionlint .github/workflows/ci.yml

# Dry-run the YAML parse without executing anything
python3 -c 'import yaml,sys; yaml.safe_load(open(sys.argv[1]))' .github/workflows/ci.yml
```

### Reproduce a Service Locally

```bash
# Mirror the workflow service container on your laptop
docker run --rm -d --name pg-test \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=app_test \
  -p 5432:5432 \
  --health-cmd "pg_isready -U postgres" \
  --health-interval 10s \
  --health-retries 5 \
  postgres:16

# Confirm it reports healthy before connecting
docker inspect --format '{{.State.Health.Status}}' pg-test
```

### Inspect Containerized Runs from the CLI

```bash
# List recent runs for one workflow
gh run list --workflow ci.yml --limit 10

# Print only the failed step logs
gh run view <run-id> --log-failed

# Follow a run live, including service container startup output
gh run watch <run-id>

# Download the full log archive when the web UI truncates output
gh run download <run-id> --name logs
```

### Query the Runner Docker Daemon

```bash
# Inside a step running on ubuntu-latest, list containers the job created
docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}'

# Read logs from a service container by its generated name
docker logs "$(docker ps --filter label=com.github.actions.service -q | head -n1)" 2>&1 | tail -n 50
```

### Clean Up Before a Self-Hosted Run

```bash
# Self-hosted runners accumulate stopped containers and dangling layers
docker container prune -f
docker image prune -f --filter "until=24h"

# Verify disk headroom, since a full disk fails the job before any step runs
df -h /var/lib/docker
```

## Code Snippets

### Job Container with Pinned Image and Environment

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    container:
      image: node:22-bookworm
      env:
        NODE_ENV: test
        CI: "true"
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm test
```

### Service Containers for Integration Tests

```yaml
jobs:
  integration:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_USER: app
          POSTGRES_PASSWORD: postgres
          POSTGRES_DB: app_test
        ports:
          - 5432:5432
        options: >-
          --health-cmd "pg_isready -U app"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
      redis:
        image: redis:7-alpine
        ports:
          - 6379:6379
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s
          --health-retries 5
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run test:integration
        env:
          DATABASE_URL: postgres://app:postgres@localhost:5432/app_test
          REDIS_URL: redis://localhost:6379
```

### Service Containers Reached From a Container Job

```yaml
jobs:
  integration:
    runs-on: ubuntu-latest
    container:
      image: node:22-bookworm
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_PASSWORD: postgres
        # No ports mapping: the container job shares the service network
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run test:integration
        env:
          # The service label is the hostname inside the job network
          DATABASE_URL: postgres://postgres:postgres@postgres:5432/postgres
```

### Health Checks That Actually Gate the Job

```yaml
services:
  mysql:
    image: mysql:8.4
    env:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: app_test
    ports:
      - 3306:3306
    options: >-
      --health-cmd "mysqladmin ping -h 127.0.0.1 -uroot -proot"
      --health-interval 10s
      --health-timeout 5s
      --health-retries 10
      --health-start-period 30s
```

### Private Registry Credentials

```yaml
container:
  image: ghcr.io/acme/ci-base:1.8.2
  credentials:
    username: ${{ github.actor }}
    password: ${{ secrets.GITHUB_TOKEN }}
services:
  registry-cache:
    image: ghcr.io/acme/redis-cache:7.2
    credentials:
      username: ${{ github.actor }}
      password: ${{ secrets.GITHUB_TOKEN }}
```

### Docker CLI Inside the Job Container

```yaml
jobs:
  image-test:
    runs-on: ubuntu-latest
    container:
      image: docker:27-cli
      volumes:
        - /var/run/docker.sock:/var/run/docker.sock
    steps:
      - run: docker version
      - run: docker build -t app:ci .
      - run: docker run --rm app:ci npm run smoke
```

### Matrix Across Database Versions

```yaml
jobs:
  compat:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        pg: ["14", "15", "16", "17"]
    services:
      postgres:
        image: postgres:${{ matrix.pg }}
        env:
          POSTGRES_PASSWORD: postgres
        ports:
          - 5432:5432
        options: >-
          --health-cmd "pg_isready -U postgres"
          --health-retries 5
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run test:integration
        env:
          DATABASE_URL: postgres://postgres:postgres@localhost:5432/postgres
```

### Diagnosing a Service That Never Becomes Healthy

```text
Symptom                          Likely cause
-------------------------------- -------------------------------- ------------------------------
Job hangs, then fails at startup  No health check defined         Add --health-cmd and --health-retries
"connection refused" in step      Service still initializing      Health check or a wait-for script
"could not translate host name"   Container job using localhost   Use the service label as hostname
Image pull 401/403                Missing registry credentials    Add credentials.username/password
"git: command not found"          Container image lacks git       Install git in the image
"node: not found" running action  Image lacks Node runtime        Use a slim/full variant image
Cache step fails with zstd        Alpine image lacks zstd         Install zstd or switch base image
```

### Operational Rules of Thumb

- Container jobs and service containers both need a Linux runner with a working Docker daemon. Windows and macOS runners do not support container jobs, so a matrix that mixes `ubuntu-latest` with `windows-latest` must keep the container block conditional.
- The hostname you use changes with the job shape. Runner-level steps reach services at `localhost:<published-port>`. Steps inside a job container reach them at the service label on port `5432`, not `localhost`, because `localhost` is the job container itself. This single difference causes most "works locally, fails in CI" reports.
- Without a health check the runner starts the service, sees a running process, and immediately runs your first step. Databases take several seconds to accept connections, so configure `--health-cmd` with retries or add an explicit wait loop.
- Publish ports only when you need them. `ports` bindings are ignored for container-to-service traffic and add host-level contention when many matrix jobs run on the same runner.
- Pin service images to an exact patch or digest. `postgres:16` silently upgrades mid-week and can break an otherwise green pipeline; `postgres@sha256:...` cannot.
- `container.options` is not a full `docker run`. `--network` and `--entrypoint` are not supported, and every job already receives its own isolated network, so do not try to attach services to a network manually.
- Third-party JavaScript actions execute inside the job container and need a Node runtime plus a glibc-based image. Alpine and distroless base images are the usual cause of "node: not found" failures mid-pipeline.
- Mounting `/var/run/docker.sock` grants the job root-equivalent control of the runner. Never do it on self-hosted runners that execute untrusted pull requests, and prefer a dedicated ephemeral runner group for image builds.

### Failure Modes to Check First

- `actions/checkout` fails immediately when the container image has no `git` binary. Install git in the image or use a `-bookworm` / `-slim` variant that ships it.
- Job containers run as root by default, so files written during the build are root-owned on the mounted workspace and later steps on the runner may fail to clean them up.
- A service with a `--health-cmd` that references a user or database that does not exist never becomes healthy and stalls the job until timeout. Verify the health command against the same env vars you pass to the service.
- `services` blocks are per job. A matrix job gets its own isolated set of containers per combination, so a fixed host port such as `5432` is safe only because each matrix leg runs on a separate runner.
