# Lexing and Parsing

A program arrives as plain text. **Lexing** cuts it into words, and **parsing** arranges those words into a tree that shows their structure.

## Detailed lessons

- [Lexing and error messages](01-lexing-and-error-messages.md): tokens, regular expressions, keyword handling, caret diagnostics
- [Parsing into a syntax tree](02-recursive-descent-parsing.md): grammars, precedence, recursive descent, Pratt parsing, formatters and round-trip tests

The rest of this page is the concept overview and quick reference.

## 1. The big picture

Think of reading a sentence. First you see the **words** (lexing), then you work out which words belong together (parsing). "Feed the cat in the hat" has a structure you can draw; so does `x = 1 + 2 * 3;`.

```
 source text      "x = 1 + 2 * 3;"
      |  LEXER    characters -> tokens         (regular languages)
 tokens           x  =  1  +  2  *  3  ;
      |  PARSER   tokens -> syntax tree        (context-free grammar)
 AST              Assign(x, BinOp(+, 1, BinOp(*, 2, 3)))
```

These two steps are the start of the **front end** of a compiler. The same tree also powers formatters, linters, refactoring tools and editor features.

## 2. Tokens

A token is a kind, the matched text and a position.

```python
import re

SPEC = r"(?P<NUM>\d+)|(?P<NAME>[A-Za-z_]\w*)|(?P<OP>==|<=|[-+*/=<;()])|(?P<SKIP>\s+)|(?P<BAD>.)"

def tokens(text):
    return [(m.lastgroup, m.group()) for m in re.finditer(SPEC, text) if m.lastgroup != "SKIP"]

print(tokens("x <= 42;"))
# [('NAME', 'x'), ('OP', '<='), ('NUM', '42'), ('OP', ';')]
print(tokens("a $ b")[1])
# ('BAD', '$')
```

The order of alternatives matters (`<=` before `<`), and the final `BAD` group makes sure no character disappears silently.

## 3. Grammars

A **grammar** lists how things are built from parts. A rule may refer to itself, which is what lets it describe nested brackets, something regular expressions cannot do.

```
expr := term { ("+" | "-") term }
term := atom { ("*" | "/") atom }
atom := NUM | "(" expr ")"
```

`{ }` means "repeat". `term` sits deeper than `expr`, so `*` binds tighter than `+`.

## 4. Recursive descent

Write one function per rule. The calls mirror the grammar.

```python
def parse(text):
    words = [t for _, t in tokens(text)] + [None]
    pos = 0

    def take():
        nonlocal pos
        pos += 1
        return words[pos - 1]

    def chain(operand, ops):
        left = operand()
        while words[pos] in ops:
            left = (take(), left, operand())
        return left

    def atom():
        word = take()
        if word == "(":
            inner = expr()
            take()
            return inner
        return int(word)

    def term():
        return chain(atom, ("*", "/"))

    def expr():
        return chain(term, ("+", "-"))

    return expr()

print(parse("1 + 2 * 3"))
# ('+', 1, ('*', 2, 3))
print(parse("(1 + 2) * 3"))
# ('*', ('+', 1, 2), 3)
print(parse("10 - 3 - 2"))
# ('-', ('-', 10, 3), 2)
```

This short version trusts its input. The lesson's parser reports precise errors. Evaluating the tree takes a few lines:

```python
def value(tree):
    if isinstance(tree, int):
        return tree
    op, a, b = tree
    a, b = value(a), value(b)
    return {"+": a + b, "-": a - b, "*": a * b, "/": a // b if b else 0}[op]

print(value(parse("1 + 2 * 3")), value(parse("(1 + 2) * 3")), value(parse("10 - 3 - 2")))
# 7 9 5
```

## 5. Precedence, associativity and ambiguity

| Idea | Question it answers | How a parser gets it |
|------|--------------------|----------------------|
| Precedence | does `1 + 2 * 3` multiply first? | one grammar level per strength |
| Associativity | is `10 - 3 - 2` equal to 5 or 9? | a loop folds to the left |
| Ambiguity | can one input have two trees? | rewrite the grammar so it cannot |

The classic ambiguity is the **dangling else**: in C-like syntax without braces, which `if` does an `else` belong to? MiniLang avoids it by requiring braces.

**Left recursion** (`expr := expr "+" term`) makes a recursive-descent parser call itself forever. Use the loop form.

## 6. Kinds of parser

| Approach | Reads | Typical use |
|----------|-------|-------------|
| Recursive descent | top-down, by hand | most hand-written compilers |
| Pratt | top-down with an operator table | many operators |
| LR/LALR (yacc, Bison) | bottom-up, generated | grammar files |
| PEG and combinators | ordered choice | libraries, small languages |
| Incremental (tree-sitter) | repairs a tree after edits | editors |

## 7. Common mistakes

- Matching `=` before `==`.
- Treating a keyword as a prefix of a longer name.
- Losing line and column, then printing "syntax error" with no location.
- Checking meaning (undefined names, types) inside the parser.
- Stopping at the first error when users expect several.

## 8. Where you meet this

Compilers and interpreters, JSON and configuration loaders, SQL engines, template languages, search query boxes and calculators all lex and parse. Hand-rolled string splitting on such inputs is a common source of bugs, including injection problems.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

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

Back to the [part overview](../README.md).
