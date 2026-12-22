# Register Allocation and the Finished Compiler

**Prerequisites:** [Instruction selection](01-instruction-selection-and-the-machine.md), [graph theory basics](../../00-foundations/math-for-cs/graph-theory-basics.md) (graph colouring), [optimising basic blocks](../ir-and-optimisation/02-optimising-basic-blocks.md).

## 1. In plain words

A typical machine has about 16 general-purpose registers; our toy machine has `k`. **Register allocation** decides which values share which registers, and which must be **spilled** to memory. Think of a kitchen where you have only `k` hands: anything else goes on the counter, and every trip to the counter costs time.

## 2. The compiler so far

Parser, reference interpreter, lowering, random program generator, basic blocks, optimiser, instruction selector and machine, repeated so this page runs on its own. The earlier lessons explain each piece.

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

def observable(run):
    return (run.out, run.error)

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

## 3. Live intervals and the interference graph

For each virtual register note where it is **defined** and where it is **last used**. That stretch is its **live interval**. Values whose intervals overlap **interfere**: they cannot share a register. A value defined at the very instruction where another is last read does *not* interfere with it, because `ADD r1, r1, r2` may overwrite its own input.

Draw each value as a node and each interference as an edge: the **interference graph**. Assigning registers is **graph colouring**: neighbours need different colours, and there are only `k`.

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
```

```python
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

Each row is one value; the last row counts how many are alive after each instruction.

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

Four values alive together form a **clique**, so no colouring with fewer than 4 colours exists. The interference graph of straight-line code comes from intervals on a line, so colouring in order of start is optimal there. With loops and branches the graph can be more tangled, and optimal colouring is **NP-hard**; real compilers use heuristics.

## 4. Spilling

With too few registers, some value lives in memory. To **spill** `v`: store it just after it is computed, and reload it into a new, very short-lived register before each use. A popular choice of victim: among the values alive when colouring fails, the one whose last use is **furthest away**.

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
```

```python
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

With 4 registers nothing spills. With 3, the product `(a + b) * (c + d)` goes to `spill.1`: two extra instructions, same answer. **Register pressure** (values alive at once), not the number of variables, decides how often this happens.

## 5. The finished compiler

Code generation is three steps per block: select with virtual registers, allocate (spilling if needed) and concatenate.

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

With the simple rule "variables live in memory" the loop has a lot of memory traffic. Keeping `i` and `acc` in registers *across* iterations needs **global** register allocation.

Now the end-to-end check: eight builds per program (unoptimised or optimised, several register counts) must all match the tree walker.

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

Zero disagreements, even with 2 registers. And the payoff:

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

Only the last row shrinks in machine code. In the others the IR saving was a copy such as `x = t3`, and the equivalent `STORE` costs one instruction either way. An optimiser removes waste; it does not invent a better algorithm.

## 6. Experiment: how pressure affects spilling

```python
expr = "print (a + b) * (c + d) + (e + f) * (g + h);"
virtual = select_block(lower(parse(expr)))
for k in (2, 3, 4, 5):
    allocated, spills = allocate(virtual, k)
    print(f"k={k}: spills={spills} instructions={asize(allocated)} result={run_asm(allocated, k, inputs).out}")
# k=2: spills=3 instructions=22 result=[186]
# k=3: spills=1 instructions=18 result=[186]
# k=4: spills=0 instructions=16 result=[186]
# k=5: spills=0 instructions=16 result=[186]
```

Each register removed below the pressure peak costs extra stores and loads, and the answer never changes.

## 7. What changes in real systems

- **Linear scan** sweeps the live intervals once; JIT compilers use it because compile time counts as run time.
- **Graph colouring** (Chaitin-style) is used where compile time matters less, with better spill heuristics that weigh loop depth.
- **Calling conventions** pre-colour some registers, and calls clobber others.
- **Coalescing** removes register-to-register moves by giving both sides one colour.

## 8. Common mistakes

- Counting variables instead of overlap: 100 variables used one after another may need 3 registers.
- Treating a definition at the last use of another value as interference, which wastes registers.
- Spilling a freshly created reload register again, so the allocator never finishes (`protected` prevents it).
- Allocating fewer than 2 registers for a binary operation.
- Trusting the allocator without comparing runs.

## 9. Two real-world examples

**Example 1: A slow loop after a small change.** Adding one more value to a tight loop made it noticeably slower. The extra value raised the pressure above the register count, so a value was spilled inside the loop. Restructuring the loop to compute it later restored the speed.

**Example 2: An allocator bug seen only with few registers.** A compiler passed its tests with 16 registers. Testing with 2 or 3 forced heavy spilling and exposed a reload that used the wrong slot.

## 10. Practice

1. How many registers does a *balanced* sum of 4, 8 and 16 variables need? Explain the pattern.
2. How many does the left-leaning chain `a + b + c + d + e + f` need?
3. Draw the interference degrees for the example `vcode` and name the most constrained value.
4. Change the spill choice to "earliest last use" and compare instruction counts with 3 registers.
5. Write `pressure(code)`: the largest number of values alive at once.
6. Why does `allocate` refuse `k = 1`?

<details>
<summary>Solutions</summary>

1. ```python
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

   Each doubling of leaves needs one more register, because the first half's result is kept while the second is computed: a balanced tree with 2^h leaves needs h + 1.

2. ```python
   print(min_registers(select_block(lower(parse("print a + b + c + d + e + f;")))))
   # 2
   ```

   A chain keeps only the running total and the next value.

3. ```python
   degrees = {r: len(n) for r, n in interference(intervals(vcode)).items()}
   print(sorted(degrees.items(), key=lambda kv: (-kv[1], int(kv[0][1:])))[:3])
   # [('v7', 7), ('v10', 4), ('v3', 3)]
   ```

   `v7`, the first product, interferes with 7 other values because it stays alive while the whole second product is computed.

4. ```python
   def allocate_earliest(code, k):
       spills, protected = 0, set()
       while True:
           iv = intervals(code)
           graph = interference(iv)
           colours, failed = colour(graph, sorted(iv, key=lambda r: iv[r]), k)
           if failed is None:
               return code, spills
           victim = min(sorted(r for r in graph[failed] if r in colours and r not in protected),
                        key=lambda r: iv[r][1])
           spills += 1
           code, created = spill(code, victim, f"spill.{spills}")
           protected |= created

   other, spills = allocate_earliest(vcode, 3)
   print(spills, asize(other), asize(allocate(vcode, 3)[0]))
   # 3 22 18
   ```

   The other rule spills 3 values and gives 22 instructions, against 18 for "furthest last use": evicting a value that is needed again soon frees a register for only a short time. (The returned code still has virtual names; only the counts are compared.)

5. ```python
   def pressure(code):
       iv = intervals(code)
       return max(sum(s <= i < e for s, e in iv.values()) for i in range(len(code)))

   print(pressure(vcode))
   # 4
   ```

6. ```python
   try:
       allocate(vcode, 1)
   except ValueError as err:
       print(err)
   # a binary operation needs at least 2 registers
   ```

</details>

## 11. Check yourself

1. What is register allocation?
2. What is a live interval?
3. What is an interference graph?
4. Why does a clique of size 4 mean 4 registers are needed?
5. What is spilling?
6. Which value does this allocator spill, and why?
7. What decides how often spilling happens?
8. How does differential testing show the allocator did not change behaviour?

<details>
<summary>Answers</summary>

1. Deciding which values live in which of the CPU's registers, and which go to memory.
2. The span between a value's definition and its last use.
3. Values as nodes, with an edge between values alive at the same time.
4. All four interfere pairwise, so they need four different colours.
5. Storing a value in memory and reloading it when needed, because registers ran out.
6. The interfering value whose last use is furthest away, since it would hold a register longest.
7. Register pressure: how many values are alive at once.
8. Compiled code with several register counts matches the reference interpreter on hundreds of programs.

</details>

[Back to Languages and Compilers](../README.md)
