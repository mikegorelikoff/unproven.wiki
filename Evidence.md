## Ask for a result you can review

```text
For each requirement, show the original quote, rule ID, file and line.
Separate assumptions, translated code and executed observations.
Give me any failing input, the recheck result and the limits of the claim.
```

## Two levels of results

Your agent receives a workflow status and can inspect the evidence inside each row. Always read both.

| Workflow status | Meaning | Next step |
| --- | --- | --- |
| `bound` | The original map, spec and source were recorded | Preserve the pin separately |
| `observed` | The mapped checks produced supporting evidence | Inspect scope and missing requirements |
| `repair` | A check found a violation | Preserve the example and fix the implementation |
| `invalid` | A mapping, quote or input is malformed | Identify the ambiguous or invalid field |
| `unknown` | Required evidence is missing or unsupported | Keep the criterion open |
| `stale` | The basis of the comparison changed | Review the difference before rebinding |

## Which claim is justified?

| Evidence | What it establishes | Limit |
| --- | --- | --- |
| Formula, `implied` | The conclusion follows from the listed premises | The premises still need justification |
| Code, `conditional` | The translated operations meet the property under stated assumptions | Other paths and external effects may remain open |
| Execution, `satisfied` | The observed steps met the checked conditions | Other inputs, schedules and unobserved effects remain open |
| Finite graph | The supplied model was checked over its reachable transitions | Correspondence with the running implementation needs evidence |

A counterexample may be a solver witness or an executed violation. Ask which one you received. A successful local result does not confer release approval. A script that changes its own baseline can also change the point of comparison, so preserve the original pin outside the agent's mutable work area when independence matters.

Next → [Check language coverage](https://github.com/mikegorelikoff/unproven/wiki/Language-support)
