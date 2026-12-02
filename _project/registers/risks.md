# Risk register: MedTriage-TN

> P/I 1–5; ROAM (Resolve/Own/Accept/Mitigate). Owner `needs-human`; no named people invented. Evidence-labelled. **not clinical/legal advice.** 

| ID | Risk | P | I | Score | ROAM | Owner | Trigger / next review | Status |
|----|------|---|---|-------|------|-------|-----------------------|--------|
| R1 | **Medical safety / under-triage**; red-flag miss | 3 | 5 | 15 | Mitigate | clinical+ML `needs-human` | any safety regression | open `safety` |
| R2 | **Tunisian ASR quality** risk #1 | 4 | 4 | 16 | Mitigate | `[[Clinical AI - ML]]` | bake-off WER/recall | open |
| R3 | **No ready Tunisian symptom→specialty dataset** risk #2 | 4 | 4 | 16 | Mitigate | `[[Clinical AI - ML]]` | S3 build TunSymptoms | open |
| R4 | **Imaging target conflict** chest vs MRI + licence | 4 | 5 | 20 | Resolve `needs-human` | `needs-human` ADR-0002 | G0/S1 | open `blocked` |
| R5 | **Model licence / gated / provenance** unverified (RAD-DINO conflict; Cohere; etc.) | 4 | 4 | 16 | Resolve `needs-human` | QA S0-11 | before fetch | open `blocked` |
| R6 | **No real patient data / PII / secret leakage** | 2 | 5 | 10 | Mitigate | QA+compliance | any finding | open `safety` |
| R7 | **Tunisian data protection** 2004-63; INPDP; cross-border; not legal advice | 3 | 5 | 15 | Resolve `needs-human` | `needs-human` legal | before real data | open |
| R8 | **Hadoop/HBase/Spark** ~12–16GB; version-compat; `lite`; mandatory `unknown` | 3 | 3 | 9 | Mitigate `needs-human` | `[[Big Data]]` | provisioning | open |
| R9 | **Phone-photo X-ray / source shift** | 3 | 3 | 9 | Mitigate | `[[Clinical AI - ML]]` | gatekeeper tests | open |
| R10 | **Scope vs capacity; team size unknown; no levers applied silently** | 4 | 3 | 12 | Mitigate `needs-human` | `[[Product]]` | planning | open |
| R11 | **Promotion safety regression** under-triage/red-flag recall | 2 | 5 | 10 | Mitigate | S6 gate `needs-human` | promotion attempt | open `safety` |
| R12 | **No clinical/legal sign-off**; not medical device; `reviewed_by` pending | 3 | 5 | 15 | Resolve `needs-human` | `[[Clinical Safety Compliance]]` | release | open `needs-human` |
| R13 | **HBase/Spark mandatory vs hybrid DB + warehouse** `unknown` Q2 | 3 | 3 | 9 | Resolve `needs-human` | `needs-human` | S6 | open |
| R14 | **Reconstructed sprints incomplete/not verified**; missing originals; `TBD` | 4 | 3 | 12 | Mitigate | QA+product | using plan | open |
| R-BD-1 | original Sprint-6 + `01-decisions` verified? reconstructed not source-known | `01-decisions §12` | `needs-human` verify | open | `A-BD-3` |
| R-BD-2 | HBase/Spark mandatory vs `lite`; ~12-16GB; versions | `med.md` risk | `lite` + `production`; `needs-human` | open | `A-BD-2` |
| R-BD-3 | `ADR-0002` imaging `blocked`; not Big Data | `01-decisions §4` | `needs-human` | blocked | — |
| R-BD-4 | no real patient data / PII / secrets; Tunisian INPDP; not legal advice | `ADR-0006` | screening `metriage_data.privacy`; `needs-human` | open | — |
| R-BD-5 | promotion safety regression / `G3` / first-owner / clinical | `ADR-0005` | gate `evaluate_gate`; `needs-human` | open | `PI-BD-5` |
| R-BD-6 | licence unclear `S0-11` `TBD` | `datasets`/`models` | `blocked`+`needs-human`; no invented licences | open | `PI-BD-4` |
