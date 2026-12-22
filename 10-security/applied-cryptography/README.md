# Applied Cryptography

How encryption is used correctly: why encryption alone is not enough, authenticated encryption, the nonce-reuse disaster, key derivation, envelope encryption and a toy key exchange. All code is for understanding; real systems use vetted libraries.

## Detailed lessons

- [Applied Cryptography: Authenticated Encryption, Key Derivation and Nonces](01-aead-key-derivation-and-nonces.md)

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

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

Back to the [part overview](../README.md).
