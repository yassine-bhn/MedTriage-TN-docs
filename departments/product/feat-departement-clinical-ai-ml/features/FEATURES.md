---
tags: [feature, proposal, planning]
---

# FEATURES — all features needed in this project (master inventory)

Source-of-truth: `[[med]]`, `[[models]]`, `[[datasets]]`, `[[MedTriage-TN MOC]]`, `[[Clinical AI - ML]]`, `[[Development]]`, `[[Clinical Safety Compliance]]`, `[[Big Data]]`, `[[QA DevOps Docs]]`, `[[Product]]`. **Proposal; nothing verified; no code; nothing executed.** "all features needed in this projects" read as: complete project-wide inventory + full clinical-ai-ml-owned set. `P` = P0/P1/P2 per `med.md` §6 (**source-stated, unverified**); **P0** needed for end-to-end demo · **P1** should · **P2** stretch. Owner = department; `CAIML` = `clinical-ai-ml` owned; `shared`/`handoff` marked. `blocked`/`needs-human`/`TBD` honest.

## Project-level features (`med.md` §1) — every feature

| # | Feature | Sprint(s) | P | Owner | CAIML role |
|---|---|---|---|---|---|
| F1 | **Triage by voice or text**: Derja/French/code-switch → transcript (patient confirm/edit) → structured symptoms → urgency + recommended specialty + *possible* causes + follow-up questions | S2,S3 (+S4 fusion) | P0 | CAIML + Development + Clinical Safety | owns ASR + NLU + safety; not diagnosis |
| F2 | **X-ray analysis**: upload/scan → image check → findings + calibrated confidence + heatmap | S1 (+S4,S5) | P0 | CAIML + Development | owns `imaging` + gatekeeper + Grad-CAM; **target blocked** |
| F3 | **Orchestration**: ordered models, deterministic fusion → case report → route to doctor | S4 | P0 | Development | clinical output contract; **fusion not a model, not owned** |
| F4 | **Doctor validation → learning loop**: validate/correct → event → Kafka → HDFS/HBase → Spark retrain dataset → retrain → **gated promotion** | S4,S6 (+S3) | P0 | Development + Big Data + CAIML + Clinical Safety | retraining + gate participation; **promotion only Sprint 6** |
| F5 | Patient GUI + Doctor GUI (same app, roles) | S5 (+S0 contracts,S7) | P0 | Development | handoff outputs/wording; transcript-confirm UX |
| F6 | Data cleaning | S1,S2,S3,S6 | P0/P1 | CAIML + Big Data | cleaning for ML + leakage/dedup; data platform shared |
| F7 | OCR | S1 (S1-15 burned-in IDs), S4 (S4-19 printed reports/prescriptions) | P1 | CAIML + Development | `identifier check` + OCR handoff; no PII; de-id |
| F8 | Doctor validates / diagnoses → final label + signature | S4,S5 | P0 | Development + Clinical Safety | doctor decides; `DOCTOR_REVIEW→VALIDATED`; no diagnosis by system |
| F9 | Doctor recommendation model | S4 (rules→S4-14) → S6 (learned→S6-19) | P0/P1 | CAIML + Clinical Safety + Development | triage router rules→learned; rules first; safety non-regression; clinical-ai-ml implements, content clinical-owned |
| F10 | Prediction models + API | S1–S4 | P0 | CAIML + Development | model slots; API=Django **not owned**; no hard-coded model |
| F11 | Mobile app that scans + model retrains | S5 + S6 | P0/P1 | Development + CAIML + Big Data | ASR→mobile handoff; scan→imaging; retraining loop; mobile **not owned** |
| F12 | Hybrid DB + warehouse: PostgreSQL + Redis + Kafka + HDFS + HBase + Spark | S4,S6 | P0 | Big Data + Development | CAIML provides events/outputs; platform **not owned**; open Q HBase/Spark mandatory vs hybrid; `lite` |
| F13 | Reproducible model/data pipeline + model registry + gated promotion | S0,S1,S2,S3,S6,S7 | P0 | CAIML + Big Data + QA DevOps Docs | reproducible; registry; **no regression under-triage + red-flag recall**; first promotion owner; G3; ADR-0005 (`docs/adr`, `DEFAULT`; first-owner `needs-human`) |
| F14 | Safety/compliance: rules-before-models, no diagnosis, wording, no real patient data, consent, Tunisian law, SAMU 190, clinician sign-off | all | P0 | Clinical Safety (human) + CAIML | clinical-ai-ml conforms; **not owned**; `reviewed_by pending`; not legal advice |
| F15 | End-to-end demo | S7 (+M1/M4) | P0 | all + QA DevOps Docs | contribute model cards + reproducibility; demo data synthetic |
| F16 | Deliverables: GitHub repo, Hugging Face model, Word file (dataset + subject description) | S7 (S7-07/08/09), S0 | P0/P1 | QA DevOps Docs + CAIML | public→HF at S7 with licence+attribution; model/dataset cards; attribution reuse; **nothing published** |
| F17 | **Frozen contracts** (OpenAPI + mock, event schema, model adapter contract) | S0 (M0),S4 | P0 | Development + QA DevOps Docs + Big Data | model adapter contract conformance; `imaging` fixed; slots TBD until G0; **not owned** |
| F18 | **Out of scope v1**: real patient data, clinical deployment, prescriptions/dosages, video, payments, EHR | — | — | Clinical Safety + Product | excluded; bone/other slots stretch; 3D/multi-modal stretch; chest vs brain **blocked** |

## Clinical-AI / ML-owned features (detail in `features/clinical-ai-ml/`)

### Cross-cutting — `[[CROSS-CUTTING]]`

| ID | Feature | Sprint | P | Labels |
|---|---|---|---|---|
| FEAT-CAIML-00 | Model registry + adapter slots; register before adapter; one adapter name per slot; `imaging` fixed; other names `TBD` until G0; nothing hard-coded | S0+ | P0 | ml-*, backend, devops |
| FEAT-CAIML-01 | Reproducibility + provenance + **licensing/attribution** (S0-11); data version+config+seed+command+env; not re-runnable→not registered; gated Day 1; `blocked` if unclear; no PII; DICOM de-id | S0+ | P0 | devops, docs, safety, blocked |
| FEAT-CAIML-02 | **Safety metrics + calibration framework**: metrics +95% CI; calibration (reliability/ECE); **under-triage** + **red-flag recall**; no regression; CI green | S1–S6 | P0 | safety, ml-* |
| FEAT-CAIML-03 | **No-diagnosis wording + doctor-in-loop guardrails**: never "you have X"; "possible causes to discuss with a doctor"/"findings for the doctor to review"; urgency + emergency; `EMERGENCY`→SAMU 190; `DOCTOR_REVIEW→VALIDATED`; partial results; confidence-aware→human | all | P0 | safety, compliance, docs |
| FEAT-CAIML-04 | **Model card + gated promotion** `[[models]]` §4–§6: registered-model fields; promotion log; min training evidence; **one full retraining cycle + Sprint-6 gate**; first promotion owner; **G3** (≥1 promoted + ≥1 rejected); ADR-0005 (`docs/adr`, `DEFAULT`; first-owner `needs-human`); public→HF S7 | S0,S6,S7 | P0 | safety, devops, docs |
| FEAT-CAIML-05 | **Clinical output contract for deterministic fusion** (handoff to `[[Development]]`); fusion not a model; no card; ADR-0004 (`docs/adr`, `proposal`; clinician `needs-human`) | S3,S4 | P0 | ml-*, backend, safety |
| FEAT-CAIML-06 | **Model candidate shortlists** (re-check cards; nothing verified; `TBD` sizes/versions/licenses; gated; Moroccan-Darija comparison-only; RAD-DINO research-only; no derivative redistribution) | S1,S2,S3 | P1 | ml-*, blocked, needs-human |

### Vision lane (Sprint 1; S1-16 bone stretch; S1-15 ID; S4-19 OCR handoff) — `[[VISION-LANE]]`

| ID | Feature | P |
|---|---|---|
| FEAT-CAIML-V01 | `imaging` model slot; **target blocked** (chest vs brain-MRI conflict + `[[01-decisions]]` §4 `blocked`); candidates timm EfficientNet-B0 / MobileNetV3; chest TorchXRayVision DenseNet121 **only if chest chosen**; baseline+gatekeeper; select by val+calibration not size; ONNX; fits one free-GPU; public/synthetic; limitation text | P0 |
| FEAT-CAIML-V02 | image **gatekeeper** slot; accept/reject + reason; negatives NEG-01…05; `NEEDS_REUPLOAD`; phone-photo/source-confounding; `NEG-05` needs-human | P0 |
| FEAT-CAIML-V03 | **Grad-CAM** heatmap | P0 |
| FEAT-CAIML-V04 | **calibrated confidence** (imaging) | P0 |
| FEAT-CAIML-V05 | **ONNX** export + size/opset/CPU latency + rejected-image reason | P0/P1 |
| FEAT-CAIML-V06 | **burned-in identifier check** slot (S1-15); DICOM de-id; burned-in PHI detection; `identifier check` name TBD until G0 | P1 |
| FEAT-CAIML-V07 | **OCR handoff** printed reports/prescriptions (S4-19 handoff); no PII; human verify | P2 |
| FEAT-CAIML-V08 | **bone model stretch** (S1-16); BONE-01 MURA / BONE-02 FracAtlas; **only after G2**; `needs-human`; `blocked` | P2 |
| FEAT-CAIML-V09 | **leakage + de-dup log** `[[datasets]]` §6; exact hash + near-dup; patient/source/cluster split; **never random image-level**; frozen; source-confounding; test not used to choose; source-family merge; before any metric | P0 |
| FEAT-CAIML-V10 | **imaging dataset spike** IMG-01/02/03 verify + **ADR-0002** (`docs/adr`, empty; not resolved); spike deliverable before training; `TBD`; nothing verified; `blocked` | P0(spike) |

### ASR lane (Sprint 2; slot `asr`; synthetic SYN ASR eval) — `[[ASR-LANE]]`

| ID | Feature | P |
|---|---|---|
| FEAT-CAIML-A01 | `asr` slot Tunisian voice→text; Derja/French/code-switch; language + confidence | P0 |
| FEAT-CAIML-A02 | **ASR bake-off** on own Tunisian test set; smallest model meeting **symptom-term-recall**; shortlist Qwen3-ASR-0.6B/1.7B, Whisper small/medium/large-v3-turbo + community Tunisian, Whisper-large-v3 Tunisian code-switch NADI-2026, Cohere Transcribe Arabic (gated; request Day 1), Gemma 4 E2B/E4B; Moroccan-Darija comparison-only; nothing verified | P0 |
| FEAT-CAIML-A03 | **LoRA/QLoRA adaptation**; fits one free-GPU; if adaptation doesn't beat best off-the-shelf on local test → **record + ship better** | P0/P1 |
| FEAT-CAIML-A04 | **Tunisian corpus licence audit** ASR-01; named corpora (TunSwitch, TARIC, LinTO-TN, TUNIFRA, TEDxTN, FARUKxAUTO/tunisian-asr-cleaned; Tunisian Derja CC-BY-SA-4.0 not medical; AHD/ArSyra check licence+ToS; TunSymptoms); audit train/adapt/publish/non-commercial/share-alike/attribution/PII/coverage; gated Day 1; `blocked`; no medical; `TBD` | P0 |
| FEAT-CAIML-A05 | **volunteer local test set ASR-LOCAL-01**: metadata only; local-only; eval-only; never trained/adapted/uploaded/shared; no paths/filenames; consent form version+date; signed separate; retention; withdrawals count; **only local-weight models may hear it**; hosted/API public-only; no PII logs/git; fictional scenarios | P0 |
| FEAT-CAIML-A06 | **mandatory transcript confirmation + edit** `NEEDS_CONFIRMATION`; non-gated fallback; **text fallback**; synthetic **SYN** ASR eval; transcript confirm/edit handoff to `[[Development]]` mobile | P0 |
| FEAT-CAIML-A07 | ASR **confidence + language** output; low→human | P0 |
| FEAT-CAIML-A08 | ASR model card + registered model | P1 |

### Triage NLU lane (Sprint 3; slots symptom extractor + triage router; conditions ranker; red-flag rules) — `[[TRIAGE-NLU-LANE]]`

| ID | Feature | P |
|---|---|---|
| FEAT-CAIML-N01 | **normalization**: ArabiziKit (Maghrebi) + own lexicon; measure; Tunisian-poor; `TBD` | P0 |
| FEAT-CAIML-N02 | **symptom extractor** slot; Qwen3-1.7B/4B or Gemma 4 E2B/E4B (Apache-2.0; Tunisian); few-shot + JSON-schema; optional LoRA; name `TBD` until G0; nothing verified | P0 |
| FEAT-CAIML-N03 | **triage router** slot; specialty + fallback **General medicine**; Qwen3-Embedding-0.6B + logistic/kNN; calibrated; **rules→learned S4-14→S6-19**; `triage router` name `TBD`; **risk ranker ≠ diagnosis** | P0 |
| FEAT-CAIML-N04 | **conditions ranker**; classical ML on structured symptoms; DDXPlus (CC-BY-4.0 synthetic respiratory/ENT; **not stomach pain**); clinician-reviewed KB; KB-01 | P0 |
| FEAT-CAIML-N05 | **deterministic red-flag engine interface**; rules first; **no ML**; clinician-owned content `[[Clinical Safety Compliance]]`; `reviewed_by pending→signed`; **override every ML output**; `EMERGENCY`→SAMU 190; configurable; clinical-ai-ml implements loader + eval; no card | P0 |
| FEAT-CAIML-N06 | **under-triage + red-flag recall** evaluation; headline safety; no regression; frozen test | P0 |
| FEAT-CAIML-N07 | **TunSymptoms** seed + **frozen test** + **SYN-01** + clinician **KB-01**; build one (no ready Tunisian dataset confirmed; email authors); synthetic; clinician review; `pending`; `TBD`; synthetic SYN eval; public-guidelines only; not medical | P0 |
| FEAT-CAIML-N08 | **learned triage router** S6-19; after rules; safety non-regression; gated Sprint-6; nothing verified | P1 |
| FEAT-CAIML-N09 | **KB-01** clinician knowledge base; public guidelines only; `pending`→clinician; `TBD` | P1 |
| FEAT-CAIML-N10 | triage NLU model card + registered model | P1 |

### Sprint-6 retraining + gated promotion (with `[[Big Data]]`) — `[[RETRAINING-SPRINT6]]`

| ID | Feature | P |
|---|---|---|
| FEAT-CAIML-R01 | retraining contribution: `VALIDATED` + doctor labels/corrections → retraining dataset (handoff `[[Big Data]]`); pseudonymous; no PII; no real patient data | P0 |
| FEAT-CAIML-R02 | **gated promotion** Sprint-6 gate; no regression under-triage + red-flag recall; metrics+CI; calibration; safety non-regression; **first promotion owner**; G3; ADR-0005 (`docs/adr`, `DEFAULT`; first-owner `needs-human`); reproducible | P0 |
| FEAT-CAIML-R03 | **one complete retraining cycle incl. gate** `[[models]]` §6 | P0 |
| FEAT-CAIML-R04 | reproducible retraining artifacts (data version+config+seed+command+env; model card; not re-runnable→not registered) | P0 |
| FEAT-CAIML-R05 | **learned triage router promotion** S6-19 (=N08) | P1 |
| FEAT-CAIML-R06 | `SYN-02` synthetic event stream contribution (schema; no PII) `[[Big Data]]` | P1 |

## Features NOT owned by clinical-ai-ml (listed for completeness; do not duplicate other `feat-departement-*`)

`[[Development]]`: Django 5.x+DRF+JWT+Celery+Redis+PostgreSQL (**CQRS `ADR-0008`**); OpenAPI frozen contract + mock S0-06; orchestrator + 13 persisted states; **deterministic fusion** (ADR-0004); doctor review `DOCTOR_REVIEW→VALIDATED` & routing `S4-14→S6-19` (`F-DEV-15`); audit; `model_versions`; adapters+registry (clinical-ai-ml supplies models); EMERGENCY→SAMU 190; `model adapter contract`; React Native + Expo SDK55 (expo-audio, **FSD `ADR-0007`**, TDD); transcript-confirm UX; scan/upload; SAMU UI; attribution About; no PII logs. `[[Big Data]]`: Kafka+outbox; Spark Structured Streaming + batch; HDFS Parquet; HBase; retraining dataset; registry `model_versions`; gate mechanics; synthetic `SYN-02`; governance stewardship (format QA-owned); `lite`. `[[Clinical Safety Compliance]]`: clinical sign-off; red-flag **content**; wording final; `SAMU 190` confirm; clinician `KB-01`; consent; Tunisian law/INPDP; hazard/incident/CAPA; not legal advice; human. `[[QA DevOps Docs]]`: CI (incl. TDD/FSD/Steiger); global DoD/DoR; no-PII checks; register steward; Word deliverable; release; env/deploy/runbooks (`F-QA-13`); `[[AGENTS]]`; `[[01-decisions]]` (wins); `docs/adr` `ADR-0001…0008` (`proposal`/`decided`/`blocked`). `[[Product]]`: `F-PROD-01..06` vision/scope/milestones/conventions/open Qs/scope levers L1–L5/S7 alignment; not a build lane.

## Scope levers (`med.md` §7; use only what you need; proposal)

L1 text-first drop Sprint 2 P0 + voice recorder (~40 SP; lose voice) · L2 5 specialties / ≤25 conditions v1 (~8 SP; lose coverage) · L3 thread-pool not Celery S4-07 (~3 SP; lose crash recovery/scaling; **not clinical-ai-ml**) · L4 Hadoop thin slice 1 streaming + 1 HBase + 3 queries (~12 SP; lose depth; **not clinical-ai-ml**) · L5 doctor viewer no window/level/side-by-side (~4 SP; lose polish; **not clinical-ai-ml**). Team size unknown; open Q which levers.

## Known canonical ticket IDs (`med.md` §10; original sprint packs missing; reconstruction `proposal`; unverified — cross-reference only)

S0-06 (mock API), S0-09 (clinician ~2h/sprint human), S0-11 (licence+provenance); S1-03, S1-15, S1-16; S2-04, S2-07; S3-05; S4-02, S4-11, S4-12, S4-14, S4-19; S5-08, S5-11; S6-09, S6-11, S6-14, S6-19; S7-07, S7-08, S7-09, S7-10. My `tickets/` proposals are separate `[proposal]`, not a reconstruction of missing packs; canonical `docs/sprints/`,`scrums/scrum-S*`,`features/F-ML-*`.

## Open questions / not invented (`med.md` §11 + found; human)

1 team size/weeks→levers; 2 HBase/Spark mandatory vs any hybrid DB+warehouse; 3 **chest X-ray vs bone/MRI + med↔registers + `[[01-decisions]]` §4 (imaging `blocked`/`needs-human`)**; 4 clinician ~2h/sprint + sign + legal; Django (user) vs doc Flask; original `med.md` packs missing; canonical `docs/sprints/` reconstructed; `docs/adr` ADR-0002/0004/0005/0006 now filled `proposal`; `NEG-05`; `KB-01`; gated access (Cohere); `SAMU 190`; `G0/G2/G3`; slot names pre-G0; `S1-15/16`, `S4-14/19`, `S6-19`; `SYN-01/02`; `ASR-LOCAL-01` `TBD`; free-GPU; licences; INPDP; all `TBD`.
