# Side Channels and Constant-Time Code: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is a side channel? | A leak through behaviour (time, cache, power, sizes), not through the program's output |
| Why does `==` on secrets leak? | It exits at the first difference, so work reveals how many leading bytes were right |
| How much does the byte-by-byte attack save? | About `alphabet * length` guesses instead of `alphabet ** length` |
| Does noise make a timing leak safe? | No: repeating and averaging shrinks the noise with the square root of the repeats |
| What is the correct comparison in Python? | `hmac.compare_digest` on fixed-length values (compare MACs, not raw secrets) |
| What are the two main constant-time rules? | No branches on secrets; no memory indices from secrets |
| How does a cache channel work? | Fast hits versus slow misses reveal which lines a victim touched (Flush+Reload, Prime+Probe) |
| What is the idea behind Spectre? | The CPU speculatively runs code on a wrong guess; results are discarded but cache traces remain |
| What do CRIME and BREACH exploit? | Compressed size reveals repetition between a secret and attacker-controlled text |
| Does encryption hide message length? | No: padding or bucketing reduces, but does not remove, the leak |

## Pitfalls

- Early-exit comparison of secrets, which leaks how many leading bytes were right.
- Branching or indexing on secret data in code that must run in constant time.
- Assuming pure Python is constant-time; use `hmac.compare_digest`.
- Treating speculative execution leaks as someone else's problem: software needs mitigations too.
- Ignoring length, size and traffic-pattern leaks while fixing timing.

## Self-check

- **Why does `==` on secrets leak, and what exactly does the attacker observe?** The comparison returns at the first mismatching byte, so the time (here, the comparison count) grows with the number of correct leading bytes. The attacker observes response time as a function of the guess.
- **Why does the byte-by-byte attack turn an exponential search into a linear one?** The attacker confirms one position at a time, so the cost is about `alphabet size * length` guesses instead of `alphabet size ^ length`.
- **Why does noise not make a tiny timing leak safe?** The attacker repeats each guess and averages. The standard error shrinks with the square root of the number of repeats, so a small signal is recovered at the price of more samples.
- **What does `hmac.compare_digest` guarantee, and what does it not?** It compares equal-length inputs without an early exit based on where they differ. It does not hide the length, and it does not protect other leaks in the surrounding code.
- **Why is comparing MACs better than comparing raw secrets of unknown length?** A MAC has fixed length, so length cannot leak, and it is keyed, so the attacker cannot predict how a guess maps to a digest and cannot recover the secret byte by byte even if a small leak remains.
- **State the two main rules of constant-time coding and why each matters.** Do not branch on secrets (different paths take different time) and do not index memory with secrets (the access pattern leaves a cache footprint). Compare with a constant-time function and prefer vetted libraries.
- **How does a cache turn a memory access pattern into something observable?** A hit is much faster than a miss, so a program can time its own reads; a victim access leaves its line warm, and timing which lines are warm reveals which addresses were touched.
- **Describe Flush+Reload in three steps and say what it requires.** Flush the shared lines, let the victim run, reload and time each line; the fast one was used. It requires memory shared between attacker and victim (the same lines).
- **How does Prime+Probe differ, and what does it require?** The attacker fills the cache sets with its own lines, lets the victim run, and times re-reads of its own lines; a slow set shows where the victim evicted something. It requires only a shared cache, not shared memory.
- **What is speculative execution, and why does a rollback not erase its cache effects?** The CPU runs ahead on a guess (such as a predicted branch) and discards the architectural results if wrong; the cache is a performance structure and is not rolled back, so lines loaded speculatively stay.
- **In the toy attack, what did the victim return, and how did the attacker still learn the secret?** It returned `None` (the out-of-bounds read never happened architecturally); the attacker probed the probe array and found the one fast line whose number equalled the secret byte.
- **Name two ingredients an attacker needs for the bounds-check bypass and how each can be denied.** A trained predictor (deny with predictor hardening or by avoiding the pattern) and a speculation window with a gadget that makes a secret-dependent access (deny with barriers, index masking, or removing the secret from the address space). A slow bound also helps the attacker; barriers deny the window itself.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Timing Attacks and Constant-Time Code](01-timing-attacks-and-constant-time.md) · [Cache and Speculation Side Channels](02-cache-and-speculation-side-channels.md)
