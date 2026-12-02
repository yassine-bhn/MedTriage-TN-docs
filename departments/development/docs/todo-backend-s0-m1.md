# Todo — Backend S0 + M1 (subagent-driven)

Plan: `docs/superpowers/plans/2026-11-30-backend-s0-m1.md`. Sequential tasks (dependency chain). Parallelism: use parallel **read-only** reviews; **never** parallel implementers (conflicts; per skill). No commits. No PII. `proposal`.

Env: Python 3.13.7; **Django not installed**; **pytest not installed**; no real data.

- [x] T1 Project scaffold + test harness + env hygiene
- [x] T2 Frozen OpenAPI + event schemas + contract tests (no PII)
- [ ] T3 Custom user + JWT + roles + object perms + security
- [ ] T4 Persistence + migrations + PostgreSQL + makemigrations check
- [ ] T5 Model adapter + registry (no hard-coded; imaging fixed; TBD)
- [ ] T6 Red-flag deterministic YAML + red-flag-first + no-ML override
- [ ] T7 Persisted 14-state machine
- [ ] T8 CQRS commands + queries + atomic outbox + idempotency
- [ ] T9 Ordered orchestrator + deterministic fusion + partial + EMERGENCY→SAMU 190
- [ ] T10 Full audit (no PII)
- [ ] T11 Doctor review DOCTOR_REVIEW→VALIDATED + FAILED retry
- [ ] T12 Transactional outbox + idempotent consumer (no Kafka prod)
- [ ] T13 M1 synthetic walking skeleton + safety non-regression
- [ ] T14 CI + full checks + docs + no-PII/no-secrets + _project provenance

Reviews per task: spec compliance (development-reviewer) → quality (development-reviewer) + clinical safety (safety-reviewer). No commit. Human needs-human unchanged.
