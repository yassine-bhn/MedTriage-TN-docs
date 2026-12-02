---
tags: [department/product, feat-departement-big-data, sprint, S6, safety, data-platform]
---

> **Global reconstruction**; canonical Big Data detail: `departments/product/feat-departement-big-data/scrums/`. `[[01-decisions]]` wins; reconstructed-proposal; nothing verified.

# Sprint 6 — Data platform + retraining + gated promotion (Kafka · HDFS · HBase · Spark · SYN-02)

status: **reconstructed-proposal** (original `sprint-6-data-platform-retraining.md` missing; nothing verified; original P0/P1/P2 = 57/16/10 source `med.md` §6; reconstructed subset)
dates: TBD (1 week **DEFAULT**; `med.md` S6 = 3 weeks source; **capacity = assumption**, team size `unknown`)
goal (one sentence, outcome-focused, falsifiable at review): **One complete, reproducible retraining cycle incl. the Sprint-6 safety gate: a `VALIDATED`-driven event stream → Kafka → Spark → HDFS/HBase → a leakage-checked frozen-split retraining dataset → retrain → gated promote/reject with a promotion log; hybrid DB + warehouse + streaming delivered; nothing promoted without no-regression + `needs-human` owner.** ★ stories below.

`[[01-decisions]] §3/§8`, `[[Big Data]]`, `med.md` S6 + §3/§9, `ADR-0005`, `[[models]] §5/§6`, **SYN-02**, `SYN-01`, **no real patient data**, **no PII**, **pseudonymous**, **no diagnosis**, **safety non-regression**, **`needs-human`**. **`[[Clinical AI - ML]]` picks model; Big Data provides data + gate.** 

**Scope lever L4 (Big Data):** thin Hadoop slice **1 streaming job, 1 HBase table `predictions` (+`feedback`), 3 queries**, `SYN-02`; saves ~12 SP; loses depth. **`lite` profile fallback** (`med.md` risk ~12–16 GB + versions; L4). **`production`** full stack available. 

## Committed scope (proposed; ★ goal-critical; reconstructed IDs)

### C. Kafka streaming
| ID | Story | P | Est | Labels | Depends |
|----|-------|---|-----|--------|---------|
| **S6-01** ★ | **Kafka** topics + **frozen event schema** (M0, from S4) + producer/consumer + reliable + pseudonymous; no PII; `SYN-02` stream | P0 | 5 | data-platform safety | S4-DATA-01, S0-DATA-02 |
| **S6-02** | event validation + **rejected** + DLQ + no silent drop; idempotent `event_id` dedup; replay-safe | P0 | 3 | data-platform | S6-01 |
| **SYN-02** ★ | synthetic event stream generator + seed + schema + dataset card `candidate`; `TBD→fill`; no real patient data | P0 | 5 | data-platform safety | S0-DATA-06 |

### W. Warehouse + storage
| ID | Story | P | Est | Labels | Depends |
|----|-------|---|-----|--------|---------|
| **S6-03** ★ | **Spark Structured Streaming** job: Kafka→landing→**HDFS Parquet warehouse** + **HBase** sink; L4 1 job; `lite` local | P0 | 8 | data-platform | S6-01, S6-02 |
| **S6-04** | **HDFS Parquet warehouse** + landing; partitioning; `lite` local Parquet | P0 | 5 | data-platform | S6-03 |
| **S6-05** ★ | **HBase `predictions`** (+`feedback`) DDL + rowkey + families; no PII; `lite` local-store | P0 | 5 | data-platform | S6-03 |
| **S6-06** | **3+ queries** over warehouse + HBase (L4); saved `.sql`; `production` + `lite` | P0 | 3 | data-platform docs | S6-04, S6-05 |

### R. Spark batch retraining dataset + leakage (S6-09/11/14)
| ID | Story | P | Est | Labels | Depends |
|----|-------|---|-----|--------|---------|
| **S6-09** ★ | **Spark batch** `VALIDATED` + doctor labels + corrections → **retraining dataset**; landing; reproducible; `lite` | P0 | 8 | data-platform safety | S6-04, S6-05, VALIDATED |
| **S6-10** | **data cleaning** (S6-14) + schema validation + rejected; `data/rejected` | P0 | 3 | data-platform | S6-09 |
| **S6-11** | **leakage + de-dup log** before any metric: exact-hash dup; near-dup perceptual/embedding; frozen split; source-confound; **test not used to choose model**; one row/check (`[[datasets]] §6`) | P0 | 5 | data-platform safety | S6-09 |
| **S6-12** | **frozen patient/source/cluster splits**; never random image-level on near-dups; train/val/test snapshot | P0 | 3 | data-platform safety | S6-11 |
| **S6-14** | **data cleaning** pipeline + schema + PII strip + rejected | P0 | 3 | data-platform | S6-09 |
| **S6-13** | **retraining manifest**: data version + config + seed + command + env; `data/retraining` | P0 | 2 | data-platform | S6-12 |

### T. Retraining + gated promotion (ADR-0005; G3; one full cycle)
| ID | Story | P | Est | Labels | Depends |
|----|-------|---|-----|--------|---------|
| **S6-RETRAIN** ★ | **retraining job** from reproducible dataset; emit metrics + **95% CI** + calibration + **under-triage + red-flag recall**; fits resources; reproducible; model owned `[[Clinical AI - ML]]` | P0 | 8 | data-platform safety | S6-13 |
| **S6-15** ★ | **gated promotion `ADR-0005`**: no regression **under-triage + red-flag recall**; **safety non-regression**; metrics+CI; calibration no worse; reproducible; no `TBD`/`DEFAULT` veto; CI+review+no PII+licence; **first promotion owner `needs-human`**; clinical `needs-human` | P0 | 5 | data-platform safety compliance | S6-RETRAIN |
| **S6-16** | **promotion log** `[[models]] §5` + **registry `model_versions` + HF Hub** + `candidate→registered→champion` + rejected kept; active version; nothing hard-coded | P0 | 3 | data-platform docs | S6-15 |
| **S6-G3** ★ | **one complete retraining cycle incl. gate**; **G3 ≥1 promoted + ≥1 rejected**; **M3**; evidence; `needs-human` | P0 | 5 | data-platform safety | S6-15, S6-16 |
| **S6-19** | **learned triage router** handoff (data + gate evidence; downstream `[[Clinical AI - ML]]`; **not built here**) | P1 | 3 | data-platform ml-nlu safety | S6-G3 |

### G. Governance + ops + QA
| ID | Story | P | Est | Labels | Depends |
|----|-------|---|-----|--------|---------|
| **S6-17** | **dataset cards** + register rows; status; **S0-11 licence/provenance**; `TBD→replace`; `blocked`/`needs-human`; no real patient data; QA steward | P1 | 3 | docs compliance | SYN-02 |
| **S6-18** | **`lite` + `production`** profiles; ~12–16 GB; versions; **docker-compose**; `.env` not committed; no secrets | P1 | 5 | devops | — |
| **S6-QA** | **tests + CI**; no-PII; no-secrets; contract; streaming; batch; leakage; split; gate; reproducibility; **DoD**; `data/rejected` | P0 | 5 | devops safety | — |
| **S6-DOC** | runbooks; boundary; open `TBD`; nothing verified; safety wording; no diagnosis; `needs-human`; INPDP not legal advice | P1 | 3 | docs | — |

**Total proposed:** ~ reconstructed subset (not source-known; no velocity). **P0/P1/P2 source:** 57/16/10 `med.md`. **Under-triage + red-flag recall no-regression; no safety regression; no real patient data; no PII.**

## Scope changes

| SC# | Date | +/− | Story | Est | Who asked | Goal impact |
|-----|------|-----|-------|-----|-----------|-------------|

## Pulse log

_(proposal; no live tracker; `_project/tools.md` no tracker; fetch-or-ask — nothing invented)_

## Close snapshot — written …, immutable

_(not closed; see `../retrospectives/` + `_project/scrum-master/`; G3 `needs-human` first-owner; **not promoted/clinical-verified**)_
