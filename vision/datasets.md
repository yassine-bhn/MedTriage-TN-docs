# DATASETS.md: dataset register

> **Read `01-decisions.md` first.** Where this file and `01-decisions.md` disagree, `01-decisions.md` wins. `§N` means section N of `01-decisions.md`.
> Scaffold drafted 2026-11-29 from that file only (the sprint files, `00-project-overview.md` and the repo tree were not visible to the drafter). Anything added beyond it is a `DEFAULT`: the owner may veto it. Replace every `TBD`.
> **Nothing in this file has been verified.** Every `TBD` and every hint is for the owning lane to check against the dataset card (ticket S0-11).

| | |
|---|---|
| Steward | QA, DevOps & docs lane (keeps the format) |
| Row owners | the lane that proposes or uses the dataset |
| Related | `MODELS.md`, §5 (imaging), §6.4 (voice data), §6.7 (licences), §8.3 (agent rules) |

## 1. Rules

1. **Look before you fetch.** Reading a dataset card is always fine. Before downloading data files, the row below must exist and its licence field must be filled. Before uploading anything to any third-party site, re-read §6.4.
2. **Licence unclear or incompatible: status `blocked`.** Add a `needs-human` line and move on. Do not guess.
3. **No real patient data.** Public, synthetic or volunteer-consented data only (§3.3).
4. **Volunteer recordings, and anything derived from them, stay on the owner's machine and are used for evaluation only.** Never uploaded to Kaggle, Colab or Hugging Face, never committed, never pasted into prompts or logs (§6.4, §8.3). This file holds metadata only: no paths, no filenames (part 4.2).
5. **Free-GPU runs** (Kaggle, Colab) use public or synthetic data only (§6.4).
6. **Gated data:** request access on Day 1 (HUMAN, §10) and log the request date in the row.
7. **Attribution:** copy the required text into part 9 when a row is approved. Model cards, the app About screen and the Word report reuse it.
8. **Splits:** by patient when patient IDs exist, otherwise by source or by cluster. Never a random image-level split on data that may contain near-duplicates (risk 7).

## 2. Status values

`candidate` (named, unverified) → `approved` (licence checked, use allowed) → `in-use` (downloaded and used in a registered run) → `retired`. Side exits: `blocked` (licence or provenance problem) and `rejected` (decided against; keep the row and the reason).

## 3. Imaging

### 3.1 Brain MRI (primary, Sprint 1)

**Spike deliverable, before any training (§5):** replace every `TBD` by reading the dataset card or paper, write `Day N / agent` in `Verified`, and record the chosen dataset and split protocol in ADR-0002. Add rows if the spike finds more datasets. Multi-modal 3D work (BraTS-style) is out of scope for 14 days (§5).

| ID | Dataset | Host and URL | Licence | Images | Patients | Patient IDs? | Label provenance | Patient-level split possible? | Status | Verified |
|---|---|---|---|---|---|---|---|---|---|---|
| IMG-01 | Kaggle "Brain Tumor MRI Dataset" (glioma, meningioma, pituitary, no tumor) | TBD | TBD | TBD | TBD | TBD | TBD | TBD | candidate | none |
| IMG-02 | figshare brain-tumor dataset | TBD | TBD | TBD | TBD | TBD | TBD | TBD | candidate | none |
| IMG-03 | Br35H | TBD | TBD | TBD | TBD | TBD | TBD | TBD | candidate | none |

**Pitfalls to test (hints, not facts):**

- Sources may overlap. IMG-01 is believed to be assembled from other public sets, possibly including IMG-02 and IMG-03. If the dataset card confirms it, treat every overlapping set as one source family when you de-duplicate and split.
- Public MRI sets often carry no patient IDs, so slices of one patient can land on both sides of a naive split.
- Labels may come from the uploaders rather than from radiology reports. Record who labelled; if unknown, write "unknown".
- Image size, format and cropping differ by source. A model can learn the source instead of the finding: test for it (for example, train a source classifier and look at class-by-source counts).

### 3.2 Bone fractures (stretch, S1-16; start only after G2, §5)

| ID | Dataset | Host and URL | Licence | Images | Patients | Patient IDs? | Label provenance | Status | Verified |
|---|---|---|---|---|---|---|---|---|---|
| BONE-01 | MURA | TBD | TBD | TBD | TBD | TBD | TBD | candidate | none |
| BONE-02 | FracAtlas | TBD | TBD | TBD | TBD | TBD | TBD | candidate | none |

### 3.3 Gatekeeper negatives and degradations

The gatekeeper rejects images that are not brain-MRI slices: photos, other body parts, chest films, blurred or cropped images (§5). It needs examples of each.

| ID | Negative type | Source | Licence | Status |
|---|---|---|---|---|
| NEG-01 | Photos or screenshots of MRI slices on a screen | self-made from approved datasets (inherits their licence) | inherits | candidate |
| NEG-02 | Synthetic degradations: blur, crop, JPEG, glare, rotation | generated from approved MRI images (inherits their licence) | inherits | candidate |
| NEG-03 | Other body parts (non-brain MRI or CT) | TBD | TBD | candidate |
| NEG-04 | Everyday photos | TBD | TBD | candidate |
| NEG-05 | Chest films, as rejection examples only | TBD | TBD | **decision needed** |

NEG-05 touches the line "Chest X-ray: no work in P0" (§5). Using public chest films only as examples to reject is not a chest model, but the Vision lane proposes it in ADR-0002 and the Integrator decides; if in doubt, mark it `needs-human`.

## 4. Speech (Sprint 2)

### 4.1 Public corpora (adaptation and benchmarking)

Licence audit per corpus first (overview §5). For each corpus answer: (a) may it be used to fine-tune or adapt a model? (b) may a derived model be published, and under which licence? (c) are there non-commercial or share-alike clauses? (d) required attribution text; (e) does it contain personal data or speaker metadata? (f) coverage: Tunisian Arabic (Derja), French, code-switching; (g) hours, speakers, recording conditions.

| ID | Corpus | Host and URL | Licence | Hours | Language or dialect | Allowed use (train, eval, publish) | Status | Verified |
|---|---|---|---|---|---|---|---|---|
| ASR-01 | TBD: candidates come from overview §5 | TBD | TBD | TBD | TBD | TBD | candidate | none |

### 4.2 Volunteer test set: LOCAL ONLY (metadata only)

| Field | Value |
|---|---|
| ID | ASR-LOCAL-01 |
| What | Tunisian Arabic, French and mixed speech recorded by volunteers |
| Where | the owner's machine, outside the repo and outside any folder the agents can read. **No path or filename is recorded here.** |
| Use | evaluation only. Never training or adaptation, never uploaded, never shared (§6.4) |
| Size | speakers TBD, utterances TBD, minutes TBD |
| Content | fictional scripted symptom scenarios (DEFAULT: volunteers do not describe their own health) |
| Consent | form version TBD, date TBD; signed forms stored apart from recordings |
| Retention | until TBD, then deleted |
| Withdrawals | count only: 0 |
| Which models may hear it | only models that run locally from downloaded weights. Hosted or API models are evaluated on public data only |

## 5. Text and knowledge (Sprint 3)

### 5.1 Triage guideline sources (red-flag rules, knowledge base)

Public triage guidelines only (§6.2). Each rule file also lists its sources in its header; this table is the master list. Everything stays `reviewed_by: pending` until a clinician signs.

| ID | Source (title, publisher, year) | URL | Licence or terms | What was derived (rule or KB IDs) | Reviewed by |
|---|---|---|---|---|---|
| KB-01 | TBD | TBD | TBD | TBD | pending |

### 5.2 Synthetic data

| ID | What | Lane | How it is made (script, seed, prompt template) | Status |
|---|---|---|---|---|
| SYN-01 | Synthetic symptom conversations and cases for extractor and router evaluation | triage | TBD. If a hosted model writes the text, record which model and check the provider's terms on using outputs for training | candidate |
| SYN-02 | Synthetic event stream for the data loop | data | TBD: generator, seed, schema from the frozen event contract | candidate |

## 6. Leakage and de-duplication log (imaging)

Required before any reported metric (risk 7). One row per check.

| Day | Check | Method | Data compared | Result | Action | Agent |
|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |

Checks that must appear: (1) exact duplicates by file hash, within and across datasets; (2) near-duplicates by perceptual hash or embedding distance, across train, validation and test and across sources; (3) the split protocol (patient-level, source-level or cluster-level), written down and frozen; (4) the source-confounding test from part 3.1; (5) proof that the test set was never used to choose a model.

## 7. Dataset card: minimum fields

Name, version and hash · source URL · licence and attribution · how it was collected and labelled (who, how) · size per class and split · patient or source structure · known biases and gaps · intended use and out-of-scope use · personal-data and consent status · de-duplication and leakage result · processing command · contact.

## 8. Out of scope or rejected

| Item | Why |
|---|---|
| NIH ChestX-ray14 | Chest X-ray is not the imaging target (§4, §5), so its attribution duties no longer apply. They return the moment it is used for anything, including NEG-05. |
| Real patient data of any kind | Never (§3.3). |

## 9. Attribution and licence summary

Filled in when rows are approved. Reused by model cards, the app About screen and the Word report.

| Dataset | Licence | Required attribution text | Commercial use | Redistribution | Notes |
|---|---|---|---|---|---|
|  |  |  |  |  |  |
