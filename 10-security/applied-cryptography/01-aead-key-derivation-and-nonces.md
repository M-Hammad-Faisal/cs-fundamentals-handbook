# Applied Cryptography: Authenticated Encryption, Key Derivation and Nonces

**Prerequisites:** [cryptography and TLS lab](../../07-networking/tls-security/01-cryptography-and-tls-lab.md) (hashes, HMAC, symmetric vs asymmetric), [authentication](../authentication/README.md) (password storage, tokens), [logic gates to an ALU](../../00-foundations/computer-architecture/01-logic-gates-to-an-alu.md) (the XOR gate). **You will learn:** why encryption alone is not enough, how a stream cipher works (built from SHA-256, for teaching only), why reusing a **nonce** is a disaster, how a bit-flipping attack changes a bank transfer without the key, how **encrypt-then-MAC** and **AEAD** fix it, how to derive keys (**scrypt**, **HKDF**), how **envelope encryption** and key rotation work, why `random` is not for secrets, and why unauthenticated Diffie-Hellman is attackable, all with runnable code.

> **Warning: never use home-made cryptography in real systems.** Every cipher and protocol below is written to be understood and then thrown away. Real code uses a vetted library (libsodium via PyNaCl, or the `cryptography` package with AES-GCM, ChaCha20-Poly1305 or Fernet). Those packages are not in the standard library, so this page uses only `hashlib`, `hmac`, `secrets` and friends. Demos use fixed keys and nonces so the output is reproducible; real code takes keys and nonces from `secrets` or `os.urandom`.

## 1. In plain words

Imagine posting a letter in a locked box. **Encryption** is the lock: strangers cannot read the letter. But a lock does not stop someone swapping the box, cutting a corner off the letter, or replaying yesterday's letter. For that you need a **tamper-evident seal**: a stamp that only you and the recipient can make, which the recipient checks before reading anything. Modern cryptography combines both in one package called **authenticated encryption with associated data (AEAD)**.

Three more ideas complete the picture:

- **Nonce** ("number used once"): a label that makes each message's lock pattern different. Using the same label twice breaks the lock completely.
- **Key derivation**: turning a weak secret (a password) or one master key into proper, separate keys, like cutting several house keys from one blank under strict rules.
- **Authentication of key exchange**: agreeing on a secret in public is easy; knowing *who* you agreed it with is the hard part.

## 2. The goals, and why encryption alone is not enough

| Goal | Question it answers | Typical tool |
|------|---------------------|--------------|
| **Confidentiality** | Can others read it? | Encryption (AES, ChaCha20) |
| **Integrity** | Was it changed? | MAC or hash plus a secret, signature |
| **Authenticity** | Who made it? | MAC (shared key) or signature (private key) |

Many people assume "encrypted" implies "safe". It does not: ciphers like the ones below are **malleable**, meaning an attacker who cannot read the data can still change it in predictable ways (section 5). Confidentiality without integrity is a half-measure, and some real attacks recover plaintext only because a system decrypts attacker-chosen ciphertext and reveals error behaviour. The rule that follows: **always use authenticated encryption, and verify before you decrypt.**

## 3. A stream cipher in plain words (teaching only)

A **stream cipher** produces a long unpredictable byte string called the **keystream** from a key and a nonce, then XORs it with the message. XOR (`^`) flips a bit where the keystream bit is 1 and leaves it alone where it is 0, so XORing twice with the same stream undoes the first XOR: `(p ^ k) ^ k = p`.

Worked example on one byte: plaintext `0100 0001` (`A`), keystream `0110 1100`; ciphertext = `0010 1101`; XOR the same keystream again and you get `0100 0001` back.

Here is a toy keystream built from SHA-256 in counter mode: block `i` is `SHA-256(key || nonce || i)`. This is for understanding only.

```python
import hashlib, hmac, secrets, os, struct, itertools, random, math

def keystream(key, nonce, n):
    """n bytes of keystream: SHA-256(key || nonce || counter), counter = 0, 1, 2, ..."""
    out = b""
    for counter in itertools.count():
        if len(out) >= n:
            break
        out += hashlib.sha256(key + nonce + struct.pack(">Q", counter)).digest()
    return out[:n]

def xor(a, b):
    return bytes(x ^ y for x, y in zip(a, b))

def toy_crypt(key, nonce, data):
    """Encrypt and decrypt are the same operation: XOR with the keystream."""
    return xor(data, keystream(key, nonce, len(data)))

key = b"k" * 32
nonce = b"nonce-0001"
pt = b"Meet me at the north gate at nine."
ct = toy_crypt(key, nonce, pt)
print(ct.hex())
# b876b97e9fe732fb1a59aef93c8d853dd8692228a0e52e9c4ca662be522659b115c5
print(toy_crypt(key, nonce, ct))
# b'Meet me at the north gate at nine.'
print(len(keystream(key, nonce, 70)))
# 70
```

The ciphertext looks random, and the round trip works. Real stream ciphers (ChaCha20, or AES in counter mode) follow exactly this shape with a much better keystream generator.

## 4. The nonce-reuse disaster

If two messages use the **same key and nonce**, they get the **same keystream** `k`. Then `c1 ^ c2 = (p1 ^ k) ^ (p2 ^ k) = p1 ^ p2`: the key cancels out and the attacker holds the XOR of the two plaintexts. English text has so much structure that this is usually enough to recover both.

```python
m1 = b"Attack the east wall at dawn, bring ropes."
m2 = b"The vault code is 4417 and the guard naps."
c1 = toy_crypt(key, nonce, m1)          # SAME key and nonce: the mistake
c2 = toy_crypt(key, nonce, m2)
print(len(m1), len(m2))
# 42 42
print(xor(c1, c2) == xor(m1, m2))
# True
```

The attacker never touched the key. Now **crib dragging**: guess a word that probably appears in one message (a "crib"), slide it along `x = c1 ^ c2`, and XOR at each offset. At the right offset the result is readable text from the *other* message; at wrong offsets it is junk.

```python
x = xor(c1, c2)
crib = b" the east "                     # a guess about message 1
for i in range(len(x) - len(crib) + 1):
    guess = xor(x[i:i + len(crib)], crib)
    if all(chr(b).isalnum() or b == 32 for b in guess):      # keep only readable-looking hits
        print(i, guess)
# 6 b'ult code i'
```

Only offset 6 survives, and it reveals `ult code i` from message 2. The attacker guesses "vault code", XORs back to learn more of message 1, and the two messages unravel word by word. With a known start such as a protocol header, one message gives away the other directly:

```python
print(xor(x[:11], b"Attack the "))       # the attacker knows (or guesses) how message 1 starts
# b'The vault c'
print(xor(x, m1))                         # if all of one plaintext is known, the other falls out
# b'The vault code is 4417 and the guard naps.'
```

**The rule:** a (key, nonce) pair must never encrypt two different messages. This is not a theoretical worry: nonce reuse has broken real deployments of several protocols, which is why section 7 spends time on how to choose nonces safely.

## 5. Malleability: changing a message without the key

With a stream cipher, flipping ciphertext bit `j` flips plaintext bit `j` after decryption and changes nothing else. If the attacker knows or guesses the message format, they can edit it precisely.

```python
order = b"PAY BOB   100 EUR"
c = toy_crypt(key, b"n-order-1", order)
off = order.index(b"100")                          # attacker knows where the amount sits
delta = xor(b"100", b"900")                        # difference between old and new amount
forged = bytearray(c)
for j, d in enumerate(delta):
    forged[off + j] ^= d                           # edit the ciphertext only
print(toy_crypt(key, b"n-order-1", bytes(forged)))  # the receiver decrypts happily
# b'PAY BOB   900 EUR'
```

The amount changed from 100 to 900 with no key and no error. Encryption gave confidentiality and zero integrity. The fix is an authentication tag that the attacker cannot recompute.

## 6. The fix: encrypt-then-MAC

Compute a **MAC** (here HMAC-SHA256) over everything the receiver depends on: the **nonce**, the **associated data** (header fields that stay readable but must not be altered, such as a user id or message number), and the **ciphertext**. The receiver recomputes the tag and compares with `hmac.compare_digest` **before decrypting**. Use two separate keys for encryption and MAC, derived from one master key (more in section 9).

```python
def derive(master, label):
    return hmac.new(master, label, hashlib.sha256).digest()

def seal(master, nonce, plaintext, aad=b""):
    k_enc, k_mac = derive(master, b"enc"), derive(master, b"mac")
    ct = toy_crypt(k_enc, nonce, plaintext)
    body = struct.pack(">Q", len(aad)) + aad + nonce + ct      # length prefix: aad/ct boundary is unambiguous
    tag = hmac.new(k_mac, body, hashlib.sha256).digest()
    return nonce + ct + tag

def open_(master, blob, aad=b"", nonce_len=12):
    if len(blob) < nonce_len + 32:
        raise ValueError("message too short")
    nonce, ct, tag = blob[:nonce_len], blob[nonce_len:-32], blob[-32:]
    k_enc, k_mac = derive(master, b"enc"), derive(master, b"mac")
    body = struct.pack(">Q", len(aad)) + aad + nonce + ct
    expected = hmac.new(k_mac, body, hashlib.sha256).digest()
    if not hmac.compare_digest(tag, expected):                 # verify FIRST, in constant time
        raise ValueError("authentication failed")
    return toy_crypt(k_enc, nonce, ct)

master = bytes(range(32))
n12 = bytes(12)
blob = seal(master, n12, b"PAY BOB   100 EUR", aad=b"user=alice;msg=1")
print(len(blob))
# 61
print(open_(master, blob, aad=b"user=alice;msg=1"))
# b'PAY BOB   100 EUR'
```

Now attack it four ways. Every one is rejected, and the plaintext is never produced.

```python
def attempt(label, fn):
    try:
        print(label, fn())
    except ValueError as e:
        print(label, "rejected:", e)

bad = bytearray(blob); bad[12 + 11] ^= 1                       # flip one ciphertext bit
attempt("tamper", lambda: open_(master, bytes(bad), aad=b"user=alice;msg=1"))
# tamper rejected: authentication failed
attempt("wrong key", lambda: open_(bytes(32), blob, aad=b"user=alice;msg=1"))
# wrong key rejected: authentication failed
attempt("truncated", lambda: open_(master, blob[:-5], aad=b"user=alice;msg=1"))
# truncated rejected: authentication failed
attempt("short", lambda: open_(master, blob[:20], aad=b"user=alice;msg=1"))
# short rejected: message too short
attempt("aad swapped", lambda: open_(master, blob, aad=b"user=alice;msg=2"))
# aad swapped rejected: authentication failed
```

Why the order matters: **MAC the ciphertext (encrypt-then-MAC)** so garbage is rejected before any decryption code runs. Designs that decrypt first and check later have repeatedly leaked information through error messages and timing. The `compare_digest` call is the constant-time comparison from the [TLS lab](../../07-networking/tls-security/01-cryptography-and-tls-lab.md).

## 7. What AEAD packages, and why nonces are tricky

An **AEAD** (authenticated encryption with associated data) cipher bundles what we just built into one primitive with one call: `encrypt(key, nonce, plaintext, associated_data) -> ciphertext_with_tag` and `decrypt(key, nonce, ciphertext_with_tag, associated_data)`, which raises an error if anything was altered. The two you will meet constantly are **AES-GCM** and **ChaCha20-Poly1305**; TLS 1.3 uses AEAD ciphers only. Their advantage over our hand-built version is not only speed: experts have analysed the exact construction, and misuse resistance is designed in.

The catch is the same as before: **the nonce must never repeat under one key**, and for GCM a repeat is catastrophic (it can leak the authentication key as well). The standard nonce is **96 bits**. Two ways to produce it:

- **Counter**: 1, 2, 3, ... Never repeats, but you must never lose or rewind the counter (think crashes, restored backups, several servers sharing a key). Fine for a single sender with durable state.
- **Random**: pick 96 random bits per message. No state, but the **birthday paradox** applies: with `N = 2^96` possible nonces, the chance of any repeat among `n` messages is about `1 - exp(-n^2 / 2N)`. Solving for `n` at collision probability `p` gives `n ≈ sqrt(2 N ln(1/(1-p)))`.

```python
N = 2**96
for p in (2**-32, 0.5):
    n = math.sqrt(2 * N * math.log(1 / (1 - p)))
    print(p, n, math.log2(n))
# 2.3283064365386963e-10 6074000999.598546 32.49999999991602
# 0.5 331411458666436.2 48.23561681352755
```

Reading the output: a collision probability of `2^-32` (about one in four billion) is reached after roughly 6 billion messages under one key, i.e. about `2^32.5`. A coin-flip chance arrives near `2^48` messages. Mitigation 1: **rotate the key** well before that (limits often quoted for AES-GCM with random nonces are around `2^32` messages per key, matching the first line). Mitigation 2: use a construction with a **larger nonce**, such as **XChaCha20-Poly1305** (192-bit nonce), where random nonces are safe in practice:

```python
N = 2**192
n = math.sqrt(2 * N * math.log(1 / (1 - 2**-32)))
print(math.log2(n))
# 80.49999999991603
```

At `2^-32` risk you would need about `2^80.5` messages, which is beyond any real workload. Mitigation 3: **nonce-misuse-resistant** modes such as **AES-GCM-SIV** (the "SIV" family), where accidentally repeating a nonce leaks only that the two messages were identical rather than destroying security. When in doubt, use a library whose API generates the nonce for you (libsodium's `SecretBox`, Fernet).

## 8. Key derivation

### Why a password is not a key

A key must be a long, uniformly random bit string (for example 256 random bits). A password is short, structured and guessable: `hunter2` has a tiny fraction of the entropy of a random 256-bit key, so an attacker just tries likely passwords. Never pass a password directly as a key. Instead run it through a **password-based key derivation function (KDF)** that is deliberately **slow** (and ideally memory-hungry) and uses a unique random **salt**, so each guess is expensive and precomputed tables are useless. The standard library offers `hashlib.scrypt` and `hashlib.pbkdf2_hmac`.

```python
pw = b"hunter2"
salt = bytes.fromhex("00112233445566778899aabbccddeeff")      # real code: os.urandom(16), stored beside the ciphertext
k1 = hashlib.scrypt(pw, salt=salt, n=2**12, r=8, p=1, dklen=32)
k2 = hashlib.scrypt(pw, salt=salt, n=2**12, r=8, p=1, dklen=32)
k3 = hashlib.scrypt(pw, salt=bytes(16), n=2**12, r=8, p=1, dklen=32)
print(k1.hex())
# 9c4a3b8c0a09519fedb2ab5351aa96f25d7de74c9ad06e4c6bc8d6e66dbdfa19
print(k1 == k2, k1 == k3)
# True False
print(hashlib.pbkdf2_hmac("sha256", pw, salt, 1000, 32).hex())
# 7565f4d66ef6cfaafc300808e5b75c36c3201244948697acfbd349ae21c10d63
```

Same password and salt give the same key (so you can derive it again at login); a different salt gives an unrelated key. The cost settings here (`n=2**12`, 1000 iterations) are **deliberately low so the demo runs instantly**. Real systems use much higher costs, tuned so one derivation takes a noticeable fraction of a second on your hardware: guidance in recent years has been of the order of hundreds of thousands of PBKDF2-HMAC-SHA256 iterations, or scrypt with `n` around `2**15` to `2**17`, or Argon2id with tens of megabytes of memory. Check current OWASP guidance rather than copying these numbers. For stored login passwords see the [authentication lesson](../authentication/README.md).

### HKDF: from one good secret to many good keys

If you already have a high-entropy secret (a master key, a Diffie-Hellman result) you do not need a slow KDF. You need a fast, well-defined way to **extract** a clean uniform key and **expand** it into as many keys as you like. That is **HKDF** (RFC 5869), built from HMAC:

1. **Extract:** `PRK = HMAC(salt, IKM)` concentrates the entropy of the input keying material into a fixed-size pseudorandom key.
2. **Expand:** `T(1) = HMAC(PRK, info || 0x01)`, `T(2) = HMAC(PRK, T(1) || info || 0x02)`, ... then concatenate and cut to length `L`. The `info` string says what the key is for.

```python
def hkdf_extract(salt, ikm):
    if not salt:
        salt = bytes(32)                      # RFC 5869: empty salt means HashLen zero bytes
    return hmac.new(salt, ikm, hashlib.sha256).digest()

def hkdf_expand(prk, info, length):
    okm, t = b"", b""
    for i in range(1, -(-length // 32) + 1):  # ceil(length / 32) blocks
        t = hmac.new(prk, t + info + bytes([i]), hashlib.sha256).digest()
        okm += t
    return okm[:length]

def hkdf(ikm, salt, info, length):
    return hkdf_expand(hkdf_extract(salt, ikm), info, length)

# RFC 5869, test case 1
ikm = bytes([0x0b]) * 22
salt = bytes.fromhex("000102030405060708090a0b0c")
info = bytes.fromhex("f0f1f2f3f4f5f6f7f8f9")
prk = hkdf_extract(salt, ikm)
print(prk.hex())
# 077709362c2e32df0ddc3f0dc47bba6390b6c73bb50f9c3122ec844ad7c2b3e5
okm = hkdf_expand(prk, info, 42)
print(okm.hex())
# 3cb25f25faacd57a90434f64d0362f2a2d2d0a90cf1a5a4c5db02d56ecc4c5bf34007208d5b887185865
expected = "3cb25f25faacd57a90434f64d0362f2a2d2d0a90cf1a5a4c5db02d56ecc4c5bf34007208d5b887185865"
print(okm.hex() == expected)
# True
```

Matching the published test vector is how you know a hand-written primitive is right; it does **not** make it safe to ship (no side-channel review, no audit). Real code uses a library implementation.

## 9. Key separation, envelope encryption and rotation

**Key separation:** never use one key for two jobs. If the same key encrypts and authenticates, or serves two different features, a weakness in one use can compromise the other. Derive a distinct **subkey per purpose** from one master key by changing the `info` label:

```python
m = bytes(range(32))
for lab in (b"app/v1/encryption", b"app/v1/mac", b"app/v1/cookies"):
    print(lab, hkdf(m, b"", lab, 32).hex()[:16])
# b'app/v1/encryption' 433f432bc1201e05
# b'app/v1/mac' aaa44dc1356ef6de
# b'app/v1/cookies' 89bb93b4fcb7c308
```

**Envelope encryption** solves a scaling problem. Encrypting a terabyte database with one master key means re-encrypting a terabyte on every key change, and the master key is exposed constantly. Instead:

- Each record (or file) gets its own random **data key (DEK)** that encrypts the data.
- A **master key (KEK, key-encryption key)**, held in a key-management service or hardware module, encrypts ("wraps") each DEK. The wrapped DEK is stored next to the data.
- To read: unwrap the DEK with the KEK, then decrypt the data.
- **To rotate the master key:** unwrap each small DEK with the old KEK and wrap it with the new one. The bulk data is not touched.

```python
rng = random.Random(2024)                       # DEMO ONLY, deterministic; real code: secrets.token_bytes(32)
kek1 = hkdf(master, b"", b"kek/v1", 32)
kek2 = hkdf(master, b"", b"kek/v2", 32)

dek = rng.randbytes(32)                         # the per-record data key
record = seal(dek, bytes(12), b"card ending 4242", aad=b"rec-17")
wrapped = seal(kek1, bytes([1]) * 12, dek, aad=b"rec-17")
print(len(wrapped), len(record))
# 76 60
print(open_(open_(kek1, wrapped, b"rec-17"), record, b"rec-17"))
# b'card ending 4242'

# rotation: only the 32-byte DEK is re-wrapped; `record` is not re-encrypted
rewrapped = seal(kek2, bytes([2]) * 12, open_(kek1, wrapped, b"rec-17"), aad=b"rec-17")
print(open_(open_(kek2, rewrapped, b"rec-17"), record, b"rec-17"))
# b'card ending 4242'
attempt("old kek", lambda: open_(kek1, rewrapped, b"rec-17"))
# old kek rejected: authentication failed
```

Note the record id `rec-17` is used as associated data: a wrapped key copied onto a different record fails to open. Cloud key-management services work this way, and it also gives a small blast radius: leaking one DEK exposes one record, not everything.

## 10. Randomness: `secrets`, not `random`

Keys, nonces, salts and tokens must be unpredictable. Python's `random` module uses a **Mersenne Twister**, a fast generator for simulations whose entire internal state can, in principle, be reconstructed from a few hundred consecutive outputs, after which all future outputs are predictable. Seeding makes it fully deterministic:

```python
a = random.Random(7); b = random.Random(7)
print([a.randrange(100) for _ in range(5)], [b.randrange(100) for _ in range(5)])
# [41, 19, 50, 83, 6] [41, 19, 50, 83, 6]
print(len(secrets.token_bytes(16)), len(secrets.token_hex(16)))
# 16 32
```

Two generators with the same seed produce the same "random" numbers, which is great for reproducible tests and fatal for secrets. `secrets` (and `os.urandom`) read from the operating system's cryptographically secure source. Rule: **if an attacker guessing it would hurt, use `secrets`.**

## 11. Asymmetric basics: key exchange and signatures

The [TLS lab](../../07-networking/tls-security/01-cryptography-and-tls-lab.md) covers asymmetric cryptography in depth; here is the part that matters for applied work. Asymmetric systems give two things symmetric ones cannot:

- **Key exchange (Diffie-Hellman, X25519):** two parties who share no secret agree on a shared secret over an open channel. Feed that secret to HKDF to get symmetric keys.
- **Signatures (Ed25519, ECDSA, RSA-PSS):** the holder of a private key proves a message came from them, and anyone with the public key can verify. Unlike a MAC, the verifier cannot forge.

A toy Diffie-Hellman with tiny numbers (real systems use 255-bit elliptic curves or 2048-bit primes), and both sides turning the secret into a key:

```python
p, g = 23, 5
a_, b_ = 6, 15                                    # private values, never sent
A, B = pow(g, a_, p), pow(g, b_, p)               # public values that cross the network
print(A, B, pow(B, a_, p), pow(A, b_, p))
# 8 19 2 2
secret = pow(B, a_, p)
print(hkdf(bytes([secret]), b"", b"session key", 16).hex())
# ed42979f4d45adb7ded03676de60c728
```

Both ends compute the same shared secret (2) and derive the same key. But nothing here says **who** is at the other end. A **man-in-the-middle (MITM)** Mallory simply runs two separate exchanges:

```python
m_ = 9                                            # Mallory's private value
M = pow(g, m_, p)                                 # she sends M to BOTH sides instead of A and B
alice_key, bob_key = pow(M, a_, p), pow(M, b_, p)
print(M, alice_key, bob_key, pow(A, m_, p), pow(B, m_, p))
# 11 9 10 9 10
```

Alice believes she shares `9` with Bob, but she shares it with Mallory, who also computed `pow(A, m_, p) = 9`. Bob shares `10` with Mallory. Mallory decrypts, reads or edits, and re-encrypts every message; neither side sees an error. The cure is to **authenticate the exchange**: sign the public values with a long-term key whose public half you already trust (that is what certificates provide in TLS), or tag them with a pre-shared key:

```python
psk = b"preshared-or-signed"                      # stand-in for a trusted signing key
tagA = hmac.new(psk, bytes([A]), hashlib.sha256).digest()      # Alice sends A with this tag
print(hmac.compare_digest(tagA, hmac.new(psk, bytes([M]), hashlib.sha256).digest()))
# False
```

Bob checks the tag on whatever arrives; Mallory's substituted `M` cannot carry a valid tag, so the check fails and Bob aborts. In TLS, the server signs its handshake with the key in its certificate, which the browser checks against trusted certificate authorities.

## 12. Which tool for which job

| Tool | Key? | Gives you | Use it for | Do not use it for |
|------|------|-----------|-----------|-------------------|
| **Hash** (SHA-256) | none | fingerprint of data | checksums, content ids, building blocks | proving who sent data (anyone can recompute) |
| **MAC** (HMAC-SHA256) | shared secret | integrity and authenticity between key holders | signed cookies, webhooks, API request signing | proving to a third party who signed (both sides can make tags) |
| **Signature** (Ed25519) | private to sign, public to verify | integrity, authenticity, non-repudiation | software updates, certificates, JWT with public keys | bulk data (slow, and data is not hidden) |
| **Encryption** (AES-GCM, ChaCha20-Poly1305) | shared secret | confidentiality (and integrity if AEAD) | data at rest and in transit | passwords (use a slow password hash) |
| **Password hash / KDF** (scrypt, Argon2id) | salt | slow, salted derivation | storing passwords, deriving keys from passwords | high-entropy keys (HKDF is enough) |

## 13. Do not roll your own crypto: the real rules

Everything in this lesson is deliberately simple, and still hides traps (length prefixes, nonce management, key separation, constant-time code, side channels). The practical rules:

1. **Use vetted libraries and high-level APIs.** In Python: PyNaCl (libsodium: `SecretBox`, `SealedBox`, `Box`), or the `cryptography` package (`Fernet` for simple symmetric needs; `AESGCM`, `ChaCha20Poly1305`, `Ed25519PrivateKey`, `HKDF`, `Scrypt`). Prefer the API that makes the choices for you.
2. **Never reuse a nonce** under one key; prefer libraries that generate it, or large random nonces (XChaCha20), or nonce-misuse-resistant modes.
3. **Never invent protocols.** Composing good primitives into a new handshake is where experts still make mistakes. Use TLS 1.3 (or TLS 1.2 with modern settings), SSH, Noise-based protocols or similar designs that have been reviewed.
4. **Authenticate everything**: AEAD, not bare encryption; authenticated key exchange, not bare Diffie-Hellman; verify before you decrypt.
5. **Keep keys out of code and Git**, separate them by purpose, rotate them, and prefer a key-management service. See [secrets and supply chain](../secrets-and-supply-chain/README.md).
6. **Check protocol versions** and disable legacy ones: current guidance is TLS 1.2 minimum and TLS 1.3 preferred; SSL and TLS 1.0/1.1 are retired.
7. **Post-quantum:** a large enough quantum computer would break RSA and elliptic-curve key exchange and signatures, while symmetric ciphers and hashes are affected much less (larger key sizes suffice). Standards bodies have been standardising post-quantum algorithms, and some TLS deployments already combine a classical and a post-quantum key exchange; check current library support instead of building your own.

## 14. Common mistakes

- Encrypting without authenticating (CBC or CTR alone, or the stream cipher above) and trusting the result.
- Reusing a (key, nonce) pair: counter reset after a crash, a hard-coded "initial vector", two servers sharing a key and a counter.
- Decrypting first and verifying afterwards (or returning different errors for bad padding and bad tag).
- Using a password, or a plain `sha256(password)`, as an encryption key.
- Comparing tags or tokens with `==` instead of `hmac.compare_digest`.
- One key for everything instead of separated subkeys.
- Forgetting associated data, so a valid ciphertext can be replayed in another context (another user, record or message number).
- Using `random` for keys, nonces, salts or tokens.
- Running unauthenticated Diffie-Hellman and calling it secure.
- Hard-coding keys in source, or never planning how to rotate them.

## 15. Two real-world examples

**Example 1: A "secure" message queue that could be edited.** A team encrypts messages with a stream-style cipher so the broker operator cannot read them, and assumes that is enough. A compromised broker cannot read the payload but can flip bytes at known positions: a field such as `"priority":"low"` or an amount can be changed because the format is predictable, and the consumer decrypts it without complaint. Moving to AEAD with the queue name and message id as associated data makes edits, truncation and replay into a different queue fail loudly.

**Example 2: A nonce counter that went backwards.** A service encrypts records with AES-GCM using a counter nonce stored in memory. After a crash it restarts from zero and reuses nonces under the same key; separately, a second instance was started with the same key and the same counter. With GCM that is the worst case: it can expose plaintext relationships and let an attacker forge messages. The fixes are a random nonce per message with a key-usage limit, a per-instance key or nonce prefix, or switching to an AEAD with a 192-bit nonce or a nonce-misuse-resistant mode.

## 16. Practice

1. With a **64-bit** random nonce, roughly how many messages under one key give a one-in-a-million chance of a repeated nonce? Compare with the 96-bit case in section 7.
2. You intercept `c1` and `c2` encrypted with the same key and nonce, and you know `m1`. Recover `m2` using the variables from section 4.
3. Write a nonce generator that counts up (12 bytes, big endian) and use it to seal the same plaintext twice. Why do the two blobs differ even though the plaintext is the same?
4. Use `hkdf` to derive a 64-byte output (two SHA-256 blocks). Check that its first 32 bytes equal the 32-byte output for the same inputs.
5. Show with `pbkdf2_hmac` that the same password with two different salts gives different keys. Why does that help against precomputed tables?
6. Do a Diffie-Hellman exchange with `p = 47`, `g = 5`, `a = 7`, `b = 11`. Verify both sides agree.
7. Why is the associated data included in the MAC but not encrypted?
8. Why is `hashlib.sha256(password).digest()` a poor way to get an AES key from a password?

<details>
<summary>Solutions</summary>

1. Use `n ≈ sqrt(2 N p)` with `N = 2**64` and `p = 1e-6`. That is only about six million messages, tiny compared with the 96-bit case, which reaches a far smaller `2^-32` risk after billions of messages. Short random nonces are unsafe at scale.
   ```python
   n = math.sqrt(2 * 2**64 * 1e-6)
   print(round(n))
   # 6074001
   ```
2. XOR the ciphertexts to cancel the keystream, then XOR out the known plaintext.
   ```python
   print(xor(xor(c1, c2), m1))
   # b'The vault code is 4417 and the guard naps.'
   ```
3. Each call gets a fresh nonce, so the keystream, ciphertext and tag all differ; an observer cannot even tell that the plaintexts match.
   ```python
   class NonceCounter:
       def __init__(self):
           self.n = 0
       def next(self):
           self.n += 1
           return self.n.to_bytes(12, "big")

   nc = NonceCounter()
   b1 = seal(master, nc.next(), b"one"); b2 = seal(master, nc.next(), b"one")
   print(b1[:12].hex(), b2[:12].hex(), b1 == b2)
   # 000000000000000000000001 000000000000000000000002 False
   ```
   (A real implementation must persist the counter safely, or use random nonces instead.)
4. HKDF-Expand computes blocks in sequence, so the longer output starts with the shorter one.
   ```python
   long = hkdf(m, b"", b"two blocks", 64)
   print(len(long), long[:32] == hkdf(m, b"", b"two blocks", 32))
   # 64 True
   ```
5. ```python
   k_a = hashlib.pbkdf2_hmac("sha256", pw, bytes(16), 1000, 32)
   k_b = hashlib.pbkdf2_hmac("sha256", pw, bytes([1]) * 16, 1000, 32)
   print(k_a.hex()[:16], k_b.hex()[:16], k_a == k_b)
   # 248d16183c630924 1f4360ed6979dcb0 False
   ```
   A table of precomputed results for common passwords would have to be rebuilt for every salt, so an attacker must pay the full slow cost per salt and per guess.
6. `A = 5^7 mod 47 = 11`, `B = 5^11 mod 47 = 13`; both compute `39`.
   ```python
   pp, gg, aa, bb = 47, 5, 7, 11
   print(pow(gg, aa, pp), pow(gg, bb, pp), pow(pow(gg, bb, pp), aa, pp), pow(pow(gg, aa, pp), bb, pp))
   # 11 13 39 39
   ```
7. Associated data is information the receiver needs in the clear (a user id, a header, a message number), but which must not be changed or moved to another context. Authenticating it binds the ciphertext to that context without hiding it.
8. A fast unsalted hash lets an attacker test billions of password guesses per second and reuse tables across users. Use a salted, slow KDF (scrypt, Argon2id, PBKDF2 with a high iteration count) to derive the key.

</details>

## 17. Check yourself

1. Name the three goals of cryptography and one tool for each.
2. What happens to two ciphertexts made with the same key and nonce in a stream cipher?
3. Why can an attacker change an encrypted bank amount without the key, and what stops it?
4. In encrypt-then-MAC, what does the MAC cover, and why verify before decrypting?
5. What does AEAD add compared with a plain cipher, and what is "associated data" for?
6. Why are 96-bit random nonces limited, and name two ways out.
7. When do you use HKDF and when a password KDF such as scrypt?
8. Why is unauthenticated Diffie-Hellman not secure against an active attacker?

<details>
<summary>Answers</summary>

1. Confidentiality (encryption), integrity (MAC or signature), authenticity (MAC with a shared key, or a signature with a private key).
2. They share a keystream, so `c1 ^ c2 = p1 ^ p2`; the key cancels and the plaintexts can often be recovered, for example by crib dragging.
3. Stream ciphers are malleable: flipping a ciphertext bit flips the same plaintext bit. An authentication tag (MAC or AEAD) that the attacker cannot recompute makes any change fail verification.
4. The MAC covers the nonce, the associated data and the ciphertext. Verifying first means forged or corrupted input is rejected before any decryption code runs, avoiding leaks through errors and timing.
5. AEAD gives confidentiality and integrity in one vetted API. Associated data is plaintext context (ids, headers) that is authenticated but not encrypted, binding the message to its context.
6. Random 96-bit nonces collide with meaningful probability after about `2^32` to `2^48` messages (birthday bound). Ways out: counters with durable state, rotating keys, XChaCha20 with a 192-bit nonce, or nonce-misuse-resistant modes such as AES-GCM-SIV.
7. HKDF when the input is already a high-entropy secret (a master key, a Diffie-Hellman result) and you need several purpose-specific keys. A slow, salted KDF when the input is a low-entropy password.
8. Nothing proves whose public value you received, so a man in the middle can run one exchange with each side and relay everything. Signing or otherwise authenticating the exchange (certificates in TLS) prevents it.

</details>

[Back to Security](../README.md)
