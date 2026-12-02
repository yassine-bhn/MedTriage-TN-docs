---
tags: [feat-departement-development, feature, proposal]
---

# F-DEV-05 · Deterministic fusion ADR-0004

**Department:** [[Development]]. **Feature `feat-departement-development`.** `proposal` · **nothing verified.**

**Scope:** Symptoms + imaging → single urgency + case report via **deterministic logic (not a trained model; no model card)**; thresholds & rules in `ADR-0004` (`clinician sign-off needs-human`); **rules before models** (red-flag override); **partial results valid**; confidence-aware routing (low→human); **never diagnosis** (*"possible causes to discuss with a doctor"* / *"findings for the doctor to review"*); always urgency + `SAMU 190`; no prescriptions/dosages v1; `S4-09`.

**Labels:** `backend,safety`. **Sprints:** S4. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`. 

**DoR/DoD** `[[01-decisions]] §9`, `[[QA DevOps Docs]]`. **Real clinical data is in scope. The real doctor confirms the report. Record the licence stated by the source.** **Scrums** `scrums/`. 
