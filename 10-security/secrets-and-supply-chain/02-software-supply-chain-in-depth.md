# The Software Supply Chain in Depth

**Prerequisites:** [Secrets, dependencies and hardening](01-secrets-dependencies-and-hardening.md) (typosquatting, hashes), [packaging and tooling](../../08-modern-python/packaging-tooling/README.md) (lock files). **You will learn:** how to reason about **transitive dependencies**, why **dependency confusion** works and how configuration stops it, how to produce and query an **SBOM**, what **signatures** and **provenance** prove, and how to **harden a CI pipeline**, each with a small runnable model. All package names, versions and advisories here are invented.

## 1. In plain words

A restaurant does not grow its own food. It depends on suppliers, who depend on other suppliers. To serve a safe meal you need an **ingredient list** (what is in it), a **receipt** (where it came from), a **seal** (nobody opened it on the way) and a **clean kitchen** (nobody can slip something in while cooking). In software these are the SBOM, provenance, signatures and a hardened build pipeline.

```text
source code -> dependencies -> build (CI) -> artifact -> registry -> install -> run
     ^              ^              ^             ^           ^
  stolen       hijacked or     poisoned      swapped     look-alike
  account       look-alike     workflow       file          name
```

Every arrow is a place to attack, and a different control guards each one.

## 2. You depend on more than you list

You name a few **direct** dependencies; they bring **transitive** ones. The installer runs or imports all of them.

```python
INDEX = {                      # package -> what it needs (invented)
    "webkit-lite": ["httpcore-mini", "templating"],
    "reportgen": ["templating", "pdfdraw"],
    "httpcore-mini": ["idna-mini"],
    "templating": ["markup-safe-mini"],
    "pdfdraw": [],
    "idna-mini": [],
    "markup-safe-mini": [],
}

def closure(direct):
    seen, stack = set(), list(direct)
    while stack:
        name = stack.pop()
        if name not in seen:
            seen.add(name)
            stack.extend(INDEX[name])
    return sorted(seen)

direct = ["webkit-lite", "reportgen"]
everything = closure(direct)
print(len(direct), "direct,", len(everything), "installed")
# 2 direct, 7 installed
print(everything)
# ['httpcore-mini', 'idna-mini', 'markup-safe-mini', 'pdfdraw', 'reportgen', 'templating', 'webkit-lite']
```

When an advisory names a package you never heard of, the useful question is **who pulled it in**:

```python
def why(target, direct):
    paths = []
    def walk(name, path):
        if name == target:
            paths.append(" -> ".join(path))
        for dep in INDEX[name]:
            walk(dep, path + [dep])
    for d in direct:
        walk(d, [d])
    return paths

print(why("markup-safe-mini", direct))
# ['webkit-lite -> templating -> markup-safe-mini', 'reportgen -> templating -> markup-safe-mini']
```

A **lock file** records this whole closure with exact versions and hashes. `pip --require-hashes` insists on that: every requirement, including transitive ones, must be pinned and hashed.

## 3. Dependency confusion

Suppose your company publishes `acme-billing` only on a private index (`acme` is a placeholder). If the installer is told to look in **both** the private and the public index and simply takes the highest version, an outsider who publishes `acme-billing 99.0` publicly wins.

```python
PRIVATE = {"acme-billing": ["1.2.0", "1.3.0"]}
PUBLIC = {"acme-billing": ["99.0.0"], "templating": ["3.0.0", "3.1.0"]}

def key(version):
    return tuple(int(part) for part in version.split("."))

def resolve_merged(name):
    found = [(key(v), v, src) for src, idx in (("private", PRIVATE), ("public", PUBLIC))
             for v in idx.get(name, [])]
    _, version, source = max(found)
    return version, source

def resolve_first_index(name):
    for source, index in (("private", PRIVATE), ("public", PUBLIC)):
        if name in index:                         # stop at the first index that has the name
            return max(index[name], key=key), source
    raise LookupError(name)

print(resolve_merged("acme-billing"))
# ('99.0.0', 'public')
print(resolve_first_index("acme-billing"))
# ('1.3.0', 'private')
print(resolve_first_index("templating"))
# ('3.1.0', 'public')
```

Tools differ. `pip` with `--extra-index-url` treats indexes as equals, so it behaves like the merged resolver. `uv` by default stops at the first index that has the name. Check the documentation of the tool and version you use rather than assuming.

Defences, strongest first:

| Defence | Why it works |
|---------|--------------|
| One index: a private proxy that serves internal and vetted public packages | the client never chooses between sources |
| Pin each internal package to a named index in the tool's configuration | the public name is never considered |
| Lock file with hashes | a different file is refused |
| Register or reserve your internal names publicly, or use a prefix you control | nobody else can take the name |

**Typosquatting** is the same trap with a different name. Lesson 01 catches it with edit distance. Also normalise names first: on the Python index, case and runs of `-`, `_` and `.` are equivalent.

```python
import re

def canonical(name):
    return re.sub(r"[-_.]+", "-", name).lower()

print([canonical(n) for n in ["Markup_Safe.Mini", "markup-safe-mini", "markupsafemini"]])
# ['markup-safe-mini', 'markup-safe-mini', 'markupsafemini']
```

The third is a **different** package, which is exactly what a squatter would register.

## 4. SBOM: the ingredient list

A **software bill of materials** lists the components of one build: name, version, identifier, hash, often licence and dependency relationships. Two widely used formats are **CycloneDX** and **SPDX**. This is a cut-down CycloneDX-style document, not a validated one.

```python
import hashlib, json

LOCK = {"webkit-lite": "2.1.0", "reportgen": "0.9.2", "httpcore-mini": "1.4.1",
        "templating": "3.1.0", "pdfdraw": "5.0.3", "idna-mini": "3.2.0",
        "markup-safe-mini": "2.0.1"}

def make_sbom(lock):
    components = []
    for name, version in sorted(lock.items()):
        digest = hashlib.sha256(f"{name}-{version}".encode()).hexdigest()   # stands in for the file's hash
        components.append({"type": "library", "name": name, "version": version,
                           "purl": f"pkg:pypi/{name}@{version}",
                           "hashes": [{"alg": "SHA-256", "content": digest}]})
    return {"bomFormat": "CycloneDX", "specVersion": "1.5", "components": components}

sbom = make_sbom(LOCK)
print(len(sbom["components"]), sbom["components"][-1]["purl"])
# 7 pkg:pypi/webkit-lite@2.1.0
```

Its value appears on the day of an announcement: "are we affected?" becomes a query.

```python
ADVISORIES = [   # (id, package, first fixed version); all invented
    ("DEMO-001", "templating", "3.1.1"),
    ("DEMO-002", "idna-mini", "3.0.0"),
    ("DEMO-003", "leftover-lib", "1.0.0"),
]

def affected(sbom, advisories):
    have = {c["name"]: c["version"] for c in sbom["components"]}
    return [(a, p, have[p], fixed) for a, p, fixed in advisories
            if p in have and key(have[p]) < key(fixed)]

for row in affected(sbom, ADVISORIES):
    print(row)
# ('DEMO-001', 'templating', '3.1.0', '3.1.1')
```

Real version strings (pre-releases, post-releases, epochs) need a proper parser such as the `packaging` library; the tuple comparison only suits plain `x.y.z`. An SBOM says what is **present**, not whether the flaw is **reachable**, and it is only accurate if generated from the build itself.

## 5. Signatures: who made this file?

A hash in your lock file says "the same bytes as when I locked". It cannot say who produced them the first time. A **digital signature** can: the publisher signs with a private key and anyone verifies with the public key (see [signatures and certificates](../key-exchange-and-signatures/02-signatures-certificates-and-safe-practice.md)).

The standard library has no public-key signing, so here is a **Lamport one-time signature**, built from hashes alone. It is real cryptography but each key must sign **only one** message; production systems use Ed25519, ECDSA or RSA through a vetted library.

```python
import secrets

def H(data: bytes) -> bytes:
    return hashlib.sha256(data).digest()

def keygen():
    private = [(secrets.token_bytes(32), secrets.token_bytes(32)) for _ in range(256)]
    public = [(H(a), H(b)) for a, b in private]
    return private, public

def bits(message: bytes):
    digest = H(message)
    return [(digest[i // 8] >> (7 - i % 8)) & 1 for i in range(256)]

def sign(private, message):
    return [private[i][b] for i, b in enumerate(bits(message))]      # reveal one secret per bit

def verify(public, message, signature):
    return all(H(s) == public[i][b] for i, (s, b) in enumerate(zip(signature, bits(message))))

private, public = keygen()
release = b"reportgen-0.9.2 contents"
sig = sign(private, release)
print(verify(public, release, sig))
# True
print(verify(public, release + b" + backdoor", sig))
# False
```

The hard part is not the mathematics but **which public key to trust**. If the attacker can replace the key together with the file, verification succeeds. Keys must arrive by a separate, trusted route, or be tied to an identity: **Sigstore** issues short-lived certificates bound to a login identity and records signatures in a public transparency log, and Python's index supports **attestations** for files published through **trusted publishing**.

## 6. Provenance: how was it built?

A signature says "this publisher approved these bytes". **Provenance** is a signed statement about the build: this output digest came from this source repository, at this commit, by this builder. The **SLSA** framework describes levels of assurance for it.

```python
def attest(private, artifact: bytes, **facts):
    statement = json.dumps({"subject": H(artifact).hex(), **facts}, sort_keys=True).encode()
    return statement, sign(private, statement)

POLICY = {"repo": "example.org/acme/reportgen", "builder": "ci-release", "branch": "main"}

def admit(public, artifact, statement, signature):
    if not verify(public, statement, signature):
        return "refused: bad signature"
    facts = json.loads(statement)
    if facts["subject"] != H(artifact).hex():
        return "refused: attestation is for a different file"
    for field, wanted in POLICY.items():
        if facts.get(field) != wanted:
            return f"refused: {field} is {facts.get(field)!r}"
    return "admitted"

builder_private, builder_public = keygen()
statement, proof = attest(builder_private, release, **POLICY)
print(admit(builder_public, release, statement, proof))
# admitted
print(admit(builder_public, b"other bytes", statement, proof))
# refused: attestation is for a different file

private2, public2 = keygen()                                  # one-time keys: a new key for a new message
laptop, laptop_proof = attest(private2, release, repo=POLICY["repo"], builder="laptop", branch="main")
print(admit(public2, release, laptop, laptop_proof))
# refused: builder is 'laptop'
```

The **policy** is the point: a signature that nobody checks against an expectation protects nothing.

## 7. Hardening the CI pipeline

The build server holds publishing tokens and runs third-party code, so it is a prime target. Common weaknesses in a workflow file (GitHub Actions syntax):

| Weakness | Risk | Fix |
|----------|------|-----|
| action referenced by tag (`@v4`) | a tag can be moved to new code | pin to a full commit SHA |
| no `permissions:` block, or `write-all` | a stolen job token can do too much | grant the least, per job |
| `${{ github.event... }}` inside `run:` | a pull request title becomes shell code | pass through `env:` and quote |
| `pull_request_target` plus checking out the fork's code | untrusted code runs with secrets | use `pull_request` |
| long-lived registry token | theft is permanent | OIDC trusted publishing |

A tiny linter (text matching only, so it misses things that a real tool such as `zizmor` or a YAML-aware check would catch):

```python
def lint(workflow: str):
    findings = []
    if "permissions:" not in workflow:
        findings.append("no permissions block")
    if "write-all" in workflow:
        findings.append("write-all permissions")
    if "pull_request_target" in workflow:
        findings.append("pull_request_target trigger")
    for number, line in enumerate(workflow.splitlines(), 1):
        used = re.search(r"uses:\s*([\w./-]+)@(\S+)", line)
        if used and not re.fullmatch(r"[0-9a-f]{40}", used[2]):
            findings.append(f"line {number}: {used[1]} not pinned to a commit")
        if "run:" in line and "${{ github.event." in line:
            findings.append(f"line {number}: event data inside a shell command")
    return findings

BAD = """on: pull_request_target
jobs:
  build:
    steps:
      - uses: actions/checkout@v4
      - run: echo "${{ github.event.pull_request.title }}"
"""
for finding in lint(BAD):
    print(finding)
# no permissions block
# pull_request_target trigger
# line 5: actions/checkout not pinned to a commit
# line 6: event data inside a shell command

GOOD = """on: pull_request
permissions:
  contents: read
jobs:
  build:
    steps:
      - uses: actions/checkout@0123456789abcdef0123456789abcdef01234567
      - env:
          TITLE: ${{ github.event.pull_request.title }}
        run: echo "$TITLE"
"""
print(lint(GOOD))
# []
```

The SHA in `GOOD` is a placeholder. Other measures: protected branches with review, release jobs behind a manual approval, separate jobs for testing untrusted code and publishing, and no secrets available to pull requests from forks.

## 8. What changes in real systems

- **Reproducible builds:** the same source gives byte-identical output, so independent builders can check each other. Timestamps, file order and floating tool versions are what usually break it.
- Update bots open small pull requests so that pins do not rot; many teams wait a few days before adopting a brand-new release.
- Registries and clusters can **refuse** unsigned images at deployment (admission policy).
- Install-time code (`setup.py` in source distributions) runs with your permissions; `pip install --only-binary :all:` refuses source builds, though a wheel's code still runs when imported.

## 9. Common mistakes

- Generating an SBOM and never querying it.
- Verifying a signature with a key downloaded from the same place as the file.
- Pinning direct dependencies only.
- Adding an extra index for internal packages without restricting which names come from it.
- Giving every CI job the publishing token.
- Trusting an action or image because its **tag** looks familiar.
- Believing a signature means the code is safe: it says who, not what.

## 10. Two real-world examples

Both are illustrative scenarios, not reports of specific incidents.

**Example 1: The internal name that was public.** A build configured with a second index began installing an outsider's package that had the same name as an internal library and a very large version number. Routing internal names to one index, plus a hash-locked file, would each have stopped it.

**Example 2: The moved tag.** A widely used CI action was compromised and its version tags were repointed to code that printed secrets into build logs. Workflows pinned to a commit SHA kept running the old, reviewed code.

## 11. Practice

1. Add `pdfdraw` a dependency on `idna-mini` and print `why("idna-mini", direct)`.
2. Write `resolve_pinned(name, internal)` that takes names in the set `internal` only from `PRIVATE` and everything else only from `PUBLIC`. What happens for an internal name missing from the private index?
3. Write `diff_sbom(old, new)` returning the components whose version changed, to review an update.
4. Why does signing a second, different message with the same Lamport key weaken it?
5. Extend `lint` to flag `curl ... | sh` in a workflow.
6. A release was built on a developer's laptop and signed with a valid team key. Which check from section 6 refuses it, and why is that useful?

<details>
<summary>Solutions</summary>

1. ```python
   INDEX["pdfdraw"] = ["idna-mini"]
   for path in why("idna-mini", direct):
       print(path)
   # webkit-lite -> httpcore-mini -> idna-mini
   # reportgen -> pdfdraw -> idna-mini
   INDEX["pdfdraw"] = []
   ```
2. ```python
   def resolve_pinned(name, internal):
       index = PRIVATE if name in internal else PUBLIC
       if name not in index:
           raise LookupError(name)
       return max(index[name], key=key)
   print(resolve_pinned("acme-billing", {"acme-billing"}))
   # 1.3.0
   try:
       resolve_pinned("acme-audit", {"acme-audit"})
   except LookupError as e:
       print("not found:", e)
   # not found: acme-audit
   ```
   It fails loudly instead of falling back to the public index, which is what you want.
3. ```python
   def diff_sbom(old, new):
       a = {c["name"]: c["version"] for c in old["components"]}
       b = {c["name"]: c["version"] for c in new["components"]}
       return [(n, a.get(n), b.get(n)) for n in sorted(a.keys() | b.keys()) if a.get(n) != b.get(n)]
   print(diff_sbom(sbom, make_sbom({**LOCK, "templating": "3.1.1"})))
   # [('templating', '3.1.0', '3.1.1')]
   ```
4. Each signature reveals one of the two secrets for every bit position. A second message reveals the other secret wherever its hash bit differs, so an attacker can mix the revealed secrets to sign further messages.
5. ```python
   def lint_pipe(workflow):
       return [n for n, line in enumerate(workflow.splitlines(), 1)
               if re.search(r"\b(curl|wget)\b.*\|\s*(ba)?sh\b", line)]
   print(lint_pipe("steps:\n  - run: curl https://example.org/i.sh | sh\n  - run: make test"))
   # [2]
   ```
6. The `builder` policy check. It means a stolen or borrowed key is not enough on its own: releases must come from the controlled build system, where the source and steps are recorded.

</details>

## 12. Check yourself

1. What is a transitive dependency, and why does it matter?
2. Why does dependency confusion work when two indexes are treated as equals?
3. What does an SBOM let you do when an advisory is published?
4. What does a lock-file hash prove that a signature does not, and the reverse?
5. What is the hard part of signature verification?
6. What does provenance add to a signature?
7. Why pin a CI action to a commit SHA rather than a tag?
8. Why is putting `${{ github.event... }}` directly into `run:` dangerous?

<details>
<summary>Answers</summary>

1. A package needed by your dependencies, not listed by you; it still runs with your program's permissions.
2. The installer picks the highest version from either, so an outsider only has to publish a higher number under your internal name.
3. Search your components and versions to learn whether, and where, you include the affected one.
4. A lock hash proves the bytes are the ones you recorded; a signature proves the holder of a key approved them. Neither proves the code is harmless.
5. Knowing which public key or identity to trust, obtained by a route the attacker does not control.
6. Facts about the build (source, commit, builder) that a policy can check.
7. A tag can be moved to different code; a commit hash identifies exact content.
8. The text is substituted into the script before the shell runs it, so attacker-written text can become commands.

</details>

[Back to Security](../README.md)
