# Milestones & Tracks — `feat-departement-product`

- **M0 (S0):** Contracts & CI — repo, CI, OpenAPI + mock (`S0-06`), frozen event contract v1 (`S0-05`), `01-decisions`, `S0-11` licences.
- **M1 (S4/S5):** Walking skeleton — FSD mobile → frozen OpenAPI Django API (CQRS + mock model adapters behind registry) → deterministic fusion → `DOCTOR_REVIEW→VALIDATED` → PostgreSQL + outbox (`S4-23`).
- **M2 (S1–S4):** Real models wired behind slot adapters (`imaging` target `blocked`/`needs-human`, `asr`, `symptom extractor`, `triage router`, `conditions ranker`, red-flag YAML first).
- **M3 (S6):** Data loop — outbox → Kafka → HDFS/HBase → Spark retraining dataset → retrain → Sprint-6 gated promotion (`ADR-0005`, `G3`).
- **M4 (S7):** Demo-ready — E2E integration, QA, safety non-regression, GitHub (`S7-07`), HF model (`S7-08`), Word deliverable (`S7-09`), Demo (`S7-10`).

**3 parallel tracks after S0 (`F-PROD-02`):** `ML` (`S1→S2→S3→S6-09/11`), `Platform` (`S4→S6`), `Mobile` (`S5→S7`, blocked until `S0-06`). See `docs/planning/roadmap.md` and `docs/planning/scope-and-levers.md`. `proposal`; nothing verified.
