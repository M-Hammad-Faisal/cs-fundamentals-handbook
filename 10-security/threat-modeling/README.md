# Threat Modeling and Secure Python

Thinking like an attacker on paper, and the Python-specific traps that cause breaches. You decide what you are protecting and how it could go wrong **before** choosing defences.

## Detailed lessons

- [Threat modeling and secure Python](01-threat-modeling-and-secure-python.md): the four questions, STRIDE, a ranked threat list, and `pickle`, shell injection, randomness and timing traps
- [Data flow diagrams, attack trees and risk scoring](02-diagrams-attack-trees-and-risk.md): STRIDE per element, cheapest attack paths, ranking, abuse cases and a small modelling tool

The rest of this page is the concept overview and quick reference.

## 1. What a threat model is

Before fitting locks on a house you ask what is worth stealing, who might try, and which doors and windows they could use. A **threat model** is that thinking written down for software: the **assets** (data, money, availability, reputation), the **attackers** (strangers, other users, insiders, a compromised dependency), the **entry points**, and what you will do about each threat.

It is a design activity. A flaw found on a whiteboard costs a conversation; the same flaw found in production costs an incident.

| Word | Meaning | Example |
|------|---------|---------|
| Asset | something worth protecting | users' private notes |
| Threat | something bad that could happen | another user reads a note |
| Vulnerability | the weakness that allows it | no ownership check |
| Mitigation | what reduces the risk | check the owner on every read |
| Risk | how likely, times how bad | likely and serious: fix first |

## 2. The four questions

1. **What are we building?**
2. **What can go wrong?**
3. **What will we do about it?**
4. **Did we do a good job?**

The third question has four honest answers:

| Answer | Meaning | Example |
|--------|---------|---------|
| Mitigate | reduce the likelihood or impact | add rate limiting |
| Eliminate | remove the feature or data | stop storing card numbers |
| Transfer | make it someone else's job | use a payment provider |
| Accept | live with it, on record | a harmless nuisance, reviewed yearly |

"Ignore" is not on the list: an accepted risk has a named owner and a reason.

## 3. Trust boundaries

A **trust boundary** is a line that data crosses from a less trusted place to a more trusted one: internet to server, one user's request to shared storage, a third party's webhook to your queue, an uploaded file to your parser. Think of airport security: everything is checked at the point where the trust level changes, not wherever somebody remembers to.

At every crossing ask: who sent this, can it have been changed, is it allowed, and how much of it can arrive?

```python
ZONE = {"browser": "internet", "api": "app", "worker": "app", "db": "data"}
flows = [("browser", "api"), ("api", "worker"), ("api", "db")]
for src, dst in flows:
    print(src, "->", dst, "boundary" if ZONE[src] != ZONE[dst] else "same zone")
# browser -> api boundary
# api -> worker same zone
# api -> db boundary
```

"Same zone" means fewer checks are usual, not that none are needed; see [zero trust](../zero-trust/README.md) for why the inside is not assumed safe.

### Worked example: one boundary

A browser posts a new note to the API. At that single crossing you can already ask:

| Ask | Possible threat | Decision |
|-----|-----------------|----------|
| Who sent it? | a stolen session cookie | short-lived, `HttpOnly` cookies |
| Was it changed? | interception on the way | TLS |
| Is it allowed? | writing into another user's notebook | check ownership on the server |
| How much can arrive? | a 2 GB body | size limit and timeout |

## 4. STRIDE: six ways to go wrong

| Threat | Question | Property broken | Typical defence |
|--------|----------|-----------------|-----------------|
| Spoofing | Can someone pretend to be another? | authentication | strong authentication |
| Tampering | Can data be changed? | integrity | HMAC, signatures, TLS |
| Repudiation | Can someone deny an action? | accountability | audit logs |
| Information disclosure | Can data leak? | confidentiality | encryption, access control |
| Denial of service | Can it be made unavailable? | availability | limits, timeouts, quotas |
| Elevation of privilege | Can someone gain rights? | authorisation | least privilege, checks per request |

STRIDE is a memory aid to stop you forgetting a category. It does not rank anything and it is not proof that you found everything.

## 5. Ranking what you found

You will find more threats than you can fix at once. A simple score is likelihood (1 to 5) times impact (1 to 5).

```python
threats = [("IDOR on notes", 5, 4), ("log contains passwords", 3, 3), ("login flood", 4, 3)]
for name, likelihood, impact in sorted(threats, key=lambda t: t[1] * t[2], reverse=True):
    print(likelihood * impact, name)
# 20 IDOR on notes
# 12 login flood
# 9 log contains passwords
```

The scores are estimates that order a list. Look separately at anything with catastrophic impact, however unlikely.

## 6. Python traps that turn a threat into a breach

| Trap | Why it is dangerous | Safe choice |
|------|---------------------|-------------|
| `pickle.loads` on untrusted data | the data chooses a function to run | JSON plus validation |
| `eval` or `exec` on user text | runs any code | `ast.literal_eval` or a real parser |
| `shell=True` with user input | input can add commands | pass a list of arguments |
| `random` for tokens | predictable | `secrets` |
| `==` on signatures | timing can leak information | `hmac.compare_digest` |
| deny-list validation | always misses a case | allow-list with `fullmatch` |

```python
import re

safe_name = re.compile(r"[a-z0-9_]{1,20}\.txt")
for name in ["report.txt", "../etc/passwd", "a.txt; ls"]:
    print(name, bool(safe_name.fullmatch(name)))
# report.txt True
# ../etc/passwd False
# a.txt; ls False
```

## 7. When to do it, and where it appears

- At **design time** for a new feature, and again when data flows, third parties or the kind of data change.
- Keep it small: one feature, one diagram, under an hour, with the people who build it.
- Turn each decision into a ticket or a test, or it will not happen.
- Real systems: security design reviews, security sections of design documents, penetration test scoping, and compliance work all start from some form of this.

## 8. Common mistakes

- Starting with tools and scanners before knowing what you protect.
- Trusting anything "internal".
- Modelling only outside attackers and forgetting other users, insiders and dependencies.
- Finding threats but assigning no owner.
- Doing it once and never updating it.
- Validating only in the client.

## 9. Checking that it worked

A model is useful only if it changes the system. Afterwards, check that each mitigation has a test or a review item, that accepted risks have a revisit date, and that incidents or penetration test findings are compared with the model: a finding nobody listed shows where your questions were too narrow.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What are the four questions of threat modeling? | What are we building; what can go wrong; what will we do about it; did we do a good job. |
| What is a trust boundary, and why do bugs cluster there? | A boundary is where data moves from a less-trusted zone to a more-trusted one. Bugs cluster there because input that was never checked is suddenly treated as trustworthy. |
| Expand STRIDE and name a defence for each letter. | Spoofing (strong authentication), Tampering (HMAC, signatures, TLS), Repudiation (audit logs), Information disclosure (encryption, access control), Denial of service (rate limits), Elevation of privilege (least privilege, per-request checks). |
| Why is unpickling untrusted data equivalent to remote code execution? | Pickle lets an object name a function to call when it is rebuilt, so the attacker's data chooses code that runs in your process. |
| Why does passing arguments as a list prevent shell injection? | No shell parses the string, so characters such as `;` and `&&` are plain data inside one argument, not command separators. |
| What are the four ways to treat a risk? | Mitigate, eliminate, transfer or accept (with an owner and a reason). |
| What does an attack tree show? | The attacker's goal broken into OR (any one) and AND (all needed) steps, so you can find the cheapest route and block it. |
| How is a threat usually scored? | Likelihood times impact, used to order the list; review catastrophic items separately. |
| What is an abuse case? | What an attacker wants to do with a feature; it becomes a requirement and a test that expects refusal. |

## Sources

- [Microsoft: STRIDE](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats): the six categories
- [OWASP: threat modeling process](https://community.owasp.org/Threat_Modeling_Process): likelihood, impact and DREAD
- [CVSS v4.0](https://www.first.org/cvss/v4.0/specification-document): severity is not risk
- [OWASP Threat Dragon](https://owasp.org/www-project-threat-dragon/)
- [pytm](https://github.com/OWASP/pytm)
- [Python: hmac](https://docs.python.org/3/library/hmac.html): compare_digest

Back to the [part overview](../README.md).
