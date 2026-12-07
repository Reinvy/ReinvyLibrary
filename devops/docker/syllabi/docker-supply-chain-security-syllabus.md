---
title: "Docker Supply Chain Security and Image Provenance Syllabus"
description: "An advanced 10-module syllabus on securing container images end to end: image identity by digest, SBOM generation and consumption, vulnerability triage without alert fatigue, Sigstore signing, SLSA provenance, hardened builds with build secrets, registry controls, admission verification, and incident response."
category: "devops"
technology: "docker"
difficulty: "advanced"
type: "syllabus"
locale: "en"
---

# Docker Supply Chain Security and Image Provenance Syllabus

## Overview

Most teams secure containers at runtime: they drop capabilities, run as non-root, and mount a seccomp profile. Far fewer can answer a harder question on demand — which image is running in production right now, who built it, from which commit, and what is inside it. That gap is where supply chain incidents live. An image is not a single artifact you trust; it is a manifest, a config, and a stack of layers assembled by a build system from base images, package registries, source code, and secrets. Every one of those inputs is an opportunity to ship something you did not intend.

This syllabus is an advanced, 10-module curriculum for platform engineers, DevSecOps engineers, and senior backend engineers who own the path from source to running container. It treats supply chain security as an engineering discipline built on four artifacts: immutable identity (digests), a bill of materials (SBOM), cryptographic proof of origin (signatures), and evidence of how the image was built (provenance). Everything else — scanning, policy, admission control, incident response — is machinery built on top of those four.

The course is deliberately build-first. Modules 1 through 4 establish identity and visibility: what an image actually contains, why tags lie, and how to produce an SBOM you can act on. Modules 5 through 7 cover the trust layer: Sigstore signing, SLSA provenance, and hardening the build pipeline so the signing key is not signing compromised output. Modules 8 and 9 move outward to registries and admission control as enforcement points. Module 10 covers the part most curricula skip: what to do when the answer is bad — a poisoned image, a critical CVE in your base layer, or an unverifiable artifact in production.

This is not a repeat of the entry-level containerization syllabus, the platform engineering syllabus, or the performance engineering syllabus. Those cover what containers are, how to operate them, and how to make them fast. This one assumes you can already build and run images and focuses entirely on trust: proving what you built, proving who built it, and enforcing that proof before anything is deployed.

## Curriculum

### Module 1: The Container Supply Chain Threat Model
- **What an Image Really Is**
  - Manifest, config blob, and layer digests; why the image ID is not an identity you can pin across registries
  - The inputs to a build: base image, package manager registries, source commit, build arguments, build secrets, and the CI runner itself
- **Where Supply Chains Break**
  - Compromised upstream base images and typosquatted packages; dependency confusion and registry substitution
  - Build-time exfiltration through cached layers, build arguments visible in `docker history`, and secrets baked into layers
  - Registry compromise, mutable tags, and the "same tag, different image" class of incident
- **The Four Trust Artifacts**
  - Immutable reference, bill of materials, signature, and provenance — what each proves and what each does not
  - Mapping controls to threat actors: opportunistic scanners, malicious maintainers, and targeted attackers
- **Lab**: Threat-model one image your team ships, listing every input to its build and which artifact currently covers each one

### Module 2: Image Identity and Immutable References
- **Tags Versus Digests**
  - Why a tag is a mutable pointer and a digest is content-addressed identity
  - Multi-architecture manifest lists: which digest you pin, and the difference between the index digest and the platform-specific manifest digest
- **Pinning in Practice**
  - Referencing `image@sha256:...` in Compose, Kubernetes manifests, and CI configuration
  - Digest pinning in Dockerfiles for base images without losing rebuild capability
- **Detecting and Preventing Tag Repointing**
  - Registry-side tag immutability settings and the effect on release workflows
  - Runtime drift detection: comparing the digest actually running against the digest recorded at deploy time
- **Lab**: Pin an image by digest across Compose and a Kubernetes manifest, repoint the tag upstream, and demonstrate that the pinned deployment is unaffected

### Module 3: SBOMs — Generating a Bill of Materials You Can Use
- **Formats and Their Differences**
  - SPDX versus CycloneDX: structure, tooling ecosystem, and which one your scanner wants
  - OS packages versus language-level dependencies versus vendored and statically linked binaries
- **Generating SBOMs for Images**
  - BuildKit attestation output, `syft`, and scanner-generated SBOMs; storing them as OCI referrers alongside the image
  - SBOMs per layer versus per image, and why artifact-level attribution matters during triage
- **Where SBOMs Fail**
  - Missing entries for statically compiled binaries, vendored dependencies, and packages installed from source
  - The "SBOM exists but nobody reads it" problem: making the file queryable and joined to your inventory
- **Lab**: Generate an SBOM for a multi-stage image, reconcile it against a manual dependency audit, and document every discrepancy

### Module 4: Vulnerability Management Without Alert Fatigue
- **Scanner Reality**
  - How scanners differ on database source, matching logic, and severity assignment for the same image
  - Trivy, Grype, and Docker Scout compared; why two tools disagree and how to pick a source of truth
- **Triage That Scales**
  - Severity, exploitability, and reachability; when a critical CVE in an unused package is genuinely not urgent
  - VEX statements as the machine-readable way to record "not affected, here is why"
  - Fix SLA tiers by severity and exposure, and an exception process with an owner and an expiry date
- **Base Image Lifecycle**
  - Distroless, slim, and full base images: the trade between attack surface and operational risk
  - Rebuild cadence and automated base-image update bots; why rebuilding beats patching running containers
- **Lab**: Run two scanners against the same image, reconcile the disagreement, and produce a triage decision for each finding above your severity threshold

### Module 5: Signing and Verification with Sigstore
- **Signing Models**
  - Key-based signing with `cosign` and the key management problem it creates
  - Keyless signing with OIDC identity, Fulcio certificates, and Rekor transparency logs
- **What You Actually Sign**
  - Signing an image digest, signing an SBOM, signing an attestation; why a signature over a mutable tag is worthless
  - Signature discovery: OCI 1.1 referrers versus the legacy `sha256-....sig` tag convention
- **Verification as a Gate**
  - `cosign verify` with identity and issuer constraints rather than merely "is signed"
  - Trust roots: whose identity is allowed to sign what, and how that policy is reviewed
- **Lab**: Sign an image keylessly from a CI workflow, verify it locally with an identity constraint, then attempt verification as an unauthorised identity and confirm rejection

### Module 6: Provenance and SLSA for Builds
- **The SLSA Model**
  - Build levels and what each guarantees about the build platform, the inputs, and the isolation between them
  - Why provenance answers "how was this built" and signatures answer only "who says so"
- **Producing Provenance**
  - BuildKit provenance modes, in-toto attestation format, and attaching provenance to the image in the registry
  - What belongs in the record: source repository, commit, build parameters, builder identity, and material digests
- **Consuming Provenance**
  - Verifying provenance before deploy and checking that the recorded source commit matches your release tag
  - Hermetic versus non-hermetic builds; the reproducibility gap and how to describe it honestly
- **Lab**: Publish an image with maximum provenance, extract the attestation, and write a verification check that fails when the recorded commit does not match the deployed release

### Module 7: Hardening the Build Pipeline
- **Secrets and Build Inputs**
  - Build arguments versus build secrets; using secret mounts so credentials never land in a layer
  - Verifying with `docker history` and layer inspection that no secret was captured
- **Dockerfile Hygiene as Attack Surface Reduction**
  - Multi-stage builds, non-root users, pinned base digests, and copying only what is needed
  - `.dockerignore` discipline: keeping source control metadata, local credentials, and test fixtures out of the context
- **Policy in the Pipeline**
  - Dockerfile linting with hadolint and build-time policy checks that fail the build rather than warn
  - Isolating CI runners from untrusted pull requests; why a fork PR should never receive signing authority
- **Lab**: Remove a leaked build argument from a pipeline, replace it with a secret mount, and add a failing policy check that catches the original mistake

### Module 8: Registry and Distribution Controls
- **The Registry as a Policy Point**
  - Private registries, per-repository access control, and authenticated pull paths for clusters
  - Pull-through caches and mirrors: the convenience and the trust question they introduce
- **Content Governance**
  - Tag immutability, retention and garbage collection policy, and preventing orphaned vulnerable images from lingering
  - Storing SBOMs and attestations alongside images, and keeping them as long as the image exists
- **Responding to a Poisoned Image**
  - Detection signals: unexpected digest, provenance mismatch, signature absent or by an unexpected identity
  - Quarantine, revocation, and consumer notification; why deleting the tag is not a response
- **Lab**: Configure tag immutability on a repository, simulate an unauthorised push, and document the detection and quarantine steps

### Module 9: Admission Control and Runtime Enforcement
- **Cluster-Side Verification**
  - Admission policies that verify signatures, provenance, and SBOM presence before a pod is created
  - Kyverno `verifyImages`, Sigstore policy-controller, and Gatekeeper with external data
  - Failure modes: registry unavailability, expired certificates, and the availability trade of fail-closed policy
- **The Runtime Half**
  - Read-only root filesystems, non-root enforcement, dropped capabilities, and seccomp profiles as defence in depth
  - Image drift detection in running workloads and alerts on containers whose digest differs from the approved set
- **Covering the Gaps**
  - Why admission control does not cover `docker run` on an engineer's laptop, and what standardised local verification looks like
  - Signing and verification policy for internal tooling images, not just production services
- **Lab**: Write an admission policy that rejects unsigned images, deploy a signed image successfully, then attempt an unsigned one and capture the rejection path

### Module 10: Incident Response, Reproducibility, and Programme Governance
- **Forensics on an Image**
  - Reconstructing build history from provenance, attestations, and transparency log entries
  - Distinguishing "we built this from the wrong commit" from "someone else built this"
- **Rebuild and Rollback**
  - Rebuilding bit-for-bit versus rebuild-equivalent; knowing which claim you can actually make
  - Rolling back to known-good digests with evidence, not to a remembered tag
- **Programme Design**
  - Ownership of base images and build templates, review cadence for signing policy, and exception hygiene
  - Metrics that reflect risk reduction: percentage of deployed images with verified provenance, median fix time, and unsigned image count
- **Lab**: Run a tabletop incident on a compromised base image, from detection through rebuild, re-signing, redeployment, and the postmortem record

## Final Project

Learners build a complete, verifiable supply chain for a small multi-service application and prove it works under adversarial conditions. The deliverable is the pipeline plus a written evidence pack:

- A hardened build that pins every base image by digest, uses secret mounts for credentials, and produces no leaked secrets in any layer
- An SBOM generated per image and stored as a registry attachment, with a documented reconciliation against a manual dependency audit
- A keyless signing workflow scoped to the release workflow identity only, with fork pull requests explicitly denied signing authority
- Provenance at maximum detail attached to every published image, and a verification step that compares the recorded source commit to the release tag
- An admission policy in a test cluster that rejects unsigned or unverifiable images, with evidence of both the accept and reject paths
- An incident runbook covering a poisoned base image: detection signals, quarantine steps, rebuild and re-sign procedure, and the consumer notification it triggers

The evidence pack must include the actual verification command output. A claim that an image is signed, without a captured successful verification and a captured failed verification, is treated as unproven.

## Assessment Criteria

- **Labs (35%)**: Weekly hands-on exercises, graded on whether the control actually works (demonstrated with commands and output) rather than on configuration existing in a file.
- **Policy Reviews (20%)**: Two reviews in which the learner presents a signing or admission policy and defends its failure modes, including what happens when the registry or transparency log is unavailable.
- **Final Project (35%)**: The pipeline and evidence pack, graded on digest pinning coverage, SBOM accuracy, signature scoping, provenance verification, admission enforcement, and the realism of the incident runbook.
- **Bonus (up to 10%)**: Contributing a reusable verification script, admission policy, or base-image rebuild automation that other teams can adopt unmodified.

## References

- [SLSA: Supply-chain Levels for Software Artifacts](https://slsa.dev/spec/v1.0/)
- [Sigstore Documentation](https://docs.sigstore.dev/)
- [cosign: Signing Containers and Blobs](https://docs.sigstore.dev/cosign/signing/overview/)
- [Docker Docs: Build Attestations and SBOMs](https://docs.docker.com/build/attestations/)
- [Docker Docs: Build Secrets](https://docs.docker.com/build/building/secrets/)
- [Docker Scout Documentation](https://docs.docker.com/scout/)
- [Anchore Syft: SBOM Generation](https://github.com/anchore/syft)
- [CycloneDX Specification](https://cyclonedx.org/specification/overview/)
- [SPDX Specification](https://spdx.github.io/spdx-spec/)
- [in-toto Attestation Framework](https://github.com/in-toto/attestation)
- [Kyverno: Verifying Images](https://kyverno.io/docs/writing-policies/verify-images/)
- [NIST SP 800-190: Application Container Security Guide](https://csrc.nist.gov/pubs/sp/800/190/final)
