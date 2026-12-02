---
tags: [release, checklist, proposal, clinical-ai-ml]
---

# RELEASE CHECKLIST — M4 / Sprint 7 (`[[scrums/S7-scrum]]`; `med.md` §8; `[[01-decisions]]`; `[[QA DevOps Docs]]`)

**Proposal checklist, not evidence. Nothing released. No invented facts; `needs-human`; `TBD`; not verified.** Clinical-ai-ml contributes; `[[QA DevOps Docs]]` owns release; `[[Clinical Safety Compliance]]` sign-off `needs-human` (not legal). 

## Clinical-AI/ML readiness
- [ ] All clinical-ai-ml tickets `[[tickets/TICKETS-clinical-ai-ml]]` DoR/DoD; acceptance + demo; tests green CI + ≥1 review. 
- [ ] **Models replaceable; nothing hard-coded; `imaging` fixed; adapter+registry active version; registered before adapter.** 
- [ ] **Reproducible** data version+config+seed+command+env; not re-runnable→not registered. 
- [ ] **Metrics + 95% CI; calibration; under-triage + red-flag recall no-regression; safety non-regression; `reviewed_by`.** 
- [ ] **Model cards `[[models]]` §4/§7; registered; status; limitation; wording; `blocked` if licence unclear.** 
- [ ] **Promotion ONLY Sprint 6; `ADR-0005`; first owner; G3; no-regression; `[[scrums/S6-scrum]]`.** 
- [ ] **`ADR-0002` `blocked` not resolved; `ADR-0004` clinician; `ADR-0005`; `ADR-0006`.** 

## Safety / compliance `[[Clinical Safety Compliance]]` `needs-human`
- [ ] **Never diagnosis; no prescriptions/dosages v1; doctor in loop; `DOCTOR_REVIEW→VALIDATED`.** 
- [ ] **Wording `[[Clinical Safety Compliance]]`; `EMERGENCY`→SAMU 190 (configurable; clinician-confirmed; 197/198); urgency + emergency.** 
- [ ] **Rules before models; red-flag deterministic YAML no ML clinician-reviewed overrides; `reviewed_by`.** 
- [ ] **No real patient data; no PII; no secrets; no raw audio; no patient images; DICOM de-id; burned-in ID; pseudonymous; volunteer local-only eval-only; no upload real data; `.env` not committed.** 
- [ ] **Tunisian 2004-63 + INPDP `needs-human`; no cross-border real data; not legal advice.** 
- [ ] **Licence + attribution; `blocked` if unclear; no invented licence; `DATASETS §9`.** 
- [ ] **Not a medical device; study/demo prototype; no clinical deployment; `needs-human`.** 

## QA / release `[[QA DevOps Docs]]`
- [ ] **TDD tests mandatory** `[[01-decisions]]` §13/§14 `[[AGENTS]]` ADR-0007/0008 (red->green->refactor; test first; contract tests vs frozen OpenAPI mock; coverage gate; safety non-regression; no skipped). **CQRS backend `[[Development]]` `[[01-decisions]]` §14 ADR-0008; FSD mobile `[[Development]]` `[[01-decisions]]` §13 ADR-0007.** - [ ] CI green; contract tests; mock; `manage.py check`/migrations `[[Development]]`; no secrets/PII; **docs `docs/` README ADR OpenAPI + Word current.** 
- [ ] **S7-07 GitHub; S7-08 HF; S7-09 Word; S7-10 demo** `med.md` §10; synthetic/public; no real data. 
- [ ] **No invented; `unknown`; `TBD`→replace; `DEFAULT` veto; `proposal` vs `verified`.** 
- [ ] `_project/registers/decisions.md` + `_project/state.md` updated `[[AGENTS]]`. 

## clinical-ai-ml scope NOT owned
`[[Development]]`; `[[Big Data]]`; `[[Clinical Safety Compliance]]`; `[[QA DevOps Docs]]`; `[[Product]]`. 
