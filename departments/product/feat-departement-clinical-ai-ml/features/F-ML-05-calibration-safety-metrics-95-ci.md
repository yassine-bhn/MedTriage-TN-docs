---
tags: [feat-departement-clinical-ai-ml, feature, proposal]
---

# F-ML-05 · Calibration + safety metrics + 95% CI

**Department:** [[Clinical AI - ML]]. **Feature `feat-departement-clinical-ai-ml`.** `proposal` · **nothing verified.**

**Scope:** **Under-triage rate + red-flag recall** headline safety metrics; ASR `symptom-term-recall` + WER; **95% CI** on all reported metrics; calibration (reliability curve / ECE); confidence-aware routing (low→human); **frozen test set never used to choose model**; no regression on promotion; safety non-regression tests in CI.

**Labels:** `ml-vision,ml-asr,ml-nlu,safety`. **Sprints:** S1,S2,S3,S6. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`. 

**DoR/DoD** `[[01-decisions]] §9`, `[[QA DevOps Docs]]`. **Real clinical data is in scope. The real doctor confirms the report. Record the licence stated by the source.** **Scrums** `scrums/`. 
