---
tags: [department/product, feat-departement-big-data, design, decision-log]
---

# Design + Decision Log — `feat-departement-big-data`

## Understanding summary (5–7 bullets)

- **What:** Big Data department slice of **MedTriage-TN**: own the **data platform + data governance + retraining loop**; turn validated doctor feedback into reproducible training data + **gated model versions**; hybrid DB + warehouse + streaming is an explicit deliverable. This feature produces **(a) complete sprint planning** for every Big Data feature and **(b) working, tested increments** in `departments/big-data/`. **Precedence `[[01-decisions]]` wins.**
- **Why:** `med.md` §3/§5/§6(S6)/§9 + `[[datasets]]` + `[[models]]`; **M3 data loop** = Kafka → HDFS/HBase → Spark dataset → retrain → promote; **one complete retraining cycle incl. gate (S6)**; **promotion only through the Sprint 6 gate**; `MODELS.md §6` minimum evidence; `G3`.
- **Who:** ML track S1→S2→S3→S6-09/11; **Platform track S4→S6**; Big Data **consumes** `[[Development]]` app **outbox** + **`VALIDATED`**; hands reproducible data + **gated promotion** to `[[Clinical AI - ML]]`; **gate mechanics** shared with `[[QA DevOps Docs]]`; safety/wording owned by `[[Clinical Safety Compliance]]`; scope by `[[Product]]`.
- **Key constraints:** **no real patient data**; public/synthetic/volunteer-consented only; **pseudonymous ID only**, no PII in events/git/logs; **frozen event schema (M0)**; doctor-in-loop `DOCTOR_REVIEW→VALIDATED`; **not a medical device**, never diagnosis; Tunisian **Organic Law 2004-63 / INPDP**; **not legal advice**; **Django 5.x + DRF** (not Flask); **no hard-coded model**; **frozen patient/source/cluster splits**, never random image-level on near-dups; **leakage + de-dup log before any metric**; test not used to choose model; metrics + **95% CI**; **no regression on under-triage + red-flag recall**; **no safety regression**; **reproducible** (data version + config + seed + command + env); **fits resources** (~12–16 GB RAM full stack → **`lite` profile fallback**); versions compatible (Kafka/Spark/HBase); first promotion needs **owner**; `needs-human` for licence/clinician/legal; **1 SP ≈ 1.5–2 h**, ~8–10 SP/person/week, split >8 SP; labels; `DoR`/`DoD`.
- **Explicit non-goals:** clinical deployment; real patient data; prescriptions/dosages; **not** picking the model (`[[Clinical AI - ML]]`); not owning `DATASETS.md`/`MODELS.md` format (**QA steward**); not owning backend contract/runtime (`[[Development]]`); **not** resolving imaging conflict (`chest X-ray` vs `brain-MRI`, `needs-human`); **not** implementing Sprint-6-19 learned router here (downstream ML); not inventing velocity/headcount/licences.

## Assumptions (explicit; verify before relying)

- **A1** Sprint length **1 week**; capacity in SP labelled **assumption** (team size unknown; `med.md` §11). No invented velocity.
- **A2** **Scope lever L4** for Big Data: thin Hadoop slice (**1 streaming job, 1 HBase table + `feedback`, 3 queries**, `SYN-02`) **as the guaranteed minimum**, while **all features are planned**; full `production` profile wired for Kafka + HDFS + HBase + Spark; **`lite`** self-contained fallback. L4 saves ~12 SP; loses depth. `needs-human` to confirm grading requirement **HBase/Spark mandatory vs any hybrid DB + warehouse**.
- **A3** Per `[[01-decisions]] §12`, original **sprint files + known IDs are missing**; sprints are **reconstructed**. **`01-decisions.md`, `00-project-overview.md`, `AGENTS.md`, `docs/adr/ADR-0001..0006`, `_project/`, `docs/sprints`+`docs/planning` (empty) DO exist**; `docs/sprints` is the global home, this feature holds Big Data scrums. **`DATASETS.md`/`MODELS.md` NOT duplicated** (`vision/` + QA steward). We reconstruct S6 faithfully, keep known IDs (`S6-09`,`S6-11`,`S6-14`,`S6-19`,`SYN-01/02`,`ADR-0005`,`G3`,`ADR-0002/0004`,`G0/G2/G3`), mark `reconstructed`, **do not invent verified facts**, **don't edit `vision/`**, **don't resolve `needs-human`**.
- **A4** **Synthetic-only** data; `SYN-01` + `SYN-02` generators with seed + schema; no real patient data; nothing clinically verified.
- **A5** Implementation is a **Python package `metriage_data`** in `departments/big-data`, `lite`-first, optional `pyspark`/`kafka`/`happybase` for `production`; pure-stdlib + `pyarrow` for `lite`; JSON-Schema validation; tests `pytest`. 
- **A6** Model registry = `model_versions` + **HF Hub** placeholder; we produce `model_versions` entries + model-card stubs; we do **not** train the model (ML lane) or store weights.
- **A7** **Django** outbox already produces events (S4); we define/consume; we do **not** build Django.
- **A8** Times/dates: use UTC; no PII; no secrets committed; `.env` not committed.

## Open questions (`needs-human`, not blocking `lite` build)

1. **HBase/Spark mandatory for grading, or any hybrid DB + warehouse?** (`med.md` §11; Big Data open). We ship both `production` (Kafka+Spark+HDFS+HBase) and `lite`.
2. **Imaging target conflict**: `med.md` chest-X-ray v1 vs registers brain-MRI (`needs-human`; not Big Data's call). Data loop is imaging-agnostic.
3. **Missing `01-decisions.md`** (wins over registers) — create + human verify.
4. **Original Sprint-6 ticket list missing** — reconstruction needs human diff.
5. **Event contract fields** final sign-off (M0 freeze) with `[[Development]]` + `[[Clinical Safety Compliance]]`.
6. **First promotion owner** + clinician sign-off (`G3`, `ADR-0005`); **not legal advice**; INPDP.
7. **Licences** S0-11; gated Day 1; `blocked` if unclear; **KB-01**; dataset/model `TBD→replace`.
8. **Team size / capacity** for real velocity; clinician ~2 h/sprint.
9. **HBase schema details**, `model_versions` shape, **registry details** (`TBD`), **Spark job names**, **lite** exact fallback choices, **SYN-02** `TBD→fill`, **NEG-05**, **S6-19**.

## Approaches considered (2–3) + recommendation

1. **Full Hadoop stack from day one** (Kafka + Spark + HDFS + HBase, `production`). *Trade-offs:* most faithful; needs ~12–16 GB + compatible versions; heavy for a laptop; can't always run in CI. 
2. **`lite` self-contained fallback** (local FS Parquet warehouse + local stream + no external services). *Trade-offs:* always-runnable, testable, no RAM burden; **loses** real Kafka/HBase/HDFS production behavior. 
3. **Hybrid `lite` + `production` profiles, one code path, L4 thin slice minimum.** *(Recommended.)* *Trade-offs:* slightly more config; keeps grading options open; `lite` proves the loop; `production` targets a real cluster; L4 guarantees the minimum.

**Recommended: Approach 3.**

## Decision log

| # | Decision | Alternatives | Why |
|---|---|---|---|
| D1 | Feature scope = Big Data slice; planning + working increments | docs-only; code-only | user asked sprints + planning AND a runnable loop |
| D2 | **Approach 3** hybrid lite+production | full stack; lite-only | safety of runnable + faithful production |
| D3 | **L4 thin slice** minimum | full L4-exempt scope | `med.md` Big Data lever L4 |
| D4 | Reconstruct missing Sprint-6; `reconstructed`; keep known IDs; `needs-human` | invent; skip | honesty; no verified facts |
| D5 | **Keep `vision/` unchanged**; don't edit `med.md`; don't resolve conflicts | edit sources | MOC precedence + user |
| D6 | Event schema **frozen M0**, JSON Schema, pseudonymous, no PII | loose JSON | contract reliability + safety |
| D7 | `DATASETS.md`/`MODELS.md` **QA steward**; we fill entries; don't own format | own registers | `med.md` |
| D8 | **Gated promotion only via S6 gate**; no regression under-triage + red-flag recall; safety non-regression; first promotion owner; `needs-human` | auto-promote | `med.md` `ADR-0005` `G3` |
| D9 | **Synthetic SYN-01/02** only; no real patient data | real data | safety + legal |
| D10 | **Django 5.x + DRF** (not Flask); contract from `[[Development]]` | Flask | user correction `01-decisions.md` |
| D11 | Python `metriage_data`; `lite` no-service; optional spark/kafka | shell scripts | testability |
| D12 | Planning artifacts in `feat-departement-big-data`; scrum schema from `scrum-master` | `_project/scrum-master` | user-named folder; honest sources; immutable snapshots |
| D13 | **No invented metrics/velocity/licences/headcount**; `needs-human` | fill plausible numbers | `scrum-master` non-negotiables + honesty |

## Non-functional requirements

- **Performance/scale:** `lite` handles small synthetic; `production` Spark scales; bounded memory; streaming + batch. No scale claims verified.
- **Reliability:** idempotent, replayable events; exactly-once-ish via event `event_id` dedup; atomic writes; checkpointing in `production`; `lite` deterministic.
- **Security/privacy:** no secrets; no PII; pseudonymous; synthetic; local-only volunteer rule; INPDP note; no real patient data.
- **Maintainability/ownership:** Big Data owns pipeline+governance+gate+synthetic; QA steward format; `TBD`→replace; `needs-human`.
- **Determinism/reproducibility:** seed; frozen split; data version + config + command + env; sorted outputs.

## Boundary reaffirmed

Big Data: pipeline + governance + gate mechanics + synthetic. ML: model choice/training/metrics. Clinical: safety/wording. Development: contract + app events + audit plumbing. QA: steward format + CI/DoD.
