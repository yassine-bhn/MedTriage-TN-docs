# Big Data Strategy S0 Foundation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Start Big Data + Development collaboration with a proposal-only S0 data-strategy foundation: professional naming, frozen event contract v1 fields, synthetic-only warehouse skeleton, cleaning + quality gates, governance, and all-model readiness requirements.

**Architecture:** Big Data owns data platform + governance + reproducible synthetic data + retraining gate mechanics; Development owns frozen OpenAPI/event contract + app events + transactional outbox + audit plumbing + PostgreSQL persistence; Clinical AI/ML owns model choice/training/metrics; Clinical Safety/Compliance + human clinician/legal own sign-off; QA DevOps Docs owns steward format/CI/DoD/no-PII checks. First slice is `lite` synthetic-only; production outbox→Kafka + Spark/HDFS/HBase remains planned `needs-human`, not implemented.

**Tech Stack:** Existing MedTriage-TN stack: Django 5.x + DRF + JWT + Celery + Redis + PostgreSQL (not Flask); CQRS ADR-0008; frozen OpenAPI + mock; JSON Schema Draft 2020-12 event contract v1; raw→staging→marts warehouse; dbt-style staging/marts + tests when implementation starts; Spark/Kafka/HDFS/HBase production scaffold not enabled in S0 `lite`; nothing hard-coded; no real patient data; no PII/secrets.

**Spec:** This plan is itself the S0 data-strategy spec; source precedence `01-decisions.md` → `vision/datasets.md` → `vision/models.md` → `vision/med.md`; `01-decisions.md` wins; `vision/` unedited; `proposal`, nothing `verified`; `TBD`→replace; `DEFAULT` vetoable; `needs-human`; not a medical device; never diagnosis; no clinical/legal advice; no prescriptions/dosages v1; no real patient data; `EMERGENCY→SAMU 190` configurable clinician-confirmed (197/198); `DOCTOR_REVIEW→VALIDATED`; rules before models; doctor always in loop.

## Global Constraints

- `01-decisions.md` wins; `vision/` unchanged; no silent scope changes; no rewriting history; `proposal` vs `verified`; `TBD`→replace; `DEFAULT` veto; `blocked`; `needs-human`; nothing invented.
- **No real patient data v1; no PII; no secrets; no raw audio; no patient images; no real signature; no real-world identifiers; no PII in code/logs/fixtures/git/notes/events; `.env` not committed; pseudonymous only.**
- Synthetic-only first: **SYN-01** + **SYN-02**; generator + seed + schema recorded; `synthetic=true`; `no_real_patient_data=true`; no real patient data on Kaggle/Colab/HF or foreign platforms.
- **No clinical deployment; not a medical device; never diagnosis; no prescriptions/dosages v1; possible causes to discuss with a doctor; findings for the doctor to review; doctor always in loop; `DOCTOR_REVIEW→VALIDATED`.**
- **Rules before models; deterministic clinician-reviewed red-flag YAML no ML override; `reviewed_by: pending`→clinician signs; `EMERGENCY→SAMU 190`; `SAMU 190` configurable + clinician-confirmed; `EMERGENCY` → SAMU 190; `DOCTOR_REVIEW→VALIDATED`.**
- **Safety non-regression; headline under-triage rate + red-flag recall; no regression on promotion; metrics+95% CI; calibration; no invented metrics; `proposal`, `TBD`, `blocked`, `needs-human`.**
- **DICOM de-identified; burned-in identifier detection; no real patient images; no raw audio; no PII in logs/git/fixtures; `ASR-LOCAL-01`; volunteer voice local-only + eval-only + never uploaded/trained/shared; no paths/filenames for volunteer; only local-weight models may hear volunteer audio.**
- **Licence + attribution recorded; look before fetch; unknown/incompatible licence → `needs-human`; `S0-11`; no invented licences; nothing hard-coded; model registered before adapter; `imaging` slot fixed; other slot names `TBD` until G0; no model promotion outside Sprint-6 `ADR-0005`; first promotion owner `needs-human`; G3 ≥1 promoted + ≥1 rejected; clinical + legal `needs-human`.**
- **Tunisian Organic Law No. 2004-63 (27 Jul 2004); INPDP; sensitive health data; cross-border transfer regulated; keep real personal data off foreign platforms; not legal advice; `needs-human`.**
- Producer/auditor separate; Big Data + Development collaboration not model pick; no clinical sign-off by Big Data; no legal advice by Big Data; QA steward format; no secrets.

## Review Focus

- No PII / real patient data slips into raw, staging, marts, events, model registry, notes, logs, or fixtures; `subject_id` / `case_id` / `doctor_id` remain pseudonymous; no raw audio / patient images; no secrets; no burned-in identifiers.
- Event schema drift / silent drops: `schema_version="1.0"`, `event_type∈{FUSION_RESULT,DOCTOR_VALIDATED}`, required fields present, no extra PII, `event_id` idempotent dedup, rejected + DLQ, no silent drop, outbox→Kafka not app→Kafka direct.
- Frozen contract vs model readiness: no model is hard-coded; `imaging` fixed; other slot names `TBD` until G0; no promotion; no clinical/legal/licence silent resolution.
- Warehouse grain / fan-out: every table states one-row-per-X; no mixing grains; no business logic in raw; conformed dims; no double counting; no silent stale data.
- Cleaning correctness: raw immutable; privacy minimization at ingest; idempotent re-run; exactly-once effect; late/duplicate/out-of-order handling; event time vs processing time; no business-logic discard on ingest; no silent failure.
- Data quality dimensions: freshness, volume, uniqueness, nullity, referential integrity, distribution, reconciliation; loud failure; no publishing untrusted data; no fixing in dashboard.
- Safety semantic errors: wrong field meaning, excluded segment, dropped join rows, red-flag override, low-confidence→human, `EMERGENCY→SAMU 190`, `DOCTOR_REVIEW→VALIDATED`, no diagnosis; safety non-regression under-triage + red-flag recall.
- Collaboration boundary violations: Big Data editing Development-owned contract/app; Development picking model; Big Data making clinical/legal decision; QA-owned steward fields renamed; `vision/` edited; `01-decisions` ignored.

## Professional Naming Conventions

- **Case:** `snake_case` for JSON fields, slot names, table names, column names, dataset IDs, registry keys, file-local identifiers; `UPPER_SNAKE_CASE` for event types; `PascalCase` only for human document titles; no spaces in machine names; no `camelCase` in contracts.
- **Stable two-word+ names:** `subject_id`, `case_id`, `doctor_id`, `event_id`, `correlation_id`, `source_id`, `schema_version`, `event_type`, `emitted_at`, `reviewed_at`, `model_versions`, `model_name`, `model_version`, `pipeline_version`, `source_system`, `dataset_id`, `dataset_name`, `dataset_version`, `data_classification`, `licence_name`, `licence_attribution`, `reviewed_by`, `validation_state`.
- **No synonyms:** do not mix `patient_id`, `subject_id`, `user_id`, `member_id`; use **pseudonymous `subject_id`**. Do not mix `review`, `validation`, `approval`; use `validation_state` / `reviewed_by`. Do not mix `modelVersion`, `model_version`, `version`; use `model_version`. Do not mix `schemaVersion`, `schema_version`. Do not mix `eventType`, `event_type`.
- **Frozen names not renamed:** `schema_version="1.0"`, `event_type=FUSION_RESULT`, `event_type=DOCTOR_VALIDATED`, `subject_id`, `case_id`, `source`, `model_versions`, `pipeline_version`, `correlation_id`, `imaging`, `EMERGENCY`, `URGENT`, `ROUTINE`, `UNKNOWN`, `DOCTOR_REVIEW`, `VALIDATED`, `SAMU 190`, `SYN-01`, `SYN-02`, `ADR-0005`.
- **Model slots:** `imaging` **fixed**; other slot names `TBD` until G0. `DEFAULT` professional proposals are vetoable, not frozen: `asr`, `gatekeeper`, `identifier_check`, `symptom_extractor`, `triage_router`, `bone_model_stretch`, `conditions_ranker`. `fusion` is deterministic and **not a model**.
- **Warehouse naming:** keep existing raw directories; model layers `raw`, `staging`, `marts`; staging `stg_<source>__<entity>`, intermediate `int_<entity>__<grain>`, facts `fct_<event>__<grain>`, dimensions `dim_<entity>`, metrics `metric_<name>`, synthetic sources `SYN-01` / `SYN-02`; no `misc`, `tmp`, `final`, `new`, `test` production names; no `patient_id`, `mrn`, `email`, `phone`, `name`, `address`, `dob`, `raw_audio`, `patient_image`, `dicom`, `secret`, `token`, `api_key`.
- **Topics `DEFAULT` not signed:** `metriage.fusion_result.v1`, `metriage.doctor_validated.v1`, `metriage.dlq.v1`; event `schema_version` remains `"1.0"`; exact topic names require Development + Clinical Safety sign-off; existing ADR says `metriage.*.v1`.

## Data Strategy S0 Foundation

1. **Governance first.** One source of truth per fact; metric dictionary; named dataset owner (`unknown`/`TBD` until provided); provenance; licence + attribution; status `candidate→approved→in-use→retired`, `rejected`; no unowned datasets; no shadow spreadsheets; no clinical/legal invention; `needs-human`.
2. **Data contracts before pipelines.** Reuse frozen event contract v1; Development produces app events; Big Data consumes; no app→Kafka direct; transactional outbox; idempotent consumers; no PII; no silent drops; rejected + DLQ; `needs-human`.
3. **Synthetic-only first.** SYN-01 triage synthetic seed + SYN-02 synthetic event stream; no real patient data; no PII; no raw audio/images; no volunteer upload; no real data on foreign platforms; no invented clinical facts; no invented metrics; no invented licence; no clinical validation claim.
4. **Warehouse raw→staging→marts.** raw immutable append-only; staging cleaned/conformed/deduplicated no business logic; marts business-facing; privacy minimization at ingest; no secrets in warehouse; no real patient data; semantic layer defines metrics once; no logic in dashboards.
5. **Cleaning + quality.** deterministic, idempotent, testable transformations; no silent drops; loud failure; rejected data preserved in `data/rejected` or rejected topic; no real patient data in `data/raw`; no PII in logs; quality gates before any metric.
6. **Development collaboration.** named Big Data + Development contacts `unknown`; not editing Development surface; contract tests vs frozen OpenAPI mock + event schema; no model pick by Development; no Big Data clinical/legal sign-off; `01-decisions` + `QA` no-PII checks.
7. **Model readiness.** all models below are **not registered**, **nothing verified**, no champion, no hard-coded model, no real training, no clinical claim; require complete registry + model card + licence + attribution + reproducibility + safety + human gates before any adapter or promotion.

## Frozen Event Contract v1 — Professional Fields

Contract source: `departments/big-data/schemas/events/event-envelope.v1.schema.json`, `fusion_result.v1.schema.json`, `doctor_validated.v1.schema.json`, `metriage_data/events.py`. **Do not change frozen v1 in this slice.** `schema_version="1.0"`, JSON Schema Draft 2020-12, `event_type∈{FUSION_RESULT,DOCTOR_VALIDATED}`, no PII screening, `validate_event`, `is_valid`. No raw audio/patient images; no secrets; no real-world identifiers; pseudonymous only.

### Envelope required (both events)

- `schema_version`: string const `"1.0"`.
- `event_id`: non-empty string; unique; idempotent dedup key; not a real-world identifier.
- `event_type`: `FUSION_RESULT` | `DOCTOR_VALIDATED`.
- `emitted_at`: RFC3339 UTC date-time string.
- `subject_id`: non-empty pseudonymous string; not a patient id; no PII.
- `case_id`: non-empty opaque case key; not a real-world identifier; no PII.
- `source`: non-empty producing component; no PII.
- `model_versions`: object; map slot name → string model version; nothing hard-coded; no PII; `additionalProperties: {type:"string"}`.
- `pipeline_version`: non-empty string.
- `correlation_id`: optional string | null.

### FUSION_RESULT v1 required

- `event_type`: const `FUSION_RESULT`.
- `urgency`: `EMERGENCY` | `URGENT` | `ROUTINE` | `UNKNOWN`.
- `red_flag`: boolean; deterministic red-flag rule fired; overrides every ML output.
- `confidence`: number 0..1.
- `partial`: boolean; partial results valid (e.g. imaging failed but triage delivered).

### FUSION_RESULT v1 optional / allowed

- `red_flag_rules_fired`: string[].
- `specialty`: string | null; suggested; doctor decides; fallback `General medicine`; not diagnosis.
- `possible_conditions`: string[]; possible causes to discuss with a doctor; never `you have X`.
- `symptoms`: string[].
- `imaging_findings`: object[]; findings for doctor to review; not clinically validated; no PII.
- `calibration`: object | null.
- `emergency`: boolean; default false.
- `emergency_number`: string | null; default `"190"`; SAMU 190; configurable; clinician-confirmed.
- `wording`: enum `possible causes to discuss with a doctor` | `findings for the doctor to review`.
- `correlation_id`, `model_versions`, `pipeline_version`, `source`, `subject_id`, `case_id`, `event_id`, `emitted_at`, `schema_version` as envelope.
- envelope `additionalProperties: true` in existing v1, but no PII screening is mandatory; do not add PII fields.

### DOCTOR_VALIDATED v1 required

- `event_type`: const `DOCTOR_VALIDATED`.
- `validated`: boolean const `true`.
- `doctor_id`: non-empty pseudonymous doctor id; no name/PII.
- `final_label`: object; clinician-verified final label; not invented; no PII.
- `validation_state`: const `VALIDATED`.

### DOCTOR_VALIDATED v1 optional / allowed

- `original_prediction`: object | null.
- `corrections`: object[]; structured doctor corrections vs original; no PII.
- `signature`: string | null; opaque signature token; not a real signature/PII.
- `reviewed_at`: date-time string | null.
- envelope fields as above; no PII.
- `DOCTOR_REVIEW→VALIDATED`; `VALIDATED` required for retraining pool; no real patient data; no clinical/legal invention.

## Warehouse + Cleaning Naming

- **Raw:** `raw_<source>__<entity>`; append-only; immutable; no business logic; no secrets; no real patient data; no PII; no raw audio/images; `raw` received data exactly as received except privacy minimization/pseudonymization at ingest required.
- **Staging:** `stg_<source>__<entity>`; cleaned; conformed; consistent types; standardized names; deduplicated; no business logic; `snake_case`; `timestamptz` UTC; pseudonymous IDs.
- **Marts:** `fct_<event>__<grain>`, `dim_<entity>`, `mart_<domain>__<grain>`, `metric_<name>`; business-facing; conformed dimensions; grain stated; no mixed grain; no fan-out; no dashboard-only logic; semantic layer for metrics.
- **Quality checks:** `not_null`, `unique`, `accepted_values`, `relationships`, `freshness`, `row_count_range`, `uniqueness`, `nullity`, `referential_integrity`, `distribution`, `no_pii`, `no_secrets`, `no_real_patient_data`, `reconciliation`, `event_schema`, `no_silent_drop`; fail loudly; no publishing untrusted data.
- **Cleaning:** `stg_*` transformations only; privacy minimization at ingest; no business-logic discard on ingest; no silent drops; idempotent; re-run safe; late/duplicate/out-of-order explicit; event time vs processing time; no aggregate on arrival time when event time available; no silently verified.

## What You Need For All Models

Register each model version before wiring an adapter. `candidate→registered→champion`, rejected kept; no hard-coded model; no promotion outside Sprint-6 `ADR-0005`; no regression under-triage + red-flag recall; metrics+95% CI; calibration; reproducible; clinical + legal + licence + first owner `needs-human`. **No invented values; use `TBD`/`unknown`/`needs-human`.**

| Slot (`DEFAULT` professional name; `TBD` until G0 unless noted) | Purpose | What you need to provide / verify | Data + safety evidence |
|---|---|---|---|
| `imaging` **(fixed)** | imaging findings for doctor review; calibrated confidence; Grad-CAM; ONNX export | model name+version; provider/source URL or commit; weights; base weights; licence + attribution; gated? request date/status; exact imaging target; **ADR-0002 blocked**; model card path; owner; `reviewed_by`; clinical + legal + licence sign-off; no diagnosis wording | no real patient data; DICOM de-identified; burned-in ID detection; no raw patient images; no PII; no secrets; patient/source/cluster split; never random image-level on near-dups; exact + perceptual/embedding near-dup leakage log before any metric; frozen split; source-confound; test-not-used-for-selection; no silently verified; calibration; metrics+95% CI; under-triage + red-flag recall; safety non-regression; ONNX; one free-GPU session; no clinical validation claim; limitation text `Trained on public 2D slices from a few sources; not clinically validated.`; no promotion outside S6 |
| `asr` **(name `TBD` until G0)** | speech→transcript; language + confidence; mandatory transcript confirmation; text fallback | model name+version; provider/source; weights; licence + attribution; gated? request Day 1 + status; base weights; local vs hosted; non-gated fallback; own Tunisian test set; smallest meeting symptom-term recall; adaptation result; model card; owner; `reviewed_by`; clinical + legal + licence `needs-human` | no raw audio stored/logged/uploaded; no PII; no real patient data; `ASR-LOCAL-01`; **volunteer voice local-only eval-only never uploaded/trained/shared; no paths/filenames; only local-weight models may hear it**; Tunisian-Arabic/Derja/French/code-switch; metrics+95% CI; symptom-term recall; no diagnosis; no silent verified; no clinical claim |
| `gatekeeper` **(`DEFAULT`; `TBD` until G0)** | accept/reject image; reason for user | model name+version; source; weights; licence + attribution; gated?; base weights; model card; owner; `reviewed_by`; clinical + legal + licence `needs-human` | no real patient data; no PII; no raw images; DICOM de-identified; burned-in ID; no silent accept; no diagnosis; no clinical claim; no promotion outside S6 |
| `identifier_check` **(`DEFAULT`; `TBD` until G0)** | burned-in identifier detection | model name+version; source; weights; licence + attribution; gated?; base weights; model card; owner; `reviewed_by`; clinical + legal + licence `needs-human` | no PII in outputs/logs; no raw DICOM; no real patient data; no secrets; `S1-15`; no silently verified; no clinical claim |
| `symptom_extractor` **(`DEFAULT`; `TBD` until G0)** | transcript→structured symptoms | model name+version; source; weights; licence + attribution; gated?; base weights; training data IDs+version/hash; split; command/config/seed/hardware/env; metrics+95% CI; model card; owner; `reviewed_by`; clinical + legal + licence `needs-human` | no real patient data; no PII; no raw audio; no diagnosis; no prescription/dosage; Tunisian/French/code-switch; no clinical claim; no silently verified; safety non-regression |
| `triage_router` **(`DEFAULT`; `TBD` until G0)** | symptoms→urgency + doctor queue; rules first; learned later | model name+version; source; weights; licence + attribution; gated?; base weights; training data; split; command/config/seed/hardware/env; metrics+95% CI; model card; owner; `reviewed_by`; clinician sign-off; legal + licence `needs-human` | **rules before models; no ML red-flag override; deterministic clinician-reviewed YAML; `reviewed_by pending→signed`; `EMERGENCY→SAMU 190`; `DOCTOR_REVIEW→VALIDATED`; low confidence→human; no diagnosis; no real patient data; no PII; no silent verified; no promotion outside S6; safety non-regression under-triage + red-flag recall; no clinical claim** |
| `conditions_ranker` **(`DEFAULT`; classical; not a slot card until registered)** | possible conditions to discuss with doctor | model name+version; source; licence + attribution; training data; split; command/config/seed; metrics+95% CI; model card; owner; `reviewed_by`; clinical + legal + licence `needs-human` | no real patient data; no PII; no diagnosis `you have X`; wording `possible causes to discuss with a doctor`; no prescription/dosage; no clinical claim; no silently verified; no promotion outside S6 |
| `bone_model_stretch` **(`DEFAULT`; after G2; `TBD`; not S0)** | fracture findings for doctor review | model name+version; source; weights; licence + attribution; gated?; base weights; training data; split; command/config/seed/hardware/env; metrics+95% CI; calibration; model card; owner; `reviewed_by`; clinical + legal + licence `needs-human`; **G2** | no real patient data; DICOM de-identified; burned-in ID; no raw patient images; no PII; no clinical claim; no diagnosis; no promotion outside S6; not in S0 |
| `fusion` **(deterministic; not a model; no card)** | symptoms + imaging→one urgency | **no model provider/version/licence/weights**; ADR-0004 thresholds; clinician sign-off `needs-human`; owner | no trained model; no model card; no ML red-flag override; no diagnosis; no real patient data; no PII; safety non-regression; no clinical claim; no silently verified |

### Required registry fields for every registered model (`vision/models.md §4` + `ADR-0005`)

`slot`, `model_name`, `model_version`, `lane_and_agent`, `source_url_or_commit`, `licence`, `licence_attribution`, `gated`, `gated_request_date`, `gated_status`, `base_weights`, `training_data_ids`, `training_data_version_or_hash`, `dataset_card_path`, `split_protocol`, `leakage_log`, `training_command`, `training_config`, `seed`, `hardware`, `session`, `environment`, `pipeline_version`, `model_versions`, `metrics_with_95ci`, `calibration`, `safety_metrics_under_triage_rate`, `safety_metrics_red_flag_recall`, `safety_non_regression`, `export_onnx`, `onnx_opset`, `onnx_size`, `cpu_latency`, `known_limitations`, `intended_use`, `out_of_scope_use`, `model_card_path`, `status`, `reviewed_by`, `clinical_signoff`, `legal_licence_signoff`, `owner`, `contact`, `version_date`, `proposal_vs_verified`, `needs_human`. **No real patient data; no PII; no secrets; no invented metrics/licences/provenance/headcount; nothing hard-coded; no clinical/legal advice; not verified.**

### What Big Data needs from Development + you

- Development: frozen event schema confirmation; `model_versions` keys; `model_version` values source; `pipeline_version` value source; `source` component names; `subject_id`/`case_id` pseudonymization scheme; `doctor_id` pseudonymization; `reviewed_at`/`emitted_at` clocks; `correlation_id` scheme; `final_label` schema; `corrections` schema; `original_prediction` schema; `signature` token semantics; outbox table + DLQ; no PII; no raw audio/images; no secrets; `OpenAPI` frozen + mock; contact names `unknown`.
- You / human owners: named dataset owners; named model owners; clinician; legal/INPDP; licence reviewer; first promotion owner; QA steward; exact model names+versions; exact source URLs/commits; weights; licence + attribution; gated access; model cards; real no-real-patient-data synthetic data sources; no invented clinical/legal/licence facts; `needs-human`.
- Clinical AI/ML: model choice/training/metrics; not Big Data; no model pick by Development; no clinical validity claim by Big Data; no silent `verified`.
- Clinical Safety/Compliance: clinical sign-off; wording; safety; `reviewed_by`; `SAMU 190` confirm; legal/INPDP `needs-human`; no legal advice; no clinical claims.
- QA DevOps Docs: steward format `DATASETS`/`MODELS`; CI green; no-PII checks; no secrets; contract tests; DoD; `TBD`→replace; `DEFAULT` veto; `S0-11`; no silently verified.

## Big Data + Development Collaboration Boundary

- **Big Data `[[Big Data]]`:** data platform + governance + retraining + gate mechanics + synthetic + leakage log + no-PII + reproducible; not model choice/training; not clinical safety/wording; not contract authoring app events; not QA steward; no real patient data.
- **Development `[[Development]]`:** Django API + orchestrator + persistence + mobile + frozen OpenAPI + app events + audit plumbing + outbox→Kafka + `model_versions` + `pipeline_version`; not model pick; not Big Data engineering; not clinical safety; not legal; no real patient data; no PII; no secrets.
- **Contract flow:** Development produces `FUSION_RESULT` + `DOCTOR_VALIDATED` to outbox; Big Data consumes; `VALIDATED` retraining pool; no app→Kafka direct; no PII; no silent drop; idempotent; no model hard-coded; `model_versions` + `pipeline_version` required; no clinical/legal invention.
- **CQRS:** commands mutate state via handlers + domain validation + invariants; queries read-only DTOs/projections no domain logic; separate read/write where asymmetry/collaboration; transactional outbox + idempotent consumers; not simple CRUD; `01-decisions ADR-0008`.
- **TDD:** mandatory; red→green→refactor; pytest-django + factory_boy + DRF + TransactionTestCase; contract vs frozen OpenAPI mock; event schema tests; no-PII tests; safety non-regression; coverage; no skipped tests without reason; not run in this planning-only slice.
- **Safety:** no real patient data; no diagnosis; no prescriptions/dosages v1; `EMERGENCY→SAMU 190`; `DOCTOR_REVIEW→VALIDATED`; `FAILED` manual retry; partial results; no silently verified; no clinical/legal advice; `needs-human`.

## S0 `lite` Warehouse Skeleton (Proposal Only)

- `departments/big-data/data/raw`, `data/staging`, `data/processed`, `data/features`, `data/warehouse`, `data/retraining`, `data/synthetic`, `data/rejected`; no real patient data; no PII; no secrets; no raw audio/images; no `.env`.
- Existing `run_streaming_lite.py` → `data/e2e/warehouse` + HBase-like local output; `build_retraining_dataset.py`; `retrain_and_gate.py`; `check_no_pii.py`; `SYN-01`/`SYN-02`; no external Kafka/HDFS/HBase/Spark in `lite`.
- Production `configs/production` Kafka+Spark+HDFS+HBase + `docker-compose.yml` scaffold not verified; `Scope lever L4 thin slice`; `HBase/Spark mandatory?`; RAM `unknown`; versions `TBD`; `needs-human`; no production rollout in S0.
- No code implemented by this plan; no real data; no tests run in this planning-only output; no metrics; no verification; no promotion.

## Multi-Agent Structured Review + Disposition

Sequential review applied in-role; no implementation approval; producer/auditor separate; no clinical/legal verification.

- **Primary Designer:** S0 scope + naming + event contract + warehouse + cleaning + model readiness; no silent assumptions; Decision Log maintained.
- **Skeptic/Challenger:** risks noted: event schema drift; PII leakage; no licence; no real data; no owner; no model card; no safety proof; no reproducibility; `lite` vs production `unknown`; no silent drop; no clinical/legal; no promotion. **Resolution:** keep `proposal`, `TBD`, `needs-human`; no new features; no auto-promotion; no implementation.
- **Constraint Guardian:** performance/scale/reliability/security/privacy/maintenance `unknown`; no invented SLAs; no real patient data; no PII/secrets; no raw audio/images; no secrets in git; no clinical/legal invention; `S0-11`; no promotion; no hard-coded model; `01-decisions` wins. **Resolution:** synthetic-only; no production claim; no verified claim; no PII; no clinical/legal advice.
- **User Advocate:** professional naming; clear contract fields; no silent drops; no confusing synonyms; doctor in loop; no diagnosis; no raw data; `needs-human`. **Resolution:** snake_case; frozen names; no synonyms; no PII; `SAMU 190`; `DOCTOR_REVIEW→VALIDATED`.
- **Integrator/Arbiter:** objections resolved or explicitly rejected; no new features; no implementation; no clinical/legal/licence resolution; no promotion; no `verified`. **Disposition: `APPROVED` for documentation-only S0 planning; NOT approved for implementation, clinical promotion, real data, production release, legal/clinical sign-off, or model promotion.**

## Decision Log

| # | Decision | Alternatives considered | Objections raised | Resolution / rationale |
|---|---|---|---|---|
| D1 | Scope = recommended S0 data-strategy foundation, synthetic-only `lite`, not full S6 retraining | warehouse-only; full Kafka/HDFS/HBase/Spark/retraining; planning-only | full loop too risky; no data/licences/owners; no real data; no clinical/legal | user chose recommended; keep full loop later `needs-human`; no implementation |
| D2 | `01-decisions.md` wins; `proposal`; nothing `verified`; no `vision/` edits | rewrite source; silently resolve conflicts | source conflicts; no verified facts | source precedence; no silent edits; `TBD`/`blocked`/`needs-human` |
| D3 | Professional `snake_case` naming; no synonyms; frozen names preserved | camelCase; display names; renaming `imaging`; `patient_id`; `modelVersion` | `imaging` fixed; other slot names `TBD`; no PII | `snake_case`; `imaging` fixed; `subject_id`; `case_id`; `doctor_id`; `model_version`; `schema_version`; `event_type`; `model_versions`; `pipeline_version`; `validation_state`; `reviewed_by`; no renaming frozen |
| D4 | Reuse frozen event contract v1; no schema changes in S0 | add fields; rename event types; app→Kafka | schema drift; PII; silent drop | `schema_version="1.0"`; `FUSION_RESULT`; `DOCTOR_VALIDATED`; required/optional listed; `validate_event`; no PII; outbox; DLQ; no silent drop; `needs-human` sign-off |
| D5 | Warehouse raw→staging→marts; cleaning idempotent; no business logic on raw; no real patient data | mart on raw; transform on ingest; append-only only; no quality | fan-out; grain; silent stale; PII; no reconciliation | raw immutable; staging conformed; marts grain; semantic layer; quality gates; no silent failure; no real patient data |
| D6 | Big Data + Development boundary preserved | Big Data edits app; Development picks model; Big Data clinical/legal; QA renames steward | boundary violations | separate responsibilities; contract tests; no model pick; no clinical/legal; `01-decisions`; no silent scope |
| D7 | All models require registry + model card + licence + attribution + reproducibility + safety + human gates | no card; no licence; auto-promote; no metrics; no reproducibility | `imaging` blocked; G0/G2/G3; no owner; no clinical; no legal; no licence | no hard-coded; `imaging` fixed; other slots `TBD`; no promotion outside S6 `ADR-0005`; `reviewed_by`; `needs-human`; no invented metrics |
| D8 | `imaging` fixed; ADR-0002 blocked; no imaging target chosen | chest X-ray vs brain-MRI; `NEG-05`; no review | `01-decisions §4` conflict | not resolved; `blocked`; `needs-human`; clinical + legal + licence review |
| D9 | No real patient data/no PII/no secrets/no raw audio/no patient images; no real data on foreign platforms; no legal advice | real data; volunteer upload; `patient_id`; logs with PII | INPDP; Organic Law 2004-63; sensitive health; cross-border | no real data; pseudonymous; DICOM de-id; burned-in; `ASR-LOCAL-01`; volunteer local-only eval-only; no secrets; `needs-human`; not legal advice |
| D10 | No diagnosis; rules before models; doctor always in loop; `EMERGENCY→SAMU 190`; `DOCTOR_REVIEW→VALIDATED`; no prescriptions/dosages v1 | diagnosis wording; ML overrides red flags; no doctor; `you have X` | clinical safety | no diagnosis; possible causes; findings for review; deterministic clinician-reviewed YAML; `reviewed_by`; `SAMU 190` clinician-confirmed; `needs-human`; no clinical advice |
| D11 | No promotion in S0; Sprint-6 `ADR-0005` only; no regression under-triage + red-flag recall; G3; first owner | auto-promote; `DEFAULT`; `TBD`; no metrics | promotion gate | no promotion; metrics+95% CI; calibration; safety non-regression; first promotion owner `needs-human`; G3 ≥1 promoted + ≥1 rejected; rejected kept |
| D12 | No clinical/legal/licence facts invented; `S0-11`; `needs-human` | guess licence; guess clinical; guess legal; no provenance | no source/licence; no clinician; no legal | licence + attribution required; `needs-human`; no invented headcount/metrics/clinical/legal; not verified |

## Tasks (documentation-only; TDD required when implementation starts)

### Task 1: Publish professional naming + frozen event contract inventory

**Files:**
- Create: `docs/superpowers/plans/2026-11-30-big-data-strategy-s0-foundation.md`
- Reference (not modify): `departments/big-data/schemas/events/*.schema.json`
- Reference (not modify): `departments/big-data/metriage_data/events.py`
- Reference (not modify): `departments/big-data/docs/decisions/ADR-0001-event-contract-v1.md`

**Interfaces:**
- Consumes: `schema_version`, `event_type`, `event_id`, `emitted_at`, `subject_id`, `case_id`, `source`, `model_versions`, `pipeline_version`, `correlation_id`, `FUSION_RESULT`, `DOCTOR_VALIDATED`, `validate_event`, `is_valid`.
- Produces: naming conventions + event field list for Big Data + Development + Clinical AI/ML + QA; no schema modification; no PII; no implementation.

- [ ] **Step 1: Write a failing contract test first** for `schema_version="1.0"`, `event_type`, required envelope fields, required `FUSION_RESULT` fields, required `DOCTOR_VALIDATED` fields, no PII, `VALIDATED`, `DOCTOR_REVIEW→VALIDATED`, `EMERGENCY→SAMU 190`.
- [ ] **Step 2: Run test to verify it fails** before any schema/pipeline change. Expected: FAIL until existing v1 schemas + no-PII screening are used; no silent acceptance.
- [ ] **Step 3: Implement minimal docs/schema validation** by reusing `validate_event` + `combined_schema`; no renaming; no new event type; no PII.
- [ ] **Step 4: Run test to verify it passes** plus JSON Schema validation. Command when implementation starts: `python -m json.tool departments/big-data/schemas/events/event-envelope.v1.schema.json` + `pytest departments/big-data/tests` + `python scripts/check_no_pii.py .`. Not run in this planning-only output.
- [ ] **Step 5: Commit** `S0: document frozen event contract v1 naming` (no commit performed here; no secrets; no PII).

### Task 2: Define synthetic-only dataset governance + SYN-01/SYN-02 registry

**Files:**
- Create docs only: dataset registry template; SYN-01/SYN-02 dataset-card notes.
- Reference (not modify): `departments/big-data/docs/dataset-cards/SYN-01.md`, `SYN-02.md`, `docs/governance.md`, `vision/datasets.md`, `vision/models.md`.

**Interfaces:**
- Consumes: no real patient data; no PII; `SYN-01`; `SYN-02`; `synthetic=true`; `no_real_patient_data=true`; seed; schema; generator; `S0-11`; `01-decisions §7`.
- Produces: dataset owner/licence/provenance/status/quality/split/leakage requirements; no real data; no invented licence; no verified.

- [ ] **Step 1: Write a failing test first**: reject any dataset missing `dataset_id`, `dataset_version`, `data_owner`, `licence`, `licence_attribution`, `provenance`, `status`, `data_classification`, `no_real_patient_data`, `no_pii`, `split_protocol`, `leakage_log`; reject `patient_id`, `mrn`, `email`, `phone`, `name`, `address`, `dob`, `raw_audio`, `patient_image`, `dicom`, `secret`, `token`, `api_key`; reject real data; reject unknown licence unless `blocked` + `needs-human`.
- [ ] **Step 2: Run test to verify it fails**. Expected: FAIL until registry template + no-PII checks are applied.
- [ ] **Step 3: Implement minimal docs/checks** for SYN-01/SYN-02 only; no real data; no external fetch; no `vision/` edit.
- [ ] **Step 4: Run test to verify it passes** + `python scripts/check_no_pii.py .`. Not run here.
- [ ] **Step 5: Commit** `S0: define synthetic dataset governance`.

### Task 3: Define raw→staging→marts warehouse model + grains + metric dictionary

**Files:**
- Create docs only: warehouse model; naming; grain; metric dictionary; conformed dims.
- Reference (not modify): `departments/big-data/pipelines/**`, `departments/big-data/schemas/warehouse`, `departments/big-data/data`, `departments/big-data/metriage_data/batch.py`, `storage.py`.

**Interfaces:**
- Consumes: `raw_*`, `stg_*`, `fct_*`, `dim_*`, `mart_*`, `metric_*`; `SYN-01`; `SYN-02`; event schema; no real patient data.
- Produces: one-row-per-X grains; no fan-out; no mixed grain; no business logic raw/staging; semantic layer; no logic in dashboard; no PII; no hard-coded values.

- [ ] **Step 1: Write a failing test first**: every table has grain; raw has no business logic; staging conformed/dedup no business logic; mart not built on raw; no mixed grain; no fan-out; conformed dims; no `patient_id`; no real patient data; no silent verified.
- [ ] **Step 2: Run test to verify it fails**. Expected: FAIL until model documented + checks added.
- [ ] **Step 3: Implement minimal docs + staging/mart checks**; no production claim; no code in this slice.
- [ ] **Step 4: Run test to verify it passes**. Not run here.
- [ ] **Step 5: Commit** `S0: define warehouse raw staging marts`.

### Task 4: Define cleaning + quality gates + no-PII checks

**Files:**
- Create docs only: cleaning rules; quality checks; no-PII; rejected/DLQ; idempotency; late/duplicate/out-of-order; event time vs processing time.
- Reference (not modify): `metriage_data/privacy.py`, `metriage_data/streaming.py`, `metriage_data/batch.py`, `scripts/check_no_pii.py`, `docs/leakage-log.md`.

**Interfaces:**
- Consumes: `assert_no_pii`, `find_pii`, `validate_event`, `check_no_pii`, raw/staging/marts, `event_id`, `subject_id`, `case_id`, `doctor_id`.
- Produces: idempotent; re-run safe; no silent drop; no silent stale; no PII; no real data; no secrets; no raw audio/images; loud failure; reconciliation; no clinical claim.

- [ ] **Step 1: Write a failing test first**: duplicate `event_id` idempotent; late/duplicate/out-of-order; event time not processing time; no silent drop; `rejected` preserved; no PII; no secrets; no real patient data; no raw audio/images; no burned-in; no DICOM PII; no silent failure; no stale-as-current; no business-logic discard on ingest; privacy minimization at ingest.
- [ ] **Step 2: Run test to verify it fails**.
- [ ] **Step 3: Implement minimal docs/checks**; no production; no clinical/legal.
- [ ] **Step 4: Run test to verify it passes** + no-PII + event schema + `pytest`. Not run here.
- [ ] **Step 5: Commit** `S0: define cleaning and quality gates`.

### Task 5: Define Development handoff + transactional outbox + CQRS collaboration

**Files:**
- Create docs only: collaboration; contract tests; no-PII; no model pick; no silent scope.
- Reference (not modify): `departments/development/Development.md`, `01-decisions.md`, `departments/big-data/docs/decisions/ADR-0001-event-contract-v1.md`, `docs/adr/ADR-0008.md`.

**Interfaces:**
- Consumes: frozen OpenAPI + mock; `FUSION_RESULT`; `DOCTOR_VALIDATED`; `model_versions`; `pipeline_version`; `correlation_id`; `VALIDATED`.
- Produces: outbox→Kafka; no app→Kafka; idempotent consumers; DLQ; no silent drop; no PII; CQRS; no model pick; no Big Data app edits; no Development Big Data edits; contact `unknown`.

- [ ] **Step 1: Write a failing contract test first** vs frozen OpenAPI mock + event schema; no PII; no app→Kafka; no silent drop; no model hard-coded; `model_versions` + `pipeline_version` required; `VALIDATED` retraining pool.
- [ ] **Step 2: Run test to verify it fails**.
- [ ] **Step 3: Implement minimal docs + contract checks**; no production; no code in this slice.
- [ ] **Step 4: Run test to verify it passes** `manage.py check`, `makemigrations --check`, `pytest`, contract vs mock. Not run here.
- [ ] **Step 5: Commit** `S0: define Big Data Development handoff`.

### Task 6: Define all-model readiness + registry + no-promotion checklist

**Files:**
- Create docs only: model readiness; registry fields; no hard-coded; no licence invention; `needs-human`.
- Reference (not modify): `vision/models.md`, `01-decisions.md`, `departments/big-data/models/registry/model_versions.json`, `promotions.jsonl`, `departments/big-data/docs/decisions/ADR-0005-gated-promotion.md`, `docs/adr/ADR-0003.md`, `docs/adr/ADR-0004.md`, `docs/adr/ADR-0005.md`.

**Interfaces:**
- Consumes: model slots; `imaging`; `asr`; `gatekeeper`; `identifier_check`; `symptom_extractor`; `triage_router`; `conditions_ranker`; `bone_model_stretch`; `fusion`.
- Produces: no model registered; no champion; no hard-coded; no promotion; no clinical/legal; `TBD`/`unknown`/`needs-human`; model card + licence + reproducibility + safety requirements.

- [ ] **Step 1: Write a failing test first**: `imaging` fixed; other slot names `TBD` until G0; no hard-coded model; no promotion outside S6; no `TBD`/`DEFAULT` at promotion; no real patient data; no PII; no raw audio/images; no secrets; no invented licence; no invented metrics; metrics+95% CI; calibration; under-triage + red-flag recall; safety non-regression; no diagnosis; `reviewed_by`; clinical + legal + licence + owner `needs-human`; no silently verified.
- [ ] **Step 2: Run test to verify it fails**.
- [ ] **Step 3: Implement minimal docs + registry checks**; no adapter; no real model; no promotion; no clinical claim.
- [ ] **Step 4: Run test to verify it passes**; no promotion log appended; `model_versions` empty `slots` remains until registered. Not run here.
- [ ] **Step 5: Commit** `S0: define all-model readiness checklist`.

### Task 7: Self-review + handoff + `_project` provenance

**Files:**
- Review this plan against `01-decisions.md`, `Big Data.md`, `Development.md`, `AGENTS.md`, `vision/models.md`, `vision/datasets.md`.
- Append `_project/registers/decisions.md`; update `_project/state.md` if executing in-repo (not done in this planning-only output).
- Reference QA DevOps Docs + Clinical Safety Compliance for review.

**Interfaces:**
- Consumes: `writing-plans` self-review; multi-agent review; no invented `EV#`; `(user,2026-11-30)`; `unknown`; `TBD`; `blocked`; `needs-human`.
- Produces: `APPROVED` documentation-only; not implementation; no clinical/legal/licence; no promotion; no verified.

- [ ] **Step 1: Spec coverage check** — every requirement maps to a task: naming, event contract, warehouse, cleaning, quality, collaboration, all-model readiness, no PII, no real data, no clinical/legal, no promotion, `01-decisions`.
- [ ] **Step 2: Step scan** — no vague `TBD` as closure; every `TBD` explicitly unresolved; no silent assumptions; no code transcript; no invented values.
- [ ] **Step 3: Type/signature consistency** — `schema_version`, `event_type`, `subject_id`, `case_id`, `doctor_id`, `event_id`, `model_versions`, `pipeline_version`, `validation_state`, slot names stable; no synonyms; no renaming frozen.
- [ ] **Step 4: Review Focus test mapping** — no PII; no real data; event schema; no silent drop; no hard-coded model; no promotion; no diagnosis; safety; boundary; no silent verified.
- [ ] **Step 5: Proportion** — plan not several times spec; no code transcript; no implementation.
- [ ] **Step 6: `_project` append-only + provenance** — `R#/CH#/AC#/A#/L#/EV#`; `unknown`; no invented `EV#`; `(user,2026-11-30)`; `01-decisions`; no `SC#`/`CH#` invented; no silent scope change.
- [ ] **Step 7: Final disposition** — `APPROVED` documentation-only; not `verified`; no implementation; no clinical/legal; no model promotion.

## Self-Review

- **Spec coverage:** naming + event contract + warehouse + cleaning + quality + Development collaboration + all-model readiness + no-PII + no real data + no clinical/legal + no promotion + `01-decisions` + `TBD`/`needs-human`; no gap found; no implementation.
- **Step scan:** no empty `TBD` as closure; no silent assumptions; no code transcript; no invented values; no clinical/legal; no verified; no scope changes.
- **Type consistency:** stable `snake_case`, `schema_version`, `event_type`, `FUSION_RESULT`, `DOCTOR_VALIDATED`, `subject_id`, `case_id`, `doctor_id`, `event_id`, `correlation_id`, `emitted_at`, `reviewed_at`, `source`, `model_versions`, `pipeline_version`, `model_name`, `model_version`, `validation_state`, `reviewed_by`, `imaging`, `fusion`; no renaming frozen `01-decisions`.
- **Review Focus:** covered no PII/no real data; event schema no silent drop; no hard-coded model/no promotion; grain/no fan-out; cleaning correctness; safety semantic errors; boundary violations; no silently verified.
- **Proportion:** documentation-only; no implementation; no verified; no clinical/legal/licence; no invented metrics.
- **Disposition:** `APPROVED` for documentation-only S0 planning; NOT approved for implementation, clinical promotion, real data, production release, legal/clinical sign-off, or model promotion.
