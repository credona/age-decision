# Privacy

Age Decision minimizes data handling by design. These are engineering requirements; their presence in documentation or tests does not establish that every deployment meets them.

## Runtime processing

Inference services process submitted images without retaining them. Do not store biometric templates, image content, base64 payloads, raw inference outputs or unfiltered downstream responses. Core and AntiSpoof own inference; API orchestrates and filters results; the SDK remains a client. Privacy guarantees must not be disabled by runtime flags.

## Public responses and logs

| Allowed when part of the relevant contract | Excluded |
|---|---|
| Public decision, reason codes, requested minimum age, normalized checks | Estimated age, raw confidence, raw model scores, internal decision boundaries, private calibration parameters |
| Public Credona scores, privacy and proof-ready metadata | Raw inputs, images, biometric templates, model runtime paths, downstream internals |
| Request/correlation IDs, sanitized operational events and error codes | Unfiltered exceptions, sensitive paths, credentials, tokens and raw payloads |

Public scores and the requested minimum age are not raw inference outputs or private policy parameters. Logging must remain minimal and privacy-safe. Public contract filtering and log tests belong to the owning component.

## Benchmark separation

The private Benchmark may handle authorized experimental observations and calibration policies in a controlled research environment. They do not form part of the runtime public contract. Public benchmark evidence is more restrictive than public API responses: it contains sanitized aggregate decision metrics, permitted dataset and machine metadata, hashes and qualification statuses, not individual observations, scores or calibration internals. Dataset access and publication rights must be reviewed separately from privacy validation.

See [Dataset usage](benchmarks/DATASET_USAGE.md) and [Benchmark methodology](benchmarks/README.md).

## Deployment and use

Integrators must prevent unintended persistence in proxies, caches, logs, storage, tracing and monitoring systems. Define access, purpose, retention and deletion policies for any operational metadata separately. Verification must be initiated by the end user. Age Decision does not identify a person, prove legal age or guarantee compliance with a particular use case.
