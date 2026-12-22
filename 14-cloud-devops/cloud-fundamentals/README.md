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

## Sources

- [NIST SP 800-145, The NIST Definition of Cloud Computing](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-145.pdf): IaaS, PaaS and SaaS (FaaS and CaaS are industry terms outside that definition)
- [AWS shared responsibility model](https://aws.amazon.com/compliance/shared-responsibility-model/): security of the cloud versus in the cloud
- [AWS: Availability Zones](https://docs.aws.amazon.com/whitepapers/latest/aws-fault-isolation-boundaries/availability-zones.html): zones as data centre groups with independent power and networking
- [AWS: Regions and Availability Zones](https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-availability-zones.html): several zones per region
- [AWS: control planes and data planes](https://docs.aws.amazon.com/whitepapers/latest/aws-fault-isolation-boundaries/control-planes-and-data-planes.html): the two planes
- [AWS: Spot interruption notices](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-instance-termination-notices.html): interruptible capacity reclaimed at short notice
- [Amazon S3: organising objects with prefixes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-folders.html): flat key space and prefixes
- [Amazon S3: delete markers](https://docs.aws.amazon.com/AmazonS3/latest/userguide/DeleteMarker.html): versioning makes deletions reversible
- [AWS IAM: policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html): explicit deny, allow, default deny
- [Azure: deny assignments](https://learn.microsoft.com/en-us/azure/role-based-access-control/deny-assignments): deny overrides grants in Azure
- [Google Cloud: deny policies](https://docs.cloud.google.com/iam/docs/deny-overview): deny is checked before allow in Google Cloud
- [AWS IAM: permissions boundaries](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html): boundaries limit but do not grant
- [AWS IAM: cross-account resource access](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies-cross-account-resource-access.html): access between accounts
- [AWS IAM: condition operators](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_condition_operators.html): missing condition keys
- [AWS IAM: roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html): assumed roles, temporary credentials, trust policy
- [AWS IAM: security best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html): least privilege, temporary credentials, MFA
- [AWS IAM: root user](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_root-user.html): keeping the root user out of everyday work
- [AWS IAM: policy simulator](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_testing-policies.html): testing policies
- [AWS CloudTrail: data events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html): data events are not logged by default
- [Python: fnmatch](https://docs.python.org/3/library/fnmatch.html): the wildcard behaviour used by the toy evaluator

Back to the [part overview](../README.md).
