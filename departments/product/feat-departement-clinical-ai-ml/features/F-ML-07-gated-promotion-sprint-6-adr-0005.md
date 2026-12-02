---
tags: [feat-departement-clinical-ai-ml, feature, proposal]
---

# F-ML-07 · Gated promotion Sprint 6 ADR-0005

**Department:** [[Clinical AI - ML]]. **Feature `feat-departement-clinical-ai-ml`.** `proposal` · **nothing verified.**

**Scope:** **Promotion only at Sprint-6 gate (`ADR-0005`, forbidden inside other sprints)**; consumes `VALIDATED` + doctor labels/corrections retraining dataset (`[[Big Data]]`); no regression under-triage + red-flag recall; safety non-regression; metrics + 95% CI; calibration; no `TBD`/`DEFAULT` veto; **first promotion owner `needs-human`**; **G3 ≥1 promoted + ≥1 rejected** (`[[models]] §5` promotion log); includes **`S6-19` learned triage router** promotion; `blocked` if licence/data unknown.

**Labels:** `ml-vision,ml-asr,ml-nlu,safety,data-platform`. **Sprints:** S6. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`. 

**DoR/DoD** `[[01-decisions]] §9`, `[[QA DevOps Docs]]`. **Real clinical data is in scope. The real doctor confirms the report. Record the licence stated by the source.** **Scrums** `scrums/`. 
