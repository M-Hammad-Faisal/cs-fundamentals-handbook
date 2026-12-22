# Paxos: Exercises

These problems go with the [Paxos lesson](README.md). Try each one before opening its solution.

## Problems

### Paxos Step by Step

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import random

def next_ballot(highest_seen, pid):
    return (highest_seen[0] + 1, pid)

# [(1, 1), (1, 2), (1, 3), (2, 1), (2, 3)]
# (5, 1) (5, 3)
# True
# [(1, 1), (1, 2), (3, 1), (3, 2)]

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

sim = Sim(seed=1, n_acc=3, max_delay=1, trace=True)
accs = [sim.add(Acceptor(i)) for i in range(3)]
p1 = sim.add(Proposer(1, "blue"))
sim.run(10)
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
# P1 decided: blue | chosen: {0: ['blue']}

sim = Sim(seed=2, n_acc=3, max_delay=2, trace=True)
accs = [sim.add(Acceptor(i)) for i in range(3)]
p1 = sim.add(Proposer(1, "blue", start_at=1))
p2 = sim.add(Proposer(2, "red", start_at=30))             # wants "red", arrives long after "blue" was chosen
sim.run(60)
# P1 decided: blue | P2 decided: blue | chosen: {0: ['blue']}
promises = [line for line in sim.trace if "-> P2" in line and "Promise" in line]
# t=33 A0 -> P2  Promise  ballot=(1, 2) accepted=((1, 1), 'blue')
# t=34 A1 -> P2  Promise  ballot=(1, 2) accepted=((1, 1), 'blue')
# t=34 A2 -> P2  Promise  ballot=(1, 2) accepted=((1, 1), 'blue')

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

sim = Sim(seed=0, n_acc=3, max_delay=2, trace=True)
for i in range(3): sim.add(Acceptor(i))
p1 = sim.add(Proposer(1, "blue", start_at=1)); p2 = sim.add(Proposer(2, "red", start_at=2))
sim.run(40)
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
# red red {0: ['red']}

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

sim = Sim(seed=4, n_acc=5, max_delay=2)
accs = [sim.add(Acceptor(i)) for i in range(5)]
p1 = sim.add(Proposer(1, "blue", start_at=1))
p2 = sim.add(Proposer(2, "red", start_at=1))
sim.groups = [{"P1", "A0", "A1", "A2"}, {"P2", "A3", "A4"}]
sim.run(60)
# during partition: P1 decided blue | P2 decided None | P2 attempts: 5
sim.groups = None
sim.run(60)
# after healing:    P1 decided blue | P2 decided blue | chosen: {0: ['blue']}
```

</details>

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
3. ```python no-run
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
   ```python no-run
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
   ```python no-run
   print(next_ballot((4, 2), 3), (3, 1) > (2, 9))
   # (5, 3) True
   ```
6. A majority of 4 is 3, so only `f = 1` crash is survivable: the same as with 3 acceptors. An even number of acceptors costs more and tolerates no more failures.
   ```python no-run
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

### Paxos Under Faults

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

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

def decided_under(loss, dup, seed, acceptor_cls=Acceptor):
    sim = Sim(seed, n_acc=3, loss=loss, dup=dup, max_delay=4)
    for i in range(3): sim.add(acceptor_cls(i))
    p = sim.add(Proposer(1, "blue", timeout=10, jitter=5))
    sim.run(300)
    return p.decided is not None, p.rounds_started, len(sim.chosen().get(0, set()))

for loss in (0.0, 0.2, 0.4, 0.6, 0.8):
    runs = [decided_under(loss, 0.0, s) for s in range(200)]
    print(f"loss {loss:.1f}: decided {sum(d for d, _, _ in runs):>3}/200 | "
          f"average attempts {sum(a for _, a, _ in runs) / 200:5.2f} | runs with 2 values: {sum(n > 1 for _, _, n in runs)}")
# loss 0.0: decided 200/200 | average attempts  1.52 | runs with 2 values: 0
# loss 0.2: decided 200/200 | average attempts  5.16 | runs with 2 values: 0
# loss 0.4: decided  89/200 | average attempts 18.41 | runs with 2 values: 0
# loss 0.6: decided   7/200 | average attempts 24.12 | runs with 2 values: 0
# loss 0.8: decided   0/200 | average attempts 24.46 | runs with 2 values: 0

class IdempotentAcceptor(Acceptor):
    """Answers a repeated Prepare of the very same ballot with the same Promise instead of a Nack."""
    def handle(self, sim, src, m):
        if m["type"] == "Prepare" and m["b"] == self.promised:
            sim.send(self.id, src, {"type": "Promise", "b": m["b"], "accepted": self.accepted})
        else:
            super().handle(sim, src, m)

for name, cls in (("stock acceptor", Acceptor), ("idempotent acceptor", IdempotentAcceptor)):
    for dup in (0.0, 0.5, 0.9):
        runs = [decided_under(0.0, dup, s, cls) for s in range(200)]
        print(f"{name:<20} dup {dup}: decided {sum(d for d, _, _ in runs):>3}/200 | "
              f"average attempts {sum(a for _, a, _ in runs) / 200:5.2f} | runs with 2 values: {sum(n > 1 for _, _, n in runs)}")
# stock acceptor       dup 0.0: decided 200/200 | average attempts  1.52 | runs with 2 values: 0
# stock acceptor       dup 0.5: decided 199/200 | average attempts  8.56 | runs with 2 values: 0
# stock acceptor       dup 0.9: decided  71/200 | average attempts 37.05 | runs with 2 values: 0
# idempotent acceptor  dup 0.0: decided 200/200 | average attempts  1.52 | runs with 2 values: 0
# idempotent acceptor  dup 0.5: decided 200/200 | average attempts  1.08 | runs with 2 values: 0
# idempotent acceptor  dup 0.9: decided 200/200 | average attempts  1.00 | runs with 2 values: 0

def deliver(sim, kinds, src=None, dst=None):
    """Deliver now every in-flight message of these kinds, optionally only from/to chosen nodes."""
    src = {src} if isinstance(src, str) else src
    dst = {dst} if isinstance(dst, str) else dst
    sim.flush(lambda s, d, m: m["type"] in kinds and (src is None or s in src) and (dst is None or d in dst))

sim = Sim(seed=0, n_acc=3, trace=True)
for i in range(3): sim.add(Acceptor(i))
p1 = sim.add(Proposer(1, "blue")); p2 = sim.add(Proposer(2, "red"))
p1.start(sim); deliver(sim, {"Prepare", "Promise"})        # P1 completes phase 1; its Accepts are now in flight
sim.trace.clear()
p2.start(sim); deliver(sim, {"Prepare", "Promise"})        # P2 prepares a higher ballot first
deliver(sim, {"Accept"}, "P1")                             # P1's old Accepts arrive late
deliver(sim, {"Nack"}, dst="P1")
# t=0  P1 -> A0  Accept   ballot=(1, 1) value='blue'
# t=0  P1 -> A2  Accept   ballot=(1, 1) value='blue'
# t=0  P1 -> A1  Accept   ballot=(1, 1) value='blue'
# t=0  A0 -> P1  Nack     ballot=(1, 1)
# t=0  A2 -> P1  Nack     ballot=(1, 1)
# t=0  A1 -> P1  Nack     ballot=(1, 1)
# P1 phase: wait | highest round seen: 1 | chosen: {}

def split_trial(n_acc, k, seed=1):
    sim = Sim(seed, n_acc=n_acc, max_delay=2)
    for i in range(n_acc): sim.add(Acceptor(i))
    p1 = sim.add(Proposer(1, "blue")); p2 = sim.add(Proposer(2, "red"))
    side_a = {f"A{i}" for i in range(k)}
    side_b = {f"A{i}" for i in range(k, n_acc)}
    sim.groups = [side_a | {"P1"}, side_b | {"P2"}]
    sim.run(80)
    return p1.decided, p2.decided

for n_acc, k in [(5, 3), (5, 2), (4, 2), (6, 3), (3, 2)]:
    d1, d2 = split_trial(n_acc, k)
    print(f"{n_acc} acceptors split {k}|{n_acc - k}: P1 side decided {d1}, P2 side decided {d2}")
# 5 acceptors split 3|2: P1 side decided blue, P2 side decided None
# 5 acceptors split 2|3: P1 side decided None, P2 side decided red
# 4 acceptors split 2|2: P1 side decided None, P2 side decided None
# 6 acceptors split 3|3: P1 side decided None, P2 side decided None
# 3 acceptors split 2|1: P1 side decided blue, P2 side decided None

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
# after 5 duels: decided = None None | ballots used: (10, 1) (9, 2) | chosen: {}

def attempts_until_decided(seed, jitter, n_prop=3, limit=300):
    sim = Sim(seed, n_acc=3, max_delay=3)
    for i in range(3): sim.add(Acceptor(i))
    ps = [sim.add(Proposer(k, f"v{k}", start_at=1, jitter=jitter, timeout=8)) for k in range(1, n_prop + 1)]
    for _ in range(limit):
        sim.step()
        if any(p.decided is not None for p in ps):
            break
    return sim.now, sum(p.rounds_started for p in ps)

for n_prop, jitter in [(1, 0), (3, 0), (3, 16)]:
    runs = [attempts_until_decided(s, jitter, n_prop) for s in range(300)]
    print(f"{n_prop} proposer(s), back-off up to {jitter:>2}: average ticks {sum(t for t, _ in runs) / 300:5.2f}, "
          f"worst {max(t for t, _ in runs):>2}, average attempts {sum(a for _, a in runs) / 300:5.2f}")
# 1 proposer(s), back-off up to  0: average ticks 11.82, worst 40, average attempts  1.44
# 3 proposer(s), back-off up to  0: average ticks 15.86, worst 55, average attempts  8.71
# 3 proposer(s), back-off up to 16: average ticks 13.79, worst 75, average attempts  4.58

def attempts_with_timeout(timeout, seed):
    sim = Sim(seed, n_acc=3, max_delay=3)
    for i in range(3): sim.add(Acceptor(i))
    p = sim.add(Proposer(1, "blue", timeout=timeout))
    while p.decided is None and sim.now < 400:
        sim.step()
    return p.rounds_started, sim.now

for timeout in (4, 8, 16):
    runs = [attempts_with_timeout(timeout, s) for s in range(300)]
    print(f"timeout {timeout:>2}: average attempts {sum(a for a, _ in runs) / 300:6.2f}, average ticks {sum(t for _, t in runs) / 300:6.2f}")
# timeout  4: average attempts  94.38, average ticks 377.64
# timeout  8: average attempts   1.44, average ticks  11.82
# timeout 16: average attempts   1.00, average ticks   8.95

def random_run(seed, persist=True, ignore_accepted=False, ignore_promise=False, proposer=Proposer):
    """One hostile schedule. Returns (safe, decided): safe means at most one value was ever chosen."""
    r = random.Random(seed * 7919 + 13)                   # scenario generator, separate from the network's
    n_acc = r.choice([3, 5])
    sim = Sim(seed, n_acc=n_acc, loss=r.choice([0.0, 0.2, 0.4, 0.6]), dup=r.choice([0.0, 0.2]), max_delay=r.choice([2, 4, 8]))
    accs = [sim.add(Acceptor(i, persist, ignore_promise)) for i in range(n_acc)]
    props = [sim.add(proposer(p, f"v{p}", start_at=r.randint(1, 40), jitter=r.choice([0, 6, 20]),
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

class CountingProposer(Proposer):
    """BUG: counts Accepted messages, not distinct acceptors, so a duplicated reply counts twice."""
    def handle(self, sim, src, m):
        if m["type"] == "Accepted" and self.phase == 2 and m["b"] == self.ballot and self.decided is None:
            self.count = getattr(self, "count", {})
            self.count[m["b"]] = self.count.get(m["b"], 0) + 1
            if self.count[m["b"]] >= sim.quorum:
                self.decided, self.phase = self.proposal, "done"
        else:
            super().handle(sim, src, m)

for label, flags in [("proposer ignores accepted values", {"ignore_accepted": True}),
                     ("acceptor does not persist state", {"persist": False}),
                     ("acceptor ignores its promises", {"ignore_promise": True}),
                     ("proposer counts duplicate replies", {"proposer": CountingProposer})]:
    bad = sum(not random_run(s, **flags)[0] for s in range(RUNS))
    print(f"bug: {label:<34} unsafe runs: {bad:>4} of {RUNS}")
# bug: proposer ignores accepted values   unsafe runs: 1754 of 3000
# bug: acceptor does not persist state    unsafe runs:  225 of 3000
# bug: acceptor ignores its promises      unsafe runs:  232 of 3000
# bug: proposer counts duplicate replies  unsafe runs:   10 of 3000
```

</details>

1. Run the "proposer ignores accepted values" bug on seeds `0, 1, 2, ...` and find the first seed that fails. Then describe in three steps how that bug makes two values chosen.
2. Why must an acceptor flush its promise and accepted value to disk **before** replying? Give the interleaving from experiment 3 in your own words.
3. Predict, then run `split_trial` for 7 acceptors split 4|3, and for 7 acceptors split 3|4. Which side decides in each?
4. Find the first failing seed for the "acceptor does not persist state" and "acceptor ignores its promises" bugs. What do the two numbers tell you about how hard each bug is to find?
5. In `duel`, after `k` duels, what are the two proposers' rounds? Predict `duel(8)`, then run it.
6. Why does a **duplicated `Accept`** do no harm to an acceptor, but a duplicated `Accepted` can fool a careless proposer?

<details>
<summary>Solutions</summary>

1. ```python no-run
   first_bad = next(s for s in range(3000) if not random_run(s, ignore_accepted=True)[0])
   print("first failing seed for the 'ignore accepted values' bug:", first_bad)
   # first failing seed for the 'ignore accepted values' bug: 1
   ```
   The story: (a) `P1` runs both phases and a majority accepts `v1`, so `v1` is chosen; (b) `P2` later runs phase 1 with a higher ballot and its promises report `v1`, but the buggy proposer ignores them and proposes `v2`; (c) the acceptors accept `v2` (its ballot is higher than their promises), so a majority has accepted `v2` too, and two values are chosen.
2. `A0` accepted `blue` and then crashed and restarted with an empty memory. When `P2` asked `A0` for a promise, `A0` reported "nothing accepted", and `P2`'s majority `{A0, A2}` had no memory of `blue`, so `P2` proposed `red` and got it accepted. The shared acceptor that should have said "I accepted `blue`" forgot. Only a durable write that completed before the reply keeps the promise and the accepted value across restarts.
3. In 4|3 the 4-acceptor side holds a majority (4 of 7); in 3|4 the other side does.
   ```python no-run
   print(split_trial(7, 4), split_trial(7, 3))
   # ('blue', None) (None, 'red')
   ```
4. ```python no-run
   print(next(s for s in range(3000) if not random_run(s, persist=False)[0]),
         next(s for s in range(3000) if not random_run(s, ignore_promise=True)[0]))
   # 11 14
   ```
   Seeds 11 and 14 are both early, but only about 7 to 8 percent of seeds fail for either bug (225 and 232 of 3000), against about 58 percent for the ignored-values bug. Rare bugs need many runs; a test with 20 schedules would likely miss both.
5. Each duel makes `P2` take round `2k - 1` and `P1` round `2k`, so after 8 duels `P1` is at round 16 and `P2` at 15.
   ```python no-run
   p1, p2, sim = duel(8)
   print(p1.ballot, p2.ballot)
   # (16, 1) (15, 2)
   ```
6. An acceptor that receives the same `Accept(b, v)` twice sets `accepted` to the same pair twice, a no-op the second time. A proposer that counts `Accepted` messages instead of distinct acceptors can reach "a majority" from one acceptor's two copies; `CountingProposer` does exactly that. Use a **set** of acceptor ids (as `Proposer.accepts` does).

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Paxos Step by Step](01-the-protocol-step-by-step.md) · [Paxos Under Faults](02-faults-safety-testing-and-liveness.md)
