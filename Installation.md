## Give your agent one prompt

Start in the root of your application. Your agent needs access to its files and a terminal. The local setup targets macOS and Linux, using Git, uv and Python 3.13 for the checker. The application can use another language.

```text
Install Unproven in this project from https://github.com/mikegorelikoff/unproven.
Follow docs/install.md from that repository. Set it up locally for my coding agent,
preserve my project settings and dependencies, and run the demo in isolation.
Show me where the skill is installed and what the three checks found.
Do not commit or push.
```

## What should change?

| Location | Purpose |
| --- | --- |
| `.unproven/tool/` | A local checkout with an isolated Python environment |
| `.agents/skills/unproven` | Project skill link when using [Codex](https://developers.openai.com/codex/skills/) |
| `.claude/skills/unproven` | Project skill link when using [Claude Code](https://code.claude.com/docs/en/skills) |
| Local Git exclusions | Keep the installation and private reports out of the usual Git status output |

The agent should create only the relevant client link. Existing instructions, application dependencies and unrelated skills should be intact. Keep source snapshots local. The [agent runbook](https://github.com/mikegorelikoff/unproven/blob/main/docs/install.md) explains the exact steps.

## Verify the result

Expect a local path, a revision and three outcomes. The demo catches six days instead of seven, verifies a repair under the original rule and detects a weaker rule. It exercises a disposable example. Your application still needs its own check.

Start a fresh agent session in the project and ask this.

```text
Find the local Unproven skill and show me the file you loaded.
Read our spec and suggest one small requirement we can check.
Explain what evidence it needs. Keep my working tree unchanged.
```

If discovery fails, ask the agent to read `.unproven/tool/skills/unproven/SKILL.md` and `.unproven/tool/docs/install.md`. This also works for clients that can read files and run tools without native skill discovery.

## Update or remove

```text
Check whether the local Unproven checkout is clean and points to the original
repository. If so, update it by fast-forward, refresh its locked environment,
and repeat the demo. Preserve existing evidence and tell me what changed.
```

```text
Identify which paths belong to this Unproven installation. Remove only its
verified local checkout, skill links and matching local exclusions.
Keep my specs, reports, baselines, source comments and other tools intact.
Keep private evidence excluded from Git. Stop if ownership is unclear.
```

Next → [Ask your agent to implement a requirement](https://github.com/mikegorelikoff/unproven/wiki/Agent-prompts)
