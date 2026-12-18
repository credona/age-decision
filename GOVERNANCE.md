# Governance

Age Decision is maintained by Credona. The project separates public software and documentation from private scientific evidence and operational services.

## Ownership

The [repository map](docs/repositories.md) defines responsibility boundaries. This repository owns the shared documentation and single [roadmap](ROADMAP.md). Component repositories own their implementation, tests, metadata and changelogs. The private Benchmark owns scientific evaluation, calibration governance and internal qualification evidence; it does not serve production inference.

## Decisions and compatibility

Decisions are probabilistic eligibility signals, not proof of age or identity. Core and API support an inconclusive outcome; an inconclusive result must not be interpreted as permission. Public fields and their semantics are governed by the versioned component contracts. Changes to behavior and compatibility must be documented and qualified. Declared compatibility is not a substitute for testing the selected versions together.

## Releases

The existing component release workflows remain authoritative until the release orchestrator is integrated. The future orchestrator will coordinate versioning, qualification and publication, while tests remain in their owning repositories. The roadmap states the release policy; there is no duplicate private roadmap. Calibration policies and scientific campaigns have their own provenance and acceptance decisions, independent of software versioning.

## Review

Changes must be reviewed for privacy, compatibility, security, reproducibility and documentation clarity. Scientific claims must match their experimental scope. Publication requires both sanitization and permission to disclose dataset-derived results. Internal benchmark certification is not external accreditation or approval to deploy. Deployment, customer authorization and commercial operations are separate Credona responsibilities.
