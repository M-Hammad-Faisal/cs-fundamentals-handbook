# Computer Architecture: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is a universal gate? | NAND: every other gate, and so every digital circuit, can be built from it. |
| How does hardware add? | A half adder is XOR (sum) plus AND (carry); full adders chain through the carry to add `n` bits. |
| How is subtraction done? | `a - b = a + NOT b + 1`, using the same adder. |
| What are the ALU flags? | Zero, negative, carry (unsigned overflow) and overflow (signed overflow). |
| Combinational or sequential? | Combinational outputs depend only on current inputs; sequential circuits also store state (registers, clocked). |
| What is the instruction cycle? | Fetch the instruction at the program counter, decode, execute, repeat. |
| What does pipelining do? | Overlaps the stages of consecutive instructions so about one finishes per tick; hazards (data, control, structural) cause stalls. |
| What does branch prediction do? | Guesses a branch's direction so the pipeline keeps fetching; a wrong guess flushes and costs about a pipeline's depth in ticks. |
| What does Amdahl's law say? | The serial fraction limits speed-up: `1 / ((1 - p) + p / n)`. |

## Pitfalls

- Treating hardware as magic instead of layers: a gate is a function, an adder is gates, a CPU is adders plus storage and control.
- Forgetting that hardware integers have a fixed width, so arithmetic wraps or overflows silently (Python integers are the exception).
- Mixing up the carry flag (unsigned overflow) and the overflow flag (signed overflow).
- Assuming every instruction costs the same: a cache miss or a mispredicted branch can cost a hundred times more than an addition.
- Expecting `n` cores to give an `n`-fold speed-up: Amdahl's law, memory bandwidth and synchronisation limit it.
- Ignoring byte order when reading binary files or network data, and comparing floats with `==`.
- Optimising with a micro-benchmark whose data and branches are unrealistically predictable.

## Self-check

- **Why is NAND called a universal gate?** Any other gate, and so any digital circuit, can be built using NAND gates alone.
- **What do a half adder and a full adder add, and what is the difference?** A half adder adds two bits and gives a sum and a carry; a full adder also adds a carry in from the previous column, so full adders can be chained to add multi-bit numbers.
- **How is subtraction done with an adder?** Invert the bits of the second operand and add it with a carry in of 1 (`a - b = a + NOT b + 1`).
- **What do the zero, carry, negative and overflow flags mean?** Zero: the result is 0. Carry: a carry came out of the top bit. Negative: the top bit is 1. Overflow: the signed result is outside the representable range (operands of the same sign gave a result of the opposite sign).
- **What is the difference between combinational and sequential circuits?** Combinational circuits' outputs depend only on the current inputs; sequential circuits also hold state (registers, memory) that changes on clock ticks.
- **What are the three fields of an IEEE 754 double, and why is 0.1 inexact?** Sign (1 bit), exponent (11 bits) and fraction (52 bits). 0.1 needs an infinitely repeating binary fraction, which is cut off after 52 bits, so only the nearest representable value is stored.
- **What are the steps of the fetch-decode-execute cycle?** Fetch the instruction at the program counter, decode it (work out the operation and operands), execute it, then update the program counter and repeat.
- **What is machine code, and how does it differ from assembly?** Machine code is the numeric form of instructions the CPU runs; assembly is the human-readable text for the same instructions, turned into machine code by an assembler.
- **What is the program counter?** A register holding the address of the next instruction to fetch; it normally increases by one and is overwritten by a jump.
- **How does pipelining speed up a CPU, and what is the ideal speed-up?** It overlaps the stages of consecutive instructions so that, once full, one instruction completes per tick; with `k` stages the ideal speed-up is about `k`.
- **Name the three kinds of pipeline hazard.** Data hazards (an instruction needs a result not yet produced), control hazards (the next instruction depends on a branch not yet resolved) and structural hazards (two instructions need the same hardware at once).
- **Why do CPUs predict branches, and what does a misprediction cost?** Waiting for the branch result would leave the pipeline idle, so the CPU guesses and continues speculatively; a wrong guess flushes the speculative work and wastes roughly the pipeline depth in ticks (10 to 20 on modern CPUs).

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [From Logic Gates to an ALU](01-logic-gates-to-an-alu.md) · [A Tiny CPU](02-a-tiny-cpu-assembly-and-pipelining.md)
