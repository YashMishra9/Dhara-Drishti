# DOC04 — Engineering Roadmap and Decision Gates

| Field | Value |
|---|---|
| Document ID | DD-DOC04 |
| Project | Dhara-Drishti |
| Version | 1.0 |
| Status | Draft / Proposed |
| Purpose | Define phased development, dependencies, evidence gates, and completion criteria |
| Last updated | 2026-12-04 |

## 1. Development strategy

The project proceeds from evidence to implementation: verify data/reference feasibility; select one city and fixed area; establish a conventional baseline; profile; define and freeze the quality/efficiency gate before optimization; test one or two controlled parameters; evaluate cost and output together; then decide whether to continue D3, investigate D1, consider D2, or expand.

Do not begin with three city implementations. The current workspace is documentation-only. Every software component in [DOC03_MODULE_BREAKDOWN.md](DOC03_MODULE_BREAKDOWN.md) remains proposed; no phase is reported as technically completed merely because it is specified.

**Ownership:** Yash Mishra, Sohan, Saksham, and Shivani are the confirmed team members. Individual responsibilities, workstream assignments, module owners, task owners, and reviewers remain **TBD**. The proposed workstreams, task descriptions, and dependencies are in [TEAM_AND_TASKS.md](TEAM_AND_TASKS.md); do not infer assignments.

## 2. Project workflow and dependencies

```mermaid
flowchart LR
    P0["P0 Project setup and evidence organization"] --> P1["P1 Data/reference feasibility"]
    P1 --> P2["P2 Single-city conventional baseline"]
    P2 --> P3["P3 Stage profiling + freeze gate"]
    P3 --> P4["P4 Controlled optimization"]
    P4 --> P5["P5 Evaluation and post-pilot decision"]
    P5 -->|"D3 gate passes"| P6["P6 Conditional city expansion"]
    P5 -->|"baseline infeasible"| D1["Narrow scope; investigate D1"]
    P3 -->|"phase linking is a measured bottleneck"| D2["Consider D2"]
    P5 --> P7["P7 Final reproducibility and presentation"]
    P6 --> P7
```

P1 is the first practical technical milestone and focuses on data/reference feasibility; P0 is project/environment setup. P1 must provide evidence before a pilot is frozen. P2 yields the comparator. P3 profiles actual stage costs and freezes the gate and efficiency definition before P4. P6 is not automatic: passing a single-city optimization gate allows an expansion decision but does not guarantee completion of other cities.

### Milestone dependency and deliverable matrix

| Milestone | Status | Required predecessor(s) | Required evidence / deliverable | Decision or exit condition |
|---|---|---|---|---|
| P0 — Project/environment setup | IN PROGRESS | None | Documentation and evidence conventions; known hardware inventory when available; source register | Begin feasibility research without treating proposals as implementation |
| P1 — Data/reference feasibility | PLANNED | P0 | DLV-01 verified candidate inventory; evidence-based pilot recommendation and proposed fixed AOI/period | Freeze one pilot only if evidence supports it; otherwise revise candidate scope |
| P2 — Conventional baseline | PLANNED | P1 | DLV-02 frozen pilot configuration; DLV-03 baseline run and LOS outputs | Baseline is reproducible and feasibility is assessed; if infeasible, narrow scope and investigate D1 |
| P3 — Profiling/pre-experiment gate | PLANNED | P2 | DLV-04 stage profile; DLV-05 frozen quality gate and efficiency definition | No optimization starts until cost and quality decision rules are documented |
| P4 — Controlled optimization | PLANNED | P3 | DLV-06 controlled experiment manifests, outputs, metrics, and failure records | Test only profiling-motivated parameter(s) against the frozen baseline |
| P5 — Evaluation/post-pilot decision | PLANNED | P4 (and frozen P3 protocol) | DLV-07 evaluation; DLV-08 evidence-linked decision | Continue D3 only if baseline is feasible and at least one optimization reduces cost while satisfying the predefined quality gate; consider D2 only if phase linking is a measured significant bottleneck |
| P6 — Conditional expansion | PLANNED / CONDITIONAL | P5 with D3 continuation and explicit expansion approval | DLV-09 separate feasibility/transfer assessment for each added city | Each additional city remains conditional; stop if data, reference, or compute feasibility fails |
| P7 — Final validation/presentation | PLANNED | Relevant included milestones; P6 only if expansion is included | DLV-10 traceable report/reproducibility package | Report completed and uncompleted scope accurately; no city is implied complete unless evidenced |

## 3. Phase plan

### Phase 0 — Project and environment setup

| Field | Plan |
|---|---|
| Objective | Keep project requirements, documentation, references, and a future development environment auditable. |
| Rationale | Avoid beginning costly processing before scope, raw-data handling, and evidence conventions are clear. |
| Prerequisites | Challenge context and candidate team identified. |
| Activities | Maintain the canonical documents; verify workspace structure; propose a simple raw/intermediate/output separation; identify CPU/RAM/storage of available student hardware without assuming a dedicated GPU; decide a lightweight schedule when the team is ready. |
| Expected outputs | Versioned docs, task catalogue with unassigned owners, known hardware inventory, setup proposal, source register. |
| Required modules | M00 proposed; documentation only at this stage. |
| Testing | Markdown links and Mermaid validation; no code tests exist yet. |
| Completion criteria | All 12 docs are present, internally consistent, and label proposed vs confirmed status; no secret or dataset is in the workspace. |
| Risks | Documentation may be mistaken for implementation; team availability and individual capacity are TBD. |
| Exit condition | Team has the docs and can begin P1 without inventing scope. |

### Phase 1 — Data feasibility and research

| Field | Plan |
|---|---|
| Objective | Determine whether one candidate city can support a feasible single-city InSAR pilot and possible independent validation. |
| Rationale | Data availability, phase-preserving products, temporal continuity, geometry, and reference access determine the feasible pilot. |
| Prerequisites | P0 source and data-handling conventions. |
| Activities | Check official catalogues for candidate mission/product coverage; distinguish SLC/phase-bearing products from amplitude-only products; record dates, tracks, footprints, geometry, product volumes, access and licensing; investigate GNSS/geodetic and published references; compare city candidates without arbitrary numerical scoring; recommend a city/AOI/period only from evidence. |
| Expected outputs | Query log, candidate acquisition manifest, reference comparability table, data-volume estimate, city feasibility comparison, pilot recommendation. |
| Required modules | M00, M01, M02 (proposed). |
| Testing | Validate inventory parsing on examples; independently check a sample of catalogue metadata; confirm access/terms for any chosen product. |
| Completion criteria | One pilot candidate has sufficient verified data/metadata and a defensible AOI/period proposal; reference limitations are explicit; access and compute risks are documented. |
| Risks | Product gaps or restricted access; publications may not expose reference data; product volume may exceed local storage. |
| Exit condition | Team freezes one pilot configuration, or records that no candidate yet passes and revises the area/period search. |

### Phase 2 — Conventional baseline

| Field | Plan |
|---|---|
| Objective | Produce a conventional, reproducible baseline for the frozen pilot configuration. |
| Rationale | Optimization is uninterpretable without a documented comparator. |
| Prerequisites | P1 pilot city, AOI, period, input set, access, and toolchain choice; local hardware inventory. |
| Activities | Document selected processor/manual and settings; preserve immutable input IDs; check auxiliary products; execute baseline stages; retain failed stages; produce initial LOS map and available masks/quality/uncertainty support; record outputs and provenance. |
| Expected outputs | Baseline run manifest, LOS product(s), validity/quality support, intermediate inventory, failure/exclusion log. |
| Required modules | M00–M04 (proposed). |
| Testing | Input/metadata validation; output grid/CRS/units checks; stage completion and provenance checks; repeatability check where feasible. |
| Completion criteria | One baseline run can be reconstructed, outputs are georeferenced and labelled LOS, and limitations/missing information are recorded. |
| Risks | CPU/RAM/storage infeasibility; low coherence or unwrapping failures; processor settings may not be reproducible. |
| Exit condition | Baseline feasibility is documented; if infeasible, narrow scope and follow the D1 investigation path rather than starting optimization. |

### Phase 3 — Profiling and pre-experiment gate

| Field | Plan |
|---|---|
| Objective | Identify measured cost bottlenecks and freeze evaluation criteria before optimizing. |
| Rationale | Choose experiments from evidence and prevent post-hoc acceptance criteria. |
| Prerequisites | P2 baseline and defined processing-stage boundaries. |
| Activities | Record per-stage wall time and available CPU, RAM, scratch/output size, input bytes, hardware, software, and run state; distinguish local processing from transfer/external costs; inspect repeated-run variability; draft quality gate and efficiency definition; select comparison support and metrics without setting thresholds from optimized outcomes. |
| Expected outputs | Baseline profile, bottleneck analysis, written gate, efficiency definition, signed-off experiment protocol. |
| Required modules | M00, M05, M06 (proposed). |
| Testing | Validate metrics are present or marked unavailable; compare instrumented and total runtime; verify gate document predates optimization run IDs. |
| Completion criteria | Every actual processing stage has a defined cost record; the quality gate and efficiency definition are documented before P4; team review is recorded. |
| Risks | Measurement overhead, incomparable cold/warm runs, insufficient repetitions, gate chosen after viewing results. |
| Exit condition | Team approves the pre-experiment protocol or blocks optimization until missing definitions are resolved. |

### Phase 4 — Controlled optimization

| Field | Plan |
|---|---|
| Objective | Test no more than one or two computational parameters against the frozen baseline. |
| Rationale | Controlled changes make causal interpretation more credible and keep student-team scope bounded. |
| Prerequisites | P3 profile, gate, efficiency definition, baseline snapshot, and input inventory. |
| Activities | Select parameters tied to measured bottlenecks; state hypotheses; clone baseline config; vary only declared parameters where practical; run under comparable hardware/input conditions; preserve all outputs, failed runs, and deviations. |
| Expected outputs | Experiment manifests, staged metrics, LOS products, run deviations/failures. |
| Required modules | M03–M05 (proposed). |
| Testing | Configuration-diff check; input/geometry invariance; output metadata validation; run reproducibility checks. |
| Completion criteria | Every selected experiment is traceable to baseline and protocol; all cost/quality data required by P5 are available or marked unavailable. |
| Risks | Multiple hidden changes, run conditions drift, optimization reduces valid coverage or increases uncertainty. |
| Exit condition | Experiments are complete enough to evaluate; do not extend parameter sweep without a documented scope decision. |

### Phase 5 — Evaluation and post-pilot decision

| Field | Plan |
|---|---|
| Objective | Evaluate cost and deformation-map evidence together and select a justified next path. |
| Rationale | The project contribution is a measured trade-off, not a speed claim alone. |
| Prerequisites | P4 run records and frozen P3 gate. |
| Activities | Report baseline agreement; compare independent data only where period/geometry/spatial support are adequate; measure valid coverage; report uncertainty/reliability and limits; pair each cost change with all quality dimensions; apply gate; document failures and negative results. |
| Expected outputs | Evaluation report, gate outcome, decision-log entry, D3/D1/D2/expansion recommendation. |
| Required modules | M05–M07 (proposed). |
| Testing | Recompute tables from manifests; check denominators/masks; reviewer checks no ground-truth or unsupported efficiency claim. |
| Completion criteria | All required dimensions are reported or explicitly unavailable; gate is applied as written; decision has evidence and limitations. |
| Risks | Incomparable published maps, inadequate independent reference, uncertainty over-interpreted, incomplete cost boundary. |
| Exit condition | Continue D3 only if baseline feasibility is demonstrated and at least one optimization reduces cost while satisfying the predefined quality gate. |

### Phase 6 — Conditional expansion

| Field | Plan |
|---|---|
| Objective | Test whether the pilot method transfers to one or both remaining candidate cities, if approved. |
| Rationale | Transferability is part of the proposed research contribution but must be demonstrated, not presumed. |
| Prerequisites | P5 D3 continuation and explicit feasibility approval for another city. |
| Activities | Repeat data/reference feasibility checks for each target; assess geometry, period, processing load, and team capacity; reuse the protocol with city-specific documentation; report each city's results separately. |
| Expected outputs | City-specific input/configuration/evaluation records and a transferability comparison. |
| Required modules | M00–M07 as needed (proposed). |
| Testing | Re-run protocol checks; confirm no city-specific assumption was silently carried over; compare harmonized fields only where comparable. |
| Completion criteria | Each included city has a standalone evidence record; any city not completed is reported as out of scope, not as a completed deliverable. |
| Risks | Different access, geometry, coherence, data volume, or reference availability makes direct transfer invalid. |
| Exit condition | Stop expansion if feasibility or evidence quality fails; preserve a justified bounded result. |

### Phase 7 — Final validation and presentation

| Field | Plan |
|---|---|
| Objective | Consolidate scientific evidence, reproducibility artifacts, and the final demonstration/report. |
| Rationale | Results should be inspectable and accurately qualified by another reader. |
| Prerequisites | Completed phases that the team elects to include; scope and decision record current. |
| Activities | Re-run the documented baseline/selected experiments where feasible; verify output manifests and references; check licenses; build report/figures from records; clearly mark measured vs illustrative items; disclose uncompleted work and limitations. |
| Expected outputs | Final report, reproducibility bundle/manifests, LOS products where allowed, presentation, status/decision updates. |
| Required modules | M00, M05–M07 (proposed). |
| Testing | Link/format checks, result-table recomputation, clean-environment replay where feasible, independent technical review. |
| Completion criteria | Every reported result is traceable; no fabricated values; cost claims have paired quality, coverage, and uncertainty; all unresolved choices remain visible. |
| Risks | Packaging/licensing errors, final edits introduce unsupported claims, raw data accidentally distributed. |
| Exit condition | Deliverables are reviewed and status accurately distinguishes completed documentation, completed experiments, and future work. |

## 4. Milestone checklist

- [ ] P0: documentation, environment constraints, and evidence conventions are ready.
- [ ] P1: one pilot configuration is selected from verified evidence, or infeasibility is documented.
- [ ] P2: conventional baseline and LOS outputs are reproducible.
- [ ] P3: every processing stage is profiled; quality gate and efficiency definition are frozen.
- [ ] P4: at most two controlled parameters are tested against the baseline.
- [ ] P5: all evaluation dimensions and the post-pilot decision are reported.
- [ ] P6: any additional city is explicitly approved and independently feasible.
- [ ] P7: final report and artifacts are traceable, licensed, and accurately qualified.

No phase receives `IMPLEMENTED` or `COMPLETE` status until evidence is recorded in [PROJECT_STATUS.md](PROJECT_STATUS.md).

## 5. Work breakdown and deliverables matrix

| Deliverable ID | Artifact | Phase | Required evidence | Status |
|---|---|---|---|---|
| DLV-01 | Verified candidate-data/reference inventory | P1 | Source URLs, product IDs, dates, geometry, access outcome, limitations | OPEN |
| DLV-02 | Frozen pilot study configuration | P1 | City rationale, fixed AOI, period, geometry, input manifest | OPEN |
| DLV-03 | Conventional baseline and LOS product | P2 | Config, software versions, product metadata, run status | OPEN |
| DLV-04 | Stage-wise profile | P3 | Hardware, boundaries, runtime/resource values or unavailable flags | OPEN |
| DLV-05 | Pre-experiment gate and efficiency definition | P3 | Versioned protocol approved before experiment IDs | OPEN |
| DLV-06 | Controlled experiment package | P4 | Parameter diff, comparable conditions, run records, failures | OPEN |
| DLV-07 | Evaluation report | P5 | Five evidence dimensions, gate outcome, caveats | OPEN |
| DLV-08 | Post-pilot decision | P5 | D3/D1/D2/expansion decision linked to evidence | OPEN |
| DLV-09 | Conditional transfer assessment | P6 | City-specific results and comparability analysis | CONDITIONAL |
| DLV-10 | Final reproducibility/presentation package | P7 | Traceable artifacts, license checks, report | OPEN |

## 6. Testing and integration strategy

Build the smallest tests for each module contract before integrating the whole pipeline. Use synthetic fixtures for geometry, manifest validation, masking, and metric edge cases; do not use synthetic outputs as city evidence. Test each processor adapter on small, permitted products before the pilot-scale run. Run a baseline integration before optimization. Recompute final tables from stored run records rather than hand-entering totals.

At every phase handoff, check that the receiving phase has the exact inputs it requires. The current toolchain and CI are **TBD**; commands and test frameworks must be recorded only after selection.

## 7. Risk register

| ID | Risk | Likelihood / impact | Mitigation | Owner |
|---|---|---|---|---|
| R1 | Candidate data absent or access is restricted | TBD / High | Official catalogue check, retain evidence, try another candidate or narrow period | TBD |
| R2 | Baseline exceeds CPU/RAM/storage capacity | TBD / High | Stage a smaller fixed AOI/period; profile; investigate D1 if still infeasible | TBD |
| R3 | No suitable independent reference exists | TBD / Medium | Screen GNSS/geodetic/published sources; clearly separate comparison from validation | TBD |
| R4 | Low coherence, atmosphere, or unwrap errors dominate output | TBD / High | Inspect quality masks, record failed regions, limit claims and coverage | TBD |
| R5 | Optimization changes quality or coverage beyond gate | TBD / High | Freeze gate first; report no-pass results without moving threshold | TBD |
| R6 | Toolchain undocumented or difficult to reproduce | TBD / Medium | Use official manuals, pin versions after decision, save config and environment | TBD |
| R7 | External service costs are omitted | TBD / Medium | Account for transfer/provider compute and local processing separately | TBD |
| R8 | Scope creep into multiple cities or optional vertical products | TBD / Medium | Apply P5 decision gate; update scope only through decision log | TBD |

No numeric risk score is assigned because likelihood has not been assessed from project evidence.

## 8. Schedule and team capacity

No submission deadline or calendar schedule is known. The team may convert phases into weekly work after estimating capacity and explicitly assigning responsibilities. Until then, use dependency order and evidence-based exits rather than invented dates. See [TEAM_AND_TASKS.md](TEAM_AND_TASKS.md) for the unassigned task catalogue and proposed lightweight progress format.
