---
tags: [feature, clinical-ai-ml, vision, proposal, blocked]
---

# Clinical-AI/ML — Vision lane (Sprint 1; S1-16 bone stretch; S1-15 ID; S4-19 OCR handoff)

Parent `[[features/FEATURES]]`. Source `[[Clinical AI - ML]]` Vision lane + `med.md` §3.4/§4.3 + `models.md` + `datasets.md`. **Proposal; nothing verified; no code; nothing executed; no real patient data; not medical device; never diagnosis.** Label `ml-vision`. `imaging` slot **fixed**; `imaging` name kept; gatekeeper/identifier names `TBD` until G0.

## ⛔ Imaging target CONFLICT (blocked, `needs-human`)
Two readings, **no training until human decision; `[[01-decisions]]` wins + §4 `blocked`:**
- **A) `med.md`**: imaging v1 = **chest X-ray** + TorchXRayVision **DenseNet121 `densenet121-res224-all`** + **NIH ChestX-ray14** (attribution; noisy text-mined labels; patient-level splits; NIH re-enters for NEG-05); `sprint-1-xray-model`; §11 asks "chest X-ray acceptable, or bone/MRI?". `med.md`-line-38 says imaging pluggable, brain-MRI can be second model S1-16.
- **B) `[[datasets]]`+`[[models]]`** (`DEFAULT` may be vetoed; precedence `[[01-decisions]]` §4): **brain-MRI primary Sprint 1**; `imaging`=brain-MRI; **NIH ChestX-ray14 out of scope**; multi-modal 3D/BraTS out of scope; "Chest X-ray no work in P0".
**MOC: blocked pending human decision.** `NEG-05` (chest films as rejection examples) `needs-human`. `ADR-0002` (`docs/adr`, empty) should record dataset + split; **not resolved here**. Limitation text + wording per `models.md`. **No clinical claim.**

## FEAT-CAIML-V01 · `imaging` model slot
- Baseline + gatekeeper; **select by validation + calibration, not size**; fits one free-GPU; **ONNX**; public/synthetic only; no real patient data. `P0`.
- Candidates `[[models]]` (nothing verified; `TBD` sizes/licenses): brain-MRI **timm EfficientNet-B0** / **timm MobileNetV3** (ImageNet; `TBD` license); OR chest **TorchXRayVision DenseNet121** (Apache-2.0 on HF card; chest-specific not P0 brain; **only if chest chosen**); OR chest `med.md`; **RAD-DINO** reference-only (research-only vs MIT conflict; no derivative redistribution); from-scratch baseline + gatekeeper. P0 = per chosen target; chest-specific NOT P0 brain (`models.md`). 
- Limitation: *"Trained on public 2D slices from a few sources; not clinically validated."* Card wording *"findings for the doctor to review" / "possible causes to discuss with a doctor"*. `models.md`.

## FEAT-CAIML-V02 · Image gatekeeper (slot `gatekeeper`, name `TBD` until G0)
- Accept/reject + **reason for user**; `NEEDS_REUPLOAD`; rejected-image reason; `P0`. 
- Negatives `[[datasets]]` §3.3 (`TBD`, `needs-human`): **NEG-01** photos/screenshots of MRI slices on screen; **NEG-02** synthetic blur/crop/JPEG/glare/rotation; **NEG-03** other body parts (non-brain MRI/CT); **NEG-04** everyday photos; **NEG-05** chest films as rejection only (**decision needed**, `needs-human`, touches "chest no P0"). Brain-MRI-only (per chosen target). **Phone-photo / source-confounding test** (risk 5); distribution shift; non-ML gatekeeper candidate.

## FEAT-CAIML-V03 · Grad-CAM heatmap
- Explainability; calibrated; not evidence of diagnosis; `P0`. ONNX-compatible pipeline; source `med.md` §3.4/§4.3 + `Clinical AI - ML`. No PHI in outputs.

## FEAT-CAIML-V04 · Calibrated confidence (imaging)
- reliability/ECE; calibration reported +95% CI; low→human/doctor; `P0`. Not clinical certainty. 

## FEAT-CAIML-V05 · ONNX export + runtime footprint
- ONNX opset; size; **CPU latency**; rejected-image reason; fits free-GPU; reproducible export command; `P0/P1`. `imaging` ONNX required (`models.md`). Nothing verified. 

## FEAT-CAIML-V06 · Burned-in identifier check (slot `identifier check`, name `TBD` until G0) — S1-15
- **Burned-in PHI/identifier detection** (OCR); DICOM **de-identified**; reject/flag; no PII in logs/git; pseudonymous; no real patient data; `P1`. Source `med.md` §9 + `Clinical Safety Compliance`. Not clinical model; safety. `TBD` model; nothing verified. 

## FEAT-CAIML-V07 · OCR handoff for printed reports/prescriptions — S4-19 handoff
- scan → OCR → structured text handoff to `[[Development]]`; **human verify**; no prescriptions/dosages v1; no diagnosis; no PII; `P2`. `med.md` §10 OCR + `Development`. Not owned; nothing verified. 

## FEAT-CAIML-V08 · Bone model stretch — S1-16
- `P2`; **only after G2**; **`needs-human`**; `blocked`. BONE-01 **MURA** / BONE-02 **FracAtlas** (`TBD`; nothing verified; licence `TBD`; `[[datasets]]` §3.2). Fracture findings; doctor in loop; no diagnosis; same safety/wording/repro. Separate slot `bone model`; not P0. 

## FEAT-CAIML-V09 · Leakage + de-dup + frozen split + source-confounding (`datasets.md` §6)
- **Required before any reported metric (risk 7)**; `P0`. Log one row per check. 
- (1) exact dups by **file hash** within + across datasets; (2) **near-dups** perceptual/embedding across train/val/test + sources; (3) **split protocol** patient-level (if IDs) else source/cluster; **never random image-level on near-dups**; **frozen**; (4) **source-confounding** test (e.g. source classifier; class-by-source counts); (5) **test never used to choose model**; **source-family merge** (e.g. IMG-01 possibly assembled from IMG-02/03); **de-dup log**; no PII. 

## FEAT-CAIML-V10 · Imaging dataset spike IMG-01/02/03 + ADR-0002 (`docs/adr`, empty; not resolved)
- **Spike deliverable before training** `[[datasets]]` §3.1: verify host/URL, **licence**, images, patients, patient IDs, **label provenance** (who/unknown), patient-level split possible; write `Verified`; replace `TBD`; **nothing verified**; `blocked` if licence unclear; **source-family**; record chosen dataset + split in **ADR-0002**; `needs-human`. 
- IMG-01 Kaggle Brain Tumor MRI (glioma/meningioma/pituitary/no tumor); IMG-02 figshare; IMG-03 Br35H — all `TBD`. Multi-modal 3D out of scope 14d. Pitfalls: overlap/source family; no patient IDs → slice leakage; uploader labels vs radiology (record; "unknown"); size/format/crop differ; source classifier test. `P0(spike)`. 

## Data (`[[datasets]]`, `DATASETS.md`, candidates, **nothing verified**, no real patient data)
Brain-MRI IMG-01/02/03; negatives NEG-01…05; bone BONE-01/02 (post-G2); chest NIH ChestX-ray14 **only if chest chosen**; **NIH ChestX-ray14 out-of-scope brain**; `TBD`. Splits patient/source/cluster; licence+attribution; `blocked`; `needs-human`. **No real patient data; public/synthetic; DICOM de-id; no PII.** `TorchXRayVision DenseNet121 chest-specific not used in P0 (§4)`.
