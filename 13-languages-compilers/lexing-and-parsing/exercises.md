# Lexing and Parsing: Exercises

These problems go with the [Lexing and Parsing lesson](README.md). Try each one before opening its solution.

## Problems

### Lexing

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import re
from collections import Counter
from dataclasses import dataclass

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

# line 1, column 7: unexpected character '$'
#     x = 3 $ 4;
#           ^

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

# [('NAME', 'x'), ('=', '='), ('NUM', '3'), ('+', '+'), ('NUM', '42'), (';', ';'), ('EOF', '')]
# [('NAME', 1, 1), ('<=', 1, 3), ('NUM', 1, 6), ('NAME', 2, 1), ('EOF', 2, 2)]
try:
    tokenize("x = 3 $ 4;")
except CompileError as err:
    print(err)
# line 1, column 7: unexpected character '$'
#     x = 3 $ 4;
#           ^

text = "a<=b==c"
# ['a', '<', '=', 'b', '=', '=', 'c']
# ['a', '<=', 'b', '==', 'c']
# ['whilex', 'while', 'iffy', 'if', '']
# ['NAME', 'while', 'NAME', 'if', 'EOF']
# ['12', 'abc', '']

program = "i = 1; while i <= 10 { i = i + 1; }  # count"
counts = Counter(t.kind for t in tokenize(program) if t.kind != "EOF")
# 16
# [('NAME', 4), ('NUM', 3), (';', 2), ('=', 2)]
```

</details>

1. Add `true` and `false` as keywords and show that `truest` is still a name.
2. Add string literals such as `"hi # there"` (no escapes) as a `STRING` token. Show that the `#` inside is not treated as a comment.
3. Make the lexer reject a number immediately followed by a letter (`12abc`) with a `CompileError`.
4. Write `describe(source)` that returns each token as `line:col text`.
5. Extend comments with block comments `/* ... */` that may span lines, keeping line numbers correct.
6. Write `bracket_check(tokens, source)` that reports the first unmatched bracket, using a stack over the tokens.

<details>
<summary>Solutions</summary>

1. Pass a larger keyword set; no regex change is needed.

   ```python no-run
   toks = tokenize("true truest false", KEYWORDS | {"true", "false"})
   print([t.kind for t in toks])
   # ['true', 'NAME', 'false', 'EOF']
   ```

2. Add a `STRING` group before `BAD` (and before `SKIP` would also work, since a string starts with a quote, not `#`).

   ```python no-run
   STRING_RE = re.compile(r'(?P<STRING>"[^"\n]*")|' + TOKEN_RE.pattern, re.VERBOSE)
   print([(m.lastgroup, m.group()) for m in STRING_RE.finditer('print "hi # there"; # real')
          if m.lastgroup != "SKIP"])
   # [('NAME', 'print'), ('STRING', '"hi # there"'), ('OP', ';')]
   ```

3. Add a group for the bad shape before `NUM`.

   ```python no-run
   STRICT_RE = re.compile(r"(?P<BADNUM>\d+[A-Za-z_]\w*)|" + TOKEN_RE.pattern, re.VERBOSE)

   def check_numbers(source):
       for m in STRICT_RE.finditer(source):
           if m.lastgroup == "BADNUM":
               raise CompileError(f"bad number {m.group()!r}", 1, m.start() + 1, source)

   try:
       check_numbers("x = 12abc;")
   except CompileError as err:
       print(err)
   # line 1, column 5: bad number '12abc'
   #     x = 12abc;
   #         ^
   ```

   (This short version assumes a single line; inside `tokenize` you would use the tracked line and column.)

4. ```python no-run
   def describe(source):
       return [f"{t.line}:{t.col} {t.text}" for t in tokenize(source) if t.kind != "EOF"]

   print(describe("a = 1;\n  print a;"))
   # ['1:1 a', '1:3 =', '1:5 1', '1:6 ;', '2:3 print', '2:9 a', '2:10 ;']
   ```

5. Replace each block comment by the same number of newlines, then lex as usual.

   ```python no-run
   def strip_blocks(source):
       return re.sub(r"/\*.*?\*/", lambda m: "\n" * m.group().count("\n") or " ", source, flags=re.S)

   print([(t.text, t.line) for t in tokenize(strip_blocks("a /* one\ntwo */ b"))])
   # [('a', 1), ('b', 2), ('', 2)]
   ```

   The column of text after a comment on the same line shifts; a real lexer handles the comment as a token so offsets stay exact.

6. ```python no-run
   def bracket_check(source):
       pairs, stack = {")": "(", "}": "{"}, []
       for t in tokenize(source):
           if t.kind in ("(", "{"):
               stack.append(t)
           elif t.kind in pairs:
               if not stack or stack.pop().kind != pairs[t.kind]:
                   return CompileError(f"unmatched {t.text!r}", t.line, t.col, source)
       if stack:
           t = stack[-1]
           return CompileError(f"{t.text!r} is never closed", t.line, t.col, source)

   print(bracket_check("while (x { y = 1; }"))
   # line 1, column 7: '(' is never closed
   #     while (x { y = 1; }
   #           ^
   print(bracket_check("{ (1) }"))
   # None
   ```

</details>

### Parsing

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import re
import random
from dataclasses import dataclass, fields, is_dataclass
import ast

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

# Assign(name='x', value=BinOp(op='+', left=Num(value=1), right=BinOp(op='*', left=Num(value=2), right=Num(value=3))))
# *
# BinOp(op='-', left=Num(value=10), right=Num(value=3))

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

# ('+', '1', ('*', '2', '3'))
# ('-', ('-', '10', '3'), '2')
# ('^', '2', ('^', '3', '2'))
# ('*', ('+', '1', '2'), '3')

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
# True
rng = random.Random(7)
trees = [Program((Assign("x", random_expr(rng, 4)),)) for _ in range(500)]
# True
# x = a - (b - c);

py_tree = ast.parse("x = 1 + 2 * 3")
# Module Assign BinOp
# True
```

</details>

1. Make the parser **report several errors** at once using panic-mode recovery at statement level.
2. Write a **fuzz test**: feed random token soup to `parse` and check that the only exception that escapes is `CompileError`.
3. Add `^` (right associative, stronger than `*`) to the Pratt parser's output evaluator: write `evaluate_tuple` for it and check `2 ^ 3 ^ 2`.
4. What does `parse("x = a < b < c;")` report, and why is that better than accepting it?
5. Show with `dump` how `print (1 + 2) * -3;` is shaped.
6. Write `depth(node)` returning the height of an AST and compare `1 + 2 + 3 + 4` with `1 + (2 + (3 + 4))`.

<details>
<summary>Solutions</summary>

1. Wrap each top-level statement in `try`, record the error, then skip tokens up to and including the next `;`. The loop always consumes at least one token or reaches the end.

   ```python no-run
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

2. ```python no-run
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

3. ```python no-run
   def evaluate_tuple(t):
       if isinstance(t, str):
           return int(t)
       op, a, b = t[0], evaluate_tuple(t[1]), evaluate_tuple(t[2])
       return {"+": a + b, "-": a - b, "*": a * b, "^": a ** b}[op]

   print(evaluate_tuple(pratt("2 ^ 3 ^ 2".split())))
   # 512
   ```

   Right associativity gives 2^(3^2) = 512; left would give 64.

4. ```python no-run
   try:
       parse("x = a < b < c;")
   except CompileError as err:
       print(err.message)
   # comparisons cannot be chained; use parentheses
   ```

   Silently reading it as `(a < b) < c` compares a 0 or 1 with `c`, which is almost never intended.

5. ```python no-run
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

6. ```python no-run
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

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Lexing](01-lexing-and-error-messages.md) · [Parsing](02-recursive-descent-parsing.md)
