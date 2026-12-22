# MACs, AEAD and Nonce Management: Encrypt, Authenticate, Verify First

**Prerequisites:** [stream ciphers, nonces and malleability](01-stream-ciphers-nonces-and-malleability.md) (why bare encryption is malleable and why nonces must not repeat), [cryptography and TLS lab](../../07-networking/tls-security/01-cryptography-and-tls-lab.md) (hashes, HMAC, constant-time comparison). **You will learn:** what a **MAC** and **HMAC** are (built by hand and checked against the library), **encrypt-then-MAC** with length-prefixed **associated data** verified before decrypting, a table of tamper, wrong-key, truncation and swapped-AAD rejections, what **AEAD** (AES-GCM, ChaCha20-Poly1305) packages, the **birthday-bound** arithmetic for random nonces versus counters, 192-bit nonces and **SIV**, which tool to pick (hash, MAC, signature, encryption), and a checklist for using a vetted AEAD API.

> **Warning: never use home-made cryptography in real systems.** Everything below is written to be understood and then thrown away. Real code uses a vetted library: libsodium through PyNaCl, or the `cryptography` package (`AESGCM`, `ChaCha20Poly1305`, `Fernet`). Neither is in the standard library, so this page uses only `hashlib`, `hmac`, `struct`, `math` and a seeded `random.Random` for reproducible demos. Real code takes keys and nonces from `secrets` or `os.urandom`.

## 1. In plain words

Encryption is the lock on the box. A **MAC** (message authentication code) is the tamper-evident seal: a short **tag** computed from the message and a secret key. Only someone holding the key can make a valid tag, so a receiver who recomputes the tag and finds a match knows the message is unchanged and came from a key holder.

**Authenticated encryption with associated data (AEAD)** packages the lock and the seal in one call, so you cannot forget the seal or apply it in the wrong order. The seal also covers a few labels written on the outside of the box (the **associated data**: a user id, a message number) that stay readable but cannot be altered or moved to another box.

Three rules run through the page: **verify before you decrypt**, **never repeat a nonce**, and **let a vetted library make the decisions**.

## 2. MACs and HMAC

A MAC is a function `tag = MAC(key, message)`. Two properties matter: nobody without the key can compute a valid tag for a new message, and changing any bit of the message changes the tag unpredictably. The standard construction is **HMAC** (RFC 2104), which wraps a hash function with two key-derived pads:

`HMAC(K, m) = H((K' xor opad) || H((K' xor ipad) || m))`

where `K'` is the key padded with zeros to the hash block size (64 bytes for SHA-256; a longer key is hashed first), `ipad` is the byte `0x36` repeated and `opad` is `0x5c` repeated. Here it is built by hand and compared with the standard library:

```python
import hashlib, hmac, itertools, math, random, struct

def hmac_manual(key, msg, h=hashlib.sha256, block=64):
    if len(key) > block:
        key = h(key).digest()
    key = key.ljust(block, b"\x00")
    ipad = bytes(b ^ 0x36 for b in key)
    opad = bytes(b ^ 0x5c for b in key)
    return h(opad + h(ipad + msg).digest()).digest()

k = bytes([0x0b]) * 20                       # RFC 4231, test case 1
print(hmac_manual(k, b"Hi There").hex())
# b0344c61d8db38535ca8afceaf0bf12b881dc200c9833da726e9376c2e32cff7
print(hmac_manual(k, b"Hi There") == hmac.new(k, b"Hi There", hashlib.sha256).digest())
# True
print(hmac_manual(b"x" * 100, b"m") == hmac.new(b"x" * 100, b"m", hashlib.sha256).digest())
# True
```

The first line is the published test vector for that key and message. Why not simply `SHA-256(key || message)`? Because SHA-256 (like SHA-512 and the older MD5 and SHA-1, though not SHA-3) can be **extended**: someone who knows `H(key || m)` and the length of the key can compute `H(key || m || padding || extra)` without knowing the key. HMAC's nested design avoids this. The two constructions give different values:

```python
print(hashlib.sha256(k + b"Hi There").hexdigest() == hmac.new(k, b"Hi There", hashlib.sha256).hexdigest())
# False
```

Always use `hmac` and compare tags with `hmac.compare_digest`, which takes the same time whether the first byte or the last byte differs. An ordinary `==` can stop at the first difference, and that kind of early exit in an HMAC check was reported as exploitable in Google's Keyczar library in 2009.

## 3. Encrypt-then-MAC with associated data

The safe composition is **encrypt-then-MAC**: encrypt first, then MAC everything the receiver relies on, namely the **nonce**, the **associated data (AAD)** and the **ciphertext**. The receiver checks the tag **before** doing anything else with the ciphertext. Use **two separate keys**, derived from one master key.

One detail trips up many designs: when you MAC several fields, join them unambiguously. Without a length prefix, the byte string `aad || ciphertext` is the same for different splits, so a tag computed for one split verifies for another:

```python
def naive_tag(key, aad, ct):
    return hmac.new(key, aad + ct, hashlib.sha256).hexdigest()[:16]

def good_tag(key, aad, ct):
    return hmac.new(key, struct.pack(">Q", len(aad)) + aad + ct, hashlib.sha256).hexdigest()[:16]

mk = b"m" * 32
print(naive_tag(mk, b"user=al", b"ice;msg=1"), naive_tag(mk, b"user=alice", b";msg=1"))
# bbfb4bc3aebb2675 bbfb4bc3aebb2675
print(good_tag(mk, b"user=al", b"ice;msg=1"), good_tag(mk, b"user=alice", b";msg=1"))
# 79fdbe5497e232e5 8e2c3b03a153ca1f
```

The naive tags are equal, so moving bytes between the AAD and the ciphertext goes unnoticed; the length-prefixed tags differ. Now the full construction, using the stream cipher from the previous lesson as the toy cipher:

```python
def keystream(key, nonce, n):
    out = b""
    for counter in itertools.count():
        if len(out) >= n:
            break
        out += hashlib.sha256(key + nonce + struct.pack(">Q", counter)).digest()
    return out[:n]

def xor(a, b):
    return bytes(x ^ y for x, y in zip(a, b))

def toy_crypt(key, nonce, data):
    return xor(data, keystream(key, nonce, len(data)))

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
aad = b"user=alice;msg=1"
blob = seal(master, n12, b"PAY BOB   100 EUR", aad=aad)
print(len(blob), open_(master, blob, aad))
# 61 b'PAY BOB   100 EUR'
```

The blob is 61 bytes: 12 nonce, 17 ciphertext and 32 tag. Now attack it. Every attempt must be rejected and the plaintext must never be produced:

```python
def attempt(label, fn):
    try:
        print(label, fn())
    except ValueError as e:
        print(label, "rejected:", e)

def flip(data, i):
    data = bytearray(data)
    data[i] ^= 1
    return bytes(data)

attempt("tamper ciphertext", lambda: open_(master, flip(blob, 12 + 11), aad))
# tamper ciphertext rejected: authentication failed
attempt("tamper nonce", lambda: open_(master, flip(blob, 0), aad))
# tamper nonce rejected: authentication failed
attempt("tamper tag", lambda: open_(master, flip(blob, len(blob) - 1), aad))
# tamper tag rejected: authentication failed
attempt("wrong key", lambda: open_(bytes(32), blob, aad))
# wrong key rejected: authentication failed
attempt("truncated", lambda: open_(master, blob[:-5], aad))
# truncated rejected: authentication failed
attempt("extended", lambda: open_(master, blob + b"\x00", aad))
# extended rejected: authentication failed
attempt("too short", lambda: open_(master, blob[:20], aad))
# too short rejected: message too short
attempt("aad swapped", lambda: open_(master, blob, b"user=alice;msg=2"))
# aad swapped rejected: authentication failed
attempt("aad missing", lambda: open_(master, blob, b""))
# aad missing rejected: authentication failed
```

| Attack | Result | Why |
|--------|--------|-----|
| Flip a ciphertext, nonce or tag bit | authentication failed | the tag covers nonce, AAD and ciphertext |
| Wrong key | authentication failed | tags from another key never match |
| Truncate or extend | authentication failed | the ciphertext boundary moved, so the tag input changed |
| Shorter than nonce plus tag | message too short | rejected before any crypto, still without producing plaintext |
| Swap or drop the AAD | authentication failed | the message is bound to its context |
| Resend an unmodified blob | **accepted** | a MAC cannot detect **replay** by itself |

The last row matters: a valid message stays valid. Replay protection needs state, such as a message counter put in the AAD and checked by the receiver (practice 4).

Why the order matters: **MAC the ciphertext** so that garbage is rejected before any decryption code runs. Designs that decrypt first and check later have repeatedly leaked information through error messages and timing (the [next lesson](03-order-of-operations-and-the-padding-oracle.md) shows a working attack).

## 4. What AEAD packages

An **AEAD** cipher bundles the construction above into one primitive with one pair of calls: `encrypt(key, nonce, plaintext, associated_data)` returns ciphertext with the tag attached, and `decrypt(key, nonce, ciphertext_with_tag, associated_data)` either returns the plaintext or raises an error. The two you meet constantly are **AES-GCM** and **ChaCha20-Poly1305**; TLS 1.3 uses AEAD ciphers only. Their advantage over a hand-built version is not just speed: experts have analysed the exact construction, with constant-time implementations. The toy below has the same shape as that API:

```python
class ToyAEAD:
    """Same call shape as the AEAD classes in the `cryptography` package. Teaching only."""
    def __init__(self, key):
        self.key = key
    def encrypt(self, nonce, data, aad=b""):
        return seal(self.key, nonce, data, aad)[len(nonce):]
    def decrypt(self, nonce, data, aad=b""):
        return open_(self.key, nonce + data, aad)

aead = ToyAEAD(master)
boxed = aead.encrypt(n12, b"hello", b"hdr")
print(len(boxed), aead.decrypt(n12, boxed, b"hdr"))
# 37 b'hello'
```

With the real package the calls look like this (shown as plain text because the package is not available here):

```text
from cryptography.hazmat.primitives.ciphers.aead import AESGCM, ChaCha20Poly1305
key = AESGCM.generate_key(bit_length=256)
box = AESGCM(key)
ct = box.encrypt(nonce, b"data", b"aad")      # 12-byte nonce, tag appended to the result
box.decrypt(nonce, ct, b"aad")                # raises InvalidTag on any change
```

## 5. Nonce management: counters, random nonces, big nonces and SIV

The nonce must never repeat under one key, and for GCM a repeat is catastrophic (it can leak the authentication key as well). There are four standard strategies.

**Random nonces and the birthday bound.** With `N = 2^b` possible nonces, the chance of any repeat among `n` random messages is about `1 - exp(-n^2 / 2N)`. Solving for `n` at risk `p`: `n ≈ sqrt(2 N ln(1/(1-p)))`. The number of messages you can send before reaching a one-in-four-billion (`2^-32`) chance of a repeat:

```python
for bits in (32, 64, 96, 128, 192):
    N = 2 ** bits
    n = math.sqrt(2 * N * math.log(1 / (1 - 2 ** -32)))
    print(bits, "bit nonce: about 2^%.1f messages" % math.log2(n))
# 32 bit nonce: about 2^0.5 messages
# 64 bit nonce: about 2^16.5 messages
# 96 bit nonce: about 2^32.5 messages
# 128 bit nonce: about 2^48.5 messages
# 192 bit nonce: about 2^80.5 messages
```

For the usual 96-bit nonce, `2^32.5` is about six billion messages, which is why guidance for AES-GCM with random nonces is to limit one key to roughly `2^32` messages and then rotate. A 192-bit nonce (XChaCha20-Poly1305) pushes the same risk to `2^80.5` messages, beyond any real workload, so random nonces are safe in practice. Because the birthday paradox says collisions come far sooner than intuition expects, here is a real simulation with a deliberately small 32-bit nonce space (a seeded generator, for reproducibility):

```python
def first_collision(bits, seed):
    rng = random.Random(seed)
    seen = set()
    while True:
        v = rng.getrandbits(bits)
        if v in seen:
            return len(seen) + 1
        seen.add(v)

runs = [first_collision(32, s) for s in range(20)]
print(sorted(runs)[:5])
# [24941, 26290, 36512, 47564, 51521]
print(sum(runs) // len(runs), round(math.sqrt(math.pi / 2 * 2 ** 32)))
# 88689 82137
```

Out of `2^32` (over four billion) possible nonces, the first repeat appeared after a few tens of thousands of draws, and the average over 20 runs is close to the theoretical expectation `sqrt(pi N / 2)` printed second.

**Counters.** A counter (1, 2, 3, ...) never repeats, provided its state survives. The danger is a restored backup, a crash that loses the last value, or two servers sharing one key and one counter:

```python
used = set()
counter = 0
for _ in range(5):                     # five messages sent
    counter += 1
    used.add(counter)
snapshot = counter                     # a backup is taken here
for _ in range(3):                     # three more messages, then the machine is restored from the backup
    counter += 1
    used.add(counter)
counter = snapshot
repeats = 0
for _ in range(5):
    counter += 1
    if counter in used:
        repeats += 1
    used.add(counter)
print(repeats)
# 3
```

Three nonces were used twice under the same key. A common fix is to give each sender its own key or a unique nonce prefix, and to persist the counter before using it.

**Nonce-misuse-resistant modes (SIV).** In an **SIV** construction (synthetic initialisation vector, for example AES-GCM-SIV) the effective IV is computed from the message itself, so repeating a nonce for two different messages does not make their keystreams equal. Here is a toy SIV: the IV is the MAC tag over (AAD, nonce, plaintext), and the keystream is keyed by that tag.

```python
def siv_seal(master, nonce, pt, aad=b""):
    k_enc, k_mac = derive(master, b"siv-enc"), derive(master, b"siv-mac")
    tag = hmac.new(k_mac, struct.pack(">Q", len(aad)) + aad + nonce + pt, hashlib.sha256).digest()
    return tag + toy_crypt(k_enc, tag[:16], pt)

def siv_open(master, blob, nonce, aad=b""):
    k_enc, k_mac = derive(master, b"siv-enc"), derive(master, b"siv-mac")
    tag, ct = blob[:32], blob[32:]
    pt = toy_crypt(k_enc, tag[:16], ct)
    expected = hmac.new(k_mac, struct.pack(">Q", len(aad)) + aad + nonce + pt, hashlib.sha256).digest()
    if not hmac.compare_digest(tag, expected):
        raise ValueError("authentication failed")
    return pt

m1 = b"Attack the east wall at dawn, bring ropes."
m2 = b"The vault code is 4417 and the guard naps."
rep = bytes(12)                                            # the SAME nonce twice: a bug
e1, e2 = seal(master, rep, m1), seal(master, rep, m2)
s1, s2 = siv_seal(master, rep, m1), siv_seal(master, rep, m2)
print(xor(e1[12:-32], e2[12:-32]) == xor(m1, m2))          # encrypt-then-MAC: plaintext XOR leaks
# True
print(xor(s1[32:], s2[32:]) == xor(m1, m2))                # SIV: no leak
# False
print(siv_seal(master, rep, m1) == s1, siv_open(master, s1, rep) == m1)
# True True
```

With plain encrypt-then-MAC the repeat leaks the XOR of the plaintexts exactly as in the previous lesson. With SIV the XOR of the ciphertexts is not the XOR of the plaintexts. The price: SIV only leaks that two messages with the same (nonce, AAD) were **identical** (the third line shows equal outputs for equal inputs), and it must decrypt before it can verify. It is a safety net for mistakes, not a licence to repeat nonces.

| Strategy | Nonce size | Risk | Needs state? | When to choose |
|----------|-----------|------|--------------|----------------|
| Counter | 96 bits (typical) | none if state is durable | yes, durable | one sender, reliable storage, per-connection keys (TLS) |
| Random 96-bit | 96 bits | birthday bound near `2^32` messages per key | no | moderate volume with key rotation |
| Random 192-bit (XChaCha20) | 192 bits | negligible (`2^80`) | no | many senders, no coordination, simplest to get right |
| SIV (AES-GCM-SIV) | 96 bits | repeat leaks only equality | no | when accidental repeats are plausible |

## 6. Which tool for which job

| Tool | Key? | Gives you | Use it for | Do not use it for |
|------|------|-----------|-----------|-------------------|
| **Hash** (SHA-256) | none | fingerprint of data | checksums, content ids, building blocks | proving who sent data (anyone can recompute) |
| **MAC** (HMAC-SHA256) | shared secret | integrity and authenticity between key holders | signed cookies, webhooks, API request signing | proving to a third party who signed (both sides can make tags) |
| **Signature** (Ed25519) | private to sign, public to verify | integrity, authenticity, non-repudiation | software updates, certificates, JWT with public keys | bulk data (slow, and data is not hidden) |
| **Encryption** (AES-GCM, ChaCha20-Poly1305) | shared secret | confidentiality (and integrity if AEAD) | data at rest and in transit | passwords (use a slow password hash) |

A short demonstration of the difference between the first two rows: anyone can compute a hash, and any holder of the shared key can compute the MAC, so a MAC proves membership in the group of key holders, not which member:

```python
shared = b"shared-secret-of-alice-and-bob!!"
msg = b"transfer 100 to carol"
by_alice = hmac.new(shared, msg, hashlib.sha256).digest()
by_bob = hmac.new(shared, msg, hashlib.sha256).digest()
print(by_alice == by_bob)
# True
print(hashlib.sha256(msg).digest() == hashlib.sha256(msg).digest())
# True
```

Alice and Bob produce the same tag, so neither can prove to a judge that the other made it. Only a signature, which uses a private key held by one party, gives that property.

## 7. Rules of thumb for using a vetted AEAD API

1. **Use a high-level library** (PyNaCl `SecretBox`, `cryptography` `Fernet`, `AESGCM`, `ChaCha20Poly1305`) and never your own composition.
2. **Prefer the API that generates the nonce** for you. If you supply one, prefer a 192-bit random nonce (XChaCha20-Poly1305) over a 96-bit one.
3. **Never reuse a nonce under one key.** Plan for crashes, restored backups and several servers sharing a key.
4. **Limit data per key** (for random 96-bit nonces, stay far below `2^32` messages) and **rotate keys**.
5. **Put context in the associated data**: user id, record id, protocol version, message counter. A valid ciphertext then cannot be moved to another context.
6. **Handle failure uniformly.** One generic error for any decryption failure, no partial plaintext, no distinguishing messages or timing.
7. **Add replay protection** (counter or timestamp in the AAD plus receiver state) if replays matter; a MAC alone does not stop them.
8. **Key hygiene**: random keys from `secrets`, separate keys per purpose, never in source control, and a plan for rotation (see [secrets and supply chain](../secrets-and-supply-chain/README.md)).
9. **Do not truncate the tag** and do not turn off authentication "for speed".

## 8. Common mistakes

- Encrypt-and-MAC or MAC-then-encrypt in a home-made scheme, or decrypting before verifying.
- Comparing tags with `==` instead of `hmac.compare_digest`.
- Concatenating fields for a MAC without lengths or separators.
- Using `hashlib.sha256(key + message)` as a MAC.
- Reusing one key for encryption and authentication, or for two features.
- Reusing a nonce after a restart, or letting two instances share a key and counter.
- Using random nonces of 64 bits or fewer, or 96-bit random nonces with no key-rotation limit.
- Returning different errors for "bad padding", "bad tag" and "wrong key".
- Leaving out the associated data, so valid ciphertexts replay in another context.

## 9. Two real-world examples

Both are illustrative scenarios, not reports of specific incidents.

**Example 1: A signed link that could be re-split.** A service signs download links by computing an HMAC over `user_id + file_id` written together as one string, with no separator. The link for user `12` and file `7` signs the string `"127"`; user `1` with file `27` produces the very same string, so the first user's valid tag opens somebody else's file. The fix is an unambiguous encoding (length prefixes or a separator that cannot occur in the fields), exactly the length-prefix idea of section 3.

**Example 2: A distributed service with random 96-bit nonces.** A fleet of workers encrypts records with AES-GCM and a random 96-bit nonce under one long-lived key. As volume grows to billions of records, the birthday bound from section 5 stops being negligible, and a repeated nonce under GCM can expose the authentication key itself. The team moves to XChaCha20-Poly1305 with 192-bit random nonces (no coordination between workers needed), derives a fresh key per tenant, and rotates keys on a schedule.

## 10. Practice

1. Compute `HMAC-SHA256` of `b"order=17"` with a 100-byte key by hand using `hmac_manual`, and check it against `hmac.new`. Why does a key longer than the block size get hashed first?
2. Find a different split of `b"user=alice;msg=1"` into (AAD, ciphertext) that gives the same `naive_tag` as `(b"user=alice;", b"msg=1")`, and show that `good_tag` tells them apart.
3. How many random messages until a one-in-a-million chance of a repeat for a 128-bit nonce, and for a 64-bit nonce? (Use `n ≈ sqrt(2 N p)`.)
4. Write a `Receiver` that opens messages with `ToyAEAD`, placing a message counter in the AAD (`b"msg=" + str(counter)`), and rejects replays of an old message. Show a valid message accepted once and rejected the second time.
5. Flip every single bit of `blob` (one at a time) and count how many of the modified blobs `open_` still accepts.
6. Pick the right tool (hash, MAC, signature, AEAD) for each: (a) verifying a downloaded installer against a vendor's published value, (b) a webhook that your server must verify came from a payment provider that shares a secret with you, (c) proving to auditors that a release was approved by a named person, (d) storing a customer's card number in your database.

<details>
<summary>Solutions</summary>

1. A key longer than the block size is hashed down so it fits, and then padded with zeros; the result matches the library.
   ```python
   print(hmac_manual(b"K" * 100, b"order=17") == hmac.new(b"K" * 100, b"order=17", hashlib.sha256).digest())
   # True
   ```
2. Move one byte across the boundary: the naive concatenation is identical, the length-prefixed one is not.
   ```python
   same_naive = naive_tag(mk, b"user=alice;", b"msg=1") == naive_tag(mk, b"user=alice", b";msg=1")
   same_good = good_tag(mk, b"user=alice;", b"msg=1") == good_tag(mk, b"user=alice", b";msg=1")
   print(same_naive, same_good)
   # True False
   ```
3. ```python
   for bits in (128, 64):
       print(bits, "%.3g" % math.sqrt(2 * 2 ** bits * 1e-6))
   # 128 2.61e+16
   # 64 6.07e+06
   ```
   The 64-bit space reaches a one-in-a-million risk after only about 6 million messages, while 128 bits is far beyond any workload.
4. ```python
   class Receiver:
       def __init__(self, key):
           self.aead, self.last = ToyAEAD(key), 0
       def receive(self, nonce, boxed, counter):
           pt = self.aead.decrypt(nonce, boxed, b"msg=" + str(counter).encode())
           if counter <= self.last:
               raise ValueError("replay")
           self.last = counter
           return pt

   rx = Receiver(master)
   boxed = ToyAEAD(master).encrypt(bytes(12), b"pay 5", b"msg=1")
   print(rx.receive(bytes(12), boxed, 1))
   try:
       rx.receive(bytes(12), boxed, 1)
   except ValueError as e:
       print("rejected:", e)
   # rejected: replay
   ```
   The counter in the AAD stops an attacker relabelling an old message as a new one; the receiver's stored `last` stops resending it unchanged.
5. Every modification should be rejected.
   ```python
   accepted = 0
   for i in range(len(blob) * 8):
       bad = bytearray(blob)
       bad[i // 8] ^= 1 << (i % 8)
       try:
           open_(master, bytes(bad), aad)
           accepted += 1
       except ValueError:
           pass
   print(accepted, "of", len(blob) * 8, "bit flips accepted")
   # 0 of 488 bit flips accepted
   ```
6. (a) A **hash** (SHA-256) published by the vendor over a channel you trust, or better a **signature**, because a plain hash on the same page as the file proves nothing if the page is compromised. (b) A **MAC** (HMAC-SHA256 over the request body, compared with `compare_digest`), since both sides hold the secret. (c) A **signature**, because only the named person holds the private key and anyone can verify. (d) **AEAD encryption** (AES-GCM or ChaCha20-Poly1305) with the record id as associated data, with the key held in a key-management service.

</details>

## 11. Check yourself

1. What does a MAC give you that a hash does not, and why use HMAC rather than `sha256(key + message)`?
2. In encrypt-then-MAC, what does the tag cover, and why verify before decrypting?
3. Why must fields be length-prefixed (or otherwise unambiguously encoded) before computing a MAC?
4. What is "associated data" and what attack does it prevent?
5. Why does a MAC alone not stop replay, and what does?
6. Compare random 96-bit nonces, counters, 192-bit random nonces and SIV: one risk and one benefit each.
7. Why must the tag cover the nonce as well as the ciphertext?
8. Name three things to check when you review code that calls an AEAD API.

<details>
<summary>Answers</summary>

1. A MAC needs a secret key, so only key holders can produce a valid tag. A hash can be recomputed by anyone. HMAC's nested construction avoids the length-extension weakness of `sha256(key + message)`.
2. The nonce, the associated data and the ciphertext. Verifying first rejects forged or corrupted input before any decryption or padding code runs, so no error or timing difference can leak information.
3. Plain concatenation is ambiguous (`"user=al" + "ice"` equals `"user=" + "alice"`), so a tag computed for one split verifies for another. Length prefixes make each field's boundary part of the authenticated data.
4. Associated data is plaintext context such as a user id, record id or message number that is authenticated but not encrypted. It prevents a valid ciphertext from being moved to or replayed in another context.
5. A valid message with a valid tag stays valid, so an exact resend is accepted. Replay protection needs state: a counter or timestamp bound into the AAD and checked by the receiver.
6. Random 96-bit: stateless but a birthday risk near `2^32` messages per key. Counters: never repeat but need durable state. 192-bit random: negligible collision risk but a larger nonce and a library that supports it. SIV: a repeat leaks only equality but must decrypt before verifying and is not a licence to repeat.
7. The nonce selects the keystream. If it were not authenticated, an attacker could change it and make the receiver decrypt with a different keystream (the output would be garbage, or attacker-influenced). Covering it means any change is detected.
8. Nonce uniqueness (and what happens after a crash or on a second server), uniform error handling with no partial plaintext, and meaningful associated data (plus key separation and rotation, and a replay defence where needed).

</details>

[Back to Security](../README.md)
