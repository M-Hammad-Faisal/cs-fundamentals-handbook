# Intermediate Code, Optimisation and Register Allocation

**Prerequisites:** [From source to AST](01-from-source-to-ast.md) (tokens, parsing and the syntax tree; a compact version is repeated below so this page stands alone), [graph theory basics](../../00-foundations/math-for-cs/graph-theory-basics.md) (graph colouring) and [a tiny CPU, assembly and pipelining](../../00-foundations/computer-architecture/02-a-tiny-cpu-assembly-and-pipelining.md) (registers, memory, instructions).

## 1. In plain words

A compiler is a **translator**, and good translators do not translate straight from one human language to another. Imagine a company that must translate between 6 languages. Writing a direct translator for every pair needs 6 x 5 = 30 of them. Translating everything into one neutral working language and out again needs only 6 + 6 = 12. A compiler does the same with programs: the source language is turned into a neutral **intermediate representation** (IR), the IR is improved, and only the last step knows about the actual machine.

```
source text --> tokens --> AST --> IR (three-address code) --> better IR --> machine code
   |---------- front end ---------|  |-------- middle end -------|  |-- back end --|
```

- The **front end** understands the language (the previous lesson: lexing and parsing).
- The **middle end** works on the IR. This is where **optimisation** happens, once, for every source language and every machine.
- The **back end** understands one machine: it chooses instructions and decides which values live in which **register** (a tiny, very fast storage slot inside the CPU, and there are only a handful of them).

This page builds all three stages for a small language called **MiniLang**, runs every stage, and checks every stage against the others. By the end you have a real (tiny) compiler: source text in, assembly for a register machine out, with an optimiser and a register allocator in between.

## 2. MiniLang and its syntax tree

MiniLang has integers, variables, `print`, `while` and `if`/`else`. A comparison produces 1 (true) or 0 (false), and any non-zero number counts as true in a condition. Division and remainder use Python's rules (`//` and `%`, rounding towards minus infinity). Comments start with `#`.

```
n = 10;                      # assignment
while n > 0 { n = n - 3; }   # loop
if n < 0 { print 1; } else { print 2; }
```

The next block is the compact version of the previous lesson: the **syntax tree** classes (frozen dataclasses), a lexer that cuts text into tokens, and a recursive-descent parser. Each precedence level (comparison, then `+ -`, then `* / %`, then unary minus) is one step of a loop, so adding an operator level is a one-line change. Unary minus is rewritten on the spot as `0 - x`, which keeps the tree small.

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

Reading the tree: `-y * 2` became `BinOp('*', BinOp('-', Num(0), Var('y')), Num(2))`, and the multiplication sits *below* the addition because `*` binds tighter. Comparisons are not chained: `1 < 2 < 3` means `(1 < 2) < 3`.

### The reference evaluator

Before compiling anything we need a **ground truth**: a tree-walking interpreter that follows the language rules directly. Every later stage will be checked against it. A run returns what was printed, whether it stopped with a division by zero (a *trap*), and how many steps it took.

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
for name, prog in PARSED.items():
    print(f"{name:16}", run_ast(prog).out)
# sum of squares   [55]
# collatz          [111]
# gcd              [21]
# nested if        [0, 0, 2, 2, 4]
# waste in a loop  [240]
```

## 3. Lowering the tree to three-address code

A tree is great for checking meaning but awkward for a machine: a real CPU does *one small operation at a time*. **Three-address code** (TAC) is the middle ground: a flat list of instructions, each with at most one operation and at most three names (a destination and two sources). Think of a recipe: instead of "stir the sauce made of the roux and the stock", you write "1. make the roux (bowl A). 2. heat the stock (bowl B). 3. stir bowl A into bowl B (bowl C)". The bowls are **temporaries** (`t1`, `t2`, ...), and the nested expression has become a straight sequence of steps.

Control flow loses its braces too. A loop or an `if` becomes **labels** (names for positions in the list) and **jumps**:

| Instruction | Meaning |
|-------------|---------|
| `t1 = a + b` | one binary operation (`+ - * / %` and the six comparisons) |
| `x = a` | copy a number or a variable |
| `print a` | output a value |
| `L1:` | a label (not a real instruction; just a name for this position) |
| `jmp L1` | always continue at `L1` |
| `jz a, L1` | "jump if zero": continue at `L1` if `a` is 0, otherwise fall through |

A `while` becomes: label at the top, evaluate the condition, `jz` to the exit, the body, `jmp` back to the top, exit label. An `if` becomes: evaluate the condition, `jz` to the else part, the then part, `jmp` over the else part.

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

show(lower(parse("x = 2 * (y + 3);")))
#     t1 = y + 3
#     t2 = 2 * t1
#     x = t2
```

One source line became three instructions; the temporaries `t1` and `t2` carry the intermediate results. Now a loop, the "sum of squares" program:

```python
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

Read it as a flowchart: `L1` is the loop test, `jz t1, L2` leaves the loop when `i <= 5` is false (0), and `jmp L1` goes round again. This is the **unoptimised** form (what a compiler flag called `-O0` produces, more or less): correct, but wasteful. Notice `t4 = t3 + t2` followed by `total = t4`: two instructions for one assignment.

## 4. Running the IR, and testing by comparison

An IR needs an interpreter, both to define what it means and to test it. This one keeps a program counter, jumps by looking up labels, and counts the instructions it executes.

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

for name, prog in PARSED.items():
    ast_run, tac_run = run_ast(prog), run_tac(lower(prog))
    print(f"{name:16}{ast_run.out}  same={observable(ast_run) == observable(tac_run)}  tac steps={tac_run.steps}")
# sum of squares  [55]  same=True  tac steps=45
# collatz         [111]  same=True  tac steps=1226
# gcd             [21]  same=True  tac steps=26
# nested if       [0, 0, 2, 2, 4]  same=True  tac steps=54
# waste in a loop [240]  same=True  tac steps=176
```

Five programs agree. Five is not many, so let us generate hundreds. This is **differential testing**: run the same input through two implementations that *must* agree and compare. The generator below builds random programs (assignments, prints, `if`, bounded loops, and plenty of `/` and `%` so that some of them trap). `unparse` turns a tree back into source text, which gives a free test of the parser too: printing a tree and parsing it again must give the same tree.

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
print(all(parse(unparse(p)) == p for p in tests))
# True
```

The parser round-trips all 300 programs. Here is the smallest one, and then the real test: the tree walker against the TAC interpreter.

```python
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

300 programs, 0 disagreements, and about half of them (154) trap with a division by zero at some point. We compared the printed output *and* whether and where the program trapped, so a lowering that lost a division or reordered output would be caught.

This is how real compilers are tested, and it is the safety net for the rest of this page. A compiler is a huge, intricate program whose correctness cannot be argued by hand, but it has a perfect **test oracle**: the unoptimised program or a simple interpreter. Production compilers are fuzzed with enormous numbers of generated programs, comparing optimised against unoptimised builds (or one compiler against another), and any difference is a bug in one of them. We will re-run exactly this test after every transformation below.

## 5. Basic blocks and the control-flow graph

Optimising a whole program at once is hard because of jumps: a value that is certain at one line may be different when you arrive from a different place. The standard remedy is to cut the code into **basic blocks**: maximal runs of instructions with **one way in (the top) and one way out (the bottom)**. Inside a block, instructions run one after another with no surprises, so reasoning is easy.

Where does a block start? At the **first instruction**, at every **label** (someone may jump there), and at the instruction **after a jump** (it is reached by falling through or not at all). The blocks are the nodes of the **control-flow graph** (CFG), and an edge goes from a block to each block that can run next: the jump target, and the next block if the jump is conditional or absent.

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

Block `B1` is the loop test, which ends in a `jz` with two successors: the body (`B2`, fall through) and the exit (`B3`). `B2` ends with `jmp L1`, an edge back to `B1`. That backward edge is the loop: **a loop is a cycle in the CFG**. All the optimisation in the next section happens *inside* single blocks.

## 6. Optimising inside a block

An **optimisation** replaces code by other code that does the same thing faster or smaller. The golden rule: it must never change the observable behaviour (what is printed, which traps happen). Our optimiser has three phases, each shown on the loop of the "waste in a loop" program, which was written to give every optimisation something to do:

```
n = 10; i = 0; acc = 0;
while i < n {
    k = 2 * 3;                                  # a constant expression
    m = n * 4;                                  # computed, then never used
    acc = acc + i * 2 + i * 2 + k + m * 0;      # repeated work, multiplication by 0
    i = i + 1;
}
print acc;
```

### 6.1 The forward pass: fold, propagate, simplify, reuse

Walk through one block from top to bottom, remembering what is already known:

- **Constant folding**: compute at compile time what is known at compile time. `t1 = 2 * 3` becomes `t1 = 6`.
- **Constant and copy propagation**: after `k = 6`, replace later uses of `k` by `6`; after `y = x`, replace later uses of `y` by `x`. This feeds folding with more constants.
- **Algebraic simplification**: `x + 0 = x`, `x * 1 = x`, `x * 0 = 0`, `x - 0 = x`, `x - x = 0`, `x / 1 = x`, `x % 1 = 0`.
- **Strength reduction**: swap an expensive operation for a cheaper equivalent. `x * 2` becomes `x + x` (on many CPUs an addition is cheaper than a multiplication; real compilers also turn multiplication by a power of two into a bit shift).
- **Common-subexpression elimination** (CSE, here by **value numbering**): if `i + i` was already computed into `t5` and neither `i` has changed since, reuse `t5` instead of recomputing.

The bookkeeping is two dictionaries, one for copies (`name -> what it equals`) and one for **available expressions** (`(op, a, b) -> the name that already holds it`). Whenever a variable is **reassigned**, every fact that mentions it is forgotten (`kill`): after `i = i + 1`, the old `i + i` no longer describes the new `i`.

```python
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
print(body.name, "before:", size(body.code), "instructions")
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
print("after the forward pass:", size(after_forward), "instructions")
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
```

Count what happened. `2 * 3` and `k` folded to `6`; `i * 2` became `i + i`; the second `i * 2` was recognised as the first (`t6 = t4`); `m * 0` collapsed to `0` and then `t9 + 0` to `t9`. But the pass left debris behind: copies like `t6 = t4` and `k = 6` that nobody reads any more. Removing them is the next phase.

Notice what the pass did *not* do: it did not use the fact that `n` is 10, because `n` is set in a *different* block, and the loop can be entered or repeated from places the pass is not tracking. Knowledge is only kept inside one block. That is deliberately conservative: it is always safe.

### 6.2 Dead-code elimination with liveness

An instruction is **dead** if the value it writes is never read before being overwritten (and it does nothing else observable). To find out, compute **liveness**: a variable is *live* at a point if some path from there reads it before writing it. Liveness flows **backwards**: a block's variables live at its end are the union of what its successors need at their start, and inside a block we walk from the last instruction to the first, removing a name from the live set when it is written and adding the names it reads.

```python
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
print("after dead-code elimination:", size(body.code), "instructions")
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
```

Everything that was debris is gone, including `k = 6`: after folding nobody reads `k` anywhere in the program. Even `m = n * 4` has vanished, because `m * 0` was simplified away and `m` is read nowhere. Note the clause in `removable`: a division whose divisor might be zero is **kept** even if its result is unused, because deleting it would delete the crash.

### 6.3 Merging a temporary into its assignment

The last tidy-up is a **peephole** rule: `t9 = t8 + 6` followed by `acc = t9`, where `t9` is used nowhere else, is just `acc = t8 + 6`. Then the whole optimiser is one function:

```python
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
print(size(original), "->", size(better), "instructions")
# 21 -> 12 instructions
```

The loop body went from 15 instructions to 6 (`t4 = i + i`, two additions, `acc = t7 + 6`, `i = i + 1` and the jump). The optimiser also keeps the unavoidable: a trap in the source is still a trap in the output.

```python
trap = lower(parse("x = 1 / 0; print 5;"))
show(optimise(trap))
#     t1 = 1 / 0
#     print 5
print(run_tac(trap).error, run_tac(optimise(trap)).error)
# ZeroDivisionError ZeroDivisionError
```

### 6.4 Did the optimiser change any behaviour?

Re-run the differential tests, this time comparing the optimised code against the original tree walker, and also compare how much work is done (instructions executed) on the named programs:

```python
def via_opt(prog):
    return run_tac(optimise(lower(prog)))

bad = [p for p in tests if observable(run_ast(p)) != observable(via_opt(p))]
print(len(tests), len(bad))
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
```

All 300 random programs and all five named programs still behave identically, and the programs got smaller and ran fewer instructions. The two numbers differ for a reason: **static** count is the size of the code, **dynamic** count is how much work happens when it runs, and a saving inside a loop body is multiplied by the number of iterations.

### 6.5 Beyond a single block: loops and SSA (not implemented here)

Real optimisers do much more, using the CFG rather than single blocks:

- **Loop-invariant code motion** (LICM): `m = n * 4` computes the same value on every iteration because `n` never changes in the loop. The compiler **hoists** it above the loop, so it runs once instead of ten times. Our program needed no such hoisting only because `m` turned out to be dead; try a loop where `m` is used (practice problem 6).
- **Loop unrolling**: copy the body several times so that the loop test and the jump happen once per several iterations, trading code size for fewer branches. It also exposes more folding opportunities between copies.
- **Static single assignment (SSA)**: rewrite the program so that every variable is assigned exactly once, by giving each assignment a fresh version number. Where two paths merge, a special **phi** function picks the version that arrived: after `if c { x = 1; } else { x = 2; }` the code says `x3 = phi(x1, x2)`. With one definition per name, "what does this name equal?" has a single answer, so constant propagation, CSE and dead-code elimination become simpler and faster. Most modern compilers use SSA as their central form.

## 7. Register allocation

A CPU does arithmetic on **registers**, and there are few of them: a typical machine has about 16 general-purpose registers, our toy machine will have `k`. Variables that do not fit live in **memory**, which is much slower to reach. **Register allocation** decides which values share which registers, and which have to be **spilled** to memory.

Think of a kitchen with only `k` hands. You can hold a few things while you work; anything else goes on the counter (memory), and every trip to the counter costs time. You never need to hold two things *at once* unless both are still needed.

### 7.1 From TAC to virtual-register code

First we select instructions for the toy machine. Its arithmetic works on registers only: `ADD rd, ra, rb`. Constants are brought in with `LI` (load immediate), variables live in memory and are fetched with `LOAD` and written back with `STORE`. At this stage we pretend there are **unlimited virtual registers** `v1, v2, ...`; the allocator will map them onto `k` real ones `r0, r1, ...`. Temporaries from the TAC never live beyond their basic block, so each block is handled on its own.

```python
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
```

### 7.2 The machine and its interpreter

The target machine has `k` registers `r0 ... r{k-1}` and a memory of named cells. Its instructions are exactly the ones printed by `fmt_asm`: `LI`, `LOAD`, `STORE`, `MOV`, the arithmetic and comparison group (`ADD SUB MUL DIV MOD EQ NE LT GT LE GE`), `PRINT`, `LABEL`, `JMP` and `JZ`. The interpreter checks that a program never touches a register outside `r0 ... r{k-1}`, which is a useful guard against allocator bugs.

```python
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
```

### 7.3 Live ranges and the interference graph

For each virtual register, note where it is **defined** (written) and where it is **last used**. Between those two points the register holds a value somebody still needs: that stretch is its **live interval**. Two values whose intervals overlap are alive at the same time and therefore **interfere**: they cannot share a register. A value defined at the very instruction where another one is last read does *not* interfere with it, because `ADD r1, r1, r2` may overwrite its own input.

Draw each value as a node and each interference as an edge: that is the **interference graph**. Giving values to registers is then exactly **graph colouring** from the [graph theory lesson](../../00-foundations/math-for-cs/graph-theory-basics.md): neighbouring nodes need different colours, and we have only `k` colours (registers).

```python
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
print(len(vcode), "instructions")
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
```

Each row is one value; the last row counts how many values are alive after each instruction. The maximum is the number of registers needed. Here the peak is where `g` and `h` are being loaded while the first product, the sum `e + f` and the two new loads are all still needed:

```python
graph = interference(iv)
peak = max(range(len(vcode)), key=lambda i: sum(s <= i < e for s, e in iv.values()))
clique = sorted(r for r, (s, e) in iv.items() if s <= peak < e)
print(peak, clique, all(y in graph[x] for x in clique for y in clique if x != y))
# 11 ['v10', 'v11', 'v12', 'v7'] True
order = sorted(iv, key=lambda r: iv[r])                  # colour in order of where each value starts
for k in (4, 3):
    colours, failed = colour(graph, order, k)
    print(f"k={k}:", "colouring found" if failed is None else f"no free register for {failed}")
# k=4: colouring found
# k=3: no free register for v12
```

Four values that are all alive together form a **clique** (every pair interferes), so no colouring with fewer than 4 colours can exist: this expression needs 4 registers. With `k = 4` the greedy colouring succeeds; with `k = 3` it gets stuck. (A fact worth knowing: because the interference graph of straight-line code comes from intervals on a line, colouring in order of start is always optimal there. For code with loops and branches the graph can be more tangled, and finding the best colouring is **NP-hard**; real compilers use heuristics.)

### 7.4 Spilling

When there are too few registers, some value has to live in memory instead. To **spill** a value `v`: give it a memory slot, store it right after it is computed, and reload it into a *new, very short-lived* register just before each use. The long interval of `v` is replaced by several tiny ones, which lowers the pressure. Which value to spill? A popular rule: among the values that are alive when the colouring fails, pick the one whose last use is **furthest away**, because it would otherwise hog a register the longest.

Then try again. The allocator below repeats "colour, and if that fails, spill and retry" until it succeeds.

```python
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
print(asize(vcode), asize(code4), n4, "|", asize(code3), n3)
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
print(run_asm(code4, 4, inputs).out, run_asm(code3, 3, inputs).out)
# [186] [186]
```

With 4 registers there is no spilling. With 3, one value (the product `(a + b) * (c + d)`, whose last use is the furthest away) is stored to the memory slot `spill.1` and fetched again when needed: two extra instructions, same answer. Spilling is the price of having too few registers, and **register pressure** (how many values are alive at once) is what decides how often it happens, not how many variables the source program declares.

## 8. Code generation: assembly for a register machine

Code generation is now three small steps per basic block: select instructions with virtual registers, allocate real registers (spilling if needed), and concatenate the blocks. The machine interpreter from section 7.2 runs the result.

```python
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
```

That is the finished loop: constants and variables loaded, the short loop body, a store for each variable that changes, and the jumps from the CFG. Notice the `LOAD` and `STORE` around every use of a variable: with the simple rule "variables live in memory" the loop does a lot of memory traffic. A better back end would keep `i` and `acc` in registers *across* iterations, which needs allocation across blocks (global register allocation) rather than per block.

Now the full end-to-end check. Every program is compiled in eight ways (unoptimised or optimised, for several register counts) and run on the machine; each result must equal the tree walker's, including the point where a program traps.

```python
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
```

Zero disagreements, even with only 2 registers (where nearly everything is spilled). The compiler is correct on everything we threw at it, and the same test would flag it if a change broke something.

Last, the payoff: how much work does the machine do?

```python
print(f"{'program':16}{'-O0 size':>9}{'opt size':>9}{'-O0 run':>9}{'opt run':>9}   (4 registers; run = instructions executed)")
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

Only the last row shrinks in machine code. At the TAC level the other programs also got smaller (section 6.4), but there the saving was a copy such as `x = t3`, and on this machine the equivalent `STORE` costs the same one instruction, so merging temporaries gains nothing. Where the source really had waste, the saving is large (41 to 26 instructions, 342 to 192 executed), because it sits inside a loop. An optimiser removes waste; it does not invent a better algorithm.

## 9. Where this shows up in real systems

- **Real IRs.** LLVM is built around a typed, SSA-form three-address IR; compilers for C, C++, Rust, Swift and others lower into it and share its optimisation passes (constant folding, CSE-like value numbering, loop-invariant code motion, promotion of memory to registers) and its back ends. GCC likewise lowers through several internal forms. Java and C# compile to a bytecode IR first. Python's `dis` module shows CPython's bytecode, a stack-based IR. WebAssembly is designed as a portable low-level IR.
- **The same ideas outside compilers.** A database query is parsed, turned into a logical plan, rewritten by optimisation rules (push filters down, reorder joins) and then lowered into an execution plan: front end, IR and back end again.
- **JIT compilers.** Browsers' JavaScript engines and Java virtual machines compile hot code while the program runs. They can optimise on *observed behaviour* (this variable has always been an integer), insert a guard, and **deoptimise** back to slower code if the guess fails. Because compile time now counts as run time, they use faster register allocators (for instance **linear scan**, which sweeps over the live intervals once, as our chart suggests) instead of full graph colouring.
- **Calling conventions and special registers.** Real machines pre-assign some registers (function arguments, the return value, the stack pointer), which turns allocation into colouring with some nodes already coloured.
- **Optimisation can never be perfect.** Whether a piece of code is dead, whether a loop terminates, or whether two programs are equivalent are questions that no algorithm answers for all programs (they are undecidable; see [Turing machines, decidability and NP](../../01-complexity/theory-of-computation/02-turing-machines-decidability-and-np.md)). So every optimiser is *conservative*: it transforms only when it can prove safety, and it will always leave some improvements on the table. Our `eliminate_dead` keeps a division it cannot prove harmless for the same reason.

## 10. Common mistakes

- **Folding what should trap.** Evaluating `1 / 0` at compile time crashes the compiler, or silently deletes a crash the programmer wanted. Leave it for run time (as `simplify` does).
- **Using the host language's arithmetic for the target's rules.** Our folder reuses Python's `//`, which rounds towards minus infinity. In C, `-7 / 2` is `-3` (rounds towards zero), and integers wrap or are undefined on overflow. A constant folder must implement the *target* language's semantics, not the compiler's own.
- **Signed overflow.** Rewriting `x * 2` to `x + x` or `x * 0` to `0` is safe for wrapping integers, but a language that makes overflow *undefined* lets the compiler assume it never happens, which can remove a check like `if (x + 1 < x)`. Know which contract your language has.
- **Deleting code with side effects.** Output, traps, writes to memory that others read, and reads that fault are all observable. "The result is unused" is not enough to delete an instruction.
- **Forgetting to invalidate facts.** If `i` is reassigned, every remembered `i + i` and `y = i` is stale. The `kill` step is the most common source of subtle wrong code in a hand-written optimiser (practice problem 5).
- **Carrying facts across a join or a loop edge.** Knowing `n = 10` in the block above a loop says nothing about the loop body on the second iteration. That is why the forward pass starts every block with no knowledge.
- **Naming clashes between user names and compiler names.** A user variable called `t1` would collide with our temporaries; the lowerer rejects it. Real compilers use names the user cannot write.
- **Counting variables instead of overlap.** A function with 100 variables may need 3 registers if they are used one after another, while 5 values alive together may not fit in 4. Pressure is about simultaneity.
- **Trusting an optimiser because it works on a few examples.** Without a reference and large-scale differential tests, wrong-code bugs hide for years.

## 11. Two real-world examples

**Example 1: The check that disappeared.** A programmer protected a counter against wrap-around with a test written as `if (n + 1 < n) handle_overflow();` in a language where signed overflow is undefined behaviour. The optimiser reasoned "`n + 1` is always greater than `n`, because overflow cannot happen", folded the condition to false, and deleted the whole branch. The program still passed its tests (small numbers never overflow), and failed only on a huge input in production. The fix was to test *before* the addition (`if (n == MAX) ...`) or to use arithmetic with defined wrap-around. The lesson is the "signed overflow" item above: an optimisation is correct with respect to the language's rules, so code that relies on behaviour the rules do not promise can break when an optimiser gets smarter.

**Example 2: Bugs found by comparing two builds.** A team maintaining a compiler for an in-house language generated thousands of small random programs every night, ran each one with optimisations off and on, and compared the output, exactly like the 300-program test above. One night a program printed different numbers in the two builds. A reducer then shrank the 40-line program to four lines: a value was reassigned between two identical subexpressions, and value numbering had reused the first result. The bug was one missing "forget facts about this variable" step. No human reviewer had spotted it, and a unit test would only have caught it if someone had thought of that exact shape. The random-program oracle found it with no knowledge of how the optimiser worked.

## 12. Practice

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

## 13. Check yourself

1. Why do compilers translate into an intermediate representation instead of going straight from source to machine code?
2. What is three-address code, and how are `while` and `if` expressed in it?
3. What is a basic block, where does one begin, and what is a loop in the control-flow graph?
4. Name five optimisations that work inside a basic block and give a one-line example of each.
5. What does it mean for a variable to be live, and why is liveness computed backwards?
6. Why must a division with a possibly-zero divisor not be removed as dead code, and why is `1 / 0` not folded?
7. What are an interference graph and a live interval, and why does a clique of size 4 mean 4 registers are needed?
8. What is spilling, and how does the test method of this page (differential testing) show that the optimiser and allocator did not change behaviour?

<details>
<summary>Answers</summary>

1. Because it separates the language from the machine: with `n` languages and `m` machines you write `n` front ends and `m` back ends instead of `n * m` compilers, and optimisation is written once on the shared IR.
2. A flat list of instructions with at most one operation and three names each (`t1 = a + b`). A `while` is a top label, a condition test with `jz` to the exit, the body, and `jmp` back to the top. An `if` is a condition test with `jz` to the else part, the then part, and a `jmp` over the else part.
3. A maximal run of instructions entered only at the top and left only at the bottom. It begins at the first instruction, at every label, and right after every jump. A loop is a cycle in the CFG: a block that can reach itself through a backward edge.
4. Constant folding (`2 * 3` becomes `6`); constant or copy propagation (after `k = 6`, use `6`); algebraic simplification (`x + 0` becomes `x`); strength reduction (`x * 2` becomes `x + x`); common-subexpression elimination (the second `i + i` reuses the first); also dead-code elimination (remove an unused temporary).
5. A variable is live at a point if some path from there reads it before it is next written. Whether a value will be needed depends on the *future*, so the analysis walks from the end of the code (or the successors) towards the start.
6. The division may trap, and a trap is observable behaviour; deleting it would turn a crashing program into one that continues. Folding `1 / 0` at compile time would crash the compiler or hide the program's own crash, so the instruction is left for run time.
7. A live interval is the span between a value's definition and its last use. Two values with overlapping intervals interfere, and the nodes and edges form the interference graph. Four values that are all alive together are pairwise adjacent (a clique), so they need four distinct colours, that is four registers.
8. Spilling stores a value in a memory slot and reloads it into a short-lived register when it is needed, because there are not enough registers. Differential testing compares the output and trap behaviour of the optimised and allocated code with a reference interpreter on hundreds of generated programs; zero disagreements for every transformation and register count is strong (not total) evidence that the behaviour was preserved.

</details>

[Back to Languages and Compilers](../README.md)
