# Key Derivation, Randomness and Key Management

A cryptographic key is only as good as where it came from and where it lives. This topic covers how keys are made (from randomness, from a password, from another key), how they are organised, rotated and stored, and the passwords-and-credentials rules around them.

## Detailed lessons

- [Passwords, KDFs and HKDF](01-passwords-kdfs-and-hkdf.md): why a password is never a key, salts, scrypt and PBKDF2, password records, guessing-time table, HKDF checked against RFC 5869, and a credential-storage checklist
- [Key hierarchies, randomness and rotation](02-key-hierarchies-randomness-and-rotation.md): key separation, toy key wrapping, envelope encryption with rotation, `secrets` versus `random` (including cloning a Mersenne Twister), entropy and key length, KMS and HSM, and wiping secrets in Python

The rest of this page is the concept overview and quick reference.

> **Warning: never use home-made cryptography in real systems.** The code here uses only the standard library, is deterministic so you can follow it, and is for understanding. Real code uses a vetted library (libsodium through PyNaCl, or the `cryptography` package, which is not in the standard library and is only described in prose here) and a key-management service.

## 1. The concept

A **key** is a secret string of bits that makes a cipher or a MAC work. Everything else in this topic is about three questions:

1. **Where does the key come from?** (randomness, a password, another key)
2. **How is it organised?** (one key per purpose, a small number of valuable keys protecting many cheap ones)
3. **How long does it live, and where?** (rotation, storage, destruction)

An everyday picture: a key is a physical door key. A good key is cut at random, so nobody can guess its shape. A password is the code to a combination lock you must remember: easy to carry, easy to guess. You would not trust a lock whose key was "the first letters of your street name". And one master key for every door in the building, kept in your pocket for ten years, is not a plan.

## 2. Three ways to make a key

| Source | Input | Tool | Output quality |
|--------|-------|------|----------------|
| **Randomness** | nothing (the OS gathers unpredictable events) | `secrets.token_bytes(32)`, `os.urandom` | Best: uniform and unpredictable |
| **A password** | a human-chosen secret, low entropy | slow salted KDF: scrypt, Argon2id, PBKDF2 | Only as strong as the password, but each guess is made expensive |
| **Another key** | a secret that is already random | HKDF (fast) | As strong as the input; gives many independent keys |

The three often appear in a chain: a passphrase unlocks a random master key, and the master key yields purpose-specific subkeys.

```python
import hashlib, hmac, math, secrets

fresh = secrets.token_bytes(32)                           # 1. randomness
print(len(fresh) * 8, "bits")                             # 256 bits

salt = bytes.fromhex("00112233445566778899aabbccddeeff")   # real code: os.urandom(16)
from_password = hashlib.scrypt(b"hunter2", salt=salt, n=2**12, r=8, p=1, dklen=32)    # 2. password (demo cost)
print(from_password.hex()[:16])                           # 9c4a3b8c0a09519f

sub = hmac.new(fresh, b"purpose: cookies", hashlib.sha256).digest()    # 3. a subkey (HKDF-Expand with one block is this)
print(len(sub), sub != fresh)                             # 32 True
```

Never skip straight from "a human-chosen string" to "key". The next sections show why, and what to do instead.

## 3. Why passwords need special treatment

A random 256-bit key has 256 bits of entropy. A human password has, at best, a few dozen. An attacker with a stolen verifier tests guesses offline, as fast as their hardware allows, so the only defences are a **slow KDF** and a **unique salt** per user:

| Technique | What it stops | What it does not stop |
|-----------|---------------|------------------------|
| **Salt** | Precomputed tables; spotting two users with the same password | Guessing one account's password (the attacker simply uses that salt) |
| **Slow KDF** (many iterations, lots of memory) | Fast offline guessing: multiplies the cost of every guess | A password that is in the attacker's wordlist: it only delays |
| **Long, random passphrase** | Guessing in general | Phishing, keyloggers, reuse across sites |
| **Rate limits and multi-factor authentication** | Online guessing; stolen passwords alone | A compromised second factor |
| **Breached-password checks** | Passwords known to be in leaks | Unknown weak passwords |

The cost knobs always belong in the stored record (`scrypt$n$r$p$salt$hash`), so you can raise them later. The first lesson builds this record and a guessing-time table.

## 4. The key hierarchy

Most real systems arrange keys in layers, like a company's keyring:

```text
 passphrase / hardware token / cloud permission
              |
              v
      master key (KEK)  -- stored in a KMS or HSM, rarely used
              |   wraps
              v
   data keys (DEKs) -- one per record, file or volume, stored beside the data (wrapped)
              |   encrypt
              v
            data
```

Benefits, in plain words:

- **Small blast radius:** losing one data key exposes one record.
- **Cheap rotation:** change the master key and re-wrap the small data keys; the big data stays.
- **Separation of duties:** the people who can read the database need not be the people who can use the master key.
- **Changing a passphrase is cheap too.** The classic example is disk and backup encryption: the random master key is wrapped by a key derived from the passphrase, so changing the passphrase re-wraps one small item and never re-encrypts the disk. Here is that idea in a few lines (the XOR wrap is fine here only because the wrapping key is used once and the master key is random; real tools use authenticated key wrapping):

```python
def derive_kek(passphrase, salt):
    return hashlib.scrypt(passphrase.encode(), salt=salt, n=2**12, r=8, p=1, dklen=32)

def make_slot(passphrase, master, salt):
    kek = derive_kek(passphrase, salt)
    wrapped = bytes(m ^ k for m, k in zip(master, kek))
    return {"salt": salt, "wrapped": wrapped, "check": hmac.new(kek, wrapped, hashlib.sha256).digest()}

def open_slot(passphrase, slot):
    kek = derive_kek(passphrase, slot["salt"])
    if not hmac.compare_digest(slot["check"], hmac.new(kek, slot["wrapped"], hashlib.sha256).digest()):
        return None                                          # wrong passphrase
    return bytes(w ^ k for w, k in zip(slot["wrapped"], kek))

master = bytes(range(100, 132))                              # demo; real master keys come from secrets
slot = make_slot("correct horse", master, bytes.fromhex("aa" * 16))
print(open_slot("correct horse", slot) == master)            # True
print(open_slot("wrong horse", slot))                        # None
new_slot = make_slot("battery staple", master, bytes.fromhex("bb" * 16))      # change passphrase: same master key
print(open_slot("battery staple", new_slot) == master, open_slot("correct horse", new_slot))    # True None
```

The master key never changed, so the encrypted data did not need to be touched when the passphrase did. Multiple slots (several passphrases, a recovery key) can each wrap the same master key.

## 5. The key life cycle

| Stage | Question to answer | Typical good answer |
|-------|--------------------|---------------------|
| **Generate** | Is it random, of the right size? | `secrets`/OS source, or a KMS, never `random` |
| **Distribute** | How does it reach its user without eavesdropping? | A key-exchange protocol or the KMS API, not email |
| **Store** | Who or what can read it at rest? | Secrets manager, KMS or HSM; never source code |
| **Use** | Is it used for one purpose only? | HKDF labels, one key per purpose and version |
| **Rotate** | How often, and how is it done? | Scheduled and on events; re-wrap or re-encrypt; rehearsed |
| **Revoke** | Can a stolen key be disabled? | Policy in the KMS; short-lived credentials |
| **Destroy** | Can old keys really be gone? | Deleting the KEK renders wrapped data unreadable ("crypto-shredding") |

Most real incidents are failures in generate (weak randomness), store (a key in a repository) or rotate (a leaked key that could never be changed because nothing depended on a version number).

## 6. Randomness and entropy

All of this depends on good randomness, which means unpredictable by an attacker, not merely "looks random". Python's `random` module is built for simulations, and a few hundred outputs let an attacker predict the rest. `secrets` and `os.urandom` use the operating system's cryptographic generator.

**Entropy** measures how many equally likely possibilities a secret was chosen from: `bits = log2(possibilities)`. An attacker needs about half of them on average. Every extra bit doubles the work. Key *length* is not key *entropy*: a 256-bit key made from a 4-digit PIN has about 13 bits of strength.

```python
def entropy_bits(alphabet_size, length):
    return length * math.log2(alphabet_size)

for label, alphabet, length in [("token_hex(16): 32 hex digits", 16, 32), ("6-digit one-time code", 10, 6),
                                ("8 chars from a-z A-Z 0-9", 62, 8), ("4-digit PIN", 10, 4),
                                ("token_hex(32): 64 hex digits", 16, 64)]:
    print(f"{label:30}{entropy_bits(alphabet, length):7.1f} bits")
# token_hex(16): 32 hex digits    128.0 bits
# 6-digit one-time code            19.9 bits
# 8 chars from a-z A-Z 0-9         47.6 bits
# 4-digit PIN                      13.3 bits
# token_hex(32): 64 hex digits   256.0 bits
```

Short codes are therefore only acceptable together with **rate limiting and expiry**, which turn a 20-bit secret into something an attacker cannot test fast enough.

How big should a key be? A short guide, hedged: 128 bits is out of reach of brute force for symmetric keys, 256 bits is a comfortable margin, and public-key sizes must be chosen from current guidance because their best attacks are not brute force (about 3000 bits for RSA or 256 bits for elliptic curves is the area of 128-bit strength). The second lesson has the full guessing-time table.

## 7. Where keys live

| Place | Verdict |
|-------|---------|
| Source code, committed config, container image layers | Never: they leak through clones, forks, logs and backups |
| Environment variable or file on the host | Acceptable for low-value secrets; visible to anyone with host access |
| Secrets manager | Good default: access control, audit log, rotation support |
| KMS | Preferred for master keys: the key never leaves, you call "wrap" and "unwrap" |
| HSM | Highest assurance: tamper-resistant hardware that cannot export the key |

Plan for **recovery** as well as protection. A key that is lost with no backup means the data is gone for good; a backup that is poorly protected is a second attack target. Back up wrapped keys, split the highest-value ones among several custodians, and test the restore path before you need it.

## 8. Where this appears in real systems

- **TLS 1.3** derives all its traffic and handshake keys from a shared secret with an HKDF-based key schedule, with different labels per purpose and direction.
- **Disk and backup encryption tools** keep a random master key wrapped by one or more passphrase-derived keys (the slot idea above).
- **Cloud storage and databases** use envelope encryption: a KMS holds the master key, and each object or table has a wrapped data key.
- **Password managers** derive a vault key from your master password with a slow KDF and keep everything else encrypted under it.
- **Web frameworks** sign session cookies and tokens with a secret key, and use key identifiers and rotation so old tokens remain valid during a roll-over.
- **SSH and code-signing** use key pairs whose private halves must be protected and replaced when exposed.
- **Operating systems** seed `os.urandom` from hardware events; virtual machines and containers have to take care to do so after being cloned or restored.

## 9. Common mistakes

- Using a password, or a hash of it, directly as an encryption key.
- Storing passwords with a fast unsalted hash, or reversibly encrypted.
- Using `random` (or time, or process ids) for anything an attacker must not guess.
- One key for several purposes, with no version label, so it can never be rotated cleanly.
- Hard-coded keys, keys in Git, keys in logs and error messages.
- No plan for rotation, revocation or recovery.
- Short secrets without rate limits or expiry.
- Believing Python can wipe a key from memory (it can only partly).
- Treating a KMS as a magic box: broad "decrypt" permissions and no audit trail defeat it.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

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

## Sources

- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html): cost parameters, salts, bcrypt 72-byte limit
- [NIST SP 800-63B](https://pages.nist.gov/800-63-4/sp800-63b.html): no periodic password changes
- [RFC 9106: Argon2](https://www.rfc-editor.org/rfc/rfc9106.html): Argon2id and a 128-bit salt
- [RFC 5869: HKDF](https://www.rfc-editor.org/rfc/rfc5869): extract, expand, output limit, test vectors
- [RFC 3394](https://www.rfc-editor.org/rfc/rfc3394): AES Key Wrap
- [RFC 5649](https://www.rfc-editor.org/rfc/rfc5649): AES Key Wrap with Padding
- [NIST SP 800-57 Part 1](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf): comparable security strengths
- [Python: random](https://docs.python.org/3/library/random.html): Mersenne Twister is not for security
- [NASA: the universe](https://science.nasa.gov/universe/overview/): age of about 13.8 billion years

Back to the [part overview](../README.md).
