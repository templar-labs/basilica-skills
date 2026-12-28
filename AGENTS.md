# AGENTS.md

This repository contains public, user-installable Templar agent skills.

## Structure

- Each installable skill is a directory under `skills/`.
- Each skill directory must contain `SKILL.md`.
- Root files such as `README.md` and `AGENTS.md` are metadata.
- Do not nest skills under `.claude/skills`, `plugins/`, or tool-specific paths.

## Skill Authoring Rules

- Keep skills user-facing and product-facing.
- Do not include internal developer-only workflow notes.
- Prefer current `tplr` CLI commands and flags over stale examples.
- Call out cost-bearing actions clearly.
- Include cleanup guidance for commands that create resources.
- Link to official Templar docs for longer workflows instead of duplicating them.

## Current Skills

- `templar-getting-started` covers product choice, access and GPU rental estimates.
- `templar-research` finds original publications and checks experimental claims.
- `use-basilica` covers operations with the Templar CLI and Python SDK. Preserve this directory name for the CLI installer.

Keep the skill names in `skills.sh.json` aligned with the installable directories.
