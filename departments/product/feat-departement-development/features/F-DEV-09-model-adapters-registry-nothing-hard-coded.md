---
tags: [feat-departement-development, feature, proposal]
---

# F-DEV-09 · Model adapters + registry; nothing hard-coded

**Department:** [[Development]]. **Feature `feat-departement-development`.** `proposal` · **nothing verified.**

**Scope:** Adapter + registry (`model_versions` table) with **active version per slot**; **registered before adapter** (`[[models]] §1.1`); **one adapter name per slot**; `imaging` fixed, other slot names (`asr`, `gatekeeper`, `identifier_check`, `symptom_extractor`, `triage_router`, `bone_model_stretch` `DEFAULT`) `TBD` until **G0**; nothing hard-coded; outputs tagged with `model_version` + `pipeline_version`; live champion switches **only via Sprint-6 gated promotion (`ADR-0005`)**; non-gated fallback support.

**Labels:** `backend`. **Sprints:** S0,S4. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`. 

**DoR/DoD** `[[01-decisions]] §9`, `[[QA DevOps Docs]]`. **Real clinical data is in scope. The real doctor confirms the report. Record the licence stated by the source.** **Scrums** `scrums/`. 
