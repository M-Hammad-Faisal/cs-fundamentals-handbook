# From Logic Gates to an ALU: How Hardware Adds Numbers

**Prerequisites:** [How computers work](../computer-basics/how-computers-work.md) and [binary and data representation](../computer-basics/binary-and-data-representation.md) (bits, two's complement). Python is all you need; the "hardware" below is simulated in a few lines.

## 1. In plain words

Every program you have ever run, however large, ends up as billions of tiny **on or off** decisions made by **transistors**, which are microscopic electrically controlled switches. Wire a few switches together and you get a **logic gate**: a circuit that takes bits in and gives a bit out (AND, OR, NOT, XOR). Wire gates together and you get a circuit that adds numbers. Add a way to **remember** a result and you can build a processor. This lesson climbs that ladder in code, so that "the CPU adds two numbers" stops being magic:

```
transistors -> gates -> adders -> ALU (arithmetic and logic unit) -> registers -> CPU -> computer
```

Two kinds of circuit exist. **Combinational** circuits have no memory: the output depends only on the current inputs (gates, adders). **Sequential** circuits have memory: the output depends on the inputs and on stored state (registers, counters, the processor itself). Section 6 shows the step from one to the other.

## 2. One gate is enough: NAND

The **NAND** gate ("not and") outputs 0 only when both inputs are 1. It is **universal**: any other gate (and so any digital circuit) can be built from NAND gates alone. That is why chip designers love it. Below, every other gate is defined using only `nand`.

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
```

Each list is the **truth table** for the inputs `(0,0), (0,1), (1,0), (1,1)` in that order. XOR is 1 when exactly one input is 1; remember it, because it is the heart of addition.

## 3. Adding bits: half adder, full adder, ripple-carry adder

Add two single bits by hand: `0+0=0`, `0+1=1`, `1+0=1`, `1+1=10` (binary), meaning a **sum** bit and a **carry** bit. The sum is `a XOR b` and the carry is `a AND b`: that is a **half adder**. To add a column in the middle of a longer number you must also add the **carry in** from the column to the right. Two half adders and an OR make a **full adder**. Chain `n` full adders, passing each carry to the next column, and you have an `n`-bit **ripple-carry adder**.

```python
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
print(ok)
# True
print(ripple_add(to_bits(11, 4), to_bits(6, 4)))
# ([1, 0, 0, 0], 1)
```

The check tries all 256 pairs of 4-bit numbers and the circuit agrees with Python's `+` every time (the carry out is worth 16). The second line adds 11 and 6: the four sum bits are `[1, 0, 0, 0]` (least significant first, so `0001`) and the carry out is 1, meaning `10001` in binary, which is 17.

**Speed.** In a ripple-carry adder each column must wait for the carry from the previous one, so an `n`-bit addition takes a time proportional to `n` gate delays. Real CPUs use **carry-lookahead** circuits that compute the carries in parallel with extra gates, trading chip area for speed. This idea (spend hardware to remove a dependency chain) returns in the next lesson as **pipelining**.

## 4. The ALU: arithmetic, logic and flags

The **arithmetic and logic unit (ALU)** is the part of the CPU that does the sums. It takes two operands and an operation code and produces a result plus **flags**: small status bits the rest of the processor uses to make decisions.

- **Subtraction uses the adder.** In two's complement, `a - b = a + (NOT b) + 1`: invert the bits of `b` and set the carry in to 1. No separate subtractor is needed.
- **Zero flag:** the result is 0 (used for `if x == y`).
- **Negative flag:** the top bit is 1.
- **Carry flag:** the addition carried out of the top bit (for subtraction, carry 1 means no borrow was needed).
- **Overflow flag:** the answer does not fit in the signed range (two numbers of the same sign gave a result of the opposite sign).

```python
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

print(alu("add", 100, 27))
# (127, {'zero': 0, 'carry': 0, 'negative': 0, 'overflow': 0})
print(alu("add", 100, 100))
# (200, {'zero': 0, 'carry': 0, 'negative': 1, 'overflow': 1})
print(alu("sub", 5, 9))
# (252, {'zero': 0, 'carry': 0, 'negative': 1, 'overflow': 0})
print(alu("sub", 7, 7))
# (0, {'zero': 1, 'carry': 1, 'negative': 0, 'overflow': 0})
```

Read each result as an 8-bit pattern. `100 + 27 = 127` fits. `100 + 100 = 200` is the bit pattern `11001000`, which as a *signed* 8-bit number is -56: the **negative and overflow flags** are set because two positive numbers produced a "negative" result. `5 - 9` gives the pattern 252, which is -4 in two's complement (negative flag, and carry 0 meaning a borrow was needed). `7 - 7 = 0` sets the zero flag. Python integers never overflow, but C, Java, Rust and every database column have fixed widths, and this is what is going on underneath.

## 5. Remembering: registers, the clock and sequential logic

A circuit that can hold a bit uses **feedback**: a gate's output is wired back to its own input (two cross-coupled NAND or NOR gates form a **latch** with two stable states). Add a **clock** signal so the bit changes only on a clock tick and you have a **flip-flop**. A row of flip-flops is a **register**. The clock is what makes a processor step through instructions one tick at a time (a 3 GHz CPU ticks three billion times per second).

Combine the two worlds and you get a **counter**: on each tick, feed the register's value through the adder (add 1) and store the result back.

```python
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
print(seen)
# [0, 1, 2, 3, 4, 5, 6, 7, 0, 1]
```

Three flip-flops count from 0 to 7 and wrap around to 0, because the adder's carry out is thrown away (that is also exactly why integers overflow). The **program counter** inside a CPU is this circuit: add 1 every tick to move to the next instruction, or load a new value to jump. Memory chips (SRAM in caches, DRAM in main memory) are enormous arrays of such storage cells.

## 6. Numbers beyond integers: floating point and byte order

Real numbers are stored in the **IEEE 754** format. A 64-bit "double" has 1 **sign** bit, 11 **exponent** bits and 52 **fraction** bits, and means `(-1)^sign * (1 + fraction / 2^52) * 2^(exponent - 1023)`. Decoding the bits shows why `0.1` is not exact:

```python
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
print(Decimal(0.1))
# 0.1000000000000000055511151231257827021181583404541015625
print((0.1).hex())
# 0x1.999999999999ap-4
```

`0.5` is exactly `1.0 * 2^-1`. But `0.1` needs the repeating binary fraction `0.0001100110011...`, which is cut off after 52 bits, so what is stored is the nearest representable value, `0.1000000000000000055511...`. The hexadecimal form `0x1.999999999999ap-4` shows the repeating `9999` pattern being rounded at the end. This is why `0.1 + 0.2 != 0.3` in every language and why money must use integers or `Decimal`.

**Byte order (endianness)** is another hardware detail you meet when reading binary files and network data. A multi-byte number can be stored with the most significant byte first (**big-endian**, the network standard) or last (**little-endian**, used by x86 and ARM processors in their usual mode):

```python
print(int.from_bytes(b"\x01\x02\x03\x04", "little"), int.from_bytes(b"\x01\x02\x03\x04", "big"), (1).to_bytes(4, "little").hex())
# 67305985 16909060 01000000
```

The same four bytes mean `67305985` (`0x04030201`) read little-endian and `16909060` (`0x01020304`) read big-endian. Always state the byte order when defining a file or protocol format.

## 7. Common mistakes

- Thinking of hardware as magic instead of layers: a gate is a function, an adder is gates, a CPU is adders plus storage and control.
- Forgetting that integers in most languages and in hardware have a **fixed width**, so arithmetic wraps around or overflows silently (Python is the exception).
- Mixing up **carry** (unsigned overflow) and **overflow** (signed overflow): they are different flags.
- Comparing floats with `==` or storing money in floats.
- Ignoring byte order when reading binary data or sending numbers over a network.
- Assuming a faster clock always means a faster computer: instructions per tick, memory speed and parallelism matter as much.
- Believing that "more transistors" automatically makes single programs faster: chips now get faster mainly by adding cores and special units, which software must be written to use.

## 8. Two real-world examples

**Example 1: The Ariane 5 explosion.** In 1996 the first flight of the European Ariane 5 rocket veered off course and was destroyed about 37 seconds after launch. Its guidance software converted a 64-bit floating-point number (the rocket's horizontal velocity, much higher than on the earlier Ariane 4) into a 16-bit signed integer; the value did not fit, the conversion raised an overflow error, and the guidance computer shut down. Overflow is not a theoretical flag: it is a real failure mode whenever a value outgrows the width chosen for it.

**Example 2: The Intel division bug.** In 1994 the Pentium processor shipped with a flaw in the lookup table used by its floating-point divider: a handful of entries were missing, so rare divisions gave results wrong in about the fifth decimal digit. Intel eventually replaced the chips at a cost of hundreds of millions of dollars. Hardware is software that cannot be patched in the field, which is why chip designers verify circuits with enormous test suites, formal proofs and exhaustive checks just like the 256-pair adder check above.

## 9. Practice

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

## 10. Check yourself

1. Why is NAND called a universal gate?
2. What do a half adder and a full adder add, and what is the difference?
3. How is subtraction done with an adder?
4. What do the zero, carry, negative and overflow flags mean?
5. What is the difference between combinational and sequential circuits?
6. What are the three fields of an IEEE 754 double, and why is 0.1 inexact?
7. What is endianness?
8. Why do fixed-width integers overflow?

<details>
<summary>Answers</summary>

1. Any other gate, and so any digital circuit, can be built using NAND gates alone.
2. A half adder adds two bits and gives a sum and a carry; a full adder also adds a carry in from the previous column, so full adders can be chained to add multi-bit numbers.
3. Invert the bits of the second operand and add it with a carry in of 1 (`a - b = a + NOT b + 1`).
4. Zero: the result is 0. Carry: a carry came out of the top bit. Negative: the top bit is 1. Overflow: the signed result is outside the representable range (operands of the same sign gave a result of the opposite sign).
5. Combinational circuits' outputs depend only on the current inputs; sequential circuits also hold state (registers, memory) that changes on clock ticks.
6. Sign (1 bit), exponent (11 bits) and fraction (52 bits). 0.1 needs an infinitely repeating binary fraction, which is cut off after 52 bits, so only the nearest representable value is stored.
7. The order in which the bytes of a multi-byte number are stored: most significant first (big-endian) or least significant first (little-endian).
8. The hardware has a fixed number of bits; a result that needs more bits loses the extra high bits, so the value wraps around.

</details>

[Back to Foundations](../README.md)
