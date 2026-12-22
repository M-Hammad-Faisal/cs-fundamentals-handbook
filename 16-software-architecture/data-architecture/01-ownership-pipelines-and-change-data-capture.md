# Data Ownership, Pipelines and Change Data Capture

**Prerequisites:** [first SQL steps](../../05-databases/relational-sql/01-sql-first-steps.md), [idempotency, retries and sagas](../../11-distributed-systems/transactions/01-idempotency-retries-and-sagas.md). **You will learn:** how to give every fact exactly one owner, keep analytical work away from the operational database, and move changes between stores without losing or double counting them.

## 1. In plain words

A shop keeps one till book. Everyone else (accounts, the stockroom, the owner) works from copies of it. Copies are fine as long as everybody knows **which book is the real one**, how a copy gets updated, and how old it might be.

Data architecture is mostly those three answers:

| Question | Term |
|----------|------|
| Who may write this fact? | **ownership** (the system of record) |
| Who only reads a copy? | **derived data** |
| How does the copy catch up, and how late can it be? | **pipeline** and **freshness** |

## 2. One owner for every fact

When two services write the same column, nobody can say which value is right, and neither can change the table safely.

The rule: **each fact has one owning component. Others ask it, or subscribe to its changes.** The same word may still mean different things in different parts of a business; [bounded contexts](../../04-oop/domain-driven-design/02-events-and-bounded-contexts.md) deal with that.

Ownership can be checked mechanically if you list who writes what (from code review, database grants or query logs).

```python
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
```

The fix is rarely to copy harder. Pick one owner and make the other writer call it: the support tool sends "cancel this order" to the orders service instead of updating the row.

| Way for others to get the data | Freshness | Coupling | Fails when |
|--------------------------------|-----------|----------|------------|
| Call the owner's API | current | caller needs the owner up | the owner is slow or down |
| Keep a local copy fed by events | slightly behind | to the event shape | the consumer lags or misses events |
| Read the owner's tables directly | current | to the private schema | the owner changes a column |

The last row is the **shared database**. It is quick to build and hard to undo.

## 3. Operational and analytical data

**Operational** (OLTP) work serves the running product: many small reads and writes. **Analytical** (OLAP) work asks questions across history: few, large scans. [Storage layouts](../../05-databases/storage-layouts-and-olap/README.md) explains why they favour different layouts.

Architecturally, three points matter:

1. **Separate them.** A heavy report on the production database competes with customers.
2. **Treat analytical copies as derived.** You must be able to rebuild them from the source.
3. **Do not let analysts depend on private tables.** Publish an agreed shape (a **data contract**): field names, types, meaning, freshness and owner.

```python
contract = {"order_id": int, "amount_pence": int, "currency": str}

def violations(record):
    problems = [f"missing {k}" for k in contract if k not in record]
    problems += [f"{k} should be {t.__name__}" for k, t in contract.items()
                 if k in record and type(record[k]) is not t]
    return problems

print(violations({"order_id": 1, "amount_pence": 500, "currency": "GBP"}))   # []
print(violations({"order_id": 2, "amount_pence": "5.00"}))
# ['missing currency', 'amount_pence should be int']
```

Run such a check in the producer's build, so a breaking change fails there and not in someone's dashboard next morning.

## 4. Pipelines: run twice, get the same answer

A **pipeline** reads from a source, transforms, and writes to a target. It **will** be run twice: a retry, a crashed job, a manual re-run. So loading must be **idempotent**, meaning a repeat changes nothing. See [safe loading](../../05-databases/storage-layouts-and-olap/03-warehouses-star-schemas-and-pipelines.md) for the warehouse side.

```python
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

print(sum(r["amount"] for r in appended))      # 240
print(sum(r["amount"] for r in keyed.values()))  # 120
```

| Style | Runs | Good for | Watch for |
|-------|------|----------|-----------|
| Batch | on a schedule | reports, large rebuilds | stale until the next run, late records |
| Stream | continuously | fraud checks, live views | ordering, duplicates, state; see [stream processing](../../11-distributed-systems/messaging-storage/02-stream-processing-windows-watermarks-and-backpressure.md) |

Choose batch unless someone can say what a delay of an hour would cost.

## 5. Change data capture

How does a copy learn what changed? The tempting answer is to **poll** for rows whose `updated_at` or version is newer than last time. It has a blind spot: a deleted row is not there to be found, and several changes between polls look like one.

**Change data capture** (CDC) instead publishes every insert, update and delete in order. Production tools usually read the database's replication log. Here triggers stand in for the log.

```python
import json, sqlite3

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
print("source:", dict(db.execute("SELECT id, price FROM product")))
print("polled:", polled)
# source: {1: 150}
# polled: {1: 150, 2: 200}
```

Product 2 lives on in the polled copy for ever. Now consume the change log, keeping the last position (the **offset**):

```python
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
print("cdc:", replica, "offset", offset)     # cdc: {1: 150} offset 4
apply(replica, 0)                            # replay everything from the start
print("after replay:", replica)              # after replay: {1: 150}
```

Replaying is harmless because each change sets a final value or removes a key. An event such as "add 5 to stock" would not be, and then you need to remember which positions you have applied.

Two cautions:

- CDC on your business tables exposes their **private shape** to consumers. Publishing from an [outbox table](../../11-distributed-systems/transactions/01-idempotency-retries-and-sagas.md) lets you choose the event shape and keep your schema free to change.
- Writing to the database and then to the other store from application code (**dual write**) has no atomicity. One write succeeds, the other fails, and the two drift apart silently.

## 6. Rebuilding derived data

If a copy is truly derived, you can delete it and replay. That gives you a repair tool (fix the bug, rebuild) and a way to add new views later. It only works if the history, or a current snapshot plus the later changes, is still available.

```python
def rebuild(changes):
    view = {}
    for seq, op, pid, price in changes:
        view.pop(pid, None) if op == "delete" else view.__setitem__(pid, price)
    return view

log = db.execute("SELECT * FROM changes ORDER BY seq").fetchall()
print(rebuild(log) == replica)               # True
compacted = {pid: (seq, op, pid, price) for seq, op, pid, price in log}
print(len(log), len(compacted), rebuild(sorted(compacted.values())) == replica)
# 4 2 True
```

The second result shows **log compaction**: keeping only the latest entry for each key is enough to rebuild the current state, though not the history.

## 7. What changes in real systems

- Log-based CDC tools need permission to read the replication log, and a slow or stopped consumer can make the database keep log files until the disk fills. Alert on lag.
- The first load is a **snapshot**, then the stream continues from the position at which the snapshot was taken.
- Ordering is usually guaranteed only per key or per partition.
- Schemas change. Version your event shapes and apply the [compatibility rules](../evolution-and-migration/01-compatibility-and-strangler-migration.md).
- A **data catalogue**, even a plain table of dataset, owner, freshness and sensitivity, prevents most "who owns this?" searches.

## 8. Common mistakes

- Two services writing the same table.
- Treating a search index or cache as the only copy of something.
- Loads that append, so a retry doubles the totals.
- Polling by `updated_at` and never noticing deletes.
- Dual writes from application code.
- Reports that query the production database directly and break when a column is renamed.
- No named owner for a dataset other teams depend on.

## 9. Two real-world examples

Illustrative scenarios.

**A price that disagreed with itself.** A catalogue screen and a checkout each stored product prices, updated by different jobs. Customers saw one price and paid another. Making the catalogue the only writer, and feeding the checkout from its changes, removed the argument about which was right.

**The ghost products.** A search index was refreshed by polling for recently updated rows. Withdrawn products stayed searchable because they had been deleted, not updated. The team moved to change capture and also scheduled a nightly comparison of ids between source and index.

## 10. Practice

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

## 11. Check yourself

1. What is a system of record?
2. Why is a shared database hard to undo?
3. What makes a load idempotent?
4. What does polling for new versions miss?
5. Why prefer an outbox to capturing business tables directly?
6. What is wrong with writing to two stores from application code?
7. What does log compaction keep and lose?
8. What should a data contract state?

<details>
<summary>Answers</summary>

1. The one place whose value is authoritative for a fact.
2. Other teams come to rely on its private tables, so the owner cannot change them without breaking unknown readers.
3. Repeating it leaves the same result, for example upsert by key.
4. Deletes, and intermediate values between polls.
5. You choose the published shape, so your internal schema stays free to change.
6. The two writes are not atomic, so a failure between them leaves the stores different.
7. It keeps the latest value per key and loses the history.
8. Fields, types, meaning, freshness and owner.

</details>

[Back to Software Architecture](../README.md)
