---
title: "Kubernetes Data Platform Engineering Syllabus"
description: "A 12-week advanced curriculum for building and running a data platform on Kubernetes: storage for data workloads, Kafka and Strimzi streaming, Spark and Flink operators, Trino SQL analytics, lakehouse table maintenance, workflow orchestration, gang scheduling and quotas for data teams, pipeline observability, and cost engineering."
category: "devops"
technology: "kubernetes"
difficulty: "advanced"
type: "syllabus"
locale: "en"
---

# Kubernetes Data Platform Engineering Syllabus

## Overview

Most Kubernetes curricula teach you to run stateless services: a Deployment behind a Service, a rolling update, an HPA. A data platform breaks nearly every assumption behind that model. Brokers hold state on disk and rebalance when a pod moves. Spark drivers coordinate hundreds of short-lived executors that all start at once and all fail if one is rejected. Streaming jobs must checkpoint to durable storage and resume from the exact offset. Analytics engines want long-lived workers with heterogeneous memory profiles. Everything is throughput-bound, most of the money is spent in object storage and compute minutes, and the failures are silent — a pipeline that stopped producing fresh rows still reports healthy pods.

This syllabus is twelve weeks of engineering for that world. It is not a Kafka course or a Spark course; those exist elsewhere. It is the platform layer underneath them: the storage classes, operator patterns, scheduling policy, quota model, observability model, and lifecycle automation that let several data teams share one cluster without one team's backfill starving another team's ingestion.

The sequencing follows the platform you would actually build. Weeks 1–2 establish the physical substrate — node pools, storage classes, local NVMe scratch, and the cost model that comes with them. Weeks 3–5 add the ingestion and batch engines, each taught as an operator-driven workload with its own state machine rather than as a CLI you run by hand. Weeks 6–8 move up the stack to stream processing, SQL serving, and lakehouse tables, where correctness depends on compaction, checkpointing, and catalog behavior as much as on YAML. Weeks 9–12 are the operational half, and they are where most real platforms fail: orchestration and backfills, gang scheduling and fairness between teams, pipeline-level observability that measures data rather than pods, and the cost engineering that keeps a shared platform economically viable.

Every module ends in a lab performed on a real cluster with real object storage — kind or k3s for Modules 1–2 where the exercises are about scheduling mechanics, and a managed cluster (EKS, GKE, or AKS) from Module 3 onward, because CSI drivers, node pool taints, and object storage identity behave differently there. Learners never use `kubectl exec` plus a manual `spark-submit` to get work done. Operators, custom resources, and Git-managed configuration are the only supported path, which is what production requires.

## Curriculum

### Module 1: The Data Platform as a Kubernetes Product (Week 1)

- **Why data workloads are a different platform problem**
  - Stateful coordination versus stateless replication: what a broker, a driver, and a coordinator each need from the scheduler
  - Start-up and shutdown asymmetry: a 400-executor batch wave and a 12-hour streaming job have opposite scheduling needs
  - Failure semantics: pod restarts are cheap for a web tier and expensive for a Spark driver
- **The operator pattern as the platform interface**
  - Why every data service on Kubernetes is shipped as a CRD plus a controller
  - Reading an operator's status conditions instead of guessing from pod state
  - Version upgrade paths: CRD conversion, webhook validation, and operator-led rolling restarts
- **Reference architecture**
  - Layer map: ingestion, processing, serving, orchestration, governance
  - Node pool topology: general, memory-optimized, local-NVMe scratch, spot for batch
  - Namespace and ownership model that mirrors team boundaries rather than tool boundaries
- **Lab**: bootstrap a cluster with three node pools (one tainted for batch), deploy a single operator, and document every layer of the platform you intend to build with the resource, quota, and observability decisions you have deferred

### Module 2: Storage and Node Substrate for Data Workloads (Week 2)

- **Object storage as the system of record**
  - Why object storage, not a PVC, holds checkpoints, table data, and shuffle spill in an elastic platform
  - Workload identity for bucket access: IRSA, Workload Identity, or managed identity — never static keys in a Secret
  - Request patterns that matter: many small GETs versus large sequential reads, and how each one shows up as latency
- **Block and file storage where it is genuinely needed**
  - CSI drivers, StorageClasses, `volumeBindingMode: WaitForFirstConsumer`, and topology constraints
  - Reclaim policies and the orphaned-volume bill nobody notices for three months
  - Volume expansion behavior per driver, and why resizing a StatefulSet PVC still needs a rolling restart
- **Local NVMe as scratch space**
  - Ephemeral volumes, hostPath risks, and using local PVs or the operator's built-in scratch support
  - Shuffle and spill placement: the single largest performance lever for Spark and Flink
  - Sizing scratch capacity from expected shuffle volume instead of from node size
- **Cost model of the substrate**
  - Per-GB-month math for storage classes versus per-request cost for object storage
  - Spot and preemptible pools: interruption handling for batch, and why they are wrong for brokers
- **Lab**: provision two StorageClasses (network-attached and local), write a checkpoint from a sample job to object storage, then evict the pod mid-run and prove the job resumes from the checkpoint

### Module 3: Streaming Ingestion with Kafka on Kubernetes (Week 3)

- **Strimzi as the cluster's Kafka control plane**
  - `Kafka` and `KafkaNodePool` resources: separating broker pool identity from broker configuration
  - KRaft mode: controller quorum sizing, and the operational consequences of no ZooKeeper
  - Listener design: internal TLS, external access for cross-cluster consumers, and listener authentication
- **Broker storage and identity**
  - Per-broker PVC templates, storage class choice, and why broker storage should never be on spot nodes
  - Rack awareness and topology spread constraints so replicas do not share a node or zone
  - Rolling restarts, `strimzi.io/manual-rolling-update`, and what Cruise Control does to rebalance after one
- **Capacity and topic design**
  - Replication factor, `min.insync.replicas`, and the availability-versus-durability trade
  - Partition count as a one-way decision: consumer parallelism ceiling, rebalance cost, metadata load
  - Retention by time versus by size, and tiered storage for long retention without unbounded local disk
- **Lab**: run a three-broker KRaft cluster with rack-aware placement, create a topic with a deliberate durability policy, then kill a broker during sustained producer traffic and verify zero data loss plus no consumer outage

### Module 4: Reliable Streaming Operations (Week 4)

- **Schema and contract management**
  - Schema Registry deployment, compatibility modes (backward, forward, full), and the migration cost of getting it wrong
  - Subject naming strategy and evolution rules that survive a team rename
- **Consumer reliability**
  - Consumer groups, partition assignment, and why a slow consumer is an availability incident
  - Offset commit strategies and the reproducibility cost of at-least-once processing
  - Lag as the primary SLI, with alert thresholds derived from consumption rate rather than a fixed number
- **Cross-cluster and disaster recovery**
  - MirrorMaker 2 topology choices: active-passive, active-active, and the offset translation problem
  - Failover runbooks: DNS or client endpoint switch, lag verification, and reconciliation of duplicate windows
  - Backup strategy for topic metadata and consumer offsets, not just message data
- **Lab**: build an active-passive mirror to a second cluster, publish a schema-incompatible message to prove the registry blocks it, then execute a failover drill and document the measured data gap

### Module 5: Batch Processing with Spark on Kubernetes (Week 5)

- **The Spark Kubernetes Operator**
  - `SparkApplication` and `ScheduledSparkApplication` resources: image, main resource, arguments, and restart policy
  - Driver lifecycle: what happens to executors when the driver pod dies, and how to bound the blast radius
  - Pod templates for executors — node selectors, tolerations, scratch mounts, and sidecar injection
- **Scheduling hundreds of pods at once**
  - Dynamic allocation versus fixed executor counts in a shared cluster
  - Gang scheduling: why a partially started job wastes more money than a queued one
  - Queueing through Kueue or Volcano hints, and the preemption risk long jobs accept
- **Shuffle and spill engineering**
  - Local disk shuffle versus a remote shuffle service; measuring which one your job actually needs
  - Executor memory model: overhead, off-heap, and the OOMKilled diagnosis that is almost never about heap size alone
  - Adaptive query execution and partition sizing to keep task counts indoors
- **Lab**: run a join-heavy job on a spot node pool that survives executor preemption, then cut runtime materially by moving shuffle to local NVMe and tuning executor sizing — with the before/after numbers recorded

### Module 6: Stream Processing with Flink (Week 6)

- **The Flink Kubernetes Operator**
  - `FlinkDeployment` and `FlinkSessionJob` resources, job upgrade modes (`stateless`, `savepoint`, `last-state`)
  - Checkpoint storage on object storage: interval, timeout, and the incremental checkpoint threshold
  - High availability: leader election via ConfigMaps, JobManager failover, and the recovery time budget
- **State and exactly-once semantics**
  - Keyed state, state backends (hashmap on heap versus RocksDB with local disk), and state size growth over months
  - Two-phase-commit sinks versus idempotent upserts: choosing per destination system
  - Watermarks, allowed lateness, and the operational meaning of a stalled watermark
- **Autoscaling and observability hooks**
  - The built-in autoscaler, metrics-based decisions, and the cold-start cost after scale-up
  - Backpressure detection and what it tells you about downstream capacity
- **Lab**: deploy a stateful job with RocksDB state, take a savepoint, upgrade the job image with `last-state` restore, and prove exactly-once output by reconciling sink counts after an induced TaskManager failure

### Module 7: SQL Analytics Serving with Trino (Week 7)

- **Coordinator and worker topology**
  - Coordinator as a single point of failure: sizing, JVM heap, and why it must not colocate with workers
  - Worker pools per workload class (interactive versus ETL), separated by node pool and resource limits
  - Catalog configuration: Iceberg, Hive Metastore, JDBC, and the credential handling that avoids secrets in properties files
- **Query performance engineering**
  - Connector pushdown behavior and the predicates that silently disable it
  - Join distribution choices and the cost of a broadcast that does not fit
  - Resource groups for workload isolation, queueing, and per-team concurrency caps
- **Operating a shared SQL tier**
  - Query-level limits, spill-to-disk configuration, and the failure message that means "you need more worker memory"
  - Session property governance and a self-service experience that does not require cluster access
- **Lab**: stand up a coordinator with two worker pools, run the same analytical query against partitioned and unpartitioned data, and enforce a resource group that caps one team's concurrency without degrading another's latency

### Module 8: Lakehouse Tables and Maintenance Automation (Week 8)

- **Table format and catalog decisions**
  - Iceberg, Delta, and Hudi: snapshot isolation, hidden partitioning, and update support differences that matter operationally
  - Catalog options — Hive Metastore, REST catalog, Nessie, Polaris — and the atomic-commit guarantees each provides
  - Metadata layout on object storage, and why many small metadata files degrade planning time
- **The maintenance workload nobody schedules**
  - Small-file compaction: bin-packing strategy, target file size, and running it without holding a write lock for hours
  - Snapshot expiry and orphan file cleanup as CronJobs with correct retention policy
  - Manifest rewrites and their effect on query planning latency
- **Governance and lifecycle**
  - Partition evolution and the migration path for existing tables
  - Retention policy enforcement: legal hold, GDPR deletion, and the difference between "dropped" and "gone"
- **Lab**: ingest data with deliberately small files, measure planning latency before and after compaction, schedule compaction plus snapshot expiry as Kubernetes CronJobs, and show the object-storage cost delta

### Module 9: Orchestration and Data-Aware Scheduling (Week 9)

- **Choosing the orchestrator**
  - Argo Workflows for container-native DAGs; Airflow with `KubernetesExecutor` for ecosystem-heavy DAGs
  - Where the scheduler belongs: in-cluster versus external, and the blast radius of each
  - Resource requests on task templates: the most common cause of unschedulable pipelines
- **Backfills and idempotency**
  - Parameterized runs, partition-aware backfills, and the concurrency limits that stop a backfill from starving live traffic
  - Idempotent writes: merge-on-read keys, deterministic output paths, and re-run safety
  - Priority and preemption policy so a 90-day backfill never outranks an hourly critical job
- **Lineage and data contracts**
  - Emitting OpenLineage events from Spark, Flink, and Trino so column-level lineage is derivable
  - Data contracts as pipeline gates: schema, freshness, and volume assertions checked before promotion
- **Lab**: orchestrate a three-stage pipeline (ingest, transform, publish) with a partitioned backfill run, prove re-running a partition is idempotent, and capture lineage for the full graph

### Module 10: Scheduling, Quotas, and Multi-Tenancy for Data Teams (Week 10)

- **Gang scheduling and fair sharing**
  - Kueue `ClusterQueue`, `LocalQueue`, and cohort borrowing; Volcano for pod groups and queue fairness
  - Why a data platform needs quota admission rather than relying on ResourceQuota alone
  - Preemption: what a preempted Spark job must be able to survive, and how to make that true
- **Namespace and quota design**
  - One namespace per team, one namespace per environment, or both — with the RBAC and network policy consequences
  - `LimitRange` defaults so a missing request never becomes a node-wide incident
  - Quota headroom: the difference between a hard cap and a borrowable share
- **Noisy-neighbour control**
  - CPU throttling versus memory pressure: which one shows up as "the platform is slow"
  - Disk and network bandwidth as shared resources on data nodes, with cgroup-level limits where available
  - Node pool taints as the coarse but reliable isolation tool for brokers and drivers
- **Lab**: configure two ClusterQueues with borrowing, then run three simultaneous workloads (streaming, batch, ad-hoc SQL) and demonstrate fair sharing plus quota enforcement under contention

### Module 11: Observability That Measures Data, Not Pods (Week 11)

- **Pipeline SLIs**
  - Freshness, completeness, volume, distribution, and schema stability — and how each is computed
  - Turning a freshness SLI into an SLO with an error budget that drives alerting
  - Alerting on lag and watermark stall instead of on pod restart counts
- **Metrics and traces per engine**
  - Kafka: broker and consumer group metrics, under-replicated partitions, controller health
  - Spark: executor loss, spill, skew, and stage-level duration; Flink: checkpoint duration, backpressure, state size
  - Distributed traces for jobs and queries, and correlating them with the orchestration run ID
- **Data quality gates and incident response**
  - Assertions in the pipeline (row counts, null rates, referential checks) with fail-fast versus quarantine behavior
  - Runbooks for the four common incidents: no data, wrong data, late data, duplicate data
  - Post-incident review that ends in a test, a monitor, or an automated control — not a document
- **Lab**: instrument the platform, define two SLOs, deliberately introduce a late-arriving producer, and demonstrate that the freshness alert fires before a downstream consumer notices missing rows

### Module 12: Cost, Performance, and Lifecycle Engineering (Week 12)

- **Unit economics of a data platform**
  - Cost per GB ingested, per query, per pipeline run — and where attribution actually comes from
  - Labels, namespaces, and node-pool tagging as the three layers of cost attribution
  - The storage-versus-compute trade: retention, compaction frequency, and cache warmth
- **Right-sizing and elasticity**
  - Executor and worker sizing from measured utilization rather than habit
  - Spot strategy per workload class, with interruption budgets and checkpoint frequency set accordingly
  - Scale-to-zero for interactive endpoints and the cold-start budget users will tolerate
- **Lifecycle and upgrade engineering**
  - Operator, CRD, and engine upgrade order, with rollback criteria defined up front
  - Cluster lifecycle: node pool rotation, version skew, and draining a broker or driver safely
  - Platform roadmap artifacts: supported services, deprecation policy, and the on-call contract
- **Lab**: produce a cost model for the platform you built, identify the three largest spend drivers with evidence, implement one optimization, and measure both the cost reduction and the reliability impact

## Final Project

Learners build and operate a reference data platform that serves two internal teams from one cluster. The ingestion team owns a transactional event stream; the analytics team owns curated tables and a SQL surface. Both share the cluster, and neither is allowed to degrade the other.

The deliverable must include: a node pool and storage substrate with local NVMe scratch for shuffle and object storage for checkpoints and table data; a KRaft Kafka cluster managed by Strimzi with rack-aware placement, a durability policy, and a mirror to a second cluster for disaster recovery; a Spark batch layer that runs on spot capacity with gang scheduling and survives preemption; a Flink streaming layer with RocksDB state, savepoint-based upgrades, and exactly-once output to the lakehouse; an Iceberg lakehouse with a working catalog, scheduled compaction and snapshot expiry; a Trino serving tier with workload-isolated worker pools and resource groups; an orchestrated pipeline with a partitioned backfill and idempotent re-runs; quota policy that demonstrably prevents one team from starving the other; and observability that reports freshness against an SLO with runbooks for the four standard data incidents.

The platform must be reproducible from declarative configuration in Git, recoverable from a full-cluster loss with documented steps, and economically defensible: the learner presents unit cost per pipeline run and per query with the evidence behind the numbers.

## Assessment Criteria

- **Assignments**: Eleven hands-on labs, each submitted as reproducible manifests plus a short written analysis of what was measured and what failed. Graded on configuration correctness, whether the failure drill actually reproduced the failure, and quality of the reasoning about trade-offs.
- **Module Quizzes**: Short quizzes after Weeks 4, 8, and 12 covering streaming durability, table maintenance mechanics, and unit economics.
- **Final Project**: Evaluated on completeness of the layered architecture, correctness of stateful operations (checkpoint restore, savepoint upgrade, broker failover, backfill idempotency), strength of multi-tenancy controls (quota admission, gang scheduling, isolation evidence), operational maturity (SLO-backed alerting, runbooks, upgrade plan), and the credibility of the cost model. A passing platform keeps ingestion and streaming healthy while a large backfill runs, recovers a streaming job from a savepoint without data loss, and reports freshness and cost figures that reconcile with the underlying systems.
- **Peer Review**: One structured review of another learner's incident runbook, focused on whether the diagnosis path matches the failure mode.

## References

- Kubernetes documentation — workloads, scheduling, storage classes, and resource management
- Strimzi documentation — Kafka and KafkaNodePool resources, Cruise Control, and listener configuration
- Apache Spark on Kubernetes documentation and the Kubeflow Spark Operator reference
- Apache Flink Kubernetes Operator documentation — checkpointing, savepoints, and autoscaling
- Apache Iceberg documentation — table maintenance, compaction, and catalog options
- Trino documentation — resource groups, connector pushdown, and query tuning
- Kueue and Volcano documentation — ClusterQueue, cohort borrowing, and gang scheduling
- Apache Airflow KubernetesExecutor and Argo Workflows operator guides
- OpenLineage and data contract specification references
- The Data Engineering Cookbook, Martin Kleppmann's Designing Data-Intensive Applications, and Google's SRE Workbook on SLOs and error budgets
