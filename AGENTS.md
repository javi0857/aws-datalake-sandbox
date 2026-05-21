# Agent Notes

- Repository currently contains planning docs and opencode scaffolding under `.opencode/`.
- There are no verified build/test/lint/typecheck commands yet; do not assume a stack or toolchain.
- Before making changes, first identify and follow the real source of truth once files are added: `README*`, manifests, CI workflows, and repo instruction files.
- If new project scaffolding is introduced, update this file immediately with exact runnable commands and any non-obvious workflow constraints.

## Runnable Commands

- List the agentic structure: `ls -R .opencode`
- Validate JSON syntax quickly: `python -m json.tool .opencode/opencode.json >/dev/null`

## Workflow Constraints

- After changing `.opencode/opencode.json`, agent files, or skills, restart opencode to reload config.
- Keep skill files at `.opencode/skills/<skill-name>/SKILL.md` (exact filename required).
