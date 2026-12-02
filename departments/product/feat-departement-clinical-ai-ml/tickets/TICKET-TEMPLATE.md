---
tags: [ticket, template, proposal]
---

# Ticket template (`med.md` §8; `[[01-decisions]]` §9; `[[QA DevOps Docs]]`)

```markdown
### S3-07 · Title
`P0` · `5 SP` · `ml-nlu` `safety` · **Depends on:** S3-01
**Why / context:** …
**Scope:** …
**Done when**
- [ ] testable criterion 1
- [ ] testable criterion 2
**Out of scope:** …
```

- **IDs:** `S{sprint}-{nn}`. **Branches:** `feat/S3-07-red-flags`. **Commits:** `S3-07: add rule loader`. 
- **Labels:** `ml-vision` `ml-asr` `ml-nlu` `backend` `mobile` `data-platform` `devops` `docs` `safety` `compliance` `spike` `blocked`. 
- **P0** needed for end-to-end demo · **P1** should · **P2** stretch. `proposal` vs `verified`; `TBD`→replace; `blocked`; `needs-human`. 
- **Estimation:** **1 SP ≈ 1.5–2 h**; **~8–10 SP/person/week**; **tickets >8 SP must be split**; ranges not points; `blocked` if data/licence unknown; `unknown` not invented. Capacity `unknown`. 
- **Definition of Ready:** clear description; testable `Done when`; dependencies resolved or mocked; **estimate ≤8 SP**; **data/licence known**; no PII; `reviewed_by`/clinical/legal/owner `needs-human` resolved. 
- **Definition of Done (global):** 
  - [ ] Acceptance criteria met and demonstrated in the sprint review. 
  - [ ] **TDD tests mandatory** (`[[01-decisions]]` §13/§14, `[[AGENTS]]`, ADR-0007/0008): red->green->refactor; test first; watch it fail; no production code without a failing test first; tests added + green CI + >=1 review; **contract tests vs frozen OpenAPI mock**; coverage gate; no skipped tests without reason; safety non-regression. (clinical-ai-ml ML: reproducibility + safety tests; nothing `verified`.) 
  - [ ] Docs updated (`docs/`, README, ADR, OpenAPI as relevant) so the Word deliverable stays current. 
  - [ ] No secrets, PII, raw audio or patient images in code, logs, fixtures or git history. 
  - [ ] **ML work only:** metrics with confidence intervals, config + seed + command to reproduce, model/dataset card updated, fits a free-GPU session. 
  - [ ] **Safety:** under-triage + red-flag recall no-regression; no diagnosis wording; `[[Clinical Safety Compliance]]`; no real patient data. 
- **TDD:** `[[01-decisions]]` §13/§14 + `[[AGENTS]]`. **Backend `[[Development]]`=CQRS** `[[01-decisions]]` §14 ADR-0008 (commands->handlers mutate; queries read-only DTO; outbox+idempotent; eventual; `[[Clinical Safety Compliance]]` safety non-regression tests; **not clinical-ai-ml**). **Mobile `[[Development]]`=FSD** `[[01-decisions]]` §13 ADR-0007 (not clinical-ai-ml). **Safety:** rules before models; red-flag deterministic YAML no ML clinician-reviewed overrides ML; confidence-aware→human; partial results; `EMERGENCY`→SAMU 190; `DOCTOR_REVIEW→VALIDATED`; never diagnosis; no prescriptions/dosages v1; no real patient data; no PII; `reviewed_by pending→signed`; `blocked`/`needs-human`. 

**Note:** My tickets in `[[TICKETS-clinical-ai-ml]]` are `[proposal]`, not a reconstruction of missing canonical sprint packs; known canonical IDs (e.g. S0-11, S1-15/16, S2-04/07, S3-05, S4-02/11/12/14/19, S5-08/11, S6-09/11/14/19, S7-07/08/09/10, S0-06, S0-09) cross-referenced where relevant. `_project` provenance `EV#`/`A#`/`(user,date)`; no invented facts. 
