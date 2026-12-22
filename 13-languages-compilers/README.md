# Part 13: Languages And Compilers

How programming languages are designed, how source code becomes something a machine can run, and what the runtime does while the program executes. Every idea is built as a small, runnable Python program: a type checker, a parser, an optimiser, a register allocator and a garbage collector, so that "the compiler" stops being a black box. The aim is not to make you a compiler engineer but to make you a better user of languages and tools: you will know why a type error appears, what an optimiser may and may not do, and why a program pauses or leaks memory.

**Prerequisites:** [Python fundamentals](../00-foundations/python-fundamentals/README.md), [computer architecture](../00-foundations/computer-architecture/README.md), [theory of computation](../01-complexity/theory-of-computation/README.md) (automata and grammars) and, for the compiler back end, [graph theory basics](../00-foundations/math-for-cs/graph-theory-basics.md). A second-year student can follow the part in order; an engineer revising can go to the summaries.

## Topics in this part

Read the topics in this order. Each has an overview, detailed lessons, exercises with solutions and a one-page summary (the full map is in the [index](../INDEX.md)).

<!-- topics:start -->
| Topic | Lessons | Exercises | Summary |
|-------|---------|-----------|---------|
| Programming Paradigms | [overview](programming-paradigms/README.md)<br>[Programming Paradigms and Functional Ideas](programming-paradigms/01-paradigms-and-functional-programming.md)<br>[Lambda Calculus and Evaluation Strategies](programming-paradigms/02-lambda-calculus-and-evaluation.md) | [ex](programming-paradigms/exercises.md) | [sum](programming-paradigms/summary.md) |
| Type Systems | [overview](type-systems/README.md)<br>[Type System Fundamentals](type-systems/01-type-system-fundamentals.md)<br>[Type Inference](type-systems/02-type-inference-hindley-milner.md) | [ex](type-systems/exercises.md) | [sum](type-systems/summary.md) |
| Lexing and Parsing | [overview](lexing-and-parsing/README.md)<br>[Lexing](lexing-and-parsing/01-lexing-and-error-messages.md)<br>[Parsing](lexing-and-parsing/02-recursive-descent-parsing.md) | [ex](lexing-and-parsing/exercises.md) | [sum](lexing-and-parsing/summary.md) |
| Semantic Analysis and Interpreters | [overview](semantic-analysis-and-interpreters/README.md)<br>[A Tree-Walking Interpreter](semantic-analysis-and-interpreters/01-tree-walking-interpreter.md)<br>[Semantic Analysis](semantic-analysis-and-interpreters/02-symbol-tables-and-static-checks.md) | [ex](semantic-analysis-and-interpreters/exercises.md) | [sum](semantic-analysis-and-interpreters/summary.md) |
| Intermediate Representation and Optimisation | [overview](ir-and-optimisation/README.md)<br>[Intermediate Code and Control-Flow Graphs](ir-and-optimisation/01-three-address-code-and-control-flow.md)<br>[Optimising Basic Blocks](ir-and-optimisation/02-optimising-basic-blocks.md) | [ex](ir-and-optimisation/exercises.md) | [sum](ir-and-optimisation/summary.md) |
| Code Generation | [overview](code-generation/README.md)<br>[Instruction Selection for a Register Machine](code-generation/01-instruction-selection-and-the-machine.md)<br>[Register Allocation and the Finished Compiler](code-generation/02-register-allocation.md) | [ex](code-generation/exercises.md) | [sum](code-generation/summary.md) |
| The Call Stack and Closures | [overview](call-stack-and-closures/README.md)<br>[The Call Stack and Recursion](call-stack-and-closures/01-call-stack-and-recursion.md)<br>[Scope, Environments and Closures](call-stack-and-closures/02-scope-environments-and-closures.md) | [ex](call-stack-and-closures/exercises.md) | [sum](call-stack-and-closures/summary.md) |
| Garbage Collection | [overview](garbage-collection/README.md)<br>[Reference Counting and CPython](garbage-collection/01-reference-counting-and-cpython.md)<br>[Tracing Collectors](garbage-collection/02-tracing-collectors.md)<br>[Manual Memory, Arenas and Ownership](garbage-collection/03-manual-arenas-and-ownership.md) | [ex](garbage-collection/exercises.md) | [sum](garbage-collection/summary.md) |
| Bytecode and JIT Compilation | [overview](bytecode-and-jit/README.md)<br>[Build a Stack Virtual Machine](bytecode-and-jit/01-a-stack-virtual-machine.md)<br>[CPython Bytecode and a Tiny JIT](bytecode-and-jit/02-cpython-bytecode-and-a-tiny-jit.md) | [ex](bytecode-and-jit/exercises.md) | [sum](bytecode-and-jit/summary.md) |
<!-- topics:end -->

## How the lessons connect

The first two topics describe the *language* a programmer sees: programming paradigms (styles, functions as values, the lambda calculus) and type systems (what gets rejected early, and how types are inferred). The next four follow source code through a compiler: lexing and parsing build a tree, semantic analysis and interpreters give it meaning, an intermediate form lets the optimiser rewrite it safely, and code generation maps it onto the CPU of the [architecture lessons](../00-foundations/computer-architecture/README.md). The last three cover what happens while the program runs: the call stack and closures, garbage collection, and bytecode with just-in-time compilation.

## Related lessons

- [Python internals and a tiny interpreter](../08-modern-python/internals/README.md): the same ideas inside CPython
- [Type hints and static typing](../08-modern-python/typing-hints/README.md): types in everyday Python
- [Design patterns](../04-oop/design-patterns/README.md): Interpreter, Visitor and Strategy appear in compilers
- [Security: web vulnerabilities](../10-security/web-vulnerabilities/README.md): parsers and injection

Back to the [handbook home](../README.md) · [index](../INDEX.md).
