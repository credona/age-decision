# Architecture

Age Decision separates inference, verification orchestration, client integration and offline evaluation.

## Runtime flow

```mermaid
flowchart LR
    SDK[JS SDK / client] --> API[Age Decision API]
    API --> Core[Core]
    API --> PAD[AntiSpoof]
    Core --> API
    PAD --> API
    API --> Filter[Public response filtering]
    Filter --> Client[Public response]
```

The API coordinates the required checks according to the request and its contract. AntiSpoof is a distinct check; an absent or inconclusive eligibility result is not a positive age decision. The SDK consumes the public API and must not reproduce server-side scoring or decision logic.

| Component | Ownership |
|---|---|
| Core | Face detection, internal age inference, age decision, `cred_decision_score`, model and scoring policy lifecycle |
| AntiSpoof | Still-image presentation attack detection, binary public decision, `cred_antispoof_score`, model and scoring policy lifecycle |
| API | Request validation, downstream orchestration, normalized check results, final decision and `cred_global_score` |
| JS SDK | Typed requests/responses, error mapping, timeouts, retries and client-side contract handling |
| Benchmark (private) | Offline observations, evaluation, calibration governance, reproducibility, sanitized reports and internal qualification |

See [Scoring](scoring.md) for decision semantics and [Privacy](privacy.md) for the public contract barrier.

## Application boundaries

Python services separate HTTP adapters, application use cases, domain policies and infrastructure adapters. Dependencies on inference engines, model registries and downstream services are expressed through interfaces; HTTP or runtime implementation details remain in adapters. The component repositories own their precise internal structure and tests.

## Models and calibration

Core and AntiSpoof resolve models through registries using stable identifiers and versioned metadata. Private runtime policy loading is supported in Core, AntiSpoof and API. Policy integrity and applicable service/model/contract compatibility must be checked before activation. Private policies are not SDK inputs. The Benchmark owns research, provenance, lifecycle evidence and sanitized summaries, not the online verification request path.

Runtime calibration and fusion support do not establish scientifically optimized policies or authorization for their deployment. Scientific evidence is assessed separately for each configuration. See [Calibration reporting](benchmarks/CALIBRATION_REPORTING.md).

## Deployment boundary

The component API is an orchestration gateway, not the commercial authorization or billing platform. Production deployment, service identity infrastructure, customer accounts and operational monitoring backends are separate responsibilities. Planned capture UI, verification sessions and multiframe integration are tracked in the [roadmap](../ROADMAP.md), not represented as delivered capabilities here.
