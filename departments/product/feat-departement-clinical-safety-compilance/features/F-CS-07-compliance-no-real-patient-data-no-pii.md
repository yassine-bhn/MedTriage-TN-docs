---
tags: [feat-departement-clinical-safety-compilance, feature]
---

# F-CS-07 · Real clinical data in the platform

**Department:** [[Clinical Safety Compliance]]. **Feature `feat-departement-clinical-safety-compilance`.** Follows `[[01-decisions]]` §7 and ADR-0006 (user, 2026-12-02).

**Scope:** Real patients, real doctor actions, real medicines, real clinical pictures, real X-rays, and real clinical speech are stored in the data platform and are valid training data. `.env` and API tokens stay out of git. `burned_in_id_check` (S1-15) remains a model slot. `SYN-01/02` are fixtures only.

**Labels:** `compliance,safety`. **Sprints:** all. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`.

**DoR/DoD** `[[01-decisions]]` §9, `[[QA DevOps Docs]]`. **Scrums** `scrums/`.
