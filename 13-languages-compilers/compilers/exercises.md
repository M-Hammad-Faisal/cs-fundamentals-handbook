# Compilers: Exercises

These problems go with the [Compilers lesson](README.md). Try each one before opening its solution.

## Problems

### From Source Code to a Syntax Tree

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

def random_expr(rng, depth):
    if depth == 0 or rng.random() < 0.3:
        return Num(rng.randint(0, 9)) if rng.random() < 0.5 else Var(rng.choice("abc"))
    return BinOp(rng.choice(list(PREC)), random_expr(rng, depth - 1), random_expr(rng, depth - 1))

def round_trips(program):
    return parse(format_program(program)) == program

sources = list(PROGRAMS.values()) + [faulty, "# only a comment\n", "if 1 { } else { }", "x = ((1));"]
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

### Intermediate Code, Optimisation and Register Allocation

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import pprint
import re
import random
from collections import Counter
from dataclasses import dataclass
from typing import NamedTuple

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

TOKEN = re.compile(r"\s*(?:(?P<num>\d+)|(?P<name>[A-Za-z_]\w*)|(?P<op>==|!=|<=|>=|[-+*/%<>(){};=])|(?P<comment>#[^\n]*))")

def lex(src):
    tokens, pos, src = [], 0, src.rstrip()
    while pos < len(src):
        m = TOKEN.match(src, pos)
        if not m:
            raise SyntaxError(f"bad character {src[pos:].lstrip()[:1]!r}")
        pos = m.end()
        if m.lastgroup != "comment":
            tokens.append((m.lastgroup, m.group(m.lastgroup)))
    return tokens

LEVELS = (("==", "!=", "<", ">", "<=", ">="), ("+", "-"), ("*", "/", "%"))

class Parser:
    def __init__(self, tokens):
        self.toks, self.i = tokens, 0

    def peek(self):
        return self.toks[self.i][1] if self.i < len(self.toks) else None

    def take(self, expected=None):
        if self.i >= len(self.toks):
            raise SyntaxError("unexpected end of input")
        kind, text = self.toks[self.i]
        if expected is not None and text != expected:
            raise SyntaxError(f"expected {expected!r}, found {text!r}")
        self.i += 1
        return kind, text

    def program(self):
        body = []
        while self.peek() is not None:
            body.append(self.statement())
        return Program(tuple(body))

    def block(self):
        self.take("{")
        body = []
        while self.peek() != "}":
            body.append(self.statement())
        self.take("}")
        return tuple(body)

    def statement(self):
        word = self.peek()
        if word == "print":
            self.take()
            value = self.expr()
            self.take(";")
            return Print(value)
        if word == "while":
            self.take()
            cond = self.expr()
            return While(cond, self.block())
        if word == "if":
            self.take()
            cond = self.expr()
            then, orelse = self.block(), ()
            if self.peek() == "else":
                self.take()
                orelse = self.block()
            return If(cond, then, orelse)
        kind, name = self.take()
        if kind != "name":
            raise SyntaxError(f"unexpected {name!r}")
        self.take("=")
        value = self.expr()
        self.take(";")
        return Assign(name, value)

    def expr(self, level=0):
        if level == len(LEVELS):
            return self.unary()
        left = self.expr(level + 1)
        while self.peek() in LEVELS[level]:
            op = self.take()[1]
            left = BinOp(op, left, self.expr(level + 1))
        return left

    def unary(self):
        if self.peek() == "-":
            self.take()
            return BinOp("-", Num(0), self.unary())
        kind, text = self.take()
        if kind == "num":
            return Num(int(text))
        if kind == "name":
            return Var(text)
        if text == "(":
            inner = self.expr()
            self.take(")")
            return inner
        raise SyntaxError(f"unexpected {text!r}")

def parse(src):
    return Parser(lex(src)).program()

# Program(body=(Assign(name='x',
#                      value=BinOp(op='+',
#                                  left=Num(value=1),
#                                  right=BinOp(op='*',
#                                              left=BinOp(op='-',
#                                                         left=Num(value=0),
#                                                         right=Var(name='y')),
#                                              right=Num(value=2)))),))

class Run(NamedTuple):
    out: list
    error: object = None          # None, or "ZeroDivisionError"
    steps: int = 0

OPS = {
    "+": lambda a, b: a + b, "-": lambda a, b: a - b, "*": lambda a, b: a * b,
    "/": lambda a, b: a // b, "%": lambda a, b: a % b,
    "==": lambda a, b: int(a == b), "!=": lambda a, b: int(a != b),
    "<": lambda a, b: int(a < b), ">": lambda a, b: int(a > b),
    "<=": lambda a, b: int(a <= b), ">=": lambda a, b: int(a >= b),
}
BINOPS = set(OPS)

def eval_expr(e, env):
    match e:
        case Num(value):
            return value
        case Var(name):
            if name not in env:
                raise NameError(f"{name} used before assignment")
            return env[name]
        case BinOp(op, left, right):
            return OPS[op](eval_expr(left, env), eval_expr(right, env))

def run_ast(prog):
    env, out = {}, []
    def block(stmts):
        for s in stmts:
            match s:
                case Assign(name, value):
                    env[name] = eval_expr(value, env)
                case Print(value):
                    out.append(eval_expr(value, env))
                case While(cond, body):
                    while eval_expr(cond, env) != 0:
                        block(body)
                case If(cond, then, orelse):
                    block(then if eval_expr(cond, env) != 0 else orelse)
    try:
        block(prog.body)
    except ZeroDivisionError:
        return Run(out, "ZeroDivisionError")
    return Run(out)

PROGRAMS = {
    "sum of squares": """
        # 1*1 + 2*2 + ... + 5*5
        i = 1;
        total = 0;
        while i <= 5 {
            total = total + i * i;
            i = i + 1;
        }
        print total;
    """,
    "collatz": """
        n = 27; steps = 0;
        while n != 1 {
            if n % 2 == 0 { n = n / 2; } else { n = 3 * n + 1; }
            steps = steps + 1;
        }
        print steps;
    """,
    "gcd": """
        a = 1071; b = 462;
        while b != 0 { t = a % b; a = b; b = t; }
        print a;
    """,
    "nested if": """
        score = 0;
        while score <= 100 {
            if score >= 90 { print 4; } else { if score >= 50 { print 2; } else { print 0; } }
            score = score + 25;
        }
    """,
    "waste in a loop": """
        n = 10; i = 0; acc = 0;
        while i < n {
            k = 2 * 3;
            m = n * 4;
            acc = acc + i * 2 + i * 2 + k + m * 0;
            i = i + 1;
        }
        print acc;
    """,
}
PARSED = {name: parse(src) for name, src in PROGRAMS.items()}
for name, prog in PARSED.items():
    print(f"{name:16}", run_ast(prog).out)
# sum of squares   [55]
# collatz          [111]
# gcd              [21]
# nested if        [0, 0, 2, 2, 4]
# waste in a loop  [240]

class Ins(NamedTuple):
    op: str              # "mov", an operator, "print", "label", "jmp" or "jz"
    dst: object = None   # destination name, or the label for label/jmp/jz
    a: object = None     # first operand: an int or a name
    b: object = None     # second operand

def is_temp(x):
    return isinstance(x, str) and re.fullmatch(r"t\d+", x) is not None

def fmt(ins):
    match ins.op:
        case "label": return f"{ins.dst}:"
        case "jmp":   return f"    jmp {ins.dst}"
        case "jz":    return f"    jz {ins.a}, {ins.dst}"
        case "print": return f"    print {ins.a}"
        case "mov":   return f"    {ins.dst} = {ins.a}"
        case _:       return f"    {ins.dst} = {ins.a} {ins.op} {ins.b}"

def show(code):
    print("\n".join(fmt(ins) for ins in code))

def size(code):
    return sum(1 for ins in code if ins.op != "label")      # labels are names, not instructions

class Lowerer:
    def __init__(self):
        self.code, self.ntemp, self.nlabel = [], 0, 0

    def temp(self):
        self.ntemp += 1
        return f"t{self.ntemp}"

    def label(self):
        self.nlabel += 1
        return f"L{self.nlabel}"

    def emit(self, *fields):
        self.code.append(Ins(*fields))

    def name(self, n):
        if is_temp(n):
            raise ValueError(f"{n} looks like a compiler temporary; pick another name")
        return n

    def expr(self, e):
        """Emit code for e and return the operand (an int, a variable or a temporary) holding its value."""
        match e:
            case Num(value):
                return value
            case Var(name):
                return self.name(name)
            case BinOp(op, left, right):
                a = self.expr(left)
                b = self.expr(right)
                t = self.temp()
                self.emit(op, t, a, b)
                return t

    def stmt(self, s):
        match s:
            case Assign(name, value):
                self.emit("mov", self.name(name), self.expr(value))
            case Print(value):
                self.emit("print", None, self.expr(value))
            case While(cond, body):
                top, end = self.label(), self.label()
                self.emit("label", top)
                self.emit("jz", end, self.expr(cond))
                for inner in body:
                    self.stmt(inner)
                self.emit("jmp", top)
                self.emit("label", end)
            case If(cond, then, orelse):
                other, end = self.label(), self.label()
                self.emit("jz", other if orelse else end, self.expr(cond))
                for inner in then:
                    self.stmt(inner)
                if orelse:
                    self.emit("jmp", end)
                    self.emit("label", other)
                    for inner in orelse:
                        self.stmt(inner)
                self.emit("label", end)

def lower(prog):
    low = Lowerer()
    for s in prog.body:
        low.stmt(s)
    return low.code

show(lower(parse("x = 2 * (y + 3);")))
#     t1 = y + 3
#     t2 = 2 * t1
#     x = t2

show(lower(PARSED["sum of squares"]))
#     i = 1
#     total = 0
# L1:
#     t1 = i <= 5
#     jz t1, L2
#     t2 = i * i
#     t3 = total + t2
#     total = t3
#     t4 = i + 1
#     i = t4
#     jmp L1
# L2:
#     print total

def run_tac(code, max_steps=1_000_000):
    labels = {ins.dst: pc for pc, ins in enumerate(code) if ins.op == "label"}
    env, out, pc, steps, error = {}, [], 0, 0, None

    def val(x):
        if isinstance(x, int):
            return x
        if x not in env:
            raise NameError(f"{x} used before assignment")
        return env[x]

    try:
        while pc < len(code):
            ins = code[pc]
            pc += 1
            if ins.op == "label":
                continue
            steps += 1
            if steps > max_steps:
                raise RuntimeError("step limit exceeded")
            if ins.op == "jmp":
                pc = labels[ins.dst]
            elif ins.op == "jz":
                if val(ins.a) == 0:
                    pc = labels[ins.dst]
            elif ins.op == "print":
                out.append(val(ins.a))
            elif ins.op == "mov":
                env[ins.dst] = val(ins.a)
            else:
                env[ins.dst] = OPS[ins.op](val(ins.a), val(ins.b))
    except ZeroDivisionError:
        error = "ZeroDivisionError"
    return Run(out, error, steps)

def observable(run):
    return (run.out, run.error)       # what a user can see; the step count is not part of the meaning

for name, prog in PARSED.items():
    ast_run, tac_run = run_ast(prog), run_tac(lower(prog))
    print(f"{name:16}{ast_run.out}  same={observable(ast_run) == observable(tac_run)}  tac steps={tac_run.steps}")
# sum of squares  [55]  same=True  tac steps=45
# collatz         [111]  same=True  tac steps=1226
# gcd             [21]  same=True  tac steps=26
# nested if       [0, 0, 2, 2, 4]  same=True  tac steps=54
# waste in a loop [240]  same=True  tac steps=176

def unparse(node, indent=0):
    pad = "    " * indent
    match node:
        case Num(value): return str(value)
        case Var(name): return name
        case BinOp(op, left, right): return f"({unparse(left)} {op} {unparse(right)})"
        case Assign(name, value): return f"{pad}{name} = {unparse(value)};"
        case Print(value): return f"{pad}print {unparse(value)};"
        case While(cond, body):
            inner = "\n".join(unparse(s, indent + 1) for s in body)
            return f"{pad}while {unparse(cond)} {{\n{inner}\n{pad}}}"
        case If(cond, then, orelse):
            text = f"{pad}if {unparse(cond)} {{\n" + "\n".join(unparse(s, indent + 1) for s in then) + f"\n{pad}}}"
            if orelse:
                text += " else {\n" + "\n".join(unparse(s, indent + 1) for s in orelse) + f"\n{pad}}}"
            return text
        case Program(body): return "\n".join(unparse(s) for s in body)

OP_LIST = ["+", "-", "*", "/", "%", "==", "!=", "<", ">", "<=", ">="]

def random_expr(rng, depth):
    if depth == 0 or rng.random() < 0.3:
        return Num(rng.randint(0, 4)) if rng.random() < 0.5 else Var(rng.choice("xyz"))
    op = rng.choices(OP_LIST, weights=[4, 3, 4, 1, 1, 1, 1, 1, 1, 1, 1])[0]
    return BinOp(op, random_expr(rng, depth - 1), random_expr(rng, depth - 1))

def random_stmts(rng, count, depth, in_loop=False):
    stmts = []
    for _ in range(count):
        kind = rng.choice(["assign", "assign", "print", "if", "while"] if depth else ["assign", "print"])
        if kind == "while" and in_loop:
            kind = "assign"
        if kind == "assign":
            stmts.append(Assign(rng.choice("xyz"), random_expr(rng, 3)))
        elif kind == "print":
            stmts.append(Print(random_expr(rng, 3)))
        elif kind == "if":
            then = random_stmts(rng, 2, depth - 1, in_loop)
            orelse = random_stmts(rng, rng.randint(0, 2), depth - 1, in_loop)
            stmts.append(If(random_expr(rng, 2), then, orelse))
        else:                                              # a loop that runs 1 to 3 times
            body = random_stmts(rng, 2, depth - 1, True) + (Assign("i", BinOp("+", Var("i"), Num(1))),)
            stmts.append(Assign("i", Num(0)))
            stmts.append(While(BinOp("<", Var("i"), Num(rng.randint(1, 3))), body))
    return tuple(stmts)

def random_program(rng):
    start = tuple(Assign(n, Num(rng.randint(0, 4))) for n in "xyz")
    end = tuple(Print(Var(n)) for n in "xyz")
    return Program(start + random_stmts(rng, rng.randint(4, 7), 2) + end)

rng = random.Random(2024)
tests = [random_program(rng) for _ in range(300)]
# True

sample = min(tests, key=lambda p: len(unparse(p)))
# x = 3;
# y = 3;
# z = 2;
# print (2 + ((0 + x) - z));
# print 0;
# y = 1;
# x = 3;
# z = x;
# print x;
# print y;
# print z;
# Run(out=[3, 0, 3, 1, 3], error=None, steps=0)
mismatches = [p for p in tests if observable(run_ast(p)) != observable(run_tac(lower(p)))]
traps = sum(run_ast(p).error is not None for p in tests)
# 300 0 154

@dataclass
class Block:
    name: str
    code: list
    succ: list

def build_blocks(code):
    leaders = {0}
    for i, ins in enumerate(code):
        if ins.op == "label" and not (i > 0 and code[i - 1].op == "label"):
            leaders.add(i)
        if ins.op in ("jmp", "jz") and i + 1 < len(code):
            leaders.add(i + 1)
    starts = sorted(leaders)
    blocks = [Block(f"B{n}", code[s:e], []) for n, (s, e) in enumerate(zip(starts, starts[1:] + [len(code)]))]
    where = {ins.dst: b.name for b in blocks for ins in b.code if ins.op == "label"}
    for n, b in enumerate(blocks):
        last = b.code[-1]
        following = [blocks[n + 1].name] if n + 1 < len(blocks) else []
        if last.op == "jmp":
            b.succ = [where[last.dst]]
        elif last.op == "jz":
            b.succ = [where[last.dst]] + following
        else:
            b.succ = following
    return blocks

def flatten(blocks):
    return [ins for b in blocks for ins in b.code]

for b in build_blocks(lower(PARSED["sum of squares"])):
    print(f"{b.name}   next: {b.succ}")
    show(b.code)
# B0   next: ['B1']
#     i = 1
#     total = 0
# B1   next: ['B3', 'B2']
# L1:
#     t1 = i <= 5
#     jz t1, L2
# B2   next: ['B1']
#     t2 = i * i
#     t3 = total + t2
#     total = t3
#     t4 = i + 1
#     i = t4
#     jmp L1
# B3   next: []
# L2:
#     print total

COMMUTATIVE = {"+", "*", "==", "!="}

def simplify(op, a, b):
    """Return an operand (int or name) if `a op b` needs no instruction at all, else None."""
    if isinstance(a, int) and isinstance(b, int):
        if op in ("/", "%") and b == 0:
            return None                          # never fold a trap away: leave it for run time
        return OPS[op](a, b)
    if op == "+":
        if a == 0: return b
        if b == 0: return a
    if op == "-":
        if b == 0: return a
        if a == b: return 0
    if op == "*":
        if a == 1: return b
        if b == 1: return a
        if a == 0 or b == 0: return 0
    if op == "/" and b == 1: return a
    if op == "%" and b == 1: return 0
    if a == b and op in ("==", "<=", ">="): return 1
    if a == b and op in ("!=", "<", ">"): return 0
    return None

def forward(code):
    """Folding, propagation, algebra, strength reduction and CSE inside ONE basic block."""
    copies, avail, out = {}, {}, []

    def sub(x):                                   # replace a name by what it is known to equal
        return copies.get(x, x) if isinstance(x, str) else x

    def kill(name):                               # `name` is about to change: forget every fact about it
        copies.pop(name, None)
        for key in [k for k, v in copies.items() if v == name]:
            del copies[key]
        for key in [k for k, v in avail.items() if v == name or name in k[1:]]:
            del avail[key]

    def move(dst, src):
        if src == dst:
            return
        kill(dst)
        if not (is_temp(src) and not is_temp(dst)):   # do not make a variable depend on a temporary
            copies[dst] = src
        out.append(Ins("mov", dst, src))

    for ins in code:
        if ins.op == "mov":
            move(ins.dst, sub(ins.a))
        elif ins.op in BINOPS:
            op, a, b = ins.op, sub(ins.a), sub(ins.b)
            result = simplify(op, a, b)
            if result is not None:
                move(ins.dst, result)
                continue
            if op == "*" and 2 in (a, b):             # strength reduction: x * 2 -> x + x
                a = b = (b if a == 2 else a)
                op = "+"
            key = (op,) + (tuple(sorted((a, b), key=str)) if op in COMMUTATIVE else (a, b))
            if key in avail:                          # value numbering: already computed
                move(ins.dst, avail[key])
                continue
            kill(ins.dst)
            out.append(Ins(op, ins.dst, a, b))
            if ins.dst not in (a, b):
                avail[key] = ins.dst
        elif ins.op in ("print", "jz"):
            out.append(ins._replace(a=sub(ins.a)))
        else:
            out.append(ins)
    return out

blocks = build_blocks(lower(PARSED["waste in a loop"]))
body = blocks[2]
# B2 before: 15 instructions
show(body.code)
#     t2 = 2 * 3
#     k = t2
#     t3 = n * 4
#     m = t3
#     t4 = i * 2
#     t5 = acc + t4
#     t6 = i * 2
#     t7 = t5 + t6
#     t8 = t7 + k
#     t9 = m * 0
#     t10 = t8 + t9
#     acc = t10
#     t11 = i + 1
#     i = t11
#     jmp L1
after_forward = forward(body.code)
# after the forward pass: 15 instructions
show(after_forward)
#     t2 = 6
#     k = 6
#     t3 = n * 4
#     m = t3
#     t4 = i + i
#     t5 = acc + t4
#     t6 = t4
#     t7 = t5 + t4
#     t8 = t7 + 6
#     t9 = 0
#     t10 = t8
#     acc = t8
#     t11 = i + 1
#     i = t11
#     jmp L1

def tac_uses(ins):
    return [x for x in (ins.a, ins.b) if isinstance(x, str)]

def tac_def(ins):
    return ins.dst if ins.op == "mov" or ins.op in BINOPS else None

def liveness(blocks):
    live_in = {b.name: set() for b in blocks}
    live_out = {b.name: set() for b in blocks}
    changed = True
    while changed:                                    # repeat until nothing changes (a fixed point)
        changed = False
        for b in reversed(blocks):
            out = set().union(*(live_in[s] for s in b.succ))
            live = set(out)
            for ins in reversed(b.code):
                if tac_def(ins) is not None:
                    live.discard(tac_def(ins))
                live.update(tac_uses(ins))
            if out != live_out[b.name] or live != live_in[b.name]:
                live_out[b.name], live_in[b.name] = out, live
                changed = True
    return live_in, live_out

def removable(ins):
    """May we delete this instruction if its result is unused?"""
    if ins.op == "mov":
        return True
    if ins.op in ("/", "%"):
        return isinstance(ins.b, int) and ins.b != 0     # a division by a maybe-zero value can trap: keep it
    return ins.op in BINOPS

def eliminate_dead(blocks):
    _, live_out = liveness(blocks)
    for b in blocks:
        live, kept = set(live_out[b.name]), []
        for ins in reversed(b.code):
            d = tac_def(ins)
            if d is not None and d not in live and removable(ins):
                continue                                  # nobody reads it: drop it
            if d is not None:
                live.discard(d)
            live.update(tac_uses(ins))
            kept.append(ins)
        b.code = kept[::-1]

body.code = after_forward
eliminate_dead(blocks)
# after dead-code elimination: 8 instructions
show(body.code)
#     t4 = i + i
#     t5 = acc + t4
#     t7 = t5 + t4
#     t8 = t7 + 6
#     acc = t8
#     t11 = i + 1
#     i = t11
#     jmp L1

def coalesce(block, live_out):
    code, out, i = block.code, [], 0
    uses = Counter(u for ins in code for u in tac_uses(ins))
    while i < len(code):
        ins = code[i]
        nxt = code[i + 1] if i + 1 < len(code) else None
        if (ins.op in BINOPS and is_temp(ins.dst) and nxt is not None and nxt.op == "mov"
                and nxt.a == ins.dst and uses[ins.dst] == 1 and ins.dst not in live_out):
            out.append(Ins(ins.op, nxt.dst, ins.a, ins.b))
            i += 2
        else:
            out.append(ins)
            i += 1
    block.code = out

def optimise(code):
    blocks = build_blocks(code)
    for b in blocks:
        b.code = forward(b.code)
    while True:                                           # removing code can make more code dead
        before = sum(len(b.code) for b in blocks)
        eliminate_dead(blocks)
        if sum(len(b.code) for b in blocks) == before:
            break
    _, live_out = liveness(blocks)
    for b in blocks:
        coalesce(b, live_out[b.name])
    return flatten(blocks)

original = lower(PARSED["waste in a loop"])
better = optimise(original)
show(better)
#     n = 10
#     i = 0
#     acc = 0
# L1:
#     t1 = i < n
#     jz t1, L2
#     t4 = i + i
#     t5 = acc + t4
#     t7 = t5 + t4
#     acc = t7 + 6
#     i = i + 1
#     jmp L1
# L2:
#     print acc
# 21 -> 12 instructions

trap = lower(parse("x = 1 / 0; print 5;"))
show(optimise(trap))
#     t1 = 1 / 0
#     print 5
# ZeroDivisionError ZeroDivisionError

def via_opt(prog):
    return run_tac(optimise(lower(prog)))

bad = [p for p in tests if observable(run_ast(p)) != observable(via_opt(p))]
# 300 0
for name, prog in PARSED.items():
    plain, tuned = run_tac(lower(prog)), via_opt(prog)
    print(f"{name:16} same={observable(plain) == observable(tuned)}  "
          f"static {size(lower(prog)):>2} -> {size(optimise(lower(prog))):>2}   executed {plain.steps:>4} -> {tuned.steps:>4}")
# sum of squares   same=True  static 11 ->  9   executed   45 ->   35
# collatz          same=True  static 17 -> 14   executed 1226 -> 1004
# gcd              same=True  static 10 ->  9   executed   26 ->   23
# nested if        same=True  static 15 -> 14   executed   54 ->   49
# waste in a loop  same=True  static 21 -> 12   executed  176 ->   86

class Asm(NamedTuple):
    op: str
    d: object = None      # destination register
    a: object = None      # first source (register), or an immediate / variable / label
    b: object = None      # second source (register), or a label

MNEMONIC = {"+": "ADD", "-": "SUB", "*": "MUL", "/": "DIV", "%": "MOD",
            "==": "EQ", "!=": "NE", "<": "LT", ">": "GT", "<=": "LE", ">=": "GE"}
BIN_ASM = set(MNEMONIC.values())

def asm_uses(i):
    if i.op in BIN_ASM: return [i.a, i.b]
    if i.op in ("MOV", "PRINT", "JZ"): return [i.a]
    if i.op == "STORE": return [i.b]
    return []

def asm_defs(i):
    return [i.d] if i.op in BIN_ASM or i.op in ("LI", "LOAD", "MOV") else []

def map_regs(i, use, define):
    if i.op in BIN_ASM: return i._replace(d=define(i.d), a=use(i.a), b=use(i.b))
    if i.op == "MOV": return i._replace(d=define(i.d), a=use(i.a))
    if i.op in ("LI", "LOAD"): return i._replace(d=define(i.d))
    if i.op in ("PRINT", "JZ"): return i._replace(a=use(i.a))
    if i.op == "STORE": return i._replace(b=use(i.b))
    return i

def fmt_asm(i):
    match i.op:
        case "LABEL": return f"{i.a}:"
        case "JMP":   return f"    JMP   {i.a}"
        case "JZ":    return f"    JZ    {i.a}, {i.b}"
        case "LI":    return f"    LI    {i.d}, {i.a}"
        case "LOAD":  return f"    LOAD  {i.d}, [{i.a}]"
        case "STORE": return f"    STORE [{i.a}], {i.b}"
        case "MOV":   return f"    MOV   {i.d}, {i.a}"
        case "PRINT": return f"    PRINT {i.a}"
        case _:       return f"    {i.op:<5} {i.d}, {i.a}, {i.b}"

def show_asm(code):
    print("\n".join(fmt_asm(i) for i in code))

def asize(code):
    return sum(1 for i in code if i.op != "LABEL")

class Selector:
    """Instruction selection for one block, using virtual registers."""
    def __init__(self):
        self.n, self.regs, self.out = 0, {}, []

    def fresh(self):
        self.n += 1
        return f"v{self.n}"

    def vreg(self, temp):
        if temp not in self.regs:
            self.regs[temp] = self.fresh()
        return self.regs[temp]

    def operand(self, x):
        """A register holding the value of the TAC operand x."""
        if is_temp(x):
            return self.vreg(x)
        r = self.fresh()
        self.out.append(Asm("LI", r, x) if isinstance(x, int) else Asm("LOAD", r, x))
        return r

    def select(self, ins):
        if ins.op == "label":
            self.out.append(Asm("LABEL", None, ins.dst))
        elif ins.op == "jmp":
            self.out.append(Asm("JMP", None, ins.dst))
        elif ins.op == "jz":
            self.out.append(Asm("JZ", None, self.operand(ins.a), ins.dst))
        elif ins.op == "print":
            self.out.append(Asm("PRINT", None, self.operand(ins.a)))
        elif ins.op == "mov":
            if is_temp(ins.dst):
                d = self.vreg(ins.dst)
                if is_temp(ins.a):
                    self.out.append(Asm("MOV", d, self.vreg(ins.a)))
                else:
                    self.out.append(Asm("LI", d, ins.a) if isinstance(ins.a, int) else Asm("LOAD", d, ins.a))
            else:
                self.out.append(Asm("STORE", None, ins.dst, self.operand(ins.a)))
        else:
            ra, rb = self.operand(ins.a), self.operand(ins.b)
            d = self.vreg(ins.dst) if is_temp(ins.dst) else self.fresh()
            self.out.append(Asm(MNEMONIC[ins.op], d, ra, rb))
            if not is_temp(ins.dst):
                self.out.append(Asm("STORE", None, ins.dst, d))

def select_block(code):
    sel = Selector()
    for ins in code:
        sel.select(ins)
    return sel.out

show_asm(select_block(lower(parse("print (a + b) * (c + d);"))))
#     LOAD  v1, [a]
#     LOAD  v2, [b]
#     ADD   v3, v1, v2
#     LOAD  v4, [c]
#     LOAD  v5, [d]
#     ADD   v6, v4, v5
#     MUL   v7, v3, v6
#     PRINT v7

MNEMONIC_OP = {name: op for op, name in MNEMONIC.items()}

def run_asm(code, k, mem=None, max_steps=1_000_000):
    allowed = {f"r{i}" for i in range(k)}
    for ins in code:
        for r in asm_uses(ins) + asm_defs(ins):
            assert r in allowed, f"{r} is not one of the {k} registers"
    labels = {ins.a: pc for pc, ins in enumerate(code) if ins.op == "LABEL"}
    mem = dict(mem or {})
    regs, out, pc, steps, error = {}, [], 0, 0, None
    try:
        while pc < len(code):
            ins = code[pc]
            pc += 1
            if ins.op == "LABEL":
                continue
            steps += 1
            if steps > max_steps:
                raise RuntimeError("step limit exceeded")
            if ins.op == "LI":
                regs[ins.d] = ins.a
            elif ins.op == "LOAD":
                if ins.a not in mem:
                    raise NameError(f"{ins.a} used before assignment")
                regs[ins.d] = mem[ins.a]
            elif ins.op == "STORE":
                mem[ins.a] = regs[ins.b]
            elif ins.op == "MOV":
                regs[ins.d] = regs[ins.a]
            elif ins.op == "PRINT":
                out.append(regs[ins.a])
            elif ins.op == "JMP":
                pc = labels[ins.a]
            elif ins.op == "JZ":
                if regs[ins.a] == 0:
                    pc = labels[ins.b]
            else:
                regs[ins.d] = OPS[MNEMONIC_OP[ins.op]](regs[ins.a], regs[ins.b])
    except ZeroDivisionError:
        error = "ZeroDivisionError"
    return Run(out, error, steps)

def intervals(code):
    first, last = {}, {}
    for i, ins in enumerate(code):
        for r in asm_uses(ins):
            last[r] = i
        for r in asm_defs(ins):
            first.setdefault(r, i)
            last[r] = max(last.get(r, i), i)
    return {r: (first[r], last[r]) for r in first}

def interference(iv):
    graph = {r: set() for r in iv}
    for r1, (s1, e1) in iv.items():
        for r2, (s2, e2) in iv.items():
            if r1 != r2 and s1 < e2 and s2 < e1:           # the intervals overlap
                graph[r1].add(r2)
    return graph

def colour(graph, order, k):
    """Greedy colouring: give each node the lowest colour none of its neighbours has.
    Returns (colours, None) on success, or (colours so far, the node that found no free colour)."""
    colours = {}
    for v in order:
        taken = {colours[n] for n in graph[v] if n in colours}
        free = [c for c in range(k) if c not in taken]
        if not free:
            return colours, v
        colours[v] = free[0]
    return colours, None

def chart(iv, length):
    """One row per value; # means 'alive just after this instruction'."""
    for reg, (s, e) in sorted(iv.items(), key=lambda kv: kv[1]):
        print(f"{reg:>4} " + "".join("#" if s <= i < e else "." for i in range(length)))
    print("live " + "".join(str(sum(s <= i < e for s, e in iv.values())) for i in range(length)))

vcode = select_block(lower(parse("print (a + b) * (c + d) + (e + f) * (g + h);")))
# 16 instructions
iv = intervals(vcode)
chart(iv, len(vcode))
#   v1 ##..............
#   v2 .#..............
#   v3 ..####..........
#   v4 ...##...........
#   v5 ....#...........
#   v6 .....#..........
#   v7 ......########..
#   v8 .......##.......
#   v9 ........#.......
#  v10 .........####...
#  v11 ..........##....
#  v12 ...........#....
#  v13 ............#...
#  v14 .............#..
#  v15 ..............#.
# live 1212321232343210

graph = interference(iv)
peak = max(range(len(vcode)), key=lambda i: sum(s <= i < e for s, e in iv.values()))
clique = sorted(r for r, (s, e) in iv.items() if s <= peak < e)
# 11 ['v10', 'v11', 'v12', 'v7'] True
order = sorted(iv, key=lambda r: iv[r])                  # colour in order of where each value starts
for k in (4, 3):
    colours, failed = colour(graph, order, k)
    print(f"k={k}:", "colouring found" if failed is None else f"no free register for {failed}")
# k=4: colouring found
# k=3: no free register for v12

def next_vreg(code):
    return max((int(r[1:]) for ins in code for r in asm_uses(ins) + asm_defs(ins)), default=0)

def spill(code, victim, slot):
    n = next_vreg(code)
    out, created = [], set()
    for ins in code:
        reload = store = None
        if victim in asm_uses(ins):
            n += 1
            reload = f"v{n}"
            created.add(reload)
            out.append(Asm("LOAD", reload, slot))
        if victim in asm_defs(ins):
            n += 1
            store = f"v{n}"
            created.add(store)
        ins = map_regs(ins, lambda r: reload if r == victim else r, lambda r: store if r == victim else r)
        out.append(ins)
        if store:
            out.append(Asm("STORE", None, slot, store))
    return out, created

def allocate(code, k):
    """Map virtual registers to r0..r{k-1}, spilling when needed. Returns (code, number of spills)."""
    if k < 2:
        raise ValueError("a binary operation needs at least 2 registers")
    spills, protected = 0, set()
    while True:
        iv = intervals(code)
        graph = interference(iv)
        colours, failed = colour(graph, sorted(iv, key=lambda r: iv[r]), k)
        if failed is None:
            rename = lambda r: f"r{colours[r]}"
            return [map_regs(ins, rename, rename) for ins in code], spills
        choices = [r for r in graph[failed] if r in colours and r not in protected]
        if not choices:
            raise RuntimeError(f"cannot allocate with {k} registers")
        victim = max(choices, key=lambda r: iv[r][1])        # the value whose last use is furthest away
        spills += 1
        code, created = spill(code, victim, f"spill.{spills}")
        protected |= created

inputs = dict(zip("abcdefgh", range(1, 9)))
code4, n4 = allocate(vcode, 4)
code3, n3 = allocate(vcode, 3)
# 16 16 0 | 18 1
show_asm(code3)
#     LOAD  r0, [a]
#     LOAD  r1, [b]
#     ADD   r0, r0, r1
#     LOAD  r1, [c]
#     LOAD  r2, [d]
#     ADD   r1, r1, r2
#     MUL   r0, r0, r1
#     STORE [spill.1], r0
#     LOAD  r0, [e]
#     LOAD  r1, [f]
#     ADD   r0, r0, r1
#     LOAD  r1, [g]
#     LOAD  r2, [h]
#     ADD   r1, r1, r2
#     MUL   r0, r0, r1
#     LOAD  r1, [spill.1]
#     ADD   r0, r1, r0
#     PRINT r0
# [186] [186]

def compile_program(prog, k, optimised):
    code = lower(prog)
    if optimised:
        code = optimise(code)
    asm = []
    for block in build_blocks(code):
        allocated, _ = allocate(select_block(block.code), k)
        asm += allocated
    return asm

show_asm(compile_program(PARSED["waste in a loop"], 4, optimised=True))
#     LI    r0, 10
#     STORE [n], r0
#     LI    r0, 0
#     STORE [i], r0
#     LI    r0, 0
#     STORE [acc], r0
# L1:
#     LOAD  r0, [i]
#     LOAD  r1, [n]
#     LT    r0, r0, r1
#     JZ    r0, L2
#     LOAD  r0, [i]
#     LOAD  r1, [i]
#     ADD   r0, r0, r1
#     LOAD  r1, [acc]
#     ADD   r1, r1, r0
#     ADD   r0, r1, r0
#     LI    r1, 6
#     ADD   r0, r0, r1
#     STORE [acc], r0
#     LOAD  r0, [i]
#     LI    r1, 1
#     ADD   r0, r0, r1
#     STORE [i], r0
#     JMP   L1
# L2:
#     LOAD  r0, [acc]
#     PRINT r0

for name, prog in PARSED.items():
    ref = run_ast(prog)
    ok = all(observable(run_asm(compile_program(prog, k, opt), k)) == observable(ref)
             for k in (2, 3, 4, 8) for opt in (False, True))
    print(f"{name:16}{ref.out}  all 8 builds agree: {ok}")
# sum of squares  [55]  all 8 builds agree: True
# collatz         [111]  all 8 builds agree: True
# gcd             [21]  all 8 builds agree: True
# nested if       [0, 0, 2, 2, 4]  all 8 builds agree: True
# waste in a loop [240]  all 8 builds agree: True
for k in (2, 3, 4, 8):
    row = [sum(observable(run_asm(compile_program(p, k, opt), k)) != observable(run_ast(p)) for p in tests)
           for opt in (False, True)]
    print(f"k={k}: disagreements over {len(tests)} random programs  unoptimised={row[0]}  optimised={row[1]}")
# k=2: disagreements over 300 random programs  unoptimised=0  optimised=0
# k=3: disagreements over 300 random programs  unoptimised=0  optimised=0
# k=4: disagreements over 300 random programs  unoptimised=0  optimised=0
# k=8: disagreements over 300 random programs  unoptimised=0  optimised=0

# program          -O0 size opt size  -O0 run  opt run   (4 registers; run = instructions executed)
for name, prog in PARSED.items():
    plain, tuned = compile_program(prog, 4, False), compile_program(prog, 4, True)
    print(f"{name:16}{asize(plain):>9}{asize(tuned):>9}{run_asm(plain, 4).steps:>9}{run_asm(tuned, 4).steps:>9}")
# sum of squares         21       21       85       85
# collatz                32       32     2271     2271
# gcd                    19       19       49       49
# nested if              27       27      100      100
# waste in a loop        41       26      342      192
```

</details>

1. By hand, write the optimised TAC for `x = a * b + a * b; print x;` (a and b hold unknown values from earlier code), then check your answer with `lower` and `optimise`. Which optimisation shrinks it, and by how many instructions?
2. After `optimise`, the program `if 2 < 3 { print 1; } else { print 2; }` still contains a `jz 1, L1`, a conditional jump whose condition is the constant 1. Write `fold_branches(code)` that deletes a `jz` on a non-zero constant and turns a `jz` on `0` into a `jmp`, and check that the behaviour is unchanged.
3. **Mutation test.** Break the optimiser on purpose: a `simplify` that claims `x - 0` is `0`. Show that the random-program test catches it, then restore the correct function.
4. How many registers does a *balanced* sum of 4, 8 and 16 variables need? Compute it with the tools above and explain the pattern.
5. Explain why `y = a + b; a = a + 1; z = a + b;` must not reuse the first sum, and prove that the optimiser handles it by running it inside a loop (where `a` and `b` are not known constants).
6. Loop-invariant code motion by hand: in the loop of "waste in a loop", change `m * 0` to `m` so that `m = n * 4` is really used. Write a second version where `m = n * 4;` is moved above the loop, and compare the number of instructions executed after optimisation.

<details>
<summary>Solutions</summary>

1. ```python
   src = "x = a * b + a * b; print x;"
   show(lower(parse(src)))
   #     t1 = a * b
   #     t2 = a * b
   #     t3 = t1 + t2
   #     x = t3
   #     print x
   show(optimise(lower(parse(src))))
   #     t1 = a * b
   #     x = t1 + t1
   #     print x
   ```
   The two copies of `a * b` are recognised as the same value (common-subexpression elimination), so the second multiplication disappears, and the temporary holding the sum is merged into the assignment to `x`. Five instructions become three.
2. ```python
   def fold_branches(code):
       out = []
       for ins in code:
           if ins.op == "jz" and isinstance(ins.a, int):
               if ins.a == 0:
                   out.append(Ins("jmp", ins.dst))               # the condition is always false: always jump
               # a non-zero constant never jumps: drop the instruction
           else:
               out.append(ins)
       return out

   prog = parse("if 2 < 3 { print 1; } else { print 2; }")
   tuned = optimise(lower(prog))
   show(tuned)
   #     jz 1, L1
   #     print 1
   #     jmp L2
   # L1:
   #     print 2
   # L2:
   folded = fold_branches(tuned)
   show(folded)
   #     print 1
   #     jmp L2
   # L1:
   #     print 2
   # L2:
   print(run_tac(folded).out, run_tac(tuned).out == run_tac(folded).out)
   # [1] True
   ```
   After folding, `print 2` is unreachable code. Removing blocks that no path from the entry reaches (**unreachable-code elimination**, a walk over the CFG) is the natural next pass.
3. ```python
   good_simplify = simplify

   def buggy_simplify(op, a, b):
       if op == "-" and b == 0:
           return 0                                          # wrong: x - 0 is x
       return good_simplify(op, a, b)

   simplify = buggy_simplify
   try:
       caught = [p for p in tests if observable(run_ast(p)) != observable(via_opt(p))]
   finally:
       simplify = good_simplify                              # always restore
   print(len(caught) > 0, len(caught))
   # True 32
   print(len([p for p in tests if observable(run_ast(p)) != observable(via_opt(p))]))
   # 0
   ```
   The broken rule is caught by programs that happen to compute `something - 0`; no hand-written test had to anticipate it. After restoring `simplify` the count is back to 0. This is why compiler test-suites keep generating programs.
4. ```python
   def balanced(names):
       if len(names) == 1:
           return names[0]
       mid = len(names) // 2
       return f"({balanced(names[:mid])} + {balanced(names[mid:])})"

   def min_registers(vcode):
       iv = intervals(vcode)
       graph = interference(iv)
       order = sorted(iv, key=lambda r: iv[r])
       return next(k for k in range(1, 20) if colour(graph, order, k)[1] is None)

   for n in (4, 8, 16):
       names = [f"v{i}" for i in range(n)]
       source = "print " + balanced(names) + ";"
       print(n, min_registers(select_block(lower(parse(source)))))
   # 4 3
   # 8 4
   # 16 5
   ```
   Each time the number of leaves doubles, one more register is needed: while the second half is being computed, the result of the first half must be kept. So a balanced tree with 2^h leaves needs h + 1 registers. (`balanced` uses names `v0, v1, ...` as source *variables*; these are different from the allocator's virtual registers, which only appear inside `Asm` code.) A long chain `a + b + c + ...` needs only 2.
5. ```python
   src = """
       a = 1; b = 2; i = 0;
       while i < 2 {
           y = a + b;
           a = a + 1;
           z = a + b;
           print y; print z;
           i = i + 1;
       }
   """
   prog = parse(src)
   show(optimise(lower(prog)))
   #     a = 1
   #     b = 2
   #     i = 0
   # L1:
   #     t1 = i < 2
   #     jz t1, L2
   #     y = a + b
   #     a = a + 1
   #     z = a + b
   #     print y
   #     print z
   #     i = i + 1
   #     jmp L1
   # L2:
   print(run_ast(prog).out, run_tac(optimise(lower(prog))).out)
   # [3, 4, 4, 5] [3, 4, 4, 5]
   ```
   After `a = a + 1`, the name `a` means a different number, so the remembered fact "`a + b` is already in `t1`" is stale. `kill("a")` removes every available expression that mentions `a`, so `z` is computed afresh (see the second `+` in the listing). Without the kill, `z` would equal `y` and the output would be wrong.
6. ```python
   inside = """
       n = 10; i = 0; acc = 0;
       while i < n { m = n * 4; acc = acc + m + i; i = i + 1; }
       print acc;
   """
   hoisted = """
       n = 10; i = 0; acc = 0;
       m = n * 4;
       while i < n { acc = acc + m + i; i = i + 1; }
       print acc;
   """
   for label, text in (("inside", inside), ("hoisted", hoisted)):
       prog = parse(text)
       run = run_tac(optimise(lower(prog)))
       print(label, run.out, "executed:", run.steps, "static:", size(optimise(lower(prog))))
   # inside [445] executed: 76 static: 11
   # hoisted [445] executed: 67 static: 11
   ```
   Same answer, fewer instructions executed: the multiplication runs once instead of ten times. The block-local optimiser cannot do this move itself because it never looks outside one block; a loop optimiser that knows `n` is not assigned in the loop can.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [From Source Code to a Syntax Tree](01-from-source-to-ast.md) · [Intermediate Code, Optimisation and Register Allocation](02-ir-optimisation-and-code-generation.md)
