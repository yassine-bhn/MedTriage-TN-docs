# Sprint 5 — React Native mobile (patient + doctor)

`reconstructed` · `proposal` · **nothing verified** · source `med.md` §6 + §10 + `[[Development]]` + `[[Clinical AI - ML]]`. 
**3-week**. **Mobile track** starts once **S0-06 mock API** exists. **Mobile track S5→S7.** 
Source totals `med.md` §6: **P0=61 · P1=18 · P2=13**; reconstructed subset, not complete; original `sprint-5-mobile-app.md` missing. 
**React Native + Expo; SDK55 `expo-av`→`expo-audio`.** No hard-coded model; no PII logs; no diagnosis; SAMU 190; no real patient. **DoR/DoD**. 

**Goal:** Patient + doctor app; voice + text triage; scan/upload imaging; transcript confirm; doctor review; emergency; attribution.

## Tickets (reconstructed; `S5-nn`; known IDs preserved)

### S5-01 · React Native + Expo scaffold + navigation + roles patient/doctor
`P0` · `3 SP` · `mobile`. **Needs S0-06.** 

### S5-02 · HTTPS + JWT + secure token storage + no PII logs
`P0` · `2 SP` · `mobile` `safety`. 

### S5-03 · **Voice recorder** (Expo `expo-audio`; SDK55 expo-av removed)
`P0` · `3 SP` · `mobile`. **no raw audio in logs/git; no real patient; volunteer local-only.** L1 scope lever recorded (voice P1 later). 

### S5-04 · **Transcript confirm/edit** (mandatory ASR; `NEEDS_CONFIRMATION`; patient confirms/edits)
`P0` · `2 SP` · `mobile` `safety`. 

### S5-05 · **Text fallback**
`P0` · `1 SP` · `mobile`. 

### S5-06 · **Scan / upload** imaging; image check; `NEEDS_REUPLOAD` + reason; no PII; no real patient
`P0` · `3 SP` · `mobile` `ml-vision`. 

### S5-07 · Case report UI (urgency; specialty; possible causes; follow-ups; **no diagnosis wording**; **SAMU 190**; emergency)
`P0` · `3 SP` · `mobile` `safety`. 

### S5-08 · Mobile app that scans + model retrains handoff `[[Big Data]]` `S5-08`
`P0` · `2 SP` · `mobile` `data-platform`. **S5-08** preserved. 

### S5-09 · Follow-up questions + answers
`P0` · `1 SP` · `mobile`. 

### S5-10 · Emergency / `EMERGENCY` + SAMU 190 + contacts 197/198
`P0` · `1 SP` · `mobile` `safety`. `needs-human` clinician-confirmed. 

### S5-11 · **Doctor view**: queue + validate/correct + rejection + `DOCTOR_REVIEW→VALIDATED` + signature `S5-11`
`P0` · `5 SP` · `mobile` `safety`. **S5-11** preserved; scope lever **L5** (viewer without window/level or side-by-side; recorded). `[[Clinical Safety Compliance]]`. 

### S5-12 · `NEEDS_REUPLOAD` + reason UX
`P0` · `1 SP` · `mobile`. 

### S5-13 · Grad-CAM heatmap display + limitation + no diagnosis
`P0` · `1 SP` · `mobile` `ml-vision`. 

### S5-14 · Calibrated confidence + low→human UX
`P0` · `1 SP` · `mobile` `safety`. 

### S5-15 · **Attribution** About screen `DATASETS §9` + model/dataset cards + wording
`P0` · `1 SP` · `mobile` `docs`. no PII. 

### S5-16 · App disclaimers: not medical device; not diagnosis; doctor in loop; no real patient; data protection
`P0` · `1 SP` · `mobile` `safety`. 

### S5-17 · States `NEEDS_CONFIRMATION/NEEDS_REUPLOAD/EMERGENCY/DOCTOR_REVIEW/VALIDATED/FAILED`
`P0` · `1 SP` · `mobile`. 

### S5-18 · `FAILED` + manual retry + partial results
`P1` · `1 SP` · `mobile`. 

### S5-19 · Offline behavior `unknown`/`TBD` + no PII
`P1` · `1 SP` · `mobile`. 

### S5-20 · Mobile OS + security hardening `unknown` `TBD`
`P1` · `1 SP`. 

### S5-P2 · optional stretches
`P2` · recorded. 

## Reconstruction notes
Original sprint-5 missing; **P0=61/P1=18/P2=13 source; subset; not verified.** Known **S5-08, S5-11** preserved; **S0-06**; **L1/L5**; SDK55 expo-audio; no PII; no diagnosis; SAMU 190 `needs-human`. 

---
*`[[Development]]` · `[[Clinical AI - ML]]` · `[[Clinical Safety Compliance]]`.*

**Mobile architecture = Feature-Sliced Design (FSD)** (ADR-0007; `01-decisions §13`): layers App→Processes(deprecated)→Pages→Widgets→Features→Entities→Shared; slices by business domain; segments ui/api/model/lib/config; import rule below-only; `@x`; public API; Steiger; incremental. **TDD tests mandatory** Jest/Vitest + React Native Testing Library + contract vs OpenAPI mock + coverage + safety non-regression.
