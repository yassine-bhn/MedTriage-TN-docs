---
tags: [feat-departement-development, feature, proposal]
---

# F-DEV-01 · Django 5.x + DRF backend `not Flask` ADR-0001

**Department:** [[Development]]. **Feature `feat-departement-development`.** `proposal` · **nothing verified.**

**Scope:** service layer; thin views; no ML in views; custom user; migrations; `transaction.atomic`; `select_related/prefetch`; JSONB; pgbouncer; `manage.py check`. **Architecture = CQRS** (ADR-0008, `01-decisions §14`): commands = business tasks mutate state via handlers + domain logic/validation (possibly async via Celery/outbox→Kafka); queries = read-only DTOs/projections, no domain logic; separate read/write models; eventual consistency; Transactional Outbox + idempotent consumers; apply where read/write asymmetry or collaboration exists. TDD mandatory (pytest-django).

**Labels:** `backend`. **Sprints:** S0,S4. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`. 

**DoR/DoD** `[[01-decisions]] §9`, `[[QA DevOps Docs]]`. **Real clinical data is in scope. The real doctor confirms the report. Record the licence stated by the source.** **Scrums** `scrums/`. 
