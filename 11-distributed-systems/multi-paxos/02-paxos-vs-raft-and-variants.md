# Paxos Versus Raft, Membership, Snapshots and Variants

**Prerequisites:** [Multi-Paxos and Paxos Variants](README.md) (the concept page), [Multi-Paxos log replication](01-multi-paxos-log-replication.md) (slots, stable leader, no-ops), [Consensus and Raft](../consensus/01-consensus-and-raft.md). **You will learn:** how **Multi-Paxos** and **Raft** differ and why, with an executable demonstration of one difference; how to test **log safety** with thousands of random schedules and catch a planted bug; how clusters **change membership** safely; how **snapshots** keep the log short; and what **Viewstamped Replication, Fast Paxos, EPaxos and Flexible Paxos** are, named carefully. The page ends with a guide to **reading a real implementation**.

## 1. In plain words

Raft and Multi-Paxos are close relatives. Both replicate a log through a majority, both tolerate `f` failures out of `2f + 1` machines, and both separate "who leads" from "what is safe". The difference is mostly **how much they pin down**. Multi-Paxos is a small safety core (the ballot rule) that leaves a lot of room for the engineer. Raft's authors made several choices **explicit and restrictive** (a strong leader, no holes in the log, a rule about who can win an election, a membership procedure) so the whole algorithm is easier to understand and implement. Same engine, different amount of bodywork.

## 2. Side by side

A comparison (descriptions of Raft as in its published paper):

| Topic | Multi-Paxos | Raft |
|-------|-------------|------|
| Core guarantee | A value chosen in a slot is never changed | A committed entry is never lost or changed |
| Numbering | **Ballot** (proposal number) | **Term** (at most one leader per term) |
| Leader | An optimisation: safety holds with several competing proposers | **Strong leader** by design: entries flow only from leader to followers |
| Who may become leader | Anyone: phase 1 **fetches** missing values from the acceptors | Only a candidate whose log is **at least as up to date** as a majority's (the election rule) |
| Log shape | Slots may be **filled out of order**; gaps are patched with no-ops | Logs have **no holes**: log matching (same index and term means the same prefix) |
| Replication check | Per-slot accept rule against the ballot promise | `AppendEntries` checks the previous entry (index, term); the follower rolls back conflicts |
| Commit rule | Chosen once a majority accepted the same ballot | Committed once a majority stored it; the leader counts only entries of its **own term** directly |
| Membership changes | Left to the implementer (a common approach: store the configuration in the log itself) | Specified: **joint consensus**, or the simpler change of one server at a time |
| Specification | The single-decree core is short and rigorous; the full replicated system is **not fully specified** in the original paper | Complete specification including election, replication, membership and snapshots |

Why Paxos has a reputation for being **hard to implement correctly**: the single-decree protocol fits on a page, but a working system needs everything around it: leader election, a log with gaps and no-ops, catching up lagging replicas, snapshots and log truncation, membership changes, durable storage with correct flushing, and reads (a leader may be stale). The original description leaves those parts to the implementer, and published engineering reports (for example Google's "Paxos Made Live") describe how much work and testing the gap needed. Raft's contribution was to specify the whole path, not to change the core idea.

## 3. The simulator

The same log simulator as in the previous lesson, repeated so this page runs on its own: a seeded network, `LogAcceptor` (one promise, one accepted proposal per slot), `Leader` (campaign, propose, re-propose, no-ops) and `log_prefix`.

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

## 4. Experiment 1: one difference you can run, holes and who may lead

**Holes.** A Paxos acceptor accepts whatever slot it is told to. If a leader's `Accept` for slot 5 arrives but the ones for 3 and 4 do not, the acceptor happily holds slots 1, 2 and 5. A Raft follower refuses an entry unless it already holds the one just before it. Here is a minimal Raft follower with just the `AppendEntries` consistency check:

```python
sim_for_acc = Sim(seed=1, n_acc=5, max_delay=1)
acc = sim_for_acc.add(LogAcceptor(0))
for slot, command in ((1, "set x=1"), (2, "set y=2"), (5, "set w=5")):             # slots 3 and 4 never arrive
    acc.handle(sim_for_acc, "L1", {"type": "Accept", "b": (1, 1), "slot": slot, "v": command})
print("Paxos acceptor holds slots:", sorted(acc.accepted))
# Paxos acceptor holds slots: [1, 2, 5]

class RaftFollower:
    def __init__(self):
        self.log = []                                       # list of (term, command); entry i is at index i + 1
    def append_entries(self, prev_index, prev_term, entries):
        if prev_index > len(self.log):
            return False                                    # a hole: refuse
        if prev_index > 0 and self.log[prev_index - 1][0] != prev_term:
            return False                                    # the previous entry disagrees: refuse
        for offset, entry in enumerate(entries):
            index = prev_index + offset                     # 0-based position of this entry
            if index < len(self.log) and self.log[index][0] != entry[0]:
                del self.log[index:]                        # conflict: drop it and everything after it
            if index >= len(self.log):
                self.log.append(entry)
        return True

follower = RaftFollower()
print(follower.append_entries(0, 0, [(1, "set x=1"), (1, "set y=2")]), follower.log)
# True [(1, 'set x=1'), (1, 'set y=2')]
print("entry 5 with previous index 4:", follower.append_entries(4, 1, [(1, "set w=5")]), follower.log)
# entry 5 with previous index 4: False [(1, 'set x=1'), (1, 'set y=2')]
```

The follower has no way to hold entry 5 without 3 and 4. So a Raft leader **backs up** until it finds where the logs agree, then sends everything from there:

```python
leader_log = [(1, "set x=1"), (1, "set y=2"), (1, "set z=3"), (1, "set v=4"), (1, "set w=5")]
next_index = 5
while True:
    prev = next_index - 1
    ok = follower.append_entries(prev, leader_log[prev - 1][0] if prev else 0, leader_log[prev:])
    print("nextIndex", next_index, "->", ok)
    if ok:
        break
    next_index -= 1
print(follower.log == leader_log)
# nextIndex 5 -> False
# nextIndex 4 -> False
# nextIndex 3 -> True
# True
```

The same check also **repairs conflicts**: a follower that holds an uncommitted entry from an old leader has it overwritten by the new leader's entry for the same index.

```python
stale = RaftFollower()
stale.append_entries(0, 0, [(1, "set x=1"), (1, "set y=2"), (1, "set z=9")])       # z=9 came from an old leader, never committed
print(stale.append_entries(2, 1, [(2, "set w=5")]), stale.log)
# True [(1, 'set x=1'), (1, 'set y=2'), (2, 'set w=5')]
```

**Who may lead.** In Raft, a voter grants its vote only to a candidate whose log is at least as up to date: a higher last term wins, and at equal last terms, the longer log wins. So a leader never needs to fetch entries from others; it already has every committed one.

```python
def raft_grants_vote(voter_log, cand_last_term, cand_last_index):
    last_term = voter_log[-1][0] if voter_log else 0
    return (cand_last_term, cand_last_index) >= (last_term, len(voter_log))

voter = [(1, "set x=1"), (2, "set y=2")]
print("empty log:", raft_grants_vote(voter, 0, 0), "| up to date:", raft_grants_vote(voter, 2, 2),
      "| longer but older term:", raft_grants_vote(voter, 1, 5), "| same term, shorter:", raft_grants_vote(voter, 2, 1))
# empty log: False | up to date: True | longer but older term: False | same term, shorter: False
```

A Multi-Paxos node needs no such rule. A brand-new leader with an empty log campaigns, and the promises **hand it** everything that matters:

```python
sim = Sim(seed=1, n_acc=5, max_delay=1)
for i in range(5): sim.add(LogAcceptor(i))
L1 = sim.add(Leader(1)); L2 = sim.add(Leader(2))
L1.campaign(sim); sim.run(4); L1.submit(sim, "set x=1"); L1.submit(sim, "set y=2"); sim.run(3)
L1.alive = False
L2.campaign(sim); sim.run(4)                              # L2 starts with an empty log
print("new leader:", L2.state, "| next free slot:", L2.next_slot, "| log:", log_prefix(sim))
# new leader: leading | next free slot: 3 | log: ['set x=1', 'set y=2']
```

So the two algorithms put the same safety work in different places: Raft **restricts who can become leader** (so the leader already has the data and the log never has holes), while Multi-Paxos **lets anyone lead and fetches the data in phase 1** (so the log can have holes and a no-op patches them). Both are correct; Raft is simpler to reason about and to test, Multi-Paxos is more flexible.

## 5. Experiment 2: testing log safety with thousands of random schedules

The same style of randomised test works for the log: 3 leaders campaign and submit commands at random times, with message loss, duplicates, partitions and leader crashes. After each run, every slot must have **at most one chosen value**. The second test plants the bug of lesson 1: a new leader ignores what the promises report and starts a fresh log.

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

The correct protocol has no unsafe run; the planted bug is caught in about 11 percent of runs. How much progress did the good runs make? Counting by the length of the agreed prefix:

```python
from collections import Counter
print(sorted(Counter(n for _, n in good).items()))
# [(0, 1084), (1, 360), (2, 253), (3, 159), (4, 87), (5, 41), (6, 14), (7, 1), (8, 1)]
print("first seed caught by the bug:", next(s for s in range(RUNS) if not random_log_run(s, adopt_old_values=False)[0]))
# first seed caught by the bug: 5
```

More than half of the runs agreed on nothing (one leader needs a majority of promises first, and the faults are heavy): again **safety is checked on every run, liveness is only measured**. The failing seed 5 can be replayed alone and examined slot by slot, as in the tables of the previous lesson. As with single-decree Paxos, 2000 clean runs are evidence, not a proof; production systems add model checking (for example with TLA+ specifications, which several projects publish) and fault-injection testing such as Jepsen.

## 6. Membership changes (reconfiguration)

Real clusters change: a machine dies for good, a new one joins, a region is added. The **configuration** (the set of acceptors, and therefore what counts as a majority) is itself a decision that must be agreed on. The danger is that the old and the new configurations are, for a moment, both believed. If their majorities do not overlap, two sets of nodes can each choose a different value.

```python
from itertools import combinations

def majorities(nodes):
    nodes = sorted(nodes)
    return [set(c) for c in combinations(nodes, len(nodes) // 2 + 1)]

def min_overlap(quorums_a, quorums_b):
    return min(len(a & b) for a in quorums_a for b in quorums_b)

old, new = majorities({"A", "B", "C"}), majorities({"C", "D", "E"})
print("switch {A,B,C} -> {C,D,E} at once, smallest overlap of an old and a new majority:", min_overlap(old, new))
# switch {A,B,C} -> {C,D,E} at once, smallest overlap of an old and a new majority: 0
```

Overlap 0 means `{A, B}` (a majority of the old cluster) and `{D, E}` (a majority of the new) share nobody: if some nodes still use the old configuration and some the new, they can decide differently. The standard fixes:

- **Joint consensus** (Raft's general method): pass through a transition configuration in which a decision needs a majority of the old **and** a majority of the new. Then move to the new configuration alone.
- **One server at a time** (Raft's simpler method, also common in Paxos systems): only ever add or remove a single node. Majorities of two configurations that differ by one node always overlap.
- **Configuration as a log entry:** the new configuration is a command in the log; it takes effect at a defined slot (some systems delay it by a window of slots, so everyone knows which configuration governs which slot).

Check the claims by enumeration:

```python
joint = [a | b for a in old for b in new]                     # a joint quorum: a majority of old AND a majority of new
print("joint vs old:", min_overlap(joint, old), "| joint vs new:", min_overlap(joint, new), "| joint vs joint:", min_overlap(joint, joint))
# joint vs old: 1 | joint vs new: 1 | joint vs joint: 1
for before, after in [({"A", "B", "C"}, {"A", "B", "C", "D"}), ({"A", "B", "C"}, {"A", "B", "C", "D", "E"}),
                      ({"A", "B", "C", "D"}, {"A", "B", "C", "D", "E"}), ({"A", "B", "C"}, {"A", "B"})]:
    print(f"{len(before)} -> {len(after)} nodes: smallest overlap {min_overlap(majorities(before), majorities(after))}")
# 3 -> 4 nodes: smallest overlap 1
# 3 -> 5 nodes: smallest overlap 0
# 4 -> 5 nodes: smallest overlap 1
# 3 -> 2 nodes: smallest overlap 1
```

Joint quorums overlap everything, which is why the transition is safe. Changing by one node keeps an overlap of 1; jumping from 3 to 5 at once does **not** (overlap 0), which is why single-step changes must really be single steps. Real systems add practical rules: a new node first catches up as a non-voting member before it counts towards a quorum, and the cluster refuses a change while a previous change is still unfinished.

## 7. Snapshots and log compaction

A log that only grows would fill the disk and make a new replica replay years of history. The fix is a **snapshot**: the state machine's state as of slot `k`, after which the log up to `k` can be discarded. A new or very lagging replica is sent the snapshot, then the log from `k + 1`.

```python
class KVStore:
    """Commands: 'set k=v', 'incr k', 'del k', 'no-op'."""
    def __init__(self):
        self.data, self.applied = {}, 0
    def apply(self, command):
        self.applied += 1
        op, _, arg = command.partition(" ")
        if op == "set":
            key, value = arg.split("=")
            self.data[key] = int(value)
        elif op == "incr":
            self.data[arg] = self.data.get(arg, 0) + 1
        elif op == "del":
            self.data.pop(arg, None)                      # "no-op" falls through and changes nothing

log = ["set a=1", "incr a", "set b=5", "incr b", "del a", "set c=9", "incr c", "no-op"]
leader_store = KVStore()
for command in log:
    leader_store.apply(command)

at_5 = KVStore()
for command in log[:5]:
    at_5.apply(command)
snapshot = (at_5.applied, dict(at_5.data))                    # the state after slot 5
retained = log[5:]                                            # the log after the snapshot: the only part kept
print("snapshot at slot", snapshot[0], "=", snapshot[1], "| log entries kept:", len(retained), "of", len(log))
# snapshot at slot 5 = {'b': 6} | log entries kept: 3 of 8

newcomer = KVStore()
newcomer.applied, newcomer.data = snapshot[0], dict(snapshot[1])           # install the snapshot
for command in retained:
    newcomer.apply(command)
print("newcomer:", newcomer.applied, dict(sorted(newcomer.data.items())), "| leader:", leader_store.applied, dict(sorted(leader_store.data.items())))
# newcomer: 8 {'b': 6, 'c': 10} | leader: 8 {'b': 6, 'c': 10}
print("same state:", newcomer.data == leader_store.data)
# same state: True
```

The newcomer never saw the first five commands and ended in the same state. Rules that keep snapshots safe:

- Snapshot only state that has been **applied**, at a known slot, and record that slot with the snapshot.
- Discard log entries **only up to the snapshot slot** (never beyond), and only once the snapshot is durable.
- A leader that has discarded the entries a follower needs must be able to send the **snapshot** instead (Raft calls this `InstallSnapshot`).
- Snapshots also record the **configuration** in force at that slot, so membership survives compaction.
- Taking a snapshot must not freeze the system: real implementations copy-on-write or snapshot in the background.

## 8. Variants you will see named

These are stated briefly and carefully; read the original papers before relying on details.

- **Viewstamped Replication** is a replicated-log protocol from the late 1980s (Oki and Liskov), built around a primary and numbered **views**; a revised version appeared in 2012. It has a lot in common with Multi-Paxos and Raft, and is a good independent description of the same ideas.
- **Fast Paxos** lets a client send a value directly to the acceptors, saving a message delay when there is no conflict, at the price of larger quorums and a recovery path when proposals collide.
- **EPaxos** (Egalitarian Paxos) has no fixed leader: any replica can lead a command, and it tracks dependencies so commands that do not conflict can commit without a global order. Correctness is subtler than for leader-based protocols.
- **Flexible Paxos** observes that only the **phase 1 quorum and the phase 2 quorum** have to intersect; they need not each be a majority. A system can use a small phase 2 quorum (cheap commits) and a large phase 1 quorum (rare leader changes).
- **Cheap Paxos, Mencius, Generalized Paxos** and others exist too; searching for them is a good next step.

The Flexible Paxos condition is easy to check: any phase 1 quorum of size `q1` and any phase 2 quorum of size `q2` out of `N` nodes always overlap exactly when `q1 + q2 > N`.

```python
def flexible_overlap(n, q1, q2):
    return min(len(set(a) & set(b)) for a in combinations(range(n), q1) for b in combinations(range(n), q2))

for q1, q2 in [(4, 3), (5, 2), (6, 1), (3, 3), (4, 2)]:
    verdict = "safe" if flexible_overlap(6, q1, q2) >= 1 else "UNSAFE"
    print(f"N=6 phase 1 quorum {q1}, phase 2 quorum {q2}: smallest overlap {flexible_overlap(6, q1, q2)} ({verdict})")
# N=6 phase 1 quorum 4, phase 2 quorum 3: smallest overlap 1 (safe)
# N=6 phase 1 quorum 5, phase 2 quorum 2: smallest overlap 1 (safe)
# N=6 phase 1 quorum 6, phase 2 quorum 1: smallest overlap 1 (safe)
# N=6 phase 1 quorum 3, phase 2 quorum 3: smallest overlap 0 (UNSAFE)
# N=6 phase 1 quorum 4, phase 2 quorum 2: smallest overlap 0 (UNSAFE)
```

The classic majority rule (`4 + 3` on 6 nodes) is just one safe pair. `5 + 2` makes every commit need only 2 acks, at the price of needing 5 nodes to elect a leader. (Failure tolerance changes accordingly: a leader election needs 5 of 6 nodes to be reachable.) For choosing between algorithms the practical advice is boring and good: **use a well-tested Raft or Paxos library rather than writing one**, and understand the one you use.

## 9. Where it is used, and how to read a real implementation

Consensus of this family sits inside a lot of infrastructure (check each project's own documentation, since protocols evolve): coordination and lock services (Chubby is described as Paxos-based; etcd and Consul use Raft; ZooKeeper uses its own related protocol, Zab), replicated databases (Spanner's paper describes Paxos groups per shard, and many databases run Raft or Paxos per shard or range), and the lightweight transactions of Apache Cassandra (a Paxos-based protocol per partition).

When you open a real implementation's source, map it onto what you now know:

| Look for | Concept it implements | Questions to ask |
|----------|------------------------|------------------|
| A persisted `term` / `ballot` / `view` and a `voted_for` / `promised` | The promise | Is it flushed before replying? |
| Accepted entries per index / slot | The log | Can it have holes? What patches them? |
| An election timer and random timeouts | Leader election and back-off | What is the timeout based on? |
| A function counting acks against a quorum size | The quorum rule | Is it always a majority, or configurable (Flexible Paxos)? |
| An "apply" loop with a `last_applied` index | State machine replication | Does it stop at gaps? How does it de-duplicate? |
| A snapshot and a "truncate prefix" operation | Compaction | Can a follower that is too far behind be sent a snapshot? |
| A configuration entry and a "pending change" flag | Membership change | Does it allow two concurrent changes? |
| Tests with fault injection and a model or Jepsen-style checker | The safety test | Can it fail on a planted bug? |

## 10. Common mistakes

- **Choosing quorums that do not intersect**, in a Flexible Paxos scheme or during a membership change.
- Changing membership **by more than one node at a time** with a simple majority rule.
- Letting a new node **vote before it has caught up**.
- **Truncating the log past the snapshot**, or discarding entries a follower still needs without being able to send a snapshot.
- Believing **Raft and Paxos are different problems**: both solve replicated-log consensus.
- Treating a **stale leader** as harmless for reads.
- Comparing **only message counts** and ignoring leader election, failover and catch-up costs.
- Writing your own consensus for production without **randomised or model-checked tests**.

## 11. Two real-world examples

**Example 1: Replacing a failed node** (an illustrative scenario). A five-node group loses one machine for good. The operator adds a fresh machine as a non-voting learner, which downloads the latest snapshot and the log after it. Once it has caught up, the configuration entry `{old four + new one}` is proposed through the log, and takes effect at its slot. Only then does the dead machine's entry get removed in a second change. Doing this one change at a time means every pair of majorities in the sequence overlaps, so the cluster never had two leaders deciding independently.

**Example 2: A slow replica and a short log** (an illustrative scenario). A replica was offline for a week while the leader took snapshots every million entries and deleted older log segments. When the replica returns, the leader finds it no longer has the entries the replica needs. It sends a snapshot instead, the replica installs it, and then receives only the recent log. Operators watching the cluster see a burst of network traffic and a short catch-up, never a divergence in state.

## 12. Practice

1. In the comparison table, which row explains why a Raft follower rejects an entry with a missing predecessor but a Paxos acceptor accepts slot 5 with 4 missing? What fills the hole in Multi-Paxos?
2. Use `raft_grants_vote` to decide: voter log `[(1,'a'), (1,'b'), (3,'c')]`. Which of these candidates gets the vote: last term 3 and length 3; last term 3 and length 2; last term 4 and length 1; last term 2 and length 9?
3. Find the first seed on which the "leader ignores old values" bug is caught, and explain in two sentences what happened using the scripted example of lesson 1.
4. Is changing a 5-node cluster to 6 nodes in one step safe under simple majorities? What about 5 to 7? Predict from the sizes of the majorities, then compute `min_overlap`.
5. Take a snapshot after slot 3 of the log in section 7 and show that a newcomer who installs it reaches the same final state. What is the snapshot and how many log entries remain?
6. For `N = 7`, list which of these Flexible Paxos pairs `(q1, q2)` are safe: `(4,4)`, `(6,2)`, `(5,2)`, `(3,5)`. Check with `flexible_overlap`.

<details>
<summary>Solutions</summary>

1. The "Log shape" row: Raft logs have no holes (log matching, enforced by the previous-entry check of `AppendEntries`); Multi-Paxos acceptors take slots independently and a no-op patches any hole after the fact (a new leader finds the hole from the promises and fills it).
2. The rule compares the last term first and then the length. The voter's last term is 3 with length 3. Last term 3 and length 3: yes (equal). Last term 3 and length 2: no (shorter). Last term 4 and length 1: yes (higher term wins regardless of length). Last term 2 and length 9: no (older term).
   ```python
   voter = [(1, "a"), (1, "b"), (3, "c")]
   for term, length in [(3, 3), (3, 2), (4, 1), (2, 9)]:
       print((term, length), raft_grants_vote(voter, term, length))
   # (3, 3) True
   # (3, 2) False
   # (4, 1) True
   # (2, 9) False
   ```
3. ```python
   print(next(s for s in range(RUNS) if not random_log_run(s, adopt_old_values=False)[0]))
   # 5
   ```
   Seed 5. The buggy leader takes over, ignores what the promises report, and proposes a new command in a slot where an earlier leader's command was already chosen; two different values end up chosen for one slot, exactly like `pay alice` and `pay bob` in lesson 1.
4. 5 to 6 is safe, 5 to 7 is not:
   ```python
   five, six, seven = set("ABCDE"), set("ABCDEF"), set("ABCDEFG")
   print(min_overlap(majorities(five), majorities(six)), min_overlap(majorities(five), majorities(seven)))
   # 1 0
   ```
   Majorities are 3 of 5, 4 of 6 and 4 of 7. A 3-of-5 majority and a 4-of-6 majority must share a node (`3 + 4 > 6`, and both live in the 6 nodes). A 3-of-5 majority and a 4-of-7 majority need not: `{A, B, C}` and `{D, E, F, G}` are disjoint (`3 + 4` is not more than 7). The rule: a step is safe when the old majority size plus the new majority size exceeds the number of nodes in the union.
5. The snapshot after slot 3 holds `{'a': 2, 'b': 5}` as the state of `set a=1`, `incr a`, `set b=5`; five log entries remain.
   ```python
   at_3 = KVStore()
   for command in log[:3]:
       at_3.apply(command)
   fresh = KVStore()
   fresh.applied, fresh.data = at_3.applied, dict(at_3.data)
   for command in log[3:]:
       fresh.apply(command)
   print(dict(sorted(at_3.data.items())), len(log[3:]), "|", fresh.data == leader_store.data)
   # {'a': 2, 'b': 5} 5 | True
   ```
6. Safe when `q1 + q2 > 7`: `(4,4)` yes (8), `(6,2)` yes (8), `(5,2)` no (7), `(3,5)` yes (8).
   ```python
   for q1, q2 in [(4, 4), (6, 2), (5, 2), (3, 5)]:
       print((q1, q2), flexible_overlap(7, q1, q2))
   # (4, 4) 1
   # (6, 2) 1
   # (5, 2) 0
   # (3, 5) 1
   ```

</details>

## 13. Check yourself

1. Name three things Raft makes explicit that Multi-Paxos leaves open.
2. How does a Raft leader repair a follower whose log disagrees with its own?
3. Why does Multi-Paxos let a node with an empty log become leader safely?
4. What is the single condition Flexible Paxos relies on?
5. Why is replacing a 3-node cluster by 3 different nodes in one step unsafe, and how do joint consensus and one-at-a-time changes avoid the problem?
6. What exactly is a snapshot, and what is the rule for discarding log entries?
7. Why is a randomised safety test only meaningful if it also catches a planted bug?
8. Name two practical reasons for choosing a Raft library over writing Multi-Paxos from the paper.

<details>
<summary>Answers</summary>

1. A strong leader, logs without holes (log matching), an election rule that only up-to-date candidates can win, a specified membership change, and a complete description of snapshots (any three).
2. The leader sends `AppendEntries` with the previous index and term; the follower refuses if its previous entry differs, the leader backs up one entry at a time until the logs agree, and the follower then deletes its conflicting suffix and takes the leader's entries.
3. Phase 1 returns everything the acceptors have accepted, so the leader learns every value that may have been chosen, re-proposes it and patches gaps with no-ops. The safety comes from the acceptors' rules, not from the leader's log being complete.
4. Every phase 1 quorum must intersect every phase 2 quorum (`q1 + q2 > N` for plain size-based quorums); phase 2 quorums need not be majorities.
5. Majorities of the old and the new configuration can be disjoint, so two sets of nodes can decide differently. Joint consensus requires a majority of both during the transition, and one-at-a-time changes guarantee that consecutive configurations' majorities overlap.
6. A snapshot is the state machine's state as of a known applied slot (plus the configuration then in force). Entries may be discarded only up to that slot, once the snapshot is durable, and the leader must be able to send the snapshot to followers who need older entries.
7. A clean result from a test that could not fail proves nothing. Planting a known bug and watching the test catch it shows the harness is sensitive enough to notice a real violation.
8. Subtle behaviour (durability, membership, snapshots, catch-up) is specified completely in Raft and implemented and tested in mature libraries; Multi-Paxos from the paper leaves those parts to the implementer, which is where most bugs hide.

</details>

[Back to Distributed Systems](../README.md)
