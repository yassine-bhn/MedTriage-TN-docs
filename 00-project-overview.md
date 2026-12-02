# 00-project-overview.md — MedTriage-TN

> Materializes the missing `00-project-overview.md` referenced by `[[med]]`. **Source of truth order:** `[[01-decisions]]` (wins) → `[[datasets]]` / `[[models]]` → `[[med]]`. `vision/` stays the historical source. **Owner decision (user, 2026-12-02):** real doctor, real patients, real clinical data.
> Source: `vision/med.md` §1–§12 + `[[MedTriage-TN MOC]]`. Corrections live in `[[01-decisions]]` §1, §2, §4, §5, §7.

## What we are building

**MedTriage-TN**: clinical **triage + imaging support** for **Tunisian-Arabic (Derja) / French / code-switch**, used by a **real doctor** with **real patients**. Training uses **real medicines**, **real clinical pictures**, and **real chest X-rays**. The patient sees **"possible causes to discuss with a doctor" / "findings for the doctor to review"**; the doctor confirms the report, including medicine output; always urgency + emergency **SAMU 190**. **`DOCTOR_REVIEW→VALIDATED`.**

1. **Triage by voice or text.** Patient describes problem (Derja/French/mix) → transcript (patient confirms/edits; `NEEDS_CONFIRMATION`) → structured symptoms → urgency + recommended specialty + *possible* causes + follow-up questions. Example: stomach ache → Gastroenterology, routine urgency, possible causes for the doctor, 2–3 follow-ups. 
2. **Imaging analysis.** Upload/scan → image check (`image_quality_gate`; `NEEDS_REUPLOAD` + reason) → findings with **calibrated confidence** + **heatmap (Grad-CAM)**. **Imaging target is real chest X-rays**, plus **real clinical pictures** (`[[01-decisions]]` §4). 
3. **Orchestration.** One orchestrator runs right models in right order, **deterministic fusion** into a **case report**, routes to doctor. 
4. **Doctor validation → learning loop.** Doctor validates/corrects → event Kafka → HDFS/HBase → Spark retraining dataset → retrain → **gated promotion (Sprint 6 only)** no regression under-triage + red-flag recall.

**Users:** real patient · real doctor · admin/ML. **Out of scope v1:** video consults, payments, EHR, multi-modal 3D, brain MRI, bone stretch. Staffing is the existing department tracks plus the real doctor.

## Backend correction

**Django 5.x + DRF + JWT + Celery + Redis + PostgreSQL** (user correction), **not Flask** (`med.md` says Flask; source unedited; `[[01-decisions]] §2`, ADR-0001). 

## Architecture

**React Native + Expo (SDK58; expo-av→expo-audio)** app on **iOS and Android** → **HTTPS + JWT** → **Django API**; **PostgreSQL** users/cases/reviews/audit/model_versions; **Redis** cache + rate-limit + **Celery broker**; **Celery + Redis orchestrator** (L3 thread-pool fallback); **model slots adapters + registry active version** (names frozen in `[[01-decisions]]` §5; nothing hard-coded); **OpenAPI frozen contract + mock** (M0, S0-06); outbox→**Kafka**; **Backend architecture = CQRS** `https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs` (ADR-0008; commands=business tasks mutate state via handlers+domain/validation, possibly async Celery/outbox→Kafka; queries=read-only DTOs/projections no domain logic; separate read/write models; eventual consistency; Transactional Outbox + idempotent consumers; apply where read/write asymmetry/collaboration exists; not simple CRUD); Spark Structured Streaming + batch → **HDFS Parquet** + **HBase**; model registry **HF Hub + model_versions**. **Optional `lite` profile**; **L4 thin slice**. **no Channels/ASGI required**; WSGI+Gunicorn default. `[[01-decisions]] §3`. 

**Persisted state machine:** `CREATED, INPUT_READY, ASR_RUNNING, NEEDS_CONFIRMATION, TRIAGE_RUNNING, IMAGING_RUNNING, NEEDS_REUPLOAD, EMERGENCY, REPORT_PENDING, REPORT_READY, DOCTOR_REVIEW, VALIDATED, FAILED`. `EMERGENCY→SAMU 190`. 

**Orchestration:** rules first/override; confidence-aware; partial results; replaceable models; idempotent/cached (input hash + versions + pipeline); auditable. `[[01-decisions]] §3`.

## Model slots (`[[models]]`, `candidate`, nothing verified)

`imaging` (real chest X-rays; ONNX; Grad-CAM) · `clinical_pictures` · `medicines` · `asr` · `image_quality_gate` · `burned_in_id_check` (S1-15) · `symptom_extractor` · `triage_router` (rules→learned S4-14→S6-19) · `conditions_ranker` · **fusion deterministic, no card** · **red-flag rules not ML**. `[[01-decisions]] §5`. Candidates `[[01-decisions]] §6`. 

## Data strategy + safety (`[[datasets]]`, nothing verified; S0-11)

**Real patients, real doctor actions, real medicines, real pictures, and real X-rays** are the training and operating data, stored in the data platform. `.env` and API tokens stay out of git. Record the licence stated by each source. Splits are patient/source/cluster; **leakage + de-dup log before any metric**. `[[01-decisions]] §7`.

**Rules before models.** Red-flag **deterministic YAML**, reviewed by the real doctor, no ML, overrides ML; `reviewed_by` signed by that doctor. **Under-triage rate** + **red-flag recall** are the headline metrics. **SAMU 190** (197/198). The doctor confirms the report. `[[01-decisions]] §8`.

## Conventions (`[[med]] §8`, `[[01-decisions]] §9`, `[[QA DevOps Docs]]`)

- **Ticket template**; IDs `S{sprint}-{nn}`; branch `feat/S…`; commit `S…: …`; labels; **P0/P1/P2**. 
- **1 SP ≈ 1.5–2h**; **~8–10 SP/person/wk**; **>8 split**; ranges; `blocked` if data/licence unknown. 
- **Definition of Ready**; **global Definition of Done** (acceptance+demo; tests+green+review; docs `docs/ README ADR OpenAPI` Word current; `.env` and API tokens out of git; ML metrics+CI+config+seed+command+card; safety non-regression).
- **CI** is `.github/workflows/ci-development.yml`: green; ≥1 review; contract tests; mock API; `manage.py check`; `makemigrations --check`; pytest-django; mobile Jest, `tsc`, steiger.
- **Reproducible** data version+config+seed+command+env; not re-runnable→not registered. 

## Sprints (S0–S7; reconstructed, not verified; sprint files were missing)

`docs/sprints/sprint-0-foundations.md` · `sprint-1-xray-model.md` (real chest X-rays) · `sprint-2-voice-asr.md` · `sprint-3-triage-nlu.md` · `sprint-4-backend-orchestrator.md` (**Django**, not Flask) · `sprint-5-mobile-app.md` · `sprint-6-data-platform-retraining.md` · `sprint-7-integration-demo-release.md`. 

Source `med.md` §6 totals (record; reconstructed subset not complete): S0 23/6/0 · S1 37/19/8 · S2 34/19/5 · S3 54/18/10 · S4 62/14/10 · S5 61/18/13 · S6 57/16/10 · S7 38/11/3 · **Total 366 P0 / 121 P1 / 59 P2 (546)**. Weeks 1/2/2/3/3/3/3/2. Scrum records `_project/scrum-master/sprints/`. 

## Tracks + milestones + levers

**Tracks after S0:** ML (S1→S2→S3→S6-09/11) · Platform (S4→S6) · Mobile (S5, needs S0-06→S7). **Departments functional** `[[Product]]`. **M0 contracts+CI · M1 walking skeleton · M2 real models on real data · M3 data loop · M4 release**. Rough P0 durations in `med.md` §7 are source notes. Staffing is the existing department tracks plus the real doctor. **Scope levers L1–L5** `[[01-decisions]] §9`. Production platform is Kafka + Spark + HDFS + HBase; `lite` is local dev. 

## Original brief → coverage (`med.md` §10)

Patient+doctor GUIs S5-* · data cleaning S1-03/S2-04/S2-07/S3-05/S6-14 · OCR S1-15/S4-19 · doctor validates S4-12/S5-11 · doctor recommendation S4-14→S6-19 · prediction + (Django) S1–S4 · scan + retrain S5-08+S6-* · hybrid DB + warehouse S4-02/S4-11/S6-* · demo S7-10 · GitHub S7-07 · HF model S7-08 · Word dataset+subject S7-09. 

## Resolved (user, 2026-12-02)

1. Staffing is the existing department tracks plus the real doctor (~2h/sprint on safety sign-off). 2. Production is Kafka + Spark + HDFS + HBase; `lite` is local dev. 3. Imaging is real chest X-rays plus real clinical pictures (`[[01-decisions]]` §4). 4. The real doctor signs red-flag rules, KB-01, wording, and SAMU 190. Slot names, G0/G2/G3, and the promotion owner are in `[[01-decisions]]` §5 and §8. 

## Planning workspace (this session)

Project-manager `_project/` + scrum-master `_project/scrum-master/`; `docs/`; `docs/adr/`; `docs/sprints/`; `docs/planning/`; `01-decisions.md`; `AGENTS.md`; feature `departments/product/feat-departement-*`. **`vision/` unedited. Real clinical data is in scope. `.env` stays out of git.**

---
*`[[MedTriage-TN MOC]]` · `[[01-decisions]]` · `[[med]]` · `[[datasets]]` · `[[models]]`.*

**Mobile (React Native + Expo; SDK58 expo-audio): Feature-Sliced Design (FSD)** `https://fsd.how/docs/get-started/overview/` (ADR-0007; layers App→Processes(deprecated)→Pages→Widgets→Features→Entities→Shared; slices by business domain; segments ui/api/model/lib/config; import rule below-only; `@x`; public API; Steiger; incremental). **TDD tests mandatory** (red→green→refactor; pytest-django backend; Jest/Vitest + React Native Testing Library mobile; contract tests vs OpenAPI mock; coverage; safety non-regression; `[[QA DevOps Docs]]`). `01-decisions §13/§14`, `[[AGENTS]]`.
