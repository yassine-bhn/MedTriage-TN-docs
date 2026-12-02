---
tags: [feat-departement-big-data, feature, proposal]
---

# F-DATA-07 · Data governance + DATASETS/MODELS stewardship shared QA

**Department:** [[Big Data]]. **Feature `feat-departement-big-data`.** `proposal` · **nothing verified.**

**Scope:** Look-before-fetch; licence `blocked` if unclear + `needs-human`; gated Day-1 requests + log date (e.g. `EXT-FEDMML-ED-TRIAGE` `gated:"auto"` HTTP 401 `blocked`, no raw download, no silent ESI→MedTriage-TN mapping); canonical `vision/datasets.md` + `vision/models.md` not edited without QA steward; no real patient data; volunteer local-only (no paths/filenames); no PII; splits **patient/source/cluster**, never random image-level or random per-row; **leakage + de-dup log (`[[datasets]] §6`)** + source-family merge + test set never used for model selection; dataset card minimum fields; status `candidate→approved→in-use→retired` / `blocked` / `rejected`; attribution `DATASETS §9`; Tunisian Organic Law 2004-63 / INPDP `needs-human`. `[[QA DevOps Docs]]`.

**Labels:** `data-platform,compliance`. **Sprints:** S0,S1,S6. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`. 

**DoR/DoD** `[[01-decisions]] §9`, `[[QA DevOps Docs]]`. **Real clinical data is in scope. The real doctor confirms the report. Record the licence stated by the source.** **Scrums** `scrums/`. 
