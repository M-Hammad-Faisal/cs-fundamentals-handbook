# Semantic Analysis and Interpreters: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is semantic analysis? | Rejecting well-formed but meaningless programs |
| What is a symbol table? | A record of names and what is known about them |
| What is an interpreter? | A program that executes a syntax tree (or bytecode) directly |
| What is an environment? | The mapping from names to current values |
| What is definite assignment? | A value is assigned on every path to the use |
| How do branches combine? | Intersection for "certainly", union for "possibly" |
| What is shadowing? | An inner declaration hides an outer one with the same name |
| Why keep a simple interpreter? | It is the reference for testing a compiler |

## Pitfalls

- Forgetting to guard against infinite loops when running untrusted input.
- Letting the host language's semantics leak: C truncates division toward zero, Python rounds down. Pin one rule and document it.
- Letting a Python `ZeroDivisionError` or `KeyError` escape instead of your own error type.
- Doing semantic checks inside the parser, so grammar and meaning are tangled.
- Using the *union* of branches for definite assignment; it must be the intersection.
- Keeping assignments made inside a `while` after the loop.

## Self-check

- **What is a tree-walking interpreter?** A program that runs a syntax tree directly, one case per node type.
- **Why is it useful as the reference semantics for later compiler stages?** It is short enough to be obviously correct, so an optimiser or code generator can be checked against its output.
- **What is the environment?** The mapping from variable names to current values.
- **Why does the interpreter have a step limit?** To stop programs that loop forever.
- **When is `print ghost;` detected by this interpreter?** Only when that statement actually executes.
- **Why is `print 0 * (1 / 0);` an error?** Both operands are evaluated before multiplying, and the second one divides by zero.
- **What does semantic analysis reject that a parser accepts?** Well-formed but meaningless programs, such as reading a variable with no value or mixing types.
- **What is a symbol table?** A record of the names that exist and what is known about them.
- **What is definite assignment?** Every path to this point assigns the variable.
- **Why does a variable assigned in only one branch of an `if` not count?** The path that skips the branch never assigned it; both branches must, so the checker takes the intersection.
- **Why do assignments inside a `while` not count after it?** The body may run zero times.
- **How is a symbol table with nested scopes usually built?** As a stack of tables, searched from the innermost outwards.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [A Tree-Walking Interpreter](01-tree-walking-interpreter.md) · [Semantic Analysis](02-symbol-tables-and-static-checks.md)
