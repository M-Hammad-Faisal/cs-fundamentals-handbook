# Runtime and Memory

What happens while a program runs: the call stack, lexical scope and closures, and how memory is reclaimed by reference counting, tracing garbage collectors, generations and ownership.

## Detailed lessons

- [Runtime Systems: The Call Stack, Closures and Garbage Collection](01-call-stack-closures-and-garbage-collection.md)

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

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

Back to the [part overview](../README.md).
