# Classic Election Algorithms: Bully, Ring and Why Real Systems Use Leases and Quorums

**Prerequisites:** [Failures, time and clocks](../foundations/01-failures-time-and-clocks.md), [consensus and Raft](../consensus/01-consensus-and-raft.md) (helpful), the [topic overview](README.md). This lesson is self-contained; the [lease lesson](01-leases-and-the-paused-leader.md) shows the approach production systems prefer. **You will learn:** the **bully algorithm** and the **ring (Chang-Roberts) algorithm** that textbooks teach, how many messages each uses, why both **assume things real networks do not give you** (reliable failure detection and no partitions), how they produce **split-brain** and **leader flapping**, and how lease-plus-quorum election differs.

## 1. In plain words

An **election** picks one node as leader from a group, using only messages. Textbook algorithms start from a simple rule: every node has a unique **id**, and the node with the **highest id** among those alive should win.

Two classic ways to run that election:

- **Bully:** a node that notices the leader is gone "bullies" everyone with a higher id: "are any of you alive?". If a higher node answers, that node takes over the election. The highest alive node eventually hears nobody above it and announces itself.
- **Ring:** nodes sit in a logical circle. Each passes its id to the next node, which forwards the larger of the id it received and its own. An id that travels all the way round is the largest.

**Everyday analogy:** picking a class representative. In the bully version the loudest person shouts "does anyone taller than me want to do it?"; in the ring version a note with a name is passed from desk to desk and each person crosses it out if their own name is bigger.

Both algorithms are worth knowing because they are the simplest examples of leader election and because their **weaknesses** explain why production systems use leases and majority votes instead. They assume that any node that does not answer is **dead** and that messages are **never lost**. Real networks give neither guarantee.

## 2. The bully algorithm

Each node `i` that starts an election sends `ELECTION` to every node with a higher id. Every **alive** higher node replies `OK` and starts its own election. When a node gets no `OK`, it is the highest alive node: it sends `COORDINATOR` to everyone else. The model counts messages (sent to dead nodes too, since the sender cannot know).

```python
import random, math

def bully(ids, alive, starter):
    """Run a bully election. Returns (leader, messages). Each node starts at most one election of its own."""
    messages, started, pending = 0, set(), [starter]
    while pending:
        i = pending.pop(0)
        if i in started:
            continue
        started.add(i)
        higher = [j for j in ids if j > i]
        messages += len(higher)                                   # ELECTION to every higher id, dead or alive
        answering = [j for j in higher if j in alive]
        messages += len(answering)                                # an OK from each live higher node
        pending.extend(answering)                                 # they take over the election
    leader = max(alive)
    messages += len(alive) - 1                                    # COORDINATOR to every other live node
    return leader, messages

ids = list(range(1, 9))
everyone = set(ids)
print("leader 8 died, node 1 notices:", bully(ids, everyone - {8}, 1))
# leader 8 died, node 1 notices: (7, 55)
print("leader 8 died, node 7 notices:", bully(ids, everyone - {8}, 7))
# leader 8 died, node 7 notices: (7, 7)
print("nodes 7 and 8 died, node 6 notices:", bully(ids, everyone - {7, 8}, 6))
# nodes 7 and 8 died, node 6 notices: (6, 7)
```

The message count depends a great deal on **who notices first**. If node 7 (just below the dead leader) starts, only a handful of messages are needed. If node 1 (the lowest) starts, the election cascades upward through every node. The worst case, starting from the lowest id with everyone else alive, is about `n^2` messages:

```python
print(f"{'n':>3} {'messages (worst start)':>23} {'n^2 - 1':>8}")
#   n  messages (worst start)  n^2 - 1
for n in (4, 8, 16, 32):
    members = list(range(1, n + 1))
    leader, messages = bully(members, set(members), 1)
    print(f"{n:>3} {messages:>23} {n * n - 1:>8}")
#   4                      15       15
#   8                      63       63
#  16                     255      255
#  32                    1023     1023
```

Every node eventually starts an election, node `i` sends `n - i` ELECTION messages and receives as many OK replies, plus `n - 1` announcements: `2 * (n(n-1)/2) + (n-1) = n^2 - 1`. That is quadratic in cluster size, one reason the bully algorithm suits small groups only. **Why "bully"?** A newly started (or recovered) node with the highest id always takes over, even if the current leader is perfectly healthy. Section 5 shows what that costs.

## 3. The ring algorithm (Chang-Roberts)

Nodes form a ring and send messages only to their clockwise neighbour. To elect, every node sends its own id clockwise. A node receiving an id **larger than its own forwards it**, **smaller than its own swallows it** (its own bigger id is already travelling), and **equal to its own** knows it won because its id went all the way round. The winner then sends one announcement around the ring.

```python
def chang_roberts(ring):
    """ring = list of unique ids in clockwise order. Every node starts an election. Returns (leader, messages)."""
    n, messages = len(ring), 0
    for start in range(n):
        carried, pos = ring[start], start
        while True:
            pos = (pos + 1) % n
            messages += 1                                         # one hop
            if ring[pos] > carried:
                break                                             # a bigger node swallows it
            if ring[pos] == carried:
                break                                             # went all the way round: this id wins
    return max(ring), messages + n                                # plus the announcement lap

ascending = list(range(1, 9))                                     # each id is stopped by its next neighbour
descending = list(range(8, 0, -1))                                # each id travels far before meeting a bigger one
print("ascending ring :", chang_roberts(ascending))
# ascending ring : (8, 23)
print("descending ring:", chang_roberts(descending))
# descending ring: (8, 44)

def harmonic(n):
    return sum(1 / k for k in range(1, n + 1))

print(f"{'n':>3} {'best 3n-1':>10} {'worst':>6} {'random (mean of 200)':>21} {'n(H_n+1)':>9}")
#   n  best 3n-1  worst  random (mean of 200)  n(H_n+1)
for n in (8, 16, 32, 64):
    rng = random.Random(n)
    totals = []
    for _ in range(200):
        ring = list(range(n))
        rng.shuffle(ring)
        totals.append(chang_roberts(ring)[1])
    print(f"{n:>3} {chang_roberts(list(range(n)))[1]:>10} {chang_roberts(list(range(n, 0, -1)))[1]:>6} "
          f"{sum(totals) / 200:>21.1f} {n * (harmonic(n) + 1):>9.1f}")
#   8         23     44                  29.7      29.7
#  16         47    152                  69.8      70.1
#  32         95    560                 161.8     161.9
#  64        191   2144                 370.7     367.6
```

The message count depends on how ids happen to be arranged: **linear** (`3n - 1`) when each id is stopped by its immediate neighbour, **quadratic** (`n(n+1)/2 + n`) in the worst arrangement, and on average (random order) about `n * H_n` plus the announcement lap of `n`, where `H_n = 1 + 1/2 + ... + 1/n` is the harmonic number (roughly `ln n + 0.58`), so the last column matches the simulation. It is cheaper on average than the bully algorithm for large rings, but it is also **fragile**: a single dead node breaks the ring, so every real implementation must detect it and repair the ring first.

## 4. Partitions: both algorithms elect two leaders

Neither algorithm knows about partitions. A node that cannot reach the old leader assumes it is dead and elects someone. If the network splits into two groups, **each group** finds its own highest alive node.

```python
def elect_per_group(groups, total, require_quorum):
    """Each group of mutually reachable nodes runs its own bully election (highest id wins)."""
    leaders = []
    for group in groups:
        if require_quorum and len(group) <= total // 2:
            continue                                              # a minority side refuses to elect anyone
        leaders.append(max(group))
    return sorted(leaders)

side_a, side_b = {1, 2}, {3, 4, 5}
print("no partition       :", elect_per_group([side_a | side_b], 5, require_quorum=False))
# no partition       : [5]
print("partition, bully   :", elect_per_group([side_a, side_b], 5, require_quorum=False))
# partition, bully   : [2, 5]
print("partition, quorum  :", elect_per_group([side_a, side_b], 5, require_quorum=True))
# partition, quorum  : [5]
```

The plain algorithm produces **two leaders**, one per side: split-brain again. Requiring a **majority** (here 3 of 5) before accepting a leader fixes it: only one side can ever have more than half of the nodes. That is precisely what [Raft](../consensus/01-consensus-and-raft.md) adds to the idea of an election: votes are counted and a candidate needs a majority of all nodes, not just of those it can reach.

Even with a quorum there remains the paused-leader problem from the [lease lesson](01-leases-and-the-paused-leader.md): a leader elected in the past can still be running after a newer one was elected. So the leader's writes must still carry a **fencing token** (an election number such as a Raft *term*) that the storage checks.

## 5. Flapping: the bully who keeps taking over

The bully rule says the highest alive id is always the leader. Suppose node 5, the highest id, is **flaky**: it crashes, reboots, and comes back, again and again. Every time it returns it bullies its way back in. A **sticky** rule keeps the current leader until it fails, whatever ids appear.

```python
def leader_changes(sticky, up_probability, ticks=1000, seed=3):
    rng = random.Random(seed)
    leader, changes = 5, 0
    for _ in range(ticks):
        alive = {1, 2, 3, 4} | ({5} if rng.random() < up_probability else set())
        if sticky:
            if leader not in alive:
                leader, changes = max(alive), changes + 1         # only elect when the leader is gone
        else:
            winner = max(alive)                                    # bully: the highest alive id always leads
            if winner != leader:
                leader, changes = winner, changes + 1
    return changes

print(f"{'node 5 is up':>12} {'bully changes':>14} {'sticky changes':>15}")
# node 5 is up  bully changes  sticky changes
for p in (0.95, 0.8, 0.5):
    print(f"{p:>12.2f} {leader_changes(False, p):>14} {leader_changes(True, p):>15}")
#         0.95             94               1
#         0.80            310               1
#         0.50            498               1
```

Each change of leader costs something real: caches are cold, in-flight requests fail, clients reconnect. The sticky rule changes leader at most once here, at the price that the leader is not necessarily the highest id any more. Production systems usually prefer **stability** (do not change a working leader) over **ranking** (always the best node). Raft is sticky in this sense: a leader stays until it stops sending heartbeats or hears of a higher term.

## 6. Comparing the approaches

| | Bully | Ring (Chang-Roberts) | Lease in a consensus store | Raft election |
|---|---|---|---|---|
| Who decides | Highest alive id | Highest id seen in the ring | The store's single agreed history | Candidate with a majority of votes |
| Messages | About `n^2` worst case | `3n` to `n^2/2`, average `n(H_n + 1)` | One request to the store | A vote request to each peer |
| Handles a partition | No: two leaders | No: ring broken | Yes: needs the store's majority | Yes: needs a majority |
| Failure detection | Assumed perfect | Assumed perfect | Timeout of the lease | Timeout of heartbeats |
| Stable leader | No: highest id takes over | Not applicable | Yes until the lease lapses | Yes until heartbeats stop |
| Fencing token | None | None | Lease revision or counter | The term number |
| Typical use | Teaching, tiny closed groups | Teaching, token rings | etcd, ZooKeeper, Kubernetes | Replicated logs |

## 7. What changes in real systems

- **Perfect failure detection does not exist.** The algorithms start an election when a node *suspects* the leader. A slow leader triggers needless elections; failure detectors can be wrong, as the [foundations lesson](../foundations/01-failures-time-and-clocks.md) explains.
- **Majorities replace "highest id".** Modern replicated systems (Raft, ZooKeeper's protocol, MongoDB replica sets in broad terms) use votes counted against a fixed membership, with randomised timeouts to avoid ties.
- **Leases make the leader's authority expire by itself**, and fencing tokens make a stale leader harmless.
- **Ids still matter as priorities** in some systems (a preferred primary), but a priority is a tie-break inside a quorum rule, not a way around it.

## 8. Common mistakes

- Using "highest id wins" with no majority requirement and then being surprised by two leaders after a partition.
- Treating an unanswered message as proof of death and starting an election on one missed reply.
- Letting a recovered high-id node preempt a healthy leader, causing churn each time a node reboots.
- Assuming a ring survives a dead node without repair.
- Forgetting that the old leader may still be running after a new election and not fencing its writes.
- Counting only the messages of the election and not the cost of the failover that follows (warming caches, rebuilding state).

## 9. Two real-world examples

**Example 1: Two leaders after a link failure** (an illustrative scenario). A small cluster spread over two sites chose its coordinator with a highest-id rule. When the link between the sites failed, each site elected its own coordinator, and for twenty minutes both accepted updates to the same records. After the link came back, the cluster had two divergent histories and an engineer had to merge them by hand. The team moved the coordinator role to a three-node consensus store with a third node at a neutral location, so a majority existed on at most one side of any single link failure.

**Example 2: The reboot that kept taking over** (an illustrative scenario). A group of workers preferred the highest-id node as primary. One high-id machine had a failing disk and rebooted several times an hour. Each time it came back it took over as primary, dropped its warm caches and the clients' connections, then failed again. Switching to a rule that keeps the current primary until it stops responding removed the churn, and the failing machine was no longer given the role at all.

(Both are illustrative composites of well-known failure patterns, not accounts of one specific company.)

## 10. Practice

1. **Count the messages.** With ids 1 to 6 and node 6 dead, how many messages does the bully algorithm use if node 2 starts? If node 5 starts? Check with `bully`.
2. **Verify the formula.** Check by code that the worst-case bully cost equals `n^2 - 1` for `n = 2` to `12`.
3. **Trace a ring.** For the ring `[3, 1, 4, 2, 5]` list the number of hops each starting node's id travels, and the total from `chang_roberts`.
4. **Majority of what?** In a 7-node cluster a partition leaves groups of 3 and 4. Which side may elect a leader under a majority rule? What happens with groups of 3, 3 and 1?
5. **Sticky with a twist.** Modify `leader_changes` so the sticky rule also switches back when the recovered node 5 has been up for 10 consecutive ticks (a "stability period"). Compare the changes with `p = 0.8`.
6. **Fence the bully.** Before the partition of section 4, leader 2 held token 1. Afterwards only side B can reach the token source, so the new leader 5 gets token 2. Leader 5 writes first, then the cut-off leader 2 writes with its old token. Show that only leader 5's write is accepted.

<details>
<summary>Solutions</summary>

1. Compute directly:

```python
ids6 = list(range(1, 7))
print(bully(ids6, set(ids6) - {6}, 2))
# (5, 20)
print(bully(ids6, set(ids6) - {6}, 5))
# (5, 5)
```

   From node 2 the election cascades through 3, 4 and 5 and costs 20 messages; from node 5 only node 6 (dead) is above it, so the cost is one `ELECTION` plus four announcements, 5 messages.

2. Loop and compare:

```python
for n in range(2, 13):
    members = list(range(1, n + 1))
    assert bully(members, set(members), 1)[1] == n * n - 1
print("formula holds for n = 2 to 12")
# formula holds for n = 2 to 12
```

3. Each id travels until it meets a larger one:

```python
ring5 = [3, 1, 4, 2, 5]
for start in range(5):
    carried, pos, hops = ring5[start], start, 0
    while True:
        pos = (pos + 1) % 5
        hops += 1
        if ring5[pos] >= carried:
            break
    print(f"id {ring5[start]} travels {hops} hop(s)")
# id 3 travels 2 hop(s)
# id 1 travels 1 hop(s)
# id 4 travels 2 hop(s)
# id 2 travels 1 hop(s)
# id 5 travels 5 hop(s)
print(chang_roberts(ring5))
# (5, 16)
```

   The ids travel 2 + 1 + 2 + 1 + 5 = 11 hops in total, and the announcement lap of 5 brings it to 16. Only the largest id (5) goes all the way round.

4. With 7 nodes a majority is 4, so the group of 4 may elect and the group of 3 may not. With groups 3, 3 and 1 **nobody** has a majority, so no leader is elected until the partition heals: the system chooses safety over availability.

5. Track consecutive up-time of node 5 and only let it preempt after 10 ticks:

```python
def leader_changes_stable(up_probability, stability=10, ticks=1000, seed=3):
    rng = random.Random(seed)
    leader, changes, up_run = 5, 0, 0
    for _ in range(ticks):
        five_up = rng.random() < up_probability
        up_run = up_run + 1 if five_up else 0
        alive = {1, 2, 3, 4} | ({5} if five_up else set())
        if leader not in alive:
            leader, changes = max(alive), changes + 1
        elif leader != 5 and five_up and up_run >= stability:
            leader, changes = 5, changes + 1
    return changes

print(leader_changes(False, 0.8), leader_changes(True, 0.8), leader_changes_stable(0.8))
# 310 1 53
```

   With a stability period a recovered node preempts only after it has proved itself for 10 ticks. At `p = 0.8` an uninterrupted run of 10 is rare, so the changes stay far below the bully's.

6. A lease service reachable only from side B gives a token to B's leader; A's leader cannot obtain one and falls back to a stale or zero token:

```python
class TokenSource:
    def __init__(self):
        self.token = 0

    def next(self):
        self.token += 1
        return self.token

class FencedStore:
    def __init__(self):
        self.highest, self.value = 0, None

    def write(self, who, token, value):
        if token < self.highest:
            return False
        self.highest, self.value = token, value
        return True

source, fenced = TokenSource(), FencedStore()
old_token = source.next()                       # leader 2 held the role before the partition (token 1)
new_token = source.next()                       # after the split only side B can reach the source: leader 5 gets token 2
print("leader 5 writes:", fenced.write("5", new_token, "from side B"))
# leader 5 writes: True
print("leader 2 writes:", fenced.write("2", old_token, "from side A"), "| stored:", fenced.value)
# leader 2 writes: False | stored: from side B
```

   Leader 2 only has the older token, so the storage refuses its write even though it still believes it is the leader.

</details>

## 11. Check yourself

1. Describe the bully algorithm in three sentences. Why is it called that?
2. Why can the bully algorithm cost about `n^2` messages, and how does the starting node change the cost?
3. How does the ring algorithm decide a winner, and what makes its message cost vary?
4. What assumptions about failure detection and the network do both algorithms make, and which of them does a real network break?
5. How do these algorithms produce split-brain, and what rule prevents it?
6. What is leader flapping and how does a sticky rule avoid it?
7. How does election in a lease-based system or in Raft differ from "highest id wins"?
8. Why do you still need fencing tokens after an election that required a majority?

<details>
<summary>Answers</summary>

1. A node that sees the leader missing sends `ELECTION` to all higher ids. Any alive higher node answers `OK` and takes over the election; the highest alive node gets no reply and announces itself as `COORDINATOR`. It is called "bully" because a higher id always overrides a lower one.
2. Node `i` sends to all `n - i` higher nodes and gets `OK` from each live one, and every node may start an election, giving `n^2 - 1` messages when node 1 starts and all others are alive. If a node just below the dead leader starts, only a few messages are needed.
3. Each node sends its id around the ring; larger ids are forwarded, smaller ones swallowed, and an id that returns to its owner wins. Cost varies with how ids are arranged: `3n - 1` at best, about `n^2/2` at worst, about `n ln n` on average for random order.
4. They assume silence means death and that messages are not lost. Real networks have slow nodes, lost messages and partitions, so a live node can be suspected and two groups can each believe the other is gone.
5. A partitioned group assumes the missing nodes are dead and elects its highest alive node, so each side gets a leader. Requiring a majority of the full membership prevents it, since only one side can hold more than half.
6. A flaky high-id node repeatedly preempts the leader each time it returns, causing many leader changes. A sticky rule keeps the leader until it fails, so a returning node does not cause a change.
7. They count votes or lease grants against a fixed membership (a majority), keep the leader stable until it stops renewing or sending heartbeats, and produce an increasing number (a revision or term) that serves as a fencing token.
8. A leader elected earlier can still be running when a newer one is elected, for example after a long pause. The token lets the storage refuse the old leader's late writes.

</details>

[Back to Distributed Systems](../README.md)
