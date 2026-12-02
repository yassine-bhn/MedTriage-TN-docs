---
tags: [feat-departement-big-data, feature, proposal]
---

# F-DATA-08 · Synthetic data `SYN-01`,`SYN-02`

**Department:** [[Big Data]]. **Feature `feat-departement-big-data`.** `proposal` · **nothing verified.**

**Scope:** Synthetic generators `SYN-01` (symptom conversations/cases, shared with `[[Clinical AI - ML]]`) + `SYN-02` (event stream `FUSION_RESULT` + `DOCTOR_VALIDATED` + corrections); record generator + deterministic seed + JSON Schema from frozen contract; check provider output terms if hosted LLM writes text; **no-PII unit guard (`assert_no_pii`) scanning generated events**; dataset cards; no real patient data.

**Labels:** `data-platform`. **Sprints:** S3,S6. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`. 

**DoR/DoD** `[[01-decisions]] §9`, `[[QA DevOps Docs]]`. **Real clinical data is in scope. The real doctor confirms the report. Record the licence stated by the source.** **Scrums** `scrums/`. 
