# `feat-departement-development` Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use `superpowers:subagent-driven-development` (recommended) or `superpowers:executing-plans` to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking. **This saved plan is documentation-only; no implementation has started.**

**Goal:** Map every existing Development feature `F-DEV-01`..`F-DEV-14` across sprints S0–S7 for **MedTriage-TN `feat-departement-development`**, with Django/CQRS backend + RN/Expo FSD mobile + TDD + frozen OpenAPI + safe synthetic prototype boundaries, and finish project planning without inventing verified clinical, legal, data, license, scope, capacity, metric, or production facts.

**Architecture:** `01-decisions.md` wins. Use **Django 5.x + DRF + JWT + Celery + Redis + PostgreSQL** (not Flask) with **CQRS** (`ADR-0008`): commands mutate via handlers/domain validation (possibly async Celery + transactional outbox); queries return read-only DTOs/projections; separate read/write models; idempotent consumers; apply only where read/write asymmetry/collaboration exists. **OpenAPI frozen contract + mock** is source-of-truth. **Ordered orchestrator** red flags first/override -> ASR->NLU; gatekeeper->imaging; deterministic fusion -> doctor; outbox->Kafka; **persisted 14-state machine**; partial results; idempotent cached steps; retries; `FAILED`; manual retry; full audit; no PII. **React Native + Expo SDK55 `expo-audio`** with **FSD** (`ADR-0007`). **TDD** mandatory. **No diagnosis**; **no real patient data**; **no clinical promotion**; no hard-coded model; adapter+registry; `imaging` fixed; other slots `TBD`; `blocked`/`needs-human`. 

**Tech Stack:** Django 5.x + DRF + `djangorestframework-simplejwt`; Celery; Redis; PostgreSQL; transactional outbox; Kafka (S6 `needs-human` / `lite`); React Native + Expo SDK55 + `expo-audio`; OpenAPI + mock; pytest-django + factory_boy + DRF + `TransactionTestCase`; Jest/Vitest + React Native Testing Library; Steiger; `pytest`; `manage.py check`; `makemigrations --check`; `manage.py migrate`. Existing model slots are `candidate`, nothing verified. Spark/HDFS/HBase S6 `needs-human`. 

**Spec:** `01-decisions.md`, `AGENTS.md`, `00-project-overview.md`, `departments/product/feat-departement-development/**`, `docs/sprints/*`, `docs/adr/*`, `vision/datasets.md`, `vision/models.md`, `vision/med.md`, `_project/scrum-master/sprint-scaffolding-design.md`. Source `med.md` Flask is **not** target. Source original sprints missing; reconstructed proposals. Source `docs/sprints/README` says global reconstruction + Big Data canonical; no inference of complete S1-S7 Development. `task_plan.md`, `findings.md`, `progress.md`.

## Global Constraints

- `01-decisions.md` wins; `vision/` unedited; `01-decisions` -> `datasets` -> `models` -> `med`; `AGENTS.md`; no duplicate truth; no silent scope; `SC#`; `CH#`; append-only `_project`; `R#/CH#/AC#/A#/L#/EV#`; `EV#`/`A#`/`(user,date)`; `unknown`; `TBD`; `DEFAULT` veto; `blocked`; `needs-human`; `proposal` not `verified`.
- **Not a medical device; study/demo prototype; no clinical deployment; no diagnosis; never “you have X”; say “possible causes to discuss with a doctor” / “findings for the doctor to review”; always urgency + emergency; no prescriptions/dosages v1; no payments; no video consults; no EHR; no real patient data; no PII; no secrets; no raw audio; no patient images; no multi-modal 3D; bone stretch only after G2.**
- **Doctor always in loop; rules before models; deterministic clinician-reviewed red-flag YAML; no ML in red-flag path; override every ML output; `reviewed_by pending->signed`; confidence-aware routing; low->human; partial results valid; `EMERGENCY->SAMU 190`; `SAMU 190` configurable + clinician-confirmed; 197/198; `DOCTOR_REVIEW->VALIDATED`; `FAILED` manual retry.**
- **Headline safety: under-triage rate + red-flag recall; no regression; no invented metrics; no verified clinical claims; no diagnosis.**
- **No real patient data; public/synthetic/consented only; no secrets/PII/raw audio/patient images in code/logs/fixtures/git/notes; `.env` not committed; pseudonymous; DICOM de-id; burned-in detection; volunteer voice local-only eval-only never uploaded/trained/shared; no real data on Kaggle/Colab/HF; no PII in events/logs.**
- **Tunisian Organic Law No. 2004-63 (27 Jul 2004); INPDP; health sensitive; cross-border regulated; not legal advice; `needs-human`.**
- **No hard-coded model; adapter + registry active version; registered before adapter; `imaging` fixed; other slots `TBD` until G0; no invented licence; no incompatible licence; gated Day 1; attribution; no clinical/legal invention.**
- **Reproducible: data version + config + seed + command + environment; metrics + 95% CI; calibration; model/dataset card; ONNX imaging; fits one free-GPU session; public/synthetic only; not re-runnable -> not registered.**
- **Promotion only Sprint 6; ADR-0005; no regression under-triage + red-flag recall; safety non-regression; no `TBD`/`DEFAULT` veto; first promotion `needs-human`; G3 >=1 promoted + >=1 rejected; promotion log.**
- **CQRS + TDD + contracts; `manage.py check`; `makemigrations --check`; migrations; `pytest-django`; `factory_boy`; DRF; `TransactionTestCase`; command/query tests; Jest/Vitest + RNTL; contract tests vs OpenAPI mock; coverage; no skipped tests w/o reason; CI green; >=1 review; no PII/secrets; docs current; Word current; `reviewed_by`; safety non-regression.**
- **No commit/publish/PR/production/real data; no clinical/legal sign-off; no original `feat-departement-clinical-safety-compilance` rename.**
- **Sprints S0-S7; no active sprint; no sprint closure; no invented capacity/dates/owner/velocity; no committed scope; no `SC#`/`CH#` unless real event; `unknown`.** 
- **1 SP ~1.5-2h; ~8-10 SP/person/wk; >8 split; ranges; DoR + global DoD.** Existing `med.md` source totals recorded only, not reconstructed complete. `1-week DEFAULT`; source durations preserved; `L1-L5` only explicit. 

## Review Focus

1. **Red-flag first / no diagnosis:** clinician-reviewed deterministic YAML; no ML override; no "you have X"; emergency `SAMU 190`; synthetic tests cannot prove clinical safety; `reviewed_by` pending. 
2. **Transcript confirmation / partial results:** low ASR confidence -> `NEEDS_CONFIRMATION`; text fallback; no silent transcript use; imaging failure still triage with warning; `NEEDS_REUPLOAD`; `FAILED` partial + manual retry. 
3. **CQRS + outbox atomicity:** command + state + outbox atomic; no lost/double events; idempotent event IDs; retries/DLQ `needs-human`; no PII; eventual consistency not hidden. 
4. **Persisted state machine:** exactly 14 states; allowed transitions incl `EMERGENCY`, `NEEDS_CONFIRMATION`, `NEEDS_REUPLOAD`, `REPORT_*`, `DOCTOR_REVIEW`, `VALIDATED`, `FAILED`; no silent skipping red flags; doctor required. 
5. **Model adapters/versioning:** no hard-coded model; `imaging` fixed; slot names TBD; active registry version; versioned outputs; no promotion outside S6; no fake model cards/metrics/licenses. 
6. **No PII/no real data/no secrets:** synthetic only; no raw audio/patient images; no PII logs/events; no real data upload; no `.env` commit; no volunteer upload; no hidden data. 
7. **FSD + TDD + contracts:** layer rule; no cross-layer leaks; tests first; OpenAPI mock; safety non-regression; no skipped tests; no production without failing test first; CI/review. 
8. **Clinical/legal human gates:** imaging `blocked`; G0/G2/G3; `ADR-0002/0004/0005`; SAMU; `KB-01`; license; `needs-human`; no verified. 

## Feature inventory (existing; no new features)

| ID | Feature | Sprints | Notes |
|----|---------|---------|-------|
| F-DEV-01 | Django 5.x + DRF backend not Flask ADR-0001; **CQRS ADR-0008** | S0,S4 | no code; TDD; service; no simple CRUD forced CQRS |
| F-DEV-02 | JWT auth + roles + object perms + security | S4 | patient/doctor/admin-ML; no PII; secure token storage mobile |
| F-DEV-03 | PostgreSQL + Redis + Celery | S4 | users/cases/reviews/audit/model_versions; broker; cache; transactional outbox; no real data |
| F-DEV-04 | Ordered orchestrator + persisted 14-state machine | S4 | rules first; partial; idempotent; retries; manual retry; audit |
| F-DEV-05 | Deterministic fusion ADR-0004 | S4 | no trained model; no card; clinician sign-off `needs-human` |
| F-DEV-06 | Doctor review S4-12 | S4,S5 | validate/correct/reject; `DOCTOR_REVIEW->VALIDATED`; signature; no diagnosis |
| F-DEV-07 | OpenAPI frozen + mock + contract tests | S0,S4 | M0 S0-06; no hard-coded model |
| F-DEV-08 | Outbox -> Kafka S4-11 | S4,S6 | no direct Kafka from app; `VALIDATED`; schema; no PII; S6 `needs-human` |
| F-DEV-09 | Model adapters + registry; nothing hard-coded | S0,S4 | `imaging` fixed; others TBD G0; registered before adapter; no verified model |
| F-DEV-10 | Audit + no PII + no secrets + no real patient | S4 | who/what/when/version; no raw audio/patient images; no PII events/logs |
| F-DEV-11 | OCR S4-19 + burned-in S1-15 `needs-human` | S4 | handoff; no verified; no PHI leakage |
| F-DEV-12 | React Native + Expo expo-audio | S5 | SDK55; patient+doctor; S0-06; **FSD ADR-0007**; **TDD**; no `expo-av` |
| F-DEV-13 | pytest-django + factory_boy + contract vs mock + TransactionTestCase | S4 | **TDD mandatory**; CQRS tests; safety non-regression; CI |
| F-DEV-14 | M1 walking skeleton S4-23 | S4 | mock models -> report -> validate -> DB; synthetic; no clinical; no real data |

## Sprint map S0-S7

### S0 Foundations — `docs/sprints/sprint-0-foundations.md`, `scrums/scrum-S0.md`
Goal: repo/CI/frozen contracts/compliance/no real data/no PII; `01-decisions`; event schema M0; Django not Flask; ADR-0001..0008; S0-11; `needs-human`. 
F-DEV-01 + F-DEV-07 + F-DEV-09. `M0`. 
Blocked: imaging `ADR-0002`, clinical `ADR-0004`, promotion `ADR-0005`, G0, clinician, no tracker, no team. Needs-human: data protection `ADR-0006`, license, legal. 
TDD: contract tests red->green; no code without test. 

### S1 Imaging — `docs/sprints/sprint-1-xray-model.md`, `scrums/scrum-S1.md`
Cross-cutting no Development-owned clinical model. `imaging` fixed; `blocked` `ADR-0002`. `NEEDS_REUPLOAD`, `NEEDS_REUPLOAD`, `S1-15`, `S4-19`, `S5-*`. Adapter contract remains. No implementation; no model pick. 
Blocked: imaging target, dataset, license, clinical sign-off, G2. 

### S2 ASR — `docs/sprints/sprint-2-voice-asr.md`, `scrums/scrum-S2.md`
Cross-cutting no Development-owned model. `asr` slot TBD until G0; mandatory `NEEDS_CONFIRMATION`; transcript confirm; text fallback; no raw audio committed; volunteer local-only; no hosted API on volunteer. 
Blocked: datasets/license, clinician, no local set, no model. 

### S3 Triage NLU — `docs/sprints/sprint-3-triage-nlu.md`, `scrums/scrum-S3.md`
Cross-cutting. `symptom extractor`, `triage router`, conditions ranker; rules first; no ML red-flag; `KB-01`; `SYN-01`; `S4-14`; `S6-19`. Adapter + output contract. 
Blocked: clinical KB, `reviewed_by`, licenses, no verified model, no real data. 

### S4 Backend orchestrator — `docs/sprints/sprint-4-backend-orchestrator.md`, `scrums/scrum-S4.md`
Django CQRS + DRF + JWT + Celery + Redis + PostgreSQL; orchestrator; deterministic fusion; state machine; doctor review; OpenAPI+mock; outbox->Kafka; adapters+registry; audit; OCR; tests; **M1**. 
Known `S4-01..S4-23`, `S4-DATA-01..05`, `S4-12`, `S4-14`, `S4-19`, `S4-23`, `S1-15`. 
**F-DEV-01,02,03,04,05,06,07,08,09,10,11,13,14.** `S4-11` outbox. 
Blocked: no code, no contract approved, no model, no clinician, no Kafka production, no OCR verification. 

### S5 Mobile — `docs/sprints/sprint-5-mobile-app.md`, `scrums/scrum-S5.md`
React Native + Expo SDK55 `expo-audio`; patient+doctor; S0-06; **FSD**; **TDD**. Existing `S5-01..S5-20`, `S5-08`, `S5-11`, `S5-P2`. F-DEV-06 + F-DEV-12. 
Partial results, states, transcript, text, imaging, report, followups, emergency, doctor, attribution, disclaimers, retry, offline `TBD`, mobile OS `TBD`. 
Blocked: no app, no OS, no accessibility decision, no clinical sign-off. 

### S6 Data platform retraining — `docs/sprints/sprint-6-data-platform-retraining.md`, `scrums/scrum-S6.md`
F-DEV-08. Outbox->Kafka->Spark->HDFS/HBase; `VALIDATED`; retraining; leakage/dedup; frozen patient/source/cluster split; reproducible; **ADR-0005**; `G3`; `S6-19`. 
`01-decisions` registers `Spark`, `HDFS/HBase`, `lite`, `SYN-*`. 
Blocked: no production; `needs-human` `HBase/Spark vs lite`, first owner, clinical, license, no `SYN-*` verified, no `VALIDATED` data, no `G3`. 

### S7 Integration QA docs release demo — `docs/sprints/sprint-7-integration-demo-release.md`, `scrums/scrum-S7.md`
Cross-cutting. Integration; QA; safety non-regression; no-PII; CI; docs; `reviewed_by`; release checklist; public release `blocked`; HF `blocked`; Word `TBD`; demo synthetic; no medical claims. `S7-01..S7-14`, `S7-07..S7-10`. `M4`. 
Blocked: no clinical sign-off; no verified models/data; no release; no `S7-09` Word source; no `S7-08` HF; no `S7-11`. Needs-human: legal sign-off. 

## Original brief coverage (no silent drop)
Patient+doctor GUIs S5; data cleaning S1/S2/S3/S6 + `S4-*` + `S6-14`; OCR S1-15 + S4-19; doctor validates `S4-12` + `S5-11`; doctor recommendation `S4-14` -> `S6-19`; prediction models + Django S1-S4; scan + retrain `S5-08` + S6; hybrid DB + warehouse `S4-02` + `S4-11` + S6; demo `S7-10`; GitHub `S7-07`; HF `S7-08`; Word `S7-09`; attribution; no real patient data; no PII; no diagnosis. `F-DEV-*`. 

## Definition of Ready / Done
**DoR:** clear, testable, no silent scope, deps resolved/mocked, <=8 SP split, data/licence known, no `TBD` for go, `needs-human` resolved where required, no real data/PII, no clinical/legal invented, no unverified promotion, no missing safety. **Global DoD:** acceptance+demo; **TDD tests added + green + review; contract vs mock; `manage.py check`; `makemigrations --check`; migrate; pytest; mobile tests; safety non-regression; no regression under-triage + red-flag recall; no secrets/PII/raw audio/patient images; no real patient data; docs `docs/ README ADR OpenAPI` + `AGENTS` + Word current; no hard-coded model; reproducibility; no `TBD`/`DEFAULT` veto; `reviewed_by` where clinical; `needs-human`; `SC#`; `PI#`; no silent close.** 

## Scope Check
Multiple independent subsystems exist (backend, mobile, ML adapters, Big Data, safety, QA). This is a **master plan only**, not one monolithic implementation. Split into separate plans/subproject specs before implementation: **S0/M1 backend contract; S4 CQRS backend; S5 FSD mobile; S6 data platform; S1-S3 clinical/model `blocked`; S7 release**. No code in this artifact. Existing `feat-departement-*` ownership remains. 

## Tasks

### Task 1: Preserve canonical sources and reconcile no-scope changes

**Files:**
- Read: `AGENTS.md`, `01-decisions.md`, `00-project-overview.md`, `vision/med.md`, `vision/datasets.md`, `vision/models.md`
- Read: `departments/product/feat-departement-development/**`, `docs/sprints/*`, `docs/adr/*`, `_project/**`
- Modify append-only: `_project/registers/decisions.md`, `_project/state.md`
- Create working memory: `task_plan.md`, `findings.md`, `progress.md`

**Interfaces:** consumes source precedence; produces canonical map + no `SC#` unless real scope change; no new facts. 

- [x] **Step 1: Inventory sources** read current files; no `vision/` edits. 
- [x] **Step 2: Record corrections** `feat-departement-development` directory; Django not Flask; CQRS; FSD; TDD; `01-decisions` wins; original sprints missing; `blocked`. 
- [x] **Step 3: Write working memory** `task_plan.md`, `findings.md`, `progress.md`. 
- [ ] **Step 4: Append provenance** `_project/registers/decisions.md`; update `_project/state.md`; no invented `EV#`. 
- [ ] **Step 5: Human review** no `verified`; no scope/name changes; `needs-human`. 

### Task 2: Complete feature + sprint planning artifacts

**Files:**
- Create this plan `docs/superpowers/plans/2026-11-30-feat-departement-development.md`
- Keep existing `departments/product/feat-departement-development/features/F-DEV-*.md`
- Keep existing `departments/product/feat-departement-development/scrums/scrum-S0..S7.md` + `sprint-S*`
- Keep existing `docs/sprints/*`, `_project/scrum-master/sprints/*`
- Append `_project/registers/decisions.md`; update `_project/state.md`

**Interfaces:** `F-DEV-01..14`; S0-S7; `S{sprint}-{nn}`; `feat/S...`; `S...: ...`; labels; P0/P1/P2; `unknown`; no committed scope. 

- [x] **Step 1: Map features** no new features. 
- [x] **Step 2: Map sprints** S0-S7 + `S4-*` + `S5-*` + `S6-*` + `S7-*`. 
- [x] **Step 3: Record blocked / needs-human** no clinical/legal/licence/imaging/G0/G2/G3/team/tracker. 
- [ ] **Step 4: Self-review** spec coverage + step scan + type/signature consistency + review focus + proportion; note gaps; no fabricated code. 
- [ ] **Step 5: Ask review + execution method** user reviews; choose subagent-driven vs native before implementation. 

### Task 3: S0 contracts + CI + compliance (future TDD; no code yet)

**Files:** proposed only; not created now. `departments/development/...` Django; `contracts/openapi`; `contracts/events`; `mock`; `tests`; `.github/workflows`; `_project`. `01-decisions.md` not rewritten. 

**Interfaces:** OpenAPI v?; JWT; roles; 14 states; events schema `schema_version`; no PII; `model_versions`; `imaging` fixed. 

- [ ] **Step 1: Write failing contract tests** OpenAPI mock; event schema; no-PII; no hard-coded model; state machine; no clinical output as diagnosis. 
- [ ] **Step 2: Run to verify fail** `pytest ...` expected FAIL. 
- [ ] **Step 3: Minimal scaffold** Django + DRF + JWT; service; no ML in views; `.env` example no secrets; no code now. 
- [ ] **Step 4: Run tests + checks** `manage.py check`; `makemigrations --check`; `pytest`; contract tests; no secrets/PII. 
- [ ] **Step 5: Human review** `needs-human`; no `verified`. 

### Task 4: S4 CQRS backend + M1 walking skeleton (future TDD; no code yet)

**Files:** proposed only; `departments/development/<app>/...`; commands/queries; handlers; domain; outbox; Celery; adapters; fusion; doctor; audit; tests. 

**Interfaces:** `SubmitCase`, `ConfirmTranscript`, `ReuploadImaging`, `ValidateReport`, `RejectReport`, etc commands; read DTOs/projections; `FUSION_RESULT`, `DOCTOR_VALIDATED`; `DOCTOR_REVIEW->VALIDATED`; `EMERGENCY->SAMU 190`. No exact signatures final; `TBD` until G0 + OpenAPI; no invented clinical. 

- [ ] **Step 1: Write failing command/query tests** no state change on queries; validation; atomic state+outbox; idempotency; no PII. 
- [ ] **Step 2: Run to verify fail.** 
- [ ] **Step 3: Implement minimal handlers** not simple CRUD forced CQRS. 
- [ ] **Step 4: M1 synthetic walking skeleton** mock models -> report -> validate -> DB; red flag first; no real data; `S4-23`. 
- [ ] **Step 5: Run full tests/checks** pytest; `manage.py check`; migration check; contracts; safety non-regression; no regression under-triage + red-flag recall where actual synthetic eval exists; don't invent. 

### Task 5: S5 FSD mobile + TDD (future; no code yet)

**Files:** proposed only; `mobile/app`, `pages`, `widgets`, `features`, `entities`, `shared`; `ui/api/model/lib/config`. 

**Interfaces:** public API per slice; no upward imports; `@x`; contract vs mock; no PII; no real patient data. 

- [ ] **Step 1: Write failing mobile tests** patient flow; doctor flow; transcript; text; emergency; `NEEDS_REUPLOAD`; `DOCTOR_REVIEW`; no diagnosis; no PII. 
- [ ] **Step 2: Run to verify fail.** 
- [ ] **Step 3: Implement minimal slices** not `Processes`; FSD. 
- [ ] **Step 4: Run tests** Jest/Vitest + RNTL; contracts; Steiger; no skipped. 
- [ ] **Step 5: Human review** `needs-human`. 

### Task 6: S6 outbox -> Kafka + data loop + gated promotion (future; no code yet)

**Files:** proposed only; outbox; Kafka; Spark; HDFS; HBase; retraining; gate; registry. 

**Interfaces:** frozen event schema; `schema_version`; `VALIDATED`; `DOCTOR_VALIDATED`; `FUSION_RESULT`; no PII; `SYN-02`; no real data. 

- [ ] **Step 1: Write failing contract + no-PII + leakage + idempotency tests.** 
- [ ] **Step 2: Run to verify fail.** 
- [ ] **Step 3: Implement minimal `lite` slice only if `needs-human` resolves; no production.** 
- [ ] **Step 4: Run tests + synthetic cycle; no invented metrics.** 
- [ ] **Step 5: Sprint 6 gate only; `ADR-0005`; no regression; first owner `needs-human`; `G3` `needs-human`; no promotion in other sprints.** 

### Task 7: S7 integration QA docs release demo (future; no code yet)

**Files:** proposed only; docs; ADR; OpenAPI; `_project`; Word; model/dataset cards; release checklist. 

- [ ] **Step 1: Write failing integration/safety/docs checks.** 
- [ ] **Step 2: Run to verify fail.** 
- [ ] **Step 3: Implement minimal integration; no public release.** 
- [ ] **Step 4: Run full CI; contract; safety; no-PII; reproducibility; docs.** 
- [ ] **Step 5: Human review; `reviewed_by`; `needs-human`; no `verified`; no publish.** 

## Self-Review
1. **Spec coverage:** S0-S7 + original brief + F-DEV-01..14 + CQRS + FSD + TDD + safety/data/licence/promotion + DoR/DoD + scope + `_project`; gaps explicitly `TBD`/`blocked`. 
2. **Step scan:** planning tasks are actionable; future tasks mark no code now; no vague “handle edge cases”; no production code without failing test. Future `TBD` signatures are honest, not claimed. 
3. **Type consistency:** `DOCTOR_REVIEW->VALIDATED`; `EMERGENCY->SAMU 190`; `SAMU 190`; `S4-DATA-*`; `schema_version`; `F-DEV-*`; `S{sprint}-{nn}`; `imaging`; no `clearLayers`-style mismatch. 
4. **Review Focus:** red flags; transcript; partial; CQRS outbox; state machine; adapters; no PII; FSD/TDD; human gates; each mapped. 
5. **Proportion:** master plan; split subsystems; no code transcript; existing canonical artifacts not duplicated. 

## Gaps / not verified
Original sprint sources missing; no code; no data; no licenses; no clinician/legal; no G0/G2/G3; no team; no tracker; no active sprint; no committed scope; no `SC#`; no `EV#` invented; no `verified`; no `SAMU` final; no model version; no `KB-01`; no `NEG-05`; no `SYN-*` verified; no HBase/Spark production; no `HF` public release; no Word source; no release; no accessibility/offline/mobile OS; no performance/scale/reliability/cost targets. 

## Execution handoff
Plan saved. **Do not implement from this message alone.** User reviews; choose execution method:
- **Subagent-driven** `superpowers:subagent-driven-development`, or
- **Native** `superpowers:executing-plans`.
Only then start a separate subproject plan. Resolve `needs-human` blocks before clinical/model/data/production work. No commits/publish. 

**Recommendation:** **Subagent-driven** for a new full app if user chooses implementation, because independent tasks/subsystems and safety require fresh reviewer gates. However no implementation can be approved while `ADR-0002` and other human gates remain. 

**Does the plan capture what you want, and which approach should we use?**
