# MedTriage-TN Mobile Walking Skeleton Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the minimal synthetic MedTriage-TN mobile walking skeleton after **S0-06** gate passes (frozen OpenAPI + mock + contract tests); `proposal`, nothing `verified`; if S0-06 is absent `blocked`; no clinical claims or real patient data.

**Architecture:** React Native + Expo SDK55 + Expo Router + Feature-Sliced Design; contract-first against frozen OpenAPI + S0-06 mock; TDD red→green→refactor; no clinical logic in mobile; no hard-coded model; safe non-diagnostic wording; `EMERGENCY→SAMU 190`; `DOCTOR_REVIEW→VALIDATED` only by doctor.

**Tech Stack:** React Native + **Expo SDK55** + `expo-audio` (reserved, not used in first slice) + TypeScript + Expo Router + **Jest + React Native Testing Library** + contract tests vs frozen OpenAPI mock; **HTTPS + JWT**; SecureStore/Keychain; no AsyncStorage tokens. `01-decisions.md` wins. (`Jest` chosen over `Vitest` for RN; `--runInBand` is Jest-specific.)

**Spec:** `docs/superpowers/specs/2026-11-30-medtriage-tn-mobile-walking-skeleton.md`

## Global Constraints

- `proposal`, nothing `verified`; `01-decisions.md` wins → `vision/datasets.md` → `vision/models.md` → `vision/med.md`; `vision/` unchanged. 
- Study/demo prototype; **not a medical device; no clinical deployment; no real patient data v1; synthetic-only**; no PII; no secrets; `.env` not committed; no raw audio; no patient images; no PII in events/logs/git/fixtures; no real data on foreign platforms; not legal advice. 
- **Never diagnosis**; no prescriptions/dosages v1; wording only **“possible causes to discuss with a doctor”** / **“findings for the doctor to review”**; never “you have X”; always urgency + emergency number. 
- **Doctor always in loop**; `DOCTOR_REVIEW→VALIDATED`; only doctor can `VALIDATED`; `DOCTOR_VALIDATED` emitted only upstream after doctor; no auto-validation; no silent success; no silent drop; no silent `verified`. 
- **Rules before models**; deterministic clinician-reviewed red-flag YAML; no ML override; `reviewed_by pending→signed`; `SAMU 190` configurable clinician-confirmed `needs-human`; `EMERGENCY→SAMU 190`; `EMERGENCY cannot be hidden`; no invented `197/198`; no clinical safe-routing claim. 
- `SAMU 190` cannot depend on successful backend to remain safe; safe fallback + `EMERGENCY→SAMU 190` + doctor when safety cannot be determined; unknown version/state never hides `EMERGENCY`, clears SAMU, satisfies `NEEDS_CONFIRMATION`, or auto-validates. 
- `NEEDS_CONFIRMATION` cannot be skipped; transcript confirmation is not clinical validation; no invented transitions; `schema_version=1.0`; `assert_no_pii`; no invented retry counts/backoff; contract values; no invented cancel; no `CANCELLED`. 
- `NEEDS_REUPLOAD` + reason; `FAILED` + manual retry; partial results valid; no diagnosis on error; no optimistic clinical success; no silent success. 
- `CREATED`, `INPUT_READY`, `ASR_RUNNING`, `NEEDS_CONFIRMATION`, `TRIAGE_RUNNING`, `IMAGING_RUNNING`, `NEEDS_REUPLOAD`, `EMERGENCY`, `REPORT_PENDING`, `REPORT_READY`, `DOCTOR_REVIEW`, `VALIDATED`, `FAILED`; full transitions consumed from contract. 
- Patient + doctor; **S0-06**; no admin-ML in first slice; `S5-08`, `S5-09`, `S5-13`, `S5-14`, `S5-19`, `S5-20`, real `S5-03`, scan/upload imaging, real API swap, clinical sign-off deferred. 
- **FSD:** `app`, `pages`, `features`, `entities`, `shared`; no `processes`; `widgets` avoided; public API per slice; strictly-lower-layer imports; `@x`; no business logic in views; no clinical logic in mobile; no model names; no secrets. 
- **TDD mandatory:** no production code without a failing test first; watch test fail for expected reason; minimal green; no skipped tests without reason; no tests invented as passed; coverage gate; contract vs frozen OpenAPI + S0-06 mock; safety non-regression; no regression under-triage + red-flag recall. **Jest** pinned; `--runInBand` Jest-only. 
- Accessibility: one primary action per screen; no gesture-only; no hover; ≥44pt iOS / ≥48dp Android; scalable text; labels; safe areas; reduced motion; immediate feedback; no hidden `SAMU 190`/urgency; no contradictory strings; no invented verification; no `ScrollView` for lists; no index keys; no inline render; no JS-only animation; no console logs; no sensitive logs. 
- iOS + Android via Expo; release OS/devices `unknown`/`TBD`; phone-first; tablet `unknown`; no hardware claim. Offline `unknown`; first slice network-required; no offline queue; no offline guarantee; `S5-19` `unknown`; `S5-20` `TBD`. 
- HTTPS + JWT; SecureStore/Keychain not AsyncStorage; no verified refresh/revocation/role; token storage `TBD`; no PII in logs; no PII local persistence beyond contract; no PII notes; no production. 
- `ADR-0002 blocked`; `ADR-0004 proposal`; `ADR-0005` promotion only Sprint 6 + `G3` + first promotion owner + no regression; no promotion; no hard-coded model; `G0/G2/G3 needs-human`. 
- `S0-09`, `S0-11`, clinical wording, signed red-flag YAML, `KB-01`, `SAMU 190`, `NEG-05`, licence + attribution, Tunisian **Organic Law No. 2004-63** + **INPDP** + sensitive health + cross-border, `needs-human`; no invented clinical/legal/licence/provenance/metrics/headcount; no legal advice. 
- Producer/auditor separation; `multi-agent-brainstorming` **APPROVED for review only**; clinical safety + QA before merge; **no commits/push/PR/publish** in this planning artifact; no silent scope `SC#`. 
- No implementation started; **S0-06 hard blocker**; no invented contract; no clinical/legal clearance.

## Review Focus

The five inputs/failure modes most likely to bite a person; each has a test in the owning task.

1. **Unknown schema version/state + `EMERGENCY`:** `EMERGENCY` cannot be hidden; no silent normal report; safe fallback + `EMERGENCY→SAMU 190` + doctor; no invented number; `NEEDS_CONFIRMATION` cannot be satisfied by unknown; no auto-`VALIDATED`.
2. **`SAMU 190` absent/unverified + backend/network failure:** no invented `197/198`; no auto-dial/safe-routing claim; `SAMU 190` remains visible + `needs-human`; emergency not hidden by contract/network/unknown; safe fallback + doctor; no silent success.
3. **Transcript `NEEDS_CONFIRMATION` + unclear/unsafe transcript:** cannot be skipped; confirmation is not clinical validation; unclear/unsafe → human + safe fallback; no contradictory ready string; text fallback always available; no silent clinical success.
4. **`FAILED` + `NEEDS_REUPLOAD` + network/timeout/auth/contract errors + abandonment:** no silent success; no diagnosis on error; no invented retry/backoff; partial results labeled; no invented reasons; no invented cancel/`CANCELLED`; no silent drop; no clinical conclusion on error.
5. **Doctor rejection/correction + `DOCTOR_REVIEW→VALIDATED` + `DOCTOR_VALIDATED`:** no auto-validation; rejection not `VALIDATED`; no invented outcome; contract + clinician semantics; `VALIDATED` only by doctor; `VALIDATED` not diagnosis; no silent `verified`.

## File structure

Created only after Task 1 passes. Existing `departments/development/mobile` is empty.

- `departments/development/mobile/package.json` — Expo app scripts/deps; no secrets. 
- `departments/development/mobile/tsconfig.json`, `departments/development/mobile/app.json`, `departments/development/mobile/babel.config.js`, `departments/development/mobile/jest.config.js`, `departments/development/mobile/.gitignore`. 
- `departments/development/mobile/app/_layout.tsx`, `departments/development/mobile/app/index.tsx`, `departments/development/mobile/app/providers.tsx`, `departments/development/mobile/app/(patient)/...`, `departments/development/mobile/app/(doctor)/...` — **single FSD `app` layer + Expo Router root `app/`**; routes/providers/styles/error boundary only; no separate `src/app`; no duplicate app-layer. 
- `departments/development/mobile/src/pages/patient-start/...`, `patient-transcript/...`, `patient-report/...`, `patient-emergency/...`, `patient-failed/...`, `patient-reupload/...`, `doctor-queue/...`, `doctor-review/...`, `disclaimers/...`, `attribution/...`. 
- `departments/development/mobile/src/features/submit-text-case/...`, `confirm-transcript/...`, `request-retry/...`, `open-emergency/...`, `review-case/...`. 
- `departments/development/mobile/src/entities/user/...`, `case/...`, `transcript/...`, `report/...`, `review/...`. 
- `departments/development/mobile/src/shared/api/...`, `auth/...`, `config/...`, `i18n/...`, `routes/...`, `ui/...`, `lib/...`. 
- `departments/development/mobile/src/**/__tests__/**` co-located tests. 
- `departments/development/mobile/contracts/` — **consume** S0-06 contract, no generated contract invented; generated types output if tooling exists. 
- `departments/development/mobile/__mocks__/synthetic/` — synthetic pseudonymous fixtures only; no PII/raw audio/patient images.

No backend CQRS files in this plan; no contract creation inside mobile unless Task 1 is separately unblocked as S0-06; no model files.

---

### Task 1: S0-06 contract gate

**Files:**
- Modify: none (gate only).
- Test: `departments/development/mobile/contracts/__tests__/s0-06-contract.test.ts` (created in Task 2 only after Task 1 passes; not created now).

**Interfaces:**
- Consumes: existing **S0-06 frozen OpenAPI + mock** artifact; no invented location/content. 
- Produces: confirmed S0-06 artifact location + transition table + `schema_version=1.0` + `assert_no_pii` + synthetic fixtures + no PII + `DOCTOR_REVIEW→VALIDATED` restriction + `VALIDATED` vs `DOCTOR_VALIDATED` + rejection semantics + no-silent-drop + ordering/idempotency + contract retry/timeout + unknown version/state fallback + `EMERGENCY→SAMU 190` + `NEEDS_CONFIRMATION` cannot be skipped.

- [ ] **Step 1: Locate S0-06**

Run repository search for `S0-06`, `schema_version`, `assert_no_pii`, frozen OpenAPI, S0-06 mock, synthetic fixtures. **Expected:** actual artifact found; no invented path/content. **If absent, `blocked`, mobile does not start.** 

- [ ] **Step 2: Verify contract scope**

Open artifact. **Expected:** `schema_version=1.0`, `assert_no_pii`, no PII/raw audio/patient images/secrets, synthetic pseudonymous fixtures, no real patient data, no hard-coded model, no PII in events/logs, no silent drop, full `CREATED…VALIDATED` + `FAILED` + `NEEDS_REUPLOAD` + `NEEDS_CONFIRMATION` + `EMERGENCY`, transition table, unknown version/state safe fallback, `EMERGENCY→SAMU 190`, `DOCTOR_REVIEW→VALIDATED`, `DOCTOR_VALIDATED`, doctor-only restriction, rejection semantics, `NEEDS_CONFIRMATION` cannot be skipped, no invented cancel. **If anything missing, `blocked`.** 

- [ ] **Step 3: Verify mock**

Run S0-06 mock contract checks against synthetic fixtures. **Expected:** contract tests available/pass; no tests invented; no clinical/legal/licence `verified`. **If mock absent/failing, `blocked`.** 

- [ ] **Step 4: Record provenance**

Add a note in implementation notes only (not `_project` append-only rewrite) citing artifact path + source; no invented `EV#`. **Expected:** `proposal`, not `verified`. 

### Task 2: Expo + FSD scaffold + TDD + contract test harness

**Files:**
- Create: `departments/development/mobile/package.json`, `tsconfig.json`, `app.json`, `babel.config.js`, `jest.config.js`, `.gitignore`, `app/_layout.tsx`, `app/index.tsx`, `app/providers.tsx`, `src/shared/routes/index.ts`, `src/shared/ui/index.ts`, `src/shared/api/index.ts`, `src/shared/config/index.ts`. 
- Create tests first: `src/shared/api/__tests__/contract.test.ts`, `app/__tests__/layout.test.tsx`, FSD import test. 

**Interfaces:**
- Consumes: S0-06 contract + mock location from Task 1. 
- Produces: app boots; routes registered; providers; `shared` public APIs; contract test harness reading synthetic fixtures; no secrets; no clinical logic.

- [ ] **Step 1: Write failing contract test**

Create `contract.test.ts`. Assertions: S0-06 frozen contract loads; `schema_version=1.0`; `assert_no_pii` true; synthetic no-PII fixtures; unknown `schema_version` → safe fallback + `EMERGENCY` cannot be hidden + `SAMU 190` + doctor + `NEEDS_CONFIRMATION` not satisfied + no auto-`VALIDATED`; mock responses do not include real patient data. 

- [ ] **Step 2: Run to verify red**

Run `npm test -- contract.test.ts --runInBand`. **Expected:** FAIL because scaffold/contract loader not implemented. 

- [ ] **Step 3: Implement minimal scaffold + contract loader**

Create files; `loadSyntheticCase` reads contract fixture only; no model names; no secrets; no clinical logic. 

- [ ] **Step 4: Run to verify green**

Run `npm test -- contract.test.ts --runInBand`. **Expected:** PASS. Run `npx expo doctor`. **Expected:** no blocking errors; `CI green` before merge; no PII/secret scan violations. 

### Task 3: Safe wording + disclaimers + accessible shared UI

**Files:**
- Create: `src/shared/lib/safeWording.ts`, `src/shared/i18n/index.ts`, `src/shared/ui/AppText.tsx`, `src/shared/ui/Button.tsx`, `src/shared/ui/Disclaimer.tsx`, `src/pages/disclaimers/...`, `src/pages/attribution/...`. 
- Tests: `src/shared/lib/__tests__/safeWording.test.ts`, `src/shared/ui/__tests__/Button.test.tsx`, `src/shared/ui/__tests__/Disclaimer.test.tsx`. 

**Interfaces:**
- Consumes: `01-decisions` safe strings + `SAMU 190`. 
- Produces: `SAFE_COPY`, `NOT_MEDICAL_DEVICE`, `SYNTHETIC_ONLY`, `NO_REAL_PATIENT_DATA`, `NO_DIAGNOSIS`, `NO_PRESCRIPTION`, `POSSIBLE_CAUSES`, `FINDINGS_FOR_DOCTOR`, `URGENCY_SAMU`, `DOCTOR_REVIEW_NOT_DIAGNOSIS`, `ClinicalSafeText`. No invented translations; no clinician-`verified` wording; `needs-human`.

- [ ] **Step 1: Write failing safe-wording tests**

Assertions: exact `possible causes to discuss with a doctor`, exact `findings for the doctor to review`, never `you have X`, no prescription/dosage, no diagnosis, no medical-device claim, always urgency + emergency number, `SAMU 190`, `EMERGENCY`, no contradictory all-clear, no invented `197/198`, `reviewed_by pending`, synthetic-only/no real patient data/no PII, no production claim. 

- [ ] **Step 2: Write failing accessibility test**

Assertions: button role/label, ≥44pt/≥48dp, scalable text not fixed clipping, no gesture-only alternative required, safe area, reduced motion no blocking, no hidden emergency. 

- [ ] **Step 3: Run red**

Run `npm test -- safeWording.test.ts Button.test.tsx Disclaimer.test.tsx --runInBand`. **Expected:** FAIL missing modules/behavior. 

- [ ] **Step 4: Implement minimal safe UI + wording**

Use native controls; no clinical invention; no `console.log`; no PII; `reviewed_by pending`; `needs-human`. 

- [ ] **Step 5: Run green + full tests**

Run `npm test -- safeWording.test.ts Button.test.tsx Disclaimer.test.tsx --runInBand`; then `npm test -- --runInBand`. **Expected:** PASS; output no secrets/PII. 

### Task 4: Case + transcript contract mapping + `NEEDS_CONFIRMATION`

**Files:**
- Create: `src/entities/case/model.ts`, `src/entities/case/index.ts`, `src/entities/transcript/model.ts`, `src/entities/transcript/index.ts`, `src/features/submit-text-case/model.ts`, `src/features/confirm-transcript/model.ts`, `src/pages/patient-start/...`, `src/pages/patient-transcript/...`. 
- Tests first: `src/entities/case/__tests__/case.test.ts`, `src/entities/transcript/__tests__/transcript.test.ts`, `src/features/confirm-transcript/__tests__/confirmTranscript.test.ts`. 

**Interfaces:**
- Consumes S0-06 case/transcript DTOs. 
- Produces `mapCaseState`, `mapTranscript`, `confirmTranscript`, `cannotSkipNeedsConfirmation`, `unknownSafeFallback`. No clinical logic.

- [ ] **Step 1: Write failing `NEEDS_CONFIRMATION` tests**

Assertions: patient can edit synthetic transcript; confirmation required; cannot skip; `NEEDS_CONFIRMATION` cannot be satisfied by unknown version/state; unclear/unsafe → human + safe fallback; `NEEDS_CONFIRMATION` not clinical validation; text fallback always available; no silent success; no PII. 

- [ ] **Step 2: Write failing unknown-state test**

Unknown `schema_version` + `EMERGENCY` → safe fallback + `EMERGENCY→SAMU 190` + doctor; unknown does not clear `NEEDS_CONFIRMATION`, hide `EMERGENCY`, clear SAMU, or auto-validate. 

- [ ] **Step 3: Run red**

Run `npm test -- case.test.ts transcript.test.ts confirmTranscript.test.ts --runInBand`. **Expected:** FAIL. 

- [ ] **Step 4: Implement minimal mapping + screen**

Map only contract values; no invented transitions; no model names. 

- [ ] **Step 5: Run green**

Run same command; then `npm test -- --runInBand`. **Expected:** PASS. 

### Task 5: Emergency + safe SAMU fallback

**Files:**
- Create: `src/features/open-emergency/...`, `src/pages/patient-emergency/...`, `src/entities/report/emergency.ts`. 
- Tests first: `src/features/open-emergency/__tests__/openEmergency.test.ts`, `src/pages/patient-emergency/__tests__/Emergency.test.tsx`. 

**Interfaces:**
- Consumes contract `EMERGENCY`, `SAMU 190` config. 
- Produces `showEmergency`, `emergencyCannotBeHidden`, `samuFallback`, `emergencySafeOnUnknown`, `emergencySafeOnNetworkFailure`. No invented `197/198`.

- [ ] **Step 1: Write failing `EMERGENCY` test**

Assertions `EMERGENCY cannot be hidden`; `EMERGENCY→SAMU 190`; `SAMU 190` visible; urgency; no contradictory all-clear/normal; no auto-dial claim; no invented number. 

- [ ] **Step 2: Write failing safe-on-failure test**

Contract error + network error + unknown version/state + backend unavailable + `SAMU 190` config absent → emergency cannot be hidden; safe fallback + `EMERGENCY→SAMU 190` + doctor; no silent normal; no silent success; `SAMU 190 needs-human`; no clinical safe-routing claim. 

- [ ] **Step 3: Run red**

Run `npm test -- openEmergency.test.ts Emergency.test.tsx --runInBand`. **Expected:** FAIL. 

- [ ] **Step 4: Implement minimal emergency screen**

No dismissal hiding `EMERGENCY`; no invented `197/198`; no diagnosis; no clinical claim; no backend-dependent hiding. 

- [ ] **Step 5: Run green + full tests**

Run same; then `npm test -- --runInBand`. **Expected:** PASS. 

### Task 6: Safe report shell + doctor review

**Files:**
- Create `src/entities/report/...`, `src/entities/review/...`, `src/features/review-case/...`, `src/pages/patient-report/...`, `src/pages/doctor-queue/...`, `src/pages/doctor-review/...`. 
- Tests first `report.test.ts`, `review.test.ts`, `PatientReport.test.tsx`, `DoctorQueue.test.tsx`, `DoctorReview.test.tsx`. 

**Interfaces:**
- Consumes contract `REPORT_PENDING`, `REPORT_READY`, `DOCTOR_REVIEW`, `VALIDATED`, `DOCTOR_VALIDATED`. 
- Produces `mapReport`, `doctorOnlyValidated`, `doctorRejection`, `notDiagnosis`, `notPrescription`, `noSilentValidated`. No clinical logic in mobile.

- [ ] **Step 1: Write failing report tests**

Assertions no diagnosis; no `you have X`; no prescription/dosage; only `possible causes...` / `findings...`; urgency + `SAMU 190`; no optimistic clinical success; no silent `verified`; partial results labeled; no clinical conclusion on error; pending not diagnosis. 

- [ ] **Step 2: Write failing doctor tests**

`DOCTOR_REVIEW` requires doctor; only doctor `VALIDATED`; no auto-`VALIDATED`; rejection/correction not `VALIDATED`; `DOCTOR_VALIDATED` upstream only; no invented rejection state; no PII; no clinical logic in mobile; no production role `verified`. 

- [ ] **Step 3: Run red**

Run `npm test -- report.test.ts review.test.ts PatientReport.test.tsx DoctorQueue.test.tsx DoctorReview.test.tsx --runInBand`. **Expected:** FAIL. 

- [ ] **Step 4: Implement minimal safe report + doctor skeleton**

No invented wording; no clinical claim; no `CANCELLED`. 

- [ ] **Step 5: Run green + full tests**

Run same; then `npm test -- --runInBand`. **Expected:** PASS. 

### Task 7: `FAILED` + `NEEDS_REUPLOAD` + network/auth/contract error UX

**Files:**
- Create `src/features/request-retry/...`, `src/pages/patient-failed/...`, `src/pages/patient-reupload/...`, `src/shared/api/errors.ts`, `src/shared/lib/...`. 
- Tests first `failedRetry.test.ts`, `needsReupload.test.ts`, `apiErrors.test.ts`. 

**Interfaces:**
- Consumes contract `FAILED`, `NEEDS_REUPLOAD`, retry/timeout values, error codes. 
- Produces `failedManualRetry`, `noSilentSuccess`, `noDiagnosisOnError`, `partialResults`, `needsReuploadReason`, `noInventedReasons`, `noOfflineClaim`, `noPII`. No invented retry/backoff.

- [ ] **Step 1: Write failing `FAILED` tests**

Assertions no silent success; no diagnosis on error; no invented retry counts/backoff; contract values; partial results labeled; safe retry; no clinical conclusion. 

- [ ] **Step 2: Write failing `NEEDS_REUPLOAD` test**

Reason + next action from contract; no invented reasons; no silent clinical success; no real image; no `ADR-0002` claim. 

- [ ] **Step 3: Write failing API error test**

Auth expiry/network/timeout/contract error/unknown safe; no silent success; no PII; no offline claim; no invented recovery; no contradictory strings; safe `EMERGENCY` cannot be hidden. 

- [ ] **Step 4: Run red**

Run `npm test -- failedRetry.test.ts needsReupload.test.ts apiErrors.test.ts --runInBand`. **Expected:** FAIL. 

- [ ] **Step 5: Implement minimal error states**

No invented copy; clinical wording `needs-human`; no production. 

- [ ] **Step 6: Run green + full tests**

Run same; then `npm test -- --runInBand`. **Expected:** PASS. 

### Task 8: Safety non-regression + QA + human gates

**Files:**
- Create `src/**/__tests__/safety-non-regression.test.ts`, `departments/development/mobile/docs/QA-CHECKLIST.md`, `departments/development/mobile/docs/NEEDS-HUMAN.md`. 
- No clinical/legal/licence `verified`. 

**Interfaces:**
- Consumes Tasks 1–7. 
- Produces safety/accessibility/no-PII checks + `needs-human` list + no promotion.

- [ ] **Step 1: Write failing safety test**

Assertions rules before models; no diagnosis; no prescriptions; no real patient data; no PII/secrets/raw audio/patient images; no hard-coded model; no silent success/drop/verified; `EMERGENCY`; `SAMU 190`; `NEEDS_CONFIRMATION`; `DOCTOR_REVIEW→VALIDATED`; `DOCTOR_VALIDATED`; no regression under-triage + red-flag recall; no promotion. 

- [ ] **Step 2: Run red**

Run `npm test -- safety-non-regression.test.ts --runInBand`. **Expected:** FAIL until checks added. 

- [ ] **Step 3: Implement checks + docs**

No invented metrics; no `verified`; `proposal`. 

- [ ] **Step 4: Run full verification**

Run `npm test -- --runInBand`, `npx expo doctor`, no-PII/no-secret scan. **Expected:** PASS. `CI green` before merge; no skipped tests without reason. 

- [ ] **Step 5: Human review gate**

Clinical safety + QA + legal/licence `needs-human`; clinician wording + red-flag YAML + `KB-01` + `reviewed_by` + `SAMU 190`; `S0-11`; `ADR-0002/0004/0005`; `G0/G2/G3`; no clinical sign-off by agent; no promotion; no real patient data. **Stop.** No commits/push/PR/publish.

## Spec coverage self-review

- Understanding/Assumptions/Non-goals: header + constraints; no real patient data/no PII/no diagnosis/no production. Task 8.
- Approach A: Task 1 + minimal synthetic text + doctor skeleton; deferred voice/imaging/offline/OS/retraining. Task 8.
- Architecture FSD + Expo + CQRS boundary + no hard-coded model + no secrets: Task 2 + FSD checks. 
- Data flow states + `NEEDS_CONFIRMATION` + `DOCTOR_REVIEW→VALIDATED` + `EMERGENCY→SAMU 190` + `NEEDS_REUPLOAD` + `FAILED` + partial + no silent success/drop + no invented transitions + safe unknown + `DOCTOR_VALIDATED` + `VALIDATED` only doctor: Tasks 4–7. Review Focus.
- Safe wording + no diagnosis + no prescription + urgency + `SAMU 190` + not medical device + no real patient + synthetic + no silent verified + no invented clinical/legal/licence + `reviewed_by` + `ADR-0004 proposal`: Tasks 3 + 8. 
- API/security HTTPS+JWT + SecureStore + no AsyncStorage + no PII logs + no PII local persistence + `schema_version=1.0` + `assert_no_pii` + no hard-coded model + no production + no verified refresh/revocation/role + no silent drop: Tasks 1 + 2 + 8. 
- Error handling no optimistic clinical success + no diagnosis on error + contract retry + no invented retry + `FAILED` + `NEEDS_REUPLOAD` + no silent success + no offline claim + no invented cancel + `EMERGENCY` safe: Tasks 4–8. 
- Mobile checkpoint + accessibility + no gesture-only + targets + scalable text + safe areas + reduced motion + no hidden emergency + no invented verification + no real-device claim: Tasks 3 + 8. `S5-19/20` deferred. 
- Non-functional performance `unknown`; scale contract-first no clinical claim; security/privacy; reliability; maintenance; cost `unknown`; no invented metrics; no promotion; `needs-human`. Tasks 8. 
- Testing TDD + RNTL + contract + safety + no tests invented + no skipped without reason + coverage + real-device later. Tasks 2–8. 
- `S0-06`, `S0-09`, `S0-11`, `SAMU 190`, `KB-01`, `reviewed_by`, `ADR-0002`, `ADR-0004`, `ADR-0005`, `NEG-05`, `G0/G2/G3`, `S5-*`, `ADR-0006`, Tunisian `needs-human`, no silent `verified`, no silent `SC#`. Blocked section + Task 8. 
- Multi-agent objections not silently ignored; accepted dispositions retained. 

## Step scan

No vague `handle edge cases`, no invented clinical values, no invented translations, no invented retry/backoff, no invented `197/198`, no invented `CANCELLED`, no invented contract path/content, no `TBD` used as silent clearance. Unknown contract values remain blocked, not placeholders. No production code in this planning artifact. 

## Type consistency

`CREATED`, `INPUT_READY`, `ASR_RUNNING`, `NEEDS_CONFIRMATION`, `TRIAGE_RUNNING`, `IMAGING_RUNNING`, `NEEDS_REUPLOAD`, `EMERGENCY`, `REPORT_PENDING`, `REPORT_READY`, `DOCTOR_REVIEW`, `VALIDATED`, `FAILED`; `DOCTOR_REVIEW→VALIDATED`; `DOCTOR_VALIDATED`; `EMERGENCY→SAMU 190`; `SAMU 190`; `schema_version=1.0`; `assert_no_pii`; `subject_id`, `case_id`, `doctor_id` pseudonymous if contract supplies; no `patient_id`, `mrn`, `email`, `phone`, `name`, `address`, `dob`; no `CANCELLED`. Names in later tasks match earlier tasks. 

## DoR / DoD

**DoR:** clear testable requirement; dependencies known or mocked; **S0-06 passed**; `schema_version=1.0`; `assert_no_pii`; synthetic no-PII; no real patient data; no clinical invention; **data/licence known** (`S0-11` `blocked` unless resolved `needs-human`); `reviewed_by` status honest; no hard-coded model; task sized ≤8 SP (no invented SP); no silent scope; safety `needs-human` identified. 

**DoD:** acceptance met + demo; TDD red→green→refactor; no skipped tests without reason; no tests invented; `npm test -- --runInBand` green; contract tests vs S0-06 mock; safety non-regression (no regression under-triage + red-flag recall); `npx expo doctor`; no-PII/no-secret scan; **CI green** (not claimed now; `CI details TBD`); **≥1 review** + producer/auditor; clinical safety + QA review; docs current + `01-decisions`/`ADR`/OpenAPI current; `S0-11` attribution; no secrets/PII/raw audio/patient images; no silent `verified`; no silent scope; no promotion; `01-decisions` wins. 

## Execution handoff

**Implementation blocked on S0-06.** No execution method should be chosen until Task 1 passes, safety `needs-human` gates are resolved where required, and user reviews this plan. 

No user execution method has already been supplied in this session.

**Plan complete and saved to `docs/superpowers/plans/2026-11-30-medtriage-tn-mobile-walking-skeleton.md`. Please review the plan. Which execution approach would you prefer?**

- **Subagent-driven** - A fresh subagent implements each task and a fresh reviewer checks it before the next one starts, then a whole-branch review at the end. Most thorough; costs a fresh context per task and per review. **Recommended because this is high-risk clinical-safety mobile work, TDD/no-silent-verified is mandatory, safety non-regression and no-PII cannot regress, and producer/auditor separation is required.**
- **Native** - I implement every task myself in this session, the way this harness runs work, then one fresh reviewer on the most capable model checks the whole branch. Cheapest and fastest; no independent review until the end. 

**If Subagent-driven chosen:** REQUIRED SUB-SKILL: Use `superpowers:subagent-driven-development` (`subagent-driven-development` in this harness). 
**If Native chosen:** REQUIRED SUB-SKILL: Use `superpowers:executing-plans` (`executing-plans` in this harness). 

Does the plan capture what you want, and which approach should we use? **Even then, implementation remains `blocked` until Task 1 S0-06 passes and `needs-human` gates are resolved.** No commits/push/PR/publish. 
