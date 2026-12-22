# Information Theory and Compression: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is information, in bits? | `log2(1/p)` for an event of probability `p`: rarer means more surprising. |
| What is entropy? | The average surprise in bits per symbol of a source; no lossless compressor can beat it on average. |
| Why can random data not be compressed? | It already has maximum entropy; and by counting (pigeonhole) no compressor can shrink every input. |
| How does Huffman coding work? | Give frequent symbols short codes and rare symbols long ones, by repeatedly merging the two least frequent nodes. |
| What does LZ77 do? | Replaces a repeated sequence with a back-reference: go back `offset`, copy `length`. |
| What are DEFLATE, gzip and PNG built on? | LZ77 back-references followed by Huffman coding. |
| When do delta and dictionary encoding help? | Delta for values close to their neighbours; dictionary for a few values repeated often. |
| What are the steps of lossy compression? | Transform, quantise (the only lossy step), entropy code. |
| Compress or encrypt first? | Compress first; ciphertext looks random and will not shrink. |

## Pitfalls

- **Thinking compression always helps.** By the pigeonhole argument some inputs must grow, and tiny inputs often grow because of headers.
- **Treating entropy as a property of the data alone.** It depends on the model: letter frequencies alone give about 4 bits per letter, richer models give less.
- **Using RLE on data with short runs**, which can double the size.
- **Forgetting the decoder's needs.** A Huffman code is useless without its table; a delta stream needs its first value.
- **Using lossy compression for data you must reproduce exactly**, such as source code, financial records or scientific measurements.
- **Re-saving a JPEG repeatedly**, so errors accumulate.

## Self-check

- **How many bits of information does an event with probability 1/16 carry?** `log2(16) = 4` bits.
- **What does entropy measure, in terms of yes/no questions?** The average number of well-chosen yes/no questions needed to identify a symbol from the source; more precisely, the lower limit on average bits per symbol for any lossless code.
- **Why is the entropy of a fair coin higher than that of a biased coin?** A fair coin is the least predictable two-outcome source (1 bit per flip). A biased coin is easier to guess, so each flip carries less surprise on average, for example 0.469 bits at 90/10.
- **State the pigeonhole argument for why no lossless compressor can shrink every input.** There are `2^n` bit strings of length `n` but only `2^n - 1` strictly shorter strings. If all got shorter, two inputs would share an output and decoding could not be unique.
- **Why does zlib fail to shrink random bytes but shrink repeated text so well?** Random bytes have maximum entropy and no repeats, so there is nothing to remove, and the format adds a little overhead. Repeated text contains many repeated sequences and uneven symbol frequencies.
- **Why can two models give different entropy for the same text?** Surprise is measured against what the model predicts. A model that uses context predicts better, so each symbol is less surprising.
- **When does RLE make data bigger?** When runs are short, especially with no repeats: every symbol then carries a count.
- **Why can a Huffman bit stream be decoded without separators?** It is a prefix code: no codeword is the start of another, so the first match is the only one.
- **What does a canonical Huffman code let a file format avoid storing?** The bit patterns. Code lengths are enough, because both sides assign the patterns by the same rule.
- **How does LZ77 differ from Huffman coding in what it exploits?** Huffman exploits uneven symbol frequencies; LZ77 exploits repeated sequences.
- **How do zip, gzip and PNG combine the two?** DEFLATE runs LZ77 first and then Huffman-codes the literals, lengths and distances.
- **Why must an LZ77 decoder copy byte by byte?** A match may overlap the output being written, so later bytes of the copy depend on earlier ones.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Information and Entropy](01-entropy-and-information.md) · [Lossless Compression](02-lossless-compression.md) · [Lossy Compression](03-lossy-compression.md)
