# Sprint 1 — Imaging + Grad-CAM

`reconstructed` · `proposal` · **nothing verified** · **`needs-human` imaging target** · source `med.md` §6 + `[[01-decisions]] §4` + `[[datasets]] §3` + `[[models]]` + `[[Clinical AI - ML]]`. 
**2-week** (`med.md` wk 2). **ML track** after S0. 
Source totals `med.md` §6: **P0=37 · P1=19 · P2=8**; reconstructed subset, not complete; original `sprint-1-xray-model.md` missing. 
Source filename `sprint-1-xray-model.md`; **target-agnostic here** because med.md=chest-X-ray vs registers=brain-MRI **conflict blocked**. 
**Estimation** 1 SP≈1.5–2h; >8 split; `blocked` if data/licence unknown. **DoR/DoD** `[[01-decisions]] §9`. No real patient data; no PII. 

**Goal:** Lightweight, retrainable imaging model + Grad-CAM, calibrated, ONNX, safe, reproducible — **pending human imaging-target decision (ADR-0002).**

## Tickets (reconstructed; `S1-nn`; known IDs preserved; `needs-human` where marked)

### S1-01 · Imaging-target + dataset + split-protocol spike (ADR-0002) `needs-human`
`P0` · `5 SP` · `ml-vision` `safety` `spike` `blocked` · **Depends on:** S0-11, S0-09 
**Scope:** human decision chest-X-ray vs brain-MRI vs bone; resolve med↔registers; chosen dataset + frozen split; replace every `TBD` in `[[datasets]] §3`; `Verified Day N / agent`; **record ADR-0002**. **Nothing verified; don't pick.** 

### S1-02 · Dataset card + licence + attribution + provenance (S0-11)
`P0` · `2 SP` · `ml-vision` `docs` `compliance`. Look-before-fetch; `blocked` if unclear; no real patient; `DATASETS §9`. 

### S1-03 · Data cleaning + de-identification + format normalization
`P0` · `3 SP` · `ml-vision` `safety`. DICOM de-id; no PII; no real patient; normalize. 

### S1-04 · Leakage + de-duplication log + frozen split + source-confound test (`[[datasets]] §6`)
`P0` · `3 SP` · `ml-vision` `safety` · **before any metric**. (1) hash dup; (2) near-dup across train/val/test + sources; (3) frozen split patient/source/cluster never random image-level; (4) source-confound; (5) test not used to choose. One row per check. 

### S1-05 · Image gatekeeper (accept/reject + reason; `NEEDS_REUPLOAD`)
`P0` · `3 SP` · `ml-vision`. Rejects non-target/photo/blur/crop/other; negatives **NEG-01…NEG-04** (+**NEG-05** if approved `needs-human`); slot gatekeeper. 

### S1-06 · Image-quality checks + acquisition limitations
`P0` · `2 SP` · `ml-vision` `safety`. Phone-photo/source shift; limitation text. 

### S1-07 · Train small retrainable imaging model (transfer learning; fits one free-GPU session)
`P0` · `5 SP` · `ml-vision`. timm **EfficientNet-B0** / **MobileNetV3**; baseline; `blocked` if licence unclear; **no real patient**; public/synthetic free-GPU. 

### S1-08 · Calibration + metrics + 95% CI (not size alone)
`P0` · `3 SP` · `ml-vision` `safety`. Reliability/ECE; select by validation + calibration; safety-aware. 

### S1-09 · Grad-CAM heatmap + no-diagnosis wording
`P0` · `3 SP` · `ml-vision` `safety`. **"findings for the doctor to review"**; limitation "Trained on public 2D slices from a few sources; not clinically validated." 

### S1-10 · ONNX export + size + opset + CPU latency
`P0` · `2 SP` · `ml-vision` `devops`. ONNX required; record. 

### S1-11 · Reproducibility (data version+config+seed+command+env; fits free-GPU)
`P0` · `2 SP` · `ml-vision` `devops`. Not re-runnable→not registered. 

### S1-12 · Model card + registered model `[[models]] §4` + steward QA
`P0` · `2 SP` · `ml-vision` `docs`. `imaging` slot; card; `[[QA DevOps Docs]]`. 

### S1-13 · Adapter wiring for `imaging` slot (no hard-coded model)
`P0` · `2 SP` · `ml-vision` `backend`. Registered before adapter; active version. 

### S1-14 · Safety non-regression + no-diagnosis checks `[[Clinical Safety Compliance]]`
`P0` · `2 SP` · `safety`. 

### S1-15 · Burned-in identifier detection (OCR/PII) `S1-15`
`P0` · `3 SP` · `ml-vision` `safety` `compliance`. No PII leakage; de-id; `[[Clinical Safety Compliance]]`. 

### S1-16 · Bone model stretch (MURA/FracAtlas; BONE-01/02) `needs-human`
`P2` · `5 SP` · `ml-vision` `spike` · **only after G2**; licence `blocked`; `[[datasets]] §3.2`. 

### S1-17 · Source-family merge if IMG-01 assembled from IMG-02/03
`P1` · `1 SP` · `ml-vision`. 
### S1-18 · `NEEDS_REUPLOAD` + reason UX contract
`P1` · `1 SP` · `ml-vision` `backend`. 
### S1-19 · Negatives synthetic degradations (NEG-02) + self-made (NEG-01)
`P1` · `2 SP` · `ml-vision`. 
### S1-20 · Model-card wording + limitation + attribution reuse (About/Word) 
`P1` · `1 SP` · `docs` `safety`. 
### S1-21 · `TBD` replacement tracking + `blocked` + `needs-human`
`P1` · `1 SP` · `docs`. 

## Reconstruction notes
Original sprint-1 missing; reconstructed target-agnostic; **P0=37/P1=19/P2=8 source; subset; not verified.** Known IDs **S1-03, S1-15, S1-16** preserved; imaging target + datasets `needs-human`; nothing verified; no real patient data; no invented licence. 

---
*`[[01-decisions]] §4` · `[[datasets]]` · `[[models]]` · ADR-0002 · `[[Clinical AI - ML]]`.*
