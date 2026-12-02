---
tags: [feat-departement-development, feature, proposal]
---

# F-DEV-07 · OpenAPI frozen contract + mock + contract tests

**Department:** [[Development]]. **Feature `feat-departement-development`.** `proposal` · **nothing verified.**

**Scope:** Frozen OpenAPI contract (`M0`, `S0-04`, `drf-spectacular` optional) + mock server (`S0-06`, prerequisite before S5 mobile starts) as source-of-truth; `schema_version`; all 13 persisted states; no hard-coded model; **TDD contract tests** against mock for both Django backend (`ADR-0008` CQRS DTOs) and React Native mobile (`ADR-0007`); aligned with frozen event contract (`S0-05`).

**Labels:** `backend,devops`. **Sprints:** S0,S4. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`. 

**DoR/DoD** `[[01-decisions]] §9`, `[[QA DevOps Docs]]`. **Real clinical data is in scope. The real doctor confirms the report. Record the licence stated by the source.** **Scrums** `scrums/`. 
