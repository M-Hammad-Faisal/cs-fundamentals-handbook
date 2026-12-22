# The Call Stack and Closures: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is a stack frame? | The record of one active call: arguments, locals, return point |
| What order do calls finish in? | Last in, first out |
| What causes `RecursionError`? | Too many unfinished calls at once |
| How to handle very deep data? | A loop with an explicit stack on the heap |
| Does CPython eliminate tail calls? | No |
| What is lexical scope? | Names are resolved where the function was written |
| What is a closure? | Parameters, body and the defining environment |
| Do closures capture values or variables? | Variables, read when the function runs |
| What is `nonlocal` for? | Rebinding a variable of an enclosing function |
| How to freeze a loop value? | A factory function or a default argument |

## Pitfalls

- Forgetting the base case, or writing one that some inputs skip (`n == 0` when `n` may be negative).
- Raising `sys.setrecursionlimit` to "fix" deep recursion.
- Assuming Python removes tail calls.
- Believing closures copy values. They keep the variable.
- Creating callbacks in a loop that all read the final loop value.
- Forgetting `nonlocal` and getting `UnboundLocalError`.

## Self-check

- **What does a stack frame hold?** The call's arguments and locals, temporary values, where to return to, and a link to the caller's frame.
- **Why is the order of returns the reverse of the order of calls?** A caller cannot finish until the call it is waiting for has finished, so the newest frame is always removed first (last in, first out).
- **What is a stack overflow, and what does CPython do before it happens?** The stack region running out of room. CPython counts the depth and raises `RecursionError` at its limit.
- **Why can an explicit stack handle deeper structures than recursion?** The to-do list lives on the heap, which is limited by available memory and not by the stack size.
- **What is a tail call, and does CPython eliminate it?** A call that is the last action of a function. CPython does not eliminate it.
- **How does a trampoline keep the stack small?** The function returns a description of the next call instead of making it, so its frame is popped before the next one is pushed.
- **What is the difference between lexical and dynamic scope?** Lexical scope looks names up where the function was written; dynamic scope looks them up where it was called.
- **What three things make up a closure?** Parameters, body and the environment of the place of creation.
- **Which one line of the interpreter decides the scoping rule?** The choice of the new environment's parent: `fn.env` or the caller's `env`.
- **Why must a captured variable outlive the stack frame that created it?** The closure can be called after the creating function has returned.
- **Why do lambdas made in a loop often all return the last value?** They capture the variable, not its value, and read it when called.
- **Why does `n += 1` inside a nested function raise `UnboundLocalError`?** The assignment makes `n` local to the nested function, so it is read before it has a value.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [The Call Stack and Recursion](01-call-stack-and-recursion.md) · [Scope, Environments and Closures](02-scope-environments-and-closures.md)
