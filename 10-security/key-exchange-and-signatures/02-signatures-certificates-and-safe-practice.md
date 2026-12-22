# Signatures, Certificates and Using Crypto Safely

**Prerequisites:** [Key exchange, signatures and using crypto safely](README.md), [Diffie-Hellman and man-in-the-middle](01-diffie-hellman-and-man-in-the-middle.md) (why the exchange needs authenticating), [cryptography and TLS lab](../../07-networking/tls-security/01-cryptography-and-tls-lab.md) (certificates and a real handshake on localhost). **You will learn (by running real code):** what a **digital signature** gives you that a MAC does not, how **textbook RSA** works with tiny numbers and why it is unsafe without padding, how a **hash-based one-time signature (Lamport)** is built from SHA-256 and why its key must never be reused, how a **chain of trust** of certificates verifies (a toy version you can tamper with), what happens when a key is compromised, and the practical rules for using cryptography safely.

> **Warning: never use home-made cryptography in real systems.** Everything below is a teaching toy: textbook RSA with two-digit primes, a Lamport signature written from scratch, a toy "certificate" format. Real code uses vetted libraries and high-level APIs: PyNaCl (libsodium: `SigningKey`, `SecretBox`, `Box`), or the `cryptography` package (`Ed25519PrivateKey`, `Fernet`, AEAD classes). Neither is in the standard library, so this page uses `hashlib`, `hmac`, `json`, `ssl` and a seeded `random.Random` (so output is reproducible; real key generation uses `secrets` or the library).

## 1. In plain words

A **wax seal** on a letter says "this really came from the duke, and nobody has changed it". The duke owns the only signet ring, but anyone can look at the seal and recognise the pattern. A **digital signature** is the same idea in mathematics: you sign with a **private key** that only you hold, and anyone holding your **public key** can check the signature, but cannot make one.

Compare a **MAC** (HMAC), which is like a secret handshake between two friends: either friend can produce the handshake, so it proves that *one of the two* sent the message, but neither can prove to a stranger *which* one. A signature can be checked by anyone and made only by the key holder, so it works across organisations that never shared a secret: software updates, certificates, signed documents.

Signatures need one more ingredient: **how do I know this public key really belongs to that person?** That is the job of **certificates** and **chains of trust**, which sign public keys.

## 2. What signatures give

| Property | Hash | MAC (HMAC) | Digital signature |
|----------|------|------------|-------------------|
| Detects changes | yes (if the hash is delivered safely) | yes | yes |
| Needs a secret | no | yes, shared by both sides | private key to sign, public key to verify |
| Who can create it | anyone | either key holder | only the private key holder |
| Who can check it | anyone | only key holders | anyone with the public key |
| Proves origin to a third party (**non-repudiation**) | no | no | yes, as long as the private key was kept secret |
| Speed | very fast | very fast | slower (but only a hash is signed) |

You almost never sign the message directly: you sign a **hash** of it. That keeps signatures short and fast, and the hash's collision resistance stops an attacker from swapping in a different message with the same digest. Real signature APIs do this internally (`sign(message)`), so you pass the whole message.

Signatures give integrity and authenticity. They do **not** give confidentiality (the message stays readable) or freshness: a valid old signed message can be replayed unless you include a counter, timestamp or nonce inside what is signed.

## 3. Textbook RSA with tiny numbers

RSA is the classic public-key system. Its security rests on the difficulty of **factoring** a large number into its two prime factors. The recipe, with two-digit primes so you can follow the arithmetic:

1. Choose primes `p = 61`, `q = 53`; the public modulus is `n = p * q = 3233`.
2. Compute `phi = (p - 1) * (q - 1) = 3120`.
3. Choose a public exponent `e = 17` (coprime to `phi`) and compute the private exponent `d` with `d * e = 1 (mod phi)`.
4. **Encrypt** a number `m < n`: `c = m^e mod n`. **Decrypt:** `m = c^d mod n`.
5. **Sign** with the private exponent: `s = m^d mod n`. **Verify** with the public one: `s^e mod n` should equal `m`.

```python
import hashlib, hmac, random, json, ssl

p, q = 61, 53
n = p * q
phi = (p - 1) * (q - 1)
e = 17
d = pow(e, -1, phi)                        # modular inverse (Python 3.8+)
print(n, phi, d)                           # 3233 3120 2753

m = 65
c = pow(m, e, n)                           # encrypt with the PUBLIC key (n, e)
print(c, pow(c, d, n))                     # 2790 65

s = pow(m, d, n)                           # sign with the PRIVATE key d
print(s, pow(s, e, n) == m)                # 588 True
```

It works, and it is **completely unsafe as written**. Textbook RSA (no padding) has several flaws, each easy to demonstrate:

**It is deterministic.** The same message always gives the same ciphertext, so an attacker who can guess likely messages just encrypts the guesses with the public key and compares. With a tiny message space they can encrypt *every* message and build a lookup table:

```python
print(pow(65, e, n) == pow(65, e, n))                     # True   always the same ciphertext
lookup = {pow(x, e, n): x for x in range(n)}              # the attacker encrypts every possible message
print([lookup[ct] for ct in (2790, 588)])                 # [65, 2611]
```

**It is malleable.** Because `(m1^e)(m2^e) = (m1*m2)^e`, an attacker can multiply two ciphertexts and obtain a valid ciphertext of the product, without the private key. The same algebra lets them **forge signatures**: from the signatures of two messages they can build the signature of the product:

```python
m1, m2 = 7, 11
c1, c2 = pow(m1, e, n), pow(m2, e, n)
print(pow(c1 * c2 % n, d, n), m1 * m2 % n)               # 77 77   the product ciphertext decrypts to the product
s1, s2 = pow(m1, d, n), pow(m2, d, n)
print(pow(s1 * s2 % n, e, n) == m1 * m2 % n)             # True    a valid signature for 77, made without d
```

**Small messages with a small exponent do not wrap.** If `m^e` is smaller than `n`, the modulo never happens and the attacker just takes an ordinary root. Take `e = 3` and `m = 12`: `12^3 = 1728 < 3233`, so the "ciphertext" is `1728` and a plain integer cube root recovers `12` with no key at all:

```python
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
print(small, icbrt(small))                               # 1728 12
```

**The modulus is tiny, so it can be factored.** Trial division splits `3233` immediately, and knowing the factors gives the private key:

```python
def factor(num):
    f = 2
    while num % f:
        f += 1
    return f, num // f

fp, fq = factor(n)
print(fp, fq, pow(e, -1, (fp - 1) * (fq - 1)) == d)      # 53 61 True
```

The attacker computed `d` from public information only. A real RSA modulus is 2048 bits or more (a number with over 600 digits), and no known classical algorithm factors such numbers at practical cost, but short keys (512 bits and below) have been factored in practice, so size matters.

**The cure is padding.** Real RSA never encrypts the raw message. It first wraps it in a randomised, structured encoding: **OAEP** for encryption and **PSS** for signatures. Randomisation makes equal messages produce different ciphertexts, and the structure breaks the multiplicative algebra, because a product of valid encodings is not a valid encoding. A toy version shows the first effect (this is **not** real padding, only an illustration of why randomisation helps):

```python
def toy_encrypt(msg, pad):                 # NOT OAEP: pack a random pad value next to the message
    return pow(msg * 16 + pad, e, n)

def toy_decrypt(ct):
    return pow(ct, d, n) // 16

print(toy_encrypt(5, 1), toy_encrypt(5, 2))              # 2718 1859
print(toy_decrypt(toy_encrypt(5, 1)), toy_decrypt(toy_encrypt(5, 2)))     # 5 5
```

The same message now encrypts to different ciphertexts, so the lookup table no longer works. Take-away: **never implement RSA yourself, and never use it without a vetted padding scheme through a library.** For new designs, prefer elliptic-curve signatures such as Ed25519, which have smaller keys, no padding to get wrong and are fast.

## 4. A hash-based one-time signature (Lamport)

RSA relies on factoring being hard. There is a completely different way to sign, using only a hash function, invented by Leslie Lamport. The idea for signing a 256-bit message digest:

- **Private key:** 256 pairs of random 32-byte values. For each bit position `i` there are two secrets, `sk[i][0]` and `sk[i][1]`.
- **Public key:** the hash of every secret, `pk[i][b] = SHA-256(sk[i][b])`.
- **Sign:** hash the message to 256 bits. For each bit position reveal the secret that matches that bit (`sk[i][0]` if the bit is 0, `sk[i][1]` if it is 1).
- **Verify:** hash the message again and check that `SHA-256(revealed[i])` equals `pk[i][bit_i]` for every position.

Forging a signature for another message would need a pre-image for the hash of a secret you have never seen. The cost is size and a **one-time** rule, as we shall see.

```python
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
print(len(sig), sum(len(x) for x in sig))                # 256 8192
print(verify(pk, msg, sig))                              # True
```

The signature is 256 values of 32 bytes, 8192 bytes in all, and the public key (512 hashes) is 16 384 bytes: enormous beside a 64-byte elliptic-curve signature. In exchange, security depends only on the hash function. Now tamper with everything an attacker could:

```python
print(verify(pk, msg + b"!", sig))                       # False   the message was changed
broken = list(sig); broken[0] = bytes(32)
print(verify(pk, msg, broken))                           # False   one revealed secret was altered
other_sk, other_pk = keygen(random.Random(43))
print(verify(other_pk, msg, sig))                        # False   signed with a different key pair
```

### Why the key is one-time only

Each signature reveals half of the secrets (one of the two per position). Sign a second message with the same key and you reveal more. Count how many of the 512 secrets become public as signatures accumulate:

```python
revealed = set()

def reveal(message):
    for i, bit in enumerate(bits_of(message)):
        revealed.add((i, bit))

messages = [b"message number %d" % i for i in range(10)]
progress = []
for count, message in enumerate(messages, 1):
    reveal(message)
    progress.append((count, len(revealed)))
print(progress)
# [(1, 256), (2, 392), (3, 456), (4, 479), (5, 498), (6, 507), (7, 511), (8, 511), (9, 511), (10, 512)]
```

After one signature 256 of 512 secrets are public (half). After ten, **all 512** are public, and the attacker can sign any message at all. Even after only a few signatures the attacker can *search*: try many variations of a forged message until its digest bits all fall inside the revealed set. The code below counts how many of the 256 digest bits of a random forgery are already covered:

```python
def coverage(message):
    return sum((i, b) in revealed for i, b in enumerate(bits_of(message)))

revealed.clear()
reveal(messages[0]); reveal(messages[1])
print(len(revealed), coverage(b"forged one"), coverage(b"forged two"))       # 392 199 209
revealed.clear()
for message in messages:
    reveal(message)
print(len(revealed), coverage(b"forged one"))                                # 512 256
```

With two signatures a random forgery has about 200 of 256 bits covered, which is not enough (it needs all 256); with ten signatures every bit is covered. **A Lamport key pair signs exactly one message.** Real hash-based schemes (the stateful XMSS and LMS, specified in NIST SP 800-208, and the stateless SLH-DSA of FIPS 205, which is based on SPHINCS+) combine many one-time keys under a tree of hashes (a **Merkle tree**) so a single public key can sign many messages, and the stateful ones (XMSS, LMS) must track which one-time key has been used. The same warning appears elsewhere: **never reuse a one-time value** (nonces in AEAD ciphers, the per-signature secret in some elliptic-curve signatures).

## 5. Certificates and chains of trust

A signature proves that the holder of a key made a statement. A **certificate** is a signed statement binding a **name** to a **public key**: "this public key belongs to `example.test`", signed by a **certificate authority (CA)**. The browser or operating system ships with a list of CA root keys it trusts (the **trust anchors**). Roots rarely sign servers directly; they sign **intermediate** CAs, which sign server certificates. Verification walks the **chain**:

```text
trust anchor (root CA public key, already on your device)
        |  signs
        v
intermediate CA certificate  (name + public key)
        |  signs
        v
server certificate           (name + public key)   <-- what the website sends
```

Below is a toy version using the Lamport scheme from section 4 (each key signs exactly one thing, as it must). A certificate body is the subject name plus a fingerprint of the subject's public key. `verify_chain` checks every link and finally the name:

```python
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

print(verify_chain(leaf_cert, inter_cert, trust_anchor, "example.test"))      # ok
```

Now attack it three ways. An attacker might serve the genuine certificate while claiming to be another site; edit the certificate to name another site; or present a certificate chain signed by a CA the client does not trust:

```python
print(verify_chain(leaf_cert, inter_cert, trust_anchor, "bank.test"))        # name mismatch

forged = dict(leaf_cert, body=cert_body("bank.test", leaf_pk))              # edit the name, keep the old signature
print(verify_chain(forged, inter_cert, trust_anchor, "bank.test"))          # leaf not signed by intermediate

evil_sk, evil_pk = keygen(random.Random(200))
evil_inter = {"body": cert_body("Toy Intermediate CA", evil_pk), "pk": evil_pk}
evil_inter["sig"] = sign(evil_sk, evil_inter["body"])                      # an "intermediate" signed by itself
print(verify_chain(leaf_cert, evil_inter, trust_anchor, "example.test"))     # intermediate not signed by trusted root
```

Each failure is a different broken link: the name does not match what the user asked for, the signature does not cover the edited text, and the chain does not lead back to a key the client already trusts. Finally, a certificate only says "this public key belongs to this name". The server must also **prove it holds the matching private key**, by signing a fresh challenge from the client (in TLS, by signing the handshake transcript):

```python
challenge = b"nonce-from-client-1"
proof = sign(leaf_sk, challenge)
print(verify(leaf_cert["pk"], challenge, proof))                           # True
print(verify(leaf_cert["pk"], challenge, sign(evil_sk, challenge)))        # False   an impostor holds a different private key
print(verify(leaf_cert["pk"], b"nonce-from-client-2", proof))              # False   an old proof cannot answer a new challenge
```

Real certificates (X.509) add what the toy omits: validity dates, the allowed uses of the key, alternative names (a certificate lists the host names it covers), serial numbers, and extension fields. Browsers also check the host name against those names and refuse expired or untrusted certificates. The [TLS lab](../../07-networking/tls-security/01-cryptography-and-tls-lab.md) shows a real certificate and handshake on localhost.

## 6. When a key is compromised: revocation and recovery

A private key can leak: a backup is copied, a server is breached, a developer pushes it to a public repository. Because anyone with the private key can sign as you, you need ways to **end its authority** and to **limit the damage window**:

| Mechanism | Idea | Trade-off |
|-----------|------|-----------|
| **Short lifetimes** | Certificates and tokens expire quickly (days to months, never years) | A stolen key stops working by itself; needs automation to renew |
| **Revocation lists (CRL)** | The CA publishes a signed list of revoked serial numbers | Clients must download and check; lists can be large or stale |
| **Online status (OCSP, stapling)** | Ask the CA "is this certificate still good?", or have the server attach a fresh signed answer | Extra network request or server work; clients differ on whether they fail open or closed |
| **Key rotation** | Replace the key pair on a schedule and when exposure is suspected | Needs an overlap period and everything that trusts the old key updated |
| **Key pinning or trust-on-first-use** (SSH-style) | Remember the expected key and warn when it changes | Strong against rogue CAs; operational pain when keys change legitimately |
| **Transparency logs** | Public, append-only logs of issued certificates so wrong issuance can be noticed | Detection after the fact, not prevention |

The practical response to a leaked private key, in order: **revoke** (ask the issuer to revoke the certificate, or disable the key in your service), **replace** (generate a new key pair and obtain a new certificate or re-issue tokens), **find the cause** (how did it leak, and what else leaked beside it), and **review what the key could sign** since the leak. For forged software updates, the signing key is the crown jewel, which is why release-signing keys are often kept in an HSM and used by a tightly controlled process. A leaked key also reminds you why **forward secrecy** (previous lesson) matters: with ephemeral key exchange, a stolen signing key lets an attacker impersonate you from now on but does not decrypt the past.

## 7. Using cryptography safely: the practical rules

1. **Use vetted libraries and high-level APIs.** In Python: PyNaCl (libsodium) for `SecretBox` (symmetric authenticated encryption), `Box` (public-key authenticated encryption), `SigningKey` (signatures); or the `cryptography` package: `Fernet` for simple symmetric needs, `AESGCM` or `ChaCha20Poly1305` for AEAD, `Ed25519PrivateKey` for signatures, `HKDF`, `Scrypt`. Prefer the API that makes the choices for you. The shape of such code, shown as plain text because those packages are not in the standard library:

   ```text
   # PyNaCl (libsodium): the library chooses the algorithm, nonce handling and authentication
   box = nacl.secret.SecretBox(key)            # key: 32 random bytes from nacl.utils.random
   encrypted = box.encrypt(b"message")         # a random nonce is generated and stored in the output
   plain = box.decrypt(encrypted)              # raises CryptoError if tampered with

   signing_key = nacl.signing.SigningKey.generate()
   signed = signing_key.sign(b"release 1.4.2")                       # message plus signature
   signing_key.verify_key.verify(signed)                             # raises BadSignatureError if altered

   # cryptography package: Fernet = authenticated symmetric encryption in one object
   token = Fernet(Fernet.generate_key()).encrypt(b"message")
   ```

2. **Never reuse a nonce** under one key (and never reuse a one-time signature key): prefer libraries that generate nonces for you, large random nonces, or nonce-misuse-resistant modes.
3. **Never invent protocols.** Composing good primitives into a new handshake is where experts still make mistakes. Use TLS 1.3 (or TLS 1.2 with modern settings), SSH, Noise-based designs or other reviewed protocols.
4. **Authenticate everything:** AEAD and not bare encryption; authenticated key exchange and not bare Diffie-Hellman; verify before you decrypt or act.
5. **Keep keys out of code and Git**, separate them by purpose, rotate them, and prefer a key-management service. See [key derivation, randomness and key management](../key-derivation-and-management/README.md) and [secrets and supply chain](../secrets-and-supply-chain/README.md).
6. **Check protocol versions** and certificate validation. The standard library's default client context already demands valid certificates and host names and a modern minimum version, and you can tighten it:

```python
ctx = ssl.create_default_context()
print(ctx.minimum_version.name, ctx.check_hostname, ctx.verify_mode.name)       # TLSv1_2 True CERT_REQUIRED
ctx.minimum_version = ssl.TLSVersion.TLSv1_3                                   # refuse anything older than TLS 1.3
print(ctx.minimum_version.name)                                                 # TLSv1_3
```

   Current guidance is TLS 1.2 as the minimum with TLS 1.3 preferred; SSL and TLS 1.0 and 1.1 are retired. The classic mistakes are `verify=False` in an HTTP client, `ssl._create_unverified_context()`, and turning off host name checks "just for the test" and shipping that.
7. **Post-quantum:** a large enough quantum computer would break RSA and elliptic-curve key exchange and signatures, while symmetric ciphers and hashes are affected much less (larger key sizes suffice). NIST published its first post-quantum standards (FIPS 203, 204 and 205) in 2024, and some TLS deployments already combine a classical and a post-quantum key exchange; check current library support instead of building your own.

## 8. Which tool for which job

| You need to... | Use | Do not use |
|----------------|-----|------------|
| Check a download was not corrupted | A hash (SHA-256), published through a trusted channel | MD5 or SHA-1 for security |
| Prove a webhook or API request came from your partner | HMAC with a shared secret, compared with `hmac.compare_digest` | A bare hash; `==` for comparing |
| Let anyone verify who published software, a token or a document | A signature (Ed25519, or RSA-PSS or ECDSA where required) | A MAC (verifiers could forge) |
| Keep data private and tamper-proof | AEAD (AES-GCM, ChaCha20-Poly1305) or a high-level box (`SecretBox`, Fernet) | Raw AES or XOR streams, home-made encrypt-then-MAC |
| Agree a key between strangers | Authenticated ephemeral key exchange: TLS 1.3, or X25519 inside a reviewed protocol | Raw Diffie-Hellman, or encrypting a random key with textbook RSA |
| Encrypt to someone's public key | A sealed-box or hybrid scheme (`SealedBox`, RSA-OAEP, ECIES) from a library | Textbook RSA |
| Store a user's password | A slow salted password hash (Argon2id, scrypt, bcrypt) | Plain SHA-256, or reversible encryption |
| Protect a service connection | TLS with certificate and host name verification | A custom encrypted socket; `verify=False` |
| Derive several keys from one secret | HKDF (or a KDF from a library) | Reusing one key for several jobs |

## 9. Common mistakes

- Treating textbook RSA as encryption: no padding, tiny exponents, short keys.
- Signing a message without covering the context (a timestamp, a purpose, the recipient), so a valid signature is replayed in another setting.
- Reusing a one-time key or nonce.
- Verifying a signature but not **what was signed**, or verifying the signature and ignoring the result.
- Trusting a certificate without checking the host name, expiry and chain, or disabling verification in development and shipping it.
- Treating a MAC as a signature (and vice versa) for third-party proof.
- Keeping signing keys in the same repository, container image or laptop as everyday work.
- No revocation or rotation plan, so a leak has no remedy.
- Rolling your own protocol, or composing primitives from blog posts.

## 10. Two real-world examples

Both are illustrative scenarios, not reports of specific incidents.

**Example 1: Signed software updates.** A project publishes releases to mirrors it does not control. Each release file has a published signature made with the project's offline release key; the updater ships with the matching public key built in. When a mirror is compromised and serves a modified package, the updater's signature check fails and the update is refused, even though the download came over a perfectly "secure" connection to the wrong party. The compromise of the *signing* key is the real risk, which is why it lives in an HSM or an offline machine, why releases are signed by a small automated process, and why there is a documented procedure to revoke and replace it.

**Example 2: A certificate chain that stops at the wrong place.** A service connects to a partner's API. A developer, annoyed by a certificate error caused by a missing intermediate certificate on the partner's server, sets the HTTP client to skip verification. Everything works, and now any network attacker between the two services can present their own certificate and read or modify all traffic, because the client no longer checks the chain or the name. The right fix is to repair the chain (serve the intermediate) or add the partner's CA to the client's trust store deliberately, and keep verification on.

## 11. Practice

1. Use textbook RSA with `p = 11`, `q = 13`, `e = 7`. Compute `n`, `phi`, `d`, encrypt `9`, decrypt it again, and sign `9` and verify the signature.
2. With the section 3 key (`n = 3233`, `e = 17`), encrypt the messages `42`, `100` and `1234`, then recover them from the ciphertexts using only public information.
3. Using the `progress` list from section 4, what is the smallest number of signatures that reveals at least 90 percent of the 512 Lamport secrets?
4. Change the intermediate certificate's subject name in `inter_cert` (keep the old signature) and show which error `verify_chain` reports.
5. Show that the proof signature `proof` from section 5 cannot answer a different challenge, and explain in a sentence why that matters for replay.
6. Write `strict_context()` that returns an `ssl` client context requiring TLS 1.3, with certificate and host name checking enabled, and print its settings.

<details>
<summary>Solutions</summary>

1. ```python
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
   ```python
   ciphers = [pow(x, e, n) for x in (42, 100, 1234)]
   print([lookup[ct] for ct in ciphers])            # [42, 100, 1234]
   ```
3. ```python
   print(next(count for count, total in progress if total >= 0.9 * 512))     # 4
   ```
   After four signatures 479 of 512 (about 94 percent) are public, so a key used four times is almost wide open.
4. ```python
   renamed = dict(inter_cert, body=cert_body("Other CA", inter_pk))
   print(verify_chain(leaf_cert, renamed, trust_anchor, "example.test"))     # intermediate not signed by trusted root
   ```
   The root's signature covered the original body text, so any edit to it breaks the first link.
5. ```python
   print(verify(leaf_cert["pk"], b"a different challenge", proof))           # False
   ```
   A fresh random challenge per connection means a recorded old proof is useless to an attacker replaying it.
6. ```python
   def strict_context():
       context = ssl.create_default_context()
       context.minimum_version = ssl.TLSVersion.TLSv1_3
       return context

   sc = strict_context()
   print(sc.minimum_version.name, sc.check_hostname, sc.verify_mode.name)     # TLSv1_3 True CERT_REQUIRED
   ```

</details>

## 12. Check yourself

1. What can a signature do that a MAC cannot?
2. Why do you sign a hash of the message and not the message itself?
3. Name three reasons textbook RSA is unsafe.
4. What does padding such as OAEP or PSS add?
5. Why can a Lamport key sign only one message?
6. What does a certificate bind together, and what does a client check along a chain?
7. A private signing key leaks. What do you do, and what limits the damage ahead of time?
8. Give four of the real rules for not rolling your own cryptography.

<details>
<summary>Answers</summary>

1. A signature can be verified by anyone with the public key, but only the private key holder can make it, so it proves origin to a third party (non-repudiation). A MAC can be created by either holder of the shared key.
2. It keeps signatures short and fast whatever the message size, and the hash's collision resistance stops an attacker from swapping in another message with the same digest.
3. It is deterministic (dictionary attacks), malleable (products of ciphertexts and signatures), small messages with small exponents do not wrap around the modulus, and tiny moduli can be factored. Real RSA needs OAEP or PSS and 2048-bit or larger keys, through a library.
4. Randomisation (equal messages encrypt differently) and structure that breaks the algebraic relationships an attacker exploits.
5. Each signature reveals half of the private values (one per bit position). More signatures reveal more, until an attacker has enough to sign any message.
6. A name and a public key, signed by an issuer. The client checks each signature up the chain to a trusted root, the validity dates and the host name, and the server proves possession of the private key by signing a fresh challenge.
7. Revoke the certificate or key, replace it, find the cause and review what it signed. Short lifetimes, rotation, HSM storage and forward secrecy limit the damage in advance.
8. Use vetted libraries and high-level APIs; never reuse nonces or one-time keys; never invent protocols; authenticate everything and verify before you decrypt; keep keys out of code and rotate them; check TLS versions and never disable certificate verification.

</details>

[Back to Security](../README.md)
