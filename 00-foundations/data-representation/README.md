# Data Representation: Information, Compression, Error Correction and Serialization

How much information data really contains (entropy), how to store it in fewer bits (Huffman and LZ77 compression), how to detect and repair damage (checksums, CRC, Hamming codes) and how to turn objects into bytes (varints, protobuf-style formats, JSON).

## Detailed lessons

- [Information, Entropy and Compression: How Much Does Data Really Contain?](01-information-theory-and-compression.md)
- [Error Detection, Error Correction and Serialization Formats](02-error-detection-and-serialization.md)

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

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

Back to the [part overview](../README.md).
