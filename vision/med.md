# MedTriage-TN — Project Overview & Sprint Map

> **Working title.** AI-assisted triage and imaging support for Tunisian-Arabic speakers, with a doctor always in the loop.
> **Study / demo prototype — not a medical device.** The system never states a diagnosis. It *proposes* (urgency, specialty, possible causes, imaging findings) and the doctor *decides*.

## Files in this pack

| File | Purpose |
|---|---|
| `00-project-overview.md` | Architecture, model picks, data strategy, sprint map, conventions (this file) |
| `sprint-0-foundations.md` | Repo, CI, contracts, compliance |
| `sprint-1-xray-model.md` | Lightweight, retrainable chest X-ray model |
| `sprint-2-voice-asr.md` | Tunisian voice → text |
| `sprint-3-triage-nlu.md` | Text → symptoms → red flags → specialty → possible conditions |
| `sprint-4-backend-orchestrator.md` | Flask API, databases, orchestrator, fusion, doctor review |
| `sprint-5-mobile-app.md` | React Native app (patient + doctor) |
| `sprint-6-data-platform-retraining.md` | Kafka, HDFS, HBase, Spark, retraining loop |
| `sprint-7-integration-demo-release.md` | Integration, QA, docs, public release, demo |

Each ticket heading (`### S3-07 · …`) is one issue. **P0** = needed for the end-to-end demo · **P1** = should have · **P2** = stretch.

---

## 1. What we are building

**Users:** Patient (mobile app) · Doctor (same app, doctor role) · Admin / ML engineer.

1. **Triage by voice or text.** The patient describes the problem in Tunisian Arabic (Derja), French, or a mix → transcript (patient confirms/edits) → structured symptoms → urgency + recommended specialty + *possible* causes + follow-up questions.
   *Example: "I have a stomach ache" → Gastroenterology, routine urgency, possible causes the doctor may check (gastritis, reflux, gastroenteritis…), 2–3 follow-up questions.*
2. **X-ray analysis.** The patient or doctor uploads or scans an X-ray → image check → findings with calibrated confidence + heatmap.
3. **Orchestration.** One orchestrator runs the right models in the right order, fuses their outputs into a **case report**, and routes the case to a doctor.
4. **Doctor validation → learning loop.** The doctor validates or corrects → event on Kafka → HDFS/HBase → Spark builds a retraining dataset → retrain → gated promotion of the new model version.

**Out of scope (v1):** real patient data, clinical deployment, prescriptions/dosages, video consultations, payments, EHR integration.

## 2. Assumptions I made (change them if wrong)

- **Imaging v1 = chest X-ray** (most mature open data and models). The imaging slot is pluggable, so the brain-MRI idea from your first message can be added as a second model (S1-16).
- Docs and tickets are in **English** (public GitHub / Hugging Face). Easy to translate.
- Training happens on **free GPUs** (Kaggle/Colab). Every training ticket therefore has to fit one free-GPU session: transfer learning, LoRA/QLoRA, small models.
- Team size is unknown, so the plan is split into **3 parallel tracks** and includes **scope levers** (section 7).
- The demo uses only **public, synthetic, or volunteer-consented** data.

## 3. Architecture

```mermaid
flowchart LR
  APP["React Native app<br/>Patient · Doctor"] -->|"HTTPS + JWT"| API["Flask API"]
  API --> PG[("PostgreSQL<br/>users · cases · reviews")]
  API <--> RD[("Redis<br/>cache · rate limit · broker")]
  API -->|"enqueue case"| ORCH["Orchestrator<br/>(Celery workers)"]

  subgraph MODELS["Model slots (adapters + registry)"]
    ASR["ASR<br/>Tunisian voice to text"]
    NLU["Triage NLU<br/>symptoms, specialty, conditions"]
    RF["Red-flag rules"]
    GATE["Image gatekeeper"]
    XR["X-ray model + Grad-CAM"]
  end

  ORCH --> ASR --> NLU
  ORCH --> RF
  ORCH --> GATE --> XR
  NLU --> FUSE["Fusion + case report"]
  RF --> FUSE
  XR --> FUSE
  FUSE --> PG

  API -->|"outbox events"| KF{{"Kafka"}}
  KF --> SPK["Spark Structured Streaming"] --> HDFS[("HDFS Parquet<br/>data warehouse")]
  KF --> HB[("HBase<br/>predictions, feedback")]
  HDFS --> RTD["Spark batch<br/>retrain dataset"] --> TRN["Retraining job"] --> REG["Model registry<br/>HF Hub + model_versions"]
  REG -->|"promote"| ORCH
```

### Case lifecycle (persisted state machine)

| State | Meaning | Next |
|---|---|---|
| `CREATED` | Case row exists | `INPUT_READY` |
| `INPUT_READY` | At least one input stored | `ASR_RUNNING`, `TRIAGE_RUNNING`, `IMAGING_RUNNING` |
| `ASR_RUNNING` | Audio → text | `NEEDS_CONFIRMATION` or `TRIAGE_RUNNING` |
| `NEEDS_CONFIRMATION` | ASR confidence low → patient must confirm/edit transcript | `TRIAGE_RUNNING` |
| `TRIAGE_RUNNING` | normalize → red flags → extract → route → conditions | `EMERGENCY` or `REPORT_PENDING` |
| `IMAGING_RUNNING` | gatekeeper → X-ray model → heatmap | `NEEDS_REUPLOAD` or `REPORT_PENDING` |
| `NEEDS_REUPLOAD` | Gatekeeper rejected the image (reason shown) | `IMAGING_RUNNING` |
| `EMERGENCY` | Red-flag rule fired → short-circuit, show emergency instructions (SAMU 190) | `DOCTOR_REVIEW` |
| `REPORT_PENDING` | Waiting for parallel branches | `REPORT_READY` |
| `REPORT_READY` | Fused report built | `DOCTOR_REVIEW` |
| `DOCTOR_REVIEW` | In the doctor queue | `VALIDATED` |
| `VALIDATED` | Final label + signature, event published | retraining pool |
| `FAILED` | Step failed after retries; partial results kept | manual retry |

### Orchestration principles

1. **Rules before models for safety.** Red-flag rules override every ML output.
2. **Confidence-aware routing.** Low confidence → ask a human (patient confirms transcript, doctor reviews).
3. **Partial results are valid.** If imaging fails, the triage report is still delivered, with a warning.
4. **Models are replaceable.** Adapters + a registry with an active version per slot; nothing hard-codes a model.
5. **Idempotent and cached.** Steps are keyed by input hash + model versions + pipeline version.
6. **Everything is auditable.** Who/what/when/which version, for every output and every doctor action.

## 4. Model slots and picks

Sizes and licences below come from the model cards and papers (see References). **Re-check each card when you adopt a model**; some are gated and licences change.

### 4.1 Voice → text (ASR)

Do not commit to one model up front. **Sprint 2 runs a bake-off** on your own Tunisian voice test set. Rule: take the *smallest* model that reaches the symptom-term-recall target.

| Candidate | Size | Licence | Why test it |
|---|---|---|---|
| **Qwen3-ASR-0.6B** (and 1.7B) | 0.6B / 1.7B | Apache 2.0 | Lightest option; Arabic is among its supported languages; Tunisian quality unknown |
| **Whisper** small / medium / large-v3-turbo (+ community Tunisian fine-tunes) | 0.24B–0.8B | Apache 2.0 (base) | Best tooling (faster-whisper, CTranslate2). Small community Tunisian fine-tunes self-report WER of roughly 45–63% at best, so treat as a baseline |
| **Whisper-large-v3 Tunisian code-switch fine-tune** (community, NADI 2026) | ~1.5–2B | check card | Reference accuracy: 17.26% validation WER on the NADI 2026 Tunisian code-switch task, but heavy |
| **Cohere Transcribe Arabic** | 2B | Apache 2.0, gated | Top open Arabic zero-shot on the HF leaderboard; Cohere's own table shows 36.94 WER on North-African Arabic, so expect to adapt (LoRA). A community Q4 GGUF (~1.5 GB) exists |
| **Gemma 4 E2B / E4B** (audio) | ~2B / ~4B effective | Apache 2.0 | One model for ASR + symptom extraction; clips limited to 30 s |

At NADI 2026 (Tunisian code-switched ASR), the top entries fine-tuned Cohere Transcribe Arabic, Whisper-large-v3, or Qwen3-ASR-1.7B. That supports the shortlist above and says that **fine-tuning is what moves the needle on Tunisian**.

### 4.2 Triage NLU (text → symptoms → specialty → conditions)

| Step | Pick | Notes |
|---|---|---|
| Normalization | ArabiziKit (Maghrebi hint) + your own lexicon | Existing Arabizi models fit Tunisian poorly (LinTO paper) → measure |
| Symptom extractor | **Qwen3-1.7B or 4B** (Apache 2.0; Tunisian Arabic is in Qwen3's published language list) or Gemma 4 E2B/E4B | Few-shot + JSON-schema constrained output → optional LoRA |
| Specialty router | **Qwen3-Embedding-0.6B** (Apache 2.0, 100+ languages) + logistic regression / kNN | Calibrated; falls back to General medicine |
| Conditions ranker | Classical ML on structured symptoms | DDXPlus (CC BY 4.0) for respiratory/ENT + clinician-reviewed knowledge base for other systems |
| Red flags | **Deterministic YAML rules** | No ML in this path, clinician-reviewed |

Moroccan-Darija LLMs (Atlas-Chat, SILMA-2B-Darija) exist but are Moroccan, not Tunisian. Use only as an optional comparison.

### 4.3 X-ray

| Candidate | Size | Licence | Role |
|---|---|---|---|
| **TorchXRayVision DenseNet121** (`densenet121-res224-all`) | ~7–8M params, 224×224, 18 outputs | Apache-2.0 on the HF card | **Primary.** Pretrained on several public chest datasets; easy to fine-tune, export to ONNX, explain with Grad-CAM |
| timm MobileNetV3 / EfficientNet-B0 (ImageNet weights) | 2–5M | permissive | From-scratch baseline and gatekeeper |
| RAD-DINO | 86.6M ViT | **Research-only** per the HF card (PyPI page says MIT, so conflicting) | Reference only; do not redistribute derivatives |

## 5. Data strategy and biggest risks

| Data | Use | Licence / access | Caveat |
|---|---|---|---|
| NIH ChestX-ray14 (112,120 images, 30,805 patients) | X-ray fine-tune/eval | No usage restrictions; attribution required (link, cite CVPR 2017, acknowledge NIH) | Labels are text-mined → noisy; several images per patient → patient-level splits |
| DDXPlus (≈1.3M synthetic patients, 49 pathologies) | Conditions ranker | CC BY 4.0; FR + EN | Synthetic; **respiratory/ENT-centric, so it does not cover stomach pain** |
| TunSwitch, TARIC, LinTO-TN, TUNIFRA, TEDxTN, `FARUKxAUTO/tunisian-asr-cleaned` | ASR adaptation | Varies, so audit each | Code-switching with French; no standard spelling |
| Tunisian Derja Unified Raw Corpus (~800k texts) | Lexicon / normalization | CC-BY-SA-4.0 | Not medical; ShareAlike |
| AHD (808k Arabic health Q&A), ArSyra medical (3.6k records) | Arabic medical vocabulary / specialty signal | Check licence and site ToS | Mostly MSA or other dialects |
| **Your own:** voice test set, `TunSymptoms` seed + test | The core of the project | Consent required | Never publish raw audio without explicit consent |

**Biggest risks**

1. **Tunisian ASR quality.** Even large multilingual models failed on Tunisian test sets in the 2023 TunSwitch paper, and small community fine-tunes are weak. Mitigation: bake-off, LoRA adaptation, **mandatory transcript confirmation UX**, text fallback.
2. **No ready-made Tunisian symptom → specialty dataset.** I found a 2022 paper describing a crowdsourced Tunisian-dialect diagnostic dataset, but could not confirm it is downloadable. Sprint 3 therefore **builds one** (seed + frozen test set) and emails the authors.
3. **Medical safety.** Under-triage is the key metric; red flags are rule-based and clinician-reviewed.
4. **Hadoop/HBase/Spark** need ~12–16 GB RAM and compatible versions → `lite` profile fallback.
5. **Phone photos of X-ray films** shift the image distribution → gatekeeper + explicit limitation.
6. **Scope vs capacity** → priorities (P0/P1/P2) and scope levers.

## 6. Sprint map

Estimation scale: **1 SP ≈ 1.5–2 focused hours**; ≈ 8–10 SP per person per week. Tickets above 8 SP should be split.

| # | File | Weeks | Goal | P0 | P1 | P2 |
|---|---|---|---|---|---|---|
| 0 | `sprint-0-foundations.md` | 1 | Repo, CI, contracts, compliance | 23 | 6 | 0 |
| 1 | `sprint-1-xray-model.md` | 2 | Lightweight retrainable X-ray model + Grad-CAM | 37 | 19 | 8 |
| 2 | `sprint-2-voice-asr.md` | 2 | Tunisian voice → text with confidence | 34 | 19 | 5 |
| 3 | `sprint-3-triage-nlu.md` | 3 | Text → symptoms → red flags → specialty → conditions | 54 | 18 | 10 |
| 4 | `sprint-4-backend-orchestrator.md` | 3 | Flask API, DBs, async orchestrator, fusion, doctor review | 62 | 14 | 10 |
| 5 | `sprint-5-mobile-app.md` | 3 | React Native patient + doctor app | 61 | 18 | 13 |
| 6 | `sprint-6-data-platform-retraining.md` | 3 | Kafka, HDFS, HBase, Spark, retraining loop | 57 | 16 | 10 |
| 7 | `sprint-7-integration-demo-release.md` | 2 | Integration, QA, docs, release, demo | 38 | 11 | 3 |
| | **Total** | | | **366** | **121** | **59** |

## 7. Timeline, parallel tracks and scope levers

**Tracks (can run in parallel after Sprint 0):**

| Track | Sprints | Skills |
|---|---|---|
| ML | S1 → S2 → S3 (then S6-09/11 retraining) | PyTorch, speech, NLP |
| Platform | S4 → S6 | Flask, Postgres, Redis, Kafka, Hadoop/Spark |
| Mobile | S5 (starts once the S0-06 mock API exists) → helps S3 data and S7 | React Native |

**Milestones**

| Milestone | Definition |
|---|---|
| M0 Contracts & CI | Repo, CI, OpenAPI + mock server, event schemas |
| M1 Walking skeleton | Mobile → real API with *mock* models → report → doctor validation → DB row |
| M2 Real models inside | X-ray v0.1, ASR, triage v1 wired through the orchestrator |
| M3 Data loop | Kafka → HDFS/HBase → Spark dataset → retrain → promote |
| M4 Demo-ready | Sprint 7 exit criteria |

**Rough duration for all P0 tickets** (≈ 9 SP/person/week, good parallelism):

| People | All P0 (366 SP) | With levers below (~300 SP) |
|---|---|---|
| 2 | ~21 weeks | ~17 weeks |
| 3 | ~15 weeks | ~12 weeks |
| 4 | ~12 weeks | ~10 weeks |

**Scope levers** (use only what you need):

| Lever | Saves | You lose |
|---|---|---|
| L1 Text-first: drop Sprint 2 P0 and the voice recorder; voice becomes P1 later | ≈ 40 SP | Voice demo (most impressive and riskiest part) |
| L2 5 specialties / ≤ 25 conditions in v1 | ≈ 8 SP | Coverage |
| L3 Thread pool instead of Celery (S4-07) | ≈ 3 SP | Crash recovery, scaling |
| L4 Hadoop stack as one thin vertical slice (1 streaming job, 1 HBase table, 3 queries) | ≈ 12 SP | Depth |
| L5 Doctor viewer without window/level or side-by-side | ≈ 4 SP | Polish |

## 8. Conventions

**Ticket template**

```markdown
### S3-07 · Title
`P0` · `5 SP` · `ml-nlu` `safety` · **Depends on:** S3-01
**Why / context:** …
**Scope:** …
**Done when**
- [ ] testable criterion 1
- [ ] testable criterion 2
**Out of scope:** …
```

- **IDs:** `S{sprint}-{nn}`. **Branches:** `feat/S3-07-red-flags`. **Commits:** `S3-07: add rule loader`.
- **Labels:** `ml-vision` `ml-asr` `ml-nlu` `backend` `mobile` `data-platform` `devops` `docs` `safety` `compliance` `spike` `blocked`.
- **Definition of Ready:** clear description, testable criteria, dependencies resolved or mocked, estimate ≤ 8 SP, data/licence known.
- **Definition of Done (global):**
  - [ ] Acceptance criteria met and demonstrated in the sprint review.
  - [ ] Tests added and green in CI; at least one review approval.
  - [ ] Docs updated (`docs/`, README, ADR, OpenAPI as relevant) so the Word deliverable stays current.
  - [ ] No secrets, PII, raw audio or patient images in code, logs, fixtures or git history.
  - [ ] ML work only: metrics with confidence intervals, config + seed + command to reproduce, model/dataset card updated, fits a free-GPU session.

## 9. Safety, privacy and compliance (summary)

- **Wording:** never "you have X". Say "possible causes to discuss with a doctor". Always show urgency and the emergency number. Doctors validate before anything is final.
- **Red flags** are deterministic rules, clinician-reviewed. **Under-triage rate** and **red-flag recall** are the headline safety metrics.
- **Data:** public, synthetic or consented only. Voice is personal data. DICOM is de-identified; burned-in text is detected with OCR; events carry a pseudonymous ID only.
- **Tunisian law:** Organic Law No. 2004-63 (27 July 2004) is the base data-protection law and INPDP is the authority. Health data is sensitive, and transferring personal data abroad (e.g., uploading it to Kaggle/Colab/Hugging Face) is regulated. Keep real personal data off foreign platforms and confirm the details with your supervisor or a legal contact (I am not a lawyer).
- **Emergency number:** SAMU **190** in Tunisia (police 197, civil protection 198). It is kept configurable and must be confirmed by the clinical reviewer.
- **Licences:** record every dataset/model licence in `DATASETS.md` / `MODELS.md` (S0-11). Gated models need access requests early (Cohere Transcribe Arabic).

## 10. Your original brief → where it is covered

| Brief item | Tickets |
|---|---|
| Patient and doctor GUIs | S5-* |
| Data cleaning | S1-03, S2-04, S2-07, S3-05, S6-14 |
| OCR | S1-15 (burned-in identifiers), S4-19 (printed reports/prescriptions) |
| Doctor validates / diagnoses | S4-12, S5-11 |
| Doctor recommendation model | S4-14 (rules) → S6-19 (learned) |
| Prediction models + Flask | S1–S4 |
| Mobile app that scans + model retrains | S5-08 + S6-* |
| Hybrid DB (Postgres, Redis, Kafka, HDFS, HBase, Spark) + warehouse | S4-02, S4-11, S6-* |
| Demo | S7-10 |
| GitHub repo, Hugging Face model, Word file (dataset + subject description) | S7-07, S7-08, S7-09 |

## 11. Open questions

1. Team size and weeks available? (decides which levers to pull)
2. Is HBase/Spark mandatory for grading, or only "a hybrid DB with a warehouse"?
3. Is chest X-ray acceptable, or must it be bone / MRI?
4. Can you get a doctor or medical student for ~2 h per sprint (S0-09)?

## 12. References

- Qwen3 (sizes, Apache 2.0, 119 languages incl. Tunisian Arabic): https://qwenlm.github.io/blog/qwen3/
- Qwen3-ASR report: https://arxiv.org/abs/2601.21337
- Qwen3-Embedding-0.6B: https://huggingface.co/Qwen/Qwen3-Embedding-0.6B
- Cohere Transcribe Arabic: https://huggingface.co/blog/CohereLabs/cohere-transcribe-arabic-07-2026-release · https://docs.cohere.com/docs/transcribe-arabic
- Gemma 4 (audio, Apache 2.0): https://huggingface.co/google/gemma-4-E2B · https://ai.google.dev/gemma/docs/capabilities/audio
- NADI 2026 shared task: https://nadi.dlnlp.ai/2026/ · overview paper https://arxiv.org/pdf/2609.27086
- Tunisian code-switch Whisper fine-tune: https://huggingface.co/oddadmix/Whisperv3-tunisian-codeswitch
- TunSwitch paper: https://arxiv.org/abs/2309.11327 (models: https://huggingface.co/SalahZa)
- TUNIFRA corpus: https://aclanthology.org/2025.arabicnlp-main.5.pdf · LinTO Tunisian data: https://arxiv.org/abs/2504.02604
- TorchXRayVision: https://github.com/mlmed/torchxrayvision · https://huggingface.co/torchxrayvision/densenet121-res224-all
- RAD-DINO: https://huggingface.co/microsoft/rad-dino
- NIH ChestX-ray14: https://nihcc.app.box.com/v/ChestXray-NIHCC
- DDXPlus: https://github.com/mila-iqia/ddxplus · https://arxiv.org/abs/2205.09148
- ArabiziKit: https://pypi.org/project/arabizikit/
- Tunisian Derja Unified Raw Corpus: https://huggingface.co/datasets/hamzabouajila/tunisian-derja-unified-raw-corpus
- AHD Arabic Healthcare Dataset: https://pubmed.ncbi.nlm.nih.gov/39286413/ · ArSyra medical: https://huggingface.co/datasets/ArSyra/arsyra-medical
- Tunisian-dialect diagnostic dataset paper: https://www.researchgate.net/publication/362504868_Building_an_Arabic_Dialectal_Diagnostic_Dataset_for_Healthcare
- Expo SDK 55 (expo-av removed → expo-audio): https://expo.dev/blog/upgrading-to-sdk-55
- Tunisian data-protection law and INPDP: https://www.coe.int/web/tunis/inpdp · https://www.ins.tn/sites/default/files/2020-04/Loi%2063-2004%20Fr.pdf
- Emergency numbers (SAMU 190): https://www.diplomatie.gouv.fr/fr/information-par-pays/tunisie/conseils-aux-voyageurs-contacts-utiles
