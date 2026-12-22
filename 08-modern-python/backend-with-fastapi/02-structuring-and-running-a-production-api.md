# Structuring and Running a FastAPI Service

**Prerequisites:** [building a web API with FastAPI](01-building-a-web-api-with-fastapi.md), [asyncio and the concurrency overview](../async-concurrency/README.md), [HTTP](../../07-networking/dns-http/README.md). **You will learn:** the parts that turn a working API into a service: **routers**, **settings**, **lifespan** start-up and shutdown, **middleware**, request-wide **dependencies** with clean-up, **custom validation**, one consistent **error shape**, **background tasks**, **streaming**, **CORS** and `async` behaviour under load. Uses `pip install fastapi httpx pydantic`.

## 1. In plain words

A small café can have one person who takes the order, cooks and washes up. A restaurant needs stations, an opening routine, a closing routine and a rule for complaints. The same growth happens to an API.

| Restaurant | FastAPI |
|------------|---------|
| Stations (grill, desserts) | routers |
| Opening and closing the kitchen | lifespan |
| The door staff every guest passes | middleware |
| The ingredients handed to each cook | dependencies |
| One standard apology form | exception handlers |

## 2. Routers: split the routes into modules

An `APIRouter` collects routes; the app includes it, adding a shared prefix and tags. In a real project each router lives in its own file.

```python
from fastapi import APIRouter, FastAPI
from fastapi.testclient import TestClient

books = APIRouter(prefix="/books", tags=["books"])

@books.get("")
def list_books():
    return ["Dune", "Emma"]

@books.get("/count")                      # declared before /{book_id} on purpose
def count_books():
    return {"count": 2}

@books.get("/{book_id}")
def get_book(book_id: int):
    return {"id": book_id}

app = FastAPI()
app.include_router(books, prefix="/v1")   # the version lives in one place
client = TestClient(app)
print(client.get("/v1/books").json(), client.get("/v1/books/count").json())
# ['Dune', 'Emma'] {'count': 2}
print(client.get("/v1/books/7").json(), client.get("/books").status_code)
# {'id': 7} 404
```

**Order matters:** routes are tried in the order declared. If `/{book_id}` came first, `/books/count` would match it and fail validation with `422`.

## 3. Settings from the environment

Configuration differs between your laptop and production, and secrets must not be in the code. Read them **once**, validate them, and inject them.

```python
from functools import lru_cache
from fastapi import Depends
from pydantic import BaseModel, ValidationError

class Settings(BaseModel):
    database_url: str
    page_size: int = 20

@lru_cache
def get_settings() -> Settings:
    env = {"database_url": "sqlite://", "page_size": "5"}   # a real app reads os.environ here
    return Settings.model_validate(env)

@app.get("/config")
def show_config(settings: Settings = Depends(get_settings)):
    return {"page_size": settings.page_size}              # never return secrets

print(client.get("/config").json())
# {'page_size': 5}
app.dependency_overrides[get_settings] = lambda: Settings(database_url="sqlite://", page_size=2)
print(client.get("/config").json())
# {'page_size': 2}
app.dependency_overrides.clear()

try:
    Settings.model_validate({"page_size": "many"})
except ValidationError as exc:
    print(sorted(str(e["loc"][0]) for e in exc.errors()))
# ['database_url', 'page_size']
```

The separate `pydantic-settings` package automates the environment reading. Either way, failing at start-up with a clear list beats failing on the first request.

## 4. Lifespan: start-up and shutdown

Expensive things (a connection pool, a loaded model, an HTTP client) should be made **once per process** and closed at the end. A **lifespan** function does both: code before `yield` runs at start-up, code after it at shutdown.

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI, Request
from fastapi.testclient import TestClient

events = []

@asynccontextmanager
async def lifespan(app: FastAPI):
    events.append("start: open pool")
    app.state.pool = {"open": True}
    yield
    app.state.pool["open"] = False
    events.append("stop: close pool")

service = FastAPI(lifespan=lifespan)

@service.get("/ready")
def ready(request: Request):
    return request.app.state.pool

with TestClient(service) as c:            # the with block runs the lifespan
    print(c.get("/ready").json())
print(events)
# {'open': True}
# ['start: open pool', 'stop: close pool']
```

A `TestClient` used **without** `with` skips the lifespan, a common cause of "attribute missing" errors in tests. With several worker processes, each one runs its own lifespan.

## 5. Dependencies with `yield`, chaining and caching

A dependency may `yield` a resource and clean up afterwards. Dependencies may depend on each other, and within **one request** each is called once and its result reused.

```python
from fastapi import Depends, FastAPI, HTTPException
from fastapi.testclient import TestClient

trace = []

def get_db():
    trace.append("open")
    session = {"changes": []}
    try:
        yield session
        trace.append("commit")
    except Exception:
        trace.append("rollback")
        raise                              # always re-raise
    finally:
        trace.append("close")

def get_user_repo(db=Depends(get_db)):
    return db

def get_order_repo(db=Depends(get_db)):
    return db

units = FastAPI()

@units.post("/checkout")
def checkout(fail: bool = False, users=Depends(get_user_repo), orders=Depends(get_order_repo)):
    if fail:
        raise HTTPException(409, "card declined")
    return {"same_session": users is orders}

c = TestClient(units)
print(c.post("/checkout").json(), trace)
# {'same_session': True} ['open', 'commit', 'close']
trace.clear()
print(c.post("/checkout?fail=true").status_code, trace)
# 409 ['open', 'rollback', 'close']
```

One request, one session, even though two repositories asked for it. By default the code after `yield` runs once the response has been sent, so a commit that can fail should not live there if the client must hear about it: commit inside the handler or service, and use the dependency for clean-up and rollback.

## 6. Middleware: code around every request

**Middleware** wraps the whole app. Use it for concerns that apply to everything: request ids, logging, timing, security headers.

```python
import itertools
from fastapi import FastAPI, Request
from fastapi.testclient import TestClient

traced = FastAPI()
numbers = itertools.count(1)
order = []

@traced.middleware("http")
async def inner(request: Request, call_next):
    order.append("inner in")
    response = await call_next(request)
    order.append("inner out")
    return response

@traced.middleware("http")
async def request_id(request: Request, call_next):
    order.append("outer in")
    rid = request.headers.get("x-request-id") or f"req-{next(numbers)}"
    request.state.request_id = rid
    response = await call_next(request)
    response.headers["x-request-id"] = rid
    order.append("outer out")
    return response

@traced.get("/who")
def who(request: Request):
    order.append("handler")
    return {"request_id": request.state.request_id}

c = TestClient(traced)
r = c.get("/who")
print(r.json(), r.headers["x-request-id"])
# {'request_id': 'req-1'} req-1
print(order)
# ['outer in', 'inner in', 'handler', 'inner out', 'outer out']
```

The middleware added **last** runs **first** (it is the outermost layer). Use a dependency instead when the logic applies to only some routes or needs to return a value to the handler.

## 7. Custom validation and one error shape

Rules that involve more than a type or a range go in **validators**.

```python
from datetime import date
from fastapi import FastAPI, Request
from fastapi.exceptions import RequestValidationError
from fastapi.responses import JSONResponse
from fastapi.testclient import TestClient
from pydantic import BaseModel, ConfigDict, field_validator, model_validator

class Booking(BaseModel):
    model_config = ConfigDict(extra="forbid")     # unknown fields are an error
    guest: str
    start: date
    end: date

    @field_validator("guest")
    @classmethod
    def tidy(cls, value: str) -> str:
        value = value.strip()
        if not value:
            raise ValueError("guest must not be blank")
        return value

    @model_validator(mode="after")
    def dates_in_order(self):
        if self.end <= self.start:
            raise ValueError("end must be after start")
        return self

hotel = FastAPI()

@hotel.exception_handler(RequestValidationError)
async def invalid(request: Request, exc: RequestValidationError):
    problems = [{"field": ".".join(map(str, e["loc"][1:])), "message": e["msg"]} for e in exc.errors()]
    return JSONResponse(status_code=422, content={"error": "invalid_request", "problems": problems})

@hotel.post("/bookings", status_code=201)
def book(booking: Booking):
    return booking

c = TestClient(hotel)
ok = c.post("/bookings", json={"guest": "  Ada ", "start": "2030-05-01", "end": "2030-05-03"})
print(ok.status_code, ok.json())
# 201 {'guest': 'Ada', 'start': '2030-05-01', 'end': '2030-05-03'}
bad = c.post("/bookings", json={"guest": "Ada", "start": "2030-05-03", "end": "2030-05-01", "vip": True})
print(bad.status_code, [p["field"] for p in bad.json()["problems"]])
# 422 ['vip']
bad = c.post("/bookings", json={"guest": "Ada", "start": "2030-05-03", "end": "2030-05-01"})
print(bad.json()["problems"])
# [{'field': '', 'message': 'Value error, end must be after start'}]
```

Notice the second request reported only `vip`: a model-level validator runs only after every field has passed. Clients may need two rounds to see every problem.

## 8. Unexpected errors

A bug should give the client a plain `500` and give **you** the details. By default the test client re-raises server exceptions so tests fail loudly; turn that off to see what a real client sees.

```python
from fastapi import FastAPI
from fastapi.testclient import TestClient

fragile = FastAPI()

@fragile.get("/ratio")
def ratio(a: int, b: int):
    return {"ratio": a / b}

r = TestClient(fragile, raise_server_exceptions=False).get("/ratio?a=1&b=0")
print(r.status_code, r.text)
# 500 Internal Server Error
```

Log the traceback with the request id, and never put it in the response body.

## 9. Background tasks and streaming

`BackgroundTasks` runs a function **after** the response is sent, in the same process.

```python
from fastapi import BackgroundTasks, FastAPI
from fastapi.responses import StreamingResponse
from fastapi.testclient import TestClient

jobs = FastAPI()
sent = []

def send_receipt(order_id: int):
    sent.append(order_id)

@jobs.post("/orders/{order_id}/pay", status_code=202)
def pay(order_id: int, tasks: BackgroundTasks):
    tasks.add_task(send_receipt, order_id)
    return {"accepted": order_id}

@jobs.get("/export.csv")
def export():
    def rows():
        yield "id,total\n"
        for i in range(1, 4):
            yield f"{i},{i * 10}\n"        # produced one at a time, not held in memory
    return StreamingResponse(rows(), media_type="text/csv")

c = TestClient(jobs)
print(c.post("/orders/7/pay").status_code, sent)
# 202 [7]
print(c.get("/export.csv").text.splitlines())
# ['id,total', '1,10', '2,20', '3,30']
```

A background task is **lost** if the process stops. For work that must happen, write a job to a durable queue or table and let a separate worker run it.

## 10. CORS

Browsers block a page from one origin reading responses from another unless the server allows it. That is **CORS**. It is a browser rule, not access control: `curl` ignores it.

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from fastapi.testclient import TestClient

public = FastAPI()
public.add_middleware(CORSMiddleware, allow_origins=["https://shop.example"], allow_methods=["GET"])

@public.get("/prices")
def prices():
    return {"pen": 2}

c = TestClient(public)
good = c.get("/prices", headers={"Origin": "https://shop.example"})
evil = c.get("/prices", headers={"Origin": "https://evil.example"})
print(good.headers.get("access-control-allow-origin"), evil.headers.get("access-control-allow-origin"))
# https://shop.example None
print(evil.status_code)
# 200
```

The request from the other origin still ran. Protect actions with authentication and, for cookie logins, CSRF defences.

## 11. `async` handlers under concurrent load

This experiment sends five requests at once through `httpx.ASGITransport`, with no server, and records the order of events.

```python
import asyncio, time
import httpx
from fastapi import FastAPI

load = FastAPI()
log = []

@load.get("/good")
async def good(i: int):
    log.append("start")
    await asyncio.sleep(0.05)          # gives the event loop back
    log.append("end")

@load.get("/bad")
async def bad(i: int):
    log.append("start")
    time.sleep(0.05)                   # blocks the event loop
    log.append("end")

async def burst(path):
    log.clear()
    transport = httpx.ASGITransport(app=load)
    async with httpx.AsyncClient(transport=transport, base_url="http://test") as client:
        await asyncio.gather(*(client.get(f"{path}?i={i}") for i in range(5)))
    return " ".join(log)

print(asyncio.run(burst("/good")))
# start start start start start end end end end end
print(asyncio.run(burst("/bad")))
# start end start end start end start end start end
```

The good version has five requests in progress together. The bad version serves them one by one: every user waits for everyone ahead.

## 12. What changes in real systems

- Run a production server such as `uvicorn` with several workers, or one process per container and several containers.
- Separate **liveness** ("the process is running") from **readiness** ("it can serve", for example the database answers).
- Put size limits, timeouts and TLS in a proxy or gateway in front.
- Use structured logs with the request id, plus metrics for rate, errors and latency ([observability](../../11-distributed-systems/observability/README.md)).
- Page long lists and version the API; add fields without removing or renaming old ones.

## 13. Common mistakes

- Creating a database engine or HTTP client inside every request.
- Declaring `/{item_id}` before a fixed path such as `/count`.
- Testing without `with TestClient(app)` when the app relies on lifespan.
- Swallowing the exception in a `yield` dependency instead of re-raising it.
- Treating CORS as security.
- Using background tasks for payments or other work that must not be lost.
- Blocking calls inside `async def`.

## 14. Two real-world examples

**Example 1: The untraceable error.** Users reported occasional failures, and the logs had thousands of similar lines. Adding request-id middleware, returning the id in a header and logging it on every line let support match a complaint to one traceback.

**Example 2: The frozen health check.** An `async def` report endpoint called a blocking PDF library. While it ran, health checks timed out and the platform restarted healthy containers. Changing the handler to plain `def` moved it to the thread pool.

## 15. Practice

1. Add a router `authors` with prefix `/authors` and include it under `/v1`. What path lists authors?
2. Write a dependency `pagination` returning `(limit, offset)` with `limit` 1 to 100 and use it in two routes.
3. Write middleware that adds `x-content-type-options: nosniff` to every response.
4. A lifespan loads a model into `app.state.model`. Write a route that uses it and a test that proves it was loaded.
5. A `yield` dependency catches `Exception`, logs it and does not re-raise. What is wrong?
6. Why might a background task be the wrong choice for sending an invoice, and what replaces it?

<details>
<summary>Solutions</summary>

1. ```python
   from fastapi import APIRouter, FastAPI
   from fastapi.testclient import TestClient
   authors = APIRouter(prefix="/authors")
   @authors.get("")
   def list_authors():
       return ["Austen"]
   a = FastAPI()
   a.include_router(authors, prefix="/v1")
   print(TestClient(a).get("/v1/authors").json())
   # ['Austen']
   ```
2. ```python
   from fastapi import Depends, FastAPI, Query
   def pagination(limit: int = Query(10, ge=1, le=100), offset: int = Query(0, ge=0)):
       return limit, offset
   p = FastAPI()
   @p.get("/a")
   def a_route(page=Depends(pagination)):
       return page
   @p.get("/b")
   def b_route(page=Depends(pagination)):
       return page
   c = TestClient(p)
   print(c.get("/a?limit=3").json(), c.get("/b?limit=0").status_code)
   # [3, 0] 422
   ```
3. ```python
   from fastapi import Request
   s = FastAPI()
   @s.middleware("http")
   async def nosniff(request: Request, call_next):
       response = await call_next(request)
       response.headers["x-content-type-options"] = "nosniff"
       return response
   print(TestClient(s).get("/missing").headers["x-content-type-options"])
   # nosniff
   ```
4. ```python
   from contextlib import asynccontextmanager
   @asynccontextmanager
   async def load_model(app):
       app.state.model = lambda x: x * 2
       yield
   m = FastAPI(lifespan=load_model)
   @m.get("/predict")
   def predict(x: int, request: Request):
       return request.app.state.model(x)
   with TestClient(m) as c:
       print(c.get("/predict?x=21").json())
   # 42
   ```
5. The exception is hidden from FastAPI, so the normal error handling cannot do its job and the real cause is easy to lose. Current FastAPI versions raise an error about it. Re-raise after logging or rolling back.
6. If the process restarts after responding, the invoice is never sent and nothing records it. Store the job durably, ideally in the same transaction as the order, and have a worker send it with retries and an idempotency key.

</details>

## 16. Check yourself

1. Why can the order of route declarations matter?
2. What runs before and after the `yield` in a lifespan?
3. Within one request, how many times is a shared dependency called?
4. Which of two `http` middlewares runs first?
5. When does a model-level validator run?
6. What happens to a background task if the process stops?
7. What does CORS protect, and what does it not?
8. What happens to other requests when an `async def` handler calls `time.sleep`?

<details>
<summary>Answers</summary>

1. The first matching route wins, so a path parameter declared first can capture a fixed path.
2. Before: start-up (open resources). After: shutdown (close them).
3. Once; the result is cached for that request.
4. The one added last, as it is the outermost.
5. After all fields have validated successfully.
6. It is lost.
7. It controls which web origins may read responses in a browser; it does not authenticate or stop other clients.
8. They all wait, because the event loop is blocked.

</details>

[Back to Modern Python](../README.md)
