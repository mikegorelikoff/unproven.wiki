![Unproven — Executable contracts for coding agents](https://raw.githubusercontent.com/mikegorelikoff/unproven/main/docs/assets/unproven.svg)

## Start with your own project

Give your agent a requirement in plain language. It connects the requirement to a source comment, checks the implementation and brings back an example you can inspect.

Open your project and paste this into your coding agent.

```text
Install Unproven in this project from https://github.com/mikegorelikoff/unproven.
Follow docs/install.md from that repository. Set it up locally for my coding agent,
preserve my project settings and dependencies, and run the demo in isolation.
Show me where the skill is installed and what the three checks found.
Do not commit or push.
```

[Check the installation](https://github.com/mikegorelikoff/unproven/wiki/Installation) · [Choose your first task](https://github.com/mikegorelikoff/unproven/wiki/Agent-prompts)

## Follow a single requirement

A customer has seven days to respond. Your agent finds code that only gives them six. The fastest way to understand the difference is to look at day zero.

| Step | Evidence to ask for |
| --- | --- |
| [Read the spec](https://github.com/mikegorelikoff/unproven/wiki/Contracts) | The exact sentence that says **seven** |
| [Find the failure](https://github.com/mikegorelikoff/unproven/wiki/Worked-examples) | Input 0, actual 6, expected 7 |
| [Recheck the fix](https://github.com/mikegorelikoff/unproven/wiki/Evidence) | The same rule, the corrected body and the integer range checked |
| [Review a change](https://github.com/mikegorelikoff/unproven/wiki/Troubleshooting) | A change from “exactly” to “at least” requires a new decision |

## Explore by task

- **Adding a feature?** [Copy a prompt for your existing spec workflow.](https://github.com/mikegorelikoff/unproven/wiki/Agent-prompts)
- **Working in Go, Java or another language?** [See what each adapter can check.](https://github.com/mikegorelikoff/unproven/wiki/Language-support)
- **Investigating a duplicate charge or event?** [Try a local example.](https://github.com/mikegorelikoff/unproven/wiki/Worked-examples)
- **Reviewing a report?** [Separate assumptions, observations and code evidence.](https://github.com/mikegorelikoff/unproven/wiki/Evidence)

For the executable protocol, see the [agent reference](https://github.com/mikegorelikoff/unproven/blob/main/docs/agents.md).
