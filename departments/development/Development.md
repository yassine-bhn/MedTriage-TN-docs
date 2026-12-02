---
tags:
  - department/development
  - proposal
  - backend/django
---

# Development Department

**Mission:** build + run the product for a **real doctor** and **real patients**: **Django API + orchestrator + persistence + React Native app + frozen contracts**. Consumes model slots behind adapters; doesn't pick models. Parent `[[MedTriage-TN MOC]]`. Source `[[01-decisions]]`. Related `[[Clinical AI - ML]]`, `[[Big Data]]`, `[[QA DevOps Docs]]`, `[[Clinical Safety Compliance]]`, `[[Product]]`. The Django backend and `departments/development/mobile` (Expo SDK 58, iOS and Android) exist.

## Backend framework CORRECTION (user)

- **Use Django 5.x instead of Flask.** **`med.md` says "Flask API" + S4 "Flask API…"; that's the source doc, not my recommendation; you're choosing Django.** Source `vision/` **not edited**; `01-decisions.md` missing; record your choice there; adjust S4 tickets (sprint-4 file absent; can't verify Flask-specific text). **Rest of project unaffected** (`[[Clinical AI - ML]]`, `[[Big Data]]`, event contract, safety, sprints). 
- **Earlier answer in chat replaced**: any "Flask" = read from `med.md` or my old draft; **build target now Django**. 

## Backend / Platform (Django; Platform track S4→S6 + Sprint 0; `backend`)

- **Django 5.x**; **DRF**; **JWT djangorestframework-simplejwt**; roles patient/doctor/admin-ML; object perms; CORS/CSRF/XSS; ORM parameterized; `ALLOWED_HOSTS`; `DEBUG=False`; secrets env `django-environ`; custom user; **migrations**; `transaction.atomic`/`ATOMIC_REQUESTS`; `select_related`/`prefetch_related`; `F/Q`; Postgres JSONB; `pgbouncer`; **not** GraphQL required. 
- **OpenAPI frozen contract + mock server** source-of-truth; HTTPS+JWT; drf-spectacular optional; **contract tests**; mock API S0-06; M1; **no hard-coded model**. 
- **Service layer**; thin views; no ML in views; signals sparingly; admin optional; **model adapters + registry active version per slot**; `imaging` fixed; nothing hard-coded.
- **Architecture = CQRS (Command Query Responsibility Segregation)** (decided user, 2026-11-29; ADR-0008; `01-decisions §14`). **Commands** (write) mutate state via a command bus/handler with domain logic + validation + invariants; represent business tasks (e.g. "submit case", "validate report"), not low-level updates; processed possibly async via Celery/outbox→Kafka. **Queries** (read) never alter data; return DTOs/projections optimized for the view; no domain logic. Separate read models & write models (single store first; separate stores/materialized views later if needed, kept in sync via outbox events + idempotent consumers). Benefits: independent scaling, optimized schemas, security (write perms isolated), separation of concerns, simpler queries. Trade-offs: increased complexity, eventual consistency, messaging challenges (failures/dups/retries). Use Transactional Outbox (`[[Big Data]]`) + idempotent consumers. **Not** for simple CRUD where unnecessary — apply where read/write asymmetry or collaboration exists. `[[QA DevOps Docs]]`. 
- **PostgreSQL** `users/cases/reviews/audit/model_versions`; **Redis** cache + rate-limit + **Celery broker**; **Celery + Redis** async orchestrator; **outbox→Kafka** app-level `[[Big Data]]`; **no Channels/async views/ASGI required**; optional **ASGI Uvicorn/Daphne + Gunicorn**; WSGI+Gunicorn default. **L3 thread-pool fallback**. 
- **Orchestrator unchanged**: ordered; **red flags first/override**; **deterministic fusion** `ADR-0004`; persisted **state machine** `CREATED, INPUT_READY, ASR_RUNNING, NEEDS_CONFIRMATION, TRIAGE_RUNNING, IMAGING_RUNNING, NEEDS_REUPLOAD, EMERGENCY, REPORT_PENDING, REPORT_READY, DOCTOR_REVIEW, VALIDATED, FAILED`; **EMERGENCY→SAMU 190** configurable; partial results; **idempotent/cached** input hash+versions+pipeline; **retries+FAILED+manual retry**; **full audit who/what/when/version** + doctor actions. 
- **Doctor review**: queue for the real doctor; `DOCTOR_REVIEW→VALIDATED`; signature+final label, including medicine confirmation; event→`[[Big Data]]`; **OCR S4-19**; rejection. 
- **Sprint 0**: repo/CI/contracts/compliance; secrets hygiene. **S4** Django + DB + Celery + fusion + review. **S6** integration `[[Big Data]]`. 

## Mobile (React Native; Mobile track; S5; `mobile`)

- **React Native + Expo**; SDK58 `expo-av`→`expo-audio`; starts once **S0-06 mock API**; patient+doctor; **voice recorder**; **scan/upload**; **transcript confirm/edit** (mandatory ASR); text fallback; follow-ups; urgency; **SAMU 190**; emergency; "possible causes…"; never diagnosis; `NEEDS_REUPLOAD` + reason; doctor queue/validation; **attribution About**; **no PII logs**; **offline unspecified**. `[[Clinical AI - ML]]`.
- **Architecture = Feature-Sliced Design (FSD)** (decided user, 2026-11-29; ADR-0007; `AGENTS.md` stack). Layers top→bottom: **app** (routing/entrypoints/providers/global styles) → **processes** (deprecated; avoid; fold into features/app) → **pages** (screens/activities) → **widgets** (discouraged; prefer pages/features/shared) → **features** (reused product interactions bringing business value) → **entities** (business entities: user/case/report/…) → **shared** (ui kit, api client, lib, config, i18n, routes). Slices partition by business domain; segments by purpose (`ui`, `api`, `model`, `lib`, `config`). **Import rule:** a slice imports only slices on layers strictly below; `app` & `shared` are layer+slice (segments import freely). Cross-entity references via `@x` notation. Public API per slice (index). Lint with Steiger; folder generators. Adopt incrementally.
- **TDD tests mandatory** (decided user, 2026-11-29). Red→green→refactor; tests first for every slice/feature/entity; Jest/Vitest + React Native Testing Library; contract tests vs frozen OpenAPI mock; coverage gate in CI; no skipped tests without reason; tests live beside slices (`__tests__` or co-located `.test.tsx`). Safety non-regression (under-triage + red-flag recall) covered by tests. `[[QA DevOps Docs]]`. 

## Sprints

**S0** contracts/CI · **S1-S4** models+backend · **S5** app · **S6** data loop · **S7**. **Platform** S4→S6; **Mobile** S5→S7. **M1 walking skeleton** mock models→report→validate→DB. `[[QA DevOps Docs]]`. 

## QA handoff (`[[QA DevOps Docs]]`)

**pytest-django**+**factory_boy**; DRF test client; `TransactionTestCase`; contract vs mock; `manage.py check`; `makemigrations --check`; migrations; `django-silk` optional; coverage; CI; **DoD**; no secrets/PII; docs+OpenAPI; adapter contract. 

## Boundary

Development owns contracts/runtime/UX/audit; **not** model pick; not Big Data engineering; not clinical safety. 

## Open / `TBD`

`01-decisions.md`; sprint-4; S4 Flask→Django ticket edits; imaging; `ADR-0004`; `model_versions`; event contract; offline; mobile OS; security hardening; monitoring; hosting; budget. `[[MedTriage-TN MOC]]`.
