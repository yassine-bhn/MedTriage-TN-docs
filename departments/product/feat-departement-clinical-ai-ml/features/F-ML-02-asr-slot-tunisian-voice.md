---
tags: [feat-departement-clinical-ai-ml, feature, proposal]
---

# F-ML-02 · `asr` slot — Tunisian voice

**Department:** [[Clinical AI - ML]]. **Feature `feat-departement-clinical-ai-ml`.** `proposal` · **nothing verified.**

**Scope:** `asr` slot (`TBD` until G0); Derja/French/code-switch; language + calibrated confidence; **bake-off on own Tunisian test set**; smallest model meeting **symptom-term-recall**; candidates (`Qwen3-ASR-0.6B/1.7B`, `Whisper` + community Tunisian / NADI-2026, `Cohere Transcribe Arabic` gated Day 1, `Gemma 4 E2B/E4B` 30s clip; Moroccan-Darija comparison-only); LoRA/QLoRA adaptation (fits free-GPU; if adaptation doesn't beat best off-the-shelf on local test → record + ship better); corpora licence audit `ASR-01` (`TunSwitch`, `TARIC`, `LinTO-TN`, `TUNIFRA`, `TEDxTN`, `FARUKxAUTO/tunisian-asr-cleaned`, `Tunisian Derja` CC-BY-SA-4.0 not medical, `AHD`/`ArSyra`); **`ASR-LOCAL-01` volunteer test set** (local-only, eval-only, never trained/uploaded, only local-weight models may hear it, no paths/filenames); mandatory transcript confirmation/edit `NEEDS_CONFIRMATION`; text fallback; synthetic `SYN` ASR eval; non-gated fallback; `blocked` if licence unclear. S2.

**Labels:** `ml-asr`. **Sprints:** S2. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`. 

**DoR/DoD** `[[01-decisions]] §9`, `[[QA DevOps Docs]]`. **Real clinical data is in scope. The real doctor confirms the report. Record the licence stated by the source.** **Scrums** `scrums/`. 
