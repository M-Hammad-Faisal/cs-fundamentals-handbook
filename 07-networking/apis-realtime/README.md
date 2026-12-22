# APIs and Real-Time Communication

How programs expose services to each other over HTTP, and how servers push live data to clients.

## Detailed lessons

- [REST APIs, SSE and WebSockets lab](01-rest-apis-and-websockets-lab.md): REST design rules, a complete CRUD API with pagination, validation, idempotency keys and ETags, Server-Sent Events, and the WebSocket handshake and frame format implemented by hand
- [API contracts that survive real use](02-api-design-in-depth.md): cursor pagination, production idempotency, compatible changes, rate limits and signed webhooks

The rest of this page is the concept overview and quick reference.

## 1. What an API is

An **API** is the menu of a service. A diner does not walk into the kitchen: they order from a list, in an agreed form, and get an agreed kind of result. The kitchen can be rebuilt without anyone noticing, as long as the menu keeps its promise.

A **web API** takes orders over HTTP. Because it reuses HTTP's methods, status codes and headers, browsers, proxies, caches and tools already understand much of it.

## 2. REST: nouns in the URL, verbs in the method

| Method | Meaning on `/books/42` | Safe to repeat? |
|--------|------------------------|-----------------|
| `GET` | read it | yes, changes nothing |
| `PUT` | replace it | yes, same end state |
| `PATCH` | change part of it | depends on the change |
| `DELETE` | remove it | yes, same end state |
| `POST` (on `/books`) | create a new one | **no** |

"Safe to repeat" is called **idempotent**: doing it twice leaves the same state as doing it once.

A tiny router shows the idea, with no server at all:

```python
books = {42: "Dune"}

def handle(method, path):
    parts = path.strip("/").split("/")
    if parts[0] != "books":
        return 404, None
    if method == "GET" and len(parts) == 1:
        return 200, sorted(books.values())
    if len(parts) != 2 or int(parts[1]) not in books:
        return 404, None
    if method == "GET":
        return 200, books[int(parts[1])]
    if method == "DELETE":
        del books[int(parts[1])]
        return 204, None
    return 405, None

print(handle("GET", "/books/42"))      # (200, 'Dune')
print(handle("POST", "/books/42"))     # (405, None)
print(handle("DELETE", "/books/42"))   # (204, None)
print(handle("DELETE", "/books/42"))   # (404, None)
```

The second delete answers differently, yet the **state** is the same as after the first. Idempotency is about state, not about identical replies.

## 3. Status codes to know

| Code | Meaning | Who should act |
|------|---------|----------------|
| 200 / 201 / 204 | fine / created / fine with no body | nobody |
| 400 / 422 | malformed / invalid data | client, fix the request |
| 401 / 403 | not identified / not allowed | client |
| 404 / 409 / 412 | missing / conflicts / precondition failed | client |
| 429 | too many requests | client, wait |
| 500 / 503 | server bug / temporarily unavailable | server (client may retry with care) |

## 4. Big lists, retries and change

Three problems appear as soon as an API is used for real:

- **Big lists** must be paged. A page number (**offset**) is easy; a **cursor** ("after this item") stays correct while data changes.
- **Lost replies** make clients retry. For `POST`, an `Idempotency-Key` header lets the server recognise the retry.
- **Change** must not break callers: add, do not rename or remove; use a new version when you must.

```python
items = ["a", "b", "c", "d", "e"]

def after(last, size=2):
    start = items.index(last) + 1 if last else 0
    return items[start:start + size]

print(after(None), after("b"))     # ['a', 'b'] ['c', 'd']
items.insert(0, "new")
print(after("b"))                  # ['c', 'd']
```

The insertion did not disturb the second page, because the position is described by an item and not by a count.

## 5. Who speaks first?

In plain HTTP the client asks and the server answers. For live data you have these choices:

| Technique | Direction | Think of it as |
|-----------|-----------|----------------|
| Polling | client asks repeatedly | "are we there yet?" |
| Long polling | server holds the question until there is news | waiting on the line |
| Server-Sent Events | server to client, one long response | a radio broadcast |
| WebSocket | both ways after an HTTP upgrade | a phone call |
| Webhook | your server calls theirs | "we will ring you" |

Choose the simplest one that fits. Long-lived connections cost memory, need heartbeats and reconnect logic, and make deployments and load balancing harder.

## 6. REST is not the only style

| Style | Good at | Cost |
|-------|---------|------|
| REST over JSON | public APIs, caching, simple tools | several calls to assemble one screen |
| GraphQL | the client picks the fields | caching and limiting are harder |
| gRPC | typed, compact service-to-service calls | needs generated code; browsers need a proxy layer |

## 7. Security basics

- Use HTTPS always ([TLS](../tls-security/01-cryptography-and-tls-lab.md)).
- Put tokens in the `Authorization` header, never in the URL.
- Check on **every request** that this caller may touch **this object**. Guessing another id must not work.
- Validate input and cap body and page sizes.

## 8. Common mistakes

- Verbs in paths (`/getBooks`).
- `200 OK` with an error inside the body.
- Returning an unbounded list.
- Retrying `POST` without an idempotency key.
- Renaming a field and calling it a small change.
- Reaching for WebSockets when data only flows one way.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| CRUD over resources? | REST (`GET/POST/PUT/PATCH/DELETE`, plural nouns, status codes) |
| One-way live updates to a browser? | Server-Sent Events |
| Two-way low-latency messages? | WebSocket |
| Server-to-server notification? | webhook (verify with an HMAC signature) |
| Safe retries of `POST`? | `Idempotency-Key` header |
| Large collections? | pagination (offset for small data, cursor for large or changing) |
| What does idempotent mean? | repeating the request leaves the same state as doing it once |
| What is a breaking change? | anything that stops an existing client working, such as removing or retyping a field |
| Too many requests? | `429` with `Retry-After`; clients back off with jitter |

Related: [HTTP from scratch](../dns-http/01-http-from-scratch.md), [load balancing and resilience](../load-balancing-cdn/01-load-balancing-and-resilience-lab.md), [TLS and security](../tls-security/01-cryptography-and-tls-lab.md), [building a web API with FastAPI](../../08-modern-python/backend-with-fastapi/01-building-a-web-api-with-fastapi.md).

Back to the [part overview](../README.md).
