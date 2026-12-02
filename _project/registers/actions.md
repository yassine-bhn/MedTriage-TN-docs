# Actions: MedTriage-TN

| ID | Action | Owner `needs-human` | Due | Source | Status |
|----|--------|-------|-----|--------|--------|
| AC1 | Human decision: imaging target + `01-decisions` + ADR-0002 + NEG-05; replace TBD in `[[datasets]] §3`; frozen split; leakage log | `needs-human` | G0/S1 | R4 | open |
| AC2 | Resolve med.md↔registers conflict; `01-decisions` precedence; don't edit vision | `needs-human` | G0 | MOC | open |
| AC3 | Confirm Django vs Flask recorded (ADR-0001); reconstructed S4 Django | owner | now | EV6 | done (recorded) |
| AC4 | Clinician `needs-human` ~2h/sprint; sign red-flag + KB-01 + cards + wording; SAMU 190; `reviewed_by` | `needs-human` | S0/S3 | R12 | open |
| AC5 | Legal/INPDP `needs-human`; Tunisian 2004-63; no real patient; not legal advice | `needs-human` | before real data | R7 | open |
| AC6 | S0-11 licence + provenance sweep; `blocked` if unclear; gated Day 1; attribution §9 | QA steward | S0 | R5 | open |
| AC7 | First promotion owner `needs-human`; G3; ADR-0005; no regression under-triage+red-flag recall | `needs-human` | S6 | R11 | open |
| AC8 | Team size → capacity; apply scope levers L1–L5 explicitly; no silent scope | `needs-human` | planning | R10 | open |
| AC9 | HBase/Spark mandatory vs hybrid DB + warehouse `needs-human` Q2; `lite` | `needs-human` | S6 | R13 | open |
| AC10 | Connect tracker OR manual-export mode in `_project/tools.md`; never invent | `needs-human` | adopt | EV4 | open |
| AC11 | `reviewed_by` pending→clinician; `TBD`→replace; `DEFAULT`→veto; `blocked`→human | QA | ongoing | A4 | open |
| AC12 | Human veto of `DEFAULT` proposals + my scope interpretation + reconstructed sprints | `needs-human` | review | EV5 | open |
| AC-BD-1 | human verify reconstructed Sprint-6 + `01-decisions` precedence | `needs-human` | open | `PI-BD-1` |
| AC-BD-2 | resolve HBase/Spark vs `lite` + run `production` smoke on own cluster + versions + RAM | `needs-human` | open | `PI-BD-2/3` |
| AC-BD-3 | QA steward verify `DATASETS`/`MODELS` + `S0-11` licence + attribution | `[[QA DevOps Docs]]` `needs-human` | open | `PI-BD-4` |
| AC-BD-4 | first promotion owner + clinical sign-off + calibration + licence + `G3` | `[[Clinical Safety Compliance]]` `needs-human` | open | `PI-BD-5` |
