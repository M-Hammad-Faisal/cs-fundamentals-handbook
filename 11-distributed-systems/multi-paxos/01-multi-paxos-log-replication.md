# Multi-Paxos: Replicating a Log with a Stable Leader

**Prerequisites:** [Multi-Paxos and Paxos Variants](README.md) (the concept page), [Paxos: Single-Decree Consensus](../paxos/README.md) (the two phases and the safety rule), [Consensus and Raft](../consensus/01-consensus-and-raft.md). **You will learn:** how a one-shot protocol becomes a **replicated log**: slots, the **stable leader** that skips phase 1, what a new leader does after a failure (**re-proposal and no-ops**), what it costs in messages, why **pipelining** helps, and how every replica turns the same log into the same **state** with a tiny key-value store.

## 1. In plain words

A database does not decide one thing. It decides a long **sequence of commands**: set `x` to 1, then `y` to 2, then `x` to 3. If every replica applies the same commands in the same order, they all end in the same state. This is **state machine replication**, and the sequence is the **log**.

**Analogy: a minute book with numbered lines.** The committee from the Paxos topic now writes many decisions. Each decision goes on its own numbered **slot** (line 1, line 2, ...). To get a decision on line 5, the committee runs one Paxos instance **for slot 5**. If every line needed a full Paxos run, each line would cost two round trips. But a committee with a **chairperson** can do better: the chairperson asks the voters once, "promise to follow me from now on, and tell me everything you already recorded." After that, each new line only needs "please record this on line k", answered by a majority. That chairperson is the **stable leader**, and the whole idea is **Multi-Paxos**.

## 2. From one decision to a log

Run a separate single-decree Paxos instance per slot:

| Slot | Instance | Chosen value |
|------|----------|--------------|
| 1 | Paxos for slot 1 | `set x=1` |
| 2 | Paxos for slot 2 | `set y=2` |
| 3 | Paxos for slot 3 | `set x=3` |

Each instance has its own accepted value per acceptor but they all share **one promise**. The key observation:

> Phase 1 does not depend on the value being proposed. A proposer can run phase 1 **once**, for **all slots at once**, and then run only phase 2 for each new command, as long as nobody preempts it with a higher ballot.

So an acceptor keeps a single `promised` ballot and a **map from slot to accepted proposal**. A `Promise` carries the whole map (everything the acceptor has accepted so far).

**Taking over after a leader failure.** A new leader runs phase 1 with one ballot. Each promise lists every slot that acceptor accepted. The new leader then:

1. For each slot, takes the value with the **highest ballot** among the promises (the single-decree rule, per slot) and **re-proposes** it under its own ballot.
2. For a **gap** (a slot below the highest known slot where no promise reported anything), proposes a **no-op**, a command that does nothing, so the log has no hole. Any value there would have been reported if it could have been chosen, so a no-op is safe.
3. Continues with new commands from the next free slot.

## 3. The simulator

The simulator is a seeded network (`Sim`) with message loss, duplication, random delay, crashes and partitions, plus a `LogAcceptor` (one promise, one accepted proposal per slot, assumed durable), a `Leader`, and `log_prefix`, the learner rule: **a replica may apply slot `k` only when slots `1..k-1` are all chosen.** (A value counts as chosen once a majority of acceptors accepted the same ballot for that slot; `Sim.chosen()` counts exactly that.)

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

Simplifications: acceptors never lose state, there is no client protocol, no snapshots and no membership change. A real system also tells replicas which slots are chosen and lets a lagging replica catch up. The [next lesson](02-paxos-vs-raft-and-variants.md) covers snapshots and membership.

## 4. Experiment 1: what the stable leader saves

Count messages. One **Prepare/Promise** round to become leader costs `2N` messages for `N` acceptors. Each command after that is `N` `Accept`s and `N` `Accepted`s: `2N` messages and one round trip. A full single-decree Paxos per command costs `4N`. We measure all three with the simulator:

```python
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

print(f"{'N':>2} {'prepare once':>13} {'per command':>12} {'full Paxos/command':>19} {'100 cmds multi':>15} {'100 cmds naive':>15}")
for n in (3, 5, 7):
    prepare, per_command, full = costs(n)
    print(f"{n:>2} {prepare:>13} {per_command:>12} {full:>19} {prepare + 100 * per_command:>15} {100 * full:>15}")
#  N  prepare once  per command  full Paxos/command  100 cmds multi  100 cmds naive
#  3             6            6                  12             606            1200
#  5            10           10                  20            1010            2000
#  7            14           14                  28            1414            2800
```

Per command the saving is half (`2N` instead of `4N`) and it also removes one **round trip** of latency: the client waits for one `Accept`/`Accepted` exchange instead of two exchanges. For 100 commands on 5 acceptors, 1010 messages instead of 2000. (Real systems cut more: the leader batches many commands per message.)

## 5. Experiment 2: a stable leader, a failed leader, a gap

Leader `L1` is elected and commits three commands. Then it fails in an awkward way: its `Accept` for slot 4 never leaves (it is cut off), and its `Accept` for slot 5 reaches only acceptor `A1`. `L1` then crashes. Leader `L2` takes over using a majority that includes `A1`.

```python
sim = make(5)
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
```

A table of what every acceptor holds, slot by slot, makes the situation visible: **accepted** (per acceptor) is not the same as **chosen** (a majority accepted the same ballot).

```python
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
```

Slot 5 is on one acceptor only, so it is **not chosen**. Now `L2` takes over, reaching a majority that includes `A1`:

```python
sim.groups = [{"L2", "A1", "A2", "A3"}, {"L1", "A0", "A4"}]     # L2 can reach a majority that includes A1
L2.campaign(sim); sim.run(4)
L2.submit(sim, "set v=6"); sim.run(3)
print("L2 state:", L2.state, "| L2 next free slot:", L2.next_slot)
# L2 state: leading | L2 next free slot: 7
print("log:", log_prefix(sim))
# log: ['set x=1', 'set y=2', 'set x=3', 'no-op', 'set w=5', 'set v=6']
slot_table(sim, 6)
# slot A0         A1         A2         A3         A4         chosen
# 1    set x=1    set x=1    set x=1    set x=1    set x=1    set x=1
# 2    set y=2    set y=2    set y=2    set y=2    set y=2    set y=2
# 3    set x=3    set x=3    set x=3    set x=3    set x=3    set x=3
# 4    -          no-op      no-op      no-op      -          no-op
# 5    -          set w=5    set w=5    set w=5    -          set w=5
# 6    -          set v=6    set v=6    set v=6    -          set v=6
```

What happened:

- **Phase 1 once:** 10 messages (5 prepares, 5 promises) to become leader. After that each command cost **10 messages** and one round trip.
- **The old leader's half-finished work:** slot 5 (`set w=5`) was accepted by `A1` only, but `A1` remembered it. Slot 4 was accepted by nobody.
- **The new leader's phase 1** heard from `A1`, `A2` and `A3`. `A1`'s promise listed slot 5, so `L2` **re-proposed `set w=5`** under its own ballot: it might have been chosen, so it must be kept. Nobody reported slot 4, so `L2` filled the **gap with a no-op**, and carried on at slot 6.
- The table now shows slots 4 to 6 on `A1`, `A2`, `A3`; `A0` and `A4` (on the other side of the partition) simply lag and will catch up later. No command was lost, none duplicated and no hole remains.

## 6. Experiment 3: a stale leader, and why re-proposal is mandatory

**A stale leader cannot corrupt the log.** `L1` is elected and commits `a`. `L2` then campaigns with a higher ballot. `L1` has not heard yet and goes on accepting client commands:

```python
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
```

For one moment both leaders believe they are in charge. `L1`'s `Accept` carries the old ballot, the acceptors have promised the higher one, and they refuse; `L1` learns it is **deposed**. The stale write never enters the log. This is the same safety-from-acceptors point as in single-decree Paxos: **leaders affect speed, not correctness.**

**Re-proposal is not optional.** Drop the rule "adopt what the promises report" and a new leader overwrites a chosen slot. With `adopt_old_values=False` (the planted bug used in the random test of the next lesson), `L2` ignores the promises and starts its log at slot 1:

```python
def scripted(adopt):
    sim = make(5)
    L1 = sim.add(Leader(1)); L2 = sim.add(Leader(2, adopt_old_values=adopt))
    L1.campaign(sim); sim.run(4); L1.submit(sim, "pay alice"); sim.run(3)
    L1.alive = False
    L2.campaign(sim); sim.run(4); L2.submit(sim, "pay bob"); sim.run(3)
    return {s: sorted(v) for s, v in sim.chosen().items()}

print("correct leader:", scripted(True))
# correct leader: {1: ['pay alice'], 2: ['pay bob']}
print("buggy leader:  ", scripted(False))
# buggy leader:   {1: ['pay alice', 'pay bob']}
```

The correct leader sees slot 1 in the promises, re-proposes `pay alice`, and puts `pay bob` in slot 2. The buggy one reuses slot 1, so **two different commands are chosen for the same slot**: replicas that applied slot 1 at different times disagree forever.

## 7. Experiment 4: pipelining

A stable leader does not have to wait for slot `k` to be acknowledged before it sends slot `k + 1`. Each slot is an independent phase 2, so many can be in flight at once (the log order is still the slot order). The leader counts a slot as committed when a majority of `Accepted` replies reach it. With a one-tick network, one at a time versus pipelined:

```python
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
```

One at a time costs a round trip (2 ticks) per command; pipelined, all 20 finish in the time of one. The message count is the same; only the waiting changes. The price is complexity: with many slots in flight a failed leader leaves many half-finished slots (the gaps of experiment 2), which is exactly what the no-op rule repairs.

## 8. State machine replication: applying the log

The log is only useful if every replica turns it into the same state. A **state machine** is a deterministic program: the same commands in the same order give the same state. Here is a tiny key-value store, and `catch_up`, which applies chosen slots in order and **stops at the first gap**.

```python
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
```

Use the log that experiment 2 produced (`sim` still holds that cluster). Three replicas hear about different amounts of it: one replica knows only slots 1 to 3, one has heard everything, and one has heard everything **except slot 4**:

```python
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
```

Notice three facts:

- The lagging replica's state is a **prefix** of the up-to-date one's: it is behind, not different. Any two replicas that have applied the same number of slots hold the same state.
- The replica missing slot 4 stops at 3 even though slots 5 and 6 are chosen: it **must not skip** a slot. Applying slot 5 first would run `set w=5` before whatever slot 4 held, and the replicas would diverge if slot 4 were a real command. This is why the new leader **fills gaps with no-ops**: a no-op lets everyone move past the hole.
- A `no-op` is a real log entry: it takes a slot, every replica applies it, and it changes nothing.

**Duplicates.** A client that times out sends its command again, and both copies can be chosen in different slots. The log faithfully records both; the state machine must decide what to do. Give every client command an id (`client#seq`) and let the state machine ignore a repeat:

```python
log = ["alice#1 incr hits", "alice#2 incr hits", "alice#2 incr hits", "bob#1 incr hits"]   # alice's #2 was retried
for dedupe in (False, True):
    replica = KVStore(dedupe=dedupe)
    for command in log:
        replica.apply(command)
    print(f"dedupe={dedupe!s:<5} hits={replica.data['hits']} skipped={replica.skipped}")
# dedupe=False hits=4 skipped=0
# dedupe=True  hits=3 skipped=1
```

Consensus makes every replica agree on the **order**; it does not make a command safe to run twice. Exactly-once effects come from the state machine remembering the last sequence number per client (the same idea as the idempotency keys of the [transactions](../transactions/README.md) topic).

## 9. What changes in real systems

- **Durable acceptors:** each acceptor flushes its promise and every accepted slot before replying.
- **Telling replicas what is chosen:** the leader piggybacks "slots up to `k` are committed" on later messages, so replicas apply entries without running a learner protocol.
- **Batching and pipelining:** many commands per `Accept` message and many slots in flight (experiment 4).
- **Reads:** a stale leader could serve old data, so linearisable reads use leases, a read through the log, or a quorum check.
- **Leader election** with timeouts and back-off (the single-decree lesson on liveness), and **client sessions** for de-duplication (section 8).
- **Catch-up, snapshots and reconfiguration:** see the [next lesson](02-paxos-vs-raft-and-variants.md).

## 10. Common mistakes

- **Skipping the highest-ballot rule per slot** on takeover: the new leader overwrites a chosen slot (experiment 3).
- **Leaving a gap** instead of a no-op: replicas stall at the hole for ever.
- **Applying slots out of order**, or past a gap.
- Treating "accepted by one acceptor" as **chosen**.
- **Not de-duplicating** client retries, so one logical command runs twice.
- Believing the **leader** is what keeps the log safe, instead of the acceptors' ballot rule. A stale leader is harmless; a stale leader that *serves reads* is not.
- **Forgetting the one-off cost**: a leader that campaigns for every command pays full single-decree prices.
- Counting messages only for the happy path: failover, retransmission and catch-up are part of the real cost.

## 11. Two real-world examples

**Example 1: A bank ledger replica set** (an illustrative scenario). A ledger service replicates every transfer through a three-node Multi-Paxos group. The leader crashes after sending a transfer to one follower. The new leader's phase 1 finds that follower's accepted slot, re-proposes it, and the transfer appears exactly once, in the same position, on every replica. Had the new leader started a fresh log, a customer could have seen one transfer applied on one replica and a different transfer in the same position on another.

**Example 2: A configuration store** (an illustrative scenario). A metadata service stores cluster settings as a log of changes. A replica that was powered off for a day comes back far behind. It cannot ask the acceptors to re-run consensus for old slots; it asks a peer for the chosen entries, applies them in order from its last applied slot, and stops at any slot it has not received. Replicas that applied the same prefix always hold the same settings.

## 12. Practice

1. With 7 acceptors, how many messages does a Multi-Paxos leader need for one command once it is established? Predict it, then check it, and compare with the cost of a full single-decree run.
2. In experiment 2, `L2`'s majority included `A1`, which held slot 5. Predict what the log would be if `L2` had reached the majority `{A2, A3, A4}` instead. Then check with a smaller scenario in which only slot 3 is half-finished.
3. Predict the ticks needed to commit 10 commands one at a time and pipelined on 5 acceptors with one-tick latency, then compare with experiment 4. Why does pipelining not change the message count?
4. Two of seven acceptors are crashed. How many messages does an established leader send for one command? Does the command still commit?
5. A replica has applied slots 1 to 3 of the log from section 8, and slot 4 arrives as `no-op`. What does the state look like after applying slots 4, 5, 6? Check with `catch_up`.
6. A client retries `incr n` with id `carol#1`, and both copies are chosen. Without de-duplication, what is `n`? Why can the consensus layer not simply remove the duplicate?

<details>
<summary>Solutions</summary>

1. The leader sends `Accept` to 7 acceptors and receives 7 `Accepted` replies: `7 + 7 = 14` messages, one round trip. A full single-decree run costs 4 rounds of 7 messages, 28.
   ```python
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
   ```python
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
   ```python
   sim7 = make(7)
   L = sim7.add(Leader(1)); L.campaign(sim7); sim7.run(4)
   for a in ("A5", "A6"): sim7.nodes[a].alive = False
   before = sim7.counter
   L.submit(sim7, "cmd"); sim7.run(3)
   print(sim7.counter - before, log_prefix(sim7))
   # 12 ['cmd']
   ```
5. Slot 4 is `no-op` (nothing changes), slot 5 sets `w=5` and slot 6 sets `v=6`, giving the same state as the up-to-date replica:
   ```python
   replica = KVStore()
   catch_up(replica, early)
   catch_up(replica, chosen)
   print(replica.applied, dict(sorted(replica.data.items())))
   # 6 {'v': 6, 'w': 5, 'x': 3, 'y': 2}
   ```
6. Without de-duplication `n` is 2. The consensus layer only agrees on the order of opaque commands; it cannot know that two different slots carry "the same" client request. The state machine must recognise the id.

</details>

## 13. Check yourself

1. Why does Multi-Paxos need only phase 2 for each command once a leader is stable?
2. What does an acceptor's `Promise` contain in Multi-Paxos, and what does a new leader do with it?
3. What is a no-op for, and why is it safe to put one in a gap?
4. How many messages does one command cost for `N` acceptors with a stable leader, and what does a full single-decree run cost?
5. Why can a stale leader not corrupt the log?
6. Why must a replica stop applying at the first gap?
7. What does pipelining change, and what does it leave the same?
8. Why must the state machine, not the consensus layer, handle duplicate client commands?

<details>
<summary>Answers</summary>

1. Phase 1 (prepare) does not depend on the value, so one prepare with one ballot can cover all slots. The leader keeps its promise from a majority, and each command is a phase 2 for the next free slot, unless a higher ballot appears.
2. The promise carries the acceptor's accepted proposal for every slot (slot to ballot and value). The new leader takes the highest-ballot value per slot, re-proposes it under its own ballot, and fills gaps below the highest known slot with no-ops.
3. A no-op fills a slot where no promise reported a value, so the log has no hole and replicas can move past it. It is safe because any value that could have been chosen in that slot would have been reported by an acceptor in the new leader's majority.
4. `2N` messages (`N` accepts and `N` accepted) and one round trip with a stable leader; `4N` and two round trips for a full single-decree run.
5. Its `Accept`s carry an old ballot, and the acceptors have promised a higher one, so they refuse; the leader learns it is deposed. Only the acceptors' ballot rule decides what is accepted.
6. The state machine is order-sensitive: applying a later slot before an earlier one could give a different state than other replicas. It waits until the missing slot is chosen and known.
7. Pipelining lets the leader send many slots without waiting for each to be acknowledged, cutting the waiting time (ticks) per command. The messages per command and the safety rules stay the same.
8. Consensus orders opaque commands and has no idea that two slots carry the same logical request. The state machine, using a client id and sequence number, can recognise and ignore the repeat.

</details>

[Back to Distributed Systems](../README.md)
