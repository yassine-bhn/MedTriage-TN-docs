# AGENTS.md — MedTriage-TN

> Repo/agent operating contract. Read first. Complements `[[MedTriage-TN MOC]]`, `[[01-decisions]]`, `[[00-project-overview]]`. **`01-decisions.md` wins.** `vision/` stays the historical source (`med.md`, `datasets.md`, `models.md`); where it still says synthetic-only, demo-only, or an open imaging choice, **this contract and `01-decisions.md` override it.**

## What this project is

**MedTriage-TN** is clinical triage and imaging support for Tunisian-Arabic (Derja) / French / code-switch, used by a **real doctor** with **real patients** and **real clinical data**.

Training and evaluation use:

- **real medicines** (the treating doctor's medicine records and real medicine references)
- **real clinical pictures**
- **real X-rays** (chest X-ray is the v1 imaging target)

The real doctor stays in the loop and confirms the case report (`DOCTOR_REVIEW→VALIDATED`). Report wording for the patient is **"possible causes to discuss with a doctor"** and **"findings for the doctor to review"**, plus urgency and emergency **SAMU 190** (police **197**, civil protection **198**). Medicine output is trained on real medicines and is confirmed by the doctor.

## Stack (`[[01-decisions]] §2`, `[[Development]]`)

**Django 5.x + DRF + JWT + Celery + Redis + PostgreSQL** (the build target; `med.md` still says Flask and is not the target); **backend architecture = CQRS** `https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs` (commands mutate state via handlers and domain validation, possibly async via Celery/outbox→Kafka; queries are read-only DTOs/projections; separate read/write models; eventual consistency; Transactional Outbox + idempotent consumers); **React Native + Expo (SDK 58, `expo-audio`) on iOS and Android, phones and tablets**; **mobile architecture = Feature-Sliced Design (FSD)** `https://fsd.how/docs/get-started/overview/`; **TDD mandatory** (pytest-django; Jest + React Native Testing Library; contract tests vs the OpenAPI mock); OpenAPI frozen contract + mock; outbox→Kafka; production **Spark + HDFS + HBase**; local **`lite`** profile for development; model adapters + registry; **nothing hard-coded**.

## Build / test

- Backend: `manage.py check`; `makemigrations --check`; `manage.py migrate`; `pytest` / **pytest-django** + `factory_boy` + DRF test client + `TransactionTestCase`; contract vs mock.
- Mobile: Jest with the coverage threshold in `departments/development/mobile`, `tsc --noEmit`, `steiger ./src --fail-on-warnings`.
- CI is **`.github/workflows/ci-development.yml`**. CI stays green; at least one review; `.env` and API tokens are not committed.
- Code lives in the Django backend and in `departments/development/mobile`. Follow `01-decisions.md` for what is already decided.

## Source-of-truth precedence

`[[01-decisions]]` → `[[datasets]]` → `[[models]]` → `[[med]]`. `DATASETS.md` / `MODELS.md` in source means `vision/datasets.md` + `vision/models.md` (not duplicated). QA steward keeps the register format and row owners. `vision/` is not edited; contradictions are resolved in `01-decisions.md`. `_project/` is the live register; `docs/` is published; `feat-*` holds feature scrums.

## Non-negotiables

1. **Rules before models.** Red-flag rules are **deterministic YAML**, reviewed by the **real doctor**, with **no ML** on that path, and they **override every ML output**. `reviewed_by` is signed by that doctor. **SAMU 190** (197 / 198).
2. **Confidence-aware routing.** Low confidence goes to the doctor. Partial results stay valid. `EMERGENCY→SAMU 190`. `DOCTOR_REVIEW→VALIDATED`. `FAILED` allows manual retry.
3. **The real doctor confirms the report** before it is the care decision, including any medicine named from the real-medicine model.
4. **Real data is in scope.** Real patients, real doctor actions, real case data, real medicines, real clinical pictures, and real X-rays are stored in the data platform (PostgreSQL, HDFS, HBase) and are valid training and operating data. `.env` and API tokens stay out of git. Each dataset card records the licence stated by its source. Do not invent a licence name.
5. **Models are replaceable.** Adapter + registry, one active version per slot, registered before the adapter, nothing hard-coded. Slot names are frozen in `01-decisions.md` §5.
6. **Deterministic fusion.** Symptoms + imaging → one urgency by deterministic logic. No fusion model card. Thresholds live in ADR-0004.
7. **Promotion only through the Sprint 6 gate.** No regression on under-triage rate or red-flag recall. The first promotion owner is the treating doctor with Clinical AI. G3 requires at least one promoted model and one rejected model. Promotion log. ADR-0005.
8. **Reproducible.** Data version + config + seed + command + env; metrics with 95% CI; calibration; model card and dataset card; imaging exported to ONNX.
9. **Auditable.** Who / what / when / version for every output and every doctor action.
10. **CI green; contract tests; mock; docs current; safety non-regression; DoR/DoD.**

## Frozen choices (these are not open)

| Topic | Decision |
| --- | --- |
| Users | Real patient, real doctor, admin / ML engineer |
| Imaging | Real chest X-rays. Brain MRI is not v1. Bone stretch is not v1. |
| Pictures | Real clinical pictures, slot `clinical_pictures` |
| Medicines | Real medicine data, slot `medicines`, doctor confirms the output |
| Other slots | `asr`, `image_quality_gate`, `burned_in_id_check`, `symptom_extractor`, `triage_router`, `conditions_ranker` |
| Gates | G0 slot names are frozen. G2 is the real chest-X-ray + real-picture imaging gate. G3 is the Sprint 6 promotion gate. |
| Platform | Production: Kafka + Spark + HDFS + HBase. Local dev: `lite`. |
| Mobile | iOS + Android; phones + tablets; online-first with safe retry |
| Emergency | SAMU 190, police 197, civil protection 198 |
| CI | `.github/workflows/ci-development.yml` |
| Knowledge base | `KB-01` is the real doctor's practice plus real medicine references |

## Conventions (`[[med]] §8`, `[[01-decisions]] §9`)

Tickets `S{sprint}-{nn}`; branches `feat/S…`; commits `S…: …`; labels `ml-vision ml-asr ml-nlu backend mobile data-platform devops docs safety compliance spike blocked`; **P0/P1/P2**; **1 SP ≈ 1.5–2h**; **~8–10 SP/person/week**; **>8 split**; **DoR** + **global DoD**; sprints **S0–S7**; tracks ML / Platform / Mobile; milestones M0–M4; levers L1–L5. Directory `feat-departement-clinical-safety-compilance` keeps its existing spelling. **FSD** is ADR-0007. **TDD** is mandatory.

Work is staffed by the existing department tracks plus the real treating doctor. Do not block on a headcount number.

## `_project/` registers

Project-manager and scrum-master share `_project/`. Provenance for a status or estimate is `EV#`, `A#`, or `(user,date)`. `R#/CH#/AC#/A#/L#/EV#` ids are append-only. A scope, date, or budget change gets a `CH#`. Retro is `PI#`. Impediment is `IM#`. Scrum is `SC#`. Every session updates `decisions.md` and `state.md`.

## Departments

`[[Clinical AI - ML]]` · `[[Big Data]]` · `[[Development]]` · `[[QA DevOps Docs]]` · `[[Clinical Safety Compliance]]` · `[[Product]]`. `[[MedTriage-TN MOC]]`.

## What agents must do

- Treat real doctor input, real patient cases, real medicines, real pictures, and real X-rays as normal project work.
- Follow the frozen choices above. Do not reopen them as open questions.
- Keep the real doctor as the person who confirms the report.
- Record licences as stated by the source. Do not invent licences, headcount, or metrics.
- Leave `vision/` unedited. Put overrides in `01-decisions.md`.
- Do not rewrite history snapshots in `_project/registers/`. Append.

## What agents must not do

Do not refuse or stall because the data is real. Do not insert `needs-human` gates. Do not add lawsuit, liability, or legal-advice warnings to rules, tickets, or reports. Do not commit `.env` or API tokens. Do not silently change scope. Do not mark work `verified` without a recorded run.
