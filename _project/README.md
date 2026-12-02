# `_project/` — shared workspace namespace

Shared across agent skills. Each skill that uses it owns one
subdirectory, named after itself.

**Exception:** `project-manager` predates this convention. It keeps
flat files at this root — `context/`, `registers/`, `plan/`,
`status/`, `state.md` — instead of a subdirectory.

Shared root files, like `tools.md`, are append-only. Any skill may
add an entry. No skill may rewrite another skill's entry.
