# 01-decisions.md — Decision log (wins)

> **Precedence.** Per `vision/datasets.md` + `vision/models.md`: read this file first. Where this file and `[[datasets]]` / `[[models]]` / `[[med]]` disagree, **this file wins.** `§N` in registers = section N of *this* file.
> **Owner decision (user, 2026-12-02):** MedTriage-TN works with a **real doctor**, **real patients**, and **real clinical data**. Training uses **real medicines**, **real clinical pictures**, and **real X-rays**. `vision/` is the historical source and is not edited; this file overrides it on data scope, imaging, and slot names.
> Source conflict recorded, not silently edited. See `[[MedTriage-TN MOC]]`. `[[AGENTS]]` follows this file.

Status legend: `decided` · `DEFAULT (vetoable)`.

---

## §1 Identity & scope `decided` (user, 2026-12-02)

- **Working title:** MedTriage-TN.
- **What it is:** clinical **triage + imaging support** for **Tunisian-Arabic (Derja) / French / code-switch**, used by a **real doctor** with **real patients** and **real clinical data**.
- **The doctor confirms the report.** Wording shown to the patient: **"possible causes to discuss with a doctor" / "findings for the doctor to review"**; always show urgency + **SAMU 190**. `DOCTOR_REVIEW→VALIDATED`.
- **In scope:** real patient cases; real doctor review; real medicines (training and doctor-confirmed medicine output); real clinical pictures; real chest X-rays; voice and text triage; orchestration; the learning loop from doctor-validated cases.
- **Out of scope v1:** video consultations, payments, EHR integration, multi-modal 3D, brain MRI, bone-model stretch.
- **Users:** real patient · real doctor (same app, doctor role) · admin / ML engineer. Staffing is the existing department tracks plus that doctor. Do not block on a headcount number.

## §2 Backend framework

- **`decided` (user correction): Django 5.x + DRF**, **JWT** (`djangorestframework-simplejwt`), **Celery + Redis**, **PostgreSQL**; **not Flask**. `med.md` says Flask + "S4 Flask API"; that is source, not target. `vision/` **not edited**. Records here per `[[Product]]`/`[[Development]]`. **Django does not change** `[[Clinical AI - ML]]`, `[[Big Data]]`, `[[Clinical Safety Compliance]]`, `[[QA DevOps Docs]]`, `[[Product]]`, event contract, safety, or sprints. (ADR-0001.)
- **ADR-0001** records this. S4 "Flask→Django" ticket edits: `sprint-4` file reconstructed for Django; original Flask texts missing.

## §3 Architecture invariants

1. **Rules before models.** Red-flag rules are **deterministic YAML**, reviewed by the **real doctor**, **no ML in the red-flag path**, **override every ML output**. `reviewed_by` is signed by that doctor. (ADR-0004.)
2. **Confidence-aware routing.** Low confidence → the doctor (patient confirms/edits transcript → `NEEDS_CONFIRMATION`; doctor review). `EMERGENCY`→**SAMU 190** (police **197**, civil protection **198**).
3. **Partial results are valid.** If imaging fails, triage is still delivered with a warning; `FAILED` keeps partial results; manual retry.
4. **Models are replaceable.** **Adapter + registry** active version per slot; **nothing hard-codes a model**; registered before adapter. Slot names are frozen in §5. One adapter name per slot.
5. **Deterministic fusion.** Symptoms + imaging → one urgency via **deterministic logic, not a trained model**; **no model card for fusion**; thresholds in **ADR-0004**. (`[[Clinical AI - ML]]`.)
6. **Idempotent & cached.** Steps keyed by input hash + model versions + pipeline version.
7. **Everything is auditable.** Who/what/when/which version for every output + every doctor action.
8. **Persisted state machine.** `CREATED, INPUT_READY, ASR_RUNNING, NEEDS_CONFIRMATION, TRIAGE_RUNNING, IMAGING_RUNNING, NEEDS_REUPLOAD, EMERGENCY, REPORT_PENDING, REPORT_READY, DOCTOR_REVIEW, VALIDATED, FAILED`. `EMERGENCY→SAMU 190`. `DOCTOR_REVIEW→VALIDATED`.
9. **Orchestration ordered:** red flags first/override → ASR→NLU; gatekeeper→imaging; fusion→report→doctor; outbox→Kafka (`[[Big Data]]`).
10. **OpenAPI frozen contract + mock server** source-of-truth (M0); contract tests; mock API S0-06; **no hard-coded model**. (`[[Development]]`.)

## §4 Imaging target `decided` (user, 2026-12-02; ADR-0002)

- **v1 imaging is real chest X-rays** from real patients, plus **real clinical pictures** (separate slot, §5).
- Brain MRI is not the v1 target. Bone stretch (MURA / FracAtlas, S1-16) is not v1. `NEG-05`: a real chest X-ray is accepted imaging input, not an automatic rejection.
- `vision/datasets.md` and `vision/models.md` still describe brain MRI as primary. Those files stay unedited. **This section wins.**
- Sprint file name stays `sprint-1-xray-model.md`.
- **Training data:** the real X-rays and real pictures supplied for this project. Public sets (including NIH ChestX-ray14) may be added only as extra rows with the licence written on the dataset card. They do not replace the real clinical images.
- **Split and metrics:** patient/source/cluster split, never random image-level on near-duplicates; leakage + de-dup log before any metric; calibration + metrics + **95% CI**; Grad-CAM; **ONNX**.

## §5 Model slots `decided` (G0 frozen, user 2026-12-02; ADR-0003)

| Slot | Adapter name | Role |
| --- | --- | --- |
| Imaging | `imaging` | Real chest X-rays |
| Clinical pictures | `clinical_pictures` | Real clinical photographs |
| Medicines | `medicines` | Trained on real medicine records and real medicine references; the doctor confirms any medicine shown |
| Speech | `asr` | Derja / French / code-switch |
| Image quality | `image_quality_gate` | Accept or `NEEDS_REUPLOAD` |
| Identifier check | `burned_in_id_check` | Burned-in identifier detection (S1-15) |
| Symptoms | `symptom_extractor` | Structured symptoms |
| Routing | `triage_router` | Rules first; learned path S4-14 → S6-19; fallback **General medicine** |
| Conditions | `conditions_ranker` | Classical ranker |

**Fusion is deterministic and has no slot and no card.** Red-flag rules are not a model. Bone is not a v1 slot. Registered models (`[[models]]` §4) are reproducible, with metrics + CI and safety metrics for under-triage and red-flag recall. Card wording: "findings for the doctor to review" / "possible causes to discuss with a doctor".

## §6 Candidates (`candidate`; re-check the model card; record the stated licence)

- **ASR:** Qwen3-ASR-0.6B/1.7B (Apache-2.0); Whisper small/medium/large-v3-turbo + community Tunisian (Apache base; self-reported WER ~45–63% baseline); Whisper-large-v3 Tunisian code-switch NADI-2026 (~17.26% val WER, heavy, check card); **Cohere Transcribe Arabic** (Apache-2.0, gated, adapt LoRA; community Q4 GGUF); Gemma 4 E2B/E4B (Apache-2.0; 30s clip). Bake-off on the project's Tunisian test set, which includes real clinical speech the doctor provides; smallest model meeting symptom-term recall; if adaptation does not beat the best off-the-shelf model on that test, record it and ship the better one; transcript confirmation stays mandatory; text fallback stays. Moroccan-Darija is comparison only.
- **Triage NLU:** normalization ArabiziKit + own lexicon; symptom extractor Qwen3-1.7B/4B or Gemma 4 E2B/E4B (few-shot + JSON-schema; optional LoRA); specialty router Qwen3-Embedding-0.6B + logistic/kNN + fallback **General medicine**; conditions ranker classical ML; **red flags are not ML**. **KB-01** is the real doctor's practice plus real medicine references. **TunSymptoms** seed + frozen test. `SYN-01` may supplement; it does not replace real cases.
- **Imaging:** timm **EfficientNet-B0** / timm **MobileNetV3** (ImageNet baseline + `image_quality_gate`); chest **TorchXRayVision DenseNet121** as the chest-X-ray starting checkpoint, then trained on the real X-rays; **RAD-DINO reference-only** (research-only vs MIT conflict; no derivative redistribution). Select by validation + **calibration**, not size. (No hard-coded model.)
- **Medicines:** train `medicines` on the real medicine records and real medicine references the doctor provides. The doctor confirms medicine output.
- **Pictures:** train `clinical_pictures` on the real clinical photographs supplied for this project.

## §7 Data governance `decided` (user, 2026-12-02; ADR-0006)

- **Real data is the project data.** Real patients, the real doctor, real cases, real medicines, real clinical pictures, real X-rays, and real doctor corrections are stored in PostgreSQL, HDFS, and HBase and are valid for training, evaluation, and care workflow.
- **Secrets stay out of git.** `.env` and API tokens are not committed. Dataset cards record the licence stated by the source. Do not invent a licence name. Status path: `candidate→approved→in-use→retired`.
- **Attribution** goes to `DATASETS §9`, model cards, the app About screen, and the Word deliverable. QA/DevOps/docs keeps the register format and row owners (S0-11).
- **Splits** are patient/source/cluster; never random image-level on near-duplicates; leakage log (`[[datasets]]` §6).
- `SYN-01` / `SYN-02` remain available as pipeline fixtures. They are not a substitute for the real clinical set.

## §8 Safety `decided`

- **Headline safety metrics:** **under-triage rate** + **red-flag recall**; **no regression on promotion**; calibration; `EMERGENCY`.
- **The real doctor** (S0-09, about **2h/sprint**) signs red-flag rules, KB-01, model cards, and wording; `reviewed_by` is that signature; **SAMU 190** is confirmed; that doctor is the **first promotion owner** together with Clinical AI. `[[Clinical Safety Compliance]]`.
- **Promotion only through the Sprint 6 gate (S6).** **ADR-0005**; no regression on under-triage + red-flag recall; metrics + CI; calibration; **G3 requires ≥1 promoted and ≥1 rejected**; promotion log `[[models]]` §5. Promotion inside another sprint is not allowed.

## §9 Method & conventions

- **Hybrid** (milestone spine S0–S7/M0–M4 + iterative sprint interiors); **1-week sprints** `DEFAULT` (med.md uses per-sprint weeks 1/2/2/3/3/3/3/2; recorded per sprint).
- **Estimation:** **1 SP ≈ 1.5–2h**; **~8–10 SP/person/week**; **>8 SP split**; ranges not points. Capacity is the existing department tracks plus the real doctor. med.md rough P0 duration is `source`, not a committed schedule. Do not invent a headcount.
- **Tickets:** `S{sprint}-{nn}`; **branches `feat/S…`**; **commits `S…: …`**; labels `ml-vision ml-asr ml-nlu backend mobile data-platform devops docs safety compliance spike blocked`. **P0/P1/P2.** Ticket template (`[[med]]` §8). **DoR** + **global DoD** `[[QA DevOps Docs]]`. `>8 SP` split.
- **Sprints S0–S7** reconstructed (`docs/sprints/sprint-*.md`); original sprint files missing; source P0/P1/P2 counts recorded; reconstruction is a subset; **`proposal`**.
- **Feature dirs:** `departments/product/feat-departement-*`; `feat-departement-clinical-safety-compilance` (existing typo in dir name; **not** renamed). Named feature `feat-departement-qa-devops-docs`.
- **3 parallel tracks** (`med.md` §7): ML / Platform / Mobile after S0; **departments are functional**, not replacing tracks. **Mobile needs S0-06.**
- **Milestones M0–M4:** M0 contracts+CI · M1 walking skeleton · M2 real models on real data · M3 data loop · M4 release (S7).
- **Scope levers L1–L5** recorded; applied only with an explicit decision. **Django vs Flask** recorded §2.
- **Mobile (already built):** iOS and Android; phones and tablets; online-first with safe retry (S5-19, S5-20).
- **Platform:** production is Kafka + Spark + HDFS + HBase. `lite` is the local development profile.

## §10 Ownership `decided`

- **QA / DevOps & docs `[[QA DevOps Docs]]`:** CI in `.github/workflows/ci-development.yml` (backend `manage.py check`, `makemigrations --check`, pytest-django; mobile Jest coverage, `tsc --noEmit`, steiger); DoR/DoD; secrets out of git; **register steward DATASETS+MODELS**; contracts; release; Word; model/dataset cards; safety checks; ADR/decision steward.
- **Product `[[Product]]`:** vision/scope/tickets/coordination; not a build lane.
- **Clinical Safety & Compliance `[[Clinical Safety Compliance]]`:** the real doctor signs wording, red-flag YAML, KB-01, and SAMU 190; owns under-triage and red-flag recall.
- **Clinical AI / ML `[[Clinical AI - ML]]`:** model slots in §5; training and eval on real medicines, real pictures, and real X-rays; calibration; safety metrics; cards; gated promotion.
- **Big Data `[[Big Data]]`:** data platform + governance + retraining on real doctor-validated cases + gate mechanics. `SYN-01/02` are fixtures only.
- **Development `[[Development]]`:** Django API + orchestrator + persistence + mobile + frozen contracts; not model pick.
- **G0** = slot names in §5, frozen. **G2** = real chest X-ray + real clinical pictures pass the imaging gate. **G3** = Sprint 6 promotion gate.

## §11 ADR registry

- **ADR-0001** Backend framework = Django 5.x + DRF (Flask→Django correction). `decided`.
- **ADR-0002** Imaging = real chest X-rays + real clinical pictures. `decided` (user, 2026-12-02). §4.
- **ADR-0003** Model slot names frozen in §5. `decided` (user, 2026-12-02).
- **ADR-0004** Deterministic fusion + red-flag rules + wording + SAMU 190. `decided`. The real doctor signs the rules.
- **ADR-0005** Model promotion gate (Sprint 6), including no regression on under-triage + red-flag recall. First promotion owner = the treating doctor with Clinical AI. G3. `decided`.
- **ADR-0006** Real doctor, real patients, real clinical data; training on real medicines, real pictures, and real X-rays. `decided` (user, 2026-12-02).
- **ADR-0007** Mobile (React Native + Expo) **architecture = Feature-Sliced Design (FSD)** + **TDD tests mandatory**. `decided` (user, 2026-11-29). Layers App/Processes(deprecated)/Pages/Widgets/Features/Entities/Shared; slices by business domain; segments ui/api/model/lib/config; import rule (slice imports only layers strictly below; app & shared are layer+slice); cross-entity `@x`; public API per slice; Steiger lint + generators; adopt incrementally. TDD: red→green→refactor; tests first per slice; Jest/Vitest + React Native Testing Library; contract tests vs frozen OpenAPI mock; coverage gate; safety non-regression. Backend Django unaffected. `[[Development]]`.
- **ADR-0008** Backend (Django 5.x + DRF) **architecture = CQRS** `https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs`. `decided` (user, 2026-11-29). Commands = business tasks mutate state via handlers + domain logic/validation (possibly async via Celery/outbox→Kafka); queries = read-only DTOs/projections, no domain logic; separate read/write models; eventual consistency; Transactional Outbox + idempotent consumers; apply where read/write asymmetry or collaboration exists (not simple CRUD). Complements ADR-0001 Django + ADR-0004 deterministic fusion. `[[Development]]`, `[[Big Data]]`.
- **`01-decisions.md`** = this file (source says missing; created; **not** in `vision/`, which stays unchanged).

## §14 Backend architecture = CQRS (decided user, 2026-11-29; ADR-0008)

- **Backend architecture = CQRS (Command Query Responsibility Segregation)** `https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs` for Django 5.x + DRF. **Commands** (write) mutate state via a command bus/handler with domain logic + validation + invariants; represent business tasks (e.g. "submit case", "validate report", "reupload imaging"), not low-level data updates; processed possibly async via Celery/outbox→Kafka. **Queries** (read) never alter data; return DTOs/projections optimized for the view; no domain logic. Separate read models & write models (single store first; separate stores/materialized views later if needed, kept in sync via outbox events + idempotent consumers). Benefits: independent scaling, optimized data schemas, security (write perms isolated), separation of concerns, simpler queries. Trade-offs: increased complexity, eventual consistency, messaging challenges (failures/dups/retries; use Transactional Outbox + idempotent consumers). Use where read/write asymmetry or collaboration exists; not for simple CRUD where unnecessary. Complements ADR-0001 (Django) and ADR-0004 (deterministic fusion). `[[Development]]`, `[[Big Data]]`.
- **TDD tests mandatory** (shared): pytest-django + factory_boy + DRF test client + TransactionTestCase; command/query handler tests; contract tests vs frozen OpenAPI mock; coverage gate. `[[QA DevOps Docs]]`.

## §13 Mobile architecture & TDD (decided user, 2026-11-29; ADR-0007)

- **Mobile architecture = Feature-Sliced Design (FSD)** `https://fsd.how/docs/get-started/overview/` for React Native + Expo app. Layers top→bottom: **App** (routing/entrypoints/providers/global styles) → **Processes** (deprecated; avoid; fold into features/app) → **Pages** (screens/activities) → **Widgets** (discouraged; prefer pages/features/shared) → **Features** (reused product interactions bringing business value) → **Entities** (business entities: user/case/report/…) → **Shared** (ui kit, api client, lib, config, i18n, routes). Slices partition by business domain; segments by purpose (`ui`, `api`, `model`, `lib`, `config`). **Import rule:** a slice imports only slices on layers strictly below; `app` & `shared` are layer+slice (segments import freely). Cross-entity references via `@x` notation. Public API per slice. Lint with Steiger; folder generators; adopt incrementally. Backend Django unaffected.
- **TDD tests mandatory.** Red→green→refactor; tests first for every slice/feature/entity; Jest/Vitest + React Native Testing Library; contract tests vs frozen OpenAPI mock; coverage gate in CI; no skipped tests without reason; tests co-located with slices. Safety non-regression (under-triage + red-flag recall) covered by tests. Backend: pytest-django + factory_boy + DRF test client + TransactionTestCase. `[[QA DevOps Docs]]`.
- **Platforms:** iOS and Android. Phones and tablets. Online-first with safe retry.
- **Does not change** §2 backend, §3 invariants, §4 imaging, safety, or sprints; only mobile build organization + test discipline.

## §12 Reconstruction notes

- med.md says files `00-project-overview.md`, `sprint-0…sprint-7-*.md`, `01-decisions.md`, `ADR-*`, `AGENTS.md`, `DATASETS.md`, `MODELS.md`; **many were missing when the workspace was first filled**. Created: `00-project-overview.md`, `01-decisions.md`, `AGENTS.md`, `docs/adr/*`, `docs/sprints/sprint-*`, `_project/*`. **`DATASETS.md`/`MODELS.md` NOT duplicated** — canonical remain `vision/datasets.md` + `vision/models.md` (steward QA); one fact, one home. `vision/` **unedited**.
- **Reconstructed sprint tickets are `proposal`, not the missing original texts.** Known IDs preserved. **P0/P1/P2 counts from `med.md` §6 are recorded; the reconstructed subset is not the full original set.**
- **2026-12-02 owner update:** real doctor, real patients, real data; training on real medicines, real pictures, and real X-rays; imaging and slot names frozen in §4 and §5. Older notes that say synthetic-only or leave imaging open are superseded by §1, §4, §5, and §7.

---
*Cross-links: `[[MedTriage-TN MOC]]` · `[[med]]` · `[[datasets]]` · `[[models]]` · `[[QA DevOps Docs]]` · `[[Product]]` · `[[Development]]` · `[[Clinical AI - ML]]` · `[[Big Data]]` · `[[Clinical Safety Compliance]]`.*
