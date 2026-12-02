# Task Plan: `feat-departement-development` sprints + project planning

## Goal
Produce a reviewable, documentation-only implementation plan for every existing Development feature F-DEV-01..F-DEV-14 across sprints S0–S7, and complete missing working-memory/project-planning artifacts without inventing verified facts or implementing clinical/model/production work.

## Current Phase
Phase 2: Planning & Structure

## Status
- `proposal`
- nothing `verified`
- no sprint `closed`; no sprint `active`
- no code built; no tests run for a new app
- no real patient data; no PII; no secrets
- `01-decisions.md` wins; `vision/` unchanged
- implementation not started

## Phases

### Phase 1: Requirements & Discovery
- [x] Understand user intent: `feat-departement-development`, do sprints of all features, fill any planning
- [x] Review `AGENTS.md`, `01-decisions.md`, `00-project-overview.md`, `MedTriage-TN MOC.md`, Development/Product/QA/Clinical docs, `_project`, `docs`, feature scaffolds
- [x] Note corrections: Django not Flask; CQRS ADR-0008; FSD ADR-0007; TDD mandatory; `feat-departement-development` is a directory not a skill
- [x] Document findings in `findings.md`
- **Status:** complete

### Phase 2: Planning & Structure
- [x] Keep existing feature `feat-departement-development`; no duplicate feature inventory
- [x] Preserve `01-decisions.md`, `docs/sprints`, `_project`; append-only provenance; `vision/` unedited
- [x] Define recommended approach and rejected alternatives
- [x] Run multi-agent design review; `APPROVED` for planning-only
- [x] Write implementation plan to `docs/superpowers/plans/2026-11-30-feat-departement-development.md`
- [x] Create `task_plan.md`, `findings.md`, `progress.md`
- [x] Append `_project/registers/decisions.md`; update `_project/state.md`
- [x] Self-review plan against source; list gaps and `needs-human`
- [ ] User reviews plan and chooses execution method before implementation
- **Status:** in_progress

### Phase 3: Implementation
- [ ] Not started. No production code before user reviews plan and chooses execution method.
- **Status:** pending

### Phase 4: Testing & Verification
- [ ] Not started. TDD mandatory when implementation begins; no tests invented now.
- **Status:** pending

### Phase 5: Delivery
- [ ] Not started. No release, GitHub publish, HF publish, Word generation, or clinical sign-off.
- **Status:** pending

## Key Questions / Blocked `needs-human`
1. Imaging target: `01-decisions.md §4`; ADR-0002; chest X-ray vs brain-MRI vs blocked; `NEG-05`.
2. Team size/capacity and scope levers L1-L5.
3. Clinician ~2h/sprint, red-flag/KB-01/model-card/wording sign-off, `reviewed_by`, SAMU 190 confirmation; SAMU 190 vs 197/198.
4. Legal/INPDP; Tunisian Organic Law 2004-63; data protection; not legal advice.
5. Dataset/model licenses/provenance/gating; S0-11; no invented licences; `DATASETS.md`/`MODELS.md` canonical in `vision/`.
6. HBase/Spark mandatory vs `lite`/hybrid; production smoke; versions; RAM.
7. G0 slot names; `imaging` fixed; other slots TBD.
8. G2 imaging gate; no real data; de-identified DICOM; burned-in ID; frozen patient/source/cluster split; leakage/dedup log.
9. Sprint 6 promotion; ADR-0005; no regression under-triage + red-flag recall; first promotion owner; G3 >=1 promoted + >=1 rejected.
10. `KB-01`, `SYN-01`, `SYN-02`, `ASR-LOCAL-01`, `ASR-01`, `NEG-05`, `IMG-*`, `BONE-*` statuses.
11. Original sprint/ticket sources missing; current reconstruction is `proposal`.
12. `CI` details; testing matrix; no-PII checks; tracker; offline; mobile OS; security hardening; hosting; monitoring; budget `TBD`.
13. Accessibility/i18n; exact SAMU wording; output language; confidence thresholds `TBD`/ADR-0004.

## Decisions Made
| Decision | Rationale |
|----------|-----------|
| `feat-departement-development` is target directory | Existing `departments/product/feat-departement-development`, not available skill |
| `01-decisions.md` wins | Explicit source precedence; no silent editing `vision/` |
| Django 5.x + DRF + JWT + Celery + Redis + PostgreSQL; not Flask | `01-decisions.md §2`, ADR-0001 |
| Backend CQRS | ADR-0008; commands/queries; outbox; idempotent consumers; not for simple CRUD |
| React Native + Expo SDK55 `expo-audio`; FSD | ADR-0007; existing mobile scope |
| TDD mandatory | `01-decisions §13/§14`, `AGENTS.md`; pytest-django/factory_boy/DRF/TransactionTestCase; Jest/Vitest + RNTL; contract vs OpenAPI mock |
| Deterministic fusion; no model card | `01-decisions §3`, ADR-0004 |
| Rules before models; red-flag YAML no ML; `EMERGENCY→SAMU 190`; `DOCTOR_REVIEW→VALIDATED` | Clinical safety; no diagnosis |
| No real patient data; no PII/secrets/raw audio/patient images; no clinical/legal invention | `01-decisions §7/§8`, `AGENTS.md` |
| Planning-only `APPROVED`; implementation not approved | No code, no committed scope, no verified facts, human gates |
| Keep existing `feat-departement-clinical-safety-compilance` typo | `01-decisions §9`, `AGENTS.md` |
| No scope/name changes | `SC#`, `CH#`, no silent scope |

## Errors Encountered
| Error | Attempt | Resolution |
|-------|---------|------------|
| `skill feat-departement-development` failed | 1 | `feat-departement-development` is a directory, not a skill; read it directly |
| initial `glob` didn't show `feat-departement-development` | 1 | read `departments/product` directory and then target directory |
| source says missing `01-decisions.md`, `00-project-overview.md`, sprints, ADRs, `AGENTS.md` | source note | current files exist/reconstructed; still `proposal`, not `verified`; don't rewrite |
| `med.md` says Flask | source note | `01-decisions.md` wins; Django 5.x + DRF |
| `med.md` says chest X-ray; registers say brain-MRI | source conflict | `blocked`/`needs-human`, no resolution |
| `docs/sprints/README.md` says reconstructed Big Data slices only | source note | no inference that other sprints are complete; preserve canonical sources |
| external Kaggle/HF dataset search `EXT-FEDMML-ED-TRIAGE` | data-scientist + planning-with-files | `candidate`+`blocked`; CC-BY-4.0 readable but `gated:"auto"` + HTTP 401; no raw download; no profile/cleaning/model; no real patient data; no clinical `VALIDATED`; `S0-11`; `needs-human`; no canonical `vision/datasets.md` edit |

## Notes
- Re-read `task_plan.md`, `findings.md`, `progress.md`, and source `01-decisions.md` before major decisions.
- Append-only `_project`; provenance `EV#`/`A#`/`(user,date)`, `unknown`, no invented `EV#`.
- `TBD` -> replace; `DEFAULT` veto; `blocked`; `needs-human`; `proposal` vs `verified`.
- No clinical claims, no legal advice, no invented metrics, no real patient data, no PII, no secrets, no raw audio, no patient images.
