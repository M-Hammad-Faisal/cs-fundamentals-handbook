# Distributed Transactions and Reliability Patterns: Exercises

These problems go with the [Distributed Transactions and Reliability Patterns lesson](README.md). Try each one before opening its solution.

## Problems

### Idempotency, Retries, Circuit Breakers, Sagas and the Outbox

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import uuid
import random
import json, sqlite3

class PaymentService:
    def __init__(self):
        self.charges = []                              # money actually taken
        self.reply_lost_next = False                   # simulate "the work happened, the reply never arrived"

    def charge(self, customer, amount):
        self.charges.append((customer, amount))
        if self.reply_lost_next:
            self.reply_lost_next = False
            raise TimeoutError("no reply")
        return "ok"

svc = PaymentService()
svc.reply_lost_next = True
try:
    svc.charge("ada", 50)
except TimeoutError:
    svc.charge("ada", 50)                              # the client dutifully retries
# [('ada', 50), ('ada', 50)]                           # charged twice!

class IdempotentPaymentService:
    def __init__(self):
        self.charges = []
        self.results = {}                              # idempotency_key -> result (in production: a database table with a unique constraint)
        self.reply_lost_next = False

    def charge(self, key, customer, amount):
        if key in self.results:                        # seen before: return the saved result, do NOT repeat the work
            return self.results[key]
        self.charges.append((customer, amount))
        self.results[key] = "ok"
        if self.reply_lost_next:
            self.reply_lost_next = False
            raise TimeoutError("no reply")
        return "ok"

svc = IdempotentPaymentService()
svc.reply_lost_next = True
key = str(uuid.uuid4())                                # ONE key for this purchase
for attempt in range(3):
    try:
        print("attempt", attempt + 1, "->", svc.charge(key, "ada", 50))
        break
    except TimeoutError:
        print("attempt", attempt + 1, "-> timeout, retrying with the SAME key")
# attempt 1 -> timeout, retrying with the SAME key
# attempt 2 -> ok
# [('ada', 50)]

def backoff_delays(attempts, base=0.1, cap=5.0, rng=None):
    """'Full jitter': sleep a random time between 0 and min(cap, base * 2**attempt)."""
    rng = rng or random.Random()
    return [rng.uniform(0, min(cap, base * 2 ** n)) for n in range(attempts)]

def retry(fn, attempts=5, base=0.1, cap=5.0, rng=None, sleep=lambda s: None, retryable=(TimeoutError,)):
    delays = backoff_delays(attempts - 1, base, cap, rng)
    for n in range(attempts):
        try:
            return fn()
        except retryable as exc:
            if n == attempts - 1:
                raise                                   # out of attempts: give up loudly
            sleep(delays[n])

calls = {"n": 0}
def flaky():
    calls["n"] += 1
    if calls["n"] < 4:
        raise TimeoutError("slow server")
    return f"succeeded on call {calls['n']}"

waited = []
print("slept", len(waited), "times; each wait is no longer than its ceiling:",
      all(w <= min(5.0, 0.1 * 2 ** i) for i, w in enumerate(waited)))
# succeeded on call 4
# slept 3 times; each wait is no longer than its ceiling: True

# without jitter every client waits exactly the same time; with jitter they spread out
no_jitter = {round(min(5.0, 0.1 * 2 ** 3), 2) for _ in range(100)}
with_jitter = {round(backoff_delays(4, rng=random.Random(seed))[3], 2) for seed in range(100)}
# 1 distinct wait without jitter vs True (many) with jitter

class CircuitBreaker:
    def __init__(self, failure_threshold=3, cooldown=10.0, clock=None):
        self.threshold, self.cooldown, self.clock = failure_threshold, cooldown, clock
        self.failures, self.opened_at, self.state = 0, None, "closed"

    def call(self, fn):
        if self.state == "open":
            if self.clock() - self.opened_at >= self.cooldown:
                self.state = "half-open"                  # allow one trial request
            else:
                raise RuntimeError("circuit open: failing fast")
        try:
            result = fn()
        except Exception:
            self.failures += 1
            if self.state == "half-open" or self.failures >= self.threshold:
                self.state, self.opened_at = "open", self.clock()
            raise
        self.failures, self.state = 0, "closed"
        return result

now = [0.0]                                               # a fake clock we control
breaker = CircuitBreaker(failure_threshold=3, cooldown=10.0, clock=lambda: now[0])
healthy = [False]
def dependency():
    if not healthy[0]:
        raise TimeoutError("down")
    return "fine"

for i in range(5):
    try:
        breaker.call(dependency)
    except Exception as e:
        print(f"t={now[0]:>4}  call {i + 1}: {type(e).__name__}: {e}   state={breaker.state}")
# t= 0.0  call 1: TimeoutError: down   state=closed
# t= 0.0  call 2: TimeoutError: down   state=closed
# t= 0.0  call 3: TimeoutError: down   state=open
# t= 0.0  call 4: RuntimeError: circuit open: failing fast   state=open
# t= 0.0  call 5: RuntimeError: circuit open: failing fast   state=open

now[0] = 11.0; healthy[0] = True                          # cool-down passed and the dependency recovered
# fine closed

class Saga:
    def __init__(self):
        self.steps = []                                    # (name, action, compensation)
    def step(self, name, action, compensation):
        self.steps.append((name, action, compensation))
        return self
    def run(self, ctx):
        done = []
        for name, action, compensation in self.steps:
            try:
                action(ctx)
                done.append((name, compensation))
                ctx["log"].append(f"+ {name}")
            except Exception as exc:
                ctx["log"].append(f"! {name} failed: {exc}")
                for done_name, comp in reversed(done):     # undo what already succeeded, in reverse order
                    comp(ctx)
                    ctx["log"].append(f"- undo {done_name}")
                return False
        return True

def reserve_stock(ctx):  ctx["stock"] -= ctx["qty"]
def release_stock(ctx):  ctx["stock"] += ctx["qty"]
def charge_card(ctx):
    if ctx["balance"] < ctx["price"]:
        raise ValueError("insufficient funds")
    ctx["balance"] -= ctx["price"]
def refund_card(ctx):    ctx["balance"] += ctx["price"]
def create_shipment(ctx): ctx["shipped"] = True
def cancel_shipment(ctx): ctx["shipped"] = False

order_saga = (Saga().step("reserve stock", reserve_stock, release_stock)
                    .step("charge card", charge_card, refund_card)
                    .step("create shipment", create_shipment, cancel_shipment))

ok_ctx = {"stock": 10, "qty": 2, "balance": 100, "price": 60, "log": []}
# True 8 40 ['+ reserve stock', '+ charge card', '+ create shipment']

bad_ctx = {"stock": 10, "qty": 2, "balance": 20, "price": 60, "log": []}
# False 10 20 ['+ reserve stock', '! charge card failed: insufficient funds', '- undo reserve stock']

db = sqlite3.connect(":memory:")
db.executescript("""
CREATE TABLE orders (id INTEGER PRIMARY KEY, item TEXT);
CREATE TABLE outbox (event_id INTEGER PRIMARY KEY AUTOINCREMENT, payload TEXT, sent INTEGER DEFAULT 0);
""")

def create_order(item):
    with db:                                               # ONE transaction: both rows commit together or neither does
        cur = db.execute("INSERT INTO orders (item) VALUES (?)", (item,))
        db.execute("INSERT INTO outbox (payload) VALUES (?)", (json.dumps({"type": "OrderCreated", "order_id": cur.lastrowid}),))

broker, processed = [], set()                              # the "message broker" and a consumer's dedup memory

def relay(crash_after_publish=False):
    for event_id, payload in db.execute("SELECT event_id, payload FROM outbox WHERE sent = 0 ORDER BY event_id").fetchall():
        broker.append((event_id, payload))                 # publish first...
        if crash_after_publish:
            return                                          # ...crash before marking sent: the event will be published AGAIN
        db.execute("UPDATE outbox SET sent = 1 WHERE event_id = ?", (event_id,))
        db.commit()

def consume():
    handled = []
    for event_id, payload in broker:
        if event_id in processed:                          # duplicate delivery: ignore (idempotent consumer)
            continue
        processed.add(event_id)
        handled.append(json.loads(payload)["order_id"])
    return handled

create_order("book")
relay(crash_after_publish=True)                            # crash after publishing, before marking
relay()                                                    # relay restarts and publishes the same row again
# events on the broker: 2 | orders handled by the consumer: [1]

def two_phase_commit(participants_vote, coordinator_crashes_after_votes=False):
    if not all(participants_vote.values()):
        return "ABORT: someone voted no", {p: "released" for p in participants_vote}
    if coordinator_crashes_after_votes:
        return "BLOCKED: coordinator died before deciding", {p: "holding locks, in doubt" for p in participants_vote}
    return "COMMIT", {p: "committed" for p in participants_vote}

# ('COMMIT', {'orders': 'committed', 'payments': 'committed'})
# ('ABORT: someone voted no', {'orders': 'released', 'payments': 'released'})
# ('BLOCKED: coordinator died before deciding', {'orders': 'holding locks, in doubt', 'payments': 'holding locks, in doubt'})
```

</details>

1. Make the `retry` function also accept a `deadline` (total seconds budget) and stop retrying when the next sleep would exceed it.
2. Why is `UPDATE accounts SET balance = balance - 10 WHERE id = 1` not idempotent, and how would you make a money transfer idempotent?
3. Add a fourth step "send confirmation email" to the saga. Where should it go and why?
4. In the circuit breaker, what happens in `half-open` state if the trial call fails? Trace it.
5. A consumer crashes after processing a message but before acknowledging it. What happens on restart, and what must the handler do?
6. Compute the worst-case number of calls to the bottom service when 3 layers each make up to 3 attempts.

<details>
<summary>Solutions</summary>

1. ```python no-run
   def retry_with_deadline(fn, budget, base=0.1, rng=None, retryable=(TimeoutError,)):
       rng = rng or random.Random(0)
       spent, n = 0.0, 0
       while True:
           try:
               return fn()
           except retryable:
               wait = rng.uniform(0, min(5.0, base * 2 ** n))
               if spent + wait > budget:
                   raise
               spent += wait
               n += 1
   calls["n"] = 0
   print(retry_with_deadline(flaky, budget=10))
   # succeeded on call 4
   ```
2. Running it twice subtracts 20. Give each transfer a unique id and record `transfer_id` in a table with a unique constraint **in the same transaction** as the balance update; a repeat hits the constraint and does nothing.
3. Last, after shipment: an email cannot be un-sent, so run it only when nothing after it can fail (or make its compensation "send a cancellation").
4. The next call is allowed through; it raises, so `self.state == "half-open"` triggers `state = "open"` and `opened_at = now`; the cool-down starts again.
5. The broker redelivers the message (it was never acknowledged), so the handler runs again; it must be idempotent (record processed ids, or make the effect repeat-safe).
6. `3 * 3 * 3 = 27` calls: each layer multiplies the attempts below it.

</details>

### Atomic Commit and Isolation Across Services

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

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
# commit {'orders': 'commit', 'payments': 'commit', 'stock': 'commit'}
ps = [Participant("orders"), Participant("payments", will_vote=False)]
# abort {'orders': 'abort', 'payments': 'abort'}

for point in ["before decision", "after decision", "after telling one"]:
    ps, clog = fresh(), []
    two_pc(ps, clog, crash=point)
    print(f"{point:<18} log={clog} {list(states(ps).values())}")
# before decision    log=[] ['yes', 'yes', 'yes']
# after decision     log=['commit'] ['yes', 'yes', 'yes']
# after telling one  log=['commit'] ['commit', 'yes', 'yes']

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
# blocked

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

ps = fresh()
three_pc(ps, crash_after="first precommit")
left, right = ps[:1], ps[1:]                              # the two sides cannot talk
# commit abort
# {'orders': 'commit', 'payments': 'abort', 'stock': 'abort'}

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

points = {"ada": 0}

def grant(n):  points["ada"] += n
def spend(n):
    if points["ada"] < n:
        return False
    points["ada"] -= n
    return True

grant(50)                                                 # saga step 1 commits
# another request spends them: True
grant(-50)                                                # payment failed: compensate
# {'ada': -50}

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
# False
cancel(50)
# {'available': 0, 'pending': 0}

balance = 100
old = balance                                             # saga remembers the old value
balance -= 30                                             # saga step
balance += 500                                            # an unrelated deposit commits meanwhile
# restore snapshot: 100 | apply inverse: 600

seat = {"owner": None, "version": 1}

def claim(who, expected_version):
    if seat["version"] != expected_version:
        return False
    seat["owner"], seat["version"] = who, seat["version"] + 1
    return True

seen_by_ada = seen_by_bo = seat["version"]                # both look at the free seat
# True False {'owner': 'bo', 'version': 2}
```

</details>

1. In `two_pc`, a participant is down during prepare. What is the outcome for the others?
2. A participant voted `yes`, crashed and restarted. What is its state, and may it abort?
3. Why is it safe for a participant that has **not** voted to abort by itself?
4. Show that calling `recover` twice gives the same states.
5. In 3PC, the partition leaves `orders` and `payments` together and `stock` alone, after only the first pre-commit. What happens?
6. A saga reserves a seat, charges a card, then emails the ticket. Which step needs a semantic lock, and why is the email last?

<details>
<summary>Solutions</summary>

1. ```python no-run
   ps = fresh()
   ps[2].up = False
   print(two_pc(ps, []), list(states(ps).values()))
   # abort ['abort', 'abort', 'working']
   ```
   Silence counts as no. The crashed node never voted, so it will abort on restart.
2. ```python no-run
   p = Participant("orders")
   p.prepare()
   p.up = False
   p.up = True                 # restart: the log survived
   print(p.state)
   # yes
   ```
   It is in doubt and must ask the coordinator. It may not abort alone, because the decision could already be commit.
3. The coordinator cannot decide commit without its yes vote, so commit is impossible.
4. ```python no-run
   ps, clog = fresh(), []
   two_pc(ps, clog, crash="before decision")
   print(recover(ps, clog) == recover(ps, clog), clog)
   # True ['abort']
   ```
5. ```python no-run
   ps = fresh()
   three_pc(ps, crash_after="first precommit")
   print(terminate(ps[:2]), terminate(ps[2:]))
   # commit abort
   ```
   The side holding the pre-commit commits, the isolated node aborts: atomicity is broken again.
6. The seat reservation: mark it `held` so no one else can buy it, and release it if the charge fails. An email cannot be undone, so it runs only after nothing else can fail.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Idempotency, Retries, Circuit Breakers, Sagas and the Outbox](01-idempotency-retries-and-sagas.md) · [Atomic Commit and Isolation Across Services](02-atomic-commit-and-isolation-across-services.md)
