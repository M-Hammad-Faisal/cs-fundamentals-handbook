# Compilers

How source text becomes machine code: lexing, parsing and checking to build a syntax tree, then an intermediate form, optimisation, register allocation and code generation, each built as runnable code.

## Detailed lessons

- [From Source Code to a Syntax Tree: Lexing, Parsing and Checking](01-from-source-to-ast.md)
- [Intermediate Code, Optimisation and Register Allocation](02-ir-optimisation-and-code-generation.md)

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What are the compiler phases? | Lexer (characters to tokens), parser (tokens to a syntax tree), semantic analysis (names and types), intermediate code, optimiser, code generator. |
| What does a lexer do? | Splits text into tokens (numbers, names, operators) with positions for error messages; a regular-language job. |
| How does a recursive-descent parser handle precedence? | One function per grammar level (comparison, sum, product, atom); tighter-binding operators sit deeper. |
| What is an AST? | The syntax tree without punctuation: the structure every later phase works on. |
| What is three-address code? | Simple instructions of the form `t1 = a + b` with temporaries, labels and jumps. |
| Which optimisations are local? | Constant folding and propagation, algebraic simplification, common subexpression elimination and dead-code elimination within a basic block. |
| What is register allocation? | Mapping unlimited temporaries onto a few CPU registers by colouring an interference graph; temporaries that do not fit are spilled to memory. |
| How do you test a compiler? | Differential testing: run the original and the compiled or optimised program on many inputs and require identical output. |

Back to the [part overview](../README.md).
