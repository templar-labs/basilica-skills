# Templar Skills

[Templar](https://www.tplr.ai/) is a research lab and infrastructure company.
We build the primitives that connect machines across the internet to train and serve AI.

| Skill | When to use it |
| --- | --- |
| [templar-getting-started](skills/templar-getting-started/SKILL.md) | Choose between compute, training and inference. Estimate the cost of a GPU rental before spending anything. |
| [templar-research](skills/templar-research/SKILL.md) | Trace an experimental result to its paper or technical report and check what the authors measured. |
| [use-basilica](skills/use-basilica/SKILL.md) | Operate Templar with the `tplr` CLI or Python SDK. Check current offers, run workloads and clean up resources. |

## Use the plugin

In a client that supports [Agent Plugins](https://agent-plugins.org/specification),
load the repository root containing [plugin.json](plugin.json). The client can
discover the skills and the public MCP server in [mcp.json](mcp.json).
Review the [agent instructions](AGENTS.md) before enabling tools.

For an MCP-only client, add `https://api.basilica.ai/mcp` using Streamable HTTP.
The anonymous tools cover product status, setup, pricing guidance and
research. They cannot read your account, rent hardware or spend credits.
Keep sensitive information out of tool requests.

## Install a skill

With Node.js and [the skills CLI](https://skills.sh/docs/cli), list the available skills and install the one you want.

```bash
npx skills add templar-labs/templar-skills --list
npx skills add templar-labs/templar-skills --skill templar-getting-started
```

Substitute `templar-research` or `use-basilica` to install another skill. The
first two guides work with public sources. Account operations can require
sign-in, and provisioning resources incurs charges.

If you already have the [Templar CLI](https://docs.tplr.ai/introduction/installation),
`tplr skills install` installs only the `use-basilica` operations guide.
Its original name keeps existing installations working. Use `npx skills add`
above for the onboarding and research guides.

## Try it

- “I already have model weights and want an HTTPS endpoint. What access do I need?”
- “I have a quote for four GPUs at $12 per hour in total. What would 90 minutes cost?”
- “Did PULSE reduce total training time or the data needed to synchronize weights?”

## Contributing

This repository distributes the `packages/skills/` component of Templar's
development monorepo. Public issues and patches are welcome here. Maintainers
carry accepted changes into the source before refreshing this mirror.
