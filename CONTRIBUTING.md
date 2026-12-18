# Contributing

This repository contains shared documentation and the Age Decision [roadmap](ROADMAP.md). Code changes belong in the relevant [technical repository](docs/repositories.md).

## Contributions

- Keep changes focused, explain their purpose and preserve public compatibility unless a breaking change is explicitly intended.
- Follow the owning repository's local validation workflow and keep its tests with the implementation.
- Update the authoritative documentation and component changelog when behavior changes; avoid cross-repository duplication.
- Use conventional commits, for example `docs: clarify calibration evidence` or `fix: preserve inconclusive decisions`.

## Scientific contributions

Cite model, dataset and research references, record applicable rights and separate upstream claims from local evidence. Distinguish contract tests, synthetic tests, observed experiments and production measurements. Follow the [benchmark methodology](docs/benchmarks/README.md), including dataset separation, provenance and privacy rules. Do not infer independence from missing training-data information or describe an unavailable evaluation as successful.

Do not submit private datasets, raw observations, policy payloads, real user images, biometric templates, credentials or sensitive logs to this repository. Only authorized, sanitized aggregate evidence may be published. Keep generated evidence byte-identical to its source; correct it through the Benchmark workflow rather than editing reports manually.

## Security

Follow the [Security policy](SECURITY.md) for private vulnerability reporting. Public issues and pull requests must not expose sensitive data or unremediated exploit details.
