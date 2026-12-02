---
tags: [feat-departement-clinical-safety-compilance, feature]
---

# F-CS-11 · Roles (decided)

**Department:** [[Clinical Safety Compliance]]. **Feature `feat-departement-clinical-safety-compilance`.** Decided in `[[01-decisions]]` §10 (user, 2026-12-02).

**Scope:** The real doctor signs red-flag rules, KB-01, wording, and SAMU 190 (~2h/sprint, S0-09) and co-owns the first promotion. **G0** slot names are frozen in §5. **G2** is real chest X-rays plus real clinical pictures. **G3** is the Sprint 6 promotion gate. Production is Kafka + Spark + HDFS + HBase; `lite` is local. Staffing is the existing department tracks plus that doctor. There is no open human gate.

**Labels:** `safety,compliance`. **Sprints:** all. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`.

**DoR/DoD** `[[01-decisions]]` §9, `[[QA DevOps Docs]]`. **Scrums** `scrums/`.
