# Model and protocol comparison

Compare models or capture protocols under a declared common objective. Record benchmark and contract versions, model/policy identities, dataset eligibility and split, supported groups, protocol, execution target, seed policy and machine/workload. Explain differences rather than treating incompatible results as equivalent.

| Dimension | Evidence |
|---|---|
| Age eligibility | Correct/incorrect and inconclusive outcomes with denominators and uncertainty |
| PAD | Bona fide and attack-class errors, separate physical and digital threats |
| Fairness | Supported subgroup and intersection comparisons |
| Robustness and stability | Defined perturbations, repeated runs, sample support and outcome changes |
| Performance | Comparable latency, throughput, resources, errors and workload |
| Reproducibility | Recorded provenance, limitations and repeatability evidence |

Single-frame and multiframe protocols require their own evaluation, including inter-frame error dependence and disagreement handling. A faster model or a lower observed error in a small corpus is not necessarily better in the intended environment. A comparison is not established merely because both components pass contract tests.

No comprehensive comparative model ranking, independently validated PAD accuracy or production capture-protocol superiority is claimed for v2.6.0. Follow [Calibration reporting](CALIBRATION_REPORTING.md) and [Runtime measurement](MACHINE_CHARACTERISTICS.md). Publish only authorized aggregate decision metrics; never publish private scores, model outputs, internal policy parameters or individual records.
