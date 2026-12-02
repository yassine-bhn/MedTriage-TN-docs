---
tags: [feat-departement-clinical-safety-compilance, feature]
---

# F-CS-12 · Gated promotion sign-off

**Department:** [[Clinical Safety Compliance]]. **Feature `feat-departement-clinical-safety-compilance`.** ADR-0005.

**Scope:** Promotion only at the Sprint 6 gate. No regression on under-triage rate or red-flag recall. The first promotion owner is the treating doctor with Clinical AI. G3 needs at least one promoted model and one rejected model in the `[[models]]` §5 log. `reviewed_by` is the doctor's signature.

**Labels:** `safety`. **Sprints:** S6. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`.

**DoR/DoD** `[[01-decisions]]` §9, `[[QA DevOps Docs]]`. **Scrums** `scrums/`.
