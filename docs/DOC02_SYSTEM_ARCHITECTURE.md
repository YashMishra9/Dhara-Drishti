# DOC02 — System Architecture

| Field | Value |
|---|---|
| Document ID | DD-DOC02 |
| Project | Dhara-Drishti |
| Version | 1.0 |
| Status | Draft / Proposed |
| Purpose | Specify the proposed system boundary, processing/data flows, conceptual contracts, and failure handling |
| Last updated | 2026-12-04 |

## 1. Purpose and status

This document defines a **proposed, tool-agnostic logical architecture** for the single-city D3 pilot. It translates the charter in [DOC01_PROJECT_DEFINITION.md](DOC01_PROJECT_DEFINITION.md) into a system boundary that can be implemented after data and software choices are verified. No executable processor, API, database, output schema, or deployment is currently implemented or selected.

The architecture separates research/data discovery, configuration and provenance, input validation, conventional processing, profiling, controlled experiments, evaluation, and product generation. This permits stage-wise measurement, controlled comparisons, explicit failures, and future cross-city reuse without assuming distributed infrastructure.

## 2. Architectural goals and principles

| Goal | Architectural consequence |
|---|---|
| One reproducible pilot before scaling | A run is bound to a frozen city/AOI/period/geometry/input configuration. |
| CPU-first operation | The core pipeline has no GPU-only dependency; concurrency and memory use are measured before expansion. |
| Baseline and experiment comparability | Baseline is immutable after freezing; an experiment records only intended parameter differences and unavoidable deviations. |
| Research integrity | Baseline agreement and independent validation are separate evidence channels; unknown values remain unknown. |
| Measurable cost | Each processing stage has a defined start/end boundary and emits available timing/resource observations. |
| Data integrity | Raw products are immutable; intermediates and final products are separated and linked by provenance. |
| Maintainable extension | Processing, experiment control, evaluation, and visualization are separate logical components. |
| No premature technology lock | Component contracts are conceptual until selected; local files are a proposed simplest pilot storage option, not an approved schema. |

## 3. System context (Diagram A)

```mermaid
flowchart LR
    S["SAR data providers<br/>Sentinel-1 / optional NISAR / others"]
    G["Potential geodetic references<br/>availability TBD"]
    P["Published maps and papers<br/>comparability review required"]
    D["DEM and contextual datasets<br/>optional"]
    R["Research team<br/>all individual roles TBD"]
    U["Potential scientific / planning users"]
    DD["Dhara-Drishti<br/>single-city CPU-first research workflow"]
    S -->|"candidate phase-preserving products"| DD
    G -->|"independent observations if suitable"| DD
    P -->|"context or comparison, not automatic ground truth"| DD
    D -->|"topographic/context input if justified"| DD
    R -->|"study config, checks, interpretation"| DD
    DD -->|"LOS maps, provenance, resource and evaluation report"| R
    DD -->|"research evidence with caveats"| U
```

The external sources are candidates only; no city-specific acquisition or reference has been secured. Users are potential recipients of an evidence package, not confirmed operational users. Candidate source and access details are in [DATA_AND_RESEARCH.md](DATA_AND_RESEARCH.md).

## 4. End-to-end architecture (Diagram B)

```mermaid
flowchart TB
    CFG["ARC-01 Study configuration<br/>city, AOI, period, geometry"]
    INV["ARC-02 Input inventory and validation<br/>IDs, metadata, access, checks"]
    PRE["ARC-03 Preparation and conventional baseline"]
    LOS["ARC-04 LOS deformation product<br/>validity / quality / uncertainty"]
    PROF["ARC-05 Stage profiler"]
    EXP["ARC-06 Controlled experiment manager"]
    EVAL["ARC-07 Evaluation and gate"]
    STORE["ARC-09 Run workspace and provenance"]
    OUT["ARC-08 Product packaging and report"]
    CFG --> INV --> PRE --> LOS
    CFG --> PRE
    PRE --> PROF
    PRE --> EXP
    PROF --> EXP
    LOS --> EVAL
    PROF --> EVAL
    EXP --> LOS
    EXP --> EVAL
    INV --> STORE
    PRE --> STORE
    EXP --> STORE
    EVAL --> OUT
    LOS --> OUT
    STORE --> OUT
```

The diagram distinguishes processing outputs from evaluation. A reference comparison enters evaluation as a separate input, not as a substitute for the conventional baseline. ARC identifiers are mapped to proposed software modules in [DOC03_MODULE_BREAKDOWN.md](DOC03_MODULE_BREAKDOWN.md).

## 5. Data-flow architecture

1. **Research inventory:** record candidate mission/product, acquisition identifiers, timestamps, orbit/geometry, footprints, access state, and product license.
2. **Study configuration:** specify city candidate, fixed AOI, time interval, geometry/track constraints, reference choice/status, and software/configuration versions. Freeze this before baseline runs.
3. **Input validation:** check product type, metadata, coverage, temporal and geometric compatibility, checksums, and required auxiliary inputs. A missing required value blocks the run or marks the relevant output unavailable.
4. **Baseline processing:** create intermediates using a documented conventional workflow. Keep per-stage boundaries and configuration fixed.
5. **Output and profiling:** create an LOS product, masks/quality support, uncertainty where supported, and stage/resource records.
6. **Experiment:** clone the frozen baseline configuration and modify one or two explicitly named parameters. Do not silently change area, acquisitions, mask, software version, or resource conditions.
7. **Evaluation:** compare on documented common valid support; evaluate external references independently; report cost, coverage, uncertainty, and failures.
8. **Packaging:** write a human-readable report and machine-readable manifest linking outputs to inputs, configurations, software, and metrics.

## 6. Detailed processing architecture (Diagram C)

```mermaid
flowchart LR
    A["Phase-preserving SAR acquisitions<br/>product level TO VERIFY"] --> B["Metadata and footprint checks"]
    B --> C["Orbit / auxiliary data and DEM checks"]
    C --> D["Common geometry and co-registration"]
    D --> E["Interferogram formation"]
    E --> F["Coherence / phase-quality indicators"]
    E --> G["Filtering and phase unwrapping<br/>methods TBD"]
    F --> G
    G --> H["Time-series / deformation estimation"]
    H --> I["LOS displacement map"]
    I --> J["Validity mask, quality support,<br/>uncertainty where supported"]
    J --> K["Georeferenced output + provenance"]
```

This is a conceptual workflow, not a commitment to a specific processor or exact ordering of optional corrections. The chosen processing manual must define actual inputs, operations, parameters, and outputs. A failed stage must not produce a success-shaped map.

### Measurement concepts that must remain distinct

- **SAR imagery:** calibrated complex or detected radar measurements and metadata; not itself a displacement map.
- **Interferogram:** phase difference formed from compatible complex acquisitions; phase contains contributions beyond ground motion, including topographic, atmospheric, orbital, noise, and decorrelation effects.
- **Interferometric phase:** wrapped phase is modulo a full cycle. It must not be interpreted directly as displacement without appropriate processing, unwrapping/reference conventions, and error treatment.
- **LOS displacement:** displacement projected along the radar line of sight. A vertical component cannot be read directly from LOS without suitable geometry and assumptions.
- **Coherence:** a measure of phase consistency for a pair/window. It can help characterize data quality but is not an accuracy metric or independent validation.
- **Processing output vs validation:** a result produced by the workflow is not independently validated merely because it agrees with another workflow using similar inputs.

## 7. Baseline and optimization flow (Diagram D)

```mermaid
flowchart TD
    F["Freeze input inventory, AOI, period, geometry, versions"]
    B["Execute conventional baseline"]
    O["Store baseline outputs and complete stage/resource record"]
    G["Define and approve quality gate + efficiency definition"]
    P["Profile stages and identify observed bottleneck"]
    X["Select at most 1-2 parameters"]
    E["Run controlled experiment(s) against frozen baseline"]
    C["Compare costs on same declared boundary"]
    Q["Compare quality, coverage, uncertainty, independent references"]
    D{"Gate and feasibility"}
    F --> B --> O --> G --> P --> X --> E --> C --> Q --> D
    O --> Q
```

The gate and cost definition must be established before optimization, and may be drafted using baseline information but not retrofitted to favor observed results. Experiment parameters are selected after profiling. See [EVALUATION_PROTOCOL.md](EVALUATION_PROTOCOL.md) for measurement definitions and reporting templates.

## 8. D3 / D1 / D2 decision flow (Diagram E)

```mermaid
flowchart TD
    P["Complete one-city feasibility and baseline pilot"]
    PROFILE["Profile processing stages"]
    F{"Is the conventional baseline feasible?"}
    D3{"Does at least one optimization reduce cost<br/>and satisfy the predefined quality gate?"}
    C["Continue D3; assess conditional cross-city transfer"]
    D1["Narrow area/period and investigate D1:<br/>reuse and audit existing processed products"]
    D2{"Does profiling identify phase linking<br/>as a significant bottleneck?"}
    TRY["Consider D2: sequential phase linking"]
    OTHER["Do not choose D2; report measured bottleneck<br/>and consider bounded next step"]
    NO["Report no passing optimization;<br/>do not claim a saving"]
    P --> F
    F -->|"yes"| D3
    F -->|"no"| D1
    D3 -->|"yes"| C
    D3 -->|"no"| NO
    P --> PROFILE --> D2
    D2 -->|"yes"| TRY
    D2 -->|"no"| OTHER
```

D2 is an independent profiling-triggered consideration, not a default path. If baseline feasibility fails, scope is narrowed and D1 is investigated. The D3 gate and city-expansion gate are separate: passing one optimization does not guarantee completion of all three cities.

## 9. Component specification

| Component | Responsibility | Input | Output | Dependencies | Failure conditions |
|---|---|---|---|---|---|
| ARC-01 Study configuration | Define/freeze candidate city, AOI, period, geometry, and run settings | Evidence inventory, configuration proposal | Versioned study/run configuration | Team scope decision; data/reference feasibility | Required study field is unknown or inconsistent |
| ARC-02 Inventory and validation | Verify product IDs, dates, coverage, metadata, access, and compatibility | Catalogue records and local manifests | Validated inventory and issue list | Official catalogues, storage, metadata rules | No phase-preserving product, missing metadata, incompatible acquisition |
| ARC-03 Preparation/baseline | Execute the chosen conventional chain with explicit stage boundaries | Frozen input set/configuration, auxiliary data | Intermediates and baseline run status | Processor/manual, CPU/RAM/storage | Input gaps, failed co-registration, invalid phase, OOM, unsupported setting |
| ARC-04 LOS product | Produce georeferenced LOS displacement and supported quality information | Processed time series/intermediates | LOS raster/map, valid mask, metadata, uncertainty if supported | Processing outputs and geometry | Unwrap/network/inversion failure, unresolved reference/units, invalid grid |
| ARC-05 Stage profiler | Measure resource use at explicit processing-stage boundaries | Baseline/experiment stage events and hardware context | Stage profile and resource record | Instrumentation; consistent hardware | Timing boundary unavailable, incomparable conditions, missing resource metric |
| ARC-06 Experiment manager | Preserve frozen baseline and controlled run differences | Baseline configuration and declared parameter changes | Experiment manifest and run linkage | ARC-01, ARC-03, ARC-05 | Undeclared baseline drift, duplicate ID, missing run/config record |
| ARC-07 Evaluation | Compare baseline, references, coverage, uncertainty, and cost; apply gate | Comparable outputs and frozen protocol | Evaluation tables and gate outcome | Evaluation methods; valid references where available | Incompatible period/geometry/grid, insufficient common support |
| ARC-08 Product packaging | Package maps, tables, caveats, and report | LOS products, evaluation, and provenance references | Reproducible report and product manifest | ARC-01 through ARC-07; ARC-09 | Missing provenance or incomplete metric set |
| ARC-09 Run workspace/observability | Keep raw/intermediate/final artifacts separated; track status and logs | Inputs, run events, manifests | Run directory/index and logs | Local storage and integrity rules | Disk exhaustion, checksum mismatch, permission/access failure |

## 10. Conceptual data contracts

These are conceptual records, not an approved API, database, file schema, or field-level implementation contract. Exact schema and file formats remain **TBD**.

### 10.1 Acquisition metadata

Candidate fields: provider, mission/platform, product ID/type/level, acquisition timestamp (UTC), pass direction, relative orbit/track, mode, polarization, burst/sub-swath where applicable, footprint, pixel spacing/resolution, look/incidence geometry, orbit/auxiliary file IDs, processing baseline, access/license status, source URL, checksum, and metadata completeness status.

### 10.2 Study configuration

Candidate fields: study ID, city candidate, AOI geometry and CRS, observation interval, selected acquisitions, viewing geometry, baseline processor/version/settings, auxiliary products, exclusion rules, output conventions, quality gate version, and configuration hash.

### 10.3 Processing stage/run record

Candidate fields: run ID, baseline/experiment label, parent baseline ID, stage ID, input/output identifiers, start/end timestamps, elapsed seconds, CPU utilization if available, peak resident memory if available, scratch/output bytes, hardware/OS, software versions, settings, status, failure reason, and deviations.

### 10.4 Interferometric product

Candidate fields: reference/secondary acquisition IDs, common geometry, temporal/perpendicular baselines if available, phase/coherence product paths, unwrap/reference metadata, masks, processing steps, and quality flags. Units and phase convention must be supplied by the selected processor.

### 10.5 LOS deformation product

Candidate fields: raster identifier, units, sign convention, CRS/grid transform, LOS/look geometry, observation period, reference epoch/point convention, valid-data mask, quality indicators, uncertainty artifact/availability, processing run ID, and provenance. Do not assume a vertical component is present.

### 10.6 Experiment record

Candidate fields: experiment ID, baseline ID, changed parameter(s), unchanged configuration hash, hypothesis, hardware, run repetitions, stage metrics, outputs, deviations, failures, and evaluation link.

### 10.7 Evaluation report

Candidate fields: protocol/gate version, comparison domain, common-valid mask, baseline-agreement results, independent-reference results/source/comparability, coverage, uncertainty/reliability, cost boundary/metrics, limitations, and decision.

## 11. Configuration, storage, logging, and failure handling

### Configuration

Keep study definition, processing settings, profiling controls, and evaluation rules separate. The format is **TBD**. Every run resolves to an immutable record or hash of effective configuration. Do not hard-code city-specific dates, tracks, AOIs, thresholds, or source paths.

### Storage

Proposed simplest pilot model: local filesystem with explicit `raw/`, `intermediate/`, `products/`, `runs/`, and `reports/` separation, plus manifests. This is a design option, not an implemented directory tree or selected database. Raw data are read-only and generally excluded from version control. Large intermediates are also excluded unless an explicit reproducibility need and redistribution permission justify a small fixture.

### Logging and observability

Record run/stage IDs, timestamps, duration, available resources, status, and failure information. Avoid logging credentials or data contents. Distinguish missing measurements from measured zero. A run-level summary must link to stage-level records.

### Failure handling

Input/catalogue failure blocks processing and records a reason. Processing failures preserve completed stage artifacts and mark the run failed/partial; they must not be rendered as final validated products. Evaluation failures (incompatible reference period/geometry, too little common support, missing uncertainty) are reported as unavailable dimensions, never as zero error. Disk, memory, or compute exhaustion is recorded with machine conditions. A partial product can be published only when clearly labelled as partial and excluded from unsupported conclusions.

## 12. Reproducibility, CPU-first execution, and cross-city extension

The pilot runner should execute locally and serially or with bounded concurrency until profiling supports more. A repeatable baseline stores raw input IDs, config, versions, hardware, outputs, masks, stage/resource metrics, and failure state. Any external product, hosted processor, or cloud cost is included in the end-to-end account and separately distinguished from local compute.

Cross-city extension reuses the data/evaluation contracts but must not assume identical acquisition cadence, geometry, terrain, land cover, coherence, or reference availability. City results remain separate before any transferability claim is made. Expansion requires an explicit post-pilot decision in [DOC04_IMPLEMENTATION_PLAN.md](DOC04_IMPLEMENTATION_PLAN.md).

## 13. Security and data integrity

Public satellite data may still have access, attribution, or redistribution conditions. Credentials must remain outside source control. Verify licenses before storing, redistributing, or including data in a public demo. Preserve source checksums and immutable input references. Do not place private tokens in provenance reports. No remote service or cloud is mandatory in the proposed architecture.

## 14. Architecture trade-offs and limitations

| Choice | Benefit | Cost / limitation | Status |
|---|---|---|---|
| Single-city pilot before multiple cities | Limits unknown data and resource dependencies | Transferability cannot be claimed until later cities are tested | CONFIRMED sequence |
| CPU-first local processing | Matches ordinary student hardware and avoids GPU lock-in | Processing volume/period may need narrowing | CONFIRMED constraint; feasibility TO VERIFY |
| Local run artifacts and manifests | Simple, auditable, offline-capable | Storage, backup, and file conventions need design | PROPOSED |
| LOS-first output | Matches direct SAR observation geometry | Not a direct vertical displacement map | CONFIRMED |
| Separate processing and evaluation | Makes comparator and validation roles explicit | Requires extra metadata and comparable support | PROPOSED |
| No selected application/database stack | Avoids premature architecture | Visualization and packaging may initially remain simple | TBD |

The architecture cannot eliminate physical measurement limitations or make an unsuitable reference comparable. Its own output uncertainty depends on the selected processor and data quality.

## 15. Unresolved decisions and traceability

Pilot city/AOI/period, mission/product, processing software, ancillary inputs, output schema, storage, evaluation thresholds, efficiency definition, and optimization parameters remain open. Individual responsibilities, workstream assignments, module owners, task owners, and reviewers remain **TBD**, as recorded in [TEAM_AND_TASKS.md](TEAM_AND_TASKS.md). Evidence needed to resolve technical decisions is listed in [DECISION_LOG.md](DECISION_LOG.md); candidates and sources are in [DATA_AND_RESEARCH.md](DATA_AND_RESEARCH.md). The corresponding proposed software units and tests are in [DOC03_MODULE_BREAKDOWN.md](DOC03_MODULE_BREAKDOWN.md).
