# A Tree-Walking Interpreter

**Prerequisites:** [Parsing into a syntax tree](../lexing-and-parsing/02-recursive-descent-parsing.md), [Build a tiny interpreter](../../08-modern-python/internals/02-build-a-tiny-interpreter.md) (the same idea in a smaller form). Next: [Symbol tables and static checks](02-symbol-tables-and-static-checks.md).

## 1. In plain words

An **interpreter** skips machine code: it walks the syntax tree and does what each node says, like a cook following a recipe line by line instead of first translating it. It is also the clearest possible definition of what every program **means**, so later stages (an optimiser, a code generator) can be tested by checking that they produce the *same output*.

## 2. The front end (lexer, tree and parser)

This is the MiniLang front end from [lexing and parsing](../lexing-and-parsing/README.md), repeated so this page runs on its own. MiniLang has integers, variables, `print`, `while` and `if`/`else`. `-x` is parsed as `0 - x`; a comparison gives 0 or 1.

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
```

## 3. The interpreter

One `match` case per node type. MiniLang numbers are Python integers, and `/` and `%` use `//` and `%`, which round toward negative infinity (`-7 // 2` is `-4`). The **environment** (`env`) is a dictionary from names to current values.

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

All five answers are the textbook ones (Collatz starting at 27 takes 111 steps). The `while x` loop shows why `tick` exists. `print ghost;` is only caught when that line *runs*; in a rarely executed branch the bug would stay hidden. Catching it before running is the job of the next lesson.

## 4. Experiments: order of evaluation and tracing

Subclass and override one method to observe the interpreter. This tracer records each assignment as it happens:

```python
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
print(tracer.log)
# [('n', 3), ('f', 1), ('f', 3), ('n', 2), ('f', 6), ('n', 1)]
```

Both operands of a `BinOp` are evaluated, left first, before the operator is applied. So a condition such as `0 * (1 / 0)` still traps: the interpreter does not "notice" that the result would be 0.

```python
for src in ("print 0 * (1 / 0);", "if 0 { print 1 / 0; } print 7;"):
    try:
        print(run(src))
    except RunError as err:
        print("runtime error:", err)
# runtime error: 1 / 0: division by zero
# [7]
```

A branch that is never taken is never executed, so its bug stays invisible.

## 5. The same program as closures

Walking the tree re-inspects each node every time it runs. A simple speed-up is to walk the tree **once** and turn each node into a Python function; running then calls functions with no more matching. This is sometimes called *closure compilation*.

```python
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
print([fn({"a": a}) for a in range(4)])
# [-1, 2, 7, 14]
print(Interpreter().evaluate(Num(5)), compile_expr(Num(5))({}))
# 5 5
```

Both give the same answers as the tree walker. How much faster it is depends on the program and the Python version, so measure before claiming.

## 6. What changes in real systems

- CPython compiles source to **bytecode** and interprets that: a flat instruction list is cheaper to dispatch than a tree.
- **Variables** are usually resolved to array slots before running, instead of looking names up in a dictionary.
- **JIT compilers** interpret first, then compile hot code to machine code.
- **Runtime errors** carry a traceback with source positions, kept from the parser.
- Embedded interpreters (templates, rules engines) need **limits**: steps, memory and recursion depth.

## 7. Common mistakes

- Forgetting to guard against infinite loops when running untrusted input.
- Letting the host language's semantics leak: C truncates division toward zero, Python rounds down. Pin one rule and document it.
- Letting a Python `ZeroDivisionError` or `KeyError` escape instead of your own error type.
- Evaluating both branches of an `if`, or evaluating the condition only once in a `while`.
- Using Python's `eval` to "interpret" input: it runs arbitrary code.

## 8. Two real-world examples

**Example 1: A rules engine that hung.** A service let users write small rules that were interpreted on each request. One rule contained a loop that never ended and tied up a worker. A step limit, like `tick`, turned the hang into a clear error.

**Example 2: The interpreter as an oracle.** A team optimising their language's compiler kept the slow tree walker around. Every optimised build was compared with it on many programs, and a difference meant a bug in the optimiser, because the walker was short enough to trust.

## 9. Practice

1. Add a `for i in range(a, b) { ... }` statement by **desugaring** it in the parser into an assignment and a `while` (no new AST node). Run it to sum `1..5`.
2. Add `break;` (new AST node, parser and interpreter support). Use it to find the first `i` with `i * i > 50`.
3. Count how many times each operator is evaluated while running the gcd program.
4. Make `&&`-style short-circuiting visible: write `evaluate_and(a_src, b_src)` that evaluates `b` only when `a` is non-zero, and show that a trap in `b` is skipped.
5. Make the interpreter report how many loop iterations were executed.
6. Write a `repl_line(interpreter, source)` that runs one line while keeping variables from earlier lines.

<details>
<summary>Solutions</summary>

1. The parser rewrites one source statement into several AST statements (that is why `statements` returns a list). A hidden variable `i$end` (the `$` can never appear in a user's name) holds the end value, so `b` is computed once:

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

   The interpreter did not change: desugaring is cheap because every later stage already understands `while`.

2. A new node, a parser case, and an interpreter that stops the nearest loop with an exception. A complete compiler would also reject `break` outside a loop:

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

3. ```python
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

4. ```python
   def evaluate_and(a_src, b_src):
       it = Interpreter()
       a = it.evaluate(parse(f"x = {a_src};").body[0].value)
       return 0 if a == 0 else int(it.evaluate(parse(f"x = {b_src};").body[0].value) != 0)

   print(evaluate_and("0", "1 / 0"), evaluate_and("2", "3"))
   # 0 1
   ```

5. `tick` already runs once per iteration, so `steps` is the answer.

   ```python
   it = Interpreter()
   it.run(parse(PROGRAMS["sum 1..10"]))
   print(it.steps)
   # 10
   ```

6. ```python
   def repl_line(interpreter, source):
       before = len(interpreter.output)
       interpreter.run(parse(source))
       return interpreter.output[before:]

   session = Interpreter()
   print(repl_line(session, "a = 40;"), repl_line(session, "print a + 2;"))
   # [] [42]
   ```

</details>

## 10. Check yourself

1. What is a tree-walking interpreter?
2. Why is it useful as the reference semantics for later compiler stages?
3. What is the environment?
4. Why does the interpreter have a step limit?
5. When is `print ghost;` detected by this interpreter?
6. Why is `print 0 * (1 / 0);` an error?
7. What does desugaring save the interpreter from doing?

<details>
<summary>Answers</summary>

1. A program that runs a syntax tree directly, one case per node type.
2. It is short enough to be obviously correct, so an optimiser or code generator can be checked against its output.
3. The mapping from variable names to current values.
4. To stop programs that loop forever.
5. Only when that statement actually executes.
6. Both operands are evaluated before multiplying, and the second one divides by zero.
7. Handling a new node: the rewritten tree uses constructs it already supports.

</details>

[Back to Languages and Compilers](../README.md)
