# Cloud Fundamentals: Exercises

These problems go with the [Cloud Fundamentals lesson](README.md). Try each one before opening its solution.

## Problems

### Cloud Building Blocks

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
from collections import Counter

LAYERS = ["facility", "hardware", "hypervisor", "operating system", "runtime", "application", "access settings", "data"]
FIRST_CUSTOMER_LAYER = {"on-premises": "facility", "IaaS": "operating system", "PaaS": "application", "SaaS": "access settings"}

def who(model, layer):
    return "you" if LAYERS.index(layer) >= LAYERS.index(FIRST_CUSTOMER_LAYER[model]) else "provider"

# layer             on-premises  IaaS         PaaS         SaaS         
for layer in LAYERS:
    print(f"{layer:<18}" + "".join(f"{who(m, layer):<13}" for m in FIRST_CUSTOMER_LAYER))
# facility          you          provider     provider     provider     
# hardware          you          provider     provider     provider     
# hypervisor        you          provider     provider     provider     
# operating system  you          you          provider     provider     
# runtime           you          you          provider     provider     
# application       you          you          you          provider     
# access settings   you          you          you          you          
# data              you          you          you          you          

def audit(bucket):
    findings = []
    if bucket.get("public_read"):
        findings.append("anyone on the internet can read it")
    if not bucket.get("encrypted"):
        findings.append("not encrypted at rest")
    if not bucket.get("versioning"):
        findings.append("an overwrite or delete cannot be undone")
    return findings

for name, settings in {
    "reports": {"public_read": True, "encrypted": True, "versioning": False},
    "backups": {"public_read": False, "encrypted": True, "versioning": True},
}.items():
    print(name, audit(settings))
# reports ['anyone on the internet can read it', 'an overwrite or delete cannot be undone']
# backups []

def availability(single, copies):
    return 1 - (1 - single) ** copies

def minutes_down_per_month(a):
    return (1 - a) * 30 * 24 * 60

for copies in (1, 2, 3):
    a = availability(0.99, copies)
    print(copies, f"{a:.6f}", round(minutes_down_per_month(a), 1))
# 1 0.990000 432.0
# 2 0.999900 4.3
# 3 0.999999 0.0

chain = {"load balancer": 0.9999, "web": 0.999, "database": 0.995}
total = 1.0
for part, a in chain.items():
    total *= a
# 0.993906 263

def place(count, zones):
    return Counter(zones[i % len(zones)] for i in range(count))

def survivors(placement, lost_zone):
    return sum(n for z, n in placement.items() if z != lost_zone)

placement = place(7, ["a", "b", "c"])
# {'a': 3, 'b': 2, 'c': 2}
# 4

def needed(required, zones):
    total = required
    while min(survivors(place(total, zones), z) for z in zones) < required:
        total += 1
    return total

for zones in (["a", "b"], ["a", "b", "c"], ["a", "b", "c", "d"]):
    print(len(zones), "zones:", needed(6, zones))
# 2 zones: 12
# 3 zones: 9
# 4 zones: 8

class ObjectStore:
    def __init__(self):
        self.versions = {}

    def put(self, key, data):
        self.versions.setdefault(key, []).append(data)

    def delete(self, key):
        self.versions.setdefault(key, []).append(None)     # a delete marker

    def get(self, key, version=-1):
        data = self.versions[key][version]
        if data is None:
            raise KeyError(key)
        return data

    def list(self, prefix=""):
        return sorted(k for k, v in self.versions.items() if k.startswith(prefix) and v[-1] is not None)

store = ObjectStore()
store.put("logs/a.txt", b"one")
store.put("logs/b.txt", b"two")
store.put("logs/a.txt", b"one, edited")
store.delete("logs/b.txt")
# ['logs/a.txt']
# b'one, edited' b'one'
# b'two'

primary, replica, pending = {}, {}, []

def write(key, value):
    primary[key] = value
    pending.append((key, value))

def replicate(entries):
    for _ in range(entries):
        if pending:
            key, value = pending.pop(0)
            replica[key] = value

write("order:1", "paid")
write("order:2", "new")
replicate(1)
# new None 1
replicate(1)
# new 0
```

</details>

1. For a managed database, name two things the provider does and two you still do.
2. Compute the availability of two independent copies that are each 95% available.
3. A request passes through two services in series, each 99.9% available. What is the combined availability?
4. Pick a storage kind for: a virtual machine's boot disk; ten million product images; a folder shared by three older servers.
5. You need 8 instances after losing any one of 4 zones. How many must you run?
6. A user updates their name and the next page shows the old one. Give one likely cause and one fix.

<details>
<summary>Solutions</summary>

1. Provider: patching and backup machinery, hardware replacement. You: schema and queries, access rules, restore testing.
2. `1 - 0.05 * 0.05`:
   ```python no-run
   print(round(availability(0.95, 2), 4))
   # 0.9975
   ```
3. Multiply:
   ```python no-run
   print(round(0.999 * 0.999, 6))
   # 0.998001
   ```
4. Block, object, file.
5. Three surviving zones must hold 8:
   ```python no-run
   print(needed(8, ["a", "b", "c", "d"]))
   # 11
   ```
6. The read went to a lagging replica. Read the user's own recent data from the primary for a short time after a write.

</details>

### Identity And Access

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
from fnmatch import fnmatchcase

def matches(patterns, value):
    return any(fnmatchcase(value, p) for p in patterns)

def conditions_met(conditions, context):
    for key, expected in conditions.items():
        if context.get(key) != expected:
            return False
    return True

def statement_applies(st, action, resource, context):
    return (matches(st["actions"], action)
            and matches(st["resources"], resource)
            and conditions_met(st.get("when", {}), context))

def evaluate(policies, action, resource, context=None):
    context = context or {}
    hits = [st for p in policies for st in p
            if statement_applies(st, action, resource, context)]
    if any(st["effect"] == "deny" for st in hits):
        return "deny (explicit)"
    if any(st["effect"] == "allow" for st in hits):
        return "allow"
    return "deny (default)"

analyst = [
    {"effect": "allow", "actions": ["storage:Get*", "storage:List*"], "resources": ["bucket/reports/*"]},
    {"effect": "deny", "actions": ["storage:*"], "resources": ["bucket/reports/salaries/*"]},
]

for action, resource in [
    ("storage:GetObject", "bucket/reports/q1.csv"),
    ("storage:DeleteObject", "bucket/reports/q1.csv"),
    ("storage:GetObject", "bucket/reports/salaries/all.csv"),
    ("storage:GetObject", "bucket/other/x"),
]:
    print(action, resource, "->", evaluate([analyst], action, resource))
# storage:GetObject bucket/reports/q1.csv -> allow
# storage:DeleteObject bucket/reports/q1.csv -> deny (default)
# storage:GetObject bucket/reports/salaries/all.csv -> deny (explicit)
# storage:GetObject bucket/other/x -> deny (default)

allow_all = [{"effect": "allow", "actions": ["*"], "resources": ["*"]}]
guardrail = [{"effect": "deny", "actions": ["logs:Delete*"], "resources": ["*"]}]
# deny (explicit)
# deny (explicit)

ops = [
    {"effect": "allow", "actions": ["compute:*"], "resources": ["vm/*"]},
    {"effect": "deny", "actions": ["compute:Terminate*"], "resources": ["vm/prod-*"], "when": {"mfa": False}},
]
for mfa in (True, False):
    print(mfa, evaluate([ops], "compute:TerminateInstance", "vm/prod-1", {"mfa": mfa}))
# True allow
# False deny (explicit)

# allow

safer = [
    {"effect": "allow", "actions": ["compute:Terminate*"], "resources": ["vm/*"], "when": {"mfa": True}},
]
# deny (default)

def evaluate_with_boundary(identity, boundary, action, resource):
    first = evaluate([identity], action, resource)
    if first != "allow":
        return first
    return "allow" if evaluate([boundary], action, resource) == "allow" else "deny (boundary)"

developer = [{"effect": "allow", "actions": ["*"], "resources": ["*"]}]
boundary = [{"effect": "allow", "actions": ["storage:*", "queue:*"], "resources": ["*"]}]
for action in ("queue:Send", "iam:CreateUser"):
    print(action, evaluate_with_boundary(developer, boundary, action, "x"))
# queue:Send allow
# iam:CreateUser deny (boundary)

TRUST = {"role/uploader": ["service/web"]}           # who may assume each role
ROLE_POLICIES = {"role/uploader": [{"effect": "allow", "actions": ["storage:PutObject"], "resources": ["bucket/uploads/*"]}]}

def assume(principal, role, now, lifetime=60):
    if principal not in TRUST.get(role, []):
        raise PermissionError(f"{principal} may not assume {role}")
    return {"role": role, "expires": now + lifetime}

def call(token, action, resource, now):
    if now >= token["expires"]:
        return "deny (expired)"
    return evaluate([ROLE_POLICIES[token["role"]]], action, resource)

token = assume("service/web", "role/uploader", now=0)
# allow
# deny (default)
# deny (expired)
try:
    assume("service/batch", "role/uploader", now=0)
except PermissionError as error:
    print(error)
# service/batch may not assume role/uploader

granted = {"storage:GetObject", "storage:PutObject", "storage:DeleteObject", "queue:Send", "iam:CreateUser"}
used_in_log = ["storage:GetObject", "queue:Send", "storage:GetObject", "storage:PutObject"]
# never used: ['iam:CreateUser', 'storage:DeleteObject']

def risky(policy):
    findings = []
    for i, st in enumerate(policy):
        if st["effect"] != "allow":
            continue
        if "*" in st["actions"]:
            findings.append((i, "every action"))
        if any(a.startswith("iam:") for a in st["actions"]):
            findings.append((i, "can change permissions"))
        if "*" in st["resources"] and not st.get("when"):
            findings.append((i, "every resource, no condition"))
    return findings

# [(0, 'every action'), (0, 'every resource, no condition')]
# []
```

</details>

1. Evaluate `storage:GetObject` on `bucket/reports/salaries/x` with `[analyst, allow_all]`.
2. Write a policy that lets a service send to one queue called `queue/orders` and nothing else, and test it.
3. A statement denies `compute:*` on `vm/prod-*`. Does it block `compute:Stop` on `vm/test-1`?
4. Why does a boundary of `["storage:*"]` not let a role with no identity statements read storage?
5. A token lasts 60 units and is issued at `now=100`. Is a call at `now=160` accepted?
6. List two checks you would add to `risky`.

<details>
<summary>Solutions</summary>

1. The explicit deny wins:
   ```python no-run
   print(evaluate([analyst, allow_all], "storage:GetObject", "bucket/reports/salaries/x"))
   # deny (explicit)
   ```
2. One allow statement:
   ```python no-run
   sender = [{"effect": "allow", "actions": ["queue:Send"], "resources": ["queue/orders"]}]
   print(evaluate([sender], "queue:Send", "queue/orders"), "|", evaluate([sender], "queue:Send", "queue/payments"))
   # allow | deny (default)
   ```
3. No. The resource pattern does not match, so that statement says nothing about it.
4. A boundary only limits. The role still needs an allow of its own.
5. No: the code rejects `now >= expires`.
   ```python no-run
   late = assume("service/web", "role/uploader", now=100)
   print(call(late, "storage:PutObject", "bucket/uploads/a", now=160))
   # deny (expired)
   ```
6. For example: wildcard at the end of a service prefix (`storage:*`), and `Delete` actions on production resources without a condition.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Cloud Building Blocks](01-cloud-building-blocks.md) · [Identity And Access](02-identity-and-access-policies.md)
