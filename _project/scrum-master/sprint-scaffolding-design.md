# Sprint scaffolding design — proposal, not sprint completion

updated: 2026-11-29
status: proposal
evidence_status: nothing verified

## Understanding summary

- Add a documentation-only sprint/task scaffold; do not implement product behavior or activate, close, or verify sprints.
- Preserve existing artifacts, source precedence, history, IDs, statuses, and `proposal`; `01-decisions.md` wins; `vision/` is unchanged.
- Use one folder per sprint and one folder per explicitly existing task; unknowns remain `unknown`, `TBD`, `blocked`, or `needs-human`.
- Cover five confirmed scopes; create no new sub-departments or duplicate project-wide feature inventory.
- No real patient data, PII, secrets, raw audio, or patient images; no invented capacity, velocity, dates, owners, licences, metrics, clinical, legal, or production claims.
- No active sprint, live tracker, completed retro, clinical/legal sign-off, or verified clinical/production claim currently exists.

## Scope

Apply additively to:

- `departments/product/feat-departement-big-data/`
- `departments/product/feat-departement-clinical-ai-ml/`
- `departments/product/feat-departement-clinical-safety-compilance/`
- `departments/product/feat-departement-development/`
- `departments/product/feat-departement-qa-devops-docs/`

Exclude `departments/product/feat-departement-product/`, all other top-level departments, `_project/`, `docs/`, `vision/`, and source `features/`/`tickets/` registers. The user’s `feat-department-product` spelling is not created; the existing `feat-departement-product` is excluded.

## Assumptions

- “Do the work” accepts this final documentation-only design; it does not accept sprint closure or clinical/production completion.
- Existing S0–S7 IDs, feature/task IDs, scrums, canonical project sprints, feature documents, tickets, retros, and register links remain canonical and are not moved or rewritten.
- “Every task” means every task explicitly present in current sources; missing committed scope is surfaced, not fabricated.
- Performance, scale, availability, reliability targets, maintenance owners, tracker, capacity, dates, licences, and evidence remain unknown where not recorded.
- `track` metadata distinguishes backend/mobile/ML/data/safety/QA work without physical duplicate sub-departments.
- No parallel worker edits another worker’s scope; no worker commits, pushes, opens a PR, or modifies clinical content.

## Rejected alternatives

1. **Additive `scrums/` + Option 1 — accepted.** No new project-level truth or restructuring.
2. **Requested `features/<sub-department>/...` mirror — rejected.** Would duplicate existing `scrums`, invent sub-tracks, and create empty structures.
3. **Central generated structure in `_project` — rejected.** Requires synchronization tooling and risks a second source of truth.
4. **Copy every feature into every department — rejected.** Features have one owner; shared work is a handoff, not duplicate ownership.
5. **Invent acceptance criteria, tasks, estimates, or progress — rejected.** `TBD`, `unknown`, `proposal`, `blocked`, and `needs-human` are required.

## Final layout

```text
feat-departement-<name>/scrums/
├── README.md                         # existing, untouched; generated pointer added only if absent
├── sprint-S0-<source-slug-or-S0>/
│   ├── sprint.md
│   ├── progress.md
│   ├── README.md
│   └── tasks/
│       └── <existing-task-id>/
│           ├── feature.md
│           ├── acceptance-criteria.md
│           ├── constraints.md
│           ├── task.yaml
│           └── progress.md
├── sprint-S1-<...>/
└── … sprint-S7-<...>/
```

Sprints S0–S7 are retained; slugs come from source headings or default to `sprint-SN`. Original `scrum-S*.md`, `S*-scrum.md`, `sprint-*`, `docs/sprints`, `_project/scrum-master`, `features/`, `tickets/`, and `retrospectives/` remain in place. A no-task sprint uses `tasks/_no-committed-scope/`, clearly not a real ticket. Existing task content is referenced and, where generated, mirrored non-authoritatively with `canonical_source`; generated specs never override source.

## Task contract

`feature.md`: title, source-owned scope, canonical source, summary, track, sprint slice, interfaces, and evidence gaps.

`acceptance-criteria.md`: explicit source criteria if present; otherwise `TBD`; global DoR/DoD and required tests; never claim satisfaction. Preserve clinical safety, no-PII, no-real-patient-data, reproducibility, licence, CI, review, docs, `reviewed_by`, and safety non-regression requirements.

`constraints.md`: `01-decisions.md` and `AGENTS.md`, no diagnosis, doctor in loop, `EMERGENCY→SAMU 190`, `DOCTOR_REVIEW→VALIDATED`, rules-before-models, deterministic red flags, no prescriptions/dosages v1, no real patient data, no PII/secrets, no raw audio/patient images, no hard-coded model, adapter+registry, licence+attribution, Tunisian law/INPDP `needs-human`, not legal advice, proposal vs verified, `DEFAULT` veto.

`task.yaml`: `id`, `department`, `sprint`, `track`, `canonical_source`, `scrum_status`, `evidence_status`, `committed`, `owner`, `estimate`, `dependencies`, `acceptance_status`, `blocked`, `needs_human`, `capacity`, `provenance`. Defaults `planning`, `proposal`, `unknown`, `TBD`, `not-verified`; no invented values.

`progress.md`: append-only pulse/evidence log; no generated claims. Progress is `unknown`, not zero, until sourced. Record source/date, task state, blockers, scope changes `SC#`, impediments `IM#`, review, and close evidence. Sprint `progress.md` is a roll-up only after real events.

## Scrum strategy for Big Data and Clinical AI/ML

One task is the atomic unit. Preserve `unknown` rather than converting missing evidence into `0`. Canonical per-task `task.yaml` + append-only `progress.md` provide current state and history; sprint roll-ups and any live tracker are derived, never independent truth. No tracker is connected here.

Statuses are separate dimensions:

- `scrum_status`: `uncommitted`, `planning`, `ready`, `active`, `blocked`, `in-review`, `closed`; `closed` requires immutable close snapshot and human acceptance.
- `evidence_status`: `proposal`, `unknown`, `unverified`, `blocked`, `needs-human`, `verified`; `verified` only with evidence and appropriate human review, never inferred.
- Big Data pipeline status and model status are separate: e.g. synthetic `lite` tested ≠ production verified ≠ model promoted.
- `reviewed_by`: `pending` until clinician signs; no agent self-approval.

Plays remain **adopt → plan-sprint → daily pulse → close-sprint → retro**. Plan needs sourced goal, explicit committed scope, dependencies, readiness, capacity basis, and no silent scope. Pulse diffs scope, records `SC#`, `IM#`, `R#`, blocked state, evidence, and realistic close. Close records actual accepted work and carry-over, then retro audits prior `PI#`, keeps/drops with reasons, and produces at most 2–3 owned improvements. Sprint snapshots are immutable; corrections are dated addenda. Scope/date/budget changes use `CH#`; provenance uses `EV#`, `A#`, `(user,date)`. No velocity or burndown is invented; `unknown` is valid.

### Big Data progress

Track per task and sprint: source/schema/event-contract changes; no silent drop and DLQ; pseudonymous data; no PII; provenance and licence; data version; leakage/dedup/frozen patient-source-cluster split; reproducible pipeline command/env/seed/config; schema and privacy tests; streaming/batch parity; consumer lag/errors where actually measured; retraining evidence; synthetic vs real separation; and production status. Existing `EV-BD-*` evidence is synthetic `lite`, not production or clinical verification. HBase/Spark-vs-lite, production smoke, schemas, licence, first promotion owner, and clinical review remain `needs-human`. Outbox, atomic consumers, schema compatibility, no silent drop, reproducibility, no regression, and audit remain requirements rather than unmeasured metrics.

Big Data S6 requires one reproducible retraining cycle and Sprint-6-only promotion under ADR-0005. No promotion occurs in other sprints. Gate outputs require safety non-regression: **no regression in under-triage rate or red-flag recall**, calibration, metrics+95% CI where applicable, no `TBD`/`DEFAULT` veto, human first-promotion owner, and promotion log. **G3** requires at least one promoted and one rejected candidate; currently neither is claimed. Rejected candidates remain recorded. Model promotion is not sprint closure and is not clinical verification.

### Clinical AI/ML progress

Track per model slot and task: replaceable adapter+registry active version; registered-before-adapter; no hard-coded model; fixed `imaging`; other slots `TBD` until **G0**; candidate→registered→champion→retired/rejected separately from scrum; dataset/model cards; licence+attribution; no real data; no PII; no leakage; no secrets; reproducible data/config/seed/command/environment; artifact hashes where actually produced; no invented metrics. `ADR-0002` imaging target/dataset/split is `blocked`/`needs-human`; no training is implied. `ADR-0004` and `ADR-0005` require clinician `needs-human`; `reviewed_by` pending is not signed.

Clinical quality, where an actual approved evaluation exists, reports appropriate metrics+95% CI, calibration, baseline comparison, under-triage rate, red-flag recall, no regression, safety scenarios, and limitations. Engineering progress alone is not clinical validity. Tunisian ASR work remains `TBD`; volunteer voice is local-only/eval-only/never uploaded/trained/shared; transcript confirmation and text fallback remain requirements. No diagnosis, no prescriptions/dosages v1, always urgency + emergency **SAMU 190**, `EMERGENCY→SAMU 190`, `DOCTOR_REVIEW→VALIDATED`, doctor always in loop, rules-before-models, deterministic clinician-reviewed red flags with no ML override, and no silent clinical verification. Clinical/legal/model/licence/sign-off decisions remain human. **G0**, **G2**, **G3**, **SAMU 190**, **KB-01**, `SYN-01/02`, `ASR-LOCAL-01`, `NEG-05`, first promotion owner, and `ADR-0002` require their recorded human gates.

Clinical AI/ML scaffolding and Big Data scaffolding are separate but linked: Clinical AI/ML supplies model outputs, confidence, version, safety signals, cards, evaluation, and promotion requirements; Big Data supplies event/data reproducibility and gate mechanics; Development owns deterministic fusion (ADR-0004); Clinical Safety owns clinical sign-off/wording/SAMU/legal `needs-human`; QA/DevOps owns global verification. No generated task invents ownership.

## Progress tracking and validation

Progress is event-based, not inferred from files, code, tests, or generated scaffolding. Record source, date, actor, change, evidence, and verification scope. Keep goal-critical `★` work visible; separate committed vs added scope; report committed/done/remaining/carry-over only from real source data; mark missing numbers `unknown`. Counts generated by this scaffold are structural, not delivery metrics. “Generated” is not “ready”; “tested” is not “clinical verified”; “promoted” is not “sprint closed”; “closed” is not “verified clinical safety.”

Final validation checks five scopes; eight S0–S7 dirs each; required sprint/task files; parseable metadata; no missing required safety fields; no `status: closed`/`scrum_status: closed` generated by scaffolding; no `verified` generated; source-preservation hashes; excluded product scope untouched; no PII/secrets introduced. Structural validation is not clinical, legal, production, CI, reproducibility, safety, or sprint-completion verification.

## Decision log

- Accepted Option 1 and the confirmed five-scope set; excluded `feat-departement-product`.
- Rejected duplicate physical sub-tracks and central generated truth.
- Retained S0–S7, no new scope, no original rewrite.
- Separated scrum state from evidence and model-promotion state.
- Missing tasks and acceptance criteria remain uncommitted/`TBD`, not filled artificially.
- Added Big Data and Clinical AI/ML progress rules without claiming results.
- Required independent read-only audit and machine validation before reporting scaffolding complete.
- Kept `proposal`, `nothing verified`, `needs-human`, no diagnosis, no clinical/legal/licence invention, no real patient data, and no commit.

## Risks

No tracker; missing original sprints/tickets; inconsistent existing statuses (not silently resolved); `01-decisions` precedence; no committed capacity/dates; `ADR-0002` blocked; no clinician/legal/licence approval; no production smoke; no verified model/dataset; no G0/G2/G3; no first promotion owner; safety cannot be machine-certified; generated duplicates can drift; human review remains mandatory. `blocked`, `TBD`, `unknown`, and `needs-human` remain honest blockers.
