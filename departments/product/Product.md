---
tags:
  - department/product
  - proposal
---

# Product / Program Department

**Optional; not a build lane.** Owns vision, scope, ticketing, decisions, coordination. Parent `[[MedTriage-TN MOC]]`. Source `[[med]]`. Related `[[Clinical AI - ML]]`, `[[Big Data]]`, `[[Development]]`, `[[QA DevOps Docs]]`, `[[Clinical Safety Compliance]]`. *Proposal; not in `vision/`; nothing verified.*

## Vision / scope

**MedTriage-TN** Derja/French/code-switch; real doctor; real patients; real data; voice+text triage; real X-rays and real pictures; real medicines with doctor confirmation; orchestration; learning loop. Out of v1: video, payments, EHR, brain MRI, bone stretch. Users: real patient, real doctor, admin/ML. `[[01-decisions]]` §1. 

## Backend decision

**Django 5.x + DRF** (user correction) vs doc Flask `[[Development]]`. **`01-decisions.md`** record. 

## 3 tracks + departments

**ML/Platform/Mobile** `med.md` §7 ↔ `[[Clinical AI - ML]]`+`[[Big Data]]`+`[[QA DevOps Docs]]`; `[[Development]]`; **S0 first**; **Mobile needs S0-06**. **Departments = functional**, not replacing tracks. 

## Milestones

M0 contracts+CI; M1 walking skeleton; M2 real models on real data; M3 data loop; M4 release. S0–S7 P0/P1/P2. Scope **L1–L5**. Staffing is the existing department tracks plus the real doctor. Do not invent a headcount. 

## Conventions + QA handoff

Ticket template; IDs/branches/commits; labels; DoR/DoD; `[[QA DevOps Docs]]`. 

## Resolved (user, 2026-12-02)

Staffing is the department tracks plus the real doctor. Production is Kafka + Spark + HDFS + HBase (`lite` is local). Imaging is real chest X-rays plus real pictures. The doctor signs safety. Backend is Django. See `[[01-decisions]]`.

## Boundary

Product coordinates scope and tickets. The doctor signs clinical content. Clinical AI picks models. `[[MedTriage-TN MOC]]`.
