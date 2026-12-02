# Glossary: MedTriage-TN

- **MedTriage-TN** working title. **Patient / Doctor / Admin-ML.** **not a medical device; never diagnosis; doctor always in loop.** **"possible causes to discuss with a doctor" / "findings for the doctor to review"; SAMU 190** (197/198). 
- **Derja** Tunisian Arabic; **French; code-switch; Arabizi.** 
- **Slots:** `imaging` (fixed); `asr`; gatekeeper; identifier check; symptom extractor; triage router; bone stretch; **fusion deterministic no card**; red-flag not ML. 
- **States:** `CREATED INPUT_READY ASR_RUNNING NEEDS_CONFIRMATION TRIAGE_RUNNING IMAGING_RUNNING NEEDS_REUPLOAD EMERGENCY REPORT_PENDING REPORT_READY DOCTOR_REVIEW VALIDATED FAILED`; `DOCTOR_REVIEW→VALIDATED`; `EMERGENCY→SAMU 190`. 
- **Rules before models;** red-flag deterministic YAML clinician; `reviewed_by`. **Under-triage; red-flag recall; calibration; 95% CI.** 
- **Promotion only Sprint 6; ADR-0005; G3; first owner.** **G0/G2/G3.** **ADR.** **Word deliverable.** **`DATASETS`/`MODELS`.** **`01-decisions` wins.** **`DEFAULT` veto.** **`TBD/blocked/needs-human/proposal/verified`.** 
- **`S{sprint}-{nn}`; `feat/…`; `S…`.** **P0/P1/P2.** **DoR/DoD.** **SC#, PI#, IM#, R#, CH#, AC#, A#, L#, EV#.** **1 SP≈1.5–2h.** **M0–M4.** **S0–S7.** **L1–L5.** **`lite`.** **SYN-01/02.** **NEG-01…05.** **IMG/BONE/ASR-LOCAL-01/KB-01.** 
- **Departments `[[…]]`.** **No PII; no real patient data; DICOM de-id; pseudonymous; no secrets.** **Tunisian Organic Law 2004-63; INPDP.**
