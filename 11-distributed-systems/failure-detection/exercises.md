# Failure Detection: Exercises

These problems go with the [Failure Detection lesson](README.md). Try each one before opening its solution.

## Problems

### Heartbeats, Timeouts and the Phi Accrual Detector

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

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
for timeout in (1.2, 1.5, 2.0, 3.0):
    print(f"{timeout:>11.1f} {fixed_false_positives(trace, timeout):>32}")
# timeout (s)  false alarms in 5000 heartbeats
#         1.2                               50
#         1.5                                0
#         2.0                                0
#         3.0                                0

def quality(times, timeout):
    gaps = [b - a for a, b in zip(times, times[1:])]
    mistakes = [g - timeout for g in gaps if g > timeout]          # each is one wrong suspicion, lasting g - timeout
    span = times[-1] - times[0]
    detection = statistics.fmean(t + timeout - k * INTERVAL for k, t in enumerate(times))
    return len(mistakes), span, mistakes, detection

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

d = PhiAccrual()
for t in arrivals(random.Random(1), 300):
    d.heartbeat(t)
# mean gap 1.00 s, std 0.082 s (window of 100 gaps)
for silence in (0.5, 1.0, 1.2, 1.5, 2.0, 3.0):
    print(f"{silence:>12.1f} {d.phi(d.last + silence):>6.1f}")
#  silence (s)    phi
#          0.5    0.0
#          1.0    0.3
#          1.2    1.6
#          1.5    6.5
#          2.0   23.1
#          3.0   88.6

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

gaps = sorted(b - a for a, b in zip(trace, trace[1:]))
mean, std = statistics.fmean(gaps), statistics.pstdev(gaps)
fresh = arrivals(random.Random(12), 5000)                 # a different run of the same network
# gaps: mean 1.00 s, std 0.07 s, largest 1.43 s
for q in (0.99, 0.999):
    t_normal = NormalDist(mean, std).inv_cdf(q)
    t_empirical = gaps[int(q * len(gaps))]
    print(f"{q:>7} {t_normal:>12.3f}s {fixed_false_positives(fresh, t_normal):>13} "
          f"{t_empirical:>9.3f}s {fixed_false_positives(fresh, t_empirical):>13}")
#  target  normal model  false alarms  empirical  false alarms
#    0.99        1.164s           102     1.202s            44
#   0.999        1.217s            29     1.308s             4

def adaptive_alarms(times, timeout=1.2, growth=1.5):
    """Fixed-timeout detector that multiplies its timeout by `growth` after every wrong suspicion."""
    mistakes = []
    for k, (a, b) in enumerate(zip(times, times[1:])):
        if b - a > timeout:
            mistakes.append(k)
            timeout *= growth
    return mistakes, timeout

mistakes, final_timeout = adaptive_alarms(changing)
# 3 mistakes at heartbeats [35, 2504, 3272]; timeout ended at 4.05 s
```

</details>

1. **Two worlds.** Using `received`, show a world in which a healthy node would be declared dead by a 10-second timeout, and one for a 60-second timeout. What do you conclude?
2. **Tune a timeout.** Healthy heartbeat gaps have mean 1.0 s and standard deviation 0.3 s, roughly normal. Choose a timeout giving a false-alarm probability of 0.1% per heartbeat, then 0.001%. What does each cost in detection time?
3. **Read the metrics.** From the quality table, which timeout would you choose if a wrong suspicion starts an expensive repair that should not happen more than about once every 15 minutes (900 s)? What detection time do you pay?
4. **Phi arithmetic.** If gaps are normal with mean 1.0 s and std 0.1 s, how long after the last heartbeat does phi reach 8? (Hint: phi 8 means a tail probability of `1e-8`.) Compare with the 1.57 s measured on the calm trace.
5. **Back-off growth.** Run the back-off detector on the changing trace with growth factors 1.1, 1.5 and 2.0. How do the number of mistakes and the final timeout (that is, the eventual detection delay) trade off?
6. **How long a fixed timeout must be.** Scan fixed timeouts from 1.5 to 3.5 s on the changing trace. Which is the smallest that gives no more than 3 false alarms, and how does it compare with phi 8?

<details>
<summary>Solutions</summary>

1. Choose an extra delay longer than the timeout; the monitor's evidence matches a crash for that long:

```python no-run
for timeout, extra in ((10, 12), (60, 62)):
    a, b = received("crashed", 11 + timeout), received("slow", 11 + timeout, extra_delay=extra)
    print(timeout, a == b)
# 10 True
# 60 True
```

   At `t = 11 + timeout` the slow-but-alive node has been silent for more than `timeout` seconds yet looks identical to a crashed one, so a detector with that timeout declares it dead. For any bound you pick there is a delay beyond it. Conclusion: with unbounded delays no fixed timeout is always right, so detectors are tuned compromises that accept occasional mistakes.

2. Under a normal model the timeout is `mean + z * std`, where `z` is the point leaving the stated probability in the tail:

```python no-run
print(round(NormalDist(1.0, 0.3).inv_cdf(0.999), 2))
# 1.93
print(round(NormalDist(1.0, 0.3).inv_cdf(0.99999), 2))
# 2.28
```

   About 1.93 s for 0.1% and 2.28 s for 0.001%: roughly 0.35 s of extra detection time buys a hundredfold reduction in false alarms. Real delays have heavier tails than a normal curve, so measure and add margin.

3. A mistake every 900 s or more needs a `T_MR` of at least 900: the 1.30 s timeout gives 999.8 s (5 mistakes in the run). You pay a mean detection time of 1.40 s in that setup, 0.1 s more than the 1.20 s timeout and 0.2 s less than the safe 1.50 s one. In real use add margin for pauses on top.

4. Phi 8 means a healthy node would be this late with probability `1e-8`; find the matching point of the normal curve:

```python no-run
print(round(NormalDist(1.0, 0.1).inv_cdf(1 - 1e-8), 3))
# 1.561
```

   1.56 s, essentially the 1.57 s the detector measured on the calm trace. The mean and the standard deviation are what make phi adapt: the same threshold gives a later deadline on a jittery network.

5. Larger factors back off faster and make fewer mistakes, at the price of a longer final timeout:

```python no-run
for growth in (1.1, 1.5, 2.0):
    mistakes, final_timeout = adaptive_alarms(changing, growth=growth)
    print(growth, len(mistakes), round(final_timeout, 2))
# 1.1 9 2.83
# 1.5 3 4.05
# 2.0 2 4.8
```

   Growth 1.1 needs nine mistakes to reach 2.83 s; growth 2.0 needs two but ends at 4.8 s, so a real crash would take that long to notice.

6. The scan:

```python no-run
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

### SWIM

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import math, random

class ProbeNet:
    """Each message is lost independently with probability `loss`. A crashed node never answers."""
    def __init__(self, rng, loss, dead=()):
        self.rng, self.loss, self.dead, self.messages = rng, loss, set(dead), 0

    def delivered(self):
        self.messages += 1                                       # every message put on the wire is counted
        return self.rng.random() >= self.loss

    def ping(self, src, dst):
        """src asks dst 'are you alive?': request and reply must both arrive."""
        if not self.delivered():                                 # request lost
            return False
        if dst in self.dead:                                     # request arrived, nobody answers
            return False
        return self.delivered()                                  # reply

    def ping_req(self, src, helper, target):
        """src asks helper to ping target and relay the answer: four messages must all work."""
        if not self.delivered() or helper in self.dead:
            return False
        return self.ping(helper, target) and self.delivered()

def single_probe_verdict(net, me, target, members):
    return "alive" if net.ping(me, target) else "dead"            # one lost packet = declared dead

def swim_verdict(net, me, target, members, k=3):
    if net.ping(me, target):
        return "alive"
    helpers = net.rng.sample([m for m in members if m not in (me, target)], k)
    if any(net.ping_req(me, h, target) for h in helpers):
        return "alive"                                            # an independent path reached it
    return "suspect"                                              # not dead yet: gossip 'suspect', give it time to refute

def suspicion_outcome(net, me, target, members, refute_tries=3):
    """A suspect gets a few chances to answer before it is confirmed dead."""
    for _ in range(refute_tries):
        if net.ping(me, target):
            return "alive"
    return "dead"

members = list(range(20))
for loss in (0.05, 0.10, 0.20):
    row = []
    for name in ("single", "swim", "confirm"):
        net = ProbeNet(random.Random(5), loss)
        wrong = 0
        for _ in range(20000):
            if name == "single":
                wrong += single_probe_verdict(net, 0, 1, members) == "dead"
            else:
                v = swim_verdict(net, 0, 1, members)
                if name == "confirm" and v == "suspect":
                    v = suspicion_outcome(net, 0, 1, members)
                wrong += v in ("suspect", "dead") if name == "swim" else v == "dead"
        row.append(wrong)
    print(f"{loss:>5.2f} {row[0]:>13} {row[1]:>14} {row[2]:>19}")
# healthy target, 20000 probes. Wrong verdicts out of 20000:
#  loss  single probe  SWIM suspects  SWIM confirms dead
#  0.05          1945             10                   0
#  0.10          3757            166                   2
#  0.20          7052           1502                  72

dead_net = ProbeNet(random.Random(5), 0.10, dead={1})
verdicts = []
for _ in range(1000):
    v = swim_verdict(dead_net, 0, 1, members)
    verdicts.append(suspicion_outcome(dead_net, 0, 1, members) if v == "suspect" else v)
# probes of a really crashed node that end in 'dead': 1000 of 1000

for loss in (0.05, 0.10, 0.20):
    single = 1 - (1 - loss) ** 2
    indirect_ok = (1 - loss) ** 4
    swim = single * (1 - indirect_ok) ** 3
    print(f"{loss:.2f} predicted single {single * 20000:.0f}, predicted suspects {swim * 20000:.0f}")
# 0.05 predicted single 1950, predicted suspects 12
# 0.10 predicted single 3800, predicted suspects 155
# 0.20 predicted single 7200, predicted suspects 1482

for k in (0, 1, 2, 3, 5):
    net = ProbeNet(random.Random(5), 0.20)
    suspects = 0
    for _ in range(20000):
        if k == 0:
            suspects += not net.ping(0, 1)                         # k = 0 is the single-probe detector
        else:
            suspects += swim_verdict(net, 0, 1, members, k=k) == "suspect"
    predicted = (1 - 0.8 ** 2) * (1 - 0.8 ** 4) ** k * 20000
    print(f"{k:>3} {suspects:>15} {predicted:>10.0f} {net.messages / 20000:>15.2f}")
#   k  suspects (sim)  predicted  messages/probe
#   0            7052       7200            1.80
#   1            4219       4251            2.86
#   2            2421       2510            3.47
#   3            1502       1482            3.84
#   5             528        516            4.19

def first_probe_round(n, seed, probes=1):
    """Rounds until at least one of the other n-1 members picks the crashed node 0 as a probe target."""
    rng = random.Random(seed)
    rounds = 0
    while True:
        rounds += 1
        if any(rng.randrange(n - 1) == 0 for _ in range((n - 1) * probes)):
            return rounds

for n in (10, 100, 1000):
    avg = sum(first_probe_round(n, s) for s in range(2000)) / 2000
    print(f"N={n:>4}: crashed node first probed after {avg:.2f} rounds on average")
# N=  10: crashed node first probed after 1.53 rounds on average
# N= 100: crashed node first probed after 1.59 rounds on average
# N=1000: crashed node first probed after 1.59 rounds on average
# theory for large N: 1 / (1 - 1/e) = 1.58

def overrides(new, old):
    """True if the update `new` replaces `old`. Updates are (state, incarnation) with state in alive/suspect/dead."""
    new_state, new_inc = new
    old_state, old_inc = old
    if old_state == "dead":
        return False
    if new_state == "dead":
        return True
    if new_state == "alive":
        return new_inc > old_inc
    return new_inc > old_inc or (new_inc == old_inc and old_state == "alive")     # new_state == "suspect"

cases = [(("suspect", 0), ("alive", 0)), (("alive", 0), ("suspect", 0)), (("alive", 1), ("suspect", 0)),
         (("suspect", 0), ("suspect", 0)), (("dead", 0), ("alive", 5)), (("alive", 9), ("dead", 0)),
         (("suspect", 1), ("alive", 2))]
for new, old in cases:
    print(f"{new!s:>18} over {old!s:<18} -> {overrides(new, old)}")
#   ('suspect', 0) over ('alive', 0)       -> True
#     ('alive', 0) over ('suspect', 0)     -> False
#     ('alive', 1) over ('suspect', 0)     -> True
#   ('suspect', 0) over ('suspect', 0)     -> False
#     ('dead', 0) over ('alive', 5)        -> True
#     ('alive', 9) over ('dead', 0)        -> False
#   ('suspect', 1) over ('alive', 2)       -> False

def suspicion_race(n, limit, rng, refute=True, accuser=1, target=0, rounds_max=200):
    """A healthy target is falsely suspected by `accuser` in round 0. Returns {member: round it learned
    'suspect'} and {member: round it learned the target's refutation}."""
    left = {"suspect": {accuser: limit}, "alive": {}}
    learned = {"suspect": {accuser: 0}, "alive": {}}
    for rnd in range(1, rounds_max + 1):
        snap = {u: dict(d) for u, d in left.items()}
        got = {"suspect": set(), "alive": set()}
        for i in range(n):
            j = rng.randrange(n)
            if j == i:
                continue
            for u in ("suspect", "alive"):
                if snap[u].get(i, 0) > 0:                  # the ping from i carries the update
                    left[u][i] -= 1
                    got[u].add(j)
                if snap[u].get(j, 0) > 0:                  # the ack from j carries it back
                    left[u][j] -= 1
                    got[u].add(i)
        for u in ("suspect", "alive"):
            for k in sorted(got[u]):
                if k not in learned[u]:
                    learned[u][k] = rnd
                    left[u][k] = limit
        if refute and target in learned["suspect"] and not learned["alive"]:
            learned["alive"][target] = learned["suspect"][target]     # the target hears it and refutes at once
            left["alive"][target] = limit
        if not any(v > 0 for d in left.values() for v in d.values()):
            break
    return learned["suspect"], learned["alive"]

def wrong_confirmations(n, timeout, refute, trials=200, c=3):
    limit = math.ceil(c * math.log2(n + 1))
    runs_with_any, total = 0, 0
    for t in range(trials):
        suspected, refuted = suspicion_race(n, limit, random.Random(300 + t), refute=refute)
        confirmers = [m for m, round_heard in suspected.items()
                      if m != 0 and (not refute or refuted.get(m, 10**9) > round_heard + timeout)]
        runs_with_any += bool(confirmers)
        total += len(confirmers)
    return runs_with_any / trials, total / trials / n

for timeout in (0, 2, 4, 6, 8, 10, 12):
    on, off = wrong_confirmations(100, timeout, True), wrong_confirmations(100, timeout, False)
    print(f"{timeout:>8} {on[0]:>26.0%} {on[1]:>19.1%} {off[0]:>16.0%}")
# timeout  runs with a wrong confirm  members confirming  (no refutation)
#       0                       100%               95.6%             100%
#       2                       100%               80.9%             100%
#       4                       100%               46.0%             100%
#       6                        96%               13.7%             100%
#       8                        64%                2.2%             100%
#      10                        16%                0.2%             100%
#      12                         0%                0.0%             100%

def piggyback(n, c, rng, origin=0, rounds_max=200):
    """One update piggybacked on ping/ack traffic. Each node transmits it at most `limit` times.
    Returns (rounds until every node knows it or None, fraction informed at the end, total transmissions)."""
    limit = math.ceil(c * math.log2(n + 1))
    left = {origin: limit}
    informed = {origin}
    sent = 0
    for rnd in range(1, rounds_max + 1):
        snapshot = dict(left)
        learned = set()
        for i in range(n):
            j = rng.randrange(n)                          # i pings a random member
            if j == i:
                continue
            if snapshot.get(i, 0) > 0:                    # the ping carries the update
                sent += 1
                left[i] -= 1
                learned.add(j)
            if snapshot.get(j, 0) > 0:                    # the ack carries it back
                sent += 1
                left[j] -= 1
                learned.add(i)
        for k in sorted(learned - informed):
            informed.add(k)
            left[k] = limit
        if len(informed) == n:
            return rnd, 1.0, sent
        if not any(v > 0 for v in left.values()):
            return None, len(informed) / n, sent
    return None, len(informed) / n, sent

for n in (100, 1000):
    for c in (0.5, 1, 2, 3):
        results = [piggyback(n, c, random.Random(50 + t)) for t in range(30)]
        done = [r for r in results if r[0] is not None]
        print(f"{n:>5} {c:>4} {math.ceil(c * math.log2(n + 1)):>6} {len(done):>9}/30 "
              f"{sum(r[0] for r in done) / len(done):>11.1f} {sum(r[2] for r in results) / 30 / n:>10.1f}")
#     N    c  limit  all informed  avg rounds  msgs/node
#   100  0.5      4        24/30         7.6        4.3
#   100    1      7        30/30         6.8        4.5
#   100    2     14        30/30         6.6        4.5
#   100    3     20        30/30         6.6        4.5
#  1000  0.5      5        10/30        10.6        5.6
#  1000    1     10        30/30         9.5        5.8
#  1000    2     20        30/30         9.3        5.5
#  1000    3     30        30/30         9.2        5.5
```

</details>

1. **Predict suspicion.** For `k = 3` and loss `p`, write the formula for the probability that a healthy target is suspected in one protocol period and evaluate it for `p = 0.05, 0.10, 0.20` over 20,000 probes.
2. **Choose k.** At 20% loss, what is the smallest `k` for which the predicted suspicion rate drops below 1%? What would you worry about when using that many helpers?
3. **Read the precedence rules.** A node is currently `suspect` at incarnation 3. Which update clears the suspicion: `alive(3)`, `alive(4)` or `suspect(4)`? Check with `overrides`.
4. **Grace period.** In the race table, which timeouts keep the chance of a wrongful confirmation below 20% of runs? Run the simulation for timeouts 9 and 11 to refine your answer.
5. **Probe more often.** Predict the expected rounds until a crashed node is first probed if every member probes **two** random members per period, then measure.
6. **Update retirement.** For 1,000 members, how does the piggybacking retire limit affect coverage? Test `c = 0.25` and `c = 0.75` and report the fraction of runs that informed everyone.

<details>
<summary>Solutions</summary>

1. A single ping fails with `1 - (1-p)^2`; each helper path fails with `1 - (1-p)^4`; the target is suspected if the ping and all three paths fail:

```python no-run
for loss in (0.05, 0.10, 0.20):
    suspect = (1 - (1 - loss) ** 2) * (1 - (1 - loss) ** 4) ** 3
    print(f"{loss:.2f} {suspect * 20000:.0f}")
# 0.05 12
# 0.10 155
# 0.20 1482
```

   (The simulation read 10, 166 and 1502.)

2. Search for the smallest `k`:

```python no-run
k = 1
while (1 - 0.8 ** 2) * (1 - 0.8 ** 4) ** k >= 0.01:
    k += 1
print(k, round((1 - 0.8 ** 2) * (1 - 0.8 ** 4) ** k, 4))
# 7 0.009
```

   `k = 7` gives about 0.9%. The worries: more messages per failed probe (each helper costs up to four), helpers that share a failure domain with the prober (so the paths are not independent and the formula is optimistic), and more load exactly when the network is already lossy. A short grace period plus a modest `k` is usually the better balance.

3. Only `alive(4)`:

```python no-run
for update in (("alive", 3), ("alive", 4), ("suspect", 4)):
    print(update, overrides(update, ("suspect", 3)))
# ('alive', 3) False
# ('alive', 4) True
# ('suspect', 4) True
```

   `suspect(4)` also overrides, but it makes things worse, not better. The node must bump its incarnation **above** the suspicion's.

4. From the table, timeouts 10 (16% of runs) and 12 (0%) are below 20%. Refine:

```python no-run
for timeout in (9, 11):
    on = wrong_confirmations(100, timeout, True)
    print(f"timeout {timeout}: {on[0]:.0%} of runs, {on[1]:.1%} of members")
# timeout 9: 38% of runs, 0.7% of members
# timeout 11: 4% of runs, 0.0% of members
```

   Timeout 9 gives 38%, so 10 is the smallest value in the table below 20%. In practice add margin, since real networks have delays and losses this model leaves out.

5. The chance nobody picks the node in one round falls from `e^-1` to `e^-2`, so the expectation is `1 / (1 - e^-2)`, about 1.16 rounds:

```python no-run
avg = sum(first_probe_round(1000, s, probes=2) for s in range(2000)) / 2000
print(f"{avg:.2f} vs {1 / (1 - math.exp(-2)):.2f}")
# 1.16 vs 1.16
```

   Detection starts sooner (1.16 against 1.59 rounds) at double the probe traffic.

6. Test the two smaller values:

```python no-run
for c in (0.25, 0.75):
    results = [piggyback(1000, c, random.Random(50 + t)) for t in range(30)]
    done = sum(r[0] is not None for r in results)
    print(c, math.ceil(c * math.log2(1001)), f"{done}/30", round(sum(r[1] for r in results) / 30, 3))
# 0.25 3 0/30 0.983
# 0.75 8 29/30 1.0
```

   With a limit of 3 transmissions no run informed everyone (about 98% coverage). A limit of 8 almost always did (29 of 30), and 10 (`c = 1`) always did. The lesson: set the retire count with margin above `log2 N`.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Heartbeats, Timeouts and the Phi Accrual Detector](01-heartbeats-and-phi-accrual.md) · [SWIM](02-swim-and-indirect-probing.md)
