# Autoscaling And Disaster Recovery: Exercises

These problems go with the [Autoscaling And Disaster Recovery lesson](README.md). Try each one before opening its solution.

## Problems

### Autoscaling Policies, Oscillation And Capacity

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import math

def needed(load, per_instance, target=0.6, spare=0):
    return math.ceil(load / (per_instance * target) - 1e-9) + spare

for load in (100, 450, 900):
    print(load, "req/s ->", needed(load, per_instance=100), "instances,", needed(load, 100, spare=1), "with one spare")
# 100 req/s -> 2 instances, 3 with one spare
# 450 req/s -> 8 instances, 9 with one spare
# 900 req/s -> 15 instances, 16 with one spare

def per_zone(load, per_instance, zones, target=0.6):
    survivors = zones - 1
    return math.ceil(needed(load, per_instance, target) / survivors)

for zones in (2, 3, 4):
    n = per_zone(900, 100, zones)
    print(f"{zones} zones: {n} per zone, {n * zones} in total")
# 2 zones: 15 per zone, 30 in total
# 3 zones: 8 per zone, 24 in total
# 4 zones: 5 per zone, 20 in total

for utilisation in (0.5, 0.8, 0.9, 0.95, 0.99):
    print(f"{utilisation:.0%} busy: {10 / (1 - utilisation):6.0f} ms for a 10 ms job")
# 50% busy:     20 ms for a 10 ms job
# 80% busy:     50 ms for a 10 ms job
# 90% busy:    100 ms for a 10 ms job
# 95% busy:    200 ms for a 10 ms job
# 99% busy:   1000 ms for a 10 ms job

def target_tracking(current, utilisation, target=0.6):
    return max(1, math.ceil(current * utilisation / target - 1e-9))

def step_policy(current, utilisation):
    if utilisation > 0.9:
        return current + 4
    if utilisation > 0.7:
        return current + 1
    if utilisation < 0.4:
        return max(1, current - 1)
    return current

for u in (0.3, 0.6, 0.75, 0.95):
    print(f"at {u:.0%} with 5 running: tracking {target_tracking(5, u)}, step {step_policy(5, u)}")
# at 30% with 5 running: tracking 3, step 4
# at 60% with 5 running: tracking 5, step 5
# at 75% with 5 running: tracking 7, step 6
# at 95% with 5 running: tracking 8, step 9

def simulate(loads, decide, start=3, per_instance=100, delay=0, minimum=1, maximum=50):
    ready, pending, rows = start, [], []                   # pending: [(minute it becomes ready, count)]
    for minute, load in enumerate(loads):
        ready += sum(n for t, n in pending if t <= minute)
        pending = [(t, n) for t, n in pending if t > minute]
        starting = sum(n for _, n in pending)
        utilisation = load / (ready * per_instance)
        dropped = max(0, load - ready * per_instance)
        desired = min(maximum, max(minimum, decide(minute, ready, starting, utilisation)))
        have = ready + starting
        if desired > have:
            if delay == 0:
                ready += desired - have
            else:
                pending.append((minute + delay, desired - have))
        elif desired < have:
            excess = have - desired                        # cancel orders first, then remove (immediate)
            while pending and excess >= pending[-1][1]:
                excess -= pending.pop()[1]
            if pending and excess:
                pending[-1] = (pending[-1][0], pending[-1][1] - excess)
                excess = 0
            ready = max(minimum, ready - excess)
        rows.append({"minute": minute, "load": load, "ready": ready, "starting": sum(n for _, n in pending),
                     "util": utilisation, "dropped": dropped})
    return rows

def summary(rows):
    changes = sum(a["ready"] != b["ready"] for a, b in zip(rows, rows[1:]))
    return {"dropped": sum(r["dropped"] for r in rows),
            "instance_minutes": sum(r["ready"] + r["starting"] for r in rows),
            "changes": changes, "peak": max(r["ready"] for r in rows)}

ramp = [180] * 3 + [300, 450, 600, 750, 900] + [900] * 8 + [180] * 6

naive = lambda minute, ready, starting, u: target_tracking(ready, u)
for delay in (0, 3):
    print(f"delay {delay}:", summary(simulate(ramp, naive, delay=delay)))
# delay 0: {'dropped': 0, 'instance_minutes': 198, 'changes': 6, 'peak': 15}
# delay 3: {'dropped': 800, 'instance_minutes': 198, 'changes': 6, 'peak': 15}

for r in simulate(ramp, naive, delay=3)[2:11]:
    print(f"minute {r['minute']:>2} load {r['load']:>3} ready {r['ready']:>2} starting {r['starting']:>2} seen {r['util']:.0%}")
# minute  2 load 180 ready  3 starting  0 seen 60%
# minute  3 load 300 ready  3 starting  2 seen 100%
# minute  4 load 450 ready  3 starting  5 seen 150%
# minute  5 load 600 ready  3 starting  7 seen 200%
# minute  6 load 750 ready  5 starting  8 seen 150%
# minute  7 load 900 ready  8 starting  7 seen 112%
# minute  8 load 900 ready 10 starting  5 seen 90%
# minute  9 load 900 ready 13 starting  2 seen 69%
# minute 10 load 900 ready 15 starting  0 seen 60%

blind = lambda minute, ready, starting, u: (ready + starting + 4) if u > 0.9 else ready + starting
patient = lambda minute, ready, starting, u: (ready + starting if starting else ready + 4) if u > 0.9 else ready + starting
for name, policy in [("blind", blind), ("patient", patient), ("tracking", naive)]:
    print(f"{name:<8}", summary(simulate(ramp, policy, delay=3)))
# blind    {'dropped': 500, 'instance_minutes': 346, 'changes': 4, 'peak': 19}
# patient  {'dropped': 900, 'instance_minutes': 206, 'changes': 2, 'peak': 11}
# tracking {'dropped': 800, 'instance_minutes': 198, 'changes': 6, 'peak': 15}

noisy = [500, 640, 470, 660, 480, 650, 460, 630, 490, 660, 470, 640] * 2

jumpy = summary(simulate(noisy, naive, start=10))
# {'dropped': 0, 'instance_minutes': 232, 'changes': 23, 'peak': 11}

def with_tolerance(band):
    def decide(minute, ready, starting, u):
        if abs(u / 0.6 - 1) <= band:
            return ready + starting
        return target_tracking(ready, u)
    return decide

def with_cooldown(wait):
    last = {"minute": -10**9}
    def decide(minute, ready, starting, u):
        desired = target_tracking(ready, u)
        if desired != ready + starting and minute - last["minute"] >= wait:
            last["minute"] = minute
            return desired
        return ready + starting
    return decide

def with_stabilisation(window):
    history = []
    def decide(minute, ready, starting, u):
        history.append(target_tracking(ready, u))
        recent = history[-window:]
        desired = recent[-1]
        if desired < ready + starting:                     # scaling down: be cautious
            desired = min(ready + starting, max(recent))
        return desired
    return decide

for name, policy in [("naive", naive), ("tolerance 20%", with_tolerance(0.2)),
                     ("cooldown 4", with_cooldown(4)), ("stabilise 5", with_stabilisation(5))]:
    s = summary(simulate(noisy, policy, start=10))
    print(f"{name:<14} changes {s['changes']:>2}  dropped {s['dropped']:>3}  instance-minutes {s['instance_minutes']}")
# naive          changes 23  dropped   0  instance-minutes 232
# tolerance 20%  changes 20  dropped   0  instance-minutes 231
# cooldown 4     changes  5  dropped   0  instance-minutes 219
# stabilise 5    changes  1  dropped   0  instance-minutes 262

for window in (1, 5, 15):
    s = summary(simulate(ramp, with_stabilisation(window), delay=3))
    print(f"window {window:>2}: instance-minutes {s['instance_minutes']}, dropped {s['dropped']}")
# window  1: instance-minutes 198, dropped 800
# window  5: instance-minutes 246, dropped 800
# window 15: instance-minutes 270, dropped 800

def bounces(current, load, per_instance=100, low=0.55, high=0.7):
    u = load / (current * per_instance)
    after = load / ((current - 1) * per_instance)
    return u < low and after > high

# True False
# True

def workers_for(backlog, arrivals_per_min, per_worker_per_min, drain_minutes):
    rate = arrivals_per_min + backlog / drain_minutes
    return math.ceil(rate / per_worker_per_min)

# 12
# 24
```

</details>

1. How many instances are needed for 1,250 req/s at 80 per instance and a 50 percent target?
2. With `target_tracking`, what is the result for 8 instances at 90 percent with target 60 percent?
3. Run `ramp` with `delay=3` and `start=8`. How does dropping change?
4. Combine tolerance 0.2 and stabilisation 5 in one policy and test it on `noisy` with `start=10`.
5. For 4 zones and 1,200 req/s at 100 per instance and target 0.6, how many per zone are needed to survive one zone lost?
6. Give a metric that would be wrong for a worker service that mostly waits on a remote API, and a better one.

<details>
<summary>Solutions</summary>

1. ```python no-run
   print(needed(1250, 80, target=0.5))
   # 32
   ```
2. ```python no-run
   print(target_tracking(8, 0.9))
   # 12
   ```
3. ```python no-run
   print(summary(simulate(ramp, naive, start=8, delay=3)))
   # {'dropped': 800, 'instance_minutes': 198, 'changes': 6, 'peak': 15}
   ```
   Nothing changes: the load starts low, so the policy removes the extra instances at once, long before the ramp. Only a higher **minimum** (try `minimum=8`) keeps them.
4. ```python no-run
   def combined():
       tolerance, stable = with_tolerance(0.2), with_stabilisation(5)
       def decide(minute, ready, starting, u):
           smoothed = stable(minute, ready, starting, u)
           return tolerance(minute, ready, starting, u) if smoothed > ready + starting else smoothed
       return decide
   print(summary(simulate(noisy, combined(), start=10)))
   # {'dropped': 0, 'instance_minutes': 258, 'changes': 1, 'peak': 11}
   ```
5. ```python no-run
   print(per_zone(1200, 100, 4))
   # 7
   ```
6. CPU would stay low while the queue grew. Use backlog or the age of the oldest message.

</details>

### Backups, Disaster Recovery, Multi-Region And Chaos Testing

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import hashlib, json
import random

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
# True {'ada': 100, 'bob': 50, 'cara': 70}

differential = backup(db, states[0])
# {'ada': 80, 'cara': 70, 'dan': 10} ['bob']
# True

try:
    restore([chain[0], chain[2], chain[3]])                # one incremental is missing
except ValueError as error:
    print("restore failed:", error)
# restore failed: checksum mismatch after diff backup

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

# latest           {'bob': 50, 'cara': 5}
# before t=30      {'ada': 90, 'bob': 50}

def rpo_minutes(backup_every, log_shipped_every=None):
    return log_shipped_every if log_shipped_every else backup_every

# nightly only    : 1440 minutes at worst
# log every 5 min : 5 minutes at worst

def restore_minutes(size_gb, gb_per_minute, log_minutes_to_replay, detect=10, decide=15, verify=20):
    return detect + decide + size_gb / gb_per_minute + log_minutes_to_replay + verify

for size in (100, 2000):
    print(f"{size:>4} GB: {restore_minutes(size, 5, 30):.0f} minutes")
#  100 GB: 95 minutes
# 2000 GB: 475 minutes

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
# PASS
# FAIL: not empty
damaged = [chain[0], {**chain[1], "set": {"cara": 7}}]
# FAIL: checksum mismatch after diff backup

primary = {"ada": 100, "bob": 50}
replica = dict(primary)
nightly = backup(primary)

primary.pop("bob")                                         # an accidental delete
replica = dict(primary)                                    # replication copies it faithfully
# replica: {'ada': 100}
# backup : {'ada': 100, 'bob': 50}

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

def series(*parts):
    total = 1
    for a in parts:
        total *= a
    return total

def redundant(a, copies):
    return 1 - (1 - a) ** copies

# web, app, database in series: 99.7003%
# two independent regions of 99.9%: 99.999900%
# with a 99.95% failover switch : 99.9499%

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

# baseline, no retry : success 100.0%
# 1 down, no retry   : success 67.0%
# 1 down, 2 retries  : success 96.4%
# 2 down, 2 retries  : success 69.3%
# 3 down             : ABORTED after 100 requests at 0%
```

</details>

1. In the chain of section 2, what does `restore(chain[:3])` give?
2. Recover the log to time 15.
3. With backups every 6 hours and no log shipping, what is the worst-case RPO in minutes? And with shipping every minute?
4. Add a check that `dan` exists to `checks`, and run it on `chain[:3]`.
5. Which is the cheapest strategy for RTO 30 minutes and RPO 5 minutes?
6. Compute the availability of three redundant copies of a 99 percent service, assuming independence, and say why the assumption matters.

<details>
<summary>Solutions</summary>

1. ```python no-run
   print(restore(chain[:3]))
   # {'ada': 80, 'bob': 50, 'cara': 70}
   ```
2. ```python no-run
   print(recover(base, log, 15))
   # {'ada': 100, 'bob': 50}
   ```
3. ```python no-run
   print(rpo_minutes(6 * 60), rpo_minutes(6 * 60, 1))
   # 360 1
   ```
4. ```python no-run
   extra = checks + [("has dan", lambda s: "dan" in s)]
   print(restore_test(chain[:3], extra))
   # FAIL: has dan
   ```
5. ```python no-run
   print(cheapest(30, 5))
   # warm standby
   ```
6. ```python no-run
   print(f"{redundant(0.99, 3):.4%}")
   # 99.9999%
   ```
   A shared cause, such as the same bad configuration pushed to all three, takes them down together.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Autoscaling Policies, Oscillation And Capacity](01-autoscaling-policies-and-capacity.md) · [Backups, Disaster Recovery, Multi-Region And Chaos Testing](02-backups-recovery-and-chaos.md)
