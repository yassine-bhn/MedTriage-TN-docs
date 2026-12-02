---
tags: [department/product, feat-departement-big-data, tickets, S6]
---

# Sprint-6 tickets (reconstructed; see `../scrums/sprint-6-data-platform-retraining.md`)

Format `### S6-XX · Title`, `P0/P1/P2`, `N SP`, labels, **Depends on**, **Why/context**, **Scope**, **Done when** (testable), **Out of scope**. DoR/DoD in `README.md`. Nothing verified; `reconstructed`. Source P0/P1/P2 = 57/16/10 `med.md`. 

### S6-01 · Kafka + frozen event schema + reliable pseudonymous no-PII stream + SYN-02
`P0` · `5 SP` · `data-platform` `safety` · **Depends on:** S4-DATA-01, S0-DATA-02
**Scope:** topics; schema_version; event_id; `FUSION_RESULT`+`DOCTOR_VALIDATED`; no PII; `SYN-02`. **Done when** schema validated; no PII test; reliable; `SYN-02` replay. **Out:** PII; real patient data.

### S6-02 · Event validation + rejected + DLQ + idempotent dedup + replay-safe
`P0` · `3 SP` · `data-platform` · **Depends on:** S6-01
**Done when** invalid→rejected; event_id dedup; no silent drop; replay test. 

### S6-03 · Spark Structured Streaming → HDFS Parquet + HBase sink (L4 1 job; lite local)
`P0` · `8 SP` · `data-platform` · **Depends on:** S6-01, S6-02
**Done when** streaming job writes landing+warehouse+HBase; checkpoint; idempotent; `lite`+`production`; no PII; test. 

### S6-04 · HDFS Parquet warehouse + landing + partitioning (lite local)
`P0` · `5 SP` · `data-platform` · **Depends on:** S6-03

### S6-05 · HBase `predictions` (+`feedback`) DDL + rowkey + families; no PII; lite local-store
`P0` · `5 SP` · `data-platform` · **Depends on:** S6-03

### S6-06 · 3+ queries over warehouse + HBase (L4); saved `.sql`
`P0` · `3 SP` · `data-platform` `docs` · **Depends on:** S6-04, S6-05

### S6-09 · Spark batch `VALIDATED` + labels + corrections → retraining dataset; reproducible (S6-09)
`P0` · `8 SP` · `data-platform` `safety` · **Depends on:** S6-04, S6-05, `VALIDATED`
**Done when** dataset reproducible; manifest; tested; `lite`. 

### S6-10 / S6-14 · data cleaning + schema validation + rejected + PII strip
`P0` · `3 SP` + `3 SP` · `data-platform` · **Depends on:** S6-09

### S6-11 · leakage + de-dup log before any metric; frozen split; source-confound; test-not-used-for-selection
`P0` · `5 SP` · `data-platform` `safety` · **Depends on:** S6-09 · (`[[datasets]] §6`, `ADR-0002`)
**Done when** checks emitted; one row/check; no metric before log; test. 

### S6-12 · frozen patient/source/cluster splits; never random image-level on near-dups; snapshot
`P0` · `3 SP` · `data-platform` `safety` · **Depends on:** S6-11

### S6-13 · retraining manifest: data version + config + seed + command + env
`P0` · `2 SP` · `data-platform` · **Depends on:** S6-12

### S6-RETRAIN · retraining job; metrics+95%CI; calibration; under-triage+red-flag recall; reproducible
`P0` · `8 SP` · `data-platform` `safety` · **Depends on:** S6-13 · model `[[Clinical AI - ML]]`
**Done when** metrics+CI; calibration; safety; reproducible; fits resources; not verified; `needs-human`. 

### S6-15 · gated promotion ADR-0005
`P0` · `5 SP` · `data-platform` `safety` `compliance` · **Depends on:** S6-RETRAIN · `ADR-0005`
**Done when** no regression under-triage+red-flag recall; safety non-regression; metrics+CI; calibration; reproducible; CI+review; no PII; licence; **first promotion owner `needs-human`**; clinical `needs-human`; not promoted without evidence. 

### S6-16 · promotion log + registry `model_versions` + HF Hub + champion/candidate + rejected kept
`P0` · `3 SP` · `data-platform` `docs` · **Depends on:** S6-15

### S6-G3 · one complete retraining cycle incl. gate; G3 ≥1 promoted + ≥1 rejected; M3; `needs-human`
`P0` · `5 SP` · `data-platform` `safety` · **Depends on:** S6-15, S6-16

### S6-19 · learned triage router handoff (downstream ML; not built here)
`P1` · `3 SP` · `data-platform` `ml-nlu` `safety` · **Depends on:** S6-G3

### S6-17 · dataset cards + register + S0-11 + status + no real patient data + QA steward
`P1` · `3 SP` · `docs` `compliance` · **Depends on:** SYN-02

### S6-18 · lite + production + ~12–16GB + versions + docker-compose + no secrets
`P1` · `5 SP` · `devops` · **Depends on:** —

### S6-QA · tests + CI + no-PII + no-secrets + contract + streaming + batch + leakage + split + gate + reproducible + DoD
`P0` · `5 SP` · `devops` `safety` · **Depends on:** —

### S6-DOC · runbooks + boundary + open TBD + nothing verified + safety wording + no diagnosis + needs-human + INPDP not legal advice
`P1` · `3 SP` · `docs` · **Depends on:** —

### SYN-02 · synthetic event stream + seed + schema + dataset card `candidate`; `TBD→fill`
`P0` · `5 SP` · `data-platform` `safety` · **Depends on:** S0-DATA-06

### SYN-01 · synthetic triage conversations/cases + seed + schema + dataset card `candidate`
`P0` · `5 SP` · `data-platform` `safety` · shared `[[Clinical AI - ML]]` · **Depends on:** —
