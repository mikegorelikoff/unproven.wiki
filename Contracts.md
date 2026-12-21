## From a sentence to a named rule

```text
Read the requirement and show the exact words you are checking.
Write the smallest useful contract beside the function. Explain each
assumption, the evidence for the result and any part left open.
```

Take this [Python example](https://github.com/mikegorelikoff/unproven/blob/main/examples/sdd/calendar/calendar_days.py).

```python
# @contract deadline/v1
# @requires first_day: day >= -10000
# @requires last_day: day <= 10000
# @ensures seven_days: result == day + 7
def deadline(day):
    return day + 7
```

The stable goal is `deadline/v1/seven_days`. The two bounds describe the input range. The promise states exactly what the return value must equal. The checker reads the expression from the function itself.

## Where each rule belongs

| Marker | Purpose |
| --- | --- |
| `@contract` | Name and version of the contract above a function |
| `@requires` | A condition assumed on entry |
| `@ensures` | A promise on return |
| `@case` | A guarded obligation, such as a retry with the same quantity |
| `@assert` | A named checkpoint inside the body |

The [Go example](https://github.com/mikegorelikoff/unproven/blob/main/examples/payment/payment.go) includes an internal checkpoint. The [reservation example](https://github.com/mikegorelikoff/unproven/blob/main/examples/reserve/reserve.py) uses a separate case for each outcome. The checker extracts real source comments. A line inside a string cannot provide a rule.

## Who decides what the rule means?

The agent prepares a [map](https://github.com/mikegorelikoff/unproven/blob/main/examples/sdd/calendar/task.json) with an exact quote and a goal ID. Ask it to list every omitted or manual criterion. An exact quote locates the requirement. A reviewer still needs to decide whether the formula expresses it correctly.

A rule cannot justify itself. A source digest identifies a revision. The check needs independent evidence from the translated body, explicit premises or an observation.

Next → [Interpret the evidence](https://github.com/mikegorelikoff/unproven/wiki/Evidence)
