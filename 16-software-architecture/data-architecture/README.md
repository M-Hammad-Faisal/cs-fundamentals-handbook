# Data Architecture

Where each fact lives, who may change it, how copies are made, how fresh they must be, and when the data is deleted.

## Detailed lessons

- [Ownership, pipelines and change data capture](01-ownership-pipelines-and-change-data-capture.md): one owner per fact, operational and analytical data, idempotent loads and change capture
- [Caching, consistency, retention and multi-tenancy](02-caching-consistency-retention-and-tenancy.md): freshness per read, deletion that reaches every copy, and keeping customers apart

The rest of this page is the concept overview and quick reference.

## 1. The idea

Data often outlives the code that wrote it. Services get rewritten; the orders from years ago are still there. So decisions about data are among the most expensive to reverse.

Think of a town's land registry. There is **one** official record of who owns a plot. Banks and estate agents hold copies, which may be out of date. If two offices could both change ownership, nobody would know who owns anything.

```mermaid
flowchart LR
  App --> Orders[(Orders: owner)]
  Orders -->|changes| Stream
  Stream --> Cache
  Stream --> Search[(Search index)]
  Stream --> Warehouse[(Warehouse)]
```

Everything to the right of the owner is **derived**: useful, possibly stale, and rebuildable.

## 2. Ownership

| Term | Meaning |
|------|---------|
| System of record | the authoritative place for a fact |
| Derived data | a copy or calculation made from it |
| Data contract | the published shape, meaning, freshness and owner of a dataset |

One fact, one writer. Others call the owner or consume its changes.

```python
writes = [("orders", "order.status"), ("support", "order.status"), ("billing", "invoice.total")]
owners = {}
for service, fact in writes:
    owners.setdefault(fact, set()).add(service)
print({fact: sorted(s) for fact, s in owners.items() if len(s) > 1})
# {'order.status': ['orders', 'support']}
```

## 3. Operational and analytical

| | Operational | Analytical |
|---|-------------|------------|
| Serves | the running product | questions across history |
| Work | small reads and writes | large scans |
| Data | current state | history, often copied in |
| If it is down | customers notice | reports are late |

Keep them apart, and feed the analytical side through a pipeline. See [warehouses and pipelines](../../05-databases/storage-layouts-and-olap/README.md).

## 4. Moving data

| Method | Good | Weakness |
|--------|------|----------|
| Scheduled batch copy | simple, easy to re-run | stale between runs |
| Polling for newer rows | no special access | misses deletes and intermediate values |
| Change data capture | complete, ordered | exposes table shape, needs lag monitoring |
| Outbox events | you choose the event shape | extra table and relay |
| Dual write | looks easy | stores drift apart |

Loads must be safe to repeat. Upsert by key rather than append.

```python
store = {}
for attempt in range(3):
    for key, amount in [(1, 50), (2, 70)]:
        store[key] = amount
print(sum(store.values()))   # 120
```

## 5. Freshness and consistency

Ask of each read: what breaks if this is a minute old?

| Answer | Choice |
|--------|--------|
| Nothing | cache or replica |
| The writer is confused | read your writes |
| Money or stock is wrong | read and check at the owner, in a transaction |

A cache needs an expiry even when you also invalidate it. Cache mechanics are in [system design basics](../../09-interview-playbook/system-design-basics/README.md), and replica behaviour in [replication and sharding](../../11-distributed-systems/replication-sharding/README.md).

## 6. Retention

Give every dataset a period, an owner and a way to delete from **all** copies. Legal requirements vary by country and industry, so confirm the periods with someone qualified. A dataset with no rule is kept for ever by accident.

## 7. Multi-tenancy

| Model | Isolation | Cost |
|-------|-----------|------|
| Shared tables with `tenant_id` | weakest | lowest |
| Schema per tenant | middle | middle |
| Database per tenant | strongest | highest |

The tenant id comes from the signed-in session, appears in every query and cache key, and is tested with two tenants.

```python
pages = {}
pages[("acme", "summary")] = "acme figures"
print(pages.get(("zen", "summary")))   # None
```

## 8. Where you meet this

Splitting a monolith (who keeps which table?), adding search or reporting (derived copies), answering an erasure request (where are all the copies?), and signing a large customer who asks for isolation.

## 9. Common mistakes

- Sharing one database between services as an integration method.
- Letting a derived copy quietly become the only copy.
- Appending in pipelines, so retries double the numbers.
- Choosing streaming when a nightly batch would do.
- No stated freshness, so every team assumes a different one.
- Adding tenancy after the schema and caches are built.
- Forgetting backups and exports when deleting.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| Who may write a fact? | its one owning component |
| What is derived data? | a rebuildable copy of the system of record |
| How should a load behave when repeated? | the same result, for example upsert by key |
| What does polling miss? | deletes and in-between values |
| What is change data capture? | publishing every insert, update and delete in order |
| What is wrong with dual writes? | not atomic, so stores drift |
| How do you choose consistency? | per operation, by the cost of reading old data |
| What does a retention rule need? | a period, an owner and every copy listed |
| Which tenancy model isolates most? | a database per tenant |

## Sources

- [Debezium features](https://debezium.io/documentation/reference/stable/features.html): log-based capture against polling, including deletes
- [Debezium PostgreSQL connector](https://debezium.io/documentation/reference/stable/connectors/postgresql.html): reading the log, snapshot then stream
- [PostgreSQL logical decoding](https://www.postgresql.org/docs/current/logicaldecoding-explanation.html): replication slots retaining log files
- [Apache Kafka design](https://kafka.apache.org/41/design/design/): log compaction and per-partition ordering
- [SQLite CREATE TRIGGER](https://www.sqlite.org/lang_createtrigger.html): the triggers used to stand in for a log
- [Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html): publishing from an outbox table
- [Read your writes (Jepsen)](https://jepsen.io/consistency/models/read-your-writes): the guarantee
- [GDPR Article 5](https://gdpr-info.eu/art-5-gdpr/): storage limitation
- [Cryptographic erase (NIST glossary)](https://csrc.nist.gov/glossary/term/cryptographic_erase): destroying keys as a way to sanitise data
- [Multitenant SaaS patterns (Microsoft)](https://learn.microsoft.com/en-us/azure/azure-sql/database/saas-tenancy-app-design-patterns): tenancy trade-offs and noisy neighbours
- [PostgreSQL row security policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html): row-level security and who bypasses it

Back to the [part overview](../README.md).
