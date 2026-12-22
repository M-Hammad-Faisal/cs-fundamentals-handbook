# Rollout Strategies and Canary Analysis

**Prerequisites:** [containers](../../06-operating-systems/containers/README.md), [rolling deploys, retries and circuit breakers](../../11-distributed-systems/service-discovery/03-rolling-deploys-retries-and-circuit-breakers.md), and basic probability (helpful). **You will learn:** how **recreate**, **rolling**, **blue-green** and **canary** releases move from one version to the next, what each costs in capacity and risk, and how to write an **automatic canary analysis** that decides to promote, wait or roll back.

Everything is simulated in plain Python. No cloud account is needed.

## 1. In plain words

A restaurant wants to change its menu. It can close for an evening and reopen with the new one (**recreate**), retrain one waiter at a time while service continues (**rolling**), set up a second dining room with the new menu and move everyone across at once (**blue-green**), or offer the new dish to a few tables and watch their faces first (**canary**).

Two words matter. **Deploy** means putting new code on machines. **Release** means letting users reach it. Several strategies work by separating the two.

## 2. A model of a fleet

We describe a fleet by two numbers at each moment: ready copies of the old version and ready copies of the new one. A new copy takes one step to become ready.

```python
def recreate(n):
    return [(n, 0), (0, 0), (0, n)]

def blue_green(n):
    return [(n, 0), (n, n), (0, n)]          # build all new copies, switch, remove old

def rolling(n, max_surge=1, max_unavailable=0):
    if max_surge == 0 and max_unavailable == 0:
        raise ValueError("no room to move: allow surge or unavailability")
    old, new, steps = n, 0, [(n, 0)]
    while old > 0 or new < n:
        stop = min(old, max(0, old + new - (n - max_unavailable)))
        old -= stop
        start = min(n - new, n + max_surge - old - new)
        steps.append((old, new))             # new copies are still starting
        new += start
        steps.append((old, new))             # now they are ready
    return [s for i, s in enumerate(steps) if i == 0 or s != steps[i - 1]]

def summarise(steps, n):
    return {"lowest ready": min(o + w for o, w in steps),
            "peak ready": max(o + w for o, w in steps),
            "versions mixed": any(o and w for o, w in steps),
            "steps": len(steps) - 1}

for name, plan in [("recreate", recreate(4)), ("blue-green", blue_green(4)), ("rolling", rolling(4))]:
    print(f"{name:11} {summarise(plan, 4)}")
# recreate    {'lowest ready': 0, 'peak ready': 4, 'versions mixed': False, 'steps': 2}
# blue-green  {'lowest ready': 4, 'peak ready': 8, 'versions mixed': True, 'steps': 2}
# rolling     {'lowest ready': 4, 'peak ready': 5, 'versions mixed': True, 'steps': 8}
```

For blue-green, "versions mixed" means both are running; only one receives traffic at a time, because a router switch chooses. In a rolling update both versions serve users **together**, so they must tolerate each other: the same API, the same data formats.

### 2.1 Tuning the rolling update

`max_surge` is how many extra copies may exist. `max_unavailable` is how many may be missing.

```python
for surge, down in [(1, 0), (0, 1), (2, 0), (2, 2), (4, 0)]:
    s = summarise(rolling(4, surge, down), 4)
    print(f"surge={surge} unavailable={down}  lowest={s['lowest ready']} peak={s['peak ready']} steps={s['steps']}")
# surge=1 unavailable=0  lowest=4 peak=5 steps=8
# surge=0 unavailable=1  lowest=3 peak=4 steps=8
# surge=2 unavailable=0  lowest=4 peak=6 steps=4
# surge=2 unavailable=2  lowest=2 peak=6 steps=3
# surge=4 unavailable=0  lowest=4 peak=8 steps=2
```

Surge costs extra machines, unavailability costs capacity, and allowing more of either makes the rollout faster. With surge 4 nothing is ever missing, but you pay for double the fleet for a while, like blue-green.

## 3. Comparing the strategies

| Strategy | Downtime | Extra capacity | Both versions serve users | Rollback | Users hit by a bad version |
|----------|----------|----------------|---------------------------|----------|----------------------------|
| Recreate | yes | none | no | redeploy the old one | all |
| Rolling | no, if health checks work | small | yes | roll the other way | grows as it proceeds |
| Blue-green | no | about 100% | no (switch is all at once) | switch back | all, until switched back |
| Canary | no | small | yes | send traffic back | only the canary share |

Recreate is not always wrong. If two versions cannot run side by side (an incompatible data format, a licence that allows one copy), a short planned outage is honest and simple.

Blue-green has a catch that the table hides: the two environments usually **share the database**, so switching the traffic back does not undo data changes. The [next lesson](02-feature-flags-database-changes-and-rollback.md) deals with that.

## 4. Canary releases

A **canary release** sends a small share of traffic to the new version and increases it in stages. Old miners carried canaries because the bird reacted to bad air before people did.

### 4.1 Choosing who gets the canary

Picking at random per request would bounce a user between versions. Hash a stable identifier instead, so each user always lands in the same bucket, and raising the percentage only adds users.

```python
import hashlib

def bucket(key, salt):
    digest = hashlib.sha256(f"{salt}:{key}".encode()).hexdigest()
    return int(digest, 16) % 100

users = [f"user-{i}" for i in range(10000)]
five = {u for u in users if bucket(u, "release-42") < 5}
twenty = {u for u in users if bucket(u, "release-42") < 20}
print(len(five), len(twenty), five <= twenty)   # 525 2013 True
```

The salt changes per release, so the same unlucky people are not the guinea pigs every time.

### 4.2 Blast radius

The **blast radius** is how much damage a mistake can do. Suppose a bad version fails 10% of the requests it receives, at 1,000 requests a minute, and it takes 5 minutes to notice and revert.

```python
def failed_requests(share, error_rate=0.10, per_minute=1000, minutes=5):
    return round(share * error_rate * per_minute * minutes)

print([(f"{int(s * 100)}%", failed_requests(s)) for s in (1.0, 0.25, 0.05, 0.01)])
# [('100%', 500), ('25%', 125), ('5%', 25), ('1%', 5)]
```

The same bug does a hundred times less harm at 1% than at 100%. The price is that a small share gives little evidence, so detection is slower.

## 5. Automatic canary analysis

A person staring at graphs is slow and hopeful. An **analysis** compares the canary with a **baseline** (the old version, measured over the same minutes, so that a busy hour or a failing dependency affects both).

A plain difference is not enough: 1 error in 50 requests is "2%" but could easily be luck. A **two-proportion z-score** asks how many standard errors apart the two rates are.

```python
from math import sqrt

def z_score(base_errors, base_total, canary_errors, canary_total):
    pooled = (base_errors + canary_errors) / (base_total + canary_total)
    spread = sqrt(pooled * (1 - pooled) * (1 / base_total + 1 / canary_total))
    if spread == 0:
        return 0.0
    return (canary_errors / canary_total - base_errors / base_total) / spread

def judge(base, canary, min_requests=500, z_limit=3.0, hard_limit=0.05):
    """base and canary are (errors, total)."""
    errors, total = canary
    if total >= 20 and errors / total > hard_limit and z_score(*base, *canary) > z_limit:
        return "rollback"                    # obviously broken: do not wait
    if total < min_requests:
        return "wait"                        # not enough evidence either way
    return "rollback" if z_score(*base, *canary) > z_limit else "promote"

print(judge((50, 5000), (2, 100)))
print(judge((50, 5000), (12, 100)))
print(judge((50, 5000), (11, 1000)))
print(judge((50, 5000), (30, 1000)))
# wait
# rollback
# promote
# rollback
```

Four lines, four different situations: too little data, clearly broken, as good as before, and worse in a way that chance would rarely produce.

### 5.1 Running the stages

```python
import random

def observe(rate, requests, rng):
    return sum(rng.random() < rate for _ in range(requests)), requests

def canary_release(new_rate, old_rate=0.01, seed=7, stages=(1, 5, 25, 50), per_stage=20000):
    rng = random.Random(seed)
    log = []
    for percent in stages:
        size = per_stage * percent // 100
        canary = observe(new_rate, size, rng)
        base = observe(old_rate, per_stage - size, rng)
        verdict = judge(base, canary)
        log.append(f"{percent:>2}%: canary {canary[0]}/{canary[1]} vs base {base[0]}/{base[1]} -> {verdict}")
        if verdict == "rollback":
            return log + ["rolled back"]
    return log + ["promoted to 100%"]

for rate in (0.01, 0.02, 0.20):
    print(f"--- new version error rate {rate}")
    print("\n".join(canary_release(rate)))
# --- new version error rate 0.01
#  1%: canary 2/200 vs base 202/19800 -> wait
#  5%: canary 11/1000 vs base 186/19000 -> promote
# 25%: canary 61/5000 vs base 156/15000 -> promote
# 50%: canary 95/10000 vs base 101/10000 -> promote
# promoted to 100%
# --- new version error rate 0.02
#  1%: canary 2/200 vs base 202/19800 -> wait
#  5%: canary 26/1000 vs base 186/19000 -> rollback
# rolled back
# --- new version error rate 0.2
#  1%: canary 48/200 vs base 202/19800 -> rollback
# rolled back
```

Read the three runs. The healthy version goes all the way. The badly broken one is stopped at the first stage by the hard limit. The **doubled** error rate is the interesting one: it looks like noise at 1% and is caught only when a stage has enough requests.

Note that "wait" at a small stage lets this pipeline move on. A stricter one would stay at the stage until it has `min_requests`.

### 5.2 How often is the judge right?

One run proves little. Repeat it many times for several sample sizes.

```python
def rollback_fraction(new_rate, requests, trials=400, seed=1):
    rng = random.Random(seed)
    hits = 0
    for _ in range(trials):
        canary = observe(new_rate, requests, rng)
        base = observe(0.01, 5000, rng)
        hits += judge(base, canary, min_requests=0) == "rollback"
    return hits / trials

print("requests  healthy(1%)  worse(2%)  broken(5%)")
for n in (100, 500, 2000):
    row = [rollback_fraction(r, n) for r in (0.01, 0.02, 0.05)]
    print(f"{n:>8}  {row[0]:>11.2f}  {row[1]:>9.2f}  {row[2]:>10.2f}")
# requests  healthy(1%)  worse(2%)  broken(5%)
#      100         0.00       0.06        0.62
#      500         0.01       0.23        0.99
#     2000         0.00       0.62        1.00
```

Small canaries miss moderate regressions. No threshold fixes that: you need more requests, which means a longer stage or a bigger share. A lower `z_limit` catches more real problems and also rolls back more healthy releases.

## 6. What changes in real systems

- **Several signals.** Errors, latency percentiles, saturation and business measures (orders completed) are checked together. See [observability](../../11-distributed-systems/observability/README.md).
- **Peeking.** Testing again every minute gives chance more opportunities to cross the line. Use a stricter limit, fixed decision points, or sequential testing methods.
- **Load balancers, service meshes or routers** do the traffic split. Tools exist that run staged rollouts and analysis for you; the logic is the same as above.
- **Slow failures** (a memory leak, a nightly job) do not show in a ten-minute canary. Leave a **bake time** before declaring success.
- **Small services** may have too little traffic for statistics. Synthetic requests and a longer bake help.
- **Shadow traffic** (copying real requests to the new version and discarding its answers) tests without risk to users, as long as the copy cannot charge cards or send email.

## 7. Common mistakes

- Comparing the canary with yesterday instead of with a baseline running now.
- Judging on a handful of requests.
- Splitting per request, so one user sees both versions in one session.
- Watching only server errors while the new version returns wrong answers with status 200.
- Assuming blue-green rollback also reverts the database.
- A rollout with no automatic stop, so it finishes while the on-call person is still reading the alert.

## 8. Two real-world examples

**Example 1: the slow checkout.** A new version had no extra errors but took much longer at the 95th percentile. The analysis checked latency as well as errors, so the release stopped at 5% and most shoppers never noticed.

**Example 2: two versions, one queue.** During a rolling update, new copies wrote a message with an extra field and old copies rejected it. The fix was to ship a version that **reads** the new field first, and only later one that writes it.

## 9. Practice

1. Use `rolling(3, max_surge=0, max_unavailable=1)`. What is the lowest number of ready copies?
2. What happens with `rolling(3, 0, 0)`?
3. With the numbers in 4.2, how many requests fail if the share is 5% and detection takes 30 minutes?
4. What does `judge((10, 1000), (0, 30))` return, and why?
5. Add a latency guardrail: `judge_with_latency(base, canary, base_p95, canary_p95)` rolls back if the canary's p95 is more than 20% above the baseline.
6. You have 200 requests an hour. Why is a 1% canary a poor idea?

<details>
<summary>Solutions</summary>

1. ```python
   print(summarise(rolling(3, 0, 1), 3))   # {'lowest ready': 2, 'peak ready': 3, 'versions mixed': True, 'steps': 6}
   ```
   Two: one copy is always being replaced, with no extra machine.
2. ```python
   try:
       rolling(3, 0, 0)
   except ValueError as error:
       print(error)
   # no room to move: allow surge or unavailability
   ```
3. ```python
   print(failed_requests(0.05, minutes=30))   # 150
   ```
4. ```python
   print(judge((10, 1000), (0, 30)))   # wait
   ```
   Thirty requests are fewer than `min_requests`, and there is no sign of breakage, so it waits.
5. ```python
   def judge_with_latency(base, canary, base_p95, canary_p95):
       if canary_p95 > 1.2 * base_p95:
           return "rollback"
       return judge(base, canary)

   print(judge_with_latency((50, 5000), (10, 1000), 200, 260))
   print(judge_with_latency((50, 5000), (10, 1000), 200, 210))
   # rollback
   # promote
   ```
6. One percent of 200 is 2 requests an hour. No analysis can learn anything from that; use a larger share, synthetic traffic or blue-green with careful testing.

</details>

## 10. Check yourself

1. What is the difference between deploying and releasing?
2. Which strategy has downtime by design?
3. What do surge and unavailability each cost?
4. What does blue-green need that rolling does not?
5. Why hash a user identifier instead of choosing randomly per request?
6. Why compare the canary with a baseline measured at the same time?
7. Why can a canary miss a doubled error rate?
8. What is a bake time for?

<details>
<summary>Answers</summary>

1. Deploying puts code on machines; releasing sends users to it.
2. Recreate.
3. Surge costs extra machines for a while; unavailability costs serving capacity.
4. A second full-sized environment and a switch that moves all traffic at once.
5. So one user stays on one version, and raising the percentage only adds users.
6. So that traffic spikes or a failing dependency affect both and cancel out.
7. With few requests the difference is within ordinary random variation.
8. To give slow problems, such as leaks or scheduled jobs, time to appear.

</details>

[Back to Cloud And DevOps](../README.md)
