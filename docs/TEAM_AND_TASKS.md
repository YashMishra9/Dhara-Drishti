# Team Organisation and Work Breakdown

| Field | Value |
|---|---|
| Document ID | DD-TEAM |
| Project | Dhara-Drishti |
| Version | 1.3 |
| Status | Draft / Proposed |
| Purpose | Define proposed workstreams, task deliverables, and dependencies without assigning members |
| Last updated | 2026-12-04 |

## 1. Team overview

The confirmed team members are:

- Yash Mishra
- Sohan
- Saksham
- Shivani

The confirmed team members are known, but individual responsibilities are not assigned. Every person's responsibility fields, workstream owner, task owner, module owner, and reviewer remain `TBD`.

## 2. Collaboration principles

1. Keep science and implementation claims evidence-based.
2. Make task outputs and dependencies explicit before work begins.
3. Assign an owner and reviewer only after an explicit team decision; until then their fields remain `TBD`.
4. Separate authoring, review, and project approval where practical.
5. Escalate blocking scope decisions through the decision log rather than silently selecting a city, tool, or threshold.
6. Preserve CPU-first constraints and avoid unnecessary infrastructure.
7. Keep failed runs and negative outcomes visible.
8. Link work to the requirements, architecture component, module, and phase it supports.

## 3. Proposed workstreams (unassigned)

| Workstream ID | Proposed area | Scope | Example outputs | Owner |
|---|---|---|---|---|
| WS-01 | Research and data feasibility | Mission/data catalogue checks, city evidence, independent references, access/licensing | Query log, acquisition inventory, reference comparability table | **TBD** |
| WS-02 | Baseline processing | One frozen city/AOI/period, conventional chain, LOS outputs and provenance | Baseline run manifest and map products | **TBD** |
| WS-03 | Profiling and experiments | Stage measurement, bottleneck analysis, controlled parameter tests | Profile, experiment records, failure/deviation log | **TBD** |
| WS-04 | Evaluation and validation | Gate, baseline agreement, independent validation, coverage, uncertainty/reliability, cost | Evaluation tables and post-pilot decision evidence | **TBD** |
| WS-05 | Integration and documentation | Module contracts, packaging, maps/report, project docs, reproducibility checks | Cross-linked docs, report, reproducibility package | **TBD** |

These are functional workstreams, not member assignments. The pilot dependency order is data/reference feasibility → conventional baseline → profiling and pre-experiment gate → controlled experiments → evaluation and decision. T-00 is shared coordination. No workstream-to-person mapping or individual execution sequence is approved.

## 4. Responsibility matrix

| Member | Primary responsibility | Secondary responsibility | Status |
|---|---|---|---|
| Yash Mishra | **TBD** | **TBD** | Unassigned |
| Sohan | **TBD** | **TBD** | Unassigned |
| Saksham | **TBD** | **TBD** | Unassigned |
| Shivani | **TBD** | **TBD** | Unassigned |

No ownership, skill profile, availability, account access, hardware possession, or approval authority is inferred from the member names.

## 5. Module ownership framework

The proposed modules are specified in [DOC03_MODULE_BREAKDOWN.md](DOC03_MODULE_BREAKDOWN.md). Their current ownership state is:

| Module | Functional boundary | Owner | Reviewer |
|---|---|---|---|
| M00 | Configuration, provenance, logging, common utilities | TBD | TBD |
| M01 | Data-source adapters, acquisition metadata, ingestion | TBD | TBD |
| M02 | Input validation and preprocessing orchestration | TBD | TBD |
| M03 | Interferometric processing | TBD | TBD |
| M04 | Time series, corrections, LOS deformation, map generation | TBD | TBD |
| M05 | Stage profiling and experiment management | TBD | TBD |
| M06 | Evaluation and independent validation | TBD | TBD |
| M07 | Product packaging and reporting | TBD | TBD |

All module owners and reviewers are TBD. Until assigned, changes affecting shared contracts require team review.

## 6. Work breakdown structure and task dependencies

Statuses below describe the project work, not the documentation sections. `OPEN` means no implementation/evidence is recorded. Task owners and reviewers remain `TBD`; task rows map to proposed workstreams and prerequisites only.

| Task ID | Workstream | Description | Depends on | Expected output | Owner | Reviewer | Status |
|---|---|---|---|---|---|---|---|
| T-00 | Shared | Agree shared workspace conventions and progress record | None | Recorded collaboration convention | TBD | TBD | OPEN |
| T-01 | WS-01 | Inventory candidate satellite missions, products, official catalogues, and access conditions | T-00 | Source/query log and candidate product table | TBD | TBD | OPEN |
| T-02 | WS-01 | Investigate candidate reference data and assess period/geometry/spatial comparability | T-00 | Reference-source and limitation table | TBD | TBD | OPEN |
| T-03 | WS-01 | Compare Delhi NCR, Kolkata, and Ahmedabad using verified evidence, not arbitrary scores | T-01, T-02 | City feasibility comparison and recommendation | TBD | TBD | OPEN |
| T-04 | WS-01 | Freeze one pilot city, fixed AOI, observation period, geometry, and input inventory | T-03 | Versioned study configuration | TBD | TBD | OPEN |
| T-05 | WS-02 | Select and document a conventional processor/workflow after a small feasibility test | T-01, T-04 | Tool decision with versions, rationale, and reproducible settings | TBD | TBD | OPEN |
| T-06 | WS-02 | Validate selected observations, metadata, access, licensing, and auxiliary products | T-04, T-05 | Validated input manifest with exclusions/reasons | TBD | TBD | OPEN |
| T-07 | WS-02 | Establish and execute the conventional baseline on CPU-first hardware | T-05, T-06 | Baseline run record and failure/status evidence | TBD | TBD | OPEN |
| T-08 | WS-02 | Produce baseline LOS map and supported masks/quality/uncertainty artifacts | T-07 | Georeferenced LOS product and metadata | TBD | TBD | OPEN |
| T-09 | WS-03 | Instrument each actual processing stage and capture hardware/resource conditions | T-07 | Per-stage metrics and measurement method | TBD | TBD | OPEN |
| T-10 | WS-03 | Define computational-efficiency boundary and cost metrics | T-09 | Written efficiency definition | TBD | TBD | OPEN |
| T-11 | WS-04 | Define and freeze the quality gate before optimization experiments | T-08, T-02, T-09, T-10 | Versioned evaluation protocol and approval record | TBD | TBD | OPEN |
| T-12 | WS-03 | Identify measured bottlenecks and propose one or two relevant optimization parameters | T-09, T-11 | Profiling-based experiment proposal | TBD | TBD | OPEN |
| T-13 | WS-03 | Run controlled experiments against the frozen baseline | T-11, T-12 | Experiment configurations, outputs, stage metrics, failures | TBD | TBD | OPEN |
| T-14 | WS-04 | Evaluate baseline agreement, independent references where suitable, coverage, uncertainty, and cost | T-08, T-11, T-13 | Reproducible evaluation tables and limitations | TBD | TBD | OPEN |
| T-15 | WS-04 | Apply the D3/D1/D2 and expansion gates; record a decision | T-14 | Decision-log update tied to evidence | TBD | TBD | OPEN |
| T-16 | WS-01 | Assess a second city only if the post-pilot gate approves expansion | T-15 | Separate feasibility and transferability record | TBD | TBD | CONDITIONAL |
| T-17 | WS-05 | Package final maps/report/reproducibility artifacts with licensing checks | T-14, T-15 | Final evidence package; no raw data unless authorized | TBD | TBD | OPEN |

### Dependency view

```mermaid
flowchart LR
    T00["T-00 Shared coordination"] --> T01["WS-01 / T-01 Mission/product inventory"]
    T00 --> T02["WS-01 / T-02 Reference screening"]
    T01 --> T03["WS-01 / T-03 City comparison"]
    T02 --> T03
    T03 --> T04["WS-01 / T-04 Freeze pilot"]
    T01 --> T05["WS-02 / T-05 Choose workflow"]
    T04 --> T05
    T05 --> T06["WS-02 / T-06 Validate inputs"]
    T06 --> T07["WS-02 / T-07 Baseline"]
    T07 --> T08["WS-02 / T-08 LOS outputs"]
    T07 --> T09["WS-03 / T-09 Stage profiling"]
    T09 --> T10["WS-03 / T-10 Efficiency definition"]
    T08 --> T11["WS-04 / T-11 Freeze quality gate"]
    T02 --> T11
    T10 --> T11
    T09 --> T11
    T11 --> T12["WS-03 / T-12 Select experiment"]
    T12 --> T13["WS-03 / T-13 Controlled runs"]
    T13 --> T14["WS-04 / T-14 Evaluate"]
    T08 --> T14
    T11 --> T14
    T14 --> T15["WS-04 / T-15 Decision"]
    T15 --> T16["WS-01 / T-16 Conditional city"]
    T15 --> T17["WS-05 / T-17 Package results"]
```

Dependencies indicate actual prerequisites: a city cannot be frozen before data/reference review; experiments cannot precede baseline profiling and the gate; expansion cannot precede the post-pilot decision.

## 7. Review and integration process

No integration owner, reviewer pairing, branch protection, or Git workflow has been assigned. Proposed lightweight process:

1. Keep owner and reviewer as `TBD` until the team explicitly assigns them; set task status to `IN PROGRESS` only when work actually starts.
2. Agree the input/output contract and files affected.
3. Develop against small fixtures before requesting a large-data run.
4. Submit a concise evidence package: changed files, commands/checks, outputs, failures, and status.
5. Reviewer checks scientific meaning, provenance, dependency and data rights, test evidence, and cross-document effects.
6. Update status and decision log when a task changes evidence or scope.
7. Mark a task `DONE` only after its expected artifact exists and is reviewed; documentation describing the artifact is not a substitute.

## 8. Meeting and progress tracking

Meeting cadence is **TBD**. If the team chooses regular check-ins, a lightweight agenda is proposed:

- What evidence/artifact changed since the last check?
- What is the next task and which dependency is blocking it?
- Are any data/access/compute or scientific risks newly visible?
- Is a decision required, or should the item remain TBD?
- Which status/decision documents need a factual update?

Use workstream and task IDs above in meeting notes or pull requests so progress maps back to the roadmap. Do not invent dates or mark tasks complete from verbal intent alone.

## 9. Risk ownership and conflict resolution

Risk response owners remain **TBD** until assigned. The risk register is in [DOC04_IMPLEMENTATION_PLAN.md](DOC04_IMPLEMENTATION_PLAN.md). For disagreements, distinguish a factual dispute (find a source or run a check), a design trade-off (document alternatives and consequences), and a scope decision (record approval in [DECISION_LOG.md](DECISION_LOG.md)). If evidence is insufficient, keep the choice open instead of forcing consensus through an undocumented default.

## 10. Related documents

- [Project charter](DOC01_PROJECT_DEFINITION.md)
- [Architecture and module interfaces](DOC02_SYSTEM_ARCHITECTURE.md) and [DOC03_MODULE_BREAKDOWN.md](DOC03_MODULE_BREAKDOWN.md)
- [Phase plan and risk register](DOC04_IMPLEMENTATION_PLAN.md)
- [Evaluation criteria](EVALUATION_PROTOCOL.md)
- [Current progress](PROJECT_STATUS.md)
- [Technical decisions](DECISION_LOG.md)
