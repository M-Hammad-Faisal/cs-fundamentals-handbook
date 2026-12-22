# Applied Cryptography: Exercises

These problems go with the [Applied Cryptography lesson](README.md). Try each one before opening its solution.

<details>
<summary>Setup code the solutions use (copied from the lessons)</summary>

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
# b876b97e9fe732fb1a59aef93c8d853dd8692228a0e52e9c4ca662be522659b115c5
# b'Meet me at the north gate at nine.'
# 70

m1 = b"Attack the east wall at dawn, bring ropes."
m2 = b"The vault code is 4417 and the guard naps."
c1 = toy_crypt(key, nonce, m1)          # SAME key and nonce: the mistake
c2 = toy_crypt(key, nonce, m2)
# 42 42
# True

x = xor(c1, c2)
crib = b" the east "                     # a guess about message 1
for i in range(len(x) - len(crib) + 1):
    guess = xor(x[i:i + len(crib)], crib)
    if all(chr(b).isalnum() or b == 32 for b in guess):      # keep only readable-looking hits
        print(i, guess)
# 6 b'ult code i'

# b'The vault c'
# b'The vault code is 4417 and the guard naps.'

order = b"PAY BOB   100 EUR"
c = toy_crypt(key, b"n-order-1", order)
off = order.index(b"100")                          # attacker knows where the amount sits
delta = xor(b"100", b"900")                        # difference between old and new amount
forged = bytearray(c)
for j, d in enumerate(delta):
    forged[off + j] ^= d                           # edit the ciphertext only
# b'PAY BOB   900 EUR'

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
# 61
# b'PAY BOB   100 EUR'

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

N = 2**96
for p in (2**-32, 0.5):
    n = math.sqrt(2 * N * math.log(1 / (1 - p)))
    print(p, n, math.log2(n))
# 2.3283064365386963e-10 6074000999.598546 32.49999999991602
# 0.5 331411458666436.2 48.23561681352755

N = 2**192
n = math.sqrt(2 * N * math.log(1 / (1 - 2**-32)))
# 80.49999999991603

pw = b"hunter2"
salt = bytes.fromhex("00112233445566778899aabbccddeeff")      # real code: os.urandom(16), stored beside the ciphertext
k1 = hashlib.scrypt(pw, salt=salt, n=2**12, r=8, p=1, dklen=32)
k2 = hashlib.scrypt(pw, salt=salt, n=2**12, r=8, p=1, dklen=32)
k3 = hashlib.scrypt(pw, salt=bytes(16), n=2**12, r=8, p=1, dklen=32)
# 9c4a3b8c0a09519fedb2ab5351aa96f25d7de74c9ad06e4c6bc8d6e66dbdfa19
# True False
# 7565f4d66ef6cfaafc300808e5b75c36c3201244948697acfbd349ae21c10d63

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
# 077709362c2e32df0ddc3f0dc47bba6390b6c73bb50f9c3122ec844ad7c2b3e5
okm = hkdf_expand(prk, info, 42)
# 3cb25f25faacd57a90434f64d0362f2a2d2d0a90cf1a5a4c5db02d56ecc4c5bf34007208d5b887185865
expected = "3cb25f25faacd57a90434f64d0362f2a2d2d0a90cf1a5a4c5db02d56ecc4c5bf34007208d5b887185865"
# True

m = bytes(range(32))
for lab in (b"app/v1/encryption", b"app/v1/mac", b"app/v1/cookies"):
    print(lab, hkdf(m, b"", lab, 32).hex()[:16])
# b'app/v1/encryption' 433f432bc1201e05
# b'app/v1/mac' aaa44dc1356ef6de
# b'app/v1/cookies' 89bb93b4fcb7c308

rng = random.Random(2024)                       # DEMO ONLY, deterministic; real code: secrets.token_bytes(32)
kek1 = hkdf(master, b"", b"kek/v1", 32)
kek2 = hkdf(master, b"", b"kek/v2", 32)

dek = rng.randbytes(32)                         # the per-record data key
record = seal(dek, bytes(12), b"card ending 4242", aad=b"rec-17")
wrapped = seal(kek1, bytes([1]) * 12, dek, aad=b"rec-17")
# 76 60
# b'card ending 4242'

# rotation: only the 32-byte DEK is re-wrapped; `record` is not re-encrypted
rewrapped = seal(kek2, bytes([2]) * 12, open_(kek1, wrapped, b"rec-17"), aad=b"rec-17")
# b'card ending 4242'
attempt("old kek", lambda: open_(kek1, rewrapped, b"rec-17"))
# old kek rejected: authentication failed

a = random.Random(7); b = random.Random(7)
# [41, 19, 50, 83, 6] [41, 19, 50, 83, 6]
# 16 32

p, g = 23, 5
a_, b_ = 6, 15                                    # private values, never sent
A, B = pow(g, a_, p), pow(g, b_, p)               # public values that cross the network
# 8 19 2 2
secret = pow(B, a_, p)
# ed42979f4d45adb7ded03676de60c728

m_ = 9                                            # Mallory's private value
M = pow(g, m_, p)                                 # she sends M to BOTH sides instead of A and B
alice_key, bob_key = pow(M, a_, p), pow(M, b_, p)
# 11 9 10 9 10

psk = b"preshared-or-signed"                      # stand-in for a trusted signing key
tagA = hmac.new(psk, bytes([A]), hashlib.sha256).digest()      # Alice sends A with this tag
# False
```

</details>

## Problems

### Applied Cryptography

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

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Applied Cryptography](01-aead-key-derivation-and-nonces.md)
