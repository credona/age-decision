# Decisions and scoring

Age Decision provides probabilistic eligibility decisions, not a person's estimated age or proof of identity. The requested minimum age is a public contract input; it is distinct from private policy parameters.

## Decision vocabulary

| Service | Public decision values | Meaning |
|---|---|---|
| Core | `allow`, `deny`, `inconclusive` | Age eligibility assessment against the requested minimum age |
| AntiSpoof | `allow`, `deny` | Binary presentation attack check, not an age decision |
| API | `allow`, `deny`, `inconclusive` | Orchestrated verification result |

An inconclusive result is not permission. API must preserve Core uncertainty when the applicable PAD check allows it; a successful PAD check alone does not establish age eligibility. Use the applicable versioned contract for exact response semantics and error handling.

## Public score ownership

| Score | Owner | Interpretation |
|---|---|---|
| `cred_decision_score` | Core | Public age-decision support signal |
| `cred_antispoof_score` | AntiSpoof | Public PAD-decision support signal |
| `cred_global_score` | API | Public combined verification support signal |

Scores are contract-defined values, not raw model confidence, estimated age or probabilities of correctness. A score alone must not replace the decision, reason codes or an integrator's acceptance policy. The legacy `cred_score` alias is not part of the public v2 contract.

The v2.5 scoring documentation described a conservative minimum of required public signals for the global score. v2.6 adds runtime calibration/fusion-policy support; the exact versioned service contract and active policy govern behavior. Do not assume one historical formula describes every calibrated configuration.

## Calibration and evaluation

Scoring and calibration belong to their owning domain policies. Internal boundaries, raw evidence, margins and private policy payloads must not appear in public runtime metadata or benchmark reports. The SDK receives only the public contract. An accepted calibration candidate does not prove probability calibration or independent generalization.

See [Calibration reporting](benchmarks/CALIBRATION_REPORTING.md) for selection, validation and statistical interpretation, and [Privacy](privacy.md) for the disclosure boundary.
