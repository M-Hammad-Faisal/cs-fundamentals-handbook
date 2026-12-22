# Paxos Under Faults: Safety Testing and Liveness

**Prerequisites:** [Paxos: Single-Decree Consensus](README.md), [Paxos step by step](01-the-protocol-step-by-step.md) (the two phases and the safety rule), [Failures, time and clocks](../foundations/01-failures-time-and-clocks.md). **You will learn:** what each kind of network and machine fault does to Paxos, why **safety never depends on timing** while **progress does**, how **dueling proposers** livelock and how back-off helps, and how to **test safety with thousands of random schedules**, including planting bugs to prove the test can see them.

## 1. In plain words

Lesson 1 showed Paxos on good days. Real networks are not good days: messages vanish, arrive twice, arrive in the wrong order; machines crash and come back with whatever they wrote to disk; links split the cluster in two. This lesson throws every one of these at the protocol and checks two different promises:

| Promise | Meaning | Depends on timing? |
|---------|---------|--------------------|
| **Safety** | Never two different values chosen, never a value nobody proposed | **No.** Must hold under any fault, any schedule |
| **Liveness** | A value is eventually chosen | **Yes.** Needs enough machines up and a calm enough network for long enough |

The deal Paxos makes (forced by the FLP result) is: safety always, liveness when the weather is fair. A good engineer tests the two differently. Safety gets a **hostile** random test that must find nothing. Liveness gets **measurements**: how often, and how quickly, does it decide under a given amount of trouble?

## 2. Fault model: what can go wrong

| Fault | How the simulator creates it | What Paxos does | Which promise is at risk |
|-------|------------------------------|-----------------|--------------------------|
| **Message loss** | `loss` probability | Proposer times out and retries with a higher ballot | Liveness only |
| **Duplication** | `dup` probability | Acceptors handle the same message twice; must stay correct | Safety if handlers are not idempotent |
| **Delay / reordering** | random delay `1..max_delay` | Old `Accept`s arrive after newer promises and are refused | Safety (if the promise rule is ignored) |
| **Acceptor crash** | `sim.at(t, acc.crash)` | Majority still answers; a minority crash is invisible | Liveness if too many crash |
| **Acceptor restart** | `acc.restart` | Memory is lost, the disk copy survives | **Safety**, if state was not persisted |
| **Proposer crash** | `alive = False` | Another proposer takes over with a higher ballot | Nothing: proposers are disposable |
| **Partition** | `sim.groups` | Only a side with a majority can decide | Liveness on the minority side |

Each fault is injected in the same simulator you met in lesson 1. It is repeated here (a lesson must run on its own).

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

## 3. Experiment 1: message loss, duplication and reordering

**Loss.** One proposer, three acceptors, 300 ticks, 200 seeds per loss rate. We count the runs that decide and check that no run ever chooses two values:

```python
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
```

Reading it: loss costs **attempts** and eventually **progress** (a decision needs four messages in a row to survive, twice over), but the last column never leaves 0. That is the safety/liveness split in numbers. Note that even 0.0 loss averages 1.52 attempts: with delays up to 4 ticks a round trip can exceed the 10-tick timeout, so the proposer sometimes restarts needlessly (a theme we meet again with timeouts in section 7).

**Duplication.** Duplicates are harmless to the *value*, but this simulator's acceptor shows an interesting cost. A duplicated `Prepare(b)` arrives after the acceptor has already promised `b`; the rule `b > promised` is false, so the acceptor answers `Nack`, and the proposer reacts to a `Nack` by restarting with a higher ballot, throwing away good work. A friendlier acceptor answers a repeated `Prepare` of the **same** ballot with the same `Promise`:

```python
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
```

Safe either way (always 0 two-value runs), but idempotent handlers waste far fewer attempts. (With duplicates the fixed version can even need fewer attempts than at `dup 0.0`: an extra copy rescues a slow original before the timeout fires.) Idempotence is a real-world requirement, not a nicety: retried and duplicated requests are normal.

**Reordering.** A random delay already reorders messages. Here the adversary does it on purpose: `P1` finishes phase 1 and its `Accept`s are in flight; `P2` then completes a higher phase 1; only then do `P1`'s old `Accept`s arrive.

```python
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
print("\n".join(l for l in sim.trace if "(1, 1)" in l and "Prepare" not in l))
# t=0  P1 -> A0  Accept   ballot=(1, 1) value='blue'
# t=0  P1 -> A2  Accept   ballot=(1, 1) value='blue'
# t=0  P1 -> A1  Accept   ballot=(1, 1) value='blue'
# t=0  A0 -> P1  Nack     ballot=(1, 1)
# t=0  A2 -> P1  Nack     ballot=(1, 1)
# t=0  A1 -> P1  Nack     ballot=(1, 1)
print("P1 phase:", p1.phase, "| highest round seen:", p1.max_seen, "| chosen:", chosen_view(sim))
# P1 phase: wait | highest round seen: 1 | chosen: {}
```

All three late `Accept`s are refused: the acceptors have promised `(1, 2)`. Delivery order cannot change the outcome, because the acceptor's decision depends only on its own state (`promised`) and the message's ballot, never on the clock. `P1` now waits and will retry with a higher ballot.

## 4. Experiment 2: partitions

A partition splits the nodes into groups that cannot talk. Only a group holding a **majority of acceptors** can decide. Two proposers, one on each side, `N` acceptors split `k | N - k`:

```python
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
```

With an **odd** number of acceptors exactly one side can have a majority; with an **even** number an exact half-and-half split leaves nobody with one, so everyone stalls. That is one more reason to run odd cluster sizes. When a partition heals, the stalled side catches up through phase 1, as in lesson 1.

## 5. Experiment 3: crashes, and what breaks without persistence

Plain crashes were covered in lesson 1: up to `f` of `2f + 1` acceptors can be down. The subtle case is an acceptor that **restarts**. `P1` can only reach `A0` and `A1`, and they choose `blue`. Then `A0` crashes and restarts. Finally the network changes so that `P2` can reach `A0` and `A2`: one acceptor that may have forgotten `blue` and one that never heard of it.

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

With **persisted** state, `A0` still remembers it accepted `blue`, reports it to `P2`, and `P2` adopts it. Without persistence `A0` wakes with a blank memory: `P2`'s majority `{A0, A2}` reports nothing, `P2` happily proposes `red`, and **two different values are chosen**. The "shared voter" that the safety proof relies on lost its memory. Real implementations flush the promise and the accepted value to durable storage, and **wait for the flush to finish**, before replying.

## 6. Liveness: dueling proposers and livelock

Safety never depends on timing, but progress does. Two proposers can keep interrupting each other:

1. `P1` completes phase 1 with ballot `b1`. Its `Accept` messages are still in the network.
2. `P2` runs phase 1 with a higher ballot `b2`. The acceptors promise `b2`, so `P1`'s `Accept`s are **rejected**.
3. `P1` starts again with an even higher `b3`, and `P2`'s `Accept`s are rejected in turn. Repeat forever.

Nothing is ever wrong and nothing is ever decided: a **livelock**. The scripted adversary builds it exactly:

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

Ballots climb without end and nothing is chosen. This is the adversarial case. On a real network, random delays break the symmetry most of the time, but the proposers still waste attempts. The standard remedy is a **randomised back-off**: after being rejected, wait a random time before retrying, so one proposer usually finishes both phases alone. Three proposers starting together, delays of 1 to 3 ticks, 300 seeds:

```python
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
```

Competition costs time (11.8 to 15.9 ticks on average). Back-off roughly halves the wasted attempts (8.71 to 4.58) and shortens the average, though the **worst** run got longer (75 ticks): sleeping is not free. It does not remove the possibility of livelock (nothing can, by FLP); it only makes it unlikely.

The **timeout** matters as much as the back-off. A timeout shorter than a round trip makes a proposer abandon attempts that were about to succeed:

```python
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
```

With a timeout of 4 and delays up to 3, a round trip (two phases, four messages, up to 12 ticks) rarely fits, so the lone proposer livelocks **against itself** (the 400-tick cap truncates the averages). What practical systems do:

- **Elect a distinguished proposer (a leader)** and send all proposals through it, so competition is rare. This is the idea behind [Multi-Paxos](../multi-paxos/README.md).
- Elect that leader with **timeouts and leases**, plus randomised or exponential back-off when two nodes both want to lead.
- Remember that **safety does not rely on the leader being unique**. If a failure detector is wrong and two proposers run at once, the worst outcome is lost time, never two decided values. This is why leader election can use imperfect timeouts.

## 7. Testing safety with thousands of random schedules

Scenarios show that the protocol works in cases we thought of. A **randomised test** looks for cases we did not. The harness builds a hostile world per seed (3 or 5 acceptors, 2 to 5 proposers, up to 60 percent message loss, duplicates, long delays, random acceptor crashes and restarts, partitions that come and go) and checks, after 300 ticks, that **at most one value was ever chosen** and that every proposer's decision is that value. Its `proposer` argument lets us swap in a deliberately broken proposer.

```python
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
```

Zero unsafe runs, even though fewer than half of the runs decided anything (heavy loss and partitions stop progress; that is liveness, not safety). Now the same test with **deliberate bugs**, each breaking one rule. The fourth is a proposer that counts `Accepted` messages instead of distinct acceptors, so a duplicate counts twice:

```python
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

All four bugs are caught, which is evidence that the harness is sharp enough to notice a broken rule. Why the counts differ:

- **Ignoring accepted values** breaks the central rule whenever a second proposer arrives after something was accepted, so it fails most often.
- **No persistence** and **ignored promises** need a particular timing (a crash at the wrong moment, a late `Accept` after a newer promise).
- **Counting duplicate replies** is rarest: it needs a duplicated `Accepted` from one acceptor *and* a different value chosen later. The test only has `dup` 0.2 at most; it would fail more often at higher duplication, but a bug that fires in 10 of 3000 runs is exactly the kind a hand-written scenario never finds.

## 8. What the test proves, and what it does not

- **Zero failures on 3000 schedules is evidence, not a proof.** Production systems also use formal models (TLA+, model checkers that enumerate **every** interleaving of a small configuration) and fault injection tools such as Jepsen.
- **A test is only as sharp as its planted bugs show.** If the harness had missed all four bugs, a clean result would mean nothing. Always check that your safety test **can fail**.
- **Liveness is measured, not asserted.** The 1384 decisions out of 3000 say nothing about a bug; they say the faults were severe.
- **Separate the generator from the system under test.** The scenario uses its own random generator (`r`), the network another (`sim.rng`), so changing one does not reshuffle the other.
- **Seeds make failures reproducible.** A failing seed (practice problem 1) can be replayed with tracing on and read line by line, as in lesson 1.

## 9. Common mistakes

- **Not persisting** the promise and the accepted value before replying, or not waiting for the flush.
- Treating **duplicates** as impossible: handlers must tolerate the same message twice (set semantics for acceptors, `Nack` versus idempotent replies).
- **Counting replies** rather than distinct acceptors.
- Expecting **liveness from the protocol alone**: without a stable leader or back-off, dueling proposers can livelock.
- A **retry timeout shorter than a round trip**, so proposers abandon attempts that were about to succeed.
- Running an **even** number of acceptors and expecting more fault tolerance than the odd number below it.
- Testing only the **happy path** and a few hand-picked failures; subtle interleavings are exactly where bugs live.
- Trusting a randomised test that has **never been shown to fail** on a known-bad implementation.

## 10. Two real-world examples

**Example 1: The disk that told a white lie** (an illustrative scenario). A team ran a three-node configuration service with a Paxos-style protocol and tested it by killing nodes at random. In production, one machine's storage controller acknowledged writes from its cache before they were on disk. After a power cut, that node came back having forgotten a promise it had made. A competing proposer collected promises from it and another node, learned nothing about the earlier decision, and recorded a different owner for the same resource epoch. The protocol was correct; the assumption "acknowledged means durable" was not. The fix was a storage configuration that honours flushes, plus a test that restarts acceptors with their memory wiped to prove the property that matters.

**Example 2: The retry storm** (an illustrative scenario). A service used consensus for leader leases. A network blip raised latency above the proposers' retry timeout. Every proposer abandoned its attempt and retried with a higher ballot, and the retries themselves added load, which raised latency further. Nothing unsafe happened, but for several minutes nothing was decided. The team made the timeout adaptive (a multiple of the measured round trip), added exponential back-off with random jitter, and ran a single stable leader so that only one node normally proposed.

## 11. Practice

1. Run the "proposer ignores accepted values" bug on seeds `0, 1, 2, ...` and find the first seed that fails. Then describe in three steps how that bug makes two values chosen.
2. Why must an acceptor flush its promise and accepted value to disk **before** replying? Give the interleaving from experiment 3 in your own words.
3. Predict, then run `split_trial` for 7 acceptors split 4|3, and for 7 acceptors split 3|4. Which side decides in each?
4. Find the first failing seed for the "acceptor does not persist state" and "acceptor ignores its promises" bugs. What do the two numbers tell you about how hard each bug is to find?
5. In `duel`, after `k` duels, what are the two proposers' rounds? Predict `duel(8)`, then run it.
6. Why does a **duplicated `Accept`** do no harm to an acceptor, but a duplicated `Accepted` can fool a careless proposer?

<details>
<summary>Solutions</summary>

1. ```python
   first_bad = next(s for s in range(3000) if not random_run(s, ignore_accepted=True)[0])
   print("first failing seed for the 'ignore accepted values' bug:", first_bad)
   # first failing seed for the 'ignore accepted values' bug: 1
   ```
   The story: (a) `P1` runs both phases and a majority accepts `v1`, so `v1` is chosen; (b) `P2` later runs phase 1 with a higher ballot and its promises report `v1`, but the buggy proposer ignores them and proposes `v2`; (c) the acceptors accept `v2` (its ballot is higher than their promises), so a majority has accepted `v2` too, and two values are chosen.
2. `A0` accepted `blue` and then crashed and restarted with an empty memory. When `P2` asked `A0` for a promise, `A0` reported "nothing accepted", and `P2`'s majority `{A0, A2}` had no memory of `blue`, so `P2` proposed `red` and got it accepted. The shared acceptor that should have said "I accepted `blue`" forgot. Only a durable write that completed before the reply keeps the promise and the accepted value across restarts.
3. In 4|3 the 4-acceptor side holds a majority (4 of 7); in 3|4 the other side does.
   ```python
   print(split_trial(7, 4), split_trial(7, 3))
   # ('blue', None) (None, 'red')
   ```
4. ```python
   print(next(s for s in range(3000) if not random_run(s, persist=False)[0]),
         next(s for s in range(3000) if not random_run(s, ignore_promise=True)[0]))
   # 11 14
   ```
   Seeds 11 and 14 are both early, but only about 7 to 8 percent of seeds fail for either bug (225 and 232 of 3000), against about 58 percent for the ignored-values bug. Rare bugs need many runs; a test with 20 schedules would likely miss both.
5. Each duel makes `P2` take round `2k - 1` and `P1` round `2k`, so after 8 duels `P1` is at round 16 and `P2` at 15.
   ```python
   p1, p2, sim = duel(8)
   print(p1.ballot, p2.ballot)
   # (16, 1) (15, 2)
   ```
6. An acceptor that receives the same `Accept(b, v)` twice sets `accepted` to the same pair twice, a no-op the second time. A proposer that counts `Accepted` messages instead of distinct acceptors can reach "a majority" from one acceptor's two copies; `CountingProposer` does exactly that. Use a **set** of acceptor ids (as `Proposer.accepts` does).

</details>

## 12. Check yourself

1. Which of the two promises, safety or liveness, may fail under heavy message loss, and which must not?
2. Why can a delayed `Accept` from an old ballot never cause harm?
3. What does a duplicated `Prepare` do in this simulator, and how do you make the acceptor idempotent?
4. Why does an exact half-and-half partition of an even-sized cluster stall everyone?
5. What exactly does an acceptor lose if it does not persist its state, and why can that break safety?
6. What is dueling-proposers livelock and why does a random back-off help but not guarantee progress?
7. Why should a retry timeout be based on measured round-trip time?
8. A safety test reports zero failures on 3000 runs. What else do you need before trusting it?

<details>
<summary>Answers</summary>

1. Liveness may fail (no decision while the network is too lossy); safety must not (never two values chosen), whatever the loss.
2. The acceptor refuses any `Accept` whose ballot is below its promise, using only its own state and the message's ballot. Late delivery makes no difference to that rule.
3. It answers with a `Nack` because `b > promised` is false, which can make the proposer restart. An idempotent acceptor answers a repeated `Prepare` of the same ballot with the same `Promise`.
4. Each half has exactly half the acceptors, not more than half, so neither side can collect a majority of promises. With an odd size one side always has a majority.
5. Its `promised` ballot and its `accepted` proposal. After a restart it may promise or accept something it had already ruled out, and it no longer reports a value that was chosen, so a later proposer's majority can miss the chosen value and propose a different one.
6. Two proposers keep stealing each other's promises with ever higher ballots so no `Accept` round completes. Random waiting makes it likely that one proposer runs both phases alone, but it cannot make that certain (FLP), and it adds delay in the worst case.
7. Too short a timeout abandons attempts that would have succeeded; too long a timeout delays recovery from real loss. A multiple of the measured round trip adapts to the network.
8. A demonstration that the same harness **fails** on known-bad implementations (the planted bugs), a hostile enough scenario generator, and ideally a model checker or formal specification that covers all interleavings of a small configuration.

</details>

[Back to Distributed Systems](../README.md)
