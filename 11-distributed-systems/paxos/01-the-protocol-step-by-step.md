# Paxos Step by Step: Safe Agreement on One Value

**Prerequisites:** [Paxos: Single-Decree Consensus](README.md) (the concept page), [Consensus and Raft](../consensus/01-consensus-and-raft.md), [Failures, time and clocks](../foundations/01-failures-time-and-clocks.md). **You will learn:** the two phases of **Paxos**, the one rule that makes it **safe**, a proof of that rule by induction, and how to **hand-trace** a run. Then you will run a small **message-passing simulator**, watch a clean run, a late proposer forced to adopt an earlier decision, crashes and a partition, and learn to **read a Paxos trace** like a log file.

## 1. In plain words

A group of machines must record **one decision**, forever. For example: "who owns shard 7 in epoch 12". Machines crash and restart, and messages are lost, delayed, duplicated and reordered. The group must satisfy three requirements:

- **Agreement (safety):** no two different values are ever chosen.
- **Validity:** the chosen value was proposed by someone (the protocol never invents one).
- **Termination (liveness):** if enough machines are up and the network is calm for long enough, a value is eventually chosen.

The **FLP result** says no algorithm can guarantee termination in a fully asynchronous system if even one machine may crash. Paxos is the classic answer: it **always** keeps safety, and it only promises liveness when things are reasonably calm. Keep that split in mind; the [next lesson](02-faults-safety-testing-and-liveness.md) is built around it.

**An analogy: a committee with numbered motions.** A committee must put exactly one decision into its minutes. Every motion carries a unique, increasing **ticket number**. Before pushing motion `n`, a member asks the voters: "Promise not to support anything lower than `n`, and tell me the latest motion you already supported." If a **majority** promise, the member must carry forward the **highest-numbered** motion any of them reported (only if none reported one may they push their own idea), then asks the voters to **support** it. A majority of supporters means the motion is **chosen**. Two majorities always share a voter, and that voter tells the newcomer about the earlier motion.

| Role | Job | Everyday picture |
|------|-----|------------------|
| **Proposer** | Suggests a value, drives the two phases | A member bringing a motion |
| **Acceptor** | Makes promises, accepts proposals. The fault-tolerant "memory" | A voter with a notebook |
| **Learner** | Finds out which value was chosen | The secretary reading the minutes |

In real systems one machine usually plays all three roles. With `N = 2f + 1` acceptors the protocol survives `f` crashed acceptors (3 survive 1, 5 survive 2).

## 2. The two phases, step by step

Each attempt by a proposer uses a **ballot** (a proposal number), written `(round, proposer id)`. Tuples compare round first, then id, so each proposer has its own distinct, totally ordered numbers.

**Phase 1: prepare / promise.**

1. The proposer picks a ballot `b` higher than any it has used or seen and sends `Prepare(b)` to all acceptors.
2. An acceptor receiving `Prepare(b)`: if `b` is **higher than any ballot it has promised**, it writes `promised = b` to disk, then replies `Promise(b, accepted)`, where `accepted` is the `(ballot, value)` it last accepted, or nothing. Otherwise it refuses (a `Nack` is an optional courtesy).

**Phase 2: accept / accepted.**

3. When the proposer has `Promise` replies from a **majority**, it picks the value: **if any promise carried an accepted value, use the value with the highest ballot; otherwise use its own value.** It sends `Accept(b, value)` to all acceptors.
4. An acceptor receiving `Accept(b, v)`: if `b` is **at least as high as its promise**, it records `accepted = (b, v)` (and `promised = b`) on disk and replies `Accepted(b, v)`. Otherwise it refuses.
5. A value is **chosen** when a **majority of acceptors** have accepted the **same ballot**. Whoever sees that majority of `Accepted(b, v)` knows `v` is decided.

An acceptor therefore keeps just two pieces of state: `promised` (the highest ballot it has promised) and `accepted` (the last proposal it accepted). Everything the protocol guarantees follows from how those two change.

## 3. Why it is safe

The claim to remember: **once a value `v` is chosen at ballot `b`, every proposal with a higher ballot that any proposer ever sends carries the same value `v`.** Acceptors only accept proposals that proposers send, so no other value can ever be accepted at a higher ballot, and no different value can ever be chosen.

Why does "adopt the value of the highest-numbered accepted proposal among the promises" guarantee that? Induction on the higher ballot `c > b`:

- Suppose `(b, v)` was chosen, so a majority `Q1` accepted it.
- A proposer using ballot `c` collected promises from a majority `Q2`. Any two majorities share at least one acceptor `X`.
- `X` accepted ballot `b` and also promised `c`. If it had promised `c` **before** accepting `b`, it would have refused `Accept(b)` because `b < c`. So it accepted `b` **before** promising `c`, and its promise reports an accepted proposal with a ballot of **at least `b`** (maybe an even higher one that is still below `c`).
- So the highest accepted ballot `d` the proposer sees satisfies `b <= d < c`. If `d = b`, its value is `v`. If `b < d < c`, the induction hypothesis says any proposal with ballot `d` carries `v`. Either way the proposer adopts `v`.

If **no** promise carries a value, then no value was chosen at any lower ballot (the shared acceptor would have reported it), so the proposer may use its own. That is why "pick the **highest**" matters: lower-numbered accepted values may be stale leftovers.

Two more rules hold the argument up: acceptors make their promise and accepted value **durable before replying** (lesson 2 shows the disaster otherwise), and any two quorums must **intersect**.

## 4. A worked example, traced by hand

Three acceptors `A0, A1, A2`, two proposers: `P1` wants `blue`, `P2` wants `red`. Write each acceptor's state as `p` (promised) and `acc` (accepted). Here is the schedule, and what the rules say must happen.

| Step | Event | A0 | A1 | A2 |
|------|-------|----|----|----|
| 1 | `P1` sends `Prepare(1,1)`; all three promise | p=(1,1) | p=(1,1) | p=(1,1) |
| 2 | `P1` has a majority, sends `Accept(1,1,blue)`, but only `A0` receives it | acc=blue@(1,1) | - | - |
| 3 | `P2` sends `Prepare(1,2)`; only `A1` and `A2` receive it | unchanged | p=(1,2) | p=(1,2) |
| 4 | `A1`, `A2` report nothing accepted, so `P2` is free to propose `red`; both accept | unchanged | acc=red@(1,2) | acc=red@(1,2) |
| 5 | `P1`'s late `Accept(1,1,blue)` reaches `A1` and `A2`: `(1,1) < (1,2)`, refused | unchanged | unchanged | unchanged |
| 6 | `P2`'s `Accept` finally reaches `A0`: `(1,2) >= (1,1)`, accepted, overwriting `blue` | acc=red@(1,2) | | |

Two of three acceptors hold `red` after step 4, so `red` is **chosen** at that moment. `blue` was accepted by only one acceptor, so it was never chosen: a value accepted by a minority is just a rumour.

Now change one thing: in step 3, `P2` reaches `A0` and `A1` instead. `A0` reports `acc=blue@(1,1)`, so `P2` **must** propose `blue`; `red` is dropped, and `blue` is chosen. The two variants have different outcomes, and in both of them every acceptor ends up holding the same value. The replay in section 9 prints these tables for real.

## 5. Ballot numbers: why `(round, proposer id)`

Ballots must be **unique** (two proposers must never share one) and **totally ordered** (any two can be compared). A pair does both, and a proposer can always create one higher than anything it has seen.

```python
def next_ballot(highest_seen, pid):
    return (highest_seen[0] + 1, pid)

print(sorted([(1, 3), (2, 1), (1, 1), (2, 3), (1, 2)]))
# [(1, 1), (1, 2), (1, 3), (2, 1), (2, 3)]
print(next_ballot((4, 2), 1), next_ballot((4, 2), 3))
# (5, 1) (5, 3)
print((2, 1) > (1, 3))        # a higher round beats a higher id
# True
print(sorted((pid, rnd) for rnd in (1, 2) for pid in (1, 3)))   # the wrong order: id first
# [(1, 1), (1, 2), (3, 1), (3, 2)]
```

Design points:

- **Round first, id second.** With the order reversed (the last line), proposer 3's first ballot would beat proposer 1's tenth: proposer 3 would always win the duels, and proposer 1 could only catch up by an ever-larger round.
- **The id breaks ties and guarantees uniqueness.** Two proposers can both choose round 5; `(5, 1)` and `(5, 3)` are still different.
- **Learn from refusals.** A `Nack` tells the proposer the ballot it lost to, so its next round jumps past that one instead of creeping up one step at a time.
- **Never reuse a ballot.** A proposer that restarts must not start a ballot it may already have used. Persist the round, or recompute it from a safe upper bound.
- **Integers also work.** Many systems encode `round * N + id` in one number, which gives the same order.

## 6. The simulator

The simulator has a **network and scheduler** (`Sim`) with a seeded random generator, **acceptors** and **proposers**. The learner role is played by `Sim.chosen()`, which counts accepted ballots exactly as a learner would. Every run is repeatable.

```python
import random

NO_BALLOT = (0, 0)          # smaller than every real ballot (round, proposer id)

class Sim:
    """A seeded network and scheduler. It can drop, delay, duplicate and reorder messages."""
    def __init__(self, seed=0, n_acc=5, loss=0.0, dup=0.0, max_delay=3, trace=False):
        self.rng = random.Random(seed)
        self.loss, self.dup, self.max_delay = loss, dup, max_delay
        self.acceptor_ids = [f"A{i}" for i in range(n_acc)]
        self.quorum = n_acc // 2 + 1                      # a majority
        self.now, self.counter = 0, 0
        self.nodes, self.in_flight, self.groups = {}, [], None
        self.accepts = {}                                 # (slot, ballot, value) -> set of acceptor ids
        self.events = {}                                  # time -> scheduled actions (crashes, partitions)
        self.trace = [] if trace else None

    def add(self, node):
        self.nodes[node.id] = node
        return node

    def at(self, t, action):
        self.events.setdefault(t, []).append(action)

    def send(self, src, dst, msg):
        if self.groups is not None and not any(src in g and dst in g for g in self.groups):
            return                                        # the network is partitioned
        for _ in range(2 if self.rng.random() < self.dup else 1):          # maybe duplicate
            if self.rng.random() < self.loss:                              # maybe lose
                continue
            self.counter += 1
            delay = self.rng.randint(1, self.max_delay)                    # random delay => reordering
            self.in_flight.append((self.now + delay, self.counter, src, dst, msg))

    def deliver(self, item):
        _, _, src, dst, msg = item
        node = self.nodes[dst]
        if node.alive:                                    # a crashed node hears nothing
            if self.trace is not None:
                self.trace.append(f"t={self.now:<2} {src} -> {dst}  {describe(msg)}")
            node.handle(self, src, msg)

    def step(self):
        self.now += 1
        for action in self.events.pop(self.now, []):
            action()
        due = sorted(m for m in self.in_flight if m[0] <= self.now)
        self.in_flight = [m for m in self.in_flight if m[0] > self.now]
        for item in due:
            self.deliver(item)
        for node in list(self.nodes.values()):
            if node.alive and hasattr(node, "tick"):
                node.tick(self)

    def run(self, ticks):
        for _ in range(ticks):
            self.step()

    def flush(self, wanted):
        """A scripted adversary: deliver, right now, every in-flight message the test `wanted`."""
        while True:
            hit = [m for m in self.in_flight if wanted(m[2], m[3], m[4])]
            if not hit:
                return
            ids = {id(m) for m in hit}
            self.in_flight = [m for m in self.in_flight if id(m) not in ids]
            for item in sorted(hit):
                self.deliver(item)

    def record_accept(self, slot, ballot, value, acceptor):
        self.accepts.setdefault((slot, ballot, value), set()).add(acceptor)

    def chosen(self):
        """slot -> set of chosen values. A value is chosen once a majority accepted the same ballot."""
        out = {}
        for (slot, ballot, value), who in self.accepts.items():
            if len(who) >= self.quorum:
                out.setdefault(slot, set()).add(value)
        return out

def chosen_view(sim):
    return {slot: sorted(values) for slot, values in sim.chosen().items()}      # sorted: stable printing

def describe(m):
    extra = ""
    if "v" in m: extra = f" value={m['v']!r}"
    if m["type"] == "Promise": extra = f" accepted={m['accepted']}"
    return f"{m['type']:<8} ballot={m['b']}{extra}"


class Acceptor:
    """Remembers a promise and the last accepted proposal; both are written to 'disk' before replying."""
    def __init__(self, i, persist=True, ignore_promise=False):
        self.id, self.persist, self.ignore_promise = f"A{i}", persist, ignore_promise
        self.alive = True
        self.promised, self.accepted = NO_BALLOT, None    # accepted = (ballot, value) or None
        self.disk = (NO_BALLOT, None)

    def save(self):
        if self.persist:
            self.disk = (self.promised, self.accepted)

    def crash(self):
        self.alive = False

    def restart(self):
        self.alive = True
        self.promised, self.accepted = self.disk          # memory is gone; only the disk survives

    def handle(self, sim, src, m):
        b = m["b"]
        if m["type"] == "Prepare":
            if b > self.promised:                         # promise to ignore anything lower from now on
                self.promised = b
                self.save()
                sim.send(self.id, src, {"type": "Promise", "b": b, "accepted": self.accepted})
            else:
                sim.send(self.id, src, {"type": "Nack", "b": b, "promised": self.promised})
        elif m["type"] == "Accept":
            if b >= self.promised or self.ignore_promise:
                self.promised = max(self.promised, b)
                self.accepted = (b, m["v"])
                self.save()
                sim.record_accept(0, b, m["v"], self.id)
                sim.send(self.id, src, {"type": "Accepted", "b": b, "v": m["v"]})
            else:
                sim.send(self.id, src, {"type": "Nack", "b": b, "promised": self.promised})


class Proposer:
    def __init__(self, pid, value, start_at=1, jitter=0, timeout=12, ignore_accepted=False):
        self.id, self.pid, self.value = f"P{pid}", pid, value
        self.jitter, self.timeout, self.ignore_accepted = jitter, timeout, ignore_accepted
        self.alive = True
        self.round, self.max_seen = 0, 0
        self.ballot, self.phase, self.restart_at = None, "idle", start_at
        self.proposal, self.decided, self.rounds_started = None, None, 0

    def start(self, sim):                                 # begin phase 1 with a fresh, higher ballot
        self.round = max(self.round, self.max_seen) + 1
        self.ballot = (self.round, self.pid)              # (round, proposer id): unique and totally ordered
        self.phase, self.promises, self.accepts = 1, {}, set()
        self.deadline, self.restart_at = sim.now + self.timeout, None
        self.rounds_started += 1
        for a in sim.acceptor_ids:
            sim.send(self.id, a, {"type": "Prepare", "b": self.ballot})

    def retry(self, sim):                                 # schedule a new attempt, after a random back-off
        if self.restart_at is None:
            self.phase = "wait"
            self.restart_at = sim.now + (sim.rng.randint(0, self.jitter) if self.jitter else 0)

    def tick(self, sim):
        if self.decided is not None:
            return
        if self.phase in (1, 2) and sim.now >= self.deadline:
            self.retry(sim)
        if self.restart_at is not None and sim.now >= self.restart_at:
            self.start(sim)

    def handle(self, sim, src, m):
        if self.decided is not None or m["b"] != self.ballot:
            return                                        # stale reply from an older attempt
        kind = m["type"]
        if kind == "Promise" and self.phase == 1:
            self.promises[src] = m["accepted"]
            if len(self.promises) >= sim.quorum:
                prior = [a for a in self.promises.values() if a is not None]
                if prior and not self.ignore_accepted:
                    self.proposal = max(prior, key=lambda a: a[0])[1]     # THE RULE: adopt the highest-numbered accepted value
                else:
                    self.proposal = self.value                            # nothing accepted: free to use our own
                self.phase = 2
                for a in sim.acceptor_ids:
                    sim.send(self.id, a, {"type": "Accept", "b": self.ballot, "v": self.proposal})
        elif kind == "Accepted" and self.phase == 2:
            self.accepts.add(src)
            if len(self.accepts) >= sim.quorum:
                self.decided, self.phase = self.proposal, "done"
        elif kind == "Nack":
            self.max_seen = max(self.max_seen, m["promised"][0])           # learn how high the competition is
            self.retry(sim)
```

How it works: a message in flight is a tuple `(deliver_at, order, src, dst, msg)`; a random delay gives **reordering**, `dup` gives **duplicates**, `loss` gives **drops**, and `sim.groups` models a **partition**. Crashes and restarts are scheduled with `sim.at(t, ...)`. An acceptor writes its state to `disk` (inside `save`) **before** it replies; `restart` reloads only the disk copy. Proposers are not expected to be reliable: if one dies, another takes over with a higher ballot.

## 7. Experiment 1: a clean run

Three acceptors, one proposer, no failures, one tick of latency. This is the message flow of section 2, with every delivery printed.

```python
sim = Sim(seed=1, n_acc=3, max_delay=1, trace=True)
accs = [sim.add(Acceptor(i)) for i in range(3)]
p1 = sim.add(Proposer(1, "blue"))
sim.run(10)
print("\n".join(sim.trace))
# t=2  P1 -> A0  Prepare  ballot=(1, 1)
# t=2  P1 -> A1  Prepare  ballot=(1, 1)
# t=2  P1 -> A2  Prepare  ballot=(1, 1)
# t=3  A0 -> P1  Promise  ballot=(1, 1) accepted=None
# t=3  A1 -> P1  Promise  ballot=(1, 1) accepted=None
# t=3  A2 -> P1  Promise  ballot=(1, 1) accepted=None
# t=4  P1 -> A0  Accept   ballot=(1, 1) value='blue'
# t=4  P1 -> A1  Accept   ballot=(1, 1) value='blue'
# t=4  P1 -> A2  Accept   ballot=(1, 1) value='blue'
# t=5  A0 -> P1  Accepted ballot=(1, 1) value='blue'
# t=5  A1 -> P1  Accepted ballot=(1, 1) value='blue'
# t=5  A2 -> P1  Accepted ballot=(1, 1) value='blue'
print("P1 decided:", p1.decided, "| chosen:", chosen_view(sim))
# P1 decided: blue | chosen: {0: ['blue']}
```

Four message rounds: prepare, promise, accept, accepted. That is **two round trips** to decide one value, and only a majority has to answer (all three did here because nothing was lost; two would have been enough).

## 8. Experiment 2: a late proposer must adopt the chosen value

`P1` decides `blue`. Long afterwards `P2`, who wants `red` and knows nothing about the past, starts its own attempt.

```python
sim = Sim(seed=2, n_acc=3, max_delay=2, trace=True)
accs = [sim.add(Acceptor(i)) for i in range(3)]
p1 = sim.add(Proposer(1, "blue", start_at=1))
p2 = sim.add(Proposer(2, "red", start_at=30))             # wants "red", arrives long after "blue" was chosen
sim.run(60)
print("P1 decided:", p1.decided, "| P2 decided:", p2.decided, "| chosen:", chosen_view(sim))
# P1 decided: blue | P2 decided: blue | chosen: {0: ['blue']}
promises = [line for line in sim.trace if "-> P2" in line and "Promise" in line]
print("\n".join(promises))
# t=33 A0 -> P2  Promise  ballot=(1, 2) accepted=((1, 1), 'blue')
# t=34 A1 -> P2  Promise  ballot=(1, 2) accepted=((1, 1), 'blue')
# t=34 A2 -> P2  Promise  ballot=(1, 2) accepted=((1, 1), 'blue')
```

The promises tell `P2` that ballot `(1, 1)` already carries `blue`, so `P2` proposes `blue` at its own ballot `(1, 2)` (higher, since `(1, 2) > (1, 1)` in tuple order) and decides `blue`. The proposer **gave up its own value** to preserve agreement.

## 9. Experiment 3: replaying the hand trace

The scripted adversary `Sim.flush` delivers exactly the messages we choose, so we can force the schedule of section 4. The helper `deliver` picks messages by kind, sender and receiver; `show` prints every acceptor's state.

```python
def deliver(sim, kinds, src=None, dst=None):
    """Deliver now every in-flight message of these kinds, optionally only from/to chosen nodes."""
    src = {src} if isinstance(src, str) else src
    dst = {dst} if isinstance(dst, str) else dst
    sim.flush(lambda s, d, m: m["type"] in kinds and (src is None or s in src) and (dst is None or d in dst))

def show(sim, label):
    cells = []
    for node in sim.nodes.values():
        if isinstance(node, Acceptor):
            acc = "-" if node.accepted is None else f"{node.accepted[1]}@{node.accepted[0]}"
            cells.append(f"{node.id} p={node.promised} acc={acc}")
    print(f"{label:<26}" + " | ".join(cells))

def replay(p2_reaches):
    sim = Sim(seed=0, n_acc=3)
    for i in range(3): sim.add(Acceptor(i))
    p1 = sim.add(Proposer(1, "blue")); p2 = sim.add(Proposer(2, "red"))
    p1.start(sim); deliver(sim, {"Prepare"}, "P1")
    show(sim, "1 P1 prepared")
    deliver(sim, {"Promise"}, dst="P1"); deliver(sim, {"Accept"}, "P1", "A0")
    show(sim, "2 P1 Accept hits A0")
    p2.start(sim); deliver(sim, {"Prepare"}, "P2", set(p2_reaches))
    show(sim, "3 P2 prepares")
    deliver(sim, {"Promise"}, dst="P2")
    print("  P2 proposes:", p2.proposal)
    deliver(sim, {"Accept"}, "P2", set(p2_reaches))
    show(sim, "4 P2 Accept (same two)")
    deliver(sim, {"Accept"}, "P1")
    show(sim, "5 P1 late Accepts")
    deliver(sim, {"Accept"}, "P2")
    show(sim, "6 P2 Accept (third)")
    print("  chosen:", chosen_view(sim))

replay({"A1", "A2"})
# 1 P1 prepared             A0 p=(1, 1) acc=- | A1 p=(1, 1) acc=- | A2 p=(1, 1) acc=-
# 2 P1 Accept hits A0       A0 p=(1, 1) acc=blue@(1, 1) | A1 p=(1, 1) acc=- | A2 p=(1, 1) acc=-
# 3 P2 prepares             A0 p=(1, 1) acc=blue@(1, 1) | A1 p=(1, 2) acc=- | A2 p=(1, 2) acc=-
#   P2 proposes: red
# 4 P2 Accept (same two)    A0 p=(1, 1) acc=blue@(1, 1) | A1 p=(1, 2) acc=red@(1, 2) | A2 p=(1, 2) acc=red@(1, 2)
# 5 P1 late Accepts         A0 p=(1, 1) acc=blue@(1, 1) | A1 p=(1, 2) acc=red@(1, 2) | A2 p=(1, 2) acc=red@(1, 2)
# 6 P2 Accept (third)       A0 p=(1, 2) acc=red@(1, 2) | A1 p=(1, 2) acc=red@(1, 2) | A2 p=(1, 2) acc=red@(1, 2)
#   chosen: {0: ['red']}
replay({"A0", "A1"})
# 1 P1 prepared             A0 p=(1, 1) acc=- | A1 p=(1, 1) acc=- | A2 p=(1, 1) acc=-
# 2 P1 Accept hits A0       A0 p=(1, 1) acc=blue@(1, 1) | A1 p=(1, 1) acc=- | A2 p=(1, 1) acc=-
# 3 P2 prepares             A0 p=(1, 2) acc=blue@(1, 1) | A1 p=(1, 2) acc=- | A2 p=(1, 1) acc=-
#   P2 proposes: blue
# 4 P2 Accept (same two)    A0 p=(1, 2) acc=blue@(1, 2) | A1 p=(1, 2) acc=blue@(1, 2) | A2 p=(1, 1) acc=-
# 5 P1 late Accepts         A0 p=(1, 2) acc=blue@(1, 2) | A1 p=(1, 2) acc=blue@(1, 2) | A2 p=(1, 1) acc=blue@(1, 1)
# 6 P2 Accept (third)       A0 p=(1, 2) acc=blue@(1, 2) | A1 p=(1, 2) acc=blue@(1, 2) | A2 p=(1, 2) acc=blue@(1, 2)
#   chosen: {0: ['blue']}
```

The first replay is the table of section 4 row for row: `red` wins, because the acceptors `P2` reached had accepted nothing. In the second, `A0` (which holds `blue@(1, 1)`) is in `P2`'s majority, so `P2` is forced to propose `blue`. The only difference is **which majority the second proposer happened to reach**, and that is exactly what quorum intersection controls: whichever majority `P2` reaches, either it contains an acceptor that saw a chosen value, or no value has been chosen yet.

Look at the second replay's step 5: `A2` accepts the old `blue@(1, 1)` late, because `A2` never promised anything higher. That is fine; it is the same value.

## 10. How to read a Paxos trace

A trace is a flat list of deliveries. Reading one is a skill worth having, because real logs from Paxos-based systems look the same. Two proposers start almost together on a network with random delays:

```python
sim = Sim(seed=0, n_acc=3, max_delay=2, trace=True)
for i in range(3): sim.add(Acceptor(i))
p1 = sim.add(Proposer(1, "blue", start_at=1)); p2 = sim.add(Proposer(2, "red", start_at=2))
sim.run(40)
print("\n".join(sim.trace))
# t=3  P1 -> A0  Prepare  ballot=(1, 1)
# t=3  P1 -> A1  Prepare  ballot=(1, 1)
# t=3  P1 -> A2  Prepare  ballot=(1, 1)
# t=3  P2 -> A0  Prepare  ballot=(1, 2)
# t=3  P2 -> A1  Prepare  ballot=(1, 2)
# t=3  P2 -> A2  Prepare  ballot=(1, 2)
# t=4  A2 -> P1  Promise  ballot=(1, 1) accepted=None
# t=4  A1 -> P2  Promise  ballot=(1, 2) accepted=None
# t=4  A2 -> P2  Promise  ballot=(1, 2) accepted=None
# t=5  A0 -> P1  Promise  ballot=(1, 1) accepted=None
# t=5  A1 -> P1  Promise  ballot=(1, 1) accepted=None
# t=5  A0 -> P2  Promise  ballot=(1, 2) accepted=None
# t=5  P2 -> A1  Accept   ballot=(1, 2) value='red'
# t=5  P2 -> A2  Accept   ballot=(1, 2) value='red'
# t=6  P2 -> A0  Accept   ballot=(1, 2) value='red'
# t=6  P1 -> A2  Accept   ballot=(1, 1) value='blue'
# t=6  A1 -> P2  Accepted ballot=(1, 2) value='red'
# t=7  P1 -> A0  Accept   ballot=(1, 1) value='blue'
# t=7  P1 -> A1  Accept   ballot=(1, 1) value='blue'
# t=7  A2 -> P2  Accepted ballot=(1, 2) value='red'
# t=7  A2 -> P1  Nack     ballot=(1, 1)
# t=8  A0 -> P2  Accepted ballot=(1, 2) value='red'
# t=8  A1 -> P1  Nack     ballot=(1, 1)
# t=8  P1 -> A0  Prepare  ballot=(2, 1)
# t=8  P1 -> A2  Prepare  ballot=(2, 1)
# t=9  A0 -> P1  Nack     ballot=(1, 1)
# t=9  P1 -> A1  Prepare  ballot=(2, 1)
# t=10 A0 -> P1  Promise  ballot=(2, 1) accepted=((1, 2), 'red')
# t=10 A2 -> P1  Promise  ballot=(2, 1) accepted=((1, 2), 'red')
# t=11 A1 -> P1  Promise  ballot=(2, 1) accepted=((1, 2), 'red')
# t=11 P1 -> A0  Accept   ballot=(2, 1) value='red'
# t=11 P1 -> A1  Accept   ballot=(2, 1) value='red'
# t=11 P1 -> A2  Accept   ballot=(2, 1) value='red'
# t=12 A0 -> P1  Accepted ballot=(2, 1) value='red'
# t=12 A1 -> P1  Accepted ballot=(2, 1) value='red'
# t=12 A2 -> P1  Accepted ballot=(2, 1) value='red'
print(p1.decided, p2.decided, chosen_view(sim))
# red red {0: ['red']}
```

A reading recipe:

1. **Group by ballot.** Each ballot is one attempt. Here there are three: `(1, 1)` by `P1`, `(1, 2)` by `P2`, and `(2, 1)` by `P1` again.
2. **Find the promises.** `P2` collected `Promise` replies from `A1`, `A2` and `A0` at t=4 and t=5 and (nothing accepted yet) proposed its own `red`. `P1` also got a majority (`A2` and `A0`) but one tick later.
3. **Find the first majority of acceptances.** `P2`'s `Accept` reached `A1` and `A2` at t=5, so two of three acceptors held `red` at ballot `(1, 2)`: that is the moment `red` became chosen. `A0` followed at t=6, and the `Accepted` replies only reach `P2` at t=6 to t=8 (a learner on the acceptors' side would know earlier than the proposer).
4. **Explain every `Nack`.** `P1`'s `Accept(1, 1)` reached `A2` at t=6 and was refused at t=7: `A2` had already promised `(1, 2)`. The same happened at `A1` and `A0`. `P1`'s attempt was dead.
5. **Check the retry.** `P1` retried with `(2, 1)` (round 2: it learned of the competition). Its promises report `accepted=((1, 2), 'red')`, so `P1` proposed `red`, not its own `blue`. Both proposers now agree.

Whenever a proposer proposes a value different from its own, look for a `Promise` carrying `accepted=...`: it is the protocol's memory at work. A ballot with `Accept` and `Nack` lines but no `Accepted` lines, like `(1, 1)` here, is a dead end.

## 11. Experiment 4: minority failures

With `N = 2f + 1` acceptors a proposer needs a majority, so up to `f` crashed acceptors are fine and `f + 1` crashed acceptors stop everything. Check it for 3, 5 and 7 acceptors by crashing 0, 1, 2, ... of them at the start:

```python
for n in (3, 5, 7):
    outcome = []
    for down in range(n + 1):
        sim = Sim(seed=3, n_acc=n, max_delay=2)
        accs = [sim.add(Acceptor(i)) for i in range(n)]
        p = sim.add(Proposer(1, "blue"))
        for a in accs[:down]: sim.at(1, a.crash)
        sim.run(60)
        outcome.append("yes" if p.decided else "no")
    print(f"{n} acceptors, 0..{n} crashed -> decided:", " ".join(outcome))
# 3 acceptors, 0..3 crashed -> decided: yes yes no no
# 5 acceptors, 0..5 crashed -> decided: yes yes yes no no no
# 7 acceptors, 0..7 crashed -> decided: yes yes yes yes no no no no
```

With too many crashes the proposer keeps retrying but never collects a majority: it **stalls instead of guessing**, which is the price of safety.

A minority can also be **cut off by a partition**. Five acceptors. `P1` and `A0..A2` (a majority) are on one side; `P2` and `A3, A4` (a minority) on the other.

```python
sim = Sim(seed=4, n_acc=5, max_delay=2)
accs = [sim.add(Acceptor(i)) for i in range(5)]
p1 = sim.add(Proposer(1, "blue", start_at=1))
p2 = sim.add(Proposer(2, "red", start_at=1))
sim.groups = [{"P1", "A0", "A1", "A2"}, {"P2", "A3", "A4"}]
sim.run(60)
print("during partition: P1 decided", p1.decided, "| P2 decided", p2.decided, "| P2 attempts:", p2.rounds_started)
# during partition: P1 decided blue | P2 decided None | P2 attempts: 5
sim.groups = None
sim.run(60)
print("after healing:    P1 decided", p1.decided, "| P2 decided", p2.decided, "| chosen:", chosen_view(sim))
# after healing:    P1 decided blue | P2 decided blue | chosen: {0: ['blue']}
```

The majority side decides. The minority side keeps trying (5 attempts) but can never collect a majority of promises, so it cannot choose anything, including something wrong. When the partition heals, `P2`'s next prepare reaches acceptors that accepted `blue`, so it adopts `blue`. A minority cannot make progress, and it cannot make wrong progress.

## 12. What changes in real systems

- **Durability:** the promise and accepted value reach stable storage (flushed) before the reply; the simulator's `save()` stands for that.
- **A log, not one value:** a database decides a long sequence of commands. See [Multi-Paxos and Paxos Variants](../multi-paxos/README.md).
- **Learners and leaders:** acceptors (or a leader) announce results quickly, and timeouts keep competing proposers rare.

## 13. Common mistakes

- Treating a **majority of promises** as a decision. Only a majority of **accepts** for the **same ballot** means chosen.
- **Proposing your own value after a promise carried one**, or adopting an accepted value that is **not the highest-ballot one**.
- Counting acceptances for **different ballots** together.
- Using **non-unique ballots** (no proposer id), or ordering ballots by id before round.
- **Reusing a ballot** after a restart.
- Choosing quorums that **do not intersect** (for example 2 of 5).
- Confusing "accepted by someone" with "chosen": a value accepted by a minority can still be overwritten.
- Expecting every proposer to **decide its own value**: with `blue` already chosen, the late proposer for `red` must end up with `blue`.

## 14. Two real-world examples

**Example 1: Who owns shard 7?** (an illustrative scenario). A cluster must record exactly one owner for shard 7 in epoch 12. Two coordinators, each believing the old owner died, each propose themselves. Each acts as a proposer with its own ballot. One reaches a majority first; the other either is refused and retries with a higher ballot, or hears a promise already carrying the first coordinator's claim and adopts it. Both coordinators end up agreeing on one owner, and the loser knows to stand down.

**Example 2: A configuration epoch** (an illustrative scenario). A control plane stores "the cluster configuration is version 42" using one Paxos instance per version number. Every version is decided once and never changes, however many controllers race to publish it. A controller that was partitioned for an hour rejoins, runs phase 1 for version 42 and learns the already-chosen value instead of overwriting it.

## 15. Practice

1. With 7 acceptors, how many failures can you survive, and how large is a quorum? By how many acceptors, at least, do two quorums overlap?
2. In experiment 2, `P2` wanted `red` but decided `blue`. Which single line of `Proposer.handle` made that happen? Why is ballot `(1, 2)` higher than the earlier `(1, 1)`?
3. Show that a **quorum of 2 out of 5** is unsafe: use the simulator with `sim.quorum = 2` and a partition so that two proposers each reach a different pair of acceptors.
4. Predict, then check with `replay`: in the hand trace, suppose `P2`'s prepare reaches `A0` and `A2` (not `A1`). What does `P2` propose, and is any acceptor left holding `blue@(1, 1)` at the end?
5. A proposer has seen ballot `(4, 2)` and is proposer 3. What ballot does it use next? Which is higher, `(3, 1)` or `(2, 9)`? Why does the order of the pair matter?
6. With 4 acceptors, how large is a quorum and how many crashes can be survived? Predict, then run the crash experiment for 4 acceptors.

<details>
<summary>Solutions</summary>

1. `7 = 2f + 1` gives `f = 3`. A quorum is a majority: 4. Two quorums of 4 out of 7 overlap in at least `4 + 4 - 7 = 1` acceptor, and that overlap carries information from one decision to the next.
2. The line `self.proposal = max(prior, key=lambda a: a[0])[1]`: the promises reported `((1, 1), 'blue')`, so the proposer's own `red` is discarded. Ballots compare as tuples, round first, then proposer id: both have round 1, and 2 > 1, so `(1, 2) > (1, 1)`.
3. ```python
   sim = Sim(seed=0, n_acc=5, max_delay=1)
   sim.quorum = 2                                            # BUG: a "majority" of 2 out of 5
   for i in range(5): sim.add(Acceptor(i))
   p1 = sim.add(Proposer(1, "blue")); p2 = sim.add(Proposer(2, "red"))
   sim.groups = [{"P1", "A0", "A1"}, {"P2", "A2", "A3"}, {"A4"}]
   sim.run(40)
   print("quorum of 2 out of 5:", p1.decided, p2.decided)
   # quorum of 2 out of 5: blue red
   ```
   The quorums `{A0, A1}` and `{A2, A3}` share no acceptor, so nobody can tell `P2` about `blue`. Quorums must intersect: `2 + 2` is not more than 5.
4. `P2` reaches `A0`, which holds `blue@(1, 1)`, so it must propose `blue`. `A1` still has `p=(1, 1)` and gets `P1`'s late `Accept`, so for a moment it holds `blue@(1, 1)`; `P2`'s last `Accept` then overwrites it.
   ```python
   replay({"A0", "A2"})
   # 1 P1 prepared             A0 p=(1, 1) acc=- | A1 p=(1, 1) acc=- | A2 p=(1, 1) acc=-
   # 2 P1 Accept hits A0       A0 p=(1, 1) acc=blue@(1, 1) | A1 p=(1, 1) acc=- | A2 p=(1, 1) acc=-
   # 3 P2 prepares             A0 p=(1, 2) acc=blue@(1, 1) | A1 p=(1, 1) acc=- | A2 p=(1, 2) acc=-
   #   P2 proposes: blue
   # 4 P2 Accept (same two)    A0 p=(1, 2) acc=blue@(1, 2) | A1 p=(1, 1) acc=- | A2 p=(1, 2) acc=blue@(1, 2)
   # 5 P1 late Accepts         A0 p=(1, 2) acc=blue@(1, 2) | A1 p=(1, 1) acc=blue@(1, 1) | A2 p=(1, 2) acc=blue@(1, 2)
   # 6 P2 Accept (third)       A0 p=(1, 2) acc=blue@(1, 2) | A1 p=(1, 2) acc=blue@(1, 2) | A2 p=(1, 2) acc=blue@(1, 2)
   #   chosen: {0: ['blue']}
   ```
   At the end every acceptor holds `blue@(1, 2)`: no acceptor is left with the old ballot.
5. The next ballot is `(5, 3)`: one round above the highest seen, with its own id. `(3, 1) > (2, 9)` because round compares first. If the id came first, an unlucky proposer with a low id could never win a duel.
   ```python
   print(next_ballot((4, 2), 3), (3, 1) > (2, 9))
   # (5, 3) True
   ```
6. A majority of 4 is 3, so only `f = 1` crash is survivable: the same as with 3 acceptors. An even number of acceptors costs more and tolerates no more failures.
   ```python
   outcome = []
   for down in range(5):
       sim = Sim(seed=3, n_acc=4, max_delay=2)
       accs = [sim.add(Acceptor(i)) for i in range(4)]
       p = sim.add(Proposer(1, "blue"))
       for a in accs[:down]: sim.at(1, a.crash)
       sim.run(60)
       outcome.append("yes" if p.decided else "no")
   print("4 acceptors, 0..4 crashed -> decided:", " ".join(outcome))
   # 4 acceptors, 0..4 crashed -> decided: yes yes no no no
   ```

</details>

## 16. Check yourself

1. State the three requirements of single-decree consensus and what FLP says about them.
2. Name the three Paxos roles and give the committee analogy for each.
3. What does an acceptor promise in phase 1, and when does it accept in phase 2?
4. Which value must a proposer send in phase 2, and why the **highest**-numbered one?
5. Explain, using quorum intersection, why a value that has been chosen cannot be replaced.
6. In the hand trace, why was `blue` (accepted by `A0`) not chosen, and what happened to it?
7. Why is a ballot a pair `(round, proposer id)` and why does the round come first?
8. In a trace, how do you spot that a proposer abandoned its own value?

<details>
<summary>Answers</summary>

1. Agreement (no two different values chosen), validity (the chosen value was proposed by someone) and termination (a value is eventually chosen). FLP: with a fully asynchronous network and even one possible crash, no algorithm can guarantee termination, so Paxos keeps safety always and gives up liveness when the network misbehaves.
2. Proposers suggest values and drive the two phases (members bringing a motion). Acceptors make promises and accept proposals and are the fault-tolerant memory (voters with a notebook). Learners find out which value was chosen (the secretary reading the minutes).
3. In phase 1 it promises to ignore any ballot lower than the one in the `Prepare`, and reports the last proposal it accepted. In phase 2 it accepts an `Accept(b, v)` only if `b` is at least its current promise. Both are written to disk before replying.
4. If any promise reported an accepted value, the value attached to the **highest** ballot among them; otherwise its own value. The acceptor shared with the earlier majority reports a ballot at least as high as the chosen one, and by induction every ballot from the chosen one up to the new one carries the same value, so the highest is the only safe choice.
5. A chosen value was accepted by a majority. Any later proposer needs promises from a majority, which overlaps the first. The shared acceptor accepted the value before it promised the later ballot (otherwise it would have refused the accept), so its promise reveals the value (or a higher-ballot proposal with the same value) and the proposer must carry it forward.
6. Only one of three acceptors accepted it, which is not a majority. `P2`'s prepare reached `A1` and `A2`, which had accepted nothing, so `P2` proposed `red`; `A0`'s `blue` was overwritten by `red` when `P2`'s `Accept` finally arrived.
7. The pair must be unique and totally ordered. Round first means a proposer that has been trying for longer, or has learned of higher rounds, outranks a newcomer; the id only breaks ties and guarantees that no two proposers share a ballot.
8. Look for a `Promise` carrying `accepted=(ballot, value)` followed by an `Accept` from that proposer with that value instead of its own.

</details>

[Back to Distributed Systems](../README.md)
