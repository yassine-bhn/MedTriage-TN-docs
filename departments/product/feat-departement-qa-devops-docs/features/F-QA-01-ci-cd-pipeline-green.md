---
tags: [feat-departement-qa-devops-docs, feature, proposal]
---

# F-QA-01 · CI/CD pipeline green

**Department:** [[QA DevOps Docs]]. **Feature `feat-departement-qa-devops-docs`.** `proposal` · **nothing verified.**

**Scope:** CI across backend, mobile, and data-platform; lint+tests; no-secret scan; no-PII check; contract tests vs frozen OpenAPI mock; `manage.py check`; `makemigrations --check`; migrations; backend TDD (`pytest-django` + `factory_boy` + `TransactionTestCase` + CQRS command/query tests, `ADR-0008`); mobile TDD & FSD (`Jest/Vitest` + React Native Testing Library + `steiger` FSD lint + `tsc --noEmit`, `ADR-0007`); Big Data `metriage_data` `pytest` (`lite` E2E); coverage gate; no skipped tests without reason; safety non-regression (`under-triage` + `red-flag recall`); **CI green; ≥1 review**; Django not Flask. CI details `TBD`.

**Labels:** `devops`. **Sprints:** S0,S7. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`. 

**DoR/DoD** `[[01-decisions]] §9`, `[[QA DevOps Docs]]`. **Real clinical data is in scope. The real doctor confirms the report. Record the licence stated by the source.** **Scrums** `scrums/`. 
