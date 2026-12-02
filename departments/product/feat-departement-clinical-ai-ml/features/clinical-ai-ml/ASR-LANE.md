---
tags: [feature, clinical-ai-ml, asr, proposal]
---

# Clinical-AI/ML — ASR lane (Sprint 2; slot `asr`; synthetic SYN ASR eval)

Parent `[[features/FEATURES]]`. Source `[[Clinical AI - ML]]` ASR lane + `med.md` §4.1/§5 + `models.md` + `datasets.md` + `[[01-decisions]]` §6. **Proposal; nothing verified; no code; nothing executed; no real patient data; no PII; not medical device; never diagnosis; `[[Clinical Safety Compliance]]`.** Label `ml-asr`. `asr` slot name `TBD` until G0.

## FEAT-CAIML-A01 · `asr` Tunisian voice→text
- Tunisian voice→text + **language + confidence**; **Derja / French / code-switch**; adapter `asr`; `P0`. No real data; nothing verified. `NEEDS_CONFIRMATION`. 

## FEAT-CAIML-A02 · ASR bake-off on own Tunisian test set
- **Do not commit to one model up front.** Own Tunisian voice test set; **smallest model meeting symptom-term-recall**; reproducible; `P0`. 
- **Shortlist (`[[01-decisions]]` §6, `med.md` §4.1; candidate, nothing verified; re-check card; gated Day 1; `blocked` if unclear):** **Qwen3-ASR-0.6B / 1.7B** (Apache-2.0; Arabic; Tunisian unknown; 0.6/1.7B); **Whisper** small/medium/large-v3-turbo + community Tunisian (Apache base; self-reported WER ~45–63% baseline; treat baseline); **Whisper-large-v3 Tunisian code-switch NADI-2026** (~17.26% val WER heavy; check card; community `oddadmix/Whisperv3-tunisian-codeswitch`); **Cohere Transcribe Arabic** (2B; Apache-2.0; **gated request Day 1**; adapt LoRA; community Q4 GGUF ~1.5GB; `TBD`); **Gemma 4 E2B/E4B** (Apache-2.0; 30s clip; ASR+extract); **non-gated fallback**; **Moroccan-Darija (Atlas-Chat, SILMA-2B-Darija) comparison-only, not Tunisian.** NADI-2026 fine-tunes Cohere/Whisper-large-v3/Qwen3-ASR-1.7B. **Tunisian ASR quality risk #1; risk 6.** No verified pick. 

## FEAT-CAIML-A03 · LoRA/QLoRA adaptation
- Adapt smallest; fits one free-GPU; reproducible; public/synthetic; no real data. **If adaptation doesn't beat best off-the-shelf on local test set → record result + ship better model.** `P0/P1`. 

## FEAT-CAIML-A04 · Tunisian corpus licence audit (`ASR-01`; `blocked`; `TBD`)
- Audit each `[[datasets]]` §4.1 `[[med]]` §5 `[[01-decisions]]` §6; per corpus: (a) train/adapt? (b) publish derivative + licence? (c) non-commercial/share-alike? (d) attribution? (e) personal data/speaker metadata? (f) coverage Derja/French/code-switch; (g) hours/speakers/conditions. `P0`. 
- **Named candidates (`TBD`, nothing verified):** **TunSwitch, TARIC, LinTO-TN, TUNIFRA, TEDxTN, `FARUKxAUTO/tunisian-asr-cleaned`**; **Tunisian Derja Unified Raw Corpus (~800k; CC-BY-SA-4.0; not medical; ShareAlike)**; **AHD (808k; check licence + site ToS)**; **ArSyra medical (3.6k; check licence + ToS)**; **`TunSymptoms`**; ASR-01 `TBD`. **`blocked` if unclear; no invented licence; no real data; no PII; gated Day 1 + log date.** No medical guarantee. 

## FEAT-CAIML-A05 · Volunteer local test set `ASR-LOCAL-01` (local-only; eval-only; never uploaded) `[[datasets]]` §4.2
- **Metadata only.** Tunisian Derja/French/mixed volunteers. **Local-only; eval-only; never trained/adapted/uploaded/shared; no paths/filenames recorded; no PII in logs/git.** `P0`. 
- **Consent form version + date; signed forms stored apart; retention; withdrawals count only (0); fictional scripted scenarios (volunteers don't describe own health `DEFAULT`); only local-weight models may hear it; hosted/API models public-only.** Size/form `TBD`. `[[Clinical Safety Compliance]]`. No real data. 

## FEAT-CAIML-A06 · Mandatory transcript confirmation + edit + text fallback
- **`NEEDS_CONFIRMATION`; patient must confirm/edit transcript before triage; low confidence→human; non-gated fallback; text fallback; synthetic `SYN` ASR eval; transcript confirm/edit handoff `[[Development]]` mobile.** `P0`. safety. No diagnosis. 

## FEAT-CAIML-A07 · ASR confidence + language output
- confidence + language; low→human; `P0`. not clinical certainty. 

## FEAT-CAIML-A08 · ASR model card + registered model
- `[[models]]` §4/§7; reproducible; nothing verified; `candidate`; `P1`. 

## Boundary
CAIML owns `asr` training/eval/calibration/card; `[[Development]]` mobile transcript-confirm + text fallback + `NEEDS_CONFIRMATION`; `[[Clinical Safety Compliance]]` consent + no-PII + `SAMU` + wording; `[[QA DevOps Docs]]`. **`L1` text-first drops Sprint 2 P0 + voice recorder `[[01-decisions]]` §9 (not core CAIML; `needs-human`).** No real patient data; no PII; no raw audio committed; no upload real data; `[[med]]` §9 Tunisian; not legal advice. `reviewed_by`. Nothing `verified`. 
