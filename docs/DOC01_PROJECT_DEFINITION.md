# DOC01 — Project Definition and Research Charter

| Field | Value |
|---|---|
| Document ID | DD-DOC01 |
| Project | Dhara-Drishti |
| Version | 1.0 |
| Status | Draft / Proposed |
| Purpose | Define the challenge response, research question, scope, requirements, and evidence obligations |
| Last updated | 2026-12-04 |

## 1. Purpose and executive summary

This charter defines the problem Dhara-Drishti intends to address, the proposed research contribution, the first-pilot boundary, and conditions for claiming success. It is the basis for the [architecture](DOC02_SYSTEM_ARCHITECTURE.md), [module specification](DOC03_MODULE_BREAKDOWN.md), [roadmap](DOC04_IMPLEMENTATION_PLAN.md), and [evaluation protocol](EVALUATION_PROTOCOL.md).

Land subsidence is downward ground-surface movement that can be gradual or episodic. In urban areas, differential motion may affect buildings, roads, drainage, buried services, and other infrastructure. The actual causes and consequences vary by site and need local evidence. The project does not assume that subsidence is occurring in any candidate city or that a satellite observation alone establishes a cause.

Repeated synthetic aperture radar (SAR) observations can support interferometric measurements of surface motion along the sensor's line of sight (LOS). InSAR can cover wide areas, but preparing and processing suitable complex SAR observations involves several stages and can require substantial CPU, memory, storage, and data movement. The challenge is to understand which cost is necessary, whether practical computational choices can reduce it, and how the resulting map evidence changes.

Dhara-Drishti therefore proposes a conventional, reproducible baseline for one city and fixed area, measures stage-wise resource use, and then compares one or two profiling-motivated optimization settings against that baseline. It will report map comparisons, independent validation where suitable references exist, valid spatial coverage, uncertainty/reliability, and computational cost as distinct dimensions. It will not claim a new InSAR algorithm or treat baseline agreement as ground truth.

## 2. Official challenge context

| Attribute | Supplied challenge context |
|---|---|
| Challenge | EYICPS#50 |
| Domain | Sustainability / Urban |
| Area | Environment |
| Problem | Land Subsidence Mapping |

**Official description supplied with the project context:** “Land subsidence is understudied in India and satellite image processing for it is computationally intensive, though potential remains high with new programmes such as NISAR.”

**Official engineering opportunity supplied with the project context:** “Create land subsidence maps for Indian cities with a scalable, computationally cheap model.”

The official opportunity motivates the project but does not choose a satellite, processing algorithm, city, threshold, cloud service, or deliverable beyond the quoted framing. No additional official requirement is inferred here.

## 3. Background and technical problem

### 3.1 Land subsidence and urban relevance

Subsidence is displacement of the ground surface, not a diagnosis of the process that caused it. Potential mechanisms can include natural compaction and human-driven changes to subsurface conditions; a map of surface motion does not by itself identify a cause. Urban studies may use deformation maps to identify where further investigation is warranted, but Dhara-Drishti is not a hazard forecast or an infrastructure certification system.

Prior publications report InSAR studies in Delhi NCR, Kolkata, and Ahmedabad (catalogued with limitations in [DATA_AND_RESEARCH.md](DATA_AND_RESEARCH.md)). Those publications establish that the candidate cities have research context; they do not establish current data access, a common observation period, comparable viewing geometry, or suitability as ground truth for this study.

### 3.2 SAR and the measurement limitation

SAR sensors transmit and receive microwave signals. A single SAR image records radar returns; an interferogram uses phase differences between compatible acquisitions. Processing must account for sensor geometry, orbit, topography, noise, decorrelation, phase ambiguity, and other error sources before phase changes can be interpreted as displacement. The details depend on the selected processor and observation set.

The initial map is LOS displacement: motion projected onto the sensor-to-ground look direction. It is not automatically vertical displacement. A vertical estimate needs adequate viewing geometry and explicit assumptions or independent 3-D observations. See [DOC02_SYSTEM_ARCHITECTURE.md](DOC02_SYSTEM_ARCHITECTURE.md) for the processing distinctions and [DATA_AND_RESEARCH.md](DATA_AND_RESEARCH.md) for candidate observations.

### 3.3 Computational challenge

Processing cost is a property of a fully described run: input products, area, period, hardware, software, settings, and execution boundary all matter. A claimed reduction can result from changed spatial coverage, temporal sampling, valid-pixel masks, precision, or other factors. Therefore “faster” is not equivalent to “equally useful,” and the project must show paired quality and coverage effects.

The development constraint is laptop-first and CPU-first, with no dedicated GPU requirement. This is a planning constraint, not evidence that a selected baseline will fit. Baseline feasibility is **TO VERIFY**; cloud computing is optional only if profiling justifies it.

## 4. Research opportunity and questions

The project is motivated by the opportunity to report cost and output trade-offs for an India-specific urban study, rather than to optimize an abstract algorithm without a defined study configuration. The literature gap itself remains a hypothesis until the review in [DATA_AND_RESEARCH.md](DATA_AND_RESEARCH.md) is extended and checked.

**Primary research question**

> For a verified, fixed-area urban pilot in India, can one or two controlled computational changes reduce the cost of a conventional LOS deformation-mapping workflow while satisfying an independently defined output-quality gate?

**Secondary questions**

- Which measured processing stages dominate runtime and available resource use for the chosen pilot?
- How do candidate settings change baseline agreement, independent-reference agreement where available, valid spatial coverage, uncertainty/reliability, and total cost?
- Which parts of the workflow and evaluation protocol can be reproduced for a second candidate city without assuming that its data or geometry match the pilot?
- If a conventional baseline is not feasible on the expected hardware, can a narrower area/period or audited reuse of existing products (D1) provide a defensible alternative?
- Is phase linking a significant measured bottleneck that would justify considering D2?

These are questions to investigate, not findings or conclusions.

## 5. Vision, mission, and objectives

**Vision:** enable evidence-based decisions about the computational cost and limitations of urban InSAR deformation mapping under ordinary student-computing constraints.

**Mission:** create a reproducible single-city pilot, evaluate cost and output quality together, and make expansion decisions from measured evidence.

### Primary objectives

1. Inventory candidate satellite observations and potential references for the three intended cities.
2. Select one pilot only after checking observation availability, reference feasibility, and processing feasibility.
3. Freeze a geographic area, observation period, geometry, inputs, and baseline configuration.
4. Generate baseline LOS deformation outputs and preserve provenance and validity/quality support.
5. Measure each processing stage under documented CPU-first conditions.
6. Predefine the quality gate and efficiency definition before optimization runs.
7. Test no more than one or two controlled parameters selected after profiling.
8. Report computational cost with map-quality, coverage, uncertainty/reliability, validation, and limitation context.
9. Decide whether further-city transfer is feasible after the pilot.

### Future ambitions, not pilot commitments

Cross-city transfer evaluation, multiple viewing geometries, vertical displacement, NISAR comparisons, additional data fusion, and operational update cycles are conditional future work. None is required to declare that the initial documentation or pilot has been completed.

## 6. Proposed contribution

> **An India-specific study of computational cost, deformation-map quality, and cross-city transferability of a budgeted land subsidence mapping pipeline.**

The contribution is the measured and reproducible comparison of cost and map evidence under a constrained study design. The project does not primarily propose a new InSAR algorithm. Cross-city transferability is an objective to test, not an already demonstrated property.

## 7. Stakeholders and intended users

| Stakeholder | Potential use | Limitation |
|---|---|---|
| Remote-sensing and geospatial researchers | Understand workflow configuration, resource use, and output comparisons | Findings are bounded by the selected city, period, sensor geometry, and toolchain |
| Students and project teams | Reproduce an evidence-led CPU-first processing study | Feasibility on other hardware must be re-measured |
| Urban and infrastructure researchers | Identify areas where further investigation may be useful | Outputs are not an engineering safety determination or causal attribution |
| Public agencies and planners | Potentially consider the method as one evidence layer | No operational service or policy recommendation is promised |

These are intended audiences, not confirmed users or sponsors.

## 8. Proposed solution overview and boundaries

The proposed sequence is: data/reference feasibility; single-city selection; fixed area and period; conventional baseline; baseline LOS products; stage-wise profiling; gate definition; one or two controlled parameter experiments; cost/quality/coverage/uncertainty evaluation; post-pilot decision. The detailed stage gates are in [DOC04_IMPLEMENTATION_PLAN.md](DOC04_IMPLEMENTATION_PLAN.md).

### In scope

- One pilot city and one fixed area for the first implementation milestone.
- A conventional, reproducible baseline and an LOS-first product.
- Processing-stage runtime and available resource observations.
- Controlled optimization only after profiling and a frozen gate.
- Independent-reference assessment when suitable observations can be obtained.
- Conditional analysis of D1 or D2 only under the documented decision criteria.
- Conditional expansion to Delhi NCR, Kolkata, or Ahmedabad after the pilot.

### Explicit exclusions from the initial pilot

- Inventing or claiming a novel InSAR algorithm.
- Three-city simultaneous implementation or guaranteed completion of all candidate cities.
- Mandatory vertical deformation, hazard forecasting, causal attribution, or engineering recommendations.
- Numeric thresholds chosen after results are seen.
- Treating a published map or conventional baseline as ground truth.
- Mandatory cloud, GPU, database, web application, or real-time processing.
- Any assertion that a dataset is accessible until its specific product, period, coverage, access terms, and volume are checked.

## 9. Functional requirements (proposed, not implemented)

| ID | Proposed requirement | Acceptance evidence | Status |
|---|---|---|---|
| FR-01 | Maintain an auditable inventory of candidate input products and access checks | Inventory records identifiers, dates, geometry, product type, source, gaps, and access result | PROPOSED |
| FR-02 | Validate required observation metadata and study configuration before processing | Positive/negative validation cases and explicit errors | PROPOSED |
| FR-03 | Preserve versioned, reproducible processing configuration and provenance | A run can be reconstructed from its input/config/version manifest | PROPOSED |
| FR-04 | Execute a conventional baseline for one frozen city/area/period | Baseline run record and supported LOS outputs | PROPOSED |
| FR-05 | Record runtime and available resource use for every processing stage | Stage table with hardware and measurement conditions | PROPOSED |
| FR-06 | Produce LOS displacement maps with validity/quality support and uncertainty where available | Product metadata includes geometry, units, period, mask, and known uncertainty information | PROPOSED |
| FR-07 | Execute one or two controlled computational experiments against the baseline | Frozen baseline, changed parameter(s), run record, and comparable inputs | PROPOSED |
| FR-08 | Evaluate baseline agreement, independent references where suitable, coverage, uncertainty/reliability, and cost separately | Completed protocol and evidence-backed report | PROPOSED |
| FR-09 | Preserve failed runs, exclusions, deviations, and source provenance | Run registry includes status and reason for every attempted run | PROPOSED |
| FR-10 | Apply the post-pilot decision gate before expanding geography or changing direction | Decision record links to pilot evidence and selected branch | PROPOSED |

## 10. Non-functional requirements (proposed)

| ID | Quality attribute | Proposed requirement |
|---|---|---|
| NFR-01 | Portability | The essential pilot path should be testable on ordinary CPU-first student hardware; exact minimum hardware is TBD. |
| NFR-02 | Reproducibility | Inputs, settings, software versions, hardware, output metadata, and failures are recorded for every run. |
| NFR-03 | Modularity | Data access, processing, profiling, evaluation, and presentation have explicit boundaries. |
| NFR-04 | Maintainability | Configuration and scientific conventions are not duplicated or hard-coded by city. |
| NFR-05 | Resource efficiency | Cost measures use consistent boundaries and include available compute, storage, data-transfer, and external-service costs. |
| NFR-06 | Reliability | Missing or invalid inputs fail explicitly; partial outputs are labelled and not presented as complete results. |
| NFR-07 | Traceability | Every result links to its inputs, baseline/experiment config, code/tool versions, and metrics. |
| NFR-08 | Data integrity | Raw observations are immutable; derived artifacts are separate and attributable. |
| NFR-09 | Scientific validity | Baseline comparison is distinct from independent validation; LOS is not conflated with vertical motion. |
| NFR-10 | Security and licensing | Credentials are not committed; product access and redistribution terms are verified before sharing. |

## 11. Requirement traceability

| Challenge / need | Objective | Requirement | Architecture component | Module | Evaluation evidence | Expected deliverable |
|---|---|---|---|---|---|---|
| Computationally cheap mapping | Measure cost and test controlled changes | FR-05, FR-07; NFR-05 | ARC-05 Stage profiler; ARC-06 Experiment manager | M05 | Stage runtime/resource comparison with output changes | Profile and experiment report |
| Maps for Indian cities | Verify and select one pilot; conditionally transfer | FR-01, FR-04, FR-10 | ARC-01 Study configuration; ARC-02 Data inventory | M00, M01 | City/period/coverage evidence; post-pilot gate | Frozen pilot config and feasibility report |
| Useful deformation output | Produce LOS map with support | FR-04, FR-06; NFR-09 | ARC-03 Baseline; ARC-04 LOS product | M03, M04 | Baseline and independent-reference dimensions kept distinct | LOS product and caveats |
| Scalable/transferable approach | Reuse a comparable protocol when evidence permits | FR-03, FR-10; NFR-02, NFR-07 | ARC-01, ARC-07 Evaluation | M00, M06 | Configuration/protocol comparison across eligible cities | Conditional transfer assessment |
| Trustworthy claims | Avoid unsupported accuracy/cost claims | FR-08, FR-09; NFR-06, NFR-08 | ARC-07 Evaluation; ARC-09 Provenance | M06, M07 | Coverage, uncertainty, source comparability, failure record | Auditable evaluation report |

Architecture and module identifiers are defined in [DOC02_SYSTEM_ARCHITECTURE.md](DOC02_SYSTEM_ARCHITECTURE.md) and [DOC03_MODULE_BREAKDOWN.md](DOC03_MODULE_BREAKDOWN.md). Requirements remain proposed until accepted and implemented.

## 12. Pilot-city and geographic/temporal strategy

Candidate cities are **Delhi NCR, Kolkata, and Ahmedabad**. No city is ranked or selected in this charter. Selection should use a documented evidence matrix covering:

- Availability and temporal continuity of phase-preserving SAR products over a candidate AOI.
- Geometry and track consistency, spatial coverage, and candidate pair/network viability.
- Data volume and processing feasibility under the expected CPU-first constraint.
- Potential independent reference availability and comparability.
- A defensible fixed-area boundary and a suitable observation period.
- Access, licensing, storage, and team feasibility.

The selection and observation period remain **TBD** until those checks are completed. The two non-pilot cities are conditional expansion targets. No date range or AOI is invented; see [DATA_AND_RESEARCH.md](DATA_AND_RESEARCH.md).

## 13. Output definition and technical constraints

The initial primary displacement output is an LOS map, labelled with observation period, sensor/viewing geometry, spatial reference, units and sign convention, processing provenance, valid-data support, and uncertainty/quality information where supported. Absence of an uncertainty estimate must be explicit, not disguised as zero uncertainty.

Vertical motion is optional. It may only be estimated later if available geometries and observations support a defensible projection or if an independently measured 3-D reference is available. LOS must never be directly described as vertical.

No dedicated GPU is required by the project definition. A CPU-first baseline is intended; actual runtime, memory, storage, and practical area limits are **TO VERIFY**. Cloud is optional only if a measured constraint justifies it.

## 14. Expected deliverables and success criteria

### Expected evidence package

1. Candidate-data and independent-reference inventory.
2. Pilot selection rationale, fixed AOI, observation period, and input manifest.
3. Baseline workflow/configuration and LOS product(s).
4. Per-stage runtime/resource measurements with hardware and run conditions.
5. Pre-experiment quality gate and efficiency definition.
6. One or two controlled experiment records.
7. Evaluation report separating baseline agreement, independent-reference agreement, coverage, uncertainty/reliability, and cost.
8. Post-pilot decision record and reproducible supporting artifacts.

### Success criteria

The process succeeds when the evidence package is reproducible and claims are correctly bounded. Scientific acceptance criteria and numeric thresholds are **TO BE DEFINED BEFORE EXPERIMENTS**. Continuing D3 additionally requires baseline feasibility and at least one cost-reducing optimization that passes the predefined gate. A negative result is an acceptable research outcome when honestly documented.

## 15. Risks, assumptions, dependencies, and limitations

| ID | Risk or assumption | Effect | Mitigation / evidence needed | Status |
|---|---|---|---|---|
| R-01 | Candidate phase-preserving data may not cover a selected AOI/period | No feasible baseline | Query official catalogues after AOI/period screening; preserve access results | OPEN |
| R-02 | Baseline may exceed laptop CPU/RAM/storage capacity | Pilot impractical at chosen scope | Start with measured data volume and profile; narrow AOI/period or investigate D1 | OPEN |
| R-03 | Independent reference data may be absent or incomparable | Cannot claim independent accuracy | Search for geodetic data; report limits; do not substitute baseline agreement | OPEN |
| R-04 | Low coherence/phase decorrelation or atmospheric/orbit errors may reduce valid map coverage | Unreliable estimates or extensive masks | Define product quality and exclusions; document missing/invalid areas | OPEN |
| R-05 | Optimization may reduce cost while degrading output | Invalid cost-only claim | Freeze gate before tests and report paired quality/coverage/uncertainty changes | OPEN |
| R-06 | Team time and experience may constrain scope | Incomplete implementation | Keep responsibilities unassigned until agreed; use phase gates and conditional scope | OPEN |
| R-07 | External product/tool licenses may limit reuse or publication | Legal or reproducibility risk | Verify terms for each product and dependency before distribution | OPEN |

Assumptions are intentionally limited to the challenge context and user-confirmed CPU-first/single-pilot scope. Data, tools, schedule, budgets, hardware models, scientific findings, and individual responsibilities are not assumed. Proposed workstreams and the unassigned team matrix are recorded in [TEAM_AND_TASKS.md](TEAM_AND_TASKS.md). The study is limited by the chosen city, acquisition geometry, observation period, processing chain, and available independent references.

## 16. Future scope

Only after pilot evidence supports continuation may the team consider the remaining candidate cities, cross-city transfer experiments, additional sensor missions such as NISAR, geometry-assisted vertical estimates, or broader contextual datasets. Each addition requires a fresh feasibility, licensing, and evaluation decision.

## 17. Related documents

- [Architecture and data contracts](DOC02_SYSTEM_ARCHITECTURE.md)
- [Proposed modules and interfaces](DOC03_MODULE_BREAKDOWN.md)
- [Phases and decision gates](DOC04_IMPLEMENTATION_PLAN.md)
- [Mission, city, software, and reference research](DATA_AND_RESEARCH.md)
- [Metrics and experiment protocol](EVALUATION_PROTOCOL.md)
- [Proposed workstreams and unassigned team tasks](TEAM_AND_TASKS.md)
- [Current evidence status](PROJECT_STATUS.md)
- [Decision register](DECISION_LOG.md)
