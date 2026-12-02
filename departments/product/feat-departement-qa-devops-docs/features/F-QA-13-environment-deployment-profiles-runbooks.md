---
tags: [feat-departement-qa-devops-docs, feature, proposal]
---

# F-QA-13 · Environment, deployment profiles & runbooks (`TBD`)

**Department:** [[QA DevOps Docs]]. **Feature `feat-departement-qa-devops-docs`.** `proposal` · **nothing verified.**

**Scope:** `.env.example` templates and secret-exclusion hygiene (`.env` never committed); `lite` vs `production` deployment profiles (`docker-compose` Kafka/ZK/HDFS/HBase/Spark ~12–16 GB RAM envelope, `configs/lite`, `configs/production`); backend/mobile runtime scaffolding (`departments/development/{deploy,infra,monitoring,backups,runbooks,secrets}`); healthchecks, smoke runs, hosting/monitoring/budget `TBD`; rollback/DR notes (`needs-human`, no production deployment in v1).

**Labels:** `devops,docs`. **Sprints:** S0,S4,S6,S7. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`.

**DoR/DoD** `[[01-decisions]] §9`, `[[QA DevOps Docs]]`. **Real clinical data is in scope. The real doctor confirms the report. Record the licence stated by the source.** **Scrums** `scrums/`.
