## Ask about the specific function

```text
Read the function and its requirement. Tell me which operations the current
adapter can translate and which paths need an observer or a separate test.
Show an unsupported case before making any claim about the whole function.
```

All ten languages have examples of a [small scalar return fragment](https://github.com/mikegorelikoff/unproven/blob/main/tests/code_matrix.py) and a reservation fixture. The checker uses Python 3.13. Executing a fixture also needs its own runtime or compiler.

| Language | Reservation fixture | Runtime for execution |
| --- | --- | --- |
| Python | [reserve.py](https://github.com/mikegorelikoff/unproven/blob/main/examples/reserve/reserve.py) | Python 3.13 |
| TypeScript | [reserve.ts](https://github.com/mikegorelikoff/unproven/blob/main/examples/reserve/reserve.ts) | Node.js 22 with type stripping |
| JavaScript | [reserve.js](https://github.com/mikegorelikoff/unproven/blob/main/examples/reserve/reserve.js) | Node.js 22 |
| Go | [reserve.go](https://github.com/mikegorelikoff/unproven/blob/main/examples/reserve/reserve.go) | Go toolchain |
| Java | [reserve.java](https://github.com/mikegorelikoff/unproven/blob/main/examples/reserve/reserve.java) | JDK |
| C# | [reserve.cs](https://github.com/mikegorelikoff/unproven/blob/main/examples/reserve/reserve.cs) | .NET 8 SDK |
| C | [reserve.c](https://github.com/mikegorelikoff/unproven/blob/main/examples/reserve/reserve.c) | C compiler and json-c |
| C++ | [reserve.cpp](https://github.com/mikegorelikoff/unproven/blob/main/examples/reserve/reserve.cpp) | C++ compiler and json-c |
| PHP | [reserve.php](https://github.com/mikegorelikoff/unproven/blob/main/examples/reserve/reserve.php) | PHP CLI |
| Ruby | [reserve.rb](https://github.com/mikegorelikoff/unproven/blob/main/examples/reserve/reserve.rb) | Ruby |

## How far does that go?

A single scalar argument and direct return are a useful starting point. Branches, calls, state and external effects may require separate evidence. A valid annotation establishes its binding. Check the actual code result before drawing conclusions.

The [Docker environment](https://github.com/mikegorelikoff/unproven/blob/main/Dockerfile.qualification) lists toolchain dependencies. Running the ten reservation fixtures is a separate exercise from the quick installation demo.

Next → [Resolve a gap](https://github.com/mikegorelikoff/unproven/wiki/Troubleshooting)
