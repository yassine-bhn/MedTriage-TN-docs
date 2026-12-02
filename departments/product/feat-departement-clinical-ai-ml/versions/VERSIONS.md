---
tags: [versions, proposal, clinical-ai-ml]
---

# VERSIONS — versioning + milestones + gates (nothing released; nothing verified)

Source `[[01-decisions]]` §8/§9/§10; `[[med]]` §6/§7; `[[models]]` §1/§4/§5; `[[AGENTS]]`; `[[scrums/SPRINT-MAP]]`. **Proposal; no version registered; no release; no code; no invented version numbers; `unknown`.** Not a medical device; never diagnosis; no real patient data; `[[Clinical Safety Compliance]]`; not legal advice.

## Two distinct version streams (don't conflate)
1. **Project/feature version** (this feature / product / release): prototype; no release here. **No invented semver.** 
2. **Model version** per slot in `[[models]]` registered + `model_versions` (`[[Development]]`); `active version`; nothing hard-coded; **status `candidate→registered→champion→retired`/`rejected`; `TBD`; nothing `verified`.** **Reproducible** data version+config+seed+command+env; **not re-runnable→not registered.** Promotion log `[[models]]` §5 (empty); **promotion only Sprint 6 gate** `ADR-0005`. 

## Current
- **No version registered.** No sprint run. No model `registered`/`champion`. No release. `unknown`. 

## Versioning scheme (proposal `DEFAULT`; `[[QA DevOps Docs]]`; vetoable)
- **prototype `0.x`** until **M4/S7 demo**; nothing `verified`; **not a medical device; no clinical deployment.** No `1.0` clinical claim. **Model versions** semver-ish per slot `[[models]]` + `model_versions`; `imaging` fixed slot, model version swappable; adapter+registry; `TBD`; `unknown`. 
- **No invented version; no headcount; no schedule.** 

## Milestones `[[med]]` §7 `[[01-decisions]]` §9 (not committed; team size unknown; `A#`)
- **M0 Contracts & CI** (OpenAPI+mock S0-06; model adapter; event schema; CI; `[[QA DevOps Docs]]`). 
- **M1 Walking skeleton** (mobile→API mock models→report→doctor validation→DB row; Django; `[[Development]]`+CAIML outputs). 
- **M2 Real models inside** (`imaging` v0.1 `[[01-decisions]]` §4 `blocked`; ASR; triage v1; orchestrator; **no clinical claim**). 
- **M3 Data loop** (Kafka→HDFS/HBase→Spark→retraining dataset→retrain→**promote gated S6**; `[[Big Data]]`+CAIML; `SYN-02`). 
- **M4 Demo-ready** (S7 exit; synthetic demo; prototype; **not released clinical** `[[scrums/S7-scrum]]` `[[release/RELEASE-CHECKLIST]]`). 

## Gates `[[01-decisions]]` §10 `needs-human` `blocked`
- **G0** slot names frozen + `[[01-decisions]]` + frozen contract; `ADR-0003` `DEFAULT`; `imaging` already fixed. **ADR-0007 mobile FSD + TDD `[[01-decisions]]` §13; ADR-0008 backend CQRS `[[01-decisions]]` §14; `[[Development]]`, not clinical-ai-ml.** 
- **G2** imaging gate; `ADR-0002`; `blocked`/`needs-human`. 
- **G3** promotion gate; **≥1 promoted + ≥1 rejected**; `ADR-0005`. 
- **Sprint-6 promotion only**; **first promotion `needs-human` owner**; **no regression under-triage + red-flag recall**; metrics+CI; calibration; safety non-regression; reproducible; `reviewed_by`; `[[Clinical Safety Compliance]]`. **No promotion inside a sprint.** 

## Sprints `versions`/`release` scaffold
Original `versions/` empty; nothing created before. `release/` `[[release/RELEASE-NOTES]]`/`[[release/RELEASE-CHECKLIST]]`. **No release.** `docs/adr` ADRs `[[docs]]`. 

## Change control `_project/registers` append-only
Scope/date/budget change → **CH#** `_project/registers/changes.md`. No silent scope change. **R#** risks; **IM#** impediments; **SC#** scope changes; **PI#** retros; **EV#** evidence; **A#** assumptions; **(user,date)**; `unknown`. `[[scrums/SPRINT-MAP]]`. `[[AGENTS]]`. 

## Non-negotiables
No secrets/PII; no real patient data; no diagnosis; rules before models; no hard-coded model; reproducible; nothing `verified`; `blocked`/`needs-human`/`TBD`; `proposal` vs `verified`; no invented facts; `[[Clinical Safety Compliance]]`; `[[QA DevOps Docs]]`. 
