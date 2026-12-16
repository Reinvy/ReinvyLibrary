---
title: "Reproducible Development Environments with Docker and Dev Containers"
description: "Turn a repository into its own development environment: author devcontainer.json with an image, Dockerfile, or Compose stack, add features and lifecycle hooks, persist caches without polluting the workspace, and verify the environment in CI."
category: "devops"
technology: "docker"
difficulty: "intermediate"
type: "tutorial"
locale: "en"
---

# Reproducible Development Environments with Docker and Dev Containers

## Summary

This tutorial shows how to make a repository responsible for its own development environment using Docker and the Development Containers specification. You will write a `devcontainer.json` that can stay image-based, grow a custom Dockerfile, or attach to a multi-service Compose stack, add tooling through container features, run idempotent lifecycle commands, and keep package caches fast with named volumes. You will finish with a `devcontainer` CLI workflow, a GitHub Codespaces path, and a CI job that builds the environment and runs a smoke test inside it.

## Target Audience

- Application developers who are tired of "works on my machine" onboarding and want a checkout to open into a working toolchain.
- Platform and developer-experience engineers standardizing local environments across teams and operating systems.
- Intermediate developers who already run containers and want a practical, opinionated guide to the Development Containers specification.

## Prerequisites

- Docker Engine 24+ or Docker Desktop, with the daemon reachable from your shell (`docker info` succeeds).
- A Git repository containing a small Node.js or TypeScript project, or samples you are comfortable adapting.
- Visual Studio Code with the Dev Containers extension, or the standalone CLI installed with `npm install -g @devcontainers/cli` (Node.js 20+).
- Basic familiarity with Dockerfiles, named volumes, bind mounts, and Docker Compose service definitions.
- Optional: a GitHub account with Codespaces access to try the hosted variant.

## Learning Objectives

By the end of this tutorial, you will be able to:

- Explain what a dev container is — and how it differs from a production image and from a Compose file that only runs services.
- Write a valid `devcontainer.json` using an image, a Dockerfile build, and a Compose-based setup.
- Add tools with curated features instead of maintaining a large hand-written Dockerfile.
- Use lifecycle hooks correctly, keeping them idempotent and fast on every container start.
- Keep `node_modules` and build caches out of slow bind mounts with named volumes.
- Run the environment headlessly with the `devcontainer` CLI and prove it works in GitHub Actions.
- Apply a clear security boundary around host sockets, lifecycle commands, and third-party features.

## Context and Motivation

A new teammate clones the repository and spends the first day installing the "right" Node version, a database client, a formatter, a CLI that the README forgot, and a global package that clashed with another project. Everything works on the laptop of whoever set up the project last year, and nothing works the same way on a Windows machine, in CI, or in the hosted preview environment. The usual fix — a long installation document — goes stale the day it is written.

A dev container takes a different approach: the repository declares its development environment as code. When you open the repository, an editor or CLI starts a Docker container from that declaration, mounts your workspace into it, installs the declared editor extensions, and gives you a terminal inside the container. The environment becomes reviewable in a pull request, reproducible on every laptop, and shared by editors, Codespaces, and a read-only CI smoke test.

## Core Content

### What a dev container actually is

A dev container is a Docker container whose job is to host a developer's workspace and tools. It is defined by `.devcontainer/devcontainer.json` and can reference a ready-made image, build from a Dockerfile, or join a set of Compose services. The container is not a production artifact: it usually carries compilers, linters, package managers, and debuggers that production must not ship.

Three moving parts make the experience work:

- **The container** provides the filesystem, user, and toolchain. The workspace is bind-mounted from your host so code edits survive container rebuilds.
- **The editor client** (VS Code, a JetBrains IDE, or a web client such as GitHub Codespaces) connects to a server process running inside the container and installs extensions there instead of on the host.
- **The specification** defines the `devcontainer.json` properties, variables, and lifecycle ordering so different tools behave consistently.

### Anatomy of devcontainer.json

The file lives in `.devcontainer/devcontainer.json`. The most-used properties fall into four groups.

**Environment source**

- `image` — a prebuilt base image, typically in a personal or team registry or from Microsoft's devcontainers namespace.
- `build.dockerfile` and `build.context` — build locally from a Dockerfile inside the repository.
- `dockerComposeFile`, `service`, `runServices`, and `workspaceFolder` — join an existing Compose stack and pick which service is the dev host.
- `features` — OCI-packaged tool installers layered on top of the chosen base image.

**Identity and mounts**

- `remoteUser` and `containerUser` — the user your terminal and lifecycle commands run as.
- `workspaceFolder` — where the repository appears inside the container.
- `mounts` — extra volumes, including named volumes for caches and sockets.
- `updateRemoteUserUID` — align the container user's UID with your host user on Linux so bind-mounted files stay writable.

**Tooling and ports**

- `customizations.vscode.extensions` and `customizations.vscode.settings` — extensions and settings installed in the container, not on your host.
- `forwardPorts` and `portsAttributes` — ports the client forwards from the container to your browser, with labels and auto-forward behaviour.
- `remoteEnv` and `containerEnv` — environment variables for the server or for the whole container.

**Lifecycle**

- `initializeCommand` — runs on the host before the container exists.
- `onCreateCommand`, `updateContentCommand`, and `postCreateCommand` — creation-time work; the last runs once after the container is created.
- `postStartCommand` — runs every time the container starts.
- `postAttachCommand` — runs when a tool attaches to the container.

### Choosing an image, a Dockerfile, or Compose

Start with the lightest option that fits. A team that only needs Node.js can use an official dev container base image and features, with no Dockerfile at all. When the project needs system packages that no feature provides, switch to a Dockerfile that inherits from the same dev container base image and installs them.

Choose Compose only when the developer needs sibling services to run alongside the workspace, such as a database, cache, queue, or mock API. In that mode the dev container is one service in the stack; the others start automatically when `runServices` includes them. The Compose file must keep the dev service alive with a long-running command such as `sleep infinity`, and must mount the repository into `workspaceFolder`.

### Features instead of hand-written Dockerfiles

Features are OCI artifacts published from registries such as `ghcr.io/devcontainers/features`. A feature knows how to install the GitHub CLI, Node.js, Python, Docker-in-Docker, AWS CLI, and dozens of other tools on top of a supported base image. Adding one is a JSON entry and a version tag; the implementation is shared and maintained elsewhere.

Two rules keep features safe and reproducible. Pin the major version and, for critical environments, the exact digest instead of relying on an unversioned reference. Second, prefer official namespaces and review any third-party feature before use — a feature is executable code that runs during the image build.

### Lifecycle hooks and idempotency

Lifecycle commands are the difference between a container that starts cleanly and one that fails half the time. Treat them as three categories:

1. **One-time project setup** belongs in `postCreateCommand`: install dependencies, generate code, copy an example environment file when none exists.
2. **Per-start work** belongs in `postStartCommand`: apply a quick migration, regenerate a local certificate, ensure a local tunnel is up. This command runs every time, so it must tolerate being run twice in a row.
3. **Host-side preparation** belongs in `initializeCommand`, which runs on your machine before Docker starts. Keep it free of destructive actions and secrets; it executes on the host, not in the container.

Keep `postCreateCommand` fast and non-interactive. It runs as `remoteUser` inside the workspace folder, and a non-zero exit aborts environment creation in most clients, so write scripts with `set -euo pipefail` and avoid prompts.

### Persistence: caches, node_modules, and bind mounts

Bind mounts synchronize the repository from the host, which is ideal for source files and slow for directories full of thousands of small files. Installing dependencies inside a bind-mounted `node_modules` also creates ownership problems between the host user and the container user.

The standard fix is a named volume mounted over the dependency directory. Docker initializes an empty named volume from the image's contents at that path, and afterwards both the host and the container avoid sync overhead. Put package manager caches in named volumes as well. On Docker Desktop for macOS and Windows, file sync through bind mounts is the single biggest source of slow `npm install` or `composer install` runs, so moving `node_modules` to a volume is often the first optimization to make.

### Users, permissions, and UID mapping

Modern dev container base images ship a non-root user named `node` or `vscode` with UID 1000. Set `remoteUser` to that user so tools do not write root-owned files into your workspace. On Linux, the default `updateRemoteUserUID: true` recreates the user inside the container with your host UID, which prevents permission errors on bind-mounted files. On macOS and Windows the host UID mapping behaves differently because Docker Desktop mediates the filesystem, so do not hardcode UID 1000 expectations in scripts.

### Ports, forwarding, and services

`forwardPorts` tells the client which container ports to expose on the host. Declaring `portsAttributes` with a label and `onAutoForward` setting makes the experience predictable for teammates: an app on 3000 gets a name, a database port can be set to notify rather than open automatically, and a debug port can be set to ignore. A service that listens on `127.0.0.1` inside the container cannot be reached through forwarding; bind it to `0.0.0.0` in the container or use client-side forwarding for that port.

When the stack is Compose-based, other containers are reachable by service name over the Compose network. From the dev container, the database is `db:5432`, not `localhost:5432`. From your host browser, the forwarded port is `localhost:3000`; the same port number can mean different things depending on where the client runs.

### Dev Containers CLI and GitHub Codespaces

The `devcontainer` CLI exposes the same specification without an editor:

- `devcontainer up --workspace-folder .` builds and starts the environment.
- `devcontainer exec --workspace-folder . bash` enters a shell.
- `devcontainer build --workspace-folder . --image-name registry.example.com/app-dev:1.4.0` produces a reusable image.
- `devcontainer read-configuration --workspace-folder .` prints the resolved configuration, which is valuable when debugging variable substitution.

GitHub Codespaces reads the same `.devcontainer` directory. A repository with a dev container can be opened in a browser, and Codespaces can prebuild the environment before a developer asks for it. Prebuilds run the creation lifecycle during image build, which is another reason `postCreateCommand` must be deterministic. Codespaces-specific settings such as machine size hints live under `hostRequirements`, while secrets belong in Codespaces or repository secrets rather than in the image.

### Security boundaries to respect

Three boundaries matter when a repository carries executable environment code.

- **`initializeCommand` runs on your host.** Opening an untrusted repository in a dev container can therefore execute host commands before any container isolation exists. Review the file before trusting a repository, and keep secrets out of this hook.
- **Mounted Docker sockets are root-equivalent.** Features such as `docker-outside-of-docker` mount `/var/run/docker.sock`; a process in the container can control the host daemon. Only use it in repositories you trust, and prefer `docker-in-docker` or a dedicated builder when isolation matters.
- **No secrets in image layers.** Anything copied into an image is recoverable. Pass tokens through environment variables, Codespaces secrets, or `remoteEnv` references to host variables at runtime.

### Testing the environment in CI

An environment that only works on one developer's laptop is a liability. Add a CI job that runs on changes to `.devcontainer` and proves three things: the image builds from scratch, the lifecycle scripts succeed, and a smoke command passes inside the container. Because the CLI is a normal npm package and GitHub-hosted runners include Docker, the job needs no special infrastructure. Cache Docker layers between runs if build time becomes noticeable.

### Troubleshooting checklist

- **Daemon unreachable**: verify Docker is running and that your user can access the socket.
- **Permission denied writing files**: check `remoteUser` and, on Linux, whether UID mapping is active.
- **Slow installs**: move heavy directories to named volumes; do not mount the host's `node_modules`.
- **Port unreachable**: confirm the service binds `0.0.0.0` and that the port is listed in `forwardPorts`.
- **Extensions missing**: they install on attach; check the container logs and the `customizations` block.
- **Feature updates changed behaviour**: pin versions or digests of features and base images.

## Code Examples

### Minimal TypeScript dev container

```json
{
  "name": "app-dev",
  "image": "mcr.microsoft.com/devcontainers/typescript-node:1-22-bookworm",
  "remoteUser": "node",
  "customizations": {
    "vscode": {
      "extensions": [
        "dbaeumer.vscode-eslint",
        "esbenp.prettier-vscode"
      ],
      "settings": {
        "editor.formatOnSave": true,
        "typescript.tsdk": "node_modules/typescript/lib"
      }
    }
  },
  "forwardPorts": [3000],
  "portsAttributes": {
    "3000": {
      "label": "Web app",
      "onAutoForward": "notify"
    }
  },
  "postCreateCommand": "npm ci",
  "postStartCommand": "npm run db:migrate"
}
```

### Custom Dockerfile with system packages

```dockerfile
# .devcontainer/Dockerfile
FROM mcr.microsoft.com/devcontainers/typescript-node:1-22-bookworm

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        postgresql-client \
        jq \
        ripgrep \
    && rm -rf /var/lib/apt/lists/*

# Keep the workspace owned by the non-root user
RUN mkdir -p /workspace && chown -R node:node /workspace
USER node
```

```json
{
  "name": "app-dev",
  "build": {
    "dockerfile": "Dockerfile",
    "context": ".."
  },
  "remoteUser": "node",
  "workspaceFolder": "/workspace",
  "workspaceMount": "source=${localWorkspaceFolder},target=/workspace,type=bind",
  "mounts": [
    "source=app-node-modules,target=/workspace/node_modules,type=volume",
    "source=app-npm-cache,target=/home/node/.npm,type=volume"
  ],
  "postCreateCommand": "npm ci"
}
```

### Compose-backed dev container with Postgres

```json
{
  "name": "app-dev",
  "dockerComposeFile": ["../compose.yaml", "compose.yaml"],
  "service": "app",
  "runServices": ["app", "db"],
  "workspaceFolder": "/workspace",
  "shutdownAction": "stopCompose",
  "remoteUser": "node",
  "forwardPorts": [3000, 5432],
  "postCreateCommand": "npm ci"
}
```

```yaml
# .devcontainer/compose.yaml
services:
  app:
    build:
      context: ..
      dockerfile: .devcontainer/Dockerfile
    volumes:
      - ..:/workspace:cached
      - node-modules:/workspace/node_modules
    environment:
      DATABASE_URL: postgres://postgres:postgres@db:5432/app
    depends_on:
      db:
        condition: service_healthy
    command: sleep infinity

  db:
    image: postgres:17
    environment:
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: app
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d app"]
      interval: 5s
      timeout: 5s
      retries: 10

volumes:
  node-modules:
```

### Feature options pinned by version

```json
{
  "name": "app-dev",
  "image": "mcr.microsoft.com/devcontainers/base:ubuntu-24.04",
  "features": {
    "ghcr.io/devcontainers/features/node:1": {
      "version": "22",
      "pnpmVersion": "9"
    },
    "ghcr.io/devcontainers/features/python:1": {
      "version": "3.12"
    },
    "ghcr.io/devcontainers/features/github-cli:1": {}
  },
  "postCreateCommand": "pnpm install --frozen-lockfile"
}
```

### Lifecycle scripts

```bash
#!/usr/bin/env bash
# .devcontainer/post-create.sh
set -euo pipefail

npm ci
npm run prisma:generate

if [ ! -f .env ]; then
  cp .env.example .env
  echo "Created .env from .env.example"
fi
```

```json
{
  "postCreateCommand": "bash .devcontainer/post-create.sh"
}
```

### CLI workflow

```bash
# Install the standalone CLI once (Node.js 20+)
npm install --global @devcontainers/cli

# Build and start the environment, then print the resolved config
devcontainer up --workspace-folder .
devcontainer read-configuration --workspace-folder .

# Run commands inside the dev container without an editor
devcontainer exec --workspace-folder . node --version
devcontainer exec --workspace-folder . npm test

# Produce a reusable image for teammates and prebuilds
devcontainer build --workspace-folder . --image-name registry.example.com/app-dev:1.4.0
docker push registry.example.com/app-dev:1.4.0
```

### CI smoke test workflow

```yaml
# .github/workflows/devcontainer.yml
name: devcontainer

on:
  push:
    paths:
      - ".devcontainer/**"
  pull_request:
    paths:
      - ".devcontainer/**"

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: "20"

      - name: Install Dev Containers CLI
        run: npm install --global @devcontainers/cli

      - name: Start the dev container
        run: devcontainer up --workspace-folder .

      - name: Smoke test inside the container
        run: |
          devcontainer exec --workspace-folder . node --version
          devcontainer exec --workspace-folder . npm test
```

### Repository layout

```text
repo/
├── .devcontainer/
│   ├── devcontainer.json
│   ├── Dockerfile
│   ├── compose.yaml
│   └── post-create.sh
├── compose.yaml
├── package.json
├── tsconfig.json
└── src/
```

## Key Insights

- Commit `.devcontainer/` with the rest of the repository and review changes like code; an environment change is a pull request with a reviewer, not a wiki edit.
- Use `customizations.vscode.extensions` for editor extensions instead of installing them on the host; this keeps personal laptops clean and makes the team's tooling identical.
- Keep lifecycle commands idempotent and non-interactive; `postStartCommand` runs on every start, so it must survive being run repeatedly.
- Put `node_modules`, package caches, and build output in named volumes rather than bind mounts; it avoids ownership conflicts and speeds up installs on Docker Desktop.
- Pin base images and feature versions, and review runtime base-image updates as deliberately as application dependency upgrades.
- Never bake tokens into an image; use environment variables or Codespaces secrets and keep `initializeCommand` free of secrets and destructive operations.
- Test the environment in CI; a dev container that builds only on its author's machine is a documentation bug with extra steps.
- For a large team, build a prebuilt image in CI and have `devcontainer.json` reference it by digest; developers then pull instead of building from scratch.

## Next Steps

- Read the Development Containers specification for the complete property list, variable substitution, and lifecycle ordering.
- Explore the official features repository and test one custom feature with `devcontainer features test`.
- Read [Docker Compose for Local Development](docker-compose-for-local-development-tutorial.md) for the service-level patterns behind the Compose example.
- Read the [Docker Integration Testing with Testcontainers](docker-integration-testing-with-testcontainers.md) tutorial to connect a reproducible environment with deterministic integration tests.
- Look at the Docker guides on [image optimization](../guides/docker-image-optimization-guide.md) and [BuildKit layer caching](../guides/docker-buildkit-layer-caching-guide.md) when your dev image grows.

## Conclusion

You now have the pieces of a repository-owned development environment: a `devcontainer.json` that can start from an image, build from a Dockerfile, or join a Compose stack, features for tooling, lifecycle hooks that stay idempotent, named volumes that keep caches fast, and a CLI plus CI job that proves the environment works away from your laptop. The result is onboarding measured in minutes, an identical environment for editors, Codespaces, and automation, and environment changes that are reviewed like any other code.
