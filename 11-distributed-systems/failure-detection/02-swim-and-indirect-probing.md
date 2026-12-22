# SWIM: Indirect Probing, Suspicion and Piggybacked Gossip

**Prerequisites:** [Failures, time and clocks](../foundations/01-failures-time-and-clocks.md), the [concept page](README.md). The [heartbeats and phi accrual lesson](01-heartbeats-and-phi-accrual.md) is helpful (it explains why timeouts are guesses) but this page is self-contained. **You will learn:** why a single observer's point of view is not enough, the **SWIM** protocol (ping, **ping-req**, **suspect**, **confirm**) and how much it cuts false positives, the maths that predicts the numbers, why SWIM's load per node does not grow with the cluster, how **incarnation numbers** let a falsely accused node refute a suspicion, and how the verdicts spread by **piggybacking** on the probe traffic. Everything is simulated with seeded randomness.

## 1. In plain words

Suppose you ring a friend and get no answer. Is the friend away, or is **your phone** the problem? A sensible person does not conclude "my friend has vanished". They ask two or three mutual friends: "can you reach them?" If anyone gets through, the friend is fine and **your own line** was at fault. If nobody can reach them, you still do not call the police at once: you say "I am worried about Sam" and give Sam some time to turn up and say "I am fine, my phone broke".

That is **SWIM** (Scalable Weakly-consistent Infection-style process group Membership protocol, by Das, Gupta and Motivala, 2002). It improves on "one monitor, one timeout" in three ways:

1. **Indirect probes:** before giving up on a node, ask `k` other members to try, over **independent network paths**.
2. **Suspicion:** a node nobody can reach is only **suspected** at first, and gets a grace period in which it can say "I am alive".
3. **Piggybacking:** the news (suspect, alive, dead, joined) rides on the probe messages themselves, so no extra gossip traffic is needed.

And it keeps the per-node load **constant** however large the cluster is: each node probes one random member per period.

## 2. The protocol in four steps

Each node `A`, once per **protocol period**:

1. Picks a random member `T` and sends a **ping**. If `T` replies with an **ack**, done: `T` is alive.
2. If no ack arrives in time, `A` picks `k` other members and sends each a **ping-req**: "please ping `T` for me and tell me what happened". Their pings take different network paths from `A`'s.
3. If **any** helper reports an ack, `T` is alive (and `A`'s own link to `T` was the problem). If none do, `A` marks `T` as **suspect** and spreads that fact.
4. A suspect has a grace period (the **suspicion timeout**) in which it can **refute**: it learns it is suspected and announces "I am alive" with a higher **incarnation number**. If no refutation arrives before the timeout, the suspicion becomes **confirmed dead** and `T` is removed from the membership.

```text
   A --ping--> T          (no ack)
   A --ping-req--> H1 --ping--> T      H1 --ack--> A    => alive
   A --ping-req--> H2 --ping--> T      (no ack)
   A --ping-req--> H3 --ping--> T      (no ack)
   if all fail:  A marks T "suspect" and the news spreads;
                 T refutes (alive, higher incarnation)  or  the timer expires => "dead"
```

## 3. Single probe versus SWIM

The simulation compares a **single-probe detector** (one ping; one lost packet means "dead") with SWIM's ping, ping-req and suspect-then-confirm. A healthy target is probed 20,000 times while each message is lost independently with the stated probability. The network object counts every message it carries, which we use shortly.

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
print("healthy target, 20000 probes. Wrong verdicts out of 20000:")
print(f"{'loss':>5} {'single probe':>13} {'SWIM suspects':>14} {'SWIM confirms dead':>19}")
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
print("probes of a really crashed node that end in 'dead':", verdicts.count("dead"), "of 1000")
# probes of a really crashed node that end in 'dead': 1000 of 1000
```

With 10% message loss the single-probe detector wrongly condemns a healthy node in 3,757 of 20,000 probes (about 19%: exactly the chance that at least one of two messages is lost). SWIM's indirect probes cut that to 166 *suspicions*, and the suspicion stage brings the wrong *confirmed* verdicts down to 2. A node that really is dead is still caught every time (1000 of 1000). The cost is a little extra latency (the suspect stage takes a few more rounds) and a few extra messages, measured in section 5.

## 4. Predicting the numbers

The simulation is not magic; a short calculation reproduces it. Let `p` be the loss probability.

- A single ping needs two messages (request and reply) to arrive, so it fails with probability `1 - (1-p)^2`.
- A ping-req through one helper needs **four** messages to arrive (request to the helper, the helper's ping, the target's ack, the helper's report back), so it succeeds with `(1-p)^4`.
- All `k` helpers fail with `(1 - (1-p)^4)^k`.
- A healthy target is **suspected** only if the direct ping failed **and** all helpers failed.

```python
for loss in (0.05, 0.10, 0.20):
    single = 1 - (1 - loss) ** 2
    indirect_ok = (1 - loss) ** 4
    swim = single * (1 - indirect_ok) ** 3
    print(f"{loss:.2f} predicted single {single * 20000:.0f}, predicted suspects {swim * 20000:.0f}")
# 0.05 predicted single 1950, predicted suspects 12
# 0.10 predicted single 3800, predicted suspects 155
# 0.20 predicted single 7200, predicted suspects 1482
```

Against the simulation: 1950 vs 1945 and 12 vs 10 at 5% loss; 3800 vs 3757 and 155 vs 166 at 10%; 7200 vs 7052 and 1482 vs 1502 at 20%. Close agreement, so we can use the formula to choose `k`.

### How many helpers, and what do they cost?

```python
print(f"{'k':>3} {'suspects (sim)':>15} {'predicted':>10} {'messages/probe':>15}")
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
```

Each extra helper multiplies the suspicion rate by about `0.59` (the chance a helper path fails at 20% loss), while the **average** number of messages per probe grows slowly (1.80 to 4.19), because helpers are only asked in the unusual case when the direct ping fails. Most probes still cost two messages. Real implementations use a small `k` (memberlist's LAN default is 3) and rely on the suspicion stage for the rest.

## 5. Why the load per node stays constant

In each protocol period every node probes **one** random member, regardless of cluster size. So each node sends about one ping and receives about one ping per period. What changes with `N` is **how soon some member probes a particular crashed node**:

```python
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
print(f"theory for large N: 1 / (1 - 1/e) = {1 / (1 - math.exp(-1)):.2f}")
# N=  10: crashed node first probed after 1.53 rounds on average
# N= 100: crashed node first probed after 1.59 rounds on average
# N=1000: crashed node first probed after 1.59 rounds on average
# theory for large N: 1 / (1 - 1/e) = 1.58
```

In one round the chance that nobody picks a given node is `(1 - 1/(N-1))^(N-1)`, about `1/e = 37%`, so the chance that **someone** does is about 63% and the expected wait is about 1.58 rounds, **independent of the cluster size**. A crash is first noticed within about two protocol periods whether the cluster has 10 nodes or 1,000, and each node still sends a constant number of messages. The extra stages (ping-req, suspicion timeout) add a bounded number of further periods. Probing two members per period cuts the expectation to about 1.16 rounds at double the probe traffic (practice question 5).

Compare with an all-to-all heartbeat design, where every node heartbeats every other and the load per node grows with `N`, so total traffic grows with `N^2`.

## 6. Suspicion, incarnation numbers and refutation

A suspicion is a rumour about a node, and the node should get the chance to answer it. Each member has an **incarnation number**, a counter that **only that member may increase**. Updates about a member carry `(state, incarnation)` and obey precedence rules (the version below follows the SWIM paper's rules as generally described; real implementations differ in details):

- `dead` overrides everything (until the node rejoins with a higher incarnation).
- `alive(i)` overrides `suspect(j)` only if `i > j`: a member can clear a suspicion only by bumping its incarnation **above** the suspicion's.
- `suspect(i)` overrides `alive(j)` if `i >= j`, and overrides `suspect(j)` only if `i > j`.

```python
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
```

Why the asymmetry? A stale `alive(0)` must not erase a fresh `suspect(0)` (otherwise old good news would hide new bad news), and an accused node must bump its counter to prove its reply is *newer* than the accusation. A node that hears it is suspected at incarnation `i` replies `alive(i+1)`.

### How long should the grace period be?

The suspicion timeout is a race: the refutation has to travel from the accused node to every member before the member's timer runs out. The simulation below falsely accuses a healthy node in a 100-member cluster. The `suspect` update and the target's `alive(incarnation+1)` refutation both spread by piggybacking (section 7 explains the mechanism; the limit of 20 transmissions per update corresponds to `3 * log2(101)`, rounded up). Each member that hears the suspicion starts a timer of `timeout` rounds; it confirms the node dead if the refutation has not reached it by then. We count how often at least one member wrongly confirms it.

```python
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

print(f"{'timeout':>8} {'runs with a wrong confirm':>26} {'members confirming':>19} {'(no refutation)':>16}")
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
```

Reading the table (rounds are protocol periods):

- With **no refutation** every member that hears the suspicion eventually confirms: suspicion alone is as bad as a timeout.
- With refutation and **timeout 0** (confirm immediately) refutation is useless, as expected.
- The wrong-confirmation rate falls steeply as the grace period grows: 46% of members at 4 rounds, 2% at 8, and none in 200 runs at 12. The grace period must cover the time for the accusation to reach the target **plus** the time for the refutation to come back to everyone, which grows with `log N`. This is why real implementations scale the suspicion timeout with the logarithm of the cluster size (hedged: check the documentation of the library you use for the exact formula).
- The price of a long grace period is the same as for any timeout: a really dead node stays "suspect" (still being routed around, but not yet removed) for that long.

One wrong confirmation is expensive, because `dead` overrides everything at the same incarnation: a falsely buried node has to **rejoin** with a higher incarnation. This asymmetry is deliberate and is why the confirmation step is guarded by a long grace period.

## 7. Piggybacked dissemination

SWIM does not send separate "membership update" messages. It attaches a few recent updates to the **ping, ping-req and ack** messages it is already sending. A node keeps a small buffer of recent updates and attaches them to outgoing messages, retiring each update after it has been transmitted a limited number of times, about `c * log2 N` (the paper bounds this by a multiple of log N; `c` is a tuning constant).

```python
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

print(f"{'N':>5} {'c':>4} {'limit':>6} {'all informed':>13} {'avg rounds':>11} {'msgs/node':>10}")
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

Observations:

- With `c = 1` or more, every one of 30 runs informed every node, in about 7 rounds for 100 members and 9 to 10 for 1,000: the familiar **logarithmic** spread of [gossip](../gossip-and-membership/01-epidemic-gossip.md), obtained **for free** on traffic that was flowing anyway.
- With `c = 0.5` the update is retired too early: only 10 of 30 runs reached all 1,000 nodes (nearly everyone hears the update even then, but the few that do not keep believing the old story).
- Raising `c` beyond what is needed buys little: the total messages per node stay near 5, because an update stops being transmitted once its counter runs out and most contacts find the peer already informed.

Piggybacking also makes **ordering** matter: the same update may arrive several times, in any order, so the precedence rules of section 6 (not arrival order) decide which news wins.

## 8. What changes in real systems

| Toy | Real system |
|---|---|
| Loss is independent per message | Losses are correlated (a rack, a link, a busy host). Indirect probes via **different racks or zones** help most |
| Fixed `k` and fixed timeout | Probe timeouts adapt to measured round-trip times; suspicion timeouts scale with `log N` |
| A node is healthy or crashed | A node can be **slow** (overloaded, long GC pause). Extensions such as the Lifeguard work from HashiCorp make a node doubt its own health and be more patient when it is itself slow (hedged: details vary by version) |
| Refutation works instantly | The accused node must receive the suspicion first, which depends on gossip reaching it |
| Message budget unlimited | UDP packet size limits how many updates can be piggybacked; a larger anti-entropy exchange over TCP is occasionally used to resynchronise whole views |
| Anyone can say anything | Authentication and encryption of gossip traffic, so a bad actor cannot declare nodes dead |

SWIM-style protocols appear in **HashiCorp's memberlist and Serf**, which underlie **Consul**'s membership (hedged: the consensus servers of Consul use Raft separately), and in several other systems. Cassandra uses gossip with a **phi accrual** detector instead; see the [previous lesson](01-heartbeats-and-phi-accrual.md). Both ideas compose: phi-like adaptive timing for the ping timeout, SWIM-style structure around it.

## 9. Common mistakes

- Declaring a node dead from a single probe over a single path. One lost packet or one bad link should never evict a node.
- Asking helpers that share the **same bottleneck** (the same switch, the same zone) as the prober: the "independent" paths fail together.
- Skipping the suspect state and confirming immediately: the refutation feature is then wasted.
- Making the suspicion timeout shorter than the dissemination time. The accused node cannot refute in time, and the cluster buries a healthy member.
- Letting anyone but the node itself raise its incarnation, so a stale or forged update can override fresh news.
- Treating arrival order as precedence. Updates arrive duplicated and out of order; compare `(incarnation, state)`.
- Retiring updates after too few transmissions, leaving a few nodes with a stale view.
- Evicting and re-replicating at the first suspicion: suspect should only reduce routing to the node; data movement waits for confirmation.

## 10. Two real-world examples

**Example 1: A flaky top-of-rack switch** (an illustrative scenario). One rack's uplink starts dropping a fifth of its packets. In a single-probe design, members elsewhere repeatedly declare healthy rack members dead, and the cluster churns. With SWIM, a probe that fails over the bad link is retried through helpers on other racks and succeeds; the few nodes that stay unreachable are first suspected, and since the nodes themselves are fine, their refutations come through. Operators see a rise in "suspect" events (a useful alert pointing at the rack) instead of an eviction storm.

**Example 2: A node that is paused, not dead** (an illustrative scenario). A service with a large heap stops for a few seconds in a garbage-collection pause. Probes find no answer, helpers find none, the node is marked suspect. When the pause ends it sees the suspicion, raises its incarnation and announces it is alive, all before the grace period ends. Nothing is evicted and no data moved. Had the pause outlasted the grace period, the node would have been confirmed dead and would have to rejoin: that is the intended trade-off, and a reason to size the grace period above the longest pause you accept.

(Both are illustrative composites of well-known patterns, not accounts of one specific company.)

## 11. Practice

1. **Predict suspicion.** For `k = 3` and loss `p`, write the formula for the probability that a healthy target is suspected in one protocol period and evaluate it for `p = 0.05, 0.10, 0.20` over 20,000 probes.
2. **Choose k.** At 20% loss, what is the smallest `k` for which the predicted suspicion rate drops below 1%? What would you worry about when using that many helpers?
3. **Read the precedence rules.** A node is currently `suspect` at incarnation 3. Which update clears the suspicion: `alive(3)`, `alive(4)` or `suspect(4)`? Check with `overrides`.
4. **Grace period.** In the race table, which timeouts keep the chance of a wrongful confirmation below 20% of runs? Run the simulation for timeouts 9 and 11 to refine your answer.
5. **Probe more often.** Predict the expected rounds until a crashed node is first probed if every member probes **two** random members per period, then measure.
6. **Update retirement.** For 1,000 members, how does the piggybacking retire limit affect coverage? Test `c = 0.25` and `c = 0.75` and report the fraction of runs that informed everyone.

<details>
<summary>Solutions</summary>

1. A single ping fails with `1 - (1-p)^2`; each helper path fails with `1 - (1-p)^4`; the target is suspected if the ping and all three paths fail:

```python
for loss in (0.05, 0.10, 0.20):
    suspect = (1 - (1 - loss) ** 2) * (1 - (1 - loss) ** 4) ** 3
    print(f"{loss:.2f} {suspect * 20000:.0f}")
# 0.05 12
# 0.10 155
# 0.20 1482
```

   (The simulation read 10, 166 and 1502.)

2. Search for the smallest `k`:

```python
k = 1
while (1 - 0.8 ** 2) * (1 - 0.8 ** 4) ** k >= 0.01:
    k += 1
print(k, round((1 - 0.8 ** 2) * (1 - 0.8 ** 4) ** k, 4))
# 7 0.009
```

   `k = 7` gives about 0.9%. The worries: more messages per failed probe (each helper costs up to four), helpers that share a failure domain with the prober (so the paths are not independent and the formula is optimistic), and more load exactly when the network is already lossy. A short grace period plus a modest `k` is usually the better balance.

3. Only `alive(4)`:

```python
for update in (("alive", 3), ("alive", 4), ("suspect", 4)):
    print(update, overrides(update, ("suspect", 3)))
# ('alive', 3) False
# ('alive', 4) True
# ('suspect', 4) True
```

   `suspect(4)` also overrides, but it makes things worse, not better. The node must bump its incarnation **above** the suspicion's.

4. From the table, timeouts 10 (16% of runs) and 12 (0%) are below 20%. Refine:

```python
for timeout in (9, 11):
    on = wrong_confirmations(100, timeout, True)
    print(f"timeout {timeout}: {on[0]:.0%} of runs, {on[1]:.1%} of members")
# timeout 9: 38% of runs, 0.7% of members
# timeout 11: 4% of runs, 0.0% of members
```

   Timeout 9 gives 38%, so 10 is the smallest value in the table below 20%. In practice add margin, since real networks have delays and losses this model leaves out.

5. The chance nobody picks the node in one round falls from `e^-1` to `e^-2`, so the expectation is `1 / (1 - e^-2)`, about 1.16 rounds:

```python
avg = sum(first_probe_round(1000, s, probes=2) for s in range(2000)) / 2000
print(f"{avg:.2f} vs {1 / (1 - math.exp(-2)):.2f}")
# 1.16 vs 1.16
```

   Detection starts sooner (1.16 against 1.59 rounds) at double the probe traffic.

6. Test the two smaller values:

```python
for c in (0.25, 0.75):
    results = [piggyback(1000, c, random.Random(50 + t)) for t in range(30)]
    done = sum(r[0] is not None for r in results)
    print(c, math.ceil(c * math.log2(1001)), f"{done}/30", round(sum(r[1] for r in results) / 30, 3))
# 0.25 3 0/30 0.983
# 0.75 8 29/30 1.0
```

   With a limit of 3 transmissions no run informed everyone (about 98% coverage). A limit of 8 almost always did (29 of 30), and 10 (`c = 1`) always did. The lesson: set the retire count with margin above `log2 N`.

</details>

## 12. Check yourself

1. What is wrong with declaring a node dead after one failed ping over one path?
2. List SWIM's steps from the first ping to the verdict.
3. Why does an indirect probe via a helper need four messages to succeed, and what does that do to the failure probability?
4. Why does SWIM's load per node not grow with the cluster size, and how soon is a crashed node first probed?
5. What is an incarnation number, who may change it, and how does it let a falsely suspected node recover?
6. Why does `suspect(i)` override `alive(i)` but `alive(i)` not override `suspect(i)`?
7. How does piggybacking disseminate updates, and what happens if the retire count is too small?
8. What determines how long the suspicion timeout should be, and what does a longer one cost?

<details>
<summary>Answers</summary>

1. The failure may be the prober's own link or one lost packet, not the target's crash. At 10% loss about 19% of probes of a healthy node fail (two messages must both arrive), so healthy nodes would be evicted constantly.
2. Ping a random member; if no ack, ask `k` helpers to ping-req it; if any helper gets an ack, the node is alive; if none, mark it suspect and spread that; confirm dead if no refutation arrives before the suspicion timeout.
3. Request to the helper, the helper's ping, the target's ack, and the helper's report back must all arrive: `(1-p)^4`. A path therefore fails more often than a direct ping, but several independent helpers together fail much less often (`(1 - (1-p)^4)^k`).
4. Each node probes one member per period, whatever `N` is. The chance some member probes a given node in a round is about `1 - 1/e`, so a crashed node is first probed after about 1.6 rounds on average at any size.
5. A counter owned by the member itself that increases only by its own action. A suspected member that hears the accusation announces `alive` with an incarnation above the suspicion's, which overrides it everywhere.
6. A stale "alive" must not hide fresh bad news, so equal-incarnation `suspect` wins over `alive`. Only the node itself can issue a higher incarnation, which is the proof that its "alive" is newer than the accusation.
7. Each update is attached to the pings and acks already being sent and retired after about `c * log2 N` transmissions, giving a logarithmic spread at no extra messages. If the count is too small the update is retired before reaching everyone and some nodes keep a stale view.
8. It must cover the time for the accusation to reach the node plus the time for the refutation to reach every member (about `log N` rounds), and the longest pause you want to tolerate. A longer timeout means a really dead node stays suspect, and in the cluster's routing, for longer.

</details>

[Back to Distributed Systems](../README.md)
