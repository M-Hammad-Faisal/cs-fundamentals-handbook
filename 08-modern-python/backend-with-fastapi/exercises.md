# Backend with FastAPI: Exercises

These problems go with the [Backend with FastAPI lesson](README.md). Try each one before opening its solution.

<details>
<summary>Setup code the solutions use (copied from the lessons)</summary>

```python
from fastapi import FastAPI
from fastapi.testclient import TestClient
from fastapi import HTTPException
from pydantic import BaseModel, Field
from fastapi import Depends
import hmac
from fastapi import Header

app = FastAPI(title="Shop API", version="1.0")

@app.get("/health")
def health():
    return {"status": "ok"}                         # a dict becomes JSON automatically

client = TestClient(app)                             # calls the app in-process: no network, no server, fast
r = client.get("/health")
print(r.status_code, r.json())
# 200 {'status': 'ok'}


PRODUCTS = {1: "pen", 2: "book", 3: "mug", 4: "lamp"}

@app.get("/products/{product_id}")
def get_product(product_id: int):                    # "7" in the URL is converted to the int 7 (or rejected)
    if product_id not in PRODUCTS:
        raise HTTPException(status_code=404, detail="product not found")
    return {"id": product_id, "name": PRODUCTS[product_id]}

@app.get("/products")
def list_products(limit: int = 2, offset: int = 0):  # defaults make query parameters optional
    ids = sorted(PRODUCTS)[offset:offset + limit]
    return [{"id": i, "name": PRODUCTS[i]} for i in ids]

print(client.get("/products/2").json())
# {'id': 2, 'name': 'book'}
r = client.get("/products/99")
print(r.status_code, r.json())
# 404 {'detail': 'product not found'}
print(client.get("/products?limit=2&offset=2").json())
# [{'id': 3, 'name': 'mug'}, {'id': 4, 'name': 'lamp'}]
r = client.get("/products/abc")                      # not an integer: FastAPI rejects it before our code runs
print(r.status_code, r.json()["detail"][0]["type"], r.json()["detail"][0]["loc"])
# 422 int_parsing ['path', 'product_id']


class ItemIn(BaseModel):
    name: str = Field(min_length=1, max_length=50)
    price: float = Field(gt=0, description="price in dollars")
    tags: list[str] = []

class ItemOut(BaseModel):
    id: int
    name: str
    price: float
    tags: list[str]

ITEMS: dict[int, dict] = {}

@app.post("/items", response_model=ItemOut, status_code=201)
def create_item(item: ItemIn):                       # FastAPI parses and validates the JSON body into ItemIn
    new_id = len(ITEMS) + 1
    ITEMS[new_id] = {"id": new_id, **item.model_dump(), "internal_cost": 0.4 * item.price}   # an internal field
    return ITEMS[new_id]                             # response_model filters it down to ItemOut

r = client.post("/items", json={"name": "pen", "price": 1.5, "tags": ["office"]})
print(r.status_code, r.json())
# 201 {'id': 1, 'name': 'pen', 'price': 1.5, 'tags': ['office']}

r = client.post("/items", json={"name": "", "price": -3})
print(r.status_code)
for problem in r.json()["detail"]:
    print(problem["loc"], "->", problem["msg"])

# 422
# ['body', 'name'] -> String should have at least 1 character
# ['body', 'price'] -> Input should be greater than 0


class ItemRepo:                                       # stands in for a database layer
    def __init__(self):
        self.data = {}
    def add(self, name):
        self.data[len(self.data) + 1] = name
        return len(self.data)
    def names(self):
        return list(self.data.values())

real_repo = ItemRepo()

def get_repo():
    return real_repo                                   # in production this might open a database session

@app.post("/notes", status_code=201)
def add_note(name: str, repo: ItemRepo = Depends(get_repo)):
    return {"id": repo.add(name)}

@app.get("/notes")
def list_notes(repo: ItemRepo = Depends(get_repo)):
    return repo.names()

client.post("/notes", params={"name": "milk"})
print(client.get("/notes").json())
# ['milk']

fake = ItemRepo()
fake.add("test-only note")
app.dependency_overrides[get_repo] = lambda: fake      # tests swap the dependency: no real database touched
print(client.get("/notes").json())
# ['test-only note']
app.dependency_overrides.clear()


API_KEYS = {"key-ada": {"user": "ada", "role": "admin"}, "key-bob": {"user": "bob", "role": "viewer"}}

def current_user(x_api_key: str = Header(default="")):       # reads the X-API-Key header
    for key, user in API_KEYS.items():
        if hmac.compare_digest(key, x_api_key):               # constant-time comparison
            return user
    raise HTTPException(status_code=401, detail="missing or invalid API key")

def require_admin(user: dict = Depends(current_user)):
    if user["role"] != "admin":
        raise HTTPException(status_code=403, detail="admins only")
    return user

@app.get("/me")
def me(user: dict = Depends(current_user)):
    return user

@app.delete("/items/{item_id}", status_code=204)
def delete_item(item_id: int, admin: dict = Depends(require_admin)):
    ITEMS.pop(item_id, None)

print(client.get("/me").status_code, client.get("/me", headers={"X-API-Key": "key-bob"}).json())
# 401 {'user': 'bob', 'role': 'viewer'}
print(client.delete("/items/1", headers={"X-API-Key": "key-bob"}).status_code, client.delete("/items/1", headers={"X-API-Key": "key-ada"}).status_code)
# 403 204
```

</details>

## Problems

1. Add `PUT /items/{item_id}` that replaces an item (validate with `ItemIn`, return `ItemOut`, `404` if missing).
2. Add pagination to `GET /items` with `limit` (1 to 100, default 10) and `offset` (0 or more) validated with `Query(ge=..., le=...)`. What happens for `limit=500`?
3. Write a dependency `rate_limit` that allows 3 calls per client per minute (use the fake clock idea from [system design](../../09-interview-playbook/system-design-basics/02-five-more-designs.md)) and returns `429` after that.
4. Override `current_user` in a test so every request acts as admin without sending a key.
5. Why is the response for an unknown path `404` with a JSON body, and how would you change its shape?
6. Explain the difference between `401` and `403` in your own words.

<details>
<summary>Solutions</summary>

1. ```python
   @app.put("/items/{item_id}", response_model=ItemOut)
   def replace_item(item_id: int, item: ItemIn):
       if item_id not in ITEMS:
           raise HTTPException(404, "item not found")
       ITEMS[item_id] = {"id": item_id, **item.model_dump()}
       return ITEMS[item_id]
   client.post("/items", json={"name": "cup", "price": 2.0})
   new_id = max(ITEMS)
   print(client.put(f"/items/{new_id}", json={"name": "big cup", "price": 3.0}).json()["name"], client.put("/items/999", json={"name": "x", "price": 1}).status_code)
   # big cup 404
   ```
2. ```python
   from fastapi import Query
   @app.get("/items")
   def list_items(limit: int = Query(10, ge=1, le=100), offset: int = Query(0, ge=0)):
       ids = sorted(ITEMS)[offset:offset + limit]
       return [ITEMS[i]["name"] for i in ids]
   print(client.get("/items?limit=500").status_code, client.get("/items?limit=1").status_code)
   # 422 200
   ```
3. ```python
   import time
   CALLS: dict[str, list[float]] = {}
   def rate_limit(user: dict = Depends(current_user)):
       now = time.time()
       recent = [t for t in CALLS.get(user["user"], []) if now - t < 60]
       if len(recent) >= 3:
           raise HTTPException(429, "too many requests")
       CALLS[user["user"]] = recent + [now]
   @app.get("/limited")
   def limited(_: None = Depends(rate_limit)):
       return {"ok": True}
   codes = [client.get("/limited", headers={"X-API-Key": "key-ada"}).status_code for _ in range(5)]
   print(codes)
   # [200, 200, 200, 429, 429]
   ```
4. ```python
   app.dependency_overrides[current_user] = lambda: {"user": "test", "role": "admin"}
   print(client.get("/me").json())
   app.dependency_overrides.clear()
   # {'user': 'test', 'role': 'admin'}
   ```
5. FastAPI (via Starlette) has a default handler for `HTTPException` that returns `{"detail": ...}`. Register your own handler with `@app.exception_handler(StarletteHTTPException)` to change the shape (for example `{"error": ..., "request_id": ...}`).
6. `401`: the server does not know who you are (no or invalid credentials). `403`: it knows who you are, but you are not allowed to do this.

</details>

### Structuring and Running a FastAPI Service

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
from fastapi import APIRouter, FastAPI
from fastapi.testclient import TestClient
from functools import lru_cache
from fastapi import Depends
from pydantic import BaseModel, ValidationError
from contextlib import asynccontextmanager
from fastapi import FastAPI, Request
from fastapi import Depends, FastAPI, HTTPException
import itertools
from datetime import date
from fastapi.exceptions import RequestValidationError
from fastapi.responses import JSONResponse
from pydantic import BaseModel, ConfigDict, field_validator, model_validator
from fastapi import FastAPI
from fastapi import BackgroundTasks, FastAPI
from fastapi.responses import StreamingResponse
from fastapi.middleware.cors import CORSMiddleware
import asyncio, time
import httpx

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
# ['Dune', 'Emma'] {'count': 2}
# {'id': 7} 404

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

# {'page_size': 5}
app.dependency_overrides[get_settings] = lambda: Settings(database_url="sqlite://", page_size=2)
# {'page_size': 2}
app.dependency_overrides.clear()

try:
    Settings.model_validate({"page_size": "many"})
except ValidationError as exc:
    print(sorted(str(e["loc"][0]) for e in exc.errors()))
# ['database_url', 'page_size']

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
# {'open': True}
# ['start: open pool', 'stop: close pool']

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
# {'same_session': True} ['open', 'commit', 'close']
trace.clear()
# 409 ['open', 'rollback', 'close']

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
# {'request_id': 'req-1'} req-1
# ['outer in', 'inner in', 'handler', 'inner out', 'outer out']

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
# 201 {'guest': 'Ada', 'start': '2030-05-01', 'end': '2030-05-03'}
bad = c.post("/bookings", json={"guest": "Ada", "start": "2030-05-03", "end": "2030-05-01", "vip": True})
# 422 ['vip']
bad = c.post("/bookings", json={"guest": "Ada", "start": "2030-05-03", "end": "2030-05-01"})
# [{'field': '', 'message': 'Value error, end must be after start'}]

fragile = FastAPI()

@fragile.get("/ratio")
def ratio(a: int, b: int):
    return {"ratio": a / b}

r = TestClient(fragile, raise_server_exceptions=False).get("/ratio?a=1&b=0")
# 500 Internal Server Error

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
# 202 [7]
# ['id,total', '1,10', '2,20', '3,30']

public = FastAPI()
public.add_middleware(CORSMiddleware, allow_origins=["https://shop.example"], allow_methods=["GET"])

@public.get("/prices")
def prices():
    return {"pen": 2}

c = TestClient(public)
good = c.get("/prices", headers={"Origin": "https://shop.example"})
evil = c.get("/prices", headers={"Origin": "https://evil.example"})
# https://shop.example None
# 200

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

# start start start start start end end end end end
# start end start end start end start end start end
```

</details>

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

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Building a Web API with FastAPI](01-building-a-web-api-with-fastapi.md) · [Structuring and Running a FastAPI Service](02-structuring-and-running-a-production-api.md)
