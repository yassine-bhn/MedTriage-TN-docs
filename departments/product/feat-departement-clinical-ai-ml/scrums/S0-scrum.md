---
tags: [scrum, s0, proposal, clinical-ai-ml]
---

# S0 — Foundations / contracts / compliance (M0)

> **Proposal; nothing verified; nothing executed; no code; sprint not run.** Source `[[01-decisions]]` -> `[[datasets]]` -> `[[models]]` -> `[[med]]`; `[[med]]`; `[[AGENTS]]`; `[[QA DevOps Docs]]`; `[[scrums/SPRINT-MAP]]`; `[[features/FEATURES]]`. Capacity `unknown` (team size unknown; no invented velocity; `A#`). My `scrums/S*-scrum.md` is an additional `proposal` view; canonical reconstructed `docs/sprints/sprint-*.md`, `scrums/scrum-S*.md`, `_project/scrum-master/sprints/*`, `features/F-ML-*`; original `med.md` pack missing; nothing `verified`. No invented metrics/licences/clinical/legal; `TBD`/`needs-human`. Not a medical device; never diagnosis; no real patient data; `[[Clinical Safety Compliance]]`.

**Sprint goal** (source `med.md` §6; `[[01-decisions]]`; nothing verified): Repo, CI, frozen contracts, compliance, no real data, secrets hygiene; **Sprint-0 first**

**Weeks `src`:** 1. **Source `med.md` §6 P0/P1/P2 `src`:** 23/6/0 *(recorded, not committed; reconstructed subset not complete; no invented velocity/capacity; `unknown`).*

**Tracks** `[[scrums/SPRINT-MAP]]`. **Sprint-0 first.**

## Committed scope (clinical-ai-ml; `[proposal]`, NOT invented; full `[[tickets/TICKETS-clinical-ai-ml]]`)
- FEAT-CAIML-00 model registry + **adapter** slots; register before adapter; `imaging` fixed; others `TBD` until **G0**; nothing hard-coded.
- FEAT-CAIML-01 reproducibility + provenance + **licence S0-11**; no PII/secrets; no real patient data; DICOM de-id.
- FEAT-CAIML-02 safety-metrics + calibration framework; metrics+95%CI; under-triage + red-flag recall; no-regression.
- FEAT-CAIML-03 **no-diagnosis wording** + doctor-in-loop; rules before models; `EMERGENCY`->**SAMU 190**; `DOCTOR_REVIEW->VALIDATED`.
- FEAT-CAIML-04 model-card + gated-promotion scaffold; **promotion only Sprint 6**.
- **G0** slot names frozen + contract. **clinician S0-09 `needs-human` ~2h/sprint.**

## Shared / cross-department scope (not owned by clinical-ai-ml)
`[[Development]]` OpenAPI frozen contract + mock **S0-06** + event schema + model adapter contract; `[[QA DevOps Docs]]` CI + **register steward `DATASETS`/`MODELS`** + global DoD + no-PII; `[[Clinical Safety Compliance]]` clinician + **SAMU 190 confirm** + wording + `reviewed_by` + **red-flag content** + `ADR-0004` + `ADR-0005` + legal; `[[Big Data]]` event schema + no-PII + `SYN-02`. **ADR-0001 Django `decided`.**

## Dependencies / interfaces
**Sprint-0** + `[[01-decisions]]`. **`ADR-0002` `blocked`** (imaging `needs-human`; not blocking S0 start; blocks training). `ADR-0004/0005` proposal. **No code exists; contract design not built.**

## Scope changes (visible events; nothing silent) `SC#` `_project/scrum-master`
At planning, record committed scope. Anything added/removed mid-sprint = `SC#` line (date, story, size, who asked, effect on goal). **No silent scope morph.** Scope/date/budget change -> `CH#` `_project/registers/changes.md`.

## Risks / impediments `IM#` / `R#` / `blocked` `needs-human`
Tunisian law 2004-63 + INPDP `needs-human`; not legal advice; licence `TBD`; `SAMU 190` confirm; clinician availability; `01-decisions` veto `DEFAULT`; no real patient data; `reviewed_by pending`.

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
**Django correction `[[01-decisions]]` §2 ADR-0001; not Flask.** Mobile needs **S0-06**. `CI details TBD` `[[QA DevOps Docs]]`. `_project/` registers append-only; provenance `EV#`/`A#`.
