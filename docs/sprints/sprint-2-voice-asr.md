# Sprint 2 — Tunisian voice → text (ASR)

`reconstructed` · `proposal` · **nothing verified** · source `med.md` §6 + §4.1 + §5 + `[[models]] §3.2` + `[[datasets]] §4` + `[[Clinical AI - ML]]` + `[[01-decisions]] §6`. 
**2-week**. **ML track**. Scope lever **L1** drops Sprint-2 P0 voice (recorded; not applied). 
Source totals `med.md` §6: **P0=34 · P1=19 · P2=5**; reconstructed subset, not complete; original `sprint-2-voice-asr.md` missing. 
**Estimation** 1 SP≈1.5–2h; >8 split; `blocked` if licence unknown. **DoR/DoD** `[[01-decisions]] §9`. 

**Goal:** Tunisian voice → text with language + confidence; mandatory transcript confirmation; text fallback; reproducible; no real patient data; no upload volunteer.

## Tickets (reconstructed; `S2-nn`)

### S2-01 · `asr` slot + adapter (name TBD until G0; registered before adapter)
`P0` · `2 SP` · `ml-asr` `backend`. 

### S2-02 · Public Tunisian corpora audit (licence; `[[datasets]] §4.1`; `blocked` if unclear)
`P0` · `3 SP` · `ml-asr` `compliance` `docs`. TunSwitch, TARIC, LinTO-TN, TUNIFRA, TEDxTN, `FARUKxAUTO/tunisian-asr-cleaned`, Tunisian Derja corpus (CC-BY-SA-4.0 not medical), AHD/ArSyra (check licence+ToS), `TunSymptoms`. Audit (a–g). `ASR-01` `TBD`. S0-11. Gated Day 1. 

### S2-03 · Own Tunisian test set (`ASR-LOCAL-01` volunteer; local-only; eval-only; consent)
`P0` · `3 SP` · `ml-asr` `safety` `compliance`. No upload; never train; no paths/filenames; consent form+date; signed separate; retention; withdrawals; fictional; only local-weight models; `[[Clinical Safety Compliance]]`. 

### S2-04 · Data cleaning + normalization (Derja/French code-switch; no standard spelling)
`P0` · `3 SP` · `ml-asr`. **S2-04** preserved. Normalization later S3; here audio/data cleaning. 

### S2-05 · ASR bake-off on own Tunisian test set
`P0` · `3 SP` · `ml-asr` `spike`. Smallest model meeting **symptom-term-recall** target; report; `[[models]] §6`. 

### S2-06 · Candidate evaluation (Qwen3-ASR-0.6B/1.7B; Whisper; community Tunisian; Cohere Transcribe Arabic; Gemma 4; non-gated fallback)
`P0` · `3 SP` · `ml-asr` `compliance`. Licences re-checked; **Cohere gated request Day 1**; Moroccan-Darija comparison only; `blocked` if unclear. `[[01-decisions]] §6`. 

### S2-07 · LoRA/QLoRA adaptation; if not beat best off-the-shelf on local test → record + ship better
`P0` · `5 SP` · `ml-asr`. Fits one free-GPU; **no volunteer upload**; public/synthetic adaptation only; `[[models]] §3.2`. **S2-07** preserved. 

### S2-08 · WER + symptom-term-recall + language detection + confidence calibration + 95% CI
`P0` · `3 SP` · `ml-asr` `safety`. 

### S2-09 · Mandatory transcript confirmation + edit UX contract (`NEEDS_CONFIRMATION`→`TRIAGE_RUNNING`)
`P0` · `2 SP` · `ml-asr` `mobile` `safety`. Low confidence→human; `[[Clinical Safety Compliance]]`. 

### S2-10 · Text fallback + partial results
`P0` · `1 SP` · `ml-asr` `mobile` `safety`. 

### S2-11 · `NEEDS_CONFIRMATION` state wiring (contract)
`P0` · `1 SP` · `backend`. `CREATED→INPUT_READY→ASR_RUNNING→NEEDS_CONFIRMATION→TRIAGE_RUNNING`. 

### S2-12 · No-PII / no raw audio in logs/git; pseudonymous; volunteer local-only
`P0` · `1 SP` · `safety` `compliance`. 

### S2-13 · Reproducibility + model card + registered model + steward QA
`P0` · `2 SP` · `ml-asr` `docs`. `[[models]] §4`. 

### S2-14 · Synthetic ASR eval `SYN` + no real patient
`P1` · `2 SP` · `ml-asr`. 

### S2-15 · Synthetic symptom-scenario scripts for volunteers (fictional; `DEFAULT`; `[[datasets]] §4.2`)
`P1` · `1 SP` · `ml-asr`. 

### S2-16 · Tunisian ASR risk mitigations + report + `risk 6`
`P1` · `1 SP` · `docs` `safety`. 

### S2-P2 · optional stretches (recorded, not committed)
`P2` · `ml-asr` · e.g. Gemma unified ASR+extract; community Q4 GGUF; extra community fine-tunes. **not verified.** 

## Reconstruction notes
Original sprint-2 missing; **P0=34/P1=19/P2=5 source; subset; not verified.** Known **S2-04, S2-07** preserved; **L1** recorded. Tunisian ASR risk #1; nothing invented; `blocked` if licence; no real patient; volunteer local-only. 

---
*`[[models]] §3.2` · `[[datasets]] §4` · `[[Clinical AI - ML]]`.*
