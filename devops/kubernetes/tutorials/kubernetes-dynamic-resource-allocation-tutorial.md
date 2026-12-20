---
title: "Dynamic Resource Allocation for GPUs on Kubernetes"
description: "A hands-on tutorial on Dynamic Resource Allocation (DRA) in Kubernetes — modelling GPUs and other accelerators as claimable devices with DeviceClasses, CEL selectors, ResourceClaims, ResourceClaimTemplates, and the NVIDIA DRA driver."
category: "devops"
technology: "kubernetes"
difficulty: "advanced"
type: "tutorial"
locale: "en"
---

# Dynamic Resource Allocation for GPUs on Kubernetes

## Summary

For years, GPUs and other accelerators have been exposed to Kubernetes through the device plugin API, which only counts whole devices per container and configures them per node. Dynamic Resource Allocation (DRA) replaces that model with three familiar ideas: device classes (like StorageClasses), claims (like PersistentVolumeClaims), and claim templates. In this tutorial you will install the NVIDIA DRA driver, inspect the devices it advertises, author DeviceClasses that filter hardware with Common Expression Language (CEL), claim GPUs for Pods through ResourceClaims and ResourceClaimTemplates, and share a single GPU between several containers.

## Target Audience

- Platform Engineers, SREs, DevOps Engineers, and ML infrastructure engineers who operate GPU workloads on Kubernetes.
- Expected developer level: Advanced. You should already be comfortable with `kubectl`, YAML manifests, Pod resource requests, and how the Kubernetes scheduler places Pods.

## Prerequisites

- A Kubernetes cluster running v1.34 or newer. The `resource.k8s.io/v1` API is available from v1.34 and DRA is stable and cannot be disabled from v1.35 onward.
- At least one worker node with an NVIDIA GPU, NVIDIA driver 580 or newer, and a container runtime configured to use CDI (Container Device Interface).
- `kubectl` v1.34 or newer configured against the cluster, and Helm 3 for installing the DRA driver.
- A cluster where you can install cluster-scoped resources and CRDs, or `sudo` access on the GPU nodes if you are building a lab with Kind or k3s.
- Working knowledge of how the device plugin allocates `nvidia.com/gpu` today, and of the difference between a Pod, a Node, and the kubelet.

## Learning Objectives

By the end of this tutorial, you will be able to:

- Explain what DRA adds to Kubernetes and how it differs from the device plugin API.
- Describe the DRA object model: DeviceClass, ResourceSlice, ResourceClaim, ResourceClaimTemplate, and the Pod fields that consume claims.
- Install and verify the NVIDIA DRA driver and inspect the devices it publishes.
- Write CEL selectors that filter devices by driver, type, and memory capacity.
- Claim a single GPU with a ResourceClaim and per-Pod GPUs with a ResourceClaimTemplate.
- Share one allocated GPU between multiple containers in a Pod.
- Diagnose pending claims and failed allocations with `kubectl describe` and ResourceSlice output.

## Context and Motivation

The device plugin API solved one problem well: making an accelerator discoverable by the kubelet and countable by the scheduler. It advertises an integer capacity such as `nvidia.com/gpu: 4`, and each container requests an integer quantity. That model breaks down as soon as real workloads need something more nuanced:

- **Whole-device granularity only.** You cannot ask for a GPU with at least 40 GB of memory, or for a MIG slice of a specific profile. The scheduler only sees counts.
- **Per-container requests.** Two containers in one Pod cannot share the same GPU through a request; each needs its own, and the device plugin has no concept of a shared claim.
- **Per-node configuration.** Time-slicing or MPS settings live in a node-level ConfigMap. Every workload on the node inherits them; there is no per-workload configuration.
- **No structured device metadata.** A workload cannot express interest in an attribute such as a GPU model or a network fabric.

DRA reworks this around claims, exactly the way storage works. Drivers publish *ResourceSlices* describing the devices attached to each node, together with their attributes and capacity. Cluster admins publish *DeviceClasses* that classify devices and optionally filter them with CEL expressions. Workload operators create *ResourceClaims* (or *ResourceClaimTemplates*) that request devices from a class. The scheduler matches the claim against the published slices, allocates specific devices, and places the Pod on a node where those devices exist. The driver then configures the device and hands it to the container runtime via CDI.

The result is that a GPU becomes a first-class, queryable resource — filtered by attribute, shared by claim, and configured per workload rather than per node.

## Core Content

### From Device Plugins to Dynamic Resource Allocation

A device plugin is a gRPC server the kubelet connects to through a Unix socket in `/var/lib/kubelet/device-plugins/`. It registers itself, reports capacity per node, and responds to allocation requests with a list of device IDs plus any host paths and environment variables the runtime needs. Kubernetes then subtracts the requested count from an extended resource (`nvidia.com/gpu`) and lets the scheduler bin-pack Pods by that number.

This design carries three structural limits. Capacity is an integer, so there is no way to say "a GPU with 48 GB of memory". Allocation is per-container, so sharing a device across two containers means bypassing the plugin entirely. And every configuration choice — MPS, time-slicing, MIG strategy — is applied at the node level, so a latency-sensitive inference service and a batch training job cannot receive different device configurations.

DRA moves the decision into the API server and the scheduler. Instead of advertising a count, a driver publishes detailed device descriptions. Instead of requesting a number, a workload claims a device through an API object that names the class, the criteria, and the count. Because the claim is an object you can inspect, the allocated device, its node, and the driver that owns it are all visible with `kubectl`.

### The DRA Object Model

Four API kinds in the `resource.k8s.io/v1` group carry the model:

- **DeviceClass** (cluster-scoped) classifies devices. Its `spec.selectors` are CEL expressions evaluated against each device in a ResourceSlice. A DeviceClass can also set `extendedResourceName` to connect legacy extended-resource requests to DRA.
- **ResourceSlice** (cluster-scoped) is written by the driver. It describes a pool of devices on a node: each device entry has a name, attributes, and capacity, and the slice carries the driver name and pool identity.
- **ResourceClaim** (namespaced) expresses a request: one or more named requests, each targeting a DeviceClass with optional CEL selectors, an allocation mode, and a count. Once the scheduler allocates, the claim's `status.allocation.devices.results` lists the concrete devices, their driver, pool, and any configuration the driver applied.
- **ResourceClaimTemplate** (namespaced) is a template for per-Pod claims. When a Pod references it, Kubernetes creates a ResourceClaim from the template, owned by the Pod, so each replica gets its own device.

Pods consume claims through two fields: `spec.resourceClaims` lists entries that reference either an existing claim by name or a template by name, and each container's `resources.claims` names the claim entries it uses.

### DeviceClasses and CEL Selectors

A DeviceClass narrows a driver's devices into a usable category. Suppose your cluster has a mix of 24 GB and 80 GB GPUs and you want a class that only admits the large ones. The selector operates on the `device` object in a ResourceSlice:

- `device.driver` is the driver name, for example `gpu.nvidia.com`.
- `device.attributes["gpu.nvidia.com"].type` reads a driver-defined attribute; the key is the driver's fully qualified domain.
- `device.capacity["gpu.nvidia.com"].memory` reads a capacity value, which supports `quantity()` comparisons through `compareTo`.

Because selectors are CEL, you can combine attribute checks, capacity thresholds, and boolean logic. An admin can publish `gpu-large` for the 80 GB tier and `gpu-small` for the rest, and then every workload just claims from the right class instead of hardcoding device counts.

There is a separate path for teams migrating existing manifests. Setting `extendedResourceName: nvidia.com/gpu` on a DeviceClass makes the scheduler satisfy ordinary `nvidia.com/gpu` requests through DRA. This behaviour is gated by `DRAExtendedResource`, which is enabled by default from Kubernetes v1.36; on older clusters the legacy device plugin remains the pragmatic default.

### Claims: ResourceClaim vs ResourceClaimTemplate

A claim's `spec.devices.requests` is a list of named requests. Each entry has a name and an allocation block — `exactly` — that carries the DeviceClass, the selectors, the allocation mode, and the count. `allocationMode: ExactCount` allocates exactly `count` matching devices (the default count is 1). `allocationMode: All` allocates every matching device for situations where the class itself is already narrow and the workload wants the whole pool.

The choice between the two object kinds is about lifetime and sharing:

- Use a **ResourceClaim** when the same devices should be shared by multiple Pods, when you need the claim to outlive a single Pod, or when you want to allocate devices ahead of the workload.
- Use a **ResourceClaimTemplate** when every Pod needs its own separate device. This is the usual choice for a Job with `parallelism`, where each replica must receive a different GPU.

Claims generated from templates are owned by the Pod that triggered them and are removed with it. A manually created ResourceClaim persists until you delete it, so it can be referenced from a Deployment template across rollouts — at the cost of all replicas sharing the same devices.

### Scheduling and the Claim Lifecycle

The lifecycle has five observable stages:

1. The driver publishes ResourceSlices for each node with the devices it manages.
2. You apply a Pod that references a claim or template. For a template, the control plane creates a ResourceClaim in the Pod's namespace.
3. The scheduler evaluates the claim's requests against the available ResourceSlices. When it finds a match it writes the allocation into the claim's status and picks a node where the allocated devices are attached, then binds the Pod to that node.
4. The kubelet on the chosen node asks the driver's kubelet plugin to prepare the device. The plugin configures it and produces CDI specifications.
5. The container runtime injects the device into the container using those CDI specs. From inside the container the GPU appears as it would under the device plugin.

Two consequences matter operationally. First, a Pod whose claim cannot be satisfied stays Pending; the scheduler records the reason on the Pod and on the ResourceClaim. Second, the scheduler does not preempt DRA resources. If every GPU matching the class is in use, a higher-priority Pod cannot evict the holder; it waits until the device is released. Capacity planning for GPU nodes therefore has to be more deliberate than for CPU-bound workloads.

### Device Sharing and Per-Workload Configuration

Sharing in DRA is explicit. A single ResourceClaim that appears in `spec.resourceClaims` under one name can be referenced by the `resources.claims` list of several containers in the same Pod, and by other Pods that reference the same claim name. Every consumer receives the device, and the driver decides how concurrent access is arbitrated — for NVIDIA GPUs this is where MPS or time-slicing configuration applies.

Configuration is attached to the claim, not to the node. A claim's `spec.devices.config` accepts an opaque, driver-defined block identified by the driver name. The driver interprets those parameters; for the NVIDIA driver that is how per-workload time-slicing replicas or MPS settings are expressed. Because the configuration rides on the claim, a training Job and an inference Deployment on the same node can receive different device settings without touching node-level ConfigMaps.

### Preparing the Cluster: The NVIDIA DRA Driver

The NVIDIA DRA driver runs as a controller plus a per-node kubelet plugin. It publishes `gpu.nvidia.com`, `mig.nvidia.com`, and `vfio.gpu.nvidia.com` DeviceClasses and keeps ResourceSlices updated as devices are attached or reconfigured.

Install it with Helm from the Kubernetes SIG registry. Two values are important: `resources.gpus.enabled` must be accompanied by `gpuResourcesEnabledOverride=true`, and `nvidiaDriverRoot` must point at the directory containing the driver on the host — `/run/nvidia/driver` when the NVIDIA GPU Operator manages the driver, `/home/kubernetes/bin/nvidia` on GKE, and `/` for a plain node install.

Before installing, remove or disable the legacy `nvidia-device-plugin` DaemonSet on the GPU nodes. The driver's own documentation notes that GPU allocation cannot run alongside the standard device plugin until extended-resource support reaches General Availability, so the two should not compete for the same devices.

After installation, verify that the driver Pods are Running and that the DeviceClasses and ResourceSlices exist. At that point the cluster has shifted from counting GPUs to describing them.

## Code Examples

### Example 1: Inspect DeviceClasses and ResourceSlices

The first step on any DRA-enabled cluster is to read what the drivers have published.

```bash
# List the classes drivers and admins have registered
kubectl get deviceclasses

# Inspect the devices the NVIDIA driver advertises per node
kubectl get resourceslices -o yaml | grep -E "driver:|nodeName:|name:|memory:"
```

Expect a `gpu.nvidia.com` DeviceClass and one ResourceSlice per GPU node. Each device entry in the slice lists attributes such as the GPU product name and capacity such as memory.

### Example 2: Author a DeviceClass for an 80 GB Tier

This DeviceClass only admits NVIDIA GPUs whose reported memory is at least 40 GiB.

```yaml
apiVersion: resource.k8s.io/v1
kind: DeviceClass
metadata:
  name: gpu-large
spec:
  selectors:
  - cel:
      expression: >-
        device.driver == "gpu.nvidia.com" &&
        device.attributes["gpu.nvidia.com"].type == "gpu" &&
        device.capacity["gpu.nvidia.com"].memory.compareTo(quantity("40Gi")) >= 0
```

```bash
kubectl apply -f gpu-large-deviceclass.yaml
kubectl get deviceclass gpu-large -o yaml
```

The selector is validated by the API server, so a malformed CEL expression is rejected at apply time rather than at scheduling time.

### Example 3: Claim One GPU with a ResourceClaim

A ResourceClaim is the direct equivalent of a PersistentVolumeClaim: you create it and reference it by name.

```yaml
apiVersion: resource.k8s.io/v1
kind: ResourceClaim
metadata:
  name: trainer-gpu
  namespace: ml
spec:
  devices:
    requests:
    - name: gpu
      exactly:
        deviceClassName: gpu-large
        allocationMode: ExactCount
        count: 1
```

```bash
kubectl create namespace ml
kubectl apply -f trainer-gpu-claim.yaml
kubectl describe resourceclaim trainer-gpu -n ml
```

A claim created ahead of any Pod stays pending until a Pod references it. Once allocated, the `status.allocation.devices.results` section names the driver, pool, and device that were assigned.

### Example 4: Request a GPU per Pod with a ResourceClaimTemplate

For parallel Jobs, every replica needs a different GPU. A ResourceClaimTemplate generates one claim per Pod.

```yaml
apiVersion: resource.k8s.io/v1
kind: ResourceClaimTemplate
metadata:
  name: training-gpu
  namespace: ml
spec:
  spec:
    devices:
      requests:
      - name: gpu
        exactly:
          deviceClassName: gpu-large
          allocationMode: ExactCount
          count: 1
---
apiVersion: batch/v1
kind: Job
metadata:
  name: fine-tune
  namespace: ml
spec:
  completions: 4
  parallelism: 2
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: trainer
        image: nvcr.io/nvidia/pytorch:25.05-py3
        command: ["python", "train.py", "--epochs", "3"]
        resources:
          claims:
          - name: gpu
      resourceClaims:
      - name: gpu
        resourceClaimTemplateName: training-gpu
```

```bash
kubectl apply -f training-job.yaml
kubectl get resourceclaims -n ml
kubectl get pods -n ml -o wide
```

Two Pods run at a time, and each carries its own generated ResourceClaim. The claim name is derived from the Pod name, so generated claims are easy to correlate with their Pods.

### Example 5: Share One GPU Between Two Containers

Shared access uses a single named claim entry referenced by several containers. This pattern is common for a training container paired with a sidecar that reads GPU telemetry.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: shared-gpu-pod
  namespace: ml
spec:
  resourceClaims:
  - name: shared-gpu
    resourceClaimName: trainer-gpu
  containers:
  - name: trainer
    image: nvcr.io/nvidia/pytorch:25.05-py3
    command: ["python", "train.py"]
    resources:
      claims:
      - name: shared-gpu
  - name: telemetry
    image: nvcr.io/nvidia/dcgm-exporter:4.2.0-4.1.0
    resources:
      claims:
      - name: shared-gpu
```

```bash
kubectl apply -f shared-gpu-pod.yaml
kubectl get pod shared-gpu-pod -n ml -o wide
kubectl exec -n ml shared-gpu-pod -c trainer -- nvidia-smi -L
```

Both containers see the same physical device because both reference the same claim entry. If you referenced a ResourceClaimTemplate instead, each Pod would receive a different device.

### Example 6: Diagnose a Pending Claim

When a Pod does not start, work down the chain: Pod, then claim, then slice.

```bash
# Why is the Pod pending?
kubectl describe pod -n ml -l job-name=fine-tune | sed -n '/Events/,$p'

# What does the claim say?
kubectl describe resourceclaims -n ml | sed -n '/Status/,$p'

# Do matching devices actually exist on any node?
kubectl get resourceslices -o wide
kubectl get deviceclass gpu-large -o jsonpath='{.spec.selectors[0].cel.expression}'
```

Typical causes are a selector that excludes every device (wrong attribute key, or capacity expressed in the wrong unit), a cluster where the driver is installed but its kubelet plugin Pods are not Running on the GPU node, and simple exhaustion — every matching GPU is allocated to another claim.

## Key Insights

- **Claims are objects, not requests.** Because allocation is recorded in the ResourceClaim status, you can audit which Pod holds which physical GPU with ordinary `kubectl` commands instead of querying a vendor daemon.
- **No preemption for DRA resources.** The scheduler will not evict a GPU holder to make room for a higher-priority Pod. If you rely on priorities for GPU work, pair DRA with queueing (for example Kueue) rather than assuming preemption will free capacity.
- **Template for replicas, named claim for sharing.** Using a ResourceClaimTemplate with `parallelism: 2` gives you two GPUs; referencing one named ResourceClaim gives you two Pods fighting over one GPU. Pick deliberately.
- **Template claims die with their Pod; manual claims do not.** A manually created claim survives Pod deletion and can be referenced again. Delete it explicitly when you are finished, otherwise the allocated device stays reserved.
- **Do not run the device plugin and the DRA driver on the same GPU node.** Until extended-resource support is generally available, the two mechanisms advertise the same hardware and will conflict.
- **Check `nvidiaDriverRoot` first.** The most common installation failure on managed clusters is a driver root that does not match where the host driver lives, which leaves ResourceSlices empty even though the driver Pods are healthy.
- **Everything is schedulable, nothing is bin-packed.** DRA allocation is driven by node placement and device matching; the scheduler's scoring is not capacity-aware for device sharing. If you use time-slicing, the advertised capacity will not reflect contention — monitor actual GPU utilization instead.

## Next Steps

- Review the [Kubernetes autoscaling guide](../../guides/kubernetes-autoscaling-guide.md) to connect GPU demand with node autoscaling.
- Read [Kubernetes scheduling and placement guide](../../guides/kubernetes-scheduling-and-placement-guide.md) for taints, affinity, and topology considerations around accelerator nodes.
- Study the [Advanced Kubernetes syllabus](../../syllabi/advanced-kubernetes-syllabus.md) for the surrounding platform-engineering context: admission control, operators, and supply chain security.
- Explore the [Kubernetes storage and persistent volumes cheatsheet](../cheatsheets/kubernetes-storage-and-persistent-volumes-cheatsheet.md) to see how claims, classes, and API-driven provisioning work for storage.
- For clusters that run the NVIDIA GPU Operator, migrate the device plugin to the operator-managed DRA driver through the `GPUCluster` resource.

## Conclusion

You have moved GPU allocation on Kubernetes from counting devices to claiming them. You installed the NVIDIA DRA driver, inspected the ResourceSlices it publishes, authored DeviceClasses with CEL selectors, created a ResourceClaim and a ResourceClaimTemplate, shared one allocation across two containers, and learned how to trace a pending Pod back to a selector or a saturated pool. The object model is deliberately parallel to storage — classes, claims, templates — which makes the mental model transfer directly, while the CEL-based selectors and per-claim configuration are what make DRA a genuine step up from the device plugin API.
