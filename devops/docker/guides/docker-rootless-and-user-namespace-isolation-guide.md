---
title: "Docker Rootless Mode and User Namespace Isolation Guide"
description: "A practical guide to running the Docker daemon and its containers inside a user namespace: subordinate ID allocation, rootless installation, cgroup delegation, storage and networking caveats, userns-remap comparison, and verification."
category: "devops"
technology: "docker"
difficulty: "advanced"
type: "guide"
locale: "en"
---

# Docker Rootless Mode and User Namespace Isolation Guide

## Introduction

Most Docker hardening advice starts inside the container: drop capabilities, mount the root filesystem read-only, run the application as an unprivileged user. Every one of those controls is worth applying, and every one of them is enforced by a daemon that runs as root. If an attacker reaches that daemon, the controls stop mattering. The Unix socket `/var/run/docker.sock` is owned by root, and any process with write access to it can ask for a privileged container with the host filesystem bind-mounted — which is equivalent to root on the host. That is why the socket is better described as root-equivalent credentials than as an API key.

This guide covers the two mechanisms Docker offers to shrink that blast radius using the kernel's user namespaces, and the operational details that make them work in practice. `userns-remap` keeps the daemon running as root but remaps the UID and GID a container sees, so container root becomes an unprivileged high-numbered UID on the host. Rootless mode goes further and runs the daemon itself, plus everything it starts, inside a user namespace owned by an ordinary account — no root daemon, no root-owned socket, no setuid helper beyond `newuidmap` and `newgidmap`.

The two modes are often treated as interchangeable checkboxes. They are not. They differ in who owns the socket, in how container UIDs map to host UIDs, in which kernel features remain available, and in what breaks. Rootless mode buys the most isolation and charges for it in prerequisites: subordinate ID ranges, a systemd user session with delegated cgroups, port-forwarding rules for privileged ports, and a storage driver that works without root. `userns-remap` buys less and costs less, but it hides existing images behind a new graph root and makes volume ownership confusing.

This guide is the ownership-and-isolation companion to the runtime hardening material elsewhere in this library. The security cheat sheet lists the flags (`--cap-drop`, `--read-only`, seccomp profiles); the supply chain syllabus covers image provenance and signing; the daemon configuration cheat sheet lists the `daemon.json` keys. What is missing from all three is the answer to a narrower question: which user owns the process that is allowed to create containers, and what can that process still do to the host if it is compromised? The steps below answer it for a Debian or RHEL host, verify the result from inside a container, and document the exceptions a real workload needs.

## Best Practices

### Treat the daemon socket as root credentials

Anyone who can talk to the socket can start a container that mounts `/` from the host and then write to `/etc/shadow` from inside it. Membership in the `docker` group is therefore equivalent to `sudo` with no password prompt, and it is routinely granted to every developer on a shared build machine. Before changing a single UID mapping, inventory who can reach the socket: `stat` the socket, list the members of the `docker` group, and check whether `DOCKER_HOST` or a `tcp://` entry in a context exposes it over the network. Rootless mode removes the root-owned socket entirely, which is the cleanest fix, but the inventory is what tells you whether it is worth the migration.

### Decide between rootless and userns-remap before you install anything

Both modes change where images and containers live, and neither converts cleanly from an existing install. `userns-remap` masks the existing contents of `/var/lib/docker` the moment it is enabled, so images appear to vanish, and disabling it makes everything created while it was on unreachable. Rootless mode uses a completely different data root (`~/.local/share/docker`), so it starts empty by design. Choose on the first install of the host, or accept a re-pull and a migration window. Do not enable both on the same daemon with the expectation that they compose — pick one and document why.

### Allocate subordinate ID ranges explicitly and never overlap them

Rootless mode maps container UID 0 to your real UID and container UIDs 1 through 65535 to a subordinate range listed in `/etc/subuid` and `/etc/subgid`. If that range is missing, `newuidmap` fails and containers cannot start; if it overlaps another account's range, two namespaces can reach the same host UIDs, which defeats the isolation. Allocate at least 65,536 IDs per user, keep the ranges non-overlapping, and check them in configuration management rather than by hand. Remember the kernel only reads five entries from `uid_map`, so Docker uses at most the first five subordinate ranges it finds.

### Make cgroup v2 delegation a prerequisite, not an afterthought

In rootless mode, `--memory`, `--cpus`, and `--pids-limit` are applied only when the host uses cgroup v2 and Docker can use the systemd cgroup driver. If those conditions are not met, the flags are silently ignored — containers run, no error is printed, and the limits simply do not exist. Confirm `docker info` reports `systemd` as the cgroup driver, then confirm the controllers you expect are actually delegated to the user service. By default most distributions delegate only `memory` and `pids`; add `cpu`, `cpuset`, and `io` through a systemd drop-in if you schedule by CPU or block I/O.

### Prefer pasta over slirp4netns and plan for privileged ports

Rootless containers reach the network through a user-space forwarder, because the daemon cannot create a tap device or touch host iptables. `slirp4netns` is the older option and still the default fallback; `pasta` performs better, supports host-bound ports more predictably, and handles IPv6 without the extra configuration. Whichever you use, binding a port below 1024 requires either `CAP_NET_BIND_SERVICE` on the `rootlesskit` binary or lowering `net.ipv4.ip_unprivileged_port_start`. Decide which of the two your security policy allows, apply it in the base image of the host, and do not rely on `--privileged` to work around it, because it will not grant anything outside the namespace.

### Keep the data root off NFS and pick the overlay driver deliberately

The rootless data directory defaults to `~/.local/share/docker`. Overlay filesystems on top of NFS or other network storage produce intermittent `invalid argument` and `operation not permitted` failures that look like image corruption, so keep the data root on local disk. For storage itself, native overlayfs inside a user namespace works on kernel 5.11 and newer; older kernels need `fuse-overlayfs`, which is slower and consumes more CPU per layer. Check the kernel version before assuming the fast path, and if you must use `fuse-overlayfs`, measure build times rather than assuming they are acceptable.

### Do not use namespace isolation as a substitute for dropping container privileges

A user namespace limits what happens if a container process escapes; it does nothing about what that process was granted in the first place. A rootless container running with `--privileged` still holds every capability inside its namespace, can still mount filesystems it was given, and can still exhaust the host's memory if limits are not delegated. Keep `--user`, `--read-only`, `--cap-drop=ALL`, `--security-opt no-new-privileges`, and a seccomp profile in place, and treat the namespace as the last line of defense rather than the first. The two layers fail differently, which is exactly why both belong in the Dockerfile and the run command.

### Verify the mapping from inside the container, not just from docker info

`docker info` reporting `rootless` proves the client is talking to a rootless daemon; it does not prove the container's UID mapping is what you think. Read `/proc/self/uid_map` from inside a container: in rootless mode it shows container UID 0 mapped to your unprivileged host UID and container UIDs 1 through 65535 mapped to the subordinate range in two lines. In `userns-remap` mode it shows a single 65,536-wide window starting at the remap base. Bake that check into a smoke test so a change to `/etc/subuid`, a kernel upgrade, or a switch back to the rootful daemon is caught immediately instead of at the next audit.

### Keep an exception list and a rollback path

Real workloads need host networking, a privileged device, or a volume whose ownership cannot be remapped, and each of those is a documented incompatibility in one or both modes. Write the exceptions down per container — `--userns=host`, `--network=host`, a read-only device mount — with the reason and the owner, and keep the rootful daemon available as a documented fallback for the hosts that cannot be converted. An isolation mode that nobody can roll back from gets disabled entirely the first time it breaks a deploy.

## Implementation Steps

### Step 1: Audit the host prerequisites

Start by recording what the host provides. Rootless mode needs `newuidmap` and `newgidmap`, a kernel with user namespace support, an unprivileged user namespace clone policy that permits the account, and cgroup v2 for resource limits.

```bash
# Kernel and cgroup version: "cgroup2fs" on a modern host
uname -r
stat -fc %T /sys/fs/cgroup

# User namespace support and the distro-level clone policy
cat /proc/sys/user/max_user_namespaces
sysctl kernel.unprivileged_userns_clone 2>/dev/null || echo "debian-only knob"

# ID-mapping helpers (uidmap on Debian/Ubuntu, shadow-utils on RHEL)
command -v newuidmap newgidmap || echo "install uidmap / shadow-utils"

# Who can already reach the root-owned socket
stat -c '%U %G %a' /var/run/docker.sock 2>/dev/null
getent group docker
```

On Ubuntu 23.10 and later, AppArmor restricts unprivileged user namespaces by default and containers fail with `failed to create new user namespace`. Kernel ≥ 6.5 + AppArmor 4 (Ubuntu 24.04) ships `kernel.apparmor_restrict_unprivileged_userns`; please read `sysctl -n kernel.apparmor_restrict_unprivileged_userns` and set it to `0` only if your threat model accepts it, or apply an AppArmor profile that grants the userns capability to the `rootlesskit` binary.

### Step 2: Allocate subordinate UID and GID ranges

Current `shadow-utils` can add the ranges for you; do this before the first rootless start so `newuidmap` has something to map.

```bash
# Add 65,536 subordinate IDs for the account that will own the daemon
sudo usermod --add-subuids 100000-165535 --add-subgids 100000-165535 "$USER"

# Verify: both files must show the same non-overlapping range
grep "^${USER}:" /etc/subuid /etc/subgid

# Alternative on distributions without usermod support
# echo "${USER}:100000:65536" | sudo tee -a /etc/subuid /etc/subgid
```

If the range overlaps with `dockremap` or another developer's allocation, renumber one of them before enabling rootless mode; a collision is not detected at startup and only shows up as two namespaces sharing host UIDs.

### Step 3: Delegate cgroup controllers to the user session

This is the step that decides whether `--memory` and `--cpus` work. Confirm the user service exists, then add a drop-in that delegates the full controller set and reload systemd.

```bash
# Is delegation active for this user?
cat "/sys/fs/cgroup/user.slice/user-$(id -u).slice/user@$(id -u).service/cgroup.controllers"

# Historically this prints only "memory pids"; add the rest
sudo mkdir -p /etc/systemd/system/user@.service.d
```

Write the drop-in:

```ini
# /etc/systemd/system/user@.service.d/delegate.conf
[Service]
Delegate=cpu cpuset io memory pids
```

Then reload and re-check the controller list. Delegating `cpuset` requires systemd 244 or newer; on older hosts delegate everything except `cpuset` and document that `--cpuset-cpus` will not be enforced.

```bash
sudo systemctl daemon-reload
systemctl --user daemon-reexec
cat "/sys/fs/cgroup/user.slice/user-$(id -u).slice/user@$(id -u).service/cgroup.controllers"
```

### Step 4: Install the rootless daemon and its client context

Disable the rootful service first so two daemons do not race for the same subordinate range, then run the setup tool from the `docker-ce-rootless-extras` package (or the `get.docker.com/rootless` script on hosts without package manager access).

```bash
# Stop the rootful daemon and its socket activation unit
sudo systemctl disable --now docker.service docker.socket
sudo rm -f /var/run/docker.sock

# Install as the unprivileged account — no sudo beyond this point
dockerd-rootless-setuptool.sh install

# From Docker Engine 23.0 onward the installer creates and selects the
# "rootless" CLI context automatically; verify it
docker context ls
docker context use rootless
```

The installer writes `~/.config/systemd/user/docker.service` and creates the context pointing at `unix:///run/user/<uid>/docker.sock`. If you need the client to work without a context, export the socket path instead:

```bash
export DOCKER_HOST="unix://${XDG_RUNTIME_DIR}/docker.sock"
docker info --format '{{.SecurityOptions}}'
```

Expect `seccomp`, `cgroupns`, and `rootless` in that list. If `rootless` is missing, the client is still talking to the rootful socket.

### Step 5: Run the daemon as a lingering user service

The user-scoped service stops when the last session for the account ends, which means containers die when you log out over SSH. Lingering turns the user session into a boot-time unit; enabling it is also what puts the daemon behind systemd's cgroup delegation.

```bash
systemctl --user enable docker.service
systemctl --user start docker.service
sudo loginctl enable-linger "$USER"

# Confirm the daemon is owned by the unprivileged account, not root
ps -o user=,pid=,cmd= -C dockerd | head -3
systemctl --user status docker.service --no-pager
```

A rootless daemon must not be started from `/etc/systemd/system` — the vendor documentation explicitly does not support a system-wide unit with a `User=` directive, because the daemon needs the user session's `XDG_RUNTIME_DIR` and delegated cgroups. Keep the runtime directory on tmpfs and never under `/tmp`, where a TOCTOU window on the socket path is reachable by other local users.

### Step 6: Fix networking for rootless containers

Rootless containers are attached to a network namespace created by `rootlesskit`, so they reach the outside world through `slirp4netns` or `pasta`, and `--network=host` gives access to that namespace rather than to the host's real stack. Select the forwarder and decide how privileged ports are exposed.

```bash
# Prefer pasta when the host provides it; set per-user in ~/.config/docker/daemon.json
cat ~/.config/docker/daemon.json 2>/dev/null || echo "no rootless daemon.json yet"
```

```json
{
  "userland-proxy": false
}
```

Choose one mechanism for ports below 1024 and apply it consistently:

```bash
# Option A: grant the helper the capability (preferred, narrow)
sudo setcap cap_net_bind_service=ep "$(command -v rootlesskit)"
systemctl --user restart docker.service

# Option B: allow every unprivileged process to bind low ports (host-wide)
sudo sysctl -w net.ipv4.ip_unprivileged_port_start=0

# Also expected to be relaxed if containers need ping
sudo sysctl -w net.ipv4.ping_group_range="0 2147483647"
```

Published ports are forwarded by the rootless port driver. That works for `-p 8080:80`, but the forwarding process runs as the unprivileged user, so a port already bound by another user's service fails with `address already in use` even when the mapping looks free in `ss -ltn`.

### Step 7: Confirm storage driver and data root behaviour

The rootless daemon keeps its graph root under the user's home directory, and the driver it picks depends on the kernel. Verify both before building anything large.

```bash
docker info --format 'Driver={{.Driver}} Root={{.DockerRootDir}}'
grep -v '^#' ~/.config/docker/daemon.json 2>/dev/null

# Kernel older than 5.11 needs fuse-overlayfs (slower, more CPU per layer)
uname -r | awk -F. '{ if ($1 > 5 || ($1 == 5 && $2 >= 11)) print "native overlayfs"; else print "use fuse-overlayfs" }'
```

If the driver comes back as `fuse-overlayfs` on a kernel that supports native overlay, the daemon probably fell back because the data root sits on a filesystem overlay cannot use — a network mount or an encrypted home without the right options. Move the data root to local disk with `data-root` in `~/.config/docker/daemon.json` and restart the user service. Bind mounts need the same attention: files created inside the container are owned by a subordinate UID, so a host directory written by the host user is not writable from the container unless the UID mapping matches or the mount is world-writable.

### Step 8: Make resource limits actually apply

With delegation in place, confirm the limits are enforced instead of trusting the flags. Test with a container that tries to allocate more than it is allowed and check the kernel's accounting.

```bash
# The Cgroup Driver must read "systemd"; "none" means limits are ignored
docker info --format 'CgroupDriver={{.CgroupDriver}} Rootless={{.SecurityOptions}}'

# A container that must be killed by its own memory limit
docker run --rm --memory 64m --memory-swap 64m \
  alpine sh -c 'cat /sys/fs/cgroup/memory.max 2>/dev/null; \
    head -c 200m /dev/zero | tail -c 1 >/dev/null; echo survived'

# Per-container limits as the kernel sees them
docker run -d --name limited --memory 128m --cpus 0.5 --pids-limit 100 alpine sleep 300
cat "/sys/fs/cgroup/user.slice/user-$(id -u).slice/user@$(id -u).service/$(docker inspect -f '{{.Id}}' limited).scope/memory.max"
```

If `memory.max` is missing, the scope path is different on your systemd version — list the slice to find it. If the container reports "survived", limits are not delegated and the earlier steps need to be revisited before capacity planning relies on them.

### Step 9: Build images without root

BuildKit runs inside the rootless daemon by default, so a plain `docker build` already runs entirely as the unprivileged user. Multi-platform and cached builds need a builder instance, which the rootless daemon can create as a container, at the cost of losing the entitlements that require real privileges.

```bash
docker buildx create --name rootless-builder --driver docker-container --use
docker buildx inspect --bootstrap
docker buildx build --platform linux/amd64,linux/arm64 -t registry.example.com/app:1.0 --push .
```

Two entitlements will refuse to run rootless, by design: `RUN --security=insecure` and any step requesting `--allow=fs.*` or a bind-mounted host path outside the build context. Rewrite those steps — vendor the artifacts, or move the privileged work to a rootful builder that is only reachable from CI — rather than trying to pass `--privileged`. For a rootless daemon inside CI, the `docker:<version>-dind-rootless` image is the supported starting point; it still needs `--privileged` on the outer container to disable seccomp and mount masks, which is why CI runners are a poor place to claim isolation.

### Step 10: Compare with userns-remap on a rootful daemon

When a host cannot go rootless — it needs `--network=host`, AppArmor, or a storage driver with host access — `userns-remap` is the middle option. The daemon stays root, but every container gets a remapped UID window from `/etc/subuid`. Enable it in `daemon.json` on a fresh install.

```json
{
  "userns-remap": "default"
}
```

```bash
sudo systemctl restart docker
id dockremap                    # created by "default"
grep dockremap /etc/subuid /etc/subgid

# Existing images are now invisible; the graph root split into a remapped subdir
docker image ls
sudo ls -ld /var/lib/docker/*.*.* 2>/dev/null
```

Know the four limitations before committing: `--pid=host` and `--network=host` are rejected, external volume plugins that ignore the mapping will misbehave, `--privileged` requires an explicit `--userns=host` escape, and `mknod` is denied even to container root. The escape hatch has a side effect worth documenting: with `--userns=host` the container's writable layer is still owned by the remapped range while the image layers are shared, so `sudo` and setuid binaries inside that container can behave unexpectedly. Prefer per-container `--userns=host` only for the containers that genuinely need it, and list them.

### Step 11: Verify the isolation boundary with tests

Run the checks that would catch a regression — a kernel update, a reverted sysctl, a stray rootful daemon — rather than relying on `docker info` alone.

```bash
# 1. Who owns the daemon, and which socket is the client using
ps -o user=,cmd= -C dockerd
docker context inspect --format '{{.Endpoints.docker.Host}}'

# 2. The UID map as the kernel sees it (rootless: two lines, host UID + subrange)
docker run --rm alpine sh -c 'cat /proc/self/uid_map; id; cat /proc/self/gid_map'

# 3. Container root must not be host root: this write has to fail
docker run --rm -v /etc:/host-etc:ro alpine sh -c 'touch /host-etc/pwned' ; echo "exit=$?"

# 4. Limits delegated (see Step 8); 5. no root-owned container processes on the host
ps -eo user=,cmd= | grep -E 'containerd-shim|runc' | grep -c '^root'
```

Check three must be a failure with a permission error and a non-zero exit code. Check five should report zero root-owned shim processes for containers started through the rootless daemon; a non-zero count usually means a second, rootful daemon is also running on the host.

### Step 12: Roll out with a documented exception list

Convert hosts in one direction and one group at a time: a single developer workstation, then a build host, then a shared runner. For each, record the socket owner before and after, the UID map output, whether limits are delegated, and every container that carries an escape flag.

```text
Host class        Mode            Socket owner        Exceptions
dev-workstation   rootless        user (0660)         none
build-host        rootless        user (0660)         privileged build for image signing
gpu-node          userns-remap    root:docker (0660)  --userns=host for device containers
legacy-runner     rootful         root:docker (0660)  documented, migration pending
```

Keep the rootful daemon installed but disabled on converted hosts so rollback is one `systemctl` call, and add a check to the fleet audit that flags any host where `docker info` no longer reports `rootless` while the inventory says it should.
