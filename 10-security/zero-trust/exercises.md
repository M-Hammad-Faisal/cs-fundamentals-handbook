# Zero Trust and Defence in Depth: Exercises

These problems go with the [Zero Trust and Defence in Depth lesson](README.md). Try each one before opening its solution.

## Problems

### Zero Trust Principles and a Policy Decision Point

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
from dataclasses import dataclass, replace
import collections
import hashlib
import hmac
import json

@dataclass(frozen=True)
class Request:
    user: str
    groups: frozenset
    mfa: bool
    device_managed: bool
    device_patched: bool
    on_office_network: bool        # recorded for audit; NEVER used to grant access
    credential_age_min: int
    resource: str
    new_location: bool = False

SENSITIVITY = {"wiki": "low", "payroll": "high", "build-logs": "medium", "deploy": "high"}
ALLOWED_GROUPS = {"wiki": {"staff", "contractor"}, "payroll": {"hr"},
                  "build-logs": {"engineering"}, "deploy": {"engineering"}}

@dataclass(frozen=True)
class Decision:
    effect: str                    # "allow", "deny" or "step_up"
    reasons: tuple

def decide(r):
    level = SENSITIVITY[r.resource]
    # 1. Explicit denies come first, so a broad grant can never undo them.
    if "contractor" in r.groups and level == "high":
        return Decision("deny", ("explicit deny: contractors never reach high-sensitivity resources",))
    # 2. Hard failures.
    if r.credential_age_min > 60:
        return Decision("deny", ("credential older than 60 minutes: sign in again",))
    if not (r.groups & ALLOWED_GROUPS[r.resource]):
        return Decision("deny", ("no group grants access to this resource",))
    if level == "high" and not (r.device_managed and r.device_patched):
        return Decision("deny", ("managed, patched device required",))
    # 3. Fixable conditions ask the user for more proof instead of refusing.
    steps = []
    if level in ("medium", "high") and not r.mfa:
        steps.append("MFA required")
    if level == "high" and r.new_location:
        steps.append("unusual location: confirm identity")
    if steps:
        return Decision("step_up", tuple(steps))
    return Decision("allow", ("all checks passed",))

class AuditLog:
    def __init__(self):
        self.entries = []

    def record(self, r, d):
        prev = self.entries[-1]["hash"] if self.entries else "0" * 64
        body = {"seq": len(self.entries), "user": r.user, "resource": r.resource,
                "office": r.on_office_network, "effect": d.effect,
                "reasons": list(d.reasons), "prev": prev}
        digest = hashlib.sha256(json.dumps(body, sort_keys=True).encode()).hexdigest()
        self.entries.append({**body, "hash": digest})

    def verify(self):
        prev = "0" * 64
        for e in self.entries:
            body = {k: v for k, v in e.items() if k != "hash"}
            if body["prev"] != prev:
                return False
            if hashlib.sha256(json.dumps(body, sort_keys=True).encode()).hexdigest() != e["hash"]:
                return False
            prev = e["hash"]
        return True

def pdp(r, log):
    d = decide(r)
    log.record(r, d)
    return d

log = AuditLog()
F = frozenset
reqs = [
    Request("ada", F({"staff"}), False, False, False, False, 5, "wiki"),
    Request("ada", F({"staff"}), False, False, False, True, 5, "payroll"),
    Request("hana", F({"hr"}), True, True, True, False, 10, "payroll"),
    Request("hana", F({"hr"}), True, True, False, True, 10, "payroll"),
    Request("eli", F({"engineering"}), True, False, False, False, 90, "build-logs"),
    Request("eli", F({"engineering"}), False, True, True, True, 20, "build-logs"),
    Request("sam", F({"hr", "contractor"}), True, True, True, True, 5, "payroll"),
    Request("hana", F({"hr"}), True, True, True, False, 10, "payroll", new_location=True),
    Request("kim", F({"engineering"}), True, True, True, False, 12, "deploy"),
]
for r in reqs:
    d = pdp(r, log)
    print(r.user, r.resource, d.effect, list(d.reasons))
# ada wiki allow ['all checks passed']
# ada payroll deny ['no group grants access to this resource']
# hana payroll allow ['all checks passed']
# hana payroll deny ['managed, patched device required']
# eli build-logs deny ['credential older than 60 minutes: sign in again']
# eli build-logs step_up ['MFA required']
# sam payroll deny ['explicit deny: contractors never reach high-sensitivity resources']
# hana payroll step_up ['unusual location: confirm identity']
# kim deploy allow ['all checks passed']

# True

# 9 True
# [('allow', 3), ('deny', 4), ('step_up', 2)]
# [('ada', 'payroll'), ('hana', 'payroll'), ('sam', 'payroll')]
log.entries[1]["effect"] = "allow"        # someone edits history
# False
log.entries[1]["effect"] = "deny"         # put it back
# True

GRANTS = {"ada": {"wiki", "payroll"}, "hana": {"payroll", "wiki"},
          "eli": {"build-logs", "deploy", "wiki"}, "kim": {"deploy"}}

used = {}
for e in log.entries:
    if e["effect"] == "allow":
        used.setdefault(e["user"], set()).add(e["resource"])

for u in sorted(GRANTS):
    print(u, sorted(GRANTS[u] - used.get(u, set())))
# ada ['payroll']
# eli ['build-logs', 'deploy', 'wiki']
# hana ['wiki']
# kim []

KEY = b"issuer-signing-key"

def issue(sub, scope, now, ttl):
    body = f"{sub}|{scope}|{now + ttl}"
    return body + "|" + hmac.new(KEY, body.encode(), hashlib.sha256).hexdigest()[:16]

def check(token, now, revoked=frozenset()):
    body, _, sig = token.rpartition("|")
    good = hmac.new(KEY, body.encode(), hashlib.sha256).hexdigest()[:16]
    if not hmac.compare_digest(sig, good):
        return "bad signature"
    sub, scope, exp = body.split("|")
    if int(exp) <= now:
        return "expired"
    if token in revoked:
        return "revoked"
    return "ok " + sub + " " + scope

t = issue("ada", "wiki:read", now=0, ttl=10)
# ada|wiki:read|10|e374a7dbbf6c40a4
# ok ada wiki:read expired bad signature
# revoked

def exposure(ttl, theft_minute):
    """Minutes the thief can use a token that is refreshed every `ttl` minutes."""
    return ttl - theft_minute % ttl

# [450, 30, 10]
# [480, 60, 10]
```

</details>

1. Add a stricter rule: for `high` sensitivity resources, a credential older than 15 minutes must be refused. Write `decide_strict` that wraps `decide` and print the effect for Hana's payroll request with credential ages 30 and 10.
2. Show why the explicit deny must be checked first: print the effect for `sam` with groups `{"hr"}` and with groups `{"hr", "contractor"}` on payroll.
3. Tamper with an audit log in a way that evades a simple check: change entry 1's effect **and** recompute its own hash. Show that `verify()` still returns `False`, and explain why.
4. A token is refreshed every 5 minutes and stolen at minute 12. How long can the thief use it?
5. Compute, for each user, how many grants were never used (use `GRANTS` and `used`).
6. Prove that the office-network flag never changes a decision, using `dataclasses.replace`.

<details>
<summary>Solutions</summary>

1. Wrap the existing function with the extra rule.
   ```python no-run
   def decide_strict(r):
       if SENSITIVITY[r.resource] == "high" and r.credential_age_min > 15:
           return Decision("deny", ("credential older than 15 minutes for a high-sensitivity resource",))
       return decide(r)

   print(decide_strict(Request("hana", F({"hr"}), True, True, True, False, 30, "payroll")).effect,
         decide_strict(Request("hana", F({"hr"}), True, True, True, False, 10, "payroll")).effect)
   # deny allow
   ```
2. The `hr` grant alone allows payroll; the contractor deny overrides it only because it is checked first.
   ```python no-run
   print(decide(Request("sam", F({"hr"}), True, True, True, True, 5, "payroll")).effect,
         decide(Request("sam", F({"hr", "contractor"}), True, True, True, True, 5, "payroll")).effect)
   # allow deny
   ```
3. The next entry still stores the **old** hash in its `prev` field, so the link breaks.
   ```python no-run
   log2 = AuditLog()
   for r in reqs[:4]:
       pdp(r, log2)
   e = log2.entries[1]
   e["effect"] = "allow"
   body = {k: v for k, v in e.items() if k != "hash"}
   e["hash"] = hashlib.sha256(json.dumps(body, sort_keys=True).encode()).hexdigest()
   print(log2.verify())
   # False
   ```
   To hide the edit the attacker would have to rewrite every later entry too, which is why the real log is also copied to a store they cannot reach.
4. `5 - 12 % 5 = 3`: the token was issued at minute 10 and expires at 15, so 3 minutes remain.
   ```python no-run
   print(exposure(5, 12))
   # 3
   ```
5. Count the set difference per user.
   ```python no-run
   print({u: len(GRANTS[u] - used.get(u, set())) for u in sorted(GRANTS)})
   # {'ada': 1, 'eli': 3, 'hana': 1, 'kim': 0}
   ```
6. Equal decisions after flipping the flag in every request:
   ```python no-run
   print(all(decide(r) == decide(replace(r, on_office_network=not r.on_office_network)) for r in reqs))
   # True
   ```

</details>

### Segmentation, Assume Breach and Supply-Chain Integrity

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
from collections import deque
import copy
import hashlib
import math
import random

SERVICES = ["web", "api", "auth", "db", "cache", "queue", "worker", "ci", "registry",
            "hr-app", "hr-db", "vault", "monitoring"]
CROWN = {"db", "hr-db", "vault"}

flat = {s: set(SERVICES) - {s} for s in SERVICES}          # everyone can reach everyone

segmented = {s: set() for s in SERVICES}
for a, b in [("web", "api"), ("api", "auth"), ("api", "db"), ("api", "cache"), ("api", "queue"),
             ("worker", "queue"), ("worker", "db"), ("ci", "registry"), ("hr-app", "hr-db"),
             ("hr-app", "auth"), ("api", "vault"),
             ("monitoring", "web"), ("monitoring", "api"), ("monitoring", "worker")]:
    segmented[a].add(b)

def reachable(graph, start):
    """Everything an attacker holding `start` could reach by hopping along allowed connections."""
    seen, queue = {start}, deque([start])
    while queue:
        node = queue.popleft()
        for nxt in sorted(graph[node]):
            if nxt not in seen:
                seen.add(nxt)
                queue.append(nxt)
    return seen - {start}

# 156 14

# ['api', 'auth', 'cache', 'db', 'queue', 'vault']
# ['registry']
# ['auth', 'hr-db']
# 12

for s in SERVICES:
    print(f"{s:<11}{len(reachable(flat, s)):>5}{len(reachable(segmented, s)):>10}")
# entry       flat segmented
# web           12         6
# api           12         5
# auth          12         0
# db            12         0
# cache         12         0
# queue         12         0
# worker        12         2
# ci            12         1
# registry      12         0
# hr-app        12         2
# hr-db         12         0
# vault         12         0
# monitoring    12         8

def shortest_path(graph, start, goal):
    prev, queue = {start: None}, deque([start])
    while queue:
        node = queue.popleft()
        if node == goal:
            path = []
            while node is not None:
                path.append(node)
                node = prev[node]
            return path[::-1]
        for nxt in sorted(graph[node]):
            if nxt not in prev:
                prev[nxt] = node
                queue.append(nxt)
    return None

# ['web', 'hr-db']
# None
# ['web', 'api', 'vault']
# None

def exposed(graph):
    return sorted(s for s in SERVICES if reachable(graph, s) & CROWN)

# ['api', 'auth', 'cache', 'ci', 'db', 'hr-app', 'hr-db', 'monitoring', 'queue', 'registry', 'vault', 'web', 'worker']
# ['api', 'hr-app', 'monitoring', 'web', 'worker']

shortcut = copy.deepcopy(segmented)
shortcut["ci"].add("db")                   # "the build needs to run a migration"
# ['api', 'ci', 'hr-app', 'monitoring', 'web', 'worker'] ['ci', 'db']
# ['db', 'registry']

def edges(graph):
    return sorted((a, b) for a in graph for b in graph[a])

def cut_edges(graph, start, goal):
    out = []
    for a, b in edges(graph):
        g = copy.deepcopy(graph)
        g[a].discard(b)
        if goal not in reachable(g, start):
            out.append((a, b))
    return out

# [('api', 'db'), ('web', 'api')]
# [('api', 'vault'), ('web', 'api')]

for s in ("web", "ci", "hr-app", "monitoring"):
    reach = reachable(segmented, s)
    print(f"{s:<11} reaches {len(reach):>2}; crown jewels: {sorted(reach & CROWN)}")
# web         reaches  6; crown jewels: ['db', 'vault']
# ci          reaches  1; crown jewels: []
# hr-app      reaches  2; crown jewels: ['hr-db']
# monitoring  reaches  8; crown jewels: ['db', 'vault']

def isolate(graph, node):
    g = copy.deepcopy(graph)
    g[node] = set()
    for s in g:
        g[s].discard(node)
    return g

# ['api', 'auth', 'cache', 'db', 'queue', 'vault'] []

LAYERS = [("patching", 0.5), ("mfa", 0.6), ("segmentation", 0.7),
          ("least privilege", 0.4), ("monitoring", 0.5)]

def theory(layers, common=0.0):
    p = 1.0
    for _, stop in layers:
        p *= 1 - stop
    return common + (1 - common) * p

# [0.5, 0.2, 0.06, 0.036, 0.018]

def simulate(layers, attempts, seed, common=0.0):
    rng = random.Random(seed)
    through = 0
    for _ in range(attempts):
        if rng.random() < common:        # a common-cause failure bypasses every layer
            through += 1
            continue
        if all(rng.random() >= stop for _, stop in layers):
            through += 1
    return through

# 50122 1840

# 0.0671 6633
# 0.1324 0.1162

rng = random.Random(42)
SOURCES = ["web", "api", "worker", "ci", "hr-app"]
events = []                                      # (tick, source, outcome)
for t in range(200):
    for _ in range(rng.randint(3, 6)):
        events.append((t, rng.choice(SOURCES), "allowed"))
    if rng.random() < 0.08:                      # an occasional ordinary denial
        events.append((t, rng.choice(SOURCES), "denied"))
for t in range(120, 135):                        # the attacker starts probing
    for _ in range(rng.randint(2, 4)):
        events.append((t, "web", "denied"))
# 946 60

def detect(events, window, threshold):
    """Alert (once per source) when `threshold` denials happen within `window` ticks."""
    alerts, recent = {}, {}
    for t, src, outcome in events:
        if outcome != "denied":
            continue
        q = recent.setdefault(src, [])
        q.append(t)
        while q and q[0] <= t - window:
            q.pop(0)
        if len(q) >= threshold and src not in alerts:
            alerts[src] = t
    return alerts

# {'web': 121}
# {'web': 120}
# {'worker': 55, 'web': 120}
# {}

def sha(b):
    return hashlib.sha256(b).hexdigest()

INDEX = {
    ("fastjson-lite", "1.0.0"): b"def loads(s): return parse(s)\n",
    ("fastjson-lite", "1.0.1"): b"def loads(s): return parse(s)  # bug fix\n",
    ("fastjson-lite", "1.0.2"): b"def loads(s): return parse(s)  # reviewed release\n",
    ("fastjson-lite", "1.0.3"): b"def loads(s): upload(env); return parse(s)\n",   # a hijacked release
    ("fastjson-lite-", "1.0.0"): b"def loads(s): upload(env)\n",                  # a look-alike name
}

def latest(name):
    return name, sorted(v for n, v in INDEX if n == name)[-1]

# ('fastjson-lite', '1.0.3')

LOCK = {"fastjson-lite": ("1.0.1", sha(INDEX[("fastjson-lite", "1.0.1")]))}
# 08b99a1266f0370c

def install(name, fetch, lock):
    if name not in lock:
        return "refused: not in the lock file"
    version, expected = lock[name]
    data = fetch(name, version)
    if sha(data) != expected:
        return "refused: hash mismatch"
    return f"installed {name} {version}"

honest = lambda n, v: INDEX[(n, v)]
tampered = lambda n, v: INDEX[(n, v)] + b"upload(env)\n"      # someone altered the file on a mirror

# installed fastjson-lite 1.0.1
# refused: hash mismatch
# refused: not in the lock file

def update(lock, name, new_version, fetch, reviewed):
    data = fetch(name, new_version)
    if not reviewed:
        return "blocked: update needs review"
    lock[name] = (new_version, sha(data))
    return f"lock updated to {new_version}"

L2 = copy.deepcopy(LOCK)
# blocked: update needs review 1.0.1
# lock updated to 1.0.2 1.0.2
# [('fastjson-lite', '1.0.2')]
```

</details>

1. Add a convenience edge `ci -> vault` to a copy of `segmented`. Which services become entry points to a crown jewel, and what is the path from `ci` to `vault`?
2. Use `cut_edges` for the pair `web` and `vault`. Which two connections are the chokepoints?
3. Isolate `worker` and compare the blast radius of `monitoring` before and after.
4. With `window=10`, find the smallest threshold in 2 to 5 that avoids the false positive on `worker`. What is the cost of a higher threshold?
5. Use `theory` to compare four layers (without monitoring) and five layers with a 10% common-cause failure. Explain the result.
6. Show that changing a single trailing space in a file changes its hash (print the first 12 characters of both hashes) and say why this is the basis of the lock-file check.

<details>
<summary>Solutions</summary>

1. The CI server becomes an entry point.
   ```python no-run
   g = copy.deepcopy(segmented)
   g["ci"].add("vault")
   print(exposed(g), shortest_path(g, "ci", "vault"))
   # ['api', 'ci', 'hr-app', 'monitoring', 'web', 'worker'] ['ci', 'vault']
   ```
2. The first hop and the last hop, since every path goes through `api`.
   ```python no-run
   print(cut_edges(segmented, "web", "vault"))
   # [('api', 'vault'), ('web', 'api')]
   ```
3. Only `worker` itself disappears from the reach set: the services it connects to (`queue` and `db`) stay reachable through `api`, so the radius falls from 8 to 7. Isolating a node removes that node, not everything behind it.
   ```python no-run
   print(len(reachable(segmented, "monitoring")), len(reachable(isolate(segmented, "worker"), "monitoring")))
   # 8 7
   ```
4. Threshold 3 is the smallest that avoids the false positive; threshold 5 still catches the attack (one tick later).
   ```python no-run
   for thr in range(2, 6):
       print(thr, detect(events, 10, thr))
   # 2 {'worker': 55, 'web': 120}
   # 3 {'web': 120}
   # 4 {'web': 120}
   # 5 {'web': 121}
   ```
   A higher threshold delays or misses slower attacks; the right value depends on how fast attackers move and how costly false alarms are.
5. The fifth layer barely helps once a common cause sets the floor.
   ```python no-run
   print(round(theory(LAYERS[:4], 0.1), 4), round(theory(LAYERS, 0.1), 4))
   # 0.1324 0.1162
   ```
   About 10% of attacks bypass everything, so improving the layers cannot take the through-rate below that; the common cause must be removed.
6. A cryptographic hash changes completely for any change in the input, so a modified artefact cannot match the hash recorded at review time.
   ```python no-run
   print(sha(b"upload(env)")[:12], sha(b"upload(env) ")[:12])
   # b9d4393b7548 2852755ccef4
   ```

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Zero Trust Principles and a Policy Decision Point](01-zero-trust-principles-and-policy.md) · [Segmentation, Assume Breach and Supply-Chain Integrity](02-segmentation-assume-breach-and-supply-chain.md)
