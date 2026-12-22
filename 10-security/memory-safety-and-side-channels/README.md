# Memory Safety, Side Channels and Zero Trust

How memory bugs become vulnerabilities (shown safely in a simulated memory), how secrets leak through timing and caches, and how zero-trust design limits the damage when something goes wrong.

## Detailed lessons

- [Memory Safety, Side Channels and Zero Trust](01-memory-safety-and-side-channels.md)

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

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

Back to the [part overview](../README.md).
