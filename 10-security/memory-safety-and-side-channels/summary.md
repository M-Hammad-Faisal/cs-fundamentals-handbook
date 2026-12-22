# Memory Safety, Side Channels and Zero Trust: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is a buffer overflow? | Writing past the end of a buffer into neighbouring memory, which can overwrite data or control information. |
| How do memory-safe languages help? | Bounds checks and ownership rules remove whole bug classes (overflow, use-after-free, double free). |
| What does a stack canary do? | A secret value placed before the return address; if it changes, the overflow is detected before the function returns. |
| What is use-after-free? | Using memory after it was released, when it may already belong to something else. |
| What is a timing side channel? | A secret leaks through how long (or how many steps) an operation takes, such as an early-exit string comparison. |
| How do you compare secrets safely? | With a constant-time comparison such as `hmac.compare_digest`. |
| What was special about Spectre? | Speculative execution left traces in the cache that attackers could measure to read data they should not access. |
| What is zero trust? | Never trust a request because of where it comes from: authenticate, authorise with least privilege and assume breach. |

## Pitfalls

- Believing a canary or ASLR removes a memory bug; they only raise its cost.
- Trusting a length or size computed with arithmetic that can wrap around.
- Early-exit comparison of secrets, which leaks how many leading bytes were right.
- Writing off ctypes, C extensions and `unsafe` blocks as automatically safe.
- Trusting a request because it comes from inside the network (zero trust says verify every request).

## Self-check

- **What is a buffer overflow, in one sentence, and what single missing check causes it?** A program writes more data into a fixed-size area than it holds, overwriting neighbouring memory; the cause is that the copy never checks the destination's size.
- **What does a stack canary detect, and what does it not prevent?** It detects that a linear overflow changed the value placed before the saved data, so the function can abort before returning to a corrupted address. It does not remove the overflow, does not stop the crash, and fails if the attacker can read the canary or write elsewhere without touching it.
- **Why do NX and ASLR raise the attacker's cost without removing the bug?** NX stops injected data from being executed and ASLR hides addresses, so the attacker needs extra steps (code reuse, a leak), but the underlying memory error remains and can be combined with other bugs.
- **How does a use-after-free let one user's data leak into another's?** Freed memory is not erased and is reused by the next allocation, so a stale pointer reads or writes whatever the new owner stored, and a new owner can read the previous owner's leftovers.
- **How can an integer overflow lead to a buffer overflow?** A size calculation wraps to a small number, so a too-small block is allocated and a check on that wrapped value passes, while the code then writes the full, original amount of data past the end of the block.
- **What does Rust's ownership and borrowing prevent, and what stays unsafe even in Rust or Python?** Rust prevents use-after-free, double free and data races at compile time through single ownership and exclusive-or-shared borrowing. `unsafe` blocks, FFI calls into C, C extensions and `ctypes` in Python, and logic or side-channel bugs stay unsafe.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Memory Safety, Side Channels and Zero Trust](01-memory-safety-and-side-channels.md)
