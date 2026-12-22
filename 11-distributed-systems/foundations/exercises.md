# Foundations of Distributed Systems: Exercises

These problems go with the [Foundations of Distributed Systems lesson](README.md). Try each one before opening its solution.

## Problems

### Failures, Time and Clocks in Distributed Systems

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import random

class Network:
    """Delivers messages with random loss, delay and duplication, deterministically (seeded)."""
    def __init__(self, seed=0, loss=0.0, max_delay=3, duplicate=0.0):
        self.rng = random.Random(seed)
        self.loss, self.max_delay, self.duplicate = loss, max_delay, duplicate
        self.now = 0
        self.in_flight = []                       # (deliver_at, order, dst, msg)
        self.counter = 0
        self.log = []

    def send(self, src, dst, msg):
        copies = 2 if self.rng.random() < self.duplicate else 1
        for _ in range(copies):
            if self.rng.random() < self.loss:
                self.log.append(("LOST", self.now, src, dst, msg))
                continue
            self.counter += 1
            self.in_flight.append((self.now + self.rng.randint(1, self.max_delay), self.counter, dst, msg))

    def tick(self):
        """Advance one time step and return the messages delivered now, as (dst, msg)."""
        self.now += 1
        due = sorted(m for m in self.in_flight if m[0] <= self.now)
        self.in_flight = [m for m in self.in_flight if m[0] > self.now]
        return [(dst, msg) for _, _, dst, msg in due]

net = Network(seed=2, loss=0.3, max_delay=3, duplicate=0.2)
for n in range(1, 9):
    net.send("A", "B", f"msg{n}")                 # A sends msg1..msg8 in order
received = []
for _ in range(6):
    received += [msg for _, msg in net.tick()]
# ['msg1', 'msg2', 'msg8', 'msg7', 'msg2', 'msg5', 'msg6']
# lost: ['msg3', 'msg4']

class Node:
    def __init__(self, name, skew):
        self.name, self.skew = name, skew            # skew = how far this clock is from true time
    def clock(self, true_time):
        return true_time + self.skew

a, b = Node("A", 0), Node("B", -5)
events = [("A sends order", a.clock(100)), ("B receives order", b.clock(101))]   # true order: send, then receive
for name, ts in sorted(events, key=lambda e: e[1]):
    print(ts, name)
# 96 B receives order
# 100 A sends order

class LamportClock:
    def __init__(self, name):
        self.name, self.t = name, 0
    def event(self, what):
        self.t += 1
        print(f"  {self.name} t={self.t}: {what}")
        return self.t
    def send(self, what):
        return self.event("send " + what)            # the timestamp travels with the message
    def receive(self, what, ts):
        self.t = max(self.t, ts)
        return self.event("receive " + what)

A, B, C = LamportClock("A"), LamportClock("B"), LamportClock("C")
A.event("local work")
ts1 = A.send("m1 to B")
B.event("unrelated work")
B.receive("m1 from A", ts1)
ts2 = B.send("m2 to C")
C.event("independent event")
C.receive("m2 from B", ts2)
# A t=1: local work
# A t=2: send m1 to B
# B t=1: unrelated work
# B t=3: receive m1 from A
# B t=4: send m2 to C
# C t=1: independent event
# C t=5: receive m2 from B

def vc_merge(a: dict, b: dict) -> dict:
    return {k: max(a.get(k, 0), b.get(k, 0)) for k in set(a) | set(b)}

def vc_compare(a: dict, b: dict) -> str:
    keys = set(a) | set(b)
    a_le = all(a.get(k, 0) <= b.get(k, 0) for k in keys)
    b_le = all(b.get(k, 0) <= a.get(k, 0) for k in keys)
    if a_le and b_le:
        return "equal"
    if a_le:
        return "before"            # a happened before b
    if b_le:
        return "after"
    return "concurrent"            # neither knew about the other

class Replica:
    def __init__(self, name):
        self.name, self.vc, self.value = name, {}, None
    def write(self, value):
        self.vc[self.name] = self.vc.get(self.name, 0) + 1
        self.value = value
    def sync_from(self, other):                      # receive other's state
        relation = vc_compare(other.vc, self.vc)
        if relation == "after":                      # other is strictly newer: adopt it
            self.value, self.vc = other.value, dict(other.vc)
            return "took newer value"
        if relation == "concurrent":
            self.vc = vc_merge(self.vc, other.vc)
            return f"CONFLICT between {self.value!r} and {other.value!r}"
        return "already up to date"

r1, r2 = Replica("r1"), Replica("r2")
r1.write("cart=[book]")
# took newer value {'r1': 1}
r1.write("cart=[book, pen]")                          # r1 and r2 now update independently...
r2.write("cart=[book, mug]")
# {'r1': 2} {'r1': 1, 'r2': 1} concurrent
# CONFLICT between 'cart=[book, mug]' and 'cart=[book, pen]'
```

</details>

1. Run the network with `loss=0` and `duplicate=0`: can messages still arrive out of order? Why?
2. Add a `retransmit` experiment: keep sending `msg1` every tick until the receiver has seen it. How many copies does the receiver get on average, and what must the receiver do about duplicates?
3. Give Lamport timestamps for: A does event, A sends to B, B receives, B does event. 
4. Using `vc_compare`, classify `{'a':2,'b':1}` versus `{'a':2,'b':3}` and `{'a':1,'b':2}` versus `{'a':2,'b':1}`.
5. Write a `merge_carts` that resolves the conflict in section 6 by taking the union of items.
6. Why is `time.monotonic()` the right clock for a timeout, and `time.time()` the wrong one?

<details>
<summary>Solutions</summary>

1. ```python no-run
   net2 = Network(seed=1, loss=0, max_delay=3, duplicate=0)
   for n in range(1, 6):
       net2.send("A", "B", n)
   got = []
   for _ in range(5):
       got += [m for _, m in net2.tick()]
   print(sorted(got) == [1, 2, 3, 4, 5], got == sorted(got))
   # True False   (all arrive, but not necessarily in order)
   ```
   Yes: each message gets its own random delay, so a later one can overtake an earlier one.
2. The receiver gets about as many copies as the network lets through; it must **deduplicate** (remember ids it has processed) so processing is idempotent.
3. A event t=1; A send t=2; B receive t=3 (max(0,2)+1); B event t=4.
4. `vc_compare({'a':2,'b':1}, {'a':2,'b':3})` is `before`; `vc_compare({'a':1,'b':2}, {'a':2,'b':1})` is `concurrent`.
5. ```python no-run
   import re
   def merge_carts(x: str, y: str) -> str:
       items = lambda s: set(re.findall(r"\[(.*)\]", s)[0].replace(" ", "").split(","))
       return "cart=[" + ", ".join(sorted(items(x) | items(y))) + "]"
   print(merge_carts("cart=[book, mug]", "cart=[book, pen]"))
   # cart=[book, mug, pen]
   ```
6. `time.monotonic()` only moves forward at a steady rate and is unaffected by NTP adjustments or manual changes; `time.time()` can jump backwards or forwards, making elapsed time negative or huge.

</details>

### Consistency Models, CAP and Hybrid Clocks

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import random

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
# (105, 0) (105, 1) (105, 2) (110, 0)
# causal order kept: True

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

# (causality violations, furthest l ran ahead of a node's clock, largest counter): (0, 10, 7)
```

</details>

1. Is `[("a","w",1,0,1), ("b","w",2,2,3), ("c","r",1,4,5)]` linearisable? Sequential?
2. Which session guarantee is broken when a user sees their new profile photo, then the old one?
3. With `round_trips` above, what does waiting for 3 of 4 copies cost, and what does it survive that 1 ack does not?
4. With loss `0.5` and 3 messages, compute the disagreement probability by hand, then check it.
5. A node has `HLC` state `(200, 4)`, its clock reads 190 and it receives `(200, 7)`. What is the new stamp?
6. Why does a CP system still need timeouts?

<details>
<summary>Solutions</summary>

1. ```python no-run
   h = [("a", "w", 1, 0, 1), ("b", "w", 2, 2, 3), ("c", "r", 1, 4, 5)]
   print(linearisable(h), sequential(h))
   # OUT
   ```
   Not linearisable (the write of 2 had finished), but sequential: order b's write, then a's write, then the read.
2. Monotonic reads.
3. 20 ms: the leader waits for the two fastest followers. The data then exists in three places, including another region, so it survives the loss of the leader's zone.
4. Disagreement happens only when exactly 2 messages arrive: `0.5 * 0.5 * 0.5 = 0.125`.
   ```python no-run
   print(disagreement_probability(3, 0.5))
   # 0.125
   ```
5. ```python no-run
   n = HLC()
   n.l, n.c = 200, 4
   print(n.receive(190, (200, 7)))
   # OUT
   ```
6. It cannot tell a partition from slowness; a timeout is how it decides to stop waiting and report unavailability.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Failures, Time and Clocks in Distributed Systems](01-failures-time-and-clocks.md) · [Consistency Models, CAP and Hybrid Clocks](02-consistency-models-cap-and-hybrid-clocks.md)
