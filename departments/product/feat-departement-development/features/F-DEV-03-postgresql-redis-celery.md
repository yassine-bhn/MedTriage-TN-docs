---
tags: [feat-departement-development, feature, proposal]
---

# F-DEV-03 · PostgreSQL + Redis + Celery

**Department:** [[Development]]. **Feature `feat-departement-development`.** `proposal` · **nothing verified.**

**Scope:** PostgreSQL `users/cases/reviews/audit/model_versions` (`S4-02`, JSONB, `ATOMIC_REQUESTS`/`transaction.atomic`, `pgbouncer`); Redis cache + rate-limit + Celery broker; Celery+Redis async orchestrator (`S4-07`, `L3` thread-pool fallback); `FAILED` retry semantics; WSGI+Gunicorn default (`no Channels/ASGI required`).

**Labels:** `backend`. **Sprints:** S4. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`. 

**DoR/DoD** `[[01-decisions]] §9`, `[[QA DevOps Docs]]`. **Real clinical data is in scope. The real doctor confirms the report. Record the licence stated by the source.** **Scrums** `scrums/`. 
