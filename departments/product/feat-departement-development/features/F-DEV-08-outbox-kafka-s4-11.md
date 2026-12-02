---
tags: [feat-departement-development, feature, proposal]
---

# F-DEV-08 · Outbox → Kafka `S4-11`

**Department:** [[Development]]. **Feature `feat-departement-development`.** `proposal` · **nothing verified.**

**Scope:** **Transactional Outbox** (`ADR-0008`, app-level, never app direct to Kafka) + **idempotent consumers**; frozen event contract v1 (`schema_version="1.0"`, `FUSION_RESULT`, `DOCTOR_VALIDATED`); pseudonymous `subject_id/case_id/doctor_id`, `event_id` dedup, `correlation_id`, `emitted_at`, `model_versions`, `pipeline_version`; `assert_no_pii`; no silent drop + DLQ; feeds `VALIDATED` retraining pool in `[[Big Data]]` (S6).

**Labels:** `backend,data-platform`. **Sprints:** S4,S6. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`. 

**DoR/DoD** `[[01-decisions]] §9`, `[[QA DevOps Docs]]`. **Real clinical data is in scope. The real doctor confirms the report. Record the licence stated by the source.** **Scrums** `scrums/`. 
