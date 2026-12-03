# Project Status Dashboard

| Field | Value |
|---|---|
| Document ID | DD-STATUS |
| Project | Dhara-Drishti |
| Version | 1.0 |
| Status | Living draft |
| Purpose | Distinguish confirmed scope, documentation progress, technical work, and unresolved blockers |
| Last updated | 2026-12-04 |

## 1. Project summary

Dhara-Drishti is a documentation-led research project for D3 — Budgeted Land Subsidence Mapping Pipeline. The work is planned around a CPU-first, single-city pilot with LOS deformation as the initial output. The workspace currently contains project documentation only; there is no implemented processing pipeline or scientific experiment represented here.

## 2. Current phase and overall status

| Area | Status | Evidence / next action |
|---|---|---|
| Project direction | CONFIRMED | D3 contribution and baseline-first framing in [DOC01_PROJECT_DEFINITION.md](DOC01_PROJECT_DEFINITION.md) |
| Single-city pilot sequence | CONFIRMED | Pilot city/AOI/period remain TBD; see [DOC04_IMPLEMENTATION_PLAN.md](DOC04_IMPLEMENTATION_PLAN.md) |
| Candidate cities | CONFIRMED as candidates | Delhi NCR, Kolkata, Ahmedabad; no city selected |
| LOS-first output | CONFIRMED | Vertical estimate optional and conditional on suitable data/geometry |
| CPU-first constraint | CONFIRMED | Baseline feasibility on available hardware remains TO VERIFY |
| Documentation suite | PRESENT / REVIEWED | Twelve Markdown files describe the proposed project; no code or scientific results are implied |
| Current phase | P0 — IN PROGRESS | Documentation/evidence conventions are recorded; hardware inventory and city-specific feasibility checks remain pending |
| Software / dataset | OPEN | Candidates researched; no toolchain or city-specific acquisition selected |
| Team responsibilities | UNASSIGNED | All individual responsibilities, workstream/module/task owners, and reviewers remain TBD; see [TEAM_AND_TASKS.md](TEAM_AND_TASKS.md) |
| Experiments | NOT STARTED | No baseline, profile, optimization, or validation results recorded |

**Current project phase:** P0 — project specification and feasibility planning. P1 data/reference feasibility is the first practical technical milestone. No pilot selection, data acquisition, baseline processing, or experiments are complete.

## 3. Confirmed decisions

- Primary direction: **D3 — Budgeted Land Subsidence Mapping Pipeline**.
- Contribution: an India-specific study of computational cost, deformation-map quality, and cross-city transferability.
- First milestone: one city, one fixed area, one defined observation period.
- Candidate-city set: Delhi NCR, Kolkata, Ahmedabad; the two non-pilot cities are conditional.
- Initial displacement output: LOS; no assumption that LOS directly represents vertical displacement.
- Quality gate and computational-efficiency definition must be established before optimization experiments; numeric thresholds remain **TO BE DEFINED BEFORE EXPERIMENTS**.
- Report baseline agreement separately from independent-reference agreement, coverage, uncertainty/reliability, and computational cost.
- D1 is investigated if baseline feasibility fails after scope narrowing; D2 is considered only if profiling identifies phase linking as a significant bottleneck.
- Expected compute model is laptop-first and CPU-first, with no dedicated GPU requirement; cloud is optional and justified only by profiling.
- NISAR is optional; Sentinel-1/InSAR is a candidate approach, not an official requirement.
- Yash Mishra, Sohan, Saksham, and Shivani are confirmed members; individual responsibilities, workstream assignments, module owners, task owners, and reviewers remain **TBD**.

## 4. Completed repository preparation

| Item | Status | Evidence boundary |
|---|---|---|
| Documentation set | PRESENT / REVIEWED | Twelve Markdown files are present; they specify proposed work, not working code |
| Reference/source register | RECORDED | [DATA_AND_RESEARCH.md](DATA_AND_RESEARCH.md) lists official sources and city studies; no catalogue query for a selected AOI is claimed |
| Module and phase plans | PROPOSED | Architecture and test plans are not implemented modules or executed tests |

## 5. In progress

P0 project specification and feasibility preparation is the current phase. No software implementation, city-specific data query, acquisition, baseline run, profile, optimization, or validation task is recorded as in progress. Individual task owners remain TBD.

## 6. Planned work and pending verification

| Work item | Status | Depends on |
|---|---|---|
| Candidate mission/product queries for the three cities | OPEN | AOI/date search strategy |
| Independent reference availability and comparability | OPEN | Candidate city and observation period |
| Pilot city, fixed area, and observation period | TBD | Data and reference evidence |
| Dataset/product and access route | TO VERIFY | Catalog queries, licensing and access checks |
| Processing software and settings | TBD | Product suitability and CPU feasibility spike |
| Baseline and LOS output | NOT STARTED | Frozen pilot inputs and selected processor |
| Per-stage profile | NOT STARTED | Baseline run |
| Quality gate / efficiency definition | TO BE DEFINED BEFORE EXPERIMENTS | Baseline context and team review |
| Optimization parameters/experiments | NOT STARTED | Profiling and frozen gate |
| Independent validation results | NOT STARTED | Suitable reference availability |
| Post-pilot D3/D1/D2/expansion decision | PENDING | Pilot evaluation |
| Individual responsibilities and task/reviewer ownership | UNASSIGNED / TBD | Requires an explicit team decision; no assignments are implied by the proposed task catalogue |

## 7. Blockers and risks

No external blocker is recorded as confirmed. The following open decisions can block the next phase if unresolved:

**Blocked work:** None is currently marked `BLOCKED`. Data access, reference availability, and CPU/storage feasibility are pending checks, not confirmed failures.

| Issue | Type | Impact if unresolved | Current treatment |
|---|---|---|---|
| No city-specific acquisition inventory | Evidence gap | Cannot select a pilot or estimate data volume | Query official catalogues after AOI/period screening |
| Independent references not secured | Evidence gap | Independent accuracy comparison may be unavailable | Search GNSS/geodetic and published sources; report limits |
| CPU baseline feasibility unknown | Feasibility risk | Need to narrow area/period or consider D1 | Run a small measurement spike only after data is verified |
| Toolchain unselected | Design decision | Baseline cannot be reproduced | Compare candidates and record selection rationale |
| Team capacity may be insufficient for the proposed task scope | Coordination risk | Tasks may stall or require scope reduction | Individual ownership and capacity are TBD; use the pilot gates to narrow scope |

Risks are further detailed in [DOC04_IMPLEMENTATION_PLAN.md](DOC04_IMPLEMENTATION_PLAN.md); risk owners remain TBD.

## 8. Next milestones

1. **P1 — Planned:** perform city-wise data and reference feasibility checks; owner TBD.
2. **P1 — Planned:** recommend and freeze one pilot configuration only if evidence supports it; owner TBD.
3. **P2 — Planned:** select a workflow, validate inputs, and establish the conventional baseline; owner TBD.
4. **P3 — Planned:** profile all stages and freeze evaluation definitions before optimization; owners TBD.
5. **P4–P5 — Planned:** run controlled experiments, evaluate results, and record the post-pilot decision; owners TBD.

No calendar deadline is recorded because none is confirmed.

## 9. Decision and experiment status

| Decision / experiment | Status |
|---|---|
| D3 primary direction and pilot-first scope | Confirmed |
| Pilot city, AOI, period, observation geometry | Open / TBD |
| Satellite data product and processing software | Candidate research only |
| Gate and efficiency definition | Process confirmed; values/method details to be defined before experiments |
| Baseline run | None recorded |
| Optimization run | None recorded |
| Independent-reference comparison | None recorded |
| Cross-city expansion | Conditional; no approval or result recorded |
| Team responsibilities and task assignments | Unassigned; individual owners and reviewers remain TBD |

## 10. Recent updates and change history

| Date | Update |
|---|---|
| 2026-12-04 | Documentation suite records the project scope, proposed workstreams, detailed tasks, and dependencies; individual responsibilities remain unassigned. No technical implementation or experiment was performed. |

Keep this history factual. Do not add an entry for work that was only planned or discussed.

## 11. Related documents

- [README](../README.md) for entry-point summary
- [Definition](DOC01_PROJECT_DEFINITION.md), [architecture](DOC02_SYSTEM_ARCHITECTURE.md), and [modules](DOC03_MODULE_BREAKDOWN.md)
- [Implementation phases](DOC04_IMPLEMENTATION_PLAN.md) and [evaluation method](EVALUATION_PROTOCOL.md)
- [Data evidence](DATA_AND_RESEARCH.md), [task catalogue](TEAM_AND_TASKS.md), and [decision log](DECISION_LOG.md)
