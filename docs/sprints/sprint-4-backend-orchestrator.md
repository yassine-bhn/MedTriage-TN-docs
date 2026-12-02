---
tags: [department/product, feat-departement-big-data, sprint, S4, contract]
---

> **Global reconstruction**; canonical Big Data detail: `departments/product/feat-departement-big-data/scrums/`. `[[01-decisions]]` wins; reconstructed-proposal; nothing verified.

# Sprint 4 — Big Data slice: data-contract handoff (Platform S4→S6)

status: **reconstructed-proposal** (original sprint-4 missing; nothing verified)
goal: **frozen outbox event contract + `VALIDATED` + reliable pseudonymous no-PII intake; no Big Data consumption before contract.** ★ contract.

`med.md` S4 = Django API + DBs + orchestrator + fusion + doctor review (**`[[Development]]`**; **Django 5.x + DRF**, `[[01-decisions]] §2`, not Flask). Big Data (`[[Big Data]]`) consumes app **outbox→Kafka** + `VALIDATED`. `[[01-decisions]] §3` invariants.

## Committed scope (proposed)

| ID | Story | Est | Owner | ★ |
|----|-------|-----|-------|---|
| S4-DATA-01 ★ | `[[Development]]` **outbox→Kafka** reliable; app **not** writing Kafka directly; pseudonymous; no PII | 3 | `[[Development]]` | ★ |
| S4-DATA-02 ★ | event `DOCTOR_REVIEW→VALIDATED` `VALIDATED` published; final label + signature; pseudonymous; no PII | 3 | `[[Development]]` | ★ |
| S4-DATA-03 | **frozen event schema** alignment (S4 producer ↔ S6 consumer); `schema_version`; mock; contract tests | 3 | both | |
| S4-DATA-04 | **model_versions** in events (which version produced output); audit who/what/when/version; no PII | 2 | `[[Development]]` | |
| S4-DATA-05 | `model_versions` table + `[[Big Data]]` registry handoff (not owned here; `[[Clinical AI - ML]]`+QA) | 2 | `[[Development]]` | |

**No model hard-coded; `VALIDATED` required for retraining pool; EMERGENCY short-circuits but still audited; partial results valid.**

## Handoff to Sprint 6

S6 consumes `FUSION_RESULT` + `DOCTOR_VALIDATED`; retraining pool = `VALIDATED`. Big Data owns no app code.

**Architecture = CQRS** (ADR-0008; `01-decisions §14`): commands=business tasks mutate state via command handler+domain/validation (possibly async Celery/outbox→Kafka); queries=read-only DTOs/projections no domain logic; separate read/write models; eventual consistency; Transactional Outbox + idempotent consumers; apply where read/write asymmetry/collaboration exists. **TDD tests mandatory** pytest-django + command/query handler tests + contract vs mock + coverage + safety non-regression.
