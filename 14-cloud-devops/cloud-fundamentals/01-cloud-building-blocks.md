# Cloud Building Blocks: Service Models, Zones, Compute, Storage And Databases

**Prerequisites:** [processes and threads](../../06-operating-systems/processes-threads/README.md), [containers](../../06-operating-systems/containers/README.md) and [the networking part](../../07-networking/README.md). **You will learn:** what you actually rent from a cloud provider, how regions and availability zones limit failures, how to choose between compute, storage and database options, and where your responsibility begins.

## 1. In plain words

A **cloud provider** owns very large numbers of computers and rents slices of them to you over an API. You ask for "a machine", "a place to keep files" or "a database", and it appears in minutes. You stop paying when you delete it, which is not the same as when you stop using it.

Analogy: housing. You can buy land and build (your own servers), rent an empty flat and furnish it (virtual machines), rent a serviced flat where cleaning is done (a managed platform), or book a hotel room (finished software). Each step gives up some control and removes some work.

Three words come up everywhere:

- **Resource:** one thing you created (a machine, a disk, a queue), with an identifier.
- **Control plane:** the API that creates, changes and deletes resources.
- **Data plane:** the running resources doing the actual work (serving requests, storing bytes).

The split matters: if the control plane has trouble, you may be unable to create new machines while the existing ones keep serving. A design that needs to create resources in order to survive a failure depends on the control plane at the worst moment.

## 2. Service models

| Model | You rent | You still manage | Typical use |
|-------|----------|------------------|-------------|
| **IaaS** (infrastructure) | virtual machines, disks, networks | operating system, runtime, app, data | full control, legacy software |
| **CaaS** (containers) | a place to run container images | the image, app, data | portable services |
| **PaaS** (platform) | a runtime that takes your code | app and data | web apps without server care |
| **FaaS** (functions) | code run per event | function code and data | spiky, event-driven work |
| **SaaS** (software) | a finished application | your data, users and settings | email, ticketing, documents |

The borders are blurry and vendors name things differently. The useful question is always: *which layers are mine to patch, configure and fix at 3 a.m.?*

```python
LAYERS = ["facility", "hardware", "hypervisor", "operating system", "runtime", "application", "access settings", "data"]
FIRST_CUSTOMER_LAYER = {"on-premises": "facility", "IaaS": "operating system", "PaaS": "application", "SaaS": "access settings"}

def who(model, layer):
    return "you" if LAYERS.index(layer) >= LAYERS.index(FIRST_CUSTOMER_LAYER[model]) else "provider"

print(f"{'layer':<18}" + "".join(f"{m:<13}" for m in FIRST_CUSTOMER_LAYER))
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
```

Read the bottom two rows: **access settings and data are yours in every model**.

## 3. The shared responsibility model

The provider is responsible for security **of** the cloud (buildings, hardware, virtualisation). You are responsible for security **in** the cloud (what you configure and put there). Typical customer-side failures are a storage bucket left readable by anyone, a database open to the internet, a leaked access key.

```python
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
```

The provider cannot know whether `reports` is meant to be public. That decision is yours.

## 4. Regions and availability zones

- A **region** is a geographic area with its own set of services.
- An **availability zone** (AZ) is one or more data centres inside a region with separate power, cooling and networking, joined to the other zones by fast links.
- A region usually has several zones.

A single zone can fail. A whole region failing is rarer but possible. Spreading copies across zones protects against the first; a second region protects against the second, at the price of higher latency between copies and more work.

Three reasons to pick a region: distance to users (latency), legal rules about where data may live, and which services exist there.

### A worked availability calculation

Suppose, for illustration only, each copy of a service is up 99% of the time and copies fail **independently**. The service is down only if every copy is down.

```python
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
```

Independence is the big assumption. Two copies in the same zone share power and network, so they fail together more often than the formula says. Also, parts that are needed **in series** multiply downwards:

```python
chain = {"load balancer": 0.9999, "web": 0.999, "database": 0.995}
total = 1.0
for part, a in chain.items():
    total *= a
print(round(total, 6), round(minutes_down_per_month(total)))
# 0.993906 263
```

The chain is worse than its weakest part.

### Spreading instances across zones

```python
from collections import Counter

def place(count, zones):
    return Counter(zones[i % len(zones)] for i in range(count))

def survivors(placement, lost_zone):
    return sum(n for z, n in placement.items() if z != lost_zone)

placement = place(7, ["a", "b", "c"])
print(dict(placement))
# {'a': 3, 'b': 2, 'c': 2}
print(min(survivors(placement, z) for z in placement))
# 4
```

With 7 instances in 3 zones, the worst single-zone loss leaves 4. If you need 6 to carry peak load after losing a zone, you must run 9 (3 per zone):

```python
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
```

More zones means less spare capacity to pay for: two zones need double, four need a third extra.

## 5. Compute primitives

| Primitive | Unit you manage | Start-up (rough guide) | Good for | Watch out for |
|-----------|-----------------|-------------------|----------|---------------|
| Virtual machine | whole OS | seconds to minutes | anything long-running | patching, idle cost |
| Container service | image | usually seconds | services, batch jobs | you still size CPU and memory |
| Function | one handler | often under a few seconds | events, spiky traffic | time limits, cold starts |
| Bare metal | physical server | minutes or longer | licensing, special hardware | least elastic |

VMs come in **instance types** (a mix of CPU, memory, disk and network). Providers often offer cheaper **interruptible** (spot) capacity that can be taken back at short notice: fine for jobs that can restart, poor for your only database.

Design rule: keep compute **stateless** where you can. If a machine holds no unique data, you can replace it instead of repairing it.

## 6. Storage primitives

| Kind | Looks like | Access | Good for | Not good for |
|------|------------|--------|----------|--------------|
| **Block** | a raw disk | attached to one machine (usually) | OS disks, databases | sharing between many machines |
| **File** | a shared folder | many machines mount it | applications expecting files | very high scale |
| **Object** | key to blob over HTTP | anything with permission | images, logs, backups, static sites | editing a few bytes in place |

Object storage has no real folders: a key such as `logs/2026/a.txt` is just a string, and "folders" are key prefixes.

```python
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
print(store.list("logs/"))
# ['logs/a.txt']
print(store.get("logs/a.txt"), store.get("logs/a.txt", 0))
# b'one, edited' b'one'
print(store.get("logs/b.txt", 0))
# b'two'
```

With versioning, a delete only adds a marker, so the old bytes can be recovered (and still occupy paid space).

**Durability** (will the data survive?) and **availability** (can I reach it now?) are different promises. Durability through replication also does not protect you from your own bad delete; backups and versioning do.

## 7. Database primitives

| Kind | Shape | Choose when | Read more |
|------|-------|-------------|-----------|
| Managed relational | tables, SQL, transactions | the default for business data | [databases](../../05-databases/README.md) |
| Key-value | key to value | very high volume of simple lookups | [NoSQL](../../05-databases/nosql/README.md) |
| Document | JSON-like records | flexible, nested records | [NoSQL](../../05-databases/nosql/README.md) |
| Cache | in-memory key-value | speed up repeated reads | [system design](../../09-interview-playbook/system-design-basics/README.md) |
| Warehouse | columns, large scans | analytics | [storage layouts](../../05-databases/storage-layouts-and-olap/README.md) |

"Managed" means the provider handles installation, patching and backup machinery. You still own the schema, queries, indexes, access rules and **testing that a restore works**.

Two common kinds of copy:

- A **standby** in another zone takes over if the primary fails. It is about availability.
- A **read replica** serves reads. It is about load, and it may lag behind.

```python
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
print(primary.get("order:2"), replica.get("order:2"), len(pending))
# new None 1
replicate(1)
print(replica.get("order:2"), len(pending))
# new 0
```

A user who writes and then reads from a lagging replica may not see their own write.

## 8. What changes in real systems

- Accounts or projects are used as walls: separate ones for production and testing limit the damage of a mistake.
- Resources carry **tags** (owner, environment) so cost and ownership can be traced.
- Providers set **quotas**; a scale-out can fail because you hit one.
- Resources are declared in files and reviewed, rather than clicked into existence.
- Zone names, service names and guarantees differ between providers, so read the service's own availability promise.

## 9. Common mistakes

- Assuming "it is in the cloud" means it is backed up and highly available.
- Running everything in one zone, or two copies on the same machine.
- Treating replication as backup.
- Forgetting that a stopped machine may still leave disks and addresses that cost money.
- Storing files on a VM's temporary disk and losing them when it is replaced.
- Choosing a region without checking data residency rules.

## 10. Two real-world examples

**Example 1: A photo-sharing site.** Web servers run in containers across three zones, uploads go to object storage, and account data sits in a managed relational database with a standby. A web server dying loses nothing, because it held nothing.

**Example 2: A nightly report job.** It runs on interruptible machines and writes a checkpoint to object storage after each chunk. When a machine is reclaimed, a new one continues from the last checkpoint.

## 11. Practice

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
   ```python
   print(round(availability(0.95, 2), 4))
   # 0.9975
   ```
3. Multiply:
   ```python
   print(round(0.999 * 0.999, 6))
   # 0.998001
   ```
4. Block, object, file.
5. Three surviving zones must hold 8:
   ```python
   print(needed(8, ["a", "b", "c", "d"]))
   # 11
   ```
6. The read went to a lagging replica. Read the user's own recent data from the primary for a short time after a write.

</details>

## 12. Check yourself

1. What is the difference between the control plane and the data plane?
2. Which two layers are yours in every service model?
3. What separates a region from an availability zone?
4. Why can two copies be less reliable than the formula predicts?
5. Why is object storage a poor choice for a database's data files?
6. How do durability and availability differ?
7. What is the difference between a standby and a read replica?
8. Why prefer stateless compute?

<details>
<summary>Answers</summary>

1. The control plane creates and changes resources; the data plane is the resources doing their work.
2. Data and access settings.
3. A region is a geographic area; zones are isolated data centre groups inside it.
4. Their failures can be correlated (shared power, network, software bug or bad configuration).
5. It works on whole objects over HTTP, not small in-place block writes.
6. Durability: the data is not lost. Availability: it can be reached now.
7. A standby is for failover; a read replica is for read load and may lag.
8. Any instance can be replaced or added without moving data.

</details>

[Back to Cloud And DevOps](../README.md)
