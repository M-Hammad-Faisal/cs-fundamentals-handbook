# Cloud Fundamentals: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is IaaS, PaaS, SaaS? | Rent infrastructure, a platform for your code, or a finished application. |
| What is always your responsibility? | Your data, identities and access settings. |
| Region versus zone? | A geographic area versus an isolated data centre group inside it. |
| How do you survive a zone failure? | Run copies in several zones with spare capacity and replicated data. |
| Block, file or object storage? | A disk, a shared folder, or blobs addressed by key over HTTP. |
| Standby versus read replica? | Failover versus extra read capacity that may lag. |
| Policy evaluation rule? | Explicit deny, then explicit allow, otherwise deny. |
| Role versus user? | A role is assumed temporarily, usually by programs; a user is a person's identity. |
| What is least privilege? | Grant only what the task needs and review it. |
| Is replication a backup? | No: it copies deletions and corruption too. |

## Pitfalls

- Assuming "it is in the cloud" means it is backed up and highly available.
- Running everything in one zone, or two copies on the same machine.
- Treating replication as backup.
- Putting long-lived keys in source code. See [secrets and supply chain](../../10-security/secrets-and-supply-chain/README.md).
- `"actions": ["*"]` "just for now".
- Giving permissions to individuals one at a time instead of to roles or groups.

## Self-check

- **What is the difference between the control plane and the data plane?** The control plane creates and changes resources; the data plane is the resources doing their work.
- **Which two layers are yours in every service model?** Data and access settings.
- **What separates a region from an availability zone?** A region is a geographic area; zones are isolated data centre groups inside it.
- **Why can two copies be less reliable than the formula predicts?** Their failures can be correlated (shared power, network, software bug or bad configuration).
- **Why is object storage a poor choice for a database's data files?** It works on whole objects over HTTP, not small in-place block writes.
- **How do durability and availability differ?** Durability: the data is not lost. Availability: it can be reached now.
- **Which four facts does an authorisation decision use?** Principal, action, resource and context.
- **State the three-step evaluation rule.** Any matching deny means deny; else any matching allow means allow; else deny.
- **Why prefer roles to long-lived keys?** Their tokens expire on their own and are not stored in files.
- **What two policies does a role have?** A trust policy (who may assume it) and a permission policy (what it may do).
- **What does a permission boundary grant on its own?** Nothing.
- **Why can a conditional deny fail to protect you?** The condition may not match when the key is missing, leaving an allow in effect.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Cloud Building Blocks](01-cloud-building-blocks.md) · [Identity And Access](02-identity-and-access-policies.md)
