# Atomic Commit and Isolation Across Services

**Prerequisites:** [Idempotency, retries, sagas and the outbox](01-idempotency-retries-and-sagas.md), [transactions and ACID](../../05-databases/transactions-acid/README.md), [failures, time and clocks](../foundations/01-failures-time-and-clocks.md). **You will learn:** how **two-phase commit** (2PC) survives crashes by writing to a log, exactly when participants get stuck; what **three-phase commit** adds and why a network partition breaks it; how replicating the coordinator helps; and the **isolation** problems a saga leaves behind, with three countermeasures.

Lesson 01 showed 2PC as one function. Here we give every node a memory that survives a crash, then crash nodes at each step.

## 1. In plain words

A wedding: the celebrant asks each person "do you?" and only after **both** say yes declares them married. Saying "I do" is a promise you cannot take back on your own. If the celebrant faints before declaring anything, neither knows whether it happened, and neither may simply walk away.

**Atomic commit** is this problem: several nodes must all commit or all abort, even though any of them may crash at any moment. It is different from [consensus](../consensus/01-consensus-and-raft.md): consensus lets a majority decide a value, while atomic commit needs **every** participant's yes, because each one may have a local reason to refuse (a broken constraint, no stock).

## 2. Two-phase commit with a durable log

The rule that makes 2PC work: **write it to disk before you say it**.

1. **Prepare:** each participant checks it can commit, writes `yes` to its log, then replies yes. From now on it is **in doubt**.
2. **Decide:** the coordinator writes `commit` or `abort` to **its** log. That write is the moment the transaction is decided.
3. **Tell:** participants apply the decision and write it to their logs.

In the simulation a `log` list stands for disk: it survives a crash, everything else is lost.

```python
class Participant:
    def __init__(self, name, will_vote=True):
        self.name, self.will_vote, self.log, self.up = name, will_vote, [], True

    @property
    def state(self):
        return self.log[-1] if self.log else "working"

    def prepare(self):
        if not self.up:
            return False                                  # no reply counts as no
        self.log.append("yes" if self.will_vote else "abort")
        return self.will_vote

    def decide(self, decision):
        if self.up and self.state != decision:
            self.log.append(decision)

def two_pc(parts, coord_log, crash=None):
    votes = [p.prepare() for p in parts]
    if crash == "before decision":
        return "coordinator crashed"
    coord_log.append("commit" if all(votes) else "abort") # the commit point
    if crash == "after decision":
        return "coordinator crashed"
    for i, p in enumerate(parts):
        p.decide(coord_log[-1])
        if crash == "after telling one" and i == 0:
            return "coordinator crashed"
    return coord_log[-1]

def states(parts):
    return {p.name: p.state for p in parts}

def fresh():
    return [Participant("orders"), Participant("payments"), Participant("stock")]

ps = fresh()
print(two_pc(ps, []), states(ps))
# commit {'orders': 'commit', 'payments': 'commit', 'stock': 'commit'}
ps = [Participant("orders"), Participant("payments", will_vote=False)]
print(two_pc(ps, []), states(ps))
# abort {'orders': 'abort', 'payments': 'abort'}
```

## 3. Crashing the coordinator

```python
for point in ["before decision", "after decision", "after telling one"]:
    ps, clog = fresh(), []
    two_pc(ps, clog, crash=point)
    print(f"{point:<18} log={clog} {list(states(ps).values())}")
# before decision    log=[] ['yes', 'yes', 'yes']
# after decision     log=['commit'] ['yes', 'yes', 'yes']
# after telling one  log=['commit'] ['commit', 'yes', 'yes']
```

### Recovery

When the coordinator restarts it reads its log. A decision in the log is re-sent. **No decision means abort**, which is safe because no participant can have been told to commit (this rule is called **presumed abort**).

```python
def recover(parts, coord_log):
    if not coord_log:
        coord_log.append("abort")
    for p in parts:
        p.decide(coord_log[-1])
    return states(parts)

for point in ["before decision", "after decision"]:
    ps, clog = fresh(), []
    two_pc(ps, clog, crash=point)
    print(point, "->", sorted(set(recover(ps, clog).values())))
# before decision -> ['abort']
# after decision -> ['commit']
```

Re-sending is harmless because `decide` is idempotent.

### Can participants sort it out themselves?

While the coordinator is down, participants can ask each other (the **cooperative termination protocol**):

- If anyone has already seen `commit` or `abort`, everyone follows.
- If anyone has **not voted**, nobody can have committed, so all may abort.
- If everyone reachable says `yes` and nobody knows more, they are **blocked**.

```python
def ask_each_other(parts):
    seen = [p.state for p in parts if p.up]
    for decision in ("commit", "abort"):
        if decision in seen:
            return decision
    if "working" in seen:
        return "abort"
    return "blocked"

for point in ["before decision", "after decision", "after telling one"]:
    ps = fresh()
    two_pc(ps, [], crash=point)
    print(f"{point:<18} {ask_each_other(ps)}")
# before decision    blocked
# after decision     blocked
# after telling one  commit

ps, clog = fresh(), []
two_pc(ps, clog, crash="after telling one")
ps[0].up = False                                          # the only one who was told has crashed too
print(ask_each_other(ps))
# blocked
```

Blocked participants keep their locks. Every other transaction that needs those rows waits. This is the price of 2PC, and it is why long-running work and external services do not belong inside it.

## 4. Three-phase commit

**Three-phase commit (3PC)** inserts a step: after all vote yes, the coordinator sends **pre-commit** ("everyone voted yes"), collects acknowledgements, and only then sends commit. Now no node commits while another is still unaware that commit was possible. So a participant that times out can act:

- If **any** reachable participant has `precommit` (or `commit`): commit.
- Otherwise (all only `yes`, or some not voted): abort.

This simplified version assumes crashes are detected correctly and messages arrive in time.

```python
def three_pc(parts, crash_after=None):
    if not all([p.prepare() for p in parts]):
        for p in parts:
            p.decide("abort")
        return
    if crash_after == "votes":
        return
    for i, p in enumerate(parts):                         # phase 2: pre-commit
        p.decide("precommit")
        if crash_after == "first precommit" and i == 0:
            return
    if crash_after == "all precommits":
        return
    for p in parts:                                       # phase 3: commit
        p.decide("commit")

def terminate(group):
    seen = {p.state for p in group if p.up}
    decision = "commit" if seen & {"precommit", "commit"} else "abort"
    for p in group:
        p.decide(decision)
    return decision

for point in ["votes", "first precommit", "all precommits"]:
    ps = fresh()
    three_pc(ps, crash_after=point)
    print(f"{point:<16} {terminate(ps)}")
# votes            abort
# first precommit  commit
# all precommits   commit
```

No case is blocked. Now add a **network partition**: the coordinator has sent only one pre-commit, then the network splits so `orders` is alone.

```python
ps = fresh()
three_pc(ps, crash_after="first precommit")
left, right = ps[:1], ps[1:]                              # the two sides cannot talk
print(terminate(left), terminate(right))
# commit abort
print(states(ps))
# {'orders': 'commit', 'payments': 'abort', 'stock': 'abort'}
```

Atomicity is **broken**: one committed, two aborted. A node cannot tell a crashed peer from an unreachable one, and 3PC's safety depends on telling them apart. This is why 3PC is mostly a textbook protocol.

| | 2PC | 3PC |
|--|-----|-----|
| Message rounds | 2 | 3 |
| Coordinator crash | Participants can block | Participants can finish (if failures are detected reliably) |
| Network partition | Blocks, stays atomic | Can split the decision |
| Used in practice | Widely | Rarely |

## 5. The practical fix: replicate the coordinator

2PC blocks because the decision lives on **one** machine. Keep the decision record on a group that uses [consensus](../consensus/01-consensus-and-raft.md), and losing a minority of that group no longer loses the decision. The idea, reduced to majorities:

```python
def read_decision(copies, down):
    alive = [c for i, c in enumerate(copies) if i not in down]
    if len(alive) * 2 <= len(copies):
        return "unavailable"
    return next((c for c in alive if c), "no decision")

copies = ["commit", "commit", None]                       # written to a majority before anyone is told
for down in [set(), {0}, {0, 1}]:
    print(sorted(down), read_decision(copies, down))
# [] commit
# [0] commit
# [0, 1] unavailable
```

This is a picture, not a consensus protocol: real systems use Raft or Paxos, which also handle competing leaders. Google's Spanner is the well-known published example of 2PC over Paxos groups, and several distributed SQL databases follow a similar layered design.

### Other designs, briefly

- **Percolator-style** (described by Google for incremental web indexing): the client drives the commit, and one "primary" lock stored in the replicated database is the commit point. Others who find a leftover lock check the primary to roll forward or back. It gives snapshot isolation and relies on a timestamp service.
- **Deterministic databases** (the Calvin research system is the usual reference): first agree on one global order of transactions, then every replica executes them in that order, so there is no per-transaction commit vote. The cost: a transaction's read and write set must be known, or discovered, beforehand.

## 6. Isolation across services

A saga gives atomicity of a sort (compensations) but **no isolation**: each step commits and is visible immediately. Here a shop's saga grants loyalty points, then fails at payment, after the customer's points have already been used by a second request.

```python
points = {"ada": 0}

def grant(n):  points["ada"] += n
def spend(n):
    if points["ada"] < n:
        return False
    points["ada"] -= n
    return True

grant(50)                                                 # saga step 1 commits
print("another request spends them:", spend(50))          # it sees uncommitted business data
# another request spends them: True
grant(-50)                                                # payment failed: compensate
print(points)
# {'ada': -50}
```

This is a **dirty read** at business level: someone acted on data that was later undone. The other anomalies appear too: a **lost update** (a compensation overwrites a later change by restoring an old value) and **non-repeatable reads** between saga steps.

### Countermeasure 1: semantic lock (pending state)

Mark tentative data, and make others ignore it or wait.

```python
account = {"available": 0, "pending": 0}

def grant_pending(n):  account["pending"] += n
def confirm(n):        account["pending"] -= n; account["available"] += n
def cancel(n):         account["pending"] -= n
def spend_available(n):
    if account["available"] < n:
        return False
    account["available"] -= n
    return True

grant_pending(50)
print(spend_available(50))
# False
cancel(50)
print(account)
# {'available': 0, 'pending': 0}
```

### Countermeasure 2: compensate with a delta, not a snapshot

```python
balance = 100
old = balance                                             # saga remembers the old value
balance -= 30                                             # saga step
balance += 500                                            # an unrelated deposit commits meanwhile
print("restore snapshot:", old, "| apply inverse:", balance + 30)
# restore snapshot: 100 | apply inverse: 600
```

Restoring the snapshot would erase the deposit of 500. Updates that **commute** (add and subtract) can be undone safely in any order.

### Countermeasure 3: re-check the version before acting

```python
seat = {"owner": None, "version": 1}

def claim(who, expected_version):
    if seat["version"] != expected_version:
        return False
    seat["owner"], seat["version"] = who, seat["version"] + 1
    return True

seen_by_ada = seen_by_bo = seat["version"]                # both look at the free seat
print(claim("bo", seen_by_bo), claim("ada", seen_by_ada), seat)
# True False {'owner': 'bo', 'version': 2}
```

Also order saga steps so that the **risky, reversible** ones run first and the irreversible one (send the email, ship the parcel) last.

## 7. What changes in real systems

- XA is a standard interface for 2PC across databases and message brokers. PostgreSQL exposes `PREPARE TRANSACTION`; a forgotten prepared transaction keeps locks and holds back clean-up until someone commits or rolls it back.
- Operators can force a **heuristic** decision on a stuck participant, at the risk of breaking atomicity.
- Coordinators force their decision to disk before replying, and optimisations exist for read-only participants.
- Workflow engines persist saga progress so a restarted orchestrator continues where it stopped.

## 8. Common mistakes

- Replying "yes" before the vote is safely on disk.
- Letting a participant that voted yes abort on its own after a timeout.
- Believing 3PC is simply "2PC without blocking".
- Holding 2PC locks while calling a slow external service.
- Assuming a saga gives the same isolation as a database transaction.
- Compensating by writing back an old value.

## 9. Two real-world examples

**Example 1: The stuck rows** (an illustrative scenario). After an application server running as coordinator died, a few database rows stayed locked and unrelated requests timed out. The database listed a prepared transaction nobody had finished. Monitoring the age of prepared transactions turned a mystery into an alert.

**Example 2: The voucher spent twice over** (an illustrative scenario). A sign-up flow issued a voucher as its first saga step, then ran a fraud check that sometimes failed. Fraudulent users spent the voucher in the gap. Issuing it as `pending` until the flow finished closed the gap.

## 10. Practice

1. In `two_pc`, a participant is down during prepare. What is the outcome for the others?
2. A participant voted `yes`, crashed and restarted. What is its state, and may it abort?
3. Why is it safe for a participant that has **not** voted to abort by itself?
4. Show that calling `recover` twice gives the same states.
5. In 3PC, the partition leaves `orders` and `payments` together and `stock` alone, after only the first pre-commit. What happens?
6. A saga reserves a seat, charges a card, then emails the ticket. Which step needs a semantic lock, and why is the email last?

<details>
<summary>Solutions</summary>

1. ```python
   ps = fresh()
   ps[2].up = False
   print(two_pc(ps, []), list(states(ps).values()))
   # abort ['abort', 'abort', 'working']
   ```
   Silence counts as no. The crashed node never voted, so it will abort on restart.
2. ```python
   p = Participant("orders")
   p.prepare()
   p.up = False
   p.up = True                 # restart: the log survived
   print(p.state)
   # yes
   ```
   It is in doubt and must ask the coordinator. It may not abort alone, because the decision could already be commit.
3. The coordinator cannot decide commit without its yes vote, so commit is impossible.
4. ```python
   ps, clog = fresh(), []
   two_pc(ps, clog, crash="before decision")
   print(recover(ps, clog) == recover(ps, clog), clog)
   # True ['abort']
   ```
5. ```python
   ps = fresh()
   three_pc(ps, crash_after="first precommit")
   print(terminate(ps[:2]), terminate(ps[2:]))
   # commit abort
   ```
   The side holding the pre-commit commits, the isolated node aborts: atomicity is broken again.
6. The seat reservation: mark it `held` so no one else can buy it, and release it if the charge fails. An email cannot be undone, so it runs only after nothing else can fail.

</details>

## 11. Check yourself

1. What is the commit point in 2PC?
2. What does "in doubt" mean?
3. What does a recovering coordinator do if its log has no decision?
4. When can participants finish 2PC without the coordinator?
5. What does 3PC's pre-commit phase make possible?
6. Why does a partition break 3PC?
7. How does replicating the coordinator reduce blocking?
8. Which ACID property do sagas lack, and name one countermeasure.

<details>
<summary>Answers</summary>

1. The coordinator durably writing its decision.
2. A participant has voted yes and does not yet know the outcome; it must keep its locks.
3. It aborts.
4. When one of them knows the decision, or one has not voted yet.
5. Surviving participants can infer whether commit was possible and finish without the coordinator.
6. Each side applies the timeout rule to different information, and unreachable looks like crashed.
7. The decision survives on a majority, so another node can read it and finish.
8. Isolation. Semantic locks, commutative updates or version checks.

</details>

[Back to Distributed Systems](../README.md)
