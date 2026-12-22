# Code Generation

The last stage of a compiler turns intermediate code into instructions for a real or virtual machine, choosing instructions and deciding where each value lives.

## Detailed lessons

- [Instruction selection for a register machine](01-instruction-selection-and-the-machine.md): virtual registers, a toy machine, patterns, stack machines
- [Register allocation and the finished compiler](02-register-allocation.md): live intervals, graph colouring, spilling, end-to-end testing

The rest of this page is the concept overview and quick reference.

## 1. The idea

Think of a workshop. The plan says "join these parts"; you still have to pick the tool and decide which few things to keep in your hands and which to put on the shelf.

```
 IR -> instruction selection -> register allocation -> machine code
```

## 2. The machine model

| Part | Meaning |
|------|---------|
| Register | a tiny, very fast slot inside the CPU; there are few |
| Memory | large and much slower |
| `LOAD` / `STORE` | move values between them |
| Arithmetic | works on registers |

`x = a + b` becomes:

```
LOAD  r1, [a]
LOAD  r2, [b]
ADD   r1, r1, r2
STORE [x], r1
```

## 3. Instruction selection

Each IR instruction maps to one or more machine instructions. A tiny selector:

```python
def select(dst, op, a, b):
    names = {"+": "ADD", "*": "MUL"}
    return [f"LOAD r1, [{a}]", f"LOAD r2, [{b}]", f"{names[op]} r1, r1, r2", f"STORE [{dst}], r1"]

print("; ".join(select("x", "+", "a", "b")))
# LOAD r1, [a]; LOAD r2, [b]; ADD r1, r1, r2; STORE [x], r1
```

## 4. Register allocation

Two values **interfere** if both are needed at the same moment. Give interfering values different registers: this is graph colouring.

```python
graph = {"a": {"b", "c"}, "b": {"a", "c"}, "c": {"a", "b"}, "d": {"c"}}
graph["c"].add("d")

colour = {}
for node in sorted(graph):
    taken = {colour[n] for n in graph[node] if n in colour}
    colour[node] = next(i for i in range(len(graph)) if i not in taken)
print(colour)
# {'a': 0, 'b': 1, 'c': 2, 'd': 0}
```

`a`, `b` and `c` all clash, so three registers are needed; `d` can reuse one.

## 5. Spilling

When values outnumber registers, one is **spilled** to memory and reloaded when needed. The cost is extra loads and stores, worst inside loops. **Register pressure**, the number of values alive at once, drives it.

## 6. Targets

| Target | Style |
|--------|-------|
| x86-64, AArch64, RISC-V | registers |
| CPython bytecode, JVM, WebAssembly | stack |

Ahead-of-time compilers can afford slow, thorough allocators; JIT compilers favour fast ones such as linear scan.

## 7. Common mistakes

- Counting variables instead of simultaneous values.
- Forgetting calling conventions and clobbered registers.
- Ignoring the cost of memory traffic.
- Trusting generated code without differential tests.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What is instruction selection? | Choosing machine instructions for IR steps |
| What is a register? | A small, very fast storage slot in the CPU |
| What is register allocation? | Mapping many values onto few registers |
| When do two values interfere? | When both are live at the same time |
| How is allocation modelled? | As colouring the interference graph |
| What is spilling? | Keeping a value in memory for lack of registers |
| What is linear scan? | A fast allocator that sweeps live intervals once |
| What is a stack machine? | A target that works on a value stack, not named registers |

Back to the [part overview](../README.md).
