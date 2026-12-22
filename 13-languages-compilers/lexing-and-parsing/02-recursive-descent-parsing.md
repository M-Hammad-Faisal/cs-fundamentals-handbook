# Parsing: From Tokens to a Syntax Tree

**Prerequisites:** [Lexing](01-lexing-and-error-messages.md), [context-free grammars](../../01-complexity/theory-of-computation/01-automata-languages-and-grammars.md). The first block repeats the lexer, so this page runs on its own.

## 1. In plain words

Parsing checks that the tokens fit the **grammar** and builds a **tree** that shows how they group. It is the school exercise of *diagramming a sentence*. For `1 + 2 * 3` the tree says "multiply 2 and 3 first, then add 1". That tree is the **abstract syntax tree (AST)**. Everything later (checking, optimising, generating code) works on the tree, never on the text.

## 2. The lexer and the tree classes

The tree is a set of small immutable classes, one per construct. Frozen dataclasses give equality for free (two trees are equal when every part is equal), which makes the round-trip test in section 7 trivial.

```python
import re
import random
from dataclasses import dataclass, fields, is_dataclass

@dataclass(frozen=True)
class Num:
    value: int

@dataclass(frozen=True)
class Var:
    name: str

@dataclass(frozen=True)
class BinOp:
    op: str
    left: object
    right: object

@dataclass(frozen=True)
class Assign:
    name: str
    value: object

@dataclass(frozen=True)
class Print:
    value: object

@dataclass(frozen=True)
class While:
    cond: object
    body: tuple

@dataclass(frozen=True)
class If:
    cond: object
    then: tuple
    orelse: tuple

@dataclass(frozen=True)
class Program:
    body: tuple

def walk(node):
    """Yield a node and every node below it (the basis of most analyses)."""
    yield node
    for f in fields(node):
        value = getattr(node, f.name)
        for item in (value if isinstance(value, tuple) else (value,)):
            if is_dataclass(item):
                yield from walk(item)

tree = Program((Assign("x", BinOp("+", Num(1), BinOp("*", Num(2), Num(3)))),))
print(len(list(walk(tree))))
# 7

class CompileError(Exception):
    """A problem in the source text, with a position that can be drawn."""
    def __init__(self, message, line, col, source):
        super().__init__(message)
        self.message, self.line, self.col, self.source = message, line, col, source

    def __str__(self):
        lines = self.source.split("\n")
        text = lines[self.line - 1] if self.line <= len(lines) else ""
        pad = "".join("\t" if ch == "\t" else " " for ch in text[: self.col - 1])
        return f"line {self.line}, column {self.col}: {self.message}\n    {text}\n    {pad}^"

@dataclass(frozen=True)
class Token:
    kind: str      # "NUM", "NAME", "EOF", or the text itself for keywords and operators
    text: str
    line: int
    col: int

KEYWORDS = frozenset({"print", "while", "if", "else"})

TOKEN_RE = re.compile(r"""
    (?P<SKIP>[ \t\r]+|\#[^\n]*)             # spaces and comments are thrown away
  | (?P<NEWLINE>\n)
  | (?P<NUM>\d+)
  | (?P<NAME>[A-Za-z_][A-Za-z_0-9]*)
  | (?P<OP>==|!=|<=|>=|[-+*/%<>=(){};,])    # two-character operators first
  | (?P<BAD>.)                              # anything else is an error
""", re.VERBOSE)

def tokenize(source, keywords=KEYWORDS):
    tokens, line, line_start = [], 1, 0
    for m in TOKEN_RE.finditer(source):
        kind, text = m.lastgroup, m.group()
        col = m.start() - line_start + 1
        if kind == "NEWLINE":
            line, line_start = line + 1, m.end()
        elif kind == "SKIP":
            continue
        elif kind == "BAD":
            raise CompileError(f"unexpected character {text!r}", line, col, source)
        elif kind == "NAME":
            tokens.append(Token(text if text in keywords else "NAME", text, line, col))
        elif kind == "NUM":
            tokens.append(Token("NUM", text, line, col))
        else:
            tokens.append(Token(text, text, line, col))
    tokens.append(Token("EOF", "", line, len(source) - line_start + 1))
    return tokens
```

Seven nodes: `Program`, `Assign` and the five nodes of the expression. **There are no brackets in the tree**: grouping is expressed by *nesting*. **Unary minus has no node of its own**: the parser turns `-x` into `BinOp('-', Num(0), x)`, so later stages handle one case fewer. Rewriting a convenient surface form into a simpler core form is called **desugaring**.

## 3. The grammar, and why precedence is levels

A **context-free grammar** is a set of rules saying "this thing consists of these parts". Regular expressions cannot handle nested brackets; grammars can, because a rule may mention itself. MiniLang in the usual notation (`[ ]` = optional, `{ }` = repeat):

```
program    := statement* EOF
statement  := NAME "=" expr ";"
            | "print" expr ";"
            | "while" expr block
            | "if" expr block [ "else" block ]
block      := "{" statement* "}"

expr       := additive [ ("==" | "!=" | "<" | ">" | "<=" | ">=") additive ]
additive   := term     { ("+" | "-") term }
term       := unary    { ("*" | "/" | "%") unary }
unary      := "-" unary | atom
atom       := NUM | NAME | "(" expr ")"
```

**Precedence lives in the levels.** An `expr` is built from `additive` parts, an `additive` from `term` parts, a `term` from `unary` parts. The rule that is *deeper* must be finished *first*, so it binds *tighter*. For `1 + 2 * 3` the parser is inside `additive`, reads the term `1`, sees `+` and asks `term` for the right side; that `term` consumes `2 * 3` completely. Nobody wrote "`*` beats `+`" anywhere: it falls out of the shape of the grammar. Parentheses are an `atom` that restarts the chain with `expr`.

**Left recursion and associativity.** The obvious rule `additive := additive "+" term | term` starts with itself, so a recursive-descent method would call itself forever before reading a token. This is **left recursion**. The fix is the loop form: read one `term`, then *loop* while another `+` or `-` follows, building the tree to the left. The loop also gives the right **associativity**: `10 - 3 - 2` must be `(10 - 3) - 2 = 5`. Comparisons are deliberately not chainable (`a < b < c` is an error with a hint).

## 4. The recursive-descent parser

One method per grammar rule, each calling the methods of the rules it contains: the grammar written as code. The AST classes carry no line and column, so the parser keeps a side table from node to position (`positions`) for later checks. A production compiler stores a source *span* on every node.

```python
class Parser:
    def __init__(self, tokens, source):
        self.tokens, self.source, self.i = tokens, source, 0
        self.positions = {}                      # id(node) -> (line, col)

    # -- helpers --------------------------------------------------------
    def peek(self):
        return self.tokens[self.i]

    def at(self, *kinds):
        return self.peek().kind in kinds

    def advance(self):
        tok = self.tokens[self.i]
        if tok.kind != "EOF":
            self.i += 1
        return tok

    def error(self, message, tok):
        return CompileError(message, tok.line, tok.col, self.source)

    def found(self, tok):
        return "end of input" if tok.kind == "EOF" else repr(tok.text)

    def expect(self, kind, what):
        tok = self.peek()
        if tok.kind != kind:
            raise self.error(f"expected {what}, found {self.found(tok)}", tok)
        return self.advance()

    def mark(self, node, tok):
        self.positions[id(node)] = (tok.line, tok.col)
        return node

    # -- statements -----------------------------------------------------
    def program(self):
        body = []
        while not self.at("EOF"):
            body.extend(self.statements())
        return Program(tuple(body))

    def statements(self):
        """One source statement. A list, because desugaring may expand it into several."""
        return [self.statement()]

    def block(self):
        open_tok = self.expect("{", "'{'")
        body = []
        while not self.at("}"):
            if self.at("EOF"):
                raise self.error("this '{' is never closed", open_tok)
            body.extend(self.statements())
        self.advance()
        return tuple(body)

    def statement(self):
        tok = self.peek()
        if tok.kind == "NAME":
            self.advance()
            self.expect("=", "'=' after the variable name")
            value = self.expression()
            self.expect(";", "';' at the end of the statement")
            return self.mark(Assign(tok.text, value), tok)
        if tok.kind == "print":
            self.advance()
            value = self.expression()
            self.expect(";", "';' at the end of the statement")
            return self.mark(Print(value), tok)
        if tok.kind == "while":
            self.advance()
            cond = self.expression()
            return self.mark(While(cond, self.block()), tok)
        if tok.kind == "if":
            self.advance()
            cond = self.expression()
            then = self.block()
            orelse = ()
            if self.at("else"):
                self.advance()
                orelse = self.block()
            return self.mark(If(cond, then, orelse), tok)
        raise self.error(f"expected a statement, found {self.found(tok)}", tok)

    # -- expressions: one method per grammar level ----------------------
    COMPARISONS = ("==", "!=", "<", ">", "<=", ">=")

    def expression(self):
        left = self.additive()
        if self.at(*self.COMPARISONS):
            op = self.advance()
            left = self.mark(BinOp(op.kind, left, self.additive()), op)
            if self.at(*self.COMPARISONS):
                raise self.error("comparisons cannot be chained; use parentheses", self.peek())
        return left

    def additive(self):
        left = self.term()
        while self.at("+", "-"):                 # a loop, not left recursion
            op = self.advance()
            left = self.mark(BinOp(op.kind, left, self.term()), op)
        return left

    def term(self):
        left = self.unary()
        while self.at("*", "/", "%"):
            op = self.advance()
            left = self.mark(BinOp(op.kind, left, self.unary()), op)
        return left

    def unary(self):
        if self.at("-"):
            op = self.advance()
            zero = self.mark(Num(0), op)
            return self.mark(BinOp("-", zero, self.unary()), op)   # -x is 0 - x
        return self.atom()

    def atom(self):
        tok = self.peek()
        if tok.kind == "NUM":
            self.advance()
            return self.mark(Num(int(tok.text)), tok)
        if tok.kind == "NAME":
            self.advance()
            return self.mark(Var(tok.text), tok)
        if tok.kind == "(":
            self.advance()
            inner = self.expression()
            self.expect(")", "')' to close the bracket")
            return inner
        raise self.error(f"expected an expression, found {self.found(tok)}", tok)

def parse_program(source, parser_class=Parser, keywords=KEYWORDS):
    parser = parser_class(tokenize(source, keywords), source)
    return parser.program(), parser.positions

def parse(source):
    return parse_program(source)[0]

print(parse("x = 1 + 2 * 3;").body[0])
# Assign(name='x', value=BinOp(op='+', left=Num(value=1), right=BinOp(op='*', left=Num(value=2), right=Num(value=3))))
print(parse("x = (1 + 2) * 3;").body[0].value.op)
# *
print(parse("x = 10 - 3 - 2;").body[0].value.left)
# BinOp(op='-', left=Num(value=10), right=Num(value=3))
```

The first line shows precedence: the `*` node sits *inside* the `+` node. The second shows brackets. The third shows left associativity: the left child of the top `-` is `10 - 3`.

Every mistake gets a message with a caret:

```python
for bad in ["x = 3\nprint x;", "y = (1 + ;", "while 1 {\n    x = 1;"]:
    try:
        parse(bad)
    except CompileError as err:
        print(err)
# line 2, column 1: expected ';' at the end of the statement, found 'print'
#     print x;
#     ^
# line 1, column 10: expected an expression, found ';'
#     y = (1 + ;
#              ^
# line 1, column 9: this '{' is never closed
#     while 1 {
#             ^
```

The parser only discovers the missing `;` when it meets the *next* token, so it points at `print`. Better compilers remember where the previous token ended and point there; the third message points at the opening brace, because that is the real culprit.

## 5. Seeing the tree

A small recursive printer shows the shape with indentation, the best debugging tool a compiler writer has.

```python
def dump(node, depth=0):
    pad = "  " * depth
    match node:
        case Num(v):
            return f"{pad}Num {v}"
        case Var(name):
            return f"{pad}Var {name}"
        case BinOp(op, left, right):
            return f"{pad}BinOp {op}\n{dump(left, depth + 1)}\n{dump(right, depth + 1)}"
        case Assign(name, value):
            return f"{pad}Assign {name}\n{dump(value, depth + 1)}"
        case Print(value):
            return f"{pad}Print\n{dump(value, depth + 1)}"
        case While(cond, body):
            return (f"{pad}While\n{pad}  cond:\n{dump(cond, depth + 2)}\n{pad}  body:\n"
                    + "\n".join(dump(s, depth + 2) for s in body))
        case If(cond, then, orelse):
            text = (f"{pad}If\n{pad}  cond:\n{dump(cond, depth + 2)}\n{pad}  then:\n"
                    + "\n".join(dump(s, depth + 2) for s in then))
            if orelse:
                text += f"\n{pad}  else:\n" + "\n".join(dump(s, depth + 2) for s in orelse)
            return text
        case Program(body):
            return f"{pad}Program\n" + "\n".join(dump(s, depth + 1) for s in body)

print(dump(parse("""
n = 6;
if -n < 2 * (n + 1) { print n % 4; }
""")))
# Program
#   Assign n
#     Num 6
#   If
#     cond:
#       BinOp <
#         BinOp -
#           Num 0
#           Var n
#         BinOp *
#           Num 2
#           BinOp +
#             Var n
#             Num 1
#     then:
#       Print
#         BinOp %
#           Var n
#           Num 4
```

The unary minus became `0 - n`, the brackets are gone but `n + 1` sits under the `*`, and the comparison is the root because it has the lowest precedence.

## 6. Pratt parsing: one loop and a table

With many operators, one method per level becomes long. **Pratt parsing** (precedence climbing) uses a table of binding strengths and a single recursive function: parse an operand, then keep absorbing operators whose strength is at least the current minimum. For a left-associative operator the right side is parsed with a minimum one higher; for a right-associative one (such as `^` for power) with the same value.

```python
STRENGTH = {"==": (1, "left"), "<": (1, "left"), "+": (2, "left"), "-": (2, "left"),
            "*": (3, "left"), "/": (3, "left"), "^": (4, "right")}

def pratt(words, minimum=0):
    """Consume tokens from the front of `words` and return a nested tuple."""
    left = words.pop(0)
    if left == "(":
        left = pratt(words)
        words.pop(0)                          # the ")"
    while words and words[0] in STRENGTH and STRENGTH[words[0]][0] >= minimum:
        op = words.pop(0)
        strength, side = STRENGTH[op]
        left = (op, left, pratt(words, strength + 1 if side == "left" else strength))
    return left

print(pratt("1 + 2 * 3".split()))
# ('+', '1', ('*', '2', '3'))
print(pratt("10 - 3 - 2".split()))
# ('-', ('-', '10', '3'), '2')
print(pratt("2 ^ 3 ^ 2".split()))
# ('^', '2', ('^', '3', '2'))
print(pratt("( 1 + 2 ) * 3".split()))
# ('*', ('+', '1', '2'), '3')
```

Adding an operator is now one table entry. This version works on words separated by spaces and has no error checks; a real one reads tokens and reports positions.

## 7. A formatter and the round-trip property

A **formatter** turns a tree back into source text. It is the ideal test of a parser, because a *property* must hold for every program:

> `parse(format(parse(src))) == parse(src)`

Formatters are also real products: `black`, `gofmt` and `rustfmt` parse code into a tree and print it back in one agreed layout, which ends arguments about spacing. The formatter must add brackets exactly where the grammar needs them. Each level has a number; a child needs brackets if it binds *looser* than the slot it sits in. For the right operand of a left-associative operator, the same level also needs brackets (`a - (b - c)`).

```python
PREC = {"==": 1, "!=": 1, "<": 1, ">": 1, "<=": 1, ">=": 1,
        "+": 2, "-": 2, "*": 3, "/": 3, "%": 3}

def fmt_expr(expr, min_prec=0):
    match expr:
        case Num(value) if value < 0:
            return f"(0 - {-value})"                  # the parser never makes these, hand-built trees might
        case Num(value):
            return str(value)
        case Var(name):
            return name
        case BinOp(op, left, right):
            prec = PREC[op]
            left_min = prec + 1 if prec == 1 else prec    # comparisons do not chain
            text = f"{fmt_expr(left, left_min)} {op} {fmt_expr(right, prec + 1)}"
            return f"({text})" if prec < min_prec else text

def fmt_block(body, depth):
    pad, lines = "    " * depth, []
    for stmt in body:
        match stmt:
            case Assign(name, value):
                lines.append(f"{pad}{name} = {fmt_expr(value)};")
            case Print(value):
                lines.append(f"{pad}print {fmt_expr(value)};")
            case While(cond, loop_body):
                lines.append(f"{pad}while {fmt_expr(cond)} {{")
                lines += fmt_block(loop_body, depth + 1)
                lines.append(f"{pad}}}")
            case If(cond, then, orelse):
                lines.append(f"{pad}if {fmt_expr(cond)} {{")
                lines += fmt_block(then, depth + 1)
                if orelse:
                    lines.append(f"{pad}}} else {{")
                    lines += fmt_block(orelse, depth + 1)
                lines.append(f"{pad}}}")
    return lines

def format_program(program):
    return "\n".join(fmt_block(program.body, 0)) + "\n"

messy = "n=27;steps=0;while n!=1{if n%2==0{n=n/2;}else{n=3*n+1;} steps=steps+1;}print -(steps-1)*2;"
print(format_program(parse(messy)), end="")
# n = 27;
# steps = 0;
# while n != 1 {
#     if n % 2 == 0 {
#         n = n / 2;
#     } else {
#         n = 3 * n + 1;
#     }
#     steps = steps + 1;
# }
# print (0 - (steps - 1)) * 2;
```

Now the round-trip test over typical programs, a comment-only one, and 500 random expression trees:

```python
PROGRAMS = {
    "sum 1..10": """
        i = 1; total = 0;
        while i <= 10 { total = total + i; i = i + 1; }
        print total;
    """,
    "factorial of 5": """
        n = 5; result = 1;
        while n > 1 { result = result * n; n = n - 1; }
        print result;
    """,
    "gcd(48, 18)": """
        a = 48; b = 18;
        while b != 0 { t = a % b; a = b; b = t; }
        print a;
    """,
    "collatz steps from 27": """
        n = 27; steps = 0;
        while n != 1 {
            if n % 2 == 0 { n = n / 2; } else { n = 3 * n + 1; }
            steps = steps + 1;
        }
        print steps;
    """,
    "is 97 prime?": """
        n = 97; i = 2; prime = 1;
        while i * i <= n {
            if n % i == 0 { prime = 0; }
            i = i + 1;
        }
        print prime;
    """,
}

def random_expr(rng, depth):
    if depth == 0 or rng.random() < 0.3:
        return Num(rng.randint(0, 9)) if rng.random() < 0.5 else Var(rng.choice("abc"))
    return BinOp(rng.choice(list(PREC)), random_expr(rng, depth - 1), random_expr(rng, depth - 1))

def round_trips(program):
    return parse(format_program(program)) == program

sources = list(PROGRAMS.values()) + ["# only a comment\n", "if 1 { } else { }", "x = ((1));"]
print(all(round_trips(parse(src)) for src in sources))
# True
rng = random.Random(7)
trees = [Program((Assign("x", random_expr(rng, 4)),)) for _ in range(500)]
print(all(round_trips(t) for t in trees))
# True
print(format_program(Program((Assign("x", BinOp("-", Var("a"), BinOp("-", Var("b"), Var("c")))),))), end="")
# x = a - (b - c);
```

Without the brackets, `a - b - c` would parse as `(a - b) - c`, a different tree. This is a small **property-based test**: generate many inputs and check an invariant. It finds precedence bugs that hand-written examples miss.

## 8. What changes in real systems

- **yacc and Bison** generate **LR/LALR** parsers from a grammar file; they work bottom-up and accept left-recursive rules.
- **ANTLR** generates a lexer and an adaptive top-down parser for many target languages.
- **PEG** grammars use ordered choice, so there is no ambiguity by construction; **parser combinators** are the same idea as library functions. Python's own parser has been PEG-based since version 3.9, as far as I know.
- **tree-sitter** builds an *incremental* parser that repairs only the changed part of the tree and keeps a tree with error nodes while you type.
- **Error recovery.** Our parser stops at the first error. Real ones use **panic mode**: discard tokens up to a **synchronisation point** (`;` or `}`) and continue, while suppressing *cascading* bogus errors (practice 1).
- **Concrete versus abstract trees.** An AST drops brackets and comments. A tool that must preserve them needs a **concrete syntax tree**.
- **Depth.** A recursive parser can hit the recursion limit on very deeply nested input; production parsers limit depth or avoid deep native recursion.

Python exposes its own tree through the standard `ast` module:

```python
import ast

py_tree = ast.parse("x = 1 + 2 * 3")
print(type(py_tree).__name__, type(py_tree.body[0]).__name__, type(py_tree.body[0].value).__name__)
# Module Assign BinOp
print(any(isinstance(n, ast.BinOp) for n in ast.walk(py_tree)))
# True
```

## 9. Common mistakes

- A left-recursive rule (`expr := expr "+" term`) in a recursive-descent parser: it recurses forever.
- Encoding precedence with `if` checks scattered through one big function instead of one level (or one table entry) per precedence.
- Building `a - b - c` as `a - (b - c)` by recursing on the right. Subtraction and division fold to the left.
- Doing semantic checks inside the parser, so grammar and meaning are tangled.
- Forgetting that mutable tree nodes can be changed behind your back; frozen dataclasses prevent it.

## 10. Two real-world examples

**Example 1: A formatter that kept breaking code.** A team reformatted configuration snippets with regular expressions and string replacement. It worked until a nested expression with a bracket inside a quoted string appeared, and the script moved a bracket and changed the meaning. They rebuilt it as tokenise, parse, print. A printer that only prints trees cannot invent or lose brackets, and a round-trip test caught later regressions.

**Example 2: The calculator that subtracted wrongly.** A hand-written evaluator for a billing formula parsed `a - b - c` by recursing on the right, so it computed `a - (b - c)`. Tests with a single subtraction passed for months. A random round-trip test found it on the first run.

## 11. Practice

1. Make the parser **report several errors** at once using panic-mode recovery at statement level.
2. Write a **fuzz test**: feed random token soup to `parse` and check that the only exception that escapes is `CompileError`.
3. Add `^` (right associative, stronger than `*`) to the Pratt parser's output evaluator: write `evaluate_tuple` for it and check `2 ^ 3 ^ 2`.
4. What does `parse("x = a < b < c;")` report, and why is that better than accepting it?
5. Show with `dump` how `print (1 + 2) * -3;` is shaped.
6. Write `depth(node)` returning the height of an AST and compare `1 + 2 + 3 + 4` with `1 + (2 + (3 + 4))`.

<details>
<summary>Solutions</summary>

1. Wrap each top-level statement in `try`, record the error, then skip tokens up to and including the next `;`. The loop always consumes at least one token or reaches the end.

   ```python
   class RecoveringParser(Parser):
       def __init__(self, tokens, source):
           super().__init__(tokens, source)
           self.errors = []

       def program(self):
           body = []
           while not self.at("EOF"):
               try:
                   body.extend(self.statements())
               except CompileError as err:
                   self.errors.append(err)
                   while not self.at("EOF", ";"):      # synchronise
                       self.advance()
                   if self.at(";"):
                       self.advance()
           return Program(tuple(body))

   messy_src = "x = ;\ny = 2;\nprint (1 + ;\nprint y;"
   parser = RecoveringParser(tokenize(messy_src), messy_src)
   program = parser.program()
   print(len(parser.errors), len(program.body))
   # 2 2
   print(parser.errors[1])
   # line 3, column 12: expected an expression, found ';'
   #     print (1 + ;
   #                ^
   ```

   Two errors are reported and the two good statements are still in the tree. Errors inside a block still abort the whole block; recovering there needs the same trick at block level (stop at `}`).

2. ```python
   pieces = ["x", "y", "1", "42", "+", "-", "*", "/", "%", "==", "<=", "(", ")", "{", "}",
             ";", "=", "print", "while", "if", "else", "#", "$", "\n"]
   rng = random.Random(3)
   unexpected = 0
   for _ in range(3000):
       source = " ".join(rng.choice(pieces) for _ in range(rng.randint(0, 12)))
       try:
           parse(source)
       except CompileError:
           pass
       except Exception:
           unexpected += 1
   print("unexpected exceptions:", unexpected)
   # unexpected exceptions: 0
   ```

   A parser that crashes with `IndexError` or `AttributeError` on bad input is a bug, since users produce bad input all the time.

3. ```python
   def evaluate_tuple(t):
       if isinstance(t, str):
           return int(t)
       op, a, b = t[0], evaluate_tuple(t[1]), evaluate_tuple(t[2])
       return {"+": a + b, "-": a - b, "*": a * b, "^": a ** b}[op]

   print(evaluate_tuple(pratt("2 ^ 3 ^ 2".split())))
   # 512
   ```

   Right associativity gives 2^(3^2) = 512; left would give 64.

4. ```python
   try:
       parse("x = a < b < c;")
   except CompileError as err:
       print(err.message)
   # comparisons cannot be chained; use parentheses
   ```

   Silently reading it as `(a < b) < c` compares a 0 or 1 with `c`, which is almost never intended.

5. ```python
   print(dump(parse("print (1 + 2) * -3;")))
   # Program
   #   Print
   #     BinOp *
   #       BinOp +
   #         Num 1
   #         Num 2
   #       BinOp -
   #         Num 0
   #         Num 3
   ```

6. ```python
   def depth(node):
       children = []
       for f in fields(node):
           v = getattr(node, f.name)
           children += [x for x in (v if isinstance(v, tuple) else (v,)) if is_dataclass(x)]
       return 1 + max((depth(c) for c in children), default=0)

   for src in ("x = 1 + 2 + 3 + 4;", "x = 1 + (2 + (3 + 4));", "x = (1 + 2) + (3 + 4);"):
       print(depth(parse(src).body[0].value))
   # 4
   # 4
   # 3
   ```

   The first two are mirror images (same height, 4); the balanced form is shallower.

</details>

## 12. Check yourself

1. What is an abstract syntax tree, and what does "abstract" leave out?
2. Why does a recursive-descent parser need a loop instead of a left-recursive rule, and what does the loop do for associativity?
3. How does the grammar make `*` bind tighter than `+` without a precedence table?
4. What does a Pratt parser do differently?
5. What does the round-trip property test?
6. Where does the formatter need brackets?
7. What is desugaring? Give one example from this page.

<details>
<summary>Answers</summary>

1. A tree recording what is an operand of what. It leaves out spaces, comments, brackets and semicolons; nesting replaces brackets.
2. A rule like `additive := additive "+" term` calls itself before consuming a token. The loop folds further parts onto the left, so `10 - 3 - 2` means `(10 - 3) - 2`.
3. `additive` is built from `term`s, so a multiplication is completed, deeper in the tree, before the addition around it can use it.
4. It uses one loop and a table of operator strengths instead of one method per level.
5. That printing and parsing are consistent inverses on the tree, which catches precedence, associativity and bracket mistakes.
6. Around a child that binds looser than its slot, around the right operand of a left-associative operator at the same level, and around a comparison nested in another comparison.
7. Rewriting a surface form into a simpler core form; `-x` becomes `0 - x`.

</details>

[Back to Languages and Compilers](../README.md)
