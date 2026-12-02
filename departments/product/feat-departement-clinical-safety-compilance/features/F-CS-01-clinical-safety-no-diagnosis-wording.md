---
tags: [feat-departement-clinical-safety-compilance, feature]
---

# F-CS-01 · Clinical wording

**Department:** [[Clinical Safety Compliance]]. **Feature `feat-departement-clinical-safety-compilance`.** `[[01-decisions]]` §1 and ADR-0004.

**Scope:** Real doctor, real patients, real clinical data. Video, payments, and EHR stay out of v1. The doctor confirms the report (`DOCTOR_REVIEW→VALIDATED`), including medicine output. Patient wording is **"possible causes to discuss with a doctor" / "findings for the doctor to review"**, plus urgency. `EMERGENCY` short-circuits to SAMU 190. Partial results stay valid. Low confidence goes to the doctor.

**Labels:** `safety`. **Sprints:** all. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`.

**DoR/DoD** `[[01-decisions]]` §9, `[[QA DevOps Docs]]`. **Scrums** `scrums/`.
