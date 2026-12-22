# Intermediate Representation and Optimisation: One-Page Summary

## Key facts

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

## Pitfalls

- Using names for temporaries that a user can also write (our lowerer rejects `t1`).
- Forgetting that a label and the instruction after a jump start new blocks.
- Losing the order of evaluation or of side effects while flattening.
- **Folding what should trap.** Evaluating `1 / 0` at compile time crashes the compiler or deletes the program's crash.
- **Using the host's arithmetic for the target's rules.** Python's `//` rounds down; C rounds towards zero, and overflow wraps or is undefined.
- **Signed overflow.** A language that makes overflow undefined lets the compiler assume it never happens, which can remove a check like `if (x + 1 < x)`.

## Self-check

- **Why do compilers translate into an intermediate representation?** It separates the language from the machine: `n` front ends and `m` back ends instead of `n * m` compilers, with optimisation written once.
- **What is three-address code?** A flat list of instructions with at most one operation and three names each.
- **How are `while` and `if` expressed in it?** `while`: top label, test, `jz` to the exit, body, `jmp` back. `if`: test with `jz` to the else part, then part, `jmp` over the else part.
- **What is a basic block and where does one begin?** A maximal run entered only at the top and left only at the bottom; it begins at the first instruction, at labels and after jumps.
- **What is a loop in the control-flow graph?** A cycle: a block that can reach itself.
- **What is differential testing?** Running the same inputs through two implementations that must agree.
- **What is the golden rule of optimisation?** Never change observable behaviour: output and traps.
- **Name five optimisations that work inside a basic block, with an example of each.** Constant folding (`2 * 3` becomes `6`), propagation (use `6` for `k`), algebraic simplification (`x + 0` becomes `x`), strength reduction (`x * 2` becomes `x + x`), CSE (the second `i + i` reuses the first); also dead-code elimination.
- **What does it mean for a variable to be live, and why is liveness computed backwards?** Some path from that point reads it before writing it. Whether a value is needed depends on the future, so the analysis walks from successors towards the start.
- **Why must a division with a possibly-zero divisor not be removed as dead code, and why is `1 / 0` not folded?** The trap is observable. Folding would crash the compiler or hide the program's crash.
- **Why does the forward pass start every block with no knowledge?** Control can arrive from several places (including a loop's back edge), where the facts may not hold.
- **Why can static and dynamic instruction counts differ?** A loop body counts once statically and once per iteration dynamically.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Intermediate Code and Control-Flow Graphs](01-three-address-code-and-control-flow.md) · [Optimising Basic Blocks](02-optimising-basic-blocks.md)
