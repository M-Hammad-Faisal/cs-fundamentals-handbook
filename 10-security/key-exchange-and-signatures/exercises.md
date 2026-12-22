# Key Exchange, Signatures and Using Crypto Safely: Exercises

These problems go with the [Key Exchange, Signatures and Using Crypto Safely lesson](README.md). Try each one before opening its solution.

## Problems

### Diffie-Hellman, Man-in-the-Middle and Forward Secrecy

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import hashlib, hmac, random, itertools, struct

p, g = 23, 5                                      # tiny public numbers, for a hand-checkable example
a, b = 6, 15                                      # private values, never sent
A, B = pow(g, a, p), pow(g, b, p)                 # public values that cross the network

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

def mults(e):
    return (e.bit_length() - 1) + (bin(e).count("1") - 1)

def dlog(g, target, p):
    """Brute-force: smallest x with g**x % p == target. Returns (x, steps)."""
    x, value = 0, 1
    while value != target:
        value = value * g % p
        x += 1
    return x, x

for prime in (1009, 10007, 100003, 1000003):
    secret = prime * 2 // 3
    public = pow(5, secret, prime)
    x, steps = dlog(5, public, prime)
    print(prime, steps, pow(5, x, prime) == public, secret.bit_length(), mults(secret))
# 1009 168 True 10 11
# 10007 6671 True 13 18
# 100003 66668 True 17 21
# 1000003 666668 True 20 26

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
msg = b"PAY BOB 100 EUR"
ct = toy_crypt(k_alice, bytes(12), msg)

def validate_public(y, prime):
    return 1 < y < prime - 1                      # real libraries also check subgroup membership or the curve

for received in (1, 22, 0, 23, 19):
    print(received, validate_public(received, 23))
# 1 False
# 22 False
# 0 False
# 23 False
# 19 True
# {2: 1, 5: 1, 9: 1} {2: 1, 3: 22, 5: 22, 9: 22}

m = rng.randrange(2, P - 2)                       # Mallory's private value
M = pow(G, m, P)

k_alice_mal = session_key(pow(M, a, P))           # what Alice thinks is the key shared with Bob
k_mal_alice = session_key(pow(A, m, P))           # the same key, computed by Mallory
k_bob_mal = session_key(pow(M, b, P))             # what Bob thinks is the key shared with Alice
k_mal_bob = session_key(pow(B, m, P))             # the same key, computed by Mallory

nonce = bytes(12)
from_alice = toy_crypt(k_alice_mal, nonce, msg)                 # Alice encrypts for "Bob"
seen = toy_crypt(k_mal_alice, nonce, from_alice)                # Mallory decrypts it
altered = seen.replace(b"BOB", b"MAL").replace(b"100", b"900")  # ...edits it...
to_bob = toy_crypt(k_mal_bob, nonce, altered)                   # ...and re-encrypts it for Bob

psk = b"preshared-key-for-demo"

def tag(public, who):
    return hmac.new(psk, who + to_bytes(public), hashlib.sha256).digest()

tag_a = tag(A, b"alice")                                              # Alice sends A together with this tag

def fingerprint(pub1, pub2):
    digest = hashlib.sha256(to_bytes(min(pub1, pub2)) + to_bytes(max(pub1, pub2))).digest()
    return "-".join(f"{int.from_bytes(digest[i:i + 2], 'big') % 10000:04d}" for i in (0, 2, 4))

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

for r in fs_recordings:                           # the attacker has LT and every recording
    guess = toy_crypt(hkdf(LT, b"", b"transport", 32), bytes(12), r["ct"])            # the only use LT offers: try it as a key
    print(guess[:12])
# b'\x1c\xbd\xd3\xa3\xbe\x07\x89\xe7\xc1\xfd\x8e\x1f'
# b'q(M\xbd_\xb9\xd6\xddp\x0fl\\'
# b'\xd9\xb2\xf5\xb4\xc4\xb0T\xdd\x8e\xd4\x86\x7f'
```

</details>

1. Do a Diffie-Hellman exchange with `p = 47`, `g = 5`, `a = 7`, `b = 11`. Show both sides agree.
2. Write a function that recovers an exponent for the public value `pow(11, 4321, 10007)` by brute force and verify it. How many steps did it take?
3. Show that if Mallory sends `B = p - 1 = 22` to an Alice who uses `p = 23`, the shared secret is always 1 or 22, whatever Alice's secret. Test all secrets from 1 to 21.
4. Make an eavesdropper's life harder to check: show that the key an eavesdropper derives from `A` and `B` alone (by multiplying them, `A * B mod P`) is not the shared key from section 4.
5. Using the section 7 `fingerprint` function, compute the code Alice and Bob would both see if the MITM were absent, with the section 4 values of `A` and `B`, and confirm that it is symmetric (`fingerprint(A, B) == fingerprint(B, A)`).
6. In the forward-secrecy simulation, how many different session keys are there among three sessions, and what would change if the client reused one ephemeral private value for all three?

<details>
<summary>Solutions</summary>

1. `A = 5^7 mod 47 = 11`, `B = 5^11 mod 47 = 13`, and both compute `39`.
   ```python no-run
   pp, gg, aa, bb = 47, 5, 7, 11
   print(pow(gg, aa, pp), pow(gg, bb, pp), pow(pow(gg, bb, pp), aa, pp), pow(pow(gg, aa, pp), bb, pp))     # 11 13 39 39
   ```
2. ```python no-run
   public = pow(11, 4321, 10007)
   x, steps = dlog(11, public, 10007)
   print(public, pow(11, x, 10007) == public, steps)     # 5575 True 4321
   ```
   The search found an exponent that reproduces the public value after at most 4321 multiplications, which is feasible only because 10007 is tiny.
3. ```python no-run
   print(sorted({pow(22, secret, 23) for secret in range(1, 22)}))     # [1, 22]
   ```
   Even secrets give `1`, odd secrets give `22`; both are known to Mallory, who chose `B`.
4. The shared secret is `g^(ab)`, not `g^a * g^b = g^(a+b)`, so the product is a different number:
   ```python no-run
   print(session_key(A * B % P) == session_key(pow(B, a, P)))     # False
   ```
5. ```python no-run
   print(fingerprint(A, B), fingerprint(A, B) == fingerprint(B, A))     # 7336-2761-1219 True
   ```
   The function sorts the two public values first, so both users get the same code without having to agree on an order.
6. Three sessions give three different keys because each exchange used fresh private values (`len({r["A"] for r in fs_recordings})` is 3). If the client reused one private value for all three, an attacker who later learned that single value (or solved one discrete logarithm) could compute every session key, which destroys forward secrecy.
   ```python no-run
   print(len({r["A"] for r in fs_recordings}))     # 3
   ```

</details>

### Signatures, Certificates and Using Crypto Safely

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import hashlib, hmac, random, json, ssl

p, q = 61, 53
n = p * q
phi = (p - 1) * (q - 1)
e = 17
d = pow(e, -1, phi)                        # modular inverse (Python 3.8+)

m = 65
c = pow(m, e, n)                           # encrypt with the PUBLIC key (n, e)

s = pow(m, d, n)                           # sign with the PRIVATE key d

lookup = {pow(x, e, n): x for x in range(n)}              # the attacker encrypts every possible message

m1, m2 = 7, 11
c1, c2 = pow(m1, e, n), pow(m2, e, n)
s1, s2 = pow(m1, d, n), pow(m2, d, n)

def icbrt(x):
    lo, hi = 0, x
    while lo < hi:
        mid = (lo + hi) // 2
        if mid ** 3 < x:
            lo = mid + 1
        else:
            hi = mid
    return lo

small = pow(12, 3, n)

def factor(num):
    f = 2
    while num % f:
        f += 1
    return f, num // f

fp, fq = factor(n)

def toy_encrypt(msg, pad):                 # NOT OAEP: pack a random pad value next to the message
    return pow(msg * 16 + pad, e, n)

def toy_decrypt(ct):
    return pow(ct, d, n) // 16

def H(data):
    return hashlib.sha256(data).digest()

def keygen(rng):
    sk = [[rng.randbytes(32), rng.randbytes(32)] for _ in range(256)]       # DEMO: seeded; real code: secrets.token_bytes
    pk = [[H(a), H(b)] for a, b in sk]
    return sk, pk

def bits_of(msg):
    digest = H(msg)
    return [(digest[i // 8] >> (7 - i % 8)) & 1 for i in range(256)]

def sign(sk, msg):
    return [sk[i][bit] for i, bit in enumerate(bits_of(msg))]

def verify(pk, msg, sig):
    return len(sig) == 256 and all(H(sig[i]) == pk[i][bit] for i, bit in enumerate(bits_of(msg)))

sk, pk = keygen(random.Random(42))
msg = b"update-1.4.2.tar.gz sha256=abc123"
sig = sign(sk, msg)

broken = list(sig); broken[0] = bytes(32)
other_sk, other_pk = keygen(random.Random(43))

revealed = set()

def reveal(message):
    for i, bit in enumerate(bits_of(message)):
        revealed.add((i, bit))

messages = [b"message number %d" % i for i in range(10)]
progress = []
for count, message in enumerate(messages, 1):
    reveal(message)
    progress.append((count, len(revealed)))
# [(1, 256), (2, 392), (3, 456), (4, 479), (5, 498), (6, 507), (7, 511), (8, 511), (9, 511), (10, 512)]

def coverage(message):
    return sum((i, b) in revealed for i, b in enumerate(bits_of(message)))

revealed.clear()
reveal(messages[0]); reveal(messages[1])
revealed.clear()
for message in messages:
    reveal(message)

def fingerprint(public):
    return H(b"".join(a + b for a, b in public))

def cert_body(subject, public):
    return json.dumps({"subject": subject, "key": fingerprint(public).hex()}, sort_keys=True).encode()

root_sk, root_pk = keygen(random.Random(100))
inter_sk, inter_pk = keygen(random.Random(101))
leaf_sk, leaf_pk = keygen(random.Random(102))

inter_cert = {"body": cert_body("Toy Intermediate CA", inter_pk), "pk": inter_pk}
inter_cert["sig"] = sign(root_sk, inter_cert["body"])
leaf_cert = {"body": cert_body("example.test", leaf_pk), "pk": leaf_pk}
leaf_cert["sig"] = sign(inter_sk, leaf_cert["body"])
trust_anchor = root_pk                                   # the only key the "browser" already trusts

def verify_chain(leaf, inter, anchor, expected_name):
    if not verify(anchor, inter["body"], inter["sig"]):
        return "intermediate not signed by trusted root"
    if json.loads(inter["body"])["key"] != fingerprint(inter["pk"]).hex():
        return "intermediate key mismatch"
    if not verify(inter["pk"], leaf["body"], leaf["sig"]):
        return "leaf not signed by intermediate"
    if json.loads(leaf["body"])["key"] != fingerprint(leaf["pk"]).hex():
        return "leaf key mismatch"
    if json.loads(leaf["body"])["subject"] != expected_name:
        return "name mismatch"
    return "ok"

forged = dict(leaf_cert, body=cert_body("bank.test", leaf_pk))              # edit the name, keep the old signature

evil_sk, evil_pk = keygen(random.Random(200))
evil_inter = {"body": cert_body("Toy Intermediate CA", evil_pk), "pk": evil_pk}
evil_inter["sig"] = sign(evil_sk, evil_inter["body"])                      # an "intermediate" signed by itself

challenge = b"nonce-from-client-1"
proof = sign(leaf_sk, challenge)

ctx = ssl.create_default_context()
ctx.minimum_version = ssl.TLSVersion.TLSv1_3                                   # refuse anything older than TLS 1.3
```

</details>

1. Use textbook RSA with `p = 11`, `q = 13`, `e = 7`. Compute `n`, `phi`, `d`, encrypt `9`, decrypt it again, and sign `9` and verify the signature.
2. With the section 3 key (`n = 3233`, `e = 17`), encrypt the messages `42`, `100` and `1234`, then recover them from the ciphertexts using only public information.
3. Using the `progress` list from section 4, what is the smallest number of signatures that reveals at least 90 percent of the 512 Lamport secrets?
4. Change the intermediate certificate's subject name in `inter_cert` (keep the old signature) and show which error `verify_chain` reports.
5. Show that the proof signature `proof` from section 5 cannot answer a different challenge, and explain in a sentence why that matters for replay.
6. Write `strict_context()` that returns an `ssl` client context requiring TLS 1.3, with certificate and host name checking enabled, and print its settings.

<details>
<summary>Solutions</summary>

1. ```python no-run
   pp, qq, ee = 11, 13, 7
   nn = pp * qq
   ph = (pp - 1) * (qq - 1)
   dd = pow(ee, -1, ph)
   print(nn, ph, dd)                                # 143 120 103
   ct = pow(9, ee, nn)
   print(ct, pow(ct, dd, nn))                       # 48 9
   sg = pow(9, dd, nn)
   print(sg, pow(sg, ee, nn))                       # 113 9
   ```
   The signature `113` verifies because raising it to the public exponent gives back `9`.
2. Because textbook RSA is deterministic, build a table of every possible message:
   ```python no-run
   ciphers = [pow(x, e, n) for x in (42, 100, 1234)]
   print([lookup[ct] for ct in ciphers])            # [42, 100, 1234]
   ```
3. ```python no-run
   print(next(count for count, total in progress if total >= 0.9 * 512))     # 4
   ```
   After four signatures 479 of 512 (about 94 percent) are public, so a key used four times is almost wide open.
4. ```python no-run
   renamed = dict(inter_cert, body=cert_body("Other CA", inter_pk))
   print(verify_chain(leaf_cert, renamed, trust_anchor, "example.test"))     # intermediate not signed by trusted root
   ```
   The root's signature covered the original body text, so any edit to it breaks the first link.
5. ```python no-run
   print(verify(leaf_cert["pk"], b"a different challenge", proof))           # False
   ```
   A fresh random challenge per connection means a recorded old proof is useless to an attacker replaying it.
6. ```python no-run
   def strict_context():
       context = ssl.create_default_context()
       context.minimum_version = ssl.TLSVersion.TLSv1_3
       return context

   sc = strict_context()
   print(sc.minimum_version.name, sc.check_hostname, sc.verify_mode.name)     # TLSv1_3 True CERT_REQUIRED
   ```

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Diffie-Hellman, Man-in-the-Middle and Forward Secrecy](01-diffie-hellman-and-man-in-the-middle.md) · [Signatures, Certificates and Using Crypto Safely](02-signatures-certificates-and-safe-practice.md)
