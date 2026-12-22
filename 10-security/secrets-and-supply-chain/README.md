# Secrets and Supply Chain

Keeping secrets out of code and logs, defending against poisoned dependencies, and hardening. These protect the two things attackers find easier than breaking your code: your keys and the code you did not write.

## Detailed lessons

- [Secrets, dependencies and hardening](01-secrets-dependencies-and-hardening.md): secret handling, scanning, redaction, typosquats, hash pinning, a tamper-evident log and a checklist
- [The software supply chain in depth](02-software-supply-chain-in-depth.md): transitive dependencies, dependency confusion, SBOMs, signatures, provenance and CI hardening

The rest of this page is the concept overview and quick reference.

## 1. Two ideas in one topic

A **secret** is anything that grants access to whoever holds it, like a house key: passwords, API keys, tokens, private keys, connection strings. A copied key still works, so you control who has it and change the locks when one goes missing.

The **supply chain** is everything you run but did not write: libraries, their dependencies, build tools, CI actions, base images. It is like the ingredients in a kitchen: a good cook with a contaminated delivery still serves a bad meal.

## 2. The life of a secret

| Stage | Good practice | Bad sign |
|-------|---------------|----------|
| Create | random, from `secrets` or the provider | chosen by a person |
| Store | a secret manager or injected environment | in source or an image layer |
| Use | least privilege, one per service and environment | one admin key everywhere |
| Observe | never logged, access audited | tokens in URLs and error reports |
| Rotate | routine and rehearsed | nobody knows how |
| Revoke | immediately on suspicion | "it was only there for a minute" |

The best secret is one that does not exist: **short-lived credentials** issued to a workload's identity (for example through OIDC in CI) leave nothing long-lived to steal.

```python
import os

os.environ["APP_TOKEN"] = "demo-not-a-real-token"
token = os.environ.get("APP_TOKEN")

def mask(value: str) -> str:
    return value[:4] + "*" * 6                 # enough to recognise, not enough to use

print(mask(token))
# demo******
```

## 3. When a secret leaks

1. **Revoke and replace** it. This is the step that stops the damage.
2. Check the provider's logs for use of the old value.
3. Remove it from the code and load it properly.
4. Clean history if needed, knowing that clones may keep it.
5. Add scanning or push protection so it does not recur.

## 4. How the supply chain is attacked

| Attack | In one line | First defence |
|--------|-------------|---------------|
| Typosquatting | a name that looks like a popular one | check names, lock file |
| Dependency confusion | public package shadows your internal one | one index, pinned sources |
| Hijacked release | a real package ships malicious code | pinned versions and hashes, review updates |
| Poisoned build | the pipeline itself is altered | least privilege, pinned actions |
| Tampered artifact | the file is swapped on the way | hashes and signatures |
| Known vulnerability | old version, public flaw | inventory, audit, update |

## 5. Four questions about any artifact

| Question | Tool |
|----------|------|
| Is it the same file I reviewed? | hash in a lock file |
| Who published it? | signature or attestation |
| How was it built? | provenance |
| What is inside it? | SBOM |

A hash in one line:

```python
import hashlib

recorded = hashlib.sha256(b"release 1.0").hexdigest()
print(hashlib.sha256(b"release 1.0").hexdigest() == recorded)
# True
print(hashlib.sha256(b"release 1.0!").hexdigest() == recorded)
# False
```

None of the four says the code is **harmless**. Fewer dependencies and reading what you add still matter.

## 6. Pinning and updating

Pinning stops surprises; it also freezes old bugs. You need both halves:

| Habit | Protects against |
|-------|------------------|
| commit a lock file with hashes | unexpected new or altered releases |
| scheduled update pull requests | known flaws lingering |
| audit in CI (for example `pip-audit`) | missing an advisory |
| run tests on every update | an update that breaks behaviour |

Libraries declare version **ranges** so that users can combine them; applications lock exact versions. See [packaging and tooling](../../08-modern-python/packaging-tooling/README.md).

## 7. Hardening in brief

**Hardening** means removing what an attacker could use after getting in: run as a non-root user, ship a minimal image, keep the filesystem read-only, drop capabilities, give each service only the permissions it needs, and keep tamper-evident logs somewhere the service cannot rewrite. [Zero trust](../zero-trust/README.md) covers the wider design of assuming breach and segmenting.

## 8. Before adding a dependency

A new package is code you agree to run with your program's permissions, plus everything it pulls in.

| Check | Question to ask |
|-------|-----------------|
| Name | Is this exactly the package you meant? |
| Need | Could a few lines of the standard library do it? |
| Upkeep | Are there recent releases and answered reports? |
| Weight | How many transitive packages does it add? |
| Flaws | Are there open advisories? |
| Licence | Are you allowed to use it this way? |

Then add it through the lock file, so the choice shows up in code review.

Removing unused dependencies is part of the same job.

## 9. Where this appears

- Repository hosts scanning pushes for credentials.
- Package indexes offering trusted publishing and attestations.
- CI pipelines with approval steps before release.
- Customers and regulators asking vendors for an SBOM.
- Incident reviews asking "which of our services include this library?"

## 10. Common mistakes

- Deleting a leaked key from the code but not revoking it.
- Putting secrets in `ENV` lines, build arguments or command lines.
- Unpinned dependencies, or pins nobody ever updates.
- Pinning direct dependencies and ignoring transitive ones.
- Giving a CI job far more permission than it uses.
- Treating a signature or a scan with no findings as proof of safety.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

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

## Sources

- [GitHub: push protection](https://docs.github.com/en/code-security/secret-scanning/introduction/about-push-protection): blocking pushes that contain secrets
- [AWS IAM identifiers](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_identifiers.html): the AKIA prefix
- [GitHub: removing sensitive data](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository): rotate first; clones and forks keep history
- [Unit 42: exposed IAM keys](https://unit42.paloaltonetworks.com/malicious-operations-of-exposed-iam-keys-cryptojacking/): keys abused within five minutes
- [pip: secure installs](https://pip.pypa.io/en/stable/topics/secure-installs/): hash-checking mode
- [pip install](https://pip.pypa.io/en/stable/cli/pip_install/): extra index URLs and dependency confusion
- [uv: package indexes](https://docs.astral.sh/uv/concepts/indexes/): first-index strategy
- [Python packaging: name normalisation](https://packaging.python.org/en/latest/specifications/name-normalization/)
- [CycloneDX](https://cyclonedx.org/specification/overview/): SBOM format
- [SPDX](https://spdx.dev/about/overview/): SBOM format
- [Sigstore](https://docs.sigstore.dev/about/overview/): short-lived certificates and transparency log
- [PyPI attestations](https://docs.pypi.org/attestations/)
- [PyPI trusted publishing](https://docs.pypi.org/trusted-publishers/)
- [SLSA build levels](https://slsa.dev/spec/v1.2/build-track-basics)
- [GitHub Actions: secure use](https://docs.github.com/en/actions/reference/security/secure-use): SHA pinning, script injection, permissions
- [Advisory: tj-actions/changed-files](https://github.com/advisories/GHSA-mrrh-fwg8-r2c3): a real case of repointed tags

Back to the [part overview](../README.md).
