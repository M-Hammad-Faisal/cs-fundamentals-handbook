# Caching, Consistency, Retention and Multi-Tenancy

**Prerequisites:** [ownership, pipelines and change data capture](01-ownership-pipelines-and-change-data-capture.md), [consistency models](../../11-distributed-systems/foundations/02-consistency-models-cap-and-hybrid-clocks.md). **You will learn:** how to decide how fresh each read must be, how long data lives, and how to keep one customer's data away from another's.

## 1. In plain words

Four decisions are cheap to make at the start and expensive to change later:

| Decision | The question |
|----------|--------------|
| Caching | May this read be a little old? |
| Consistency | Who must see a write, and how soon? |
| Retention | When must this data stop existing? |
| Tenancy | How are different customers kept apart? |

Think of a library. A printed catalogue is a cache (quick, slightly out of date). The librarian's own desk record is consistent. Old loan slips get shredded on schedule. And no reader may see another reader's borrowing history.

## 2. Caching is a data decision

A cache is a **derived copy**, so the question is not only speed. It is: **how wrong may it be, and for how long?** The failure modes (stampede, avalanche, penetration) are covered in [caching failure modes](../../09-interview-playbook/system-design-basics/03-caching-failure-modes-and-reliability.md).

With a **time to live** (TTL), the copy expires on its own. Deleting the entry when the data changes (**invalidation**) is fresher but must reach every copy.

```python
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
```

The last line looks ideal, but it assumes the invalidation is never lost. Keep a TTL as a backstop so a missed message does not leave a wrong value for ever.

| Read | Reasonable choice |
|------|-------------------|
| product description | long TTL |
| stock shown on a listing | short TTL; check again at checkout |
| account balance before spending | read the owner, no cache |
| permissions | very short TTL plus invalidation; decide what happens if the check fails |

## 3. Choose consistency per operation

Do not pick one level for the whole system. Ask for each operation what goes wrong if it reads old data.

| Need | Meaning | Typical way |
|------|---------|-------------|
| Strong | every read after a write sees it | read from the primary, or a consensus store |
| Read your writes | you see your own change | route the writer to the primary for a while, or compare versions |
| Eventual | copies agree in the end | replicas, events, caches |

[Replication and sharding](../../11-distributed-systems/replication-sharding/README.md) explains replica lag. Here is the version trick for **read your writes**: remember the version you wrote, and accept a replica only if it has caught up.

```python
primary = {"version": 0, "name": "Asha"}
replica = dict(primary)

def write(name):
    primary.update(version=primary["version"] + 1, name=name)
    return primary["version"]

def read(min_version=0):
    source = replica if replica["version"] >= min_version else primary
    return source["name"], "replica" if source is replica else "primary"

mine = write("Asha K")          # the replica has not caught up yet
print(read())                   # ('Asha', 'replica')
print(read(min_version=mine))   # ('Asha K', 'primary')
replica.update(primary)
print(read(min_version=mine))   # ('Asha K', 'replica')
```

Invariants such as "stock never goes below zero" belong **inside one owner and one transaction**. Across services you get sagas and compensation instead: see [transactions across services](../../11-distributed-systems/transactions/README.md).

## 4. Retention and deletion

Every dataset needs an answer to "when do we delete it?". Keeping everything costs money and increases what a breach can expose, and privacy laws such as the GDPR limit keeping personal data longer than needed. Which periods apply is a legal question; the architect's job is to make the chosen rule **executable**.

```python
from datetime import date, timedelta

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
```

(The periods are made up.) `NO POLICY` should fail a check, not silently mean "keep for ever".

Deleting is harder than inserting, because copies are everywhere: replicas, caches, search indexes, warehouses, exports, backups. Keep a list of them. One technique for backups and logs you cannot rewrite is **crypto-shredding**: encrypt each person's data with its own key and destroy the key.

```python
import hashlib

def xor(key, data):                      # teaching toy only: NOT real encryption
    stream = hashlib.sha256(key).digest()
    return bytes(a ^ stream[i % 32] for i, a in enumerate(data))

keys = {"u1": b"key-one", "u2": b"key-two"}
backup = {u: xor(k, f"email of {u}".encode()) for u, k in keys.items()}
print(xor(keys["u1"], backup["u1"]).decode())    # email of u1
del keys["u1"]
print("u1" in keys, len(backup["u1"]))           # False 11
```

The bytes are still in the backup but can no longer be read, provided the key itself was not backed up somewhere else. Use a vetted library and a key management service; see [authenticated encryption](../../10-security/authenticated-encryption/README.md).

## 5. Multi-tenancy

A **tenant** is one customer organisation sharing your system with others.

| Model | How | Isolation | Cost per tenant | Schema change |
|-------|-----|-----------|-----------------|---------------|
| Shared tables | a `tenant_id` column | weakest: relies on every query | lowest | once |
| Schema per tenant | same server, separate tables | middle | middle | once per schema |
| Database per tenant | separate databases | strongest | highest | once per database |

Mixing is common: most tenants share, a few large or regulated ones are separate. In the shared model, one forgotten `WHERE` is a data leak.

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE doc (tenant_id TEXT, id INTEGER, title TEXT, PRIMARY KEY (tenant_id, id))")
db.executemany("INSERT INTO doc VALUES (?, ?, ?)",
               [("acme", 1, "plan"), ("zen", 1, "salaries"), ("acme", 2, "notes")])

print([r[0] for r in db.execute("SELECT title FROM doc WHERE id = 1 ORDER BY tenant_id")])
# ['plan', 'salaries']

class TenantDocs:
    def __init__(self, db, tenant_id):
        self.db, self.tenant_id = db, tenant_id

    def titles(self):
        rows = self.db.execute("SELECT title FROM doc WHERE tenant_id = ? ORDER BY id", (self.tenant_id,))
        return [r[0] for r in rows]

print(TenantDocs(db, "acme").titles())     # ['plan', 'notes']
print(TenantDocs(db, "zen").titles())      # ['salaries']
```

The tenant comes from the **authenticated session**, never from a request parameter the caller can edit. Where the database supports **row-level security**, enforce the rule there too, so a bug in one query is not enough to leak. Check which roles skip it: in PostgreSQL, superusers and roles with `BYPASSRLS` always do, and table owners do unless the table forces it.

Tenancy also touches: cache keys (include the tenant), search filters, file paths, background jobs, logs, and **noisy neighbours**, where one tenant's load slows the rest. Quotas and per-tenant metrics handle the last.

```python
from collections import Counter

requests = ["zen"] * 2 + ["acme"] * 9 + ["kite"] * 1
quota, seen, refused = 5, Counter(), Counter()
for tenant in requests:
    seen[tenant] += 1
    if seen[tenant] > quota:
        refused[tenant] += 1
print(dict(refused))       # {'acme': 4}
```

## 6. What changes in real systems

- Write these choices down as [decision records](../views-and-decision-records/README.md): the reason matters more than the choice.
- Test tenant isolation automatically: create two tenants and assert that neither can reach the other's ids through any endpoint.
- Plan moving a tenant between models early; a `tenant_id` on every row makes export possible.
- Deletion needs a verification step: query each copy afterwards.

## 7. Common mistakes

- Caching permissions or balances without saying how old they may be.
- Invalidation with no TTL behind it.
- One consistency setting for every operation.
- Cache keys without the tenant id, so one customer is served another's page.
- Deleting from the main database and forgetting indexes, exports and backups.
- Data with no retention rule.
- Taking the tenant id from the request body.

## 8. Two real-world examples

Illustrative scenarios.

**The leaked dashboard.** A cache was keyed by report name only. The first tenant to open "monthly-summary" filled it, and the next saw those figures. The key became tenant plus report plus permissions version, with a test for two tenants.

**Delete that did not delete.** A user's account was removed, yet their name kept appearing in search suggestions. The index was fed by inserts and updates only. Adding delete events and a periodic comparison fixed it, and the list of copies went into the deletion runbook.

## 9. Practice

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

## 10. Check yourself

1. What is the difference between TTL and invalidation?
2. Why keep a TTL even with invalidation?
3. What does read your writes promise?
4. Where should a "never below zero" rule live?
5. Why is deletion harder than insertion?
6. What is crypto-shredding?
7. Name the three tenancy models in order of isolation.
8. Where must the tenant id come from?

<details>
<summary>Answers</summary>

1. TTL expires the copy by age; invalidation removes it because the source changed.
2. An invalidation message can be lost, and the TTL bounds the damage.
3. A writer sees their own change on later reads.
4. Inside one owning component and one transaction.
5. Copies exist in many places, including ones you cannot easily rewrite.
6. Destroying the key so encrypted data can no longer be read.
7. Shared tables, schema per tenant, database per tenant.
8. The authenticated session.

</details>

[Back to Software Architecture](../README.md)
