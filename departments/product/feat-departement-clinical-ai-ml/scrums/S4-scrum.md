---
tags: [scrum, s4, proposal, clinical-ai-ml]
---

# S4 — Backend orchestrator + fusion + doctor review (Django; not Flask)

> **Proposal; nothing verified; nothing executed; no code; sprint not run.** Source `[[01-decisions]]` -> `[[datasets]]` -> `[[models]]` -> `[[med]]`; `[[med]]`; `[[AGENTS]]`; `[[QA DevOps Docs]]`; `[[scrums/SPRINT-MAP]]`; `[[features/FEATURES]]`. Capacity `unknown` (team size unknown; no invented velocity; `A#`). My `scrums/S*-scrum.md` is an additional `proposal` view; canonical reconstructed `docs/sprints/sprint-*.md`, `scrums/scrum-S*.md`, `_project/scrum-master/sprints/*`, `features/F-ML-*`; original `med.md` pack missing; nothing `verified`. No invented metrics/licences/clinical/legal; `TBD`/`needs-human`. Not a medical device; never diagnosis; no real patient data; `[[Clinical Safety Compliance]]`.

**Sprint goal** (source `med.md` §6; `[[01-decisions]]`; nothing verified): **Django 5.x+DRF** `[[01-decisions]]` §2 ADR-0001 (not Flask); DBs; async; ordered; **deterministic fusion**; `DOCTOR_REVIEW->VALIDATED`; audit; S4-02/11/12/14/19; `SAMU 190`. Clinical-ai-ml = **fusion contract + rules + outputs**, not backend.

**Weeks `src`:** 3. **Source `med.md` §6 P0/P1/P2 `src`:** 62/14/10 *(recorded, not committed; reconstructed subset not complete; no invented velocity/capacity; `unknown`).*

**Tracks** `[[scrums/SPRINT-MAP]]`. **Sprint-0 first.**

## Committed scope (clinical-ai-ml; `[proposal]`, NOT invented; full `[[tickets/TICKETS-clinical-ai-ml]]`)
- FEAT-CAIML-05 **clinical output contract + deterministic fusion handoff `ADR-0004`; no model; no card; red-flag override; emergency; partial results.**
- FEAT-CAIML-N03 **S4-14 triage router rules->learned** (CAIML side; rules first; no ML red-flag; clinical content `[[Clinical Safety Compliance]]`).
- FEAT-CAIML-V07 **S4-19 OCR handoff** (no PII; human verify; no prescriptions/dosages; not owned).
- Provide per-slot outputs + confidence + version + safety; safety non-regression. **CAIML not `[[Development]]`.**

## Shared / cross-department scope (not owned by clinical-ai-ml)
`[[Development]]` **Django+DRF+JWT+Celery+Redis+PostgreSQL; service; OpenAPI+mock; state machine; fusion `ADR-0004`; `model_versions`; adapters; doctor review `S4-12`; `S4-02/11`; `EMERGENCY->SAMU 190`; audit; `S4-19`.** `[[Big Data]]` outbox->Kafka. `[[Clinical Safety Compliance]]`. `[[QA DevOps Docs]]`.

## Dependencies / interfaces
S0/S1/S2/S3 done; **`ADR-0004` proposal; clinician `needs-human`; `ADR-0005`**; frozen contract S0-06; slot names G0.

## Scope changes (visible events; nothing silent) `SC#` `_project/scrum-master`
At planning, record committed scope. Anything added/removed mid-sprint = `SC#` line (date, story, size, who asked, effect on goal). **No silent scope morph.** Scope/date/budget change -> `CH#` `_project/registers/changes.md`.

## Risks / impediments `IM#` / `R#` / `blocked` `needs-human`
`ADR-0004` clinician; `SAMU`; wording; `ADR-0005` owner; `TBD`; nothing verified. **Django `decided`.** Flask source not edited; sprint-4 original missing; reconstructed `proposal`.

## Definition of Ready (`[[QA DevOps Docs]]`; `med.md` §8)
clear description; testable `Done when`; dependencies resolved or mocked; **estimate <=8 SP**; **data/licence known**; no PII; `reviewed_by`/clinical/legal/owner `needs-human` resolved.

## Definition of Done (global `[[QA DevOps Docs]]`; `med.md` §8; **proposal checklist, not evidence**)
- [ ] Acceptance met + demonstrated in sprint review.
- [ ] **TDD tests mandatory** `[[01-decisions]]` §13/§14 + `[[AGENTS]]` + ADR-0007/0008: red->green->refactor; test first; watch it fail; tests added + green CI + >=1 review; **contract tests vs frozen OpenAPI mock**; coverage gate; no skipped; safety non-regression.
- [ ] Docs (`docs/`, README, ADR, OpenAPI) + Word current.
- [ ] **No secrets/PII/raw audio/patient images**; no real patient data.
- [ ] **ML only:** metrics + **95% CI**; calibration; **under-triage + red-flag recall no-regression**; config+seed+command; model/dataset card; reproducible; fits one free-GPU session; public/synthetic; licence+attribution; `blocked` if unclear; **nothing `verified`**.
- [ ] **`[[Clinical Safety Compliance]]` wording/safety non-regression** + tested.
- [ ] **CQRS `[[Development]]` `[[01-decisions]]` §14 ADR-0008 / FSD `[[01-decisions]]` §13 ADR-0007** as applicable (`[[Development]]`, not clinical-ai-ml).

## Sprint review + retrospective `PI#` (honest; `retrospectives/`, `_project/scrum-master/retros.md`)
**No sprint run -> no invented results/velocity.** On close (scrum-master close-sprint): immutable snapshot; **PI# audit first**; `IM#`/`SC#`/`R#`; `_project/registers/*`. `[[retrospectives/RETROSPECTIVE-TEMPLATE]]`.

## Notes
**not CAIML backend; honest boundary.** no diagnosis; no hard-coded model. **`[[Development]]` backend = CQRS `[[01-decisions]]` §14 ADR-0008 + Django ADR-0001 + deterministic fusion `ADR-0004`; commands->handlers (domain+validation; Celery/outbox->Kafka); queries read-only DTO; separate read/write; eventual; Transactional Outbox + idempotent; where asymmetry/collaboration not simple CRUD. TDD mandatory `[[01-decisions]]` §14.** (clinical-ai-ml provides outputs + safety; not implementing.)
