---
title: "Kubernetes Cluster Upgrades and Version Lifecycle Guide"
description: "A practical guide to running Kubernetes upgrades as a repeatable lifecycle process — version skew policy, release support windows, deprecated API auditing, control plane and node rollouts, etcd snapshots, add-on compatibility, verification, and rollback planning."
category: "devops"
technology: "kubernetes"
difficulty: "advanced"
type: "guide"
locale: "en"
---

# Kubernetes Cluster Upgrades and Version Lifecycle Guide

## Introduction

A Kubernetes cluster is not a finished product — it is a moving target. A new minor release ships roughly every four months, each minor release is supported for about a year, and the project only maintains release branches for the most recent three minors. That means a cluster sitting on a version older than the supported window is not "stable", it is unpatched: security fixes stop arriving, and the eventual upgrade becomes a multi-minor jump that the API machinery explicitly forbids.

Upgrades go wrong for predictable reasons, and almost none of them are about the upgrade command itself:

- A workload still submits a resource version that was removed two releases ago, so the rollout stalls halfway through the control plane upgrade.
- A validating admission webhook cannot decode a new field added to an existing resource, and every write to that resource starts failing.
- A node drain stalls because a PodDisruptionBudget has no remaining healthy replica, or because a bare pod has no controller to recreate it.
- The CNI, CSI driver, ingress controller, or an operator was never checked against the target version, and networking or storage degrades after the kubelets catch up.
- An etcd snapshot was taken but never restored in a test, so the rollback plan is a document rather than a capability.

This guide treats the upgrade as a **lifecycle discipline**: knowing the support window, respecting the version skew matrix, auditing deprecations ahead of time, rolling the control plane and then the nodes in a controlled order, verifying, and having a rehearsed abort path. It assumes you already operate Kubernetes in production — either self-managed with kubeadm or managed through a cloud control plane — and want upgrades to be a scheduled, low-drama routine rather than an annual crisis.

## Best Practices

### 1. Treat the Support Window as a Deadline, Not a Suggestion

The Kubernetes project maintains release branches for the three most recent minor releases, and each release receives roughly one year of patch support. Anything older receives no fixes at all, including security fixes.

- Track the release calendar and put a reminder on the team calendar one minor behind the newest release — that is the point at which you start planning rather than reacting.
- Never let production fall more than two minors behind the newest release. Falling three behind means you cannot catch up without repeated upgrade windows.
- Patch releases are cheap: upgrade within the same minor as soon as a security patch lands. Minor upgrades are the ones that need planning.
- Pin the patch version of the kubelet in your node images so a drain-and-replace does not silently change patch levels outside your change window.

### 2. Never Skip Minor Versions

The API machinery does not support skipping minors. `kube-apiserver` must be upgraded one minor at a time, even in a single-instance cluster, because stored objects are rewritten through conversion and defaulting paths that only exist for adjacent versions.

- Going from 1.34 to 1.36 means two full upgrade cycles: 1.34 → 1.35, then 1.35 → 1.36.
- Each cycle needs its own deprecation audit, its own etcd snapshot, and its own verification pass.
- Patch jumps within a minor are free — 1.35.2 to 1.35.9 is a single step, not a lifecycle event.

### 3. Respect the Version Skew Matrix

Every component has a documented allowable skew relative to `kube-apiserver`. Violating it is the most common cause of "the upgrade succeeded but the cluster is broken".

- `kubelet` must never be newer than `kube-apiserver`, and may be up to **three** minor versions older (two minors for kubelet older than 1.25).
- `kube-proxy` follows the same rule relative to `kube-apiserver`, and may be up to three minors older or newer than the kubelet it runs beside.
- `kube-controller-manager`, `kube-scheduler`, and `cloud-controller-manager` must never be newer than the API servers they talk to, are expected to match, and may be at most one minor older.
- In an HA control plane, the newest and oldest `kube-apiserver` instances must stay within one minor of each other — which also narrows the acceptable kubelet and kubectl versions while the rollout is in progress.
- `kubectl` is supported within one minor (older or newer) of `kube-apiserver`, so keep the CLI close to the cluster version in your tooling images.

A cluster whose kubelets sit persistently three minors behind the API server cannot upgrade the control plane again — the kubelets must move first. That is the mechanism that turns one skipped cycle into a blocked cluster.

### 4. Land on the Latest Patch Before Starting a Minor Upgrade

The project recommends arriving at the most recent patch of the current minor, then moving to the most recent patch of the target minor. Deferred bug and regression fixes accumulate in patches, and the conversion code paths exercised during a minor upgrade are the most heavily tested in the most recent patch of each branch.

### 5. Audit Deprecated and Removed APIs Before Touching Anything

Every release removes APIs that were deprecated in an earlier one. A manifest or Helm chart that still uses a removed version will fail to apply the moment the API server stops serving it.

- Run a static scan across manifests, Helm charts, and GitOps repositories before the upgrade begins.
- Read the removed-API metrics exposed by the API server to see what the cluster is *actually* being asked for, not only what is committed to git — this catches controllers and operators writing deprecated versions from inside the cluster.
- Prefer APIs that have been stable for a release or two; deprecation warnings in the audit log are an early signal that something will break next cycle.

### 6. Make the Drain Safe Before You Need It

Node upgrades are drains in bulk. A drain that hangs is a stalled upgrade window.

- Give every workload a PodDisruptionBudget with at least one healthy replica available; a PDB that can never be satisfied blocks eviction forever.
- Give every pod a graceful termination period that matches its actual work, and make sure the application handles SIGTERM before the grace period expires.
- Eliminate bare pods. A pod without a controller is evicted and never recreated.
- Test the drain on a single node in staging before the real window — this surfaces the PDB, readiness probe, and local-storage problems cheaply.

### 7. Snapshot etcd and Rehearse the Restore

An etcd snapshot you have never restored is a belief, not a backup.

- Take a fresh snapshot immediately before the control plane upgrade, and store it outside the cluster.
- Restore that snapshot into a scratch environment at least once per cycle so the team has actually executed the procedure.
- Know which direction rollback is possible: rolling the control plane back means restoring etcd and reinstalling the old binaries; downgrading a kubelet is not supported, so nodes roll forward by rebuild.
- Keep the previous kubeadm configuration and the previous package versions pinned in your image or repository so a rebuild is deterministic.

### 8. Validate the Whole Dependency Graph, Not Just Kubernetes

The cluster is the sum of its add-ons. A version support matrix that only covers Kubernetes itself is incomplete.

- Check each CNI, CSI driver, ingress controller, service mesh, metrics pipeline, and operator against the target minor before scheduling the window.
- Confirm custom resource definitions and their controllers still reconcile after the control plane moves — CRD schema conversion and admission webhook versions are the usual casualties.
- Check admission webhooks explicitly: they must handle new fields and new resource versions the new API server sends them, which is why `matchPolicy: Equivalent` on the configuration matters.
- Record the versions of everything you checked in the upgrade ticket — the next cycle starts from that list.

### 9. Upgrade in a Canary or Staging Cluster First

Never let production be the first environment to run a new minor. A staging cluster that mirrors production topology (same add-ons, same admission webhooks, same node pools) converts most upgrade surprises into findings.

- Run the exact same runbook in staging, including the drain and the rollback step.
- Where possible, run the upgrade in CI on a disposable kind or k3d cluster per commit — this catches manifest regressions continuously rather than at the window.
- Treat a staging failure as a release blocker, not as a variable to work around in production.

### 10. Roll Nodes With Surge Capacity, Not In-Place

In-place minor kubelet upgrades are not supported. Nodes should be treated as cattle: drain, replace, uncordon.

- Use managed node pools or immutable node images with surge capacity so the replacement node is ready before the old one is removed.
- Upgrade one node pool at a time and pause between pools to watch error rates.
- Never drain more than a fraction of a pool at once — a percentage-based `maxUnavailable` keeps the blast radius bounded.

### 11. Watch the Upgrade, Then Verify Afterwards

The control plane upgrade is not done when the command exits; it is done when the cluster is verified.

- Watch API server error rates, admission webhook latency, etcd latency and disk performance, and controller-manager restart counts during the rollout.
- After each phase, confirm that workloads are healthy and that nothing has started reporting deprecation warnings.
- After the rollout, re-run the deprecation scan — anything that was warning before should now be either migrated or explicitly tracked.

### 12. Write the Abort Plan Before the Window, Not During It

Decide the abort criteria in advance: what error rate, what latency, what webhook failure stops the rollout. Then make sure the abort is executable — the etcd snapshot path, the old package versions, the person who can approve the decision.

## Implementation Steps

### Step 1: Inventory Versions and Skew

Start from facts. Capture every component version and compare the skew against the documented policy.

```bash
kubectl version -o yaml
kubectl get nodes -o custom-columns='NAME:.metadata.name,KUBELET:.status.nodeInfo.kubeletVersion,RUNTIME:.status.nodeInfo.containerRuntimeVersion,OS:.status.nodeInfo.osImage'
kubectl -n kube-system get pods -l component=kube-apiserver -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.containers[0].image}{"\n"}{end}'
```

Record the control plane version, the range of kubelet versions across node pools, the kube-proxy version, and the kubectl version used by CI. Note any node pool that is already at the skew limit — that pool must be upgraded before the control plane can move again.

### Step 2: Choose the Target and Freeze the Runbook

Pick the target minor (current minor plus one, unless the cluster is behind — then the next one in sequence), confirm the most recent patch for both the current and target minor, and write the runbook into the change record.

```text
Upgrade runbook — cluster: prod-eu-1
Current:   v1.34.6   Target: v1.35.9   (previous: 1.34 latest patch)
Window:    Tue 02:00-05:00 UTC
Phases:    1 control plane -> 3 control plane peers -> system node pool -> general pool
Add-ons:   Cilium 1.16 (1.35 ready by 1.15+) | ingress-nginx 1.11 | CSI v2.9
Abort if:  apiserver 5xx > 0.5% for 5 min, or any webhook failure in audit log
Rollback:  etcd snapshot snap-2026-12-24 + reinstall 1.34.6 packages
```

### Step 3: Snapshot etcd and Back Up Cluster State

Snapshot before any control plane change, and store the file outside the cluster.

```bash
kubectl -n kube-system exec etcd-prod-eu-1-control-plane-0 -- \
  etcdctl --endpoints=https://127.0.0.1:2379 \
    --cacert=/etc/kubernetes/pki/etcd/ca.crt \
    --cert=/etc/kubernetes/pki/etcd/server.crt \
    --key=/etc/kubernetes/pki/etcd/server.key \
    snapshot save /var/lib/etcd-backup/snap-$(date +%Y%m%d).db

kubectl -n kube-system exec etcd-prod-eu-1-control-plane-0 -- etcdctl snapshot status /var/lib/etcd-backup/snap-$(date +%Y%m%d).db
```

Also export the manifests you will need to reconcile afterwards — the kubeadm configuration, any patched static pod manifests, and the current add-on versions.

### Step 4: Audit for Deprecated and Removed APIs

Scan both what is committed in git and what the cluster is actually serving.

```bash
# Static scan of manifests and charts
kubent --exclude-namespaces kube-system
pluto detect-files -d ./manifests --target-versions k8s=v1.35.0

# What the API server is really being asked for
kubectl get --raw /metrics | grep apiserver_requested_deprecated_apis
```

Every non-zero series in the deprecated-API metric names the resource version, the group, and the component that is calling it. Migrate the callers — a Helm chart inside a GitOps repo, an operator, or a controller — before the upgrade window opens. Where a resource version is already removed in the target minor, the upgrade will fail to serve those requests the moment the control plane moves.

### Step 5: Upgrade the Control Plane

On a kubeadm cluster, upgrade the first control plane node's packages and let kubeadm handle the ordering of etcd, the API server, the controller manager, and the scheduler.

```bash
# First control plane node
apt-get update && apt-get install -y --only-upgrade kubeadm
kubeadm upgrade plan
kubeadm upgrade apply v1.35.9

kubectl drain prod-eu-1-control-plane-0 --ignore-daemonsets --delete-emptydir-data
apt-get install -y --only-upgrade kubelet kubectl
systemctl daemon-reload && systemctl restart kubelet
kubectl uncordon prod-eu-1-control-plane-0
```

For the remaining control plane nodes, run `kubeadm upgrade node` instead of `upgrade apply` — the cluster-level objects have already been migrated.

```bash
# Each additional control plane node
apt-get install -y --only-upgrade kubeadm
kubeadm upgrade node
kubectl drain prod-eu-1-control-plane-1 --ignore-daemonsets --delete-emptydir-data
apt-get install -y --only-upgrade kubelet kubectl
systemctl daemon-reload && systemctl restart kubelet
kubectl uncordon prod-eu-1-control-plane-1
```

If etcd is external rather than stacked, upgrade etcd itself after the control plane moves and before you begin on the kubelets, keeping every etcd member within one minor of the others.

### Step 6: Roll the Node Pools

Drain, upgrade, uncordon one node at a time — or let the node pool replace nodes with fresh images if your platform supports surge.

```bash
NODE=prod-eu-1-worker-general-04
kubectl drain "$NODE" --ignore-daemonsets --delete-emptydir-data --timeout=300s
apt-get update && apt-get install -y --only-upgrade kubeadm kubelet kubectl
kubeadm upgrade node
systemctl daemon-reload && systemctl restart kubelet
kubectl uncordon "$NODE"
```

Confirm the node reports the new kubelet version before moving to the next one, and pause after the first node of each pool to check error rates. Use `--timeout` so a stuck drain surfaces inside the window instead of silently consuming it.

### Step 7: Reconcile Add-Ons and Manifests

Many add-ons ship manifests pinned to a Kubernetes version, and DaemonSet-based components (CNI, CSI node plugins, kube-proxy, log collectors) need their own re-apply.

```bash
kubectl -n kube-system get daemonsets -o wide
kubectl apply -f addons/cilium-1.16.yaml
kubectl rollout status -n kube-system daemonset/cilium --timeout=5m
kubectl rollout restart -n kube-system deployment/coredns
```

Check the CRD and webhook landscape as part of this step: re-apply CRDs from their versioned charts, and confirm every `ValidatingWebhookConfiguration` and `MutatingWebhookConfiguration` still accepts requests from the new API server version.

### Step 8: Verify the Cluster

Verification is a checklist, not a feeling.

```bash
kubectl get nodes -o wide
kubectl get --raw='/readyz?verbose' | tail -20
kubectl -n kube-system logs -l component=kube-apiserver --tail=200
kubectl get events -A --field-selector type=Warning --sort-by=.lastTimestamp | tail -30
```

Then confirm the things that break quietly: workloads can be scheduled on every pool, services resolve across nodes, persistent volumes still attach and mount, and the deprecated-API metric has no new series after the rollout. Any warning-level event introduced during the window deserves a look before the change is closed.

### Step 9: Automate the Routine for Managed and Repeated Upgrades

For managed control planes, the control plane version is a field, and the node pools are rolled separately — the same discipline applies, with different verbs.

```bash
# Control plane first, then node pools (surge rollout)
eksctl upgrade cluster --name prod-eu-1 --version 1.35 --approve
eksctl upgrade nodegroup --cluster prod-eu-1 --name general --kubernetes-version 1.35
```

In GitOps-driven setups, the upgrade becomes a pull request: bump the cluster definition, let CI render the add-on charts against the new version, and gate the merge on the staging runbook passing. Automation does not remove the need for the audit in Step 4 — it makes it repeatable.

### Step 10: Close the Loop and Plan the Next Window

The last step of an upgrade is scheduling the next one. Record what the upgrade actually did: which deprecations were migrated, which add-ons were compatible, which workaround was needed, and how long each phase took. Certificate renewal, kubeadm configuration drift, and node image freshness ride along with this record — a cluster that just completed a clean cycle is the best moment to fix the small things that would otherwise ambush the next one.

## Conclusion

Upgrades are the maintenance heartbeat of a Kubernetes platform: a predictable cycle of patch, audit, snapshot, roll, verify, and record. The technical commands are short; everything that makes them safe is preparation — staying inside the support window, never skipping a minor, respecting the skew matrix, and knowing in advance what you will do if the rollout misbehaves. Teams that run this cycle once per minor release spend their time on feature work; teams that let three or four releases pile up spend it on incident response.
