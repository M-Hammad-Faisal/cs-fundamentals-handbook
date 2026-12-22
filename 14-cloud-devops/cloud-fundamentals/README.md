# Cloud Fundamentals

The cloud is other people's computers, rented through an API. This page covers what you can rent, how failures are contained, and who is allowed to do what.

## Detailed lessons

- [Cloud building blocks](01-cloud-building-blocks.md): service models, shared responsibility, regions and zones, compute, storage and databases
- [Identity and access policies](02-identity-and-access-policies.md): principals, roles, policy evaluation, conditions, temporary credentials and least privilege

The rest of this page is the concept overview and quick reference.

## 1. The idea

You send a request to a **control plane** ("create a machine with 2 CPUs"), and a resource appears. You pay for what exists and what you use, and you delete it when done. Analogy: renting a flat instead of building a house. You move in quickly, but the landlord's rules apply, and locking your own door is still your job.

What makes it different from owning servers:

- **On demand:** minutes rather than a purchase order.
- **Elastic:** grow for a busy day and shrink afterwards.
- **Metered:** an idle forgotten resource still costs money.
- **Programmable:** everything is an API call, so it can be scripted and reviewed.

## 2. Service models

| Model | You bring | Provider runs | Example shape |
|-------|-----------|---------------|---------------|
| IaaS | OS upwards | hardware and virtualisation | virtual machine |
| PaaS | code and data | OS and runtime | "push code, get a URL" |
| FaaS | one function | everything around it | code that runs per event |
| SaaS | data and users | the whole application | hosted email |

Higher levels mean less to manage and less to control.

## 3. Shared responsibility

The provider secures the buildings, hardware and virtualisation. You secure your configuration, identities and data. A public bucket or a leaked key is your problem even though it lives on their disks.

## 4. Regions and zones

A **region** is a geographic area. An **availability zone** is an isolated group of data centres inside it. Put copies in different zones to survive one failing; use a second region for larger disasters, data rules or distant users.

```python
def availability(single, copies):
    return 1 - (1 - single) ** copies

for copies in (1, 2, 3):
    print(copies, f"{availability(0.99, copies):.6f}")
# 1 0.990000
# 2 0.999900
# 3 0.999999
```

The figure assumes copies fail independently. Shared power, one bad configuration or one bug breaks that assumption.

## 5. Compute, storage, databases

| You need | Reach for |
|----------|-----------|
| Full control of an OS | virtual machine |
| A long-running service from an image | container service |
| Short work triggered by events | function |
| A disk for one machine | block storage |
| A shared folder | file storage |
| Files at large scale, backups, static assets | object storage |
| Business records with transactions | managed relational database |
| Very fast simple lookups | key-value store or cache |

Keep machines **stateless** and put state in storage and databases. Then a broken machine is replaced, not repaired.

## 6. Identity and access

Every API call is checked: **principal**, **action**, **resource**, **context**. The usual rule is: an explicit deny wins, otherwise an allow is needed, otherwise the answer is no.

```python
def decide(effects):
    if "deny" in effects:
        return "deny"
    return "allow" if "allow" in effects else "deny"

print(decide([]), decide(["allow"]), decide(["allow", "deny"]))
# deny allow deny
```

Good habits: give programs **roles** with short-lived credentials, grant the least needed, require a second factor for people, and keep the root account unused.

## 7. Availability, durability and recovery

Three words that are often mixed up:

| Word | Question it answers | Protected by |
|------|---------------------|--------------|
| **Availability** | Can I use it now? | redundancy, failover |
| **Durability** | Will the data still exist? | several stored copies |
| **Recoverability** | Can I get an earlier state back? | backups, versioning, restore drills |

Parts needed one after another multiply their availabilities, so a long chain is weaker than any single link:

```python
total = 1.0
for part in (0.999, 0.999, 0.999):
    total *= part
print(f"{total:.6f}")
# 0.997003
```

## 8. Choosing: a worked example

Suppose a small team wants a site where people upload receipts and get a monthly summary.

| Need | Choice | Why |
|------|--------|-----|
| Web pages and an API | container service or PaaS, in two or more zones | no OS to patch, survives a zone loss |
| Uploaded receipts | object storage, private, versioned | large files, cheap to keep, mistakes reversible |
| Users and totals | managed relational database with a standby | transactions matter |
| Resize and read each upload | function triggered by the upload | work arrives in bursts |
| Permissions | one role per component | a flaw in the function cannot drop the database |

A different team (heavy, steady computation) would choose differently. Start from the workload: how long it runs, how much state it keeps, how traffic arrives and who must operate it.

```python
def compute_choice(long_running, needs_os_control, event_driven):
    if needs_os_control:
        return "virtual machine"
    if event_driven and not long_running:
        return "function"
    return "container service"

print(compute_choice(long_running=False, needs_os_control=False, event_driven=True))
# function
print(compute_choice(long_running=True, needs_os_control=False, event_driven=False))
# container service
print(compute_choice(long_running=True, needs_os_control=True, event_driven=False))
# virtual machine
```

This three-question rule is a teaching aid, not a complete method.

## 9. Common mistakes

- Believing managed means backed up and tested.
- One zone, one copy, no restore drill.
- Long-lived keys in code.
- Wildcard permissions that never get narrowed.
- Leaving test resources running.
- Confusing replication (copies mistakes too) with backup (lets you go back).

## 10. Where you meet this

A web shop: containers in several zones behind a load balancer, images in object storage, orders in a managed relational database, and a role per service. Networking between these is covered in [the networking part](../../07-networking/README.md); securing each request in [zero trust](../../10-security/zero-trust/README.md).

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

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

Back to the [part overview](../README.md).
