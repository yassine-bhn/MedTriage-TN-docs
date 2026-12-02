# Charter: MedTriage-TN

> Origin labels: `EV#` / `A#` / `(user, 2026-11-29)`. Source `[[med]]` + `[[MedTriage-TN MOC]]` + `[[01-decisions]]`. **nothing verified.** `not a medical device`. 

## Objective & success criteria
- **Objective** `(user, 2026-11-29)`: build **MedTriage-TN** study/demo prototype AI-assisted triage + imaging for Tunisian-Arabic speakers; doctor-in-loop; **never diagnosis**; no real patient data. 
- **Success = M4** `(med.md §7; source)` + `[[QA DevOps Docs]]` Sprint-7 exit + global DoD; **not verified**. **Sprint-7 exit criteria** integration + QA + docs + public release + demo `A#`. 
- **Safety success `(med.md §9; source)`**: no regression under-triage + red-flag recall; red-flag recall + under-triage measured with 95% CI; clinician sign-off `needs-human`. 

## Scope
### In
Triage voice/text (Derja/French/code-switch); transcript confirm; imaging + gatekeeper + Grad-CAM; deterministic red-flag; orchestrator + deterministic fusion; doctor review; Django API; React Native; data loop Kafka→Spark→HDFS/HBase→retrain→gated promotion; QA/CI/docs/release; `[[01-decisions]] §1`. 
### Out (explicit Won't)
Real patient data; clinical deployment; diagnosis; prescriptions/dosages; video consults; payments; EHR; multi-modal 3D; bone before G2; (imaging target `needs-human`); `[[01-decisions]] §1`. 

## Sponsor & decision authority `needs-human`
- **Sponsor `unknown`.** **Product owner** `unknown` `[[Product]]`. 
- **Go/no-go + CH# `needs-human`.** Clinical sign-off `[[Clinical Safety Compliance]]` `needs-human`. **First promotion owner `needs-human`.** Legal/INPDP `needs-human`. **G0/G2/G3 `needs-human`.** 
- QA `[[QA DevOps Docs]]`; register steward; global DoD. 

## Key dates & budget envelope
- **Cadence `DEFAULT` 1-week sprints S0–S7**; med.md per-sprint weeks 1/2/2/3/3/3/3/2 `(source)`; **team size `unknown`** → no committed dates; rough P0 durations `med.md §7` `(source; not committed)`. **No budget/headcount invented.** `A#`. 
- **No PII; no real patient data; nothing verified.** 

## Revisit when
Sponsor/objective changes; **imaging target decided (ADR-0002 `needs-human`)**; team size known; levers applied; scope change CH#; re-baseline. 

---
*`[[01-decisions]]` · `[[MedTriage-TN MOC]]`.*
