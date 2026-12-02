# Scope + levers

## Scope
**In:** `[[01-decisions]] §1`. **Out v1:** real patient data; clinical deployment; **no diagnosis**; no prescriptions/dosages; video; payments; EHR; multi-modal 3D; bone before G2. **not a medical device.** 
**Imaging target `needs-human` ADR-0002 `blocked`.** **Backend Django not Flask (CH1).** **no real patient data; no PII.** 

## L1–L5 `med.md §7` (recorded; apply only with explicit decision; no silent scope; `CH#`; savings `(source)`)
- **L1** text-first: drop S2 P0 + voice recorder; voice P1 later (~40 SP; lose voice demo). 
- **L2** 5 specialties / ≤25 conditions v1 (~8 SP; lose coverage). 
- **L3** thread-pool not Celery S4-07 (~3 SP; lose crash recovery/scaling). 
- **L4** Hadoop thin slice 1 streaming + 1 HBase + 3 queries (~12 SP; lose depth). 
- **L5** simpler doctor viewer S5-11 without window/level or side-by-side (~4 SP; lose polish). 
## Priority P0/P1/P2; safety non-regression cannot be levered away. 
