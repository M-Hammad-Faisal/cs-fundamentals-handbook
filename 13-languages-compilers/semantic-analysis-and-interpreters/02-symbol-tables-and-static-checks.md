# Semantic Analysis: Symbol Tables and Static Checks

**Prerequisites:** [A tree-walking interpreter](01-tree-walking-interpreter.md), [Parsing into a syntax tree](../lexing-and-parsing/02-recursive-descent-parsing.md).

## 1. In plain words

"The colourless idea sleeps" is grammatical but meaningless. Likewise `print y;` is grammatical but meaningless if `y` never got a value. **Semantic analysis** is the stage that rejects programs that are well formed but do not make sense. It walks the tree **without running it**, keeping a **symbol table** (the names that exist and what is known about them), and reports errors with positions.

## 2. The front end

MiniLang's lexer, tree and parser, repeated so this page runs on its own.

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

## 3. Definite assignment

MiniLang has one global scope and one type, so our table only needs to answer: *is this variable certain to have a value here, on every path that reaches this point?* This is **definite assignment**, which languages such as Java and C# enforce. The rules follow the control flow:

- `name = expr;` first checks `expr`, *then* adds `name` to the assigned set.
- A `while` body may run zero times, so names assigned inside it do **not** count after the loop.
- An `if`/`else` counts a name afterwards only if **both** branches assign it (the set **intersection**). A missing `else` is an empty branch.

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

`flag` is assigned in the `then` branch only, so after the `if` it is not *definitely* assigned; `count` is never assigned at all, which deserves a plainer message. The analysis ran **without executing anything**: it covers every possible run at once, which is the point of a static check.

## 4. Scopes: a stack of tables

Real languages nest scopes: a name declared inside a block is invisible outside it, and an inner name can **shadow** an outer one. The symbol table becomes a **stack of dictionaries**: push on entering a block, pop on leaving, and look up from the innermost outwards. MiniLang has no declarations, so here is a tiny separate model that works on a list of events.

```python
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
print(s.lookup("x"))
# str
s.stack.pop()                       # leave the block
print(s.lookup("x"))
# int
s.declare("x", "int")
s.lookup("y")
print(s.errors)
# ['x declared twice in one scope', 'y is not declared']
```

## 5. A first type check

Add a second type and the same walk can check types. Each expression returns its type, and each operator states what it accepts. This checker uses Python literals to keep it short.

```python
import ast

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

Type inference, generics and subtyping extend this idea considerably.

## 6. What changes in real systems

A real compiler's semantic analysis adds **declarations** (a separate `let`, so a typo like `totl = total + 1;` is an error instead of a new variable), **function signatures**, **name resolution** across files and modules, **type inference**, exhaustiveness checks, and a precise flow analysis that handles `break`, `return` and exceptions. The shape stays the same: walk the tree, carry a table, report errors with positions.

Static analysis is **conservative**. Whether a particular path can really run is undecidable in general (see [decidability](../../01-complexity/theory-of-computation/02-turing-machines-decidability-and-np.md)), so a checker may reject a program that would in fact work.

## 7. Common mistakes

- Doing semantic checks inside the parser, so grammar and meaning are tangled.
- Using the *union* of branches for definite assignment; it must be the intersection.
- Keeping assignments made inside a `while` after the loop.
- Forgetting to pop a scope, so inner names leak out.
- Stopping at the first error instead of collecting them.

## 8. Two real-world examples

**Example 1: The typo that cost an evening.** A small scripting language created a variable on first assignment. A script contained `retries = retries + 1` in one branch and `retires = 0` in another; the misspelt name silently created a new variable and the retry limit never triggered. A definite-assignment pass reported it before the script ran.

**Example 2: The false alarm.** A build failed with "might not be assigned" for code where the author knew the branch always ran. The checker cannot know that, so the fix was to give the variable a default value before the `if`, which also made the intent clearer.

## 9. Practice

1. Add a check for **literal zero divisors**: report `x / 0` and `x % 0` before the program runs.
2. Write a tiny **linter** that warns about variables that are assigned but never read.
3. Predict, then check: what does `check` report for a variable assigned in both branches of an `if`, and for one assigned only inside a `while`?
4. Write `constant_conditions(program)` that reports `if` or `while` whose condition is a literal number.
5. Extend `type_of` to handle `<` returning `bool` for two ints.
6. Using `Scopes`, write `unused_in_scope` that lists names declared in the innermost scope but never looked up.

<details>
<summary>Solutions</summary>

1. ```python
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

2. ```python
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

3. ```python
   for src in ("if 1 { a = 1; } else { a = 2; } print a;", "while 0 { b = 1; } print b;"):
       print([e.message for e in check(src)])
   # []
   # ["'b' might not be assigned on every path to here"]
   ```

4. ```python
   def constant_conditions(program):
       return [f"{type(n).__name__} condition is always {int(n.cond.value != 0)}"
               for n in walk(program) if isinstance(n, (If, While)) and isinstance(n.cond, Num)]

   print(constant_conditions(parse("if 0 { print 1; } while 1 { print 2; }")))
   # ['If condition is always 0', 'While condition is always 1']
   ```

5. ```python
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

6. ```python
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

## 10. Check yourself

1. What does semantic analysis reject that a parser accepts?
2. What is a symbol table?
3. What is definite assignment?
4. Why does a variable assigned in only one branch of an `if` not count?
5. Why do assignments inside a `while` not count after it?
6. How is a symbol table with nested scopes usually built?
7. Why can a static checker reject a program that would run fine?

<details>
<summary>Answers</summary>

1. Well-formed but meaningless programs, such as reading a variable with no value or mixing types.
2. A record of the names that exist and what is known about them.
3. Every path to this point assigns the variable.
4. The path that skips the branch never assigned it; both branches must, so the checker takes the intersection.
5. The body may run zero times.
6. As a stack of tables, searched from the innermost outwards.
7. It reasons about all paths without knowing which ones can happen, so it is conservative.

</details>

[Back to Languages and Compilers](../README.md)
