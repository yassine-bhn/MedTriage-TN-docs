---
tags: [feat-departement-clinical-ai-ml, feature, proposal]
---

# F-ML-08 · Deterministic fusion (not a model) `[[Development]]`

**Department:** [[Clinical AI - ML]]. **Feature `feat-departement-clinical-ai-ml`.** `proposal` · **nothing verified.**

**Scope:** CAIML provides per-slot outputs + calibrated confidence + version + safety signals; `[[Development]]` owns **deterministic fusion** (`ADR-0004`: symptoms + imaging → single urgency, **not a trained model, no model card**); red-flag override (`EMERGENCY`); partial results valid; confidence-aware routing; never diagnosis wording.

**Labels:** `backend,safety`. **Sprints:** S4. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`. 

**DoR/DoD** `[[01-decisions]] §9`, `[[QA DevOps Docs]]`. **Real clinical data is in scope. The real doctor confirms the report. Record the licence stated by the source.** **Scrums** `scrums/`. 
