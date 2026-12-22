# Key Exchange, Signatures and Using Crypto Safely

Symmetric keys are fast but have to be shared first. This topic covers how strangers agree on a key (Diffie-Hellman), how anyone can verify who wrote something (signatures, certificates and chains of trust), how an attacker in the middle breaks the unauthenticated version, and the practical rules for using cryptography without inventing it yourself.

## Detailed lessons

- [Diffie-Hellman, man-in-the-middle and forward secrecy](01-diffie-hellman-and-man-in-the-middle.md): toy and larger key exchange, why the eavesdropper is stuck, an end-to-end man-in-the-middle simulation, three ways to authenticate the exchange, and forward secrecy shown by a stolen-key experiment
- [Signatures, certificates and using crypto safely](02-signatures-certificates-and-safe-practice.md): textbook RSA and why it is unsafe, a Lamport hash-based signature, a toy certificate chain you can tamper with, revocation, and the rules and decision table for safe practice

The rest of this page is the concept overview and quick reference.

> **Warning: never use home-made cryptography in real systems.** Every primitive here is a small teaching version using only the standard library (the `cryptography` package and PyNaCl are not in it, so they appear in prose only). Real code uses a vetted library or a reviewed protocol such as TLS 1.3.

## 1. The concept

With **symmetric** cryptography both sides need the same secret key, which creates a chicken-and-egg problem: how do two parties who have never met agree on a key without anyone else learning it? **Asymmetric** (public-key) cryptography solves it with key *pairs*: a **private** value you never share and a **public** value you can print on a poster. Three jobs follow:

| Problem | Solution | Example algorithms |
|---------|----------|--------------------|
| Agree on a secret over an open channel | **Key exchange** | Diffie-Hellman, ECDH, X25519 |
| Prove who wrote or approved something | **Digital signature** | Ed25519, ECDSA, RSA-PSS |
| Send a secret to someone using only their public key | **Public-key encryption** | RSA-OAEP, sealed boxes (libsodium) |

An everyday picture: your **public key** is your letterbox, with a slot anyone can drop mail into but only you can open. Your **private key** is the key to the letterbox. A **signature** is a seal only you can press but anyone can recognise. A **certificate** is a notary's note saying "this letterbox really belongs to this person".

Because public-key operations are slow, they are used only to set things up. A key exchange gives a shared secret; a KDF turns it into symmetric keys; authenticated symmetric encryption protects the data. TLS, SSH and secure messengers all follow this recipe.

## 2. Diffie-Hellman in six lines

Two parties each pick a private number, publish a number derived from it, and combine the other's published number with their own private one. Both arrive at the same value, and an eavesdropper who saw only the published numbers cannot easily compute it.

```python
import hashlib, hmac, ssl

p, g = 47, 5                                      # public; real systems use 255-bit curves or 2048-bit primes
a, b = 7, 11                                      # private (fixed here for repeatable output)
A, B = pow(g, a, p), pow(g, b, p)                 # public values that cross the network
shared_a, shared_b = pow(B, a, p), pow(A, b, p)
print(A, B, shared_a == shared_b)                 # 11 13 True

def to_key(shared, context):                      # never use the shared number directly: pass it through a KDF
    return hmac.new(context, shared.to_bytes(2, "big"), hashlib.sha256).digest()

print(to_key(shared_a, b"chat v1").hex()[:16], to_key(shared_a, b"files v1").hex()[:16])    # 7f32d17ed4507342 51d77e1a75899bb9
```

The two derived keys differ because the labels differ: one shared secret, separate keys per purpose. The catch is that nothing in those six lines says *who* the other party is.

## 3. The man-in-the-middle and how it is stopped

If an attacker intercepts the exchange and runs one exchange with each side, each victim ends up sharing a key with the attacker, not with each other. The attacker decrypts, reads or edits, and re-encrypts, and nobody sees an error. The first lesson simulates exactly this.

Encryption cannot fix it, because the problem is not eavesdropping but **not knowing who you agreed the key with**. The cure is to **authenticate** the exchange:

| Method | How | Where you see it |
|--------|-----|------------------|
| **Pre-shared secret** | A MAC over the public values with a key only the two parties hold | VPNs with pre-shared keys, some IoT setups |
| **Fingerprint comparison** | Each side computes a short code from both public values; the humans compare it over another channel | Safety numbers in messengers; SSH host key fingerprints |
| **Signatures and certificates** | Each side signs its public value (and the handshake transcript) with a long-term key whose public half is vouched for by a CA | HTTPS (TLS) |
| **Trust on first use** | Remember the key seen the first time and complain if it ever changes | SSH `known_hosts` |

## 4. Signatures versus MACs

A **MAC** uses a shared secret. Either holder can produce a valid tag, so it proves "someone with the key sent this", not *which* of them. A **signature** is made with a private key that only one party holds and checked with a public key anyone holds, so it proves origin to third parties. A tiny demonstration with textbook RSA (tiny key, signing a digest; for illustration only):

```python
shared_key = b"alice-and-bob-share-this"
msg = b"transfer 100 to carol"
t_alice = hmac.new(shared_key, msg, hashlib.sha256).digest()
t_bob = hmac.new(shared_key, msg, hashlib.sha256).digest()
print(t_alice == t_bob)                           # True   either key holder can produce the identical tag

n, e, d = 3233, 17, 2753                          # toy RSA key: public (n, e), private d
def digest_num(message):                          # sign a hash of the message, reduced to fit this tiny modulus
    return int.from_bytes(hashlib.sha256(message).digest(), "big") % n

def rsa_sign(message):
    return pow(digest_num(message), d, n)         # needs the private key d

def rsa_verify(message, signature):
    return pow(signature, e, n) == digest_num(message)    # needs only the public key

sig = rsa_sign(msg)
print(sig, rsa_verify(msg, sig))                                       # 1488 True
print(rsa_verify(b"transfer 900 to carol", sig), rsa_verify(msg + b" ", sig))    # False False
```

The signature verifies for the original text and fails for edited text. With a modulus this small a random edit would still pass by chance about once in 3233 tries, which is one more reason this is a toy: real signatures use 2048-bit RSA or 256-bit elliptic curves with padding. The second lesson shows what goes wrong with textbook RSA, and a hash-based Lamport signature.

## 5. Trust: certificates and chains

A signature is only useful if you know the public key is genuinely the signer's. A **certificate** is a signed statement "this public key belongs to this name", issued by a **certificate authority (CA)**. Clients carry a small set of **root** CA keys they trust. Servers send a certificate signed by an **intermediate** CA, which is itself signed by a root. A client checks every signature up the chain, the validity dates and the host name, and then asks the server to prove it holds the private key by signing a fresh challenge.

Trust can be wrong or can break:

- A CA can make a mistake or be compromised. Public **transparency logs** of issued certificates let owners notice wrong issuance.
- A server key can leak. **Short lifetimes**, **revocation** (CRL, OCSP) and **rotation** limit the damage; **forward secrecy** protects past traffic.
- A client that disables verification (for example `verify=False`) removes the whole mechanism and re-opens the man-in-the-middle.

## 6. Using crypto safely

| Rule | Why |
|------|-----|
| Use vetted libraries and **high-level APIs** (PyNaCl `SecretBox` and `SigningKey`, `cryptography` `Fernet`, AEAD classes) | The API makes the dangerous choices (algorithm, nonce, padding, constant-time code) for you |
| **Never reuse a nonce** (or a one-time key) | A repeated nonce can reveal plaintext or keys; use libraries that generate it |
| **Never invent a protocol** | Combining good primitives wrongly is how experts still fail; use TLS 1.3, SSH or Noise |
| **Authenticate everything** | Encryption alone, or key exchange alone, is open to tampering and man-in-the-middle |
| **Check protocol and certificate settings** | Old versions and disabled verification are the common real-world holes |
| Keep keys out of code; rotate; plan revocation | A leaked key is a total failure unless you can replace it |

The standard library already gives safe defaults for TLS clients, which you can check and tighten:

```python
ctx = ssl.create_default_context()
print(ctx.minimum_version.name, ctx.check_hostname, ctx.verify_mode.name)    # TLSv1_2 True CERT_REQUIRED
```

The default context demands a valid certificate chain and host name and refuses old protocol versions. The bad habits are the opposite: `ssl._create_unverified_context()`, `check_hostname = False`, or `verify=False` in an HTTP client.

What real code looks like (shown as text because these packages are not in the standard library):

```text
# PyNaCl (libsodium)
box = nacl.secret.SecretBox(key)            # symmetric authenticated encryption, nonce handled for you
signed = nacl.signing.SigningKey.generate().sign(b"release")      # signatures without choosing parameters

# cryptography package
Fernet(Fernet.generate_key()).encrypt(b"message")                 # one object, authenticated
```

## 7. Which tool for which job

| You need to... | Use |
|----------------|-----|
| Agree a key between strangers | Authenticated ephemeral key exchange (TLS 1.3, X25519 in a reviewed protocol) |
| Prove who published an update or document | A signature (Ed25519 or similar), verified with a trusted public key |
| Prove a webhook came from a partner you share a secret with | HMAC, compared with `hmac.compare_digest` |
| Encrypt data in transit or at rest | AEAD (AES-GCM, ChaCha20-Poly1305) or a high-level box |
| Encrypt to a recipient's public key | A sealed box or hybrid scheme from a library, never textbook RSA |
| Store passwords | A slow salted hash (Argon2id, scrypt, bcrypt), see the [key derivation topic](../key-derivation-and-management/README.md) |

## 8. Where this appears in real systems

- **HTTPS and TLS 1.3:** ephemeral key exchange for forward secrecy, a certificate signature to authenticate the server, HKDF for the keys, AEAD for the traffic.
- **SSH:** host keys with trust on first use; user logins with key pairs instead of passwords.
- **Software updates and package signing:** signatures verified by a built-in public key, so a hijacked mirror cannot push a malicious update.
- **Git commit and tag signing, container image signing:** signatures that let others check who produced an artefact.
- **Secure messengers:** key exchange plus safety numbers; keys that change as the conversation continues.
- **Passkeys and security keys:** a private key stays on your device and signs a challenge from the site; the site stores only the public key.
- **Tokens such as JWTs signed with a private key:** services verify them with a published public key, and rotate keys by key identifier.

## 9. Common mistakes

- Unauthenticated Diffie-Hellman, or calling "encrypted" the same as "secure".
- Textbook RSA, short keys, or RSA without OAEP and PSS padding.
- Using a MAC where a third party has to verify, or a signature where a MAC would be simpler and faster.
- Reusing a nonce or a one-time signature key.
- Not signing context (time, purpose, recipient), so valid signatures are replayed.
- Turning off certificate or host name verification to silence an error.
- No plan to revoke and replace a leaked key.
- Writing your own protocol, handshake or "lightweight" cipher.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What does Diffie-Hellman do? | Lets two parties agree on a shared secret over an open channel; an eavesdropper would have to solve a discrete logarithm. |
| What does it not do? | Authenticate: without a signature or other proof of identity, a man-in-the-middle can run one exchange with each side. |
| How do you stop a man-in-the-middle? | Authenticate the exchange: sign the handshake (certificates), MAC it with a pre-shared key, compare fingerprints, or trust on first use. |
| What is forward secrecy? | Ephemeral per-session keys, so stealing long-term keys later does not decrypt recorded past sessions. |
| What does a signature give that a MAC does not? | Anyone can verify it with a public key, only the private key holder can create it, so it proves origin to third parties. |
| Why is textbook RSA unsafe? | It is deterministic and malleable, can be broken for small messages or small keys, and needs OAEP or PSS padding through a library. |
| Why can a Lamport key sign only once? | Each signature reveals half of the private values; a few signatures reveal enough to forge any message. |
| What is a certificate chain? | A path of signed name-to-key statements from the server's certificate through intermediates to a trusted root, checked along with dates and host name. |
| What do you do after a private key leaks? | Revoke it, replace it, find the cause and review what it signed; short lifetimes, rotation and forward secrecy limit the damage beforehand. |
| What are the main safety rules? | Vetted libraries and high-level APIs, never reuse nonces, never invent protocols, authenticate everything, check TLS versions and certificate verification. |

## Sources

- [RFC 8446: TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446.html): static RSA removed, forward secrecy
- [RFC 8996](https://www.rfc-editor.org/rfc/rfc8996.html): TLS 1.0 and 1.1 deprecated
- [NIST SP 800-57 Part 1](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf): key sizes and strengths
- [CWI: factoring a 512-bit RSA modulus](https://cwi.nl/en/news/security-of-e-commerce-threatened-by-512-bit-number-factorization)
- [NIST post-quantum project](https://csrc.nist.gov/projects/post-quantum-cryptography): FIPS 203, 204, 205
- [NIST FIPS 205](https://csrc.nist.gov/pubs/fips/205/final): SLH-DSA is based on SPHINCS+
- [NIST SP 800-208](https://csrc.nist.gov/pubs/sp/800/208/final): LMS and XMSS
- [Cloudflare: post-quantum in 2024](https://blog.cloudflare.com/pq-2024/): hybrid key exchange in TLS
- [OpenSSH manual](https://man.openbsd.org/ssh.1): known_hosts and changed host keys
- [Python: ssl](https://docs.python.org/3/library/ssl.html#ssl.create_default_context): default context settings

Back to the [part overview](../README.md).
