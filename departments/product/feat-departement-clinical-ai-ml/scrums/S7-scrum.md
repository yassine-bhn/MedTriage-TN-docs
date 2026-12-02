---
tags: [scrum, s7, proposal, clinical-ai-ml]
---

# S7 — Integration, QA, docs, release, demo (M4)

> **Proposal; nothing verified; nothing executed; no code; sprint not run.** Source `[[01-decisions]]` -> `[[datasets]]` -> `[[models]]` -> `[[med]]`; `[[med]]`; `[[AGENTS]]`; `[[QA DevOps Docs]]`; `[[scrums/SPRINT-MAP]]`; `[[features/FEATURES]]`. Capacity `unknown` (team size unknown; no invented velocity; `A#`). My `scrums/S*-scrum.md` is an additional `proposal` view; canonical reconstructed `docs/sprints/sprint-*.md`, `scrums/scrum-S*.md`, `_project/scrum-master/sprints/*`, `features/F-ML-*`; original `med.md` pack missing; nothing `verified`. No invented metrics/licences/clinical/legal; `TBD`/`needs-human`. Not a medical device; never diagnosis; no real patient data; `[[Clinical Safety Compliance]]`.

**Sprint goal** (source `med.md` §6; `[[01-decisions]]`; nothing verified): Integration; QA; docs; prototype release; **synthetic demo**; model/dataset cards; HF/GitHub/Word; attribution; safety; **not medical device; no clinical deployment**

**Weeks `src`:** 2. **Source `med.md` §6 P0/P1/P2 `src`:** 38/11/3 *(recorded, not committed; reconstructed subset not complete; no invented velocity/capacity; `unknown`).*

**Tracks** `[[scrums/SPRINT-MAP]]`. **Sprint-0 first.**

## Committed scope (clinical-ai-ml; `[proposal]`, NOT invented; full `[[tickets/TICKETS-clinical-ai-ml]]`)
- FEAT-CAIML-04 **model cards** + reproducibility + `[[models]]` registered; **public->HF `S7-08`**; **attribution reuse** `DATASETS §9` + cards + app About + Word; safety no-regression; `reviewed_by`.
- **S7-07 GitHub; S7-09 Word dataset+subject; S7-10 demo**; synthetic/public; no real data; nothing invented. **CAIML not sole owner.** `[[release/RELEASE-CHECKLIST]]`.

## Shared / cross-department scope (not owned by clinical-ai-ml)
`[[QA DevOps Docs]]` QA/release/Word/steward/no-PII; `[[Development]]`; `[[Clinical Safety Compliance]]` sign-off (`needs-human`; not legal); `[[Big Data]]`; `[[Product]]`. `docs/` `ADR` OpenAPI current.

## Dependencies / interfaces
S0-S6 done; promotion `ADR-0005` (S6); `SYN`; demo data synthetic; `nothing verified`.

## Scope changes (visible events; nothing silent) `SC#` `_project/scrum-master`
At planning, record committed scope. Anything added/removed mid-sprint = `SC#` line (date, story, size, who asked, effect on goal). **No silent scope morph.** Scope/date/budget change -> `CH#` `_project/registers/changes.md`.

## Risks / impediments `IM#` / `R#` / `blocked` `needs-human`
clinical/legal/owner `needs-human`; licence; no clinical deployment; not medical device; no real patient data; `SAMU`; wording; nothing invented.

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
**not released here; proposal checklist.** honest `[[release/RELEASE-NOTES]]`.
