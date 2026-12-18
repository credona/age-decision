# Proof readiness and Zero Knowledge

Age Decision is proof-ready in its public contract, not a Zero Knowledge proof generator. Proof-related metadata, such as claim type, status or requested age boundary when present, is not a cryptographic proof or evidence of a person's identity.

The long-term objective is to let a relying party verify an age-related claim without receiving an image, estimated age, raw model output or private policy details. Such a proof would need to define what was actually verified, the trust assumptions and how it is bound to the relevant request and configuration. It would not by itself establish the truth of a probabilistic inference.

Signed calibration policies, artifact hashes and internal benchmark attestations serve different purposes. They do not implement Zero Knowledge proofs, remote hardware attestation or user-bound reusable credentials. Future signed results, proof verification, proof of possession and privacy-preserving credentials require their own protocol and qualification; see the [roadmap](../ROADMAP.md).
