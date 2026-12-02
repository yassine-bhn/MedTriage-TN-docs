---
tags: [feat-departement-clinical-ai-ml, feature, proposal]
---

# F-ML-03 · Symptom extractor + triage router + conditions ranker

**Department:** [[Clinical AI - ML]]. **Feature `feat-departement-clinical-ai-ml`.** `proposal` · **nothing verified.**

**Scope:** Normalization (`ArabiziKit` + own lexicon; measure; Tunisian-poor); `symptom extractor` (`Qwen3-1.7B/4B` or `Gemma 4 E2B/E4B`, few-shot + JSON-schema constrained, optional LoRA); `triage router` (`Qwen3-Embedding-0.6B` + logistic/kNN, specialty + fallback **General medicine**, **rules→learned `S4-14→S6-19`**); `conditions ranker` (classical ML on structured symptoms, `DDXPlus` CC-BY-4.0 respiratory/ENT **not stomach pain** + clinician KB `KB-01`); 2–3 follow-up questions; **`TunSymptoms` seed + frozen test + `SYN-01`**; scope lever `L2` (5 specialties / ≤25 conditions); **risk ranker ≠ diagnosis**; slot names `TBD` until G0. S3.

**Labels:** `ml-nlu`. **Sprints:** S3. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`. 

**DoR/DoD** `[[01-decisions]] §9`, `[[QA DevOps Docs]]`. **Real clinical data is in scope. The real doctor confirms the report. Record the licence stated by the source.** **Scrums** `scrums/`. 
