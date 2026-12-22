# Images, Networking and Orchestration

**Prerequisites:** [containers, namespaces and cgroups](01-containers-and-namespaces.md). Helpful: [networking](../../07-networking/README.md). **You will learn:** how the **build cache** decides what to rebuild; why deleting a file in a later layer does not shrink an image; what a **tag** and a **digest** are; how containers **talk to each other** and to the outside world; and how an **orchestrator** places containers on machines and keeps the right number running, using a **reconciliation loop** you will build.

Everything here is a model in plain Python, so no Docker is needed. Real commands are shown as reference and are not run here.

## 1. In plain words

One container is a lunch box. A real system is a catering company: you need to **pack** boxes efficiently (images), let kitchens **phone each other** (networking), and have a **dispatcher** who decides which van carries which box and sends a replacement when one is dropped (orchestration).

## 2. The build cache

Each Dockerfile instruction produces a step. The builder reuses a cached step only if **the step itself, the files it copies, and everything before it** are unchanged. That is a chain of hashes:

```python
import hashlib

def build(steps, cache):
    """steps: list of (instruction, content_of_copied_files). Returns what happened to each step."""
    parent, report = "", []
    for instruction, content in steps:
        key = hashlib.sha256(f"{parent}|{instruction}|{content}".encode()).hexdigest()
        report.append((instruction, "cached" if key in cache else "built"))
        cache.add(key)
        parent = key
    return report

def show(report):
    for instruction, result in report:
        print(f"{result:6} {instruction}")

def careless(code, deps):
    return [("FROM python", ""), ("COPY . .", code + deps), ("RUN pip install", "")]

def careful(code, deps):
    return [("FROM python", ""), ("COPY requirements.txt .", deps), ("RUN pip install", ""), ("COPY . .", code + deps)]

for recipe in (careless, careful):
    cache = set()
    build(recipe("v1", "flask"), cache)
    print(f"--- {recipe.__name__}: only the code changed")
    show(build(recipe("v2", "flask"), cache))
# --- careless: only the code changed
# cached FROM python
# built  COPY . .
# built  RUN pip install
# --- careful: only the code changed
# cached FROM python
# cached COPY requirements.txt .
# cached RUN pip install
# built  COPY . .
```

Same result, very different build time: in the careful recipe the slow install is reused. **Put what changes rarely first.** The flip side: `RUN apt-get update` is cached by its text, so it can serve stale package lists for months.

## 3. Image size: layers only add

A layer records changes. "Deleting" a file from a lower layer adds a marker that hides it; the bytes are still in the image and still downloaded.

```python
DELETED = None

def image_size(layers):
    return sum(size for layer in layers for size in layer.values() if size is not DELETED)

def visible_size(layers):
    files = {}
    for layer in layers:
        files.update(layer)
    return sum(size for size in files.values() if size is not DELETED)

base = {"os": 80}
one_stage = [base, {"compiler": 300}, {"app": 20}, {"compiler": DELETED}]
print(image_size(one_stage), visible_size(one_stage))   # 400 100
```

400 MB is shipped though only 100 MB is visible. A **multi-stage build** compiles in one image and copies only the result into a clean one:

```python
builder = [base, {"compiler": 300}, {"app": 20}]
final = [base, {"app": builder[-1]["app"]}]
print(image_size(final))                                # 100
```

```dockerfile
FROM golang AS build
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -o /app .

FROM gcr.io/distroless/static
COPY --from=build /app /app
USER 10001
ENTRYPOINT ["/app"]
```

The same rule makes leaked secrets permanent: a password copied in one layer and removed in the next is still in the image.

## 4. Names: tags and digests

A registry stores images. You ask for one by **tag** (`myapp:1.4`) or by **digest** (`myapp@sha256:...`). A tag is a movable label, like a bookmark; a digest is a fingerprint of the content.

```python
registry, tags = {}, {}

def push(tag, content):
    digest = "sha256:" + hashlib.sha256(content.encode()).hexdigest()[:12]
    registry[digest] = content
    tags[tag] = digest
    return digest

first = push("myapp:latest", "version one")
second = push("myapp:latest", "version two")
print(registry[tags["myapp:latest"]])   # version two
print(registry[first])                  # version one
print(first == second)                  # False
```

Deploying by digest means every machine runs exactly the same bytes. Deploying `latest` means "whatever that label pointed to when this machine pulled".

## 5. Networking

Each container has its own network namespace: its own interfaces, ports and `localhost`. The usual single-machine setup is a **bridge**: a virtual switch that all containers plug into.

```text
outside world
     |
  host 192.0.2.10 : 8080           published port
     |  (address translation)
  bridge 172.18.0.1
     |-- web  172.18.0.2 : 8000
     |-- db   172.18.0.3 : 5432    not published: unreachable from outside
```

```python
class Network:
    def __init__(self):
        self.addresses, self.listening, self.published = {}, set(), {}

    def run(self, name, port, publish=None):
        self.addresses[name] = f"172.18.0.{len(self.addresses) + 2}"
        self.listening.add((name, port))
        if publish:
            if publish in self.published:
                raise ValueError(f"host port {publish} is already allocated")
            self.published[publish] = (name, port)

    def from_inside(self, source, host, port):
        target = source if host == "localhost" else host
        return f"reached {target}" if (target, port) in self.listening else "connection refused"

    def from_outside(self, host_port):
        if host_port not in self.published:
            return "connection refused"
        return f"reached {self.published[host_port][0]}"

net = Network()
net.run("web", 8000, publish=8080)
net.run("db", 5432)
print(net.addresses)                                 # {'web': '172.18.0.2', 'db': '172.18.0.3'}
print(net.from_inside("web", "db", 5432))            # reached db
print(net.from_inside("web", "localhost", 5432))     # connection refused
print(net.from_outside(8080))                        # reached web
print(net.from_outside(5432))                        # connection refused
```

Three rules follow:

- **`localhost` inside a container is that container.** Reach another one by its **name**, which the runtime's built-in DNS resolves on user-defined networks.
- **Publishing** (`-p 8080:8000`) is what exposes a port. `EXPOSE` in a Dockerfile only documents it.
- A server must listen on `0.0.0.0`, not `127.0.0.1`, or published traffic cannot reach it.

Across several machines, an **overlay** network or routed network gives containers addresses that work everywhere. In Kubernetes each **pod** (one or more containers sharing a network) gets its own IP, and a **Service** gives a stable name in front of pods that come and go.

## 6. Orchestration: placing containers

With many machines something must choose where each container goes. A **scheduler** filters out machines that cannot fit the request, then scores the rest.

```python
def schedule(pods, nodes, strategy="spread"):
    free = dict(nodes)                       # node -> free memory in GB
    placement = {}
    for pod, need in pods:
        fits = [n for n in sorted(free) if free[n] >= need]          # filter
        if not fits:
            placement[pod] = "pending"
            continue
        pick = max if strategy == "spread" else min                  # score
        node = pick(fits, key=lambda n: free[n])
        free[node] -= need
        placement[pod] = node
    return placement

nodes = {"n1": 8, "n2": 8}
pods = [("a", 3), ("b", 3), ("c", 6)]
print(schedule(pods, nodes, "spread"))   # {'a': 'n1', 'b': 'n2', 'c': 'pending'}
print(schedule(pods, nodes, "pack"))     # {'a': 'n1', 'b': 'n1', 'c': 'n2'}
```

**Spreading** survives a machine failure better; **packing** leaves room for big jobs and can use fewer machines. Real schedulers combine many scores. Note that scheduling uses the **requested** amount, not what is actually used.

## 7. The reconciliation loop

You do not tell an orchestrator "start a container". You declare **desired state** ("three copies of web, version 2"), and a controller repeatedly compares it with **actual state** and fixes the difference. A thermostat does the same.

```python
def reconcile(desired, running):
    """desired: (replicas, version). running: {name: version}. Makes ONE corrective action."""
    replicas, version = desired
    current = sorted(n for n, v in running.items() if v == version)
    old = sorted(n for n, v in running.items() if v != version)
    if len(current) < replicas and len(running) <= replicas:       # room for one surge container
        number = 1
        while f"web-{number}" in running:
            number += 1
        running[f"web-{number}"] = version
        return f"start web-{number} {version}"
    if old:
        del running[old[0]]
        return f"stop {old[0]}"
    if len(current) > replicas:
        del running[current[-1]]
        return f"stop {current[-1]}"
    return None

def converge(desired, running):
    actions = []
    while (action := reconcile(desired, running)):
        actions.append(action)
    return actions

running = {}
print(converge((3, "v1"), running))
# ['start web-1 v1', 'start web-2 v1', 'start web-3 v1']
del running["web-2"]                      # a container crashes
print(converge((3, "v1"), running))
# ['start web-2 v1']
print(converge((2, "v1"), running))       # scale down
# ['stop web-3']
```

Nobody wrote a "handle crash" procedure: the same comparison covers first start, crashes and scaling. Changing the version gives a **rolling update** for free:

```python
for action in converge((2, "v2"), running):
    print(action)
# start web-3 v2
# stop web-1
# start web-1 v2
# stop web-2
print(sorted(running.items()))   # [('web-1', 'v2'), ('web-3', 'v2')]
```

At every step at least two containers existed: one extra is started before an old one is stopped. A real orchestrator also waits for the new one to pass its **readiness check** before removing the old one.

## 8. Health checks and what changes in real systems

| Check | Question | On failure |
|-------|----------|------------|
| Liveness | is it stuck? | restart it |
| Readiness | can it serve now? | stop sending it traffic |
| Startup | has it finished starting? | hold the other checks |

- **Docker Compose** describes several containers on one machine; **Kubernetes** manages a cluster of them.
- Kubernetes splits the loop into many controllers, stores desired state in a replicated database (etcd, which relies on [consensus](../../11-distributed-systems/README.md)), and runs an agent on each node.
- **Requests** reserve capacity for scheduling; **limits** are enforced by cgroups. Too much memory gets the container killed; too much CPU gets it throttled.
- Stateful services need **volumes** that follow them, stable names and careful upgrades. Many teams use a managed database instead.

## 9. Common mistakes

- `COPY . .` before installing dependencies, so every code change reinstalls them.
- Expecting `RUN rm` to shrink an image or remove a secret.
- Deploying `latest`.
- Using `localhost` to reach another container.
- Listening only on `127.0.0.1` and then publishing the port.
- A liveness check that fails when the database is down, so every copy restarts at once.
- Setting no resource requests, so the scheduler overfills machines.
- Editing a running container by hand: the next reconciliation or restart discards it.

## 10. Two real-world examples

**Example 1: builds that took many minutes.** Every commit reinstalled all dependencies. Copying the lock file and installing before copying the source let the cache be reused, and only the last small layer was rebuilt.

**Example 2: a rollout that stopped itself.** A new version crashed at start because of a missing setting. Its readiness check never passed, so the orchestrator did not remove more old copies. Users saw no outage and the team rolled back.

## 11. Practice

1. In the careful recipe, change the dependencies. Which steps are rebuilt?
2. A layer adds a 50 MB file and the next layer deletes it. What are `image_size` and `visible_size` with a 80 MB base?
3. Publish two containers on host port 8080 with `Network`. What happens?
4. Schedule pods of 5, 5 and 5 GB on two 8 GB nodes. What is left pending?
5. Set the desired replicas to 0. What does `converge` do to `running`?
6. Why deploy by digest rather than by tag?

<details>
<summary>Solutions</summary>

1. ```python
   cache = set(); build(careful("v1", "flask"), cache)
   show(build(careful("v1", "django"), cache))
   # cached FROM python
   # built  COPY requirements.txt .
   # built  RUN pip install
   # built  COPY . .
   ```
2. ```python
   layers = [base, {"data": 50}, {"data": DELETED}]
   print(image_size(layers), visible_size(layers))   # 130 80
   ```
3. ```python
   net2 = Network(); net2.run("a", 80, publish=8080)
   try:
       net2.run("b", 80, publish=8080)
   except ValueError as error:
       print(error)   # host port 8080 is already allocated
   ```
4. ```python
   print(schedule([("a", 5), ("b", 5), ("c", 5)], nodes))   # {'a': 'n1', 'b': 'n2', 'c': 'pending'}
   ```
   There is 6 GB free in total, but no single node has 5.
5. ```python
   print(converge((0, "v2"), running), running)   # ['stop web-3', 'stop web-1'] {}
   ```
6. A tag can be moved to different content; a digest always names the same bytes, so all machines match and a rollback is exact.

</details>

## 12. Check yourself

1. When is a build step taken from the cache?
2. Why does deleting a file in a later layer not shrink the image?
3. What does a multi-stage build achieve?
4. What does `localhost` mean inside a container?
5. What two steps does a scheduler perform?
6. What is a reconciliation loop?
7. What is the difference between liveness and readiness?

<details>
<summary>Answers</summary>

1. When the instruction, the files it uses and all earlier steps are unchanged.
2. Earlier layers are immutable; the deletion is only a marker that hides the file.
3. Build tools stay in the builder image; only the results are copied into a small final image.
4. The container itself, not the host or a neighbour.
5. Filter machines that can fit the container, then score them and pick one.
6. A controller that repeatedly compares desired with actual state and acts to close the gap.
7. Failing liveness restarts the container; failing readiness only removes it from traffic.

</details>

[Back to Operating systems](../README.md)
