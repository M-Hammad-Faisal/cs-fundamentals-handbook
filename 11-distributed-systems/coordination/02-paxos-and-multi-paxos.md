# Paxos and Multi-Paxos: Agreement from First Principles

**Prerequisites:** [Consensus and Raft](../consensus/01-consensus-and-raft.md), [Failures, time and clocks](../foundations/01-failures-time-and-clocks.md). **You will learn:** how **Paxos** gets a group of unreliable machines to agree on one value, why its single rule ("adopt the highest-numbered value you hear about") makes that agreement **safe**, and how **Multi-Paxos** turns the one-shot protocol into a replicated log. You will **run a message-passing simulator** that drops, delays, duplicates and reorders messages and crashes acceptors, watch each scenario, and run thousands of random schedules that check safety (and catch deliberate bugs).

## 1. In plain words

The [Raft lesson](../consensus/01-consensus-and-raft.md) built consensus around a strong leader. **Paxos** solves the same problem with a different, smaller idea, and it came first: Raft was designed (in the 2010s) partly because Paxos was considered hard to understand and to turn into a real system. Paxos is worth learning because it is the cleanest statement of *why* consensus is safe, and because many production systems use it or a close relative.

**The problem (single-decree consensus).** A group must record **one decision**, forever, for example "who owns shard 7 in epoch 12". Machines crash and restart, and messages are lost, delayed, duplicated and reordered. The requirements are the same as before:

- **Agreement (safety):** no two different values are ever chosen.
- **Validity:** the chosen value was proposed by someone (the protocol never invents one).
- **Termination (liveness):** if enough machines are up and the network is calm for long enough, a value is eventually chosen.

The **FLP result** says no algorithm can guarantee termination in a fully asynchronous system when even one machine may crash. Paxos is the classic answer: it **always** keeps safety, and it only promises liveness when things are reasonably calm. Remember this split, because it explains everything in section 8.

**An analogy: a committee with numbered ballots.** A committee must put exactly one decision into its minutes. Any member may bring a motion, and members come and go. To stop two motions both being "passed", the rules are:

1. Every motion carries a **ticket number**, unique and always increasing (member 2's third attempt is ticket `(3, 2)`).
2. Before pushing a motion with ticket `n`, a member **asks** the voters: "Promise not to support any motion numbered lower than `n`, and tell me the most recent motion you have already supported."
3. If a **majority** of voters promise, the member may proceed. But if any of them reported a previous motion, the member **must carry forward the one with the highest ticket** instead of their own. Only if nobody reports anything may they propose their own idea.
4. The member then asks the voters to **support** the motion. If a majority supports it, it is **chosen**: it is in the minutes.

The magic is in step 3: any later motion has to overlap with the earlier majority (two majorities always share a voter), and that shared voter tells the newcomer about the earlier motion.

**The three roles.**

| Role | Job | Everyday picture |
|------|-----|------------------|
| **Proposer** | Suggests a value, drives the two phases | A member bringing a motion |
| **Acceptor** | Votes: makes promises, accepts proposals. The fault-tolerant "memory" of the protocol | A voter who writes promises in a notebook |
| **Learner** | Finds out which value was chosen (counts acceptances, or is told) | The secretary reading the minutes |

In real systems one machine usually plays all three roles. With `N = 2f + 1` acceptors the protocol survives `f` crashed acceptors (3 acceptors survive 1, 5 survive 2), exactly like Raft.

## 2. The two phases, step by step

Each attempt by a proposer uses a **ballot** (a proposal number). We write a ballot as `(round, proposer id)`: tuples compare round first, then id, so every proposer has its own distinct, totally ordered numbers.

**Phase 1: prepare / promise.**

1. The proposer picks a ballot `b` higher than any it has used or seen, and sends `Prepare(b)` to all acceptors.
2. An acceptor receiving `Prepare(b)`: if `b` is **higher than any ballot it has promised**, it writes `promised = b` to disk, then replies `Promise(b, accepted)`, where `accepted` is the `(ballot, value)` it last accepted, or nothing. Otherwise it refuses (a `Nack` is an optional courtesy).

**Phase 2: accept / accepted.**

3. When the proposer has `Promise` replies from a **majority**, it chooses the value to propose: **if any promise carried an accepted value, use the value with the highest ballot; otherwise use its own value.** It sends `Accept(b, value)` to all acceptors.
4. An acceptor receiving `Accept(b, v)`: if `b` is **at least as high as its promise**, it records `accepted = (b, v)` (and `promised = b`) on disk and replies `Accepted(b, v)`. Otherwise it refuses.
5. A value is **chosen** when a **majority of acceptors** have accepted the **same ballot**. A learner (or the proposer) that sees a majority of `Accepted(b, v)` knows `v` is decided.

**A tiny worked example (3 acceptors `A0..A2`).** `P1` wants `blue`: it prepares ballot `(1,1)`, gets promises from all three (none have accepted anything), so it proposes `blue`; all three accept; `blue` is chosen. Later `P2`, wanting `red`, prepares ballot `(1,2)`. The promises say "I accepted `((1,1), blue)`", so `P2` must propose `blue`, not `red`. The decision is stable, and `P2` simply learns it.

### Why it is safe

The safety claim to remember: **once a value `v` is chosen at ballot `b`, every proposal with a higher ballot that any proposer ever sends carries the same value `v`.** Since acceptors only accept proposals that proposers send, no other value can ever be accepted at a higher ballot, so no different value can ever be chosen.

Why does the rule "adopt the value of the highest-numbered accepted proposal among the promises" guarantee this? Prove it by induction on the higher ballot `c`, with `c > b`:

- Suppose `(b, v)` was chosen, so a majority `Q1` accepted it.
- A proposer using ballot `c` collected promises from a majority `Q2`. Any two majorities share at least one acceptor `X`, so `X` is in both `Q1` and `Q2`.
- `X` accepted ballot `b`, and it replied to `Prepare(c)` with a promise. If `X` had promised `c` **before** accepting `b`, it would have **refused** `Accept(b)` because `b < c` (it only accepts ballots at least as high as its promise). Since it did accept `b`, it accepted `b` **before** promising `c`. So `X`'s promise reports an accepted proposal with a ballot of **at least `b`** (it may have accepted an even higher ballot, still below `c`, in between).
- So the highest accepted ballot `d` the proposer sees satisfies `b <= d < c`. If `d = b`, its value is `v`. If `b < d < c`, then by the induction hypothesis any proposal with ballot `d` carries `v`. Either way the proposer adopts `v`.

If **no** promise carries a value, then no value was chosen at any lower ballot (otherwise the shared acceptor would have reported it), so the proposer is free to propose its own. This argument is why "pick the **highest**" matters: lower-numbered accepted values may be stale leftovers, and only the highest one is guaranteed to agree with anything already chosen.

Two further rules make the argument work in a real system: acceptors must make their promise and their accepted value **durable before replying** (section 6 shows the disaster otherwise), and any two quorums must **intersect** (section 12 returns to this).

## 3. A Paxos simulator

The simulator has three parts: a **network and scheduler** (`Sim`) with a seeded random generator, **acceptors** and **proposers**. The learner role is played by `Sim.chosen()`, which counts accepted ballots exactly as a learner would (a value is chosen once a majority of acceptors accepted the same ballot). Every run is repeatable.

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

Notes on the design. A message in flight is a tuple `(deliver_at, order, src, dst, msg)`; a random delay gives **reordering** for free, `dup` gives **duplicates**, `loss` gives **drops**, and `sim.groups` models a **partition**. Crashes and restarts are scheduled with `sim.at(t, ...)`. An acceptor writes its state to `disk` (inside `save`) **before** it sends a reply; `restart` reloads only the disk copy. Proposers are not expected to be reliable: if one dies, another can take over with a higher ballot.

## 4. Experiment 1: a clean run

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

Four message rounds: prepare, promise, accept, accepted. That is **two round trips** to decide one value, and it needs only a majority to answer (all three answered here because nothing was lost; two would have been enough).

## 5. Experiment 2: a late proposer must adopt the chosen value

`P1` decides `blue`. Long afterwards `P2`, who wants `red` and knows nothing about the past, starts its own attempt.

```python
sim = Sim(seed=2, n_acc=3, max_delay=2, trace=True)
accs = [sim.add(Acceptor(i)) for i in range(3)]
p1 = sim.add(Proposer(1, "blue", start_at=1))
p2 = sim.add(Proposer(2, "red", start_at=30))             # wants "red", but arrives long after "blue" was chosen
sim.run(60)
print("P1 decided:", p1.decided, "| P2 decided:", p2.decided, "| chosen:", chosen_view(sim))
# P1 decided: blue | P2 decided: blue | chosen: {0: ['blue']}
promises = [line for line in sim.trace if "-> P2" in line and "Promise" in line]
print("\n".join(promises))
# t=33 A0 -> P2  Promise  ballot=(1, 2) accepted=((1, 1), 'blue')
# t=34 A1 -> P2  Promise  ballot=(1, 2) accepted=((1, 1), 'blue')
# t=34 A2 -> P2  Promise  ballot=(1, 2) accepted=((1, 1), 'blue')
```

The promises tell `P2` that ballot `(1, 1)` already carries `blue`, so `P2` proposes `blue` at its own ballot `(1, 2)` (a higher ballot, since `(1, 2) > (1, 1)` in tuple order) and decides `blue`. The proposer **gave up its own value** to preserve agreement. This is the safety rule at work.

## 6. Experiment 3: crashes, and what breaks without persistence

First, plain crashes of acceptors. With 5 acceptors a majority is 3, so two crashes are survivable and three are not:

```python
sim = Sim(seed=3, n_acc=5, max_delay=2)
accs = [sim.add(Acceptor(i)) for i in range(5)]
p1 = sim.add(Proposer(1, "blue", start_at=1))
sim.at(1, accs[0].crash); sim.at(1, accs[1].crash)
sim.run(40)
print("2 of 5 acceptors down ->", p1.decided)
# 2 of 5 acceptors down -> blue

sim = Sim(seed=3, n_acc=5, max_delay=2)
accs = [sim.add(Acceptor(i)) for i in range(5)]
p1 = sim.add(Proposer(1, "blue", start_at=1))
for a in accs[:3]: sim.at(1, a.crash)
sim.run(40)
print("3 of 5 acceptors down ->", p1.decided)
# 3 of 5 acceptors down -> None
```

With three down the proposer keeps retrying but never gets a majority: it **stalls instead of guessing**, which is the price of safety.

Now the subtle case: an acceptor that **restarts**. Here `P1` can only reach `A0` and `A1`, and they choose `blue`. Then `A0` crashes and restarts. Finally the network changes so that `P2` can reach `A0` and `A2`, an acceptor that never heard of `blue` and one that may have forgotten it:

```python
def amnesia_story(persist):
    sim = Sim(seed=5, n_acc=3, max_delay=1)
    accs = [sim.add(Acceptor(i, persist=persist)) for i in range(3)]
    p1 = sim.add(Proposer(1, "blue", start_at=1))
    p2 = sim.add(Proposer(2, "red", start_at=40))
    sim.groups = [{"P1", "A0", "A1"}, {"P2", "A2"}]       # P1 can only reach A0 and A1: they choose blue
    sim.at(20, accs[0].crash)
    sim.at(21, accs[0].restart)                           # A0 reboots
    sim.at(22, lambda: setattr(sim, "groups", [{"P2", "A0", "A2"}, {"P1", "A1"}]))   # now P2 reaches A0 and A2
    sim.run(100)
    return p1.decided, p2.decided, chosen_view(sim)

for persist in (True, False):
    print("persist =", persist, "->", amnesia_story(persist))
# persist = True -> ('blue', 'blue', {0: ['blue']})
# persist = False -> ('blue', 'red', {0: ['blue', 'red']})
```

With **persisted** state, `A0` still remembers it accepted `blue`, reports it to `P2`, and `P2` adopts it. Without persistence, `A0` wakes up with a blank memory: `P2`'s majority `{A0, A2}` reports nothing, `P2` happily proposes `red`, and **two different values are chosen**. The "shared voter" that the safety proof relies on lost its memory. This is why real implementations **flush the promise and the accepted value to durable storage (and wait for the flush to finish) before replying**.

## 7. Experiment 4: a minority partition

Five acceptors. `P1` and acceptors `A0..A2` (a majority) are on one side; `P2` and `A3, A4` (a minority) on the other.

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

The majority side decides. The minority side keeps trying (5 attempts) but can never collect a majority of promises, so it cannot choose anything, including something wrong. When the partition heals, `P2`'s next prepare reaches acceptors that accepted `blue`, so it adopts `blue` and learns the decision. A minority cannot make progress, and it cannot make wrong progress: the same trade-off as in Raft.

## 8. Liveness: dueling proposers and livelock

Safety never depends on timing, but progress does. Imagine two proposers that keep interrupting each other:

1. `P1` completes phase 1 with ballot `b1`. Its `Accept` messages are still in the network.
2. `P2` runs phase 1 with a higher ballot `b2`. The acceptors promise `b2`, so `P1`'s `Accept` messages are **rejected**.
3. `P1` starts again with an even higher ballot `b3`, and `P2`'s `Accept` messages are rejected in turn. Repeat forever.

Nothing is ever wrong, and nothing is ever decided: a **livelock**. It is easy to build with a scripted adversary that delivers messages in the worst order (`Sim.flush`):

```python
def duel(rounds):
    sim = Sim(seed=0, n_acc=3)
    for i in range(3): sim.add(Acceptor(i))
    p1 = sim.add(Proposer(1, "blue")); p2 = sim.add(Proposer(2, "red"))
    def only(p, kinds):
        return lambda s, d, m: m["b"] == p.ballot and m["type"] in kinds
    p1.start(sim); sim.flush(only(p1, {"Prepare", "Promise"}))     # P1 finishes phase 1; its Accepts wait in the network
    for _ in range(rounds):
        p2.start(sim); sim.flush(only(p2, {"Prepare", "Promise", "Nack"}))   # P2 steals the promises
        sim.flush(only(p1, {"Accept", "Nack"}))                        # P1's Accepts arrive too late: rejected
        p1.start(sim); sim.flush(only(p1, {"Prepare", "Promise", "Nack"}))   # P1 steals them back
        sim.flush(only(p2, {"Accept", "Nack"}))                        # P2's Accepts arrive too late: rejected
    return p1, p2, sim

p1, p2, sim = duel(5)
print("after 5 duels: decided =", p1.decided, p2.decided, "| ballots used:", p1.ballot, p2.ballot, "| chosen:", chosen_view(sim))
# after 5 duels: decided = None None | ballots used: (10, 1) (9, 2) | chosen: {}
```

Ballots climb without end (round 10 already) and nothing is chosen. This is the adversarial case. On a real network, random delays break the symmetry most of the time, but the proposers still waste many attempts. The standard remedy is a **randomised back-off**: after being rejected, wait a random time before retrying, so one proposer usually finishes both phases alone. Three proposers starting at the same moment, on a network with random delays of 1 to 3 ticks, 300 seeds:

```python
def attempts_until_decided(seed, jitter, limit=300):
    sim = Sim(seed, n_acc=3, max_delay=3)
    for i in range(3): sim.add(Acceptor(i))
    ps = [sim.add(Proposer(k, f"v{k}", start_at=1, jitter=jitter, timeout=8)) for k in (1, 2, 3)]
    for _ in range(limit):
        sim.step()
        if any(p.decided is not None for p in ps):
            break
    return sum(p.rounds_started for p in ps)

for jitter in (0, 16):
    runs = [attempts_until_decided(s, jitter) for s in range(300)]
    print(f"back-off up to {jitter:>2} ticks: average attempts {sum(runs) / len(runs):.2f}, worst run {max(runs)}")
# back-off up to  0 ticks: average attempts 8.71, worst run 27
# back-off up to 16 ticks: average attempts 4.58, worst run 18
```

The back-off roughly halves the wasted attempts here. It does not remove the possibility of livelock (nothing can, by FLP), it only makes it very unlikely. What practical systems do:

- **Elect a distinguished proposer (a leader)** and send all proposals through it, so competition is rare. This is the idea behind Multi-Paxos (section 10).
- Elect that leader with **timeouts and leases**, plus randomised or exponential back-off when two nodes both think they should lead.
- Remember the crucial point: **safety does not rely on the leader being unique**. If a failure detector is wrong and two proposers run at once, the worst outcome is lost time, never two decided values. This is why leader election can use imperfect timeouts.

## 9. Testing safety with thousands of random schedules

Scenarios show that the protocol works in cases we thought of. A **randomised test** looks for cases we did not think of. The harness below builds a hostile world per seed (3 or 5 acceptors, 2 to 5 proposers, up to 60 percent message loss, duplicates, long delays, random acceptor crashes and restarts, partitions that come and go) and checks, after 300 ticks, that **at most one value was ever chosen** and that every proposer's decision is that value.

```python
def random_run(seed, persist=True, ignore_accepted=False, ignore_promise=False):
    """One hostile schedule. Returns (safe, decided): safe means at most one value was ever chosen."""
    r = random.Random(seed * 7919 + 13)                   # scenario generator, separate from the network's
    n_acc = r.choice([3, 5])
    sim = Sim(seed, n_acc=n_acc, loss=r.choice([0.0, 0.2, 0.4, 0.6]), dup=r.choice([0.0, 0.2]), max_delay=r.choice([2, 4, 8]))
    accs = [sim.add(Acceptor(i, persist, ignore_promise)) for i in range(n_acc)]
    props = [sim.add(Proposer(p, f"v{p}", start_at=r.randint(1, 40), jitter=r.choice([0, 6, 20]),
                              timeout=r.randint(6, 16), ignore_accepted=ignore_accepted))
             for p in range(1, r.randint(2, 5) + 1)]
    for _ in range(r.randint(2, 8)):                      # random crash + restart of acceptors
        t, a = r.randint(1, 200), r.choice(accs)
        sim.at(t, a.crash)
        sim.at(t + r.randint(1, 30), a.restart)
    for _ in range(r.randint(0, 3)):                      # random partitions that later heal
        t = r.randint(1, 200)
        ids = list(sim.nodes); r.shuffle(ids); cut = r.randint(1, len(ids) - 1)
        sim.at(t, lambda g=[set(ids[:cut]), set(ids[cut:])]: setattr(sim, "groups", g))
        sim.at(t + r.randint(10, 60), lambda: setattr(sim, "groups", None))
    sim.run(300)
    chosen = sim.chosen().get(0, set())
    decided = {p.decided for p in props if p.decided is not None}
    safe = len(chosen) <= 1 and len(decided) <= 1 and decided <= chosen
    return safe, bool(decided)

RUNS = 3000
results = [random_run(s) for s in range(RUNS)]
print("correct Paxos: unsafe runs:", sum(not safe for safe, _ in results), "of", RUNS,
      "| runs where someone decided:", sum(d for _, d in results))
# correct Paxos: unsafe runs: 0 of 3000 | runs where someone decided: 1384
```

Zero unsafe runs, even though fewer than half of the runs managed to decide anything (heavy loss and partitions stop progress; that is liveness, not safety). Now the same test with **deliberate bugs**, each breaking one rule from section 2:

```python
for label, flags in [("proposer ignores accepted values", {"ignore_accepted": True}),
                     ("acceptor does not persist state", {"persist": False}),
                     ("acceptor ignores its promises", {"ignore_promise": True})]:
    bad = sum(not random_run(s, **flags)[0] for s in range(RUNS))
    print(f"bug: {label:<34} unsafe runs: {bad} of {RUNS}")
# bug: proposer ignores accepted values   unsafe runs: 1754 of 3000
# bug: acceptor does not persist state    unsafe runs: 225 of 3000
# bug: acceptor ignores its promises      unsafe runs: 232 of 3000
```

All three bugs are caught, which is evidence that the harness is sharp enough to notice a broken rule. The first bug is caught most often because it breaks the central rule whenever a second proposer arrives after something was accepted; the other two need a particular timing (a crash at the wrong moment, a late `Accept` after a newer promise). Zero failures on 3000 schedules is evidence, not a proof (production systems also use formal models such as TLA+ and fault-injection tools such as Jepsen), but a protocol bug that survives this kind of test is rare.

## 10. Multi-Paxos: from one decision to a log

A database does not decide one value, it decides a long **sequence of commands** (the replicated log, as in Raft). The naive approach runs a separate single-decree Paxos instance for each **slot** (log position): slot 1, slot 2, and so on. That costs two round trips per command. **Multi-Paxos** removes the waste with one observation:

> Phase 1 does not depend on the value. A proposer can run phase 1 **once**, for **all slots at once**, and then run only phase 2 for each new command, as long as nobody preempts it with a higher ballot.

So a **stable leader** does phase 1 once. After that each client command costs one round trip: `Accept` to everyone, `Accepted` back from a majority.

**Taking over after a leader failure.** A new leader runs phase 1 with one ballot. Each acceptor's promise lists **every slot it has accepted**. The new leader then:

1. For each slot, takes the value with the **highest ballot** among the promises (the same safety rule as before), and **re-proposes** it under its own ballot.
2. For a **gap** (a slot below the highest known slot where no promise reported anything), proposes a **no-op**, a command that does nothing, so the log has no holes before it. Any value there would have been reported if it could have been chosen, so a no-op is safe.
3. Resumes with new commands in the next free slot.

```python
NOOP = "no-op"

class LogAcceptor:
    """A Paxos acceptor for a whole log: one promise for the ballot, one accepted proposal per slot."""
    def __init__(self, i):
        self.id, self.alive = f"A{i}", True
        self.promised, self.accepted = NO_BALLOT, {}      # accepted: slot -> (ballot, value); assumed persisted

    def handle(self, sim, src, m):
        b = m["b"]
        if m["type"] == "Prepare":                        # ONE prepare covers every slot
            if b > self.promised:
                self.promised = b
                sim.send(self.id, src, {"type": "Promise", "b": b, "accepted": dict(self.accepted)})
            else:
                sim.send(self.id, src, {"type": "Nack", "b": b})
        elif m["type"] == "Accept":
            if b >= self.promised:
                self.promised = b
                self.accepted[m["slot"]] = (b, m["v"])
                sim.record_accept(m["slot"], b, m["v"], self.id)
                sim.send(self.id, src, {"type": "Accepted", "b": b, "slot": m["slot"]})
            else:
                sim.send(self.id, src, {"type": "Nack", "b": b})

class Leader:
    def __init__(self, lid, adopt_old_values=True):
        self.id, self.lid, self.alive = f"L{lid}", lid, True
        self.adopt_old_values = adopt_old_values          # False is a deliberate bug used in a test below
        self.round, self.ballot, self.state = 0, None, "idle"
        self.next_slot, self.pending, self.acks = 1, {}, {}

    def campaign(self, sim):                              # phase 1, done once for all slots
        self.round += 1
        self.ballot, self.state, self.promises = (self.round, self.lid), "preparing", {}
        for a in sim.acceptor_ids:
            sim.send(self.id, a, {"type": "Prepare", "b": self.ballot})

    def propose(self, sim, slot, value):                  # phase 2 only
        self.pending[slot], self.acks[slot] = value, set()
        for a in sim.acceptor_ids:
            sim.send(self.id, a, {"type": "Accept", "b": self.ballot, "slot": slot, "v": value})

    def submit(self, sim, command):
        if self.state != "leading":
            return False
        self.propose(sim, self.next_slot, command)
        self.next_slot += 1
        return True

    def handle(self, sim, src, m):
        if m["b"] != self.ballot:
            return
        if m["type"] == "Promise" and self.state == "preparing":
            self.promises[src] = m["accepted"]
            if len(self.promises) >= sim.quorum:
                best = {}                                 # slot -> highest-ballot accepted proposal heard
                for accepted in self.promises.values():
                    for slot, (b, v) in accepted.items():
                        if slot not in best or b > best[slot][0]:
                            best[slot] = (b, v)
                if not self.adopt_old_values:
                    best = {}
                top = max(best, default=0)
                for slot in range(1, top + 1):            # re-propose old values; fill gaps with no-ops
                    self.propose(sim, slot, best[slot][1] if slot in best else NOOP)
                self.next_slot, self.state = top + 1, "leading"
        elif m["type"] == "Accepted" and m["slot"] in self.acks:
            self.acks[m["slot"]].add(src)
        elif m["type"] == "Nack":
            self.state = "deposed"                        # someone else has a higher ballot

def log_prefix(sim):
    """The commands every replica may safely apply: slots 1, 2, 3, ... up to the first gap."""
    chosen, out, slot = sim.chosen(), [], 1
    while slot in chosen:
        (value,) = chosen[slot]
        out.append(value)
        slot += 1
    return out
```

(Simplifications: acceptors never lose state, there is no client protocol, no snapshotting and no membership change. A real system also tells replicas which slots are chosen so they can apply them, and lets a lagging replica catch up.)

### Experiment 5: steady state, a failed leader, a gap

Leader `L1` is elected and commits three commands. Then it fails in an awkward way: its `Accept` for slot 4 never leaves (it is cut off), and its `Accept` for slot 5 reaches only acceptor `A1`. `L1` then crashes. Leader `L2` takes over using a majority that includes `A1`.

```python
sim = Sim(seed=1, n_acc=5, max_delay=1)
for i in range(5): sim.add(LogAcceptor(i))
L1 = sim.add(Leader(1)); L2 = sim.add(Leader(2))
L1.campaign(sim); sim.run(4)
print("L1 state:", L1.state, "| messages for the one-off prepare phase:", sim.counter)
# L1 state: leading | messages for the one-off prepare phase: 10
before = sim.counter
for cmd in ["set x=1", "set y=2", "set x=3"]:
    L1.submit(sim, cmd)
sim.run(3)
print("log:", log_prefix(sim), "| messages per command:", (sim.counter - before) // 3)
# log: ['set x=1', 'set y=2', 'set x=3'] | messages per command: 10

sim.groups = [{"L1"}, {"L2", "A0", "A1", "A2", "A3", "A4"}]     # slot 4: L1 is isolated, its Accepts never leave
L1.submit(sim, "set z=4")
sim.groups = [{"L1", "A1"}, {"L2", "A0", "A2", "A3", "A4"}]     # slot 5: only acceptor A1 hears L1
L1.submit(sim, "set w=5"); sim.run(3)
L1.alive = False                                                # L1 crashes
print("chosen so far:", {s: sorted(v) for s, v in sim.chosen().items()})
# chosen so far: {1: ['set x=1'], 2: ['set y=2'], 3: ['set x=3']}
print("A1 accepted slots:", sorted(sim.nodes["A1"].accepted), "| A0 accepted slots:", sorted(sim.nodes["A0"].accepted))
# A1 accepted slots: [1, 2, 3, 5] | A0 accepted slots: [1, 2, 3]

sim.groups = [{"L2", "A1", "A2", "A3"}, {"L1", "A0", "A4"}]     # L2 can reach a majority that includes A1
L2.campaign(sim); sim.run(4)
L2.submit(sim, "set v=6"); sim.run(3)
print("L2 state:", L2.state, "| L2 next free slot:", L2.next_slot)
# L2 state: leading | L2 next free slot: 7
print("log:", log_prefix(sim))
# log: ['set x=1', 'set y=2', 'set x=3', 'no-op', 'set w=5', 'set v=6']
for slot, (b, v) in sorted(sim.nodes["A2"].accepted.items()):
    print(f"A2 slot {slot}: ballot {b} value {v!r}")
# A2 slot 1: ballot (1, 2) value 'set x=1'
# A2 slot 2: ballot (1, 2) value 'set y=2'
# A2 slot 3: ballot (1, 2) value 'set x=3'
# A2 slot 4: ballot (1, 2) value 'no-op'
# A2 slot 5: ballot (1, 2) value 'set w=5'
# A2 slot 6: ballot (1, 2) value 'set v=6'
```

What happened:

- **Phase 1 once:** 10 messages (5 prepares, 5 promises) to become leader. After that each command cost **10 messages** (5 accepts, 5 accepted) and one round trip, half the 20 messages of full single-decree Paxos for one value with 5 acceptors.
- **The old leader's half-finished work:** slot 5 (`set w=5`) was accepted by `A1` only, so it was **not** chosen, but `A1` remembered it. Slot 4 was accepted by nobody.
- **The new leader's phase 1** heard from `A1`, `A2` and `A3`. `A1`'s promise listed slot 5, so `L2` **re-proposed `set w=5`** at its own ballot (it might have been chosen, so it must be kept). Nobody reported slot 4, so `L2` filled the **gap with a no-op**, and carried on at slot 6.
- The final log (and `A2`'s accepted slots) shows no command lost, none duplicated and no hole.

Applying the log in order, up to the first gap, is what lets every replica run the same state machine. `log_prefix` is that rule: a replica may apply slot `k` only when slots `1..k-1` are all decided.

### Safety test for the log

The same style of randomised test works for Multi-Paxos: 3 leaders campaign and submit commands at random times, with message loss, duplicates, partitions and leader crashes. After each run, every slot must have **at most one chosen value**. The second line plants a bug: a new leader ignores what the promises report and starts a fresh log.

```python
def random_log_run(seed, adopt_old_values=True):
    r = random.Random(seed * 104729 + 5)
    sim = Sim(seed, n_acc=5, loss=r.choice([0.0, 0.2, 0.4]), dup=0.1, max_delay=r.choice([2, 5]))
    for i in range(5): sim.add(LogAcceptor(i))
    leaders = [sim.add(Leader(k, adopt_old_values)) for k in (1, 2, 3)]
    for L in leaders:
        for _ in range(r.randint(1, 3)):                  # each leader (re)campaigns at random moments
            sim.at(r.randint(1, 150), lambda L=L: L.alive and L.campaign(sim))
        for j in range(r.randint(2, 6)):                  # and tries to submit commands at random moments
            sim.at(r.randint(5, 200), lambda L=L, j=j: L.alive and L.submit(sim, f"{L.id}-cmd{j}"))
    for _ in range(r.randint(0, 4)):                      # leaders crash for good
        sim.at(r.randint(1, 200), lambda L=r.choice(leaders): setattr(L, "alive", False))
    for _ in range(r.randint(0, 3)):                      # partitions come and go
        t = r.randint(1, 200)
        ids = list(sim.nodes); r.shuffle(ids); cut = r.randint(1, len(ids) - 1)
        sim.at(t, lambda g=[set(ids[:cut]), set(ids[cut:])]: setattr(sim, "groups", g))
        sim.at(t + r.randint(10, 60), lambda: setattr(sim, "groups", None))
    sim.run(300)
    safe = all(len(values) == 1 for values in sim.chosen().values())
    return safe, (len(log_prefix(sim)) if safe else 0)

RUNS = 2000
good = [random_log_run(s) for s in range(RUNS)]
print("correct Multi-Paxos: unsafe runs:", sum(not ok for ok, _ in good), "of", RUNS, "| longest agreed log prefix:", max(n for _, n in good))
# correct Multi-Paxos: unsafe runs: 0 of 2000 | longest agreed log prefix: 8
bad = sum(not random_log_run(s, adopt_old_values=False)[0] for s in range(RUNS))
print("leader ignores old values: unsafe runs:", bad, "of", RUNS)
# leader ignores old values: unsafe runs: 227 of 2000
```

## 11. Paxos and Raft side by side

Raft and Multi-Paxos are close relatives: both replicate a log with a majority, both tolerate `f` failures out of `2f + 1`, both separate "who leads" from "what is safe". Raft's authors made several choices **explicit and restrictive** to make the algorithm easier to understand and implement. A comparison (descriptions of Raft as in its published paper):

| Topic | Multi-Paxos | Raft |
|-------|-------------|------|
| Core guarantee | A value chosen in a slot is never changed | A committed entry is never lost or changed |
| Numbering | **Ballot** (proposal number) | **Term** (one leader per term at most) |
| Leader | An optimisation: safety holds with several competing proposers | **Strong leader** by design: entries flow only from the leader to followers |
| Who may become leader | Anyone: phase 1 **fetches** missing values from the acceptors | Only a candidate whose log is **at least as up to date** as a majority's (the election rule) |
| Log shape | Slots may be **filled out of order**, gaps are patched with no-ops | Logs have **no holes**: **log matching** (same index and term means the same prefix) |
| Replication check | Per-slot accept rule against the ballot promise | `AppendEntries` checks the previous entry (index, term) and the follower rolls back conflicts |
| Commit rule | Chosen once a majority accepted the same ballot | Committed once a majority stored it, and the leader only counts entries of its **own term** directly |
| Membership changes | Left to the implementer (common approach: store the configuration in the log itself) | Specified: **joint consensus**, or the simpler change of one server at a time |
| Specification | The single-decree core is short and rigorous; the full replicated system is **not fully specified** in the original paper | Complete specification including election, replication, membership and snapshots |

Why Paxos has a reputation for being **hard to implement correctly**: the single-decree protocol fits on a page, but a working system needs everything around it: leader election, a log with gaps and no-ops, catching up lagging replicas, snapshots and log truncation, membership changes, durable storage with correct flushing, and reads (a leader may be stale, so reads need a lease or a round of agreement). The original description leaves those parts to the implementer, and published engineering reports (for example Google's "Paxos Made Live") describe how much work and testing the gap needed. Raft's contribution was to specify the whole path, not to change the core idea.

**Variants you will see named** (stated briefly, details vary by system):

- **Viewstamped Replication** is a replicated-log protocol from the late 1980s (Oki and Liskov) built around a primary and numbered views, which has a lot in common with Multi-Paxos and Raft.
- **Fast Paxos** lets a client send directly to acceptors to save a message delay when there is no conflict, at the price of larger quorums and a recovery path when proposals collide.
- **EPaxos** (Egalitarian Paxos) has no fixed leader: any replica can lead a command, and it tracks dependencies so commands that do not conflict can commit without being globally ordered. Correctness is more subtle.
- **Flexible Paxos** observes that only the **phase 1 quorum and the phase 2 quorum must intersect**; they do not each need to be a majority. A system can use a small phase-2 quorum (cheap commits) and a large phase-1 quorum (rare leader changes).
- **Cheap Paxos, Mencius, Generalized Paxos** and others exist too; searching for them is a good next step once the basics are solid.

## 12. Where it shows up, and what real systems add

Paxos-family consensus appears in many places (check each system's own documentation, since protocols evolve):

- **Lock and coordination services:** Google's Chubby lock service is described in its paper as built on Paxos. Open-source services you may use directly are ZooKeeper (it uses its own protocol, Zab, which is related in spirit) and etcd and Consul (which use Raft).
- **Replicated databases:** Google's Spanner paper describes Paxos groups replicating each shard. Many other distributed databases use Paxos or Raft per shard or range.
- **Compare-and-set in a leaderless store:** Apache Cassandra's **lightweight transactions** (for statements such as `INSERT ... IF NOT EXISTS`) use a Paxos-based protocol per partition, so concurrent conditional writes agree on one winner. It costs several round trips compared with a normal write, which is why it is used sparingly.
- Many other systems use Raft, Zab or a custom protocol, and the choice is often historical.

**What changes in a real system** compared with our simulation:

- **Durability:** promises and accepted values must reach stable storage (and be flushed) before the reply is sent. Storage that acknowledges a flush it has not performed breaks the proof (see section 6).
- **Quorum choice and membership change:** which nodes form a quorum is itself state that must be agreed on, and a change of membership has to keep old and new quorums intersecting.
- **Batching and pipelining:** a leader batches many commands per message and sends the next `Accept` without waiting for the previous one to be answered.
- **Reads:** a stale leader could serve old data, so linearizable reads use leases, a read through the log, or a quorum check.
- **Flow control, snapshots, catch-up** for replicas that were down for a long time.
- **Failure detection and leader election** with timeouts and back-off (section 8).

**Quorum intersection is the invariant to remember.** Paxos is safe because any phase 1 quorum shares an acceptor with any earlier phase 2 quorum. Majorities guarantee this, but so would other schemes (that is the idea behind Flexible Paxos). Break the intersection and safety goes with it (practice problem 4).

## 13. Common mistakes

- Treating the **leader as the source of safety**. In Paxos, safety comes from the acceptors' rules; a leader (or several competing proposers) only affects liveness.
- **Not persisting** the promise and the accepted value before replying, or not waiting for the flush. A reboot at the wrong moment can then choose two values.
- Having a proposer **propose its own value after hearing a promise that carries one**, or adopting an accepted value that is **not the highest-ballot one**.
- Using **non-unique ballots**. Two proposers with the same ballot can both get promises and send different values; include a unique proposer id in the ballot.
- **Reusing a ballot** after a restart (a proposer must never start a ballot it may already have used; persist or recompute from a higher bound).
- Declaring a value decided after **a majority of promises** (instead of a majority of **accepts**), or counting acceptances for **different ballots** together.
- Choosing quorums that **do not intersect** (for example "2 of 5").
- Expecting Paxos to **guarantee progress**: it guarantees safety, and progress only under calm conditions.
- Forgetting **gaps** in a Multi-Paxos log: a replica must not skip a slot, and a new leader must fill unknown slots with no-ops before moving on.
- Implementing it from a blog summary without a **randomised or model-checked test**: subtle interleavings are exactly where bugs live.

## 14. Two real-world examples

**Example 1: The disk that told a white lie** (an illustrative scenario). A team ran a three-node configuration service with a Paxos-style protocol and tested it by killing nodes at random. In production, one machine's storage controller acknowledged writes from its cache before they were on disk. After a power cut, that node came back having forgotten a promise it had made. A competing proposer collected promises from it and another node, learned nothing about the earlier decision, and recorded a different owner for the same resource epoch. The protocol was correct; the assumption "acknowledged means durable" was not. The fix was a storage configuration that honours flushes, plus a test that restarts acceptors with their memory wiped to prove the property that matters.

**Example 2: Two clients, one username** (an illustrative scenario). In a database that offers a compare-and-set built on single-decree consensus per key, two signup requests for the same username arrive at nearly the same moment on different coordinator nodes. Each acts as a proposer for that key. One gets a majority of promises first; the other either is rejected and retries with a higher ballot, or hears a promise that already carries the first request's value and is obliged to adopt it. Both coordinators end up agreeing on one owner; the loser reports "name taken". Under heavy contention on one key the retries (a duel) slow everything, which is why the practical advice is to avoid hot keys in conditional writes.

## 15. Practice

1. With 7 acceptors, how many failures can you survive, and how large is a quorum? By how many acceptors, at least, do two quorums overlap?
2. In experiment 2, `P2` wanted `red` but decided `blue`. Which single line of `Proposer.handle` made that happen? Why is ballot `(1, 2)` higher than the earlier `(1, 1)`?
3. Run the "proposer ignores accepted values" bug on seeds `0, 1, 2, ...` and find the first seed that fails. Then describe in three steps how that bug makes two values chosen.
4. Show that a **quorum of 2 out of 5** is unsafe: use the simulator with `sim.quorum = 2` and a partition so that two proposers each reach a different pair of acceptors.
5. Why must an acceptor flush its promise and accepted value to disk **before** replying? Give the interleaving from experiment 3 in your own words.
6. With 7 acceptors, how many messages does a Multi-Paxos leader need for one command once it is established? Predict it, then check it, and compare with the cost of a full single-decree run.

<details>
<summary>Solutions</summary>

1. `7 = 2f + 1` gives `f = 3`. A quorum is a majority: 4. Two quorums of 4 out of 7 overlap in at least `4 + 4 - 7 = 1` acceptor, and that overlap is what carries information from one decision to the next.
2. The line `self.proposal = max(prior, key=lambda a: a[0])[1]`: the promises reported `((1, 1), 'blue')`, so the proposer's own `red` is discarded. Ballots are compared as tuples, first by round and then by proposer id: both have round 1, and proposer id 2 is greater than 1, so `(1, 2) > (1, 1)`.
3. ```python
   first_bad = next(s for s in range(3000) if not random_run(s, ignore_accepted=True)[0])
   print("first failing seed for the 'ignore accepted values' bug:", first_bad)
   # first failing seed for the 'ignore accepted values' bug: 1
   ```
   The story: (a) `P1` runs both phases and a majority accepts `v1`, so `v1` is chosen; (b) `P2` later runs phase 1 with a higher ballot and its promises report `v1`, but the buggy proposer ignores them and proposes `v2`; (c) the acceptors accept `v2` (its ballot is higher than their promises), so a majority has accepted `v2` too, and two values are chosen.
4. ```python
   sim = Sim(seed=0, n_acc=5, max_delay=1)
   sim.quorum = 2                                            # BUG: a "majority" of 2 out of 5
   for i in range(5): sim.add(Acceptor(i))
   p1 = sim.add(Proposer(1, "blue")); p2 = sim.add(Proposer(2, "red"))
   sim.groups = [{"P1", "A0", "A1"}, {"P2", "A2", "A3"}, {"A4"}]
   sim.run(40)
   print("quorum of 2 out of 5:", p1.decided, p2.decided)
   # quorum of 2 out of 5: blue red
   ```
   The two quorums `{A0, A1}` and `{A2, A3}` share no acceptor, so nobody can tell `P2` about `blue`. Quorums must intersect: `2 + 2` is not more than 5.
5. `A0` accepted `blue` and then crashed and restarted with an empty memory. When `P2` asked `A0` for a promise, `A0` reported "nothing accepted", and `P2`'s majority `{A0, A2}` had no memory of `blue`, so `P2` proposed `red` and got it accepted. The shared acceptor that should have said "I accepted `blue`" forgot. Only a durable write that completed before the reply keeps the promise and the accepted value across restarts.
6. A leader sends the `Accept` to 7 acceptors and receives 7 `Accepted` replies: `7 + 7 = 14` messages, one round trip. A full single-decree run costs 4 rounds of 7 messages, 28. Check:
   ```python
   for n in (5, 7):
       sim = Sim(seed=1, n_acc=n, max_delay=1)
       for i in range(n): sim.add(LogAcceptor(i))
       L = sim.add(Leader(1)); L.campaign(sim); sim.run(4)
       before = sim.counter
       L.submit(sim, "cmd"); sim.run(3)
       print(f"{n} acceptors: messages for one command once the leader is established:", sim.counter - before)
   # 5 acceptors: messages for one command once the leader is established: 10
   # 7 acceptors: messages for one command once the leader is established: 14
   ```

</details>

## 16. Check yourself

1. State the three requirements of single-decree consensus and what FLP says about them.
2. Name the three Paxos roles and give the committee analogy for each.
3. What does an acceptor promise in phase 1, and when does it accept in phase 2?
4. Which value must a proposer send in phase 2, and why the **highest**-numbered one?
5. Explain, using quorum intersection, why a value that has been chosen cannot be replaced.
6. What can go wrong if acceptors do not persist their state, and what if two proposers share a ballot number?
7. What is a livelock in Paxos, and what do practical systems do about it? Does safety depend on it?
8. How does Multi-Paxos save work, what is a no-op for, and what does Raft make explicit that Multi-Paxos leaves open?

<details>
<summary>Answers</summary>

1. Agreement (no two different values chosen), validity (the chosen value was proposed by someone) and termination (a value is eventually chosen). FLP: with a fully asynchronous network and even one possible crash, no algorithm can guarantee termination, so Paxos keeps safety always and gives up liveness when the network misbehaves.
2. Proposers suggest values and drive the two phases (members bringing a motion). Acceptors make promises and accept proposals and are the fault-tolerant memory (voters with a notebook). Learners find out which value was chosen (the secretary reading the minutes).
3. In phase 1 it promises to ignore any ballot lower than the one in the `Prepare`, and reports the last proposal it accepted. In phase 2 it accepts an `Accept(b, v)` only if `b` is at least its current promise. Both are written to disk before replying.
4. If any promise reported an accepted value, the value attached to the **highest** ballot among them; otherwise its own value. The highest one is the only one guaranteed to agree with anything already chosen: the acceptor shared with the earlier majority reports a ballot at least as high as the chosen one, and by induction every ballot from the chosen one up to the new one carries the same value.
5. A chosen value was accepted by a majority. Any later proposer needs promises from a majority, which overlaps the first one. The shared acceptor accepted the value before it promised the later ballot (otherwise it would have refused the accept), so its promise reveals the value (or a higher-ballot proposal with the same value) and the proposer must carry it forward.
6. Without persistence an acceptor can forget a promise or an accepted value after a restart, so the shared acceptor no longer carries the information, and a later proposer can get a different value chosen. With a shared ballot number two proposers may both obtain promises for the same ballot and then send different values, so uniqueness (round plus proposer id) is required.
7. Two or more proposers keep preempting each other with ever higher ballots, so no `Accept` round completes. Practical systems elect a single leader (using timeouts or leases) and use randomised or exponential back-off. Safety does not depend on any of this: the worst effect of a wrong leader election is lost time.
8. A stable leader runs phase 1 once for the whole log, so each command needs only phase 2 (one round trip). A no-op fills a slot where nothing was found when a new leader takes over, so the log has no holes. Raft makes explicit: a strong leader, log matching (no holes), a rule that only an up-to-date node can win an election, and a specified membership-change procedure.

</details>

[Back to Distributed Systems](../README.md)
