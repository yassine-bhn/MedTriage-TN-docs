---
tags: [scrum, s1, proposal, clinical-ai-ml]
---

# S1 — Imaging (Vision lane) + Grad-CAM

> **Proposal; nothing verified; nothing executed; no code; sprint not run.** Source `[[01-decisions]]` -> `[[datasets]]` -> `[[models]]` -> `[[med]]`; `[[med]]`; `[[AGENTS]]`; `[[QA DevOps Docs]]`; `[[scrums/SPRINT-MAP]]`; `[[features/FEATURES]]`. Capacity `unknown` (team size unknown; no invented velocity; `A#`). My `scrums/S*-scrum.md` is an additional `proposal` view; canonical reconstructed `docs/sprints/sprint-*.md`, `scrums/scrum-S*.md`, `_project/scrum-master/sprints/*`, `features/F-ML-*`; original `med.md` pack missing; nothing `verified`. No invented metrics/licences/clinical/legal; `TBD`/`needs-human`. Not a medical device; never diagnosis; no real patient data; `[[Clinical Safety Compliance]]`.

**Sprint goal** (source `med.md` §6; `[[01-decisions]]`; nothing verified): Lightweight retrainable `imaging` model + calibration + Grad-CAM; gatekeeper; ONNX; no real data; **target-agnostic `blocked`**

**Weeks `src`:** 2. **Source `med.md` §6 P0/P1/P2 `src`:** 37/19/8 *(recorded, not committed; reconstructed subset not complete; no invented velocity/capacity; `unknown`).*

**Tracks** `[[scrums/SPRINT-MAP]]`. **Sprint-0 first.**

## Committed scope (clinical-ai-ml; `[proposal]`, NOT invented; full `[[tickets/TICKETS-clinical-ai-ml]]`)
- FEAT-CAIML-V01 `imaging`; FEAT-CAIML-V02 gatekeeper + NEG-01..05; FEAT-CAIML-V03 Grad-CAM; FEAT-CAIML-V04 calibration; FEAT-CAIML-V05 ONNX; FEAT-CAIML-V09 leakage/dedup+frozen split+source-confound; FEAT-CAIML-V10 **dataset spike IMG-01/02/03 + ADR-0002 `blocked`**; FEAT-CAIML-V06 **S1-15 identifier check**; FEAT-CAIML-V07 **S4-19 OCR handoff prep**; limitation + wording. P0/P1/P2 per source. `P2` S1-16 bone stretch.

## Shared / cross-department scope (not owned by clinical-ai-ml)
`[[Development]]` consumes `imaging` output + `NEEDS_REUPLOAD` + rejected reason; `[[Big Data]]` dataset + `SYN`; `[[Clinical Safety Compliance]]` safety/wording/`SAMU`; `[[QA DevOps Docs]]`; med candidates `[[01-decisions]]` §6. **Fusion not CAIML.**

## Dependencies / interfaces
S0 done (`[[scrums/S0-scrum]]`); **`[[01-decisions]]` §4 `blocked`**; **`ADR-0002` not resolved**; `datasets` `TBD`; `models` `TBD`.

## Scope changes (visible events; nothing silent) `SC#` `_project/scrum-master`
At planning, record committed scope. Anything added/removed mid-sprint = `SC#` line (date, story, size, who asked, effect on goal). **No silent scope morph.** Scope/date/budget change -> `CH#` `_project/registers/changes.md`.

## Risks / impediments `IM#` / `R#` / `blocked` `needs-human`
**Imaging target CONFLICT `blocked` `needs-human`.** risk 5 phone-photo/source; risk 7 leakage; licence `blocked`; no real data; `NEG-05`; clinician.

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
**target-agnostic** authored; `needs-human`. `med.md` chest vs `[[datasets]]`/`[[models]]` brain-MRI vs `[[01-decisions]]` §4. **No training until human decision.**
