---
tags: [feature, clinical-ai-ml, triage-nlu, proposal, safety]
---

# Clinical-AI/ML — Triage NLU lane (Sprint 3; slots symptom extractor + triage router; conditions ranker; red-flag rules)

Parent `[[features/FEATURES]]`. Source `[[Clinical AI - ML]]` Triage NLU lane + `med.md` §4.2 + `models.md` + `datasets.md` + `[[01-decisions]]` §3/§5/§6/§8 + `[[Clinical Safety Compliance]]`. **Proposal; nothing verified; no code; nothing executed; no real patient data; no PII; not medical device; never diagnosis; risk ranker ≠ diagnosis.** Label `ml-nlu`. Slots `symptom extractor`, `triage router` `TBD` until G0.

## FEAT-CAIML-N01 · Normalization
- **ArabiziKit** (Maghrebi hint) + **own lexicon**; **measure; Tunisian-poor**; `TBD`; `P0`. No real data. 

## FEAT-CAIML-N02 · Symptom extractor (slot `symptom extractor`, `TBD` until G0)
- transcript→structured symptoms; **Qwen3-1.7B / Qwen3-4B** or **Gemma 4 E2B/E4B** (Apache-2.0; Tunisian; `[[01-decisions]]` §6); **few-shot + JSON-schema constrained output**; **optional LoRA**; calibrated; no diagnosis; no real data; nothing verified. `P0`. 

## FEAT-CAIML-N03 · Triage router (slot `triage router`, `TBD` until G0) — **S4-14→S6-19 rules→learned**
- symptoms→**urgency + recommended specialty + doctor queue**; **specialty router + fallback General medicine**; **Qwen3-Embedding-0.6B** (Apache-2.0; 100+ langs) **+ logistic regression / kNN**; calibrated; **risk ranker ≠ diagnosis.** `P0`. 
- **Rules first; `[[Clinical Safety Compliance]]`.** **rules→learned `S4-14→S6-19`** `[[01-decisions]]` §3.1/§5; `[[scrums/S6-scrum]]`; learned router **gated Sprint-6 + safety non-regression**; nothing verified. 

## FEAT-CAIML-N04 · Conditions ranker
- *possible causes* for doctor; **classical ML on structured symptoms**; **DDXPlus** (CC-BY-4.0; synthetic; **respiratory/ENT-centric; not stomach pain**; FR+EN) + **clinician-reviewed knowledge base `KB-01`**; **not diagnosis**; `P0`. nothing verified. 

## FEAT-CAIML-N05 · Deterministic red-flag engine interface (red-flag rules **not ML**)
- **Rules first; `EMERGENCY`.** **Deterministic YAML; no ML in red-flag path; clinician-reviewed; override every ML output; `reviewed_by pending→signed`.** `P0`. 
- **CAIML implements loader + evaluation; does NOT own rule content.** `[[Clinical Safety Compliance]]` (`departments/clinical-safety-compliance/production/red-flag-rules`, empty); **`ADR-0004` `docs/adr`.** **`EMERGENCY`→SAMU 190** configurable clinician-confirmed (197/198); `EMERGENCY→DOCTOR_REVIEW→VALIDATED`. no ML; no diagnosis; **`blocked`/`needs-human`.** 

## FEAT-CAIML-N06 · Under-triage + red-flag recall evaluation (headline safety)
- **under-triage rate + red-flag recall**; metrics +95% CI; **no regression on promotion**; safety non-regression; **frozen test never used to choose**; `[[Clinical Safety Compliance]]`. `P0`. `[[models]]` §1.5. 

## FEAT-CAIML-N07 · TunSymptoms + `SYN-01` + clinician `KB-01`
- **No ready Tunisian symptom→specialty dataset confirmed; Sprint 3 builds one.** `P0`. 
- **`TunSymptoms`** seed; **frozen test set**; **`SYN-01`** synthetic symptom conversations + cases (`[[datasets]]` §5.2; generator+seed+schema; `TBD`; if hosted model writes text record model + provider output terms; `[[Big Data]]` `SYN-02`); **email authors**; synthetic; no real data; no PII. 
- **clinician KB-01** `[[datasets]]` §5.1 `[[01-decisions]]` §6; **public guidelines only; `pending→clinician`; `reviewed_by`; `TBD`; nothing verified; `needs-human`.** `L2`. 

## FEAT-CAIML-N08 · Learned triage router (S6-19)
- = N03 learned; `P1`; **Sprint-6 gated; `ADR-0005`; safety non-regression; nothing verified.** `[[scrums/S6-scrum]]`. 

## FEAT-CAIML-N09 · KB-01 clinician knowledge base
- `P1`; public guidelines only; `pending→clinician`; `TBD`; `[[Clinical Safety Compliance]]`. 

## FEAT-CAIML-N10 · Triage NLU model card + registered model
- `P1`; `[[models]]`. 

## Steps (`med.md` §4.2 `[[Clinical AI - ML]]`)
normalization → symptom extractor → red flags → route → conditions → fusion `[[Development]]`. **Rules before models; no ML red-flag; clinician-reviewed; `reviewed_by`.** 

## Boundary
CAIML owns symptom extractor + triage router + conditions ranker + evaluation + card + synthetic; **`[[Clinical Safety Compliance]]` owns red-flag content + `reviewed_by` + `SAMU` + `KB-01` sign + wording + clinical validity; `[[Development]]` owns deterministic fusion (`ADR-0004`) + `S4-14` + orchestrator + no ML red-flag; `[[Big Data]]` `SYN-01/02`.** No diagnosis; no prescriptions/dosages v1; no real patient data; no PII; nothing `verified`. `[[01-decisions]]`. 
