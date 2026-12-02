# Constraints

- `01-decisions.md` wins; `AGENTS.md` applies; `vision/` is unchanged; no source requirement is silently removed.
- Real doctor, real patients, real clinical data (user, 2026-12-02). `01-decisions.md` §1, §4, §5, §7.
- The doctor confirms the report. Wording: possible causes to discuss with a doctor / findings for the doctor to review. Always urgency + **SAMU 190** (police 197, civil protection 198). `EMERGENCY→SAMU 190`. `DOCTOR_REVIEW→VALIDATED`.
- **Rules before models**; deterministic red-flag YAML signed by the real doctor; no ML on that path; the rules override model output.
- Real medicines, real clinical pictures, and real chest X-rays are training data. `.env` and API tokens stay out of git.
- Record the licence stated by the source. Do not invent a licence name, a headcount, or a metric. S0-11.
- **Nothing hard-coded**; adapter + registry; slot names frozen in `01-decisions.md` §5 (`imaging`, `clinical_pictures`, `medicines`, `asr`, `image_quality_gate`, `burned_in_id_check`, `symptom_extractor`, `triage_router`, `conditions_ranker`).
- Deterministic fusion ADR-0004; ordered persisted state machine; idempotent; partial results valid; full audit; no silent drop; failed manual retry.
- **Promotion only Sprint 6 ADR-0005**; no promotion inside another sprint; no regression on under-triage + red-flag recall; calibration; metrics with 95% CI where applicable; first promotion owner is the treating doctor with Clinical AI; G3 >=1 promoted + >=1 rejected; `reviewed_by` is the doctor's signature.
- TDD mandatory; tests + green + >=1 review; contract tests vs frozen OpenAPI mock; `.env` out of git; docs/ADR/OpenAPI/Word current; safety non-regression.
- Reproducible data version + config + seed + command + environment + model_versions + pipeline_version + split protocol; not re-runnable => not registered.
- Do not refuse work because the data is real. Do not add lawsuit or legal-advice text. Do not commit `.env` or API tokens.
