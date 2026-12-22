# Feature Flags, Safe Database Changes and Rollback

**Prerequisites:** [rollout strategies and canary analysis](01-rollout-strategies-and-canary-analysis.md), [first SQL steps](../../05-databases/relational-sql/01-sql-first-steps.md). **You will learn:** how to turn features on and off without deploying, how to change a database schema while two versions of the code are running (**expand and contract**), and when you can **roll back** and when you must **roll forward**.

## 1. In plain words

Think of replacing a bridge that people use every day. You do not knock down the old one first. You build the new one beside it, move traffic over, check that nobody uses the old one, and only then demolish it. A **feature flag** is the barrier that decides which way traffic goes, and can be swung back in seconds.

## 2. Feature flags

A **feature flag** (feature toggle) is a condition in the code whose value comes from configuration, so behaviour changes without a new deployment.

```python
import hashlib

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
print("killed", sum(flag.enabled(u) for u in users))
# 0 1
# 10 92
# 50 473
# 100 1000
# killed 0
```

The counts are near the percentages, not exactly equal, because hashing spreads users only approximately evenly. At 0% exactly one user sees the feature: the one on the allow list, perhaps a tester.

| Kind of flag | Purpose | How long it lives |
|--------------|---------|-------------------|
| Release | hide unfinished work; ramp up a feature | days or weeks |
| Experiment | compare variants | the length of the experiment |
| Operational (kill switch) | turn off something expensive or broken | long |
| Permission | give a plan or group a feature | long |

Flags are not free. Each one doubles the number of paths, so two flags can interact in four ways:

```python
from itertools import product

for names in (["a"], ["a", "b"], ["a", "b", "c", "d", "e"]):
    print(len(names), "flags:", len(list(product([False, True], repeat=len(names)))), "combinations")
# 1 flags: 2 combinations
# 2 flags: 4 combinations
# 5 flags: 32 combinations
```

Delete release flags once the feature is fully on. Decide what happens if the flag service is unreachable: the code needs a safe default.

```python
def read_flag(source, name, default=False):
    try:
        return source(name)
    except ConnectionError:
        return default

def broken_source(name):
    raise ConnectionError("flag service unreachable")

print(read_flag(broken_source, "new-checkout"))   # False
```

## 3. Why database changes are the hard part

Code is easy to swap: replace the files. Data stays. And during a rolling or canary release, **old and new code use the same database**. A change that only the new code understands breaks the old copies still serving users, and breaks your rollback too.

Watch a direct rename. We use `sqlite3` from the standard library.

```python
import sqlite3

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

print(works(lambda: old_read(db)))
db.execute("ALTER TABLE users RENAME COLUMN name TO full_name")
print(works(lambda: old_read(db)))
# ok
# FAILS
```

One statement, and every old copy now errors. No deployment order saves you: new code deployed first would look for `full_name` before it exists.

## 4. Expand and contract

Make the change in small steps, each compatible with the code running before and after it. This is also called **parallel change**.

| Step | What you do | Schema | Code |
|------|-------------|--------|------|
| 1. Expand | add the new column, nullable | old and new | old |
| 2. Write both | deploy code that writes old and new, reads old | old and new | v2 |
| 3. Backfill | copy existing rows in batches | old and new | v2 |
| 4. Switch reads | deploy code that reads new, still writes both | old and new | v3 |
| 5. Stop writing old | deploy code that uses only new | old and new | v4 |
| 6. Contract | drop the old column | new | v4 |

```python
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
print(db.execute("SELECT count(*) FROM users WHERE full_name IS NULL").fetchone()[0])   # 6
```

### 4.1 Backfill in batches

One huge `UPDATE` can lock many rows for a long time. Work in small batches that can be stopped and restarted.

```python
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

print(backfill(db))
print(backfill(db))       # running it again changes nothing
# [2, 2, 2]
# []
```

### 4.2 Check, then switch, then contract

```python
mismatch = "SELECT count(*) FROM users WHERE full_name IS NOT name"
print("mismatches:", db.execute(mismatch).fetchone()[0])
add(db, "v3", "Hal")                                          # 4. reads now use full_name
print(read(db, "v2") == read(db, "v3"))
add(db, "v4", "Ivy")                                          # 5. only the new column is written
print("v2 still sees:", read(db, "v2")[-2:])
print("v4 sees:      ", read(db, "v4")[-2:])
db.execute("ALTER TABLE users DROP COLUMN name")              # 6. contract
print(len(read(db, "v4")), "rows;", "v2", works(lambda: read(db, "v2")))
# mismatches: 0
# True
# v2 still sees: ['Hal', None]
# v4 sees:       ['Hal', 'Ivy']
# 9 rows; v2 FAILS
```

Look at the `None`. Once v4 runs, rows have no old-style value, so rolling back to v2 would show blanks. Each step is safe to undo only to the **previous** step. Finish one before starting the next, and drop the old column only after you are sure nothing (reports, jobs, other services) reads it.

### 4.3 The order trap

Backfill **after** every running copy writes both columns. If you backfill while v1 is still serving, v1 adds rows that the backfill has already passed.

```python
db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT, full_name TEXT)")
add(db, "v1", "Asha")
backfill(db)
add(db, "v1", "Ben")          # an old copy is still running
print(read(db, "v3"))   # ['Asha', None]
```

## 5. Rollback and roll forward

A **rollback** returns to the previous version. A **roll forward** ships a new fix. Rollback is usually faster and better rehearsed, but it works only if the old code can live with everything the new code has done.

```python
import json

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

print(can_roll_back([v2_write_compatible(250)]))
print(can_roll_back([v2_write(250)]))
# [250]
# old code cannot read: missing 'price'
```

| Change | Can you just roll back? |
|--------|-------------------------|
| Bug in logic, no data change | yes |
| Feature behind a flag | turn the flag off; no deployment |
| New column the old code ignores | yes |
| New data format written | only if the old code can read it |
| Column dropped or data deleted | no: restore or roll forward |
| Email sent, card charged | no: you can only compensate |

Practise the rollback before you need it, keep the previous artefact available, and deploy exact versions (an image digest, not a moving tag).

## 6. What changes in real systems

- Large tables need care even when adding a column or an index: what locks or rewrites depends on the database and its version. Read its documentation and try the change on a copy.
- Migrations are kept as numbered files in version control, run by a tool, and applied as a separate pipeline step, not by every copy at start-up.
- Triggers or change data capture can do the dual writing when the old code cannot be changed.
- Flag systems record who changed what. Treat a flag change like a deployment: it can break production just as well.
- The same pattern works for API fields, message formats and renaming a service.

## 7. Common mistakes

- Renaming or dropping a column in the same release as the code that stops using it.
- Adding a `NOT NULL` column with no default while old code still inserts rows.
- Backfilling before every writer writes both.
- Flags that are never removed, and code nobody dares to delete.
- Assuming rollback works without ever trying it.
- No default for when the flag service is down.

## 8. Two real-world examples

**Example 1: the checkout switch.** A new payment form was deployed dark, switched on for staff, then for 5% of users. A fault appeared and one configuration change turned it off in seconds, with no rebuild.

**Example 2: the tidy-up that was not.** A team dropped an unused-looking column. A monthly report still read it. The restore took hours. Searching query logs before contracting would have found the reader.

## 9. Practice

1. A flag is at 10%. You raise it to 20%. Can a user who had the feature lose it?
2. Write `enabled_for_staff(user, staff, flag)` that is true for staff or when the flag allows, but never when killed.
3. You want to split `full_name` into `first` and `last`. List the steps.
4. After step 2 of expand and contract, v2 misbehaves. Is it safe to roll back to v1?
5. Make `v1_read` accept both record shapes.
6. Why should a backfill be safe to run twice?

<details>
<summary>Solutions</summary>

1. No. The bucket of a user does not change, and `bucket < 10` implies `bucket < 20`.
   ```python
   f = Flag("x", percent=10)
   ten = {u for u in users if f.enabled(u)}
   f.percent = 20
   print(ten <= {u for u in users if f.enabled(u)})   # True
   ```
2. ```python
   def enabled_for_staff(user, staff, flag):
       return not flag.killed and (user in staff or flag.enabled(user))

   print(enabled_for_staff("boss", {"boss"}, Flag("y")), enabled_for_staff("boss", {"boss"}, Flag("y", killed=True)))
   # True False
   ```
3. Add `first` and `last`; deploy code writing all three; backfill; check; switch reads; stop writing `full_name`; drop it.
4. Yes: the old column is still written and read, and v1 ignores the new one. The new column will have gaps, so backfill again before moving on.
5. ```python
   def tolerant_read(record):
       data = json.loads(record)
       return data["price"] if "price" in data else data["amount"]["value"]

   print(tolerant_read(v2_write(250)), tolerant_read('{"price": 99}'))   # 250 99
   ```
6. It can be interrupted (a crash, a deploy, a pause for load) and simply started again.

</details>

## 10. Check yourself

1. What does a feature flag separate?
2. Why should a release flag be removed?
3. Why is a column rename dangerous during a rolling release?
4. Name the steps of expand and contract.
5. Why backfill in batches?
6. When must the backfill run, relative to dual writing?
7. When is rolling back not enough?

<details>
<summary>Answers</summary>

1. Deploying code from releasing a behaviour.
2. It adds code paths and combinations to test, and stale flags get flipped by mistake.
3. Old and new copies share the database, and one of them will ask for a column that is not there.
4. Expand, write both, backfill, switch reads, stop writing the old, contract.
5. To keep locks short and allow stopping and restarting.
6. After every running writer writes both.
7. When data was written that the old code cannot read, data was destroyed, or an outside effect happened.

</details>

[Back to Cloud And DevOps](../README.md)
