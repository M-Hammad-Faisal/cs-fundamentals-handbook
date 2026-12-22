# Consistency Models, CAP and Hybrid Clocks

**Prerequisites:** [Foundations](README.md) (the concept page), [Failures, time and clocks](01-failures-time-and-clocks.md) (partial failure, Lamport and vector clocks). **You will learn:** what a system may promise about reads and writes (**linearisability**, sequential, **causal**, **eventual** and session guarantees), how to **check a history** by program, what **CAP** and **PACELC** really say, why the **two generals** can never be certain, and how **hybrid logical clocks** combine wall time with causality.

## 1. In plain words

Think of a noticeboard with photocopies in several buildings. When you pin up a new notice, what may a reader in another building see? A **consistency model** is the promise the system makes about that. A strong promise ("it behaves like one board") is easy to program against and costs waiting. A weak one ("the copies catch up eventually") is fast and leaves surprises for you to handle.

A **history** records what clients observed: each operation with its start time, end time and value. A model is a rule about which histories are allowed. Two operations **overlap** if neither finished before the other started.

## 2. A small history checker

Our system is one register that starts as `0`. An operation is `(client, kind, value, start, end)` with `kind` `"w"` or `"r"`. A history is allowed if the operations can be lined up in **one order** in which every read returns the latest write before it. What differs between models is which orderings must be respected.

```python
def legal_order(ops, must_precede, initial=0):
    """Return one order of `ops` obeying must_precede and register rules, or None."""
    def search(left, value, chosen):
        if not left:
            return chosen
        for op in left:
            if any(must_precede(other, op) for other in left if other is not op):
                continue                                  # something else has to come first
            if op[1] == "r" and op[2] != value:
                continue                                  # the read would return the wrong value
            rest = [o for o in left if o is not op]
            found = search(rest, op[2] if op[1] == "w" else value, chosen + [op])
            if found is not None:
                return found
        return None
    return search(list(ops), initial, [])

def real_time(a, b):
    return a[4] < b[3]                                    # a finished before b started

def program_order(a, b):
    return a[0] == b[0] and a[3] < b[3]                   # same client, issued earlier

def linearisable(history):
    return legal_order(history, real_time) is not None

def sequential(history):
    return legal_order(history, program_order) is not None

stale = [("ann", "w", 1, 0, 1), ("bob", "r", 0, 2, 3)]
overlap = [("ann", "w", 1, 0, 5), ("bob", "r", 0, 1, 2), ("cat", "r", 1, 3, 4)]
flicker = [("ann", "w", 1, 0, 9), ("bob", "r", 1, 1, 2), ("cat", "r", 0, 3, 4)]
for name, h in [("stale read", stale), ("overlapping", overlap), ("new then old", flicker)]:
    print(f"{name:<13} linearisable={linearisable(h)}  sequential={sequential(h)}")
# stale read    linearisable=False  sequential=True
# overlapping   linearisable=True  sequential=True
# new then old  linearisable=False  sequential=True
```

- **Stale read:** the write finished, then a read missed it. Not linearisable. Sequential consistency allows it, because it only keeps each client's own order.
- **Overlapping:** while a write is in progress, a read may return old or new.
- **New then old:** once anyone has seen the new value, a later read must not return the old one. This is the property people most often lose.

**Linearisability** is what a single up-to-date copy would do. It composes: if each object is linearisable, the whole system is. The search above tries every order, so it suits tiny histories only; checking in general is expensive, and tools such as Knossos and Porcupine exist to do it cleverly.

## 3. Causal consistency

**Causal consistency** says: if one write could have influenced another (the second client had seen the first), everyone must see them in that order. Writes that are concurrent may be seen in different orders by different clients. So each client gets **its own** order, containing all writes plus its own reads.

```python
def causal(history, initial=0):
    """Assumes every written value is unique, so each read names the write it saw."""
    writer = {op[2]: op for op in history if op[1] == "w"}
    before = {(a, b) for a in history for b in history if a is not b and program_order(a, b)}
    before |= {(writer[r[2]], r) for r in history if r[1] == "r" and r[2] != initial}
    while True:                                           # transitive closure
        extra = {(a, d) for a, b in before for c, d in before if b == c} - before
        if not extra:
            break
        before |= extra
    for client in sorted({op[0] for op in history}):
        view = [op for op in history if op[1] == "w" or op[0] == client]
        if legal_order(view, lambda a, b: (a, b) in before, initial) is None:
            return False
    return True

concurrent_writes = [("ann", "w", 1, 0, 1), ("bob", "w", 2, 0, 1),
                     ("cat", "r", 1, 2, 3), ("cat", "r", 2, 4, 5),
                     ("dee", "r", 2, 2, 3), ("dee", "r", 1, 4, 5)]
question_answer = [("ann", "w", 1, 0, 1), ("bob", "r", 1, 2, 3), ("bob", "w", 2, 4, 5),
                   ("cat", "r", 2, 6, 7), ("cat", "r", 1, 8, 9)]
for name, h in [("concurrent writes", concurrent_writes), ("answer before question", question_answer)]:
    print(f"{name:<23} causal={causal(h)}  sequential={sequential(h)}")
# concurrent writes       causal=True  sequential=False
# answer before question  causal=False  sequential=False
```

`cat` and `dee` disagree about two unrelated writes: allowed by causal, not by sequential. In the second history `bob` saw `1` before writing `2` (the question, then the answer), so seeing `2` and then going back to `1` breaks causality. [Vector clocks](01-failures-time-and-clocks.md) are one way to implement it: hold back a message until everything it depends on has arrived.

## 4. Eventual consistency and session guarantees

**Eventual consistency** promises only that, if writes stop, the replicas eventually agree. It says nothing about what you read meanwhile. **Session guarantees** add promises for one client:

| Guarantee | Promise to one client |
|-----------|-----------------------|
| Read your writes | you see your own earlier writes |
| Monotonic reads | you never go back to an older state |
| Monotonic writes | your writes are applied in the order you made them |
| Writes follow reads | your write is ordered after what you had read |

Here three replicas receive updates late, and a client reads from a random one. A **session token** (the highest version it has written or seen) fixes the first two guarantees.

```python
import random

def session_run(use_token, seed, steps=300):
    rng = random.Random(seed)
    replicas = [0, 0, 0]                                  # each holds the highest version it has seen
    version = written = seen = 0
    missed_own = went_back = waits = 0
    for _ in range(steps):
        roll = rng.random()
        if roll < 0.2:                                    # this client writes, to replica 0 first
            version += 1
            replicas[0] = written = version
        elif roll < 0.4:                                  # replication reaches one follower
            i = rng.choice([1, 2])
            replicas[i] = replicas[0]
        else:                                             # this client reads any replica
            got = rng.choice(replicas)
            if use_token and got < max(written, seen):
                waits += 1
                got = replicas[0]                         # too old: retry at a replica that has it
            missed_own += got < written
            went_back += got < seen
            seen = max(seen, got)
    return missed_own, went_back, waits

for use_token in (False, True):
    print("token" if use_token else "none ", "(missed own writes, went back, redirected):", session_run(use_token, seed=1))
# none  (missed own writes, went back, redirected): (75, 61, 0)
# token (missed own writes, went back, redirected): (0, 0, 75)
```

## 5. CAP and PACELC

**CAP** is narrower than its slogan. When the network **partitions**, a replicated system cannot both keep every non-crashed node answering (**available**) and stay **linearisable** (the C in CAP). Partitions are not optional, so the real choice is what to do during one.

```python
def partitioned_write(mode):
    value = {"A": 0, "B": 0}                              # two replicas; the link between them is down
    history = []
    if mode == "AP":
        value["A"] = 1
        history.append(("ann", "w", 1, 0, 1))             # accepted on one side only
    history.append(("bob", "r", value["B"], 2, 3))        # B still answers reads
    return history

for mode in ("CP", "AP"):
    h = partitioned_write(mode)
    print(mode, "write accepted:", any(op[1] == "w" for op in h), "| read at B:", h[-1][2], "| linearisable:", linearisable(h))
# CP write accepted: False | read at B: 0 | linearisable: True
# AP write accepted: True | read at B: 0 | linearisable: False
```

`CP` refuses the write, so it stays consistent but unavailable. `AP` accepts it and serves stale data. (In a real CP system the minority side must also refuse reads it cannot prove current.)

**PACELC** adds the everyday case: **if** there is a **P**artition choose **A** or **C**, **E**lse choose **L**atency or **C**onsistency. Waiting for more replicas costs time even when nothing is broken:

```python
round_trips = {"same zone": 1, "nearby region": 20, "far region": 150}   # illustrative milliseconds

def write_latency(acks_needed):
    """The leader has one copy already; it waits for the fastest (acks_needed - 1) followers."""
    waits = sorted(round_trips.values())[: acks_needed - 1]
    return max(waits, default=0)

for acks in (1, 2, 3, 4):
    print(f"wait for {acks} of 4 copies: {write_latency(acks):>3} ms")
# wait for 1 of 4 copies:   0 ms
# wait for 2 of 4 copies:   1 ms
# wait for 3 of 4 copies:  20 ms
# wait for 4 of 4 copies: 150 ms
```

Treat labels such as "this database is AP" with care: behaviour depends on settings, and often differs per request.

### Quorums are not automatically linearisable

[Quorum overlap](../replication-sharding/01-replication-and-sharding.md) (`R + W > N`) lets a read touch a replica with the latest completed write. It does not handle a write that is still spreading.

```python
def quorum_history(read_repair):
    copies = {"r1": (1, 1), "r2": (0, 0), "r3": (0, 0)}   # (version, value): a write of 1 has reached only r1
    history = [("ann", "w", 1, 0, 9)]                     # the write is still in progress
    for client, quorum, start in [("bob", ["r1", "r2"], 1), ("cat", ["r2", "r3"], 3)]:
        newest = max(copies[n] for n in quorum)
        if read_repair:
            for n in quorum:
                copies[n] = newest                        # write back before answering
        history.append((client, "r", newest[1], start, start + 1))
    return history

for repair in (False, True):
    h = quorum_history(repair)
    print(f"read repair={repair!s:<5} reads: {[op[2] for op in h[1:]]}  linearisable={linearisable(h)}")
# read repair=False reads: [1, 0]  linearisable=False
# read repair=True  reads: [1, 1]  linearisable=True
```

Writing back before answering removes this anomaly. A full protocol (such as ABD) also reads versions before writing, and breaks ties between writers.

## 6. The two generals problem

Two generals on either side of a valley win only if they attack together. Messengers may be captured. General A sends "attack at dawn"; B replies; A acknowledges the reply; and so on. Whoever sent the last message cannot know it arrived, and if that message is essential the pair can split; if it is not essential, remove it and repeat the argument. So **no protocol** over a lossy link gives certain agreement.

Try it with `n` alternating messages. A general attacks only if nothing it expected went missing. The receiver of message `n` needs all `n`; its sender never learns whether that one arrived, so it goes ahead once `n - 1` have.

```python
def decisions(n, delivered):
    last_receiver = delivered >= n                        # got every message
    last_sender = delivered >= n - 1                      # cannot tell whether the last one arrived
    return last_sender, last_receiver

def disagreement_probability(n, loss):
    total = 0.0
    for delivered in range(n + 1):                        # the chain stops at the first lost message
        p = (1 - loss) ** delivered * (loss if delivered < n else 1)
        a, b = decisions(n, delivered)
        total += p * (a != b)
    return total

for n in (1, 2, 5, 10, 20):
    print(f"{n:>2} messages: chance of one general attacking alone = {disagreement_probability(n, 0.3):.6f}")
#  1 messages: chance of one general attacking alone = 0.300000
#  2 messages: chance of one general attacking alone = 0.210000
#  5 messages: chance of one general attacking alone = 0.072030
# 10 messages: chance of one general attacking alone = 0.012106
# 20 messages: chance of one general attacking alone = 0.000342
```

More messages shrink the risk and never remove it. The computer version is a client that sends "charge the card" and hears nothing. The practical answer is not certainty but **retry with an idempotency key**, so that repeating is harmless: see [retries and sagas](../transactions/01-idempotency-retries-and-sagas.md). Consensus does not break this result: it lets a majority decide, without promising that every participant learns the decision by a deadline.

## 7. Hybrid logical clocks

Lamport clocks respect causality but their numbers mean nothing in real time. Wall clocks are readable but can order an effect before its cause. A **hybrid logical clock** (HLC) keeps a pair `(l, c)`: `l` is the largest physical time seen so far, and `c` is a counter for events that share the same `l`.

- Local event or send: `l = max(l, physical)`; if `l` did not change, `c += 1`, else `c = 0`.
- Receive `(ml, mc)`: `l = max(l, ml, physical)`; `c` is one more than the largest counter among those (own, message) whose `l` equals the new value, or `0` if the physical clock is strictly ahead of both.

```python
class HLC:
    def __init__(self):
        self.l, self.c = 0, 0

    def local(self, physical):
        old = self.l
        self.l = max(old, physical)
        self.c = self.c + 1 if self.l == old else 0
        return (self.l, self.c)

    def receive(self, physical, message):
        ml, mc = message
        old = self.l
        self.l = max(old, ml, physical)
        tied = [counter for when, counter in ((old, self.c), (ml, mc)) if when == self.l]
        self.c = max(tied) + 1 if tied else 0
        return (self.l, self.c)

a, b = HLC(), HLC()
sent = a.local(105)                  # A's clock runs 5 units fast: true time is 100
got = b.receive(101, sent)           # B's clock is correct, so it is behind A's message
later = b.local(102)
caught_up = b.local(110)
print(sent, got, later, caught_up)
print("causal order kept:", sent < got < later < caught_up)
# (105, 0) (105, 1) (105, 2) (110, 0)
# causal order kept: True
```

Wall time would have stamped the receive `101`, before the send at `105`. HLC gives `(105, 1)`, and drops the counter again once the physical clock passes. A randomised check of both properties:

```python
def hlc_random(seed, steps=2000):
    rng = random.Random(seed)
    skew = [0, 7, -4]                                     # each node's clock error
    nodes = [HLC() for _ in skew]
    mail, bad_order, max_lead, max_c = [], 0, 0, 0
    for true_time in range(steps):
        i = rng.randrange(3)
        physical = true_time + skew[i]
        if mail and rng.random() < 0.5:
            stamp = mail.pop(rng.randrange(len(mail)))
            new = nodes[i].receive(physical, stamp)
            bad_order += not stamp < new
        else:
            new = nodes[i].local(physical)
            mail.append(new)
        max_lead = max(max_lead, new[0] - physical)
        max_c = max(max_c, new[1])
    return bad_order, max_lead, max_c

print("(causality violations, furthest l ran ahead of a node's clock, largest counter):", hlc_random(3))
# (causality violations, furthest l ran ahead of a node's clock, largest counter): (0, 10, 7)
```

`l` never ran further ahead of a node's own clock than the spread of clock errors (at most 11 here), so it stays readable as a time and fits in about the space of a timestamp. Like Lamport clocks, HLC **cannot detect concurrency**: `x < y` does not prove `x` happened before `y`. Some distributed databases use HLCs for transaction timestamps; Spanner instead bounds clock uncertainty with TrueTime and waits it out.

## 8. What changes in real systems

Databases offer a choice of levels, often per request (for example quorum or single-replica reads). The names are not used uniformly, so read what a product actually guarantees. Consistency models concern single operations on replicas; **isolation levels** concern multi-operation [transactions](../../05-databases/transactions-acid/README.md), and **strict serialisability** is the combination of serialisable and linearisable. Linearisable reads in a consensus system need care: see [Raft in depth](../consensus/02-raft-commit-snapshots-membership-reads.md).

## 9. Common mistakes

- Reading CAP as "choose two of three"; partitions are not something you opt out of.
- Confusing CAP's C (linearisability) with the C in ACID.
- Assuming `R + W > N` alone gives linearisability.
- Calling a system "eventually consistent" and not saying what a user may see meanwhile.
- Trying to reach certainty by adding one more acknowledgement.
- Treating HLC or Lamport order as proof that one event caused another.

## 10. Two real-world examples

**Example 1: The vanishing comment** (illustrative). A user posted a comment, the page reloaded from a lagging replica, and the comment was missing, so they posted it again. Sending the user's reads to a replica at least as new as their last write (read your writes) solved it without making every read slow.

**Example 2: The double payment** (illustrative). A checkout timed out and retried. The first request had succeeded and only the reply was lost. No amount of acknowledging can remove that uncertainty; an idempotency key let the server recognise the repeat.

## 11. Practice

1. Is `[("a","w",1,0,1), ("b","w",2,2,3), ("c","r",1,4,5)]` linearisable? Sequential?
2. Which session guarantee is broken when a user sees their new profile photo, then the old one?
3. With `round_trips` above, what does waiting for 3 of 4 copies cost, and what does it survive that 1 ack does not?
4. With loss `0.5` and 3 messages, compute the disagreement probability by hand, then check it.
5. A node has `HLC` state `(200, 4)`, its clock reads 190 and it receives `(200, 7)`. What is the new stamp?
6. Why does a CP system still need timeouts?

<details>
<summary>Solutions</summary>

1. ```python
   h = [("a", "w", 1, 0, 1), ("b", "w", 2, 2, 3), ("c", "r", 1, 4, 5)]
   print(linearisable(h), sequential(h))
   # OUT
   ```
   Not linearisable (the write of 2 had finished), but sequential: order b's write, then a's write, then the read.
2. Monotonic reads.
3. 20 ms: the leader waits for the two fastest followers. The data then exists in three places, including another region, so it survives the loss of the leader's zone.
4. Disagreement happens only when exactly 2 messages arrive: `0.5 * 0.5 * 0.5 = 0.125`.
   ```python
   print(disagreement_probability(3, 0.5))
   # 0.125
   ```
5. ```python
   n = HLC()
   n.l, n.c = 200, 4
   print(n.receive(190, (200, 7)))
   # OUT
   ```
6. It cannot tell a partition from slowness; a timeout is how it decides to stop waiting and report unavailability.

</details>

## 12. Check yourself

1. What does linearisability require that sequential consistency does not?
2. What may causal consistency let two clients disagree about?
3. What does eventual consistency promise, and what does it not?
4. State CAP accurately.
5. What does the "ELC" part of PACELC add?
6. Why can the two generals never be certain?
7. What do the two parts of an HLC timestamp mean?

<details>
<summary>Answers</summary>

1. It respects real time: an operation that finished before another started must be ordered first.
2. The order of concurrent writes.
3. Replicas converge if writes stop; it promises nothing about what you read before then.
4. During a network partition, a replicated system cannot be both linearisable and available on every non-crashed node.
5. Even without a partition, stronger consistency costs latency.
6. The sender of the last message never learns whether it arrived, so any essential message leaves a case where the two decide differently.
7. `l` is the largest physical time seen; `c` orders events that share that `l`.

</details>

[Back to Distributed Systems](../README.md)
