# Age Decision

[![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue)](LICENSE)
![Privacy-first](https://img.shields.io/badge/privacy-first-green)
![Probabilistic decisions](https://img.shields.io/badge/decision-probabilistic-purple)

Age Decision is a privacy-first, probabilistic age-assurance system maintained by Credona. It evaluates whether an individual is likely to meet a requested minimum age and can incorporate still-image presentation attack detection (PAD), without performing identity verification.

The system returns an eligibility decision, including an inconclusive outcome when appropriate. It may support age gating and privacy-preserving eligibility checks, or act as a pre-filter in a stronger verification workflow. It does not prove a person's real age, identity or legal status, provide certified liveness, or replace identity verification where required.

## Components

| Repository | Responsibility |
|---|---|
| [Core](https://github.com/credona/age-decision-core) | Age decision and public decision score |
| [AntiSpoof](https://github.com/credona/age-decision-antispoof) | Still-image PAD |
| [API](https://github.com/credona/age-decision-api) | Verification orchestration and public response |
| [JS SDK](https://github.com/credona/age-decision-js) | Typed JavaScript and TypeScript client |
| This repository | Shared documentation and roadmap |
| Benchmark (private) | Evaluation, calibration, reproducibility and internal qualification |

Use the API or SDK repository for installation, integration and the applicable versioned contract. Core and AntiSpoof can be studied separately. See the [architecture](docs/architecture.md) and [repository map](docs/repositories.md) for responsibility boundaries.

## Documentation

| Topic | Reference |
|---|---|
| Architecture and contracts | [Architecture](docs/architecture.md) · [Scoring](docs/scoring.md) · [Glossary](docs/glossary.md) |
| Privacy and proof readiness | [Privacy](docs/privacy.md) · [Proof readiness](docs/zero-knowledge.md) |
| Evaluation and research | [Benchmark methodology](docs/benchmarks/README.md) · [Research](docs/research.md) |
| Project direction | [Roadmap](ROADMAP.md) · [Governance](GOVERNANCE.md) |

The v2.6.0 documentation describes the evaluation methodology and software capabilities. Experimental reports are retained in the private Benchmark pending confirmation of the applicable publication rights. Software qualification does not establish independent scientific certification, production readiness or regulatory compliance.

## Contributing and security

See [Contributing](CONTRIBUTING.md) and the [Security policy](SECURITY.md). Report vulnerabilities privately. Do not submit real user images, private datasets or sensitive inference data in public issues.

## License

Project code and documentation are released under the [Apache License 2.0](LICENSE), subject to applicable third-party terms. Dataset and model rights are separate from the project license.
