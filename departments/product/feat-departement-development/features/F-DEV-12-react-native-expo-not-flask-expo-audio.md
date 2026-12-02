---
tags: [feat-departement-development, feature, proposal]
---

# F-DEV-12 · React Native + Expo `not Flask`/`expo-audio`

**Department:** [[Development]]. **Feature `feat-departement-development`.** `proposal` · **nothing verified.**

**Scope:** SDK55 expo-av→expo-audio (`S5-03`, scope lever `L1` text-first); patient+doctor roles (`S5-01`); JWT `expo-secure-store` (`S5-02`); voice; scan/upload (`S5-06`, `S5-08` retraining handoff); mandatory transcript confirm/edit (`S5-04`, `NEEDS_CONFIRMATION`); text fallback (`S5-05`); follow-up questions & answers (`S5-09`); case report UI (`S5-07`: urgency, specialty, *"possible causes to discuss with a doctor"*, never diagnosis); configurable **SAMU 190** + 197/198 (`S5-10`, clinician-confirmed); `NEEDS_REUPLOAD` + reason (`S5-12`); **Grad-CAM heatmap + limitation text** (*"Trained on public 2D slices from a few sources; not clinically validated."*, `S5-13`); **calibrated confidence + low→human UX** (`S5-14`); **attribution About screen** (`S5-15`, `DATASETS §9`) + **app disclaimers** (`S5-16`: not medical device, not diagnosis, doctor in loop, no real patient, data protection); all persisted states (`S5-17`) + `FAILED` manual retry & partial results (`S5-18`); doctor queue/validate/correct/reject (`S5-11`, scope lever `L5` simpler viewer); offline behavior `TBD` (`S5-19`, NetInfo); mobile OS & security hardening `TBD` (`S5-20`); no PII logs; needs `S0-06`. **Architecture = Feature-Sliced Design (FSD)** (ADR-0007, `01-decisions §13`): layers App/Pages/Features/Entities/Shared (Processes deprecated, Widgets discouraged); slices by business domain; segments `ui`/`api`/`model`/`lib`/`config`; import rule (slice imports only layers below; app & shared layer+slice); cross-entity `@x`; public API per slice; Steiger lint + generators; adopt incrementally. **TDD tests mandatory** (red→green→refactor; Jest/Vitest + RN Testing Library; contract tests vs frozen OpenAPI mock; coverage gate; co-located tests; safety non-regression).

**Labels:** `mobile`. **Sprints:** S5. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`. 

**DoR/DoD** `[[01-decisions]] §9`, `[[QA DevOps Docs]]`. **Real clinical data is in scope. The real doctor confirms the report. Record the licence stated by the source.** **Scrums** `scrums/`. 
