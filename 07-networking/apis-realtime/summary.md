# APIs and Real-Time Communication: One-Page Summary

## Key facts

- **REST:** resources are plural nouns (`/users/42`); methods carry the action (`GET` read, `POST` create, `PUT` replace, `PATCH` partial update, `DELETE` remove). Safe methods (`GET`) change nothing; `GET`, `PUT` and `DELETE` are idempotent; `POST` is not unless you add an **idempotency key**.
- **Status codes:** `200` OK, `201` created, `204` no content, `304` not modified, `400` malformed, `401` not authenticated, `403` forbidden, `404` not found, `409` conflict, `422` validation failed, `429` too many requests, `5xx` server fault.
- **Collections:** paginate (offset for small data, **cursor** for large or changing data), filter, sort; never return unbounded lists.
- **Validation:** check every field on the server; return all errors at once with `422`; never trust the client.
- **Caching:** `ETag` plus `If-None-Match` gives cheap `304` responses; `Cache-Control` says how long a copy stays fresh.
- **Live data:** polling (simplest, wasteful), **Server-Sent Events** (one-way, plain HTTP, auto-reconnect), **WebSocket** (two-way, framed messages after an HTTP upgrade), **webhook** (server-to-server callback, verify an HMAC signature and a timestamp).
- **WebSocket facts:** handshake key plus a fixed GUID, SHA-1, base64 gives `Sec-WebSocket-Accept`; client frames are masked, server frames are not; small payload lengths fit in 7 bits.
- **Design checklist:** versioning (`/v1`), consistent errors, authentication on every route, rate limits, idempotent writes, documentation generated from code.

## Pitfalls

- Verbs in URLs (`/getUser`), `POST` for everything, or `200` with an error body.
- Offset pagination on data that changes (items repeat or vanish): use cursors.
- Unbounded lists, missing validation, and error messages that leak internals.
- Webhooks without signature checks and a timestamp window (replay).
- WebSockets without authentication, heartbeats or back-pressure; polling too often.
- Retried `POST`s without an idempotency key.
- Cursor pagination on a non-unique sort key, so rows are skipped at page edges.
- Letting clients build or parse cursors, which freezes your internal format.
- Checking the idempotency key and then writing it in two separate steps.

## Self-check

- **How can offset pagination show the same item twice?** An insert before your position shifts rows down, so the next offset includes one you have seen.
- **What two properties should a cursor have?** Opaque to the client and tamper-evident (and built from a unique sort key).
- **What should happen if an idempotency key is reused with a different body?** Reject it: it is a different request wearing the same label.
- **Why must the check-and-record step be atomic?** Otherwise two concurrent requests can both see "not present" and both run.
- **Name one safe change and one breaking change to a response.** Safe: adding an optional field. Breaking: removing, renaming or retyping one.
- **What is the weakness of a fixed window limiter?** It allows up to twice the limit across a window boundary.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [REST APIs, Server-Sent Events and WebSockets](01-rest-apis-and-websockets-lab.md) · [API Contracts That Survive Real Use](02-api-design-in-depth.md)
