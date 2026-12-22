# Backend with FastAPI

Build and test a real JSON web API with FastAPI and Pydantic.

## Detailed lessons

- [Building a web API with FastAPI](01-building-a-web-api-with-fastapi.md): routes, validation, response models, dependencies, authentication, idempotency, documentation and tests
- [Structuring and running a FastAPI service](02-structuring-and-running-a-production-api.md): routers, settings, lifespan, middleware, error shape, background tasks, streaming, CORS and behaviour under load

The rest of this page is the concept overview and quick reference.

## 1. What a web API is

A web API is a counter where programs place orders. The client sends an HTTP **request** (method, path, headers, sometimes a JSON body). The server sends back a **response** (status code, headers, body). See [HTTP](../../07-networking/dns-http/README.md) for the protocol itself.

A **framework** does the repetitive part: matching the path to your function, reading and checking input, turning results into JSON and errors into status codes. **FastAPI** does this from Python [type hints](../typing-hints/README.md).

## 2. The pieces

| Piece | Everyday picture | What it does |
|-------|------------------|--------------|
| Route (path operation) | an item on the menu | maps `GET /items/{id}` to a function |
| Pydantic model | the order form | says which fields exist and what is allowed |
| Dependency | ingredients handed to the cook | supplies a session, settings or the current user |
| Middleware | the door staff | runs around every request |
| Lifespan | opening and closing the shop | creates and releases long-lived resources |
| ASGI server (uvicorn) | the building | accepts connections and calls the app |

## 3. The life of a request

```text
client -> server (uvicorn) -> middleware -> routing
       -> resolve dependencies and validate input  (fails here: 4xx, handler never runs)
       -> your function
       -> response model filters and serialises the result
       -> middleware -> client
```

## 4. A complete tiny API

```python
from fastapi import FastAPI
from fastapi.testclient import TestClient
from pydantic import BaseModel, Field

class TaskIn(BaseModel):
    title: str = Field(min_length=1)

class TaskOut(BaseModel):
    id: int
    title: str

app = FastAPI()
tasks = []

@app.post("/tasks", response_model=TaskOut, status_code=201)
def add_task(task: TaskIn):
    tasks.append({"id": len(tasks) + 1, "title": task.title, "secret": "internal"})
    return tasks[-1]

client = TestClient(app)             # calls the app directly: no server needed
made = client.post("/tasks", json={"title": "read"})
print(made.status_code, made.json())
# 201 {'id': 1, 'title': 'read'}
print(client.post("/tasks", json={"title": ""}).status_code)
# 422
print(client.get("/nothing").status_code)
# 404
```

Three things happened for free: the empty title was rejected, the internal field was not sent, and the unknown path got a `404`.

## 5. Status codes worth knowing

| Code | Meaning |
|------|---------|
| `200` / `201` / `204` | fine / created / fine with no body |
| `400` | the request is malformed or makes no sense |
| `401` / `403` | who are you? / you may not do this |
| `404` / `409` | no such thing / it clashes with current state |
| `422` | the data failed validation |
| `429` | too many requests |
| `500` | a bug on the server |

## 6. `def` or `async def`

A plain `def` handler runs in a **thread pool**, so a blocking call there delays only that request (until the pool is full). An `async def` handler runs on the **event loop**, shared by everyone: one blocking call inside it stalls all of them. When unsure, write `def`. See [asyncio](../async-concurrency/README.md) and [threads and processes](../concurrency/README.md).

## 7. Design rules that age well

- Keep handlers thin: parse, call a plain function, return.
- Use separate input and output models.
- Check that **this** user may touch **this** object, not only their role.
- Make retried writes safe with an idempotency key.
- Keep state in a database, because each worker process has its own memory.
- Read configuration and secrets from the environment.

## 8. Where this appears in real systems

Backends for web and mobile apps, internal tools, services that put a machine learning model behind an endpoint and small services that talk to each other. The same ideas (routing, validation, middleware, dependency injection) appear in most web frameworks under other names.

## 9. Testing without a server

Because a FastAPI app is an ordinary Python object, tests call it directly. A dependency is the seam where a test swaps in a fake:

```python
from fastapi import Depends

def current_user():
    raise RuntimeError("would check a real token")

@app.get("/me")
def me(user: str = Depends(current_user)):
    return {"user": user}

app.dependency_overrides[current_user] = lambda: "test-user"
print(client.get("/me").json())
# {'user': 'test-user'}
app.dependency_overrides.clear()
```

| Test | What it proves |
|------|----------------|
| the happy path | routing, validation and response shape work together |
| a bad body | you reject what you should |
| no or wrong credentials | protected routes really are protected |
| another user's object | ownership is checked |
| a repeated `POST` | retries do not duplicate work |

The generated documentation at `/docs` is useful for trying requests by hand, but it does not replace these tests. See [testing in depth](../testing-in-depth/README.md).

## 10. Common mistakes

- Returning database objects without a response model.
- Accepting `id` or `is_admin` from the client.
- Calling blocking code inside `async def`.
- Answering `200` with an error message in the body.
- Keeping important data in module-level dictionaries.
- Treating CORS as authentication.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What does FastAPI do with type hints? | Uses them to parse and convert request data, validate it, shape responses and generate OpenAPI documentation. |
| What status code does a request with an invalid body get, and who produces it? | `422`; FastAPI/Pydantic produce it automatically before the handler runs, listing each failing field. |
| Why separate input and output models? | The output model is an allow-list that prevents internal fields leaking, and a separate input model prevents clients from setting fields they should not (ids, roles). |
| What is a dependency, and how does it help testing? | A function FastAPI calls and injects into handlers (a repository, the current user); tests can replace it with `app.dependency_overrides`. |
| When do you use `def` and when `async def`? | `def` (run in a thread pool) for blocking code; `async def` only when everything awaited inside is non-blocking. |
| What is lifespan for? | Creating long-lived resources once at start-up and releasing them at shutdown. |
| Middleware or dependency? | Middleware for every request; a dependency for selected routes or when the handler needs the value. |
| How do you split a large app? | `APIRouter` modules included with a prefix, with business logic in plain functions. |
| When is a background task not enough? | When the work must not be lost: use a durable queue and a worker. |

Back to the [part overview](../README.md).
