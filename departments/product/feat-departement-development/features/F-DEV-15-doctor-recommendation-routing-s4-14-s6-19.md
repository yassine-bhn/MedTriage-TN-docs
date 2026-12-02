---
tags: [feat-departement-development, feature, proposal]
---

# F-DEV-15 · Rules-based doctor recommendation & routing `S4-14` → `S6-19`

**Department:** [[Development]]. **Feature `feat-departement-development`.** `proposal` · **nothing verified.**

**Scope:** Integrate doctor/specialty recommendation behind `triage router` adapter (`[[01-decisions]] §5`, `[[med]] §10`): deterministic **rules-based routing first (`S4-14`)** with fallback to **General medicine**; clinician-reviewed red-flag rules override (`ADR-0004`); later transition to **learned triage router (`S6-19`)** only via Sprint-6 gated promotion (`ADR-0005`, safety non-regression on under-triage + red-flag recall); no diagnosis; `needs-human`.

**Labels:** `backend,ml-nlu,safety`. **Sprints:** S4,S6. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`.

**DoR/DoD** `[[01-decisions]] §9`, `[[QA DevOps Docs]]`. **Real clinical data is in scope. The real doctor confirms the report. Record the licence stated by the source.** **Scrums** `scrums/`.
