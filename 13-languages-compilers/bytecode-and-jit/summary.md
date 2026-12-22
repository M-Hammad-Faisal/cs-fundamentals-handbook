# Bytecode and JIT Compilation: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is bytecode? | Compact instructions for a virtual machine |
| What is a stack machine? | A VM whose operands live on a stack |
| What does the program counter hold? | The position of the next instruction |
| How do loops compile? | With conditional and backward jumps |
| How can you see CPython bytecode? | `dis.dis(function)` |
| Is bytecode the same across versions? | No |
| What is a JIT? | A compiler that works while the program runs |
| What does it compile? | The hot parts |
| What is deoptimisation? | Falling back when a guard fails |
| What is the cost? | Warm-up, memory and complexity |

## Pitfalls

- Popping operands in the wrong order, which breaks subtraction.
- Jump targets that are off by one.
- Forgetting to patch a placeholder jump.
- Relying on specific bytecode names in a program. They change between versions.
- Thinking `.pyc` files make code run faster; they only shorten start-up.
- Benchmarking a JIT without warm-up, or measuring only the warm-up.

## Self-check

- **What is a virtual machine?** A software machine with its own instruction set.
- **Why does a stack instruction such as `ADD` need no operands?** It takes its inputs from the top of the stack.
- **Which tree traversal produces stack code?** Post-order: children before the operator.
- **What is the program counter?** The index of the next instruction to run.
- **Why are jump targets patched afterwards?** The target is not known until the code being skipped has been emitted.
- **What does a call need that a jump does not?** A new frame and somewhere to return to.
- **What is a code object?** The compiled form of a function or module: bytecode plus names and constants.
- **Why should you not depend on particular bytecode instructions?** They are an implementation detail that changes between versions.
- **What is constant folding?** Computing constant expressions at compile time.
- **Why is interpreting `a + b` more work than it looks?** The instruction must be decoded and the operand types checked every time.
- **How does a JIT decide what to compile?** It counts how often code runs and compiles what is hot.
- **What are a guard and deoptimisation?** A check that an assumption still holds, and falling back to the general path when it does not.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Build a Stack Virtual Machine](01-a-stack-virtual-machine.md) · [CPython Bytecode and a Tiny JIT](02-cpython-bytecode-and-a-tiny-jit.md)
