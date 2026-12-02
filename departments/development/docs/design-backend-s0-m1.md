---
tags: [department/development, design, proposal, backend/django]
status: proposal
verified: false
---

# Backend design — S0 foundations + M1 walking skeleton (MedTriage-TN)

**`01-decisions.md` wins → `vision/datasets.md` → `vision/models.md` → `vision/med.md`.** `AGENTS.md`. **Not a medical device; study/demo; no diagnosis; no clinical deployment; no real patient data; no PII/secrets/raw audio/patient images; not legal advice.** `proposal`; `TBD`→replace; `DEFAULT` vetoable; `needs-human`. No model pick; no clinical/legal/licence invention. No commits/publish.

## Understanding summary
- Build backend for MedTriage-TN (Derja/French/code-switch; doctor always in loop; `DOCTOR_REVIEW→VALIDATED`; `EMERGENCY→SAMU 190`).
- Django 5.x + DRF + JWT + Celery + Redis + PostgreSQL (not Flask); CQRS (ADR-0008); transactional outbox→Kafka later (S6 `needs-human`); TDD mandatory; frozen OpenAPI + mock + contract tests; nothing hard-coded.
- Ordered orchestrator; red flags first/override; deterministic fusion (ADR-0004); persisted 14-state machine; partial results; idempotent cached; retries + `FAILED` + manual retry; full audit; adapters + registry; `imaging` fixed; other slots `TBD` until G0.
- Scope: S0 + M1 synthetic walking skeleton, non-clinical. Blocked `needs-human` unchanged.

## Assumptions (explicit)
- Synthetic data only; mock adapters; no real models; no production; no clinical/legal/licence claims.
- `reviewed_by: pending`; red-flag rules clinician-reviewed later; no ML in red-flag path.
- Execution subagent-driven; no commits; stay in `departments/development/**`.

## Architecture
```
departments/development/backend/
  manage.py
  medtriage/            # settings, urls, wsgi/asgi, env (no secrets committed)
  accounts/             # custom user, JWT, roles patient/doctor/admin-ml, object perms
  cases/                # write model, aggregate
  orchestrator/         # ordered steps, persisted 14-state machine, idempotency
  fusion/               # deterministic fusion; red-flag YAML (no ML)
  adapters/             # model slot adapters + registry (mock); imaging fixed; slots TBD
  review/               # doctor queue; DOCTOR_REVIEW->VALIDATED; audit
  audit/                # who/what/when/version; no PII
  outbox/               # transactional outbox; idempotent consumers; no PII; Kafka S6
  contracts/openapi/    # frozen OpenAPI source-of-truth
  contracts/events/     # event schemas schema_version; FUSION_RESULT/DOCTOR_VALIDATED; no PII
  mock/                 # contract mock server
  tests/                # contract, safety non-regression, no-PII
```

## CQRS
Commands (mutate via handler + domain validation + invariants; possibly async Celery + outbox): `SubmitCase`, `ConfirmTranscript`, `ReuploadImaging`, `ValidateReport`, `RejectReport`, `RetryFailed`. Queries: read-only DTOs/projections; no domain logic. Single store first; separate read models later via outbox + idempotent consumers. Not forcing CQRS on simple CRUD. Atomic command + state + outbox.

## Persisted state machine (14)
CREATED, INPUT_READY, ASR_RUNNING, NEEDS_CONFIRMATION, TRIAGE_RUNNING, IMAGING_RUNNING, NEEDS_REUPLOAD, EMERGENCY, REPORT_PENDING, REPORT_READY, DOCTOR_REVIEW, VALIDATED, FAILED (+ documented transitions; no silent skipping; `EMERGENCY→SAMU 190`; `DOCTOR_REVIEW→VALIDATED`; `FAILED` manual retry).

## Safety invariants
Rules before models; red-flag deterministic YAML clinician-reviewed no-ML override every ML output; confidence-aware routing low→human; partial results valid; no diagnosis; wording "possible causes to discuss with a doctor"/"findings for the doctor to review"; always urgency + emergency SAMU 190 (configurable; clinician-confirmed; 197/198); no prescriptions/dosages v1; under-triage + red-flag recall safety non-regression; synthetic tests ≠ clinical safety.

## Data protection
No real patient data; no PII in events/logs; pseudonymous IDs; `.env` not committed; `ALLOWED_HOSTS`; `DEBUG=False`; parameterized ORM; JWT secure storage; CORS/CSRF/XSS; secrets env. Tunisian Organic Law 2004-63; INPDP; sensitive health; cross-border regulated; `needs-human`. No DICOM patient data v1; de-id if later; burned-in detection `needs-human`; volunteer voice local-only eval-only never uploaded.

## Contracts + events
Frozen OpenAPI (`schema_version`; JWT; roles; 14 states; no PII; `model_versions`; `imaging` fixed). Events `schema_version`; types `FUSION_RESULT`, `DOCTOR_VALIDATED`; no silent drop + DLQ; `needs-human`. No invented contracts clinical content.

## Model adapters
Adapter + registry active version per slot; registered before adapter; `imaging` fixed; other slot names `TBD` until G0; mock; no hard-coded model; no promotion outside Sprint 6 / ADR-0005; `blocked` if licence unclear; no invented licences; attribution.

## TDD
Contract-first; red→green→refactor; pytest-django + factory_boy + DRF test client + `TransactionTestCase`; command/query tests; contract vs mock; no-PII; safety non-regression; `manage.py check`; `makemigrations --check`; `migrate`; no skipped tests w/o reason; coverage gate; CI green; ≥1 review.

## M1 walking skeleton (synthetic)
mock models → report → doctor validate → DB; red flag first; partial results; `NEEDS_CONFIRMATION`; `NEEDS_REUPLOAD`; no real data; no clinical output; no diagnosis.

## Blocked / needs-human (unchanged)
`ADR-0002` imaging target+dataset+split+`NEG-05`; `ADR-0004` clinician sign-off + red-flag/KB-01 + wording + SAMU; `ADR-0005` promotion/Sprint6 + first owner + G3; `ADR-0006` legal/INPDP + Organic Law 2004-63; G0 slot names; G2; G3; `KB-01`; `SYN-01/02`; `ASR-LOCAL-01`; licences S0-11; Kafka/S6; HBase/Spark vs lite; team/tracker; mobile; `TBD`/`DEFAULT` veto; no `verified`.

## Decision log
- See chat; key decisions recorded here. `01-decisions.md` not edited; `vision/` unedited; `_project` append-only; no `SC#`/`CH#` invented.

## Related
`docs/superpowers/plans/2026-11-30-feat-departement-development.md`, `departments/product/feat-departement-development/features/F-DEV-01..14`, `01-decisions.md`, `AGENTS.md`.
