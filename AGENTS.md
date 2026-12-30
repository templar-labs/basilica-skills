# AGENTS.md

Templar Skills is a collection of public skills for AI agents.

## Using Templar

Choose a skill below based on the user's goal. If the public MCP server in
`mcp.json` is connected, use it for product status, setup, pricing guidance
and research. Send only public product or research filters. Never send
credentials, customer data or a private quote. Work out estimates locally
and state the assumptions.

Use the CLI or SDK for account operations. Check the selected account and
the user's authorization before provisioning, spending credits or deleting
resources. Confirm the resource ID and report any ongoing charges or
cleanup still needed.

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

Keep the [Agent Plugins](https://agent-plugins.org/specification) manifest
`plugin.json` and its public server configuration `mcp.json` at the root.
The plugin must work without embedded credentials or local setup scripts.
Keep the anonymous authentication declaration aligned with the tools the
public gateway actually exposes.
Keep the skill names in `skills.sh.json` aligned with the installable directories.
