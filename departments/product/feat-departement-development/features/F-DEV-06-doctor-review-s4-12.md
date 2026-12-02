---
tags: [feat-departement-development, feature, proposal]
---

# F-DEV-06 · Doctor review `S4-12`

**Department:** [[Development]]. **Feature `feat-departement-development`.** `proposal` · **nothing verified.**

**Scope:** **CQRS** split (`ADR-0008`): doctor queue as read-only query/projection; validate/correct/reject as commands mutating `DOCTOR_REVIEW→VALIDATED` with signature, `final_label`, `corrections`, `original_prediction`, and atomic outbox event→`[[Big Data]]`; rejection + `NEEDS_REUPLOAD`/feedback; no diagnosis wording; no prescriptions/dosages v1; `reviewed_by` audit; `S5-11` mobile doctor view (scope lever `L5` simpler viewer).

**Labels:** `backend,safety`. **Sprints:** S4,S5. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`. 

**DoR/DoD** `[[01-decisions]] §9`, `[[QA DevOps Docs]]`. **Real clinical data is in scope. The real doctor confirms the report. Record the licence stated by the source.** **Scrums** `scrums/`. 
