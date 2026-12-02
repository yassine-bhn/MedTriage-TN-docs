---
tags: [scrum, s6, proposal, clinical-ai-ml]
---

# S6 — Data-platform retraining + gated promotion (M3)

> **Proposal; nothing verified; nothing executed; no code; sprint not run.** Source `[[01-decisions]]` -> `[[datasets]]` -> `[[models]]` -> `[[med]]`; `[[med]]`; `[[AGENTS]]`; `[[QA DevOps Docs]]`; `[[scrums/SPRINT-MAP]]`; `[[features/FEATURES]]`. Capacity `unknown` (team size unknown; no invented velocity; `A#`). My `scrums/S*-scrum.md` is an additional `proposal` view; canonical reconstructed `docs/sprints/sprint-*.md`, `scrums/scrum-S*.md`, `_project/scrum-master/sprints/*`, `features/F-ML-*`; original `med.md` pack missing; nothing `verified`. No invented metrics/licences/clinical/legal; `TBD`/`needs-human`. Not a medical device; never diagnosis; no real patient data; `[[Clinical Safety Compliance]]`.

**Sprint goal** (source `med.md` §6; `[[01-decisions]]`; nothing verified): Kafka->HDFS/HBase->Spark retrain->register->**Sprint-6 gated promotion**; no regression under-triage + red-flag recall; reproducible; first owner; G3; **one full retraining cycle**

**Weeks `src`:** 3. **Source `med.md` §6 P0/P1/P2 `src`:** 57/16/10 *(recorded, not committed; reconstructed subset not complete; no invented velocity/capacity; `unknown`).*

**Tracks** `[[scrums/SPRINT-MAP]]`. **Sprint-0 first.**

## Committed scope (clinical-ai-ml; `[proposal]`, NOT invented; full `[[tickets/TICKETS-clinical-ai-ml]]`)
- FEAT-CAIML-R01 retraining contribution `VALIDATED`+doctor->dataset (pseudonymous; no PII; no real data; handoff `[[Big Data]]`).
- FEAT-CAIML-R02 **gated promotion** no-regression under-triage+red-flag recall; metrics+CI; calibration; safety; reproducible; **first promotion owner; `ADR-0005`; G3**; **only Sprint 6**.
- FEAT-CAIML-R03 **one complete retraining cycle incl. gate `[[models]]` §6**. R04 reproducible artifacts.
- **S6-09 retraining; S6-11 gate; S6-14 data cleaning; `S6-19` learned triage router**; promotion log; `SYN-02`; public->HF prep; **N08/R05 learned router safety non-regression**; model card update. P0/P1/P2 per source.

## Shared / cross-department scope (not owned by clinical-ai-ml)
`[[Big Data]]` Kafka/outbox/Spark/HDFS/HBase/retraining dataset/`model_versions` registry/**gate mechanics**/`SYN-02`; `[[QA DevOps Docs]]` steward/CI; `[[Clinical Safety Compliance]]` safety non-regression/`reviewed_by`/first-promotion sign-off; `[[Development]]`. **CAIML chooses model/metrics; data+gate `[[Big Data]]`.**

## Dependencies / interfaces
S0-S5 done; `ADR-0005` `DEFAULT`; **`ADR-0002` `blocked`**; `SYN-01/02`; `KB-01`; no real data; **nothing `verified`.**

## Scope changes (visible events; nothing silent) `SC#` `_project/scrum-master`
At planning, record committed scope. Anything added/removed mid-sprint = `SC#` line (date, story, size, who asked, effect on goal). **No silent scope morph.** Scope/date/budget change -> `CH#` `_project/registers/changes.md`.

## Risks / impediments `IM#` / `R#` / `blocked` `needs-human`
**Promotion ONLY Sprint 6 `[[01-decisions]]` §8.** first promotion **`needs-human` owner**; G3; no-regression; licence; `L4` not CAIML; risk 4 `lite` `[[Big Data]]`.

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
**no promotion before S6**; `ADR-0005`; honest.
