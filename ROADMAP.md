# Age Decision Roadmap

This roadmap tracks the global direction of the Age Decision ecosystem.

Repository-specific implementation details are tracked in each technical repository. This is the single roadmap for Age Decision.

---

## Current versions

[![Age Decision Core release](https://img.shields.io/github/v/release/credona/age-decision-core?label=Core)](https://github.com/credona/age-decision-core/releases)
[![Age Decision AntiSpoof release](https://img.shields.io/github/v/release/credona/age-decision-antispoof?label=AntiSpoof)](https://github.com/credona/age-decision-antispoof/releases)
[![Age Decision API release](https://img.shields.io/github/v/release/credona/age-decision-api?label=API)](https://github.com/credona/age-decision-api/releases)
[![Age Decision JS SDK npm version](https://img.shields.io/npm/v/@credona/age-decision?label=JS%20SDK)](https://www.npmjs.com/package/@credona/age-decision)

<details>
<summary><strong>Legend</strong></summary>

**Type**

- `feat`: new feature
- `fix`: bug fix
- `chore`: maintenance or cleanup
- `infra`: infrastructure or CI/CD
- `arch`: internal architecture refactoring
- `test`: test strategy or validation
- `research`: exploration or experimental work
- `docs`: documentation
- `sec`: security hardening

**Impact**

- `X`: breaking public contract or incompatible behavior
- `Y`: backward-compatible public capability
- `Z`: non-breaking internal, maintenance, research, documentation, test or security change

**Versioning**

- X → major version
- Y → minor version
- Z → patch-compatible change
- release impact is determined per component; research and qualification alone do not require a software release

**Repos**

- Core: <https://github.com/credona/age-decision-core>
- AntiSpoof: <https://github.com/credona/age-decision-antispoof>
- API: <https://github.com/credona/age-decision-api>
- JS SDK: <https://github.com/credona/age-decision-js>
- Benchmark: private evaluation and calibration repository
- Docs: <https://github.com/credona/age-decision>

**Status**

- `[ ]` — planned
- `[~]` — in progress / partial
- `[x]` — completed
- `[!]` — blocked
- `-` — not applicable

Repository columns track work in each affected repository; status tracks the overall objective.
Targets are planned milestones, not publication dates or guarantees of synchronized versions.

</details>

## Completed releases

<details>
<summary><strong>v2.0.0 – v2.5.0</strong></summary>

### Completed in v2.0.0

| description                      | core  | antispoof | api   | sdk   | status |
| -------------------------------- | :---: | :-------: | :---: | :---: | :----: |
| privacy-first public contract    | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| removed legacy cred_score        | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| removed estimated age exposure   | `[x]` | -         | `[x]` | `[x]` | `[x]`  |
| removed raw confidence exposure  | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| explicit score ownership         | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| request tracing                  | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| model documentation              | `[x]` | `[x]`     | -     | -     | `[x]`  |
| model binary policy              | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| OpenAPI / contract tests         | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| ZK-ready / proof-ready structure | `[x]` | -         | `[x]` | `[x]` | `[x]`  |

### Completed in v2.1.0

| description                        | core  | antispoof | api   | sdk   | status |
| ---------------------------------- | :---: | :-------: | :---: | :---: | :----: |
| centralized project metadata       | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| centralized compatibility metadata | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| version endpoint                   | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| generated documentation blocks     | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| metadata validation scripts        | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| release tag validation             | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| compatibility documentation        | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| unified CI graph                   | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| Docker runtime validation          | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |

### Completed in v2.2.0

| type  | impact | target | description                                           | core  | antispoof | api   | sdk   | status |
| :---: | :----: | :----: | ----------------------------------------------------- | :---: | :-------: | :---: | :---: | :----: |
| infra | Y      | 2.2.0  | one-command local check                               | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| infra | Y      | 2.2.0  | one-command release preparation                       | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| infra | Y      | 2.2.0  | update-all script                                     | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| infra | Y      | 2.2.0  | check-all script                                      | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| infra | Y      | 2.2.0  | automatic release tagging from metadata after main CI | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| infra | Y      | 2.2.0  | tag-triggered GitHub release workflow                 | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| infra | Y      | 2.2.0  | tag-triggered Docker image workflow                   | `[x]` | `[x]`     | `[x]` | -     | `[x]`  |
| infra | Y      | 2.2.0  | tag-triggered npm publish workflow                    | -     | -         | -     | `[x]` | `[x]`  |
| infra | Y      | 2.2.0  | block push on CI-equivalent failures                  | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| docs  | Z      | 2.2.0  | automate docs generation                              | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| docs  | Z      | 2.2.0  | enforce generated blocks                              | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| infra | Z      | 2.2.0  | test project.json version consistency                 | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| infra | Z      | 2.2.0  | test package.json version consistency                 | -     | -         | -     | `[x]` | `[x]`  |
| infra | Z      | 2.2.0  | test release tag against metadata                     | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |

### Completed in v2.2.1

| type  | impact | target | description                                           | core  | antispoof | api   | sdk   | status |
| :---: | :----: | :----: | ----------------------------------------------------- | :---: | :-------: | :---: | :---: | :----: |
| infra | Y      | 2.2.1  | pre-commit hooks                                      | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| infra | Y      | 2.2.1  | pre-push validation                                   | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| infra | Y      | 2.2.1  | Docker-first local validation                         | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| infra | Y      | 2.2.1  | one-command auto-fix pipeline                         | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| infra | Y      | 2.2.1  | one-command CI-equivalent validation                  | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| infra | Z      | 2.2.1  | single source of truth configuration via project.json | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| infra | Z      | 2.2.1  | generated runtime / compose environment               | `[x]` | `[x]`     | `[x]` | -     | `[x]`  |
| infra | Z      | 2.2.1  | package.json metadata synchronization                 | -     | -         | -     | `[x]` | `[x]`  |
| infra | Z      | 2.2.1  | compatibility.json auto-synchronization               | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| infra | Z      | 2.2.1  | test project metadata consistency                     | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| infra | Z      | 2.2.1  | test package metadata consistency                     | -     | -         | -     | `[x]` | `[x]`  |
| infra | Z      | 2.2.1  | test Docker image metadata consistency                | `[x]` | `[x]`     | `[x]` | -     | `[x]`  |
| infra | Z      | 2.2.1  | dynamic Docker OCI labels from project metadata       | `[x]` | `[x]`     | `[x]` | -     | `[x]`  |
| infra | Z      | 2.2.1  | integration Docker image version synchronization      | -     | -         | -     | `[x]` | `[x]`  |
| docs  | Z      | 2.2.1  | prevent manual documentation drift                    | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| docs  | Z      | 2.2.1  | simplify contributor documentation                    | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| docs  | Z      | 2.2.1  | remove static .env workflow from documentation        | `[x]` | `[x]`     | `[x]` | -     | `[x]`  |
| docs  | Z      | 2.2.1  | document generated configuration policy               | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| chore | Z      | 2.2.1  | remove duplicated local configuration files           | `[x]` | `[x]`     | `[x]` | -     | `[x]`  |
| chore | Z      | 2.2.1  | reduce manual command surface for contributors        | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |

### Completed in v2.2.2 – Release and package hygiene

| type  | impact | target | description                                                  | core  | antispoof | api   | sdk   | status |
| :---: | :----: | :----: | ------------------------------------------------------------ | :---: | :-------: | :---: | :---: | :----: |
| infra | Z      | 2.2.2  | inject changelog content into release description            | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| docs  | Z      | 2.2.2  | generate changelog sections automatically                    | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| infra | Z      | 2.2.2  | prevent Docker image publication from pull request workflows | `[x]` | `[x]`     | `[x]` | -     | `[x]`  |
| infra | Z      | 2.2.2  | publish Docker images only from version tags                 | `[x]` | `[x]`     | `[x]` | -     | `[x]`  |
| infra | Z      | 2.2.2  | delete existing untagged Docker package versions             | `[x]` | `[x]`     | `[x]` | -     | `[x]`  |
| infra | Z      | 2.2.2  | add untagged Docker package cleanup workflow                 | `[x]` | `[x]`     | `[x]` | -     | `[x]`  |
| infra | Z      | 2.2.2  | validate one tagged Docker image per released version        | `[x]` | `[x]`     | `[x]` | -     | `[x]`  |
| infra | Z      | 2.2.2  | ensure SDK npm publication remains tag-only                  | -     | -         | -     | `[x]` | `[x]`  |

### Completed in v2.2.3 – Documentation restructuring

| type  | impact | target | description                                       | core  | antispoof | api   | sdk   | status |
| :---: | :----: | :----: | ------------------------------------------------- | :---: | :-------: | :---: | :---: | :----: |
| docs  | Z      | 2.2.3  | enforce documentation boundaries                  | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| docs  | Z      | 2.2.3  | remove cross-repository duplication               | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| docs  | Z      | 2.2.3  | normalize repository README scope                 | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| docs  | Z      | 2.2.3  | normalize CONTRIBUTING to local workflows         | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| docs  | Z      | 2.2.3  | normalize SECURITY and COMPATIBILITY scope        | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| docs  | Z      | 2.2.3  | enforce absolute GitHub documentation linking     | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| docs  | Z      | 2.2.3  | centralize global documentation in age-decision   | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| docs  | Z      | 2.2.3  | adapt docs generation to concise README structure | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |

### Completed in v2.3.0 – Public contract governance

| type  | impact | target | description                               | core  | antispoof | api   | sdk   | status |
| :---: | :----: | :----: | ----------------------------------------- | :---: | :-------: | :---: | :---: | :----: |
| feat  | Y      | 2.3.0  | stable status contract                    | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| feat  | Y      | 2.3.0  | standardized error code and message model | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| feat  | Y      | 2.3.0  | normalized request validation             | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| feat  | Y      | 2.3.0  | typed SDK error mapping                   | -     | -         | -     | `[x]` | `[x]`  |
| test  | Y      | 2.3.0  | public contract regression tests          | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| docs  | Z      | 2.3.0  | deprecation policy                        | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| docs  | Z      | 2.3.0  | error model documentation                 | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| docs  | Z      | 2.3.0  | status contract documentation             | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |

### Completed in v2.4.0 – Internal architecture refactoring

| type  | impact | target | description                                           | core  | antispoof | api   | sdk   | status |
| :---: | :----: | :----: | ----------------------------------------------------- | :---: | :-------: | :---: | :---: | :----: |
| test  | Y      | 2.4.0  | freeze public contracts before refactoring            | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| arch  | Y      | 2.4.0  | introduce clean architecture boundaries               | `[x]` | -         | -     | -     | `[x]`  |
| arch  | Y      | 2.4.0  | introduce pipeline-oriented architecture              | -     | `[x]`     | -     | -     | `[x]`  |
| arch  | Y      | 2.4.0  | introduce hexagonal orchestration architecture        | -     | -         | `[x]` | -     | `[x]`  |
| arch  | Y      | 2.4.0  | restructure SDK into layered architecture             | -     | -         | -     | `[x]` | `[x]`  |
| chore | Y      | 2.4.0  | isolate domain logic from framework code              | `[x]` | `[x]`     | `[x]` | -     | `[x]`  |
| chore | Y      | 2.4.0  | introduce application use cases                       | `[x]` | `[x]`     | `[x]` | -     | `[x]`  |
| chore | Y      | 2.4.0  | move technical adapters to infrastructure layer       | `[x]` | `[x]`     | `[x]` | -     | `[x]`  |
| chore | Y      | 2.4.0  | replace legacy public names with neutral terminology  | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| chore | Y      | 2.4.0  | centralize public decision constants                  | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| test  | Y      | 2.4.0  | split tests into unit, integration and contract       | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| docs  | Z      | 2.4.0  | document repository architecture                      | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| test  | Y      | 2.4.0  | enforce privacy-safe logs coverage                    | `[x]` | `[x]`     | `[x]` | -     | `[x]`  |
| test  | Y      | 2.4.0  | reject unsupported input types deterministically      | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| sec   | Y      | 2.4.0  | prevent raw downstream responses from public outputs  | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |
| chore | Y      | 2.4.0  | prepare public input model for v3 multi-input support | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`  |

### Completed in v2.5.0 – Model lifecycle, scoring methodology and configuration simplification

| type  | impact | target | description                                          | core  | antispoof | api   | sdk   | docs  | status |
| :---: | :----: | :----: | ---------------------------------------------------- | :---: | :-------: | :---: | :---: | :---: | :----: |
| feat  | Y      | 2.5.0  | model metadata schema                                | `[x]` | `[x]`     | -     | -     | `[x]` | `[x]`  |
| feat  | Y      | 2.5.0  | model registry abstraction                           | `[x]` | `[x]`     | -     | -     | `[x]` | `[x]`  |
| feat  | Y      | 2.5.0  | deterministic model identifiers                      | `[x]` | `[x]`     | -     | -     | `[x]` | `[x]`  |
| feat  | Y      | 2.5.0  | model reproducibility metadata                       | `[x]` | `[x]`     | -     | -     | `[x]` | `[x]`  |
| chore | Z      | 2.5.0  | simplify project.json runtime structure              | `[x]` | `[x]`     | `[x]` | -     | `[x]` | `[x]`  |
| chore | Z      | 2.5.0  | remove dev/prod runtime duplication                  | `[x]` | `[x]`     | `[x]` | -     | `[x]` | `[x]`  |
| chore | Z      | 2.5.0  | replace model paths with model identifiers           | `[x]` | `[x]`     | -     | -     | `[x]` | `[x]`  |
| feat  | Y      | 2.5.0  | public scoring methodology                           | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]` | `[x]`  |
| feat  | Y      | 2.5.0  | versioned scoring policy abstraction                 | `[x]` | `[x]`     | `[x]` | -     | `[x]` | `[x]`  |
| feat  | Y      | 2.5.0  | mathematical definition of cred_decision_score       | `[x]` | -         | `[x]` | `[x]` | `[x]` | `[x]`  |
| feat  | Y      | 2.5.0  | mathematical definition of cred_antispoof_score      | -     | `[x]`     | `[x]` | `[x]` | `[x]` | `[x]`  |
| feat  | Y      | 2.5.0  | mathematical definition of cred_global_score         | -     | -         | `[x]` | `[x]` | `[x]` | `[x]`  |
| test  | Y      | 2.5.0  | score bounds and monotonicity tests                  | `[x]` | `[x]`     | `[x]` | `[x]` | -     | `[x]`  |
| test  | Y      | 2.5.0  | score stability tests                                | `[x]` | `[x]`     | `[x]` | `[x]` | -     | `[x]`  |
| test  | Y      | 2.5.0  | score privacy regression tests                       | `[x]` | `[x]`     | `[x]` | `[x]` | -     | `[x]`  |
| test  | Y      | 2.5.0  | model contract and metadata tests                    | `[x]` | `[x]`     | -     | -     | -     | `[x]`  |
| docs  | Z      | 2.5.0  | model registry documentation                         | `[x]` | `[x]`     | -     | -     | `[x]` | `[x]`  |
| docs  | Z      | 2.5.0  | scoring methodology documentation                    | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]` | `[x]`  |
| sec   | Y      | 2.5.0  | harden privacy-safe logs and public response filters | `[x]` | `[x]`     | `[x]` | `[x]` | -     | `[x]`  |
| docs  | Z      | 2.5.0  | dataset and benchmark transparency                   | `[x]` | `[x]`     | -     | -     | `[x]` | `[x]`  |

</details>

---

## v2.6.0 – Benchmark, calibration, evaluation and reproducibility

| type     | impact | target | description                                                | core  | antispoof | api   | sdk   | benchmark | docs  | status |
| :------: | :----: | :----: | ---------------------------------------------------------- | :---: | :-------: | :---: | :---: | :-------: | :---: | :----: |
| infra    | Y      | 2.6.0  | centralized service contract benchmarks                    | `[x]` | `[x]`     | -     | -     | `[x]`     | -     | `[x]`  |
| infra    | Y      | 2.6.0  | centralized API end-to-end benchmark                       | -     | -         | `[x]` | -     | `[x]`     | -     | `[x]`  |
| infra    | Z      | 2.6.0  | benchmark reporting and aggregate consistency              | -     | -         | -     | -     | `[x]`     | -     | `[x]`  |
| infra    | Z      | 2.6.0  | dataset provenance and scientific eligibility              | -     | -         | -     | -     | `[x]`     | -     | `[x]`  |
| infra    | Z      | 2.6.0  | deterministic calibration and validation corpus            | -     | -         | -     | -     | `[x]`     | -     | `[x]`  |
| infra    | Z      | 2.6.0  | private service traces and resumable Core observations     | `[x]` | `[x]`     | `[x]` | -     | `[x]`     | -     | `[x]`  |
| infra    | Z      | 2.6.0  | Core scientific inference and batch observation            | `[x]` | -         | -     | -     | `[x]`     | -     | `[x]`  |
| research | Z      | 2.6.0  | exploratory Core exact-age and boundary evaluation         | -     | -         | -     | -     | `[x]`     | -     | `[x]`  |
| research | Z      | 2.6.0  | Core decision error rates and statistical uncertainty      | -     | -         | -     | -     | `[x]`     | -     | `[x]`  |
| research | Z      | 2.6.0  | exploratory Core demographic and intersectional fairness   | -     | -         | -     | -     | `[x]`     | -     | `[x]`  |
| infra    | Z      | 2.6.0  | robustness, stability and drift evaluation readiness       | -     | -         | -     | -     | `[x]`     | -     | `[x]`  |
| research | Z      | 2.6.0  | Core calibration search, freeze and internal validation    | `[x]` | -         | -     | -     | `[x]`     | -     | `[x]`  |
| infra    | Z      | 2.6.0  | AntiSpoof scientific calibration framework                 | -     | `[x]`     | -     | -     | `[x]`     | -     | `[x]`  |
| feat     | Y      | 2.6.0  | Core validated calibration runtime integration             | `[x]` | -         | -     | -     | `[x]`     | -     | `[x]`  |
| feat     | Y      | 2.6.0  | AntiSpoof calibration runtime support                      | -     | `[x]`     | -     | -     | -         | -     | `[x]`  |
| feat     | Y      | 2.6.0  | API fusion policy runtime support                          | -     | -         | `[x]` | -     | -         | -     | `[x]`  |
| feat     | Y      | 2.6.0  | SDK contract alignment and calibration isolation           | -     | -         | -     | `[x]` | -         | -     | `[x]`  |
| sec      | Z      | 2.6.0  | policy integrity and Core/AntiSpoof signing support        | `[x]` | `[x]`     | `[x]` | -     | `[x]`     | -     | `[x]`  |
| infra    | Z      | 2.6.0  | calibration lifecycle, distribution and rollback           | -     | -         | -     | -     | `[x]`     | -     | `[x]`  |
| infra    | Z      | 2.6.0  | native, Docker and end-to-end profiling capabilities       | -     | -         | -     | -     | `[x]`     | -     | `[x]`  |
| infra    | Z      | 2.6.0  | latency, throughput and resource measurement tooling       | -     | -         | -     | -     | `[x]`     | -     | `[x]`  |
| infra    | Z      | 2.6.0  | Docker resource lifecycle and isolation                    | -     | -         | -     | -     | `[x]`     | -     | `[x]`  |
| infra    | Z      | 2.6.0  | reproducibility, determinism and replay validation         | -     | -         | -     | -     | `[x]`     | -     | `[x]`  |
| infra    | Z      | 2.6.0  | benchmark campaign planning and orchestration              | -     | -         | -     | -     | `[x]`     | -     | `[x]`  |
| sec      | Z      | 2.6.0  | privacy-preserving reports and public artifact exports     | -     | -         | -     | -     | `[x]`     | -     | `[x]`  |
| infra    | Z      | 2.6.0  | benchmark attestations and internal certification          | -     | -         | -     | -     | `[x]`     | -     | `[x]`  |
| infra    | Z      | 2.6.0  | release bundle integrity and historical provenance         | -     | -         | -     | -     | `[x]`     | -     | `[x]`  |
| test     | Z      | 2.6.0  | cross-component local release qualification                | `[x]` | `[x]`     | `[x]` | `[x]` | `[x]`     | -     | `[x]`  |
| docs     | Z      | 2.6.0  | benchmark and calibration methodology documentation        | -     | -         | -     | -     | -         | `[x]` | `[x]`  |
| test     | Z      | 2.6.0  | final compatibility, release checks and publication review | `[ ]` | `[ ]`     | `[ ]` | `[ ]` | `[ ]`     | `[ ]` | `[ ]`  |

The completed objectives describe implemented and locally qualified capabilities, not publication or independent scientific certification. Independent scientific qualification remains ongoing. Experimental reports are retained in the private Benchmark pending publication-rights review; the software release does not authorize publication or commercial use of dataset-derived policies or results.

---

## v2.6.x – Security, compliance and corrective maintenance

| type  | impact | target | description                                                      | core  | antispoof | api   | sdk   | benchmark | docs  | status |
| :---: | :----: | :----: | ---------------------------------------------------------------- | :---: | :-------: | :---: | :---: | :-------: | :---: | :----: |
| fix   | Z      | 2.6.x  | dependency vulnerability remediation and regression fixes        | `[ ]` | `[ ]`     | `[ ]` | `[ ]` | `[ ]`     | -     | `[ ]`  |
| sec   | Z      | 2.6.x  | release artifact security and dependency license review          | `[ ]` | `[ ]`     | `[ ]` | `[ ]` | `[ ]`     | `[ ]` | `[ ]`  |
| chore | Z      | 2.6.x  | dataset usage rights and scientific results publication review   | -     | -         | -     | -     | `[ ]`     | `[ ]` | `[ ]`  |
| docs  | Z      | 2.6.x  | publication of authorized benchmark reports and scientific results | -     | -         | -     | -     | `[ ]`     | `[ ]` | `[ ]`  |

Correct confirmed vulnerabilities without breaking the existing public contract.

Verify dataset usage rights, scientific results publication permissions
and commercial exploitation restrictions. Publish only authorized and
sanitized benchmark artifacts generated by the benchmark repository.

Scientific publication remains conditional on documented permissions
and does not block unrelated software releases.

## v2.7.0 – Runtime guardrails, documentation and release integration

| type  | impact | target | description                                                             | core  | antispoof | api   | sdk   | benchmark | docs  | status |
| :---: | :----: | :----: | ----------------------------------------------------------------------- | :---: | :-------: | :---: | :---: | :-------: | :---: | :----: |
| sec   | Z      | 2.7.0  | request validation, payload limits, timeouts and safe error handling    | `[ ]` | `[ ]`     | `[ ]` | `[ ]` | -         | -     | `[ ]`  |
| feat  | Y      | 2.7.0  | API authentication hooks and abuse protection                           | -     | -         | `[ ]` | `[ ]` | -         | `[ ]` | `[ ]`  |
| sec   | Z      | 2.7.0  | privacy-safe audit events and runtime security configuration            | `[ ]` | `[ ]`     | `[ ]` | `[ ]` | -         | `[ ]` | `[ ]`  |
| infra | Z      | 2.7.0  | component CI and release orchestrator integration                       | `[ ]` | `[ ]`     | `[ ]` | `[ ]` | `[ ]`     | -     | `[ ]`  |
| docs  | Z      | 2.7.0  | central documentation migration and repository documentation boundaries | `[ ]` | `[ ]`     | `[ ]` | `[ ]` | `[ ]`     | `[ ]` | `[ ]`  |
| docs  | Z      | 2.7.0  | versioned API and SDK references, changelogs and license notices        | `[ ]` | `[ ]`     | `[ ]` | `[ ]` | `[ ]`     | `[ ]` | `[ ]`  |

Target documentation: https://docs.agedecision.credona.io. Retain repository-local README, license, NOTICE where applicable, security and contribution files. Tests remain in each repository. Integrate with the future release orchestrator for dynamic versioning and coordinated publication; shared engineering tools must not centralize component tests. Commercial credentials and quotas are platform responsibilities.

## v2.8.0 – SDK capture UI

| type  | impact | target | description                                                            | core  | antispoof | api   | sdk   | benchmark | docs  | status |
| :---: | :----: | :----: | ---------------------------------------------------------------------- | :---: | :-------: | :---: | :---: | :-------: | :---: | :----: |
| feat  | Y      | 2.8.0  | optional capture UI and headless SDK integration                       | -     | -         | -     | `[ ]` | -         | `[ ]` | `[ ]`  |
| feat  | Y      | 2.8.0  | user-initiated camera capture, permissions and accessible guidance     | -     | -         | -     | `[ ]` | -         | `[ ]` | `[ ]`  |
| feat  | Y      | 2.8.0  | local face and image-quality checks, frame selection and recapture     | -     | -         | -     | `[ ]` | -         | -     | `[ ]`  |
| feat  | Y      | 2.8.0  | configurable capture flow and selected-frame-only transmission         | -     | -         | -     | `[ ]` | -         | -     | `[ ]`  |
| test  | Z      | 2.8.0  | browser compatibility, accessibility and capture privacy qualification | -     | -         | -     | `[ ]` | -         | `[ ]` | `[ ]`  |

The optional capture UI belongs to the existing SDK package. Keep headless usage independent of the UI; local capture checks do not replace server-side validation.

## v2.9.0 – Verification sessions and user-bound trust

| type  | impact | target | description                                                      | core  | antispoof | api   | sdk   | benchmark | docs  | status |
| :---: | :----: | :----: | ---------------------------------------------------------------- | :---: | :-------: | :---: | :---: | :-------: | :---: | :----: |
| feat  | Y      | 2.9.0  | verification session lifecycle and scoped authorization contract | -     | -         | `[ ]` | `[ ]` | -         | `[ ]` | `[ ]`  |
| sec   | Y      | 2.9.0  | session expiry, nonce, audience and policy binding               | -     | -         | `[ ]` | `[ ]` | -         | `[ ]` | `[ ]`  |
| sec   | Y      | 2.9.0  | user-key binding, challenge signing and proof of possession      | -     | -         | `[ ]` | `[ ]` | -         | `[ ]` | `[ ]`  |
| sec   | Z      | 2.9.0  | replay resistance, idempotency and credential isolation          | -     | -         | `[ ]` | `[ ]` | -         | -     | `[ ]`  |
| test  | Z      | 2.9.0  | session protocol, security and capture integration qualification | -     | -         | `[ ]` | `[ ]` | `[ ]`     | `[ ]` | `[ ]`  |

API and SDK implement the generic protocol. Merchant authorization, session issuance authority, billing and operational storage belong to the platform. Only the end user initiates verification.

## v2.10.0 – Runtime integration, optimization and operational readiness

| type  | impact | target | description                                                               | core  | antispoof | api   | sdk   | benchmark | docs  | status |
| :---: | :----: | :----: | ------------------------------------------------------------------------- | :---: | :-------: | :---: | :---: | :-------: | :---: | :----: |
| feat  | Y      | 2.10.0 | supported multi-frame capture, processing and decision fusion             | `[ ]` | `[ ]`     | `[ ]` | `[ ]` | -         | `[ ]` | `[ ]`  |
| infra | Z      | 2.10.0 | component runtime and model-processing optimization                       | `[ ]` | `[ ]`     | `[ ]` | -     | -         | -     | `[ ]`  |
| infra | Z      | 2.10.0 | SDK bundle optimization and package content qualification                 | -     | -         | -     | `[ ]` | -         | -     | `[ ]`  |
| sec   | Z      | 2.10.0 | container and package hardening, SBOM and release integrity               | `[ ]` | `[ ]`     | `[ ]` | `[ ]` | `[ ]`     | -     | `[ ]`  |
| infra | Z      | 2.10.0 | development and deployment compatibility of existing container builds     | `[ ]` | `[ ]`     | `[ ]` | `[ ]` | `[ ]`     | -     | `[ ]`  |
| feat  | Y      | 2.10.0 | privacy-preserving operational and calibration monitoring signals         | `[ ]` | `[ ]`     | `[ ]` | `[ ]` | -         | -     | `[ ]`  |
| test  | Z      | 2.10.0 | latency, throughput, saturation and resource regression qualification     | `[ ]` | `[ ]`     | `[ ]` | -     | `[ ]`     | -     | `[ ]`  |
| infra | Z      | 2.10.0 | benchmark targets for commits, GitHub releases and official image digests | -     | -         | -     | -     | `[ ]`     | -     | `[ ]`  |
| docs  | Z      | 2.10.0 | supported capture protocols, runtime requirements and monitoring          | -     | -         | -     | -     | -         | `[ ]` | `[ ]`  |

Multi-frame integration is planned; enable only qualified configurations. A single-frame pilot remains possible if it meets the applicable acceptance gates. Preserve single-frame compatibility unless a major change is justified. Deployment, PKI, monitoring backends and capacity planning belong to Credona infrastructure.

## Pilot release candidate – Qualification gates

| type  | impact | target | description                                                                       | core  | antispoof | api   | sdk   | benchmark | docs  | status |
| :---: | :----: | :----: | --------------------------------------------------------------------------------- | :---: | :-------: | :---: | :---: | :-------: | :---: | :----: |
| test  | Z      | RC     | final component compatibility, security and privacy qualification                 | `[ ]` | `[ ]`     | `[ ]` | `[ ]` | `[ ]`     | -     | `[ ]`  |
| test  | Z      | RC     | scientific acceptance and performance evidence for the selected pilot scope       | -     | -         | -     | -     | `[ ]`     | -     | `[ ]`  |
| infra | Z      | RC     | applicable calibration integrity and release provenance verification              | `[ ]` | `[ ]`     | `[ ]` | -     | `[ ]`     | -     | `[ ]`  |
| test  | Z      | RC     | published package and container artifact qualification and rollback compatibility | `[ ]` | `[ ]`     | `[ ]` | `[ ]` | `[ ]`     | -     | `[ ]`  |
| docs  | Z      | RC     | pilot integration guide, release evidence and scientific limitations              | -     | -         | -     | -     | -         | `[ ]` | `[ ]`  |

RC is a qualification gate, not a separate software version. Bind the exact runtime, SDK, capture protocol and calibration to the evidence. Define and meet scientific, security, privacy and operational acceptance criteria before user exposure; obtain independent evidence where the intended use or claims require it. Pilot launch also requires platform and infrastructure readiness.

## v3.0.0 – Major contract evolution (conditional)

| type  | impact | target | description                                                           | core  | antispoof | api   | sdk   | benchmark | docs  | status |
| :---: | :----: | :----: | --------------------------------------------------------------------- | :---: | :-------: | :---: | :---: | :-------: | :---: | :----: |
| feat  | X      | 3.0.0  | breaking verification contract changes and SDK migration, if required | `[ ]` | `[ ]`     | `[ ]` | `[ ]` | `[ ]`     | `[ ]` | `[ ]`  |

A major release is required only for affected components with incompatible public changes. The pilot itself does not require v3.0.0; if a breaking change is needed before launch, qualify that actual release candidate.

## Post-pilot improvements and research

| type     | impact | target | description                                                          | core  | antispoof | api   | sdk   | benchmark | docs  | status |
| :------: | :----: | :----: | -------------------------------------------------------------------- | :---: | :-------: | :---: | :---: | :-------: | :---: | :----: |
| feat     | Y      | future | evidence-driven inference, orchestration and capture improvements    | `[ ]` | `[ ]`     | `[ ]` | `[ ]` | -         | -     | `[ ]`  |
| research | Z      | future | merchant-scoped reusable credentials and privacy-preserving recovery | -     | -         | `[ ]` | `[ ]` | `[ ]`     | `[ ]` | `[ ]`  |
| research | Z      | future | hardware-backed user trust and client attestation feasibility        | -     | -         | `[ ]` | `[ ]` | -         | `[ ]` | `[ ]`  |
| research | Z      | future | confidential execution and calibration provisioning feasibility      | `[ ]` | `[ ]`     | `[ ]` | -     | `[ ]`     | `[ ]` | `[ ]`  |
| research | Z      | future | temporal capture, video PAD and advanced replay resistance           | `[ ]` | `[ ]`     | `[ ]` | `[ ]` | `[ ]`     | -     | `[ ]`  |

Future software versions depend on research, feasibility and privacy assessment. These objectives do not require a preceding v3.0.0 release.

## Continuous scientific evaluation and calibration

| type     | impact | target  | description                                                   | core  | antispoof | api   | sdk   | benchmark | docs  | status |
| :------: | :----: | :-----: | ------------------------------------------------------------- | :---: | :-------: | :---: | :---: | :-------: | :---: | :----: |
| research | Z      | ongoing | qualification of new datasets, rights and training overlap    | `[ ]` | `[ ]`     | -     | -     | `[ ]`     | -     | `[ ]`  |
| infra    | Z      | ongoing | multi-dataset aggregation and corpus isolation                | -     | -         | -     | -     | `[ ]`     | -     | `[ ]`  |
| research | Z      | ongoing | independent age-decision, PAD and fairness evaluation         | -     | -         | -     | -     | `[ ]`     | -     | `[ ]`  |
| research | Z      | ongoing | further Core and initial AntiSpoof/API fusion calibration     | -     | -         | -     | -     | `[ ]`     | -     | `[ ]`  |
| research | Z      | ongoing | public reference calibration and reproducibility              | -     | -         | -     | -     | `[ ]`     | -     | `[ ]`  |
| research | Z      | ongoing | comparative single-frame and multi-frame evaluation           | -     | -         | -     | -     | `[ ]`     | -     | `[ ]`  |
| research | Z      | ongoing | robustness, stability, drift and capture integrity evaluation | -     | -         | -     | -     | `[ ]`     | -     | `[ ]`  |
| research | Z      | ongoing | pilot evidence analysis and scientific regression evaluation  | -     | -         | -     | -     | `[ ]`     | -     | `[ ]`  |
| docs     | Z      | ongoing | ongoing publication of authorized results and limitations     | -     | -         | -     | -     | `[ ]`     | `[ ]` | `[ ]`  |

Research runs before, during and after the pilot without a dedicated software version. Checkboxes track outstanding milestones, not completion of research itself. Separate calibration, validation and independent holdout data; freeze candidates before validation. Distinguish physical presentation attacks from digital injection and replay. Record campaign and policy provenance independently of software releases. Publish only authorized, sanitized evidence. Qualify each configuration before activation.

## Release policy

- Each repository owns its tests and validation entrypoints. Pull requests validate code, metadata, generated documentation and tests; they never publish release artifacts.
- Versions are declared in `project.json`; SDK package metadata must remain synchronized. Compatibility metadata governs cross-repository releases.
- Until the release orchestrator is integrated, retain the existing main-CI and version-tag release workflows. After integration, the orchestrator coordinates versioning, qualification, tags and publication without duplicating test suites or publication authority.
- Publish GitHub releases, Docker images and npm packages through validated version-tag workflows. A published version must resolve to its exact source revision and artifact identities; do not overwrite published artifacts or delete versions still required for reproducibility or rollback.
- Keep release notes derived from component `CHANGELOG.md` files and publish versioned changelogs in the central documentation.
- Generate benchmark bundles from project metadata and validated artifacts. Preserve checksums and historical evidence; regenerate corrected derivatives through the controlled workflow, never by editing generated reports manually.
- Benchmark public artifacts must pass privacy, integrity and publication-rights checks. Internal certification does not establish independent scientific or regulatory certification.

---

## Notes

- Patch releases contain backward-compatible fixes; minor releases add backward-compatible capabilities; major releases contain incompatible changes. Internal changes may accompany a minor release. Apply versioning per affected component, not automatically to every repository.
- The roadmap records implementation status, not publication status. Release badges indicate published versions; repository metadata remains authoritative.
- Public documentation target: https://docs.agedecision.credona.io. The public demo is a separate Credona platform deployment and must meet production-like security and privacy requirements before exposure.
- Core owns age decision scoring; AntiSpoof owns presentation attack scoring; API owns verification orchestration and global score aggregation; SDK remains a client, including optional capture UI.
- Benchmark owns scientific evaluation, calibration governance, reproducibility and internal qualification artifacts. Deployment and commercial operations remain outside the component repositories.
- Resolve models through model registries; keep decision-policy parameters outside public runtime metadata. Privacy-first behavior must be invariant. Proof-ready capabilities are not runtime toggles.
