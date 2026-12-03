# Contributing to Dhara-Drishti

| Field | Value |
|---|---|
| Document ID | DD-CONTRIB |
| Project | Dhara-Drishti |
| Version | 1.0 |
| Status | Draft / Proposed |
| Purpose | Lightweight engineering and research collaboration guide |
| Last updated | 2026-12-04 |

## 1. Introduction

This workspace currently contains project documentation only; there is no implemented processing pipeline or selected software stack. This guide sets a practical process for future work without pretending that Git hosting, CI, or application code is already in place. Proposed workstreams, task boundaries, and dependencies are defined in [TEAM_AND_TASKS.md](docs/TEAM_AND_TASKS.md); no individual ownership is assigned.

Before proposing technical work, read the [project definition](docs/DOC01_PROJECT_DEFINITION.md), [architecture](docs/DOC02_SYSTEM_ARCHITECTURE.md), [module specification](docs/DOC03_MODULE_BREAKDOWN.md), [implementation plan](docs/DOC04_IMPLEMENTATION_PLAN.md), [evaluation protocol](docs/EVALUATION_PROTOCOL.md), [status dashboard](docs/PROJECT_STATUS.md), and [decision log](docs/DECISION_LOG.md). Follow the factual-integrity rules in [AGENTS.md](AGENTS.md).

## 2. Contribution principles

- Keep the initial scope to a single-city, fixed-area pilot.
- Keep baseline-first measurement as the research sequence.
- Treat all datasets, tools, thresholds, and experimental outcomes as unverified until documented evidence exists.
- Keep LOS separate from vertical displacement.
- Pair every cost claim with its quality, coverage, and uncertainty/reliability consequences.
- Prefer a reproducible, CPU-first solution appropriate to ordinary student hardware.
- Keep change sets focused; update related documents together when a decision changes.
- Use the proposed workstreams and dependencies in [TEAM_AND_TASKS.md](docs/TEAM_AND_TASKS.md). Keep all individual, module, task, and reviewer ownership **TBD** until explicitly assigned.

## 3. Repository setup expectations

No language runtime, dependency manager, test command, preview server, or CI workflow is selected. Do not install or add a stack just to edit Markdown. For documentation-only changes, preview the changed files in a Markdown renderer if available and validate relative links and Mermaid syntax with an agreed validator when one is introduced.

When implementation begins, document the approved setup command, supported operating systems, environment variables, data paths, and CPU-first execution path in the README and agent guide. Do not add a cloud service or GPU requirement as a prerequisite.

## 4. Branching and commits

If Git branching is enabled for the project, use short-lived branches from the team's agreed integration branch. Proposed naming examples:

```text
feature/data-ingestion
feature/baseline-processing
experiment/coherence-masking
docs/update-architecture
fix/metadata-validation
```

Use a readable commit subject with a conventional type:

```text
docs: define pilot evaluation protocol
feat: record per-stage processing metrics
test: cover invalid acquisition metadata
fix: preserve LOS geometry in output manifest
```

Do not commit raw satellite data, large intermediate rasters, credentials, private reference data, or unreviewed result products. Add only small, redistributable fixtures with source, license, and purpose documented.

## 5. Pull-request process

The repository's Git host and branch protection are **TBD**. If pull requests are used, keep one coherent change per PR. A PR should state:

1. The requirement, decision, or task ID it addresses.
2. The files and interfaces affected.
3. Whether the content is confirmed, proposed, or still to verify.
4. Tests, link checks, or reproducibility checks run; include exact command and outcome.
5. Any changed data contract, experiment setting, or decision-log entry.
6. Risks, limitations, and follow-up work.

### Lightweight PR template

```markdown
## Purpose
<!-- Requirement/task ID and short reason -->

## Changes
<!-- What changed and which documents/modules are affected -->

## Evidence and validation
- [ ] Tests or checks run (include commands and results)
- [ ] No unverified data/result/threshold is presented as fact
- [ ] Cost claims include quality, coverage, and uncertainty changes

## Decisions and risks
<!-- Decision-log links, open questions, or known limitations -->
```

## 6. Review expectations

Use a reviewer who did not author the changed section when practical. The review should verify:

- The change matches the project scope and does not promote a candidate city/tool into a confirmed choice.
- References support the specific factual claim and are primary sources where possible.
- The status of every technical decision is visible.
- LOS geometry, units, sign convention, CRS, temporal period, and provenance are not lost or conflated.
- Baseline comparison is not mislabeled as independent validation.
- Experiment cost, quality, coverage, uncertainty, inputs, and failures are reported together.
- Internal links, diagram labels, and cross-document terminology agree.
- Proposed commands/interfaces are clearly marked proposed and are not represented as working features.

## 7. Testing before merging

For documentation-only changes: inspect the rendered Markdown, verify relative links, and review Mermaid diagrams for syntax and semantic consistency. There is no current test suite or lint command; do not claim a linter passed unless it exists and was run.

For future code changes, add focused unit/integration tests based on the contracts in [DOC03_MODULE_BREAKDOWN.md](docs/DOC03_MODULE_BREAKDOWN.md). Run tests on CPU-first hardware where possible. Record skipped GPU/data-dependent tests and why they were skipped; a skip is not a pass.

## 8. Documentation updates

Update the connected specification when a change affects scope, architecture, modules, data, acceptance criteria, phase status, or a decision. A scope or technology change may require updates to the project definition, architecture, module plan, implementation plan, data research, evaluation protocol, status, and decision log. Keep [README.md](README.md) navigational and summary-level rather than duplicating every technical contract.

Use metadata tables on specification documents. Use `CONFIRMED`, `PROPOSED`, `TBD`, `TO VERIFY`, `IMPLEMENTED`, and `OPEN` consistently. Use actual dates only; do not invent deadlines or approval dates.

## 9. Experiment tracking

Before an optimization run, freeze the study configuration and evaluation gate. Use a unique experiment ID and record:

- Baseline ID and the exact changed parameter(s).
- Data identifiers, acquisition geometry, fixed AOI, observation period, and input provenance.
- Processing configuration, software versions, hardware and operating conditions.
- Stage and end-to-end runtime; available CPU, RAM, storage, and external compute costs.
- Baseline agreement, independent-reference result if suitable, valid coverage, and uncertainty/reliability.
- Failed runs, exclusions, deviations, and limitations.
- The gate decision and whether the experiment is reproducible.

Never fill result templates with illustrative values. Use a clearly labelled synthetic fixture only for software testing, not as evidence about a city.

## 10. Data, configuration, and dependencies

Keep source observations read-only and outside version control unless a specific small fixture is verified as redistributable. Keep raw, intermediate, and final products separate. Include checksums or source manifests when practical.

Keep access tokens and credentials in a local secret store or environment, not in Markdown, code, notebooks, commit history, or examples. Document the access method without exposing secrets.

Do not add dependencies until the technology decision is recorded. Compare license, supported inputs, CPU/memory requirements, reproducibility, maintenance, and fit to the selected workflow. Any cloud dependency must have a measured justification and documented budget implications.

## 11. Bug reports and technical proposals

A useful bug report includes the affected file/module or run ID, exact inputs/configuration (without private data), expected and observed behavior, full error message, environment, and minimal reproducible evidence.

A technical proposal should include the requirement it serves, alternatives considered, evidence/source links, resource and quality trade-offs, dependencies, failure modes, and reversibility. Record consequential decisions in [DECISION_LOG.md](docs/DECISION_LOG.md) before downstream documents treat them as settled.

## 12. Collaboration and conflict resolution

The confirmed team members are Yash Mishra, Sohan, Saksham, and Shivani. Their responsibilities, workstream assignments, module owners, task owners, and reviewers are **TBD**. The task catalogue in [TEAM_AND_TASKS.md](docs/TEAM_AND_TASKS.md) maps deliverables and dependencies to proposed workstreams, not to people.

Meeting cadence and integration owner are not set. A proposed lightweight check-in can review: completed evidence, next dependency, blocker, decision needed, and status-document updates. Resolve technical disagreements by returning to the requirement and evidence; if evidence is not yet available, record the alternatives and keep the decision open rather than silently choosing a side.
