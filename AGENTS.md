# Agent Operating Manual

| Field | Value |
|---|---|
| Document ID | DD-AGENTS |
| Project | Dhara-Drishti |
| Version | 1.0 |
| Status | Draft / Proposed |
| Purpose | Actionable boundaries for future coding and documentation agents |
| Last updated | 2026-12-04 |

## 1. Project identity and direction

Dhara-Drishti responds to the EYICPS#50 land-subsidence-mapping challenge. Its primary direction is **D3 — Budgeted Land Subsidence Mapping Pipeline**. The contribution is an India-specific study of computational cost, deformation-map quality, and cross-city transferability. Do not frame the work as invention of a new InSAR algorithm.

The official challenge context and project objectives are in [DOC01_PROJECT_DEFINITION.md](docs/DOC01_PROJECT_DEFINITION.md). The complete logical design, proposed module interfaces, execution roadmap, evidence review, and evaluation method are in [DOC02_SYSTEM_ARCHITECTURE.md](docs/DOC02_SYSTEM_ARCHITECTURE.md), [DOC03_MODULE_BREAKDOWN.md](docs/DOC03_MODULE_BREAKDOWN.md), [DOC04_IMPLEMENTATION_PLAN.md](docs/DOC04_IMPLEMENTATION_PLAN.md), and [EVALUATION_PROTOCOL.md](docs/EVALUATION_PROTOCOL.md).

## 2. Confirmed context and decisions

- Start with one pilot city, one fixed area, and one defined observation period.
- Delhi NCR, Kolkata, and Ahmedabad are candidates. No pilot city is selected; the two non-pilot cities are conditional expansion targets.
- Use LOS as the initial displacement output. Never present LOS as vertical displacement. Vertical estimation is optional and requires suitable observations, geometry, and a documented method.
- Establish a conventional baseline, profile actual stages, and only then choose one or two controlled optimization parameters.
- Define the quality gate and computational-efficiency definition before optimization experiments. Numeric thresholds are **TO BE DEFINED BEFORE EXPERIMENTS**.
- Separate baseline agreement from independent-reference agreement, valid coverage, uncertainty/reliability, and computational cost. A conventional baseline is not ground truth.
- The expected development constraint is laptop-first and CPU-first, without a dedicated GPU requirement. Cloud computing is optional and must be justified by profiling.
- NISAR is optional. Sentinel-1/InSAR is a candidate approach, not an official requirement.
- Confirmed team members are Yash Mishra, Sohan, Saksham, and Shivani. Individual responsibilities, workstream assignments, module owners, task owners, and reviewers are **TBD**. Follow [TEAM_AND_TASKS.md](docs/TEAM_AND_TASKS.md) for proposed workstreams, task descriptions, and dependencies; do not infer assignments.

## 3. Current implementation status

The workspace currently contains documentation only. Do not describe a proposed system, module, interface, test, or command as implemented. Consult [PROJECT_STATUS.md](docs/PROJECT_STATUS.md) before reporting progress. The expected source tree in [DOC03_MODULE_BREAKDOWN.md](docs/DOC03_MODULE_BREAKDOWN.md) is proposed and must not be mistaken for present files.

## 4. Proposed repository architecture

Follow the proposed package boundaries in [DOC03_MODULE_BREAKDOWN.md](docs/DOC03_MODULE_BREAKDOWN.md) only after implementation language and package structure are approved. Preserve dependency direction: configuration and scientific domain contracts should not depend on presentation or orchestration layers; raw data adapters should be separated from processing; evaluation must not silently redefine processing outputs.

Do not add an API, database, web application, cloud deployment, GPU runtime, or a complex distributed task queue unless a documented requirement and measured need justify it. Prefer a simple local, reproducible pipeline for the pilot.

## 5. Data and scientific integrity rules

### 5.1 Data provenance and immutability

- Never modify raw satellite data. Treat source products as immutable; create derived products in a separate run workspace.
- Never silently discard failed processing outputs, input exclusions, missing acquisitions, or manual interventions. Preserve a status and reason in the run record.
- Never commit large raw satellite data, credentials, access tokens, private data, or downloaded reference datasets.
- Record source/product identifiers, acquisition times, provider, access route, checksum when practical, configuration, code/software version, run ID, processing settings, and output lineage.
- Separate raw inputs, intermediate products, and final products. Use explicit locations or manifests; do not use ambiguous names such as `final2`.
- A checksum proves byte identity, not scientific correctness or licensing permission.

### 5.2 SAR metadata, geometry, and time

For each acquisition, preserve mission/platform, product type and processing level, product ID, acquisition timestamp (UTC), pass direction, relative orbit/track, mode, polarization, burst/sub-swath where applicable, look/incidence geometry, footprint, pixel spacing/resolution, orbit/auxiliary file identifiers, and product processing baseline when present. If a field is unavailable, state that it is unavailable; do not infer it from a filename alone.

Keep the native radar geometry and map-projected product geometry distinguishable. Record CRS identifiers and transformations explicitly. Do not assume one projected CRS for all cities, use a display projection as an analysis grid, or compare rasters until grids, units, sign conventions, and spatial support are compatible.

Store observation timestamps with timezone information, preferably UTC. Distinguish acquisition time, processing time, and time-series reference epoch. Record temporal and perpendicular baselines when the chosen workflow provides them. Do not mix observation periods without documenting the change.

### 5.3 LOS, phase, and validation

- SAR amplitude, interferometric phase, unwrapped phase, and estimated displacement are different products; name and document each accordingly.
- Do not equate coherence with displacement accuracy. Coherence is a phase-consistency/quality indicator, not independent validation.
- Do not convert LOS displacement to vertical motion by assumption. Any projection requires suitable viewing geometry and stated assumptions; ascending and descending geometries or independent 3-D references may be needed.
- Never claim that agreement with the conventional baseline is ground-truth accuracy.
- Use independent references only after checking spatial, temporal, unit, reference-frame, and measurement-geometry compatibility.
- Do not claim a computational saving without paired changes in output quality, valid coverage, and uncertainty/reliability.

## 6. Proposed implementation conventions

No programming language or framework is selected. Python is a candidate only. If Python is later adopted, use these proposed defaults unless the team records a reasoned alternative:

- Add type hints to public functions and use explicit domain types for units, coordinates, configuration, and run metadata.
- Use `pathlib.Path` for paths; do not use user-provided filenames directly as output paths.
- Use clear `snake_case` for Python modules/functions/variables and `PascalCase` for classes. Include units in names, for example `elapsed_s`, `spacing_m`, or `displacement_mm`.
- Document public interfaces, units, coordinate conventions, invariants, expected failures, and side effects.
- Keep configuration separate from scientific code. Do not hard-code city boundaries, dates, orbital direction, thresholds, or product identifiers.
- Never add GPU-only dependencies. CPU execution must remain the design baseline.
- Keep dependencies minimal and license-compatible; record exact versions once selected.

These are proposed standards, not an approved stack. See the candidate module interfaces in [DOC03_MODULE_BREAKDOWN.md](docs/DOC03_MODULE_BREAKDOWN.md).

## 7. Configuration, errors, and logging

- Store experiment settings in an explicit, versioned configuration artifact; the format and schema are **TBD**.
- Keep credentials out of configuration committed to the repository. Use a documented local secret mechanism only if an authenticated data service is selected.
- Validate required inputs and metadata before expensive processing. Report the failed check, input/run identifier, and remediation where known.
- Do not use broad exception handling that makes a failed run look successful. At system boundaries, log the run ID and stage, preserve the exception context, and return a clear failed status.
- Log structured run/stage metadata, duration, and resource observations. Do not log secrets or raw pixel arrays.
- Do not silently substitute defaults for unknown geometry, dates, units, data access, or evaluation thresholds.

## 8. Processing reproducibility and profiling

Every baseline and experiment must be reconstructable from its input inventory, frozen configuration, code/software versions, run environment, and stage records. Preserve both successful and failed runs. Record hardware model/CPU, memory, operating system, storage conditions, and whether a run is cold or warm when measuring cost.

Profile actual stage boundaries before optimizing. At minimum, record wall-clock time per stage; record CPU utilization, peak resident memory, scratch/output size, input volume, and external/cloud cost when available. Mark unavailable values as unavailable rather than zero. Report end-to-end cost separately from selected stage cost.

Use the protocol in [EVALUATION_PROTOCOL.md](docs/EVALUATION_PROTOCOL.md); do not choose a parameter solely because it is easy to change or commonly used.

## 9. Testing and experiment tracking

No test framework or CI workflow is currently implemented. When code is introduced, propose:

- Unit tests for metadata/config validation, deterministic transformations, and metric edge cases.
- Integration tests on small synthetic or openly licensed fixtures, clearly distinct from real pilot evidence.
- End-to-end tests that exercise the chosen baseline path and preserve run provenance.
- Regression checks for output grid, LOS sign/units, masks, and reproducible configuration.
- A benchmark protocol that captures test machine, repetitions, warm/cold state, resource metrics, and result artifacts.

Each experiment must have a unique ID, frozen baseline reference, one or two changed parameters, input/config hashes or identifiers, execution conditions, output manifest, metric table, failure notes, and evaluation-gate outcome. Keep result templates unpopulated until actual runs exist.

## 10. Decision-making rules for AI agents

### Agents may do independently

- Improve wording, formatting, internal navigation, and cross-document consistency without altering scientific scope.
- Propose a small, reversible implementation detail within an approved module contract, documenting it as `PROPOSED`.
- Add focused tests for behavior actually implemented.
- Research public technical documentation and record sources, access dates, and uncertainty.
- Mark missing evidence as `TBD`, `TO VERIFY`, or `OPEN`.

### Agents must leave unresolved or escalate for team decision

- Pilot city, fixed area, observation period, dataset/product, processing software, numerical quality gate, computational-efficiency definition, optimization parameters, external compute budget, and independent validation source.
- Team responsibilities: unassigned. Yash Mishra, Sohan, Saksham, and Shivani each have responsibilities marked **TBD**; workstream, module, task, and reviewer assignments also remain **TBD** as recorded in [TEAM_AND_TASKS.md](docs/TEAM_AND_TASKS.md).
- Any change to D3 scope or to the conditional D1/D2 decision gate.
- Any change that would turn an optional output or city into a mandatory deliverable.
- Any conclusion that depends on unperformed experiments or inaccessible data.

Do not infer approval from a plausible default, a draft diagram, a package name, or a prior agent's suggestion. Record evidence and alternatives in [DECISION_LOG.md](docs/DECISION_LOG.md); synchronize scope/status changes with [PROJECT_STATUS.md](docs/PROJECT_STATUS.md).

## 11. Prohibited assumptions and common mistakes

Never:

1. Modify raw satellite observations or commit large raw datasets.
2. Discard failed runs or exclusions without recording them.
3. Confuse LOS displacement with vertical displacement.
4. Call baseline agreement ground truth.
5. Claim a speedup, resource saving, accuracy, or successful transfer without measurements.
6. Report cost savings without output quality, coverage, and uncertainty/reliability changes.
7. Hard-code city-specific processing assumptions into general modules.
8. Add GPU-only dependencies or make cloud infrastructure mandatory without justification.
9. Invent dataset availability, references, access rights, hardware results, deadlines, team assignments, or completed work.
10. Lock a technology, API, database schema, or output format that remains unresolved.
11. Change a major architectural decision without documenting alternatives, rationale, and consequences.
12. State that documentation describes an implemented feature when the workspace contains no corresponding implementation.
