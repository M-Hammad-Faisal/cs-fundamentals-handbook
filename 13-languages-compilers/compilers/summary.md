# Compilers: One-Page Summary

## Key facts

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

## Pitfalls

- Error messages without a position: record line and column in the lexer and show a caret under the offending text.
- Encoding precedence by patching the parser later instead of in the grammar levels; left-recursive grammar rules in a recursive-descent parser loop forever.
- Optimisations that change behaviour: folding a division by zero away, assuming integers never overflow, or deleting code with side effects.
- Skipping differential testing: a compiler or optimiser is only trusted after the original and the transformed program agree on many inputs.
- Reusing a cached value after a variable was reassigned (common-subexpression elimination must respect kills).
- Believing a perfect optimiser exists: whether two programs behave the same is undecidable, so every optimiser is conservative.
- Forgetting that spilling and register pressure change code size and speed, not meaning.

## Self-check

- **What does a lexer produce, and why is a regular expression enough to write one?** A list of tokens: each has a kind, the matched text and a position. Token shapes (digits, names, a fixed set of symbols) form regular languages, which need only finite memory, so a regex or finite automaton recognises them; nesting is what a lexer does not need to handle.
- **What is an abstract syntax tree, and what does "abstract" leave out?** A tree that records the structure of the program (what is an operand of what) and leaves out surface detail such as spaces, comments, brackets and semicolons. Nesting in the tree replaces brackets.
- **Why does a recursive-descent parser need a loop instead of a left-recursive rule, and what does the loop do for associativity?** A rule such as `additive := additive "+" term` calls itself before consuming any token, so it recurses forever. The loop reads one `term` and then keeps folding further `+ term` or `- term` parts onto the *left* of the tree, which makes `10 - 3 - 2` mean `(10 - 3) - 2`.
- **How does the grammar of this lesson make `*` bind tighter than `+` without any explicit precedence table?** `additive` is built from `term`s, and `term` is built from `unary` parts, so a multiplication is always completed (deeper in the tree) before the addition around it can use it. Precedence is the depth order of the grammar rules.
- **Why must a lexer try `==` before `=`, and why should it have a catch-all rule for unknown characters?** If `=` were tried first, `==` would be lexed as two `=` tokens. A catch-all rule turns unknown characters into an error with a line and column, instead of letting them disappear or cause a confusing failure later.
- **Why is a tree-walking interpreter useful as the reference semantics for later compiler stages?** It is short enough to be obviously correct and defines exactly what each construct means. An optimiser or code generator can then be tested by checking that its output matches this interpreter on many programs.
- **Why do compilers translate into an intermediate representation instead of going straight from source to machine code?** Because it separates the language from the machine: with `n` languages and `m` machines you write `n` front ends and `m` back ends instead of `n * m` compilers, and optimisation is written once on the shared IR.
- **What is three-address code, and how are `while` and `if` expressed in it?** A flat list of instructions with at most one operation and three names each (`t1 = a + b`). A `while` is a top label, a condition test with `jz` to the exit, the body, and `jmp` back to the top. An `if` is a condition test with `jz` to the else part, the then part, and a `jmp` over the else part.
- **What is a basic block, where does one begin, and what is a loop in the control-flow graph?** A maximal run of instructions entered only at the top and left only at the bottom. It begins at the first instruction, at every label, and right after every jump. A loop is a cycle in the CFG: a block that can reach itself through a backward edge.
- **Name five optimisations that work inside a basic block and give a one-line example of each.** Constant folding (`2 * 3` becomes `6`); constant or copy propagation (after `k = 6`, use `6`); algebraic simplification (`x + 0` becomes `x`); strength reduction (`x * 2` becomes `x + x`); common-subexpression elimination (the second `i + i` reuses the first); also dead-code elimination (remove an unused temporary).
- **What does it mean for a variable to be live, and why is liveness computed backwards?** A variable is live at a point if some path from there reads it before it is next written. Whether a value will be needed depends on the *future*, so the analysis walks from the end of the code (or the successors) towards the start.
- **Why must a division with a possibly-zero divisor not be removed as dead code, and why is `1 / 0` not folded?** The division may trap, and a trap is observable behaviour; deleting it would turn a crashing program into one that continues. Folding `1 / 0` at compile time would crash the compiler or hide the program's own crash, so the instruction is left for run time.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [From Source Code to a Syntax Tree](01-from-source-to-ast.md) · [Intermediate Code, Optimisation and Register Allocation](02-ir-optimisation-and-code-generation.md)
