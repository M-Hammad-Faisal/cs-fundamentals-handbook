# Deployment Strategies: Exercises

These problems go with the [Deployment Strategies lesson](README.md). Try each one before opening its solution.

## Problems

### Rollout Strategies and Canary Analysis

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import hashlib
from math import sqrt
import random

def recreate(n):
    return [(n, 0), (0, 0), (0, n)]

def blue_green(n):
    return [(n, 0), (n, n), (0, n)]          # build all new copies, switch, remove old

def rolling(n, max_surge=1, max_unavailable=0):
    if max_surge == 0 and max_unavailable == 0:
        raise ValueError("no room to move: allow surge or unavailability")
    old, new, steps = n, 0, [(n, 0)]
    while old > 0 or new < n:
        stop = min(old, max(0, old + new - (n - max_unavailable)))
        old -= stop
        start = min(n - new, n + max_surge - old - new)
        steps.append((old, new))             # new copies are still starting
        new += start
        steps.append((old, new))             # now they are ready
    return [s for i, s in enumerate(steps) if i == 0 or s != steps[i - 1]]

def summarise(steps, n):
    return {"lowest ready": min(o + w for o, w in steps),
            "peak ready": max(o + w for o, w in steps),
            "versions mixed": any(o and w for o, w in steps),
            "steps": len(steps) - 1}

for name, plan in [("recreate", recreate(4)), ("blue-green", blue_green(4)), ("rolling", rolling(4))]:
    print(f"{name:11} {summarise(plan, 4)}")
# recreate    {'lowest ready': 0, 'peak ready': 4, 'versions mixed': False, 'steps': 2}
# blue-green  {'lowest ready': 4, 'peak ready': 8, 'versions mixed': True, 'steps': 2}
# rolling     {'lowest ready': 4, 'peak ready': 5, 'versions mixed': True, 'steps': 8}

for surge, down in [(1, 0), (0, 1), (2, 0), (2, 2), (4, 0)]:
    s = summarise(rolling(4, surge, down), 4)
    print(f"surge={surge} unavailable={down}  lowest={s['lowest ready']} peak={s['peak ready']} steps={s['steps']}")
# surge=1 unavailable=0  lowest=4 peak=5 steps=8
# surge=0 unavailable=1  lowest=3 peak=4 steps=8
# surge=2 unavailable=0  lowest=4 peak=6 steps=4
# surge=2 unavailable=2  lowest=2 peak=6 steps=3
# surge=4 unavailable=0  lowest=4 peak=8 steps=2

def bucket(key, salt):
    digest = hashlib.sha256(f"{salt}:{key}".encode()).hexdigest()
    return int(digest, 16) % 100

users = [f"user-{i}" for i in range(10000)]
five = {u for u in users if bucket(u, "release-42") < 5}
twenty = {u for u in users if bucket(u, "release-42") < 20}

def failed_requests(share, error_rate=0.10, per_minute=1000, minutes=5):
    return round(share * error_rate * per_minute * minutes)

# [('100%', 500), ('25%', 125), ('5%', 25), ('1%', 5)]

def z_score(base_errors, base_total, canary_errors, canary_total):
    pooled = (base_errors + canary_errors) / (base_total + canary_total)
    spread = sqrt(pooled * (1 - pooled) * (1 / base_total + 1 / canary_total))
    if spread == 0:
        return 0.0
    return (canary_errors / canary_total - base_errors / base_total) / spread

def judge(base, canary, min_requests=500, z_limit=3.0, hard_limit=0.05):
    """base and canary are (errors, total)."""
    errors, total = canary
    if total >= 20 and errors / total > hard_limit and z_score(*base, *canary) > z_limit:
        return "rollback"                    # obviously broken: do not wait
    if total < min_requests:
        return "wait"                        # not enough evidence either way
    return "rollback" if z_score(*base, *canary) > z_limit else "promote"

# wait
# rollback
# promote
# rollback

def observe(rate, requests, rng):
    return sum(rng.random() < rate for _ in range(requests)), requests

def canary_release(new_rate, old_rate=0.01, seed=7, stages=(1, 5, 25, 50), per_stage=20000):
    rng = random.Random(seed)
    log = []
    for percent in stages:
        size = per_stage * percent // 100
        canary = observe(new_rate, size, rng)
        base = observe(old_rate, per_stage - size, rng)
        verdict = judge(base, canary)
        log.append(f"{percent:>2}%: canary {canary[0]}/{canary[1]} vs base {base[0]}/{base[1]} -> {verdict}")
        if verdict == "rollback":
            return log + ["rolled back"]
    return log + ["promoted to 100%"]

for rate in (0.01, 0.02, 0.20):
    print(f"--- new version error rate {rate}")
    print("\n".join(canary_release(rate)))
# --- new version error rate 0.01
#  1%: canary 2/200 vs base 202/19800 -> wait
#  5%: canary 11/1000 vs base 186/19000 -> promote
# 25%: canary 61/5000 vs base 156/15000 -> promote
# 50%: canary 95/10000 vs base 101/10000 -> promote
# promoted to 100%
# --- new version error rate 0.02
#  1%: canary 2/200 vs base 202/19800 -> wait
#  5%: canary 26/1000 vs base 186/19000 -> rollback
# rolled back
# --- new version error rate 0.2
#  1%: canary 48/200 vs base 202/19800 -> rollback
# rolled back

def rollback_fraction(new_rate, requests, trials=400, seed=1):
    rng = random.Random(seed)
    hits = 0
    for _ in range(trials):
        canary = observe(new_rate, requests, rng)
        base = observe(0.01, 5000, rng)
        hits += judge(base, canary, min_requests=0) == "rollback"
    return hits / trials

for n in (100, 500, 2000):
    row = [rollback_fraction(r, n) for r in (0.01, 0.02, 0.05)]
    print(f"{n:>8}  {row[0]:>11.2f}  {row[1]:>9.2f}  {row[2]:>10.2f}")
# requests  healthy(1%)  worse(2%)  broken(5%)
#      100         0.00       0.06        0.62
#      500         0.01       0.23        0.99
#     2000         0.00       0.62        1.00
```

</details>

1. Use `rolling(3, max_surge=0, max_unavailable=1)`. What is the lowest number of ready copies?
2. What happens with `rolling(3, 0, 0)`?
3. With the numbers in 4.2, how many requests fail if the share is 5% and detection takes 30 minutes?
4. What does `judge((10, 1000), (0, 30))` return, and why?
5. Add a latency guardrail: `judge_with_latency(base, canary, base_p95, canary_p95)` rolls back if the canary's p95 is more than 20% above the baseline.
6. You have 200 requests an hour. Why is a 1% canary a poor idea?

<details>
<summary>Solutions</summary>

1. ```python no-run
   print(summarise(rolling(3, 0, 1), 3))   # {'lowest ready': 2, 'peak ready': 3, 'versions mixed': True, 'steps': 6}
   ```
   Two: one copy is always being replaced, with no extra machine.
2. ```python no-run
   try:
       rolling(3, 0, 0)
   except ValueError as error:
       print(error)
   # no room to move: allow surge or unavailability
   ```
3. ```python no-run
   print(failed_requests(0.05, minutes=30))   # 150
   ```
4. ```python no-run
   print(judge((10, 1000), (0, 30)))   # wait
   ```
   Thirty requests are fewer than `min_requests`, and there is no sign of breakage, so it waits.
5. ```python no-run
   def judge_with_latency(base, canary, base_p95, canary_p95):
       if canary_p95 > 1.2 * base_p95:
           return "rollback"
       return judge(base, canary)

   print(judge_with_latency((50, 5000), (10, 1000), 200, 260))
   print(judge_with_latency((50, 5000), (10, 1000), 200, 210))
   # rollback
   # promote
   ```
6. One percent of 200 is 2 requests an hour. No analysis can learn anything from that; use a larger share, synthetic traffic or blue-green with careful testing.

</details>

### Feature Flags, Safe Database Changes and Rollback

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import hashlib
from itertools import product
import sqlite3
import json

class Flag:
    def __init__(self, name, percent=0, allow=(), killed=False):
        self.name, self.percent, self.allow, self.killed = name, percent, set(allow), killed

    def bucket(self, user):
        digest = hashlib.sha256(f"{self.name}:{user}".encode()).hexdigest()
        return int(digest, 16) % 100

    def enabled(self, user):
        if self.killed:                      # the kill switch beats everything
            return False
        return user in self.allow or self.bucket(user) < self.percent

users = [f"user-{i}" for i in range(1000)]
flag = Flag("new-checkout", percent=0, allow={"user-1"})
for percent in (0, 10, 50, 100):
    flag.percent = percent
    print(percent, sum(flag.enabled(u) for u in users))
flag.killed = True
# 0 1
# 10 92
# 50 473
# 100 1000
# killed 0

for names in (["a"], ["a", "b"], ["a", "b", "c", "d", "e"]):
    print(len(names), "flags:", len(list(product([False, True], repeat=len(names)))), "combinations")
# 1 flags: 2 combinations
# 2 flags: 4 combinations
# 5 flags: 32 combinations

def read_flag(source, name, default=False):
    try:
        return source(name)
    except ConnectionError:
        return default

def broken_source(name):
    raise ConnectionError("flag service unreachable")

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT)")
db.execute("INSERT INTO users (name) VALUES ('Asha')")

def old_read(db):
    return [row[0] for row in db.execute("SELECT name FROM users ORDER BY id")]

def works(action):
    try:
        action()
        return "ok"
    except sqlite3.Error:
        return "FAILS"

db.execute("ALTER TABLE users RENAME COLUMN name TO full_name")
# ok
# FAILS

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT)")
db.executemany("INSERT INTO users (name) VALUES (?)", [("Asha",), ("Ben",), ("Chen",), ("Dee",), ("Eli",)])

WRITE = {
    "v1": "INSERT INTO users (name) VALUES (:n)",
    "v2": "INSERT INTO users (name, full_name) VALUES (:n, :n)",
    "v3": "INSERT INTO users (name, full_name) VALUES (:n, :n)",
    "v4": "INSERT INTO users (full_name) VALUES (:n)",
}
READ = {"v1": "name", "v2": "name", "v3": "full_name", "v4": "full_name"}

def add(db, version, name):
    db.execute(WRITE[version], {"n": name})

def read(db, version):
    return [r[0] for r in db.execute(f"SELECT {READ[version]} FROM users ORDER BY id")]

db.execute("ALTER TABLE users ADD COLUMN full_name TEXT")     # 1. expand
add(db, "v1", "Fay")                                          # old code still works
add(db, "v2", "Gus")                                          # 2. new code writes both

def backfill(db, batch=2):
    sizes = []
    while True:
        cursor = db.execute(
            "UPDATE users SET full_name = name WHERE id IN "
            "(SELECT id FROM users WHERE full_name IS NULL ORDER BY id LIMIT ?)", (batch,))
        if cursor.rowcount == 0:
            return sizes
        sizes.append(cursor.rowcount)
        db.commit()

# [2, 2, 2]
# []

mismatch = "SELECT count(*) FROM users WHERE full_name IS NOT name"
add(db, "v3", "Hal")                                          # 4. reads now use full_name
add(db, "v4", "Ivy")                                          # 5. only the new column is written
db.execute("ALTER TABLE users DROP COLUMN name")              # 6. contract
# mismatches: 0
# True
# v2 still sees: ['Hal', None]
# v4 sees:       ['Hal', 'Ivy']
# 9 rows; v2 FAILS

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT, full_name TEXT)")
add(db, "v1", "Asha")
backfill(db)
add(db, "v1", "Ben")          # an old copy is still running

def v1_read(record):
    return json.loads(record)["price"]                 # an integer number of pence

def v2_write(price):
    return json.dumps({"amount": {"value": price, "currency": "GBP"}})

def v2_write_compatible(price):
    return json.dumps({"price": price, "amount": {"value": price, "currency": "GBP"}})

def can_roll_back(records):
    try:
        return [v1_read(r) for r in records]
    except KeyError as missing:
        return f"old code cannot read: missing {missing}"

# [250]
# old code cannot read: missing 'price'
```

</details>

1. A flag is at 10%. You raise it to 20%. Can a user who had the feature lose it?
2. Write `enabled_for_staff(user, staff, flag)` that is true for staff or when the flag allows, but never when killed.
3. You want to split `full_name` into `first` and `last`. List the steps.
4. After step 2 of expand and contract, v2 misbehaves. Is it safe to roll back to v1?
5. Make `v1_read` accept both record shapes.
6. Why should a backfill be safe to run twice?

<details>
<summary>Solutions</summary>

1. No. The bucket of a user does not change, and `bucket < 10` implies `bucket < 20`.
   ```python no-run
   f = Flag("x", percent=10)
   ten = {u for u in users if f.enabled(u)}
   f.percent = 20
   print(ten <= {u for u in users if f.enabled(u)})   # True
   ```
2. ```python no-run
   def enabled_for_staff(user, staff, flag):
       return not flag.killed and (user in staff or flag.enabled(user))

   print(enabled_for_staff("boss", {"boss"}, Flag("y")), enabled_for_staff("boss", {"boss"}, Flag("y", killed=True)))
   # True False
   ```
3. Add `first` and `last`; deploy code writing all three; backfill; check; switch reads; stop writing `full_name`; drop it.
4. Yes: the old column is still written and read, and v1 ignores the new one. The new column will have gaps, so backfill again before moving on.
5. ```python no-run
   def tolerant_read(record):
       data = json.loads(record)
       return data["price"] if "price" in data else data["amount"]["value"]

   print(tolerant_read(v2_write(250)), tolerant_read('{"price": 99}'))   # 250 99
   ```
6. It can be interrupted (a crash, a deploy, a pause for load) and simply started again.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Rollout Strategies and Canary Analysis](01-rollout-strategies-and-canary-analysis.md) · [Feature Flags, Safe Database Changes and Rollback](02-feature-flags-database-changes-and-rollback.md)
