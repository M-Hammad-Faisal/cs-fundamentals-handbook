# Memory Safety: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is memory safety? | The program only touches memory it owns and only while it is valid. |
| What are the two halves? | Spatial safety (stay in bounds) and temporal safety (no use after the lifetime ends). |
| What is a buffer overflow? | Writing more data than a fixed-size area holds, overwriting neighbours; caused by a missing size check. |
| What does a stack canary do? | Detects that a linear overflow changed the value before the saved data, so the function aborts before returning. |
| What do NX and ASLR do? | NX stops data pages from being executed; ASLR randomises addresses. Both raise cost without removing the bug. |
| What is a use-after-free? | Using a pointer after its memory was given back and possibly reused by someone else. |
| How does integer overflow become a buffer overflow? | A size wraps to a small number, a too-small block is allocated, and the real amount is then written. |
| Why is an information leak valuable? | It reveals a canary or an address, defeating canaries and ASLR. |
| What removes the whole bug class? | A memory-safe language (checks or compile-time ownership); unsafe code and native extensions remain. |
| Which tools find these bugs before attackers? | Sanitisers and fuzzing in testing (see [the next topic](../fuzzing-and-memory-safe-languages/README.md)). |

## Pitfalls

- Believing a canary or ASLR removes a memory bug; they only raise its cost.
- Trusting a length or size computed with arithmetic that can wrap around.
- A max-only length check that lets a negative value through.
- Passing user text as a format string instead of as data.
- Off-by-one errors on the terminating byte of a buffer.

## Self-check

- **What is a buffer overflow, in one sentence, and what single missing check causes it?** A program writes more data into a fixed-size area than it holds, overwriting neighbouring memory; the cause is that the copy never checks the destination's size.
- **Why is a one-byte overflow still dangerous?** It can change the low byte of a saved value, a length field or a flag next to the buffer, and in the simulation one byte was enough to redirect the return value. Corruption is dangerous even when it does not crash.
- **What does a stack canary detect, and what does it not prevent?** It detects that a linear overflow changed the value placed before the saved data, so the function can abort before returning to a corrupted address. It does not remove the overflow, does not stop the crash, and fails if the attacker can read the canary or write elsewhere without touching it.
- **Why does a NUL byte in the canary help against string copies, and when does that help vanish?** A string copy stops at the first NUL byte, so it cannot write a canary that contains one. The help vanishes when the copy is length-based (`memcpy`, a network read) and the attacker already knows the canary.
- **What does non-executable memory stop, and why did it not end stack-smashing attacks?** NX stops bytes in a data page from being executed. Attackers switched to reusing code that is already executable, so control-flow hijacking survived.
- **In one or two sentences, what is return-oriented programming and what does it tell a defender?** It chains small existing pieces of code, each ending in a return, by controlling a series of return addresses. A defender learns that preventing code injection is not enough and that hiding addresses and checking where returns go also matter.
- **How does a use-after-free let one user's data reach another user?** Freed memory is not erased and is reused by the next allocation, so a stale pointer reads or writes whatever the new owner stored, and a new owner can read the previous owner's leftovers.
- **Why can a double free hand one block to two owners?** The free list records the block twice, so two consecutive allocations return the same block and each owner overwrites the other.
- **How does a heap overflow differ from a stack overflow, and what is the missing check?** The heap overflow corrupts a neighbouring heap block (another object or the allocator's bookkeeping) rather than a saved return value; the missing check is the same, that the write never compares its length with the block's size.
- **How can an integer overflow lead to a heap overflow?** A size calculation wraps to a small number, a too-small block is allocated, a check on the wrapped value passes, and the code then writes the full original amount past the end of the block.
- **Why does a plain checking allocator miss a stale pointer after the block is reused, and how do quarantine and generation tags fix that?** Once the block is live again, the stale pointer looks valid. A quarantine delays reuse so the pointer hits still-free memory, and a generation tag changes on every free so the old pointer no longer matches even after reuse.
- **Why is `offset + length <= size` a risky bounds check?** The sum can wrap around in fixed-width arithmetic and appear small. Check `offset <= size` and then `length <= size - offset`, which cannot wrap.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Stack Overflows and Their Defences](01-stack-overflows-and-defences.md) · [Heap Bugs, Integer Overflow and Format Strings](02-heap-bugs-and-integer-overflow.md)
