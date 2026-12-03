# Dhara-Drishti

## Measure the map. Measure the cost.

**Dhara-Drishti** is a proposed, CPU-first research and engineering project for land-subsidence mapping in Indian cities. It will establish a conventional, reproducible single-city InSAR baseline, measure where its computational cost arises, and test whether a small number of controlled processing changes can reduce that cost without unacceptable changes to deformation-map quality, valid coverage, or uncertainty.

The project is scoped around **EYICPS#50 — Land Subsidence Mapping**. The official challenge context identifies the domain as Sustainability / Urban, the area as Environment, and the problem as Land Subsidence Mapping. Dhara-Drishti is a project workspace responding to that challenge; no official endorsement or affiliation beyond that context is claimed.

> **Official challenge statement:** “Land subsidence is understudied in India and satellite image processing for it is computationally intensive, though potential remains high with new programmes such as NISAR.”
>
> **Engineering opportunity:** “Create land subsidence maps for Indian cities with a scalable, computationally cheap model.”

## Quick navigation

- [Project vision and objectives](#project-vision-and-objectives)
- [Research question](#research-question)
- [Pilot workflow](#proposed-solution-and-research-workflow)
- [System architecture](#high-level-system-architecture)
- [Technical principles and deliverables](#technical-principles)
- [Documentation index](#documentation-index)
- [Team and current status](#team)

## Executive summary

Land subsidence is the gradual or episodic downward movement of the ground surface. When it occurs beneath populated areas, infrastructure and communities may be exposed to differential settlement, drainage changes, or damage. The presence, causes, and severity of subsidence are location-specific and require evidence; this project does not assume that any candidate city has a particular subsidence rate.

Satellite synthetic aperture radar (SAR) can observe changes in radar phase between repeated acquisitions. Interferometric SAR (InSAR) processing can turn suitable observations into maps of displacement along the satellite's **line of sight (LOS)**. The method is attractive for broad-area, repeat observation, but the input volumes and multistage processing can require substantial CPU time, memory, storage, and data movement. A map that runs on a student team's ordinary laptop is useful only if its limitations and output quality are measured honestly.

Dhara-Drishti keeps a conventional processing workflow as its comparator and begins with **one city, one fixed area, and one defined observation period**. It profiles each stage before choosing one or two computational parameters to test. Every optimization is evaluated against the baseline and, where suitable independent observations exist, against those references as well. Valid spatial coverage and uncertainty/reliability are reported beside cost and map comparisons. A cheaper run is not considered successful merely because it finished sooner.

The intended contribution is:

> **An India-specific study of computational cost, deformation-map quality, and cross-city transferability of a budgeted land subsidence mapping pipeline.**

This is a research aim, not a result already demonstrated. The work does not claim to invent a new InSAR algorithm.

## Project vision and objectives

**Vision:** make it possible to reason clearly about the cost and evidence quality of urban land-subsidence mapping workflows under ordinary student-computing constraints.

The pilot objectives are to:

1. Verify candidate observations and reference-data feasibility before choosing a study site.
2. Freeze one pilot city's area and observation period.
3. Establish and document a conventional baseline workflow.
4. Produce baseline LOS deformation outputs with available validity, quality, uncertainty, and provenance information.
5. Measure runtime and available resource use for each processing stage.
6. Define the evaluation gate and computational-efficiency definition before optimization experiments.
7. Test one or two profiling-motivated parameters under controlled conditions.
8. Report cost changes together with baseline agreement, independent-reference agreement where possible, valid coverage, uncertainty/reliability, limitations, and failures.
9. Decide from pilot evidence whether conditional expansion is feasible.

## Research question

> For a verified, fixed-area urban pilot in India, can one or two controlled computational changes reduce the cost of a conventional LOS deformation-mapping workflow while satisfying an independently defined output-quality gate?

This is a question for the proposed study, not a result. The quality gate and computational-efficiency definition must be established before optimization experiments; numerical thresholds remain **TO BE DEFINED BEFORE EXPERIMENTS**.

## Proposed solution and research workflow

The project is **baseline first, profiling second, optimization third**. No pilot city, geographic boundary, period, dataset, software, optimization setting, numeric quality threshold, or performance result has been selected.

```mermaid
flowchart LR
    A["Research candidate data and references"] --> B["Select one pilot using evidence"]
    B --> C["Freeze area, period, geometry, and input inventory"]
    C --> D["Run conventional baseline"]
    D --> E["Generate LOS map and quality support"]
    D --> F["Profile every processing stage"]
    F --> G["Identify measured bottlenecks"]
    E --> H["Freeze quality gate and efficiency definition"]
    G --> I["Select one or two parameters"]
    H --> I
    I --> J["Run controlled optimization experiments"]
    J --> K["Evaluate cost, agreement, coverage, uncertainty"]
    K --> L{"Post-pilot decision"}
    L -->|"Baseline feasible and an optimization passes the gate"| M["Continue D3; consider transfer"]
    L -->|"Baseline infeasible"| N["Narrow scope; investigate D1"]
    G --> O{"Phase linking is a significant bottleneck?"}
    O -->|"Yes"| P["Consider D2"]
    M --> Q["Conditional studies in remaining cities"]
```

The final three branches are conditional. D1 is investigated if baseline feasibility fails; D2 is considered only when profiling identifies phase linking as a significant bottleneck. Delhi NCR, Kolkata, and Ahmedabad are candidate cities, not guaranteed completed deliverables.

### High-level system architecture

```mermaid
flowchart TB
    subgraph EXT["External evidence and data"]
        SAR["SAR observations and metadata"]
        REF["Independent geodetic references"]
        PUB["Published deformation products"]
        DEM["Terrain and ancillary context"]
    end
    subgraph PIPE["Dhara-Drishti proposed workflow"]
        INV["Study configuration and provenance"]
        PRE["Input checks and preparation"]
        BASE["Conventional baseline processing"]
        PROF["Stage profiling and run records"]
        EXP["Controlled experiment runner"]
        EVAL["Evaluation and quality gate"]
        OUT["LOS maps, metrics, and report"]
    end
    SAR --> INV
    INV --> PRE
    PRE --> BASE
    PRE --> PROF
    BASE --> PROF
    BASE --> EXP
    PROF --> EXP
    EXP --> EVAL
    BASE --> EVAL
    REF --> EVAL
    PUB --> EVAL
    DEM --> PRE
    EVAL --> OUT
```

The architecture is logical and proposed, not a description of implemented software. It keeps source observations, baseline/experiment runs, independent references, and final products distinguishable. Further component and failure details are in [DOC02_SYSTEM_ARCHITECTURE.md](docs/DOC02_SYSTEM_ARCHITECTURE.md).

## Technical principles

| Principle | Project rule |
|---|---|
| LOS first | Initial displacement output is LOS. LOS is not assumed to be vertical displacement. Any optional vertical estimate requires suitable observation geometry, data, and a documented method. |
| CPU first | Plan for an ordinary laptop without a dedicated GPU. Profile actual feasibility before proposing additional compute. Cloud use is optional and must be justified by measured need and cost. |
| Baseline first | Preserve a conventional workflow as a comparator; do not select optimizations before stage profiling. |
| Quality-aware optimization | Freeze the quality gate and efficiency definition before optimization runs. Never claim savings without paired output-quality, coverage, and uncertainty/reliability changes. |
| Independent validation | Keep baseline agreement separate from independent-reference agreement. Baseline agreement is not ground truth. |
| Reproducibility | Record input IDs, configuration, versions, geometry, run conditions, stage metrics, failures, and output provenance. |
| Evidence labels | Use `CONFIRMED`, `PROPOSED`, `TBD`, `TO VERIFY`, `IMPLEMENTED`, and `OPEN` consistently. Do not mark planned work as completed. |

## Expected deliverables

The proposed pilot deliverables are a verified input/reference inventory, a frozen pilot configuration, a documented conventional baseline, LOS map products with supported validity/quality metadata, stage-wise resource records, a pre-experiment quality gate, controlled experiment records, an evaluation report, and a documented D3/D1/D2/expansion recommendation. These are expected outputs, not completed results. Numerical thresholds are **TO BE DEFINED BEFORE EXPERIMENTS**.

## Technology and tools

No processing stack or application framework is selected. Candidate technologies and their limitations are researched in [DATA_AND_RESEARCH.md](docs/DATA_AND_RESEARCH.md).

| Component | Candidate technology | Purpose | Selection status |
|---|---|---|---|
| SAR observations | Sentinel-1 SLC; NISAR L/S-band products as optional candidates | Repeat SAR observations for interferometric analysis | Candidate; city/date/product access to verify |
| SAR processing | ESA SNAP/Sentinel-1 Toolbox; NASA/JPL ISCE3 | Candidate SLC/interferometric processing | Proposed candidates; pilot feasibility and exact chain to verify |
| Time-series analysis | MintPy | Candidate downstream InSAR time-series analysis when input stack is compatible | Proposed; not a raw-SLC processor and not selected |
| Implementation language | Python is a possible implementation language | Automation, experiment records, evaluation | TBD; not locked |
| Data storage / visualization | Local files and an optional map interface | Reproducible outputs and presentation | TBD; no application is claimed implemented |
| Compute | Local CPU-first workstation/laptop | Baseline and controlled experiments | Constraint confirmed; feasibility TBD; cloud optional |

## Repository structure

This is the actual documentation-only workspace structure; no source-code package is currently present.

```text
Dhara-Drishti/
├── AGENTS.md
├── CONTRIBUTING.md
├── README.md
└── docs/
    ├── DATA_AND_RESEARCH.md
    ├── DECISION_LOG.md
    ├── DOC01_PROJECT_DEFINITION.md
    ├── DOC02_SYSTEM_ARCHITECTURE.md
    ├── DOC03_MODULE_BREAKDOWN.md
    ├── DOC04_IMPLEMENTATION_PLAN.md
    ├── EVALUATION_PROTOCOL.md
    ├── PROJECT_STATUS.md
    └── TEAM_AND_TASKS.md
```

The future software package layout is explicitly proposed in [DOC03_MODULE_BREAKDOWN.md](docs/DOC03_MODULE_BREAKDOWN.md); it is not shown as an existing directory tree.

## Documentation index

| Document | Purpose |
|---|---|
| [Project definition](docs/DOC01_PROJECT_DEFINITION.md) | Charter, problem framing, objectives, proposed requirements, scope, risks, and requirement traceability |
| [System architecture](docs/DOC02_SYSTEM_ARCHITECTURE.md) | Proposed end-to-end components, five diagrams, data contracts, failures, trade-offs, and open decisions |
| [Module breakdown](docs/DOC03_MODULE_BREAKDOWN.md) | Proposed software boundaries, interfaces, tests, module traceability, and package layout |
| [Implementation plan](docs/DOC04_IMPLEMENTATION_PLAN.md) | Eight-phase roadmap, dependencies, phase gates, deliverables, risks, and definitions of done |
| [Data and research](docs/DATA_AND_RESEARCH.md) | Evidence-based mission, product, software, city, and validation-source research with references |
| [Evaluation protocol](docs/EVALUATION_PROTOCOL.md) | Reproducible baseline/optimization comparison, metrics, quality gate, and result templates |
| [Team and tasks](docs/TEAM_AND_TASKS.md) | Proposed unassigned workstreams, detailed tasks, dependencies, and collaboration rules |
| [Project status](docs/PROJECT_STATUS.md) | Living dashboard that separates documentation completion from technical implementation |
| [Decision log](docs/DECISION_LOG.md) | Confirmed decisions and open decisions with evidence needed to resolve them |
| [Contributing](CONTRIBUTING.md) | Lightweight future collaboration, review, data, and experiment practices |
| [Agent guidance](AGENTS.md) | Actionable operating rules and decision boundaries for future coding agents |

## Team

The confirmed members are **Yash Mishra, Sohan, Saksham, and Shivani**. Individual responsibilities, workstream assignments, module owners, task owners, and reviewers are **TBD**; see [TEAM_AND_TASKS.md](docs/TEAM_AND_TASKS.md).

## Current status

| Area | Status |
|---|---|
| Documentation | Twelve Markdown files are present; they describe a proposed project and do not imply implementation. |
| Data and reference feasibility | Pending; no pilot city, AOI, period, or city-specific acquisition has been selected or verified. |
| Software implementation | Not started; no source package or working pipeline is present. |
| Experiments and validation | Not started; no baseline, optimization, or independent-validation results are recorded. |
| Team responsibilities | Individual responsibilities, workstream/module/task owners, and reviewers remain **TBD**. |

See [PROJECT_STATUS.md](docs/PROJECT_STATUS.md) for the evidence-based status dashboard and [DECISION_LOG.md](docs/DECISION_LOG.md) for unresolved choices.

## Next milestone

The first practical milestone is data and reference feasibility. Check official catalogues for phase-preserving products over the candidate cities, assess potential independent references, and estimate CPU, memory, and storage needs. Use that evidence to select one pilot and then freeze its area and observation period—or revise the proposed scope if no candidate is feasible. Do not begin with all three cities.

## Future scope

Cross-city transfer, optional vertical estimates, and NISAR analysis remain conditional on pilot evidence, suitable observations and geometry, and available resources. They are not guaranteed deliverables.
