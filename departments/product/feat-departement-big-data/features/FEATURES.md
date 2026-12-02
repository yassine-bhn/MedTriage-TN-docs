---
tags: [department/product, feat-departement-big-data, features, backlog]
---

# Feature inventory — `[[Big Data]]`

Every Big Data feature needed in MedTriage-TN, grouped. **Owner** = Big Data unless noted; **safety**/`needs-human` called out. Estimates in SP (1 SP ≈1.5–2h; split >8). Status `proposed` (nothing verified). Known upstream IDs preserved. Sprint mapping in `../scrums/`; tickets in `../tickets/`.

## Epic A — Data contract & intake (Platform S4→S6; frozen M0)

| F | Feature | Notes | Depends | SP |
|---|---|---|---|---|
| F-01 | **Frozen event contract v1**: envelope + `FUSION_RESULT` + `DOCTOR_VALIDATED`, JSON Schema, pseudonymous `subject_id`, no PII, `event_id`, `emitted_at`, `schema_version`, `model_versions`, `pipeline_version` | with `[[Development]]` (M0) + `[[Clinical Safety Compliance]]`; known consumer `VALIDATED` | S4 outbox | 5 |
| F-02 | **Outbox consumption**: read app outbox → Kafka reliably; no PII | `[[Development]]` S4 | F-01 | 3 |
| F-03 | **Event validation + rejection** → `data/rejected/`, no silent drop | schema | F-01 | 2 |
| F-04 | **Idempotency / dedup** by `event_id`; replay-safe | — | F-01 | 2 |

## Epic B — Synthetic data (SYN-01/02; no real patient data)

| F | Feature | Notes | SP |
|---|---|---|---|
| F-10 | **SYN-01** synthetic triage conversations/cases generator + seed + schema + dataset card | shared with `[[Clinical AI - ML]]`; no real patient data; `candidate` | 5 |
| F-11 | **SYN-02** synthetic event stream generator (fusion + `VALIDATED` + corrections) + seed + schema + dataset card | `TBD→fill`; schema from F-01; `candidate` | 5 |
| F-12 | **No-PII guard** + unit test scanning generated events | safety | 2 |

## Epic C — Kafka streaming

| F | Feature | Notes | SP |
|---|---|---|---|
| F-20 | **Kafka topics** (`*.fusion_result`, `*.doctor_validated`, `*.rejected`, `*.dlq`), producer/consumer, frozen schema, reliable, pseudonymous | production; `lite` file-stream fallback | 5 |
| F-21 | **Spark Structured Streaming** job: Kafka/outbox → landing → **HDFS Parquet warehouse** + **HBase** sink | L4 = 1 streaming job; `lite` local sink | 8 |
| F-22 | **Reliability**: checkpoint + idempotent writes + DLQ + no data loss test | — | 3 |

## Epic D — Storage / warehouse

| F | Feature | Notes | SP |
|---|---|---|---|
| F-30 | **HDFS Parquet warehouse** layout + landing; `lite` local Parquet | production HDFS; partitioning | 5 |
| F-31 | **HBase `predictions`** table (+ `feedback`); DDL; `lite` local-store fallback | L4 = 1+ tables; rowkey design; no PII | 5 |
| F-32 | **Model registry `model_versions`** + **HF Hub** + model-card stubs; active version per slot; nothing hard-coded | with ML + QA | 5 |
| F-33 | **Data versioning** + immutable dataset snapshots + `data/warehouse` outputs | reproducible | 3 |

## Epic E — Spark batch retraining dataset (S6-09/11/14)

| F | Feature | Notes | SP |
|---|---|---|---|
| F-40 | **Spark batch** `VALIDATED` + doctor labels + corrections → **retraining dataset**; landing; reproducible | L4; `lite` pure-Python | 8 |
| F-41 | **Data cleaning** (S6-14) + **schema validation** + **rejected** handling | — | 3 |
| F-42 | **Leakage + de-dup log** before any metric: exact-hash dup; near-dup perceptual/embedding; frozen split; source-confound; test-not-used-for-selection; one row per check | safety; imaging + general | 5 |
| F-43 | **Frozen patient/source/cluster splits**; never random image-level on near-dups; train/val/test; snapshot | — | 3 |
| F-44 | **Retraining manifest** (data version + config + seed + command + env) | reproducible | 2 |
| F-45 | **3+ queries** over warehouse + HBase | L4; Presto/SQL/HBase; saved `.sql` | 3 |

## Epic F — Retraining + gated promotion (Sprint 6 gate; ADR-0005; G3)

| F | Feature | Notes | SP |
|---|---|---|---|
| F-50 | **Retraining job**: retrain from reproducible dataset; emit metrics + **95% CI**; calibration; safety metrics; fits free-GPU/local; `needs-human` model owned by `[[Clinical AI - ML]]` | trigger; reproducible | 8 |
| F-51 | **Gated promotion** `ADR-0005`: **no regression under-triage + red-flag recall**; **safety non-regression**; metrics+CI; calibration; no `TBD`/`DEFAULT` veto; **first promotion owner**; approver; `needs-human` | **Promotion only Sprint 6 gate** | 5 |
| F-52 | **Promotion log** (`MODELS.md §5`); **G3** ≥1 promoted + ≥1 rejected; champion/candidate; rejected recorded | QA steward | 3 |
| F-53 | **One complete retraining cycle incl. gate (S6)**; produce candidate + promote/reject with evidence; reproducible command | milestone M3 | 5 |
| F-54 | **S6-19** handoff: learned triage router data + gate evidence (downstream ML; not built here) | `[[Clinical AI - ML]]` | 3 |

## Epic G — Data governance / stewardship (DATASETS/MODELS; `01-decisions`; ADR)

| F | Feature | Notes | SP |
|---|---|---|---|
| F-60 | **`01-decisions.md`** (exists at root; **wins**; nothing verified) + precedence; `DEFAULT` veto; `needs-human` | human verify; backend Django; imaging conflict | 3 |
| F-61 | **Dataset register rows** + **dataset cards** (minimum fields); status `candidate→approved→in-use→retired`, `blocked`,`rejected`; **S0-11 licence/provenance**; `TBD→replace` | QA format; row owners | 5 |
| F-62 | **Licence policy**: look before fetch; unclear/incompatible→`blocked`+`needs-human`; attribution; gated Day 1; **no real patient data**; no paths/filenames for volunteer | `[[Clinical Safety Compliance]]` | 3 |
| F-63 | **ADR-0005** gated promotion; **ADR-0002** data/imaging `needs-human`; **ADR-0004** fusion `needs-human`; `ADR-0001` event contract | docs/decisions | 3 |
| F-64 | **Rejected/out-of-scope** list; **no PII**; no volunteer upload; no real patient data; no foreign upload of personal data; INPDP note; **not legal advice** | safety/compliance | 2 |
| F-65 | **Reproducibility** records + dataset/model cards + promotion evidence | QA DoD | 2 |

## Epic H — Deployment / ops / QA

| F | Feature | Notes | SP |
|---|---|---|---|
| F-70 | **`lite` profile** (no Kafka/HDFS/HBase/Spark; local) + **`production` profile** (Kafka+Spark+HDFS+HBase); **~12–16 GB RAM** note; compatible versions; **L4** | configs/lite, configs/production | 5 |
| F-71 | **docker-compose** `production` (Kafka+ZK+HDFS+HBase+Spark) + `lite` | optional; runnable; `needs-human` RAM | 5 |
| F-72 | **Tests** pytest: schema, no-PII, streaming, batch, leakage, split, gate, SYN, lite E2E **one full cycle**, reproducibility; CI green; ≥1 review | DoD | 5 |
| F-73 | **No-PII/secrets check** CI; `.env` not committed; no raw audio/patient images; pseudonymous | safety/devops | 2 |
| F-74 | **Logs** `logs/`, `outputs/`, `data/rejected`, `data/retraining`, `data/warehouse`, `data/staging`, `data/processed`, `data/features`, `data/synthetic`, `data/raw` | scaffold already | 2 |
| F-75 | **Docs** runbooks; boundary; open `TBD`; nothing verified; safety wording; no diagnosis | — | 3 |

**Totals (proposed SP, unverified):** ~118 SP across epics. No velocity claimed.
