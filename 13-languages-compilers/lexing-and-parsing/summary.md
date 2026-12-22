# Lexing and Parsing: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is lexing? | Splitting characters into tokens with a kind, text and position |
| What tool suits tokens? | Regular expressions, because tokens do not nest |
| What is parsing? | Fitting tokens to a grammar and building a tree |
| What is an AST? | A tree of structure without brackets, spaces or semicolons |
| How does precedence work? | Deeper grammar rules bind tighter |
| What is left recursion? | A rule that starts with itself; it loops forever in recursive descent |
| What is a round-trip test? | Format the tree, parse again, expect the same tree |
| What is panic-mode recovery? | Skip to a synchronisation token after an error and continue |

## Pitfalls

- Lexing the shorter operator first: `=` before `==`, `<` before `<=`.
- Treating keywords as separate regex rules, so that `whilex` or `iffy` lex wrongly. Lex a name, *then* check whether it is a keyword.
- Dropping the position of a token and then being unable to say where an error is.
- A left-recursive rule (`expr := expr "+" term`) in a recursive-descent parser: it recurses forever.
- Encoding precedence with `if` checks scattered through one big function instead of one level (or one table entry) per precedence.
- Building `a - b - c` as `a - (b - c)` by recursing on the right. Subtraction and division fold to the left.

## Self-check

- **What does a lexer produce?** A list of tokens, each with a kind, the matched text and a position.
- **Why is a regular expression enough to write one?** Token shapes (digits, names, a fixed set of symbols) form regular languages, which need only finite memory; nesting is something the lexer does not need to handle.
- **Why must a lexer try `==` before `=`?** The first matching alternative wins, so with `=` first, `==` would be lexed as two `=` tokens.
- **Why should it have a catch-all rule for unknown characters?** It turns unknown characters into an error with a line and column, instead of letting them disappear or cause a confusing failure later.
- **How are keywords usually recognised?** They are lexed as names and then reclassified if the text is in the keyword set.
- **What is the EOF token for?** It gives the parser a definite "end of input" to report, rather than running past the end of the list.
- **What is an abstract syntax tree, and what does "abstract" leave out?** A tree recording what is an operand of what. It leaves out spaces, comments, brackets and semicolons; nesting replaces brackets.
- **Why does a recursive-descent parser need a loop instead of a left-recursive rule, and what does the loop do for associativity?** A rule like `additive := additive "+" term` calls itself before consuming a token. The loop folds further parts onto the left, so `10 - 3 - 2` means `(10 - 3) - 2`.
- **How does the grammar make `*` bind tighter than `+` without a precedence table?** `additive` is built from `term`s, so a multiplication is completed, deeper in the tree, before the addition around it can use it.
- **What does a Pratt parser do differently?** It uses one loop and a table of operator strengths instead of one method per level.
- **What does the round-trip property test?** That printing and parsing are consistent inverses on the tree, which catches precedence, associativity and bracket mistakes.
- **Where does the formatter need brackets?** Around a child that binds looser than its slot, around the right operand of a left-associative operator at the same level, and around a comparison nested in another comparison.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Lexing](01-lexing-and-error-messages.md) · [Parsing](02-recursive-descent-parsing.md)
