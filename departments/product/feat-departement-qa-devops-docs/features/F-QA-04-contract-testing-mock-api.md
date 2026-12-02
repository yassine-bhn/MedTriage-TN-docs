---
tags: [feat-departement-qa-devops-docs, feature, proposal]
---

# F-QA-04 · Contract testing + mock API

**Department:** [[QA DevOps Docs]]. **Feature `feat-departement-qa-devops-docs`.** `proposal` · **nothing verified.**

**Scope:** OpenAPI frozen contract + mock server (`S0-06` prerequisite before S5 mobile); consumer/provider contract tests for both Django backend (`ADR-0008` CQRS command/query DTOs) and React Native mobile (`ADR-0007` FSD); `S0-04`; `S0-05` frozen event contract v1 (`schema_version="1.0"`, `FUSION_RESULT`, `DOCTOR_VALIDATED`, `assert_no_pii`, pseudonymous IDs, no silent drop + DLQ / `data/rejected/`).

**Labels:** `devops,backend`. **Sprints:** S0. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`. 

**DoR/DoD** `[[01-decisions]] §9`, `[[QA DevOps Docs]]`. **Real clinical data is in scope. The real doctor confirms the report. Record the licence stated by the source.** **Scrums** `scrums/`. 
