# Runtime and Memory: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is on the call stack? | One frame per active call with its local variables and return address; deep recursion exhausts it. |
| Lexical or dynamic scope? | Lexical: a name refers to the variable visible where the function was written. Dynamic: where it was called from. |
| What is a closure at run time? | The function's code plus a pointer to the environment where it was created. |
| How does reference counting work and what is its weakness? | Each object counts references and is freed at zero; cycles keep each other alive. |
| How does mark and sweep work? | Mark everything reachable from the roots, then free the rest; cost grows with the heap and cycles are no problem. |
| What does a copying collector do? | Copies live objects into a fresh space, leaving garbage behind, which compacts the heap. |
| What is the generational hypothesis? | Most objects die young, so collecting the young generation often and the old rarely is cheap. |
| What is the alternative to GC? | Ownership and borrowing (Rust) or arenas: the compiler or the programmer decides when memory is freed. |

## Pitfalls

- Recursing to unbounded depth (the stack is finite): use an explicit stack or a loop; CPython does not remove tail calls.
- Mixing up lexical and dynamic scope when reasoning about closures; closures capture variables, not values.
- Relying on `__del__` or on a variable going out of scope to release files, sockets or locks: use `with`.
- Creating reference cycles (especially of objects with finalisers) when a `weakref` back-reference would do.
- Holding strong references in caches and listener lists, which keeps objects alive forever.
- Assuming a collector pause or a memory spike is a leak (or the reverse) without measuring.
- Forgetting that freed memory may not go back to the operating system, and that manual management causes leaks, use-after-free and double free.

## Self-check

- **What is a runtime, and what jobs does it do while a program runs?** The runtime is the machinery that supports a program while it runs: managing calls and local variables, resolving names (scope), allocating and reclaiming memory, handling errors such as stack overflow, and sometimes optimising code on the fly (JIT).
- **What is a stack frame, and why does deep recursion eventually fail?** A frame is one function call's record: its locals, arguments and return address. The stack is a fixed-size area, one frame per active call, so a recursion that goes too deep runs out of room (Python raises `RecursionError` at its limit before the real stack is exhausted). An explicit stack on the heap removes the limit.
- **What is a tail call, and does CPython eliminate it?** A call that is the last action of a function, so the caller's frame is no longer needed and could be reused. CPython does **not** eliminate tail calls; use a loop or a trampoline.
- **What is a closure, and why must its variables live on the heap rather than the stack?** A closure is a function bundled with the environment of the place where it was created, `(params, body, environment)`. It can be called after the function that created that environment has returned, so those variables must survive the frame being popped and live on the heap until the closure itself is unreachable.
- **What is the difference between lexical and dynamic scope?** Lexical scope looks names up in the environment where the function was written (decidable by reading the code); dynamic scope looks them up in the environment of the caller at run time. Lexical scope makes code predictable and enables private state in closures.
- **Why does reference counting fail on cycles, and how do tracing collectors avoid the problem?** In a cycle each object holds a reference to the next, so every counter stays above zero even when nothing outside can reach the group. Tracing collectors start from the roots and keep only what is reachable, so an unreachable cycle is simply never marked and is reclaimed.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Runtime Systems](01-call-stack-closures-and-garbage-collection.md)
