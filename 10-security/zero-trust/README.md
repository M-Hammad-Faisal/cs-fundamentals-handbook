# Zero Trust and Defence in Depth

Zero trust is the security habit of **never granting access because of where a request comes from**: every request is checked for who is asking, from what device and for what, and the damage of any single failure is kept small by layers, segmentation and short-lived credentials. This topic explains the idea, builds a working policy decision point, and shows how segmentation, detection and supply-chain checks fit around it.

## Detailed lessons

- [Zero trust principles and a policy decision point](01-zero-trust-principles-and-policy.md): the principles, a runnable policy engine with step-up, a tamper-evident audit log, access review and short-lived tokens
- [Segmentation, assume breach and supply-chain integrity](02-segmentation-assume-breach-and-supply-chain.md): a reachability-graph simulation of blast radius, tabletop exercises, defence-in-depth maths, detection rules, containment, pinning and hash verification

The rest of this page is the concept overview and quick reference.

## 1. The idea in one picture

Old model, **castle and moat**: a firewall around the office network, and everything inside it is trusted. Once an attacker is inside (a stolen laptop on the VPN, a phished employee, a compromised printer) every door opens.

New model, **zero trust**: there is no trusted inside. Each door has its own check. The three questions asked at every door are:

1. **Who is asking?** A verified identity, with strong authentication.
2. **From what?** A device that is known, managed and healthy.
3. **For what?** A request that this identity is entitled to make on this resource, in this context.

Everyday analogy: a hospital. Being inside the building does not let you into the pharmacy; your badge, your role and the time are checked at the pharmacy door, and every entry is logged.

## 2. Castle versus zero trust

A decision function for each model, applied to five scenarios, shows the difference. In the castle model, "on the network" is the only signal; in the zero-trust model the identity, device and entitlement all have to be right (the `on_network` flag is simply not consulted).

```python
import hashlib
import hmac

def castle_allows(req):
    return req["on_network"]

def zero_trust_allows(req):
    return req["identity_ok"] and req["device_ok"] and req["entitled"]

SCENARIOS = {
    "employee, healthy laptop, office": dict(on_network=True, identity_ok=True, device_ok=True, entitled=True),
    "employee, healthy laptop, home": dict(on_network=False, identity_ok=True, device_ok=True, entitled=True),
    "stolen laptop on VPN": dict(on_network=True, identity_ok=False, device_ok=False, entitled=False),
    "phished user, malware device": dict(on_network=True, identity_ok=True, device_ok=False, entitled=True),
    "staff, no entitlement": dict(on_network=True, identity_ok=True, device_ok=True, entitled=False),
}
for name, req in SCENARIOS.items():
    print(f"{name:<34} castle={castle_allows(req)!s:<5} zero-trust={zero_trust_allows(req)}")
# employee, healthy laptop, office   castle=True  zero-trust=True
# employee, healthy laptop, home     castle=False zero-trust=True
# stolen laptop on VPN               castle=True  zero-trust=False
# phished user, malware device       castle=True  zero-trust=False
# staff, no entitlement              castle=True  zero-trust=False
```

The castle model gets the legitimate employee at home wrong (locked out) and the three attack-like scenarios wrong (let in). Zero trust gets all five right, because the decision uses facts about the request rather than its network position.

## 3. The principles, and where they come from

| Principle | Question it answers | Mechanism |
|-----------|---------------------|-----------|
| Verify explicitly | Who and what is asking, right now? | Strong authentication, device posture, per-request policy |
| Least privilege | What is the minimum this identity needs? | Role design, just-in-time access, access reviews |
| Assume breach | If this falls, how far can the attacker go? | Segmentation, scoped credentials, central logging, rehearsed recovery |
| Short-lived credentials | How long does a stolen secret work? | Tokens and certificates valid for minutes, automatic rotation |
| Decide centrally, enforce everywhere | Where does the policy live? | A policy decision point (PDP) and many enforcement points (PEPs) |
| Monitor continuously | Would we notice misuse? | Audit log, detection rules, alerts, response runbooks |

The [first lesson](01-zero-trust-principles-and-policy.md) builds the PDP, including an **explicit-deny-first** rule order, a **step-up** outcome (ask for more proof) as well as allow and deny, and a hash-chained audit log. The [second lesson](02-segmentation-assume-breach-and-supply-chain.md) measures how segmentation shrinks the blast radius of a compromised service.

## 4. A BeyondCorp-style access proxy, in outline

Google described a well-known zero-trust design under the name **BeyondCorp**, and many vendors and organisations have built similar systems. The details differ from product to product; the common shape is this (a description of the pattern, not of any one product):

1. The user opens an internal application's address. There is no VPN; the address is reachable on the internet but protected.
2. The request reaches an **identity-aware access proxy** (the PEP). It sees no valid session, so it sends the user to the **identity provider** to sign in with strong authentication.
3. The proxy also learns about the **device**: is it in the managed inventory, does it hold a device certificate, is it patched and encrypted? A **device inventory** service provides the answer.
4. The proxy sends the **access request** (user, groups, device state, application, time, location) to the **policy decision point**. The PDP evaluates the rules and returns allow, deny or step-up.
5. If allowed, the proxy forwards the request to the application, adding a signed identity assertion so the application knows who the caller is. The application can still make its own finer-grained checks.
6. The decision, its inputs and the reasons are written to the **audit log**.
7. Sessions are short and **re-evaluated**: a change in device health or risk ends access without waiting for the next login.

The value of the design is that the **same policy** protects every internal application, and that none of them is reachable by being "on the network".

## 5. Service identity with mutual TLS

People are not the only callers. When one internal service calls another, zero trust says the callee must verify the **caller's identity** (not its IP address) and check that this caller is **authorised** for this call. The usual mechanism is **mutual TLS (mTLS)**: both sides present certificates issued by an internal certificate authority (CA), each verifies the other's, and the certificates are short-lived and renewed automatically. A service mesh or an internal platform often does this for you. The TLS and certificate machinery itself is covered in the [cryptography and TLS lab](../../07-networking/tls-security/01-cryptography-and-tls-lab.md).

The sketch below captures the **logic** (verify the issuer, check expiry, then authorise the identity) with an HMAC standing in for the CA's signature. A real CA uses public-key signatures, so this is an illustration of the decisions, not a TLS implementation.

```python
CA_KEY = b"toy-ca-key (stands in for a real CA's private key)"

def issue_cert(identity, expires):
    body = f"{identity}|{expires}"
    return body + "|" + hmac.new(CA_KEY, body.encode(), hashlib.sha256).hexdigest()[:16]

AUTHORISED_CALLERS = {"db": {"api", "worker"}, "vault": {"api"}}

def accept(service, cert, now):
    body, _, sig = cert.rpartition("|")
    if not hmac.compare_digest(sig, hmac.new(CA_KEY, body.encode(), hashlib.sha256).hexdigest()[:16]):
        return "reject: certificate not issued by our CA"
    identity, expires = body.split("|")
    if int(expires) <= now:
        return "reject: certificate expired"
    if identity not in AUTHORISED_CALLERS[service]:
        return f"reject: {identity} is not authorised to call {service}"
    return f"accept: {identity} -> {service}"

print(accept("db", issue_cert("api", 100), now=50))
# accept: api -> db
print(accept("vault", issue_cert("worker", 100), now=50))
# reject: worker is not authorised to call vault
print(accept("db", issue_cert("api", 40), now=50))
# reject: certificate expired
print(accept("db", "api|100|0123456789abcdef", now=50))
# reject: certificate not issued by our CA
print(accept("db", issue_cert("api", 100).replace("api", "vault"), now=50))
# reject: certificate not issued by our CA
```

Three separate checks produced three kinds of refusal: a forged or edited certificate (the last two calls), an expired one, and a valid identity that is not on the callee's allow-list. Authentication (who are you?) and authorisation (may you do this?) are different questions, and zero trust asks both at every hop.

## 6. Defence in depth: the layers

No single control is perfect, so you stack them. A useful list, from the outside in:

| Layer | Examples | What it buys |
|-------|----------|--------------|
| Policy and people | Training, access reviews, on-call, incident process | Humans notice and act |
| Perimeter and edge | Firewalls, DDoS protection, web application firewall | Cheap filtering of obvious attacks |
| Identity | Strong authentication, MFA, short sessions | The right person (or service) is asking |
| Device | Managed, patched, encrypted endpoints, posture checks | A healthy machine is asking |
| Network | Segmentation, allow-lists, private links | Limits lateral movement |
| Application | Input validation, authorisation checks, secure defaults | Bugs are harder to exploit |
| Data | Encryption at rest, field-level protection, backups | Stolen data is useless, loss is recoverable |
| Detection and response | Logging, alerts, canaries, playbooks | Attackers are noticed and removed |

The caveat, shown by simulation in the second lesson, is that layers help only if they fail **independently**: a shared credential or a shared misconfiguration can defeat several at once and sets a floor on your risk.

## 7. A maturity model

Organisations adopt zero trust gradually. This table summarises a common progression (stage names vary between frameworks, so treat it as a guide, not a standard):

| Area | Stage 1: Traditional | Stage 2: Initial | Stage 3: Advanced | Stage 4: Optimal |
|------|----------------------|------------------|-------------------|------------------|
| **Identity** | Passwords, local accounts | Single sign-on, MFA for staff | Phishing-resistant MFA, risk-based step-up | Continuous verification, just-in-time privilege |
| **Devices** | Unmanaged, no inventory | Inventory, basic management | Posture checks gate access | Real-time posture, device-bound credentials |
| **Network** | Flat, VPN-trusted | Perimeter plus some VLANs | Micro-segmentation of key systems | Identity-based segmentation everywhere, mTLS |
| **Applications** | Open on the internal network | Behind a proxy for key apps | Per-request policy for all apps | Per-request policy with fine-grained entitlements |
| **Data** | Unclassified, broadly readable | Classified, encrypted at rest | Access logged and reviewed | Dynamic access control, automatic protection |
| **Detection** | Occasional log review | Central logging | Tuned detection and runbooks | Automated response and regular exercises |

Most organisations sit at different stages in different areas, and that is fine: the goal is to move the weakest area up, starting with the resources where a breach would cost the most.

## 8. Where it appears in real systems

- **Identity-aware proxies** in front of internal tools (dashboards, admin consoles) instead of a VPN.
- **Cloud IAM** policies that evaluate who, what and the conditions (time, source, device) on every API call, with explicit deny that overrides allow.
- **Service meshes** that give every workload a short-lived certificate and enforce which services may call which.
- **Kubernetes network policies** and **security groups** as segmentation, plus per-workload service accounts.
- **Short-lived cloud credentials** issued through single sign-on and expiring in minutes or hours instead of long-lived keys.
- **Dependency pinning and signed artefacts** in build pipelines, treating the supply chain as part of the attack surface (see [secrets, dependencies and hardening](../secrets-and-supply-chain/README.md)).
- **Audit trails** shipped to a separate, append-only store and watched by detection rules.

## 9. Common mistakes

- Treating zero trust as a product to buy rather than an architecture to build.
- Equating "behind the VPN" with "authenticated".
- Verifying at login only, never re-evaluating.
- Evaluating allow rules before explicit denies.
- Policies that can only allow or deny, with no step-up path, so users bypass them.
- Long-lived service credentials and shared admin accounts.
- Segmentation drawn on a diagram but not enforced, or eroded by "temporary" allow-all rules.
- Ignoring management tools, build systems and secret managers, which reach everything.
- Layers that share one weakness, so they fail together.
- Logging without anyone watching, or logs the attacker can edit.
- Trusting the supply chain: unpinned versions, unreviewed updates, look-alike package names.
- Going for everything at once instead of protecting the most valuable resources first.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What does "zero trust" mean in one line? | Never trust a request because of its network location; verify identity, device and entitlement every time |
| What was wrong with castle and moat? | One foothold inside gives access to everything inside |
| What are the three questions at each door? | Who is asking, from what device, for what resource and in what context |
| What are PEP and PDP? | The enforcement point in the request path asks the decision point, which evaluates policy and returns allow, deny or step-up |
| Why evaluate explicit denies first? | A broad grant must never override a specific restriction |
| Why short-lived credentials? | A stolen credential works only until it expires, so the attacker's window is short |
| What does segmentation limit? | Lateral movement: the blast radius of a compromised service |
| What is "assume breach"? | Design for the attacker already being inside: scoped access, central logs, rehearsed containment and recovery |
| When does defence in depth fail? | When layers share a weakness and fail together (a common cause) |
| How does pinning with hashes help? | A changed or look-alike artefact no longer matches the reviewed hash, so it is refused |

## Sources

- [NIST SP 800-207](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207.pdf): policy decision and enforcement points
- [CISA Zero Trust Maturity Model](https://www.cisa.gov/zero-trust-maturity-model): the four stage names
- [BeyondCorp](https://research.google/pubs/beyondcorp-a-new-approach-to-enterprise-security/): Google's design

Back to the [part overview](../README.md).
