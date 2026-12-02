---
tags: [feat-departement-clinical-ai-ml, feature, proposal]
---

# F-ML-04 · Red-flag rules (not ML) `[[Clinical Safety Compliance]]`

**Department:** [[Clinical AI - ML]]. **Feature `feat-departement-clinical-ai-ml`.** `proposal` · **nothing verified.**

**Scope:** Deterministic YAML rules engine (**no ML in red-flag path**); CAIML implements loader + evaluator while `[[Clinical Safety Compliance]]` owns rule content (`departments/clinical-safety-compliance/production/red-flag-rules`); clinician-reviewed (`reviewed_by` pending→signed); sources `KB-01` (public guidelines only); **override every ML output**; `EMERGENCY` → **SAMU 190** (configurable, clinician-confirmed; 197/198) → `DOCTOR_REVIEW→VALIDATED`; `ADR-0004`; rules-before-models; no model card.

**Labels:** `ml-nlu,safety`. **Sprints:** S0,S3. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`. 

**DoR/DoD** `[[01-decisions]] §9`, `[[QA DevOps Docs]]`. **Real clinical data is in scope. The real doctor confirms the report. Record the licence stated by the source.** **Scrums** `scrums/`. 
