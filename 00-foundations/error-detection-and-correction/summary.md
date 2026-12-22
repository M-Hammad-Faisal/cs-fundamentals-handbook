# Error Detection and Correction: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What does a parity bit catch? | Any odd number of flipped bits; it cannot locate them. |
| Why is a plain sum weak? | It ignores order and compensating changes cancel out. |
| What does CRC-32 guarantee? | Detects all single-bit errors and all bursts of 32 bits or fewer. |
| Checksum, CRC or HMAC? | CRC for accidents; a keyed HMAC or a signature against attackers. |
| What is Hamming distance? | The number of differing positions; distance 3 lets one error be corrected. |
| What does a Hamming code do? | Adds parity bits so a single flipped bit can be located and corrected. |
| What is SECDED? | Hamming plus an overall parity bit: corrects one error, detects two. |
| Error or erasure? | An erasure is at a known position and is easier to repair, for example with XOR parity. |

## Pitfalls

- **Using a checksum for security.** CRCs and plain hashes stop accidents, not attackers.
- **Assuming a bigger checksum detects everything.** There is always a collision somewhere; know which patterns your code catches.
- **Trusting one parity bit** when two flips are plausible.
- **Trusting plain Hamming with two errors.** Add the overall parity bit (SECDED).
- **Confusing erasures with errors.** Repairing a known lost block is much easier than finding an unknown bad one.
- **Ignoring bursts** and protecting long contiguous runs with a single-error code.

## Self-check

- **Why does a single parity bit miss two flipped bits?** Two flips change the count of 1s by 0 or 2, so odd or even stays the same.
- **Give two reasons a plain sum is a weak checksum.** It ignores order, and compensating changes cancel out.
- **What does a CRC guarantee that a simple sum does not?** Detection of all single-bit errors and all bursts up to its width.
- **Why is a CRC not safe against an attacker?** It is linear and has no secret, so the message can be adjusted to keep the same CRC.
- **Why is a plain SHA-256 not enough to protect a message in transit, and what fixes it?** Whoever alters the message can recompute the hash. An HMAC (or a signature) needs a key.
- **Why compare MACs with `compare_digest`?** So the time taken does not reveal how much of a guessed tag was right.
- **What minimum distance is needed to correct one error?** 3.
- **In Hamming(7,4), what does the syndrome tell you?** The position of the flipped bit, or 0 for none (assuming at most one flip).
- **Why can plain Hamming give wrong answers with two errors?** The two flips produce a syndrome that points at an innocent position, which is then "corrected".
- **How does SECDED tell one error from two?** One flip makes the overall parity wrong; two leave it right while the syndrome is non-zero.
- **What is the difference between an error and an erasure?** An erasure is a loss at a known position; an error is wrong data at an unknown one.
- **How does interleaving help against bursts?** It spreads neighbouring damaged bits across different codewords.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Detecting Errors](01-checksums-and-crc.md) · [Correcting Errors](02-error-correcting-codes.md)
