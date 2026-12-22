# Identity And Access: Writing And Evaluating Policies

**Prerequisites:** [authentication and authorisation](../../10-security/authentication/README.md) and [cloud building blocks](01-cloud-building-blocks.md). **You will learn:** principals, actions, resources and policies; the "explicit deny, then allow, otherwise deny" rule; conditions, boundaries and temporary credentials; and you will build a policy evaluator and a simple access reviewer.

## 1. In plain words

Every cloud API call asks one question: **may this principal do this action on this resource, right now?**

- **Principal:** who is asking (a person, or a program such as a running service).
- **Action:** what they want to do (`storage:GetObject`).
- **Resource:** what they want to do it to (`bucket/reports/q1.csv`).
- **Context:** facts about the request (source network, whether a second factor was used, time).

Analogy: a building pass. Your pass lists doors you may open. A "closed for repairs" sign on a door beats your pass. A door not on your pass stays shut.

The names in this lesson are a made-up, simplified policy language. Real providers differ in syntax and in details of evaluation, so read their documentation before relying on any rule.

## 2. Identities

| Identity | For | Credential |
|----------|-----|------------|
| User | a person | password plus second factor, usually through single sign-on |
| Group | several people with the same job | none of its own |
| Role / service identity | a program, or a person temporarily | short-lived tokens issued on demand |
| Root / owner account | the account itself | guard it, do not use it daily |

A **role** is a set of permissions that someone can *assume* for a while. A service running on a cloud machine should assume a role, not carry a long-lived key in a configuration file. A leaked key works until somebody notices and revokes it; a short-lived token expires by itself.

## 3. Policies

A policy is a list of **statements**. Each has an effect (`allow` or `deny`), actions, resources and optional conditions. `*` is a wildcard.

The evaluation rule used by the major clouds, in its simplest form:

1. If any matching statement says **deny**, the answer is deny.
2. Otherwise, if any matching statement says **allow**, the answer is allow.
3. Otherwise deny (**default deny**).

## 4. A policy evaluator you can run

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
```

Note that in `fnmatch`, `*` also matches `/`, so `bucket/reports/*` covers nested keys. Real providers define their own wildcard rules.

### The order of policies does not matter

```python
allow_all = [{"effect": "allow", "actions": ["*"], "resources": ["*"]}]
guardrail = [{"effect": "deny", "actions": ["logs:Delete*"], "resources": ["*"]}]
print(evaluate([allow_all, guardrail], "logs:DeleteStream", "log/audit"))
# deny (explicit)
print(evaluate([guardrail, allow_all], "logs:DeleteStream", "log/audit"))
# deny (explicit)
```

A broad allow cannot undo a deny. This is why organisation-wide **guardrails** are written as denies.

## 5. Conditions

A condition narrows a statement to requests with certain facts.

```python
ops = [
    {"effect": "allow", "actions": ["compute:*"], "resources": ["vm/*"]},
    {"effect": "deny", "actions": ["compute:Terminate*"], "resources": ["vm/prod-*"], "when": {"mfa": False}},
]
for mfa in (True, False):
    print(mfa, evaluate([ops], "compute:TerminateInstance", "vm/prod-1", {"mfa": mfa}))
# True allow
# False deny (explicit)
```

Now the trap: what if the context has no `mfa` key at all?

```python
print(evaluate([ops], "compute:TerminateInstance", "vm/prod-1", {}))
# allow
```

The deny did not match, because `None` is not `False`, so the request was **allowed**. Safer to require the good value in the allow:

```python
safer = [
    {"effect": "allow", "actions": ["compute:Terminate*"], "resources": ["vm/*"], "when": {"mfa": True}},
]
print(evaluate([safer], "compute:TerminateInstance", "vm/prod-1", {}))
# deny (default)
```

Real policy languages have their own rules for missing keys. Test the missing case every time.

## 6. Limits on top of grants: permission boundaries

Some clouds let an administrator set a **boundary**: the most a role may ever have. The effective permission is what the identity policy allows **and** the boundary allows.

```python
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
```

A boundary grants nothing on its own. It only cuts.

## 7. Temporary credentials

Assuming a role returns a token with an expiry time. The sketch below uses a counter as a fake clock and a plain dictionary as the issuer. A real system signs tokens cryptographically.

```python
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
print(call(token, "storage:PutObject", "bucket/uploads/cat.png", now=10))
# allow
print(call(token, "storage:GetObject", "bucket/uploads/cat.png", now=10))
# deny (default)
print(call(token, "storage:PutObject", "bucket/uploads/cat.png", now=61))
# deny (expired)
try:
    assume("service/batch", "role/uploader", now=0)
except PermissionError as error:
    print(error)
# service/batch may not assume role/uploader
```

A role therefore has **two** questions: who may assume it (the trust policy) and what it may do (the permission policy).

## 8. Least privilege and reviewing access

**Least privilege** means granting only what the job needs. You rarely get it right first time, so review: compare what is granted with what was actually used.

```python
granted = {"storage:GetObject", "storage:PutObject", "storage:DeleteObject", "queue:Send", "iam:CreateUser"}
used_in_log = ["storage:GetObject", "queue:Send", "storage:GetObject", "storage:PutObject"]
print("never used:", sorted(granted - set(used_in_log)))
# never used: ['iam:CreateUser', 'storage:DeleteObject']
```

"Never used during the log window" is a hint, not proof: a yearly job or a disaster procedure may need it. Check before removing.

### Finding risky statements

```python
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

print(risky(developer))
# [(0, 'every action'), (0, 'every resource, no condition')]
print(risky(analyst))
# []
```

Permission to edit permissions deserves special care: a principal that can attach policies to itself can become an administrator (**privilege escalation**).

## 9. What changes in real systems

- There are more layers: organisation guardrails, identity policies, resource policies (attached to the resource itself), boundaries and session limits.
- Access between two accounts usually needs a yes from **both** sides.
- Providers offer policy simulators and logs of API calls. Use them instead of guessing, and check what is logged: AWS CloudTrail, for example, does not record data events by default.
- Policy changes can take a short while to apply everywhere.

## 10. Common mistakes

- Putting long-lived keys in source code. See [secrets and supply chain](../../10-security/secrets-and-supply-chain/README.md).
- `"actions": ["*"]` "just for now".
- Giving permissions to individuals one at a time instead of to roles or groups.
- Forgetting the resource: allowing `storage:GetObject` on `*` rather than on one bucket.
- Using deny statements with conditions and never testing the missing-key case.
- Sharing one identity among several people, so logs cannot say who acted.

## 11. Two real-world examples

**Example 1: A deployment pipeline.** The pipeline proves who it is with a short-lived identity token from the CI system and assumes a role that can update one service only. No key is stored in the repository.

**Example 2: An audit log bucket.** Services may write new entries. A guardrail denies deletion to everyone, including administrators of the project, so an intruder cannot easily erase their tracks.

## 12. Practice

1. Evaluate `storage:GetObject` on `bucket/reports/salaries/x` with `[analyst, allow_all]`.
2. Write a policy that lets a service send to one queue called `queue/orders` and nothing else, and test it.
3. A statement denies `compute:*` on `vm/prod-*`. Does it block `compute:Stop` on `vm/test-1`?
4. Why does a boundary of `["storage:*"]` not let a role with no identity statements read storage?
5. A token lasts 60 units and is issued at `now=100`. Is a call at `now=160` accepted?
6. List two checks you would add to `risky`.

<details>
<summary>Solutions</summary>

1. The explicit deny wins:
   ```python
   print(evaluate([analyst, allow_all], "storage:GetObject", "bucket/reports/salaries/x"))
   # deny (explicit)
   ```
2. One allow statement:
   ```python
   sender = [{"effect": "allow", "actions": ["queue:Send"], "resources": ["queue/orders"]}]
   print(evaluate([sender], "queue:Send", "queue/orders"), "|", evaluate([sender], "queue:Send", "queue/payments"))
   # allow | deny (default)
   ```
3. No. The resource pattern does not match, so that statement says nothing about it.
4. A boundary only limits. The role still needs an allow of its own.
5. No: the code rejects `now >= expires`.
   ```python
   late = assume("service/web", "role/uploader", now=100)
   print(call(late, "storage:PutObject", "bucket/uploads/a", now=160))
   # deny (expired)
   ```
6. For example: wildcard at the end of a service prefix (`storage:*`), and `Delete` actions on production resources without a condition.

</details>

## 13. Check yourself

1. Which four facts does an authorisation decision use?
2. State the three-step evaluation rule.
3. Why prefer roles to long-lived keys?
4. What two policies does a role have?
5. What does a permission boundary grant on its own?
6. Why can a conditional deny fail to protect you?
7. Why is permission to edit policies special?
8. Why is an unused permission only a hint?

<details>
<summary>Answers</summary>

1. Principal, action, resource and context.
2. Any matching deny means deny; else any matching allow means allow; else deny.
3. Their tokens expire on their own and are not stored in files.
4. A trust policy (who may assume it) and a permission policy (what it may do).
5. Nothing.
6. The condition may not match when the key is missing, leaving an allow in effect.
7. It can be used to grant oneself any other permission.
8. The log window may not include rare but necessary jobs.

</details>

[Back to Cloud And DevOps](../README.md)
