# Findings & Decisions

## Requirements
- User `(2026-11-30)`: `feat-departement-development do the sprints of all features needed in this projects ,also fill any planning for the project`.
- `feat-departement-development` is `departments/product/feat-departement-development/`, **not** an available skill ID.
- Interpreted scope: existing **F-DEV-01..F-DEV-14** + S0–S7 + project planning; no new features; no silent scope changes. No code/clinical/production completion claims.
- `proposal`; nothing `verified`; `TBD`->replace; `DEFAULT` veto; `needs-human`; no real patient data; no PII; no secrets; no raw audio; no patient images; no diagnosis; not a medical device; no prescriptions/dosages v1; no clinical deployment; no real patient data v1; no legal advice.

## Source precedence
1. `01-decisions.md` **wins**
2. `vision/datasets.md`
3. `vision/models.md`
4. `vision/med.md`
Plus `AGENTS.md`, `00-project-overview.md`, `MedTriage-TN MOC`, department docs. `vision/` unchanged. `DATASETS.md`/`MODELS.md` not duplicated; canonical `vision/datasets.md` + `vision/models.md`; `_project` append-only; `docs` published; `feat-*` feature scrums. `01-decisions.md` existing **not verified**. Original sprint packs missing; reconstructed sprints are `proposal`, not source-known complete.

## Current project state
- No app code in `departments/development/`; Development says no code exists. Big Data has separate `metriage_data`; not Development app. No git repo. This workspace has planning only.
- Existing `01-decisions.md`, `00-project-overview.md`, `AGENTS.md`, `_project`, `docs`, `feat-departement-development`, ADRs/S0-S7 reconstructed docs.
- `feat-departement-development` already has `features`, `scrums`, `tickets`, `versions`, `release`, `retrospectives`. S0-S7 scaffolds exist. No committed scope; no active sprint; no closed sprint; no invented velocity/dates/owners. `F-DEV-01..14`.
- `_project` provenance: `R#/CH#/AC#/A#/L#/EV#`, append-only; scope `SC#`, changes `CH#`, retro `PI#`, impediments `IM#`, scrum `SC#`, every status/number/estimate `EV#` | `A#` | `(user,date)`, `unknown`. Every session ends updating `_project/registers/decisions.md` + `_project/state.md`.
- `feat-departement-clinical-safety-compilance` typo not renamed. `feat-departement-product` existing.

## Architecture findings
- **Backend** `01-decisions §2`, ADR-0001: **Django 5.x + DRF + JWT (`djangorestframework-simplejwt`) + Celery + Redis + PostgreSQL; not Flask**. `med.md` Flask source not target. **CQRS** `01-decisions §14`, ADR-0008; service layer; thin views; no ML in views. Commands mutate state via command bus/handler + domain validation/invariants; possibly Celery/outbox; queries read-only DTOs/projections; no domain logic; separate read/write models; eventual consistency; Transactional Outbox + idempotent consumers; apply where read/write asymmetry/collaboration exists, not simple CRUD. `PostgreSQL` users/cases/reviews/audit/model_versions; Redis cache/rate-limit/Celery broker; Postgres JSONB; `pgbouncer`; `transaction.atomic`; `ATOMIC_REQUESTS`; `select_related/prefetch_related`; `F/Q`; migrations; custom user; security; no GraphQL required; WSGI+Gunicorn default; L3 thread-pool fallback. 
- **OpenAPI** `01-decisions §3`, F-DEV-07: frozen contract + mock server; M0 S0-06; contract tests; no hard-coded model; nothing verified. 
- **Orchestration** `01-decisions §3`, F-DEV-04: ordered red flags first/override -> ASR->NLU; gatekeeper->imaging; fusion->report->doctor; outbox->Kafka; Celery; partial results; idempotent/cached input hash + model versions + pipeline version; retries + `FAILED` + manual retry; full audit who/what/when/version; no PII in events/logs; pseudonymous event IDs. 
- **Persisted states** `CREATED, INPUT_READY, ASR_RUNNING, NEEDS_CONFIRMATION, TRIAGE_RUNNING, IMAGING_RUNNING, NEEDS_REUPLOAD, EMERGENCY, REPORT_PENDING, REPORT_READY, DOCTOR_REVIEW, VALIDATED, FAILED`. 
- **Fusion** `01-decisions §3`, ADR-0004: deterministic symptoms+imaging -> urgency; no trained model; no card; thresholds ADR-0004; clinical sign-off `needs-human`. 
- **Models** `01-decisions §5`, ADR-0003, F-DEV-09: adapter + registry active version per slot; registered before adapter; nothing hard-coded; `imaging` fixed; other slot names `TBD` until G0; `asr`, gatekeeper, identifier check, symptom extractor, triage router, bone stretch, conditions ranker details; no diagnosis wording. 
- **Doctor review** F-DEV-06, `S4-12`, `S5-11`: queue; validate/correct; rejection; `DOCTOR_REVIEW->VALIDATED`; signature + final label; event; no diagnosis; `needs-human`. 
- **OCR** F-DEV-11: `S4-19`, `S1-15`; burned-in identifier detection; de-identified DICOM; `needs-human`. 
- **Outbox->Kafka** F-DEV-08 `S4-11`, S6 handoff; no app direct Kafka; `VALIDATED` retraining pool; schema_version; no PII; `S4-DATA-*`. 
- **Mobile** F-DEV-12 + `docs/sprints/sprint-5...`: React Native + Expo SDK55 `expo-audio` (not `expo-av`); patient+doctor; **FSD** `01-decisions §13`, ADR-0007. App/Pages/Widgets/Features/Entities/Shared; no Processes; slices; `ui/api/model/lib/config`; imports strictly below; `@x`; public API; Steiger; adopt incrementally. Starts once S0-06. Patient/doctor features; secure JWT; no PII logs; voice recorder; transcript confirm; text fallback; scan/upload; report; followups; emergency SAMU; `NEEDS_REUPLOAD`; Grad-CAM; confidence; attribution; disclaimers; states; retry; offline `TBD`; mobile OS `TBD`. 
- **TDD mandatory** `01-decisions §13/§14`, F-DEV-13, `AGENTS.md`, ADR-0007/0008: red->green->refactor; no production code without failing test first; backend pytest-django + factory_boy + DRF + `TransactionTestCase`; command/query handler tests; mobile Jest/Vitest + React Native Testing Library; contract tests vs frozen OpenAPI mock; coverage gate; no skipped tests without reason; safety non-regression under-triage + red-flag recall. Commands `manage.py check`; `makemigrations --check`; `manage.py migrate`; `pytest`. 
- **Safety** `01-decisions §1/§3/§8`, `Clinical Safety Compliance`, ADR-0004/0005/0006. Not medical device; never diagnosis; no prescriptions/dosages v1; no clinical deployment; no real patient data; doctor always in loop; possible causes to discuss with doctor/findings for doctor; always urgency + emergency; `SAMU 190` configurable + clinician-confirmed; police 197; civil protection 198; rules before models; deterministic clinician-reviewed red-flag YAML no ML override; `reviewed_by pending->signed`; low confidence -> human; transcript confirm; `EMERGENCY->SAMU 190`; `DOCTOR_REVIEW->VALIDATED`; partial results; `FAILED` manual retry; headline under-triage rate + red-flag recall; no regression on promotion. 
- **Data protection** `01-decisions §7`, ADR-0006, Tunisian. Organic Law No. 2004-63 (27 Jul 2004); INPDP; health sensitive; cross-border regulated; no real patient data; public/synthetic/consented; no secrets/PII/raw audio/patient images in git/logs/fixtures/notes; `.env` not committed; pseudonymous; DICOM de-id; burned-in; volunteer voice local-only eval-only never uploaded/trained/shared; no paths/filenames; no upload real data to Kaggle/Colab/HF; no PII in events/logs; license+attribution; gated Day 1; no legal advice. 
- **Reproducibility** `01-decisions §8/§9`, `models.md`, F-DEV-13: data version + config + seed + command + environment; metrics + 95% CI; calibration; model/dataset card; ONNX imaging; fits one free-GPU session; public/synthetic only; not re-runnable -> not registered; no invented metrics. 
- **Promotion** `01-decisions §8`, ADR-0005, F-DEV-09, S6: only Sprint 6; no regression under-triage + red-flag recall; safety non-regression; metrics+CI; calibration; no `TBD`/`DEFAULT` veto; CI+review+no PII+license; first promotion owner `needs-human`; G3 >=1 promoted + >=1 rejected; promotion log; `candidate->approved->in-use->retired` datasets; `candidate->registered->champion->retired/rejected` models; no promotion in other sprints. 
- **Sprints** `01-decisions §9`, `med.md §6`, `00-project-overview`, feature scrums. Hybrid S0-S7/M0-M4 + iterative interiors; 1-week `DEFAULT`, recorded source durations; no active sprint; `proposal`; no invented velocity. 1 SP ~1.5-2h; ~8-10 SP/person/wk; >8 split; ranges; `blocked` if data/licence unknown; DoR + global DoD; no silent scope; `SC#`; no committed capacity. `unknown`. 
- **Features S0** F-DEV-01 Django; F-DEV-07 OpenAPI; F-DEV-09 adapters. 
- **S4** F-DEV-01,02,03,04,05,06,07,08,09,10,11,13,14 + `S4-11`,`S4-12`,`S4-19`,`S4-23`,`S1-15`. F-DEV-11 OCR handoff. 
- **S5** F-DEV-06 + F-DEV-12 + existing `S5-*` mobile. 
- **S6** F-DEV-08 + outbox + retraining; no clinical model promotion for Development. 
- **S7** cross-cutting + docs/release; no clinical verified. 
- **S1/S2/S3** cross-cutting contracts/adapters/partial/no PII; no Development-owned model clinical implementation. 
- `S4-19` OCR, `S4-14`, `S4-19`, `S4-23`, `S5-08`, `S5-11`, `S7-*` preserved known IDs. 
- Scope levers L1 text-first, L2 smaller coverage, L3 thread pool, L4 thin Hadoop slice, L5 simpler viewer; only explicit decision; no silent scope. 
- `M0 contracts+CI`, `M1 walking skeleton`, `M2 real models`, `M3 data loop`, `M4 demo`. 

## Open `needs-human` / `TBD` / `blocked`
- Imaging `01-decisions §4`; ADR-0002 `blocked`; no `NEG-05`; no `KB-01`; no `SYN-*`; no `ASR-*`; no dataset/model verification; no licences; no clinician; no legal; no G0/G2/G3; no first promotion owner; no SAMU confirm; no `reviewed_by`; no team; no tracker; no dates; no budget; no production. 
- `HBase/Spark` vs `lite`; `CQRS` simple CRUD exceptions; eventual consistency; `offline`; mobile OS; accessibility; i18n; `FAILED` semantics; confidence thresholds; output wording; `SAMU`; `security`; `monitoring`; `hosting`. 

## Rejected alternatives
1. Full S0-S7 one-shot implementation: no code/data/licenses/clinician/legal; unsafe; no TDD. 
2. Flask: source not target; Django. 
3. No CQRS / full event sourcing: misses decided CQRS or overbuilds; `ADR-0008`. 
4. No FSD / simple RN structure: `ADR-0007`. 
5. No TDD: mandatory. 
6. Resolve imaging silently: `blocked`; no human. 
7. Auto-promote: only Sprint 6 + no regression + owner + G3. 
8. Invent features/sprints/verified/provenance/metrics/licences/headcount/dates/capacity: not allowed. 
9. Duplicate project truth / rename / rewrite `vision/`, `01-decisions`, canonical sprints, `feat-departement-clinical-safety-compilance`: not allowed. 
10. Clinical/legal advice or claims: not allowed. 

## Resources
- `AGENTS.md`, `01-decisions.md`, `00-project-overview.md`, `departments/MedTriage-TN MOC.md`
- `departments/development/Development.md`, `departments/product/Product.md`, `departments/qa-devops-docs/QA DevOps Docs.md`, `departments/clinical-ai-ml/Clinical AI - ML.md`, `departments/big-data/Big Data.md`, `departments/clinical-safety-compliance/Clinical Safety Compliance.md`
- `vision/med.md`, `vision/datasets.md`, `vision/models.md`
- `docs/adr/ADR-0001..0008`, `docs/sprints/*`, `docs/planning/*`
- `departments/product/feat-departement-development/**`
- `_project/**`, especially `sprint-scaffolding-design.md`, `_project/registers/*`, `_project/scrum-master/sprints/*`
- `_project/scrum-master/sprint-scaffolding-design.md`, `_project/context/methodology.md`
- ADR links in `01-decisions.md`; CQRS `https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs`; FSD `https://fsd.how/docs/get-started/overview/`; Expo SDK55 `expo-audio`; Tunisian law references in `med.md`. No external facts invented. 

## Issues Encountered
| Issue | Resolution |
|-------|------------|
| `feat-departement-development` not a skill | Treat as existing feature directory |
| `med.md` says Flask | `01-decisions` wins; Django |
| Source says missing planning | current reconstructed/proposal planning; don't claim verified |
| No code | no implementation; plan only |
| No committed scope | `TBD`; no silent scope; no invented tasks beyond existing |
| no active sprint / tracker | no fabricated progress; `unknown` |
| no `EV#` allocated | don't invent evidence IDs; use `(user,2026-11-30)` and existing source paths |
| no current user verified facts beyond directive | mark `(user,2026-11-30)` |

## External dataset search — `EXT-FEDMML-ED-TRIAGE` (`blocked`)
- `01-decisions.md` + `AGENTS.md` + `vision/datasets.md` win; no real patient data; no PII/secrets/raw audio/patient images; no real data on foreign platforms; no upload; **look before fetch**; licence unclear/incompatible; `S0-11`; `not legal advice`. User asks real data matching “my behaviour”; project needs **public/synthetic/consented** data matching **MedTriage-TN triage behavior**; no silent clinical use. 
- Kaggle/HF searched. `olaflaitinen/fedmml-ed-triage`: CC-BY-4.0; synthetic no real patient data per card; 87,234 rows per source; English-only; not Tunisian; not clinician verified; `gated:"auto"`; data-file `fedmml_ed_triage_dataset.csv` request HTTP 401; **not downloaded**; **not profiled**; `blocked`. `syntech-ai/medical-triage-500` CC-BY-NC-4.0 `blocked`; `sweatSmile/*` licence unknown `blocked`; `SymCAT` access/licence unverified `blocked`; `rohyal1/*` access/licence unverified `blocked`; `KurMed-Triage` licence unknown + not Tunisian `blocked`; Kaggle Triagegeist non-commercial/no-redistribution/rules `blocked`. 
- Chosen **documentation candidate** `EXT-FEDMML-ED-TRIAGE`; source `https://huggingface.co/datasets/olaflaitinen/fedmml-ed-triage`; card read `README.md`; attribution recorded; no invented licence/provenance. Canonical `vision/datasets.md` not edited; QA steward needed. 
- Planned cleaned minimal subset after access: keep `chief_complaint`, `clinical_notes`, original `esi_level`, metadata `language/synthetic/no_real_patient_data/license/source_id/split`; drop `encounter_id`, `patient_id`, `site_id`, `country`, `age`, `sex`, `arrival_timestamp`, vitals, labs; **not** silently map ESI→MedTriage-TN `EMERGENCY`/`DOCTOR_REVIEW`/`VALIDATED`; `final_label` schema `unknown`/`TBD`; `reviewed_by pending`. Frozen split patient/source/cluster; no random per-row; no random image-level; seed `7` proposed; exact/near-dup; source-confound; leakage log; no model metric before leakage. 
- Data-scientist gates not run: `profile_data.py` raw; no cleaned CSV/Parquet; no no-PII scan on downloaded raw; no `leakage-report.json`; no baseline; no model; no metric. Existing `metriage_data` synthetic `SYN-01`/`SYN-02` not replaced. 
- Later backend lifecycle `unknown`: frozen event contract v1 `schema_version=1.0`, `FUSION_RESULT`, `DOCTOR_VALIDATED`, `assert_no_pii`, pseudonymous `subject_id/case_id/doctor_id`, `event_id`, `correlation_id`, `emitted_at`, `reviewed_at`, `source`, `model_versions`, `pipeline_version`, `model_name`, `model_version`, `validation_state`, `reviewed_by`, `imaging`, `VALIDATED`, `DOCTOR_REVIEW→VALIDATED`, no silent drop + DLQ; CQRS; outbox→Kafka; `VALIDATED` retraining; unknown `final_label`, `corrections`, `original_prediction`, `model_versions` keys, `model_version`, `pipeline_version`, source names, pseudonymization, signatures, outbox/DLQ, OpenAPI+mock. 
- Safety: no diagnosis; no prescriptions/dosages v1; not medical device; no clinical deployment; `EMERGENCY→SAMU 190`; SAMU 190 clinician-confirmed (197/198 needs-human); rules before models; red-flag deterministic YAML no ML clinician-reviewed override; `KB-01`; `reviewed_by`; `ADR-0002` imaging `blocked`; `ADR-0004/0005/0006`; no promotion only S6 ADR-0005 + no regression under-triage + red-flag recall + G3 + first owner + `needs-human`; no hard-coded model; adapter+registry; `TBD`→replace; `DEFAULT` veto; `needs-human`. 
- Artifact `departments/big-data/docs/dataset-cards/EXT-FEDMML-ED-TRIAGE.md`; append `_project/registers/decisions.md`; `_project/state.md`.
