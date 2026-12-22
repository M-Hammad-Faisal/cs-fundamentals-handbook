# Semantic Analysis and Interpreters: Exercises

These problems go with the [Semantic Analysis and Interpreters lesson](README.md). Try each one before opening its solution.

## Problems

### A Tree-Walking Interpreter

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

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
# [-4, 1, 10]
for risky in ["print 1 / (2 - 2);", "print ghost;", "x = 1; while x { }"]:
    try:
        run(risky)
    except RunError as err:
        print("runtime error:", err)
# runtime error: 1 / 0: division by zero
# runtime error: variable 'ghost' has no value yet
# runtime error: step limit exceeded (infinite loop?)

class Tracer(Interpreter):
    def __init__(self):
        super().__init__()
        self.log = []

    def exec_stmt(self, stmt):
        super().exec_stmt(stmt)
        if isinstance(stmt, Assign):
            self.log.append((stmt.name, self.env[stmt.name]))

tracer = Tracer()
tracer.run(parse("n = 3; f = 1; while n > 1 { f = f * n; n = n - 1; }"))
# [('n', 3), ('f', 1), ('f', 3), ('n', 2), ('f', 6), ('n', 1)]

for src in ("print 0 * (1 / 0);", "if 0 { print 1 / 0; } print 7;"):
    try:
        print(run(src))
    except RunError as err:
        print("runtime error:", err)
# runtime error: 1 / 0: division by zero
# [7]

def compile_expr(e):
    match e:
        case Num(value):
            return lambda env: value
        case Var(name):
            return lambda env: env[name]
        case BinOp(op, left, right):
            f, a, b = OPS[op], compile_expr(left), compile_expr(right)
            return lambda env: f(a(env), b(env))

expr = parse("x = (a + 2) * a - 1;").body[0].value
fn = compile_expr(expr)
# [-1, 2, 7, 14]
# 5 5
```

</details>

1. Add a `for i in range(a, b) { ... }` statement by **desugaring** it in the parser into an assignment and a `while` (no new AST node). Run it to sum `1..5`.
2. Add `break;` (new AST node, parser and interpreter support). Use it to find the first `i` with `i * i > 50`.
3. Count how many times each operator is evaluated while running the gcd program.
4. Make `&&`-style short-circuiting visible: write `evaluate_and(a_src, b_src)` that evaluates `b` only when `a` is non-zero, and show that a trap in `b` is skipped.
5. Make the interpreter report how many loop iterations were executed.
6. Write a `repl_line(interpreter, source)` that runs one line while keeping variables from earlier lines.

<details>
<summary>Solutions</summary>

1. The parser rewrites one source statement into several AST statements (that is why `statements` returns a list). A hidden variable `i$end` (the `$` can never appear in a user's name) holds the end value, so `b` is computed once:

   ```python no-run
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

   The interpreter did not change: desugaring is cheap because every later stage already understands `while`.

2. A new node, a parser case, and an interpreter that stops the nearest loop with an exception. A complete compiler would also reject `break` outside a loop:

   ```python no-run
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

3. ```python no-run
   from collections import Counter

   class OpCounter(Interpreter):
       def __init__(self):
           super().__init__()
           self.ops = Counter()

       def evaluate(self, expr):
           if isinstance(expr, BinOp):
               self.ops[expr.op] += 1
           return super().evaluate(expr)

   counter = OpCounter()
   counter.run(parse(PROGRAMS["gcd(48, 18)"]))
   print(sorted(counter.ops.items()))
   # [('!=', 4), ('%', 3)]
   ```

4. ```python no-run
   def evaluate_and(a_src, b_src):
       it = Interpreter()
       a = it.evaluate(parse(f"x = {a_src};").body[0].value)
       return 0 if a == 0 else int(it.evaluate(parse(f"x = {b_src};").body[0].value) != 0)

   print(evaluate_and("0", "1 / 0"), evaluate_and("2", "3"))
   # 0 1
   ```

5. `tick` already runs once per iteration, so `steps` is the answer.

   ```python no-run
   it = Interpreter()
   it.run(parse(PROGRAMS["sum 1..10"]))
   print(it.steps)
   # 10
   ```

6. ```python no-run
   def repl_line(interpreter, source):
       before = len(interpreter.output)
       interpreter.run(parse(source))
       return interpreter.output[before:]

   session = Interpreter()
   print(repl_line(session, "a = 40;"), repl_line(session, "print a + 2;"))
   # [] [42]
   ```

</details>

### Semantic Analysis

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import re
import random
import operator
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
# [0, 0, 0, 0, 0]

class Scopes:
    def __init__(self):
        self.stack, self.errors = [{}], []

    def declare(self, name, info):
        if name in self.stack[-1]:
            self.errors.append(f"{name} declared twice in one scope")
        self.stack[-1][name] = info

    def lookup(self, name):
        for table in reversed(self.stack):
            if name in table:
                return table[name]
        self.errors.append(f"{name} is not declared")

s = Scopes()
s.declare("x", "int")
s.stack.append({})                  # enter a block
s.declare("x", "str")               # shadows the outer x
# str
s.stack.pop()                       # leave the block
# int
s.declare("x", "int")
s.lookup("y")
# ['x declared twice in one scope', 'y is not declared']

def type_of(node, env):
    match node:
        case ast.Constant(value=bool()):
            return "bool"
        case ast.Constant(value=int()):
            return "int"
        case ast.Constant(value=str()):
            return "str"
        case ast.Name(id=name):
            return env[name]
        case ast.BinOp(left=left, op=ast.Add(), right=right):
            a, b = type_of(left, env), type_of(right, env)
            if a == b and a in ("int", "str"):
                return a
            raise TypeError(f"cannot add {a} and {b}")

for src in ('1 + 2', '"a" + "b"', 'n + "x"'):
    try:
        print(src, "->", type_of(ast.parse(src, mode="eval").body, {"n": "int"}))
    except TypeError as err:
        print(src, "->", err)
# 1 + 2 -> int
# "a" + "b" -> str
# n + "x" -> cannot add int and str
```

</details>

1. Add a check for **literal zero divisors**: report `x / 0` and `x % 0` before the program runs.
2. Write a tiny **linter** that warns about variables that are assigned but never read.
3. Predict, then check: what does `check` report for a variable assigned in both branches of an `if`, and for one assigned only inside a `while`?
4. Write `constant_conditions(program)` that reports `if` or `while` whose condition is a literal number.
5. Extend `type_of` to handle `<` returning `bool` for two ints.
6. Using `Scopes`, write `unused_in_scope` that lists names declared in the innermost scope but never looked up.

<details>
<summary>Solutions</summary>

1. ```python no-run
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

   `x / (3 - 3)` is not flagged: noticing that needs **constant folding**, which an optimiser does.

2. ```python no-run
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

3. ```python no-run
   for src in ("if 1 { a = 1; } else { a = 2; } print a;", "while 0 { b = 1; } print b;"):
       print([e.message for e in check(src)])
   # []
   # ["'b' might not be assigned on every path to here"]
   ```

4. ```python no-run
   def constant_conditions(program):
       return [f"{type(n).__name__} condition is always {int(n.cond.value != 0)}"
               for n in walk(program) if isinstance(n, (If, While)) and isinstance(n.cond, Num)]

   print(constant_conditions(parse("if 0 { print 1; } while 1 { print 2; }")))
   # ['If condition is always 0', 'While condition is always 1']
   ```

5. ```python no-run
   def type_of2(node, env):
       if isinstance(node, ast.Compare):
           a, b = type_of2(node.left, env), type_of2(node.comparators[0], env)
           if a == b == "int":
               return "bool"
           raise TypeError(f"cannot compare {a} and {b}")
       return type_of(node, env)

   print(type_of2(ast.parse("1 < 2", mode="eval").body, {}))
   # bool
   ```

6. ```python no-run
   class TrackingScopes(Scopes):
       def __init__(self):
           super().__init__()
           self.used = set()

       def lookup(self, name):
           self.used.add((len(self.stack) if name in self.stack[-1] else 0, name))
           return super().lookup(name)

       def unused_in_scope(self):
           return sorted(n for n in self.stack[-1] if (len(self.stack), n) not in self.used)

   t = TrackingScopes()
   t.declare("a", "int")
   t.declare("b", "int")
   t.lookup("a")
   print(t.unused_in_scope())
   # ['b']
   ```

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [A Tree-Walking Interpreter](01-tree-walking-interpreter.md) · [Semantic Analysis](02-symbol-tables-and-static-checks.md)
