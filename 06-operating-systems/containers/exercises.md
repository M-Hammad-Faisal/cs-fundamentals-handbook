# Containers: Exercises

These problems go with the [Containers lesson](README.md). Try each one before opening its solution.

The code parts need only the standard library; the namespace experiments need Linux (or a Linux container) and are described in words.

## Problems

1. **Exit codes.** A container exits with code 137, another with 143, another with 0. Say what each means, and compute the signal name for `137 - 128` in Python.
2. **Parse cgroup limits.** A cgroup v2 `memory.max` file contains either the word `max` or a number of bytes; `cpu.max` contains `"<quota> <period>"` in microseconds. Write `describe_memory(text)` and `cpus_allowed(text)` returning human-readable results.
3. **Content addressing.** Layers are named by the SHA-256 of their bytes. Store three layers (two identical) in a dictionary keyed by digest and show that identical content is stored once.
4. **Which Dockerfile lines create layers?** Write `count_layers(dockerfile_text)` that counts the instructions that add a filesystem layer (`RUN`, `COPY`, `ADD`).
5. **Cache invalidation.** Given the lines of a Dockerfile and the name of a changed instruction, write `rebuilt(lines, changed_index)` returning which lines must be rebuilt. Why should dependency installation come before copying the source code?
6. **Review a Dockerfile.** List at least five problems in: `FROM ubuntu:latest` / `RUN apt-get update && apt-get install -y python3 curl` / `COPY . /app` / `ENV API_KEY=abc123` / `CMD python3 /app/main.py` (run as root).
7. **Namespaces and cgroups.** For each of "container cannot see other processes", "container is limited to 256 MB", "container has its own hostname", "container cannot use more than half a CPU", say whether it is a namespace or a cgroup feature, and which one.
8. **Container or virtual machine?** Give two situations where you would choose a VM over a container for isolation, and two where a container is better.
9. **Data.** You run a database in a container and remove the container: where did the data go? Name two ways to keep it.

<details>
<summary>Solutions</summary>

**1.**
```python
import signal
print(137 - 128, signal.Signals(137 - 128).name, signal.Signals(143 - 128).name)
# 9 SIGKILL SIGTERM
```
`137` = killed by `SIGKILL` (9), most often the out-of-memory killer or `docker kill`; `143` = terminated by `SIGTERM` (15), a normal graceful stop (`docker stop`); `0` = the main process finished successfully. Exit codes above 128 mean "killed by signal (code minus 128)".

**2.**
```python
def describe_memory(text):
    text = text.strip()
    if text == "max":
        return "no memory limit"
    n = int(text)
    return f"{n / 2**20:.0f} MiB limit"

def cpus_allowed(text):
    quota, period = text.split()
    return None if quota == "max" else int(quota) / int(period)

print(describe_memory("268435456"), "|", describe_memory("max"), "|", cpus_allowed("50000 100000"), cpus_allowed("200000 100000"), cpus_allowed("max 100000"))
# 256 MiB limit | no memory limit | 0.5 2.0 None
```

**3.**
```python
import hashlib

store = {}
for layer in [b"base os files", b"python runtime", b"base os files"]:
    store.setdefault(hashlib.sha256(layer).hexdigest()[:12], layer)
print(len(store), "distinct layers stored for 3 uploaded")
# 2 distinct layers stored for 3 uploaded
```
Two images that share a base layer store and download it once.

**4.**
```python
def count_layers(dockerfile_text):
    instructions = [line.split()[0].upper() for line in dockerfile_text.splitlines() if line.strip() and not line.lstrip().startswith("#")]
    return sum(1 for i in instructions if i in {"RUN", "COPY", "ADD"})

print(count_layers("FROM python:3.13-slim\n# comment\nWORKDIR /app\nCOPY req.txt .\nRUN pip install -r req.txt\nCOPY . .\nCMD [\"python\", \"app.py\"]"))
# 3
```
`FROM` supplies the base image's layers; `WORKDIR`, `ENV`, `CMD` and `EXPOSE` only change metadata.

**5.**
```python
def rebuilt(lines, changed_index):
    return lines[changed_index:]                      # a changed instruction invalidates its own layer and EVERY later one

lines = ["FROM python:3.13-slim", "COPY requirements.txt .", "RUN pip install -r requirements.txt", "COPY . ."]
print(rebuilt(lines, 3))
print(rebuilt(lines, 1))
# ['COPY . .']
# ['COPY requirements.txt .', 'RUN pip install -r requirements.txt', 'COPY . .']
```
Source code changes constantly and dependencies rarely. Copying only `requirements.txt` first means editing code invalidates just the last layer; the slow `pip install` layer comes from the cache.

**6.** (1) `latest` tag is unpinned: builds are not reproducible. (2) Ubuntu is a large base; use a slim image. (3) `apt-get` without `--no-install-recommends` and without cleaning `/var/lib/apt/lists` bloats the image; the `update` and `install` are right to share one `RUN`. (4) `COPY . /app` copies everything including `.git` and `.env` unless a `.dockerignore` excludes them, and defeats layer caching. (5) `ENV API_KEY=abc123` bakes a secret into the image and its metadata; pass secrets at run time. (6) Runs as root; add a non-root `USER`. (7) Shell-form `CMD` runs through a shell so signals may not reach the app; use the exec form `CMD ["python3", "/app/main.py"]`. (8) No dependency pinning or health check.

**7.** Cannot see other processes: **namespace** (PID). Limited to 256 MB: **cgroup** (memory). Own hostname: **namespace** (UTS). At most half a CPU: **cgroup** (CPU quota). Namespaces change what a process *sees*; cgroups limit what it can *use*.

**8.** VM: running untrusted code from unknown customers (a stronger boundary: separate kernel behind a hypervisor); needing a different operating system or kernel version. Container: fast start and high density for many small services of the same OS; reproducible developer and CI environments.

**9.** A container's writable layer is discarded when the container is removed, so the data is gone. Keep it with a **volume** (`-v dbdata:/var/lib/postgresql/data`) or a **bind mount** of a host directory (or a managed database outside the container).

</details>

### Images, Networking and Orchestration

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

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

builder = [base, {"compiler": 300}, {"app": 20}]
final = [base, {"app": builder[-1]["app"]}]

registry, tags = {}, {}

def push(tag, content):
    digest = "sha256:" + hashlib.sha256(content.encode()).hexdigest()[:12]
    registry[digest] = content
    tags[tag] = digest
    return digest

first = push("myapp:latest", "version one")
second = push("myapp:latest", "version two")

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
converge((3, "v1"), running)
del running["web-2"]                      # a container crashes
converge((3, "v1"), running)
converge((2, "v1"), running)              # scale down

for action in converge((2, "v2"), running):
    print(action)
# start web-3 v2
# stop web-1
# start web-1 v2
# stop web-2
```

</details>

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

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Containers, Namespaces and cgroups](01-containers-and-namespaces.md) · [Images, Networking and Orchestration](02-images-networking-and-orchestration.md)
