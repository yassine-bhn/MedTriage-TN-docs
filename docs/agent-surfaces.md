# Agent surface map — MedTriage-TN

> Draft map produced by the `agent-hierarchy` skill. **Not machine-guarded** — this repository is
> not a git repository, so `agent-guard.mjs check`/`diff` cannot run against `git ls-files`.
> Wire the guard and run `check` before treating this as authoritative. `01-decisions.md` wins.
> `vision/` is unchanged. Product excluded per user definition ("each department" = all except Product).
> Status: `installed` = charter written; `planned` = roster row only.

## Roster

```roster
# id                                  class      status     authority
clinical-ai-ml/ml-builder            builder    installed  proposes
clinical-ai-ml/ml-reviewer           reviewer   installed  autonomous
big-data/data-engineer               builder    installed  proposes
big-data/data-reviewer               reviewer   installed  autonomous
development/development-builder       builder    installed  proposes
development/development-reviewer      reviewer   installed  autonomous
qa-devops-docs/steward               builder    installed  proposes
qa-devops-docs/reviewer              reviewer   installed  autonomous
clinical-safety-compliance/safety-reviewer  reviewer   installed  autonomous
```

## Surfaces (globs; later lines win; `!` excludes)

```surface:clinical-ai-ml/ml-builder
departments/clinical-ai-ml/**
!departments/clinical-ai-ml/**/__pycache__/**
!departments/clinical-ai-ml/**/*.pyc
```

```surface:clinical-ai-ml/ml-reviewer
# read-only — no write surface
```

```surface:big-data/data-engineer
departments/big-data/**
!departments/big-data/**/__pycache__/**
!departments/big-data/**/*.pyc
!departments/big-data/metriage_data.egg-info/**
!departments/big-data/logs/**
!departments/big-data/outputs/**
!departments/big-data/secrets/**
!departments/big-data/backups/**
!departments/big-data/data/raw/**
!departments/big-data/data/rejected/**
```

```surface:big-data/data-reviewer
# read-only — no write surface
```

```surface:development/development-builder
departments/development/**
!departments/development/secrets/**
!departments/development/backups/**
!departments/development/logs/**
!departments/development/**/__pycache__/**
!departments/development/**/*.pyc
```

```surface:development/development-reviewer
# read-only — no write surface
```

```surface:qa-devops-docs/steward
departments/qa-devops-docs/**
_project/**
docs/**
.opencode/agents/**
AGENTS.md
00-project-overview.md
01-decisions.md
```

```surface:qa-devops-docs/reviewer
# read-only — no write surface
```

```surface:clinical-safety-compliance/safety-reviewer
# read-only — no write surface
```

## Producer / auditor pairs

| Producer | Audited by |
|---|---|
| `clinical-ai-ml/ml-builder` | `clinical-ai-ml/ml-reviewer`, `clinical-safety-compliance/safety-reviewer` |
| `big-data/data-engineer` | `big-data/data-reviewer`, `clinical-safety-compliance/safety-reviewer` |
| `development/development-builder` | `development/development-reviewer`, `clinical-safety-compliance/safety-reviewer` |
| `qa-devops-docs/steward` | `qa-devops-docs/reviewer` |
| `clinical-safety-compliance/safety-reviewer` | none (human `needs-human` / clinician / legal / INPDP / owner) |

## Source of truth (one file owns each class of fact; others derive)

| Fact | Owned by | Surface owner |
|---|---|---|
| Decisions / precedence | `01-decisions.md` | `qa-devops-docs/steward` (draft only; `needs-human` resolves) |
| Agent conventions | `AGENTS.md` | `qa-devops-docs/steward` |
| Project overview | `00-project-overview.md` | `qa-devops-docs/steward` |
| Datasets (source) | `vision/datasets.md` | read-only, **never edited** |
| Models (source) | `vision/models.md` | read-only, **never edited** |
| Med vision | `vision/med.md` | read-only, **never edited** |
| Red-flag / fusion / wording | `docs/adr/ADR-0004.md` | `clinical-ai-ml` drafts; `clinical-safety-compliance` audits; clinician signs |
| Promotion gate | `docs/adr/ADR-0005.md` | human owner + `clinical-ai-ml/ml-reviewer` |
| Data protection | `docs/adr/ADR-0006.md` | legal `needs-human` |
| `DATASETS.md`/`MODELS.md` format | steward | `qa-devops-docs/steward` (format only; `vision/` source unchanged) |
| `_project/` registers | `_project/registers/*` | `qa-devops-docs/steward` (append-only; orchestrator applies) |
| Clinical validity | `clinical-safety-compliance/safety-reviewer` + clinician | read-only reviewer + human `needs-human` |

## Class-2 / class-3 outputs (no agent publishes)

- **Class 2 (admin-UI/DB content):** OpenAPI frozen contract + mock, model registry, `model_versions`, promotion log — agents stage to files; a human publishes.
- **Class 3 (external platforms):** SAMU 190 confirmation, gated model access, licence approval, store submission, release, `HF` push, Word deliverable — agents stage + version; human performs the act.

## Shared / cross-cutting notes

- `feat-departement-clinical-safety-compilance` keeps its existing typo (not renamed).
- `Product` excluded from this map per user definition; product owns features + releases.
- `vision/` is never edited by any agent.
- `01-decisions.md` wins on any conflict.
- No agent is a clinician or lawyer; clinical/legal correctness is `needs-human`.
- No real patient data; no PII/secrets/raw audio/patient images; no diagnosis.
- Guard: install `scripts/agent-guard.mjs` and run `check`/`diff` before relying on this map.

## Day-one checklist (agent-hierarchy)

- [ ] Every tracked path has exactly one owner; `check` passes (blocked: no git repo)
- [ ] No catch-all glob anywhere in the map (note `departments/<dept>/**` is one owner per department; acceptable only with guard)
- [ ] Guard runs in CI, not just locally — not wired
- [x] Reviewers hold no `Edit`/`Write` in frontmatter
- [x] Every builder charter contains "never commit" and the six-section return contract
- [x] Producer/auditor pairs written down
- [x] Source-of-truth registry filled in for every fact that could drift
- [x] Class-2 and class-3 outputs identified, with "no agent publishes" stated
- [ ] Shared core: contract table written, and (A) or (B) from §11 chosen deliberately — N/A (single repo)
- [x] No agent count written in prose anywhere (this file lists roster rows, not a count)