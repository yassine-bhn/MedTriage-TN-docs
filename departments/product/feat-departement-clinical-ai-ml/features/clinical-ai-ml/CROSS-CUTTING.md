---
tags: [feature, clinical-ai-ml, proposal, safety]
---

# Clinical-AI/ML — Cross-cutting features

Parent `[[features/FEATURES]]`. Source `[[Clinical AI - ML]]`, `[[models]]`, `[[datasets]]`, `[[med]]`. **Proposal; nothing verified; no code; nothing executed; not a medical device; never diagnosis; no real patient data; not legal advice.**

## FEAT-CAIML-00 · Model registry + adapter framework
- **Own model slots end-to-end; nothing hard-coded.** Register a model in `[[models]]` **before** wiring an adapter. **One adapter name per slot.** `imaging` **fixed**; **other slot names `TBD` until G0**. Adapters + registry with **active version per slot**; model replaceable; outputs tagged with which version produced them. `[[Development]]` consumes; doesn't pick models; `model_versions` table (not owned).
- Slots: `asr`, `imaging`, gatekeeper, identifier check, symptom extractor, triage router, bone model (stretch). **Fusion deterministic, not a model, no card.** Red-flag rules **not ML**. `P0`. `ml-*`, `backend`, `devops`. Source `models.md` §1–§3 + `med.md` §3.4 + `Clinical AI - ML`.

## FEAT-CAIML-01 · Reproducibility + provenance + licensing (S0-11)
- **Reproducible** = data version + config + seed + command + environment; **not re-runnable → not registered**; CI green. `P0`.
- **Licence + attribution copied from model page at download**; gated requested **Day 1**; `blocked` if unclear; `DATASETS`/`MODELS` steward QA (not owned); attribution reuse model cards + app About + Word. `med.md` §8/§9 + `models.md` §1/§4 + `datasets.md` §1. `safety compliance devops docs`. 
- **No secrets/PII/raw audio/patient images** in code/logs/fixtures/git; DICOM de-id; burned-in ID; pseudonymous; volunteer local-only. No real patient data; public/synthetic/consented. Tunisian law 2004-63 + INPDP; not legal advice. `needs-human`.

## FEAT-CAIML-02 · Safety metrics + calibration framework
- **Metrics + 95% CI**; **calibration** (reliability curve / **ECE**); `P0`. 
- **Triage headline safety: under-triage rate + red-flag recall**; **no regression on promotion**; safety non-regression; `[[Clinical Safety Compliance]]` owns clinical validity. `med.md` §8/§9 + `models.md` §1.5 + `Clinical AI - ML`. 
- Confidence-aware; low→human; **needs-human**. CI green; ≥1 review.

## FEAT-CAIML-03 · No-diagnosis wording + doctor-in-loop guardrails
- **Never "you have X"**; say **"possible causes to discuss with a doctor" / "findings for the doctor to review"**; **always urgency + emergency**; **SAMU 190** (configurable; 197/198; clinician-confirmed). `P0`. 
- **Rules before models**; red-flag **deterministic YAML**, no ML, clinician-reviewed, **override every ML output**; `reviewed_by pending→signed`. **Confidence-aware routing**; low→ask human (transcript confirm; doctor review); **partial results valid**; `NEEDS_CONFIRMATION`/`NEEDS_REUPLOAD`; `EMERGENCY`→SAMU 190 short-circuit→`DOCTOR_REVIEW`; **DOCTOR_REVIEW→VALIDATED**; doctor always in loop; no prescriptions/dosages v1; no clinical deployment; no diagnosis; not medical device. Wording final = `[[Clinical Safety Compliance]]`. Limitation text + card wording per `models.md`. 

## FEAT-CAIML-04 · Model card + gated promotion (`models.md` §4–§6)
- **Registered-model card fields** `models.md` §4; minimum fields §7; one card per model version in repo; public→HF S7. `P0`.
- **Promotion log** §5 (G3 needs ≥1 promoted + ≥1 rejected); **promotion only Sprint 6 gate**; **no regression under-triage + red-flag recall**; metrics+CI; calibration; safety non-regression; reproducible; **first promotion owner**; **ADR-0005** (`docs/adr`, `DEFAULT`; first-owner `needs-human`); `blocked`/`needs-human`. 
- **Minimum training evidence §6**: imaging trained+reproducible; ASR adaptation per S2 (record + ship better if not beating off-the-shelf); triage router + symptom extractor configured+evaluated+reproducible; **one complete retraining cycle incl. gate S6**. Status `candidate→registered→champion→retired`/`rejected`. Nothing verified; `TBD`.

## FEAT-CAIML-05 · Clinical output contract for deterministic fusion (handoff)
- clinical-ai-ml provides per-slot outputs + confidence + version + safety signals; `[[Development]]` **deterministic fusion** (`ADR-0004`, `docs/adr`, `proposal`; clinician `needs-human`) produces case report; **fusion not a model; no card; not owned here**; red flags override; emergency short-circuit; partial results. `P0`. Boundary `Clinical AI - ML` + `Development`. 

## FEAT-CAIML-06 · Model candidate shortlists (candidates, nothing verified)
- Cite only candidates named in `[[med]]`/`[[models]]`; **re-check card on adoption**; sizes/versions/licences/gating `TBD`; gated Day 1; `blocked` if unclear; **Moroccan-Darija (Atlas-Chat, SILMA-2B-Darija) comparison-only, not Tunisian**; **RAD-DINO research-only vs MIT conflict; no derivative redistribution**; **TorchXRayVision DenseNet121 chest-specific not P0 brain**; DDXPlus synthetic respiratory/ENT not stomach-pain; `P1`. **No verified pick.**
