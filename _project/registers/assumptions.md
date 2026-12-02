# Assumptions: MedTriage-TN

| ID | Statement | Basis | Range (low–high) | Used by | Status |
|----|-----------|-------|------------------|---------|--------|
| A1 | Sprint length 1 week; per-sprint weeks as med.md | med.md §6; DEFAULT | n/a | schedule | open |
| A2 | Capacity ~8–10 SP/person/wk; team size unknown | med.md §8 | unknown | estimates | open |
| A3 | 1 SP ≈ 1.5–2h | med.md §8 | 1.5–2h | estimates | open |
| A4 | Reconstructed sprint tickets are complete | NO — original sprint files missing; subset; not verified | n/a | sprints | open→never claim complete |
| A5 | Imaging target chosen | NO — blocked needs-human ADR-0002 | n/a | S1 | open→blocked |
| A6 | Model licences/gating verified | NO — S0-11; blocked if unclear | n/a | models | open→blocked |
| A7 | Clinician ~2h/sprint + sign-off + SAMU available | med.md §11 Q4; needs-human | n/a | safety | open→needs-human |
| A8 | Legal/INPDP confirmed | needs-human; not legal advice | n/a | compliance | open→needs-human |
| A9 | Hybrid methodology | DEFAULT; not confirmed | n/a | methodology | open |
| A10 | No real patient data; no PII; no secrets | non-negotiable | n/a | all | validated (policy) |
| A11 | Django 5.x not Flask | user correction EV6 | n/a | S4 | validated (user,2026-11-29) |
| A12 | Sprint-1 name `sprint-1-xray-model.md` but target unresolved | med.md name vs registers conflict | n/a | S1 | open→blocked |
| A-BD-1 | 1-week sprints; team size unknown; capacity=assumption; no invented velocity | `01-decisions §9`, med.md; (user,2026-11-29) | — | scrums | open |
| A-BD-2 | Scope lever **L4** thin slice min + `lite`; `production` available; **HBase/Spark mandatory vs lite `needs-human`** | `med.md`; Big Data | — | Big Data | open |
| A-BD-3 | Original sprint files + S6 tickets missing; **reconstructed**; `01-decisions §12`; not verified | `01-decisions`; med.md | — | scrums | open |
| A-BD-4 | Synthetic-only `SYN-01/02`; no real patient data; no PII; pseudonymous | `01-decisions §7`; `ADR-0006` | — | Big Data | open |
| A-BD-5 | `lite` reference baseline retrainer is synthetic, NOT clinical, NOT `[[Clinical AI - ML]]`; not promoted; `needs-human` | scope honesty | — | retraining | open |
| A-BD-6 | `01-decisions` wins; `vision/` unchanged; `DATASETS`/`MODELS` canonical `vision/` + QA steward; not duplicated | `01-decisions §12` | — | governance | open |
