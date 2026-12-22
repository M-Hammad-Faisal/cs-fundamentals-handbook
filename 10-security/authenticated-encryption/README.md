# Authenticated Encryption: Ciphers, Nonces and MACs

Encryption hides a message; it does not stop anyone changing it. This topic explains why encryption alone is not enough, how stream and block ciphers behave, why nonces must never repeat, how a MAC adds integrity, and how authenticated encryption (AEAD) packages both safely. All home-made primitives are labelled teaching-only: real code uses a vetted library.

## Detailed lessons

- [Stream ciphers, nonces and malleability](01-stream-ciphers-nonces-and-malleability.md): a toy stream cipher, ECB pattern leaks, nonce reuse and crib dragging, bit-flip forgery of a bank amount
- [MACs, AEAD and nonce management](02-macs-aead-and-nonce-management.md): HMAC by hand, encrypt-then-MAC with associated data, a tamper table, birthday-bound arithmetic, counters, 192-bit nonces and SIV
- [Order of operations and the padding oracle](03-order-of-operations-and-the-padding-oracle.md): MAC-then-encrypt versus encrypt-and-MAC, CBC mode, a simulated padding oracle, CBC versus CTR versus GCM

The rest of this page is the concept overview and quick reference.

## 1. The concept: three goals, one package

| Goal | Question it answers | Tool |
|------|---------------------|------|
| **Confidentiality** | Can others read it? | Encryption (AES, ChaCha20) |
| **Integrity** | Was it changed? | MAC or signature |
| **Authenticity** | Who made it? | MAC (shared key) or signature (private key) |

Analogy: a letter in a locked box. The lock (encryption) keeps strangers from reading. It does nothing about someone swapping the box, cutting a corner off the letter or replaying yesterday's letter. For that you need a tamper-evident seal that only you and the recipient can make (a MAC), checked **before** the box is opened. **Authenticated encryption with associated data (AEAD)** is lock and seal in one call, plus labels written on the outside that the seal also covers.

**Safety warning.** Never design your own cipher or protocol. The toy ciphers in these lessons exist to show failure modes. Real code uses libsodium (PyNaCl) or the `cryptography` package (AES-GCM, ChaCha20-Poly1305, Fernet), none of which is in the Python standard library.

## 2. Encryption without authentication is malleable

A stream cipher XORs the message with a keystream. XOR is symmetric: flipping a ciphertext bit flips exactly that plaintext bit. An attacker who knows the format can edit the message without the key:

```python
import hashlib, hmac, itertools, math, struct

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

key = b"k" * 32
c = toy_crypt(key, b"n1", b"PAY BOB   100 EUR")
edit = xor(b"100", b"900")                                  # the attacker only needs to know the old text
forged = c[:10] + xor(c[10:13], edit) + c[13:]
print(toy_crypt(key, b"n1", forged))
# b'PAY BOB   900 EUR'
```

The receiver decrypts `900 EUR` without any error. Confidentiality held; integrity did not exist.

## 3. Nonces: a label that must never repeat

A **nonce** ("number used once") selects the keystream. If two messages share a (key, nonce), their keystreams cancel when the ciphertexts are XORed, which hands the attacker the XOR of the two plaintexts:

```python
m1, m2 = b"attack at dawn!!", b"retreat at dusk!"
x = xor(toy_crypt(key, b"same", m1), toy_crypt(key, b"same", m2))
print(x == xor(m1, m2))
# True
print(xor(x, m1))                                           # knowing one message reveals the other
# b'retreat at dusk!'
```

The nonce is not secret; it travels beside the ciphertext and only has to be unique. Strategies:

| Strategy | Pro | Con |
|----------|-----|-----|
| Counter | never repeats | needs durable state; breaks on restored backups or two writers sharing a key |
| Random 96-bit | stateless | birthday risk near `2^32` messages per key, so rotate keys |
| Random 192-bit (XChaCha20) | collisions negligible | needs a library that supports it |
| SIV mode (AES-GCM-SIV) | a repeat leaks only equality | slower, decrypts before verifying |

The birthday arithmetic: with `2^b` nonces, a collision becomes likely after about `2^(b/2)` messages.

```python
for bits in (64, 96, 192):
    n = math.sqrt(2 * 2 ** bits * math.log(1 / (1 - 2 ** -32)))
    print(bits, "bits: 2^%.1f messages for a 1-in-4-billion collision risk" % math.log2(n))
# 64 bits: 2^16.5 messages for a 1-in-4-billion collision risk
# 96 bits: 2^32.5 messages for a 1-in-4-billion collision risk
# 192 bits: 2^80.5 messages for a 1-in-4-billion collision risk
```

## 4. Block ciphers and modes

A **block cipher** (AES) scrambles one fixed block of 16 bytes. A **mode** says how to apply it to a longer message.

| Mode | Idea | Verdict |
|------|------|---------|
| **ECB** | Encrypt each block independently | Never: equal blocks give equal ciphertext, so patterns leak and blocks can be cut and pasted |
| **CBC** | Chain each block to the previous ciphertext; needs padding | Legacy; malleable; padding oracle risk |
| **CTR** | Turn the cipher into a keystream generator | Fine as a building block; nonce reuse is fatal |
| **GCM** | CTR plus an authentication tag | The common default (AEAD) |
| **ChaCha20-Poly1305** | Stream cipher plus tag | Equally good default; fast without AES hardware |

## 5. MACs: the tamper-evident seal

A **MAC** produces a short **tag** from a message and a secret key. Only key holders can compute a valid tag, so the receiver recomputes it and compares in constant time:

```python
mac_key = bytes(range(32))
msg = b"amount=100;to=bob"
tag = hmac.new(mac_key, msg, hashlib.sha256).digest()
print(len(tag), hmac.compare_digest(tag, hmac.new(mac_key, msg, hashlib.sha256).digest()))
# 32 True
print(hmac.compare_digest(tag, hmac.new(mac_key, b"amount=900;to=bob", hashlib.sha256).digest()))
# False
```

Changing one character gives a completely different tag. Use `hmac.compare_digest`, never `==`, because plain comparison can reveal how many leading bytes matched. A hash alone is not a MAC: anyone can recompute it, so an attacker simply recomputes the hash of their edited message.

## 6. AEAD: encryption and authentication in one call

An AEAD primitive offers two operations:

```text
ciphertext_and_tag = encrypt(key, nonce, plaintext, associated_data)
plaintext          = decrypt(key, nonce, ciphertext_and_tag, associated_data)   # raises on ANY change
```

- The **tag** covers the nonce, the ciphertext and the **associated data** (AAD).
- The AAD stays readable but is authenticated: a user id, a record id, a protocol version, a message counter. A valid ciphertext cannot be moved to another context.
- `decrypt` verifies **before** producing any plaintext and fails with one generic error.
- It still does not stop an exact **replay**; bind a counter or timestamp into the AAD and track it on the receiver.

The hand-built version (encrypt-then-MAC with a length-prefixed AAD) is small enough to show whole:

```python
def derive(master, label):
    return hmac.new(master, label, hashlib.sha256).digest()

def seal(master, nonce, plaintext, aad=b""):
    k_enc, k_mac = derive(master, b"enc"), derive(master, b"mac")
    ct = toy_crypt(k_enc, nonce, plaintext)
    body = struct.pack(">Q", len(aad)) + aad + nonce + ct
    return nonce + ct + hmac.new(k_mac, body, hashlib.sha256).digest()

def open_(master, blob, aad=b""):
    nonce, ct, tag = blob[:12], blob[12:-32], blob[-32:]
    k_enc, k_mac = derive(master, b"enc"), derive(master, b"mac")
    body = struct.pack(">Q", len(aad)) + aad + nonce + ct
    if not hmac.compare_digest(tag, hmac.new(k_mac, body, hashlib.sha256).digest()):
        raise ValueError("authentication failed")             # verify FIRST
    return toy_crypt(k_enc, nonce, ct)

master = bytes(range(32))
blob = seal(master, bytes(12), b"PAY BOB   100 EUR", aad=b"user=alice")
print(open_(master, blob, aad=b"user=alice"))
# b'PAY BOB   100 EUR'
for label, args in (("flipped bit", (bytes([blob[0] ^ 1]) + blob[1:], b"user=alice")),
                    ("other context", (blob, b"user=eve"))):
    try:
        open_(master, *args)
    except ValueError as e:
        print(label, "->", e)
# flipped bit -> authentication failed
# other context -> authentication failed
```

## 7. Order of operations

| Order | Verdict |
|-------|---------|
| **Encrypt-then-MAC** (tag over nonce, AAD and ciphertext, verified first) | Safe |
| **MAC-then-encrypt** (decrypt first, verify later) | Fragile: error behaviour leaks, as in padding-oracle attacks |
| **Encrypt-and-MAC** (tag over the plaintext) | Leaks which messages are equal |

AEAD modes (GCM, ChaCha20-Poly1305) make the safe order the only available order.

## 8. Choosing the right tool

| Tool | Key | Gives you | Not for |
|------|-----|-----------|---------|
| Hash (SHA-256) | none | fingerprint | proving who sent data |
| MAC (HMAC) | shared secret | integrity and authenticity among key holders | proving to a third party who signed |
| Signature (Ed25519) | private to sign, public to verify | authenticity and non-repudiation | bulk data |
| AEAD (AES-GCM, ChaCha20-Poly1305) | shared secret | confidentiality plus integrity | passwords |

## 9. Where this appears in real systems

- **TLS 1.3** protects every record with an AEAD cipher (AES-GCM or ChaCha20-Poly1305); the record sequence number acts as the nonce basis.
- **Signed cookies and webhooks** use HMAC: the server recomputes the tag and compares in constant time.
- **Cloud-storage and database encryption** can use an AEAD with a per-object data key; full-disk encryption often uses XTS mode, which hides contents but is not authenticated.
- **Libraries with safe defaults**: libsodium `SecretBox`, Fernet and PyNaCl choose the cipher, generate the nonce and bundle the tag.
- **Padding-oracle attacks** drove the move away from CBC in TLS and web frameworks.

## 10. Common mistakes

- Treating "encrypted" as "tamper-proof".
- Reusing a (key, nonce): counter reset after a crash, a constant IV, two servers sharing a key and counter.
- Using ECB, or CBC without a MAC.
- Decrypting before verifying, or returning different errors for padding, tag and key failures.
- `sha256(key + message)` as a MAC, or an unkeyed hash inside the ciphertext as an integrity check.
- Comparing tags with `==`.
- Concatenating fields into a MAC without lengths.
- Forgetting associated data, or forgetting replay protection.
- One key for several purposes, and no plan for rotation.

## 11. Checklist for choosing and using a vetted AEAD API

1. Pick the high-level API (`SecretBox`, `Fernet`, `AESGCM`, `ChaCha20Poly1305`); never compose primitives yourself.
2. Let the library generate the nonce, or use a 192-bit random nonce.
3. Never reuse a nonce under one key; think about crashes, backups and multiple servers.
4. Limit data per key and rotate keys.
5. Bind context (user, record, version, counter) into the associated data.
6. Treat every decryption failure the same: one generic error, no partial plaintext.
7. Add replay protection if replays matter.
8. Keep keys out of source control, separate by purpose, and plan rotation.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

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

## Sources

- [RFC 2104: HMAC](https://www.rfc-editor.org/rfc/rfc2104): the HMAC construction and pads
- [RFC 4231: HMAC-SHA test vectors](https://www.rfc-editor.org/rfc/rfc4231): test case 1
- [RFC 5652](https://www.rfc-editor.org/rfc/rfc5652.html#section-6.3): PKCS#7-style padding, including the full extra block
- [RFC 8446: TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446.html): only AEAD cipher suites remain
- [RFC 8452: AES-GCM-SIV](https://www.rfc-editor.org/rfc/rfc8452.html): a repeated nonce reveals only whether messages are equal
- [NIST SP 800-38D: GCM](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38d.pdf): the 2^32 invocation limit for random IVs
- [NIST SP 800-38E: XTS-AES](https://csrc.nist.gov/pubs/sp/800/38/e/final): XTS protects confidentiality only
- [libsodium: XChaCha20-Poly1305](https://doc.libsodium.org/secret-key_cryptography/aead/chacha20-poly1305/xchacha20-poly1305_construction): 192-bit nonces can be random
- [Python: hmac](https://docs.python.org/3/library/hmac.html): what compare_digest does and does not hide
- [Keyczar HMAC timing advisory](https://groups.google.com/g/keyczar-discuss/c/VXHsoJSLKhM): early-exit comparison reported as exploitable
- [Lucky Thirteen (Royal Holloway)](https://isg.rhul.ac.uk/tls/Lucky13.html)
- [Microsoft bulletin MS10-070](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2010/ms10-070): the ASP.NET padding oracle
- [KRACK attacks](https://www.krackattacks.com/): nonce reuse in a deployed protocol

Back to the [part overview](../README.md).
