---
tags: [feat-departement-development, feature, proposal]
---

# F-DEV-11 · OCR `S4-19` + burned-in `S1-15` `needs-human`

**Department:** [[Development]]. **Feature `feat-departement-development`.** `proposal` · **nothing verified.**

**Scope:** Printed reports/prescriptions OCR (`S4-19`, human-verified; **no prescriptions/dosages generated in v1**) + burned-in PHI/identifier detection (`S1-15`, slot `identifier check` `TBD` until G0); DICOM de-identification; reject/`NEEDS_REUPLOAD` when burned-in PHI detected; no PII in logs/events/git; `needs-human`.

**Labels:** `backend,ml-vision,safety`. **Sprints:** S4. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`. 

**DoR/DoD** `[[01-decisions]] §9`, `[[QA DevOps Docs]]`. **Real clinical data is in scope. The real doctor confirms the report. Record the licence stated by the source.** **Scrums** `scrums/`. 
