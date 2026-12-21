## Use your own vocabulary

Replace the example file or issue with a local spec, acceptance criterion or story. Keep using the workflow that owns it. A useful request tells the agent what it may change and what evidence you need back.

### Implement a requirement

```text
Use Unproven to implement CAL-7 from story.md. Find the affected function.
Write its rule and a regression test. If the current code fails, save one
counterexample and fix the implementation. Check again with the original
rule and pin. Show me the evidence and any requirement you could not check.
```

### Review a change without touching my files

```text
Use Unproven in a temporary copy. Compare this branch with its base against
the requirements in checkout.md. List rule edits separately from code edits.
Try to find an input that violates each changed promise. Report unknowns.
Do not modify the working tree, post a review or change any issue status.
```

### Work with an existing SDD workflow

```text
Use the acceptance criteria in the current story. Keep our normal planning
and review steps. Map each criterion to a code check, a trusted local
observation, or an explicit manual gap. Return a short result for each ID
and keep the full evidence local. Leave acceptance to our reviewer.
```

### Compare two implementations

```text
Check the same deadline requirement in the Python and TypeScript versions.
Use the same input bounds. Show the code evidence for each version, any
counterexample and any difference in assumptions. Do not infer parity
from a matching function name or matching comments.
```

### Investigate a retry safely

```text
Use only the bundled local reservation example. Reproduce a retry that emits
a second event. Show me the key, quantity, stock and extra event, then replay
the case against the control. Do not contact a production service.
```

### Review the answer

Ask for the requirement, source location, one concrete example, evidence type, limits and remaining gaps. An empty gap list still needs a comparison against your original specification.

Next → [Walk through the examples](https://github.com/mikegorelikoff/unproven/wiki/Worked-examples)
