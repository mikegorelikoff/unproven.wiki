## The agent cannot find Unproven

```text
Check the project root and the local installation under .unproven/tool.
Read docs/install.md and skills/unproven/SKILL.md there. Resolve the CLI
from that checkout's isolated environment. Verify the skill link and rerun
the temporary demo. Preserve any pre-existing skill or unrelated settings.
```

If the client has no native skill support, it can read the file directly. Confirm the agent can access local files and run tools. A chat-only client cannot perform this installation.

## The result is unknown

```text
Which exact observation, operation or premise is missing? Give one example
of the unsupported path. Keep the requirement open and propose a local
test that would provide the evidence. Do not execute unreviewed code.
```

For sample checks, permission is supplied separately for each reviewed local file. A task map alone cannot authorize execution. For code checks the adapter may only understand part of a function.

## The rule changed

```text
Compare the original and current mapping, spec and source rules.
Show the first difference, its dependents and any implementation-only edits.
Keep the original pin. Do not regenerate the baseline or weaken the rule.
```

A changed promise under the same ID can invalidate the comparison. Review the intended behavior before starting a new binding.

## The agent says everything passed

```text
Compare every acceptance criterion with the actual check rows.
List any skipped or manual criteria, unvisited checkpoints and assumptions.
Tell me which results depend on a particular trace or schedule.
```

## Still blocked?

For reproducible bugs, ask the agent for a minimal synthetic example. Review it before [opening an issue](https://github.com/mikegorelikoff/unproven/issues/new/choose). Keep baselines and confidential inputs private. Use the [security policy](https://github.com/mikegorelikoff/unproven/blob/main/SECURITY.md) for sensitive reports.

[Back to the field guide](https://github.com/mikegorelikoff/unproven/wiki)
