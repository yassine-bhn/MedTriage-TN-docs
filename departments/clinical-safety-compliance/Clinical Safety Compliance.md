---
tags:
  - department/clinical-safety-compliance
  - proposal
  - safety
  - compliance
---

# Clinical Safety & Compliance Department

The **real treating doctor** owns clinical sign-off. Parent `[[MedTriage-TN MOC]]`. Source `[[01-decisions]]` §8 + `[[med]]` §4. Related `[[Clinical AI - ML]]`, `[[Big Data]]`, `[[Development]]`, `[[QA DevOps Docs]]`, `[[Product]]`.

## Clinical safety

- Real doctor, real patients, real clinical data. Video consults, payments, and EHR stay out of v1.
- The patient sees **"possible causes to discuss with a doctor" / "findings for the doctor to review"**, plus urgency. The doctor confirms the report, including medicine output from the `medicines` slot. `[[Clinical AI - ML]]`.
- **Rules before models.** Red-flag **deterministic YAML**, signed by the real doctor, **no ML**, **override every ML output**. **SAMU 190** (police 197, civil protection 198). `EMERGENCY`. Real chest X-rays are accepted input (`NEG-05`, ADR-0002).
- **Headline safety:** **under-triage rate** + **red-flag recall**; no regression on promotion; low confidence goes to the doctor. `[[Big Data]]`.
- The doctor reviews `KB-01` (their practice plus real medicine references), model cards, and wording, then validates in `[[Development]]`.

## Doctor engagement (S0-09)

- About **2 h/sprint**. Confirms SAMU 190. Signs the red-flag rules. `reviewed_by` is that signature. First promotion owner, with Clinical AI (ADR-0005).

## Data

- Real patient cases, real medicines, real pictures, real X-rays, and real voice from the clinic are in scope and live in the data platform.
- `.env` and API tokens stay out of git.
- Licence on each dataset card is the licence stated by the source (S0-11). `[[QA DevOps Docs]]`.

## Roles

The real doctor signs clinical content and co-owns the first promotion. `[[Product]]`. 

## Boundary

Owns safety/compliance + clinical validity; doesn't pick model training details `[[Clinical AI - ML]]`; doesn't build `[[Development]]`; doesn't own pipeline `[[Big Data]]`. 

## Decided

Doctor cadence, SAMU 190, wording, `reviewed_by`, `NEG-05`, imaging, and ADR-0004/0005 are in `[[01-decisions]]` §4 and §8. `[[MedTriage-TN MOC]]`.
