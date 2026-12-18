# Calibration and scientific evaluation

Calibration is a versioned decision-policy lifecycle, separate from model training and component software releases. Public summaries describe scope, validation status and limitations, never private policy parameters or score distributions.

## Candidate lifecycle

Declare the objective, candidate search and acceptance protocol before selection. Select on calibration data, freeze the candidate, bind its provenance and evaluate on separate validation data. Protect independent holdout data from selection. Promote only candidates with the required evidence; record model, service and contract compatibility, integrity, activation, archival and rollback. Policy signing and verification are separate from empirical acceptance. The SDK does not consume private policies.

| Component | v2.6.0 software capability |
|---|---|
| Core | Candidate selection, freeze, validation and signed-policy runtime consumption. |
| AntiSpoof | Calibration search, freeze, validation and signed distribution contracts; runtime policy support. |
| API | Runtime fusion-policy support and integration tests. |

These capabilities do not imply scientific acceptance, independent holdout evidence or permission to activate a particular calibration.

A public default configuration is not necessarily a scientifically calibrated public reference policy. A validated private policy is not proof of globally optimal parameters or calibrated probabilities. Real-data PAD and fusion research, public reference calibration and independent validation remain ongoing.

## Age-decision evaluation

An age-decision protocol declares its exact-age range and requested minimum ages before evaluation. The expected eligibility is defined by the labeled age and requested boundary. Evaluate the three-way result against binary eligibility; report exact-age and boundary groups with their own support. A populated cell does not establish adequate statistical power.

| Metric | Numerator | Denominator |
|---|---|---|
| Correct allow | Eligible observations with `allow` | All eligible observations |
| False deny | Eligible observations with `deny` | All eligible observations |
| Correct deny | Ineligible observations with `deny` | All ineligible observations |
| False allow | Ineligible observations with `allow` | All ineligible observations |
| Inconclusive | Observations with `inconclusive` | All observations |

Per-age outcome distributions use all observations in that age group. Do not add conditional error rates with different denominators to obtain a global error probability. Zero support means unavailable, not zero error. Wilson intervals at nominal 95% confidence quantify sampling uncertainty under their assumptions; they do not correct selection bias, contamination, dependence or multiple comparisons. Ranges across policies are not confidence intervals and must not be combined into one confusion matrix. Keep separate report generations distinct when their contents or provenance differ.

## Fairness

Use documented dataset labels for age, sex, ethnicity and their supported pairwise intersections. Record group support, outcome distributions, eligibility-conditioned error rates, inconclusive rate and uncertainty. Require adequate group and metric-denominator support; compare supported groups within a declared dimension. Where comparison is unavailable, state that explicitly. Exploratory disparities and sparse intersections cannot establish absence of bias or population-wide fairness. Publish aggregates only when authorized; never expose individual labels or observations.

## Presentation attack detection and fusion

Separate bona fide presentations from physical attack classes and from digital injection, replay and session-integrity threats. Measure attack errors and bona fide errors with separate denominators and report attack class, support, acquisition failures and limitations where permitted. Synthetic observations support development but cannot independently qualify physical attacks.

Fusion research requires paired observations with compatible model and policy identities, ground truth for eligibility and presentation authenticity, and a declared fusion rule. Compare combined error rates and inconclusive outcomes, accounting for component error dependence. A binary PAD response or successful integration test is not a measured PAD detection rate or end-to-end accuracy result.

## Reporting

See [Dataset usage](DATASET_USAGE.md) for corpus eligibility and publication rights. Publish aggregate decision metrics, uncertainty, sample support and sanitized provenance only; public API score fields do not authorize score publication in benchmark artifacts.
