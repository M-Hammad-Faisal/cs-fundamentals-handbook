# Epidemic Gossip: Spreading News Without a Coordinator

**Prerequisites:** [Failures, time and clocks](../foundations/01-failures-time-and-clocks.md), [replication and sharding](../replication-sharding/01-replication-and-sharding.md) (helpful), the [concept page](README.md). **You will learn:** how information spreads through a cluster when every node only talks to one random peer per round: the three styles (**push, pull, push-pull**), why the time to reach everyone grows like **log N**, how gossip behaves under **message loss, crashed nodes and higher fanout**, the **rumour-mongering stop rule** (when a node should stop telling a story), and the cost in messages. Everything is simulated with seeded randomness, so every number below is exactly repeatable.

## 1. In plain words

Picture a village of 1,000 people with no town crier and no phone exchange. Someone hears news. Every evening each person who knows it tells one randomly chosen neighbour. Within about ten evenings everybody knows. Nobody was in charge, so nobody was a single point of failure, and the news still gets through when some people are away or some conversations are cut short.

That is **gossip** (also called an **epidemic protocol**, because the maths is the same as a disease spreading). It is used in clusters to spread small facts: "node 7 joined", "node 3 looks dead", "the schema changed", "node 5 currently holds 40% load".

The properties that make it popular:

| Property | Why it matters |
|---|---|
| **No coordinator** | No machine whose crash stops the news |
| **Constant work per node** | Each node sends a fixed number of messages per round, however big the cluster is |
| **Log-time spread** | 10 times more nodes costs only a few more rounds |
| **Robust** | Lost messages and crashed peers only waste attempts; other attempts succeed |
| **Eventual only** | Nobody is told when everyone knows, and for a short while views differ |

## 2. The three styles

In each **round** every node picks one random peer and they exchange information. What is exchanged defines the style:

- **Push:** an informed node tells its peer. Fast at the start, slow at the end (the last few uninformed nodes are rarely picked by anyone).
- **Pull:** a node asks its peer "anything new?". Slow at the start, fast at the end (when most peers know, a random pick almost always finds news).
- **Push-pull:** both at once. It combines the strengths of the two.

The simulation starts one rumour at node 0 and counts rounds until every live node knows it, averaged over seeded trials.

```python
import math, random

def spread(n, mode, rng, loss=0.0, dead=frozenset(), fanout=1):
    """Synchronous rounds. Node 0 knows the rumour. Returns rounds until every live node knows it."""
    informed = {0}
    live = [i for i in range(n) if i not in dead]
    target = len(live)
    rounds = 0
    while len(informed & set(live)) < target:
        rounds += 1
        new = set()
        for i in live:
            for _ in range(fanout):
                j = rng.randrange(n)
                if j == i or rng.random() < loss:
                    continue
                if mode in ("push", "push-pull") and i in informed and j not in dead:
                    new.add(j)
                if mode in ("pull", "push-pull") and j in informed and j not in dead:
                    new.add(i)
        informed |= new
        if rounds > 200:
            return None
    return rounds

def average_rounds(n, mode, trials=20, **kw):
    total = 0
    for t in range(trials):
        total += spread(n, mode, random.Random(1000 * n + t), **kw)
    return total / trials

print(f"{'N':>6} {'log2 N':>7} {'push':>6} {'pull':>6} {'push-pull':>10}")
for n in (10, 100, 1000, 10000):
    row = [average_rounds(n, m, trials=20 if n < 10000 else 5) for m in ("push", "pull", "push-pull")]
    print(f"{n:>6} {math.log2(n):>7.1f} {row[0]:>6.1f} {row[1]:>6.1f} {row[2]:>10.1f}")
#      N  log2 N   push   pull  push-pull
#     10     3.3    6.4    5.8        3.9
#    100     6.6   12.7    9.8        6.5
#   1000    10.0   18.1   13.9        9.2
#  10000    13.3   23.2   17.6       11.8
```

Read the table the way an engineer would: the cluster grew **1,000 times** (10 to 10,000 nodes) but the rounds only roughly tripled for push-pull (3.9 to 11.8). Each tenfold growth adds about the same number of rounds (push: +5.4, then +5.1; push-pull: +2.7, then +2.6). That constant step per multiplication is the signature of **logarithmic growth**.

### Watching the epidemic: the S-curve

Rounds-to-everyone hides the shape. The next block records the percentage of 1,000 nodes that know the rumour after each round, averaged over 10 seeded runs.

```python
def informed_curve(n, mode, seed):
    """Number of informed nodes after each round, until all n know."""
    rng = random.Random(seed)
    informed = {0}
    counts = [1]
    while len(informed) < n:
        new = set()
        for i in range(n):
            j = rng.randrange(n)
            if j == i:
                continue
            if mode in ("push", "push-pull") and i in informed:
                new.add(j)
            if mode in ("pull", "push-pull") and j in informed:
                new.add(i)
        informed |= new
        counts.append(len(informed))
    return counts

def mean_percent(n, mode, trials, rounds):
    totals = [0] * (rounds + 1)
    for t in range(trials):
        c = informed_curve(n, mode, 77 + t)
        for r in range(rounds + 1):
            totals[r] += c[r] if r < len(c) else n
    return [round(x / trials / n * 100, 1) for x in totals]

curves = {m: mean_percent(1000, m, 10, 14) for m in ("push", "pull", "push-pull")}
print(f"{'round':>5} {'push %':>7} {'pull %':>7} {'push-pull %':>12}")
for r in range(0, 15, 2):
    print(f"{r:>5} {curves['push'][r]:>7.1f} {curves['pull'][r]:>7.1f} {curves['push-pull'][r]:>12.1f}")
# round  push %  pull %  push-pull %
#     0     0.1     0.1          0.1
#     2     0.4     0.3          0.8
#     4     1.6     1.2          7.0
#     6     6.2     4.3         45.3
#     8    21.6    16.4         97.4
#    10    56.8    47.8        100.0
#    12    88.4    84.2        100.0
#    14    98.2    99.0        100.0
```

Three phases are visible. **Slow start:** with one informed node, almost nothing happens for a few rounds. **Explosion:** once a few dozen nodes know, the informed set roughly **doubles each round** (push: 0.4, 1.6, 6.2 and 21.6 per cent at rounds 2, 4, 6 and 8, about four times more every two rounds). **Slow tail:** the last few per cent take a while, because push needs the few uninformed nodes to be *picked*. Notice that pull is behind push at round 8 (16.4 against 21.6 per cent) but ahead at round 14 (99.0 against 98.2): when almost everyone knows, an uninformed node that asks a random peer nearly always finds news. Push-pull is far ahead of both, because every exchange can help in both directions.

A rough model explains the doubling. If `I` of `N` nodes are informed, each uninformed node is hit by at least one push with probability `1 - (1 - 1/(N-1))^I`, which is about `I/N` when `I` is small. So `I` grows by about `I` per round, which is doubling. Practice question 2 turns this into code.

## 3. Message loss, crashed nodes and fanout

```python
print("push-pull, N=1000, rounds to reach every live node")
for loss in (0.0, 0.2, 0.5, 0.8):
    print(f"  loss={loss:.1f}: {average_rounds(1000, 'push-pull', loss=loss):.1f}")
dead = frozenset(range(1, 101))            # 10% of the nodes crashed (node 0 is alive)
print(f"  10% crashed: {average_rounds(1000, 'push-pull', dead=dead):.1f}")
dead = frozenset(range(1, 501))
print(f"  50% crashed: {average_rounds(1000, 'push-pull', dead=dead):.1f}")
print(f"  fanout 3   : {average_rounds(1000, 'push-pull', fanout=3):.1f}")
# push-pull, N=1000, rounds to reach every live node
#   loss=0.0: 9.2
#   loss=0.2: 11.6
#   loss=0.5: 17.3
#   loss=0.8: 40.2
#   10% crashed: 10.2
#   50% crashed: 15.5
#   fanout 3   : 5.1
```

Gossip degrades gracefully:

- **Loss.** Losing 20% of messages costs about two extra rounds (9.2 to 11.6). Even 80% loss only slows the spread to about 40 rounds, because redundancy is built in: every node keeps trying, round after round.
- **Crashes.** A crashed node simply wastes the attempts that pick it. With 10% of the cluster dead the live nodes still all learn the news in 10.2 rounds; with half the cluster dead, 15.5.
- **Fanout.** Raising the **fanout** (peers contacted per round) shortens the time (5.1 rounds at fanout 3) but costs proportionally more messages.

One caveat about the crashed-nodes experiment: it measures how fast *live* nodes learn. It says nothing about the crashed nodes themselves, which will need to catch up when (if) they return. That repair job is **anti-entropy**, the subject of the [next lesson](02-anti-entropy-and-membership.md).

### What a round is in seconds

A **round** is a timer: each node wakes up every `T` seconds (a tuning choice: for example, memberlist's LAN default is 200 ms and Cassandra gossips every second) and gossips once. So the time for news to reach a cluster is about `rounds * T`. At `T = 1 s`, a 10,000-node cluster learns a rumour in about 12 s by the table above (11.8 rounds); at `T = 200 ms` it takes about 2.4 s. Per-node traffic stays constant: one exchange per round, whatever the cluster size.

## 4. When to stop talking: rumour mongering and the SIR rule

Pure push gossip as simulated above never stops: informed nodes keep telling the news forever, even after everybody knows. Real protocols need a **stop rule**, otherwise old news keeps consuming bandwidth.

The classic answer comes from epidemiology and was applied to replicated databases in the epidemic-algorithms work of Demers and colleagues in the late 1980s. Each node is in one of three states:

- **S (susceptible):** has not heard the rumour.
- **I (infective):** knows it and is actively spreading it ("hot").
- **R (removed):** knows it but has lost interest ("cold"): it no longer pushes it.

The rule: an infective node pushes the rumour to a random peer each round. If the peer **already knew it**, the sender loses interest with probability `1/k` (so on average it gives up after `k` wasted pushes). The parameter `k` trades coverage against traffic: a rumour can die out before reaching everyone, and the fraction of nodes that never hear it is the **residue**.

```python
def rumour_mongering(n, k, seed):
    """SIR rumour spreading with 'lose interest with probability 1/k when the peer already knew'.
    Returns (residue, messages per node, rounds)."""
    rng = random.Random(seed)
    state = ["S"] * n
    state[0] = "I"
    hot = [0]
    messages = rounds = 0
    while hot:
        rounds += 1
        still_hot = []
        for i in sorted(hot):
            j = rng.randrange(n)
            if j == i:
                still_hot.append(i)
                continue
            messages += 1
            if state[j] == "S":
                state[j] = "I"
                still_hot.extend((i, j))
            elif rng.random() < 1 / k:
                state[i] = "R"
            else:
                still_hot.append(i)
        hot = sorted(set(x for x in still_hot if state[x] == "I"))
    return state.count("S") / n, messages / n, rounds

def residue_theory(k):
    """Fixed point of s = exp(-(k+1)(1-s)): the expected fraction that never hears the rumour."""
    s = 0.5
    for _ in range(200):
        s = math.exp(-(k + 1) * (1 - s))
    return s

print(f"{'k':>2} {'residue (sim)':>14} {'residue (theory)':>17} {'msgs/node':>10} {'rounds':>7}")
for k in (1, 2, 3, 4, 5):
    runs = [rumour_mongering(1000, k, 100 + t) for t in range(20)]
    res = sum(r[0] for r in runs) / 20
    msgs = sum(r[1] for r in runs) / 20
    rnd = sum(r[2] for r in runs) / 20
    print(f"{k:>2} {res:>14.4f} {residue_theory(k):>17.4f} {msgs:>10.2f} {rnd:>7.1f}")
#  k  residue (sim)  residue (theory)  msgs/node  rounds
#  1         0.2044            0.2032       1.59    18.2
#  2         0.0588            0.0595       2.83    26.1
#  3         0.0192            0.0198       3.90    31.8
#  4         0.0061            0.0070       4.97    39.4
#  5         0.0024            0.0025       5.96    44.4
```

Read it as a dial. With `k = 1` a node gives up the first time it hits an informed peer: it is cheap (1.59 messages per node) but about **one node in five never hears the news**. Each increment of `k` cuts the residue by roughly a factor of three while adding about one message per node. At `k = 4` fewer than 1% of the nodes are missed, for about 5 messages per node. The simulated residue matches the textbook fixed point `s = exp(-(k+1)(1-s))` closely.

Two practical consequences:

1. **Rumour mongering alone is probabilistic.** A small residue always remains. That is exactly why real systems pair it with **anti-entropy**, a slower background exchange that sweeps up whatever the rumour missed. The two together give fast spread plus a guarantee of eventual agreement.
2. **Stopping can be by count or by age.** Some designs use "stop after the rumour has been seen `k` times"; others attach a **time-to-live** or a round counter and forget the rumour after `O(log N)` rounds. Both achieve the same aim: bounded traffic per rumour.

## 5. The cost side: messages versus speed

Faster is not free. With fanout `f`, a round sends about `N * f` messages, so the total is about `rounds * N * f`.

```python
print(f"{'fanout':>6} {'rounds':>7} {'total messages':>15}")
for fanout in (1, 2, 3, 5):
    r = average_rounds(1000, "push-pull", fanout=fanout)
    print(f"{fanout:>6} {r:>7.1f} {round(r * 1000 * fanout):>15}")
# fanout  rounds  total messages
#      1     9.2            9250
#      2     6.1           12200
#      3     5.1           15300
#      5     4.0           20000
```

Rounds fall from 9.2 to 4.0 but total messages more than double (9,250 to 20,000). Fanout 2 or 3 is a common compromise: most of the speed-up for a modest message cost. Fanout 1 is the cheapest, and the right choice if a few seconds of extra convergence do not matter. Note that the *per-round* load per node also rises with fanout, which matters more for bandwidth-limited links than the total does.

## 6. Many rumours cost almost the same as one

Real gossip carries many items. A node's single message to its peer can contain **everything new** (that is why we talk about exchanging *state*, not single rumours). Spreading 20 independent rumours from 20 different origins therefore takes barely longer than spreading one:

```python
def spread_many(n, rumours, rng):
    know = [set() for _ in range(n)]
    for r in range(rumours):
        know[r].add(r)                          # rumour r starts at node r
    rounds = 0
    while any(len(k) < rumours for k in know):
        rounds += 1
        snapshot = [set(k) for k in know]
        for i in range(n):
            j = rng.randrange(n)
            if j == i:
                continue
            know[i] |= snapshot[j]
            know[j] |= snapshot[i]
    return rounds

for rumours in (1, 5, 20):
    avg = sum(spread_many(1000, rumours, random.Random(900 + t)) for t in range(10)) / 10
    print(f"{rumours:>2} rumours: {avg:.1f} rounds until every node knows all of them")
#  1 rumours: 9.3 rounds until every node knows all of them
#  5 rumours: 9.7 rounds until every node knows all of them
# 20 rumours: 10.0 rounds until every node knows all of them
```

Twenty times the information cost 0.7 extra rounds, because the rumours travel together. What grows is the **message size**, not the number of rounds. This is why gossip systems cap the payload per message and prefer to send recent or high-priority items first.

## 7. What changes in real systems

| Toy simulation | Real system |
|---|---|
| Uniform random peer from all N nodes | Peers come from the node's own (possibly stale) membership list; some systems prefer nearby nodes to save cross-datacentre traffic |
| Synchronous rounds | Each node has its own timer; rounds overlap; timing is jittered so nodes do not synchronise |
| One bit of news | Versioned state per node or per key, merged with a rule (highest version wins) |
| Messages are lost independently | Losses are correlated: a whole rack or link goes away at once, which slows spread more than independent loss |
| All nodes honest | Gossip trusts what it hears: a wrong or malicious entry also spreads. Authentication and bounded merge rules matter |
| Perfect random choice | Random choice can repeatedly miss a node by bad luck; some designs add a deterministic sweep or round-robin to bound the worst case |

## 8. Common mistakes

- Assuming gossip tells you **when** everyone knows. It does not: it gives a probabilistic bound ("almost surely within a few `log N` rounds"), never a confirmation.
- Reading the average rounds as a guarantee. The table above is a mean over trials; an unlucky run takes longer, so set timeouts and alerts on the tail, not the mean.
- Leaving the gossip interval and fanout at defaults without checking convergence time against the cluster size and the staleness your application can tolerate.
- Using push only for the whole life of a rumour: the tail is slow. Push-pull (or pull late) is much faster to finish.
- Making rumours that never stop. Without a stop rule (count, age or probability) old news consumes bandwidth for ever.
- Gossiping facts that must be **exact**, such as "who holds the lock". Gossip converges eventually; it gives no instant, single answer. Use consensus for that.
- Forgetting the residue: a probabilistic stop rule leaves some nodes uninformed, so a repair mechanism is not optional.

## 9. Two real-world examples

**Example 1: Spreading "node X joined" through a large cluster** (an illustrative scenario). A cluster of a few thousand nodes needs every node to learn about a new member. A coordinator that notifies everyone would be a bottleneck and a single point of failure. With gossip each node mentions the news to a random peer every second. Within roughly a dozen rounds, as the table suggests for 10,000 nodes, almost every node has heard, and the per-node cost stayed at one small message per second throughout. If a handful of nodes were briefly unreachable, they catch up later through the slower repair exchange.

**Example 2: Sharing load statistics** (an illustrative scenario). A fleet of cache servers gossips "my current load" so each server can pick lightly loaded peers for forwarding. Exact numbers are not needed, and being a few seconds out of date is harmless, so a cheap push-pull exchange with a small payload fits well. Nobody would use the same mechanism to decide which server owns a payment account: a stale view there is harmful.

(Both are illustrative composites, not accounts of one specific company.)

## 10. Practice

1. **Expected rounds.** Compute `log2 N + ln N` for `N = 100, 1000, 10000` and compare with the simulated push-only rounds. Does the formula look right?
2. **Doubling model.** Write the expected-value recurrence for push gossip (`I` grows by the expected number of newly hit nodes each round) for `N = 1000` and print the expected informed count for rounds 0 to 12. Compare with the simulated push curve.
3. **Tune the fanout.** For `N = 1000` push-pull, measure rounds and total messages for fanout 1, 2, 3 and 5. Which would you choose and why?
4. **Choose a stop rule.** Using the rumour-mongering model, find the smallest `k` for which the theoretical residue drops below 1%, and say what it costs in messages per node.
5. **Extrapolate.** Push-pull needs about 2.6 more rounds per tenfold growth. Predict the rounds for `N = 100,000` from the 10,000-node result, then measure with 3 trials.
6. **Convert to seconds.** A cluster of 10,000 nodes gossips once per second with push-pull. How long until a rumour reaches everyone? How long if 20% of messages are lost (use the 1,000-node loss figures as a guide)?

<details>
<summary>Solutions</summary>

1. The formula is about 1 to 2 rounds below the simulation but has the right shape (about +5.6 rounds per tenfold growth):

```python
for n in (100, 1000, 10000):
    print(n, round(math.log2(n) + math.log(n), 1), round(average_rounds(n, "push", trials=10), 1))
# 100 11.2 12.8
# 1000 16.9 18.1
# 10000 22.5 23.7
```

   The asymptotic formula leaves out constant terms, which is why it is a little low at these sizes.

2. An uninformed node escapes all `I` pushes with probability `(1 - 1/(N-1))^I`, so it is hit with the complement:

```python
def expected_push(n, rounds):
    informed = 1.0
    out = [informed]
    for _ in range(rounds):
        p_hit = 1 - (1 - 1 / (n - 1)) ** informed
        informed = informed + (n - informed) * p_hit
        out.append(informed)
    return out

print([round(x) for x in expected_push(1000, 12)])
# [1, 2, 4, 8, 16, 31, 61, 117, 215, 367, 562, 751, 882]
print(informed_curve(1000, "push", 5)[:13])           # one simulated run for comparison
# [1, 2, 4, 8, 16, 32, 64, 120, 218, 371, 576, 770, 903]
```

   The model tracks the simulated run closely. It starts as pure doubling and bends over as the uninformed pool shrinks.

3. The table in section 5 answers it: rounds fall from 9.2 to 4.0 while messages rise from 9,250 to 20,000. Fanout 2 or 3 gives most of the speed for a modest cost; fanout 1 is the cheapest if a few extra seconds are fine.

4. Search `k` upward:

```python
k = 1
while residue_theory(k) >= 0.01:
    k += 1
print(k, round(residue_theory(k), 4))
# 4 0.007
```

   `k = 4` gives a theoretical residue of 0.7% (the simulation read 0.61%), at about 5 messages per node (4.97 in the table). `k = 3` still misses about 2%.

5. Adding about 2.6 rounds to the 10,000-node result of 11.8 predicts about 14.4; the measurement is close:

```python
print(round(average_rounds(100000, "push-pull", trials=3), 1))
# 14.3
```

   Ten times more nodes again cost only about 2.5 extra rounds.

6. About 12 seconds: 11.8 rounds at one second each. With 20% loss the 1,000-node figures show a factor of about `11.6 / 9.2 = 1.26`, so roughly 15 seconds for 10,000 nodes. Treat that as an estimate; the loss factor was measured at another size.

</details>

## 11. Check yourself

1. Describe push, pull and push-pull gossip. Which one is best at the start and which at the end?
2. Why do gossip rounds grow roughly with `log N`, and what does that mean when the cluster grows 100-fold?
3. Why does 20% message loss cost only a couple of extra rounds, while a node crash costs nothing extra beyond the wasted attempts?
4. What does raising the fanout buy, and what does it cost?
5. What are the S, I and R states in rumour mongering, and what does the parameter `k` control?
6. Why is a probabilistic stop rule not enough on its own, and what is added to fix it?
7. Does gossip tell you when every node has heard the news? What does it give instead?
8. Why do 20 rumours spread in nearly the same number of rounds as one?

<details>
<summary>Answers</summary>

1. Push: an informed node sends news to a random peer (good early, when many nodes are uninformed). Pull: a node asks a random peer for news (good late, when most peers are informed). Push-pull does both and is the fastest overall.
2. In the early phase the informed set roughly doubles per round and in the late phase the uninformed set shrinks quickly, so each phase takes about `log N` rounds. A 100-fold bigger cluster adds only a few rounds (in the table, N from 100 to 10,000 took push-pull from 6.5 to 11.8 rounds).
3. Redundancy: every node keeps trying every round, so a lost message is just one failed attempt among many. A crashed peer wastes only the attempts that pick it, and the live nodes still find each other.
4. More peers contacted per round makes the spread faster (fewer rounds), but the number of messages per round, and in total, rises in proportion.
5. S: has not heard it; I: knows it and keeps spreading it; R: knows it but has lost interest. `k` is the average number of wasted pushes before an infective node stops: bigger `k` leaves a smaller residue but sends more messages.
6. The rumour can die out before reaching everyone, leaving a residue of nodes that never heard it. A slower background anti-entropy exchange that compares and repairs state sweeps up what the rumour missed.
7. No. It gives a probabilistic bound (almost surely within a few multiples of `log N` rounds). If you need confirmation you must add acknowledgements or use another mechanism.
8. Each gossip message carries everything new, so rumours travel together. The rounds stay about the same; only the message size grows.

</details>

[Back to Distributed Systems](../README.md)
