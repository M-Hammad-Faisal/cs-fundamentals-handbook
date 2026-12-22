# Applied Cryptography: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| Why is encryption alone not enough? | Without authentication an attacker can modify ciphertext (flip bits) and the receiver cannot tell. |
| What does AEAD give you? | Confidentiality and integrity in one operation, with optional associated data that is authenticated but not encrypted. |
| Why must a nonce never repeat under one key? | Reusing a keystream lets an attacker XOR two ciphertexts and cancel the key, revealing the plaintexts' relationship. |
| What is encrypt-then-MAC? | Encrypt, then compute a MAC over nonce, associated data and ciphertext; verify it before decrypting. |
| Why not use a password as a key? | Passwords have low entropy; derive keys with a salted, slow function (scrypt, PBKDF2, Argon2). |
| What does HKDF do? | Extracts a uniform key from input material and expands it into several purpose-specific keys. |
| What is envelope encryption? | A data key encrypts the data; a master key encrypts the data key, so rotating the master key does not re-encrypt all data. |
| Key exchange alone secure? | No: Diffie-Hellman gives a shared secret, but without authentication a man in the middle can sit between the parties. |

## Pitfalls

- Reusing a nonce under the same key: it leaks the XOR of the plaintexts.
- Encrypting without authenticating, so ciphertext can be altered undetected.
- Comparing MACs with `==` instead of `hmac.compare_digest`.
- Using a password, or a plain hash of one, directly as a key.
- Using `random` instead of `secrets` for keys, tokens and nonces.
- Inventing a protocol or home-made cipher instead of a vetted library.

## Self-check

- **Name the three goals of cryptography and one tool for each.** Confidentiality (encryption), integrity (MAC or signature), authenticity (MAC with a shared key, or a signature with a private key).
- **What happens to two ciphertexts made with the same key and nonce in a stream cipher?** They share a keystream, so `c1 ^ c2 = p1 ^ p2`; the key cancels and the plaintexts can often be recovered, for example by crib dragging.
- **Why can an attacker change an encrypted bank amount without the key, and what stops it?** Stream ciphers are malleable: flipping a ciphertext bit flips the same plaintext bit. An authentication tag (MAC or AEAD) that the attacker cannot recompute makes any change fail verification.
- **In encrypt-then-MAC, what does the MAC cover, and why verify before decrypting?** The MAC covers the nonce, the associated data and the ciphertext. Verifying first means forged or corrupted input is rejected before any decryption code runs, avoiding leaks through errors and timing.
- **What does AEAD add compared with a plain cipher, and what is "associated data" for?** AEAD gives confidentiality and integrity in one vetted API. Associated data is plaintext context (ids, headers) that is authenticated but not encrypted, binding the message to its context.
- **Why are 96-bit random nonces limited, and name two ways out.** Random 96-bit nonces collide with meaningful probability after about `2^32` to `2^48` messages (birthday bound). Ways out: counters with durable state, rotating keys, XChaCha20 with a 192-bit nonce, or nonce-misuse-resistant modes such as AES-GCM-SIV.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Applied Cryptography](01-aead-key-derivation-and-nonces.md)
