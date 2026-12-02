---
tags:
  - department/product
  - feat-departement-clinical-safety-compilance
  - proposal
---

# Clinical Safety & Compliance Department (human/cross-cutting; not legal advice) — `feat-departement-clinical-safety-compilance`

**Feature = `feat-departement-clinical-safety-compilance`.** clinician sign-off; wording; safety; Tunisian law; `needs-human`; not a build lane; **not legal advice; nothing verified.** `[[MedTriage-TN MOC]]`. source `[[med]]`,`[[models]]`,`[[datasets]]`. (existing dir typo `compilance`; not renamed.)

**Source-of-truth:** `[[01-decisions]]` wins → `[[datasets]]`/`[[models]]` → `[[med]]`; `[[MedTriage-TN MOC]]`; `[[00-project-overview]]`. `vision/` **unchanged**. **nothing verified; `TBD`→replace; `DEFAULT` veto; `needs-human`; `blocked`.** No real patient data; no PII; no secrets; not a medical device; no diagnosis. `[[QA DevOps Docs]]` QA handoff. `[[Product]]`.

## Structure
`features/` · `scrums/` (sprints S0–S7 + per-feature scrums; see `docs/sprints/`, `_project/scrum-master/sprints/`) · `tickets/` · `release/` · `retrospectives/` · `versions/`.

## Conventions
`S{sprint}-{nn}`; branch `feat/S…`; commit `S…: …`; labels; **P0/P1/P2**; **1 SP≈1.5–2h**; ~8–10 SP/person/wk; **>8 split**; **DoR + global DoD** `[[01-decisions]] §9`. `nothing verified`.
