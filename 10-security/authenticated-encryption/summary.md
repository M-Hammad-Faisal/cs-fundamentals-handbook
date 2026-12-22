# Authenticated Encryption: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| Why is encryption alone not enough? | Ciphertext is malleable: an attacker can change it predictably without the key, and the receiver cannot tell. |
| What does a MAC give you? | A tag only key holders can compute, so integrity and authenticity between them; compare it with `hmac.compare_digest`. |
| What happens when a nonce repeats under one key? | The keystreams are identical, the XOR of two ciphertexts equals the XOR of the plaintexts, and messages can be recovered (crib dragging). |
| What does AEAD add? | Confidentiality and integrity in one call, with associated data that is authenticated but not encrypted. |
| Which order is safe? | Encrypt-then-MAC, verifying the tag before decrypting; MAC-then-encrypt leaks via error behaviour and encrypt-and-MAC leaks equality. |
| Why is ECB bad? | Equal plaintext blocks give equal ciphertext blocks, so patterns leak and blocks can be cut and pasted. |
| How do you pick a nonce? | Library-generated, a durable counter, a 192-bit random nonce, or a misuse-resistant (SIV) mode; 96-bit random nonces need key rotation near `2^32` messages. |
| What is a padding oracle? | Any signal that tells an attacker whether a modified CBC ciphertext had valid padding; it lets them recover plaintext without the key. |
| Hash, MAC or signature? | Hash for fingerprints, MAC for integrity between key holders, signature for proof to third parties. |
| What does AEAD not do for you? | Stop replay of an exact message, manage your keys, or protect against reuse of a nonce. |

## Pitfalls

- Reusing a nonce under the same key: it leaks the XOR of the plaintexts.
- Encrypting without authenticating, so ciphertext can be altered undetected.
- Comparing MACs with `==` instead of `hmac.compare_digest`.
- MAC-then-encrypt or encrypt-and-MAC instead of encrypt-then-MAC.
- Giving different error messages for bad padding and bad MAC (padding oracle).
- Inventing a cipher or protocol instead of using a vetted AEAD library.

## Self-check

- **Name the three goals of cryptography and one tool for each.** Confidentiality (encryption), integrity (MAC or signature), authenticity (MAC with a shared key, or a signature with a private key).
- **What exactly do two ciphertexts made with the same key and nonce give an attacker?** The XOR of the two plaintexts, because the keystream cancels. With a known or guessable fragment (crib dragging) the attacker can often recover both messages.
- **Why is the nonce not secret, and what is its only requirement?** It is sent beside the ciphertext and the receiver needs it to decrypt. It only has to be unique per message under one key.
- **Why does ECB leak patterns, and why is cut-and-paste of blocks possible?** Each block is encrypted independently with the same key, so equal plaintext blocks give equal ciphertext blocks, and any ciphertext block decrypts to the same plaintext block wherever it is placed.
- **Why can an attacker change an encrypted bank amount without the key?** Stream-style ciphers are malleable: flipping a ciphertext bit flips the same plaintext bit. If the attacker knows the old value at that position they can XOR in the difference to the new value.
- **Does an unkeyed hash inside the ciphertext stop tampering? Why or why not?** No. The attacker knows the message, so can compute the new hash and flip both the message and the hash bits. Only a keyed check, such as a MAC, is unforgeable without the key.
- **What does a MAC give you that a hash does not, and why use HMAC rather than `sha256(key + message)`?** A MAC needs a secret key, so only key holders can produce a valid tag. A hash can be recomputed by anyone. HMAC's nested construction avoids the length-extension weakness of `sha256(key + message)`.
- **In encrypt-then-MAC, what does the tag cover, and why verify before decrypting?** The nonce, the associated data and the ciphertext. Verifying first rejects forged or corrupted input before any decryption or padding code runs, so no error or timing difference can leak information.
- **Why must fields be length-prefixed (or otherwise unambiguously encoded) before computing a MAC?** Plain concatenation is ambiguous (`"user=al" + "ice"` equals `"user=" + "alice"`), so a tag computed for one split verifies for another. Length prefixes make each field's boundary part of the authenticated data.
- **What is "associated data" and what attack does it prevent?** Associated data is plaintext context such as a user id, record id or message number that is authenticated but not encrypted. It prevents a valid ciphertext from being moved to or replayed in another context.
- **Why does a MAC alone not stop replay, and what does?** A valid message with a valid tag stays valid, so an exact resend is accepted. Replay protection needs state: a counter or timestamp bound into the AAD and checked by the receiver.
- **Compare random 96-bit nonces, counters, 192-bit random nonces and SIV: one risk and one benefit each.** Random 96-bit: stateless but a birthday risk near `2^32` messages per key. Counters: never repeat but need durable state. 192-bit random: negligible collision risk but a larger nonce and a library that supports it. SIV: a repeat leaks only equality but must decrypt before verifying and is not a licence to repeat.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Stream Ciphers, Nonces and Malleability](01-stream-ciphers-nonces-and-malleability.md) · [MACs, AEAD and Nonce Management](02-macs-aead-and-nonce-management.md) · [Order of Operations and the Padding Oracle](03-order-of-operations-and-the-padding-oracle.md)
