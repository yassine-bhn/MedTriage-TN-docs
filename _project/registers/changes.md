# Changes: MedTriage-TN

| ID | Date | Change | Impact (schedule/cost/risk/quality) | Authority `needs-human` | Decision | Baseline kept |
|----|------|--------|--------------------------------------|---------|----------|---------------|
| CH1 | 2026-11-29 | **Backend Flask→Django 5.x + DRF** (user correction) | S4 tickets reconstructed Django; no effect on ML/data/safety; med.md unedited | user + `[[Development]]` | decided | source `med.md` Flask kept; `01-decisions` §2 |
| CH2 | 2026-11-29 | **Created missing planning artifacts** `01-decisions`,`00-project-overview`,`AGENTS`,`docs/adr`,sprints,`_project`,`docs/sprints`,`feat-*` | no scope change to product; planning only; vision unchanged | user `(user,2026-11-29)` | decided | no product baseline existed |
| CH3 | 2026-11-29 | Sprint-1 filename `sprint-1-xray-model.md` kept; content target-agnostic pending imaging decision | S1 not schedulable until ADR-0002 `needs-human` | `needs-human` | pending | conflict recorded; not silently resolved |
| CH4 | 2026-11-30 | Mobile S5 **approach A** minimal synthetic text-only walking skeleton; contract-first S0-06; defer `S5-03`, `S5-08`, `S5-09`, `S5-13`, `S5-14`, `S5-19`, `S5-20`, real voice/scan/upload, real API swap, clinical sign-off | no silent scope; explicit deferrals; safety/no-PII/no-diagnosis unaffected; `needs-human` gates retained | `(user,2026-11-30)` + clinical-safety + QA + `needs-human` | proposal; not `verified`; not implementation clearance | full parity not assumed; `01-decisions` wins |
