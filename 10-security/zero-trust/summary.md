# Zero Trust and Defence in Depth: One-Page Summary

## Key facts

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

## Pitfalls

- Trusting a request because it comes from inside the network.
- Long-lived credentials and broad grants that nobody reviews.
- One convenience network edge that undoes all segmentation.
- Counting layers as independent when they share a common cause of failure.
- Audit logs an attacker can edit without anyone noticing.

## Self-check

- **What is wrong with the castle-and-moat model?** Everything inside the perimeter is trusted, so one foothold (a stolen device, a phished user) gives access to everything.
- **What does "never trust, always verify" mean in practice?** Every request is authenticated and authorised using identity, device health, resource sensitivity and context, regardless of network location, and the answer is logged.
- **What is the difference between a policy enforcement point and a policy decision point?** The PEP sits in the request path and enforces; the PDP evaluates policy and returns the decision and reasons, so the policy lives in one place.
- **Why is `step_up` a better outcome than `deny` for a missing MFA?** MFA is something the user can supply; asking for it keeps the legitimate user productive while still blocking an attacker who cannot, whereas a flat deny just drives workarounds.
- **Why must explicit denies be evaluated before grants?** A broad grant (such as a group) would otherwise override a specific restriction, so a user in two groups could slip through.
- **What does a hash-chained audit log protect against, and what does it not?** It makes silent edits or deletions detectable, because later hashes no longer match. It does not stop an attacker who can rewrite the whole chain, so the log should also be copied to an append-only store they cannot reach.
- **What is micro-segmentation and what does it limit?** Dividing the network and its services into small groups with only the needed connections allowed; it limits lateral movement, so one compromised service reaches few others.
- **What does "blast radius" measure, and how does the graph model it?** How much an attacker can reach from one compromised starting point; in the graph, the set of nodes reachable by following allowed edges.
- **Why do management and monitoring tools deserve special protection?** They are powerful by design and reach many systems, so compromising one gives a large blast radius and often access to credentials.
- **What is "assume breach" and how does it change what you build?** Designing as if an attacker is already inside: limit what any one account or host can reach, log centrally, use short-lived scoped credentials, and rehearse containment and recovery.
- **Why are independent layers essential in defence in depth, and what is a common-cause failure?** If layers fail together, their protection multiplies much less than the formula suggests; a common-cause failure (a shared credential, a shared misconfiguration) bypasses several layers at once and sets a floor on risk.
- **What is the trade-off in tuning a detection threshold?** A low threshold catches attacks sooner but raises false positives (alert fatigue); a high one reduces noise but delays or misses real attacks.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Zero Trust Principles and a Policy Decision Point](01-zero-trust-principles-and-policy.md) · [Segmentation, Assume Breach and Supply-Chain Integrity](02-segmentation-assume-breach-and-supply-chain.md)
