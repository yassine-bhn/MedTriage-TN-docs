---
tags: [scrum, s5, proposal, clinical-ai-ml]
---

# S5 — Mobile app (React Native + Expo; not CAIML)

> **Proposal; nothing verified; nothing executed; no code; sprint not run.** Source `[[01-decisions]]` -> `[[datasets]]` -> `[[models]]` -> `[[med]]`; `[[med]]`; `[[AGENTS]]`; `[[QA DevOps Docs]]`; `[[scrums/SPRINT-MAP]]`; `[[features/FEATURES]]`. Capacity `unknown` (team size unknown; no invented velocity; `A#`). My `scrums/S*-scrum.md` is an additional `proposal` view; canonical reconstructed `docs/sprints/sprint-*.md`, `scrums/scrum-S*.md`, `_project/scrum-master/sprints/*`, `features/F-ML-*`; original `med.md` pack missing; nothing `verified`. No invented metrics/licences/clinical/legal; `TBD`/`needs-human`. Not a medical device; never diagnosis; no real patient data; `[[Clinical Safety Compliance]]`.

**Sprint goal** (source `med.md` §6; `[[01-decisions]]`; nothing verified): Patient+doctor app; scan; voice; **transcript confirm/edit**; `EMERGENCY`/SAMU; wording; doctor queue/validation; attribution; no PII; Mobile track; needs **S0-06**

**Weeks `src`:** 3. **Source `med.md` §6 P0/P1/P2 `src`:** 61/18/13 *(recorded, not committed; reconstructed subset not complete; no invented velocity/capacity; `unknown`).*

**Tracks** `[[scrums/SPRINT-MAP]]`. **Sprint-0 first.**

## Committed scope (clinical-ai-ml; `[proposal]`, NOT invented; full `[[tickets/TICKETS-clinical-ai-ml]]`)
- **transcript-confirm/edit handoff `NEEDS_CONFIRMATION`.**
- scan->`imaging` outputs; `NEEDS_REUPLOAD`+reason.
- `EMERGENCY`->**SAMU 190** UI.
- **no-diagnosis wording** `[[Clinical Safety Compliance]]`; attribution About; no PII.
- **`S5-11` doctor validation + `S5-08` scan + retrain handoff `[[Development]]`.** **CAIML not mobile.** `L1`/`L5` not CAIML. **`[[Development]]` mobile = Feature-Sliced Design (FSD) `[[01-decisions]]` §13 ADR-0007** (App/Pages/Widgets/Features/Entities/Shared; Processes deprecated; slices; ui/api/model/lib/config; import only strictly below; `@x`; public API; Steiger; adopt incrementally; backend unaffected) **+ TDD mandatory** `[[01-decisions]]` §13 (Jest/Vitest + React Native Testing Library; contract vs OpenAPI mock; safety non-regression). Not clinical-ai-ml.

## Shared / cross-department scope (not owned by clinical-ai-ml)
`[[Development]]` React Native+Expo SDK55 expo-audio; mock S0-06->real API; `[[Clinical AI - ML]]` outputs; `[[Clinical Safety Compliance]]`; `[[Big Data]]`. Mobile needs **S0-06**.

## Dependencies / interfaces
S0 (**S0-06** mock) + model outputs `S1/S2/S3/S4`; `[[01-decisions]]` §3. `S5` original missing `proposal`.

## Scope changes (visible events; nothing silent) `SC#` `_project/scrum-master`
At planning, record committed scope. Anything added/removed mid-sprint = `SC#` line (date, story, size, who asked, effect on goal). **No silent scope morph.** Scope/date/budget change -> `CH#` `_project/registers/changes.md`.

## Risks / impediments `IM#` / `R#` / `blocked` `needs-human`
`offline unspecified`; `TBD`; no PII; `SAMU`; wording; clinical; **not CAIML.**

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
Mobile not owned; honest.
