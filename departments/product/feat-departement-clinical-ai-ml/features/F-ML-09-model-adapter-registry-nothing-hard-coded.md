---
tags: [feat-departement-clinical-ai-ml, feature, proposal]
---

# F-ML-09 · Model adapter + registry; nothing hard-coded

**Department:** [[Clinical AI - ML]]. **Feature `feat-departement-clinical-ai-ml`.** `proposal` · **nothing verified.**

**Scope:** Registered in `[[models]]` + PostgreSQL `model_versions` **before** wiring adapter; **one adapter name per slot**; active version per slot; `imaging` fixed, others `TBD` until G0; outputs tagged with `model_version` + `pipeline_version`; non-gated fallbacks; nothing hard-coded.

**Labels:** `backend`. **Sprints:** S0,S4. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`. 

**DoR/DoD** `[[01-decisions]] §9`, `[[QA DevOps Docs]]`. **Real clinical data is in scope. The real doctor confirms the report. Record the licence stated by the source.** **Scrums** `scrums/`. 
