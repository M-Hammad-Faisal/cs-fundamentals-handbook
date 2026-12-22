# Garbage Collection: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What makes an object garbage? | Nothing reachable from the roots refers to it |
| How does reference counting free? | At once, when the count reaches zero |
| What can counting alone not free? | Cycles |
| What does CPython use? | Reference counting plus a generational cycle collector |
| Mark and sweep in one line? | Flag what is reachable, then free the rest |
| Why copy live objects? | To remove fragmentation; cost follows live data |
| Why generations? | Most objects die young |
| What makes pauses long? | A large live set |
| What is an arena? | A region whose objects are all freed together |
| Can a collected program leak? | Yes, through references you still hold |

## Pitfalls

- Thinking `del x` destroys the object. It removes one reference.
- Creating parent and child objects that point at each other and expecting immediate freeing.
- Thinking pause length depends on how much garbage there is. It depends mostly on how much is **live**.
- Assuming "garbage collected" means "cannot leak". Reachable but unwanted objects are never collected.
- Using a pointer after `free` because "it seemed to work".
- Forgetting the error path: an early `return` that skips the `free`.

## Self-check

- **What happens when an object's reference count reaches zero?** It is freed immediately, and its own references are dropped.
- **Why can freeing one object free many?** Dropping its references may bring other counts to zero, and so on down the chain.
- **Why can counting alone not reclaim a cycle?** Each member is referenced by another member, so no count reaches zero.
- **What two mechanisms does CPython combine?** Reference counting and a generational cycle collector.
- **What is a weak reference, and name one use.** A reference that does not keep its target alive; useful in caches, observer lists and back-pointers.
- **How can the cycle detector find outside references without a list of roots?** It subtracts the references that come from inside the group from a copy of each count; whatever remains comes from outside.
- **What are the roots?** The starting points of the program's references: globals, stack locals and registers.
- **What do the mark and sweep phases do?** Mark flags everything reachable from the roots; sweep frees what was not flagged.
- **What is fragmentation and which collectors avoid it?** Free space split into small holes. Compacting and copying collectors avoid it.
- **What is a forwarding pointer for?** It records where a moved object went, so later references are redirected rather than copied again.
- **Why does Cheney never touch garbage?** It only follows references from the roots.
- **What is the generational hypothesis?** Most objects die young.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Reference Counting and CPython](01-reference-counting-and-cpython.md) · [Tracing Collectors](02-tracing-collectors.md) · [Manual Memory, Arenas and Ownership](03-manual-arenas-and-ownership.md)
