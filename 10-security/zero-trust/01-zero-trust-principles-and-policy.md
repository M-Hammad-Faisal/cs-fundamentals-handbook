# Zero Trust Principles and a Policy Decision Point

**Prerequisites:** [Threat modeling](../threat-modeling/README.md), [authentication and authorization](../authentication/README.md) and [applied cryptography](../authenticated-encryption/README.md) (helpful, for the token signature). **You will learn:** why "inside the network" is not a credential, the core principles of zero trust (verify explicitly, least privilege, assume breach, short-lived credentials), how to build a runnable **policy decision point** that weighs identity, device posture, resource sensitivity and context and returns allow, deny or step-up with reasons, how a **tamper-evident audit log** records every decision, how an **access review** finds unused privileges, and why short-lived tokens shrink the damage of a theft. Everything is a small simulation in plain Python with a fake clock; nothing touches a real system.

## 1. In plain words

Picture an office with a front gate and a guard. Once you are past the gate, every door inside is unlocked: the server room, the payroll cabinet, the CEO's drawer. The guard is a **castle wall**, and everything inside the wall is trusted.

Now someone steals a visitor badge, or a staff member is tricked into opening a bad attachment. They are "inside", so everything opens. This is the old **castle-and-moat** model of network security, and it fails whenever the attacker gets one foothold.

**Zero trust** removes the idea that where you are is who you are. Instead, **every request** to **every resource** is checked, using who is asking, what device they are on, what they are asking for and the circumstances. The slogan is **never trust, always verify**. Think of a building where each door has its own badge reader that checks your badge, your clearance for that room and whether your badge is still valid today.

Zero trust is an **architecture and a set of habits**, not a product you can buy. It is the application, at the scale of an organisation, of the question from [threat modelling](../threat-modeling/README.md): what if the attacker is already inside?

## 2. The principles

| Principle | In plain words | Example |
|-----------|----------------|---------|
| **Verify explicitly** | Authenticate and authorise every request using all available signals | Each API call carries a verified identity and is checked against policy |
| **Least privilege** | Give the minimum access for the job, for the minimum time | A support agent can read tickets, not payroll; admin rights are requested and expire |
| **Assume breach** | Design as if an attacker is already inside | Log everything, limit what any one account reaches, rehearse recovery |
| **Segment** | Many small rooms, not one big hall | Build servers cannot connect to the HR database (the [next lesson](02-segmentation-assume-breach-and-supply-chain.md)) |
| **Short-lived credentials** | Keys that expire quickly | Tokens valid for minutes, refreshed automatically |
| **Check device health** | Trust the person *and* the machine | Only managed, patched, disk-encrypted laptops reach sensitive systems |
| **Decide centrally, enforce everywhere** | One policy, many enforcement points | A policy service decides; proxies and services enforce |
| **Monitor and adapt** | Treat access as continuous, not a one-off login | Re-evaluate on risk changes; log for detection and audit |

A useful split of roles, used by most architectures: a **policy enforcement point (PEP)** sits in the path of every request (a proxy, a gateway, a library inside a service) and asks a **policy decision point (PDP)** "may this request proceed?". The PDP evaluates rules and returns an answer plus reasons. We build a PDP next.

## 3. A policy decision point you can run

A request carries context. We make it a frozen dataclass so it cannot be altered after it is built (a decision should be about exactly what was asked).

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
```

Three design choices are worth noticing. **Explicit deny first**: if "contractors never reach payroll" were checked after the group rules, a user who is in both `hr` and `contractor` would be allowed by the `hr` grant. **Three outcomes, not two**: a missing MFA is something the user can fix, so the answer is `step_up` (ask for it) rather than a flat `deny`. **The office network is ignored**: `on_office_network` is stored for the audit trail but no rule reads it.

### Running it with an audit log

A decision nobody can review is half a control. The audit log records **every** decision with the reasons. To make it **tamper-evident**, each entry includes the hash of the previous entry (a hash chain), so changing or deleting an old entry breaks every later link.

```python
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
```

Read the results as a story:

- Ada reads the low-sensitivity wiki with no extras, but is refused payroll **even from the office network**: her groups do not grant it.
- Hana, in the right group on a healthy device, reaches payroll **from outside the office**. The same Hana on an unpatched device is refused even **from inside** it.
- Eli is refused once (credential 90 minutes old) and asked once for MFA (`step_up`), not refused.
- Sam is in the `hr` group, which would grant payroll, but the explicit contractor deny wins.
- Hana from a new location is asked to confirm her identity, and Kim reaches the deploy tool because every signal is good.

Prove that the office network really plays no part: flip the field in every request and compare the decisions.

```python
print(all(decide(r) == decide(replace(r, on_office_network=not r.on_office_network)) for r in reqs))
# True
```

### Checking the audit log

```python
print(len(log.entries), log.verify())
# 9 True
print(sorted(collections.Counter(e["effect"] for e in log.entries).items()))
# [('allow', 3), ('deny', 4), ('step_up', 2)]
print(sorted((e["user"], e["resource"]) for e in log.entries if e["office"] and e["effect"] == "deny"))
# [('ada', 'payroll'), ('hana', 'payroll'), ('sam', 'payroll')]
log.entries[1]["effect"] = "allow"        # someone edits history
print(log.verify())
# False
log.entries[1]["effect"] = "deny"         # put it back
print(log.verify())
# True
```

Three denials came from **inside the office network**, which is the whole point: being inside bought nothing. Editing one entry made `verify()` return `False` because its recomputed hash no longer matches. An attacker who edits an entry **and** recomputes its hash is still caught, because the next entry's `prev` field points at the old hash (practice problem 3). In a real system the log is also shipped to a separate, append-only store the attacker cannot reach, otherwise they could rewrite the whole chain.

## 4. Least privilege and the access review

Least privilege is easy to state and hard to keep: people collect access over time and never give it back. The audit log makes a **periodic access review** possible. Compare what each person is **granted** with what they **actually used**:

```python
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
```

Each line lists grants that were **never used** in this window: Ada's payroll grant was never exercised successfully, Eli never got in at all, Hana never touched the wiki and Kim uses everything she has. These are **candidates** to remove, not proof they are unnecessary (someone on leave is idle), so a review confirms with the owner. The better pattern is **just-in-time access**: grant a privilege on request, for a short time, with an approval, and let it expire by itself.

## 5. Short-lived credentials

A long-lived credential is a ticking bomb: if it leaks (a log file, a laptop, a screenshot), the attacker has it until someone notices. A short-lived credential expires on its own. We model a signed token with an expiry on a **fake clock** (minutes), so the output is deterministic:

```python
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
print(t)
# ada|wiki:read|10|e374a7dbbf6c40a4
print(check(t, 5), check(t, 10), check(t.replace("wiki", "payroll"), 5))
# ok ada wiki:read expired bad signature
print(check(t, 5, revoked={t}))
# revoked
```

Valid at minute 5, expired at minute 10 (the expiry is part of the signed body), and a token edited to say `payroll` fails its signature. (A real system would use a standard format such as a signed JWT; see [authentication](../authentication/README.md). The principle is the same.) Short lifetimes also limit how long a **stolen** token works. If a token is stolen at a random moment, the attacker's window is what is left of the current lifetime:

```python
def exposure(ttl, theft_minute):
    """Minutes the thief can use a token that is refreshed every `ttl` minutes."""
    return ttl - theft_minute % ttl

print([exposure(ttl, 30) for ttl in (480, 60, 10)])
# [450, 30, 10]
print([exposure(ttl, 0) for ttl in (480, 60, 10)])
# [480, 60, 10]
```

If tokens last 8 hours (480 minutes) a thief at minute 30 keeps the token for another 450 minutes; at 60 minutes, 30; at 10 minutes, only 10. Short lifetimes cost more refreshes, which is why the refresh must be automatic and tied to a re-check of the policy (the device may have become unhealthy since the last issue). Pair them with **revocation** for emergencies, as the `revoked` set above does.

## 6. What changes in real systems

- **A policy engine, not scattered `if` statements.** Policies live in one reviewed place (a policy service or a policy language), versioned and tested, and enforced by proxies and libraries. Decisions return reasons so users and auditors can understand them.
- **Identity is the new perimeter.** Strong authentication (phishing-resistant MFA where possible), device identity and posture, and a central identity provider replace "which network are you on".
- **Context signals.** Real policies use device management state, patch level, location and behaviour patterns, and respond with allow, deny or step-up. They are tuned over time to balance security and friction.
- **Audit and detection.** Every decision is logged and shipped to a separate store; unusual patterns raise alerts (see the next lesson).
- **Incremental adoption.** Organisations rarely switch overnight. A common path is: inventory resources, add MFA and single sign-on, put the most sensitive applications behind an identity-aware proxy, move to short-lived credentials, then segment the network.

## 7. Common mistakes

- Treating "internal network" or a VPN login as proof of identity.
- Checking identity once at login and never again.
- Checking the grant before the explicit deny, so a broad role overrides a specific restriction.
- A policy that returns only allow or deny, forcing users to work around friction instead of stepping up.
- Long-lived credentials with no expiry or rotation, especially service accounts.
- Logging decisions to a place the same attacker can edit.
- Never reviewing access, so privileges only ever accumulate.
- Believing a single product "implements zero trust".
- Enforcing policy only at the front door and trusting traffic between internal services.

## 8. Two real-world examples

Both are illustrative scenarios, not reports of specific incidents.

**Example 1: A stolen laptop.** An employee's laptop is stolen with the VPN client installed. Under the old model, whoever holds it is "on the network" and can browse the file servers. Under a zero-trust model the device's certificate and posture are checked on each request, the disk is encrypted, the credential was issued minutes ago and has expired, and the account's access is revoked as soon as the loss is reported. The thief gets, at most, a login screen. The harm is bounded by short lifetimes, device checks and the ability to revoke.

**Example 2: A contractor with too much access.** A contractor is added to a broad `engineering` group for one project and keeps it for a year. A review of granted versus used access shows the grant was never used after the first month. The team replaces broad groups with time-boxed grants, adds an explicit rule that contractors cannot reach production secrets, and logs every access. The attacker who later phishes that contractor finds an account that cannot reach anything sensitive.

## 9. Practice

1. Add a stricter rule: for `high` sensitivity resources, a credential older than 15 minutes must be refused. Write `decide_strict` that wraps `decide` and print the effect for Hana's payroll request with credential ages 30 and 10.
2. Show why the explicit deny must be checked first: print the effect for `sam` with groups `{"hr"}` and with groups `{"hr", "contractor"}` on payroll.
3. Tamper with an audit log in a way that evades a simple check: change entry 1's effect **and** recompute its own hash. Show that `verify()` still returns `False`, and explain why.
4. A token is refreshed every 5 minutes and stolen at minute 12. How long can the thief use it?
5. Compute, for each user, how many grants were never used (use `GRANTS` and `used`).
6. Prove that the office-network flag never changes a decision, using `dataclasses.replace`.

<details>
<summary>Solutions</summary>

1. Wrap the existing function with the extra rule.
   ```python
   def decide_strict(r):
       if SENSITIVITY[r.resource] == "high" and r.credential_age_min > 15:
           return Decision("deny", ("credential older than 15 minutes for a high-sensitivity resource",))
       return decide(r)

   print(decide_strict(Request("hana", F({"hr"}), True, True, True, False, 30, "payroll")).effect,
         decide_strict(Request("hana", F({"hr"}), True, True, True, False, 10, "payroll")).effect)
   # deny allow
   ```
2. The `hr` grant alone allows payroll; the contractor deny overrides it only because it is checked first.
   ```python
   print(decide(Request("sam", F({"hr"}), True, True, True, True, 5, "payroll")).effect,
         decide(Request("sam", F({"hr", "contractor"}), True, True, True, True, 5, "payroll")).effect)
   # allow deny
   ```
3. The next entry still stores the **old** hash in its `prev` field, so the link breaks.
   ```python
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
   ```python
   print(exposure(5, 12))
   # 3
   ```
5. Count the set difference per user.
   ```python
   print({u: len(GRANTS[u] - used.get(u, set())) for u in sorted(GRANTS)})
   # {'ada': 1, 'eli': 3, 'hana': 1, 'kim': 0}
   ```
6. Equal decisions after flipping the flag in every request:
   ```python
   print(all(decide(r) == decide(replace(r, on_office_network=not r.on_office_network)) for r in reqs))
   # True
   ```

</details>

## 10. Check yourself

1. What is wrong with the castle-and-moat model?
2. What does "never trust, always verify" mean in practice?
3. What is the difference between a policy enforcement point and a policy decision point?
4. Why is `step_up` a better outcome than `deny` for a missing MFA?
5. Why must explicit denies be evaluated before grants?
6. What does a hash-chained audit log protect against, and what does it not?
7. How do short-lived credentials limit damage, and what must accompany them?
8. Why is zero trust "not a product"?

<details>
<summary>Answers</summary>

1. Everything inside the perimeter is trusted, so one foothold (a stolen device, a phished user) gives access to everything.
2. Every request is authenticated and authorised using identity, device health, resource sensitivity and context, regardless of network location, and the answer is logged.
3. The PEP sits in the request path and enforces; the PDP evaluates policy and returns the decision and reasons, so the policy lives in one place.
4. MFA is something the user can supply; asking for it keeps the legitimate user productive while still blocking an attacker who cannot, whereas a flat deny just drives workarounds.
5. A broad grant (such as a group) would otherwise override a specific restriction, so a user in two groups could slip through.
6. It makes silent edits or deletions detectable, because later hashes no longer match. It does not stop an attacker who can rewrite the whole chain, so the log should also be copied to an append-only store they cannot reach.
7. A stolen credential works only until it expires, so the attacker's window is short. They need automatic refresh tied to re-evaluating policy, and revocation for emergencies.
8. It is a set of principles applied across identity, devices, networks, applications and monitoring; no single tool supplies all of it.

</details>

[Back to Security](../README.md)
