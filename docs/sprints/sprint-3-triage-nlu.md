# Sprint 3 — Triage NLU

`reconstructed` · `proposal` · **nothing verified** · source `med.md` §6 + §4.2 + `[[Clinical AI - ML]]` + `[[datasets]] §5` + `[[models]] §3.3` + `[[Clinical Safety Compliance]]`. 
**3-week**. **ML track**. Scope lever **L2** 5 specialties / ≤25 conditions v1 (recorded; not applied). 
Source totals `med.md` §6: **P0=54 · P1=18 · P2=10**; reconstructed subset, not complete; original `sprint-3-triage-nlu.md` missing. 
**Estimation** 1 SP≈1.5–2h; >8 split. **DoR/DoD** `[[01-decisions]] §9`. **Rules before models; red-flag no ML; no diagnosis.** 

**Goal:** Text → symptoms → red flags → specialty → possible conditions; calibrated; safe; reproducible; `EMERGENCY`.

## Tickets (reconstructed; `S3-nn`; known IDs preserved)

### S3-01 · Symptom extractor slot + adapter `S3-01`
`P0` · `3 SP` · `ml-nlu`. Qwen3-1.7B/4B or Gemma 4 E2B/E4B; few-shot + **JSON-schema**; optional LoRA; Tunisian; registered; nothing hard-coded. **Depends on:** S0-16. 

### S3-02 · Normalization (ArabiziKit + own lexicon; measure; Tunisian-poor)
`P0` · `3 SP` · `ml-nlu`. 

### S3-03 · Specialty router + fallback **General medicine**
`P0` · `3 SP` · `ml-nlu`. Qwen3-Embedding-0.6B + logistic/kNN; calibrated. 

### S3-04 · Conditions ranker (classical ML on structured symptoms; no diagnosis)
`P0` · `3 SP` · `ml-nlu`. DDXPlus (CC-BY-4.0; synthetic; respiratory/ENT; **not stomach pain**); clinician KB **KB-01**; "possible causes…". 

### S3-05 · Data cleaning + synthetic data + clinician KB `S3-05`
`P0` · `3 SP` · `ml-nlu` `safety`. `[[datasets]] §5`. No real patient. 

### S3-06 · Triage router slot (rules first; learned later S4-14→S6-19)
`P0` · `2 SP` · `ml-nlu`. triage router; `EMERGENCY`. 

### S3-07 · Red-flag deterministic YAML + clinician review + `reviewed_by` `S3-07`
`P0` · `5 SP` · `ml-nlu` `safety` `compliance` · **Depends on:** S0-09, S0-10 
**No ML; override; rules before models; SAMU 190; not invented; `needs-human`.** ADR-0004. 

### S3-08 · `TunSymptoms` seed + frozen test set `S3-08`
`P0` · `3 SP` · `ml-nlu` `docs`. No ready Tunisian dataset confirmed; **builds one**; emails authors (`med.md` risk 2); not verified. 

### S3-09 · `SYN-01` synthetic symptom conversations/cases (`[[datasets]] §5.2`)
`P0` · `2 SP` · `ml-nlu` `data-platform`. record generator+seed+schema; provider output terms if hosted writes. 

### S3-10 · KB-01 clinician-reviewed knowledge base `pending`→clinician `[[datasets]] §5.1`
`P0` · `3 SP` · `ml-nlu` `safety` `compliance` `needs-human`. Public guidelines only; sources; `blocked` if licence. 

### S3-11 · `KB-01` licence + attribution + provenance S0-11
`P0` · `1 SP` · `docs`. 

### S3-12 · Urgency + `EMERGENCY` + SAMU 190 output; no diagnosis wording
`P0` · `2 SP` · `ml-nlu` `safety`. `EMERGENCY→SAMU 190`; `[[Clinical Safety Compliance]]`. 

### S3-13 · Follow-up questions generation (2–3) 
`P0` · `1 SP` · `ml-nlu`. 

### S3-14 · `TRIAGE_RUNNING→EMERGENCY | REPORT_PENDING` contract
`P0` · `1 SP` · `backend`. 

### S3-15 · Safety metrics **under-triage rate** + **red-flag recall** + 95% CI
`P0` · `3 SP` · `ml-nlu` `safety`. Headline; no regression. `[[models]] §1/§5`. 

### S3-16 · Calibration + confidence-aware routing + low→human
`P0` · `2 SP` · `ml-nlu` `safety`. 

### S3-17 · JSON-schema output + partial results + audit (no PII)
`P0` · `2 SP` · `ml-nlu` `backend`. 

### S3-18 · Reproducibility + model card + registered + QA steward
`P0` · `2 SP` · `ml-nlu` `docs`. 

### S3-19 · Clinician sign-off on rules + wording + KB + `reviewed_by` `needs-human`
`P0` · `2 SP` · `safety` `compliance`. S0-09. 

### S3-20 · `EMERGENCY` + safety non-regression test `[[Clinical Safety Compliance]]`
`P1` · `1 SP` · `safety`. 

### S3-21 · synthetic + frozen test no-leakage checks `[[datasets]] §6`
`P1` · `1 SP`. 

### S3-P2 · optional stretches
`P2` · recorded. 

## Reconstruction notes
Original sprint-3 missing; **P0=54/P1=18/P2=10 source; subset; not verified.** Known **S3-01, S3-05, S3-07** preserved; risk-2 `TunSymptoms` built; **rules before models; under-triage + red-flag recall; no ML red-flag; no diagnosis**; `needs-human` clinical; nothing invented. 

---
*`[[Clinical AI - ML]]` · `[[datasets]] §5` · `[[models]] §3.3` · `[[Clinical Safety Compliance]]`.*
