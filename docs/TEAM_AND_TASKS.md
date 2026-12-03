# Team Organisation and Work Breakdown

| Field | Value |
|---|---|
| Document ID | DD-TEAM |
| Project | Dhara-Drishti |
| Version | 1.2 |
| Status | Draft / Proposed |
| Purpose | Define person-owned parent tracks, subtracks, deliverables, and dependencies for the four-member team |
| Last updated | 2026-12-04 |

## 1. Team overview

The confirmed team members are:

- Yash Mishra
- Sohan
- Saksham
- Shivani

Each confirmed team member has one assigned parent track and two named subtracks below. Task-level ownership is listed in the work breakdown. Reviewers and ownership of work not listed here remain `TBD`.

## 2. Collaboration principles

1. Keep science and implementation claims evidence-based.
2. Make task outputs and dependencies explicit before work begins.
3. Use the named track owner as the accountable lead for that track; task owners are shown in the work breakdown.
4. Separate authoring, review, and project approval where practical.
5. Escalate blocking scope decisions through the decision log rather than silently selecting a city, tool, or threshold.
6. Preserve CPU-first constraints and avoid unnecessary infrastructure.
7. Keep failed runs and negative outcomes visible.
8. Link work to the requirements, architecture component, module, and phase it supports.

## 3. Project tracks

| Parent track | Assigned member | Subtrack | Scope and deliverables |
|---|---|---|---|
| **A** | **Yash Mishra** | **A1 — Data and reference feasibility** | Inventory candidate products and access conditions; investigate independent-reference availability, comparability, and limitations. Outputs: source/query log and reference assessment. |
| **A** | **Yash Mishra** | **A2 — Pilot selection and geography** | Compare Delhi NCR, Kolkata, and Ahmedabad; recommend and freeze one pilot city, fixed AOI, period, geometry, and input inventory from verified evidence. Assess another city only after the post-pilot gate. |
| **B** | **Sohan** | **B1 — Workflow and input readiness** | Compare and select the conventional processor after a feasibility test; validate selected observations, metadata, licensing, access, and auxiliary inputs. |
| **B** | **Sohan** | **B2 — Baseline and LOS products** | Execute the CPU-first conventional baseline; produce the georeferenced LOS output, masks, supported quality/uncertainty artifacts, provenance, and run record. |
| **C** | **Saksham** | **C1 — Profiling and cost definition** | Instrument baseline stages and resource conditions; define the computational-efficiency boundary and cost metrics; identify measured bottlenecks. |
| **C** | **Saksham** | **C2 — Controlled optimization** | Propose one or two profile-justified parameters and run controlled experiments only after the quality gate is frozen. Pair every saving with output-quality, coverage, and uncertainty changes. |
| **D** | **Shivani** | **D1 — Quality gate and protocol** | Define and document the pre-experiment quality gate, efficiency reporting requirements, reference-comparability rules, and evaluation protocol. |
| **D** | **Shivani** | **D2 — Evaluation and decision** | Evaluate baseline agreement, independent references where suitable, coverage, uncertainty/reliability, and cost; record the D3/D1/D2 and expansion decision; package findings. |

The assigned execution sequence is **A1 → A2 → B1 → B2 → C1 → D1 → C2 → D2**. T-00 is shared by all four members. In this document, `D1` as a team subtrack means Shivani's quality-gate work; project option D1 means reuse/audit of existing processed products. Context distinguishes the two. The assignment is based on the user's requested track structure; task and dependency tables below define its concrete scope. Use exact subtrack IDs in progress updates.

## 4. Responsibility matrix

| Member | Assigned parent track | Assigned subtracks | Status |
|---|---|---|---|
| Yash Mishra | A | A1, A2 | Assigned |
| Sohan | B | B1, B2 | Assigned |
| Saksham | C | C1, C2 | Assigned |
| Shivani | D | D1, D2 | Assigned |

Track assignment does not imply any unverified skill profile, availability, account access, hardware possession, or project approval authority.

## 5. Module ownership framework

The proposed modules are specified in [DOC03_MODULE_BREAKDOWN.md](DOC03_MODULE_BREAKDOWN.md). Their current ownership state is:

| Module | Functional boundary | Assigned owner | Reviewer |
|---|---|---|---|
| M00 | Configuration, provenance, logging, common utilities | Yash Mishra (A2) | TBD |
| M01 | Data-source adapters, acquisition metadata, ingestion | Yash Mishra (A1) | TBD |
| M02 | Input validation and preprocessing orchestration | Sohan (B1) | TBD |
| M03 | Interferometric processing | Sohan (B2) | TBD |
| M04 | Time series, corrections, LOS deformation, map generation | Sohan (B2) | TBD |
| M05 | Stage profiling and experiment management | Saksham (C1/C2) | TBD |
| M06 | Evaluation and independent validation | Shivani (D1/D2) | TBD |
| M07 | Product packaging and reporting | Shivani (D2) | TBD |

Reviewers and shared-interface approval remain TBD. Module owners should coordinate changes affecting shared contracts with the other track owners.

## 6. Work breakdown structure and task dependencies

Statuses below describe the project work, not the documentation sections. `OPEN` means no implementation/evidence is recorded. Each task is owned by the member assigned to its subtrack; T-00 is shared.

| Task ID | Subtrack | Assigned member | Description | Depends on | Expected output | Status |
|---|---|---|---|---|---|---|
| T-00 | Shared | All four members | Agree shared workspace conventions and progress record | None | Recorded collaboration convention | OPEN |
| T-01 | A1 | Yash Mishra | Inventory candidate satellite missions, products, official catalogues, and access conditions | T-00 | Source/query log and candidate product table | OPEN |
| T-02 | A1 | Yash Mishra | Investigate candidate reference data and assess period/geometry/spatial comparability | T-00 | Reference-source and limitation table | OPEN |
| T-03 | A2 | Yash Mishra | Compare Delhi NCR, Kolkata, and Ahmedabad using verified evidence, not arbitrary scores | T-01, T-02 | City feasibility comparison and recommendation | OPEN |
| T-04 | A2 | Yash Mishra | Freeze one pilot city, fixed AOI, observation period, geometry, and input inventory | T-03 | Versioned study configuration | OPEN |
| T-05 | B1 | Sohan | Select and document a conventional processor/workflow after a small feasibility test | T-01, T-04 | Tool decision with versions, rationale, and reproducible settings | OPEN |
| T-06 | B1 | Sohan | Validate selected observations, metadata, access, licensing, and auxiliary products | T-04, T-05 | Validated input manifest with exclusions/reasons | OPEN |
| T-07 | B2 | Sohan | Establish and execute the conventional baseline on CPU-first hardware | T-05, T-06 | Baseline run record and failure/status evidence | OPEN |
| T-08 | B2 | Sohan | Produce baseline LOS map and supported masks/quality/uncertainty artifacts | T-07 | Georeferenced LOS product and metadata | OPEN |
| T-09 | C1 | Saksham | Instrument each actual processing stage and capture hardware/resource conditions | T-07 | Per-stage metrics and measurement method | OPEN |
| T-10 | C1 | Saksham | Define computational-efficiency boundary and cost metrics | T-09 | Written efficiency definition | OPEN |
| T-11 | D1 | Shivani | Define and freeze the quality gate before optimization experiments | T-08, T-02, T-09, T-10 | Versioned evaluation protocol and approval record | OPEN |
| T-12 | C2 | Saksham | Identify measured bottlenecks and propose one or two relevant optimization parameters | T-09, T-11 | Profiling-based experiment proposal | OPEN |
| T-13 | C2 | Saksham | Run controlled experiments against the frozen baseline | T-11, T-12 | Experiment configurations, outputs, stage metrics, failures | OPEN |
| T-14 | D2 | Shivani | Evaluate baseline agreement, independent references where suitable, coverage, uncertainty, and cost | T-08, T-11, T-13 | Reproducible evaluation tables and limitations | OPEN |
| T-15 | D2 | Shivani | Apply the D3/D1/D2 and expansion gates; record a decision | T-14 | Decision-log update tied to evidence | OPEN |
| T-16 | A2 | Yash Mishra | Assess a second city only if the post-pilot gate approves expansion | T-15 | Separate feasibility and transferability record | CONDITIONAL |
| T-17 | D2 | Shivani | Package final maps/report/reproducibility artifacts with licensing checks | T-14, T-15 | Final evidence package; no raw data unless authorized | OPEN |

### Dependency view

```mermaid
flowchart LR
    T00["T-00 Shared coordination"] --> T01["A1 / T-01 Mission/product inventory"]
    T00 --> T02["A1 / T-02 Reference screening"]
    T01 --> T03["A2 / T-03 City comparison"]
    T02 --> T03
    T03 --> T04["A2 / T-04 Freeze pilot"]
    T01 --> T05["B1 / T-05 Choose workflow"]
    T04 --> T05
    T05 --> T06["B1 / T-06 Validate inputs"]
    T06 --> T07["B2 / T-07 Baseline"]
    T07 --> T08["B2 / T-08 LOS outputs"]
    T07 --> T09["C1 / T-09 Stage profiling"]
    T09 --> T10["C1 / T-10 Efficiency definition"]
    T08 --> T11["D1 / T-11 Freeze quality gate"]
    T02 --> T11
    T10 --> T11
    T09 --> T11
    T11 --> T12["C2 / T-12 Select experiment"]
    T12 --> T13["C2 / T-13 Controlled runs"]
    T13 --> T14["D2 / T-14 Evaluate"]
    T08 --> T14
    T11 --> T14
    T14 --> T15["D2 / T-15 Decision"]
    T15 --> T16["A2 / T-16 Conditional city"]
    T15 --> T17["D2 / T-17 Package results"]
```

Dependencies indicate actual prerequisites: a city cannot be frozen before data/reference review; experiments cannot precede baseline profiling and the gate; expansion cannot precede the post-pilot decision.

## 7. Review and integration process

No integration owner, reviewer pairing, branch protection, or Git workflow has been assigned. Proposed lightweight process:

1. The assigned owner confirms capacity and scope; select a reviewer (currently TBD) and set the task status to `IN PROGRESS` before starting.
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

Use the task IDs above in meeting notes or pull requests so progress maps back to the roadmap. Do not invent dates or mark tasks complete from verbal intent alone.

## 9. Risk ownership and conflict resolution

Risk response owners remain **TBD** until assigned. The risk register is in [DOC04_IMPLEMENTATION_PLAN.md](DOC04_IMPLEMENTATION_PLAN.md). For disagreements, distinguish a factual dispute (find a source or run a check), a design trade-off (document alternatives and consequences), and a scope decision (record approval in [DECISION_LOG.md](DECISION_LOG.md)). If evidence is insufficient, keep the choice open instead of forcing consensus through an undocumented default.

## 10. Related documents

- [Project charter](DOC01_PROJECT_DEFINITION.md)
- [Architecture and module interfaces](DOC02_SYSTEM_ARCHITECTURE.md) and [DOC03_MODULE_BREAKDOWN.md](DOC03_MODULE_BREAKDOWN.md)
- [Phase plan and risk register](DOC04_IMPLEMENTATION_PLAN.md)
- [Evaluation criteria](EVALUATION_PROTOCOL.md)
- [Current progress](PROJECT_STATUS.md)
- [Technical decisions](DECISION_LOG.md)
