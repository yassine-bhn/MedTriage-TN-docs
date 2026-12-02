---
tags: [feat-departement-development, feature, proposal]
---

# F-DEV-14 · M1 walking skeleton `S4-23`

**Department:** [[Development]]. **Feature `feat-departement-development`.** `proposal` · **nothing verified.**

**Scope:** End-to-end **M1 walking skeleton** (`S4-23`, synthetic-only): FSD mobile (`S5`) → frozen OpenAPI Django API (`CQRS` commands/queries + `PostgreSQL` + `Celery`) with **mock model adapters behind registry** (no hard-coded model) → red-flag-first + partial results + `NEEDS_CONFIRMATION`/`NEEDS_REUPLOAD` → report → doctor validation (`DOCTOR_REVIEW→VALIDATED`) → DB row + outbox event; covered by TDD contract + safety non-regression tests.

**Labels:** `backend,mobile`. **Sprints:** S4. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`. 

**DoR/DoD** `[[01-decisions]] §9`, `[[QA DevOps Docs]]`. **Real clinical data is in scope. The real doctor confirms the report. Record the licence stated by the source.** **Scrums** `scrums/`. 
