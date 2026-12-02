# Schedule: MedTriage-TN

> Hybrid; **milestone spine + iterative sprints.** **No committed dates** (team size `unknown`; nothing verified; no invented schedule; `EV#/A#` labels). `med.md §6/§7` `(source)`. 

## Sprints (reconstructed; `docs/sprints/`; scrum `_project/scrum-master/sprints/`)

| # | Sprint | Goal | Weeks `(med.md source)` | P0/P1/P2 `(med.md source)` | Track | Status |
|---|--------|------|------|------|-------|--------|
| S0 | foundations | repo+CI+contracts+compliance | 1 | 23/6/0 | all | planning→(needs humans) |
| S1 | imaging + Grad-CAM | target `needs-human` ADR-0002; reproducible ONNX calibrated | 2 | 37/19/8 | ML | blocked pending ADR-0002 |
| S2 | Tunisian ASR | voice→text confidence; transcript confirm; no upload volunteer | 2 | 34/19/5 | ML | planning (L1 lever) |
| S3 | triage NLU | symptoms→red flags→specialty→conditions; safety metrics | 3 | 54/18/10 | ML | planning |
| S4 | **Django** orchestrator | **not Flask**; fusion; doctor review; outbox; audit; M1/M2 | 3 | 62/14/10 | Platform | planning |
| S5 | React Native | patient+doctor; needs S0-06; no PII; no diagnosis | 3 | 61/18/13 | Mobile | planning |
| S6 | data platform + promotion | Kafka/Spark/HDFS/HBase; retrain; **gated promotion ADR-0005; G3** | 3 | 57/16/10 | Platform+ML | planning `needs-human` |
| S7 | integration QA docs release demo | M4; public release; GitHub; HF; Word; attribution; safety | 2 | 38/11/3 | QA | planning |
| | **Total source** | `med.md §6` | | **366/121/59 (546)** | | reconstructed subset; not complete; not verified |

## Milestones
- **M0** contracts + CI (S0). **M1** walking skeleton (S4-23; mock→report→validate→DB; mobile needs S0-06). **M2** real models (S1+S2+S3 wired). **M3** data loop (S6 retrain+gate). **M4** demo-ready (S7). `med.md §7`. 
- **G0** contract+slot names+`01-decisions`; **G2** imaging; **G3** promotion. `needs-human`. 

## Dependencies / critical path
S0 → (S1,S2,S3 ML ∥ S4 Platform ∥ S5 Mobile needs S0-06) → S6 → S7. Red-flag skeleton S0-10 before S3-07; S0-16 adapters; S0-04/05 contracts; S0-06 mobile; S1 ADR-0002 `blocked`; S6 ADR-0005 + `needs-human`. 

## Tracks
ML S1→S2→S3→S6-09/11; Platform S4→S6; Mobile S5→S7. Departments functional. 

## Scope levers L1–L5 `med.md §7` (recorded; apply only with explicit decision; savings `(source)`)
L1 text-first drop S2 P0 + voice → P1 later (~40 SP; lose voice demo). L2 5 specialties/≤25 conditions (~8 SP). L3 thread-pool not Celery S4-07 (~3 SP). L4 Hadoop thin slice 1 streaming+1 HBase+3 queries (~12 SP). L5 simpler doctor viewer S5-11 (~4 SP). 

## Rough P0 duration `med.md §7` `(source; not committed; no team size)`
All P0 366 SP; with levers ~300 SP; people 2/3/4 → ~21/15/12 wk; ~17/12/10 wk. `A#`. 
