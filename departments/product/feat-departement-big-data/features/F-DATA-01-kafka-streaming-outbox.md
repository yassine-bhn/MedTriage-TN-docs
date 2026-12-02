---
tags: [feat-departement-big-data, feature, proposal]
---

# F-DATA-01 · Kafka streaming + outbox

**Department:** [[Big Data]]. **Feature `feat-departement-big-data`.** `proposal` · **nothing verified.**

**Scope:** Kafka topics (`*.fusion_result`, `*.doctor_validated`, `*.rejected`, `*.dlq`); consumes `[[Development]]` **Transactional Outbox (`ADR-0008`)** — never app direct to Kafka; frozen event schema v1 (`S0-05`, `S4-11`, `schema_version="1.0"`, `FUSION_RESULT`, `DOCTOR_VALIDATED`, `model_versions`, `pipeline_version`); **idempotency/dedup by `event_id`** (replay-safe); event validation & rejection → `data/rejected/` + DLQ (no silent drop); pseudonymous `subject_id/case_id/doctor_id`; `assert_no_pii`; `VALIDATED`→retraining pool; `SYN-02`; `lite` file-stream fallback. S6.

**Labels:** `data-platform`. **Sprints:** S0,S4,S6. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`. 

**DoR/DoD** `[[01-decisions]] §9`, `[[QA DevOps Docs]]`. **Real clinical data is in scope. The real doctor confirms the report. Record the licence stated by the source.** **Scrums** `scrums/`. 
