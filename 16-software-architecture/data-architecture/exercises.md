# Data Architecture: Exercises

These problems go with the [Data Architecture lesson](README.md). Try each one before opening its solution.

## Problems

### Data Ownership, Pipelines and Change Data Capture

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import json, sqlite3

writes = [
    ("orders-service", "order.status"),
    ("billing-service", "invoice.total"),
    ("support-tool", "order.status"),
    ("orders-service", "order.total"),
    ("crm", "customer.email"),
    ("accounts-service", "customer.email"),
]

def shared_writers(writes):
    owners = {}
    for service, fact in writes:
        owners.setdefault(fact, set()).add(service)
    return {f: sorted(s) for f, s in sorted(owners.items()) if len(s) > 1}

for fact, services in shared_writers(writes).items():
    print(fact, services)
# customer.email ['accounts-service', 'crm']
# order.status ['orders-service', 'support-tool']

contract = {"order_id": int, "amount_pence": int, "currency": str}

def violations(record):
    problems = [f"missing {k}" for k in contract if k not in record]
    problems += [f"{k} should be {t.__name__}" for k, t in contract.items()
                 if k in record and type(record[k]) is not t]
    return problems

# ['missing currency', 'amount_pence should be int']

def append_load(target, batch):
    target.extend(batch)

def upsert_load(target, batch):
    for row in batch:
        target[row["id"]] = row

batch = [{"id": 1, "amount": 50}, {"id": 2, "amount": 70}]
appended, keyed = [], {}
for attempt in range(2):                       # the job is retried
    append_load(appended, batch)
    upsert_load(keyed, batch)

db = sqlite3.connect(":memory:")
db.executescript("""
CREATE TABLE product (id INTEGER PRIMARY KEY, price INTEGER, version INTEGER);
CREATE TABLE changes (seq INTEGER PRIMARY KEY AUTOINCREMENT, op TEXT, id INTEGER, price INTEGER);
CREATE TRIGGER ins AFTER INSERT ON product
  BEGIN INSERT INTO changes (op, id, price) VALUES ('put', new.id, new.price); END;
CREATE TRIGGER upd AFTER UPDATE ON product
  BEGIN INSERT INTO changes (op, id, price) VALUES ('put', new.id, new.price); END;
CREATE TRIGGER del AFTER DELETE ON product
  BEGIN INSERT INTO changes (op, id, price) VALUES ('delete', old.id, NULL); END;
""")

def poll(copy, since):
    rows = db.execute("SELECT id, price, version FROM product WHERE version > ?", (since,)).fetchall()
    for pid, price, version in rows:
        copy[pid] = price
        since = max(since, version)
    return since

db.execute("INSERT INTO product VALUES (1, 100, 1)")
db.execute("INSERT INTO product VALUES (2, 200, 2)")
polled = {}
mark = poll(polled, 0)
db.execute("UPDATE product SET price = 150, version = 3 WHERE id = 1")
db.execute("DELETE FROM product WHERE id = 2")
mark = poll(polled, mark)
# source: {1: 150}
# polled: {1: 150, 2: 200}

def apply(copy, since):
    for seq, op, pid, price in db.execute("SELECT * FROM changes WHERE seq > ? ORDER BY seq", (since,)):
        if op == "delete":
            copy.pop(pid, None)
        else:
            copy[pid] = price
        since = seq
    return since

replica = {}
offset = apply(replica, 0)
apply(replica, 0)                            # replay everything from the start

def rebuild(changes):
    view = {}
    for seq, op, pid, price in changes:
        view.pop(pid, None) if op == "delete" else view.__setitem__(pid, price)
    return view

log = db.execute("SELECT * FROM changes ORDER BY seq").fetchall()
compacted = {pid: (seq, op, pid, price) for seq, op, pid, price in log}
# 4 2 True
```

</details>

1. A mobile app's server, a batch job and an admin page all update `subscription.state`. Propose an ownership design.
2. Extend `violations` so that unknown extra fields are reported as `unknown <name>`. Is that wise for a consumer?
3. A job loads rows with `INSERT` and is retried after a timeout. Give two ways to make it idempotent.
4. With `updated_at` polling, a row changes twice between polls. What does the consumer miss, and when does it matter?
5. A consumer applies "increase balance by 10" events and may receive one twice. What must it store?
6. You must add a new search index to a system whose change log only keeps seven days. How do you fill it?

<details>
<summary>Solutions</summary>

1. Make one subscription component the only writer. The app server, job and admin page send commands to it (cancel, renew), so the rules live in one place and every change is recorded once.
2. Add `problems += [f"unknown {k}" for k in record if k not in contract]`. Useful as a producer check, but a consumer should usually ignore unknown fields, or every additive change breaks it.
3. Upsert by a stable key, or delete and reload a whole partition (for example one day) inside one transaction.
4. The intermediate value. It matters for audit, for counting transitions, or for side effects that should fire on each state.
5. The ids (or log positions) of events already applied, updated in the same transaction as the balance.
6. Take a snapshot of the source, noting the log position it corresponds to, load it, then apply changes from that position. This must finish before the position falls out of the seven-day window.

</details>

### Caching, Consistency, Retention and Multi-Tenancy

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
from datetime import date, timedelta
import hashlib
import sqlite3
from collections import Counter

def simulate(ttl, invalidate):
    price, cache, stale, database_reads = 100, {}, 0, 0
    for tick in range(20):
        if tick in (5, 12):                      # the owner changes the price
            price += 10
            if invalidate:
                cache.clear()
        entry = cache.get("p")
        if entry is None or tick - entry[1] >= ttl:
            cache["p"] = entry = (price, tick)
            database_reads += 1
        stale += entry[0] != price
    return stale, database_reads

for ttl, invalidate in ((1, False), (8, False), (8, True)):
    stale, reads = simulate(ttl, invalidate)
    print(f"ttl={ttl} invalidate={invalidate}: stale={stale} database_reads={reads}")
# ttl=1 invalidate=False: stale=0 database_reads=20
# ttl=8 invalidate=False: stale=7 database_reads=3
# ttl=8 invalidate=True: stale=0 database_reads=3

primary = {"version": 0, "name": "Asha"}
replica = dict(primary)

def write(name):
    primary.update(version=primary["version"] + 1, name=name)
    return primary["version"]

def read(min_version=0):
    source = replica if replica["version"] >= min_version else primary
    return source["name"], "replica" if source is replica else "primary"

mine = write("Asha K")          # the replica has not caught up yet
replica.update(primary)

POLICY_DAYS = {"access_log": 30, "support_ticket": 365, "invoice": 2190}
records = [
    ("access_log", date(2026, 1, 1), False),
    ("access_log", date(2026, 3, 1), False),
    ("support_ticket", date(2024, 6, 1), False),
    ("support_ticket", date(2024, 6, 1), True),      # under legal hold
    ("invoice", date(2022, 1, 1), False),
    ("chat", date(2026, 1, 1), False),
]

def decide(kind, created, hold, today):
    if kind not in POLICY_DAYS:
        return "NO POLICY"
    if hold:
        return "hold"
    return "delete" if today - created > timedelta(days=POLICY_DAYS[kind]) else "keep"

today = date(2026, 3, 10)
for kind, created, hold in records:
    print(kind, created, decide(kind, created, hold, today))
# access_log 2026-01-01 delete
# access_log 2026-03-01 keep
# support_ticket 2024-06-01 delete
# support_ticket 2024-06-01 hold
# invoice 2022-01-01 keep
# chat 2026-01-01 NO POLICY

def xor(key, data):                      # teaching toy only: NOT real encryption
    stream = hashlib.sha256(key).digest()
    return bytes(a ^ stream[i % 32] for i, a in enumerate(data))

keys = {"u1": b"key-one", "u2": b"key-two"}
backup = {u: xor(k, f"email of {u}".encode()) for u, k in keys.items()}
del keys["u1"]

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE doc (tenant_id TEXT, id INTEGER, title TEXT, PRIMARY KEY (tenant_id, id))")
db.executemany("INSERT INTO doc VALUES (?, ?, ?)",
               [("acme", 1, "plan"), ("zen", 1, "salaries"), ("acme", 2, "notes")])

# ['plan', 'salaries']

class TenantDocs:
    def __init__(self, db, tenant_id):
        self.db, self.tenant_id = db, tenant_id

    def titles(self):
        rows = self.db.execute("SELECT title FROM doc WHERE tenant_id = ? ORDER BY id", (self.tenant_id,))
        return [r[0] for r in rows]

requests = ["zen"] * 2 + ["acme"] * 9 + ["kite"] * 1
quota, seen, refused = 5, Counter(), Counter()
for tenant in requests:
    seen[tenant] += 1
    if seen[tenant] > quota:
        refused[tenant] += 1
```

</details>

1. In `simulate`, predict the result for `ttl=20, invalidate=False`, then run it.
2. A user changes their password and is still accepted with the old one for a minute. Which data decision caused this, and what would you change?
3. Extend `decide` so that a record created today is never deleted, even if a policy says 0 days.
4. List the copies of a customer's email address you might find in a typical web system.
5. A tenant needs their data kept in a separate database. What must be true of your code for that to be a configuration change?
6. Stock must never be oversold, and the product page is cached. Where do you enforce the rule?

<details>
<summary>Solutions</summary>

1. `(15, 1)`: one database read, and every tick from 5 to 19 is stale.
2. Credentials were cached with a TTL and not invalidated. Invalidate on change, or do not cache the check.
3. `today - created > timedelta(days=...)` is already False when `created == today`, because zero is not greater than zero days. Keep the strict `>` and add a test.
4. Primary database, replicas, cache, search index, warehouse, logs, email provider, support tool, exports, backups.
5. Data access must go through one place that picks the connection from the tenant, with no cross-tenant joins.
6. In the owner, at checkout, inside one transaction (for example an update that only succeeds while stock is positive). The cached page is advisory.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Data Ownership, Pipelines and Change Data Capture](01-ownership-pipelines-and-change-data-capture.md) · [Caching, Consistency, Retention and Multi-Tenancy](02-caching-consistency-retention-and-tenancy.md)
