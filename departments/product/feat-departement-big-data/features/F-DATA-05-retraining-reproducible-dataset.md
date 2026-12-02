---
tags: [feat-departement-big-data, feature, proposal]
---

# F-DATA-05 · Retraining + reproducible dataset

**Department:** [[Big Data]]. **Feature `feat-departement-big-data`.** `proposal` · **nothing verified.**

**Scope:** Retraining job from reproducible dataset (`VALIDATED` + corrections); emits metrics + **95% CI** + calibration + safety metrics (`under-triage + red-flag recall`); fits free-GPU/local; `data version + config + seed + command + env` manifest (`retraining-manifest.schema.json`); not re-runnable→not registered; `[[models]] §6` one complete cycle; **`S6-19` learned triage router data handoff** to `[[Clinical AI - ML]]`; separate non-clinical bootstrap dataset cards (`EXT-FEDMML-ED-TRIAGE` `candidate`+`blocked` HTTP 401, not `VALIDATED` retraining data).

**Labels:** `data-platform,ml-vision`. **Sprints:** S6. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`. 

**DoR/DoD** `[[01-decisions]] §9`, `[[QA DevOps Docs]]`. **Real clinical data is in scope. The real doctor confirms the report. Record the licence stated by the source.** **Scrums** `scrums/`. 
