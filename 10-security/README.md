# Part 10: Security

Thinking like an attacker, and writing Python that holds up: threat modeling, authentication and authorization, the web vulnerabilities that keep appearing, and protecting secrets and your supply chain. Every lesson has runnable code that shows the attack and the fix.

**Prerequisites:** [Python fundamentals](../00-foundations/python-fundamentals/README.md), [networking and TLS basics](../07-networking/tls-security/README.md), [databases](../05-databases/README.md).

## Topics in this part

Read the topics in this order. Each has an overview, detailed lessons, exercises with solutions and a one-page summary (the full map is in the [index](../INDEX.md)).

<!-- topics:start -->
| Topic | Lessons | Exercises | Summary |
|-------|---------|-----------|---------|
| Threat Modeling and Secure Python | [overview](threat-modeling/README.md)<br>[Threat Modeling and Secure Python](threat-modeling/01-threat-modeling-and-secure-python.md)<br>[Data Flow Diagrams, Attack Trees and Risk Scoring](threat-modeling/02-diagrams-attack-trees-and-risk.md) | [ex](threat-modeling/exercises.md) | [sum](threat-modeling/summary.md) |
| Authentication and Authorization | [overview](authentication/README.md)<br>[Authentication and Authorization](authentication/01-authn-authz-sessions-jwt.md)<br>[MFA and TOTP, Refresh Tokens, OpenID Connect, RBAC and ABAC](authentication/02-mfa-refresh-tokens-oidc-and-access-models.md) | [ex](authentication/exercises.md) | [sum](authentication/summary.md) |
| Authenticated Encryption | [overview](authenticated-encryption/README.md)<br>[Stream Ciphers, Nonces and Malleability](authenticated-encryption/01-stream-ciphers-nonces-and-malleability.md)<br>[MACs, AEAD and Nonce Management](authenticated-encryption/02-macs-aead-and-nonce-management.md)<br>[Order of Operations and the Padding Oracle](authenticated-encryption/03-order-of-operations-and-the-padding-oracle.md) | [ex](authenticated-encryption/exercises.md) | [sum](authenticated-encryption/summary.md) |
| Key Derivation, Randomness and Key Management | [overview](key-derivation-and-management/README.md)<br>[Passwords, Key Derivation Functions and HKDF](key-derivation-and-management/01-passwords-kdfs-and-hkdf.md)<br>[Key Hierarchies, Randomness and Rotation](key-derivation-and-management/02-key-hierarchies-randomness-and-rotation.md) | [ex](key-derivation-and-management/exercises.md) | [sum](key-derivation-and-management/summary.md) |
| Key Exchange, Signatures and Using Crypto Safely | [overview](key-exchange-and-signatures/README.md)<br>[Diffie-Hellman, Man-in-the-Middle and Forward Secrecy](key-exchange-and-signatures/01-diffie-hellman-and-man-in-the-middle.md)<br>[Signatures, Certificates and Using Crypto Safely](key-exchange-and-signatures/02-signatures-certificates-and-safe-practice.md) | [ex](key-exchange-and-signatures/exercises.md) | [sum](key-exchange-and-signatures/summary.md) |
| Web Vulnerabilities | [overview](web-vulnerabilities/README.md)<br>[Common Web Vulnerabilities in Python](web-vulnerabilities/01-owasp-top-ten-in-python.md)<br>[Browser Security](web-vulnerabilities/02-browser-security-csrf-cors-cookies-clickjacking.md) | [ex](web-vulnerabilities/exercises.md) | [sum](web-vulnerabilities/summary.md) |
| Memory Safety | [overview](memory-safety/README.md)<br>[Stack Overflows and Their Defences](memory-safety/01-stack-overflows-and-defences.md)<br>[Heap Bugs, Integer Overflow and Format Strings](memory-safety/02-heap-bugs-and-integer-overflow.md) | [ex](memory-safety/exercises.md) | [sum](memory-safety/summary.md) |
| Fuzzing, Sanitisers and Memory-Safe Languages | [overview](fuzzing-and-memory-safe-languages/README.md)<br>[Fuzzing and Property-Based Testing](fuzzing-and-memory-safe-languages/01-fuzzing-and-property-based-testing.md)<br>[Memory-Safe Languages, Ownership and Sanitisers](fuzzing-and-memory-safe-languages/02-memory-safe-languages-and-sanitisers.md) | [ex](fuzzing-and-memory-safe-languages/exercises.md) | [sum](fuzzing-and-memory-safe-languages/summary.md) |
| Side Channels and Constant-Time Code | [overview](side-channels/README.md)<br>[Timing Attacks and Constant-Time Code](side-channels/01-timing-attacks-and-constant-time.md)<br>[Cache and Speculation Side Channels](side-channels/02-cache-and-speculation-side-channels.md) | [ex](side-channels/exercises.md) | [sum](side-channels/summary.md) |
| Zero Trust and Defence in Depth | [overview](zero-trust/README.md)<br>[Zero Trust Principles and a Policy Decision Point](zero-trust/01-zero-trust-principles-and-policy.md)<br>[Segmentation, Assume Breach and Supply-Chain Integrity](zero-trust/02-segmentation-assume-breach-and-supply-chain.md) | [ex](zero-trust/exercises.md) | [sum](zero-trust/summary.md) |
| Secrets and Supply Chain | [overview](secrets-and-supply-chain/README.md)<br>[Secrets, Dependencies and Hardening](secrets-and-supply-chain/01-secrets-dependencies-and-hardening.md)<br>[The Software Supply Chain in Depth](secrets-and-supply-chain/02-software-supply-chain-in-depth.md) | [ex](secrets-and-supply-chain/exercises.md) | [sum](secrets-and-supply-chain/summary.md) |
<!-- topics:end -->

## Related lessons elsewhere

- [Cryptography and TLS lab](../07-networking/tls-security/01-cryptography-and-tls-lab.md): hashes, HMAC, RSA, a real TLS handshake
- [Containers and namespaces](../06-operating-systems/containers/01-containers-and-namespaces.md): isolation that hardening builds on
- [REST APIs and WebSockets](../07-networking/apis-realtime/01-rest-apis-and-websockets-lab.md): the interfaces you are protecting

## Ground rules for this part

Everything here is for **defending systems you own or are authorised to test**. The demos only print or touch temporary files; none contacts the network. Attacking systems you do not own is illegal.

Back to the [handbook home](../README.md) · [index](../INDEX.md).
