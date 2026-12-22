# Multi-Paxos and Paxos Variants: Exercises

These problems go with the [Multi-Paxos and Paxos Variants lesson](README.md). Try each one before opening its solution.

## Problems

### Multi-Paxos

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

def make(n, max_delay=1, seed=1):
    sim = Sim(seed=seed, n_acc=n, max_delay=max_delay)
    for i in range(n): sim.add(LogAcceptor(i))
    return sim

def costs(n):
    sim = make(n)
    L = sim.add(Leader(1)); L.campaign(sim); sim.run(4)
    prepare = sim.counter                                  # messages to become leader
    before = sim.counter
    L.submit(sim, "cmd"); sim.run(3)
    per_command = sim.counter - before                     # messages for one command afterwards
    return prepare, per_command, sim.counter               # sim.counter: a full run for one slot, from scratch

for n in (3, 5, 7):
    prepare, per_command, full = costs(n)
    print(f"{n:>2} {prepare:>13} {per_command:>12} {full:>19} {prepare + 100 * per_command:>15} {100 * full:>15}")
#  N  prepare once  per command  full Paxos/command  100 cmds multi  100 cmds naive
#  3             6            6                  12             606            1200
#  5            10           10                  20            1010            2000
#  7            14           14                  28            1414            2800

sim = make(5)
L1 = sim.add(Leader(1)); L2 = sim.add(Leader(2))
L1.campaign(sim); sim.run(4)
# L1 state: leading | messages for the one-off prepare phase: 10
before = sim.counter
for cmd in ["set x=1", "set y=2", "set x=3"]:
    L1.submit(sim, cmd)
sim.run(3)
# log: ['set x=1', 'set y=2', 'set x=3'] | messages per command: 10

sim.groups = [{"L1"}, {"L2", "A0", "A1", "A2", "A3", "A4"}]     # slot 4: L1 is isolated, its Accepts never leave
L1.submit(sim, "set z=4")
sim.groups = [{"L1", "A1"}, {"L2", "A0", "A2", "A3", "A4"}]     # slot 5: only acceptor A1 hears L1
L1.submit(sim, "set w=5"); sim.run(3)
L1.alive = False                                                # L1 crashes
# chosen so far: {1: ['set x=1'], 2: ['set y=2'], 3: ['set x=3']}
# A1 accepted slots: [1, 2, 3, 5] | A0 accepted slots: [1, 2, 3]

def slot_table(sim, n_slots):
    ids = sorted(sim.acceptor_ids)
    print(f"{'slot':<5}" + "".join(f"{a:<11}" for a in ids) + "chosen")
    chosen = sim.chosen()
    for slot in range(1, n_slots + 1):
        cells = ""
        for a in ids:
            held = sim.nodes[a].accepted.get(slot)
            cells += f"{held[1] if held else '-':<11}"
        print(f"{slot:<5}{cells}{sorted(chosen[slot])[0] if slot in chosen else '-'}")

slot_table(sim, 5)
# slot A0         A1         A2         A3         A4         chosen
# 1    set x=1    set x=1    set x=1    set x=1    set x=1    set x=1
# 2    set y=2    set y=2    set y=2    set y=2    set y=2    set y=2
# 3    set x=3    set x=3    set x=3    set x=3    set x=3    set x=3
# 4    -          -          -          -          -          -
# 5    -          set w=5    -          -          -          -

sim.groups = [{"L2", "A1", "A2", "A3"}, {"L1", "A0", "A4"}]     # L2 can reach a majority that includes A1
L2.campaign(sim); sim.run(4)
L2.submit(sim, "set v=6"); sim.run(3)
# L2 state: leading | L2 next free slot: 7
# log: ['set x=1', 'set y=2', 'set x=3', 'no-op', 'set w=5', 'set v=6']
slot_table(sim, 6)
# slot A0         A1         A2         A3         A4         chosen
# 1    set x=1    set x=1    set x=1    set x=1    set x=1    set x=1
# 2    set y=2    set y=2    set y=2    set y=2    set y=2    set y=2
# 3    set x=3    set x=3    set x=3    set x=3    set x=3    set x=3
# 4    -          no-op      no-op      no-op      -          no-op
# 5    -          set w=5    set w=5    set w=5    -          set w=5
# 6    -          set v=6    set v=6    set v=6    -          set v=6

def stale_leader_story():
    sim = make(5)
    L1 = sim.add(Leader(1)); L2 = sim.add(Leader(2))
    L1.campaign(sim); sim.run(4)
    L1.submit(sim, "a"); sim.run(3)
    L2.campaign(sim); sim.run(4)
    print("before L1 hears:", L1.state, "|", L2.state)
    accepted = L1.submit(sim, "stale write"); sim.run(3)
    print("L1 thought it was leading:", accepted, "| now:", L1.state, "| log:", log_prefix(sim))

stale_leader_story()
# before L1 hears: leading | leading
# L1 thought it was leading: True | now: deposed | log: ['a']

def scripted(adopt):
    sim = make(5)
    L1 = sim.add(Leader(1)); L2 = sim.add(Leader(2, adopt_old_values=adopt))
    L1.campaign(sim); sim.run(4); L1.submit(sim, "pay alice"); sim.run(3)
    L1.alive = False
    L2.campaign(sim); sim.run(4); L2.submit(sim, "pay bob"); sim.run(3)
    return {s: sorted(v) for s, v in sim.chosen().items()}

# correct leader: {1: ['pay alice'], 2: ['pay bob']}
# buggy leader:   {1: ['pay alice', 'pay bob']}

def known_committed(leader, sim):
    n = 0
    while len(leader.acks.get(n + 1, ())) >= sim.quorum:
        n += 1
    return n

def ticks_to_commit(k, pipelined):
    sim = make(5)
    L = sim.add(Leader(1)); L.campaign(sim); sim.run(4)
    start = sim.now
    for j in range(k):
        L.submit(sim, f"c{j}")
        if not pipelined:
            while known_committed(L, sim) < j + 1:          # wait for each command before sending the next
                sim.step()
    while known_committed(L, sim) < k:
        sim.step()
    return sim.now - start

for k in (1, 5, 10, 20):
    print(f"{k:>2} commands: one at a time {ticks_to_commit(k, False):>2} ticks, pipelined {ticks_to_commit(k, True):>2} ticks")
#  1 commands: one at a time  2 ticks, pipelined  2 ticks
#  5 commands: one at a time 10 ticks, pipelined  2 ticks
# 10 commands: one at a time 20 ticks, pipelined  2 ticks
# 20 commands: one at a time 40 ticks, pipelined  2 ticks

class KVStore:
    """Commands: 'set k=v', 'incr k', 'del k', 'no-op'. A 'client#seq ' prefix enables de-duplication."""
    def __init__(self, dedupe=False):
        self.data, self.applied, self.dedupe, self.last, self.skipped = {}, 0, dedupe, {}, 0
    def apply(self, command):
        self.applied += 1
        first, _, rest = command.partition(" ")
        if "#" in first:                                  # "client#seq command": a client command with an id
            client, seq = first.split("#")
            if self.dedupe and self.last.get(client, 0) >= int(seq):
                self.skipped += 1
                return
            self.last[client] = int(seq)
            command = rest
        op, _, arg = command.partition(" ")
        if op == "set":
            key, value = arg.split("=")
            self.data[key] = int(value)
        elif op == "incr":
            self.data[arg] = self.data.get(arg, 0) + 1
        elif op == "del":
            self.data.pop(arg, None)                      # "no-op" falls through and changes nothing

def catch_up(store, chosen):
    """Apply the next chosen slots in order; stop at the first slot that is not chosen yet (a gap)."""
    while store.applied + 1 in chosen:
        (command,) = chosen[store.applied + 1]
        store.apply(command)

chosen = sim.chosen()
early = {slot: v for slot, v in chosen.items() if slot <= 3}
no_slot_4 = {slot: v for slot, v in chosen.items() if slot != 4}
for name, view in (("lagging", early), ("up to date", chosen), ("missing slot 4", no_slot_4)):
    replica = KVStore()
    catch_up(replica, view)
    print(f"{name:<15} applied {replica.applied} slots -> {dict(sorted(replica.data.items()))}")
# lagging         applied 3 slots -> {'x': 3, 'y': 2}
# up to date      applied 6 slots -> {'v': 6, 'w': 5, 'x': 3, 'y': 2}
# missing slot 4  applied 3 slots -> {'x': 3, 'y': 2}

log = ["alice#1 incr hits", "alice#2 incr hits", "alice#2 incr hits", "bob#1 incr hits"]   # alice's #2 was retried
for dedupe in (False, True):
    replica = KVStore(dedupe=dedupe)
    for command in log:
        replica.apply(command)
    print(f"dedupe={dedupe!s:<5} hits={replica.data['hits']} skipped={replica.skipped}")
# dedupe=False hits=4 skipped=0
# dedupe=True  hits=3 skipped=1
```

</details>

1. With 7 acceptors, how many messages does a Multi-Paxos leader need for one command once it is established? Predict it, then check it, and compare with the cost of a full single-decree run.
2. In experiment 2, `L2`'s majority included `A1`, which held slot 5. Predict what the log would be if `L2` had reached the majority `{A2, A3, A4}` instead. Then check with a smaller scenario in which only slot 3 is half-finished.
3. Predict the ticks needed to commit 10 commands one at a time and pipelined on 5 acceptors with one-tick latency, then compare with experiment 4. Why does pipelining not change the message count?
4. Two of seven acceptors are crashed. How many messages does an established leader send for one command? Does the command still commit?
5. A replica has applied slots 1 to 3 of the log from section 8, and slot 4 arrives as `no-op`. What does the state look like after applying slots 4, 5, 6? Check with `catch_up`.
6. A client retries `incr n` with id `carol#1`, and both copies are chosen. Without de-duplication, what is `n`? Why can the consensus layer not simply remove the duplicate?

<details>
<summary>Solutions</summary>

1. The leader sends `Accept` to 7 acceptors and receives 7 `Accepted` replies: `7 + 7 = 14` messages, one round trip. A full single-decree run costs 4 rounds of 7 messages, 28.
   ```python no-run
   for n in (5, 7):
       sim7 = make(n)
       L = sim7.add(Leader(1)); L.campaign(sim7); sim7.run(4)
       before = sim7.counter
       L.submit(sim7, "cmd"); sim7.run(3)
       print(f"{n} acceptors: messages for one command once the leader is established:", sim7.counter - before)
   # 5 acceptors: messages for one command once the leader is established: 10
   # 7 acceptors: messages for one command once the leader is established: 14
   ```
2. If `L2`'s majority never saw slot 5 (only `A1` held it), nobody reports it, so it is **not** re-proposed: it was never chosen, so dropping it is safe and `L2` carries on from slot 4. Check with slot 3 half-finished (only `A0` accepted it):
   ```python no-run
   def slot3_story(side):
       sim = make(5)
       L1 = sim.add(Leader(1)); L2 = sim.add(Leader(2))
       L1.campaign(sim); sim.run(4)
       L1.submit(sim, "set a=1"); L1.submit(sim, "set b=2"); sim.run(3)
       sim.groups = [{"L1", "A0"}, {"L2", "A1", "A2", "A3", "A4"}]
       L1.submit(sim, "set c=3"); sim.run(3)               # slot 3 reaches only A0
       L1.alive = False
       sim.groups = [set(side) | {"L2"}, {"L1"} | ({"A0", "A1", "A2", "A3", "A4"} - set(side))]
       L2.campaign(sim); sim.run(4); L2.submit(sim, "set d=4"); sim.run(3)
       return log_prefix(sim)

   print(slot3_story({"A0", "A1", "A2"}))
   # ['set a=1', 'set b=2', 'set c=3', 'set d=4']
   print(slot3_story({"A2", "A3", "A4"}))
   # ['set a=1', 'set b=2', 'set d=4']
   ```
   Which command survives depends on which majority the new leader happens to reach. Both are correct: `set c=3` was never chosen, so no client was told it committed.
3. Sequential: 2 ticks per command, so 20; pipelined: 2. The messages are the same `2N` per command in both cases; pipelining only stops the leader waiting between sends. (The ticks printed in experiment 4 confirm 20 and 2 for 10 commands.)
4. The leader still sends `Accept` to all 7 acceptors, but only the 5 live ones reply: `7 + 5 = 12` messages. The command commits because 5 is a majority of 7.
   ```python no-run
   sim7 = make(7)
   L = sim7.add(Leader(1)); L.campaign(sim7); sim7.run(4)
   for a in ("A5", "A6"): sim7.nodes[a].alive = False
   before = sim7.counter
   L.submit(sim7, "cmd"); sim7.run(3)
   print(sim7.counter - before, log_prefix(sim7))
   # 12 ['cmd']
   ```
5. Slot 4 is `no-op` (nothing changes), slot 5 sets `w=5` and slot 6 sets `v=6`, giving the same state as the up-to-date replica:
   ```python no-run
   replica = KVStore()
   catch_up(replica, early)
   catch_up(replica, chosen)
   print(replica.applied, dict(sorted(replica.data.items())))
   # 6 {'v': 6, 'w': 5, 'x': 3, 'y': 2}
   ```
6. Without de-duplication `n` is 2. The consensus layer only agrees on the order of opaque commands; it cannot know that two different slots carry "the same" client request. The state machine must recognise the id.

</details>

### Paxos Versus Raft, Membership, Snapshots and Variants

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import random
from collections import Counter
from itertools import combinations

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

sim_for_acc = Sim(seed=1, n_acc=5, max_delay=1)
acc = sim_for_acc.add(LogAcceptor(0))
for slot, command in ((1, "set x=1"), (2, "set y=2"), (5, "set w=5")):             # slots 3 and 4 never arrive
    acc.handle(sim_for_acc, "L1", {"type": "Accept", "b": (1, 1), "slot": slot, "v": command})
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
# True [(1, 'set x=1'), (1, 'set y=2')]
# entry 5 with previous index 4: False [(1, 'set x=1'), (1, 'set y=2')]

leader_log = [(1, "set x=1"), (1, "set y=2"), (1, "set z=3"), (1, "set v=4"), (1, "set w=5")]
next_index = 5
while True:
    prev = next_index - 1
    ok = follower.append_entries(prev, leader_log[prev - 1][0] if prev else 0, leader_log[prev:])
    print("nextIndex", next_index, "->", ok)
    if ok:
        break
    next_index -= 1
# nextIndex 5 -> False
# nextIndex 4 -> False
# nextIndex 3 -> True
# True

stale = RaftFollower()
stale.append_entries(0, 0, [(1, "set x=1"), (1, "set y=2"), (1, "set z=9")])       # z=9 came from an old leader, never committed
# True [(1, 'set x=1'), (1, 'set y=2'), (2, 'set w=5')]

def raft_grants_vote(voter_log, cand_last_term, cand_last_index):
    last_term = voter_log[-1][0] if voter_log else 0
    return (cand_last_term, cand_last_index) >= (last_term, len(voter_log))

voter = [(1, "set x=1"), (2, "set y=2")]
print("empty log:", raft_grants_vote(voter, 0, 0), "| up to date:", raft_grants_vote(voter, 2, 2),
      "| longer but older term:", raft_grants_vote(voter, 1, 5), "| same term, shorter:", raft_grants_vote(voter, 2, 1))
# empty log: False | up to date: True | longer but older term: False | same term, shorter: False

sim = Sim(seed=1, n_acc=5, max_delay=1)
for i in range(5): sim.add(LogAcceptor(i))
L1 = sim.add(Leader(1)); L2 = sim.add(Leader(2))
L1.campaign(sim); sim.run(4); L1.submit(sim, "set x=1"); L1.submit(sim, "set y=2"); sim.run(3)
L1.alive = False
L2.campaign(sim); sim.run(4)                              # L2 starts with an empty log
# new leader: leading | next free slot: 3 | log: ['set x=1', 'set y=2']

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
# correct Multi-Paxos: unsafe runs: 0 of 2000 | longest agreed log prefix: 8
bad = sum(not random_log_run(s, adopt_old_values=False)[0] for s in range(RUNS))
# leader ignores old values: unsafe runs: 227 of 2000

# [(0, 1084), (1, 360), (2, 253), (3, 159), (4, 87), (5, 41), (6, 14), (7, 1), (8, 1)]
# first seed caught by the bug: 5

def majorities(nodes):
    nodes = sorted(nodes)
    return [set(c) for c in combinations(nodes, len(nodes) // 2 + 1)]

def min_overlap(quorums_a, quorums_b):
    return min(len(a & b) for a in quorums_a for b in quorums_b)

old, new = majorities({"A", "B", "C"}), majorities({"C", "D", "E"})
# switch {A,B,C} -> {C,D,E} at once, smallest overlap of an old and a new majority: 0

joint = [a | b for a in old for b in new]                     # a joint quorum: a majority of old AND a majority of new
# joint vs old: 1 | joint vs new: 1 | joint vs joint: 1
for before, after in [({"A", "B", "C"}, {"A", "B", "C", "D"}), ({"A", "B", "C"}, {"A", "B", "C", "D", "E"}),
                      ({"A", "B", "C", "D"}, {"A", "B", "C", "D", "E"}), ({"A", "B", "C"}, {"A", "B"})]:
    print(f"{len(before)} -> {len(after)} nodes: smallest overlap {min_overlap(majorities(before), majorities(after))}")
# 3 -> 4 nodes: smallest overlap 1
# 3 -> 5 nodes: smallest overlap 0
# 4 -> 5 nodes: smallest overlap 1
# 3 -> 2 nodes: smallest overlap 1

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
# snapshot at slot 5 = {'b': 6} | log entries kept: 3 of 8

newcomer = KVStore()
newcomer.applied, newcomer.data = snapshot[0], dict(snapshot[1])           # install the snapshot
for command in retained:
    newcomer.apply(command)
# newcomer: 8 {'b': 6, 'c': 10} | leader: 8 {'b': 6, 'c': 10}
# same state: True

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

</details>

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
   ```python no-run
   voter = [(1, "a"), (1, "b"), (3, "c")]
   for term, length in [(3, 3), (3, 2), (4, 1), (2, 9)]:
       print((term, length), raft_grants_vote(voter, term, length))
   # (3, 3) True
   # (3, 2) False
   # (4, 1) True
   # (2, 9) False
   ```
3. ```python no-run
   print(next(s for s in range(RUNS) if not random_log_run(s, adopt_old_values=False)[0]))
   # 5
   ```
   Seed 5. The buggy leader takes over, ignores what the promises report, and proposes a new command in a slot where an earlier leader's command was already chosen; two different values end up chosen for one slot, exactly like `pay alice` and `pay bob` in lesson 1.
4. 5 to 6 is safe, 5 to 7 is not:
   ```python no-run
   five, six, seven = set("ABCDE"), set("ABCDEF"), set("ABCDEFG")
   print(min_overlap(majorities(five), majorities(six)), min_overlap(majorities(five), majorities(seven)))
   # 1 0
   ```
   Majorities are 3 of 5, 4 of 6 and 4 of 7. A 3-of-5 majority and a 4-of-6 majority must share a node (`3 + 4 > 6`, and both live in the 6 nodes). A 3-of-5 majority and a 4-of-7 majority need not: `{A, B, C}` and `{D, E, F, G}` are disjoint (`3 + 4` is not more than 7). The rule: a step is safe when the old majority size plus the new majority size exceeds the number of nodes in the union.
5. The snapshot after slot 3 holds `{'a': 2, 'b': 5}` as the state of `set a=1`, `incr a`, `set b=5`; five log entries remain.
   ```python no-run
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
   ```python no-run
   for q1, q2 in [(4, 4), (6, 2), (5, 2), (3, 5)]:
       print((q1, q2), flexible_overlap(7, q1, q2))
   # (4, 4) 1
   # (6, 2) 1
   # (5, 2) 0
   # (3, 5) 1
   ```

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Multi-Paxos](01-multi-paxos-log-replication.md) · [Paxos Versus Raft, Membership, Snapshots and Variants](02-paxos-vs-raft-and-variants.md)
