---
tags: [feat-departement-clinical-safety-compilance, feature]
---

# F-CS-02 · Rules before models

**Department:** [[Clinical Safety Compliance]]. **Feature `feat-departement-clinical-safety-compilance`.** ADR-0004.

**Scope:** Deterministic YAML; **no ML on the red-flag path**; overrides every ML output. Clinical Safety owns the rule content (`departments/clinical-safety-compliance/production/red-flag-rules`). Clinical AI implements the loader and eval. Development runs the rules first. The real doctor signs `reviewed_by`. `KB-01` is that doctor's practice plus real medicine references. Tickets `S0-09`, `S3-07`, `S3-19`.

**Labels:** `safety,compliance`. **Sprints:** S0, S3. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`.

**DoR/DoD** `[[01-decisions]]` §9, `[[QA DevOps Docs]]`. **Scrums** `scrums/`.
