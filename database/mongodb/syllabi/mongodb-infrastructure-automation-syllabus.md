---
title: "MongoDB Infrastructure Automation and Platform Engineering Syllabus"
description: "A comprehensive 12-week advanced curriculum for platform engineers and site reliability engineers covering MongoDB infrastructure automation as code — the Atlas Administration API, the mongodbatlas Terraform provider, the Atlas Kubernetes Operator, GitOps workflows, topology and network provisioning, access and key management, backup and disaster recovery automation, self-managed Ops Manager automation, rolling upgrade orchestration, and CI/CD guardrails with policy as code."
category: "database"
technology: "mongodb"
difficulty: "advanced"
type: "syllabus"
locale: "en"
---

# MongoDB Infrastructure Automation and Platform Engineering Syllabus

## Overview

This 12-week advanced syllabus is designed for platform engineers, infrastructure engineers, and site reliability engineers who already run MongoDB in production and now need to provision, change, and protect it through automation instead of the console. Rather than teaching queries or data modeling, the course treats MongoDB as an infrastructure surface: everything about a deployment — projects, clusters, database users, network access rules, backup policies, alert configurations, and upgrade sequencing — is expressed as code, reviewed like code, and reconciled continuously by a control loop that removes configuration drift.

The curriculum tracks the work of a platform team that is moving a hand-managed MongoDB estate into an automated operating model. Learners begin with the control plane concepts (declarative versus imperative changes, control plane versus data plane, idempotency, and the tooling landscape across Atlas, Ops Manager, and the official CLIs), then work outward through every layer they will have to automate: the Atlas Administration API, the `mongodbatlas` Terraform provider, the Atlas Kubernetes Operator under Argo CD or Flux, cluster topology and multi-region deployment blueprints, database user and credential lifecycle, network isolation with PrivateLink and peering, backup and restore with scheduled recovery drills, self-managed automation agents in Ops Manager, feature compatibility version aware upgrade orchestration, and finally CI/CD pipelines that plan on pull request, apply on merge, and enforce guardrails with policy as code. Each module pairs the conceptual model with hands-on labs on real tooling, and every lab is written so that it can be re-applied without manual console clicks.

By the end of this course, learners will be able to express a complete MongoDB deployment as versioned infrastructure, import an existing estate into state without downtime, keep environments consistent through reusable modules, rotate credentials and network rules automatically, automate backup verification and disaster recovery drills, sequence rolling upgrades safely across replica sets and sharded clusters, and instrument a delivery pipeline that blocks unsafe changes before they reach production while producing audit evidence for every applied change.

## Curriculum

### Module 1: Platform Automation Foundations (Week 1)

- **Why infrastructure as code for a database platform**
  - Console-driven changes: fast on day one, unreviewable and unreproducible by quarter two
  - Configuration drift as a silent reliability and security risk
  - Declarative intent versus imperative scripts, and why idempotency is the dividing line
  - The blast radius argument: a bad Terraform plan versus a bad afternoon in the UI

- **Control plane and data plane mental model**
  - The MongoDB control plane: cluster metadata, users, network rules, backup policies
  - The data plane: mongod processes, storage, replication, sharded routing
  - Which changes are metadata-only (fast, reversible) and which touch the data plane (hours, risky)
  - Reconcilers: how a desired-state document becomes converged reality

- **The automation tooling landscape**
  - MongoDB Atlas Administration API (formerly Cloud Manager API) and its OpenAPI specification
  - Atlas CLI and `mongodbatlas` Terraform provider as API clients
  - Atlas Kubernetes Operator as a reconciler inside a cluster
  - Ops Manager automation and the Automation Config for self-managed deployments
  - Community Ansible collections and `mongosh` administrative scripting

- **Operating model and ownership**
  - Environment tiers: development, staging, production, and what must differ between them
  - Repository layout for a platform workspace: modules, environments, state, pipelines
  - Ownership, tagging, and cost allocation as first-class infrastructure attributes
  - Change review workflow: who approves a production apply and what must be in the diff

### Module 2: Automating the Atlas Administration API (Week 2)

- **API foundations**
  - Organization, project, and cluster hierarchy as resource paths
  - API key model: organization keys versus project keys, scopes, least privilege
  - Digest authentication, base URLs, versioning, and response envelopes
  - Rate limits, pagination (`itemsPerPage`, `pageNum`), and backoff strategy

- **Client design for infrastructure automation**
  - Generating typed clients from the OpenAPI specification
  - Idempotent wrapper functions: get-or-create, update-or-noop
  - Retry policy: which status codes are safe to retry, and why POST is not always unsafe
  - Structured logging and correlation identifiers for every mutating call

- **Access lists and IP allowlist automation**
  - Managing `accessListEntries` for projects and organizations
  - Temporary entries: TTL fields for break-glass access with automatic expiry
  - Detecting stale or overly broad entries and reconciling them to policy
  - Handling the "current IP must be allowed" bootstrap problem safely

- **Events, audit, and inventory**
  - Organization and project event streams as the audit trail for automation
  - Polling events to detect out-of-band console changes
  - Building a resource inventory report from API listings
  - Alert configuration endpoints as code-defined monitoring

### Module 3: Terraform with the mongodbatlas Provider (Week 3)

- **Provider setup and authentication**
  - `mongodbatlas` provider blocks, version pinning, and credential sources
  - Service account versus API key authentication and where secrets live
  - Region, base URL, and multi-organization provider aliases
  - Validating provider configuration in CI without applying

- **Core resources and data sources**
  - Projects, clusters, database users, IP access lists, and project settings
  - Advanced cluster shape: `replication_specs`, `region_configs`, instance sizes
  - Data sources for existing resources and for attribute lookups
  - Reading back computed attributes: connection strings from the console, not from state

- **State management and importing existing estate**
  - Remote backend, state locking, and why the state file is a secret
  - `terraform import` for clusters, projects, and users already in production
  - Import blocks and `terraform plan -generate-config-out` for bulk adoption
  - Verifying a clean plan after import — the only proof that adoption is complete

- **Module design and lifecycle control**
  - Composing reusable modules with a small, opinionated variable surface
  - `ignore_changes`, `prevent_destroy`, and replacement-only attributes
  - Avoiding accidental cluster replacement: which fields force a new cluster
  - Plan review etiquette: reading a plan for data-plane impact, not just line count

### Module 4: Kubernetes Operator and GitOps Delivery (Week 4)

- **Atlas Kubernetes Operator fundamentals**
  - Custom resources: `AtlasProject`, `AtlasCluster`, `AtlasDatabaseUser`, `AtlasBackupSchedule`
  - Namespaced versus cluster-scoped operator deployment and watch permissions
  - Referencing credentials through Kubernetes Secrets and the operator's own secret store
  - Adoption annotations for existing Atlas projects and clusters

- **GitOps control loop**
  - Argo CD or Flux as the reconciler of the operator's manifests
  - Sync waves and ordering: project, then cluster, then users and access rules
  - Prune and self-heal semantics against Atlas resources that Terraform also owns
  - Choosing one owner per resource — never split ownership between Terraform and the operator

- **Multi-cluster and multi-tenant patterns**
  - One operator managing many Atlas projects across environments
  - Namespace-per-tenant isolation and per-team resource quotas
  - Cross-region Kubernetes clusters as platform tiers
  - GitOps promotion: same chart, different values per environment

- **Failure modes in cluster reconciliations**
  - Stuck `AtlasCluster` status conditions and how to read them
  - Finalizers blocking deletion and the manual unblock procedure
  - Drift caused by console edits and how the operator reverses it
  - Handling cluster state transitions during upgrades

### Module 5: Topology and Deployment Blueprints as Code (Week 5)

- **Describing topology declaratively**
  - Replica set versus sharded cluster as resource shapes, not manual choices
  - `replication_specs` with per-region `region_configs` and priority
  - Read preference, write concern, and read concern as versioned defaults
  - Provider, region, and instance size mapping per environment tier

- **Multi-region and zonal design**
  - Zone sharding expressed through publish/subscribe and shard key ranges
  - Latency tolerance: where the analytics and operational reads live
  - Voting member placement and election behavior under regional failure
  - Blue-green topology for regional migrations

- **Sizing, scaling, and cost controls**
  - Auto-scaling policies for compute and storage, and their cold start cost
  - Choosing tier boundaries so scaling events stay predictable
  - Provisioned IOPS and throughput for noisy workloads
  - Cost guardrails: budgets, cluster tier ceilings, and non-prod shutdown schedules

- **Blueprints per environment**
  - One module, three value files: dev single node, staging three-node, production multi-region
  - Feature-flagging optional infrastructure: search nodes, time series, private endpoints
  - Documenting topology decisions alongside the code that encodes them
  - Testing a blueprint with a throwaway project before promoting it

### Module 6: Identity, Access, and Key Lifecycle Automation (Week 6)

- **Users, roles, and least privilege as code**
  - Per-application database users created by automation, never by hand
  - Built-in roles versus custom roles defined declaratively
  - Scope discipline: database-level versus cluster-level privileges
  - Deprecating users: disable, verify, delete, and record why

- **Credential lifecycle**
  - Generated passwords returned only at creation time — capture, store, and never re-read
  - Rotation workflow: create successor, deploy consumer, revoke predecessor
  - Integration with external secret stores and secret sync mechanisms
  - Break-glass credentials with expiry and audit review

- **Federation and enterprise identity**
  - OIDC and SAML federation for human access, API keys for automation
  - LDAP and X.509 client certificate authentication in self-managed clusters
  - Organization-level roles versus project-level roles
  - Access reviews generated from API state rather than spreadsheets

- **Encryption keys**
  - Customer-managed key configuration expressed as infrastructure
  - Key rotation procedures and the dependency graph between key vault, cluster, and backups
  - What breaks when a key is disabled — and how to rehearse that failure
  - Separating key management ownership from cluster ownership in the code layout

### Module 7: Network Isolation and Connectivity Automation (Week 7)

- **Network access control as code**
  - Project IP access lists versus organization-level policies
  - CIDR hygiene, duplicate detection, and rejecting `0.0.0.0/0` in production plans
  - Peering and PrivateLink resources owned by the same repository as the cluster
  - DNS considerations for private endpoints and their automation

- **Private connectivity provisioning**
  - AWS PrivateLink, Azure Private Link, and GCP Private Service Connect resources
  - Request, approval, and status transitions as reconcilable state
  - Network containers and their region inheritance rules
  - Connectivity validation jobs that run after apply and fail the pipeline on timeout

- **Multi-cluster and on-premises hybrid patterns**
  - Peered VPCs shared between application and database accounts
  - Ops Manager hosted clusters on Kubernetes with self-managed networking
  - Transit gateway and hub-and-spoke topologies in code
  - On-premises automation agents and their outbound-only network requirements

- **Drift, drift, drift**
  - Console-added allowlist entries as the most common drift class
  - Scheduled reconciliation jobs and how they report rather than silently fix
  - Detecting a deleted peering connection before customers do
  - Network change approvals and emergency access expiry checks

### Module 8: Backup, Restore, and Disaster Recovery Automation (Week 8)

- **Backup policies as code**
  - Snapshot schedules, retention windows, and point-in-time window width
  - Cross-region snapshot copies and their storage cost trade-offs
  - Atlas backup schedules versus self-managed filesystem or blockstore snapshots
  - Policy drift between environments and why production must be the strictest

- **Restore automation**
  - Restore jobs driven from the API: tool, target project, and target cluster
  - Restoring into a scratch project for validation instead of over production
  - Choosing a point in time from a known-good marker
  - Verifying a restore: row counts, collection checksums, index presence

- **Scheduled recovery drills**
  - A pipeline that restores the latest snapshot every week and asserts invariants
  - Recording restore duration as a tracked reliability metric
  - Failing loudly when a backup is missing or older than its schedule allows
  - Rehearsing the "cluster lost, restore from archive" scenario end to end

- **Disaster recovery architecture**
  - RPO and RTO framed as code-enforced policy, not aspiration
  - Regional failover: promoting a member, moving the primary, and the operator's role
  - Protecting against operator error: delete protection, termination protection, and approvals
  - Runbook automation that executes the drill while a human watches the log

### Module 9: Configuration Management for Self-Managed Fleets (Week 9)

- **Ops Manager automation fundamentals**
  - Automation agents and the automation configuration document
  - Projects, hosts, and deployment items as managed resources
  - Rolling restarts driven by automation rather than by hand
  - Reading the automation status and failure reasons programmatically

- **Templating mongod configuration**
  - Generating `mongod.conf` from a single source of truth per role
  - Replica set configuration, keyFile and TLS material distribution
  - WiredTiger cache sizing, storage engine options, and NUMA awareness
  - Preserving host-specific overrides without forking the template

- **Fleet-wide administrative operations**
  - `mongosh` scripts for verified, idempotent administrative actions
  - Draining a host, stepping down a primary, and awaiting a healthy state
  - Index builds coordinated across a fleet with rolling execution
  - Auditing fleet configuration against an expected baseline

- **Containerized and Kubernetes-hosted MongoDB**
  - StatefulSets, persistent volumes, and replica set bootstrap scripting
  - Operator-managed versus operatorless self-managed deployments
  - ConfigMap and secret updates that require a deliberate restart
  - Backup and restore for containerized deployments

### Module 10: Upgrade Orchestration and Version Lifecycle (Week 10)

- **Version lifecycle management**
  - Tracking available MongoDB versions and upcoming end-of-life dates
  - Pinning versions in code versus floating to latest — and the failure each causes
  - Pre-provisioning read-only staging upgrades from production snapshots
  - Deprecation notices as pipeline warnings, not calendar reminders

- **Feature compatibility versions**
  - Why the fast path requires raising the feature compatibility version explicitly
  - Ordering: binary upgrade, then feature compatibility version, then new features
  - Downgrade constraints and their planning consequences
  - Verifying compatibility version state across every node after the step

- **Rolling upgrade procedure and automation**
  - Replica sets: secondary first, then step down primary, then upgrade the last node
  - Sharded clusters: config servers, then mongos routers, then shards
  - Automating health gates between every node so a stuck member halts the rollout
  - Rollback plan when a secondary fails to rejoin after upgrade

- **Canary and blue-green upgrades**
  - Choosing the canary: least critical shard, least critical region, or a cloned cluster
  - Shadow traffic and latency comparison across versions
  - Cutover by connection string change versus replica set reconfiguration
  - Post-upgrade verification: driver compatibility, plan regressions, error rates

### Module 11: CI/CD Pipelines, Policy, and Platform Observability (Week 11)

- **Pipeline architecture for database infrastructure**
  - Plan on pull request, apply on merge, with manual approval on production
  - Terraform Cloud, Atlantis, or a self-hosted runner with state locking
  - Credential scoping: read-only plan tokens versus write-only apply identities
  - Ephemeral review environments that are destroyed after every pull request

- **Policy as code and guardrails**
  - Open Policy Agent or Conftest rules over the Terraform plan JSON
  - Blocking public network access, oversized tiers, and missing backup policies
  - Required tags and ownership policy enforced before merge
  - Break-glass workflow: how a human bypasses a guardrail and leaves a record

- **Secrets and supply chain hygiene**
  - Short-lived credentials and OIDC federation instead of long-lived keys
  - Encrypting state and locking down backend access
  - Pinning provider and module versions with automated update pull requests
  - Verifying container images and CLI binaries used by the pipeline

- **Observability of the platform itself**
  - Alert configurations deployed as code alongside the cluster
  - Platform SLOs: convergence time, drift count, restore drill success rate
  - Dashboards for ownership, cost, and lifecycle status across the estate
  - Incident runbooks stored next to the automation that implements them

### Module 12: Capstone Project — An Automated MongoDB Platform Blueprint (Week 12)

- **Project scope**
  - Build a complete, reproducible platform repository for a realistic MongoDB estate
  - Choose the domain: a public API backend, a multi-tenant SaaS, or an analytics platform
  - Deliverable: modules, environment definitions, pipeline, drill automation, documentation

- **Required deliverables**
  - Terraform modules for projects, clusters, users, network access, and backup policies
  - Three environment definitions sharing one module with different values
  - Adoption plan for at least one pre-existing cluster, ending in a clean plan
  - GitOps or pipeline configuration that plans on pull request and applies on merge
  - Policy-as-code rules that reject at least three unsafe configurations
  - Automated restore drill and upgrade runbook with health gates
  - Prevent-destroy protections and an expiry-based break-glass access path

- **Evaluation focus**
  - Idempotency: a second apply produces no changes, repeatedly
  - Reversibility: every parameter has a plan for how it would be changed back
  - Least privilege across API keys, database users, and pipeline identities
  - Evidence of drift detection working on a deliberately introduced console change
  - Clarity of documentation: a new team member can apply the stack from the repository alone

## Final Project

The final project is a complete automation blueprint for a MongoDB platform, built across the last two weeks of the course. Learners select a realistic scenario — a public API backend, a multi-tenant SaaS product, or an analytics platform — and deliver a repository that can stand up and operate the estate without console clicks: reusable Terraform modules for projects, clusters, database users, network rules, and backup policies, three environment definitions sharing one module, a successful adoption path for one pre-existing cluster that ends with an empty plan, a pipeline that plans on pull request and applies on merge under approval, policy-as-code rules that reject public network access and oversized non-production tiers, an automated weekly restore drill that fails loudly when a backup is missing, and an upgrade runbook whose health gates stop the rollout if a member fails to rejoin. Learners demonstrate the full lifecycle live: introduce drift in the console, watch the pipeline detect and correct it, then trigger a restore drill and a rolling upgrade while the automation narrates its progress. A written operations guide accompanies the repository, explaining every guardrail, every protection flag, and what an on-call engineer should do when the automation refuses to proceed.

## Assessment Criteria

- **Assignments**: Ten hands-on lab assignments (one per module from Week 1-11) evaluated on idempotency, correct use of the specific automation mechanism taught, and the absence of console steps in the recorded procedure. Weekly quizzes verify conceptual understanding of the control plane, state management, reconciliation, and upgrade ordering.
- **Final Project**: Evaluated on completeness and reusability of the modules, a reproducible second apply with no changes, demonstrated drift detection, least-privilege credential design, working restore drill automation, correct upgrade sequencing with health gates, and the quality of the written operations guide.
- **Participation**: Peer review of one other learner's platform repository, focused on module interface design, guardrail coverage, and the reviewability of the resulting plans.

## References

- MongoDB Documentation: Atlas Administration API — https://www.mongodb.com/docs/atlas/api/
- MongoDB Documentation: Atlas CLI — https://www.mongodb.com/docs/atlas/cli/current/
- Terraform MongoDB Atlas Provider — https://registry.terraform.io/providers/mongodb/mongodbatlas/latest/docs
- MongoDB Documentation: Atlas Kubernetes Operator — https://www.mongodb.com/docs/atlas/atlas-kubernetes-operator/
- MongoDB Documentation: Ops Manager Automation — https://www.mongodb.com/docs/ops-manager/current/core/automation/
- MongoDB Documentation: Cloud Backup and Snapshot Scheduling — https://www.mongodb.com/docs/atlas/backup/cloud-backup/overview/
- MongoDB Documentation: Private Link and Peering Connections — https://www.mongodb.com/docs/atlas/security-private-link/
- MongoDB Documentation: Production Notes — https://www.mongodb.com/docs/manual/administration/production-notes/
- MongoDB Documentation: setFeatureCompatibilityVersion — https://www.mongodb.com/docs/manual/reference/command/setFeatureCompatibilityVersion/
- Argo CD Declarative GitOps Continuous Delivery — https://argo-cd.readthedocs.io/
- Open Policy Agent Documentation — https://openpolicyagent.org/docs/latest/
- MongoDB University Courses — https://learn.mongodb.com/
