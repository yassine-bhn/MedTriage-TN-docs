---
tags: [feat-departement-development, feature, proposal]
---

# F-DEV-04 · Orchestrator ordered + persisted state machine

**Department:** [[Development]]. **Feature `feat-departement-development`.** `proposal` · **nothing verified.**

**Scope:** Ordered pipeline: red-flag first/override (deterministic YAML, no ML) → ASR→NLU; gatekeeper→imaging; fusion→report→doctor; **13 persisted states** (`CREATED, INPUT_READY, ASR_RUNNING, NEEDS_CONFIRMATION, TRIAGE_RUNNING, IMAGING_RUNNING, NEEDS_REUPLOAD, EMERGENCY, REPORT_PENDING, REPORT_READY, DOCTOR_REVIEW, VALIDATED, FAILED`); **CQRS** (`ADR-0008`: commands `SubmitCase`, `ConfirmTranscript`, `ReuploadImaging`, `ValidateReport`, `RejectReport`, `RetryFailed` + atomic outbox; queries read-only DTOs/projections); `EMERGENCY→SAMU 190`; **partial results valid** (imaging fail still delivers triage + warning); retries + `FAILED` manual retry; **idempotent & cached** (`input hash + model versions + pipeline version`); confidence-aware routing (low→human); `S4-06`.

**Labels:** `backend`. **Sprints:** S4. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`. 

**DoR/DoD** `[[01-decisions]] §9`, `[[QA DevOps Docs]]`. **Real clinical data is in scope. The real doctor confirms the report. Record the licence stated by the source.** **Scrums** `scrums/`. 
