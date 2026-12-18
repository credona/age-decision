# Glossary

| Term | Meaning |
|---|---|
| Eligibility decision | Probabilistic assessment against a requested minimum age: `allow`, `deny` or `inconclusive` for Core and API. |
| Requested minimum age | Public business-rule input, distinct from private decision-policy parameters. |
| Public Credona score | Contract-defined decision-support signal, not necessarily a calibrated probability. |
| Raw inference output | Private model output or intermediate signal; never part of public responses or benchmark artifacts. |
| PAD | Presentation attack detection; not synonymous with identity verification or certified liveness. |
| Calibration | Selection and validation of versioned decision-policy behavior, separate from model training. |
| Validation corpus | Data used to assess a frozen candidate, not to select it. |
| Independent holdout | Final evaluation data kept outside model and policy selection, subject to eligibility and independence checks. |
| Campaign | Recorded benchmark target, protocol, environment, evidence and provenance. |
| Internal qualification | Validation of specified software, artifact and integrity requirements; not independent scientific certification. |
| Proof-ready | Metadata intended to support future proof mechanisms; not a cryptographic proof. |

See [Architecture](architecture.md), [Scoring](scoring.md) and [Benchmark methodology](benchmarks/README.md).
