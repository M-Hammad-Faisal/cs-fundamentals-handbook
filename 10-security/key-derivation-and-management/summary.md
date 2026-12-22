# Key Derivation, Randomness and Key Management: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| Why is a password not a key? | It has low entropy and structure, so an attacker tests likely guesses; a key must be long and uniformly random. |
| What turns a password into a key or verifier safely? | A slow, salted KDF such as Argon2id, scrypt or PBKDF2 (with a high iteration count), with its parameters stored in the record. |
| What does a salt do, and is it secret? | It makes every record unique and defeats precomputed tables; it is not secret and is stored beside the hash. |
| What is HKDF for? | Turning one high-entropy secret into several independent keys (extract, then expand with an `info` label per purpose); never for passwords. |
| What is envelope encryption? | A random data key encrypts each record and a master key wraps the data keys, so the master can be rotated by re-wrapping small keys. |
| When is re-wrapping not enough? | After the old master key and old wrapped copies may both be stolen: re-encrypt under new data keys and retire the old master. |
| `random` or `secrets` for tokens and keys? | Always `secrets` (or `os.urandom`); Mersenne Twister state can be rebuilt from 624 outputs. |
| How long should a symmetric key be? | 128 bits already defeats brute force; 256 bits is a comfortable margin; public-key sizes follow current guidance. |
| Where should keys be stored? | In a secrets manager, KMS or HSM, never in source code; plan rotation, revocation and recovery. |
| Can Python wipe a key from memory? | Only partly: `bytes` are immutable and copies are everywhere, so limit where secrets exist rather than rely on zeroing. |

## Pitfalls

- Using a password, or a plain hash of one, directly as a key.
- Unsalted password hashes, which let one lookup table crack every user at once.
- Using `random` instead of `secrets` for keys, salts and tokens.
- One key for every purpose instead of derived subkeys.
- No rotation plan: envelope encryption exists so the master key can change cheaply.

## Self-check

- **Why is a password not a key, and what property of a key does it lack?** A password has low entropy and structure, so an attacker tests likely guesses. A key must be long, uniformly random and unguessable.
- **What does a salt protect against, and is it secret?** It defeats precomputed tables and makes equal passwords produce different records, so the attacker must attack each record separately. It is not secret; it is stored beside the hash.
- **What two things make a password KDF "slow", and why does a fast hash fail at this job?** Many iterations (PBKDF2) and a large memory requirement (scrypt, Argon2id). A fast hash lets attackers try billions of guesses per second; a slow KDF multiplies their cost per guess.
- **What must be stored in a password record besides the hash?** The scheme name, the cost parameters and the salt, so the hash can be recomputed and the cost raised later.
- **When do you use HKDF and when scrypt or Argon2id?** HKDF for a secret that is already high entropy (master key, key-exchange result) that must be split into purpose-specific keys. A slow KDF for human-chosen passwords.
- **What do the `salt` and `info` arguments of HKDF do?** The salt (optional, non-secret) randomises the extraction step; the info label binds each output key to its purpose, so different labels give independent keys.
- **Why derive separate subkeys for encryption and authentication from one master key?** A weakness or misuse of a key in one role then cannot compromise its use in another, and the keys can be rotated independently. HKDF with different `info` labels gives independent subkeys.
- **What is the difference between a KEK and a DEK, and why use both?** A DEK encrypts the data (one per record or file); a KEK wraps DEKs and lives in a KMS or HSM. Using both means the master key is exposed rarely, a DEK leak affects one record, and rotation is cheap.
- **When you rotate a KEK, what do you rewrite, and what is left untouched?** Only the small wrapped DEKs (unwrap with the old KEK, wrap with the new one, update the version). The bulk ciphertext is untouched.
- **When is re-wrapping not enough after a compromise?** When the attacker already holds copies of old wrapped DEKs and can obtain the old KEK: the copies still open. You must re-encrypt the data under new DEKs and retire the old KEK.
- **Why is `random` unsafe for tokens, and what does an attacker need to predict it?** Mersenne Twister's state can be rebuilt from 624 consecutive 32-bit outputs, after which future outputs are known. `secrets` draws from the OS generator and has no such observable state.
- **What is the guessing time of a 128-bit key at an absurd `1e18` guesses per second, and what does it tell you?** About `5.4e12` years, hundreds of times the age of the universe. Brute-forcing a 128-bit key is not a realistic attack; real failures come from weak randomness, key leaks and reuse.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Passwords, Key Derivation Functions and HKDF](01-passwords-kdfs-and-hkdf.md) · [Key Hierarchies, Randomness and Rotation](02-key-hierarchies-randomness-and-rotation.md)
