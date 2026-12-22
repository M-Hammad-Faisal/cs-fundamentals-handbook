# Secrets and Supply Chain: Exercises

These problems go with the [Secrets and Supply Chain lesson](README.md). Try each one before opening its solution.

## Problems

### Secrets, Dependencies and Hardening

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import os
import math, re
from collections import Counter
import logging, re
import hashlib, tempfile, pathlib
from importlib.metadata import distributions
import hashlib, json, time

class Secret:
    """Holds a secret and refuses to show itself in logs, prints or tracebacks."""
    def __init__(self, value: str):
        self._value = value
    def reveal(self) -> str:                      # the one deliberate way to read it
        return self._value
    def __repr__(self):
        return "Secret('***')"
    __str__ = __repr__

def require_env(name: str) -> Secret:
    value = os.environ.get(name)
    if not value:
        raise RuntimeError(f"missing required environment variable {name}")   # fail fast at startup
    return Secret(value)

os.environ["DEMO_API_KEY"] = "sk-demo-1234567890"
key = require_env("DEMO_API_KEY")
# Secret('***') Secret('***') [Secret('***')]
# sk-demo-...
try:
    require_env("NOT_SET_ANYWHERE")
except RuntimeError as e:
    print(e)
# missing required environment variable NOT_SET_ANYWHERE

def entropy(s: str) -> float:
    """Shannon entropy in bits per character: random keys score high, English words score low."""
    counts = Counter(s)
    return -sum(c / len(s) * math.log2(c / len(s)) for c in counts.values())

PATTERNS = {
    "AWS access key id": re.compile(r"\bAKIA[0-9A-Z]{16}\b"),
    "private key block": re.compile(r"-----BEGIN [A-Z ]*PRIVATE KEY-----"),
    "bearer/long token": re.compile(r"\b[A-Za-z0-9_\-]{32,}\b"),
}

def scan(text: str):
    findings = []
    for lineno, line in enumerate(text.splitlines(), 1):
        for name, rx in PATTERNS.items():
            for m in rx.finditer(line):
                if name == "bearer/long token" and entropy(m.group()) < 4.0:
                    continue                                   # long but low-entropy: probably a word or path
                findings.append((lineno, name, m.group()[:6] + "..."))
    return findings

fake_aws = "AKIA" + "IOSFODNN7EXAMPLE"                           # AWS's documented example id, built in pieces so scanners skip this page
fake_token = "q8Zr4tYw1LkP0vNb7XcD3sFhJ9mAeU2g"                  # random-looking
source = f'''
aws_key = "{fake_aws}"
note = "a_very_long_but_boring_identifier_name_here"
token = "{fake_token}"
-----BEGIN {"RSA "}PRIVATE KEY-----
'''
for f in scan(source):
    print(f)
# (2, 'AWS access key id', 'AKIAIO...')
# (4, 'bearer/long token', 'q8Zr4t...')
# (5, 'private key block', '-----B...')
# -0.0 True

class RedactFilter(logging.Filter):
    PATTERN = re.compile(r"(password|token|api[_-]?key|authorization)(\s*[=:]\s*)(\S+)", re.I)
    def filter(self, record: logging.LogRecord) -> bool:
        record.msg = self.PATTERN.sub(r"\1\2[REDACTED]", str(record.msg))
        return True

log = logging.getLogger("app")
log.setLevel(logging.INFO)
handler = logging.StreamHandler()
handler.setFormatter(logging.Formatter("%(levelname)s %(message)s"))
handler.addFilter(RedactFilter())
log.addHandler(handler)
log.propagate = False

log.info("login ok for ada, token=abc123xyz")
# INFO login ok for ada, token=[REDACTED]
log.info("calling api with Authorization: Bearer-secret-value")
# INFO calling api with Authorization: [REDACTED]

def edit_distance(a: str, b: str) -> int:
    prev = list(range(len(b) + 1))
    for i, ca in enumerate(a, 1):
        cur = [i]
        for j, cb in enumerate(b, 1):
            cur.append(min(prev[j] + 1, cur[j - 1] + 1, prev[j - 1] + (ca != cb)))
        prev = cur
    return prev[-1]

POPULAR = ["requests", "numpy", "pandas", "django", "flask", "urllib3", "cryptography"]

def suspicious(name: str):
    if name in POPULAR:
        return None
    best = min(POPULAR, key=lambda p: edit_distance(name, p))
    return best if edit_distance(name, best) <= 2 else None

for pkg in ["requests", "reqeusts", "nunpy", "djangoo", "my-internal-tool"]:
    print(f"{pkg:<18} {suspicious(pkg)}")
# requests           None
# reqeusts           requests
# nunpy              numpy
# djangoo            django
# my-internal-tool   None

artifact = pathlib.Path(tempfile.mkdtemp()) / "pkg-1.0-py3-none-any.whl"
artifact.write_bytes(b"pretend wheel contents")
expected = hashlib.sha256(b"pretend wheel contents").hexdigest()          # recorded when you locked

def verify_artifact(path: pathlib.Path, expected_sha256: str) -> bool:
    return hashlib.sha256(path.read_bytes()).hexdigest() == expected_sha256

# True
artifact.write_bytes(b"pretend wheel contents + backdoor")                 # tampered
# False

installed = sorted(d.metadata["Name"] for d in distributions() if d.metadata["Name"])
# list of installed package names

class AuditLog:
    def __init__(self):
        self.entries = []

    def append(self, actor: str, action: str, target: str):
        prev_hash = self.entries[-1]["hash"] if self.entries else "0" * 64
        body = {"ts": time.time(), "actor": actor, "action": action, "target": target, "prev": prev_hash}
        body["hash"] = hashlib.sha256(json.dumps(body, sort_keys=True).encode()).hexdigest()
        self.entries.append(body)

    def verify(self) -> bool:
        prev = "0" * 64
        for e in self.entries:
            body = {k: v for k, v in e.items() if k != "hash"}
            if e["prev"] != prev or hashlib.sha256(json.dumps(body, sort_keys=True).encode()).hexdigest() != e["hash"]:
                return False
            prev = e["hash"]
        return True

log = AuditLog()
log.append("ada", "login", "-")
log.append("ada", "delete", "note:42")
log.append("bob", "export", "all-notes")
# True
log.entries[1]["actor"] = "bob"                      # someone rewrites history
# False
```

</details>

1. Extend `scan` to flag Slack tokens that start with `xoxb-` followed by 20 or more characters.
2. Add `Secret.__eq__` so two secrets compare in constant time without revealing either.
3. Add a `RedactFilter` rule for credit-card-like numbers (13 to 16 digits).
4. Why does the audit log chain include the previous hash? What attack remains if the attacker can rewrite *every* entry and recompute all hashes?
5. List five things you would check before adding a new dependency.
6. A key was committed and pushed ten minutes ago. In order, what do you do?

<details>
<summary>Solutions</summary>

1. ```python no-run
   PATTERNS["Slack bot token"] = re.compile(r"\bxoxb-[A-Za-z0-9-]{20,}\b")
   print(scan('slack = "xoxb-' + "1" * 24 + '"')[0][1])
   # Slack bot token
   ```
2. ```python no-run
   import hmac
   def secret_eq(self, other):
       return isinstance(other, Secret) and hmac.compare_digest(self._value.encode(), other._value.encode())
   Secret.__eq__ = secret_eq
   print(Secret("a") == Secret("a"), Secret("a") == Secret("b"))
   # True False
   ```
3. ```python no-run
   card = re.compile(r"\b\d{13,16}\b")
   print(card.sub("[CARD]", "paid with 4111111111111111 ok"))
   # paid with [CARD] ok
   ```
4. Each entry's hash covers the previous hash, so editing or deleting one entry invalidates every later entry. An attacker who can rewrite and recompute the **entire** chain can still forge history, which is why you also keep the latest hash somewhere the attacker cannot reach (a separate write-only log server, a signed checkpoint or a public timestamp).
5. Examples: maintenance activity and recent releases; number of maintainers; known vulnerabilities; size of its own dependency tree; licence; whether you could write the 20 lines yourself instead; whether the name is exactly the one you intended.
6. (1) Revoke and rotate the key immediately; (2) check the provider's logs for use of the old key; (3) remove it from the code and load it from the environment; (4) clean history only afterwards; (5) add scanning and push protection so it cannot recur.

</details>

### The Software Supply Chain in Depth

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import re
import hashlib, json
import secrets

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
# 2 direct, 7 installed
# ['httpcore-mini', 'idna-mini', 'markup-safe-mini', 'pdfdraw', 'reportgen', 'templating', 'webkit-lite']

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

# ['webkit-lite -> templating -> markup-safe-mini', 'reportgen -> templating -> markup-safe-mini']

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

# ('99.0.0', 'public')
# ('1.3.0', 'private')
# ('3.1.0', 'public')

def canonical(name):
    return re.sub(r"[-_.]+", "-", name).lower()

# ['markup-safe-mini', 'markup-safe-mini', 'markupsafemini']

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
# 7 pkg:pypi/webkit-lite@2.1.0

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
# True
# False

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
# admitted
# refused: attestation is for a different file

private2, public2 = keygen()                                  # one-time keys: a new key for a new message
laptop, laptop_proof = attest(private2, release, repo=POLICY["repo"], builder="laptop", branch="main")
# refused: builder is 'laptop'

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
# []
```

</details>

1. Add `pdfdraw` a dependency on `idna-mini` and print `why("idna-mini", direct)`.
2. Write `resolve_pinned(name, internal)` that takes names in the set `internal` only from `PRIVATE` and everything else only from `PUBLIC`. What happens for an internal name missing from the private index?
3. Write `diff_sbom(old, new)` returning the components whose version changed, to review an update.
4. Why does signing a second, different message with the same Lamport key weaken it?
5. Extend `lint` to flag `curl ... | sh` in a workflow.
6. A release was built on a developer's laptop and signed with a valid team key. Which check from section 6 refuses it, and why is that useful?

<details>
<summary>Solutions</summary>

1. ```python no-run
   INDEX["pdfdraw"] = ["idna-mini"]
   for path in why("idna-mini", direct):
       print(path)
   # webkit-lite -> httpcore-mini -> idna-mini
   # reportgen -> pdfdraw -> idna-mini
   INDEX["pdfdraw"] = []
   ```
2. ```python no-run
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
3. ```python no-run
   def diff_sbom(old, new):
       a = {c["name"]: c["version"] for c in old["components"]}
       b = {c["name"]: c["version"] for c in new["components"]}
       return [(n, a.get(n), b.get(n)) for n in sorted(a.keys() | b.keys()) if a.get(n) != b.get(n)]
   print(diff_sbom(sbom, make_sbom({**LOCK, "templating": "3.1.1"})))
   # [('templating', '3.1.0', '3.1.1')]
   ```
4. Each signature reveals one of the two secrets for every bit position. A second message reveals the other secret wherever its hash bit differs, so an attacker can mix the revealed secrets to sign further messages.
5. ```python no-run
   def lint_pipe(workflow):
       return [n for n, line in enumerate(workflow.splitlines(), 1)
               if re.search(r"\b(curl|wget)\b.*\|\s*(ba)?sh\b", line)]
   print(lint_pipe("steps:\n  - run: curl https://example.org/i.sh | sh\n  - run: make test"))
   # [2]
   ```
6. The `builder` policy check. It means a stolen or borrowed key is not enough on its own: releases must come from the controlled build system, where the source and steps are recorded.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Secrets, Dependencies and Hardening](01-secrets-dependencies-and-hardening.md) · [The Software Supply Chain in Depth](02-software-supply-chain-in-depth.md)
