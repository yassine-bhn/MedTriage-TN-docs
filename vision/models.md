# MODELS.md: model register

> **Read `01-decisions.md` first.** Where this file and `01-decisions.md` disagree, `01-decisions.md` wins. `§N` means section N of `01-decisions.md`.
> Scaffold drafted 2026-11-29 from that file only (the sprint files, `00-project-overview.md` and the repo tree were not visible to the drafter). Anything added beyond it is a `DEFAULT`: the owner may veto it. Replace every `TBD`.
> **Nothing in this file has been verified.** Licences, gating and versions are for the owning lane to check on the model page.

| | |
|---|---|
| Steward | QA, DevOps & docs lane (keeps the format); each lane fills its own slot |
| Ticket | S0-11 (licences and provenance) |
| Related | `DATASETS.md`, §4 (imaging changes), §5, §6.3, §7.4, §8.4.3 |

## 1. Rules

1. A model is registered here before it is wired behind an adapter.
2. One slot is one adapter name in the frozen contract. `imaging` is fixed (§4); the other slot names stay `TBD` until G0.
3. Reproducible means: data version, config, seed, command and environment are recorded (Definition of Done). A model that cannot be re-run is not registered.
4. Licence and attribution are copied from the model page at download time. Gated models are requested on Day 1 (HUMAN, §10).
5. Metrics come with confidence intervals. Triage models also report the headline safety metrics: under-triage rate and red-flag recall (§6.2).
6. Only models that run locally from downloaded weights may be evaluated on volunteer audio (§6.4).
7. Cards say "findings for the doctor to review" or "possible causes to discuss with a doctor". Never a diagnosis (§5, §6.1).
8. Promotion happens only through the Sprint 6 gate. The first promotion needs the owner (§8.4.3).
9. Each registered model has a model card in the repo. Public cards go to Hugging Face at release (S7).

## 2. Slots

| Slot | Purpose | Lane | Candidates | Champion (live) | Card |
|---|---|---|---|---|---|
| `asr` (name TBD) | speech to transcript, with language and confidence | asr | Cohere Transcribe Arabic (gated), Whisper, Qwen3-ASR, plus adaptation | none | none |
| `imaging` | brain-MRI findings, calibrated confidence and a Grad-CAM heatmap; ONNX export | vision | timm EfficientNet-B0, timm MobileNetV3 (ImageNet weights) | none | none |
| gatekeeper (name TBD) | accepts or rejects an image, with a reason for the user | vision | TBD | none | none |
| identifier check (name TBD) | burned-in identifier detection (S1-15) | vision | TBD | none | none |
| symptom extractor (name TBD) | transcript to structured symptoms | triage | per overview §4 | none | none |
| triage router (name TBD) | symptoms to urgency and doctor queue: rules first (S4-14), learned later (S6-19) | triage, data | rules, then a learned router | none | none |
| bone model (stretch) | fracture findings | vision | candidates TBD; only after G2 (S1-16) | none | none |

Fusion (symptoms plus imaging into one urgency) is deterministic logic, not a trained model. It has no card; its thresholds live in ADR-0004 (§6.3).

## 3. Candidates

### 3.1 `imaging`

| Candidate | Weights | Licence | Gated? | Status | Notes |
|---|---|---|---|---|---|
| timm EfficientNet-B0 | ImageNet | TBD | TBD | candidate | |
| timm MobileNetV3 | ImageNet | TBD | TBD | candidate | |

Selection (§5): by validation metrics and calibration, not by size alone; it must fit one free-GPU session; ONNX export is required. TorchXRayVision DenseNet121 is chest-specific and is not used in P0 (§4).

Limitation text, required on the card and in the app: **"Trained on public 2D slices from a few sources; not clinically validated."**

### 3.2 `asr`

| Candidate | Licence | Gated? | Status | Notes |
|---|---|---|---|---|
| Cohere Transcribe Arabic | TBD | yes: request on Day 1 | candidate | named in the overview |
| Whisper | TBD | TBD | candidate | fallback if gated access is late |
| Qwen3-ASR | TBD | TBD | candidate | fallback if gated access is late |

Sizes and versions: the ASR lane adds them. Keep non-gated models as the fallback (risk 6). If adaptation does not beat the best off-the-shelf model on the local test set, record the result and ship the better model (§7.4).

### 3.3 Triage models

Model picks for the symptom extractor and the router are in overview §4 and are not repeated here. The triage lane copies them into the tables above when it registers them.

## 4. Registered models

Copy this block once per model version.

| Field | Value |
|---|---|
| Slot | |
| Name and version | |
| Lane and agent | |
| Source (URL or commit) | |
| Licence and attribution | |
| Gated? Request date and status | |
| Base weights | |
| Training data (IDs from DATASETS.md, version or hash) | |
| Split protocol | |
| Training command, config, seed | |
| Hardware and session | |
| Metrics with 95% confidence intervals | |
| Calibration (for example reliability curve, ECE) | |
| Safety metrics (triage only): under-triage rate, red-flag recall | |
| Export (ONNX opset, size, CPU latency) | |
| Known limitations | |
| Model card (path) | |
| Status | candidate, registered, champion, retired or rejected |

## 5. Promotion log

G3 needs at least one promoted and one rejected candidate in this table. The first promotion is approved by the owner (§8.4.3). The gate criteria are defined in ADR-0005 and must include no regression on under-triage rate and red-flag recall (DEFAULT).

| Day | Slot | Candidate | Champion before | Gate result (metrics against champion, safety non-regression) | Decision | Approver |
|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |

## 6. Minimum training evidence (§7.4)

- [ ] Imaging model trained and reproducible (§5).
- [ ] ASR adaptation per Sprint 2; if it does not beat the best off-the-shelf model on the local test set, the result is recorded and the better model ships.
- [ ] Triage router and symptom extractor configured, evaluated and reproducible (Sprint 3).
- [ ] One complete retraining cycle through the data loop, including the promotion gate (Sprint 6).

## 7. Model card: minimum fields

Intended use and out-of-scope use · data (IDs, splits, known biases) · training procedure (command, config, seed, hardware) · metrics with confidence intervals and calibration · safety metrics (triage) · limitations and failure modes · wording rule (findings for the doctor to review, never a diagnosis) · licence and attribution · version and date · contact.
