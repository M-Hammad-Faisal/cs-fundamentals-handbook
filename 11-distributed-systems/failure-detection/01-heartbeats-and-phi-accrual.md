# Heartbeats, Timeouts and the Phi Accrual Detector

**Prerequisites:** [Failures, time and clocks](../foundations/01-failures-time-and-clocks.md), the [concept page](README.md). **You will learn:** why no detector can be both perfect and fast on an asynchronous network, how a **fixed heartbeat timeout** trades false alarms against detection time (with numbers), the standard **quality metrics** (detection time, mistake rate, mistake duration), what goes wrong when the network changes, how the **phi accrual** detector adapts, how timeouts are chosen in practice (measure, do not guess), and what the classic **Chandra-Toueg detector classes** say in plain words. Every claim is simulated with seeded randomness.

## 1. In plain words

You cannot see a remote machine, only the messages it sends. A **heartbeat** is a small "I am alive" message sent on a timer, say once per second. The monitor's rule is: if no heartbeat has arrived for a while, suspect the node. That rule hides a problem: **silence has more than one possible cause**.

- The node **crashed**.
- The node is alive but **slow** (a long garbage-collection pause, an overloaded CPU).
- The **network** between you is slow, or lost the packets, or is partitioned.

From the monitor's seat these look identical. Think of a friend who does not answer your messages: asleep, phone dead, ignoring you, or in a tunnel? A **failure detector** is the guess you make anyway, and every guess can be wrong in two ways:

| Mistake | Name | Consequence |
|---|---|---|
| Declaring a healthy node dead | **False positive** (wrong suspicion) | Evicted node, data re-replicated, leader election: expensive and sometimes harmful |
| Believing a dead node is alive | **Slow detection** (or a missed failure) | Requests keep going to a node that cannot answer |

You cannot minimise both. You pick a point on the curve, and a good detector lets you pick it deliberately.

## 2. Why perfect detection is impossible

On an **asynchronous** network there is **no upper bound** on message delay. The next block builds two worlds the monitor cannot tell apart. In world A the node crashes right after its heartbeat at second 10. In world B it is alive and keeps sending every second, but from second 11 its messages are held up by 40 extra seconds.

```python
import math, random, statistics
from collections import deque
from statistics import NormalDist

def received(world, now, extra_delay=40.0):
    """Which heartbeats (numbered by send time) the monitor has received by time `now`."""
    got = []
    for k in range(100):                              # the node sends one heartbeat per second
        if world == "crashed" and k > 10:
            break                                     # crashed: nothing is sent after second 10
        delay = 0.1 if (world == "crashed" or k <= 10) else 0.1 + extra_delay
        if k + delay <= now:
            got.append(k)
    return got

for now in (12, 30, 50, 52):
    a, b = received("crashed", now), received("slow", now)
    print(f"t={now}: identical views? {a == b}  (crashed saw {len(a)} heartbeats, slow-but-alive saw {len(b)})")
# t=12: identical views? True  (crashed saw 11 heartbeats, slow-but-alive saw 11)
# t=30: identical views? True  (crashed saw 11 heartbeats, slow-but-alive saw 11)
# t=50: identical views? True  (crashed saw 11 heartbeats, slow-but-alive saw 11)
# t=52: identical views? False  (crashed saw 11 heartbeats, slow-but-alive saw 12)
```

For 40 seconds the monitor's evidence is **exactly the same** in both worlds. Whatever rule it uses, it must answer the same way in both. A timeout of 10 seconds says "dead" at about second 20 in both worlds, which is wrong in world B. A timeout of 60 seconds is right in world B (the delayed heartbeat arrives at second 51 and cancels it) but needed a full minute to notice the crash in world A. For **any** timeout `T` there is a delay larger than `T`, so no fixed number is always right. This is the practical face of a famous theoretical limit: in a fully asynchronous system with even one possible crash you cannot distinguish a crashed process from a slow one (the idea behind the FLP impossibility result for consensus). Real systems escape by assuming the network is **mostly well behaved** (delays are usually bounded, though the bound is unknown) and accepting occasional mistakes.

## 3. Fixed heartbeat timeouts

The monitor records when the last heartbeat arrived and declares the node dead once `timeout` seconds pass without another. The simulation uses a calm network (every heartbeat takes at least 0.05 s, plus random jitter averaging 0.05 s) and sends one heartbeat per second.

```python
INTERVAL = 1.0

def arrivals(rng, count, slow_after=None):
    """Arrival times of heartbeats from a healthy node, sent every INTERVAL, with jittery network delay."""
    times = []
    for k in range(count):
        base, mean_jitter = 0.05, 0.05
        if slow_after is not None and k >= slow_after:
            base, mean_jitter = 0.3, 0.4                   # the network got slower (congestion, a new route)
        delay = base + rng.expovariate(1 / mean_jitter)
        times.append(k * INTERVAL + delay)
    return sorted(times)

def fixed_false_positives(times, timeout):
    """Count times the detector would have declared a HEALTHY node dead (gap since last arrival > timeout)."""
    return sum(1 for a, b in zip(times, times[1:]) if b - a > timeout)

rng = random.Random(11)
trace = arrivals(rng, 5000)
print(f"{'timeout (s)':>11} {'false alarms in 5000 heartbeats':>32}")
for timeout in (1.2, 1.5, 2.0, 3.0):
    print(f"{timeout:>11.1f} {fixed_false_positives(trace, timeout):>32}")
# timeout (s)  false alarms in 5000 heartbeats
#         1.2                               50
#         1.5                                0
#         2.0                                0
#         3.0                                0
```

On this calm network a 1.5 s timeout is already safe, and a 1.2 s timeout raises 50 false alarms in 5,000 heartbeats (a wrong suspicion roughly every 100 seconds). But a longer timeout is not free: it is also the delay before a **real** crash is noticed.

## 4. Measuring a detector: the quality metrics

"Good" needs numbers. A widely used set of metrics (from the failure-detector literature; names vary slightly between papers) describes a detector with:

| Metric | Meaning | Want it |
|---|---|---|
| **Detection time** `T_D` | From the crash to the moment the detector permanently suspects the node | small |
| **Mistake recurrence time** `T_MR` | Time between two consecutive wrong suspicions of a healthy node | large |
| **Mistake duration** `T_M` | How long a wrong suspicion lasts until the next heartbeat corrects it | small |
| **Query accuracy** | Fraction of the time the detector's answer is correct for a healthy node | near 1 |

The next block computes them for several timeouts on the same trace. Detection time here assumes the node crashes right after sending heartbeat `k`; the detector then fires `timeout` seconds after that heartbeat arrived.

```python
def quality(times, timeout):
    gaps = [b - a for a, b in zip(times, times[1:])]
    mistakes = [g - timeout for g in gaps if g > timeout]          # each is one wrong suspicion, lasting g - timeout
    span = times[-1] - times[0]
    detection = statistics.fmean(t + timeout - k * INTERVAL for k, t in enumerate(times))
    return len(mistakes), span, mistakes, detection

print(f"{'timeout':>8} {'mistakes':>9} {'T_MR (s)':>9} {'T_M (s)':>8} {'T_D (s)':>8} {'accuracy':>9}")
for timeout in (1.1, 1.15, 1.2, 1.3, 1.5):
    n, span, mistakes, detection = quality(trace, timeout)
    t_mr = f"{span / n:>9.1f}" if n else f"{'never':>9}"
    t_m = statistics.fmean(mistakes) if n else 0.0
    print(f"{timeout:>8.2f} {n:>9} {t_mr} {t_m:>8.3f} {detection:>8.2f} {1 - sum(mistakes) / span:>9.4f}")
# timeout  mistakes  T_MR (s)  T_M (s)  T_D (s)  accuracy
#    1.10       348      14.4    0.048     1.20    0.9967
#    1.15       119      42.0    0.052     1.25    0.9988
#    1.20        50     100.0    0.044     1.30    0.9996
#    1.30         5     999.8    0.078     1.40    0.9999
#    1.50         0     never    0.000     1.60    1.0000
```

Read it as a menu. Tightening the timeout from 1.3 to 1.1 buys 0.2 s of faster detection but multiplies the mistakes from 5 to 348. Notice that each individual mistake is **short** (under 0.1 s): the next heartbeat arrives and corrects it. Whether a short wrong suspicion matters depends on what the application does with it: if "suspect" instantly triggers data movement, even 0.05 s is too much; if it only routes requests elsewhere for a moment, it is harmless. That is an argument for **cheap reactions to suspicion** and for the confirmation stage in the [SWIM lesson](02-swim-and-indirect-probing.md).

## 5. The network changes: why one number is not enough

Real networks are not stationary. A busy hour, a congested switch or a new route changes delays. The next trace is calm for the first half, then slow: base delay 0.3 s and average jitter 0.4 s from heartbeat 2,500 onwards.

```python
class PhiAccrual:
    """Suspicion level phi = -log10(P(a healthy node would be this late)), from recent inter-arrival times."""
    def __init__(self, window=100, min_std=0.1):
        self.intervals, self.last, self.min_std = deque(maxlen=window), None, min_std

    def heartbeat(self, t):
        if self.last is not None:
            self.intervals.append(t - self.last)
        self.last = t

    def phi(self, now):
        if len(self.intervals) < 10:
            return 0.0                                       # not enough history yet
        mean = statistics.fmean(self.intervals)
        std = max(statistics.pstdev(self.intervals), self.min_std)
        z = (now - self.last - mean) / std
        p_later = 0.5 * math.erfc(z / math.sqrt(2))          # P(interval > observed) under a normal fit
        return -math.log10(max(p_later, 1e-300))

    def detection_delay(self, threshold):
        """How long after the last heartbeat phi crosses the threshold (searching in 10 ms steps)."""
        t = 0.0
        while self.phi(self.last + t) < threshold:
            t += 0.01
        return t

def phi_false_positives(times, threshold):
    d, alarms = PhiAccrual(), 0
    for a, b in zip(times, times[1:]):
        d.heartbeat(a)
        if d.phi(b) > threshold:                             # phi at the moment the next heartbeat finally arrives
            alarms += 1
    return alarms

rng = random.Random(11)
changing = arrivals(rng, 5000, slow_after=2500)
print("fixed 1.5 s timeout:", fixed_false_positives(changing, 1.5), "false alarms")   # fixed 1.5 s timeout: 313 false alarms
print("fixed 3.0 s timeout:", fixed_false_positives(changing, 3.0), "false alarms")   # fixed 3.0 s timeout: 0 false alarms
print("phi threshold 8    :", phi_false_positives(changing, 8), "false alarms")       # phi threshold 8    : 3 false alarms
```

Here is the dilemma in numbers. The timeout that was right for the calm network (1.5 s) produces **313 false alarms** once the network is busy. The timeout that is safe everywhere (3.0 s) never raises one, but it **always** takes 3.0 s (plus the delay) to notice a crash, even when the network is calm. A timeout chosen for the worst case taxes every day for the sake of the worst hour.

## 6. Phi accrual: suspicion as a dial

The **phi accrual failure detector** (Hayashibara and colleagues; used by Cassandra and Akka, among others) replaces the yes/no timeout with a **suspicion level**. It keeps a window of recent gaps between heartbeats, fits a distribution and asks: "how unlikely is it that a *healthy* node would be this late?" Phi is `-log10` of that probability, so `phi = 8` means "about a one in 10^8 chance that a healthy node is this late". The application picks a **threshold** instead of a number of seconds, and the detector converts it to seconds using what it has observed.

First look at phi on the calm network as silence grows:

```python
d = PhiAccrual()
for t in arrivals(random.Random(1), 300):
    d.heartbeat(t)
print(f"mean gap {statistics.fmean(d.intervals):.2f} s, std {statistics.pstdev(d.intervals):.3f} s (window of {len(d.intervals)} gaps)")
# mean gap 1.00 s, std 0.082 s (window of 100 gaps)
print(f"{'silence (s)':>12} {'phi':>6}")
for silence in (0.5, 1.0, 1.2, 1.5, 2.0, 3.0):
    print(f"{silence:>12.1f} {d.phi(d.last + silence):>6.1f}")
#  silence (s)    phi
#          0.5    0.0
#          1.0    0.3
#          1.2    1.6
#          1.5    6.5
#          2.0   23.1
#          3.0   88.6
```

Phi stays near 0 while silence is within the normal gap (1 s), then **accelerates**: 1.6 at 1.2 s, 6.5 at 1.5 s, 23 at 2 s. Because it measures "how many standard deviations late", a node on a very regular network is suspected after a small delay, while a node on a jittery network is allowed more.

Now adaptivity: the same threshold on the two networks.

```python
for label, tr in (("fast network", arrivals(random.Random(1), 300)),
                  ("slow network", arrivals(random.Random(1), 300, slow_after=0))):
    d = PhiAccrual()
    for t in tr:
        d.heartbeat(t)
    print(f"{label}: phi 8 fires {d.detection_delay(8):.2f} s after the last heartbeat")
# fast network: phi 8 fires 1.57 s after the last heartbeat
# slow network: phi 8 fires 4.05 s after the last heartbeat

for threshold in (4, 8, 12):
    print(f"phi threshold {threshold:>2}: {phi_false_positives(changing, threshold)} false alarms")
# phi threshold  4: 6 false alarms
# phi threshold  8: 3 false alarms
# phi threshold 12: 1 false alarms
```

- On the calm network phi 8 fires **1.57 s** after the last heartbeat; on the slow network it waits **4.05 s**. It adapts without anyone retuning it.
- On the changing trace it raised only 3 false alarms (all at the moment the network changed, before its window of 100 samples had caught up), against 313 for the fixed 1.5 s timeout. The threshold trades alarms against sensitivity: 6, 3 and 1 alarms at thresholds 4, 8 and 12.
- The normal-distribution fit is a simplification (next section shows how much it misjudges the tail). That is why production detectors tune the threshold and keep a **minimum standard deviation** (`min_std` above), so a perfectly regular stream does not become hyper-sensitive.

## 7. How timeouts are chosen in practice

A rule of thumb you will meet is "timeout = 3 to 5 times the heartbeat interval". It is a starting point, nothing more. A better method is: **measure the gaps, pick the false-alarm rate you can afford, read the timeout off the data**.

If the gaps were normal, the timeout is `mean + z * std`, where `z` is the point leaving the stated probability in the tail. But real delays have a **heavier tail** than the normal curve (a few packets take much longer than average), so the normal formula is optimistic. The next block compares the two on a calm trace, evaluating each timeout on a **fresh** trace so the test is honest.

```python
gaps = sorted(b - a for a, b in zip(trace, trace[1:]))
mean, std = statistics.fmean(gaps), statistics.pstdev(gaps)
fresh = arrivals(random.Random(12), 5000)                 # a different run of the same network
print(f"gaps: mean {mean:.2f} s, std {std:.2f} s, largest {gaps[-1]:.2f} s")
# gaps: mean 1.00 s, std 0.07 s, largest 1.43 s
print(f"{'target':>7} {'normal model':>13} {'false alarms':>13} {'empirical':>10} {'false alarms':>13}")
for q in (0.99, 0.999):
    t_normal = NormalDist(mean, std).inv_cdf(q)
    t_empirical = gaps[int(q * len(gaps))]
    print(f"{q:>7} {t_normal:>12.3f}s {fixed_false_positives(fresh, t_normal):>13} "
          f"{t_empirical:>9.3f}s {fixed_false_positives(fresh, t_empirical):>13}")
#  target  normal model  false alarms  empirical  false alarms
#    0.99        1.164s           102     1.202s            44
#   0.999        1.217s            29     1.308s             4
```

A target of 99.9% means about 5 alarms in 5,000 heartbeats. The normal formula gave 29 (it underestimates the tail); the empirical 99.9th percentile of the observed gaps gave 4. So:

1. **Measure** the gaps from real traffic in the environment where the detector will run (not from a test lab).
2. **Choose the false-alarm rate** you can afford and pick that percentile (and re-measure when the network changes: or use phi, which does this continuously).
3. **Add margin** for events your samples may not have seen: garbage-collection pauses, virtual machine stalls, page cache flushes, a noisy neighbour. Several seconds of margin is common for processes with managed runtimes.
4. **Make the reaction proportionate.** Treat "suspected" as a reason to route around the node; treat "confirmed" (after more evidence) as a reason to move data.

### Backing off after a mistake

A simple adaptive scheme from the theory (used to build detectors that are only *eventually* accurate): **when a suspicion turns out to be wrong, lengthen the timeout**. If the network eventually settles, the timeout eventually exceeds the real delay bound and mistakes stop.

```python
def adaptive_alarms(times, timeout=1.2, growth=1.5):
    """Fixed-timeout detector that multiplies its timeout by `growth` after every wrong suspicion."""
    mistakes = []
    for k, (a, b) in enumerate(zip(times, times[1:])):
        if b - a > timeout:
            mistakes.append(k)
            timeout *= growth
    return mistakes, timeout

mistakes, final_timeout = adaptive_alarms(changing)
print(f"{len(mistakes)} mistakes at heartbeats {mistakes}; timeout ended at {final_timeout:.2f} s")
# 3 mistakes at heartbeats [35, 2504, 3272]; timeout ended at 4.05 s
```

Only three mistakes in 5,000 heartbeats, and none after the timeout reached 4.05 s. The cost is visible too: the timeout never shrinks, so detection stays slow even if the network recovers. Real implementations decay the timeout slowly or use a percentile of recent gaps. Phi accrual is the continuous, statistical version of the same idea.

## 8. Failure-detector classes (Chandra and Toueg), in plain words

Theory describes detectors by two properties:

- **Completeness:** does the detector eventually notice crashes? *Strong:* every crashed process is eventually suspected by **every** correct process. *Weak:* by **at least one** correct process.
- **Accuracy:** does it avoid false suspicions? *Strong:* **no** correct process is ever suspected. *Weak:* **some** correct process is never suspected. The **eventual** versions ("eventually strong/weak") only promise this **after some unknown point in time**.

Combining them gives the classic classes (the standard notation in the Chandra-Toueg paper, as generally taught; check the paper for the full set of eight):

| Class | Completeness | Accuracy | In plain words |
|---|---|---|---|
| **P** (perfect) | strong | strong | Never wrong and never misses a crash. Needs a synchronous system (known bounds on delay). |
| **S** (strong) | strong | weak | Everyone eventually notices every crash, and at least one healthy node is never falsely suspected by anyone. |
| **◇P** (eventually perfect) | strong | eventually strong | May make any number of mistakes for a while, then stops: after some point it is perfect. |
| **◇S** (eventually strong) | strong | eventually weak | After some point, at least one healthy node is never suspected by anyone. |

What this means for real systems, hedged: **P** cannot be built on an asynchronous network (section 2), but **◇P** can be approximated if the network is *partially synchronous*: it misbehaves for a while but eventually has some (unknown) bound on delays. The back-off detector above is an example of the idea. Chandra and Toueg also showed (as I understand the result) that the weakest class that is enough to solve consensus when a majority of nodes are correct is a weak-completeness, eventually-weak-accuracy class, which can be turned into **◇S**. That is why consensus protocols such as Raft use timeouts to elect a leader: the timeouts may be wrong sometimes, and the protocol is built so that mistakes cost time but never safety. See [consensus and Raft](../consensus/01-consensus-and-raft.md).

## 9. What changes in real systems

| Toy | Real system |
|---|---|
| One monitor per node | Many monitors, or a random subset: see [SWIM](02-swim-and-indirect-probing.md) so one broken link cannot condemn a node |
| Heartbeat gaps only | Also application-level checks: a process can answer pings while being unable to serve requests (deadlocked, out of disk) |
| Delays as a clean distribution | Heavy tails, correlated bursts, long pauses, clock jumps; use monotonic clocks for durations |
| Single threshold | Different thresholds for different reactions: route around, then re-replicate, then evict |
| Timeout from a quick guess | Percentiles of measured gaps plus margin, re-tuned or adaptive |

## 10. Common mistakes

- Treating "timed out" as "dead" and acting irreversibly (deleting data, starting a second leader) on one missed heartbeat.
- A fixed timeout copied between environments: what is fine in a calm data centre floods false alarms on a congested network.
- Choosing the timeout from the average delay instead of a high percentile plus margin for pauses.
- Assuming the delays are normal: the tail is heavier, and the false-alarm rate is higher than the formula says.
- Measuring time with the wall clock, which can jump (use a monotonic clock for durations).
- A heartbeat sent from a thread that keeps working while the real service is stuck, so the detector says "alive" for a node that cannot serve.
- No back-off or hysteresis: a flapping node triggers repeated evictions and re-replications that add load and delay more heartbeats (a feedback loop).
- Expecting a perfect detector. Design for mistakes: cheap reactions to suspicion, expensive ones only after confirmation.

## 11. Two real-world examples

**Example 1: The cluster that evicted itself** (an illustrative scenario). A large cluster used a short fixed heartbeat timeout tuned in a quiet test environment. During a busy period a network switch became congested and delays jumped. Healthy nodes were declared dead, which triggered data re-replication, which added load, which delayed more heartbeats, which caused more evictions: a feedback loop. Moving to an adaptive detector, adding indirect probes and requiring a suspicion period before eviction stopped the cascade.

**Example 2: The service that was alive but useless** (an illustrative scenario). A database node answered heartbeats from a lightweight health thread while its disk had filled and every write failed. A heartbeat-only detector kept it in the pool. The team added an application-level check (a small test write) so "healthy" meant "can do the job", and a separate, slower deep check for the actual data path.

(Both are illustrative composites of well-known failure patterns, not accounts of one specific company.)

## 12. Practice

1. **Two worlds.** Using `received`, show a world in which a healthy node would be declared dead by a 10-second timeout, and one for a 60-second timeout. What do you conclude?
2. **Tune a timeout.** Healthy heartbeat gaps have mean 1.0 s and standard deviation 0.3 s, roughly normal. Choose a timeout giving a false-alarm probability of 0.1% per heartbeat, then 0.001%. What does each cost in detection time?
3. **Read the metrics.** From the quality table, which timeout would you choose if a wrong suspicion starts an expensive repair that should not happen more than about once every 15 minutes (900 s)? What detection time do you pay?
4. **Phi arithmetic.** If gaps are normal with mean 1.0 s and std 0.1 s, how long after the last heartbeat does phi reach 8? (Hint: phi 8 means a tail probability of `1e-8`.) Compare with the 1.57 s measured on the calm trace.
5. **Back-off growth.** Run the back-off detector on the changing trace with growth factors 1.1, 1.5 and 2.0. How do the number of mistakes and the final timeout (that is, the eventual detection delay) trade off?
6. **How long a fixed timeout must be.** Scan fixed timeouts from 1.5 to 3.5 s on the changing trace. Which is the smallest that gives no more than 3 false alarms, and how does it compare with phi 8?

<details>
<summary>Solutions</summary>

1. Choose an extra delay longer than the timeout; the monitor's evidence matches a crash for that long:

```python
for timeout, extra in ((10, 12), (60, 62)):
    a, b = received("crashed", 11 + timeout), received("slow", 11 + timeout, extra_delay=extra)
    print(timeout, a == b)
# 10 True
# 60 True
```

   At `t = 11 + timeout` the slow-but-alive node has been silent for more than `timeout` seconds yet looks identical to a crashed one, so a detector with that timeout declares it dead. For any bound you pick there is a delay beyond it. Conclusion: with unbounded delays no fixed timeout is always right, so detectors are tuned compromises that accept occasional mistakes.

2. Under a normal model the timeout is `mean + z * std`, where `z` is the point leaving the stated probability in the tail:

```python
print(round(NormalDist(1.0, 0.3).inv_cdf(0.999), 2))
# 1.93
print(round(NormalDist(1.0, 0.3).inv_cdf(0.99999), 2))
# 2.28
```

   About 1.93 s for 0.1% and 2.28 s for 0.001%: roughly 0.35 s of extra detection time buys a hundredfold reduction in false alarms. Real delays have heavier tails than a normal curve, so measure and add margin.

3. A mistake every 900 s or more needs a `T_MR` of at least 900: the 1.30 s timeout gives 999.8 s (5 mistakes in the run). You pay a mean detection time of 1.40 s in that setup, 0.1 s more than the 1.20 s timeout and 0.2 s less than the safe 1.50 s one. In real use add margin for pauses on top.

4. Phi 8 means a healthy node would be this late with probability `1e-8`; find the matching point of the normal curve:

```python
print(round(NormalDist(1.0, 0.1).inv_cdf(1 - 1e-8), 3))
# 1.561
```

   1.56 s, essentially the 1.57 s the detector measured on the calm trace. The mean and the standard deviation are what make phi adapt: the same threshold gives a later deadline on a jittery network.

5. Larger factors back off faster and make fewer mistakes, at the price of a longer final timeout:

```python
for growth in (1.1, 1.5, 2.0):
    mistakes, final_timeout = adaptive_alarms(changing, growth=growth)
    print(growth, len(mistakes), round(final_timeout, 2))
# 1.1 9 2.83
# 1.5 3 4.05
# 2.0 2 4.8
```

   Growth 1.1 needs nine mistakes to reach 2.83 s; growth 2.0 needs two but ends at 4.8 s, so a real crash would take that long to notice.

6. The scan:

```python
for timeout in (1.5, 2.0, 2.5, 3.0, 3.5):
    print(timeout, fixed_false_positives(changing, timeout))
# 1.5 313
# 2.0 57
# 2.5 3
# 3.0 0
# 3.5 0
```

   A fixed 2.5 s timeout reaches 3 false alarms, equal to phi 8, but it waits at least 2.5 s to notice a crash **on both networks**. Phi 8 notices a crash after 1.57 s while the network is calm and only waits longer when the network is slow.

</details>

## 13. Check yourself

1. Why can no failure detector be both perfectly accurate and fast in an asynchronous network?
2. What are the two kinds of mistake a detector can make, and what does each cost?
3. Name three quality metrics for a detector and what each measures.
4. What happens to a fixed timeout when the network gets slower, and what is the cost of choosing a very long one?
5. How does phi accrual differ from a fixed timeout, and what does a threshold of 8 mean?
6. Why is the normal-distribution formula optimistic when choosing a timeout, and what should you do instead?
7. What do "strong completeness" and "eventual strong accuracy" mean, and which class do they define together?
8. Why are timeouts acceptable inside consensus protocols even though they can be wrong?

<details>
<summary>Answers</summary>

1. A slow node and a dead node look the same from outside: both are silent. A short timeout detects crashes quickly but wrongly condemns slow nodes; a long timeout avoids that but detects slowly. With unbounded delays there is always a delay longer than any timeout.
2. A false positive (a healthy node declared dead) triggers evictions, re-replication or elections; slow detection or a missed failure keeps sending requests to a dead node.
3. Detection time `T_D` (crash to permanent suspicion), mistake recurrence time `T_MR` (time between wrong suspicions), mistake duration `T_M` (how long a wrong suspicion lasts), query accuracy (fraction of time the answer is right).
4. It produces many false alarms (313 in 5,000 heartbeats with a 1.5 s timeout in the simulation). A very long timeout is safe from false alarms but is always the minimum time to notice a real crash, even when the network is calm.
5. A fixed timeout is one number of seconds. Phi accrual measures how unlikely the current silence is given the recent gaps and compares that with a threshold; phi 8 corresponds to about a one in 10^8 chance that a healthy node would be this late. Because it learns from observed gaps, the equivalent wait in seconds adapts to the network.
6. Real delays have heavier tails than a normal curve, so a timeout computed from `mean + z * std` produces more false alarms than predicted (29 versus 5 in the simulation). Use the empirical percentile of measured gaps from the real environment, add margin for pauses, and re-measure or use an adaptive detector.
7. Strong completeness: every crashed process is eventually suspected by every correct one. Eventual strong accuracy: after some unknown time no correct process is suspected. Together they define the eventually perfect class, written ◇P.
8. Consensus protocols are designed so that a wrong suspicion costs only time (an unnecessary election), never correctness. Timeouts are needed for progress, not for safety.

</details>

[Back to Distributed Systems](../README.md)
