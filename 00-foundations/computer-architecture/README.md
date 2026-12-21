# Computer Architecture

How hardware computes: logic gates, adders and the ALU, then a tiny CPU with machine code and assembly, pipelining, branch prediction and the limits of parallel speed-up.

## Detailed lessons

- [From Logic Gates to an ALU: How Hardware Adds Numbers](01-logic-gates-to-an-alu.md)
- [A Tiny CPU: Machine Code, Assembly, Pipelining and Branch Prediction](02-a-tiny-cpu-assembly-and-pipelining.md)

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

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

Back to the [part overview](../README.md).
