# Intermediate Code and Control-Flow Graphs

**Prerequisites:** [Parsing into a syntax tree](../lexing-and-parsing/02-recursive-descent-parsing.md), [a tree-walking interpreter](../semantic-analysis-and-interpreters/01-tree-walking-interpreter.md), [a tiny CPU and assembly](../../00-foundations/computer-architecture/02-a-tiny-cpu-assembly-and-pipelining.md). Next: [Optimising basic blocks](02-optimising-basic-blocks.md).

## 1. In plain words

A compiler is a **translator**, and translating through a neutral middle language saves work. With 6 source languages and 6 machines, direct translators would number 6 x 6 = 36; going through one **intermediate representation** (IR) needs 6 + 6 = 12 parts. The IR is also where improvements are made once for everyone.

```
source text --> tokens --> AST --> IR (three-address code) --> better IR --> machine code
   |---------- front end ---------|  |-------- middle end -------|  |-- back end --|
```

MiniLang has integers, variables, `print`, `while` and `if`/`else`. A comparison gives 1 or 0, any non-zero number is true, division and remainder use Python's `//` and `%`, and comments start with `#`.

## 2. Front end and reference interpreter

A compact version of the [lexer and parser](../lexing-and-parsing/README.md): frozen dataclasses for the tree and one loop per precedence level. Unary minus becomes `0 - x`.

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
```

```python
print(pprint.pformat(parse("x = 1 + -y * 2;"), width=100))
# Program(body=(Assign(name='x',
#                      value=BinOp(op='+',
#                                  left=Num(value=1),
#                                  right=BinOp(op='*',
#                                              left=BinOp(op='-',
#                                                         left=Num(value=0),
#                                                         right=Var(name='y')),
#                                              right=Num(value=2)))),))
```

Before compiling anything we need a **ground truth**: a tree walker that follows the language rules directly. A run returns what was printed, whether it stopped with a division by zero (a **trap**) and how many steps it took.

```python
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
```

```python
for name, prog in PARSED.items():
    print(f"{name:16}", run_ast(prog).out)
# sum of squares   [55]
# collatz          [111]
# gcd              [21]
# nested if        [0, 0, 2, 2, 4]
# waste in a loop  [240]
```

## 3. Lowering the tree to three-address code

A CPU does *one small operation at a time*. **Three-address code** (TAC) is a flat list of instructions, each with at most one operation and at most three names (a destination and two sources). Instead of "stir the sauce made of the roux and the stock" you write: make the roux (bowl A), heat the stock (bowl B), stir A into B (bowl C). The bowls are **temporaries** `t1`, `t2`, ...

| Instruction | Meaning |
|-------------|---------|
| `t1 = a + b` | one binary operation (`+ - * / %` and the six comparisons) |
| `x = a` | copy a number or a variable |
| `print a` | output a value |
| `L1:` | a label, a name for this position |
| `jmp L1` | always continue at `L1` |
| `jz a, L1` | if `a` is 0 continue at `L1`, otherwise fall through |

A `while` becomes: top label, condition, `jz` to the exit, body, `jmp` to the top, exit label. An `if` becomes: condition, `jz` to the else part, then part, `jmp` over the else part.

```python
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
```

```python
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
```

`L1` is the loop test, `jz t1, L2` leaves when `i <= 5` is false, and `jmp L1` goes round again. This is the **unoptimised** form (roughly what `-O0` produces): correct but wasteful, for example `t4 = i + 1` followed by `i = t4`.

## 4. Running the IR, and testing by comparison

An IR needs an interpreter, both to define its meaning and to test it.

```python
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
```

```python
for name, prog in PARSED.items():
    ast_run, tac_run = run_ast(prog), run_tac(lower(prog))
    print(f"{name:16}{ast_run.out}  same={observable(ast_run) == observable(tac_run)}  tac steps={tac_run.steps}")
# sum of squares  [55]  same=True  tac steps=45
# collatz         [111]  same=True  tac steps=1226
# gcd             [21]  same=True  tac steps=26
# nested if       [0, 0, 2, 2, 4]  same=True  tac steps=54
# waste in a loop [240]  same=True  tac steps=176
```

Five programs are not many, so generate hundreds. This is **differential testing**: run the same input through two implementations that *must* agree. The generator builds random programs with plenty of `/` and `%` so that some trap; `unparse` turns a tree back into source, a free test of the parser.

```python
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
```

```python
print(all(parse(unparse(p)) == p for p in tests))
# True

sample = min(tests, key=lambda p: len(unparse(p)))
print(unparse(sample))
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
print(run_ast(sample))
# Run(out=[3, 0, 3, 1, 3], error=None, steps=0)
mismatches = [p for p in tests if observable(run_ast(p)) != observable(run_tac(lower(p)))]
traps = sum(run_ast(p).error is not None for p in tests)
print(len(tests), len(mismatches), traps)
# 300 0 154
```

No disagreements, and about half the programs trap at some point. We compared both the output and whether the program trapped, so a lowering that lost a division or reordered output would be caught. The unoptimised program is a **test oracle** that we re-use after every transformation.

## 5. Basic blocks and the control-flow graph

Jumps make reasoning hard: a value certain at one line may differ when you arrive from elsewhere. So cut the code into **basic blocks**: maximal runs with **one way in (the top) and one way out (the bottom)**. A block starts at the first instruction, at every label, and right after a jump. The blocks are the nodes of the **control-flow graph** (CFG), with an edge to each block that can run next.

```python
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
```

```python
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
```

`B1` ends in a `jz` with two successors, the body and the exit. `B2` ends with `jmp L1`, an edge back to `B1`: **a loop is a cycle in the CFG**.

## 6. Experiment: reachability and loop detection

With the CFG as a graph, ordinary graph search answers useful questions. Which blocks can be reached from the entry, and which edges go backwards (marking loops in code laid out like ours)?

```python
def reachable(blocks):
    by_name = {b.name: b for b in blocks}
    seen, todo = set(), [blocks[0].name]
    while todo:
        name = todo.pop()
        if name not in seen:
            seen.add(name)
            todo.extend(by_name[name].succ)
    return seen

def back_edges(blocks):
    position = {b.name: i for i, b in enumerate(blocks)}
    return [(b.name, s) for b in blocks for s in b.succ if position[s] <= position[b.name]]

for name, prog in PARSED.items():
    blocks = build_blocks(lower(prog))
    print(f"{name:16} blocks={len(blocks):2} reachable={len(reachable(blocks)):2} back edges={back_edges(blocks)}")
# sum of squares   blocks= 4 reachable= 4 back edges=[('B2', 'B1')]
# collatz          blocks= 7 reachable= 7 back edges=[('B5', 'B1')]
# gcd              blocks= 4 reachable= 4 back edges=[('B2', 'B1')]
# nested if        blocks= 9 reachable= 9 back edges=[('B7', 'B1')]
# waste in a loop  blocks= 4 reachable= 4 back edges=[('B2', 'B1')]
```

Every block of these programs is reachable, and each loop shows up as one back edge. A block that is not reachable is **unreachable code** and can be deleted.

## 7. What changes in real systems

- **LLVM** uses a typed, three-address IR in SSA form; several languages lower into it. **GCC** lowers through several internal forms. Java and C# compile to bytecode first; CPython's bytecode (see the `dis` module) is a stack-based IR, and WebAssembly is designed as a portable low-level IR.
- **The same ideas outside compilers.** A database parses a query, builds a logical plan, rewrites it and lowers it to an execution plan.
- Real IRs carry **types** and source positions, so that errors and debuggers can point at the original code.

## 8. Common mistakes

- Using names for temporaries that a user can also write (our lowerer rejects `t1`).
- Forgetting that a label and the instruction after a jump start new blocks.
- Losing the order of evaluation or of side effects while flattening.
- Treating the step count as part of the program's meaning.
- Testing the lowering only on programs that do not trap.

## 9. Two real-world examples

**Example 1: Two languages, one back end.** A small team added a second configuration language to their tool. Because both front ends produced the same IR, the optimiser and code generator needed no changes.

**Example 2: The missing jump.** A hand-written lowering of `if ... else` forgot the `jmp` over the else part, so a true condition ran both branches. A comparison with the tree walker on random programs flagged it at once.

## 10. Practice

1. Lower `x = (a - b) * (a + b);` by hand, then check with `show`.
2. Lower `if a > 0 { print a; }` and explain why there is no `jmp`.
3. Add a `repeat n { ... }` construct by lowering it with a hidden counter (write the instruction list by hand using `Ins`), and run it.
4. Count the instructions of each opcode in the unoptimised "collatz" program.
5. Write `successors_count(code)` giving the number of CFG edges.
6. Write a `check_labels(code)` that reports jumps to labels that do not exist.

<details>
<summary>Solutions</summary>

1. ```python
   show(lower(parse("x = (a - b) * (a + b);")))
   #     t1 = a - b
   #     t2 = a + b
   #     t3 = t1 * t2
   #     x = t3
   ```

2. ```python
   show(lower(parse("if a > 0 { print a; }")))
   #     t1 = a > 0
   #     jz t1, L2
   #     print a
   # L2:
   ```

   With no else part, falling out of the then part already lands after the `if`.

3. ```python
   repeat = [Ins("mov", "c", 3), Ins("label", "R1"), Ins("jz", "R2", "c"),
             Ins("print", None, "c"), Ins("-", "c", "c", 1), Ins("jmp", "R1"), Ins("label", "R2")]
   show(repeat)
   #     c = 3
   # R1:
   #     jz c, R2
   #     print c
   #     c = c - 1
   #     jmp R1
   # R2:
   print(run_tac(repeat).out)
   # [3, 2, 1]
   ```

4. ```python
   print(sorted(Counter(i.op for i in lower(PARSED["collatz"])).items()))
   # [('!=', 1), ('%', 1), ('*', 1), ('+', 2), ('/', 1), ('==', 1), ('jmp', 2), ('jz', 2), ('label', 4), ('mov', 5), ('print', 1)]
   ```

5. ```python
   def successors_count(code):
       return sum(len(b.succ) for b in build_blocks(code))

   print(successors_count(lower(PARSED["sum of squares"])))
   # 4
   ```

6. ```python
   def check_labels(code):
       labels = {i.dst for i in code if i.op == "label"}
       return sorted({i.dst for i in code if i.op in ("jmp", "jz")} - labels)

   print(check_labels(lower(PARSED["gcd"])), check_labels([Ins("jmp", "L9")]))
   # [] ['L9']
   ```

</details>

## 11. Check yourself

1. Why do compilers translate into an intermediate representation?
2. What is three-address code?
3. How are `while` and `if` expressed in it?
4. What is a basic block and where does one begin?
5. What is a loop in the control-flow graph?
6. What is differential testing?
7. Why compare trap behaviour as well as printed output?

<details>
<summary>Answers</summary>

1. It separates the language from the machine: `n` front ends and `m` back ends instead of `n * m` compilers, with optimisation written once.
2. A flat list of instructions with at most one operation and three names each.
3. `while`: top label, test, `jz` to the exit, body, `jmp` back. `if`: test with `jz` to the else part, then part, `jmp` over the else part.
4. A maximal run entered only at the top and left only at the bottom; it begins at the first instruction, at labels and after jumps.
5. A cycle: a block that can reach itself.
6. Running the same inputs through two implementations that must agree.
7. A crash is observable behaviour; a transformation that removes or moves it changes the program.

</details>

[Back to Languages and Compilers](../README.md)
