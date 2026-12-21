# Computer Architecture: Exercises

These problems go with the [Computer Architecture lesson](README.md). Try each one before opening its solution.

<details>
<summary>Setup code the solutions use (copied from the lessons)</summary>

```python
import itertools
import struct
from decimal import Decimal

def nand(a, b):
    return 0 if (a and b) else 1

def not_(a):
    return nand(a, a)                                                # both inputs tied together

def and_(a, b):
    return not_(nand(a, b))

def or_(a, b):
    return nand(not_(a), not_(b))                                    # De Morgan: a OR b = NOT(NOT a AND NOT b)

def xor(a, b):
    n = nand(a, b)
    return nand(nand(a, n), nand(b, n))                              # four NAND gates

for name, gate in (("AND", and_), ("OR", or_), ("XOR", xor)):
    print(name, [gate(a, b) for a, b in itertools.product((0, 1), repeat=2)])
# AND [0, 0, 0, 1]
# OR [0, 1, 1, 1]
# XOR [0, 1, 1, 0]

def half_adder(a, b):
    return xor(a, b), and_(a, b)                                     # (sum, carry)

def full_adder(a, b, carry_in):
    s1, c1 = half_adder(a, b)
    s2, c2 = half_adder(s1, carry_in)
    return s2, or_(c1, c2)

def to_bits(n, width):                                               # least significant bit first
    return [(n >> i) & 1 for i in range(width)]

def from_bits(bits):
    return sum(bit << i for i, bit in enumerate(bits))

def ripple_add(a_bits, b_bits, carry=0):
    out = []
    for a, b in zip(a_bits, b_bits):
        s, carry = full_adder(a, b, carry)                           # the carry "ripples" to the next column
        out.append(s)
    return out, carry

ok = all(from_bits(ripple_add(to_bits(a, 4), to_bits(b, 4))[0]) + 16 * ripple_add(to_bits(a, 4), to_bits(b, 4))[1] == a + b
         for a in range(16) for b in range(16))
# True
# ([1, 0, 0, 0], 1)

def alu(op, a, b, width=8):
    a_bits, b_bits = to_bits(a, width), to_bits(b, width)
    overflow = 0
    if op in ("add", "sub"):
        operand = b_bits if op == "add" else [not_(x) for x in b_bits]      # subtract = add the inverted bits plus 1
        bits, carry = ripple_add(a_bits, operand, carry=0 if op == "add" else 1)
        overflow = int(a_bits[-1] == operand[-1] and bits[-1] != a_bits[-1])   # same-sign operands, different-sign result
    elif op == "and":
        bits, carry = [and_(x, y) for x, y in zip(a_bits, b_bits)], 0
    elif op == "xor":
        bits, carry = [xor(x, y) for x, y in zip(a_bits, b_bits)], 0
    result = from_bits(bits)
    return result, {"zero": int(result == 0), "carry": carry, "negative": bits[-1], "overflow": overflow}

# (127, {'zero': 0, 'carry': 0, 'negative': 0, 'overflow': 0})
# (200, {'zero': 0, 'carry': 0, 'negative': 1, 'overflow': 1})
# (252, {'zero': 0, 'carry': 0, 'negative': 1, 'overflow': 0})
# (0, {'zero': 1, 'carry': 1, 'negative': 0, 'overflow': 0})

class Register:
    def __init__(self, width):
        self.value, self.width = 0, width
    def clock(self, next_value):                                     # on the clock tick, capture the new value
        self.value = next_value & (2 ** self.width - 1)

counter = Register(3)
seen = []
for tick in range(10):
    seen.append(counter.value)
    counter.clock(from_bits(ripple_add(to_bits(counter.value, 3), to_bits(1, 3))[0]))
# [0, 1, 2, 3, 4, 5, 6, 7, 0, 1]

def decode_double(x):
    bits = int.from_bytes(struct.pack(">d", x), "big")
    sign, exponent, fraction = bits >> 63, (bits >> 52) & 0x7FF, bits & ((1 << 52) - 1)
    return sign, exponent - 1023, fraction

for x in (0.5, 0.1, -6.25):
    sign, exponent, fraction = decode_double(x)
    rebuilt = (-1) ** sign * (1 + fraction / 2 ** 52) * 2.0 ** exponent
    print(x, sign, exponent, fraction, rebuilt == x)
# 0.5 0 -1 0 True
# 0.1 0 -4 2702159776422298 True
# -6.25 1 2 2533274790395904 True
# 0.1000000000000000055511151231257827021181583404541015625
# 0x1.999999999999ap-4

# 67305985 16909060 01000000


OPS = ["HALT", "LDI", "ADD", "SUB", "JNZ", "MOV", "LD", "ST", "JMP"]
OPCODE = {name: i for i, name in enumerate(OPS)}

def assemble(source):
    lines, labels = [], {}
    for raw in source.splitlines():
        line = raw.split(";")[0].strip()                             # drop comments
        if not line:
            continue
        if line.endswith(":"):
            labels[line[:-1]] = len(lines)                           # a label names the next instruction's position
            continue
        lines.append(line)
    program = []
    for line in lines:
        op, _, rest = line.partition(" ")
        args = [a.strip() for a in rest.split(",")] if rest else []
        values = []
        for a in args:
            if a.startswith("r"):
                values.append(int(a[1:]))                            # register number
            elif a in labels:
                values.append(labels[a])                             # jump target
            else:
                values.append(int(a))                                # constant or address
        values += [0] * (2 - len(values))
        program.append((op, values[0], values[1]))
    return program

def encode(instr):
    op, a, b = instr
    return (OPCODE[op] << 12) | (a << 8) | b                         # pack into one 16-bit word

def decode(word):
    return OPS[word >> 12], (word >> 8) & 0xF, word & 0xFF

class CPU:
    def __init__(self, words, memory_size=16):
        self.words = words
        self.registers = [0, 0, 0, 0]
        self.memory = [0] * memory_size
        self.pc = 0                                                  # program counter: which instruction is next
        self.executed = 0
        self.trace = []                                              # outcome of every conditional branch

    def run(self, max_steps=100_000):
        while self.executed < max_steps:
            op, a, b = decode(self.words[self.pc])                   # fetch and decode
            self.executed += 1
            next_pc = self.pc + 1
            if op == "HALT":                                         # execute
                break
            elif op == "LDI":
                self.registers[a] = b
            elif op == "ADD":
                self.registers[a] += self.registers[b]
            elif op == "SUB":
                self.registers[a] -= self.registers[b]
            elif op == "MOV":
                self.registers[a] = self.registers[b]
            elif op == "LD":
                self.registers[a] = self.memory[b]
            elif op == "ST":
                self.memory[b] = self.registers[a]
            elif op == "JNZ":
                taken = self.registers[a] != 0
                self.trace.append(taken)
                if taken:
                    next_pc = b
            elif op == "JMP":
                next_pc = b
            self.pc = next_pc
        return self

source = """
    LDI r0, 0        ; sum = 0
    LDI r1, 10       ; counter = 10
    LDI r2, 1        ; the constant 1
loop:
    ADD r0, r1       ; sum += counter
    SUB r1, r2       ; counter -= 1
    JNZ r1, loop     ; repeat while counter != 0
    ST r0, 5         ; memory[5] = sum
    HALT
"""
program = assemble(source)
# [('LDI', 0, 0), ('LDI', 1, 10), ('LDI', 2, 1), ('ADD', 0, 1)]
words = [encode(i) for i in program]
# ['0x1000', '0x110a', '0x1201', '0x2001', '0x3102', '0x4103', '0x7005', '0x0']
# ('ADD', 0, 1)
cpu = CPU(words).run()
# [55, 0, 1, 0] 55 35 9 10

def pipeline_cycles(n, stages=5, stalls=0):
    return stages + n - 1 + stalls                                   # fill the pipeline once, then one per tick

# 175 39

def stall_cycles(sequence, forwarding):
    total = 0
    for i, (op, dest, srcs) in enumerate(sequence):
        need = 0
        for distance in (1, 2):                                      # look at the two previous instructions
            if i >= distance:
                prev_op, prev_dest = sequence[i - distance][0], sequence[i - distance][1]
                if prev_dest in srcs:                                # we read what it writes
                    if forwarding:
                        need = max(need, 1 if (distance == 1 and prev_op == "LD") else 0)
                    else:
                        need = max(need, 3 - distance)               # must wait for the write-back stage
        total += need
    return total

code = [("LD", "r1", ["r0"]), ("ADD", "r2", ["r1", "r3"]), ("ADD", "r4", ["r2", "r1"]), ("SUB", "r5", ["r4", "r2"])]
# 6 1

def mispredicts(outcomes, predictor):
    wrong, state = 0, {"one": 1, "two": 2}.get(predictor, 0)
    for taken in outcomes:
        if predictor == "taken":
            guess = True
        elif predictor == "not_taken":
            guess = False
        elif predictor == "one":
            guess = bool(state)
        else:
            guess = state >= 2
        wrong += guess != taken
        if predictor == "one":
            state = int(taken)
        elif predictor == "two":
            state = min(3, state + 1) if taken else max(0, state - 1)
    return wrong

loop_branch = ([True] * 9 + [False]) * 50                            # a 10-iteration loop run 50 times
nested_inner = ([True] * 3 + [False]) * 100                          # an inner loop of 4, run 100 times
# {'not_taken': 9, 'taken': 1, 'one': 1, 'two': 1}
# {'not_taken': 450, 'taken': 50, 'one': 99, 'two': 50}
# {'not_taken': 300, 'taken': 100, 'one': 199, 'two': 100}
penalty = 2
n_instr = cpu.executed
# 57 41

def amdahl(parallel_fraction, workers):
    return 1 / ((1 - parallel_fraction) + parallel_fraction / workers)

# [1.82, 4.71, 8.77, 10.0]
```

</details>

## Problems

### From Logic Gates to an ALU

1. Build a **NOR** gate (output 1 only when both inputs are 0) using only `not_` and `or_` (and so only NAND underneath), and print its truth table.
2. What does `alu("add", 127, 1)` give and which flags are set? Explain in terms of signed 8-bit numbers.
3. How many NAND gates does one full adder use here? How many does a 64-bit ripple-carry adder need?
4. Why is a ripple-carry adder slow for 64 bits, and how does carry-lookahead help?
5. Decode `1.0` and `-2.5` with `decode_double` and check the sign, exponent and fraction by hand.
6. How are the bytes of the number 258 stored in 2 bytes, big-endian and little-endian?

<details>
<summary>Solutions</summary>

1. ```python
   nor = lambda a, b: not_(or_(a, b))
   print([nor(a, b) for a, b in itertools.product((0, 1), repeat=2)])
   # [1, 0, 0, 0]
   ```
2. ```python
   print(alu("add", 127, 1))
   # (128, {'zero': 0, 'carry': 0, 'negative': 1, 'overflow': 1})
   ```
   127 is the largest signed 8-bit number; adding 1 gives the pattern `10000000`, which as a signed value is -128. Two positive operands produced a negative result, so the negative and overflow flags are set (the carry flag stays 0 because nothing carried out of the top bit).
3. ```python
   calls = [0]
   original_nand = nand
   def counting_nand(a, b):
       calls[0] += 1
       return original_nand(a, b)
   nand = counting_nand                                              # the gates look nand up when they run
   full_adder(1, 1, 1)
   print(calls[0], 64 * calls[0])
   nand = original_nand
   # 15 960
   ```
   Each XOR is 4 NANDs, each AND is 2, each OR is 3, so a half adder is 6, a full adder is `2 * 6 + 3 = 15`, and 64 columns need 960 NAND gates.
4. Column `i` cannot produce its sum until column `i - 1` has produced its carry, so the delay grows linearly with the number of bits (about 128 gate delays for 64 bits). Carry-lookahead computes every carry directly from the inputs with extra logic, making the delay grow with `log n` instead, at the cost of more gates.
5. ```python
   for x in (1.0, -2.5):
       print(x, decode_double(x))
   # 1.0 (0, 0, 0)
   # -2.5 (1, 1, 1125899906842624)
   ```
   `1.0 = 1.0 * 2^0` (sign 0, exponent 0, fraction 0). `-2.5 = -1.25 * 2^1`: sign 1, exponent 1, and the fraction is 0.25, which is `0.25 * 2^52 = 1125899906842624`.
6. ```python
   print((258).to_bytes(2, "big").hex(), (258).to_bytes(2, "little").hex())
   # 0102 0201
   ```
   258 is `0x0102`: big-endian stores the most significant byte first (`01 02`), little-endian the least significant first (`02 01`).

</details>

### A Tiny CPU

1. Write a program in the toy assembly that computes **6 x 7 by repeated addition** (add 6 seven times). Run it and report the result and the number of instructions executed.
2. For a program of 1,000 instructions, how many cycles does a 5-stage CPU need without pipelining and with ideal pipelining? What is the speed-up?
3. Which predictor (static not-taken, static taken, 1-bit, 2-bit) does best on a branch that alternates `taken, not taken, taken, not taken, ...`? What does that tell you about predictors?
4. What is a load-use hazard, and why does forwarding not remove it completely?
5. A program is 95 percent parallelisable. What is the speed-up on 8 cores and what is the limit with unlimited cores?
6. What is the difference between an assembler and a compiler?

<details>
<summary>Solutions</summary>

1. ```python
   mul_cpu = CPU([encode(i) for i in assemble("""
       LDI r0, 0        ; product
       LDI r1, 7        ; how many times to add
       LDI r2, 1
       LDI r3, 6        ; the number to add
   loop:
       ADD r0, r3
       SUB r1, r2
       JNZ r1, loop
       HALT
   """)]).run()
   print(mul_cpu.registers, mul_cpu.executed)
   # [42, 0, 1, 6] 26
   ```
   The product is 42 in `r0`, after 26 instructions: 4 set-up, 3 per iteration times 7, and the final `HALT`.
2. ```python
   print(5 * 1000, pipeline_cycles(1000), round(5000 / pipeline_cycles(1000), 2))
   # 5000 1004 4.98
   ```
   The longer the program, the closer the speed-up gets to the number of stages (5).
3. ```python
   alternating = [True, False] * 50
   print({p: mispredicts(alternating, p) for p in ("not_taken", "taken", "one", "two")})
   # {'not_taken': 50, 'taken': 50, 'one': 99, 'two': 50}
   ```
   The 1-bit predictor is worst: it always guesses what happened last time, which is the opposite of what happens next. No simple predictor beats 50 percent here; real CPUs keep longer histories so they can learn "the pattern is T, N, T, N". The lesson is that every predictor has patterns it cannot handle.
4. When an instruction needs a value that the immediately preceding `LD` is still fetching from memory. Forwarding can only pass a result on when it exists, and a loaded value does not exist until the memory stage finishes, which is a stage later than an ALU result, so the pipeline must insert one bubble.
5. ```python
   print(round(amdahl(0.95, 8), 2), round(amdahl(0.95, 10**9), 1))
   # 5.93 20.0
   ```
   About 5.9 times on 8 cores; the limit is `1 / 0.05 = 20` times however many cores are added.
6. An assembler translates one line of readable assembly into one machine instruction (a nearly one-to-one mapping, plus labels). A compiler translates a high-level language into machine code (or bytecode), deciding what instructions to generate, which registers to use and how to optimise.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [From Logic Gates to an ALU](01-logic-gates-to-an-alu.md) · [A Tiny CPU](02-a-tiny-cpu-assembly-and-pipelining.md)
