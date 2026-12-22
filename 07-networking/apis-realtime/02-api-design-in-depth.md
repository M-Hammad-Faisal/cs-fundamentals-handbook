# API Contracts That Survive Real Use: Cursors, Retries, Versions, Limits and Webhooks

**Prerequisites:** [REST APIs, SSE and WebSockets lab](01-rest-apis-and-websockets-lab.md) (resources, status codes, idempotency keys, offset versus cursor), [idempotency, retries and sagas](../../11-distributed-systems/transactions/01-idempotency-retries-and-sagas.md), [load balancing and resilience](../load-balancing-cdn/01-load-balancing-and-resilience-lab.md) (token bucket, backoff). **You will learn:** why offset pagination skips and repeats rows and how an **opaque cursor** fixes it; what a **production idempotency key** must handle beyond "remember the response"; how to change an API **without breaking clients**; how a **rate limit** looks as a contract; and how to send and receive **signed webhooks**.

## 1. In plain words

An API is a **promise** between two programs written by people who may never meet. Lesson 1 built the happy path. This lesson is about what happens when the list changes while you read it, when a reply is lost, when you need to add a field, when a client is too eager, and when **you** must call **them**.

Everyday analogy: a bookmark beats a page number. If someone inserts pages at the front of a book, "page 30" now shows different text, but a bookmark is still next to the sentence you stopped at.

## 2. Offset pagination goes wrong when data changes

A news feed, newest first, two items per page. A new post arrives between your two requests.

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE posts (id INTEGER PRIMARY KEY, created INTEGER, title TEXT)")
db.executemany("INSERT INTO posts VALUES (?, ?, ?)",
               [(1, 100, "a"), (2, 200, "b"), (3, 200, "c"), (4, 300, "d"), (5, 400, "e")])

def offset_page(page, size=2):
    rows = db.execute("SELECT title FROM posts ORDER BY created DESC, id DESC LIMIT ? OFFSET ?",
                      (size, (page - 1) * size))
    return [r[0] for r in rows]

first = offset_page(1)
db.execute("INSERT INTO posts VALUES (6, 500, 'f')")      # someone posts
second = offset_page(2)
print(first, second)                                       # ['e', 'd'] ['d', 'c']
```

`d` appears **twice**: everything shifted down by one. A deletion causes the opposite, a silently **skipped** row, which is worse because nobody notices. Offsets also get slower with depth, because the database must walk past all the skipped rows.

## 3. Cursor pagination, done properly

Ask for "items after the last one I saw" instead of "page N". Three details matter:

1. The sort order must be **unique**. Two posts can share a timestamp, so add the id as a tie-breaker.
2. The cursor should be **opaque**: the client passes it back untouched, so you can change its contents later.
3. The cursor should be **tamper-evident**, so a client cannot invent positions.

```python
import base64, hashlib, hmac, json

SECRET = b"server-side-secret-from-config"

def encode_cursor(created, post_id):
    body = base64.urlsafe_b64encode(json.dumps([created, post_id]).encode()).decode()
    tag = hmac.new(SECRET, body.encode(), hashlib.sha256).hexdigest()[:16]
    return body + "." + tag

def decode_cursor(cursor):
    body, _, tag = cursor.partition(".")
    good = hmac.new(SECRET, body.encode(), hashlib.sha256).hexdigest()[:16]
    if not hmac.compare_digest(tag, good):
        raise ValueError("bad cursor")
    return json.loads(base64.urlsafe_b64decode(body))

FIRST_PAGE = "SELECT created, id, title FROM posts ORDER BY created DESC, id DESC LIMIT ?"
NEXT_PAGE = ("SELECT created, id, title FROM posts WHERE (created, id) < (?, ?) "
             "ORDER BY created DESC, id DESC LIMIT ?")

def cursor_page(cursor=None, size=2):
    if cursor:
        rows = db.execute(NEXT_PAGE, (*decode_cursor(cursor), size + 1)).fetchall()
    else:
        rows = db.execute(FIRST_PAGE, (size + 1,)).fetchall()
    page, more = rows[:size], len(rows) > size          # fetch one extra to know whether more exist
    next_cursor = encode_cursor(page[-1][0], page[-1][1]) if more else None
    return [r[2] for r in page], next_cursor

titles, cursor = cursor_page()
db.execute("INSERT INTO posts VALUES (7, 600, 'g')")       # someone posts mid-scroll
print(titles)                                             # ['f', 'e']
while cursor:
    titles, cursor = cursor_page(cursor)
    print(titles)
# ['d', 'c']
# ['b', 'a']
```

No repeats and no gaps, although a row was inserted while we were reading. `c` and `b` share `created=200`, and the id decided their order. A forged cursor is refused:

```python
_, cursor = cursor_page()
try:
    decode_cursor("x" + cursor)
except ValueError as problem:
    print(problem)                                        # bad cursor
```

The price: you cannot jump to "page 40", and each new sort order needs its own cursor shape and a matching index (here on `(created, id)`, see [indexes](../../05-databases/indexes-query-plans/01-indexes-lab.md)). A signature makes a cursor hard to **alter**, not secret: anyone can base64-decode it.

## 4. Idempotency keys: the cases the simple version misses

Lesson 1 stored the response under the key. A real service must also answer:

| Situation | Sensible answer |
|-----------|-----------------|
| Same key, **different body** | refuse (`422`): the client has a bug |
| Same key while the first is **still running** | `409`, ask to retry later |
| Same key after it finished | replay the stored response |
| The first attempt **failed before doing anything** | release the key so a retry can run |
| Key is very old | expire it (document how long) |

Keys must also be scoped **per client**, so one customer's `order-1` cannot collide with another's.

```python
class IdempotencyStore:
    def __init__(self, ttl=86400):
        self.ttl, self.records = ttl, {}

    def run(self, now, client, key, body, action):
        fingerprint = hashlib.sha256(json.dumps(body, sort_keys=True).encode()).hexdigest()
        record = self.records.get((client, key))
        if record and now - record["at"] > self.ttl:
            record = None
        if record:
            if record["fingerprint"] != fingerprint:
                return 422, "key reused with a different request"
            if record["response"] is None:
                return 409, "still processing"
            return record["response"]
        self.records[(client, key)] = {"at": now, "fingerprint": fingerprint, "response": None}
        try:
            response = action(body)
        except Exception:
            del self.records[(client, key)]
            raise
        self.records[(client, key)]["response"] = response
        return response

charges = []
def charge(body):
    charges.append(body["amount"])
    return 201, "charge-" + str(len(charges))

store = IdempotencyStore()
print(store.run(0, "shop", "k1", {"amount": 50}, charge))      # (201, 'charge-1')
print(store.run(5, "shop", "k1", {"amount": 50}, charge))      # (201, 'charge-1')
print(store.run(6, "shop", "k1", {"amount": 99}, charge))      # (422, 'key reused with a different request')
print(store.run(7, "other", "k1", {"amount": 99}, charge))     # (201, 'charge-2')
print(len(charges))                                            # 2
```

Simulate the in-flight case by sending the retry **from inside** the first call:

```python
def slow_charge(body):
    print(store.run(10, "shop", "k2", body, charge))           # (409, 'still processing')
    return charge(body)

print(store.run(10, "shop", "k2", {"amount": 5}, slow_charge)) # (201, 'charge-3')
```

In a real system the "insert the record if absent" step must be **atomic** (a unique constraint or `SET NX`), and the business change and the stored response should be committed in **one transaction**. If the process dies after charging an external provider but before saving, you need the provider's own idempotency key; that case is the subject of the [retries and sagas lesson](../../11-distributed-systems/transactions/01-idempotency-retries-and-sagas.md).

## 5. Changing an API without breaking clients

The rule: a change is safe if every **existing** client still works without modification.

| Change | Safe? | Why |
|--------|-------|-----|
| Add an optional response field | yes, if clients ignore unknown fields | tolerant readers |
| Add an optional request field | yes | old requests still valid |
| Remove or rename a field | **no** | readers break |
| Change a field's type (`"5"` to `5`) | **no** | parsers break |
| Make an optional request field required | **no** | old requests rejected |
| Add a new enum value | **risky** | clients with a closed `match` break |
| Change default sort or page size | **risky** | behaviour changes silently |

You can check removals, type changes and new required fields mechanically by comparing two descriptions of the API:

```python
def breaking_changes(old, new):
    problems = []
    for name, kind in old["response"].items():
        if name not in new["response"]:
            problems.append("removed response field " + name)
        elif new["response"][name] != kind:
            problems.append("changed type of " + name)
    for name in sorted(set(new["required"]) - set(old["required"])):
        problems.append("newly required request field " + name)
    return problems

v1 = {"response": {"id": "int", "name": "str", "price": "str"}, "required": ["name"]}
v1_1 = {"response": {"id": "int", "name": "str", "price": "str", "currency": "str"}, "required": ["name"]}
v2 = {"response": {"id": "int", "title": "str", "price": "int"}, "required": ["name", "currency"]}
print(breaking_changes(v1, v1_1))        # []
print(breaking_changes(v1, v2))
# ['removed response field name', 'changed type of price', 'newly required request field currency']
```

For a breaking change, run **both versions** for a while: `/v2/...` in the path (easy to see and route) or a version header (keeps URLs stable, harder to test by hand). Announce a date, measure who still calls the old one, and only then remove it. The `Sunset` response header (RFC 8594) can announce the date in a machine-readable way.

## 6. Rate limits as a contract

[The load balancing lesson](../load-balancing-cdn/01-load-balancing-and-resilience-lab.md) built the token bucket. Here is the trap in the simplest alternative, a **fixed window** counter, and a cheap fix.

```python
class FixedWindow:
    def __init__(self, limit, window):
        self.limit, self.window, self.counts = limit, window, {}

    def allow(self, now):
        slot = int(now // self.window)
        if self.counts.get(slot, 0) >= self.limit:
            return False
        self.counts[slot] = self.counts.get(slot, 0) + 1
        return True

class SlidingCounter(FixedWindow):
    def allow(self, now):
        slot = int(now // self.window)
        overlap = 1 - (now % self.window) / self.window       # share of the previous window still in view
        estimate = self.counts.get(slot - 1, 0) * overlap + self.counts.get(slot, 0)
        if estimate + 1 > self.limit:
            return False
        self.counts[slot] = self.counts.get(slot, 0) + 1
        return True

def burst(limiter):
    return sum(limiter.allow(59.9) for _ in range(100)) + sum(limiter.allow(60.1) for _ in range(100))

print(burst(FixedWindow(100, 60)), burst(SlidingCounter(100, 60)))   # 200 100
```

A "100 per minute" fixed window let **200** requests through in 0.2 seconds. The sliding counter weighs the previous window by how much of it is still within the last minute; it is an approximation that stores only two numbers per client (this short version never deletes old ones).

The contract matters as much as the algorithm. Reply `429` with `Retry-After`, and ideally tell clients how much budget remains (header names vary between APIs). The client should **obey** the header:

```python
def call_with_limit(send, max_attempts=4):
    clock = 0
    for attempt in range(1, max_attempts + 1):
        status, headers = send(clock)
        if status != 429:
            return status, attempt, clock
        clock += int(headers.get("Retry-After", 2 ** attempt))   # sleep here in real code
    return status, max_attempts, clock

def server(clock):
    return (200, {}) if clock >= 30 else (429, {"Retry-After": "30"})

print(call_with_limit(server))                                   # (200, 2, 30)
```

Real clients add random **jitter** to the wait, so that thousands of them do not return in the same instant.

## 7. Webhooks: when your server calls theirs

A **webhook** is an HTTP `POST` you send to a URL the customer registered. Because anyone can post to that URL, the receiver must verify three things: **who** sent it (an HMAC over the body with a shared secret), **when** (a timestamp inside the signed data, to limit replays) and **whether it was already handled** (an event id).

```python
def sign(secret, timestamp, body):
    return hmac.new(secret, str(timestamp).encode() + b"." + body, hashlib.sha256).hexdigest()

class Receiver:
    def __init__(self, secret, tolerance=300):
        self.secret, self.tolerance, self.seen = secret, tolerance, set()

    def handle(self, now, timestamp, signature, body):
        if not hmac.compare_digest(signature, sign(self.secret, timestamp, body)):
            return 401
        if abs(now - timestamp) > self.tolerance:
            return 400
        event_id = json.loads(body)["id"]
        if event_id in self.seen:
            return 200                       # already processed: acknowledge, do nothing
        self.seen.add(event_id)
        return 202

receiver = Receiver(b"whsec-demo")
body = b'{"id": "evt_1", "type": "payment.succeeded"}'
good = sign(b"whsec-demo", 1000, body)
print(receiver.handle(1002, 1000, good, body))                       # 202
print(receiver.handle(1010, 1000, good, body))                       # 200
print(receiver.handle(1002, 1000, good, body + b" "))                # 401
print(receiver.handle(9000, 1000, good, body))                       # 400
```

Verify the **raw bytes** you received: parsing and re-serialising JSON can change them and break the signature. On the sending side, plan for delivery **at least once**: retry with backoff until a `2xx`, give up after a while into a dead-letter list, and do not promise ordering. On the receiving side, reply quickly and do the slow work from a queue.

## 8. What changes in real systems

- API gateways often provide rate limiting, authentication and versioned routing, so services need not.
- Limiters and idempotency records live in a **shared store** when there are several servers.
- An **OpenAPI** description lets a CI (continuous integration) job detect breaking changes before release.
- Page size has a server-enforced maximum, whatever the client asks for.
- If you register customer URLs for webhooks, validate them: otherwise a customer can point your server at internal addresses (**SSRF**, server-side request forgery, see [web vulnerabilities](../../10-security/web-vulnerabilities/01-owasp-top-ten-in-python.md)).

## 9. Common mistakes

- Cursor pagination on a non-unique sort key, so rows are skipped at page edges.
- Letting clients build or parse cursors, which freezes your internal format.
- Checking the idempotency key and then writing it in two separate steps.
- Calling a change "backwards compatible" without asking how strict the clients' parsers are.
- Returning `429` with no hint of when to come back.
- Comparing signatures with `==` instead of `hmac.compare_digest`.
- Treating webhooks as delivered exactly once and in order.

## 10. Two real-world examples

**Example 1: An export job that loses records.** A nightly script walks a customer list with `?page=N`. While it runs, staff delete duplicate accounts, so later rows shift up and a handful are never exported. Nothing errors. Switching to cursor pagination ordered by `(created, id)` closes the gap.

**Example 2: An order confirmed twice.** A shop receives "payment succeeded" webhooks. Its handler sends an email, then crashes before replying. The provider retries, and the customer gets two emails. Recording the event id in the same transaction as queuing the email makes the retry harmless.

## 11. Practice

1. With the five original posts and two per page, a post on page 1 is deleted before page 2 is fetched by offset. What happens?
2. Why does `cursor_page` ask for `size + 1` rows?
3. A client retries with the same key after `action` raised an exception. What does `IdempotencyStore` do, and when would that behaviour be wrong?
4. Is adding the enum value `"refunded"` to a response a safe change?
5. With `SlidingCounter(100, 60)`, 100 requests arrive at time 30. How many of another 100 are allowed at time 90?
6. A webhook receiver verifies the signature but not the timestamp or event id. What can an attacker who captured one request do?

<details>
<summary>Solutions</summary>

1. Every later row moves up one place, so the first row that should have been on page 2 is now on page 1 and is **never shown**.
2. The extra row only answers "is there another page?", so the last page returns no cursor without a separate count query.
3. It removes the record, so the retry runs the action again. That is wrong if the action had **partly** succeeded (for example, the money moved and then the code raised); then you need the downstream call to be idempotent too.
4. Not necessarily: a client that handles a fixed list and fails on unknown values will break. Document from the start that new values may appear.
5. ```python
   limiter = SlidingCounter(100, 60)
   for _ in range(100):
       limiter.allow(30)
   print(sum(limiter.allow(90) for _ in range(100)))    # 50
   ```
   At time 90 half of the previous window is still in view, so it counts as 50.
6. Replay it as often as they like, so the event is processed repeatedly (for example, goods shipped again).

</details>

## 12. Check yourself

1. How can offset pagination show the same item twice?
2. What two properties should a cursor have?
3. What should happen if an idempotency key is reused with a different body?
4. Why must the check-and-record step be atomic?
5. Name one safe change and one breaking change to a response.
6. What is the weakness of a fixed window limiter?
7. Which three checks should a webhook receiver make?

<details>
<summary>Answers</summary>

1. An insert before your position shifts rows down, so the next offset includes one you have seen.
2. Opaque to the client and tamper-evident (and built from a unique sort key).
3. Reject it: it is a different request wearing the same label.
4. Otherwise two concurrent requests can both see "not present" and both run.
5. Safe: adding an optional field. Breaking: removing, renaming or retyping one.
6. It allows up to twice the limit across a window boundary.
7. The signature, the timestamp's freshness and whether the event id was already processed.

</details>

[Back to Networking](../README.md)
