# Backups, Disaster Recovery, Multi-Region And Chaos Testing

**Prerequisites:** [Replication and sharding](../../11-distributed-systems/replication-sharding/README.md), [failures and clocks](../../11-distributed-systems/foundations/01-failures-time-and-clocks.md), [observability and incidents](../../11-distributed-systems/observability/README.md). **You will learn:** what **RPO** and **RTO** mean, how full and incremental backups and **point-in-time recovery** work, why an untested backup is only a hope, the four common **multi-region strategies**, and how to run a **chaos experiment** safely. Everything is simulated.

## 1. In plain words

You keep a copy of your house keys with a neighbour. That copy is only useful if it opens the door, if the neighbour is home when you need it, and if the neighbour's house did not burn down in the same fire. A **disaster** is anything that destroys service or data beyond what ordinary redundancy handles: a lost region, a bad deploy that corrupts records, a deleted database, ransomware, an operator's mistake.

| Term | Question | Measured in |
|------|----------|-------------|
| **RPO** (recovery point objective) | how much recent data may we lose? | time before the failure |
| **RTO** (recovery time objective) | how long may we be down? | time after the failure |

```
      last usable copy          failure                      service back
  ----------|----------------------X-----------------------------|------->
            |<--- data lost ------>|<------- downtime ---------->|
                   (RPO)                        (RTO)
```

They are **targets** agreed with the business. What you actually achieved is measured in a drill.

## 2. Backup types

| Type | Copies | Restore needs | Trade-off |
|------|--------|---------------|-----------|
| **Full** | everything | one set | slow and large to take |
| **Incremental** | changes since the last backup of any kind | full plus every incremental | small to take, long chain |
| **Differential** | changes since the last full | full plus one differential | grows until the next full |

A tiny key-value database makes this concrete. A backup records the changed keys, the deleted keys and a checksum of the whole state.

```python
import hashlib, json

def checksum(state):
    return hashlib.sha256(json.dumps(state, sort_keys=True).encode()).hexdigest()[:12]

def backup(state, previous=None):
    """Full backup if previous is None, else only the differences from that state."""
    if previous is None:
        return {"kind": "full", "set": dict(state), "deleted": [], "sum": checksum(state)}
    changed = {k: v for k, v in state.items() if previous.get(k) != v}
    return {"kind": "diff", "set": changed, "deleted": sorted(set(previous) - set(state)), "sum": checksum(state)}

def restore(chain):
    state = {}
    for piece in chain:
        state.update(piece["set"])
        for key in piece["deleted"]:
            state.pop(key, None)
        if checksum(state) != piece["sum"]:
            raise ValueError(f"checksum mismatch after {piece['kind']} backup")
    return state

db = {"ada": 100, "bob": 50}
states, chain = [dict(db)], [backup(db)]
for changes in ({"cara": 70}, {"ada": 80}, {"bob": None, "dan": 10}):
    previous = dict(db)
    for key, value in changes.items():
        if value is None:
            del db[key]
        else:
            db[key] = value
    states.append(dict(db))
    chain.append(backup(db, previous))

for piece in chain:
    print(piece["kind"], piece["set"], "deleted", piece["deleted"])
# full {'ada': 100, 'bob': 50} deleted []
# diff {'cara': 70} deleted []
# diff {'ada': 80} deleted []
# diff {'dan': 10} deleted ['bob']
print(restore(chain) == db, restore(chain[:2]))
# True {'ada': 100, 'bob': 50, 'cara': 70}
```

The **differential** alternative compares with the full backup every time, so only two pieces are ever needed:

```python
differential = backup(db, states[0])
print(differential["set"], differential["deleted"])
# {'ada': 80, 'cara': 70, 'dan': 10} ['bob']
print(restore([chain[0], differential]) == db)
# True
```

A chain is only as strong as its weakest link. Lose or damage one incremental and everything after it is unusable:

```python
try:
    restore([chain[0], chain[2], chain[3]])                # one incremental is missing
except ValueError as error:
    print("restore failed:", error)
# restore failed: checksum mismatch after diff backup
```

## 3. Point-in-time recovery

Backups taken once a night mean up to a day of loss. **Point-in-time recovery** adds a **change log** (databases call it a write-ahead log or binary log): restore the last base copy, then replay the log up to a chosen moment. This is also how you undo a mistake: replay to just **before** it.

```python
base_time, base = 0, {"ada": 100}
log = [(10, "set", "bob", 50), (20, "set", "ada", 90), (30, "delete", "ada", None), (40, "set", "cara", 5)]

def recover(base, log, until):
    state = dict(base)
    for t, op, key, value in log:
        if t > until:
            break
        if op == "set":
            state[key] = value
        else:
            state.pop(key, None)
    return state

print("latest          ", recover(base, log, 40))
# latest           {'bob': 50, 'cara': 5}
print("before t=30     ", recover(base, log, 29))
# before t=30      {'ada': 90, 'bob': 50}
```

Recovering to 29 brings back `ada` but **also loses** `cara`, written at 40. A real recovery often restores into a separate copy, extracts what was lost and merges it, rather than rewinding everything.

The log must be **shipped off** the machine as it is written. The RPO is then the age of the last shipped entry:

```python
def rpo_minutes(backup_every, log_shipped_every=None):
    return log_shipped_every if log_shipped_every else backup_every

print("nightly only    :", rpo_minutes(24 * 60), "minutes at worst")
# nightly only    : 1440 minutes at worst
print("log every 5 min :", rpo_minutes(24 * 60, 5), "minutes at worst")
# log every 5 min : 5 minutes at worst
```

And RTO is the sum of the restore steps, not just the copy:

```python
def restore_minutes(size_gb, gb_per_minute, log_minutes_to_replay, detect=10, decide=15, verify=20):
    return detect + decide + size_gb / gb_per_minute + log_minutes_to_replay + verify

for size in (100, 2000):
    print(f"{size:>4} GB: {restore_minutes(size, 5, 30):.0f} minutes")
#  100 GB: 95 minutes
# 2000 GB: 475 minutes
```

The figures are assumptions to show the sum. Measure your own.

## 4. Test the restore

A backup job that reports success proves only that something was written. Restores fail because of an empty file, a missing key for the encryption, the wrong database, a changed schema or a broken chain. A **restore test** rebuilds the data somewhere isolated and **checks it**.

```python
def restore_test(chain, checks):
    try:
        state = restore(chain)
    except ValueError as error:
        return f"FAIL: {error}"
    for name, check in checks:
        if not check(state):
            return f"FAIL: {name}"
    return "PASS"

checks = [("not empty", lambda s: len(s) > 0),
          ("has customer ada", lambda s: "ada" in s),
          ("balances are positive", lambda s: all(v > 0 for v in s.values()))]

empty = [backup({})]
print(restore_test(chain, checks))
# PASS
print(restore_test(empty, checks))
# FAIL: not empty
damaged = [chain[0], {**chain[1], "set": {"cara": 7}}]
print(restore_test(damaged, checks))
# FAIL: checksum mismatch after diff backup
```

The empty backup restores **perfectly**, checksum and all. Only a check about the content catches it. Record how long each drill takes: that is your real RTO.

## 5. Protecting the copies

| Threat | Defence |
|--------|---------|
| Disk or machine failure | copies on other hardware |
| Region or provider outage | a copy in another region or provider |
| Accidental or malicious deletion | a separate account with separate credentials; immutable or locked storage |
| Silent corruption | checksums, several generations kept |
| Theft | encryption, with keys stored and recoverable separately |

A common rule of thumb is **3-2-1**: three copies, on two kinds of storage, one elsewhere.

**Replication is not backup.** A replica copies every change, including the mistake:

```python
primary = {"ada": 100, "bob": 50}
replica = dict(primary)
nightly = backup(primary)

primary.pop("bob")                                         # an accidental delete
replica = dict(primary)                                    # replication copies it faithfully
print("replica:", replica)
# replica: {'ada': 100}
print("backup :", restore([nightly]))
# backup : {'ada': 100, 'bob': 50}
```

Replication protects against losing a machine; backups protect against losing **correct data**. You need both.

## 6. Multi-region strategies

A **region** is a geographic location with its own data centres. Strategies differ in how much is already running in the second one.

| Strategy | Second region holds | Typical recovery | Cost |
|----------|--------------------|------------------|------|
| **Backup and restore** | backups only | hours or longer | lowest |
| **Pilot light** | data replicating, servers off or minimal | tens of minutes | low |
| **Warm standby** | a small working copy | minutes | medium |
| **Active-active** | full service taking traffic | near zero | highest, most complex |

The times are rough orders of magnitude, not promises. Code can pick the cheapest strategy that meets the targets:

```python
STRATEGIES = [  # name, assumed RTO minutes, assumed RPO minutes, relative monthly cost
    ("backup and restore", 480, 60, 1), ("pilot light", 45, 5, 2),
    ("warm standby", 10, 1, 5), ("active-active", 1, 0.1, 12)]

def cheapest(rto, rpo):
    fits = [s for s in STRATEGIES if s[1] <= rto and s[2] <= rpo]
    return min(fits, key=lambda s: s[3])[0] if fits else "none"

for rto, rpo in ((24 * 60, 24 * 60), (60, 15), (15, 1), (5, 0)):
    print(f"RTO {rto:>4} RPO {rpo:>4} -> {cheapest(rto, rpo)}")
# RTO 1440 RPO 1440 -> backup and restore
# RTO   60 RPO   15 -> pilot light
# RTO   15 RPO    1 -> warm standby
# RTO    5 RPO    0 -> none
```

The last row finds `none` because the table assumes every strategy, active-active included, replicates asynchronously. An RPO of exactly zero needs **synchronous** replication: every write waits for the other region, adding the round trip to each write, and if that region is unreachable you must choose between refusing writes and giving up the guarantee. This is the trade-off described by [consistency models and CAP](../../11-distributed-systems/foundations/02-consistency-models-cap-and-hybrid-clocks.md).

Active-active also has to resolve **conflicting writes** made in two places at once ([replication lag and conflicts](../../11-distributed-systems/replication-sharding/02-lag-conflicts-and-crdts.md)). And failing over needs a single decision maker, or both regions may act as primary (**split brain**; see [fencing tokens](../../11-distributed-systems/leader-election-and-leases/02-fencing-tokens-and-distributed-locks.md)).

### Availability arithmetic

Parts in **series** (all needed) multiply; **redundant** parts fail only if all fail. The second formula assumes failures are independent, which shared software, configuration and people often break.

```python
def series(*parts):
    total = 1
    for a in parts:
        total *= a
    return total

def redundant(a, copies):
    return 1 - (1 - a) ** copies

print(f"web, app, database in series: {series(0.999, 0.999, 0.999):.4%}")
# web, app, database in series: 99.7003%
print(f"two independent regions of 99.9%: {redundant(0.999, 2):.6%}")
# two independent regions of 99.9%: 99.999900%
print(f"with a 99.95% failover switch : {series(redundant(0.999, 2), 0.9995):.4%}")
# with a 99.95% failover switch : 99.9499%
```

The last line is the lesson: the thing that performs the failover can become the limit.

## 7. Chaos testing

**Chaos testing** injects failure on purpose to check that the system survives the way you believe. It is an experiment, not random breakage:

1. State the **steady state** you will watch (for example success ratio).
2. State a **hypothesis**: it stays above a bound when X fails.
3. Limit the **blast radius** and have an **abort** condition.
4. Run it, watch, stop, then fix what you learned.

Start in a test environment. In production only with monitoring, an owner and agreement.

```python
import random

def call(replicas_up, retries, rng):
    for _ in range(retries + 1):
        if rng.randrange(3) in replicas_up:
            return True
    return False

def experiment(retries, down, requests=2000, abort_below=0.5, seed=1):
    rng = random.Random(seed)
    up = {0, 1, 2} - down
    ok = 0
    for n in range(1, requests + 1):
        ok += call(up, retries, rng)
        if n >= 100 and ok / n < abort_below:
            return f"ABORTED after {n} requests at {ok / n:.0%}"
    return f"success {ok / requests:.1%}"

print("baseline, no retry :", experiment(retries=0, down=set()))
# baseline, no retry : success 100.0%
print("1 down, no retry   :", experiment(retries=0, down={1}))
# 1 down, no retry   : success 67.0%
print("1 down, 2 retries  :", experiment(retries=2, down={1}))
# 1 down, 2 retries  : success 96.4%
print("2 down, 2 retries  :", experiment(retries=2, down={1, 2}))
# 2 down, 2 retries  : success 69.3%
print("3 down             :", experiment(retries=2, down={0, 1, 2}))
# 3 down             : ABORTED after 100 requests at 0%
```

With one of three replicas gone and no retry, about a third of requests fail. Retries hide most of it, at the price of extra load on the survivors, so real systems limit them (see [load balancing and resilience](../../07-networking/load-balancing-cdn/README.md)).

Things worth injecting: a killed instance, added latency (often nastier than a crash), a full disk, a slow dependency, an expired certificate, a lost zone, a failed restore.

## 8. What changes in real systems

- Write a **runbook** for recovery and keep it reachable when your systems are down.
- Recreate infrastructure from code, not from memory.
- Back up configuration, secrets and keys too, or the data cannot be used.
- Failover often changes DNS or traffic routing; cached DNS answers delay it.
- Plan the way **back** (failback); writes made in the second region must return.
- Hold **game days**: rehearse with people, not only scripts.

## 9. Common mistakes

- Never restoring a backup until the emergency.
- Treating replicas as backups.
- Backups in the same account or region as the data.
- An RTO that ignores detection and decision time.
- A standby that has drifted from the primary.
- Failover that depends on a service in the failed region.
- Chaos experiments with no abort condition.

## 10. Two real-world examples

**Example 1: The successful job that saved nothing.** A backup script reported success for weeks while writing almost empty files because it pointed at the wrong database. A nightly restore test that counted rows would have failed on day one.

**Example 2: The deleted table.** An engineer ran a delete against production thinking it was a test database. The replicas deleted the rows too. Point-in-time recovery into a separate instance, followed by copying the rows back, limited the damage.

## 11. Practice

1. In the chain of section 2, what does `restore(chain[:3])` give?
2. Recover the log to time 15.
3. With backups every 6 hours and no log shipping, what is the worst-case RPO in minutes? And with shipping every minute?
4. Add a check that `dan` exists to `checks`, and run it on `chain[:3]`.
5. Which is the cheapest strategy for RTO 30 minutes and RPO 5 minutes?
6. Compute the availability of three redundant copies of a 99 percent service, assuming independence, and say why the assumption matters.

<details>
<summary>Solutions</summary>

1. ```python
   print(restore(chain[:3]))
   # {'ada': 80, 'bob': 50, 'cara': 70}
   ```
2. ```python
   print(recover(base, log, 15))
   # {'ada': 100, 'bob': 50}
   ```
3. ```python
   print(rpo_minutes(6 * 60), rpo_minutes(6 * 60, 1))
   # 360 1
   ```
4. ```python
   extra = checks + [("has dan", lambda s: "dan" in s)]
   print(restore_test(chain[:3], extra))
   # FAIL: has dan
   ```
5. ```python
   print(cheapest(30, 5))
   # warm standby
   ```
6. ```python
   print(f"{redundant(0.99, 3):.4%}")
   # 99.9999%
   ```
   A shared cause, such as the same bad configuration pushed to all three, takes them down together.

</details>

## 12. Check yourself

1. Define RPO and RTO.
2. What does restoring from incrementals need?
3. How does point-in-time recovery work?
4. Why is a successful backup job not enough?
5. Why is replication not a backup?
6. Order the four multi-region strategies by cost.
7. What does an RPO of zero require?
8. What must a chaos experiment define before it starts?

<details>
<summary>Answers</summary>

1. RPO: how much recent data may be lost. RTO: how long the service may be down.
2. The full backup and every incremental after it, in order.
3. Restore a base copy, then replay the change log up to the chosen time.
4. It does not show that the data can be restored or that it is the right data.
5. It copies deletions and corruption as faithfully as good writes.
6. Backup and restore, pilot light, warm standby, active-active.
7. Synchronous replication, with its added latency and availability trade-off.
8. The steady state, hypothesis, blast radius and abort condition.

</details>

[Back to Cloud And DevOps](../README.md)
