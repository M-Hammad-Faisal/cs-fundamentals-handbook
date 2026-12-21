# From Source Code to a Syntax Tree: Lexing, Parsing and Checking

**Prerequisites:** [Automata, languages and grammars](../../01-complexity/theory-of-computation/01-automata-languages-and-grammars.md) (regular expressions, context-free grammars), [Build a tiny interpreter](../../08-modern-python/internals/02-build-a-tiny-interpreter.md) (the same idea in a smaller form) and [Paradigms and functional ideas](../paradigms-and-types/01-paradigms-lambda-calculus-and-functional-ideas.md) (dataclasses and `match` on trees). Next: [IR, optimisation and code generation](02-ir-optimisation-and-code-generation.md), which reuses the language and syntax tree built here.

## 1. In plain words

A computer cannot run the text `total = total + 1;`. Text is just characters. A **compiler** (or interpreter) must first work out what the text *means*, and it does that in the same way you read a sentence:

- **Lexing** (also called tokenising) is splitting the sentence into **words and punctuation**. `total = total + 1;` becomes `total`, `=`, `total`, `+`, `1`, `;`. A lexer does not understand anything; it only groups characters, like cutting a sentence at the spaces and commas.
- **Parsing** checks that the words fit the **grammar** and builds a **tree** that shows how they group. It is the school exercise of *diagramming a sentence*. For `1 + 2 * 3` the tree says "multiply 2 and 3 first, then add 1". That tree is the **abstract syntax tree (AST)**.
- **Semantic analysis** checks that a grammatical sentence also **makes sense**. "The colourless idea sleeps" is grammatical but meaningless; `print y;` is grammatical but meaningless if `y` was never given a value. A **symbol table** (a list of the names that exist and what we know about them) is the tool for this.

Everything later in a compiler (optimising, generating machine code) works on the tree, not on the text. A good tree means the rest of the compiler never has to think about spaces, comments or brackets again. The same tree also powers formatters, linters, refactoring tools and editor features, which is why this one idea matters well beyond writing compilers.

## 2. The pipeline

```
 source text      "x = 1 + 2 * 3;"
      |
      v   LEXER             characters  -> tokens         (regular languages, section 5)
 tokens           x  =  1  +  2  *  3  ;
      |
      v   PARSER            tokens      -> syntax tree    (context-free grammar, section 6)
 AST              Assign(x, BinOp(+, 1, BinOp(*, 2, 3)))
      |
      v   SEMANTIC ANALYSIS names, types, scopes          (symbol table, section 9)
 checked AST      the same tree, plus facts and errors
      |
      v   LOWERING          tree        -> intermediate code (IR)      [next lesson]
 IR               simple instructions, such as  t1 = 2 * 3 ; t2 = 1 + t1
      |
      v   OPTIMISER         IR          -> faster IR                   [next lesson]
      |
      v   CODE GENERATOR    IR          -> machine code or bytecode    [next lesson]
 output           something a CPU or a virtual machine can run
```

The first three stages are the **front end** (they depend on the *source language*); the last stages are the **back end** (they depend on the *target machine*). Splitting them is why one back end can serve many languages and one language can target many machines. An **interpreter** skips the back end and acts on the tree directly; this lesson builds that as the *reference semantics* in section 8, the simplest possible statement of what every program means.

## 3. MiniLang and its syntax tree

We use one small language throughout, **MiniLang**, which is just big enough to write loops, conditions and arithmetic.

```
# statements
name = expr;                       assign (this also creates the variable)
print expr;                        output a value
while expr { ... }                 repeat while the condition is non-zero
if expr { ... } else { ... }       else is optional

# expressions: integers, names, parentheses, unary minus,
#   + - * / %        (integer arithmetic; / and % follow Python's // and %)
#   == != < > <= >=  (the result is 0 or 1)
# A condition is true when it is non-zero. Line comments start with #.
```

The syntax tree is a set of small immutable classes, one per kind of construct. Frozen dataclasses give us equality for free (two trees are equal when every part is equal), which makes tests and the round-trip check in section 10 trivial.

```python
import re
import random
import operator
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
```

Seven nodes: `Program`, `Assign`, and the five nodes of the expression. Two design choices matter. **There are no brackets in the tree**: grouping is expressed by *nesting*, so `(1 + 2) * 3` and `1 + 2 * 3` differ only in which node is inside which. **Unary minus has no node of its own**: the parser will turn `-x` into `BinOp('-', Num(0), x)`, so every later stage handles one case fewer. Turning a convenient surface form into a simpler core form is called **desugaring**.

## 4. Error messages that point at the problem

Good compilers are judged on their error messages as much as on their speed. A message needs three things: **what** is wrong, **where** it is (line and column), and a **picture** of the line with a caret under the culprit. We write one small reusable exception that every stage can raise.

```python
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

print(CompileError("unexpected character '$'", 1, 7, "x = 3 $ 4;"))
# line 1, column 7: unexpected character '$'
#     x = 3 $ 4;
#           ^
```

The padding copies tab characters from the source line instead of replacing them by one space, so the caret stays under the right character even when the line is indented with tabs. Lines and columns are counted from 1, as editors show them.

## 5. The lexer

The lexer reads characters and produces **tokens**: a *kind* (number, name, operator), the *text*, and the *position*. The shapes of tokens (digits, identifiers, a fixed set of operators) are **regular languages**, so a regular expression is exactly the right tool, as in the automata lesson. We write one pattern with a *named group per token kind*; at each position the regex engine tries the groups in order, and the first that matches wins. Order matters: `==` must be tried before `=`, or `==` would lex as two `=` tokens. The last group matches *any* character, so an unknown character is reported as an error with a position instead of being silently skipped.

```python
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

print([(t.kind, t.text) for t in tokenize("x = 3 + 42;  # note")])
# [('NAME', 'x'), ('=', '='), ('NUM', '3'), ('+', '+'), ('NUM', '42'), (';', ';'), ('EOF', '')]
print([(t.kind, t.line, t.col) for t in tokenize("a <= 1\nb")])
# [('NAME', 1, 1), ('<=', 1, 3), ('NUM', 1, 6), ('NAME', 2, 1), ('EOF', 2, 2)]
try:
    tokenize("x = 3 $ 4;")
except CompileError as err:
    print(err)
# line 1, column 7: unexpected character '$'
#     x = 3 $ 4;
#           ^
```

Notes on the design. Keywords are lexed as names first and then *reclassified*, so `whilex` is a name, not `while` followed by `x`. The comment `# note` and all spaces vanish here, which is why the parser never has to think about them. The final **EOF** token gives the parser a clean "end of input" to point at instead of running off the end of a list. (The `,` is lexed but MiniLang itself does not use it; the practice section does.)

## 6. The parser

The parser turns the flat token list into a tree. We write a **recursive-descent parser**: one method per grammar rule, each calling the methods of the rules it contains. It is the grammar written as code, which is why it is the most common way to write a parser by hand.

### The grammar, and why precedence is levels

A **context-free grammar** (from the automata lesson) is a set of rules saying "this thing consists of these parts". Regular expressions cannot handle nested brackets, but grammars can, because a rule may mention itself. Here is MiniLang's grammar in the usual notation (`*` = zero or more, `[ ]` = optional, `{ }` = repeat):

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

**Precedence lives in the levels.** Read the expression rules from the top: an `expr` is built from `additive` parts, an `additive` from `term` parts, a `term` from `unary` parts. The rule that is *deeper* must be finished *first*, so it binds *tighter*. For `1 + 2 * 3` the parser is inside `additive`, reads the term `1`, sees `+`, and asks `term` for the right side; that `term` consumes `2 * 3` completely. So multiplication ends up lower in the tree and is evaluated first. Nobody wrote "`*` beats `+`" anywhere: it falls out of the shape of the grammar. Parentheses are an `atom` that restarts the whole chain with `expr`, which is how brackets override precedence.

**Left recursion and associativity.** The obvious way to write addition is `additive := additive "+" term | term`. That rule starts with itself, so a recursive-descent method would call itself forever before reading a single token. This is **left recursion**, and it is the standard trap. The fix is the loop form used above: read one `term`, then *loop* while another `+` or `-` follows, building the tree to the left as we go. The loop also gives the right **associativity**: `10 - 3 - 2` must be `(10 - 3) - 2 = 5`, not `10 - (3 - 2) = 9`. Comparisons are deliberately not chainable (`a < b < c` is an error with a hint, instead of quietly meaning something surprising).

Positions: our AST classes carry no line and column, so the parser keeps a side table from node to position (`positions`) for the semantic checker to use. A production compiler stores a source *span* on every node; a side table keeps this lesson's tree exactly the shape shown in section 3.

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

The first line shows precedence: the `*` node sits *inside* the `+` node. The second shows brackets: with them, the outermost operation becomes `*`. The third shows left associativity: the left child of the top `-` is `10 - 3`.

Every kind of mistake gets a message with a caret. Try three typical ones:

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

Notice the first message: the parser only discovers the missing `;` when it meets the *next* token, so it points at `print`, not at the end of `x = 3`. Better compilers remember where the previous token ended and point there; the third message shows a cheap improvement of the same kind (point at the opening brace, because that is the real culprit).

## 7. Seeing the tree

The `repr` of a dataclass is accurate but hard to read for deep trees. A small recursive printer shows the shape with indentation, which is the best debugging tool a compiler writer has.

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

Read the condition as a tree: the unary minus became `0 - n`, the brackets are gone but `n + 1` sits under the `*`, and the comparison is the root because it has the lowest precedence.

## 8. The reference interpreter

Before compiling anything we need an unambiguous answer to "what should this program do?". The simplest answer is a **tree-walking interpreter**: one `match` case per node type. It is slow, but it is short enough to be obviously right, so later stages (an optimiser, a code generator) can be tested by checking they produce the *same output* as this one. MiniLang's numbers are Python integers, and `/` and `%` use Python's `//` and `%`, which round toward negative infinity (`-7 // 2` is `-4`).

```python
class RunError(Exception):
    """A problem found while running (not while compiling)."""

OPS = {
    "+": operator.add, "-": operator.sub, "*": operator.mul,
    "/": operator.floordiv, "%": operator.mod,
    "==": lambda a, b: int(a == b), "!=": lambda a, b: int(a != b),
    "<": lambda a, b: int(a < b), ">": lambda a, b: int(a > b),
    "<=": lambda a, b: int(a <= b), ">=": lambda a, b: int(a >= b),
}

class Interpreter:
    def __init__(self, max_steps=100_000):
        self.env, self.output = {}, []
        self.steps, self.max_steps = 0, max_steps

    def run(self, program):
        self.exec_block(program.body)
        return self.output

    def tick(self):                              # a guard against infinite loops
        self.steps += 1
        if self.steps > self.max_steps:
            raise RunError("step limit exceeded (infinite loop?)")

    def exec_block(self, body):
        for stmt in body:
            self.exec_stmt(stmt)

    def exec_stmt(self, stmt):
        match stmt:
            case Assign(name, value):
                self.env[name] = self.evaluate(value)
            case Print(value):
                self.output.append(self.evaluate(value))
            case While(cond, body):
                while self.evaluate(cond) != 0:
                    self.tick()
                    self.exec_block(body)
            case If(cond, then, orelse):
                self.exec_block(then if self.evaluate(cond) != 0 else orelse)
            case _:
                raise RunError(f"cannot execute {stmt!r}")

    def evaluate(self, expr):
        match expr:
            case Num(value):
                return value
            case Var(name):
                if name not in self.env:
                    raise RunError(f"variable {name!r} has no value yet")
                return self.env[name]
            case BinOp(op, left, right):
                a, b = self.evaluate(left), self.evaluate(right)
                try:
                    return OPS[op](a, b)
                except ZeroDivisionError:
                    raise RunError(f"{a} {op} {b}: division by zero") from None
            case _:
                raise RunError(f"cannot evaluate {expr!r}")

def run(source):
    return Interpreter().run(parse(source))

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

for title, source in PROGRAMS.items():
    print(title, run(source))
# sum 1..10 [55]
# factorial of 5 [120]
# gcd(48, 18) [6]
# collatz steps from 27 [111]
# is 97 prime? [1]
print(run("print -7 / 2; print -7 % 2; print 7 - -3;"))
# [-4, 1, 10]
for risky in ["print 1 / (2 - 2);", "print ghost;", "x = 1; while x { }"]:
    try:
        run(risky)
    except RunError as err:
        print("runtime error:", err)
# runtime error: 1 / 0: division by zero
# runtime error: variable 'ghost' has no value yet
# runtime error: step limit exceeded (infinite loop?)
```

All five answers are the textbook ones (Collatz starting at 27 takes 111 steps). The last loop shows the interpreter's weakness: `print ghost;` is only caught when that line *runs*. If it sat in a branch that rarely executes, the bug would stay hidden for months. Catching it before running is the job of the next section.

## 9. Semantic analysis: a symbol table and definite assignment

The parser accepts any grammatical program, including `print ghost;`. **Semantic analysis** is the stage that rejects programs that are well-formed but meaningless. It walks the tree while keeping a **symbol table**: the set of names known so far and what is true of them. MiniLang has one global scope and one type (integers), so our table only needs to answer one question: *is this variable certain to have a value here, on every path that reaches this point?* This property is called **definite assignment**, and languages such as Java and C# enforce it.

The rules follow the shape of the control flow:

- `name = expr;` first checks `expr`, *then* adds `name` to the assigned set.
- A `while` body may run zero times, so names assigned inside it do **not** count after the loop.
- An `if`/`else` counts a name afterwards only if **both** branches assign it (the set **intersection**). A missing `else` is an empty branch, so it assigns nothing.

```python
def analyse(program, positions, source):
    """Return a list of CompileError for variables that may be read before assignment."""
    ever_assigned = {n.name for n in walk(program) if isinstance(n, Assign)}
    errors = []

    def error_at(node, message):
        line, col = positions[id(node)]
        errors.append(CompileError(message, line, col, source))

    def check_expr(expr, assigned):
        for node in walk(expr):
            if isinstance(node, Var) and node.name not in assigned:
                if node.name in ever_assigned:
                    error_at(node, f"{node.name!r} might not be assigned on every path to here")
                else:
                    error_at(node, f"{node.name!r} is used but never assigned")

    def check_block(body, assigned):
        for stmt in body:
            match stmt:
                case Assign(name, value):
                    check_expr(value, assigned)
                    assigned = assigned | {name}
                case Print(value):
                    check_expr(value, assigned)
                case While(cond, loop_body):
                    check_expr(cond, assigned)
                    check_block(loop_body, assigned)         # may run zero times:
                    # ...so the assignments inside do not survive the loop.
                case If(cond, then, orelse):
                    check_expr(cond, assigned)
                    assigned = check_block(then, assigned) & check_block(orelse, assigned)
        return assigned

    check_block(program.body, frozenset())
    return errors

def check(source):
    program, positions = parse_program(source)
    return analyse(program, positions, source)

faulty = """total = 0;
i = 0;
while i < 3 { total = total + i; i = i + 1; }
if total > 2 { flag = 1; }
print flag;
print count;
"""
for err in check(faulty):
    print(err)
# line 5, column 7: 'flag' might not be assigned on every path to here
#     print flag;
#           ^
# line 6, column 7: 'count' is used but never assigned
#     print count;
#           ^
print([len(check(src)) for src in PROGRAMS.values()])
# [0, 0, 0, 0, 0]
```

`flag` is assigned in the `then` branch only, so after the `if` it is not *definitely* assigned; `count` is never assigned at all, which deserves a plainer message. All five good programs from section 8 pass. Notice that the analysis ran **without executing anything**: it works on every possible run at once, and that is the point of a static check.

This is deliberately the minimum. A real compiler's semantic analysis adds: **types** (is `"a" + 1` allowed?), **scopes** (a variable declared inside a function or block is invisible outside it, and an inner name can *shadow* an outer one, so the symbol table becomes a stack of tables), **declarations** (a separate `let` that creates a name, so a typo like `totl = total + 1;` is an error instead of a new variable), **function signatures**, and a precise flow analysis (the real definite-assignment rules also cope with `break`, `return` and exceptions). The shape stays the same: walk the tree, carry a table, report errors with positions.

## 10. A formatter and the round-trip property

A **formatter** turns a tree back into source text. It is the ideal test of a parser, because it gives us a *property* that must hold for every program:

> `parse(format(parse(src))) == parse(src)`

Printing a tree and parsing it again must give back the same tree. Formatters are also a real product: tools such as `black`, `gofmt` and `rustfmt` work by parsing code into a tree and printing it back in one agreed layout, which is why they erase all the arguments about spacing.

The formatter must add brackets exactly where the grammar needs them. Each level gets a number; a child needs brackets if it binds *looser* than the slot it sits in. For the right operand of a left-associative operator, "the same level" also needs brackets (`a - (b - c)` must not lose its brackets).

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

The messy one-liner comes back neatly laid out, and the unary minus is printed as the `0 - ...` it really is. The round-trip test over our five programs, the faulty one, a comment-heavy one, and 500 randomly generated expression trees:

```python
def random_expr(rng, depth):
    if depth == 0 or rng.random() < 0.3:
        return Num(rng.randint(0, 9)) if rng.random() < 0.5 else Var(rng.choice("abc"))
    return BinOp(rng.choice(list(PREC)), random_expr(rng, depth - 1), random_expr(rng, depth - 1))

def round_trips(program):
    return parse(format_program(program)) == program

sources = list(PROGRAMS.values()) + [faulty, "# only a comment\n", "if 1 { } else { }", "x = ((1));"]
print(all(round_trips(parse(src)) for src in sources))
# True
rng = random.Random(7)
trees = [Program((Assign("x", random_expr(rng, 4)),)) for _ in range(500)]
print(all(round_trips(t) for t in trees))
# True
print(format_program(Program((Assign("x", BinOp("-", Var("a"), BinOp("-", Var("b"), Var("c")))),))), end="")
# x = a - (b - c);
```

The last line shows why the brackets matter: without them, `a - b - c` would parse as `(a - b) - c`, a different tree. The test with random trees is a small **property-based test**: instead of choosing examples by hand, generate many and check an invariant. It finds bugs in precedence handling that hand-written examples miss, which is why most real parsers are tested this way.

## 11. Parser generators and real tools

Writing a parser by hand is fine for a small language and common for large ones. The alternative is to *describe* the grammar and let a tool write the parser:

- **yacc and Bison** (and their descendants) generate **LR/LALR** parsers from a grammar file; they read bottom-up and handle left-recursive rules directly, so the grammar can be written the natural way.
- **ANTLR** generates a lexer and a parser (an adaptive top-down algorithm) for many target languages, and also produces a tree you can walk with a visitor.
- **PEG** (parsing expression grammars) write a grammar as ordered choices, so there is no ambiguity by construction; **parser combinators** are the same idea as ordinary library functions. Python's own parser has been PEG-based since version 3.9, as far as I know.
- **Pratt parsing** ("precedence climbing") replaces the stack of levels in section 6 with one loop and a table of operator strengths, which is much shorter for languages with dozens of operators.
- **tree-sitter** builds an *incremental* parser: after one keystroke it repairs only the part of the tree that changed, and keeps producing a tree even when the code is mid-edit. Many editors use it for syntax highlighting and code navigation.

The tree is the shared starting point for the whole tooling world. Python exposes its own tree through the standard `ast` module, with node names much like ours:

```python
import ast

py_tree = ast.parse("x = 1 + 2 * 3")
print(type(py_tree).__name__, type(py_tree.body[0]).__name__, type(py_tree.body[0].value).__name__)
# Module Assign BinOp
print(any(isinstance(n, ast.BinOp) for n in ast.walk(py_tree)))
# True
```

Linters (find unused variables, like the practice below), formatters, type checkers, refactoring tools ("rename this symbol everywhere") and editor features such as go-to-definition (usually served through the **Language Server Protocol**) all begin by parsing source into a tree and then walking it. Writing a small linter on top of `walk` is a good way to feel that.

## 12. Error recovery, and what changes at real scale

**Error recovery.** Our parser stops at the first error. A compiler that reports one problem per run wastes the programmer's time, so real parsers try to continue. The classic method is **panic mode**: after an error, discard tokens until a **synchronisation point** (often `;` or a closing `}`), then resume parsing as if nothing had happened. The risk is *cascading* errors, where one real mistake produces ten bogus messages, so good compilers suppress errors that follow too closely. Editors need even more: tree-sitter style parsers keep a tree with explicit "error" nodes, so highlighting survives while you type. Practice 3 builds a simple panic-mode recovery.

**What changes at real scale.**

- *The lexer gets harder.* String escapes, nested comments, Unicode identifiers, numbers with underscores, and in Python-like languages **indentation tokens** (`INDENT` and `DEDENT` generated by the lexer from leading spaces). A preprocessor or macro system may rewrite text before lexing at all.
- *Nodes carry spans, not points.* Each node stores a start and an end position, and often a reference to its file, so errors can underline a whole expression and tools can map back from the tree to text.
- *Performance matters.* Parsing is usually linear in the size of the input, but names are **interned** (stored once), nodes are allocated in bulk, and deep nesting needs care: our recursive parser would hit Python's recursion limit on hundreds of nested brackets. Production parsers either limit nesting depth or avoid deep native recursion.
- *More front-end stages.* Name resolution across files and modules, type inference, generics, and checks such as exhaustiveness of `match`. These are most of the work in a real compiler's front end.
- *Concrete versus abstract trees.* Our AST drops brackets, comments and whitespace. A formatter or refactoring tool that must *preserve* comments needs a **concrete syntax tree** that keeps every token and its surrounding trivia. Many tools keep both: a lossless tree for editing and a cleaner one for analysis.
- *Error messages become a product.* Hints, "did you mean", and several errors per run are what users remember about a compiler.

## 13. Common mistakes

- Writing a left-recursive grammar rule (`expr := expr "+" term`) in a recursive-descent parser: it recurses forever. Use a loop.
- Encoding precedence with `if` checks scattered through one big function instead of one grammar level per precedence level.
- Getting associativity wrong: building `a - b - c` as `a - (b - c)` by recursing on the right. Subtraction and division must fold to the left.
- Lexing the longer operator second: `=` before `==`, `<` before `<=`. Try longer matches first.
- Treating keywords as separate rules in the regex so that `whilex` or `iffy` lex wrongly. Lex a name, *then* check whether it is a keyword.
- Dropping the position of a token and then being unable to say where an error is. Keep line and column from the very first stage.
- Counting columns from 0 in some places and from 1 in others, or ignoring tabs when drawing the caret.
- Letting an unknown character vanish silently (a lexer with no catch-all error rule), so `x = 3 $ 4;` becomes a puzzling parse error later.
- Doing semantic checks inside the parser, so grammar and meaning are tangled. Keep the stages separate.
- Using tree equality tests but forgetting that **mutable** nodes can be changed behind your back; frozen dataclasses prevent that.
- Assuming integer division and modulo behave the same in every language: C truncates toward zero, Python rounds toward negative infinity. A compiler must pin one rule down.

## 14. Two real-world examples

**Example 1: A formatter that kept breaking code.** A team wrote a script that reformatted configuration snippets using regular expressions and string replacement. It worked until someone wrote a nested expression with a bracket inside a quoted string, and the script moved a bracket and changed the meaning. They rebuilt it the way this lesson describes: tokenise, parse into a tree, print the tree. Because the printer only *prints* trees, it could not invent or lose brackets, and a round-trip check (`parse(format(x)) == parse(x)`) in the test suite caught every later regression. Text tools see characters; tree tools see structure.

**Example 2: The typo that cost an evening.** A small scripting language used by an operations team created a variable the first time it was assigned. A script contained `retries = retries + 1` in one branch and `retires = 0` in another; the misspelt name silently created a new variable, and the retry limit never triggered. Adding a definite-assignment pass of the kind in section 9 turned this into an immediate "`retries` might not be assigned on every path" at the point of the typo. The pass was thirty lines on top of the existing parser, ran in milliseconds, and replaced a debugging session that happened in production.

## 15. Practice

1. Add a `for i in range(a, b) { ... }` statement by **desugaring** it in the parser into an assignment and a `while` (no new AST node). Run it to sum `1..5`.
2. Add `break;` (new AST node, parser and interpreter support). Use it to find the first `i` with `i * i > 50`.
3. Make the parser **report several errors** at once using panic-mode recovery at statement level.
4. Add a check for **literal zero divisors**: report `x / 0` and `x % 0` before the program runs.
5. Write a tiny **linter** that warns about variables that are assigned but never read.
6. Write a **fuzz test**: feed random token soup to `parse` and check that the *only* exception that ever escapes is `CompileError`.

<details>
<summary>Solutions</summary>

1. The parser rewrites one source statement into several AST statements (that is why `statements` returns a list). A hidden variable `i$end` (the `$` can never appear in a user's name, so it cannot clash) holds the evaluated end value, so `b` is computed once:

   ```python
   class ForParser(Parser):
       def statements(self):
           if not self.at("for"):
               return super().statements()
           tok = self.advance()
           var = self.expect("NAME", "a loop variable").text
           self.expect("in", "'in'")
           self.expect("range", "'range'")
           self.expect("(", "'('")
           start = self.expression()
           self.expect(",", "','")
           stop = self.expression()
           self.expect(")", "')'")
           body = self.block()
           end = f"{var}$end"
           step = self.mark(Assign(var, BinOp("+", Var(var), Num(1))), tok)
           return [
               self.mark(Assign(var, start), tok),
               self.mark(Assign(end, stop), tok),
               self.mark(While(BinOp("<", Var(var), Var(end)), body + (step,)), tok),
           ]

   FOR_KEYWORDS = KEYWORDS | {"for", "in", "range"}
   loop_src = "total = 0; for i in range(1, 6) { total = total + i; } print total;"
   program, _ = parse_program(loop_src, ForParser, FOR_KEYWORDS)
   print(Interpreter().run(program))
   # [15]
   ```

   The interpreter did not change at all: desugaring is cheap because every later stage already understands `while`. (A real language would also decide what happens if the body assigns to `i`.)
2. A new node, a parser case, and an interpreter that stops the nearest loop with an exception. A complete compiler would also reject `break` outside a loop in the semantic pass:

   ```python
   @dataclass(frozen=True)
   class Break:
       pass

   class BreakParser(Parser):
       def statements(self):
           if self.at("break"):
               tok = self.advance()
               self.expect(";", "';' after 'break'")
               return [self.mark(Break(), tok)]
           return super().statements()

   class BreakSignal(Exception):
       pass

   class BreakInterpreter(Interpreter):
       def exec_stmt(self, stmt):
           match stmt:
               case Break():
                   raise BreakSignal
               case While(cond, body):
                   while self.evaluate(cond) != 0:
                       self.tick()
                       try:
                           self.exec_block(body)
                       except BreakSignal:
                           break
               case _:
                   super().exec_stmt(stmt)

   break_src = "i = 0; while 1 { if i * i > 50 { break; } i = i + 1; } print i;"
   program, _ = parse_program(break_src, BreakParser, KEYWORDS | {"break"})
   print(BreakInterpreter().run(program))
   # [8]
   ```

   `8 * 8 = 64` is the first square above 50 (7 gives 49).
3. Wrap each top-level statement in `try`, record the error, then skip tokens up to and including the next `;`. Because the loop always consumes at least one token or reaches the end, it cannot spin forever:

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

   Two real errors are reported, and the two good statements (`y = 2;` and `print y;`) are still in the tree. Errors *inside* a block still abort the whole block here; recovering within blocks needs the same trick at block level (stop at `}`).
4. Walk the tree for a division whose right operand is the literal `0`. Using the position side table keeps messages precise:

   ```python
   def check_zero_divisors(program, positions, source):
       errors = []
       for node in walk(program):
           match node:
               case BinOp(("/" | "%") as op, _, Num(0)):
                   line, col = positions[id(node)]
                   what = "division" if op == "/" else "modulo"
                   errors.append(CompileError(f"{what} by the literal 0", line, col, source))
       return errors

   zero_src = "x = 5;\ny = x % 0;\nprint x / (3 - 3) + x / 0;"
   program, positions = parse_program(zero_src)
   for err in check_zero_divisors(program, positions, zero_src):
       print(err)
   # line 2, column 7: modulo by the literal 0
   #     y = x % 0;
   #           ^
   # line 3, column 23: division by the literal 0
   #     print x / (3 - 3) + x / 0;
   #                           ^
   ```

   The check does not flag `x / (3 - 3)`: noticing that needs **constant folding**, which is exactly what the next lesson's optimiser does. Static checks get stronger as the compiler learns more about values.
5. Collect the names that are assigned, the names that are read, and report the difference:

   ```python
   def unused_variables(program, positions, source):
       read = {n.name for n in walk(program) if isinstance(n, Var)}
       return [CompileError(f"{n.name!r} is assigned but never read", *positions[id(n)], source)
               for n in walk(program) if isinstance(n, Assign) and n.name not in read]

   lint_src = "a = 1;\nb = 2;\nc = a + 1;\nprint c;"
   program, positions = parse_program(lint_src)
   for warning in unused_variables(program, positions, lint_src):
       print(warning.message, "at line", warning.line)
   # 'b' is assigned but never read at line 2
   ```

   This is a *linter* in five lines: no types and no running, only a walk over the tree.
6. Join random tokens with spaces (so the lexer is exercised too) and check that nothing but `CompileError` escapes:

   ```python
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

   A parser that crashes with `IndexError` or `AttributeError` on bad input is a bug, since users produce bad input all the time. Fuzzing with random input is a cheap way to find those crashes, and it is how many real parsers are hardened.

</details>

## 16. Check yourself

1. What does a lexer produce, and why is a regular expression enough to write one?
2. What is an abstract syntax tree, and what does "abstract" leave out?
3. Why does a recursive-descent parser need a loop instead of a left-recursive rule, and what does the loop do for associativity?
4. How does the grammar of this lesson make `*` bind tighter than `+` without any explicit precedence table?
5. Why must a lexer try `==` before `=`, and why should it have a catch-all rule for unknown characters?
6. Why is a tree-walking interpreter useful as the reference semantics for later compiler stages?
7. What is definite assignment, and why does a variable assigned in only one branch of an `if` not count?
8. What does the round-trip property `parse(format(parse(src))) == parse(src)` test, and where do you need brackets in the formatter?

<details>
<summary>Answers</summary>

1. A list of tokens: each has a kind, the matched text and a position. Token shapes (digits, names, a fixed set of symbols) form regular languages, which need only finite memory, so a regex or finite automaton recognises them; nesting is what a lexer does not need to handle.
2. A tree that records the structure of the program (what is an operand of what) and leaves out surface detail such as spaces, comments, brackets and semicolons. Nesting in the tree replaces brackets.
3. A rule such as `additive := additive "+" term` calls itself before consuming any token, so it recurses forever. The loop reads one `term` and then keeps folding further `+ term` or `- term` parts onto the *left* of the tree, which makes `10 - 3 - 2` mean `(10 - 3) - 2`.
4. `additive` is built from `term`s, and `term` is built from `unary` parts, so a multiplication is always completed (deeper in the tree) before the addition around it can use it. Precedence is the depth order of the grammar rules.
5. If `=` were tried first, `==` would be lexed as two `=` tokens. A catch-all rule turns unknown characters into an error with a line and column, instead of letting them disappear or cause a confusing failure later.
6. It is short enough to be obviously correct and defines exactly what each construct means. An optimiser or code generator can then be tested by checking that its output matches this interpreter on many programs.
7. A variable is definitely assigned at a point if every possible path to that point assigned it. After an `if` without an `else`, the path that skips the branch never assigned it, so the name is only safe when *both* branches assign it (the intersection of the two sets). Analysing every path at once, without running anything, is what makes the check static.
8. It tests that printing and parsing are consistent inverses on the tree, which catches mistakes in precedence, associativity and bracket placement. The formatter needs brackets where a child binds looser than its slot, and around the right operand of a left-associative operator at the same level (`a - (b - c)`), as well as around a comparison nested inside another comparison.

</details>

[Back to Languages and Compilers](../README.md)
