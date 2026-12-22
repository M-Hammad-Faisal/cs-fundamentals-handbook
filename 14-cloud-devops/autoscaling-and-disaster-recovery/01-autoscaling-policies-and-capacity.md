# Autoscaling Policies, Oscillation And Capacity

**Prerequisites:** [Monitoring and alerting](../monitoring-and-alerting/README.md) (metrics), [load balancing](../../07-networking/load-balancing-cdn/README.md), [queues](../../02-data-structures/stacks-queues/02-queues-deques-priority-queues.md). **You will learn:** how to work out how many instances you need, how **target tracking** and **step** policies decide, why autoscalers **oscillate** and how to stop it, and where autoscaling cannot help. Everything runs against a simulated clock.

## 1. In plain words

A supermarket opens more tills when queues grow and closes them when the shop is quiet. Three things make this harder than it sounds: a new cashier needs a few minutes to arrive, the manager looks at the queue only now and then, and opening and closing tills every minute annoys everyone.

| Kind of scaling | Means | Limit |
|-----------------|-------|-------|
| **Vertical** | a bigger machine | the largest size on offer; often needs a restart |
| **Horizontal** | more machines | the program must run as copies that share no local state |

Autoscaling is usually horizontal: it changes the **number of instances** behind a load balancer.

## 2. Capacity first

Before automating, know the arithmetic. If one instance handles `c` requests per second and you want it no more than a target **utilisation** busy, then

`instances = ceil(load / (c * target))`

The gap between the target and 100 percent is **headroom**: room for bursts and for the time it takes to add capacity.

```python
import math

def needed(load, per_instance, target=0.6, spare=0):
    return math.ceil(load / (per_instance * target) - 1e-9) + spare

for load in (100, 450, 900):
    print(load, "req/s ->", needed(load, per_instance=100), "instances,", needed(load, 100, spare=1), "with one spare")
# 100 req/s -> 2 instances, 3 with one spare
# 450 req/s -> 8 instances, 9 with one spare
# 900 req/s -> 15 instances, 16 with one spare
```

(The tiny `1e-9` stops floating-point noise from rounding an exact answer up.)

The **spare** covers losing a machine. If you run in three zones and want to survive losing one, the other two must carry the whole load:

```python
def per_zone(load, per_instance, zones, target=0.6):
    survivors = zones - 1
    return math.ceil(needed(load, per_instance, target) / survivors)

for zones in (2, 3, 4):
    n = per_zone(900, 100, zones)
    print(f"{zones} zones: {n} per zone, {n * zones} in total")
# 2 zones: 15 per zone, 30 in total
# 3 zones: 8 per zone, 24 in total
# 4 zones: 5 per zone, 20 in total
```

More zones means less idle capacity for the same safety.

### Why not run hot?

Queueing theory gives a warning. For a single server with random arrivals and random service times (the M/M/1 model), the average time in the system is the service time divided by `1 - utilisation`.

```python
for utilisation in (0.5, 0.8, 0.9, 0.95, 0.99):
    print(f"{utilisation:.0%} busy: {10 / (1 - utilisation):6.0f} ms for a 10 ms job")
# 50% busy:     20 ms for a 10 ms job
# 80% busy:     50 ms for a 10 ms job
# 90% busy:    100 ms for a 10 ms job
# 95% busy:    200 ms for a 10 ms job
# 99% busy:   1000 ms for a 10 ms job
```

Real systems are not exactly this model, but the shape holds: latency climbs steeply near full.

## 3. Policies

| Policy | Rule | Notes |
|--------|------|-------|
| **Target tracking** | keep a metric near a target | simplest to set up |
| **Step** | add more the further past a threshold | explicit and predictable |
| **Scheduled** | set a size at known times | for predictable peaks |
| **Predictive** | forecast from history | needs regular patterns; keep a reactive rule too |

A target-tracking rule of the common proportional form (the Kubernetes Horizontal Pod Autoscaler documents a formula of this shape) is `desired = ceil(current * metric / target)`.

```python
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
```

## 4. A simulator

New instances take time to start (**startup delay**: boot, load code, warm caches, pass health checks). While they start, they cost money and serve nothing. The simulator takes one step per minute and records the utilisation the autoscaler sees.

```python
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
```

The delay is what hurts: with three minutes of startup, many requests are dropped during the ramp.

```python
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
```

Look at `starting`. The tracking formula gives a **total** size (here `ceil(load / 60)` while ready instances are the only ones serving), and the simulator orders only the difference between that total and what is running **or already starting**. A policy that adds a step on every evaluation without counting what is on the way over-orders badly.

```python
blind = lambda minute, ready, starting, u: (ready + starting + 4) if u > 0.9 else ready + starting
patient = lambda minute, ready, starting, u: (ready + starting if starting else ready + 4) if u > 0.9 else ready + starting
for name, policy in [("blind", blind), ("patient", patient), ("tracking", naive)]:
    print(f"{name:<8}", summary(simulate(ramp, policy, delay=3)))
# blind    {'dropped': 500, 'instance_minutes': 346, 'changes': 4, 'peak': 19}
# patient  {'dropped': 900, 'instance_minutes': 206, 'changes': 2, 'peak': 11}
# tracking {'dropped': 800, 'instance_minutes': 198, 'changes': 6, 'peak': 15}
```

`blind` drops the fewest requests only by ordering far more than needed. `patient` waits for each batch before ordering the next, which is slow and drops the most.

## 5. Oscillation

An autoscaler is a **feedback loop**: its action changes the number it is watching. If it reacts to noise, or acts again before the last action has taken effect, the size swings up and down (**flapping** or **thrashing**).

```python
noisy = [500, 640, 470, 660, 480, 650, 460, 630, 490, 660, 470, 640] * 2

jumpy = summary(simulate(noisy, naive, start=10))
print(jumpy)
# {'dropped': 0, 'instance_minutes': 232, 'changes': 23, 'peak': 11}
```

The load only wobbles, yet the fleet changes at many of the steps. Four remedies:

| Remedy | How |
|--------|-----|
| **Tolerance band** | do nothing while the metric is close to the target |
| **Cooldown** | after a change, wait before the next one |
| **Stabilisation window** | when scaling down, use the highest recommendation of the last N minutes |
| **Asymmetry** | add quickly, remove slowly |

```python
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
```

Compare the columns. Steadiness can cost money: the stabilisation window removes almost all changes and uses the most instance-minutes. The tolerance band barely helps because these swings are wider than the band. Cooldown does well on this input, but it also delays **urgent** scale-ups, which is why the stabilisation window applies only downwards. A remedy can also be too strong: a long window keeps capacity long after the peak has passed.

```python
for window in (1, 5, 15):
    s = summary(simulate(ramp, with_stabilisation(window), delay=3))
    print(f"window {window:>2}: instance-minutes {s['instance_minutes']}, dropped {s['dropped']}")
# window  1: instance-minutes 198, dropped 800
# window  5: instance-minutes 246, dropped 800
# window 15: instance-minutes 270, dropped 800
```

### Thresholds need a gap

With two thresholds, scaling in must not immediately push utilisation above the scale-out threshold.

```python
def bounces(current, load, per_instance=100, low=0.55, high=0.7):
    u = load / (current * per_instance)
    after = load / ((current - 1) * per_instance)
    return u < low and after > high

print(bounces(2, 100), bounces(10, 540))
# True False
print(bounces(4, 216, low=0.55, high=0.7))
# True
```

The small fleet is the dangerous one: removing one of two instances doubles the load on the other. With few instances, each step is a big percentage.

## 6. Choosing the signal

| Signal | Good for | Trap |
|--------|----------|------|
| CPU | compute-bound services | a service waiting on a database stays idle while users queue |
| Requests per instance | web tiers with similar requests | expensive and cheap requests count the same |
| Queue length or message age | background workers | length alone ignores how fast work is done |
| Latency | user experience | rises for reasons more instances cannot fix |

For workers, size the fleet so the backlog clears within a deadline:

```python
def workers_for(backlog, arrivals_per_min, per_worker_per_min, drain_minutes):
    rate = arrivals_per_min + backlog / drain_minutes
    return math.ceil(rate / per_worker_per_min)

print(workers_for(backlog=0, arrivals_per_min=600, per_worker_per_min=50, drain_minutes=5))
# 12
print(workers_for(backlog=3000, arrivals_per_min=600, per_worker_per_min=50, drain_minutes=5))
# 24
```

## 7. What changes in real systems

- There is a **minimum** (availability) and a **maximum** (budget and safety). Alert when you hit the maximum.
- Accounts have **quotas**; scaling can fail because a limit was reached.
- **Scale to zero** saves money when idle and adds a **cold start** on the next request.
- Removing an instance needs **draining**: stop new requests, finish current ones.
- Downstream services must cope. Twice the web servers can mean twice the database connections.
- More instances do not fix a slow query, a lock or a failing dependency.
- Under overload, **shed load** and limit rates while capacity catches up.

## 8. Common mistakes

- No headroom, so every scale-up is late.
- Ignoring startup time.
- Counting only ready instances and ordering again.
- Equal, aggressive scale-up and scale-down.
- Scaling on a metric that does not fall when instances are added.
- No maximum, so a bug or an attack produces a huge bill.
- Forgetting the database.

## 9. Two real-world examples

**Example 1: The morning rush.** Traffic rose sharply at the start of each working day and the reactive rule was always late. A scheduled rule that raised the minimum shortly before the rush, with target tracking on top, removed the errors.

**Example 2: The sawtooth.** A service's instance count zigzagged all afternoon, and each new copy started with a cold cache that raised load and triggered another scale-up. A longer warm-up period and a scale-down stabilisation window made the line flat.

## 10. Practice

1. How many instances are needed for 1,250 req/s at 80 per instance and a 50 percent target?
2. With `target_tracking`, what is the result for 8 instances at 90 percent with target 60 percent?
3. Run `ramp` with `delay=3` and `start=8`. How does dropping change?
4. Combine tolerance 0.2 and stabilisation 5 in one policy and test it on `noisy` with `start=10`.
5. For 4 zones and 1,200 req/s at 100 per instance and target 0.6, how many per zone are needed to survive one zone lost?
6. Give a metric that would be wrong for a worker service that mostly waits on a remote API, and a better one.

<details>
<summary>Solutions</summary>

1. ```python
   print(needed(1250, 80, target=0.5))
   # 32
   ```
2. ```python
   print(target_tracking(8, 0.9))
   # 12
   ```
3. ```python
   print(summary(simulate(ramp, naive, start=8, delay=3)))
   # {'dropped': 800, 'instance_minutes': 198, 'changes': 6, 'peak': 15}
   ```
   Nothing changes: the load starts low, so the policy removes the extra instances at once, long before the ramp. Only a higher **minimum** (try `minimum=8`) keeps them.
4. ```python
   def combined():
       tolerance, stable = with_tolerance(0.2), with_stabilisation(5)
       def decide(minute, ready, starting, u):
           smoothed = stable(minute, ready, starting, u)
           return tolerance(minute, ready, starting, u) if smoothed > ready + starting else smoothed
       return decide
   print(summary(simulate(noisy, combined(), start=10)))
   # {'dropped': 0, 'instance_minutes': 258, 'changes': 1, 'peak': 11}
   ```
5. ```python
   print(per_zone(1200, 100, 4))
   # 7
   ```
6. CPU would stay low while the queue grew. Use backlog or the age of the oldest message.

</details>

## 11. Check yourself

1. What is headroom for?
2. State the target-tracking formula.
3. Why does startup delay matter?
4. Why do autoscalers oscillate?
5. Why scale down more slowly than up?
6. When is CPU a poor signal?
7. What two bounds should every autoscaling group have?
8. Name something autoscaling cannot fix.

<details>
<summary>Answers</summary>

1. To absorb bursts and failures while new capacity starts.
2. `desired = ceil(current * metric / target)`.
3. Capacity ordered now only helps later, so demand in between must be covered by headroom.
4. They act on noise, or act again before the previous action has had an effect.
5. A late removal costs a little money; an early removal can cause errors.
6. When the work is waiting on something else rather than computing.
7. A minimum and a maximum.
8. A slow query, a saturated database, a lock, or a broken dependency.

</details>

[Back to Cloud And DevOps](../README.md)
