# Raft in Depth: Old Terms, Snapshots, Membership Changes and Reads

**Prerequisites:** [Consensus](README.md) (the concept page), [Consensus and Raft](01-consensus-and-raft.md) (terms, elections, log replication). **You will learn:** why a Raft leader must not commit an old entry just because a majority holds it, how **snapshots** keep the log short without breaking the consistency check, what makes a **membership change** safe and available, how **pre-vote** stops needless elections, and why an innocent-looking **read** can return stale data and how to make reads **linearisable**.

## 1. In plain words

Lesson 1 built the happy path and survived crashes. A real cluster runs for years, and that raises four awkward questions. When is an entry left behind by an earlier leader really safe? What happens when the log no longer fits on disk? How do you replace a dead machine without stopping the group? And can you just ask the leader for a value?

Think of a committee with a minute book. An old, unsigned note found in the book is not a decision until the current chair gets a new page signed after it. Old pages are eventually replaced by a one-page "where things stand" sheet. New members read in before they get a vote. And before quoting the minutes to a visitor, the chair checks that they are still the chair.

To script exact failures, this lesson uses a smaller model than lesson 1: no random network. You say which servers can be reached, and messages between them arrive at once.

## 2. The model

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
```

## 3. The commit rule for entries from older terms

Lesson 1 committed an entry only if it was from the leader's **own term**, and said older entries are committed along with it. Here is why that restriction exists. This is the scenario usually called "Figure 8", after the figure in the Raft paper.

```python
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

print("count any term     :", figure8(current_term_only=False))
print("own term only      :", figure8(current_term_only=True))
print("own term, finished :", figure8(current_term_only=True, leader_finishes_term4=True))
# count any term     : ('pay alice', True, 'pay bob')
# own term only      : (None, True, 'pay bob')
# own term, finished : ('pay alice', False, 'pay alice')
```

Each result is `(value reported committed, did S5 win, value at index 2 afterwards)`. Read the three lines:

1. **Counting any term** told a client that `pay alice` was committed. S5 then won, because its last entry has term 3, newer than term 2, and overwrote it with `pay bob`. An acknowledged write vanished.
2. **Own term only** did not report it committed. S5 may still overwrite it, and that is allowed: nobody was promised anything.
3. Once the term 4 entry is on a majority, S5 **cannot win**: a majority now has a last term of 4. The old `pay alice` is committed along with it, permanently.

The lesson: a majority holding an entry is not enough; what protects it is a majority holding **something newer than any rival log**, and only a current-term entry guarantees that.

### The no-op entry

The rule has a side effect. A fresh leader with no client traffic has no current-term entry, so old entries sit uncommitted. Raft leaders therefore append an empty **no-op** as soon as they are elected.

```python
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
```

## 4. Snapshots and log compaction

A log cannot grow for ever. Each server periodically saves its **state** as of some applied index and discards the log up to there. In Raft the snapshot also records the index and **term** of the last entry it covers, because the next `AppendEntries` must still be able to check "what is at `prev_index`?". The idea of rebuilding state from snapshot plus tail is shown in [Multi-Paxos variants](../multi-paxos/02-paxos-vs-raft-and-variants.md); here the focus is the Raft index arithmetic.

```python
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
print("leader keeps", len(leader.entries), "entries; snapshot", leader.base_index, leader.base_term, leader.state)
print("slow follower :", bring_up_to_date(leader, slow))
print("new follower  :", bring_up_to_date(leader, fresh))
print("delayed old message accepted:", leader.append_entries(2, 1, history[2:4]), "| length", leader.last_index())
# leader keeps 2 entries; snapshot 4 2 {'x': 3, 'y': 2, 'z': 4}
# slow follower : ['entries 6..6']
# new follower  : ['snapshot@4', 'entries 5..6']
# delayed old message accepted: True | length 6
```

The slightly-behind follower gets only the tail. The empty one gets the snapshot, then the tail. The last line is the edge case people miss: a delayed `AppendEntries` that starts **before** the snapshot must be accepted by skipping the covered part (it is committed, so it cannot disagree), not rejected or indexed with a negative number.

## 5. Membership changes

Switching every server to a new member list at once is unsafe, because a majority of the old list and a majority of the new one may share nobody. [Multi-Paxos variants](../multi-paxos/02-paxos-vs-raft-and-variants.md) checks that by enumeration. Raft offers two fixes: **joint consensus** (for a while, every decision needs a majority of the old **and** of the new list) and **single-server changes** (consecutive majorities then always overlap). The new configuration is a log entry, and in Raft a server uses it as soon as it is **in its log**, without waiting for it to commit.

### Joint commit, computed

```python
def joint_commit(match, *configs):
    """Highest index stored on a majority of every configuration. match: name -> highest index held."""
    best = []
    for members in configs:
        held = sorted((match.get(n, 0) for n in members), reverse=True)
        best.append(held[len(members) // 2])
    return min(best)

old, new = ["A", "B", "C"], ["C", "D", "E"]
match = {"A": 9, "B": 9, "C": 9, "D": 4, "E": 2}
print("old alone:", joint_commit(match, old), "| new alone:", joint_commit(match, new), "| joint:", joint_commit(match, old, new))
# old alone: 9 | new alone: 4 | joint: 4
```

The joint phase can only commit what both sides have.

### Safe is not the same as available

A brand-new server has an empty log. If it counts towards the majority immediately, the group may be unable to commit until it has caught up.

```python
match = {"A": 1000, "B": 1000, "C": 1000, "D": 0}        # D has just been added; then C dies
alive = {n: i for n, i in match.items() if n != "C"}
print("4 voters, C down, commit:", joint_commit(alive, ["A", "B", "C", "D"]))
print("D as learner     , commit:", joint_commit(alive, ["A", "B", "C"]))
# 4 voters, C down, commit: 0
# D as learner     , commit: 1000
```

As a voter, D is needed for the 3-of-4 majority, so nothing newer than what D holds can commit. As a **non-voting learner** it receives entries without counting, and is promoted once it is close behind. How long "close" takes depends on whether it copies faster than new writes arrive:

```python
def rounds_to_catch_up(behind, copy_per_round, writes_per_round, close=10, limit=500):
    for r in range(1, limit + 1):
        behind = max(0, behind + writes_per_round - copy_per_round)
        if behind <= close:
            return r
    return None

print(rounds_to_catch_up(1000, 200, 50), rounds_to_catch_up(1000, 60, 50), rounds_to_catch_up(1000, 40, 50))
# 7 99 None
```

`None` means it never gets there (within 500 rounds): promoting such a server would stall the cluster.

Two more rules. Only **one change** may be in progress at a time. And with single-server changes, a new leader must first commit an entry of its own term before it starts a change: a safety bug in the originally published single-server method was reported by its author, and this is the fix.

## 6. Disruption and pre-vote

A server that is partitioned (or has been removed and does not know) keeps timing out and raising its term. When it reconnects, that higher term forces the healthy leader to step down, as you saw in lesson 1. **Pre-vote** adds a dry run: before raising its term, a server asks "would you vote for me?". Peers say yes only if the asker's log is up to date **and** they have not heard from a leader recently.

```python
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

print("without pre-vote:", rejoin(False))
print("with pre-vote   :", rejoin(True))
print("healthy peer says:", grants_pre_vote((4, 8), (4, 8), 2), "| leader silent:", grants_pre_vote((4, 8), (4, 8), 25))
# without pre-vote: (9, True)
# with pre-vote   : (4, False)
# healthy peer says: False | leader silent: True
```

Pre-vote is an optimisation for liveness. Safety never depended on it. A related guard, **check quorum**, makes a leader step down by itself if it has not heard from a majority for an election timeout.

## 7. Linearisable reads

**Linearisable** means every read sees all writes that completed before it started, as if there were one copy (see [consistency models](../foundations/02-consistency-models-cap-and-hybrid-clocks.md)). "Read from the leader" is **not** enough, because a server can believe it is leader when it no longer is.

```python
c = make()
for s in c.values():
    s.value = 1
elect(c, "S1", 2, ["S1", "S2", "S3"])
# S1 and S2 are now cut off from the rest
elect(c, "S3", 3, ["S3", "S4", "S5"])
for n in ["S3", "S4", "S5"]:
    c[n].value = 2                                       # a client writes 2 through the new leader

print("naive read at S1:", c["S1"].value, "| at S3:", c["S3"].value)

def read_index(c, leader, reachable):
    """Serve a read only after a majority confirms, now, that nobody has moved to a newer term."""
    lead = c[leader]
    acks = sum(c[n].term <= lead.term for n in reachable)
    newer = any(c[n].term > lead.term for n in reachable)
    if newer or acks <= len(c) // 2:
        return None                                      # redirect the client, do not answer
    return lead.value

print("ReadIndex at S1:", read_index(c, "S1", ["S1", "S2"]), "| at S3:", read_index(c, "S3", ["S3", "S4", "S5"]))
# naive read at S1: 1 | at S3: 2
# ReadIndex at S1: None | at S3: 2
```

The naive read returned `1` after `2` had been written. The full **ReadIndex** procedure in a real leader is:

1. Make sure an entry of the current term has committed (the no-op), otherwise the leader may not know the latest commit index.
2. Note the current commit index.
3. Exchange one round of heartbeats and get a majority of answers.
4. Wait until the state machine has applied at least that index, then answer.

No disk write is needed, only a round trip, and many waiting reads can share one.

### Lease reads

A leader can skip the round trip if it knows no new leader **can** exist yet. After a majority answers a heartbeat sent at time `t`, those followers refuse to vote for an election timeout, so the leader may serve reads locally for a bit less than that. This trusts clocks to run at **similar rates**:

```python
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

A margin absorbs small drift; a badly slow clock or a frozen process breaks the assumption. Lease reads also require followers to really refuse early votes (pre-vote with check quorum, or an equivalent rule). See [leases and the paused leader](../leader-election-and-leases/01-leases-and-the-paused-leader.md).

| Read method | Cost | Linearisable? | Depends on |
|-------------|------|---------------|------------|
| Put the read in the log | disk write and round trip | yes | only Raft itself |
| ReadIndex | one heartbeat round | yes | only Raft itself |
| Lease read | local | yes, if the clock assumption holds | bounded clock drift |
| Read any server | local | no, may be stale | nothing |

A follower can also serve a linearisable read: it asks the leader for a ReadIndex, waits until it has applied that far, then answers.

## 8. What changes in real systems

Libraries differ in defaults: whether pre-vote is on, how reads are served, whether learners exist, and how snapshots are streamed (large ones are sent in chunks and must be installed atomically). Snapshots must be durable before the log is truncated. Check the documentation of the system you run rather than assuming the strongest read mode is the default.

## 9. Common mistakes

- Committing an old-term entry by counting replicas.
- Serving reads from "the leader" without confirming leadership.
- Truncating the log past the applied index, or forgetting to store the snapshot's last term.
- Adding an empty server directly as a voter.
- Starting a second membership change before the first has committed.
- Removing two of three servers one after another while one of the survivors is already down.
- Treating pre-vote as a safety feature.

## 10. Two real-world examples

**Example 1: The stale configuration value** (illustrative). A service switched a feature off, confirmed by the store, and one instance kept reading "on" for some seconds. It was reading from a member that had been cut off and still answered locally. Switching that client to linearisable reads fixed it, at the cost of a round trip.

**Example 2: The repair that caused an outage** (illustrative). After one of three servers died, an operator added an empty replacement as a voter before removing the dead one. That made a group of four needing three votes, with only two caught-up servers, and writes stalled until the snapshot transfer finished. Removing the dead member first, or adding a learner, would have avoided it.

## 11. Practice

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
3. ```python
   print(joint_commit({"A": 7, "B": 3, "C": 7, "D": 7, "E": 3}, ["A", "B", "C"], ["A", "B", "C", "D", "E"]))
   # OUT
   ```
4. ```python
   print(rounds_to_catch_up(500, 100, 80))
   # OUT
   ```
   The gap shrinks by 20 per round, from 500 down to 10.
5. ```python
   c = make()
   c["S1"].value = 1
   print(read_index(c, "S1", ["S1", "S2"]))
   # OUT
   ```
   Two of five is not a majority, so the leader cannot rule out a newer leader on the other side.
6. The real lease is `800 / rate`, which must not exceed 1000, so `rate >= 0.8`.

</details>

## 12. Check yourself

1. Why is "stored on a majority" not enough to commit an entry from an earlier term?
2. What does a new leader's no-op achieve?
3. What must a snapshot record besides the state?
4. When does a leader send a snapshot instead of entries?
5. Why add a new server as a learner first?
6. What problem does pre-vote solve?
7. Why can reading from the leader return stale data?
8. What extra assumption do lease reads make?

<details>
<summary>Answers</summary>

1. A server with a newer last term but without the entry can still win an election and overwrite it.
2. It gives the leader a current-term entry to commit, which commits everything before it and tells the leader the true commit index.
3. The index and term of the last entry it covers, and the membership configuration at that point.
4. When the follower needs entries that the leader has already discarded.
5. So it can catch up without counting towards majorities and stalling commits.
6. A cut-off or removed server raising its term and forcing a healthy leader to step down.
7. A partitioned old leader may not know that a newer leader has committed writes.
8. That clocks (in fact their rates) differ by less than the safety margin.

</details>

[Back to Distributed Systems](../README.md)
