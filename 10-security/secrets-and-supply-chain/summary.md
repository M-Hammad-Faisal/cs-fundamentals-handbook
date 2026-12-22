# Secrets and Supply Chain: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| Why is deleting a leaked secret from the latest commit not enough? | It stays in git history and in any clone or fork, and bots harvest public leaks within minutes; the secret must be revoked and rotated. |
| Where should secrets live instead of source code? | In environment variables or a secret manager, injected at runtime, different per environment, scoped to least privilege, and rotatable. |
| How does a scanner recognise secrets? | By known formats (for example the `AKIA` prefix) and by detecting high-entropy, random-looking strings. |
| What is typosquatting, and what is dependency confusion? | Typosquatting: a malicious package with a name close to a popular one. Dependency confusion: a public package with the same name as an internal one that the installer prefers. |
| What does `--require-hashes` protect against? | A tampered or substituted file (a compromised mirror or a hijacked re-upload), because the installer refuses any artifact whose hash differs from the one recorded. |
| What is an SBOM for? | An inventory of components and versions, so you can tell quickly whether an announced flaw affects you. |
| What is the difference between a signature and provenance? | A signature shows who approved the bytes; provenance states how and from what source they were built. |
| How do you harden a CI pipeline? | Pin actions to commit SHAs, give jobs least privilege, keep untrusted input out of shell commands and use short-lived credentials. |
| What is a transitive dependency? | A package your dependencies need; it runs with your program's permissions even though you never listed it. |

## Pitfalls

- Believing a deleted commit is a deleted secret.
- Printing a whole config or request (with headers) into logs.
- `pip install` from unpinned names or unreviewed packages.
- Sharing one powerful key across services and environments.
- Audit logs that an attacker with write access can silently edit.
- Generating an SBOM and never querying it.
- Verifying a signature with a key downloaded from the same place as the file.
- Pinning direct dependencies only.

## Self-check

- **Why is deleting a leaked secret from the latest commit not enough?** It stays in git history and in any clone or fork, and bots harvest public leaks within minutes; the secret must be revoked and rotated.
- **Where should secrets live instead of source code?** In environment variables or a secret manager, injected at runtime, different per environment, scoped to least privilege, and rotatable.
- **How does a scanner recognise secrets?** By known formats (for example the `AKIA` prefix) and by detecting high-entropy, random-looking strings.
- **What is typosquatting, and what is dependency confusion?** Typosquatting: a malicious package with a name close to a popular one. Dependency confusion: a public package with the same name as an internal one that the installer prefers.
- **What does `--require-hashes` protect against?** A tampered or substituted file (a compromised mirror or a hijacked re-upload), because the installer refuses any artifact whose hash differs from the one recorded.
- **How does hash chaining make a log tamper-evident?** Each entry includes the hash of the previous one, so changing any entry changes its hash and breaks the link to the next one; verification fails.
- **What is a transitive dependency, and why does it matter?** A package needed by your dependencies, not listed by you; it still runs with your program's permissions.
- **Why does dependency confusion work when two indexes are treated as equals?** The installer picks the highest version from either, so an outsider only has to publish a higher number under your internal name.
- **What does an SBOM let you do when an advisory is published?** Search your components and versions to learn whether, and where, you include the affected one.
- **What does a lock-file hash prove that a signature does not, and the reverse?** A lock hash proves the bytes are the ones you recorded; a signature proves the holder of a key approved them. Neither proves the code is harmless.
- **What is the hard part of signature verification?** Knowing which public key or identity to trust, obtained by a route the attacker does not control.
- **What does provenance add to a signature?** Facts about the build (source, commit, builder) that a policy can check.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Secrets, Dependencies and Hardening](01-secrets-dependencies-and-hardening.md) · [The Software Supply Chain in Depth](02-software-supply-chain-in-depth.md)
