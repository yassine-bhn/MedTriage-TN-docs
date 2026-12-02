# Sprint 06 (Big Data) — feat-departement-big-data

status: **reconstructed-proposal**; committed scope = `departments/product/feat-departement-big-data/scrums/sprint-6-data-platform-retraining.md` + `tickets/sprint-6-tickets.md`; **no velocity invented** `A-BD-1`; capacity=assumption; team `unknown`.
project sprint plan: `docs/sprints/sprint-6-data-platform-retraining.md`
goal: one complete reproducible retraining cycle incl. **ADR-0005** gate; Kafka→Spark→HDFS/HBase; `SYN-02`; no regression under-triage + red-flag recall; safety non-regression; `needs-human`. 
provenance: `EV-BD-*`, `A-BD-*`, (user,2026-11-29). 

## Implemented (working; `lite`; synthetic; not clinical; nothing verified)
- `departments/big-data/metriage_data` full package + schemas + pipelines + tests; `pytest` green `EV-BD-1`.
- `lite` full synthetic cycle `EV-BD-3`. Kafka production smoke `EV-BD-2`. `production` scaffold not run `EV-BD-2`.

## Scope changes
| SC# | Date | +/− | Story | Est | Who asked | Goal impact |
|-----|------|-----|-------|-----|-----------|-------------|

## Pulse log
_(no live tracker; `_project/tools.md` no tracker; nothing invented; `fetch or ask`)_

## Close snapshot — not closed; immutable once closed. `G3` `needs-human`; **not promoted/clinical-verified**. 
