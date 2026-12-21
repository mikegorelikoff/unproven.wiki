## 1. Find an off-by-one error

```text
In a disposable copy of the bundled calendar example, make the implementation
add six days. Reproduce CAL-7, restore seven days and check the same baseline.
Then weaken the rule under the same ID. Show the result of each step.
```

The [spec](https://github.com/mikegorelikoff/unproven/blob/main/examples/sdd/calendar/story.md) sets the deadline exactly seven days later. The [demo](https://github.com/mikegorelikoff/unproven/blob/main/scripts/demo.py) produces three different answers.

| Implementation | Rule | Answer |
| --- | --- | --- |
| Day + 6 | Exactly day + 7 | `repair` with day 0 returning 6 |
| Day + 7 | Exactly day + 7 | `observed` with conditional code evidence |
| Day + 7 | At least day + 7 | `stale` because the rule changed |

The separate [regression test](https://github.com/mikegorelikoff/unproven/blob/main/examples/sdd/calendar/tests/test_calendar_days.py) exercises all 20,001 integer inputs from −10,000 to 10,000 inclusive.

## 2. Check a Go payment

```text
Use the bundled Go payment example. Derive the returned amount from the
function body. Separately test a duplicate charge with the local training
gateway using synthetic cents. Tell me what the receipt alone cannot establish.
```

In [Accept](https://github.com/mikegorelikoff/unproven/blob/main/examples/payment/payment.go), the return statement connects the receipt to the local value. Checking that statement cannot count charges. The local gateway records them. The deliberate duplicate violates `payment.accept/v1/once` on an executed trace. No live payment is involved.

## 3. Check retries and conflicts

```text
Using the bundled reservation fixture with three units in stock, compare
A4 then A1, A1 then A1, and A1 then A2. Reset between cases.
Explain which requests mutate stock or append an event.
```

In [reserve/v1](https://github.com/mikegorelikoff/unproven/blob/main/examples/reserve/requirements.json), A is a key and the number is the requested quantity.

| Sequence | Second reply | Final stock | Total events |
| --- | --- | --- | --- |
| A4, A1 | Reserved, because A4 left the key free | 2 | 1 |
| A1, A1 | Original success, with no repeat debit | 2 | 1 |
| A1, A2 | Conflict | 2 | 1 |

## 4. Check what overlap adds

```text
Use the bundled SQLite outbox example. Compare two overlapping A1 calls
with the sequential control. Show the overlap observations, debit and
linked outbox row. Flag any missing observations and limit the conclusion
to the schedules that ran.
```

A sequential retry and an overlap answer different questions. A recorded database row establishes persistence in that run. Downstream delivery remains outside the observation.

Next → [Read the source rules](https://github.com/mikegorelikoff/unproven/wiki/Contracts)
