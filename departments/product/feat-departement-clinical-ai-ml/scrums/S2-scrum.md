---
tags: [scrum, s2, proposal, clinical-ai-ml]
---

# S2 — Tunisian ASR (voice -> text + confidence)

> **Proposal; nothing verified; nothing executed; no code; sprint not run.** Source `[[01-decisions]]` -> `[[datasets]]` -> `[[models]]` -> `[[med]]`; `[[med]]`; `[[AGENTS]]`; `[[QA DevOps Docs]]`; `[[scrums/SPRINT-MAP]]`; `[[features/FEATURES]]`. Capacity `unknown` (team size unknown; no invented velocity; `A#`). My `scrums/S*-scrum.md` is an additional `proposal` view; canonical reconstructed `docs/sprints/sprint-*.md`, `scrums/scrum-S*.md`, `_project/scrum-master/sprints/*`, `features/F-ML-*`; original `med.md` pack missing; nothing `verified`. No invented metrics/licences/clinical/legal; `TBD`/`needs-human`. Not a medical device; never diagnosis; no real patient data; `[[Clinical Safety Compliance]]`.

**Sprint goal** (source `med.md` §6; `[[01-decisions]]`; nothing verified): Tunisian voice->text Derja/French/code-switch + language + confidence; bake-off; adaptation; transcript confirmation; text fallback; no real data

**Weeks `src`:** 2. **Source `med.md` §6 P0/P1/P2 `src`:** 34/19/5 *(recorded, not committed; reconstructed subset not complete; no invented velocity/capacity; `unknown`).*

**Tracks** `[[scrums/SPRINT-MAP]]`. **Sprint-0 first.**

## Committed scope (clinical-ai-ml; `[proposal]`, NOT invented; full `[[tickets/TICKETS-clinical-ai-ml]]`)
- FEAT-CAIML-A01 `asr`; A02 **bake-off** smallest meeting **symptom-term-recall**; shortlist Qwen3-ASR-0.6B/1.7B, Whisper small/medium/large-v3-turbo+community Tunisian, Whisper-large-v3 Tunisian code-switch NADI-2026, **Cohere Transcribe Arabic gated request Day 1**, Gemma 4 E2B/E4B; Moroccan-Darija comparison-only; A03 **LoRA/QLoRA** record+ship better if not beating off-the-shelf; A04 **licence audit ASR-01 `blocked`**; A05 **ASR-LOCAL-01 volunteer local-only eval-only never uploaded; no PII; no paths/filenames; consent; only local-weight models**; A06 **`NEEDS_CONFIRMATION` mandatory transcript confirm/edit + non-gated fallback + text fallback + synthetic SYN ASR + handoff `[[Development]]`**; A07 confidence+language; A08 model card; **S2-04/S2-07**. P0/P1/P2 per source.

## Shared / cross-department scope (not owned by clinical-ai-ml)
`[[Development]]` mobile transcript-confirm/edit + text fallback + `NEEDS_CONFIRMATION`; `[[Clinical Safety Compliance]]` consent + no-PII + `SAMU`; `[[QA DevOps Docs]]`. **`L1` text-first drops S2 P0 + voice recorder `[[01-decisions]]` §9 (not core CAIML); no CAIML fusion own.**

## Dependencies / interfaces
S0/S1 done; named corpora `[[01-decisions]]` §6 `[[datasets]]` §4 `TBD`; **Cohere gated Day 1**; licence `TBD` `blocked`.

## Scope changes (visible events; nothing silent) `SC#` `_project/scrum-master`
At planning, record committed scope. Anything added/removed mid-sprint = `SC#` line (date, story, size, who asked, effect on goal). **No silent scope morph.** Scope/date/budget change -> `CH#` `_project/registers/changes.md`.

## Risks / impediments `IM#` / `R#` / `blocked` `needs-human`
**risk 1 Tunisian ASR quality #1; risk 6 gated; L1.** `ASR-LOCAL-01` `TBD`; licence `blocked`; no real data; no PII; `needs-human`; no upload to Kaggle/Colab/HF.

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
`ASR-LOCAL-01` volunteer `TBD`; synthetic **SYN**; nothing verified. `smallest model meeting target; record+ship better`.
