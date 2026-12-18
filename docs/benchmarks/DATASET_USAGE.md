# Dataset usage

Dataset samples and private observations are not distributed through the public documentation. Authorized evaluation requires a documented source, version, provenance, labels, applicable rights, model-training overlap, sample support and limitations. Unknown overlap remains unknown; a registry entry is not proof of scientific independence.

## Corpus roles

| Corpus | Purpose |
|---|---|
| Calibration | Candidate search, selection and tuning under a declared protocol. |
| Validation | Evaluation of the frozen candidate against declared acceptance rules; no influence on selection. |
| Independent holdout | Final independent evaluation kept outside model and policy selection. |

Protect content separation and identity separation where supported. Content hashes detect duplicate content, not identity independence. Track physical-source lineage for presentation attacks and derived samples; synthetic transformations do not create independent physical observations. If holdout results are used to tune a candidate, those results no longer establish unbiased final performance for that tuned candidate.

Content or identity separation between calibration and validation does not establish independence from all model training data or broad population coverage. Record the availability of independent holdout evidence separately.

## Usage and publication rights

Access, experimental use, commercial use where applicable, redistribution and publication of aggregate results are separate rights. Record the applicable terms for each dataset and intended use before proceeding. Public model or dataset references do not imply permission; an Apache-licensed software repository does not relicense data. Privacy scans and internal certification cannot establish publication rights. Assess scientific publication, commercial publication and commercial benchmarking separately from access, calibration and redistribution. Preserve the underlying authorization evidence privately. If the applicable rights are unresolved, withhold the affected results; no permission may be inferred from a missing or ambiguous declaration.

Report collection conditions, label uncertainty, demographic and device representation, known overlaps and attack coverage where disclosure is permitted. Preserve missing labels; do not infer demographic attributes to fill them. Publish only authorized sanitized evidence and provide an authorized route to obtain the data where possible. Do not expose samples, personal identifiers, individual labels, sensitive paths or raw observations.
