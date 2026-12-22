# Key Exchange, Signatures and Using Crypto Safely: One-Page Summary

## Key facts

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

## Pitfalls

- Running Diffie-Hellman with no authentication, which a man in the middle defeats.
- Treating textbook RSA as usable: it has no padding, so it is deterministic and malleable.
- Reusing a one-time signature key.
- Trusting a certificate without checking the chain, the name and revocation.
- Rolling your own protocol instead of a high-level library API.

## Self-check

- **What problem does Diffie-Hellman solve, and what does it not solve?** It lets two parties with no prior shared secret agree on one over an open channel. It does not tell either party who is at the other end (no authentication).
- **Why can the legitimate parties compute `g^(ab)` quickly but the eavesdropper cannot recover `a`?** Square-and-multiply makes modular exponentiation cost about the number of bits; going backwards needs a discrete logarithm, for which no efficient algorithm is known at standard sizes (trying every exponent costs about the size of the number itself).
- **In the man-in-the-middle simulation, who shares a key with whom, and why does neither victim see an error?** Alice shares a key with Mallory and Bob shares a different one with Mallory; Alice and Bob share none. Each side's keys and messages are internally consistent, so nothing looks wrong without an identity check.
- **Name three ways to authenticate a key exchange.** A pre-shared key (MAC on the public values), comparing a fingerprint out of band, and signatures with certificates (TLS); also pinning the peer's key on first use.
- **Why must the shared Diffie-Hellman value go through a KDF, and what should be mixed into the derivation?** The raw number has structure and is not a uniform key; HKDF turns it into proper keys. Mix in a protocol label and the handshake transcript (both public values) so keys are bound to this exchange and purpose.
- **Why validate the peer's public value?** A malicious peer can send degenerate values such as 1 or `p - 1` that force the shared secret into a tiny, known set.
- **What can a signature do that a MAC cannot?** A signature can be verified by anyone with the public key, but only the private key holder can make it, so it proves origin to a third party (non-repudiation). A MAC can be created by either holder of the shared key.
- **Why do you sign a hash of the message and not the message itself?** It keeps signatures short and fast whatever the message size, and the hash's collision resistance stops an attacker from swapping in another message with the same digest.
- **Name three reasons textbook RSA is unsafe.** It is deterministic (dictionary attacks), malleable (products of ciphertexts and signatures), small messages with small exponents do not wrap around the modulus, and tiny moduli can be factored. Real RSA needs OAEP or PSS and 2048-bit or larger keys, through a library.
- **What does padding such as OAEP or PSS add?** Randomisation (equal messages encrypt differently) and structure that breaks the algebraic relationships an attacker exploits.
- **Why can a Lamport key sign only one message?** Each signature reveals half of the private values (one per bit position). More signatures reveal more, until an attacker has enough to sign any message.
- **What does a certificate bind together, and what does a client check along a chain?** A name and a public key, signed by an issuer. The client checks each signature up the chain to a trusted root, the validity dates and the host name, and the server proves possession of the private key by signing a fresh challenge.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Diffie-Hellman, Man-in-the-Middle and Forward Secrecy](01-diffie-hellman-and-man-in-the-middle.md) · [Signatures, Certificates and Using Crypto Safely](02-signatures-certificates-and-safe-practice.md)
