---
tags: [feat-departement-clinical-ai-ml, feature, proposal]
---

# F-ML-06 · Reproducibility + model card + registered model

**Department:** [[Clinical AI - ML]]. **Feature `feat-departement-clinical-ai-ml`.** `proposal` · **nothing verified.**

**Scope:** Data version + config + seed + command + env; reproducible; **not re-runnable→not registered**; fits one free-GPU session (public/synthetic only); minimum training evidence (`[[models]] §6`: imaging, ASR bake-off/adaptation, triage, S6 full retraining cycle); ONNX size/opset/CPU latency for imaging; model card (`[[models]] §4/§7`, limitation + non-diagnostic wording + attribution); public→HF S7; `[[QA DevOps Docs]]` steward.

**Labels:** `ml-vision,ml-asr,ml-nlu,docs`. **Sprints:** S1,S2,S3,S6,S7. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`. 

**DoR/DoD** `[[01-decisions]] §9`, `[[QA DevOps Docs]]`. **Real clinical data is in scope. The real doctor confirms the report. Record the licence stated by the source.** **Scrums** `scrums/`. 
