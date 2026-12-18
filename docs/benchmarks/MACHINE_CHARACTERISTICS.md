# Runtime measurement and reproducibility

Performance depends on the target, protocol, workload and environment. Record processor and available CPU capacity, memory, accelerator, operating system, runtime/container versions, execution mode, concurrency, duration and relevant workload settings. Keep exact commands and private environment details in authorized execution records; disclose only sanitized metadata.

## Measurements

- Latency distribution, throughput and error counts under the declared workload.
- Native process and Docker cgroup CPU/memory, with sampling interval and duration.
- Startup, idle/load behavior, host baseline and overhead where measured.
- Container image and writable-layer footprint, with their scope explicitly distinguished.

Report measured extrema only: percentiles cannot substitute for a minimum or maximum. Unavailable extrema must remain `null`. A single API container footprint is not the total of all downstream services or their unique layers. A short profile is not sustained capacity evidence. Do not extrapolate to production SLAs or cost per decision without representative workload and infrastructure evidence.

## Campaign targets

The current development workflow records exact source revisions. Planned campaign extensions explicitly distinguish development commits, GitHub releases (tag resolved to a commit and artifact hashes), and official container images (immutable digest and platform, not a mutable tag alone). These are separate qualification targets; retain each campaign's original provenance. Do not label a development image as an official release image.

## Reproducibility

Document model and policy identities, data manifests, protocol, runner, environment, seed where applicable and artifact hashes. Preserve dirty working-tree indicators and missing dependencies. Historical commit identifiers alone cannot reconstruct unrecorded changes. Reproducible validation, deterministic report regeneration and exact experimental replay are different claims.

The authorized Benchmark workflow uses its campaign registry, full native and Docker validation, and portable artifact validation. Portable validation deliberately excludes private scientific execution. Dry-run verifies planning, not empirical execution. Historical locks and corrected aggregate provenance are maintained in the private Benchmark.
