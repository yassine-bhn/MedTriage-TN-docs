---
tags: [department/product, feat-departement-big-data, sprint, S0]
---

# Sprint 0 — Big Data slice: contracts, governance scaffolds, `01-decisions`, licence, lite, synthetic

status: **reconstructed-proposal** (original missing; nothing verified)
dates: TBD (1 week; **capacity = assumption**, team size unknown)
goal: **M0 contracts + governance + `01-decisions.md` + `01-decisions` wins + `lite` + `SYN` + no-PII + `01`... ready for S4→S6.** ★ contracts.

> `med.md` S0 = repo, CI, contracts, compliance. Big Data needs **event contract (M0)**, **`01-decisions.md`**, **governance**, **licence**, **lite**, **synthetic**, **no-PII** before Sprint 6.

## Committed scope (proposed; ★ goal-critical)

| ID | Story | Est | Owner | ★ |
|----|-------|-----|-------|---|
| S0-DATA-01 ★ | `01-decisions.md` **exists** (precedence wins; `DEFAULT` veto; backend Django; imaging `blocked`/`needs-human`; HBase/Spark `needs-human`; no real patient data; `needs-human`; nothing verified); **do not edit**; verify `needs-human` | 3 | TBD | ★ |
| S0-DATA-02 ★ | Frozen **event contract v1** JSON Schema + examples + pseudonymous + no PII (M0) with `[[Development]]` | 5 | TBD | ★ |
| S0-DATA-03 | `DATASETS.md` + `MODELS.md` register rows for **SYN-01/02** + policy + status; QA steward format `needs-human` | 3 | TBD | |
| S0-DATA-04 | Licence/provenance policy **S0-11** + `blocked` + `needs-human` + gated Day 1; no real patient data; attribution | 3 | TBD | |
| S0-DATA-05 | `lite` + `production` config scaffolds; ~12–16 GB note; versions; `.env` not committed; no secrets | 3 | TBD | |
| S0-DATA-06 | **SYN-01** + **SYN-02** synthetic generators skeleton + schema + seed + dataset card `candidate` | 5 | TBD | |
| S0-DATA-07 | no-PII test + no-secrets check; `data/rejected`; logging pseudonymous | 2 | TBD | |
| S0-DATA-08 | governance docs + ADR-0001(event contract) + note missing ADR-0002/4/5 + INPDP `needs-human` + not legal advice | 3 | TBD | |

**Total proposed:** 27 SP. **No velocity claimed.**

## Scope changes

| SC# | Date | +/− | Story | Est | Who asked | Goal impact |
|-----|------|-----|-------|-----|-----------|-------------|

## Pulse log

_(none yet — proposal)_

## Close snapshot — written …, immutable

_(not closed)_
