# Experimental Evaluation Protocol

| Field | Value |
|---|---|
| Document ID | DD-EVAL |
| Project | Dhara-Drishti |
| Version | 1.0 |
| Status | Draft / Proposed |
| Purpose | Define comparable baseline/experiment measurements and a predeclared quality gate |
| Last updated | 2026-12-04 |

## 1. Purpose and evaluation principles

This protocol specifies how the proposed single-city pilot will evaluate cost and deformation-map evidence. It is designed so that another researcher can reconstruct the comparison from frozen input/configuration manifests and understand what each metric does and does not mean.

Five dimensions must remain distinct:

1. Agreement with the conventional baseline.
2. Agreement with suitable independent reference data.
3. Spatial coverage of valid deformation estimates.
4. Uncertainty and reliability.
5. Computational cost.

Baseline agreement is **consistency with a comparator**, not ground-truth accuracy. Published maps are only comparison references when observation periods, spatial coverage, and measurement geometry are sufficiently comparable. Lack of a suitable independent reference must be stated rather than hidden.

## 2. Research hypotheses (proposed, untested)

- **H1 — Stage concentration:** Computational cost will be concentrated in a subset of measurable processing stages. This is a hypothesis; profiling must establish whether it is true for the selected pilot.
- **H2 — Budget/quality trade-off:** At least one computational parameter may reduce measured cost, but may also change valid-pixel coverage, LOS estimates, or uncertainty/reliability.
- **H3 — Protocol transfer:** A common experiment protocol may be reusable across city candidates, while data feasibility, geometry, quality, and cost remain city-specific.
- **H4 — CPU feasibility:** A sufficiently bounded single-city pilot may be executable on ordinary CPU-first student hardware. This must be measured, not assumed.

These hypotheses are not findings. No performance or accuracy threshold is implied by them.

## 3. Experimental design and baseline specification

Before a baseline run, record:

| Category | Required record |
|---|---|
| Study definition | City, exact AOI geometry and CRS, observation period, viewing geometry, reference epoch/point convention |
| Input products | Mission/platform, product IDs/type/level, acquisition timestamps, orbit/pass, mode/polarization, footprint, access/license, checksum where practical |
| Auxiliary data | DEM/orbit/atmospheric or other inputs, versions, access and role |
| Processing | Tool/version, workflow, full effective parameters, stage boundaries, exclusions/manual operations |
| Environment | CPU model/core count, RAM, OS, storage, Python/runtime if used, parallelism, background load, network/cloud services |
| Outputs | LOS raster/map, units/sign convention, CRS/grid, valid mask, quality indicators, uncertainty artifact or explicit absence |
| Costs | Stage and end-to-end wall time, CPU utilization if available, peak RAM, scratch/output size, input bytes, network/external compute cost if relevant |
| Reproducibility | Run ID, configuration version/hash, code revision if available, timestamps, failures and deviations |

The conventional baseline is the selected, documented, non-optimized workflow run against the frozen pilot configuration. It is a comparator, not an asserted ground truth. Freeze its input inventory, software, settings, output conventions, and measurement boundary before optimization.

## 4. Computational cost metrics

| Metric | Proposed measurement | Interpretation and caveat |
|---|---|---|
| End-to-end wall-clock time | Monotonic elapsed time from the declared start event to the declared completion event; report staging/network separately and also as total where appropriate | Boundaries must be identical across baseline and experiment; do not mix acquisition download with local compute without stating it |
| Stage-wise runtime | Start/end timestamps around each named stage; include failed and repeated runs | Reveals cost concentration; stage sums may not equal wall time if concurrency exists |
| CPU use | Sample process/system utilization if available; state sampling interval and tool | Missing telemetry is unavailable, not zero CPU |
| Peak RAM | Record process peak resident memory with OS/tool and measurement scope | Memory metrics from different tools/OS should not be treated as identical without checking |
| Scratch/output storage | Measure peak working directory and final output bytes separately | Compression and retained intermediates affect this measure |
| Input data volume | Sum actual input product bytes used; report raw and staged volumes | A smaller input stack may change the scientific comparison |
| External compute / cloud cost | Record billed amount, compute allocation, storage, and transfer when used | Cloud may reduce local wall time while shifting cost; report both, never assume it is free |
| CPU-hours / resource budget | May be derived from documented utilization/time only when measurement method is specified | Do not compare unlike hardware as if equivalent; include raw machine context |

### Computational-efficiency definition

**TO BE DEFINED BEFORE EXPERIMENTS.** Before the first optimization run, the team must specify:

- Which metrics determine a “cost reduction” and whether primary/secondary measures are used.
- Whether the comparison boundary includes data staging, preprocessing, processing, evaluation, and external services.
- Hardware, OS, worker count, warm/cold state, repeat count, and background-load controls.
- How repeated runs and measurement variability are summarized.
- How cost is compared if one metric improves and another worsens.
- Whether output volume or coverage changes alter normalization.

Do not invent numeric runtime, memory, accuracy, or saving thresholds. Do not choose the definition after viewing optimized outputs.

## 5. Map quality, coverage, and uncertainty

### 5.1 Agreement with conventional baseline

For baseline and experiment, compare on a documented common valid-pixel intersection after confirming that CRS, grid, LOS direction, units, sign convention, and temporal reference are compatible. Candidate summary statistics include absolute error, mean absolute error (MAE), root mean squared error (RMSE), robust quantiles, spatial correlation, and deformation-rate difference where both outputs support rates.

#### Raster alignment and comparison procedure

1. **Check the meaning before the grid.** Confirm the same LOS direction/geometry, sign, units, reference epoch or rate interval, temporal reference, and uncertainty interpretation. A rate map and a cumulative displacement map are not directly comparable without a justified conversion.
2. **Check the grid metadata.** Record CRS, affine transform, width/height, pixel spacing, raster origin, and spatial footprint for each raster. Matching CRS labels alone do not prove pixel alignment.
3. **Choose a comparison grid and mask before computing statistics.** Prefer the common native grid when it is already compatible. If transformation is necessary, record the target grid, resampling method, and source/target resolution. Avoid repeated resampling. Use categorical nearest-neighbor resampling for masks; choose and justify an appropriate method for continuous LOS data. Do not interpolate across NoData or invalid regions.
4. **Construct and publish the valid support.** Apply each product's validity rules, then form a common-valid mask for paired pixel differences. State the declared AOI, mask logic, pixel count and area, exclusions, and denominator. Also report each product's valid coverage over the fixed AOI so a shrinking common mask cannot conceal coverage loss.
5. **Account for pixel area.** If cell area varies materially across the comparison grid, report an area-weighted summary or transform to a suitable equal-area grid using a documented method. Do not use pixel count as area without checking the projection.
6. **Compute only preselected metrics.** Preserve the difference raster and calculate the predeclared bias/error/association summaries on the stated support. Report units, sign, denominator, missingness, and any aggregation. Do not select the best metric after seeing the outputs.

The report must include the spatial mask, denominator, excluded pixels, resampling, and difference field. This measures **baseline agreement only**. A low MAE or high correlation cannot establish geophysical accuracy if the baseline is not truth.

### 5.2 Independent-reference agreement

Use GNSS/geodetic observations, or a published/product reference, only after documenting:

- source and method, data/processing lineage, and independence from the tested baseline;
- temporal overlap and reference epoch;
- spatial support and co-location/representativeness;
- geometry, coordinate frame, units, sign convention, and uncertainty.

For a GNSS comparison, project a valid 3-D displacement vector into the radar LOS only when the required vector and look geometry are available. Do not compare vertical-only measurements directly to LOS without an explicit, defensible assumption. Match temporal intervals/reference epochs and account for point-to-pixel representativeness and the reference's stated uncertainty. If the reference is not sufficiently comparable, report it as contextual evidence, not validation.

#### If independent reference data are unavailable

Record `INDEPENDENT REFERENCE: NOT AVAILABLE` (or `NOT COMPARABLE`) with the searches performed, access outcome, and reason for exclusion. Do not enter zero error, treat the baseline as a substitute truth set, or state that independent accuracy was validated. Baseline agreement, valid coverage, output uncertainty/reliability, and computational cost can still be reported as separate dimensions. Before optimization, the quality gate must state how missing independent reference evidence affects a pass decision; if the gate cannot be evaluated under its declared rules, report `NOT EVALUABLE`, not a pass.

### 5.3 Spatial coverage

Define valid coverage against a fixed AOI and explicit mask rule. A proposed measure is:

`valid coverage = area (or pixel count) with accepted LOS estimate / area (or pixel count) in the declared comparison domain`

The denominator, exclusions, resolution, and whether the comparison uses baseline-valid, experiment-valid, or common-valid support must be stated. Report both absolute valid area and the chosen fraction when feasible. A cheaper experiment that loses coverage must show the loss.

### 5.4 Uncertainty and reliability

Report processor-provided uncertainty only with its method, units, reference, and calibration status. If no uncertainty estimate is available, state `not produced` and use supported quality/reliability diagnostics without calling them calibrated uncertainty. Candidate diagnostics include coherence, network connectivity, residuals, temporal consistency, stability to settings, and validity masks; none alone proves accuracy.

Coherence is a phase-consistency indicator for a pair/window, not an independent deformation truth measure. Do not label an uncalibrated quality score as a confidence interval or probability of correctness.

## 6. Controlled optimization experiment protocol

1. Freeze the baseline input manifest, AOI, period, geometry, software versions, settings, and output conventions.
2. Freeze the quality gate, efficiency definition, metric set, masks, and reporting rules.
3. Record hardware/environment and warm/cold state.
4. Execute and retain the baseline outputs and stage measurements.
5. Profile the baseline and identify a measured bottleneck.
6. Select no more than one or two relevant computational parameters; document a testable hypothesis and expected side effects.
7. Change only the selected parameter(s) where practical. Record every unavoidable deviation.
8. Run the experiment under comparable inputs and environment. Preserve failures and incomplete outputs.
9. Validate output geometry, units, LOS metadata, mask, and provenance before computing comparisons.
10. Evaluate baseline agreement, independent-reference agreement if suitable, valid coverage, uncertainty/reliability, and computational cost.
11. Apply the predeclared gate and report a pass, fail, or not evaluable with reason.

## 7. Quality gate

> **QUALITY GATE: TO BE DEFINED BEFORE EXPERIMENTS**
>
> **COMPUTATIONAL-EFFICIENCY DEFINITION: TO BE DEFINED BEFORE EXPERIMENTS**

The written gate must be established before optimization outcomes are inspected. It should specify:

- map-quality metrics and valid comparison support;
- acceptable handling of missing/low-quality areas and coverage loss;
- uncertainty/reliability conditions and what to do if the pipeline supplies no calibrated uncertainty;
- independent-reference evidence required when suitable data exist;
- the cost metrics and comparison boundary;
- numeric tolerances/thresholds, with rationale from the baseline, measurement capability, domain literature, and team review;
- the decision rule for conflicting metrics and insufficient evidence.

No threshold is supplied here. If no defensible threshold can be established, the team must report the gate as unresolved and not claim an optimization passed it.

## 8. Repetition and statistical reporting

Run enough repetitions to characterize measurement noise; the number is **TO BE DEFINED BEFORE EXPERIMENTS** based on available time, hardware stability, and run cost. Report individual values and a preselected summary, not only the best run. Distinguish algorithm variability from operating-system/background variation. If inferential statistics are used, explain sampling, spatial dependence, and interval construction; do not treat millions of correlated pixels as independent samples.

Raster pixels are not generally independent observations. Spatial filtering, resampling, deformation fields, atmospheric signals, and shared input errors can create spatial autocorrelation; treating thousands or millions of pixels as independent can produce misleadingly narrow confidence intervals and overstated significance.

For spatial map comparisons, preserve the common-support mask and describe spatial aggregation. If inference is justified, use a method that respects spatial dependence (for example, spatial block resampling) and explain how block size was selected from observed correlation structure or a defensible physical/processing scale. Report sensitivity to reasonable block choices, the number of blocks/independent units, and the limitations of that approximation. Do not select block size to obtain a preferred result. For sparse independent references, the station/reference unit—not the raster pixel count—is the relevant sampling unit. If the available evidence cannot support statistical inference, report descriptive results without inferential p-values or confidence claims.

## 9. Cross-city evaluation

Only proceed after the single-city D3 decision gate. Use the same protocol where compatible but report city-specific input availability, observation geometry, valid coverage, reference availability, compute, and quality separately. Any change to method, period, or data source must be described. Cross-city transferability is not demonstrated by applying the same software to another city without comparable evidence.

## 10. Result templates (leave blank until measured)

### Run-level summary

| Field | Value |
|---|---|
| Experiment ID / baseline ID | |
| City / AOI / CRS | |
| Observation period / geometry | |
| Input manifest and product IDs | |
| Processor/version/config hash | |
| Hardware / OS / runtime environment | |
| Hypothesis / changed parameter(s) | |
| Run status / deviations / failures | |

### Cost and output comparison

| Dimension | Baseline | Experiment | Difference / interpretation |
|---|---:|---:|---|
| End-to-end wall time and boundary | | | |
| Stage-wise runtime | | | |
| CPU metric / method | | | |
| Peak RAM / method | | | |
| Scratch and output storage | | | |
| External/cloud cost | | | |
| Baseline agreement | | | Comparator consistency only |
| Independent-reference agreement/source | | | If suitable; otherwise state why unavailable |
| Valid coverage and denominator | | | |
| Uncertainty/reliability method and limits | | | |
| Quality gate / efficiency decision | | | |
| Limitations and reproducibility notes | | | |

These templates contain no fabricated results.

## 11. Hypothetical worked example (symbolic; not project results)

This example shows the shape and decision logic of a report. It contains **no measured values, no selected thresholds, and no claim that an experiment has been run**. All symbols below must be replaced only by measured data after the protocol is frozen.

| Report field | Hypothetical entry |
|---|---|
| Experiment / baseline | `EXP-HYP` / `BASE-HYP` (illustrative identifiers only) |
| Cost boundary | Same predeclared boundary for both runs; measured costs are `C_base` and `C_exp` |
| Relative cost change | `r_cost = (C_base - C_exp) / C_base`, when `C_base > 0`; compare to the cost rule frozen in the protocol |
| Baseline agreement | `Q_base-exp`, computed on the predeclared common-valid raster support; compare only to the predeclared quality criterion |
| Valid coverage | `V_base` and `V_exp`, each over the same fixed AOI; report `V_exp - V_base` and the denominators |
| Uncertainty / reliability | `U_base` and `U_exp` using the stated method; if not produced, report `NOT PRODUCED` and apply the gate's stated rule |
| Independent reference | `NOT AVAILABLE` in this hypothetical example; independent accuracy is therefore `NOT EVALUABLE` and is not inferred from baseline agreement |
| Gate wording | `PASS` is allowed only if the predeclared cost rule and all applicable quality, coverage, uncertainty, and missing-reference conditions are satisfied; otherwise report `FAIL` or `NOT EVALUABLE` with the reason |

**Example of appropriately bounded hypothetical wording:** “If the measured cost reduction satisfies the frozen efficiency rule, raster agreement and coverage satisfy the frozen gate, uncertainty/reliability is acceptable under its predeclared rule, and the protocol permits evaluation without an independent reference, the experiment may pass that protocol. Independent-reference accuracy remains unevaluated in this scenario.” This is conditional wording, not a finding.

## 12. Limitations and reporting requirements

The chosen baseline may itself be biased or incomplete. Suitable independent data may not exist. The available satellite geometry may observe only a projection of motion. Atmospheric, orbital, coherence, unwrapping, reference-point, and land-cover effects can limit interpretation. Cost results apply to the measured hardware/software/input configuration and should not be generalized without tests.

Every reported computational saving must be accompanied by its corresponding changes in baseline agreement, independent-reference agreement where available, valid coverage, and uncertainty/reliability. State which dimensions were unavailable and why.

## 13. Related documents

- [Project requirements and success criteria](DOC01_PROJECT_DEFINITION.md)
- [Architecture and data contracts](DOC02_SYSTEM_ARCHITECTURE.md)
- [Module interfaces and tests](DOC03_MODULE_BREAKDOWN.md)
- [Phase gates](DOC04_IMPLEMENTATION_PLAN.md)
- [Data/reference comparability](DATA_AND_RESEARCH.md)
- [Unassigned task catalogue and proposed workstreams](TEAM_AND_TASKS.md)
- [Decision register](DECISION_LOG.md)
