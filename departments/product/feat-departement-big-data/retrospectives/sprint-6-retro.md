---
tags: [department/product, feat-departement-big-data, retro, S6]
---

# Sprint-6 retro (first; proposal; not a real team session)

> Honesty: no real team ran this; no invented dialogue/metrics. `scrum-master` non-negotiables. Source = artifacts produced. Prior `PI#` audit: none existed (workspace had no retros; `_project/scrum-master/retros.md` scaffold). 

## What went well (evidence)

- Full **`lite` synthetic cycle** runs: SYN-02 → validate → dedup → rejected → landing → local Parquet + HBase-lite → clean → leakage log → frozen split → reproducible manifest → `lite` retrain → **ADR-0005 gate** → promotion log + `model_versions` + model-card stub. `tests` green (pytest). **M3 data loop (lite).**
- **Kafka `production` produce/consume smoke** verified in isolated container (not the shared `hbase-prod-lab` cluster; nothing else touched). 
- Frozen **event contract v1** JSON Schema + **no-PII screening**; **no real patient data**; pseudonymous. 
- `production` PySpark/Kafka/HDFS/HBase scaffolding + `docker-compose` + DDL; `lite` + `production` configs; L4. 
- Planning filled: features, scrums, tickets, versions, release, retrospectives, `docs/sprints`, `docs/planning`, `_project` registers + scrum-master. 

## What didn't / risks

- **Original Sprint-6 tickets missing** → reconstructed; **not verified**. `01-decisions §12`. 
- **`ADR-0002` imaging `blocked`**; `med.md`↔registers conflict `needs-human`. 
- **HBase/Spark mandatory vs lite `needs-human`.** 
- **Production not run/verified** (HBase cluster untouched; no pyspark smoke; `needs-human`; ~12–16 GB; versions). 
- **No clinical/legal/licence verification**; `TBD`; `S0-11`; `G3` `needs-human`; **no real patient data**. 

## PI# improvement register (append-only; open)

| PI# | Action | Owner | Status |
|---|---|---|---|
| PI-1 | human verify reconstructed S6 + `01-decisions` precedence | `needs-human` | open |
| PI-2 | resolve HBase/Spark vs lite + imaging + licence | `needs-human` | open |
| PI-3 | run production profile smoke on own cluster + verify versions | `needs-human` | open |
| PI-4 | QA steward verify `DATASETS`/`MODELS` entries + `S0-11` | `[[QA DevOps Docs]]` `needs-human` | open |
| PI-5 | first promotion owner + clinical sign-off + calibration + licence | `[[Clinical Safety Compliance]]` `needs-human` | open |

## Scope changes

| SC# | Date | +/− | Story | Est | Who asked | Goal impact |
|-----|------|-----|-------|-----|-----------|-------------|
