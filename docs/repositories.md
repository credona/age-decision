# Repository map

| Repository | Owns | Does not own |
|---|---|---|
| [`age-decision`](https://github.com/credona/age-decision) | Shared documentation, governance, roadmap and authorized evidence when available | Component implementation or release execution |
| [`age-decision-core`](https://github.com/credona/age-decision-core) | Age inference, decision policy, models and Core contract | PAD or commercial orchestration |
| [`age-decision-antispoof`](https://github.com/credona/age-decision-antispoof) | Still-image PAD, models and AntiSpoof contract | Age inference or identity verification |
| [`age-decision-api`](https://github.com/credona/age-decision-api) | Public verification contract and downstream orchestration | Scientific experiments or commercial billing |
| [`age-decision-js`](https://github.com/credona/age-decision-js) | Typed client, errors, request and response handling | Server-side inference, scoring or private policy consumption |
| `age-decision-benchmark` (private) | Scientific evaluation, calibration governance, reproducibility and internal release evidence | Production inference, customer platform or public API contracts |

Each technical repository owns its tests, local development workflow, metadata and changelog. Shared engineering tooling may provide reusable CI primitives; it must not centralize component test suites. The planned release orchestrator will coordinate releases and versioning, not replace these responsibilities.

This repository remains the source of shared documentation until the planned central website migration. Keep one authoritative location per topic; link to the component's versioned usage, models and contracts instead of copying them.

See [Governance](../GOVERNANCE.md) and [Roadmap](../ROADMAP.md).
