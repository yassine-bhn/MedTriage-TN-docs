---
tags: [feat-departement-development, feature, proposal]
---

# F-DEV-13 · pytest-django + factory_boy + contract vs mock + `TransactionTestCase`

**Department:** [[Development]]. **Feature `feat-departement-development`.** `proposal` · **nothing verified.**

**Scope:** `manage.py check`; `makemigrations --check`; coverage; CI `[[QA DevOps Docs]]`. **TDD mandatory** (red→green→refactor; pytest-django + factory_boy + DRF test client + TransactionTestCase; contract tests vs frozen OpenAPI mock; coverage gate; safety non-regression under-triage + red-flag recall). Mobile counterpart TDD: Jest/Vitest + RN Testing Library (ADR-0007, `01-decisions §13`).

**Labels:** `backend,devops`. **Sprints:** S4. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`. 

**DoR/DoD** `[[01-decisions]] §9`, `[[QA DevOps Docs]]`. **Real clinical data is in scope. The real doctor confirms the report. Record the licence stated by the source.** **Scrums** `scrums/`. 
