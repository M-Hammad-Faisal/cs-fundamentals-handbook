# Threat Modeling and Secure Python: One-Page Summary

## Key facts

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

## Pitfalls

- Modelling threats once and never again when the design changes.
- Using `random` for tokens or password-reset codes.
- Deny-lists ("block these characters") instead of allow-lists.
- Treating internal network traffic as trusted.
- Listing threats without owners or follow-up.
- Drawing a network or deployment diagram and calling it a DFD: you need the **data** and where trust changes.
- Listing only threats you already know how to fix.
- Treating a score of 12 as meaningfully different from 13.

## Self-check

- **What are the four questions of threat modeling?** What are we building; what can go wrong; what will we do about it; did we do a good job.
- **What is a trust boundary, and why do bugs cluster there?** A boundary is where data moves from a less-trusted zone to a more-trusted one. Bugs cluster there because input that was never checked is suddenly treated as trustworthy.
- **Expand STRIDE and name a defence for each letter.** Spoofing (strong authentication), Tampering (HMAC, signatures, TLS), Repudiation (audit logs), Information disclosure (encryption, access control), Denial of service (rate limits), Elevation of privilege (least privilege, per-request checks).
- **Why is unpickling untrusted data equivalent to remote code execution?** Pickle lets an object name a function to call when it is rebuilt, so the attacker's data chooses code that runs in your process.
- **Why does passing arguments as a list prevent shell injection?** No shell parses the string, so characters such as `;` and `|` are plain data inside one argument, not command separators.
- **When must you use `secrets` instead of `random`?** For any value an attacker must not guess: session ids, reset tokens, API keys, one-time codes, salts.
- **What are the four element kinds in a data flow diagram?** External entity, process, data store and data flow.
- **What makes a flow cross a trust boundary?** Its source and destination are in different trust zones.
- **Which STRIDE letters are usually asked about a data flow?** Tampering, Information disclosure and Denial of service.
- **In an attack tree, how do you compute the cost of an OR node and of an AND node?** OR takes the minimum of the children; AND takes their sum (and needs all of the actions).
- **Why re-run the attack tree after adding a mitigation?** The attacker switches to the next cheapest route, which may be one you have not looked at.
- **What does likelihood × impact hide?** A rare catastrophe and a frequent nuisance can get the same number.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Threat Modeling and Secure Python](01-threat-modeling-and-secure-python.md) · [Data Flow Diagrams, Attack Trees and Risk Scoring](02-diagrams-attack-trees-and-risk.md)
