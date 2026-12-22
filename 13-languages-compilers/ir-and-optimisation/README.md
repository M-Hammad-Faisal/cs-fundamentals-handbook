# Intermediate Representation and Optimisation

Between the syntax tree and machine code, a compiler works on a simpler form of the program, the **intermediate representation** (IR), and improves it there.

## Detailed lessons

- [Intermediate code and control-flow graphs](01-three-address-code-and-control-flow.md): three-address code, lowering, basic blocks, differential testing
- [Optimising basic blocks](02-optimising-basic-blocks.md): constant folding, common subexpressions, liveness, dead-code elimination

The rest of this page is the concept overview and quick reference.

## 1. The idea

Think of a recipe rewritten as numbered single steps. Once every step does one thing, it is easy to spot a step that repeats another or whose result nobody uses.

```
 syntax tree -> IR -> optimised IR -> machine code
```

One IR shared by `n` languages and `m` machines needs `n + m` translators instead of `n * m`.

## 2. Three-address code

At most one operation per line, with temporaries for intermediate values.

```python
import itertools

def lower(node, code, temps):
    if not isinstance(node, tuple):
        return node
    op, a, b = node
    a, b = lower(a, code, temps), lower(b, code, temps)
    name = f"t{next(temps)}"
    code.append((name, op, a, b))
    return name

code = []
lower(("*", ("+", "y", 3), 2), code, itertools.count(1))
for dst, op, a, b in code:
    print(f"{dst} = {a} {op} {b}")
# t1 = y + 3
# t2 = t1 * 2
```

## 3. Blocks and the control-flow graph

A **basic block** has one entry and one exit. Blocks and the jumps between them form the **control-flow graph**; a loop is a cycle in it.

```
 B0: i = 1          -> B1
 B1: test, jz exit  -> B2, B3
 B2: body, jmp B1   -> B1     (back edge)
 B3: after the loop
```

## 4. Common optimisations

| Optimisation | Before | After |
|--------------|--------|-------|
| Constant folding | `x = 2 * 3` | `x = 6` |
| Propagation | `k = 6; y = k + 1` | `y = 7` |
| Algebraic identity | `x * 1` | `x` |
| Strength reduction | `x * 2` | `x + x` |
| Common subexpression | `a*b + a*b` | compute once |
| Dead code | unused `m = n * 4` | removed |
| Loop-invariant motion | recomputed each pass | computed before the loop |

A tiny constant folder:

```python
import operator

FUNCS = {"+": operator.add, "*": operator.mul}

def fold(node):
    if not isinstance(node, tuple):
        return node
    op, a, b = node
    a, b = fold(a), fold(b)
    if isinstance(a, int) and isinstance(b, int):
        return FUNCS[op](a, b)
    return (op, a, b)

print(fold(("+", "x", ("*", 2, 3))))
# ('+', 'x', 6)
print(fold(("*", ("+", 1, 2), ("+", 3, 4))))
# 21
```

## 5. Liveness

A variable is **live** if its current value may still be read. Walking backwards finds the instructions that matter.

```python
block = [("a", ["x"]), ("b", ["a"]), ("c", ["x"]), ("d", ["b"])]
live, kept = {"d"}, []
for dst, uses in reversed(block):
    if dst in live:
        live.discard(dst)
        live.update(uses)
        kept.append(dst)
print(kept[::-1])
# ['a', 'b', 'd']
```

`c` is never read, so it is dropped (assuming computing it has no side effect).

## 6. Safety rules

- Never change output, traps or other side effects.
- Implement the target language's arithmetic, not the host's.
- Be conservative: transform only what you can prove.
- Test by comparing optimised and unoptimised runs on many programs.

## 7. Where you meet this

LLVM and GCC, the JVM and JavaScript engines, database query planners and shader compilers. Compiler flags such as `-O0` and `-O2` choose how much of this work is done.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What is an IR? | A simpler program form between the tree and machine code |
| What is three-address code? | Instructions with at most one operation and three names |
| What is a basic block? | Straight-line code with one entry and one exit |
| What is the CFG? | Blocks as nodes, possible next blocks as edges |
| What is constant folding? | Computing constant expressions at compile time |
| What is dead code elimination? | Removing results nobody reads that have no side effects |
| What is SSA? | A form where each name is assigned exactly once |
| How are optimisers tested? | Differential testing against unoptimised runs |

Back to the [part overview](../README.md).
