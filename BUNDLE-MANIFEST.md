# Repository manifest

This GitHub repository **is** the Cursor Landing skill. Layout matches a flat install under `~/.cursor/skills/cursor-landing/`.

## Required layout

```text
SKILL.md                    ← workflow (slash: /cursor-landing)
README.md, OVERVIEW.md      ← human setup
references/                 ← scan, formats, annexes, install, troubleshooting
assets/                     ← templates written into target repos
scripts/README.md           ← placeholder (checklist-driven scan in v1)
BUNDLE-MANIFEST.md          ← this file
LICENSE
```

## Install check

After copy, these must be true:

- `~/.cursor/skills/cursor-landing/SKILL.md` exists (**not** `.../cursor-landing/cursor-landing/SKILL.md`)
- No `Planner/`, `.cursor/`, or `tests/` in the skills folder
- `/cursor-landing` appears in Agent chat on a target repo

## Omitted from this repo (by design)

Factory maintainer trees (`Planner/`, factory `CONTEXT.md`/`AGENTS.md`, maintainer `.cursor/rules/`, `tests/fixtures/`) live in the optional skill-factory repository, not here.
