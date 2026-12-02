---
tags:
  - department/qa-devops-docs
  - proposal
---

# QA, DevOps & Documentation Department

**Mission:** quality, reproducibility, release, docs; **register steward**; global DoD; CI. Parent `[[MedTriage-TN MOC]]`. Source `[[med]]` §8/§9 + `[[datasets]]` + `[[models]]`. Related `[[Clinical AI - ML]]`, `[[Big Data]]`, `[[Development]]`, `[[Clinical Safety Compliance]]`, `[[Product]]`. *Proposal; nothing verified.*

## Steward

`DATASETS.md` + `MODELS.md` **steward QA/DevOps/docs keeps format**; row owners; record the licence stated by the source; `S0-11`. `[[Big Data]]`. Real clinical rows are valid register rows. 

## CI/CD + security hygiene

- CI green; ≥1 review; contract tests; mock API; `manage.py check`; migrations check; **Django** (not Flask) `[[Development]]`; pytest-django. 
- **`.env` and API tokens** stay out of git. Real patient cases, pictures, X-rays, medicines, and audio live in the data platform. 
- **Definition of Ready**: clear, testable, deps resolved/mocked, ≤8 SP, **data/licence known**. 
- **Definition of Done (global)**: acceptance + demo; tests + green + review; docs `docs/ README ADR OpenAPI` "Word deliverable stays current"; `.env` out of git; **ML**: metrics+CI + config+seed+command + model/dataset card; safety non-regression `[[Clinical AI - ML]]`. CI file: `.github/workflows/ci-development.yml`. 
- Tickets `S{sprint}-{nn}` `feat/S…` `S…:`; labels `ml-vision ml-asr ml-nlu backend mobile data-platform devops docs safety compliance spike blocked`; 1 SP≈1.5–2h; ~8–10/person/wk; >8 split. `[[Product]]`. 

## Sprint 7 + release

Integration; QA; docs; **public release**; **demo**; GitHub; **HF model**; **Word file dataset+subject**; attribution reuse (model cards/app About/Word `DATASETS`§9); `reviewed_by`; safety/compliance `[[Clinical Safety Compliance]]`; `S0-11`. 

## Decided

CI is `.github/workflows/ci-development.yml` (backend check, migrations check, pytest-django; mobile Jest, `tsc --noEmit`, steiger). ADRs and scope are in `[[01-decisions]]`. `[[MedTriage-TN MOC]]`.
