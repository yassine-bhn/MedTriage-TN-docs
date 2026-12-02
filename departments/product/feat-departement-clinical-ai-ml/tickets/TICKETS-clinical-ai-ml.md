---
tags: [tickets, clinical-ai-ml, proposal]
---

# TICKETS — clinical-ai-ml (proposal; nothing verified; nothing executed)

Source `[[01-decisions]]`→`[[datasets]]`→`[[models]]`→`[[med]]`; template `[[TICKET-TEMPLATE]]`; features `[[features/FEATURES]]`; scrums `[[scrums/SPRINT-MAP]]`. **`[proposal]`, not a reconstruction of missing canonical packs; known canonical IDs cross-referenced. No code; no invented metrics/licences/clinical/legal; no real patient data; no PII; `TBD`/`needs-human`. Not a medical device; never diagnosis.** `P0/P1/P2`. `S{sprint}-{nn}`. `feat/S…` `S…: …`. Labels per template. `SP` proposed. DoR/DoD per template. **`[[Clinical Safety Compliance]]`.**

## Sprint 0 — foundations / contracts / compliance (`[[scrums/S0-scrum]]`)

### S0-11 · Licence + provenance audit (DATASETS + MODELS; S0-11)
`P0` · `5 SP` · `safety` `compliance` `blocked` · **Depends on:** none · canonical `S0-11`
**Why / context:** `[[datasets]]` §1 / `[[models]]` §1; `[[01-decisions]]` §7; nothing verified; `TBD`. 
**Scope:** For every dataset/model candidate: row in `DATASETS.md`/`MODELS.md` (`[[datasets]]`/`[[models]]`, not duplicated; steward `[[QA DevOps Docs]]`); **look before fetch**; licence filled before download; **copy licence + attribution at download**; record source/version; **gated request Day 1 + log date**; `DATASETS §9` + model cards + app About + Word; **`blocked` + `needs-human` if unclear/incompatible; don't guess; no invented licence; no real patient data.** Re-check card on adoption. 
**Done when** - [ ] every candidate has a register row + licence status `candidate/approved/rejected`; `TBD`→replace; nothing silently `verified`. - [ ] attribution recorded. **Out of scope:** final legal licence decision `needs-human` `[[Clinical Safety Compliance]]`. 

### S0-90 · Model registry + adapter contract scaffold `[proposal]`
`P0` · `3 SP` · `ml-*` `backend` · **Depends on:** S0-11 · **G0** · `ADR-0003`
**Why / context:** `[[models]]` §1; `[[01-decisions]]` §3.4/§5; ADR-0003. 
**Scope:** adapter + registry active version per slot; registered before adapter; one adapter name per slot; `imaging` fixed; others `TBD` until **G0**; nothing hard-coded; reproducible; no card for fusion; no ML red-flag. 
**Done when** - [ ] slot list + adapter contract documented; `imaging` fixed; no model hard-coded. **Out of scope:** naming other slots final at G0 `needs-human`. 

### S0-91 · Reproducibility + provenance checklist `[proposal]`
`P0` · `3 SP` · `devops` `docs` `ml-*` · **Depends on:** S0-90
**Scope:** data version+config+seed+command+environment; metrics+95% CI; calibration; not re-runnable→not registered; no secrets/PII; no real data. 
**Done when** - [ ] checklist + model/dataset card templates (`[[models]]` §4/§7 + `[[datasets]]` §7); reproducible run definition. 

### S0-92 · Safety-metrics + calibration framework `[proposal]`
`P0` · `3 SP` · `safety` `ml-*` · **Depends on:** `[[Clinical Safety Compliance]]` · canonical safety
**Scope:** metrics +95% CI; calibration (reliability/ECE); **under-triage rate + red-flag recall** headline; **no regression on promotion**; CI green; no diagnosis. 
**Done when** - [ ] metric definitions + eval harness plan + no-regression rule; `[[Clinical Safety Compliance]]` review. 

### S0-93 · No-diagnosis wording + doctor-in-loop checklist `[proposal]`
`P0` · `2 SP` · `safety` `compliance` `docs` · **Depends on:** `[[Clinical Safety Compliance]]`
**Scope:** never "you have X"; **"possible causes to discuss with a doctor"/"findings for the doctor to review"**; urgency + emergency; `EMERGENCY`→**SAMU 190** (configurable; 197/198; clinician-confirmed); `DOCTOR_REVIEW→VALIDATED`; no prescriptions/dosages v1; limitation + card wording `[[models]]`. 
**Done when** - [ ] wording checklist + model-card wording; `reviewed_by pending→signed`. `needs-human`. 

### S0-94 · Red-flag engine interface + review path `[proposal]`
`P0` · `3 SP` · `safety` `ml-nlu` · **Depends on:** `[[Clinical Safety Compliance]]` `ADR-0004` `needs-human`
**Scope:** load **deterministic YAML**; **no ML in red-flag path**; **override every ML output**; rules first; `reviewed_by pending→signed`; `EMERGENCY`→SAMU 190; CAIML implements loader+eval; **content `[[Clinical Safety Compliance]]`; not owned.** 
**Done when** - [ ] interface + eval hook; no ML; human-review gate. **Out of scope:** rule content; clinician sign `needs-human`. 

### S0-95 · No-real-patient-data / no-PII / no-secrets checklist `[proposal]`
`P0` · `2 SP` · `compliance` `devops` `safety` · **Depends on:** `[[Clinical Safety Compliance]]` · `ADR-0006`
**Scope:** no real patient data; public/synthetic/consented; no PII/raw audio/patient images; no secrets; `.env` not committed; DICOM de-id; burned-in ID; pseudonymous; volunteer local-only eval-only never uploaded; no PII in events/logs/git; no upload real data to Kaggle/Colab/HF; **Tunisian 2004-63 + INPDP `needs-human`; not legal advice.** 
**Done when** - [ ] checklist + no-PII review hook `[[QA DevOps Docs]]`. 

## Sprint 1 — Vision lane (`[[scrums/S1-scrum]]`, `[[VISION-LANE]]`)

### S1-01 · Imaging dataset spike + ADR-0002 `blocked` `needs-human` `[proposal]`
`P0` `spike` · `5 SP` · `ml-vision` `blocked` · **Depends on:** S0-11 · canonical-adjacent `ADR-0002` · `[[01-decisions]]` §4
**Scope:** verify IMG-01/02/03 host/URL, **licence**, images, patients, **patient IDs**, **label provenance** (who/unknown), patient-level split; replace `TBD`; **nothing verified; `blocked` if licence unclear; source-family merge; record dataset + split in `ADR-0002`.** **Imaging target `blocked` `needs-human`; no training until human decision.** 
**Done when** - [ ] register rows + `Verified`; `ADR-0002` drafted (not resolved). 

### S1-02 · `imaging` model baseline + train + eval `[proposal]`
`P0` · `8 SP` · `ml-vision` `blocked` · **Depends on:** S1-01 (`blocked`) · S1-03 · S1-04 · `[[01-decisions]]` §4
**Scope:** baseline + selected candidate (per chosen target; timm EfficientNet-B0/MobileNetV3; chest TorchXRayVision **only if chest**; RAD-DINO reference-only; nothing verified); train reproducible (config+seed+command+data version+env); eval **metrics +95% CI + calibration**; select by val+calibration not size; fits one free-GPU; public/synthetic; no real data. `blocked` on imaging target + licence. 
**Done when** - [ ] reproducible run + metrics + no-diagnosis output. **Out of scope:** no clinical claim. 

### S1-03 · Data cleaning + leakage + de-dup + frozen split + source-confound `[proposal]`
`P0` · `5 SP` · `ml-vision` · canonical `S1-03` · **Depends on:** S1-01
**Scope:** clean; **exact hash dup + near-dup (perceptual/embedding) across train/val/test + sources; patient/source/cluster split; never random image-level; frozen; source-confounding test; test not used to choose; source-family; de-dup log `[[datasets]]` §6 before any metric; no PII; no real data.** 
**Done when** - [ ] leakage/de-dup log rows + frozen split protocol. 

### S1-04 · Image gatekeeper + negatives + NEEDS_REUPLOAD `[proposal]`
`P0` · `5 SP` · `ml-vision` · **Depends on:** S1-01 · `NEG-*` `TBD`/`needs-human`
**Scope:** accept/reject + **reason**; `NEEDS_REUPLOAD`; NEG-01 photos-on-screen; NEG-02 synthetic blur/crop/JPEG/glare/rotation; NEG-03 other body parts; NEG-04 everyday; **NEG-05 chest films reject `needs-human`**; phone-photo/source-confounding test; no real data; no PII. 
**Done when** - [ ] gatekeeper + rejected reason + negatives; `NEG-05` decision `needs-human`. 

### S1-05 · Grad-CAM heatmap `[proposal]`
`P0` · `3 SP` · `ml-vision` · **Depends on:** S1-02
**Scope:** Grad-CAM; not evidence of diagnosis; no PII; ONNX-compatible. **Done when** - [ ] heatmap output + limitation. 

### S1-06 · Calibration + calibrated confidence `[proposal]`
`P0` · `3 SP` · `ml-vision` `safety` · **Depends on:** S1-02
**Scope:** reliability/ECE; calibration reported +95% CI; low→human/doctor; not clinical certainty. **Done when** - [ ] calibration report. 

### S1-07 · ONNX export + size/opset/CPU latency `[proposal]`
`P0/P1` · `3 SP` · `ml-vision` `devops` · **Depends on:** S1-02
**Scope:** ONNX opset; size; CPU latency; reproducible export command; fits free-GPU; `imaging` ONNX required. **Done when** - [ ] ONNX artifact + metrics; nothing verified. 

### S1-15 · Burned-in identifier check + DICOM de-id `[proposal]`
`P1` · `5 SP` · `ml-vision` `safety` `compliance` · canonical `S1-15` · **Depends on:** S0-11
**Scope:** burned-in PHI/identifier detection; DICOM **de-identified**; reject/flag; no PII in logs/git; no real patient data; safety not clinical model; `identifier check` name `TBD` until G0; nothing verified. **Done when** - [ ] detection + no-PII. `needs-human`. 

### S1-16 · Bone model stretch `[proposal]`
`P2` · `8 SP` · `ml-vision` `blocked` · canonical `S1-16` · **Depends on:** **G2** `needs-human`
**Scope:** fracture findings; BONE-01 MURA / BONE-02 FracAtlas `TBD` licence nothing verified; separate `bone model` slot; same safety/wording/repro; **only after G2**; doctor in loop; no diagnosis. `blocked`. **Out of scope P0.** 

### S1-08 · Imaging model card + registered model `[proposal]`
`P1` · `3 SP` · `ml-vision` `docs` `safety` · **Depends on:** S1-02..S1-07 · `[[models]]` §4/§7
**Scope:** registered-model fields + minimum; limitation; wording; nothing verified; status `candidate`. **Done when** - [ ] card. `reviewed_by`. 

## Sprint 2 — ASR lane (`[[scrums/S2-scrum]]`, `[[ASR-LANE]]`)

### S2-01 · `asr` Tunisian speech→text + language + confidence `[proposal]`
`P0` · `8 SP` · `ml-asr` · **Depends on:** S0-* · `[[01-decisions]]` §6
**Scope:** Derja/French/code-switch; language+confidence; adapter `asr`; name `TBD` until G0; no real data; nothing verified. `NEEDS_CONFIRMATION`. 

### S2-02 · ASR bake-off on own Tunisian test set `[proposal]`
`P0` · `8 SP` · `ml-asr` · **Depends on:** S2-01 · licence S0-11 · `A#`
**Scope:** smallest meeting **symptom-term-recall**; shortlist `[[01-decisions]]` §6 (Qwen3-ASR-0.6B/1.7B; Whisper small/medium/large-v3-turbo+community Tunisian; Whisper-large-v3 Tunisian code-switch NADI-2026; Cohere Transcribe Arabic **gated Day 1**; Gemma 4 E2B/E4B); Moroccan-Darija **comparison-only**; non-gated fallback; reproducible; no real data; nothing verified. `blocked` licence. 

### S2-03 · LoRA/QLoRA adaptation `[proposal]`
`P0/P1` · `8 SP` · `ml-asr` · **Depends on:** S2-02 · fits one free-GPU
**Scope:** adapt; **if adaptation doesn't beat best off-the-shelf on local test → record + ship better**; reproducible; public/synthetic; no real data. 

### S2-04 · Tunisian corpus licence audit + synthetic `[proposal]`
`P0` · `5 SP` · `ml-asr` `compliance` `blocked` · canonical `S2-04` · **Depends on:** S0-11
**Scope:** ASR-01 `TBD`; named corpora (TunSwitch, TARIC, LinTO-TN, TUNIFRA, TEDxTN, FARUKxAUTO/tunisian-asr-cleaned; Tunisian Derja CC-BY-SA-4.0 **not medical**; AHD/ArSyra **check licence+ToS**; TunSymptoms); audit train/adapt/publish/non-commercial/share-alike/attribution/PII/coverage (Derja/French/code-switch; hours; speakers); **gated Day 1; `blocked` if unclear; no medical; `TBD`; no real data; no PII.** synthetic **SYN** ASR eval. 

### S2-05 · Volunteer local test set ASR-LOCAL-01 `[proposal]`
`P0` · `3 SP` · `ml-asr` `compliance` · `[[datasets]]` §4.2 · `ADR-0006`
**Scope:** metadata only; **local-only; eval-only; never trained/adapted/uploaded/shared; no paths/filenames; no PII;** consent form version+date; signed separate; retention; withdrawals count; fictional scripted scenarios; **only local-weight models may hear it; hosted/API public-only.** `TBD`. no real data. 

### S2-06 · Mandatory transcript confirmation + edit + text fallback `[proposal]`
`P0` · `5 SP` · `ml-asr` `safety` · **Depends on:** S2-01 · `[[Development]]`
**Scope:** **`NEEDS_CONFIRMATION`**; patient confirm/edit transcript; **non-gated fallback; text fallback**; low→human; handoff `[[Development]]` mobile; synthetic SYN ASR. safety. 

### S2-07 · ASR data cleaning + synthetic + no-PII `[proposal]`
`P1` · `3 SP` · `ml-asr` `compliance` · canonical `S2-07` · **Depends on:** S2-04
**Scope:** clean; synthetic SYN; no PII; no real data; no raw audio committed. 

### S2-08 · ASR model card + registered model `[proposal]`
`P1` · `3 SP` · `ml-asr` `docs` · **Depends on:** S2-02/03 · `[[models]]`
**Scope:** card; nothing verified; `candidate`. 

## Sprint 3 — Triage NLU lane (`[[scrums/S3-scrum]]`, `[[TRIAGE-NLU-LANE]]`)

### S3-01 · Normalization + own lexicon `[proposal]`
`P0` · `5 SP` · `ml-nlu` · `TBD`
**Scope:** ArabiziKit (Maghrebi) + own lexicon; **measure; Tunisian-poor**; no real data; nothing verified. 

### S3-02 · Symptom extractor `[proposal]`
`P0` · `8 SP` · `ml-nlu` · **Depends on:** S3-01 · `[[01-decisions]]` §6
**Scope:** `symptom extractor` slot `TBD` until G0; Qwen3-1.7B/4B or Gemma 4 E2B/E4B (Apache-2.0; Tunisian); **few-shot + JSON-schema**; optional LoRA; calibrated; no diagnosis; no real data; nothing verified. 

### S3-03 · Triage router (specialty + General-medicine fallback) `[proposal]`
`P0` · `8 SP` · `ml-nlu` `safety` · **Depends on:** S3-02 · `[[Clinical Safety Compliance]]`
**Scope:** `triage router` slot `TBD`; Qwen3-Embedding-0.6B + logistic/kNN; calibrated; fallback **General medicine**; **rules first; rules→learned `S4-14→S6-19`; risk ranker≠diagnosis; safety non-regression; no ML red-flag.** 

### S3-04 · Conditions ranker `[proposal]`
`P0` · `5 SP` · `ml-nlu` · **Depends on:** S3-02
**Scope:** classical ML on structured symptoms; **DDXPlus CC-BY-4.0 synthetic respiratory/ENT; not stomach-pain**; clinician KB; no diagnosis; nothing verified. 

### S3-05 · Deterministic red-flag engine + evaluation `[proposal]`
`P0` · `5 SP` · `ml-nlu` `safety` · canonical `S3-05` · **Depends on:** `[[Clinical Safety Compliance]]` `ADR-0004` `needs-human`
**Scope:** (see S0-94) + eval; **under-triage + red-flag recall no-regression; frozen test; no ML; clinical content owned; `reviewed_by pending→signed`; `EMERGENCY`→SAMU 190.** 

### S3-06 · Under-triage + red-flag recall evaluation `[proposal]`
`P0` · `5 SP` · `ml-nlu` `safety` · **Depends on:** S3-03/04/05
**Scope:** headline safety; metrics+95%CI; **no regression; frozen test never used to choose.** 

### S3-07 · TunSymptoms + frozen test + SYN-01 + clinician KB-01 `[proposal]`
`P0` · `8 SP` · `ml-nlu` `blocked` `needs-human` · `TBD`
**Scope:** **build synthetic one; no ready Tunisian dataset confirmed; email authors; `TBD`; synthetic `SYN-01`; public guidelines only KB-01 `pending→clinician`; clinician `needs-human`; `reviewed_by`; no real data; no PII.** nothing verified. `L2`. 

### S3-08 · Learned triage router `[proposal]`
`P1` · `8 SP` · `ml-nlu` · **Depends on:** **S6 gate** `ADR-0005` · canonical `S6-19` · `[[scrums/S6-scrum]]`
**Scope:** rules→learned; **safety non-regression; gated Sprint-6; nothing verified.** (scheduled S6; listed S3 dependency.) 

### S3-09 · KB-01 clinician knowledge base `[proposal]`
`P1` · `5 SP` · `ml-nlu` `needs-human` · `TBD` · `[[Clinical Safety Compliance]]`
**Scope:** public guidelines only; `pending→clinician`; `reviewed_by`; nothing verified. 

### S3-10 · Triage NLU model card + registered model `[proposal]`
`P1` · `3 SP` · `ml-nlu` `docs` · `[[models]]`
**Scope:** card; nothing verified. 

## Sprint 4 — fusion contract + rules + outputs handoff (not backend) (`[[scrums/S4-scrum]]`)

### S4-14 · Triage router rules `[proposal]`
`P0` · `3 SP` · `ml-nlu` `safety` · canonical `S4-14` · **Depends on:** S3-03/05 `ADR-0004` `[[Clinical Safety Compliance]]`
**Scope:** CAIML side; **rules first; no ML red-flag; `EMERGENCY`→SAMU 190; `DOCTOR_REVIEW→VALIDATED`.** `[[Development]]`. 

### S4-19 · OCR handoff `[proposal]`
`P2` · `3 SP` · `ml-vision` · canonical `S4-19` · **Depends on:** S1-15 · `[[Development]]`
**Scope:** printed reports/prescriptions OCR → handoff; human verify; no prescriptions/dosages; no PII; **not owned.** 

### S4-90 · Clinical output contract for deterministic fusion `[proposal]`
`P0` · `5 SP` · `ml-*` `safety` · **Depends on:** S1/S2/S3 `ADR-0004` `[[Development]]`
**Scope:** per-slot outputs + confidence + version + safety; red-flag override; emergency; partial results; **fusion deterministic not model; no card; not owned.** 

## Sprint 6 — retraining + gated promotion (`[[scrums/S6-scrum]]`, `[[RETRAINING-SPRINT6]]`)

### S6-09 · Retraining `[proposal]`
`P0` · `8 SP` · `ml-*` `data-platform` · canonical `S6-09` · **Depends on:** `[[Big Data]]` · `VALIDATED`
**Scope:** retraining contribution; reproducible; data version+config+seed+command+env; no real data; no PII; public/synthetic; **not re-runnable→not registered.** `[[Big Data]]`. 

### S6-11 · Gated promotion `[proposal]`
`P0` · `5 SP` · `ml-*` `safety` · canonical `S6-11` · **Depends on:** S6-09 `ADR-0005` `needs-human` owner `[[Clinical Safety Compliance]]`
**Scope:** **Promotion ONLY Sprint 6 `[[01-decisions]]` §8; no regression under-triage + red-flag recall; metrics+CI; calibration; safety non-regression; reproducible; first promotion owner; G3 ≥1 promoted+≥1 rejected; promotion log `[[models]]` §5; `ADR-0005`.** 

### S6-14 · Data cleaning / retraining dataset `[proposal]`
`P1` · `3 SP` · `data-platform` `ml-*` · canonical `S6-14` · `[[Big Data]]`
**Scope:** `VALIDATED`+doctor labels/corrections; pseudonymous; no PII; no real data. 

### S6-19 · Learned triage router `[proposal]`
`P1` · `8 SP` · `ml-nlu` `safety` · canonical `S6-19` · **Depends on:** S6-11
**Scope:** = S3-08; safety non-regression; gated. 

### S6-90 · One complete retraining cycle incl. gate `[proposal]`
`P0` · `8 SP` · `ml-*` · `[[models]]` §6 · **Depends on:** S6-09/11
**Scope:** **minimum training evidence §6**; one full cycle + Sprint-6 gate; `G3`. 

## Sprint 7 — model cards / release prep (not sole owner) (`[[scrums/S7-scrum]]`)

### S7-08 · Public model card → Hugging Face `[proposal]`
`P1` · `3 SP` · `ml-*` `docs` `compliance` · canonical `S7-08` · **Depends on:** registered `[[models]]` `needs-human`
**Scope:** public→HF at S7; licence+attribution; nothing invented; not verified; `[[QA DevOps Docs]]`. **No publishing here.** 

### S7-09 · Dataset + subject Word/description `[proposal]`
`P1` · `3 SP` · `docs` `compliance` · canonical `S7-09` · `[[QA DevOps Docs]]`
**Scope:** dataset + subject description; attribution reuse `DATASETS §9` + cards + app About + Word. 

## Global blockers `needs-human` `blocked` `TBD` (not invented)
**Imaging target `[[01-decisions]]` §4 `blocked`; `ADR-0002` not resolved; no training until human decision.** `NEG-05`. `ADR-0004` clinician. `ADR-0005` first promotion owner. `SAMU 190` clinician-confirm. `reviewed_by pending`. `KB-01`. `SYN-01/02`. `ASR-LOCAL-01`. licence `TBD`; gated Day 1 (Cohere); **no invented licence; no real patient data; no PII; no clinical/legal/headcount/metrics; nothing `verified`.** Tunisian 2004-63 + INPDP `needs-human`; not legal advice. Clinician ~2h/sprint S0-09 `needs-human`. **G0/G2/G3.** **Promotion only Sprint 6.**
