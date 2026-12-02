---
tags: [feat-departement-big-data, feature, proposal]
---

# F-DATA-02 · Spark Structured Streaming + batch

**Department:** [[Big Data]]. **Feature `feat-departement-big-data`.** `proposal` · **nothing verified.**

**Scope:** Spark Structured Streaming (Kafka/outbox → landing → HDFS Parquet + HBase sink; checkpointing + idempotent writes + DLQ; `L4` = 1 streaming job) + Spark batch retraining dataset from `VALIDATED` + doctor labels + corrections (`S6-09/11/14`); raw→staging→marts; immutable dataset snapshots + retraining manifest (`data version + config + seed + command + env`); 3+ saved SQL/Presto/HBase queries; version-compatible; `lite` local pure-Python/PyArrow fallback.

**Labels:** `data-platform`. **Sprints:** S6. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`. 

**DoR/DoD** `[[01-decisions]] §9`, `[[QA DevOps Docs]]`. **Real clinical data is in scope. The real doctor confirms the report. Record the licence stated by the source.** **Scrums** `scrums/`. 
