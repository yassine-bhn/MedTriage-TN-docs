# MedTriage-TN mobile walking skeleton — design (proposal)

**Status:** `proposal`; nothing `verified`; no implementation started. **Source precedence:** `01-decisions.md` wins → `vision/datasets.md` → `vision/models.md` → `vision/med.md`. `vision/` unchanged. No real patient data; no PII; no secrets; no raw audio; no patient images; no diagnosis; no prescriptions/dosages v1; study/demo prototype; not a medical device; no clinical deployment; not legal advice. Clinical/legal/licence/SAMU items are `needs-human` / `TBD` as applicable.

## Understanding summary

- **What:** Build the MedTriage-TN mobile app in `departments/development/mobile`, starting with a minimal walking skeleton, not full feature parity.
- **Why:** Support Derja/French/code-switch patient intake and triage assistance plus imaging-support consumption while keeping a doctor always in loop and safe `SAMU 190` emergency routing.
- **Who:** Patient + doctor roles; synthetic-only v1; accessibility-first; clinician-owned wording/red-flag/SAMU review `needs-human`; Product/Development/Clinical Safety/QA ownership split preserved.
- **Constraints:** React Native + Expo SDK55 `expo-audio`; Feature-Sliced Design (FSD); TDD red→green→refactor; Jest/Vitest + React Native Testing Library; contract tests vs frozen OpenAPI + **S0-06** mock; HTTPS + JWT; SecureStore/Keychain; CQRS backend boundary; persisted state machine; rules before models; deterministic red-flag override; no hard-coded model; no PII/secrets; no real patient data; `DOCTOR_REVIEW→VALIDATED`; `EMERGENCY→SAMU 190`; `NEEDS_REUPLOAD`; `FAILED` manual retry; partial results; no silent verified; no silent scope.
- **Current state:** no mobile code; `departments/development/mobile` empty; no OpenAPI artifact/mock found; mobile start blocked on **S0-06**; imaging `ADR-0002`, clinical wording, red-flag review, licence `S0-11`, legal/INPDP, offline `S5-19`, mobile OS `S5-20`, `SAMU 190` clinician confirmation, `NEG-05`, G0/G2/G3, model slots `TBD`, `reviewed_by pending`, first promotion owner `ADR-0005`, `KB-01`, `SYN-01/02`, `ASR-LOCAL-01`, `ASR-01`, `IMG-*`, `BONE-*`, `DEFAULT` veto unresolved.
- **Non-goals v1:** clinical deployment, medical-device claims, diagnosis, real patient data, prescriptions/dosages, payments, EHR, video, model training/promotion, real-data upload, offline guarantee, admin-ML mobile slice, burned-in-ID/PII-cleared real images, raw audio in logs/git/fixtures, clinical sign-off by agent, legal advice.

## Assumptions

- “Product” = `departments/product`, especially `Product.md`, `feat-departement-development`, `F-DEV-12`, `F-DEV-07`, `docs/sprints/sprint-5-mobile-app.md`, `01-decisions`.
- Scope is **S5 mobile on frozen OpenAPI + mock**, not backend CQRS implementation, ML training, or model promotion.
- Approach **A** accepted `(user,2026-11-30)`: contract-first minimal walking skeleton; defer voice/imaging/full doctor parity.
- Target design is iOS + Android via Expo; release OS/device support `TBD`; phone-first; tablet `TBD`; no hardware claim.
- Offline remains `unknown`/`TBD`; first slice requires network; no offline/sync guarantee; repo `01-decisions` wins over generic mobile offline advice.
- Synthetic pseudonymous fixtures only; no real patient audio/images; no PII; no secrets; no raw audio; `assert_no_pii` upstream requirement.
- Clinician/legal owners must confirm `SAMU 190` (197/198 `needs-human`), wording, red-flag YAML, `reviewed_by`, `KB-01`, licence, data protection; agent cannot mark verified.
- No performance/scale/security metrics invented; measure later on real devices; no clinical reliability claim.

## Decision log

1. **Understanding Lock confirmed** `(user,2026-11-30)`. Alternatives: no lock; proceed with open questions. Why: safety + scope clarity.
2. **Approach A accepted** `(user,2026-11-30)`. Alternatives considered: B temporary private mock; C full patient+doctor+voice+imaging parity. Why: lowest contract/clinical risk, S0-06 source-of-truth, TDD/safety focus, YAGNI.
3. **Contract-first.** Frozen OpenAPI + S0-06 mock precede mobile implementation. Alternatives: hand-written temporary mock; no contract. Why repo mandates source-of-truth + contract tests; temporary mock risks rework; no contract leaves mobile blocked.
4. **Minimal synthetic text-first slice + doctor skeleton.** Patient text → `NEEDS_CONFIRMATION` → confirm/edit → `REPORT_READY` → `DOCTOR_REVIEW`; doctor queue/review skeleton; emergency UI. Alternatives: patient-only; full parity. Why `DOCTOR_REVIEW→VALIDATED`, doctor always in loop, synthetic safety, scope.
5. **FSD + Expo Router + React Native.** `app/pages/features/entities/shared`; no `processes`; `widgets` avoided; public APIs; strictly-lower-layer imports; `@x` if needed. Alternatives: ad-hoc structure; clean architecture/atomic. Why repo ADR-0007 + F-DEV-12 + `01-decisions` §13.
6. **TDD mandatory.** Red→green→refactor; no production code without failing test first; watched red; minimal green; no skipped tests without reason; safety non-regression. Alternatives: tests after; no tests. Why repo ADR-0007/TDD + `01-decisions` §13 + clinical safety.
7. **Safety invariants non-negotiable, not `verified`.** Rules before models; deterministic clinician-reviewed red-flag YAML; no ML override; `reviewed_by pending→signed`; `EMERGENCY→SAMU 190`; `SAMU 190` configurable clinician-confirmed; no diagnosis; no prescriptions/dosages; doctor in loop; no real patient data; no PII; no raw audio; no patient images in git/logs/fixtures; synthetic-only; `01-decisions` wins. Alternatives: optimistic success; auto-validation; ML-only red flags. Why patient safety + privacy; `ADR-0004 proposal` + `needs-human`.
8. **No hard-coded model.** Contract state/version + adapter registry owned backend; mobile does not pick models; no model names; `imaging` fixed upstream; others `TBD` until G0. Alternatives: hard-coded slots; mobile picks model. Why `01-decisions` §5 + F-DEV-09.
9. **Simple navigation + accessible native UI.** Stack-first; no tab bar assumption; one primary action; no gesture-only; ≥44pt/≥48dp; scalable text; labels; safe areas; reduced motion; immediate feedback; no hover; no console logs. Alternatives: complex tabs/drawers; gesture-only. Why safety/accessibility/simplicity; platform specifics preserved.
10. **No offline/OS/perf claims.** Offline `TBD`; mobile OS `TBD`; no measured performance targets; no real scale. Alternatives: offline-first; specific OS support; invented SLAs. Why repo + evidence.
11. **No clinical/legal/licence verification.** `proposal`/`needs-human`/`TBD`; no invented licences/provenance/headcount/clinical/legal. Alternatives: mark verified. Why honesty + `01-decisions`.
12. **Review before implementation.** Hand off finalized design + Decision Log to `multi-agent-brainstorming`; separate producer/auditor; clinical-safety review before clinical use; QA before merge. Alternatives: implement immediately. Why high-risk medical mobile safety.

## Final design

**Scope:** `S5` minimal walking skeleton under approach A. First implementation slice after S0-06: synthetic text-only patient case + transcript confirmation + safe non-diagnostic report shell + `DOCTOR_REVIEW` + emergency + `SAMU 190` UI + doctor queue skeleton + retry/error + disclaimers/attribution against mock. **Deferred:** real voice recording (`S5-03`; `expo-audio` reserved), scan/upload imaging, Grad-CAM, follow-ups (`S5-09`), retraining handoff (`S5-08`), offline (`S5-19`), OS hardening (`S5-20`), full doctor imaging tools, real API swap, clinical sign-off.

**Architecture:** React Native + Expo SDK55 + `expo-audio` + Expo Router + FSD + TDD. `app` routing/providers/global styles/error boundary; `pages` screens; `features` `submit-text-case`, `confirm-transcript`, `request-retry`, `open-emergency`, `review-case`; `entities` `user`, `case`, `transcript`, `report`, `review`; `shared` `api`, `auth`, `config`, `i18n`, `routes`, `ui`, `lib`. `widgets` avoided; `processes` not used. Public API per slice. No business logic in views; no clinical logic in mobile; no model names; no secrets.

**Data flow:** synthetic patient text → `CREATED` → `INPUT_READY` → confirm/edit transcript → `NEEDS_CONFIRMATION` satisfied → `TRIAGE_RUNNING`/optional `IMAGING_RUNNING` (mock only, deferred) → `REPORT_PENDING` → `REPORT_READY` → `DOCTOR_REVIEW` → `VALIDATED` only by doctor. Text fallback always available. This provisional text-only mapping is not a substitute for the **S0-06 full transition table**; full state list + authoritative transitions + ordering/idempotency + `VALIDATED` vs `DOCTOR_VALIDATED` + rejection semantics + unknown version/state fallback come from contract; no invented transitions. `NEEDS_REUPLOAD` + reason; `FAILED` + manual retry; partial results valid; low confidence → human; unknown version/state → safe fallback + doctor; `EMERGENCY` cannot be hidden; `EMERGENCY→SAMU 190`. Doctor correction/rejection not auto-validated. No prescriptions/dosages. No diagnosis. Report wording only **“possible causes to discuss with a doctor”** / **“findings for the doctor to review”**, never “you have X”; always urgency + emergency number; not medical device; no real patient data. Full state list consumed from contract: `CREATED`, `INPUT_READY`, `ASR_RUNNING`, `NEEDS_CONFIRMATION`, `TRIAGE_RUNNING`, `IMAGING_RUNNING`, `NEEDS_REUPLOAD`, `EMERGENCY`, `REPORT_PENDING`, `REPORT_READY`, `DOCTOR_REVIEW`, `VALIDATED`, `FAILED`. Red-flag output is consumed, not computed in mobile; rule content remains `proposal` until clinician signs.

**API/security:** HTTPS + JWT; no ML in views; no secrets; SecureStore/Keychain; no AsyncStorage tokens; no PII/raw audio/patient images in logs; no real patient data; synthetic fixtures; pseudonymous; no PII events; no PII notes; contract `schema_version=1.0` and event `assert_no_pii` respected; `DOCTOR_VALIDATED` emitted only upstream after doctor; no silent drop; no hard-coded model. Token storage implementation `TBD` but not AsyncStorage. No offline queue. No real push/voice/image scope in first slice.

**Error handling/edge cases:** no optimistic clinical success; explicit auth expiry; contract error; network error; timeout; partial results; `NEEDS_REUPLOAD` + reason; `FAILED` + safe retry; unknown state/version; missing model slot → safe fallback + doctor; `NEEDS_CONFIRMATION` cannot be skipped; unclear/unsafe transcript → human; `EMERGENCY` always safe + SAMU; no diagnosis on error; no silent success; doctor rejection → not `VALIDATED`; offline `TBD`. No invented retry counts/backoff; use contract values.

**Mobile checkpoint (`mobile-design`):** `Platform` iOS+Android/Expo; release OS `TBD`; `Framework` RN/Expo SDK55; `Navigation` stack-first; `Offline` not required first slice, `TBD`, no claim; `Devices` phone-first, tablet `TBD`; `Audience` patient+doctor synthetic accessibility-first; files read; principles touch targets/no gesture-only/no PII/no sensitive logs/explicit feedback; anti-patterns `ScrollView` lists, index keys, inline render, JS-only anim, `console.log`, secrets/PII, hidden destructive; `MFRI` not safe until OS/offline/clinical unknowns resolved. `01-decisions` wins over generic mobile defaults.

**Screen decomposition:** patient start/text; transcript confirm/edit; safe report + urgency + SAMU; `NEEDS_REUPLOAD`; `FAILED` retry; `EMERGENCY`; doctor queue; doctor review; disclaimers/attribution. No `CANCELLED` state or backend cancel is invented; any cancel/discard behavior requires the S0-06 contract and explicit confirmation where destructive. No gesture-only; no sensitive logs. One primary action per screen; visible labels; 44pt/48dp; scalable text; safe areas; reduced motion.

**Non-functional:** performance no invented numbers, no heavy media/list first slice, real-device measurement later; scale contract-first, no real clinical traffic claim; security/privacy as above + Tunisian Organic Law No. 2004-63 + INPDP + sensitive health + cross-border regulated `needs-human`, not legal advice, licence `S0-11`; reliability no optimistic success, partial + retry + doctor + emergency; maintenance proposal/verified separation, CI green, review, no secrets/PII, docs current, safety non-regression, no promotion without Sprint 6 gate + human first owner + G3 + ADR-0005, no regression under-triage + red-flag recall.

**Testing:** unit safety + state + mapping + FSD imports; component RNTL accessible UI + text fallback + transcript edit + emergency + retry + doctor; contract vs frozen OpenAPI + S0-06 mock synthetic; integration mock; no real patient data; no secrets/PII/raw audio/patient images; safety non-regression under-triage + red-flag recall; no skipped tests without reason; coverage gate; real-device E2E later. No tests invented as passed.

**Implementation sequence after review:** 1) **gate on existing S0-06 frozen OpenAPI + mock + synthetic fixtures + contract tests; if S0-06 is absent, `blocked`, mobile does not start**; contract creation is not silently folded into this mobile slice; 2) TDD scaffold Expo + FSD + app shell + shared API/auth + safe wording + disclaimers; 3) TDD patient text + `NEEDS_CONFIRMATION` + confirm/edit + text fallback; 4) TDD report shell + urgency + SAMU + `NEEDS_REUPLOAD` + `FAILED` + `DOCTOR_REVIEW`; 5) TDD doctor queue + `DOCTOR_REVIEW→VALIDATED` + rejection/correction synthetic; 6) QA/safety/licence review + `needs-human` list; only then consider voice/imaging/offline/OS/real API/clinical sign-off. No commits/push/PR/publish.

## Risks / `needs-human` / `blocked`

- **S0-06** frozen OpenAPI + mock missing `blocked`. 
- Clinical wording, red-flag YAML, `KB-01`, `reviewed_by`, clinician sign-off `needs-human`. 
- `SAMU 190` clinician-confirmed; 197/198 `needs-human`; `NEG-05`. 
- `ADR-0002` imaging target + dataset + split + `NEG-05` `blocked`. 
- `ADR-0004` deterministic fusion + thresholds + SAMU + safety clinician sign-off `needs-human`. 
- `ADR-0005` promotion only Sprint 6; no regression; first owner `needs-human`; G3; no promotion here. 
- Licence + attribution `S0-11` `blocked` if unclear; no invented licences/provenance; no compatible licence assumed. 
- Legal/INPDP/Tunisian Organic Law 2004-63 + sensitive health + cross-border `needs-human`; not legal advice. 
- No real patient data; no PII/secrets/raw audio/patient images; volunteer voice local-only eval-only never uploaded; DICOM de-id + burned-in ID `TBD`; no PII in logs/git/fixtures. 
- Model slots `TBD` until G0; `imaging` fixed; no hard-coded model; `DEFAULT` vetoable; no silently `verified`. 
- Offline `S5-19` `unknown`/`TBD`; mobile OS `S5-20` `TBD`; no offline/OS promise. 
- `S5-08` retraining handoff not implemented; `S5-11` full doctor imaging not in first slice; `S5-13` Grad-CAM deferred; `S5-14` confidence display maybe safe shell only. 
- `expo-audio` real recording deferred; no raw audio; `ASR-LOCAL-01`/`ASR-01` `TBD`; transcript confirmation mandatory when voice added. 
- Performance/scale/security metrics `unknown`; no clinical safety claim. 
- Producer/auditor separation; clinical safety reviewer + QA review before merge; `needs-human`.

## Multi-agent review — Skeptic / Challenger responses

**Disposition after Skeptic:** no objection is silently ignored; no production readiness/clinical/legal/licence `verified`; no new feature; no redesign. `finalized` means **finalized for review**, not `APPROVED` for implementation. Implementation remains blocked on S0-06 + `needs-human` gates.

- **A1 finalized vs unresolved:** accepted; wording corrected. Unresolved `blocked`/`needs-human`/`TBD` are retained. 
- **A2 contract-first vs S0-06 missing:** accepted; mobile implementation cannot start; step 1 is **gate on existing S0-06**; no silent contract creation inside mobile; no invented contract tests. 
- **A3 no hard-coded model vs G0:** accepted; no mobile model names; backend registry `G0`/`ADR-0002` `needs-human`; not verified. 
- **A4 CQRS backend boundary:** accepted; boundary only; backend CQRS/outbox/eventual consistency not implemented/verified; contract needed; no silent drop; ordering/idempotency `needs-human`. 
- **A5 schema/event names:** accepted; `schema_version=1.0`, `assert_no_pii`, `DOCTOR_VALIDATED`, state vs event, payload, no PII, no silent drop, retry values require S0-06 verification; `VALIDATED` vs `DOCTOR_VALIDATED` not silently conflated. 
- **A6 prototype vs production:** objection rejected as a request to claim production; `01-decisions` wins; no clinical deployment/real patient/production safety claim; adversarial review not clearance. 
- **A7 reconstructed Sprint-5 vs deferrals / levers:** accepted; `Sprint-5` reconstructed `proposal` `not verified`; approach A deferrals explicit; no sprint completion inference; no formal `L1/L5` lever applied; scope veto `needs-human`; no silent `SC#`. 
- **A8 doctor-only validation:** accepted; no production verified role authorization; contract/backend `DOCTOR_REVIEW→VALIDATED` restriction + `reviewed_by` `needs-human`; full `S5-11` not complete. 
- **B1 incomplete transitions:** accepted; no invented transitions; S0-06 transition table required; mobile maps only contract. 
- **B2 text-only `NEEDS_CONFIRMATION` ambiguity:** accepted; provisional mapping only; `NEEDS_CONFIRMATION` cannot be skipped; patient text as transcript, entering/satisfying `NEEDS_CONFIRMATION`, `ASR_RUNNING`, and unknown fallback require contract verification; not clinical. 
- **B3 unknown version precedence:** accepted + clarified; unknown version/state never hides `EMERGENCY`, never clears `SAMU`, never satisfies `NEEDS_CONFIRMATION`, never auto-validates; if safety cannot be determined show safe fallback + `EMERGENCY`/`SAMU 190` + doctor; `SAMU 190` remains clinician-confirmed `needs-human`; no invented number. 
- **B4 SAMU missing value:** accepted; `SAMU 190` source value not verified; no invented `197/198` additions; no clinical safe-routing claim; `needs-human`. 
- **B5 `IMAGING_RUNNING`/`NEEDS_REUPLOAD`:** accepted; imaging deferred/mock; no real image in first slice; no invented reason codes; `ADR-0002 blocked`, `NEG-05`, `S1-15`, `S5-12`, `S5-13` `needs-human`/deferred. 
- **B6 `FAILED` retry:** accepted; no invented retry counts/backoff; contract values; partial results; manual retry; no silent success. 
- **B7 rejection transition:** accepted; doctor rejection/correction not auto-`VALIDATED`; explicit rejection state/result transition requires contract + clinician; not invented. 
- **B8 unknown cannot satisfy confirmation:** accepted; explicitly unknown version/state cannot satisfy `NEEDS_CONFIRMATION`. 
- **B9 cancel ambiguity:** accepted; invented `Cancel` removed; no `CANCELLED`; contract + explicit confirmation; no contract no claim. 
- **B10 auth/network/contract error ambiguity:** accepted; no verified token refresh/auth-expiry; no offline queue; distinctions require contract; no invented retry; no silent success. 
- **C1 safety invariants vs unsigned proposal:** objection rejected as verification claim; safety rules remain requirements, not `verified`; `reviewed_by pending`, `needs-human`, `ADR-0004 proposal`. 
- **C2 `KB-01`/`SYN-*`/`ASR-*`:** accepted; no invented clinical correctness; no safety non-regression clinical proof. 
- **C3 safety non-regression overconfidence:** accepted; tests can verify mapping, not clinical safety; no promotion; `ADR-0005` Sprint 6; `G3`; `under-triage` + `red-flag recall` no regression; `needs-human`. 
- **C4 no diagnosis wording:** accepted; safe shell; no verified possible-causes/specialty/urgency source; no “you have X”; `ADR-0004` wording clinician. 
- **C5 `EMERGENCY→SAMU 190` unverified:** accepted; no claim safe production emergency; `needs-human`. 
- **C6 no PII/synthetic:** accepted; no verified client PII guard/no-PII CI; `assert_no_pii` upstream not proof; synthetic only; not legal production. 
- **C7 Tunisian legal:** accepted; no compliance claim; `Organic Law No. 2004-63`, `INPDP`, sensitive health, cross-border, `not legal advice`, `needs-human`. 
- **C8 licence:** accepted; `S0-11 blocked`; no invented licence/attribution; `needs-human`. 
- **C9 no clinical sign-off by agent:** accepted; producer/auditor separation; clinician + QA + legal + licence `needs-human`. 
- **D1 auth/token:** accepted; HTTPS+JWT; SecureStore/Keychain; no AsyncStorage tokens; no verified refresh/revocation/role; token storage `TBD` not insecure. 
- **D2 secrets/no PII logs:** accepted; no verified secret scanning/no-PII CI; `TBD`; no production. 
- **D3 no clinical logic + EMERGENCY UI:** accepted; no verified contract; safe fallback not production verified; no hidden emergency. 
- **E1 FSD full vs incremental:** accepted; `01-decisions` mandates FSD; repo says adopt incrementally; no claim Steiger passes; first slice incremental. 
- **E2 `expo-audio` while voice deferred:** accepted; SDK stack requirement but no real recording in slice; `expo-audio` reserved; no raw audio; no clinical; no `ASR-*` claim. 
- **E3 calibrated confidence:** accepted; no numeric clinical claim; `ADR-0004` thresholds `proposal`; low→human requirement not operationally verified; `S5-14` not implemented. 
- **E4 Grad-CAM:** accepted; deferred; no imaging safety/`Grad-CAM` claim; `ADR-0002`, `G2`, `needs-human`. 
- **E5 `S5-08` retraining:** accepted; no model training/promotion; no silent scope; `ADR-0005`, `G3`, first owner `needs-human`. 
- **E6 `S5-09` follow-ups:** accepted; deferred; no full parity. 
- **E7 `S5-11` full doctor imaging:** accepted; doctor skeleton only; `L5` not silently applied; signature/reviewed_by not verified. 
- **E8 `S5-19/20`:** accepted; offline `unknown`; no offline queue; no OS/security claim. 
- **E9 accessibility:** accepted; targets not verified on real devices/assistive tech; no tests invented. 
- **E10 TDD/coverage:** accepted; no implementation/test results; `S0-06` blocked; no invented tests; QA `TBD`. 
- **F1 no silently verified:** accepted. 
- **F2 `ADR-0002`:** accepted `blocked`. 
- **F3 `ADR-0004`:** accepted `proposal`/`needs-human`. 
- **F4 `ADR-0005`:** accepted Sprint 6 only. 
- **F5 `S0-06/09/11`:** accepted. 
- **F6 `G0/G2/G3`:** accepted. 
- **F7 reconstruction honesty:** accepted; no source-known requirement inference; no silent scope; no vision edit.

## Multi-agent review — Constraint Guardian responses

**Disposition after Constraint Guardian:** no explicit constraint violation in stated `proposal` wording; no `verified` claim; implementation remains `blocked` on S0-06 + `needs-human`/`blocked`. No new feature, no redesign, no optimization beyond requirements.

- **CG-OBJ-01 performance limits:** accepted; performance `unknown`/`TBD`; no invented metrics; no claim before real-device measurement; OS/device `TBD`; no heavy list/media; no accessibility verification claim. 
- **CG-OBJ-02 scalability/CQRS contract:** accepted; require existing S0-06 + transition table + ordering/idempotency + no-silent-drop + eventual-consistency semantics + contract retry/timeout + unknown fallback + `schema_version=1.0` + `assert_no_pii` + `VALIDATED` vs `DOCTOR_VALIDATED`; backend CQRS/outbox not claimed; no invented transitions; `blocked`. 
- **CG-OBJ-03 reliability/emergency:** accepted; no offline queue; no offline guarantee; contract error semantics required; **emergency cannot depend on successful backend to remain safe**; safe fallback + `EMERGENCY→SAMU 190` + doctor when safety cannot be determined; `SAMU 190` clinician-confirmed `needs-human`; no invented `197/198`; no clinical safe-routing claim; `NEEDS_CONFIRMATION` cannot be skipped; no auto-validation; `FAILED` manual retry. 
- **CG-OBJ-04 security/privacy:** accepted; no production/privacy `verified`; no real patient data; no PII/secrets/raw audio/patient images; no PII events/logs/fixtures/git/notes; **no PII local persistence beyond contract**; synthetic pseudonymous only; no real data on foreign platforms; `.env` not committed; no PII notes; HTTPS+JWT; SecureStore/Keychain not AsyncStorage; token `TBD`; no verified refresh/revocation/role; no verified secret scanning/no-PII CI; `assert_no_pii` upstream not proof; no production; `S0-11`; legal/INPDP `needs-human`; not legal advice. 
- **CG-OBJ-05 clinical human review:** accepted; no clinical sign-off by agent; `proposal`; `reviewed_by pending`; clinician wording; red-flag YAML signed; `KB-01`; `SAMU 190`; `DOCTOR_REVIEW→VALIDATED`; `DOCTOR_VALIDATED`; rejection semantics; `ADR-0004 proposal`; no promotion; `ADR-0005` Sprint 6 + G3 + first owner; no regression under-triage + red-flag recall; `needs-human`. 
- **CG-OBJ-06 maintainability:** accepted; `S0-06 blocked`; contract-first generated types + frozen mock + synthetic fixtures + contract tests; FSD public APIs + strict imports + Steiger; TDD red→green→refactor; no skipped tests without reason; coverage + safety non-regression; no tests invented; no hard-coded model; no clinical logic in mobile; producer/auditor + QA + clinical safety + legal/licence `needs-human`; no silent `verified`. 
- **CG-OBJ-07 operational cost:** accepted; `unknown`/`TBD`; no invented budgets/metrics; no real clinical traffic; no real scale; no real-device testing budget; no model training/promotion; no licensing cost claim; no paid scope added; no optimization beyond requirements.

## Multi-agent review — User Advocate responses

**Disposition after User Advocate:** no redesign; no new feature; no architecture change; no intent↔experience silently ignored; no `verified`. Implementation remains `blocked` on S0-06 + `needs-human`. User-facing strings are requirements, not invented copy; clinical wording `needs-human`.

- **UA-OBJ-01 transcript confirmation:** accepted; `NEEDS_CONFIRMATION` not skippable; explicit requirement + clarity; confirmation not clinical validation; unclear/unsafe transcript → human + safe fallback; no contradictory ready string; text-only provisional mapping requires S0-06. 
- **UA-OBJ-02 safe report wording inventory:** accepted; no contradictory strings; no diagnosis/all-clear; no `you have X`; no prescription/dosage; no invented clinical wording; complete user-facing inventory required; synthetic-only/no-real-patient/no-PII/not-medical-device/not-legal-advice clarity; no silent `verified`; `ADR-0004 proposal`. 
- **UA-OBJ-03 EMERGENCY:** accepted; `EMERGENCY` cannot be hidden; no contradictory all-clear/normal; safe fallback; safe when safety cannot be determined; no invented number/dialing; `SAMU 190` visible; `EMERGENCY→SAMU 190`; `SAMU 190` clinician-confirmed `needs-human`; no invented `197/198`; no backend-dependent hiding. 
- **UA-OBJ-04 FAILED retry:** accepted; no silent success; no diagnosis on error; no invented retry/backoff; contract values; partial results labeled; input/confirmed-state retention per contract; safe retry. 
- **UA-OBJ-05 NEEDS_REUPLOAD:** accepted; reason + next action from contract; no invented reasons; no silent clinical success; text-only slice uses safe contract fallback only; no real image; `ADR-0002 blocked`; no `NEG-05` claim. 
- **UA-OBJ-06 pending states:** accepted; `TRIAGE_RUNNING`/`REPORT_PENDING` clarity; no optimistic clinical success; no diagnosis while pending; no silent success; no invented timeout/performance; partial results labeled; safe `EMERGENCY`. 
- **UA-OBJ-07 auth/network/timeout/contract error:** accepted; user-facing safe copy requirement; no silent success; no diagnosis on error; no invented retry; no offline claim; no PII; safe fallback + doctor; no invented recovery; auth/refresh/role `TBD/needs-human`. 
- **UA-OBJ-08 abandonment/no CANCELLED:** accepted; no invented cancel; no `CANCELLED`; no silent drop; no silent clinical success; no clinical claim on abandonment; contract + explicit confirmation if destructive later. 
- **UA-OBJ-09 patient after DOCTOR_REVIEW/VALIDATED:** accepted; `VALIDATED only by doctor`; not diagnosis; no auto-validation; no invented outcome; rejection/correction not auto-`VALIDATED`; no silent success; no clinical claim; rejection semantics S0-06 + clinician. 
- **UA-OBJ-10 doctor skeleton:** accepted; no clinical logic in mobile; no invented wording; no PII; no auto-validation; no silent `verified`; `EMERGENCY` not hidden; partial/unknown safe; `DOCTOR_REVIEW→VALIDATED` contract; no production role `verified`. 
- **UA-OBJ-11 accessibility/cognitive load:** accepted; no invented accessibility verification; no gesture-only; ≥44pt/≥48dp; scalable text; reduced motion; labels; safe areas; one primary action; immediate feedback; no hidden `SAMU 190`/urgency; no contradictory strings; real-device measurement later. 
- **UA-OBJ-12 Derja/French/code-switch:** accepted; `i18n`; safe strings require clinician-reviewed target-language versions before real use; no invented translations; no clinical claim; no silent `verified`.
