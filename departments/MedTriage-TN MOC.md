---
tags:
  - moc
  - medtriage-tn
  - departments
---

# MedTriage-TN — Map of Content

> **Obsidian vault note.** Working title **MedTriage-TN**: clinical triage + imaging support for Tunisian-Arabic speakers, with a **real doctor**, **real patients**, and **real clinical data**. Training uses **real medicines**, **real clinical pictures**, and **real X-rays**. (`[[01-decisions]]` wins over `[[med]]`.)
>
> `vision/` is the historical source. Owner decisions from 2026-12-02 are in `[[01-decisions]]` and `[[AGENTS]]`.

## Source of truth (unchanged, not moved)

- `[[med]]` → `vision/med.md` — **MedTriage-TN Project Overview & Sprint Map** (architecture, model picks, data strategy, sprints S0–S7, conventions, safety, open questions). *Note: doc's own table lists `00-project-overview.md`; actual file here is `med.md`.*
- `[[datasets]]` → `vision/datasets.md` — **dataset register**. Says **read `01-decisions.md` first; it wins**.
- `[[models]]` → `vision/models.md` — **model register**. Same precedence.

`01-decisions.md` **wins** over the two registers and `med.md`. `00-project-overview.md`, sprint files, `ADR-0001`…`ADR-0008`, and `AGENTS.md` exist. Dataset cards record the licence stated by the source (S0-11).

> **Created 2026-11-29** (`vision/` unchanged; original sprint texts were missing): `[[01-decisions]]`, `[[00-project-overview]]`, `[[AGENTS]]`, `docs/adr/ADR-0001…0008`, `docs/sprints/sprint-*` (reconstructed S0–S7), `docs/planning/*`, `_project/`. **Updated 2026-12-02:** real doctor, real patients, real data; imaging and slot names frozen. See `[[01-decisions]]` §1, §4, §5, §7, §11.

## Cross-cutting corrections / conflicts (read before trusting)

1. **Backend framework**: `med.md` says **Flask**; **you chose Django → use Django 5.x + DRF** (see `[[Development]]`). Source doc not edited; `01-decisions.md` (if added) should record it. Flask→Django changes nothing in `[[Clinical AI - ML]]`, `[[Big Data]]`, `[[Clinical Safety Compliance]]`, `[[QA DevOps Docs]]`, `[[Product]]`.
2. **Imaging target is decided** (`[[01-decisions]]` §4, ADR-0002): **real chest X-rays** plus **real clinical pictures**. Brain MRI and bone stretch are not v1. `vision/datasets.md` and `vision/models.md` still mention brain MRI; they are not edited; `01-decisions.md` wins.
3. **"3 parallel tracks"** in `med.md` §7 = **ML / Platform / Mobile**; department split below is a **functional re-grouping**, not replacing those tracks.
4. **Staffing** is the existing department tracks plus the real treating doctor. Do not invent a headcount. `[[Product]]`.

## Departments (folders)

- `[[Clinical AI - ML]]` → `departments/clinical-ai-ml/` — **Clinical AI / ML Department**. Model slots end-to-end, including real X-rays, real pictures, and real medicines; lanes **Vision / ASR / Triage NLU**; adapters+registry; calibration; safety metrics; model cards for the real doctor to confirm.
- `[[Big Data]]` → `departments/big-data/` — **Big Data Department**. Kafka→Spark→**HDFS/HBase** warehouse; retraining on real doctor-validated cases; **gated promotion**; **data governance** (`DATASETS.md` stewardship with QA); leakage. `SYN-01/02` are fixtures only.
- `[[Development]]` → `departments/development/` — **Development Department**. **Django 5.x + DRF + JWT + Celery + Redis + PostgreSQL**; orchestrator; **deterministic fusion**; state machine; doctor review; **React Native**; **OpenAPI contract + mock**; audit; **no hard-coded model**. *(not Flask)*
- `[[QA DevOps Docs]]` → `departments/qa-devops-docs/` — **QA / DevOps & Documentation**. CI (`.github/workflows/ci-development.yml`); DoR/DoD; `.env` and API tokens stay out of git; **register steward**; contracts; release; **Word deliverable**; model/dataset cards; **SAMU/wording checks**.
- `[[Clinical Safety Compliance]]` → `departments/clinical-safety-compliance/` — **Clinical Safety & Compliance**. The real doctor signs red-flag rules, wording, KB-01, and **SAMU 190**; **under-triage + red-flag recall**.
- `[[Product]]` → `departments/product/` — **Product / Program** (optional). Vision; scope; tickets; **scope levers L1–L5**; milestones; **open questions**; tracks; not a build lane.

## Shared non-negotiables (all departments)

- **Rules before models**; red-flag **deterministic YAML**, signed by the real doctor, **override every ML output**.
- **Confidence-aware routing**; low confidence → the doctor (transcript confirm; doctor review); **partial results valid**; `EMERGENCY`→**SAMU 190** (police 197, civil protection 198).
- **Real doctor confirms the report**; `DOCTOR_REVIEW→VALIDATED`; patient wording is **"possible causes to discuss with a doctor" / "findings for the doctor to review"**. Medicine output is trained on real medicines and confirmed by the doctor.
- **Real data is in scope:** real patients, real cases, real medicines, real clinical pictures, real X-rays. `.env` and API tokens stay out of git. Record the licence stated by the source.
- **Models replaceable** (adapter + registry; nothing hard-coded). Slot names are frozen in `[[01-decisions]]` §5. **Fusion is not a trained model** and has no card.
- **Promotion only through the Sprint 6 gate**; **no regression on under-triage + red-flag recall**; first promotion owner is the treating doctor with Clinical AI; G3 needs ≥1 promoted + ≥1 rejected.
- **Reproducible**: data version + config + seed + command + environment; metrics + **95% CI**; calibration; model card; ONNX for imaging.

## Model slots (`[[01-decisions]]` §5)

`imaging` (real chest X-rays; ONNX) · `clinical_pictures` · `medicines` · `asr` · `image_quality_gate` · `burned_in_id_check` · `symptom_extractor` · `triage_router` · `conditions_ranker` · **fusion deterministic, not a model** · red-flag rules **not ML**. Brain MRI and bone stretch are not v1.

## Sprints (`med.md` §6; sprint files missing; not verified)

S0 foundations/contracts/compliance · S1 imaging + Grad-CAM · S2 Tunisian ASR · S3 triage NLU · **S4 backend Django** *(doc says Flask; you choose Django)* orchestrator/fusion/doctor review · S5 React Native · S6 Kafka/HDFS/HBase/Spark retraining+promotion · S7 integration/QA/docs/release/demo. P0/P1/P2. **M0–M4**. Labels incl. `ml-vision ml-asr ml-nlu backend mobile data-platform devops docs safety compliance spike blocked`. `S{sprint}-{nn}` / `feat/…` / `S…: …`. 1 SP ≈1.5–2h; ~8–10 SP/person/week; >8 split; DoR/DoD.

## Obsidian conventions

- Open **`mini-projet/`** as a vault (**Open folder as vault**). This note + folders are inside it; **original `vision/` unchanged**.
- `.obsidian/app.json` seeded `{}`. **Obsidian CLI can't run here** (snap-confine); no CLI action claimed. (`/snap/bin/obsidian` exists.)
- **Wikilinks** `[[Note]]`, section `[[med#…]]`, alias `[[Note|alias]]`, embed `![[…]]`. **Unique note names.** Cross-links `[[Clinical AI - ML]]` ↔ `[[Big Data]]` ↔ `[[Development]]` ↔ `[[QA DevOps Docs]]` ↔ `[[Clinical Safety Compliance]]` ↔ `[[Product]]`.
- Tags `#department/…`, `#moc`, `#source`, `#proposal`, `#safety`, `#compliance`.

## Resolved (user, 2026-12-02)

Staffing is the department tracks plus the real doctor (~2h/sprint). Production is Kafka + Spark + HDFS + HBase; `lite` is local dev. Imaging is real chest X-rays plus real clinical pictures. Slot names, G0/G2/G3, SAMU 190, and the promotion owner are in `[[01-decisions]]`. Scope levers **L1** drop voice · **L2** 5 specialties/≤25 conditions · **L3** thread-pool · **L4** thin Hadoop slice · **L5** simpler viewer.

## What I did / didn't

Created folders + notes only. **Did not** move/rename/edit `vision/`, create `01-decisions.md`, run Obsidian CLI, invent verified facts/licences/headcount, or resolve clinical/legal/imaging conflicts.

> **Update 2026-11-29:** created `01-decisions.md`, `00-project-overview.md`, `AGENTS.md`, `docs/adr`, reconstructed `docs/sprints`, `docs/planning`, `_project/` workspaces, and populated `feat-departement-*`. **`01-decisions.md` wins.** `vision/` stays unedited.
> **Update 2026-12-02:** real doctor, real patients, real clinical data; training on real medicines, real pictures, and real X-rays. Imaging and slot names are frozen. Older notes that say synthetic-only are superseded by `[[01-decisions]]` §1, §4, §5, and §7.
