# Consensus: Exercises

These problems go with the [Consensus lesson](README.md). Try each one before opening its solution.

## Problems

### Consensus and Raft

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import random

HEARTBEAT = 3

class Node:
    def __init__(self, nid, cluster):
        self.id, self.cluster = nid, cluster
        self.alive = True
        self.state = "follower"
        self.term = 0
        self.voted_for = None
        self.log = []                  # entries are (term, command); log index 1 is log[0]
        self.commit = 0
        self.votes = set()
        self.next_index, self.match_index = {}, {}
        self.reset_timer()

    def reset_timer(self):
        self.elapsed = 0
        self.timeout = self.cluster.rng.randint(10, 20)      # randomized so nodes rarely time out together

    def last_log(self):
        return (self.log[-1][0] if self.log else 0, len(self.log))     # (last term, last index)

    def step_down(self, term):
        self.term, self.state, self.voted_for = term, "follower", None

    def tick(self):
        if not self.alive:
            return
        self.elapsed += 1
        if self.state == "leader":
            if self.elapsed >= HEARTBEAT:
                self.elapsed = 0
                self.broadcast_append()
        elif self.elapsed >= self.timeout:                   # no heartbeat heard: start an election
            self.state, self.voted_for = "candidate", self.id
            self.term += 1
            self.votes = {self.id}
            self.reset_timer()
            last_term, last_index = self.last_log()
            for peer in self.cluster.peers(self.id):
                self.cluster.send(self.id, peer, {"type": "RequestVote", "term": self.term,
                                                  "last_term": last_term, "last_index": last_index})

    def broadcast_append(self):
        for peer in self.cluster.peers(self.id):
            prev_index = self.next_index[peer] - 1
            prev_term = self.log[prev_index - 1][0] if prev_index > 0 else 0
            self.cluster.send(self.id, peer, {"type": "AppendEntries", "term": self.term,
                                              "prev_index": prev_index, "prev_term": prev_term,
                                              "entries": self.log[prev_index:], "leader_commit": self.commit})

    def handle(self, src, m):
        if not self.alive:
            return
        if m["term"] > self.term:
            self.step_down(m["term"])                        # a higher term always wins
        kind = m["type"]
        if kind == "RequestVote":
            my_last_term, my_last_index = self.last_log()
            up_to_date = (m["last_term"], m["last_index"]) >= (my_last_term, my_last_index)
            grant = m["term"] == self.term and self.voted_for in (None, src) and up_to_date
            if grant:
                self.voted_for = src
                self.reset_timer()
            self.cluster.send(self.id, src, {"type": "VoteReply", "term": self.term, "granted": grant})
        elif kind == "VoteReply":
            if self.state == "candidate" and m["term"] == self.term and m["granted"]:
                self.votes.add(src)
                if len(self.votes) > self.cluster.n // 2:    # a majority
                    self.become_leader()
        elif kind == "AppendEntries":
            if m["term"] < self.term:                        # message from a stale leader
                self.cluster.send(self.id, src, {"type": "AppendReply", "term": self.term, "success": False, "match": 0})
                return
            self.state = "follower"
            self.reset_timer()
            pi = m["prev_index"]
            if pi > 0 and (len(self.log) < pi or self.log[pi - 1][0] != m["prev_term"]):
                self.cluster.send(self.id, src, {"type": "AppendReply", "term": self.term, "success": False, "match": 0})
                return                                        # log does not match here: leader must back up
            for offset, entry in enumerate(m["entries"]):
                idx = pi + 1 + offset
                if len(self.log) >= idx and self.log[idx - 1][0] != entry[0]:
                    del self.log[idx - 1:]                    # conflicting entries from an old leader are discarded
                if len(self.log) < idx:
                    self.log.append(entry)
            if m["leader_commit"] > self.commit:
                self.commit = max(self.commit, min(m["leader_commit"], pi + len(m["entries"])))
            self.cluster.send(self.id, src, {"type": "AppendReply", "term": self.term, "success": True,
                                             "match": pi + len(m["entries"])})
        elif kind == "AppendReply":
            if self.state != "leader" or m["term"] != self.term:
                return
            if m["success"]:
                self.match_index[src] = m["match"]
                self.next_index[src] = m["match"] + 1
                for n in range(len(self.log), self.commit, -1):          # highest index stored on a majority
                    replicated = 1 + sum(1 for p in self.cluster.peers(self.id) if self.match_index[p] >= n)
                    if replicated > self.cluster.n // 2 and self.log[n - 1][0] == self.term:
                        self.commit = n                                   # only current-term entries are counted directly
                        break
            else:
                self.next_index[src] = max(1, self.next_index[src] - 1)  # back up and retry

    def become_leader(self):
        self.state = "leader"
        self.elapsed = 0
        for p in self.cluster.peers(self.id):
            self.next_index[p], self.match_index[p] = len(self.log) + 1, 0
        self.broadcast_append()                                           # announce leadership immediately

class Cluster:
    def __init__(self, n=5, seed=0):
        self.n, self.rng, self.now = n, random.Random(seed), 0
        self.nodes = [Node(i, self) for i in range(n)]
        self.in_flight = []                                   # (deliver_at, order, src, dst, message)
        self.counter = 0
        self.groups = None                                    # None = fully connected; else a list of sets (a partition)
        self.leaders_by_term = {}                             # safety bookkeeping: term -> set of leaders seen

    def peers(self, nid):
        return [i for i in range(self.n) if i != nid]

    def connected(self, a, b):
        return self.groups is None or any(a in g and b in g for g in self.groups)

    def send(self, src, dst, msg):
        if self.connected(src, dst):
            self.counter += 1
            self.in_flight.append((self.now + self.rng.randint(1, 2), self.counter, src, dst, msg))

    def tick(self, times=1):
        for _ in range(times):
            self.now += 1
            due = sorted(m for m in self.in_flight if m[0] <= self.now)
            self.in_flight = [m for m in self.in_flight if m[0] > self.now]
            for _, _, src, dst, msg in due:
                self.nodes[dst].handle(src, msg)
            for node in self.nodes:
                node.tick()
                if node.alive and node.state == "leader":
                    self.leaders_by_term.setdefault(node.term, set()).add(node.id)

    def leader(self):
        leaders = [n for n in self.nodes if n.alive and n.state == "leader"]
        return max(leaders, key=lambda n: n.term) if leaders else None

    def submit(self, command):
        leader = self.leader()
        if leader is None:
            return False
        leader.log.append((leader.term, command))
        return True

c = Cluster(5, seed=3)
c.tick(60)
L = c.leader()
# leader: 3 term 1 | states: ['f', 'f', 'f', 'l', 'f']

for cmd in ["set x=1", "set y=2", "set x=3"]:
    c.submit(cmd)
c.tick(20)
# commit index per node: [3, 3, 3, 3, 3] | all logs identical: True

old = L
old.alive = False                                   # crash the leader
c.tick(60)
L2 = c.leader()
# new leader: 1 term 2 | contains every committed entry: True

c.submit("set z=9")
c.tick(20)
# commit among live nodes: [4, 4, 4, 4]

old.alive = True                                    # the old leader comes back
c.tick(30)
# old leader is now: follower term 2 | log length 4 | commit 4
# all logs identical: True
# leaders seen per term: {1: {3}, 2: {1}}

c = Cluster(5, seed=3)
c.tick(60)
leader = c.leader()
c.submit("a")
c.tick(15)

others = [i for i in range(5) if i != leader.id]
minority = {others[0], others[1]}                    # two nodes cut off from the other three
majority = set(range(5)) - minority
c.groups = [majority, minority]
c.tick(80)

# leader on majority side: True
# a minority node ever became leader: False

c.submit("b")                                        # goes to the majority-side leader
c.tick(20)
# commit index per node: [1, 1, 2, 2, 2]

c.groups = None                                      # heal the partition
c.tick(60)
# after healing: [2, 2, 2, 2, 2] | logs identical: True

def random_run(seed: int) -> bool:
    c = Cluster(5, seed=seed)
    rng = random.Random(seed * 7 + 1)
    committed = {}                                    # index -> entry, remembered forever
    for step in range(400):
        c.tick()
        if step % 25 == 0:                            # every 25 ticks, inject a random event
            r = rng.random()
            if r < 0.3:
                n = rng.choice(c.nodes)
                n.alive = not n.alive                 # crash or recover
                if n.alive:
                    n.elapsed = 0
            elif r < 0.5:
                ids = list(range(5)); rng.shuffle(ids)
                c.groups = [set(ids[:2]), set(ids[2:])]       # random partition
            elif r < 0.7:
                c.groups = None                               # heal
            else:
                c.submit(f"cmd{step}")
        for n in c.nodes:
            for i in range(1, n.commit + 1):
                entry = n.log[i - 1]
                if committed.setdefault(i, entry) != entry:
                    return False                      # two different committed entries at one index!
    return all(len(ids) <= 1 for ids in c.leaders_by_term.values())

violations = sum(not random_run(seed) for seed in range(200))
# runs with a safety violation: 0 of 200
```

</details>

1. How many failures can 7 nodes tolerate? What is the minimum number of votes to elect a leader?
2. In experiment 1, print each node's `term`. Why are they all equal after recovery?
3. Why must a node vote at most once per term? What could go wrong otherwise?
4. Explain why a candidate whose log is behind cannot win, using the up-to-date check.
5. Break the algorithm: set `up_to_date = True` in `RequestVote` handling and rerun `random_run` over seeds. (Do it on a copy: restore the line afterwards.) What does the harness report?
6. What is a fencing token, and what failure does it prevent?

<details>
<summary>Solutions</summary>

1. `7 = 2f + 1` gives `f = 3`; a majority is 4 votes.
2. Run `print([n.term for n in c.nodes])` right after experiment 1: it prints `[2, 2, 2, 2, 2]`. Every message carries the sender's term and a node adopts any higher term it sees, so after the old leader hears from the new one, all terms converge.
3. If a node could vote for two candidates in one term, both could collect a majority, giving two leaders in the same term; they could commit conflicting entries.
4. Votes are granted only if the candidate's `(last_term, last_index)` is at least the voter's. A committed entry is on a majority of nodes, and any winning candidate needs votes from a majority, so at least one voter holds that entry; that voter rejects a candidate that lacks it.
5. Change the line to `up_to_date = True` and run `random_run` over seeds 0 to 299: **53 of the 300 runs report a violation** (with the correct rule: 0). A node with a stale log can now win an election and overwrite entries that were already committed. The harness catches the broken rule, which is why such randomized testing is worth writing.
6. A number that increases with each leadership or lock grant; a storage service rejects any write carrying a token lower than one it has already seen. It prevents a deposed leader (paused, then waking up believing it is still leader) from overwriting newer data.

</details>

### Raft in Depth

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python

class Server:
    def __init__(self, name):
        self.name, self.term, self.voted_for = name, 0, None
        self.log = []                                   # (term, command); log index 1 is log[0]
        self.commit = 0

    def last(self):
        return (self.log[-1][0] if self.log else 0, len(self.log))

def make(names="S1 S2 S3 S4 S5"):
    cluster = {n: Server(n) for n in names.split()}
    for s in cluster.values():
        s.log, s.term = [(1, "a")], 1                    # everyone starts with one shared entry
    return cluster

def elect(c, cand, term, voters):
    """cand asks `voters` (itself included) for a vote in `term`; True if a majority of the cluster grants."""
    granted = 0
    for name in voters:
        v = c[name]
        if term > v.term:
            v.term, v.voted_for = term, None
        if v.term == term and v.voted_for in (None, cand) and c[cand].last() >= v.last():
            v.voted_for = cand
            granted += 1
    return granted > len(c) // 2

def replicate(c, leader, followers, upto=None):
    """Make each follower's log match the leader's first `upto` entries (backtracking already done)."""
    entries = c[leader].log[:upto]
    for name in followers:
        f = c[name]
        f.term = c[leader].term
        for i, entry in enumerate(entries):
            if i < len(f.log) and f.log[i][0] != entry[0]:
                del f.log[i:]                            # conflicting suffix is discarded
            if i >= len(f.log):
                f.log.append(entry)

def advance_commit(c, leader, current_term_only):
    lead = c[leader]
    for n in range(len(lead.log), lead.commit, -1):
        count = sum(len(s.log) >= n and s.log[:n] == lead.log[:n] for s in c.values())
        if count > len(c) // 2 and (lead.log[n - 1][0] == lead.term or not current_term_only):
            lead.commit = n
            break
    return lead.commit

def figure8(current_term_only, leader_finishes_term4=False):
    c = make()
    assert elect(c, "S1", 2, ["S1", "S2", "S3"])
    c["S1"].log.append((2, "pay alice"))
    replicate(c, "S1", ["S2"])                           # (a) reaches only S2, then S1 crashes

    assert elect(c, "S5", 3, ["S3", "S4", "S5"])         # (b) S5 wins term 3
    c["S5"].log.append((3, "pay bob"))                   # stays on S5 only, then S5 crashes

    assert elect(c, "S1", 4, ["S1", "S2", "S3"])         # (c) S1 returns as leader of term 4
    replicate(c, "S1", ["S2", "S3"])                     # the term 2 entry is now on a majority
    c["S1"].log.append((4, "noop"))
    if leader_finishes_term4:
        replicate(c, "S1", ["S2", "S3"])
    committed = advance_commit(c, "S1", current_term_only)
    promised = c["S1"].log[1][1] if committed >= 2 else None

    s5_wins = elect(c, "S5", 5, ["S2", "S3", "S4", "S5"])   # (d) S1 crashes, S5 stands again
    if s5_wins:
        replicate(c, "S5", ["S1", "S2", "S3", "S4"])
    return promised, s5_wins, c["S2"].log[1][1]

# count any term     : ('pay alice', True, 'pay bob')
# own term only      : (None, True, 'pay bob')
# own term, finished : ('pay alice', False, 'pay alice')

for use_noop in (False, True):
    c = make()
    elect(c, "S1", 2, ["S1", "S2", "S3"])
    c["S1"].log.append((2, "x=1"))
    replicate(c, "S1", ["S2", "S3"])                     # S1 crashes before committing
    elect(c, "S2", 3, ["S2", "S3", "S4"])
    if use_noop:
        c["S2"].log.append((3, "noop"))
    replicate(c, "S2", ["S3", "S4", "S5"])
    print("no-op" if use_noop else "none ", "-> commit index", advance_commit(c, "S2", True), "of", len(c["S2"].log))
# none  -> commit index 0 of 2
# no-op -> commit index 3 of 3

class CompactLog:
    def __init__(self):
        self.base_index, self.base_term, self.state = 0, 0, {}
        self.entries = []                                # (term, key, value) after base_index

    def last_index(self):
        return self.base_index + len(self.entries)

    def term_at(self, index):
        if index == self.base_index:
            return self.base_term
        return self.entries[index - self.base_index - 1][0]

    def compact(self, upto):                             # upto must already be committed and applied
        for term, key, value in self.entries[:upto - self.base_index]:
            self.state[key] = value
        self.base_term = self.term_at(upto)
        del self.entries[:upto - self.base_index]
        self.base_index = upto

    def append_entries(self, prev_index, prev_term, entries):
        if prev_index > self.last_index():
            return False
        if prev_index < self.base_index:                 # part of this message is already in our snapshot
            entries = entries[self.base_index - prev_index:]
            prev_index, prev_term = self.base_index, self.base_term
        if self.term_at(prev_index) != prev_term:
            return False
        for offset, entry in enumerate(entries):
            pos = prev_index + offset - self.base_index
            if pos < len(self.entries) and self.entries[pos][0] != entry[0]:
                del self.entries[pos:]
            if pos >= len(self.entries):
                self.entries.append(entry)
        return True

    def install_snapshot(self, index, term, state):
        if index <= self.base_index:
            return                                       # an old, delayed snapshot: ignore it
        if index <= self.last_index() and self.term_at(index) == term:
            del self.entries[:index - self.base_index]   # keep the matching tail
        else:
            self.entries = []
        self.base_index, self.base_term, self.state = index, term, dict(state)

def bring_up_to_date(leader, follower):
    sent = []
    next_index = leader.last_index() + 1
    while True:
        prev = next_index - 1
        if prev < leader.base_index:                     # the entries needed are gone: send the snapshot
            follower.install_snapshot(leader.base_index, leader.base_term, leader.state)
            sent.append(f"snapshot@{leader.base_index}")
            next_index = leader.base_index + 1
            continue
        tail = leader.entries[prev - leader.base_index:]
        if follower.append_entries(prev, leader.term_at(prev), tail):
            sent.append(f"entries {prev + 1}..{prev + len(tail)}")
            return sent
        next_index -= 1

leader, slow, fresh = CompactLog(), CompactLog(), CompactLog()
history = [(1, "x", 1), (1, "y", 2), (1, "x", 3), (2, "z", 4), (2, "y", 5), (2, "x", 6)]
leader.append_entries(0, 0, history)
slow.append_entries(0, 0, history[:5])
leader.compact(4)
# leader keeps 2 entries; snapshot 4 2 {'x': 3, 'y': 2, 'z': 4}
# slow follower : ['entries 6..6']
# new follower  : ['snapshot@4', 'entries 5..6']
# delayed old message accepted: True | length 6

def joint_commit(match, *configs):
    """Highest index stored on a majority of every configuration. match: name -> highest index held."""
    best = []
    for members in configs:
        held = sorted((match.get(n, 0) for n in members), reverse=True)
        best.append(held[len(members) // 2])
    return min(best)

old, new = ["A", "B", "C"], ["C", "D", "E"]
match = {"A": 9, "B": 9, "C": 9, "D": 4, "E": 2}
# old alone: 9 | new alone: 4 | joint: 4

match = {"A": 1000, "B": 1000, "C": 1000, "D": 0}        # D has just been added; then C dies
alive = {n: i for n, i in match.items() if n != "C"}
# 4 voters, C down, commit: 0
# D as learner     , commit: 1000

def rounds_to_catch_up(behind, copy_per_round, writes_per_round, close=10, limit=500):
    for r in range(1, limit + 1):
        behind = max(0, behind + writes_per_round - copy_per_round)
        if behind <= close:
            return r
    return None

# 7 99 None

def rejoin(pre_vote, timeouts=5):
    term_leader, term_outcast = 4, 4
    for _ in range(timeouts):                            # cut off: every timeout tries an election
        reachable_yes = 1                                # only its own answer
        if not pre_vote or reachable_yes >= 3:
            term_outcast += 1
    forced_step_down = term_outcast > term_leader        # first message after healing
    return term_outcast, forced_step_down

def grants_pre_vote(cand_last, my_last, ticks_since_leader, election_timeout=10):
    return cand_last >= my_last and ticks_since_leader >= election_timeout

# without pre-vote: (9, True)
# with pre-vote   : (4, False)
# healthy peer says: False | leader silent: True

c = make()
for s in c.values():
    s.value = 1
elect(c, "S1", 2, ["S1", "S2", "S3"])
# S1 and S2 are now cut off from the rest
elect(c, "S3", 3, ["S3", "S4", "S5"])
for n in ["S3", "S4", "S5"]:
    c[n].value = 2                                       # a client writes 2 through the new leader

def read_index(c, leader, reachable):
    """Serve a read only after a majority confirms, now, that nobody has moved to a newer term."""
    lead = c[leader]
    acks = sum(c[n].term <= lead.term for n in reachable)
    newer = any(c[n].term > lead.term for n in reachable)
    if newer or acks <= len(c) // 2:
        return None                                      # redirect the client, do not answer
    return lead.value

# naive read at S1: 1 | at S3: 2
# ReadIndex at S1: None | at S3: 2

def lease_overlap(timeout_ms, lease_ms, leader_clock_rate):
    """How long (real ms) an old leader still trusts its lease after followers may elect another."""
    real_lease = lease_ms / leader_clock_rate            # a slow clock stretches the lease
    return round(max(0.0, real_lease - timeout_ms), 1)

for lease, rate in [(1000, 1.0), (900, 1.0), (900, 0.95), (900, 0.8)]:
    print(f"lease {lease} ms, leader clock rate {rate}: unsafe for {lease_overlap(1000, lease, rate)} ms")
# lease 1000 ms, leader clock rate 1.0: unsafe for 0.0 ms
# lease 900 ms, leader clock rate 1.0: unsafe for 0.0 ms
# lease 900 ms, leader clock rate 0.95: unsafe for 0.0 ms
# lease 900 ms, leader clock rate 0.8: unsafe for 125.0 ms
```

</details>

1. In `figure8`, why can S5 win in step (d) when the leader did not finish term 4? Compare the two logs' last terms.
2. A leader has `base_index = 50`. A follower needs entries from index 30. What does the leader send? And from index 51?
3. Compute the joint commit index for `match = {"A": 7, "B": 3, "C": 7, "D": 7, "E": 3}`, old `A B C`, new `A B C D E`.
4. A learner is 500 entries behind, copies 100 per round, and 80 new writes arrive per round. How many rounds until it is within 10?
5. A 5-node leader reaches only one other server. What does `read_index` return, and why is that right?
6. With election timeout 1000 ms and lease 800 ms, what is the slowest leader clock rate that is still safe?

<details>
<summary>Solutions</summary>

1. S5's last entry has term 3 and the others' last entry has term 2, so S5's log is "more up to date" and it collects their votes.
2. From 30: the snapshot (those entries are gone), then the entries after 50. From 51: `AppendEntries` with `prev_index = 50` and the stored term of the snapshot.
3. ```python no-run
   print(joint_commit({"A": 7, "B": 3, "C": 7, "D": 7, "E": 3}, ["A", "B", "C"], ["A", "B", "C", "D", "E"]))
   # OUT
   ```
4. ```python no-run
   print(rounds_to_catch_up(500, 100, 80))
   # OUT
   ```
   The gap shrinks by 20 per round, from 500 down to 10.
5. ```python no-run
   c = make()
   c["S1"].value = 1
   print(read_index(c, "S1", ["S1", "S2"]))
   # OUT
   ```
   Two of five is not a majority, so the leader cannot rule out a newer leader on the other side.
6. The real lease is `800 / rate`, which must not exceed 1000, so `rate >= 0.8`.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Consensus and Raft](01-consensus-and-raft.md) · [Raft in Depth](02-raft-commit-snapshots-membership-reads.md)
