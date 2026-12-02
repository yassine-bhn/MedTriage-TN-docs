---
tags:
  - department/clinical-ai-ml
  - proposal
---

# Clinical AI / ML Department

**Mission:** own every model slot end-to-end: data → train → eval → calibration → safety metrics → model card → adapter wiring → reproducible artifacts → **gated promotion**. Train on **real medicines**, **real clinical pictures**, and **real X-rays**. The real doctor confirms the report.

Parent: `[[MedTriage-TN MOC]]`. Source: `[[01-decisions]]` §5–§6, `[[models]]`, `[[datasets]]`. Related: `[[Big Data]]`, `[[Development]]`, `[[Clinical Safety Compliance]]`, `[[QA DevOps Docs]]`, `[[Product]]`.

## Existing lanes / tracks

**Lanes** (`med.md` §8 labels; `MODELS.md` Lane col): **`asr`**, **`vision`**, **`triage`** (+ **`data`** with Big Data). **ML track** S1→S2→S3→S6-09/11. Fusion not owned (deterministic, `[[Development]]`, `ADR-0004`).

## Model slots this department owns (`MODELS.md`, all `candidate`)

`imaging` (real chest X-rays) · `clinical_pictures` · `medicines` · `asr` · `image_quality_gate` · `burned_in_id_check` · `symptom_extractor` · `triage_router` · `conditions_ranker`. **Register before adapter. One adapter name per slot. Names frozen in `01-decisions.md` §5.** Card wording: `"findings for the doctor to review"` / `"possible causes to discuss with a doctor"`.

## Sub-teams

### Vision lane (Sprint 1; S1-16 bone stretch; S1-15 ID; S4-19 OCR handoff)

- Slots `imaging`, `clinical_pictures`, `image_quality_gate`, `burned_in_id_check`. Image check; findings; **calibrated confidence**; **Grad-CAM**; **ONNX**; rejected-image reason; `NEEDS_REUPLOAD`; the doctor confirms findings.
- **Target (decided):** real chest X-rays and real clinical pictures. TorchXRayVision DenseNet121 is the chest starting checkpoint, then train on the real X-rays. Brain MRI and bone (MURA / FracAtlas) are not v1. `NEG-05`: a chest film is accepted input. NIH ChestX-ray14 is an optional extra row only with its stated licence on the card.
- Split **patient/source/cluster**, never random image-level on near-dups; **leakage + de-dup log before any metric**.
- Models (`candidate`): timm **EfficientNet-B0**, timm **MobileNetV3**; chest **TorchXRayVision DenseNet121**; **RAD-DINO reference-only** (research-only vs MIT conflict; no derivative redistribution); baseline+gatekeeper; select by val+**calibration** not size; fits one free-GPU; ONNX. **ChestX-ray-specific NOT P0 brain.** `TorchXRayVision DenseNet121 chest-specific not used in P0 (§4)` per `models.md`.
- Outputs: calibration (reliability/ECE); metrics +95% CI; Grad-CAM; ONNX size/opset/CPU latency; model card.

### ASR lane (Sprint 2; slot `asr`)

- Tunisian voice→text + language + confidence; **Derja / French / code-switch**; **bake-off on own Tunisian test set**; **smallest model meeting symptom-term-recall**; **LoRA/QLoRA adaptation**; if adaptation doesn't beat best off-the-shelf on local test → record + ship better; **mandatory transcript confirmation UX** (`NEEDS_CONFIRMATION`); text fallback; non-gated fallback.
- **ASR-01** + named Tunisian corpora (`med.md` §5/§12; **audit each licence**; `TBD`): TunSwitch, TARIC, LinTO-TN, TUNIFRA, TEDxTN, `FARUKxAUTO/tunisian-asr-cleaned`; Tunisian Derja corpus (CC-BY-SA-4.0, **not medical**); AHD / ArSyra medical (**check licence + ToS**); `TunSymptoms`. **Tunisian ASR quality risk #1**; `risk 6`.
- Real clinical speech from the doctor and patients is valid ASR training and eval data, stored in the data platform. `.env` and API tokens stay out of git. `[[Clinical Safety Compliance]]`.
- Models (`candidate`; re-check card; gated): **Qwen3-ASR-0.6B/1.7B** (Apache-2.0); **Whisper** small/medium/large-v3-turbo + community Tunisian (Apache base; self-reported WER ~45–63% baseline); **Whisper-large-v3 Tunisian code-switch NADI-2026** (~17.26% val WER, heavy; **check card**); **Cohere Transcribe Arabic** (Apache-2.0, **gated request Day 1**, adapt LoRA; community Q4 GGUF); **Gemma 4 E2B/E4B** (Apache-2.0; 30s clip; ASR+extract); **Moroccan-Darija comparison only** (not Tunisian). NADI-2026 fine-tunes Cohere/Whisper-large-v3/Qwen3-ASR-1.7B. `[[datasets]]`, `[[models]]`.
- Handoff: transcript confirm/edit to `[[Development]]` mobile; triage `[[Big Data]]` not needed; synthetic **SYN** ASR eval.

### Triage NLU lane (Sprint 3; slots symptom extractor + triage router; conditions ranker; red-flag rules)

- Steps: **normalization** (ArabiziKit + own lexicon; measure; Tunisian-poor); **symptom extractor**; **specialty router** + fallback **General medicine**; **conditions ranker**; **deterministic red-flag YAML**; **rules first**; **no ML in red-flag path**; clinician-reviewed; `reviewed_by` pending→signed. **Risk ranker != diagnosis.**
- Slots symptom extractor + triage router; **triage router rules→learned (S4-14→S6-19)**; **fusion deterministic** `ADR-0004`. Safety: **under-triage rate** + **red-flag recall** headline; `EMERGENCY`. Output to fusion `[[Development]]`. `S3` synthetic `TunSymptoms` seed + frozen test + `SYN-01` + clinician KB; no ready Tunisian dataset confirmed; emails authors.
- Models (`candidate`, `med.md` §4.2; details in overview §4 not re-listed in `MODELS.md`): **Qwen3-1.7B/4B** or **Gemma 4 E2B/E4B** (Apache-2.0; Tunisian; few-shot + JSON-schema; optional LoRA); **Qwen3-Embedding-0.6B** + logistic/kNN; **classical ML** conditions ranker; **DDXPlus** (CC-BY-4.0; synthetic; respiratory/ENT; **not stomach pain**); clinician KB `KB-01`.
- `KB-01` is the real doctor's practice plus real medicine references. The `medicines` slot trains on that real medicine data; the doctor confirms medicine output. `SYN-01` may supplement. **SYN-02** → `[[Big Data]]`. `[[Clinical Safety Compliance]]` owns clinical sign-off.

## Cross-cutting ML practice (all lanes)

- **Reproducible** = data version + config + seed + command + environment; not re-runnable → **not registered**; model card in repo; public→HF at S7.
- **Metrics + 95% CI**; calibration; triage safety; **no regression on promotion**; CI green; train on the real clinical set; **record the licence stated by the source**.
- **Registered-model card** fields `MODELS.md §4`. **Promotion log** `§5`; **minimum training evidence §6** incl. **one full retraining cycle + gate S6**; **first promotion owner**; **G3**; `ADR-0005`.
- **No hard-coded model**; adapters + active version; `[[Development]]`. **Django correction doesn't affect ML** (backend only).
- **Not owned here**: clinical sign-off, licensing final, data platform, product scope. `[[Clinical Safety Compliance]]`, `[[QA DevOps Docs]]`, `[[Big Data]]`, `[[Product]]`.

## Decided

Imaging, slot names, ADR-0002/0004/0005, G0/G2/G3, `NEG-05`, `KB-01`, and the real-data scope are in `[[01-decisions]]` §4, §5, and §7. `[[MedTriage-TN MOC]]`.
