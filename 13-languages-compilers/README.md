# Part 13: Languages And Compilers

How programming languages are designed, how source code becomes something a machine can run, and what the runtime does while the program executes. Every idea is built as a small, runnable Python program: a type checker, a parser, an optimiser, a register allocator and a garbage collector, so that "the compiler" stops being a black box. The aim is not to make you a compiler engineer but to make you a better user of languages and tools: you will know why a type error appears, what an optimiser may and may not do, and why a program pauses or leaks memory.

**Prerequisites:** [Python fundamentals](../00-foundations/python-fundamentals/README.md), [computer architecture](../00-foundations/computer-architecture/README.md), [theory of computation](../01-complexity/theory-of-computation/README.md) (automata and grammars) and, for the compiler back end, [graph theory basics](../00-foundations/math-for-cs/graph-theory-basics.md). A second-year student can follow the part in order; an engineer revising can go to the summaries.

## Topics in this part

Read the topics in this order. Each has an overview, detailed lessons, exercises with solutions and a one-page summary (the full map is in the [index](../INDEX.md)).

<!-- topics:start -->
| Topic | Lessons | Exercises | Summary |
|-------|---------|-----------|---------|
| Paradigms and Types | [overview](paradigms-and-types/README.md)<br>[Programming Paradigms, Lambda Calculus and Functional Ideas](paradigms-and-types/01-paradigms-lambda-calculus-and-functional-ideas.md)<br>[Type Systems and Type Inference](paradigms-and-types/02-type-systems-and-type-inference.md) | [ex](paradigms-and-types/exercises.md) | [sum](paradigms-and-types/summary.md) |
| Compilers | [overview](compilers/README.md)<br>[From Source Code to a Syntax Tree](compilers/01-from-source-to-ast.md)<br>[Intermediate Code, Optimisation and Register Allocation](compilers/02-ir-optimisation-and-code-generation.md) | [ex](compilers/exercises.md) | [sum](compilers/summary.md) |
| Runtime and Memory | [overview](runtime-and-memory/README.md)<br>[Runtime Systems](runtime-and-memory/01-call-stack-closures-and-garbage-collection.md) | [ex](runtime-and-memory/exercises.md) | [sum](runtime-and-memory/summary.md) |
<!-- topics:end -->

## How the lessons connect

Paradigms and types (1) describe the *language* a programmer sees: styles of programming, functions as values and the type system that rejects nonsense early. Compilers (2) describe the journey from text to machine code: lexing and parsing build a tree, checks and an intermediate form let the optimiser rewrite it safely, and register allocation maps it onto the CPU of the [architecture lessons](../00-foundations/computer-architecture/README.md). Runtime and memory (3) cover what is left once the program runs: the call stack, closures and how memory is reclaimed.

## Related lessons

- [Python internals and a tiny interpreter](../08-modern-python/internals/README.md): the same ideas inside CPython
- [Type hints and static typing](../08-modern-python/typing-hints/README.md): types in everyday Python
- [Design patterns](../04-oop/design-patterns/README.md): Interpreter, Visitor and Strategy appear in compilers
- [Security: web vulnerabilities](../10-security/web-vulnerabilities/README.md): parsers and injection

Back to the [handbook home](../README.md) · [index](../INDEX.md).
