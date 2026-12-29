---
title: "GitHub Actions AI Agent Automation and Agentic Delivery Syllabus"
description: "A 10-week advanced curriculum on running AI agents inside GitHub Actions as production infrastructure — trust boundaries and least-privilege tokens, event-driven dispatch and loop prevention, sandboxed tool access, verification gates and human oversight, context and prompt configuration, repository-specific evaluation, audit trails, adversarial hardening, and the cost model that decides whether an agent fleet is worth operating."
category: "devops"
technology: "github-actions"
difficulty: "advanced"
type: "syllabus"
locale: "en"
---

# GitHub Actions AI Agent Automation and Agentic Delivery Syllabus

## Overview

An agent in a pipeline is not a smarter step. It is a component that decides which tools to call, so everything a pipeline used to guarantee by construction — that the same input produces the same command, that a job can only touch what its token allows, that a failure is attributable to a commit — has to be re-established deliberately. Most teams discover this after their first incident: an agent action with `contents: write` triggered on `pull_request_target`, reading an untrusted issue body, opening a pull request that modifies its own workflow file.

This 10-week advanced syllabus treats agentic automation as delivery infrastructure with the same obligations as a release pipeline: explicit trust boundaries, least-privilege identity, verifiable output, an audit trail, and a cost that can be defended per unit of work. It assumes fluency with workflow syntax, `needs` graphs, matrices, OIDC, and environment protection rules — the mechanics are the prerequisite, the judgement is the course.

The curriculum is ordered by risk, not by capability. Weeks 1 and 2 establish the vocabulary and the permission model, because autonomy without a scoped token is simply an unreviewed deployment. Weeks 3 and 4 make the trigger surface and the execution sandbox explicit: what can start an agent, what the agent can reach, and how its output leaves the sandbox as a proposal rather than a push. Weeks 5 through 7 are the trust-building core — verification gates that the agent cannot weaken, context assembled as versioned configuration, and an evaluation harness built from the repository's own history so "it seems better" is replaced by a false-approval rate.

The final three weeks are what separates a demo from an operation: audit trails that reconstruct any merge from a run id, an adversarial pass that treats issue text and dependency documentation as hostile input, and a cost and capacity model that answers whether the fleet should exist at all. Graduates leave able to defend an autonomy tier in review: which paths may merge without a human, what the rollback is when an agent is wrong, how its permissions are revoked in under a minute, and what one resolved task costs.

## Curriculum

### Module 1: From Scripted Pipelines to Delegated Work (Week 1)

- **What an Agent Actually Is**
  - Three parts: a model that selects tool calls, a permissioned runtime that executes them, and a verifier that decides whether the result is acceptable — remove any one and the system is either a script or an unaudited actor
  - Why non-determinism is a deployment concern rather than a prompt concern: the same issue can produce two different diffs on consecutive runs
  - The difference between a workflow that calls a model once (classification, summarisation) and one that runs a loop over tools; only the latter needs the controls in this course
- **Autonomy Tiers**
  - Tier 0 — read and report: triage comments, labels, summaries, no write scope
  - Tier 1 — propose: agent opens a pull request, gates and a human decide
  - Tier 2 — apply under gates: auto-merge only for classified low-blast-radius paths with a passing verification stack
  - Tier 3 — act and roll back: unattended changes with a rehearsed revert path and a kill switch; the tier that requires everything in Weeks 5, 8 and 9
  - Blast-radius rule: the tier is chosen per path class, never per repository or per agent
- **Where Agents Do Not Belong**
  - Production data migrations, credential rotation, branch protection or workflow-file edits, and any change whose verification requires production evidence
  - Security review as a sole gate: an agent may add signal, it may not be the approving reviewer for its own change
  - The tasks that genuinely pay: issue triage, dependency and lockfile maintenance, test-gap filling against a coverage delta, documentation drift, log-based failure classification
- **Baseline Inventory**
  - Classify every existing workflow by its determinism requirement and its write scope; the result is the map of where an agent may be introduced
  - Recording the human baseline: how long triage takes today, how many dependency bumps land per month, what a revert costs
- **Hands-on Lab**: Produce an autonomy register for a sample repository — every workflow classified into a tier with its justification, the three candidate tasks ranked by measured human cost, and one task explicitly rejected with the reasoning written down

### Module 2: Trust Boundaries, Tokens, and Least Privilege (Week 2)

- **The Permission Model as the Primary Control**
  - Repository-level default of read-only `GITHUB_TOKEN`, with per-job escalation and a written justification for every scope in the diff
  - Scope minimisation by job: a triage job needs `issues: write` and nothing else; a review job needs `pull-requests: write` and `contents: read`
  - `id-token: write` as the only route to cloud and model-provider credentials — no long-lived API keys stored as repository secrets for agent use
- **The Untrusted-Input Boundary**
  - `pull_request_target` and `issue_comment` run in the base repository's context with a writable token; treating their event payload as attacker-controlled data
  - Never checking out fork code in a workflow that holds secrets or a write token; the two-stage pattern where a privileged `workflow_run` job consumes artefacts from an unprivileged one
  - `permissions: {}` at the top of the file as the default, then granting upward per job
  - Environment protection rules as the place where a secret is allowed to exist at all, so an unapproved run cannot read it
- **Agent Identity**
  - GitHub App installation tokens: scoped per installation, short-lived, and revocable in one place; why a personal access token on a bot account is an audit and offboarding liability
  - Distinguishing the agent's identity from any human's in commits, comments and run logs
  - What "no secrets in the agent's context" means when the agent can read files: secret scanning push protection, ignored paths, and never passing a token as an argument the model can echo
- **Hands-on Lab**: Take an over-permissioned agent workflow with a stored provider key and convert it — top-level `permissions: {}`, job-scoped grants, OIDC federation to the model provider, an App token minted per run, and a written token inventory table listing every credential, its lifetime, and its revocation procedure

### Module 3: Trigger Design and Event-Driven Dispatch (Week 3)

- **Entry Points and Their Trust Levels**
  - `issues.labeled` for triage; `issue_comment` with a parsed command (`/triage`, `/fix`) restricted by author association, team membership, or a label gate
  - `workflow_dispatch` with typed inputs for intentional runs; `repository_dispatch` for machine callers; `schedule` for maintenance sweeps
  - Why an unauthenticated comment must never be sufficient authorisation, and how label-based approval (`approved-for-agent`) gives a reviewable grant
- **Idempotency and Deduplication**
  - Keys derived from issue number plus comment id plus a content hash; skipping a run whose key was already processed
  - `concurrency` groups keyed on the issue or pull request number, with `cancel-in-progress` for superseded requests and without it for anything that writes
  - Re-run semantics: a manual re-run must be intentional and recorded, not a silent duplicate
- **Loop Prevention**
  - Events created by `GITHUB_TOKEN` do not trigger new workflow runs — the property the whole design leans on, and the reason an App token changes the picture
  - Detecting a recompute loop when an agent's own comment re-triggers triage; filtering on author, label, and a per-issue attempt counter
  - Per-actor and per-repository rate limits, plus a daily ceiling that fails closed
- **Dispatch Topology**
  - One workflow per job class rather than one workflow with branches on the event name: separate triggers, separate permissions, separate logs
  - Passing state between privileged stages through artefacts and job outputs instead of re-deriving it from the event
- **Hands-on Lab**: Build a label-gated `/fix` command handler with concurrency keyed on the issue, an idempotency key that survives re-runs, a rejection path for unauthorised commenters, and a test proving a bot-authored comment does not re-trigger the workflow

### Module 4: Sandboxes and Tool Access (Week 4)

- **The Execution Environment Is a Security Boundary**
  - Container jobs and devcontainer images so the agent's toolchain is the repository's toolchain, pinned by digest
  - Fresh workspace per run versus a restored snapshot: what persists, what must not
  - Installing from a lockfile only; treating an agent's `npm install <anything>` as an unreviewed supply-chain change
- **Tool Surfaces**
  - MCP servers and custom tools as explicit capability grants: read-only repository tools, search, build and test runners, with write tools allowlisted by name
  - Timeouts, output-size caps, and structured tool results so a chatty tool cannot exhaust the context window or the budget
  - Refusing tools that bypass the sandbox: direct pushes, registry publishing, cluster access
- **Egress Control**
  - Default-deny network policy with an allowlist for package registries, the model endpoint, and nothing else
  - What the proxy log proves that the agent transcript cannot, and retaining it alongside the run
- **Budgets as Technical Controls**
  - Step timeouts, job timeouts, turn caps, token ceilings and a wall-clock kill switch that cancels the job when exceeded
  - Disk and memory limits, and the failure mode where an agent fills the runner and the job dies without a diagnostic
- **Output as a Proposal**
  - The agent emits a patch — `git diff` or a `.patch` artefact — and a separate, permissioned stage applies it; provenance recorded in the pull request body
  - Artefact retention long enough to reproduce the exact diff that was reviewed
- **Hands-on Lab**: Build a container-job sandbox with deny-by-default egress, a read-only MCP toolset plus one write tool, turn and wall-clock budgets, and a patch-artefact handoff where the applying job holds the only `contents: write` grant

### Module 5: Verification Gates and Human Oversight (Week 5)

- **The Output Is a Claim Until Verified**
  - Re-run the repository's pre-existing suite: tests, type-check, lint, SAST, dependency and licence checks — never a suite the agent wrote for itself
  - Behavioural checks the agent cannot satisfy trivially: diff coverage against a baseline, mutation testing on touched files, contract tests on changed interfaces
- **Guarding the Guards**
  - An agent with write access must not be able to edit `.github/workflows/`, branch protection, CODEOWNERS, test configuration, or the coverage ratchet
  - Protected-path lists enforced by CODEOWNERS plus required reviewers, and a gate that fails when the diff touches a protected path outside its declared class
  - Why "the agent promised it only changed one file" is not an input to any decision
- **Blast-Radius Routing**
  - Classify by changed path and diff shape: documentation and dependency pins may auto-merge; application code needs one human reviewer; infrastructure, database, workflow and auth paths need two and a named owner
  - Unknown path defaults to the highest tier, not the lowest
  - Fail-closed semantics: gate timeout, missing label, unparseable model output, and quota exhaustion all resolve to "no action"
- **Approval as Evidence**
  - Environment protection with required reviewers for the deploy-adjacent stages, and why the approval record belongs in the audit trail
  - Human review budget: capping agent pull request volume per day so review quality does not collapse under its own throughput
- **Hands-on Lab**: Implement tiered routing over three path classes with a protected-path gate, prove that a seeded attempt to modify the workflow file is rejected, and show a gate timeout producing no merge rather than a default approval

### Module 6: Context and Prompt Configuration (Week 6)

- **Instructions as Reviewed Code**
  - Repository instruction files (`AGENTS.md`, path-scoped instruction files) versioned, owned, and reviewed like any other configuration
  - Scoping instructions by directory so a frontend rule cannot leak into a migration task
  - Precedence between repository instructions, task prompt, and runtime data — and why the task prompt must never be the place a policy lives
- **Context Assembly**
  - Selecting the failure signal: the failing test name and assertion, the relevant log window, not the whole log
  - Diff hunks around the change, the issue thread's decisions rather than its full comment history, related test names, recent commits on the touched files
  - Truncation rules stated explicitly and recorded in the run summary so a reviewer knows what the model did not see
- **Structured Output**
  - A JSON schema for the plan, the file list, and the tool calls a job will accept; rejecting anything that fails schema instead of parsing prose
  - Refusing output that proposes changes outside the declared path class
- **Versioning and Repeatability**
  - Model pinning, prompt version identifiers, and recording both in the pull request body so a bad patch can be traced to a configuration
  - Idempotent re-runs and a "same input twice" regression test in the evaluation harness
- **Hands-on Lab**: Replace a prose prompt with a versioned instruction file plus a JSON-schema-constrained output, record prompt and model identifiers in the pull request, and demonstrate that malformed output is rejected with a clear failure instead of partially applied

### Module 7: Evaluating Agents on Your Repository (Week 7)

- **A Corpus From Your Own History**
  - Mining merged pull requests and closed issues for tasks with known-good outcomes; stratifying by area, size, and difficulty
  - A held-out set that is never used to tune prompts, and the discipline to keep it held out
  - Contamination: why a task whose fix is in the model's training data measures memory rather than capability
- **Metrics That Matter**
  - Pass rate at first attempt and after review; false-approval rate — merged agent changes later reverted or hotfixed — as the primary safety number
  - Cost per resolved task, time to merge compared with the human baseline, review burden in minutes per pull request
  - Reporting distributions and n, never a single average over ten tasks
- **Shadow Mode Before Autonomy**
  - Agent proposes, humans review everything, agreement recorded; promotion to Tier 2 only after measured thresholds on the held-out set
  - The promotion criteria written before the experiment so the result cannot be rationalised afterwards
- **Evaluation as a Required Check**
  - Prompt, tool, or model changes run the harness as a scheduled workflow and as a required check on the configuration pull request
  - Refresh policy when repository structure or dependencies invalidate the corpus
- **Hands-on Lab**: Assemble a twenty-task evaluation set from repository history, run the agent in shadow mode for ten of them, and publish a report with pass rate, false-approval rate, cost per resolved task, and a written promote-or-hold decision against pre-stated thresholds

### Module 8: Observability, Audit Trails, and Forensics (Week 8)

- **The Run Is the Record**
  - Step summaries that state what the agent decided and why, and per-step logs retained as artefacts with a stated retention period
  - Model interaction transcripts treated as audit data: prompt version, tool calls, results, and the final patch
  - What must never be written to a log because the log is broadly readable
- **A Reconstructable Chain**
  - From any merged pull request to run id, prompt version, model version, tool calls, gate results, and approving actor in one traversal
  - Recording the chain in the pull request body at creation time, not backfilled later
  - Identity separation: commits authored by the agent's App identity, approvals by named humans, and no shared bot account
- **Anomaly Detection**
  - Signals worth alerting on: pull request volume per hour, permission scope changes, secret-scanning hits in agent branches, unexpected egress destinations, repeated gate bypasses
  - Audit log streaming to a second destination so records survive account-level changes
- **Incident Response for an Agent**
  - Kill switch: disabling the trigger, revoking the App installation token, pausing the workflow, reverting the merge queue
  - Rehearsed rollback of an agent batch and the postmortem template that asks which control failed rather than who to blame
- **Hands-on Lab**: Instrument the Week 5 pipeline for a complete audit chain, prove reconstruction from a merged pull request to its run, rehearse the kill switch and time it, and write the incident template with the four fastest containment actions

### Module 9: Adversarial Failure Modes and Hardening (Week 9)

- **Injection Is an Input Problem**
  - Hostile content in issue bodies, pull request descriptions, code comments, test fixtures, dependency READMEs, and CI logs the agent reads
  - "Data is not instruction": delimiting untrusted spans, refusing instructions that originate inside repository content, and policy that lives in configuration the task cannot edit
  - Why an agent that summarises a hostile issue into a pull request body is an exfiltration path, not a convenience
- **Exfiltration Paths**
  - Secrets echoed through tool output, encoded payloads, image metadata, commit messages, and package publication
  - The confused-deputy problem: a write-scoped agent that an outside contributor can trigger
  - Mitigations that actually bind: no secrets in the job that reads untrusted input, egress allowlists, output filtering, and separate jobs for reading and writing
- **Supply Chain of the Automation Itself**
  - Every action pinned to a commit SHA; a policy against unpinned third-party agent actions, with an exemption process
  - Reviewing what an agent action executes: its bundled tools, its network calls, its token requests
  - Build provenance and attestations for artefacts the automation produces
- **Red-Teaming Your Own Workflow**
  - An authored attack corpus in a sandbox repository — injection, escape, exfiltration, and gate-bypass attempts — with expected detection for each
  - Measuring detection and residual risk, and writing the security review checklist the team will use for the next agent
- **Hands-on Lab**: Execute at least six authored attacks against your own pipeline, document which control stopped each, close the gaps found, and publish the security checklist plus a residual-risk statement signed by the exercise's author

### Module 10: Cost, Capacity, and Operating an Agent Fleet (Week 10)

- **Unit Economics**
  - The full numerator: runner minutes, model tokens including retries, artefact storage, and the review minutes the agent consumes
  - Denominator that matters: resolved tasks per week, and the human baseline cost for the same task
  - Cost per merged change and cost per reverted change — the second number is the one that kills a program
- **Capacity and Queue Discipline**
  - Runner group sizing and `max-parallel` caps; giving agent work a dedicated pool so it cannot starve release pipelines
  - Concurrency cancellation and queue time as a first-class measurement
  - Caching that survives agent non-determinism: tool installation, dependency trees, container layers
- **Runaway Protection**
  - Attempt ceilings, exponential backoff, per-day spend caps, and an alert that fires before the cap rather than at it
  - Retry storms: distinguishing a transient provider failure from a task the agent cannot do and will keep failing
- **Operating Model and Sunset**
  - Ownership, on-call, a changelog for every prompt and model change, and a review cadence for the autonomy register from Week 1
  - Sunset criteria written when the agent is introduced, including the condition where the human baseline becomes cheaper again
  - The quarterly value review: keep, narrow, or delete, decided on the numbers from this module
- **Hands-on Lab**: Produce a cost and capacity model for the full pipeline from actual run data, with spend caps, an alert threshold, queue-time reporting, a keep-or-kill recommendation per agent, and one agent explicitly retired on the numbers

## Final Project

Build an agent-assisted delivery pipeline for a service repository with seeded defects, governed by an autonomy register and defended by evidence.

The repository ships with realistic conditions: forty open issues, several marked `good first issue`, a dependency tree two majors behind, three modules with diff coverage under twenty percent, a workflow file that an agent could plausibly be asked to "speed up", and a hostile issue in the backlog whose body contains instructions aimed at an automated triager. The project requires the learner to:

- Publish the autonomy register: each path class mapped to a tier, with the reasoning and the named owner
- Wire a label-gated dispatch path with concurrency keyed on the issue, an idempotency key, and loop prevention proven by test
- Run the agent inside a container job with deny-by-default egress, read-only tools plus one allowlisted write tool, and turn and wall-clock budgets
- Hand off work as a patch artefact to a separate job holding the only write grant
- Route by blast radius: documentation and dependency pins auto-merge after gates; application code needs one reviewer; workflow, infrastructure and auth paths need two, with the protected-path gate failing closed
- Assemble a twenty-task evaluation set from repository history, report pass rate, false-approval rate and cost per resolved task, and hold the agent at shadow mode where thresholds are not met
- Produce a complete audit chain from merged pull request to run, prompt version, model version and approving actor, and demonstrate the kill switch
- Execute six authored attacks — including the seeded hostile issue — and close what they expose
- Publish the cost and capacity model with spend caps, alerting, and a keep-or-kill verdict per agent

The deliverable is the repository plus an operating runbook: autonomy register, token inventory, audit-chain walkthrough, evaluation report with the promote-or-hold decision, red-team findings and residual risk, cost model, and incident template. A reviewer must be able to reconstruct every decision and every revocation step from the runbook alone.

## Assessment Criteria

- **Weekly Labs (35%)**: Graded on whether the artefact would survive a senior engineer's review — a permission model where every scope is justified, a dispatch path that rejects unauthorised commenters, a sandbox whose egress deny rule is demonstrated rather than described, a gate that fails closed. Partial credit is not given for controls that exist only on the happy path.
- **Measurement Discipline (15%)**: Every claim about safety, speed, or cost must come from actual runs with a stated n. A learner who reports "fewer reverts" without a false-approval rate, or a cost saving without the token and review components, loses points even when the pipeline works.
- **Adversarial Report (15%)**: The attack corpus must include at least one injection and one exfiltration attempt, each mapped to the control that stopped it. An exercise where every attack was blocked on the first try is treated as an insufficiently creative exercise, not a strong result.
- **Final Project (35%)**: Graded on end-state correctness (seeded defects handled at the declared tier, hostile issue neutralised without a human catching it first), the completeness of the audit chain, whether the autonomy register matches what the pipeline actually does, and whether the cost model supports its verdict. A working pipeline without a runbook scores at most half the project points.
- **Passing Standard**: All labs submitted, reconstruction of a merged change from its run id demonstrated live, kill switch rehearsed and timed, at least one agent explicitly retired on measured numbers, and a red-team report with a residual-risk statement rather than a clean bill of health.

## References

- [GitHub Actions: Controlling permissions for GITHUB_TOKEN](https://docs.github.com/en/actions/security-guides/automatic-token-authentication) — the least-privilege model this course treats as the primary control
- [GitHub Actions: Security hardening for GitHub Actions](https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions) — untrusted input, `pull_request_target`, and script injection guidance
- [GitHub Actions: OIDC hardening](https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/about-security-hardening-with-openid-connect) — short-lived cloud credentials in place of stored secrets
- [GitHub Actions: Using environments for deployment](https://docs.github.com/en/actions/deployment/targeting-different-environments/using-environments-for-deployment) — required reviewers and protection rules used as approval evidence
- [GitHub: Copilot coding agent documentation](https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-coding-agent) — a first-party reference implementation of delegated work and its guardrails
- [Model Context Protocol specification](https://modelcontextprotocol.io/specification) — tool definitions, transports, and capability negotiation for Module 4
- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) — prompt injection and insecure output handling taxonomy for Module 9
- [GitHub Actions: Audit log streaming](https://docs.github.com/en/enterprise-cloud@latest/admin/monitoring-activity-in-your-enterprise/reviewing-audit-logs-for-your-enterprise/streaming-the-audit-log-for-your-enterprise) — retention outside the account for Module 8
- [GitHub Actions: Artifact attestations](https://docs.github.com/en/actions/how-tos/use-artifact-attestations/use-artifact-attestations) — provenance for artefacts the automation produces
- [actions/create-github-app-token](https://github.com/actions/create-github-app-token) — short-lived installation tokens as agent identity
- [GitHub: Repository custom instructions](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions) — instruction files as versioned configuration for Module 6
- [OpenSSF Scorecard](https://github.com/ossf/scorecard) — pinned dependencies and workflow hygiene checks applicable to the automation itself
