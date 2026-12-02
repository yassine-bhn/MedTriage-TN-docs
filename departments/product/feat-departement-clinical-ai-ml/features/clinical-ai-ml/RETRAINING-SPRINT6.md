---
tags: [feature, clinical-ai-ml, retraining, sprint6, proposal, safety]
---

# Clinical-AI/ML — Sprint-6 retraining + gated promotion (with `[[Big Data]]`)

Parent `[[features/FEATURES]]`. Source `[[Clinical AI - ML]]` cross-cutting + `med.md` §3.4/§6(S6) + `models.md` §1.8/§5/§6 + `[[01-decisions]]` §3.8/§8 + `[[Big Data]]` + `[[scrums/S6-scrum]]`. **Proposal; nothing verified; no code; nothing executed; nothing promoted; no real patient data; no PII; not medical device; never diagnosis.** 

## FEAT-CAIML-R01 · Retraining contribution + data handoff
- **`VALIDATED` + doctor final label + signature + corrections** → retraining dataset; event `[[Development]]`→Kafka→`[[Big Data]]`→Spark; **pseudonymous; no PII; no real patient data; no raw audio/images; public/synthetic only.** `P0`. `S6-09`; `S6-14`; `[[Development]]` produces; `[[Big Data]]` consumes. **CAIML not data platform.** 

## FEAT-CAIML-R02 · Gated promotion (Sprint-6 gate; `ADR-0005`; `[[01-decisions]]` §8)
- **Promotion happens ONLY through the Sprint 6 gate. No promotion inside a sprint.** `P0`. 
- **No regression on under-triage rate + red-flag recall** (`DEFAULT`); **safety non-regression**; **metrics + 95% CI**; **calibration**; reproducible (data version+config+seed+command+env); **not re-runnable→not registered**; CI green; `reviewed_by`; `[[Clinical Safety Compliance]]`. 
- **First promotion needs `needs-human` owner**; **G3 needs ≥1 promoted + ≥1 rejected** `[[models]]` §5 promotion log; **promotion log**; `ADR-0005` `docs/adr`; `[[QA DevOps Docs]]`. **Model choice CAIML; data + gate mechanics `[[Big Data]]`; contract/registry `[[Development]]`.** `blocked` if licence/data unknown; `TBD`. `S6-11`. Nothing `verified`. 

## FEAT-CAIML-R03 · One complete retraining cycle incl. gate `[[models]]` §6`
- **Minimum training evidence:** imaging trained+reproducible; ASR adaptation per S2 (record+ship better); triage router + symptom extractor configured+evaluated+reproducible; **one complete retraining cycle through data loop incl. promotion gate Sprint 6.** `P0`. `G3`. Nothing verified. 

## FEAT-CAIML-R04 · Reproducible retraining artifacts
- data version + config + seed + command + environment; model card; `TBD`; `unknown`; not re-runnable→not registered. `P0`. no secrets/PII. 

## FEAT-CAIML-R05 · Learned triage router promotion S6-19
- = `[[TRIAGE-NLU-LANE]]` N08; `P1`; gated; safety non-regression. canonical `S6-19`. 

## FEAT-CAIML-R06 · `SYN-02` synthetic event stream contribution `[[Big Data]]`
- synthetic event stream; schema; no PII; no real data; `TBD`. `P1`. 

## Safety / boundary
Rules before models; red-flag override; `EMERGENCY`; `DOCTOR_REVIEW→VALIDATED`; no diagnosis; no real patient data; no PII; Tunisian `[[01-decisions]]` §8; `[[Clinical Safety Compliance]]`; `[[QA DevOps Docs]]`. **`[[01-decisions]]` §8 + `[[AGENTS]]`.** nothing `verified`. 
