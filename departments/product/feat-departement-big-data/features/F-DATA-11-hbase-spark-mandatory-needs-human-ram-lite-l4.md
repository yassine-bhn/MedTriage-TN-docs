---
tags: [feat-departement-big-data, feature, proposal]
---

# F-DATA-11 · Production stack and lite profile

**Department:** [[Big Data]]. **Feature `feat-departement-big-data`.** `[[01-decisions]]` §9.

**Scope:** Production is Kafka + Spark + HDFS + HBase (~12–16 GB RAM, compatible versions). `lite` is the local profile on the same code path. L4 thin slice is 1 streaming job, 1 HBase table, and 3 queries. `pytest` covers one `lite` cycle. Real doctor-validated cases are the retraining source.

**Labels:** `data-platform,spike`. **Sprints:** S6. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`. 

**DoR/DoD** `[[01-decisions]] §9`, `[[QA DevOps Docs]]`. **Real clinical data is in scope. The real doctor confirms the report. Record the licence stated by the source.** **Scrums** `scrums/`. 
