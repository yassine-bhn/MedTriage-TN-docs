---
tags: [scrum, s3, proposal, clinical-ai-ml]
---

# S3 — Triage NLU (text -> symptoms -> red flags -> specialty -> conditions)

> **Proposal; nothing verified; nothing executed; no code; sprint not run.** Source `[[01-decisions]]` -> `[[datasets]]` -> `[[models]]` -> `[[med]]`; `[[med]]`; `[[AGENTS]]`; `[[QA DevOps Docs]]`; `[[scrums/SPRINT-MAP]]`; `[[features/FEATURES]]`. Capacity `unknown` (team size unknown; no invented velocity; `A#`). My `scrums/S*-scrum.md` is an additional `proposal` view; canonical reconstructed `docs/sprints/sprint-*.md`, `scrums/scrum-S*.md`, `_project/scrum-master/sprints/*`, `features/F-ML-*`; original `med.md` pack missing; nothing `verified`. No invented metrics/licences/clinical/legal; `TBD`/`needs-human`. Not a medical device; never diagnosis; no real patient data; `[[Clinical Safety Compliance]]`.

**Sprint goal** (source `med.md` §6; `[[01-decisions]]`; nothing verified): Text->symptoms->**red flags**->specialty->conditions; under-triage + red-flag recall; rules first; no ML red-flag; clinician; synthetic; `S4-14->S6-19`

**Weeks `src`:** 3. **Source `med.md` §6 P0/P1/P2 `src`:** 54/18/10 *(recorded, not committed; reconstructed subset not complete; no invented velocity/capacity; `unknown`).*

**Tracks** `[[scrums/SPRINT-MAP]]`. **Sprint-0 first.**

## Committed scope (clinical-ai-ml; `[proposal]`, NOT invented; full `[[tickets/TICKETS-clinical-ai-ml]]`)
- N01 normalization ArabiziKit+own lexicon; N02 **symptom extractor** Qwen3-1.7B/4B / Gemma 4 E2B/E4B JSON-schema optional LoRA; N03 **triage router** Qwen3-Embedding+logistic/kNN + **General medicine** fallback; calibrated; **rules->learned `S4-14->S6-19`; risk ranker!=diagnosis**; N04 **conditions ranker** classical; **DDXPlus CC-BY-4.0 respiratory/ENT not stomach-pain**; N05 **deterministic red-flag engine interface no ML clinical-owned; override; `EMERGENCY`->SAMU 190; `reviewed_by pending->signed`**; N06 **under-triage+red-flag recall no-regression**; N07 **TunSymptoms seed + frozen test + `SYN-01` + clinician `KB-01`; build one; no ready Tunisian dataset; email authors; clinician; `pending`; `TBD`; synthetic**; N09 **KB-01 public guidelines pending->clinician `TBD`**; N10 model card; **S3-05; prep S4-14**. P0/P1/P2 per source. `L2`.

## Shared / cross-department scope (not owned by clinical-ai-ml)
`[[Clinical Safety Compliance]]` **owns red-flag content + `reviewed_by` + `SAMU` + `KB-01` sign**; `[[Development]]` **fusion (ADR-0004) + `S4-14` + rules first/override + no ML red-flag**; `[[Big Data]]` `SYN-01/02`; `[[QA DevOps Docs]]`. CAIML implements loader+eval; **not clinical content.**

## Dependencies / interfaces
S0/S1/S2 done; `KB-01` `TBD`; `SYN-01` `TBD`; clinician; **red-flag rules source `[[Clinical Safety Compliance]]` `docs/adr/ADR-0004`.**

## Scope changes (visible events; nothing silent) `SC#` `_project/scrum-master`
At planning, record committed scope. Anything added/removed mid-sprint = `SC#` line (date, story, size, who asked, effect on goal). **No silent scope morph.** Scope/date/budget change -> `CH#` `_project/registers/changes.md`.

## Risks / impediments `IM#` / `R#` / `blocked` `needs-human`
risk 2 no ready Tunisian symptom->specialty; risk 3 safety; under-triage; `L2`; clinician; licence; nothing verified; **no diagnosis.**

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
build synthetic one; **frozen test never used to choose**; safety headline.
