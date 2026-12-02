# Team context — MedTriage-TN
updated: 2026-11-29

## Team
`_project/context/team.md` (project-manager). **Roster `unknown`; no named people; no invented capacity.** Owner TBD; team pulls. 
**Roles `[[01-decisions]] §10`.** **Product Owner `needs-human`. Scrum Master = AI SM-of-record + human handoff; no soft power claimed; never claim talked/observed/aligned.** Clinician `needs-human`. 

## Cadence `DEFAULT`
**1-week sprints S0–S7;** async daily pulse; review+retro; retro PI audit. (med.md per-sprint weeks `(source)`.) `unknown` times `needs-human`. 

## Definition of Done (global `[[QA DevOps Docs]]`, `[[01-decisions]] §9`, `[[med]] §8`)
- acceptance + demo; tests + green + **≥1 review**; **CI green; contract tests; mock; `manage.py check`; `makemigrations --check`**; docs `docs/ README ADR OpenAPI` **Word current**; **no secrets/PII/raw audio/patient images**; **no real patient data**; **ML metrics+95%CI + config+seed+command + model/dataset card + free-GPU + ONNX + reproducible**; **safety non-regression under-triage + red-flag recall**; **no diagnosis wording**; `reviewed_by`. 
- **not a medical device; no clinical/legal invention; `needs-human`.** 

## Definition of Ready
clear; testable; deps resolved/mocked; **≤8 SP else split**; **data/licence known else `blocked`**; `[[01-decisions]]`. 

## Working agreements
| Date | Agreement | Origin |
|------|-----------|--------|
| 2026-11-29 | `01-decisions` wins; `vision` unchanged; no PII/secrets; no real patient data; nothing `verified`; `DEFAULT` veto; `TBD/blocked/needs-human`; **no silent scope (SC#/CH#)**; **retro PI audit first**; `draft not sent` | `[[01-decisions]]` + this session |
| 2026-11-29 | **Django not Flask** | `(user,2026-11-29)` |
| 2026-11-29 | **No invented velocity/metrics; `unknown`; provenance `EV#/A#/(user,date)`** | scrum-master + project-manager non-negotiables |

**Architecture:** backend **CQRS** (ADR-0008; `01-decisions §14`); mobile **FSD** (ADR-0007; `§13`); **TDD tests mandatory** (red→green→refactor; pytest-django; Jest/Vitest + RNTL; contract vs OpenAPI mock; coverage; safety non-regression).
