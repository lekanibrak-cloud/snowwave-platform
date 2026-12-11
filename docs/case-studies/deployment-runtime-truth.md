# Deployment Intent vs. Runtime Truth

## Established concepts
Immutable artifact identity, deployment provenance, separation of infrastructure and application deployment ownership, concurrency control, and post-deployment verification are established delivery/reliability practices.

## Snowwave-specific incident
Snowwave encountered a non-production false-green deployment: infrastructure and application workflows both affected `WEBSITE_RUN_FROM_PACKAGE`. A race could restore a stale package pointer while both workflows reported success.

The architecture was changed so infrastructure owns resources/configuration while application deployment owns the running artifact.

A later hardening step distinguished:

```text
configured BUILD_SHA
      =
deployment intent

loaded assembly SourceRevisionId
      =
runtime evidence
```

`BuildIdentity` deliberately has no configuration fallback. If the loaded assembly cannot prove its identity, it reports `unknown` rather than borrowing the configured SHA.

## Snowwave claim
**I used a real false-green deployment to tighten ownership boundaries and make loaded-binary identity independently verifiable from deployment intent.**

This does not claim invention of artifact provenance, immutable deployments, deployment concurrency controls, or post-deploy verification.

## Evidence
See `evidence/deployment/loaded-binary-truth.sanitized.md`.

## Historical nuance
ADR-044's first build-identity implementation described `BUILD_SHA` verification. The current `BuildIdentity` implementation is stricter and separates configured intent from assembly-stamped reality. The portfolio describes the evolved implementation rather than pretending the first version already had the final invariant.

## Engineering automation and controlled delivery

### The problem

A delivery workflow can report success while the team still lacks enough evidence to accept the release. Reviewers need to know what was checked before deployment and what was observed afterward.

### My contribution

I reviewed deployment and runtime verification results when deciding whether a non-production release met its acceptance criteria. In a separate controlled notification trial, I checked the notification settings and confirmed that I received the expected failure email. AI-assisted engineering supported implementation and troubleshooting, and a separate technical review checked the evidence. I decided which observations were sufficient for acceptance.

### Engineering reasoning

I separated pull-request validation, deployment and checks against the running service. Each stage answers a different question. Automated checks make routine validation repeatable. Release acceptance also depends on what the environment actually shows and which business checks were exercised.

### Verified outcome and limits

A recorded non-production release verified the running build identity and passed the selected business-rule checks. This evidence covers that release and those checks. The newer pilot’s end-to-end operational acceptance remained open.

[Existing delivery evidence](../../evidence/delivery/ci-cd-evidence.md)

### Transferable value

For a DevOps or integration project, I can help turn release requirements into checks, define what to verify in the target environment and make unresolved acceptance conditions visible to the release owner.

## Software supply chain and artifact integrity

### The problem

A tested build passes through several handoffs before it serves requests. If a handoff cannot identify the tested package or the service's loaded build, a green test result cannot identify what is running.

### My contribution

I reviewed release evidence to determine what it established about the running application. I distinguished the reported loaded build identity from the configured release intent and used that distinction in acceptance decisions. Package verification was implemented with AI assistance. My contribution here was defining the evidence needed at each handoff and interpreting the results.

### Engineering reasoning

The conceptual sequence below shows the evidence questions at three points in delivery.

```mermaid
flowchart LR
    Build["Build and test a package"] --> Compare["Compare the package checksum"]
    Compare --> Observe["Observe the running build identity"]
    Observe --> Accept["Review the release evidence"]
```

A checksum comparison detects a difference from the expected bytes. A running service observation helps verify which build is answering. Signing, trusted build provenance and bit-for-bit reproducibility are separate assurance questions.

### Verified outcome and limits

The non-production delivery workflow implements a package checksum check. The recorded release evidence verifies the loaded build identity. The checksum claim here is about the implemented control. The runtime claim is an observed result. Broader provenance, signing and production assurance require separate evidence.

[Existing runtime identity evidence](../../evidence/deployment/loaded-binary-truth.sanitized.md)

### Transferable value

I can help a team decide what evidence to retain between build, package transfer and runtime verification. That helps reviewers distinguish artifact integrity, the observed release and the acceptance decision.
