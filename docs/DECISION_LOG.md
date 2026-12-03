# Technical Decision Register

| Field | Value |
|---|---|
| Document ID | DD-DECISIONS |
| Project | Dhara-Drishti |
| Version | 1.0 |
| Status | Living draft |
| Purpose | Record confirmed direction and open decisions with evidence requirements |
| Last updated | 2026-12-04 |

This register is authoritative for project-level decisions. Decision dates are omitted where they are not known. `CONFIRMED` means established by the supplied project context; `OPEN` means evidence or team approval is still required. Research candidates listed in [DATA_AND_RESEARCH.md](DATA_AND_RESEARCH.md) are not decisions.

## 1. Confirmed decisions

### D-001 — Retain D3 as the primary direction

- **Status:** CONFIRMED
- **Context:** The challenge asks for land-subsidence maps for Indian cities with a scalable, computationally cheap approach.
- **Decision:** Primary direction is **D3 — Budgeted Land Subsidence Mapping Pipeline**. The intended contribution is “An India-specific study of computational cost, deformation-map quality, and cross-city transferability of a budgeted land subsidence mapping pipeline.”
- **Rationale:** D3 focuses the project on cost, map quality, and transfer evidence rather than claiming invention of a new InSAR algorithm.
- **Alternatives:** D1 (reuse/audit existing processed products) and D2 (sequential phase linking) remain conditional alternatives, not selected implementations.
- **Consequences:** Establish a conventional baseline and measure before choosing optimization parameters.
- **Dependencies:** [DOC01_PROJECT_DEFINITION.md](DOC01_PROJECT_DEFINITION.md), [DOC04_IMPLEMENTATION_PLAN.md](DOC04_IMPLEMENTATION_PLAN.md).
- **Decision date:** Not recorded.

### D-002 — Start with a single-city pilot

- **Status:** CONFIRMED
- **Context:** Data availability, baseline feasibility, and processing costs are unknown.
- **Decision:** First milestone is one pilot city, one fixed area, and one observation period.
- **Rationale:** Simultaneous implementation across three cities would assume unverified data and capacity.
- **Alternatives:** Starting all cities together is rejected for the initial milestone.
- **Consequences:** City/AOI/period must be selected from verified evidence; later city studies depend on the pilot gate.
- **Dependencies:** Data/source research in [DATA_AND_RESEARCH.md](DATA_AND_RESEARCH.md); Phase 1 in [DOC04_IMPLEMENTATION_PLAN.md](DOC04_IMPLEMENTATION_PLAN.md).
- **Decision date:** Not recorded.

### D-003 — Keep three cities as candidates, not guaranteed deliverables

- **Status:** CONFIRMED
- **Context:** Initial intended geography includes Delhi NCR, Kolkata, and Ahmedabad.
- **Decision:** Retain these as candidate cities; the two non-pilot cities are conditional expansion targets.
- **Rationale:** Feasibility and transferability must be established, not assumed.
- **Alternatives:** Promise all three as completed deliverables is rejected.
- **Consequences:** Do not imply city selection or coverage before catalogue and reference checks.
- **Dependencies:** City comparison in [DATA_AND_RESEARCH.md](DATA_AND_RESEARCH.md).
- **Decision date:** Not recorded.

### D-004 — Use LOS as the initial primary output

- **Status:** CONFIRMED
- **Context:** SAR displacement is observed along a sensor look direction.
- **Decision:** Initial map output is LOS deformation. Vertical estimates are optional and only considered with suitable data and geometry.
- **Rationale:** LOS motion is not inherently vertical motion.
- **Alternatives:** Treat LOS as vertical is rejected.
- **Consequences:** Output metadata must carry LOS geometry, units, sign, period, and limitations; no mandatory vertical deliverable.
- **Dependencies:** [DOC02_SYSTEM_ARCHITECTURE.md](DOC02_SYSTEM_ARCHITECTURE.md), [EVALUATION_PROTOCOL.md](EVALUATION_PROTOCOL.md).
- **Decision date:** Not recorded.

### D-005 — Separate comparison from independent validation

- **Status:** CONFIRMED
- **Context:** A conventional workflow can be wrong or share errors with an optimization.
- **Decision:** Report baseline agreement separately from independent-reference agreement, valid coverage, uncertainty/reliability, and cost.
- **Rationale:** Baseline agreement alone is not ground-truth accuracy.
- **Alternatives:** Label baseline agreement as accuracy is rejected.
- **Consequences:** References require period, spatial, geometry, unit, and provenance checks; unavailable reference data is a limitation.
- **Dependencies:** [EVALUATION_PROTOCOL.md](EVALUATION_PROTOCOL.md), [DATA_AND_RESEARCH.md](DATA_AND_RESEARCH.md).
- **Decision date:** Not recorded.

### D-006 — Freeze the quality gate and efficiency definition before optimization

- **Status:** CONFIRMED process; values OPEN
- **Context:** Post-hoc thresholds could favor observed optimization results.
- **Decision:** Define the quality gate and computational-efficiency definition before experiments. Numerical thresholds are **TO BE DEFINED BEFORE EXPERIMENTS**.
- **Rationale:** Avoid post-hoc acceptance criteria and cost-only claims.
- **Alternatives:** Choose thresholds after reviewing experiment results is rejected.
- **Consequences:** Optimization is blocked until the written protocol and decision rule are frozen.
- **Dependencies:** [EVALUATION_PROTOCOL.md](EVALUATION_PROTOCOL.md), Phase 3 in [DOC04_IMPLEMENTATION_PLAN.md](DOC04_IMPLEMENTATION_PLAN.md).
- **Decision date:** Not recorded.

### D-007 — Use a conditional D3/D1/D2 post-pilot gate

- **Status:** CONFIRMED criteria; outcome OPEN
- **Context:** The correct next direction depends on feasibility and measured bottlenecks.
- **Decision:** Continue D3 if the baseline is feasible and at least one optimization reduces computational cost while satisfying the predefined quality gate. If baseline feasibility fails, narrow area/period and investigate D1 (reuse and audit existing processed products). Consider D2 (sequential phase linking) only if profiling identifies phase linking as a significant bottleneck.
- **Rationale:** Let evidence determine the next step rather than preselecting a method.
- **Alternatives:** Predetermine D2 or guaranteed city expansion is rejected.
- **Consequences:** Record a negative result if no optimization passes; D3 passing does not automatically guarantee expansion.
- **Dependencies:** Baseline, profiling, gate, and evaluation in [DOC04_IMPLEMENTATION_PLAN.md](DOC04_IMPLEMENTATION_PLAN.md).
- **Decision date:** Not recorded.

### D-008 — Adopt CPU-first, laptop-first planning

- **Status:** CONFIRMED constraint; feasibility OPEN
- **Context:** Expected student-team compute is ordinary laptop hardware without a dedicated GPU requirement.
- **Decision:** Design for CPU-first local work. Cloud compute is optional only when profiling justifies it.
- **Rationale:** Avoid unnecessary expensive infrastructure and preserve accessibility.
- **Alternatives:** Make GPU or cloud mandatory is rejected.
- **Consequences:** Measure baseline runtime, memory, storage, and data volume; narrow scope or investigate D1 if infeasible.
- **Dependencies:** Hardware inventory and baseline profiling in [DOC04_IMPLEMENTATION_PLAN.md](DOC04_IMPLEMENTATION_PLAN.md).
- **Decision date:** Not recorded.

### D-009 — Keep responsibilities unassigned (superseded)

- **Status:** SUPERSEDED by D-011
- **Context:** The initial planning version listed team members without mapping individual ownership.
- **Decision:** Responsibilities were initially left unassigned; this is no longer the current ownership state.
- **Rationale:** Preserve the historical reason that early drafts used TBD owners without treating that state as current.
- **Alternatives:** None.
- **Consequences:** Use D-011 and [TEAM_AND_TASKS.md](TEAM_AND_TASKS.md) for current assignments.
- **Dependencies:** D-011.
- **Decision date:** Not recorded.

### D-011 — Assign each member a parent track and subtracks

- **Status:** CONFIRMED
- **Context:** The project needs clear person-specific ownership, broken into smaller work areas and actionable tasks.
- **Decision:** Yash Mishra owns parent track A (A1 data/reference feasibility; A2 pilot selection/geography). Sohan owns parent track B (B1 workflow/input readiness; B2 conventional baseline/LOS products). Saksham owns parent track C (C1 profiling/cost definition; C2 controlled optimization). Shivani owns parent track D (D1 quality gate/protocol; D2 evaluation/decision). Task-level responsibilities follow the mapping in [TEAM_AND_TASKS.md](TEAM_AND_TASKS.md).
- **Rationale:** Four parent tracks provide a clear individual point of accountability while subtracks keep each scope manageable and preserve the pilot's dependency order.
- **Alternatives:** Leave all personal tasks unassigned; use one undivided track per person.
- **Consequences:** Update task/status documents to show these owners. Reviewer assignments and any work outside the listed tasks remain TBD; the scientific decision gates and scope constraints are unchanged.
- **Dependencies:** [TEAM_AND_TASKS.md](TEAM_AND_TASKS.md), [PROJECT_STATUS.md](PROJECT_STATUS.md), [DOC04_IMPLEMENTATION_PLAN.md](DOC04_IMPLEMENTATION_PLAN.md).
- **Decision date:** 2026-12-04.

### D-010 — Treat Sentinel-1/InSAR as a candidate and NISAR as optional

- **Status:** CONFIRMED framing
- **Context:** The challenge mentions future potential of programmes such as NISAR, while Sentinel-1 is a candidate technical approach.
- **Decision:** Neither Sentinel-1 nor NISAR is an official mandatory requirement. NISAR remains optional.
- **Rationale:** Mission and data choice depend on product availability, compatibility, access, and CPU-first feasibility.
- **Alternatives:** Treat one mission as preselected solely from the challenge wording is rejected.
- **Consequences:** Verify exact products and city/date coverage before pilot selection.
- **Dependencies:** [DATA_AND_RESEARCH.md](DATA_AND_RESEARCH.md).
- **Decision date:** Not recorded.

## 2. Open decisions and evidence required

| Decision ID | Open choice | Evidence required to resolve | Current status |
|---|---|---|---|
| O-01 | Pilot city | Verified phase-preserving observations, reference feasibility, processing feasibility, licensing, and team review across candidates | OPEN |
| O-02 | Fixed geographic area | Defensible boundary, data footprint, valid coverage, and feasible processing size | OPEN |
| O-03 | Observation period | Acquisition continuity, scientific suitability, reference overlap, and data volume | OPEN |
| O-04 | Satellite mission/product | Exact product level, IDs, dates, geometry, phase availability, provider access, license, and processor compatibility | OPEN |
| O-05 | Processing software/workflow | Small feasibility test, official manuals, reproducibility, stage visibility, CPU/RAM/storage, license and support | OPEN |
| O-06 | Optimization parameters | Baseline stage profile and a hypothesis linking the parameter to an observed bottleneck | OPEN |
| O-07 | Map-quality thresholds | Baseline behavior, independent-reference capability, domain literature, measurement uncertainty, and pre-experiment rationale | OPEN; values TO BE DEFINED BEFORE EXPERIMENTS |
| O-08 | Computational-efficiency definition | Cost boundary, primary metrics, hardware conditions, run repetitions, and treatment of trade-offs | OPEN; define before experiments |
| O-09 | Independent validation source | Source/method, temporal overlap, spatial support, compatible geometry/units/reference frame, uncertainty and access | OPEN |
| O-10 | Review pairings and risk-response owners | Team review of task load, reviewer independence, and risk ownership; track/task ownership is already assigned by D-011 | OPEN; reviewers and risk owners TBD |
| O-11 | Storage and output format | Product consumer needs, processor compatibility, CRS/metadata requirements, storage volume, license and portability | OPEN |
| O-12 | Conditional expansion city | Pilot gate passes; new city data/reference/compute feasibility and team capacity | OPEN; no expansion approved |

## 3. Decision process and change control

When evidence resolves an open item, add a dated decision only if the actual decision date is known. Record context, chosen option, rationale, alternatives, consequences, dependencies, and links to the affected project definition, architecture, data, implementation, evaluation, and status sections. Then update [PROJECT_STATUS.md](PROJECT_STATUS.md) and affected specifications in the same documentation change.

Do not treat candidate tables, software examples, diagrams, or sample interface names as approved decisions. If evidence is inadequate, retain `OPEN`, `TBD`, or `TO VERIFY` rather than manufacturing certainty.
