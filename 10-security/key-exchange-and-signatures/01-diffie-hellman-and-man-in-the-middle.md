# Diffie-Hellman, Man-in-the-Middle and Forward Secrecy

**Prerequisites:** [Key exchange, signatures and using crypto safely](README.md), [cryptography and TLS lab](../../07-networking/tls-security/01-cryptography-and-tls-lab.md) (hashes, HMAC, the idea of public and private keys). **You will learn (by running real code):** what asymmetric cryptography adds, how **Diffie-Hellman** lets two strangers agree on a secret in public, why an eavesdropper cannot easily undo it, how a **man-in-the-middle** silently breaks an unauthenticated exchange (simulated end to end), three ways to authenticate the exchange, and what **forward secrecy** means, shown by a simulation where a stolen long-term key opens old recordings in one design and nothing in the other.

> **Warning: never use home-made cryptography in real systems.** The numbers below are tiny or toy-sized on purpose, and the cipher is a SHA-256 keystream for demonstration only. Real code uses a vetted library: PyNaCl (libsodium) or the `cryptography` package (X25519, ECDH, HKDF, AEAD classes), or simply TLS 1.3. Those packages are not in the standard library, so this page uses only `hashlib`, `hmac`, `struct`, `itertools` and a seeded `random.Random` (so output is reproducible; real code takes private values from `secrets`).

## 1. In plain words

You want to tell a friend a secret while a stranger listens to every word. You cannot whisper, and you have never met in private to agree a code. Is it possible to end up sharing a secret the listener does not know? Surprisingly, yes.

The classic picture is **mixing paint**. You and your friend publicly agree on a common colour, say yellow. Each of you secretly picks a private colour and mixes it with the yellow. You swap the mixtures in public. Each of you then adds your own private colour to the mixture you received. You both end with the same final colour (yellow plus both private colours, in a different order), and the listener, who saw only yellow and the two mixtures, cannot un-mix paint to find out your private colours.

In arithmetic, "mixing" is an operation that is easy forwards and hard to reverse: raising a number to a power modulo a prime. That is **Diffie-Hellman (DH)**.

The painting story has one big gap. Nothing says *who* you swapped mixtures with. If a stranger stands between you and your friend and swaps mixtures with each of you separately, you each end up sharing a colour with the stranger and not with each other. That is the **man-in-the-middle** attack, and the cure is to **authenticate** the exchange.

## 2. What asymmetric cryptography adds

**Symmetric** cryptography uses one shared key, so the two parties must somehow agree on it before they start. **Asymmetric** (public-key) cryptography uses *pairs*: a private value you keep and a public value you can announce.

| Capability | What it solves | Examples |
|------------|----------------|----------|
| **Key exchange** | Two parties with no shared secret agree on one, over an open channel | Diffie-Hellman, ECDH, X25519 |
| **Public-key encryption** | Anyone can encrypt to your public key; only you can decrypt | RSA-OAEP, ECIES, libsodium `SealedBox` |
| **Digital signatures** | You sign with your private key; anyone with your public key verifies | Ed25519, ECDSA, RSA-PSS |

In practice the three are combined. A key exchange yields a shared secret, a key derivation function (see the [previous topic](../key-derivation-and-management/README.md)) turns it into symmetric keys, and fast symmetric authenticated encryption protects the bulk data. Signatures say *who* took part. Public-key operations are far slower than symmetric ones, which is why they are used for the handshake and not for the data.

## 3. Toy Diffie-Hellman

Pick a public prime `p` and a public base `g`. Alice chooses a secret `a`, Bob a secret `b`. They exchange `A = g^a mod p` and `B = g^b mod p`. Alice computes `B^a mod p`, Bob computes `A^b mod p`, and both equal `g^(ab) mod p` because `(g^b)^a = (g^a)^b`. Python's three-argument `pow(base, exponent, modulus)` performs the modular exponentiation quickly.

```python
import hashlib, hmac, random, itertools, struct

p, g = 23, 5                                      # tiny public numbers, for a hand-checkable example
a, b = 6, 15                                      # private values, never sent
A, B = pow(g, a, p), pow(g, b, p)                 # public values that cross the network
print(A, B)                                       # 8 19
print(pow(B, a, p), pow(A, b, p))                 # 2 2
```

Alice sent `8` and Bob sent `19`. Each combined the other side's number with their own secret and both got `2`, without `2` ever crossing the wire. The shared number is raw material, not a ready-to-use key; you feed it through a KDF. This page repeats the small HKDF used in the previous topic so the code runs by itself, and a toy keystream cipher for the later simulations:

```python
def hkdf_extract(salt, ikm):
    return hmac.new(salt or bytes(32), ikm, hashlib.sha256).digest()

def hkdf_expand(prk, info, length):
    okm, t = b"", b""
    for i in range(1, -(-length // 32) + 1):
        t = hmac.new(prk, t + info + bytes([i]), hashlib.sha256).digest()
        okm += t
    return okm[:length]

def hkdf(ikm, salt, info, length):
    return hkdf_expand(hkdf_extract(salt, ikm), info, length)

def xor(x, y):
    return bytes(i ^ j for i, j in zip(x, y))

def keystream(key, nonce, n):
    out = b""
    for counter in itertools.count():
        if len(out) >= n:
            break
        out += hashlib.sha256(key + nonce + struct.pack(">Q", counter)).digest()
    return out[:n]

def toy_crypt(key, nonce, data):                  # TOY stream cipher: encrypt and decrypt are the same XOR
    return xor(data, keystream(key, nonce, len(data)))

print(hkdf(bytes([pow(B, a, p)]), b"", b"session key", 16).hex())     # ed42979f4d45adb7ded03676de60c728
```

Because both sides computed the same shared number `2`, they derive the same 16-byte key. That is a complete (unauthenticated) key agreement.

### Why the exponentiation is fast

Computing `g^a mod p` by multiplying `a` times would take forever for a 2000-bit `a`, but **square-and-multiply** needs only about as many steps as `a` has bits: square repeatedly and multiply when a bit is 1. The count of multiplications is at most about twice the number of bits:

```python
def mults(e):
    return (e.bit_length() - 1) + (bin(e).count("1") - 1)

print(mults(666668), mults(2**127 - 2))           # 26 251
```

An exponent near `666 668` needs 26 multiplications, and even the near-maximal 127-bit exponent `2**127 - 2` needs only 251. The honest users' work grows with the number of *bits*.

## 4. Why an eavesdropper cannot easily solve it

The eavesdropper knows `p`, `g`, `A` and `B`. To get the shared secret they need `a` or `b`, which means solving the **discrete logarithm problem**: given `g^a mod p`, find `a`. For small `p` just try every exponent:

```python
def dlog(g, target, p):
    """Brute-force: smallest x with g**x % p == target. Returns (x, steps)."""
    x, value = 0, 1
    while value != target:
        value = value * g % p
        x += 1
    return x, x

print(dlog(5, 8, 23)[0])                          # 6   the toy example falls instantly

for prime in (1009, 10007, 100003, 1000003):
    secret = prime * 2 // 3
    public = pow(5, secret, prime)
    x, steps = dlog(5, public, prime)
    print(prime, steps, pow(5, x, prime) == public, secret.bit_length(), mults(secret))
# 1009 168 True 10 11
# 10007 6671 True 13 18
# 100003 66668 True 17 21
# 1000003 666668 True 20 26
```

For each prime we recovered an exponent that reproduces the public value (columns: the prime, the attacker's steps, success, the number of bits in the secret and the honest side's multiplications). Look at the growth: when the prime is multiplied by ten, the attacker's steps are about ten times larger, while the honest side's multiplications go up by only a few (11, 18, 21, 26). Attack cost grows with the **size of the number**; honest cost grows with its **number of digits**. Make the number a few thousand bits long and the gap becomes absurd:

```python
print(len(str(2 ** 2048)))                        # 617
```

A 2048-bit prime has 617 decimal digits, so trying every exponent is out of the question. Real attackers use cleverer algorithms than trying every exponent (which is why real parameters are chosen from reviewed guidance and are far above what a naive count suggests), but those algorithms are still infeasible at standard sizes: 2048-bit primes or more for finite-field DH, or about 256-bit curves for elliptic-curve versions (X25519). Modern deployments mostly use the elliptic-curve version, which gives similar strength with much smaller numbers and faster operations.

The same arithmetic with a larger toy prime, the Mersenne prime `2**127 - 1`, shows how it looks with numbers you cannot read at a glance. It is still **a toy**: far too small for real use, where you should use standard groups or X25519 through a library.

```python
P = 2 ** 127 - 1
G = 3

def to_bytes(x):
    return x.to_bytes(16, "big")

def session_key(shared):
    return hkdf(to_bytes(shared), b"", b"toy session key", 32)

rng = random.Random(11)                           # DEMO ONLY, deterministic; real private values: secrets.randbelow
a = rng.randrange(2, P - 2)
b = rng.randrange(2, P - 2)
A, B = pow(G, a, P), pow(G, b, P)
k_alice, k_bob = session_key(pow(B, a, P)), session_key(pow(A, b, P))
print(k_alice == k_bob, k_alice.hex()[:16])       # True 1af4db49eae549d8
msg = b"PAY BOB 100 EUR"
ct = toy_crypt(k_alice, bytes(12), msg)
print(toy_crypt(k_bob, bytes(12), ct))            # b'PAY BOB 100 EUR'
print(k_alice == session_key(pow(A, 12345, P)))   # False   an eavesdropper guessing an exponent gets a different key
```

## 5. Validate what you receive

DH has an edge case that has caused real vulnerabilities: a malicious peer can send a **degenerate public value**. If Bob sends `B = 1` then `B^a = 1` for *every* `a`, so the shared secret is `1`, which the attacker knows. `B = p - 1` forces the secret to be `1` or `p - 1`. `B = 0` gives `0`. A careful implementation rejects such values:

```python
def validate_public(y, prime):
    return 1 < y < prime - 1                      # real libraries also check subgroup membership or the curve

for received in (1, 22, 0, 23, 19):
    print(received, validate_public(received, 23))
# 1 False
# 22 False
# 0 False
# 23 False
# 19 True
print({a_: pow(1, a_, 23) for a_ in (2, 5, 9)}, {a_: pow(22, a_, 23) for a_ in (2, 3, 5, 9)})
# {2: 1, 5: 1, 9: 1} {2: 1, 3: 22, 5: 22, 9: 22}
```

With `B = 1` the secret is always `1`; with `B = 22 = p - 1` it is `1` or `22` depending on whether `a` is even or odd. In both cases an attacker who chose the value knows the key. This is one more reason to use a library: X25519 implementations handle the equivalent checks and constant-time arithmetic for you.

## 6. The man-in-the-middle, simulated

DH on its own gives a shared secret with *someone*. Nothing proves who. Mallory sits on the path and runs **two separate exchanges**: one pretending to be Bob toward Alice, one pretending to be Alice toward Bob. She sends her public value `M` to both sides in place of `B` and `A`.

```python
m = rng.randrange(2, P - 2)                       # Mallory's private value
M = pow(G, m, P)

k_alice_mal = session_key(pow(M, a, P))           # what Alice thinks is the key shared with Bob
k_mal_alice = session_key(pow(A, m, P))           # the same key, computed by Mallory
k_bob_mal = session_key(pow(M, b, P))             # what Bob thinks is the key shared with Alice
k_mal_bob = session_key(pow(B, m, P))             # the same key, computed by Mallory
print(k_alice_mal == k_mal_alice, k_bob_mal == k_mal_bob, k_alice_mal == k_bob_mal)    # True True False
print(k_alice_mal.hex()[:16], k_bob_mal.hex()[:16])      # 6e3648142e877d1f 2076b065cc913c7f
```

Alice shares a key with Mallory, Bob shares a different key with Mallory, and Alice and Bob share nothing. Both are happy: neither sees an error. Now Mallory reads and rewrites a message in flight:

```python
nonce = bytes(12)
from_alice = toy_crypt(k_alice_mal, nonce, msg)                 # Alice encrypts for "Bob"
seen = toy_crypt(k_mal_alice, nonce, from_alice)                # Mallory decrypts it
altered = seen.replace(b"BOB", b"MAL").replace(b"100", b"900")  # ...edits it...
to_bob = toy_crypt(k_mal_bob, nonce, altered)                   # ...and re-encrypts it for Bob
print(seen)                                                     # b'PAY BOB 100 EUR'
print(toy_crypt(k_bob_mal, nonce, to_bob))                      # b'PAY MAL 900 EUR'
```

Mallory read the plaintext and Bob received a different message. Encryption was used throughout, and it did not matter: **encryption without knowing who you are talking to protects you from eavesdroppers but not from the other end being an attacker**.

## 7. The fix: authenticate the exchange

The exchange must be tied to an identity that Mallory cannot forge. There are three common ways.

**1. A pre-shared secret:** tag each public value with a MAC under a key that only the two parties hold. Mallory cannot produce a valid tag for `M`.

```python
psk = b"preshared-key-for-demo"

def tag(public, who):
    return hmac.new(psk, who + to_bytes(public), hashlib.sha256).digest()

tag_a = tag(A, b"alice")                                              # Alice sends A together with this tag
print(hmac.compare_digest(tag_a, tag(A, b"alice")))                   # True    Bob accepts the real A
print(hmac.compare_digest(tag_a, tag(M, b"alice")))                   # False   Mallory's M cannot carry a valid tag
```

**2. Comparing a fingerprint out of band:** each side hashes both public values into a short code and the two users compare it over a different channel (in person, on a phone call, by scanning a code). Secure messaging apps call these **safety numbers** or **security codes**.

```python
def fingerprint(pub1, pub2):
    digest = hashlib.sha256(to_bytes(min(pub1, pub2)) + to_bytes(max(pub1, pub2))).digest()
    return "-".join(f"{int.from_bytes(digest[i:i + 2], 'big') % 10000:04d}" for i in (0, 2, 4))

print(fingerprint(A, B))                          # 7336-2761-1219  what an honest Alice and Bob would both see
print(fingerprint(A, M), fingerprint(M, B))       # 6232-5459-6316 5328-4780-8027  what they see under attack: they differ
```

Without Mallory the two users compute the same code `fingerprint(A, B)`. Under attack, Alice computes it from `A` and `M`, Bob from `M` and `B`, the codes disagree, and the people notice. The weakness is human: the check only works if people actually do it.

**3. Digital signatures and certificates:** each side signs its public value (plus the whole handshake transcript) with a long-term private key, and the other side verifies the signature with a public key it already trusts. This is how **TLS** works: the server signs the handshake with the key in its certificate, and the browser checks that certificate against trusted certificate authorities. The [next lesson](02-signatures-certificates-and-safe-practice.md) implements a signature scheme and a toy certificate chain.

A note on **key confirmation**: after deriving keys, each side can send a MAC of the handshake transcript under the new key. This proves both sides computed the same key, which catches bugs and tampering with the handshake. It does **not** by itself detect Mallory in the simulation above, because Alice's key really is shared with someone: Mallory. Authentication must bind the key to an *identity*.

## 8. Forward secrecy

Suppose an attacker records all your encrypted traffic for years and some day steals your server's long-term private key. Can they now decrypt the old recordings? **Forward secrecy** (also called perfect forward secrecy) means no: compromising long-term keys later does not reveal past session keys.

Two designs, simulated. In **design 1 (no forward secrecy)** the client picks a session key and sends it to the server encrypted under the server's long-term key (an old style, called key transport). Here a shared symmetric long-term key stands in for the server's public key so the code stays short:

```python
LT = bytes(range(32))                             # the server's long-term key (stand-in)
sess_rng = random.Random(5)                       # DEMO ONLY; real session keys come from secrets

def no_fs_session(text):
    session = sess_rng.randbytes(32)
    wrapped = toy_crypt(hkdf(LT, b"", b"transport", 32), bytes(12), session)       # session key sent under the long-term key
    return {"wrapped": wrapped, "ct": toy_crypt(session, bytes(12), text)}

texts = (b"session one: password=alpha", b"session two: card 4242", b"session three: hello")
recordings = [no_fs_session(t) for t in texts]    # the attacker records these for years

for r in recordings:                              # the attacker finally steals LT
    recovered = toy_crypt(hkdf(LT, b"", b"transport", 32), bytes(12), r["wrapped"])
    print(toy_crypt(recovered, bytes(12), r["ct"]))
# b'session one: password=alpha'
# b'session two: card 4242'
# b'session three: hello'
```

One stolen key unlocked every recording, past and future. In **design 2 (forward secrecy)** each session uses a **fresh ephemeral** Diffie-Hellman exchange. The long-term key only *authenticates* the exchange (as in section 7) and never protects a session key. The ephemeral private values are used once and deleted:

```python
def fs_session(text, r):
    a_eph, b_eph = r.randrange(2, P - 2), r.randrange(2, P - 2)
    A_eph, B_eph = pow(G, a_eph, P), pow(G, b_eph, P)
    auth_a = hmac.new(LT, b"A" + to_bytes(A_eph), hashlib.sha256).digest()        # long-term key only authenticates
    auth_b = hmac.new(LT, b"B" + to_bytes(B_eph), hashlib.sha256).digest()
    session = session_key(pow(B_eph, a_eph, P))
    del a_eph, b_eph                                                              # the ephemeral secrets are discarded
    return {"A": A_eph, "B": B_eph, "auth_a": auth_a, "auth_b": auth_b, "ct": toy_crypt(session, bytes(12), text)}

r2 = random.Random(6)                             # DEMO ONLY
fs_recordings = [fs_session(t, r2) for t in texts]
print(len({r["A"] for r in fs_recordings}), len({r["B"] for r in fs_recordings}))      # 3 3

for r in fs_recordings:                           # the attacker has LT and every recording
    guess = toy_crypt(hkdf(LT, b"", b"transport", 32), bytes(12), r["ct"])            # the only use LT offers: try it as a key
    print(guess[:12])
# b'\x1c\xbd\xd3\xa3\xbe\x07\x89\xe7\xc1\xfd\x8e\x1f'
# b'q(M\xbd_\xb9\xd6\xddp\x0fl\\'
# b'\xd9\xb2\xf5\xb4\xc4\xb0T\xdd\x8e\xd4\x86\x7f'
```

Decrypting with anything derived from the long-term key yields noise. With the stolen key, the attacker can forge future authentication tags (so they could impersonate the server from now on) but the past session keys depended on ephemeral values that no longer exist anywhere. To recover each session they would have to solve a discrete logarithm separately, per session, at full cost. (Our group is a toy and not a defence in itself; with a real 2048-bit group or X25519 the per-session cost is out of reach.)

Forward secrecy is why **TLS 1.3 requires ephemeral key exchange**, and why TLS 1.2 deployments preferred cipher suites with "ECDHE" in their name (the E stands for ephemeral). It is also why messaging protocols regenerate keys continually.

## 9. What changes in real systems

- **X25519 and ECDH** replace the integer arithmetic: the same idea ("combine my private value with your public value") on an elliptic curve, with 32-byte public values, constant-time implementations and built-in validation. In PyNaCl this is a `PrivateKey` and a `Box`; in the `cryptography` package it is `X25519PrivateKey.exchange`.
- **The shared secret goes through HKDF** with a label that includes both public values and the protocol name (the handshake *transcript*), never raw into a cipher.
- **Authentication comes from certificates and signatures** (or pre-shared keys, or a trusted first contact then key pinning as SSH does with `known_hosts`).
- **Protocols are not invented per application.** TLS 1.3, SSH, WireGuard and Noise-based designs combine these pieces with great care; application code uses them.
- **Quantum computers:** a large enough quantum computer would break finite-field and elliptic-curve Diffie-Hellman, and NIST published its first post-quantum standards, including the ML-KEM key-encapsulation mechanism, in 2024 (some TLS deployments already combine a classical and a post-quantum exchange); use the library support that exists rather than building anything.

## 10. Common mistakes

- Using Diffie-Hellman without authenticating the other side and calling it "secure".
- Using the raw shared number as the key instead of passing it through a KDF with context.
- Skipping validation of the peer's public value.
- Reusing the same ephemeral private value for several sessions (you lose forward secrecy and risk correlation).
- Inventing a handshake instead of using TLS, Noise or SSH.
- Confusing encryption with authentication: "it is encrypted" does not mean "it is encrypted to the right party".
- Using small parameters (a 512-bit prime or a custom curve) because they are "fast enough".
- Verifying a fingerprint only once, never again after the keys change, or letting users click through "the key has changed" warnings.

## 11. Two real-world examples

Both are illustrative scenarios, not reports of specific incidents.

**Example 1: A coffee-shop network.** Anyone on the network can sit between a laptop and the router. If the laptop's connection to a website used an unauthenticated exchange, the person in the middle could run one exchange with the laptop and another with the site, read every request and quietly edit pages. TLS closes this hole by having the site sign its handshake with the key in its certificate, which the browser traces to a certificate authority it trusts. A warning page about an invalid certificate is the browser telling you the signature or the chain did not check out, which is exactly the test the simulation above lacked.

**Example 2: Years of recordings and one stolen key.** A server operator's long-term private key leaks through a backup. Traffic that had been recorded by a third party over several years can be decrypted if the sessions used the old key-transport design, but not if they used ephemeral exchanges: for those, the attacker can at most impersonate the server from now on. The difference between the two outcomes is a configuration choice made years earlier, and it is the reason current guidance is to prefer ephemeral key exchange everywhere.

## 12. Practice

1. Do a Diffie-Hellman exchange with `p = 47`, `g = 5`, `a = 7`, `b = 11`. Show both sides agree.
2. Write a function that recovers an exponent for the public value `pow(11, 4321, 10007)` by brute force and verify it. How many steps did it take?
3. Show that if Mallory sends `B = p - 1 = 22` to an Alice who uses `p = 23`, the shared secret is always 1 or 22, whatever Alice's secret. Test all secrets from 1 to 21.
4. Make an eavesdropper's life harder to check: show that the key an eavesdropper derives from `A` and `B` alone (by multiplying them, `A * B mod P`) is not the shared key from section 4.
5. Using the section 7 `fingerprint` function, compute the code Alice and Bob would both see if the MITM were absent, with the section 4 values of `A` and `B`, and confirm that it is symmetric (`fingerprint(A, B) == fingerprint(B, A)`).
6. In the forward-secrecy simulation, how many different session keys are there among three sessions, and what would change if the client reused one ephemeral private value for all three?

<details>
<summary>Solutions</summary>

1. `A = 5^7 mod 47 = 11`, `B = 5^11 mod 47 = 13`, and both compute `39`.
   ```python
   pp, gg, aa, bb = 47, 5, 7, 11
   print(pow(gg, aa, pp), pow(gg, bb, pp), pow(pow(gg, bb, pp), aa, pp), pow(pow(gg, aa, pp), bb, pp))     # 11 13 39 39
   ```
2. ```python
   public = pow(11, 4321, 10007)
   x, steps = dlog(11, public, 10007)
   print(public, pow(11, x, 10007) == public, steps)     # 5575 True 4321
   ```
   The search found an exponent that reproduces the public value after at most 4321 multiplications, which is feasible only because 10007 is tiny.
3. ```python
   print(sorted({pow(22, secret, 23) for secret in range(1, 22)}))     # [1, 22]
   ```
   Even secrets give `1`, odd secrets give `22`; both are known to Mallory, who chose `B`.
4. The shared secret is `g^(ab)`, not `g^a * g^b = g^(a+b)`, so the product is a different number:
   ```python
   print(session_key(A * B % P) == session_key(pow(B, a, P)))     # False
   ```
5. ```python
   print(fingerprint(A, B), fingerprint(A, B) == fingerprint(B, A))     # 7336-2761-1219 True
   ```
   The function sorts the two public values first, so both users get the same code without having to agree on an order.
6. Three sessions give three different keys because each exchange used fresh private values (`len({r["A"] for r in fs_recordings})` is 3). If the client reused one private value for all three, an attacker who later learned that single value (or solved one discrete logarithm) could compute every session key, which destroys forward secrecy.
   ```python
   print(len({r["A"] for r in fs_recordings}))     # 3
   ```

</details>

## 13. Check yourself

1. What problem does Diffie-Hellman solve, and what does it not solve?
2. Why can the legitimate parties compute `g^(ab)` quickly but the eavesdropper cannot recover `a`?
3. In the man-in-the-middle simulation, who shares a key with whom, and why does neither victim see an error?
4. Name three ways to authenticate a key exchange.
5. Why must the shared Diffie-Hellman value go through a KDF, and what should be mixed into the derivation?
6. Why validate the peer's public value?
7. What is forward secrecy, and what makes the ephemeral design provide it?
8. Why does using encryption not by itself protect from a man-in-the-middle?

<details>
<summary>Answers</summary>

1. It lets two parties with no prior shared secret agree on one over an open channel. It does not tell either party who is at the other end (no authentication).
2. Square-and-multiply makes modular exponentiation cost about the number of bits; going backwards needs a discrete logarithm, for which no efficient algorithm is known at standard sizes (trying every exponent costs about the size of the number itself).
3. Alice shares a key with Mallory and Bob shares a different one with Mallory; Alice and Bob share none. Each side's keys and messages are internally consistent, so nothing looks wrong without an identity check.
4. A pre-shared key (MAC on the public values), comparing a fingerprint out of band, and signatures with certificates (TLS); also pinning the peer's key on first use.
5. The raw number has structure and is not a uniform key; HKDF turns it into proper keys. Mix in a protocol label and the handshake transcript (both public values) so keys are bound to this exchange and purpose.
6. A malicious peer can send degenerate values such as 1 or `p - 1` that force the shared secret into a tiny, known set.
7. Forward secrecy means later theft of long-term keys does not reveal past sessions. Ephemeral private values are generated per session and deleted, and the long-term key only authenticates, so nothing that remains later can reconstruct past session keys.
8. The attacker can be the party you encrypt to (here Mallory holds a valid key with each victim); encryption is only meaningful together with authentication of who holds the key.

</details>

[Back to Security](../README.md)
