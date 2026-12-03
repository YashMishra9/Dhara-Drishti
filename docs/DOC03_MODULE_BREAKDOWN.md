# DOC03 — Proposed Software Module Specification

| Field | Value |
|---|---|
| Document ID | DD-DOC03 |
| Project | Dhara-Drishti |
| Version | 1.0 |
| Status | Draft / Proposed |
| Purpose | Convert the logical architecture into implementable boundaries and testable contracts |
| Last updated | 2026-12-04 |

## 1. Purpose and design principles

This document proposes a software package structure for a future implementation of the architecture in [DOC02_SYSTEM_ARCHITECTURE.md](DOC02_SYSTEM_ARCHITECTURE.md). It is not a description of existing code. The workspace presently contains documentation only; language, dependencies, file formats, APIs, and schema are **TBD**. Module owners, task owners, and reviewers are unassigned and remain **TBD** in [TEAM_AND_TASKS.md](TEAM_AND_TASKS.md).

Design principles:

1. Keep raw-data access separate from processing and evaluation.
2. Keep scientific conventions (units, LOS geometry, CRS, temporal reference, validity) explicit at module boundaries.
3. Keep baseline and experiment configurations distinguishable and reproducible.
4. Make stage boundaries observable so resource use can be measured.
5. Keep failure status and partial artifacts explicit.
6. Avoid one-file-per-algorithm over-fragmentation; group operations that share data contracts and invariants.
7. Prefer CPU-first, local execution until measured needs justify additional infrastructure.
8. Module boundaries are proposals; no module leads or individual responsibilities are assigned. All owners and reviewers remain **TBD** in [TEAM_AND_TASKS.md](TEAM_AND_TASKS.md).

## 2. Proposed package layout

The following is an illustrative future structure, not a set of existing files. Python is a candidate language, not an approved technology decision.

```text
src/dhara_drishti/
├── config/             # study configuration, validation, provenance
├── data/               # catalogue adapters, acquisition metadata, immutable input manifests
├── validation/         # metadata, spatial/temporal compatibility, input checks
├── preprocessing/      # orbit/DEM preparation, common-grid and co-registration orchestration
├── interferometry/     # interferograms, coherence, filtering, unwrapping adapters
├── deformation/        # time-series estimation, corrections, LOS product generation
├── profiling/          # stage measurements, environment capture
├── experiments/        # frozen baseline, parameter variations, run registry
├── evaluation/         # baseline comparison, independent validation, coverage/uncertainty/cost
├── outputs/            # geospatial packaging, manifests, report tables
└── common/             # typed errors, logging, time/units, shared validation utilities
tests/
├── unit/
├── integration/
├── fixtures/            # synthetic or redistributable, labelled fixtures only
└── benchmarks/          # reproducible benchmark harness; no fake result records
```

Large observations and run products belong outside source control in an explicitly documented data workspace. Package names and exact directory layout remain **PROPOSED** until implementation planning.

## 3. Module dependency graph

```mermaid
flowchart LR
    M00["M00 Configuration, provenance, logging"]
    M01["M01 Data adapters and inventory"]
    M02["M02 Validation and preprocessing"]
    M03["M03 Interferometric processing"]
    M04["M04 Time series and LOS products"]
    M05["M05 Profiling and experiments"]
    M06["M06 Evaluation and validation"]
    M07["M07 Product packaging"]
    M00 --> M01
    M00 --> M02
    M00 --> M03
    M00 --> M04
    M00 --> M05
    M00 --> M06
    M01 --> M02 --> M03 --> M04
    M03 --> M05
    M04 --> M05
    M05 --> M06
    M04 --> M07
    M06 --> M07
```

The graph shows logical dependencies, not runtime orchestration. Data objects and status transitions should be passed through explicit contracts rather than hidden global state.

## 4. Module catalogue

All interfaces and error names below are illustrative. No API, file schema, class, function, or exception has been implemented.

### Pilot classification, candidate tools, and current status

The modules below are proposed logical boundaries for the D3 pilot, not a requirement to build eight separate packages. Tool names are candidates only; no implementation language, library, processor, or output format has been selected.

| Module | Pilot role | Potential implementation tools / unresolved choice | Current status |
|---|---|---|---|
| M00 | Core configuration, provenance, and run records | Runtime and configuration/logging libraries are TBD; Python is only a language candidate | PROPOSED — no implementation |
| M01 | Core candidate-product inventory and input references | Official provider catalogues/APIs or explicit local manifests; access client TBD | PROPOSED — no implementation |
| M02 | Core metadata validation and preprocessing orchestration | Processor-specific operations may use candidate SNAP/S1TBX or ISCE3 components; exact chain and adapter TBD ([DATA_AND_RESEARCH.md](DATA_AND_RESEARCH.md)) | PROPOSED — no implementation |
| M03 | Core conventional interferometric processing | SNAP/S1TBX or ISCE3 are candidates to test against the selected products; neither is selected ([DATA_AND_RESEARCH.md](DATA_AND_RESEARCH.md)) | PROPOSED — no implementation |
| M04 | Core LOS time-series/deformation output | MintPy is a downstream candidate only if the upstream stack is compatible; method and processor TBD ([DATA_AND_RESEARCH.md](DATA_AND_RESEARCH.md)) | PROPOSED — no implementation |
| M05 | Core stage profiling and controlled-run records | Timers and available OS resource counters; collection mechanism and tooling TBD | PROPOSED — no implementation |
| M06 | Core multi-dimensional evaluation | Raster/statistical implementation libraries TBD; metric and gate rules are governed by [EVALUATION_PROTOCOL.md](EVALUATION_PROTOCOL.md) | PROPOSED — no implementation |
| M07 | Core report and product packaging; interactive map is optional | Geospatial output format, report tooling, and any viewer TBD; no web application is required | PROPOSED — no implementation |

Conditional capabilities remain bounded: audited existing-product reuse (D1) is investigated if baseline feasibility fails; sequential phase linking (D2) is considered within M03 only if profiling identifies it as a significant bottleneck; vertical estimation within M04 requires suitable observations and geometry; and additional-city configurations follow the post-pilot gate. These are not mandatory pilot modules or deliverables.

### M00 — Configuration, provenance, logging, and common utilities

| Specification field | Proposed contract |
|---|---|
| 1. Module ID | M00 |
| 2. Name | Configuration, provenance, logging, and common utilities |
| 3. Purpose | Provide stable run identity, validated settings, common units/time handling, and traceability. |
| 4. Scope | Study/run configuration, configuration validation, provenance manifest, logging conventions, unit/CRS labels, run IDs. |
| 5. Responsibilities | Parse approved configuration; validate required fields; resolve effective settings; record source/version/hardware metadata; create structured run/stage events. |
| 6. Non-responsibilities | Does not select a city, invent defaults for missing study facts, process imagery, evaluate quality, or own a database. |
| 7. Inputs | Proposed study configuration, environment facts, software/version metadata. |
| 8. Outputs | Validated configuration object, run manifest, log/event records, provenance references. |
| 9. Dependencies | Standard runtime and configuration format when selected; no processor dependency. |
| 10. Main operations | Load/validate config, canonicalize its representation, assign run ID, append provenance, emit stage start/end/failure. |
| 11. Configuration parameters | AOI, dates, mission/product IDs, geometry, processing settings, output units, cost boundary; values are explicit and versioned. |
| 12. Expected errors | Missing field, invalid date range, malformed CRS/AOI, unsupported unit, unreadable config, duplicate run ID. |
| 13. Validation rules | Required values present; timestamps timezone-aware; units and CRS named; no secret values in committed config; effective settings reproducible. |
| 14. Unit tests | Valid/invalid configs, deterministic config hash, UTC parsing, unit labels, redaction of secrets. |
| 15. Integration tests | A test run writes one manifest and stage log tied to the same run/config ID. |
| 16. Performance considerations | Lightweight; avoid repeated full-config parsing inside pixel loops; logs must not serialize raster arrays. |
| 17. Architecture components | ARC-01 Study configuration; ARC-09 Run workspace/observability. |

### M01 — Data-source adapters, acquisition metadata, and ingestion

| Specification field | Proposed contract |
|---|---|
| 1. Module ID | M01 |
| 2. Name | Data-source adapters, acquisition metadata, and ingestion |
| 3. Purpose | Discover, describe, and stage candidate acquisitions without coupling processing to one provider. |
| 4. Scope | Read-only catalogue queries, product metadata extraction, source manifests, local product staging, checksums. |
| 5. Responsibilities | Represent provider/product identity; record acquisition time, geometry, footprint, product level, access/license state, and source URI; preserve immutable raw inputs. |
| 6. Non-responsibilities | Does not claim an AOI has coverage before query; does not transform raw products or choose the pilot; does not bypass access terms. |
| 7. Inputs | Search criteria, provider response, downloaded or locally staged product, source documentation. |
| 8. Outputs | Acquisition inventory, immutable input references, checksums, retrieval/access status. |
| 9. Dependencies | Official provider APIs/catalogues or local manifest; authentication method if required. |
| 10. Main operations | Search by AOI/time/product, parse metadata, verify identity, stage/read-only source, record retrieval and integrity checks. |
| 11. Configuration parameters | Provider, AOI, time window, mission/product type, orbit/mode constraints, credentials reference (not secret value). |
| 12. Expected errors | Provider unavailable, authentication rejected, no results, incomplete metadata, checksum mismatch, license/access restriction. |
| 13. Validation rules | Product identifier and mission fields are retained; dates and footprint parse; original product is not overwritten; missing metadata is explicit. |
| 14. Unit tests | Synthetic catalogue records, malformed metadata, no-result response, checksum mismatch. |
| 15. Integration tests | Small redistributable/test product or recorded metadata fixture; live access tests are optional and not required for every CI run. |
| 16. Performance considerations | Network transfer and catalogue latency are logged separately from processor runtime; large downloads are streamed and never loaded wholly into memory without need. |
| 17. Architecture components | ARC-02 Inventory and validation; ARC-09 Run workspace. |

### M02 — Input validation and preprocessing orchestration

| Specification field | Proposed contract |
|---|---|
| 1. Module ID | M02 |
| 2. Name | Input validation and preprocessing orchestration |
| 3. Purpose | Check compatibility and prepare accepted observations for the conventional processor. |
| 4. Scope | Metadata validation, spatial/temporal grouping, ancillary checks, orbit/DEM preparation, and co-registration orchestration where applicable. |
| 5. Responsibilities | Reject or quarantine incompatible products; document transformations; verify coverage, geometry, track, acquisition ordering, and required auxiliary inputs. |
| 6. Non-responsibilities | Does not silently resample incompatible acquisitions, change AOI/period to make a run pass, or estimate deformation. |
| 7. Inputs | M01 inventory, frozen study configuration, selected processor requirements, DEM/orbit/auxiliary inputs. |
| 8. Outputs | Validated acquisition set, preprocessing manifest, prepared inputs, explicit warnings/exclusions. |
| 9. Dependencies | M00 configuration/provenance; M01 acquisition inventory; selected processor/manual. |
| 10. Main operations | Validate metadata; check common footprint and geometry; order acquisitions; prepare ancillary files; call co-registration/preprocessing adapter. |
| 11. Configuration parameters | Compatibility tolerances, AOI clipping, orbit files, DEM source/resolution, common grid, permitted exclusions. |
| 12. Expected errors | Coverage mismatch, orbit/geometry incompatibility, missing auxiliary file, invalid CRS, insufficient acquisitions, preprocessing failure. |
| 13. Validation rules | Every exclusion has a reason; geometry and coordinate transformations are recorded; accepted input set matches frozen config. |
| 14. Unit tests | Valid/invalid metadata combinations, overlap checks, time ordering, CRS mismatch, explicit exclusion reasons. |
| 15. Integration tests | Exercise a small known product fixture through validation and preprocessing adapter; verify provenance is updated. |
| 16. Performance considerations | Estimate input volume before expensive operations; memory-map/window data if supported by chosen tool; measure preprocessing as its own stage. |
| 17. Architecture components | ARC-02 Inventory and validation; ARC-03 Preparation/baseline. |

### M03 — Interferometric processing

| Specification field | Proposed contract |
|---|---|
| 1. Module ID | M03 |
| 2. Name | Interferometric processing |
| 3. Purpose | Orchestrate the selected conventional chain from prepared phase-bearing observations to phase/coherence products suitable for deformation estimation. |
| 4. Scope | Co-registration, interferogram formation, coherence estimation, filtering, phase unwrapping, and optional processor-supported phase-linking/corrections. |
| 5. Responsibilities | Execute documented processor stages; capture each stage's exact settings and outputs; preserve the baseline configuration; expose failures and quality masks. |
| 6. Non-responsibilities | Does not promise a single preferred algorithm, optimize before profiling, treat coherence as accuracy, or claim unwrapped phase is displacement. |
| 7. Inputs | Prepared phase-bearing observations, orbit/DEM/geometry, processing config. |
| 8. Outputs | Interferograms, coherence/quality layers, unwrapped phase, connected-component/validity metadata, stage manifest. |
| 9. Dependencies | M00, M02, selected open-source or verified processor and its documented auxiliary dependencies. |
| 10. Main operations | Build acquisition pairs/network; execute co-registration; form interferograms; calculate coherence; filter/unwrap; preserve masks and logs. |
| 11. Configuration parameters | Pair/network rules, filtering, unwrapping, coherence window, topographic phase/DEM handling, optional phase linking; all TBD until selected. |
| 12. Expected errors | Processor nonzero exit, missing phase data, co-registration failure, phase unwrap failure, empty/invalid coherence product, insufficient disk/RAM. |
| 13. Validation rules | Stage outputs exist and parse; dimensions/geometry match expected grid; warnings and invalid regions retained; all settings recorded. |
| 14. Unit tests | Config translation, stage-status mapping, output-manifest validation, deterministic pair-list generation. |
| 15. Integration tests | Small public/synthetic fixture through a processor workflow; compare product metadata and expected stage outputs, not fabricated city findings. |
| 16. Performance considerations | Stage-by-stage timing, peak memory and scratch storage; avoid hidden parallelism that makes resource accounting ambiguous. |
| 17. Architecture components | ARC-03 Preparation/conventional baseline. |

### M04 — Time-series analysis, corrections, LOS estimation, and map generation

| Specification field | Proposed contract |
|---|---|
| 1. Module ID | M04 |
| 2. Name | Time-series and LOS deformation |
| 3. Purpose | Convert suitable processed interferometric observations into a documented LOS displacement product. |
| 4. Scope | Time-series inversion/estimation, reference convention, optional atmospheric/orbital corrections where selected, LOS map and mask generation. |
| 5. Responsibilities | State reference epoch/point, units, sign, geometry, valid support, uncertainty availability, and processing assumptions. |
| 6. Non-responsibilities | Does not label LOS as vertical, infer a subsidence cause, promise calibrated uncertainty, or perform city-wide extrapolation outside observed valid pixels. |
| 7. Inputs | M03 interferograms/unwrapped phase/coherence, geometry, temporal network, config and quality rules. |
| 8. Outputs | LOS displacement/time-series or rate product as supported, validity mask, quality indicators, uncertainty artifact if method supplies one. |
| 9. Dependencies | M00 configuration; M03 processing outputs; selected time-series software/method. |
| 10. Main operations | Validate network, invert/estimate time series, apply documented corrections, select/reference epoch, derive stated output, attach geometry and masks. |
| 11. Configuration parameters | Inversion method, reference location/epoch, correction choices, temporal sampling, valid-pixel criteria; TBD. |
| 12. Expected errors | Disconnected network, insufficient valid observations, reference instability, nonconvergence, incompatible geometry, unsupported correction. |
| 13. Validation rules | Units/sign and CRS declared; LOS direction retained; mask matches raster grid; no vertical conversion absent documented geometry. |
| 14. Unit tests | Reference/units handling, mask alignment, metadata round-trip, synthetic known LOS sign tests where physically defined. |
| 15. Integration tests | Process a small controlled pair/time-series fixture; verify output manifest links back to input acquisitions and M03 outputs. |
| 16. Performance considerations | Record inversion/correction stage costs and array sizes; storage and memory can scale with pixels and acquisition count. |
| 17. Architecture components | ARC-04 LOS product; ARC-03 Conventional baseline. |

### M05 — Stage profiling and experiment management

| Specification field | Proposed contract |
|---|---|
| 1. Module ID | M05 |
| 2. Name | Profiling and experiment management |
| 3. Purpose | Capture computational cost under controlled conditions and keep experiment changes auditable. |
| 4. Scope | Stage timers/resource observations, environment capture, baseline snapshot, parameterized run records, experiment registry. |
| 5. Responsibilities | Define measurement boundaries, record available metrics, link experiments to baseline/config, and retain failures and deviations. |
| 6. Non-responsibilities | Does not decide the quality gate after results; does not call an optimization successful based only on runtime. |
| 7. Inputs | M00 run config, M03/M04 stage events, hardware/environment measurements. |
| 8. Outputs | Stage profile, end-to-end record, experiment manifest, failed-run reason, baseline/experiment links. |
| 9. Dependencies | M00; processing stage instrumentation; OS/hardware metric collection chosen later. |
| 10. Main operations | Start/stop stage timers; sample CPU/RAM/storage when available; snapshot baseline; validate controlled parameter diff; report cost. |
| 11. Configuration parameters | Measurement interval, warm/cold state, repetitions, timing boundary, monitored resources; values set before experiments. |
| 12. Expected errors | Missing stage boundary, incomparable hardware, incomplete metric, duplicate experiment ID, baseline/config drift. |
| 13. Validation rules | Unknown metric is `unavailable`, not zero; changed parameters match declaration; configuration and input hashes match recorded run. |
| 14. Unit tests | Timer/status behavior, metric missingness, diff detection, manifest validation. |
| 15. Integration tests | Baseline/experiment harness records each processing stage and links output artifact IDs. |
| 16. Performance considerations | Monitoring overhead is measured or bounded; sampling does not dominate short stages; include monitoring method in provenance. |
| 17. Architecture components | ARC-05 Stage profiler; ARC-06 Experiment manager; ARC-09 Run workspace. |

### M06 — Evaluation and independent validation

| Specification field | Proposed contract |
|---|---|
| 1. Module ID | M06 |
| 2. Name | Evaluation and validation |
| 3. Purpose | Report the distinct evidence dimensions and apply a gate frozen before optimization. |
| 4. Scope | Baseline agreement, independent-reference comparison, valid coverage, uncertainty/reliability, cost, controlled-run decision. |
| 5. Responsibilities | Check comparability; use common valid support; report metrics, denominators, masks, uncertainty, limitations, and gate status separately. |
| 6. Non-responsibilities | Does not call baseline agreement ground truth, repair invalid data silently, or invent numerical thresholds. |
| 7. Inputs | M04 baseline/experiment products, M05 metrics, independent references if suitable, frozen evaluation protocol. |
| 8. Outputs | Metric tables, reference comparability record, coverage/uncertainty summaries, gate outcome, report-ready evidence. |
| 9. Dependencies | M00 config/provenance; M04 maps; M05 run metrics; [EVALUATION_PROTOCOL.md](EVALUATION_PROTOCOL.md). |
| 10. Main operations | Align compatible products; form common valid mask; calculate preselected metrics; assess reference suitability; summarize cost and changes. |
| 11. Configuration parameters | Metric set, masks, exclusions, reference rules, quality gate, efficiency definition; all frozen before experiments. |
| 12. Expected errors | Incompatible CRS/units/period/geometry; no common valid support; unavailable reference; unapproved threshold; incomplete cost record. |
| 13. Validation rules | Gate version predates experiment; result reports comparison type correctly; baseline and independent validation are separate; all cost claims pair quality, coverage, uncertainty. |
| 14. Unit tests | Metric edge cases, empty masks, units, denominators, unavailable references, gate-state logic. |
| 15. Integration tests | Recompute report tables from controlled fixtures and manifests; compare a known synthetic case without presenting it as city evidence. |
| 16. Performance considerations | Avoid loading all rasters when windowed evaluation suffices; record evaluation compute separately if non-negligible. |
| 17. Architecture components | ARC-07 Evaluation and gate. |

### M07 — Product packaging and research reporting

| Specification field | Proposed contract |
|---|---|
| 1. Module ID | M07 |
| 2. Name | Product packaging and reporting |
| 3. Purpose | Present LOS maps and research evidence with sufficient metadata and caveats for review. |
| 4. Scope | Geospatial export, product manifest, cost/quality tables, figures, report, and optional map interface. |
| 5. Responsibilities | Preserve source run IDs, geometry, period, units, validity masks, uncertainty availability, cost, limitations, and validation status. |
| 6. Non-responsibilities | Does not invent missing metadata, imply a reference is ground truth, or turn the prototype into an operational planning system. |
| 7. Inputs | M04 map products, M05 run records, M06 evaluation outputs, M00 provenance. |
| 8. Outputs | Georeferenced LOS product, run/evaluation manifest, figures, report, optional visualization-ready data. |
| 9. Dependencies | Selected geospatial formats and optional visualization technology; no API/database requirement assumed. |
| 10. Main operations | Validate product metadata; export approved layers; render report tables; include status labels and source links. |
| 11. Configuration parameters | Output format, CRS, map styling, report template, privacy/licensing controls; TBD. |
| 12. Expected errors | Missing provenance, invalid CRS, incompatible layer grids, undisclosed external data license, report-generation failure. |
| 13. Validation rules | Map/metadata sidecar agree; illustrative data clearly labelled; unvalidated/partial layers carry status; published files can be traced to runs. |
| 14. Unit tests | Metadata serialization, unit labels, status/caveat rendering, broken report inputs. |
| 15. Integration tests | Build a report from a fixture run and verify every reported value links to the source artifact/metric table. |
| 16. Performance considerations | Avoid duplicating large rasters in report generation; generate overviews/tiles only if justified and counted. |
| 17. Architecture components | ARC-08 Product packaging; ARC-09 Run workspace/observability. |

## 5. Proposed interface examples

The signatures below are illustrative design proposals, not frozen or implemented interfaces. Error names are descriptive placeholders, not actual classes.

```python
def inventory_acquisitions(
    query: "AcquisitionQuery",
) -> "AcquisitionInventory":
    """Search and record candidate products; may raise a proposed DataAccessError."""
    ...

def validate_study_inputs(
    inventory: "AcquisitionInventory",
    study: "StudyConfiguration",
) -> "ValidationReport":
    """Check metadata and coverage; may raise a proposed InvalidStudyInputsError."""
    ...

def run_baseline(
    inputs: "ValidatedInputs",
    configuration: "ProcessingConfiguration",
) -> "RunManifest":
    """Execute the selected baseline and return explicit stage/output status."""
    ...

def run_experiment(
    baseline: "RunManifest",
    parameter_changes: "ParameterChanges",
) -> "RunManifest":
    """Run a controlled variation; reject undeclared baseline drift."""
    ...

def evaluate_runs(
    baseline: "RunManifest",
    experiment: "RunManifest",
    protocol: "EvaluationProtocol",
) -> "EvaluationReport":
    """Evaluate only under the frozen protocol and compatible spatial support."""
    ...
```

`AcquisitionQuery`, `RunManifest`, and other names are conceptual data contracts. Their exact structure and exception behavior must be established before implementation.

## 6. Configuration ownership, error handling, and logging

Configuration is owned by M00 as a technical boundary, not by an individual member. Study-level fields (city, AOI, dates, geometry) must not be hidden inside processor defaults. Evaluation settings and numeric gates must be versioned separately from run settings and frozen before optimization.

Errors should identify the stage and run, distinguish invalid inputs from unavailable providers, processing failure, resource exhaustion, and evaluation incompatibility, and preserve partial artifacts with explicit status. No blanket catch may report a failed run as successful. Structured logs should record timestamps, stage, run ID, duration, and available resource metrics without logging credentials or raw pixel values.

## 7. Testing and integration strategy

| Test level | Proposed purpose | Data |
|---|---|---|
| Unit | Validate config, dates, metadata, units, coordinate transforms, masks, and metric edge cases | Synthetic fixtures and small metadata records |
| Module integration | Verify adapter → validation → processing contract and manifest linkage | Small, licensed sample products where possible |
| Pipeline integration | Verify a baseline run creates expected stage records and LOS metadata | Small approved sample, with run status and limitations |
| Experiment regression | Ensure only declared parameters differ and all required metrics are reported | Frozen baseline fixture/config |
| Benchmark | Measure runtime/RAM/storage on a named CPU-first machine under repeatable conditions | Exact input IDs and environment recorded |
| Documentation | Check links, diagrams, tables, and generated report text | Repository docs and fixture manifests |

Tests requiring large products, credentials, or external access must be explicitly marked and must not be the only validation path. GPU-only tests are not part of the baseline requirement. No test command or CI provider is selected.

## 8. Module traceability

The `ARC-*` identifiers refer to unique logical components in [DOC02_SYSTEM_ARCHITECTURE.md](DOC02_SYSTEM_ARCHITECTURE.md). The `ART-*` identifiers below are proposed artifact classes, not existing files or schemas.

| Artifact ID | Proposed artifact | Minimum traceability fields |
|---|---|---|
| ART-01 | Study and run configuration manifest | Study/run ID, city candidate, AOI/CRS, period, geometry, effective settings, version/hash |
| ART-02 | Candidate and validated input inventory | Provider/product IDs, dates, footprints, access/license state, exclusions and reasons |
| ART-03 | Baseline processing package | Parent run ID, processor/version/settings, stage outputs, status and provenance |
| ART-04 | LOS map package | Raster/grid, units/sign, LOS geometry, period/reference, validity/quality support, uncertainty availability |
| ART-05 | Stage profile | Stage boundaries, wall time, available resources, hardware/OS, unavailable metrics |
| ART-06 | Controlled experiment manifest | Baseline ID, declared parameter changes, input/config identity, run conditions, deviations/failures |
| ART-07 | Evaluation bundle | Frozen protocol/gate version, comparison masks, metrics, reference comparability, decision outcome |
| ART-08 | Final product/report bundle | Product IDs, maps/tables, limitations, source links, licenses and lineage |
| ART-09 | Run registry and logs | Run/stage IDs, timestamps, status, failure details and artifact references |

| Architecture component | Module(s) | Input artifacts | Output artifacts | Proposed tests |
|---|---|---|---|---|
| ARC-01 Study configuration | M00 | Candidate scope, ART-02 | ART-01 | Config validation, canonical hash and provenance tests |
| ARC-02 Inventory and validation | M01, M02 | Catalogue records, ART-01 | ART-02 | Adapter fixtures, access/exclusion and spatial/temporal compatibility tests |
| ARC-03 Preparation and conventional baseline | M02, M03 | ART-01, ART-02 | ART-03 | Small end-to-end baseline fixture and manifest linkage |
| ARC-04 LOS product | M04 | ART-03 | ART-04 | Geometry, units, LOS metadata and mask-alignment tests |
| ARC-05 Stage profiler | M05 | ART-03, ART-04, run events | ART-05 | Measurement-boundary, missing-metric and resource-record tests |
| ARC-06 Experiment manager | M05 | ART-01, ART-03, ART-05 | ART-06 | Declared-diff, frozen-baseline and run-lineage tests |
| ARC-07 Evaluation | M06 | ART-04, ART-05, ART-06, suitable references | ART-07 | Metric, comparability, common-support and gate tests |
| ARC-08 Product packaging | M07 | ART-04, ART-07, ART-09 | ART-08 | Report provenance, license and metadata checks |
| ARC-09 Workspace and observability | M00, M05, M07 | Run events and artifacts | ART-09 | Integrity, status lifecycle and artifact-link tests |

## 9. Future extension points

After the pilot gate, extensions may include additional city configurations, alternative missions, additional viewing geometries, optional vertical estimation, richer map visualization, or a separately justified cloud adapter. Each extension must preserve the baseline and evaluation contracts, receive a decision-log entry, and remain within verified data rights and compute constraints.
