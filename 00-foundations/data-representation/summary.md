# Data Representation: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is entropy? | The average surprise (in bits) per symbol of a source; no lossless compressor can beat it on average. |
| Why can random data not be compressed? | It already has maximum entropy; and by counting (pigeonhole) no compressor can shrink every input. |
| How does Huffman coding work? | Give frequent symbols short codes and rare symbols long codes, built by repeatedly merging the two least frequent nodes. |
| What are DEFLATE, gzip and PNG built on? | LZ77 back-references (repeat what you saw) followed by Huffman coding. |
| Checksum, CRC or hash? | A checksum or CRC catches accidental corruption; protection against an attacker needs a keyed hash (HMAC) or signature. |
| What does a Hamming code do? | Adds parity bits so a single flipped bit can be located and corrected (with an extra bit, two errors are detected). |
| What is a varint? | A variable-length integer where small numbers take fewer bytes; the basis of protobuf. |
| Why must you never deserialize untrusted data with pickle? | It can execute arbitrary code; use a data-only format and validate the result. |

## Pitfalls

- Expecting to compress random or already compressed data: it has maximum entropy, and no lossless compressor can shrink every input.
- Compressing after encrypting (encrypted data looks random, so nothing shrinks): compress first, then encrypt, and know that compressing secrets together with attacker-controlled text can leak them (CRIME and BREACH).
- Using a checksum or CRC against an attacker: they catch accidents only; use a keyed hash (HMAC) or a signature for tampering.
- Rolling your own format with no version or schema rule: reusing a field number or changing a type breaks old readers silently.
- Deserialising untrusted data with `pickle`, which can run code; use a data-only format and validate the result.
- Trusting JSON numbers beyond 2^53 in JavaScript, or sending floats and integers without stating byte order.
- Treating a hash as a checksum for corruption detection in hardware-like settings (use CRC or ECC), or ignoring that run-length encoding can make data bigger.

## Self-check

- **How many bits of information does an event with probability 1/16 carry?** `log2(16) = 4` bits.
- **What does entropy measure, in terms of yes/no questions?** The average number of well-chosen yes/no questions needed to identify one symbol from the source. Equivalently, the minimum average number of bits per symbol for any lossless code.
- **Why is the entropy of a fair coin higher than that of a biased coin?** A fair coin is the least predictable two-outcome source (1 bit per flip). A biased coin is easier to guess, so each flip carries less surprise on average, for example 0.469 bits at 90/10.
- **State the pigeonhole argument for why no lossless compressor can shrink every input.** There are `2^n` bit strings of length `n` but only `2^n - 1` strictly shorter strings. Two inputs would have to share an output, so decoding could not be unique; therefore some inputs cannot get shorter.
- **Why does zlib fail to shrink random bytes but shrink repeated text so well?** Random bytes have maximum entropy (8 bits per byte) and no repeats, so there is nothing to remove, and the format adds a little overhead. Repeated text contains many repeated sequences that LZ77 replaces with short references, and the leftover symbols are skewed, so Huffman coding helps further.
- **How does LZ77 differ from Huffman coding in what it exploits, and how do zip, gzip and PNG combine them?** Huffman exploits uneven symbol frequencies (common symbols get short codes); LZ77 exploits repeated sequences (replace a repeat with a back-reference). DEFLATE, used by zip, gzip and PNG, runs LZ77 first and then Huffman-codes the literals and references.
- **Why does a single parity bit miss two flipped bits?** Parity only checks whether the count of 1 bits is odd or even. Two flips change the count by 0 or 2, so the parity is unchanged and the damage looks fine.
- **Give two reasons a plain sum is a weak checksum.** It ignores order (`AB` equals `BA`), and compensating errors (one byte up, another down) cancel out. It also uses few bits, so many unrelated messages share a value.
- **What does a CRC guarantee that a simple sum does not, and why is it still not safe against an attacker?** A good CRC guarantees detection of all single-bit errors and all bursts up to the CRC's width (32 bits for CRC-32), which a sum cannot promise. It is linear and has no secret, so an attacker can adjust the message to keep the CRC unchanged.
- **Why is a plain SHA-256 hash not enough to protect a message from tampering in transit, and what fixes that?** Whoever can alter the message can recompute the hash and replace it, because the hash needs no secret. An HMAC (or a digital signature) uses a secret key so only key holders can produce a valid tag.
- **In Hamming(7,4), what does the syndrome tell you, and why can plain Hamming give wrong answers with two errors?** The syndrome, read as a binary number, is the position of the flipped bit (0 means no error). The decoder assumes at most one flip; with two it computes a syndrome that points at an innocent position and "corrects" the wrong bit, silently returning bad data. An extra overall parity bit (SECDED) lets it detect the double case.
- **How does a varint store 300, and why is zigzag needed for negative numbers?** 300 is split into 7-bit groups, low group first, each with a continuation bit: `AC 02`. Negative numbers in two's complement have the top bits all set, so they would always need the maximum length; zigzag maps small negative and positive numbers to small unsigned numbers (0, -1, 1, -2 become 0, 1, 2, 3).

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Information, Entropy and Compression](01-information-theory-and-compression.md) · [Error Detection, Error Correction and Serialization Formats](02-error-detection-and-serialization.md)
