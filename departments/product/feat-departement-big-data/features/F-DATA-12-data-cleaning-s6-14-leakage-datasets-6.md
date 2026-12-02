---
tags: [feat-departement-big-data, feature, proposal]
---

# F-DATA-12 · Data cleaning `S6-14` + leakage `[[datasets]] §6`

**Department:** [[Big Data]]. **Feature `feat-departement-big-data`.** `proposal` · **nothing verified.**

**Scope:** Data cleaning (`S6-14`) + schema validation + rejected-row handling (`data/rejected/`); reproducible processing script + manifest; **leakage + de-dup log (`[[datasets]] §6`) before any metric** (exact-hash dup, perceptual/embedding near-dup across splits & sources); **frozen patient/source/cluster split** (never random image-level or random per-row); source-confound check; proof test set never used for model selection.

**Labels:** `data-platform`. **Sprints:** S1,S6. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`. 

**DoR/DoD** `[[01-decisions]] §9`, `[[QA DevOps Docs]]`. **Real clinical data is in scope. The real doctor confirms the report. Record the licence stated by the source.** **Scrums** `scrums/`. 
