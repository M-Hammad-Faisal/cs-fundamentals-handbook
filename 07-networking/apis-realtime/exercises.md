# APIs and Real-Time Communication: Exercises

These problems go with the [APIs and Real-Time Communication lesson](README.md). Try each one before opening its solution.

## Problems

1. **Cursor pagination.** Write `paginate(items, limit, after_id=None)` for a list of dicts sorted by `id`. It returns `(page, next_cursor)`, where `next_cursor` is the id to pass as `after_id` for the next page, or `None` on the last page. Why is this more reliable than `?page=3` when items are being added?
2. **Validate a request body.** Write `validate_user(body)` returning a list of error strings for a `POST /users` body that must contain `name` (non-empty string, at most 50 characters) and `age` (integer between 0 and 150). An empty list means valid.
3. **ETags.** Write `etag_for(obj)` (a SHA-256 of the canonical JSON) and `respond(obj, if_none_match)` returning `(304, None)` when the client's tag still matches and `(200, obj)` otherwise.
4. **Idempotency keys.** Write a decorator `idempotent` so that calling `create_order(key, ...)` twice with the same key runs the function once and returns the saved result the second time.
5. **WebSocket handshake.** Compute `Sec-WebSocket-Accept` for the client key `dGhlIHNhbXBsZSBub25jZQ==` (the example in RFC 6455) and check it is `s3pPLMBiTxaQ9kYGzzhZRbK+xOo=`.
6. **WebSocket frames.** Decode a masked client text frame (bytes `81 85 37 fa 21 3d 7f 9f 4d 51 58`, also from the RFC) and encode an unmasked server text frame for the word `Hello`.
7. **Server-Sent Events.** Write `format_sse(event, data)` that builds one SSE message and `parse_sse(text)` that turns a stream of such messages back into `(event, data)` pairs.
8. **Choose the transport.** For each scenario choose polling, SSE, WebSocket or a webhook, and say why: (a) a stock ticker in a browser, (b) a multiplayer game's player positions, (c) Stripe telling your server a payment succeeded, (d) a build page showing job progress, (e) a dashboard refreshing once a minute.
9. **Replay protection.** A webhook receiver verifies an HMAC signature. Explain how an attacker could replay a valid captured request and how a timestamp and a tolerance window prevent it. Implement `verify_webhook(secret, timestamp, body, signature, now, tolerance=300)`.

<details>
<summary>Solutions</summary>

**1.**
```python
def paginate(items, limit, after_id=None):
    start = 0
    if after_id is not None:
        start = next((i + 1 for i, item in enumerate(items) if item["id"] == after_id), len(items))
    page = items[start:start + limit]
    has_more = start + limit < len(items)
    return page, (page[-1]["id"] if page and has_more else None)

items = [{"id": i} for i in range(1, 8)]
page1, cursor = paginate(items, 3)
page2, cursor2 = paginate(items, 3, cursor)
page3, cursor3 = paginate(items, 3, cursor2)
print([i["id"] for i in page1], cursor, [i["id"] for i in page2], cursor2, [i["id"] for i in page3], cursor3)
# [1, 2, 3] 3 [4, 5, 6] 6 [7] None
```
A cursor names a *position in the data*, so a new item inserted at the front does not shift later pages (offset pagination would repeat or skip items), and a database can answer it with `WHERE id > :after ORDER BY id LIMIT n` using the index, in constant time even for deep pages.

**2.**
```python
def validate_user(body):
    errors = []
    name, age = body.get("name"), body.get("age")
    if not isinstance(name, str) or not name.strip():
        errors.append("name: required, non-empty string")
    elif len(name) > 50:
        errors.append("name: at most 50 characters")
    if not isinstance(age, int) or isinstance(age, bool):
        errors.append("age: required integer")
    elif not 0 <= age <= 150:
        errors.append("age: must be between 0 and 150")
    return errors

print(validate_user({"name": "Ada", "age": 36}), validate_user({"name": "", "age": 200}), validate_user({"age": True}))
# [] ['name: required, non-empty string', 'age: must be between 0 and 150'] ['name: required, non-empty string', 'age: required integer']
```
(`bool` is a subclass of `int` in Python, so `True` must be rejected explicitly.) Return a `422` with all the errors at once, not just the first.

**3.**
```python
import hashlib, json

def etag_for(obj):
    canonical = json.dumps(obj, sort_keys=True, separators=(",", ":")).encode()
    return '"' + hashlib.sha256(canonical).hexdigest()[:16] + '"'

def respond(obj, if_none_match=None):
    if if_none_match == etag_for(obj):
        return 304, None                                  # the client's cached copy is still valid: send no body
    return 200, obj

doc = {"id": 1, "name": "Ada"}
tag = etag_for(doc)
print(respond(doc)[0], respond(doc, tag)[0], respond({"id": 1, "name": "Ada L."}, tag)[0])
# 200 304 200
```

**4.**
```python
import functools

def idempotent(fn):
    saved = {}
    @functools.wraps(fn)
    def wrapper(key, *args, **kwargs):
        if key not in saved:
            saved[key] = fn(*args, **kwargs)
        return saved[key]
    return wrapper

created = []
@idempotent
def create_order(item):
    created.append(item)
    return {"order_id": len(created), "item": item}

print(create_order("k1", "pen"), create_order("k1", "pen"), len(created))
# {'order_id': 1, 'item': 'pen'} {'order_id': 1, 'item': 'pen'} 1
```
In production the saved results live in a database with a unique constraint on the key, written in the same transaction as the order.

**5.**
```python
import base64, hashlib

GUID = "258EAFA5-E914-47DA-95CA-C5AB0DC85B11"             # a fixed constant from RFC 6455
def accept_key(client_key):
    return base64.b64encode(hashlib.sha1((client_key + GUID).encode()).digest()).decode()

print(accept_key("dGhlIHNhbXBsZSBub25jZQ=="))
# s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```
(SHA-1 is used here only as a handshake checksum, not for security.)

**6.**
```python
def decode_frame(data):
    opcode = data[0] & 0x0F
    masked = data[1] & 0x80
    length = data[1] & 0x7F                                # lengths above 125 use extra bytes (not handled here)
    pos = 2
    mask = data[pos:pos + 4] if masked else None
    if masked:
        pos += 4
    payload = data[pos:pos + length]
    if masked:
        payload = bytes(b ^ mask[i % 4] for i, b in enumerate(payload))
    return opcode, payload.decode()

def encode_text_frame(text):
    payload = text.encode()
    return bytes([0x81, len(payload)]) + payload            # FIN + text opcode, unmasked (servers never mask)

print(decode_frame(bytes.fromhex("81 85 37 fa 21 3d 7f 9f 4d 51 58")), encode_text_frame("Hello").hex(" "))
# (1, 'Hello') 81 05 48 65 6c 6c 6f
```
Clients must mask their frames (to prevent cache poisoning by intermediaries); servers must not.

**7.**
```python
def format_sse(event, data):
    lines = "".join(f"data: {line}\n" for line in str(data).split("\n"))
    return f"event: {event}\n{lines}\n"

def parse_sse(text):
    events = []
    for block in text.strip("\n").split("\n\n"):
        event, data = "message", []
        for line in block.split("\n"):
            if line.startswith("event: "):
                event = line[7:]
            elif line.startswith("data: "):
                data.append(line[6:])
        events.append((event, "\n".join(data)))
    return events

stream = format_sse("price", '{"sym": "ABC", "px": 10.5}') + format_sse("alert", "line one\nline two")
print(parse_sse(stream))
# [('price', '{"sym": "ABC", "px": 10.5}'), ('alert', 'line one\nline two')]
```

**8.** (a) **SSE** (one-way server to browser, auto-reconnect, works through proxies); WebSocket also works but is more than needed. (b) **WebSocket** (two-way, low latency, many small messages). (c) **Webhook** (server-to-server notification; verify the signature). (d) **SSE** (one-way progress updates); polling every few seconds is the simplest fallback. (e) **Polling** (the update rate is low and a held-open connection is not worth it).

**9.**
```python
import hashlib, hmac

def sign(secret, timestamp, body):
    return hmac.new(secret, f"{timestamp}.".encode() + body, hashlib.sha256).hexdigest()

def verify_webhook(secret, timestamp, body, signature, now, tolerance=300):
    if abs(now - timestamp) > tolerance:
        return False                                          # too old (or from the future): possible replay
    return hmac.compare_digest(sign(secret, timestamp, body), signature)

secret, body = b"whsec", b'{"event": "paid"}'
sig = sign(secret, 1000, body)
print(verify_webhook(secret, 1000, body, sig, now=1100), verify_webhook(secret, 1000, body, sig, now=5000), verify_webhook(secret, 1000, b'{"event": "refund"}', sig, now=1100))
# True False False
```
A captured request carries a valid signature forever unless the signature covers a **timestamp** that the receiver checks; the attacker cannot change the timestamp without invalidating the signature. For stricter protection also remember recent **event ids** and reject repeats.

</details>

### API Contracts That Survive Real Use

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import sqlite3
import base64, hashlib, hmac, json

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
while cursor:
    titles, cursor = cursor_page(cursor)
    print(titles)
# ['d', 'c']
# ['b', 'a']

_, cursor = cursor_page()
try:
    decode_cursor("x" + cursor)
except ValueError as problem:
    print(problem)                                        # bad cursor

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

def slow_charge(body):
    print(store.run(10, "shop", "k2", body, charge))           # (409, 'still processing')
    return charge(body)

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
# ['removed response field name', 'changed type of price', 'newly required request field currency']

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
```

</details>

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

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [REST APIs, Server-Sent Events and WebSockets](01-rest-apis-and-websockets-lab.md) · [API Contracts That Survive Real Use](02-api-design-in-depth.md)
