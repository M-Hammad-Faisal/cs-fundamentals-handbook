# Container Orchestration: Exercises

These problems go with the [Container Orchestration lesson](README.md). Try each one before opening its solution.

## Problems

### Objects, Control Loops and Scheduling

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import copy

class Conflict(Exception):
    pass

class Store:
    def __init__(self):
        self.objects, self.version = {}, 0

    def put(self, kind, name, spec, expected=None):
        current = self.objects.get((kind, name))
        if expected is not None and (current is None or current["version"] != expected):
            raise Conflict(f"{kind}/{name} changed since you read it")
        self.version += 1
        self.objects[(kind, name)] = {"spec": copy.deepcopy(spec), "version": self.version}

    def get(self, kind, name):
        return copy.deepcopy(self.objects[(kind, name)])

    def names(self, kind):
        return sorted(n for k, n in self.objects if k == kind)

    def delete(self, kind, name):
        del self.objects[(kind, name)]

store = Store()
store.put("Deployment", "web", {"replicas": 3, "image": "web:1"})
mine = store.get("Deployment", "web")
theirs = store.get("Deployment", "web")
store.put("Deployment", "web", {"replicas": 5, "image": "web:1"}, expected=theirs["version"])
try:
    store.put("Deployment", "web", {"replicas": 3, "image": "web:2"}, expected=mine["version"])
except Conflict as error:
    print(error)
# Deployment/web changed since you read it

def deployment_controller(store):
    for name in store.names("Deployment"):
        spec = store.get("Deployment", name)["spec"]
        rs = f"{name}-{spec['image'].replace(':', '-')}"
        wanted = {"replicas": spec["replicas"], "image": spec["image"], "owner": name}
        if rs not in store.names("ReplicaSet") or store.get("ReplicaSet", rs)["spec"] != wanted:
            store.put("ReplicaSet", rs, wanted)
            return f"deployment: set ReplicaSet {rs} to {spec['replicas']}"

def replicaset_controller(store):
    for rs in store.names("ReplicaSet"):
        spec = store.get("ReplicaSet", rs)["spec"]
        pods = [p for p in store.names("Pod") if store.get("Pod", p)["spec"]["owner"] == rs]
        if len(pods) < spec["replicas"]:
            number = 1
            while f"{rs}-{number}" in store.names("Pod"):
                number += 1
            store.put("Pod", f"{rs}-{number}", {"owner": rs, "node": None})
            return f"replicaset: create pod {rs}-{number}"
        if len(pods) > spec["replicas"]:
            store.delete("Pod", pods[-1])
            return f"replicaset: delete pod {pods[-1]}"

def scheduler(store, nodes=("n1", "n2")):
    pods = [store.get("Pod", p)["spec"] for p in store.names("Pod")]
    for name in store.names("Pod"):
        spec = store.get("Pod", name)["spec"]
        if spec["node"] is None:
            spec["node"] = min(sorted(nodes), key=lambda n: sum(p["node"] == n for p in pods))
            store.put("Pod", name, spec)
            return f"scheduler: put {name} on {spec['node']}"

def run(store, controllers, limit=100):
    log = []
    for _ in range(limit):
        for control in controllers:
            action = control(store)
            if action:
                log.append(action)
                break
        else:
            return log
    raise RuntimeError("did not converge")

loops = [deployment_controller, replicaset_controller, scheduler]
store = Store()
store.put("Deployment", "web", {"replicas": 2, "image": "web:1"})
run(store, loops)

store.delete("Pod", "web-web-1-1")
run(store, loops)

def edge_triggered(running, events):
    for event in events:
        if event == "pod died":
            running += 1          # start a replacement
    return running

def level_triggered(running, desired=3):
    return running + (desired - running)

running = 3 - 2                                       # two pods died
# edge: 2
# level: 3

def fits(pod, node, placed):
    used_cpu = sum(p["cpu"] for p in placed)
    used_mem = sum(p["mem"] for p in placed)
    if used_cpu + pod["cpu"] > node["cpu"]:
        return "not enough CPU"
    if used_mem + pod["mem"] > node["mem"]:
        return "not enough memory"
    if node.get("taint") and node["taint"] not in pod.get("tolerations", ()):
        return f"taint {node['taint']}"
    if pod.get("selector") and pod["selector"] not in node.get("labels", ()):
        return f"missing label {pod['selector']}"
    if pod.get("apart") and any(p["app"] == pod["app"] for p in placed):
        return "anti-affinity"
    return None

def schedule(pod, nodes, placement):
    reasons, candidates = {}, []
    for name in sorted(nodes):
        why = fits(pod, nodes[name], placement[name])
        if why:
            reasons[name] = why
        else:
            free = nodes[name]["cpu"] - sum(p["cpu"] for p in placement[name]) - pod["cpu"]
            candidates.append((free / nodes[name]["cpu"], name))
    if not candidates:
        return None, reasons
    best = max(candidates, key=lambda c: c[0])[1]      # spread: most free CPU share
    placement[best].append(pod)
    return best, reasons

nodes = {"a": {"cpu": 2000, "mem": 4096, "labels": ("ssd",)},
         "b": {"cpu": 4000, "mem": 8192},
         "g": {"cpu": 8000, "mem": 16384, "taint": "gpu"}}
placement = {name: [] for name in nodes}
web = {"app": "web", "cpu": 500, "mem": 512, "apart": True}
for _ in range(3):
    print(schedule(web, nodes, placement))
# ('b', {'g': 'taint gpu'})
# ('a', {'b': 'anti-affinity', 'g': 'taint gpu'})
# (None, {'a': 'anti-affinity', 'b': 'anti-affinity', 'g': 'taint gpu'})

train = {"app": "train", "cpu": 6000, "mem": 8192, "tolerations": ("gpu",)}
# ('g', {'a': 'not enough CPU', 'b': 'not enough CPU'})
# ('a', {'b': 'missing label ssd', 'g': 'taint gpu'})

small = {name: {"cpu": 4000, "mem": 8192} for name in ("a", "b", "c")}
filled = {name: [{"app": "x", "cpu": 3000, "mem": 1024}] for name in small}
# 3000 millicores free in total
# None

placement = {"a": ["web-1", "web-2"], "b": ["web-3"]}
def evict(placement, dead):
    lost = placement.pop(dead)
    for pod in lost:
        target = min(sorted(placement), key=lambda n: len(placement[n]))
        placement[target].append(pod + "-new")
    return placement
```

</details>

1. In section 4, scale `web` to 0 and run the loops. What happens?
2. Change the image to `web:2` with `replicas` 2 and run the loops. Which objects exist afterwards? What is wrong?
3. Fix problem 2: write a controller that sets older ReplicaSets of the same owner to 0 replicas.
4. Nodes of 1000 and 4000 millicores are both empty. Where does a 500 millicore pod go with the spread score?
5. Why does `Store.put` with `expected` matter for two controllers?
6. Give one reason a pod can be pending while the cluster has free CPU.

<details>
<summary>Solutions</summary>

1. ```python no-run
   store.put("Deployment", "web", {"replicas": 0, "image": "web:1"})
   print(run(store, loops))
   # ['deployment: set ReplicaSet web-web-1 to 0', 'replicaset: delete pod web-web-1-2', 'replicaset: delete pod web-web-1-1']
   ```
2. ```python no-run
   store.put("Deployment", "web", {"replicas": 2, "image": "web:1"})
   run(store, loops)
   store.put("Deployment", "web", {"replicas": 2, "image": "web:2"})
   run(store, loops)
   print(store.names("ReplicaSet"))
   print(len(store.names("Pod")))
   # ['web-web-1', 'web-web-2']
   # 4
   ```
   Both ReplicaSets keep 2 pods: this simple controller never retires the old one.
3. ```python no-run
   def retire_old(store):
       for rs in store.names("ReplicaSet"):
           spec = store.get("ReplicaSet", rs)["spec"]
           current = store.get("Deployment", spec["owner"])["spec"]["image"]
           if spec["image"] != current and spec["replicas"]:
               store.put("ReplicaSet", rs, {**spec, "replicas": 0})
               return f"retire {rs}"

   run(store, [deployment_controller, retire_old, replicaset_controller, scheduler])
   print(store.names("Pod"))   # ['web-web-2-1', 'web-web-2-2']
   ```
   This stops everything old at once. A real rolling update does it gradually (next lesson).
4. To the 4000 node: it would have 3500 of 4000 free (0.88) against 500 of 1000 (0.5).
5. Each may act on stale data; the version check makes the second writer reread instead of overwriting.
6. The free CPU is split over several nodes, or memory, a taint, a selector or anti-affinity rules the nodes out.

</details>

### Services, Probes, Rollouts and Configuration

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
from math import ceil
import base64
import hashlib, json

pods = [
    {"name": "web-1", "labels": {"app": "web", "tier": "front"}, "ip": "10.0.0.5", "ready": True},
    {"name": "web-2", "labels": {"app": "web", "tier": "front"}, "ip": "10.0.0.6", "ready": False},
    {"name": "api-1", "labels": {"app": "api"}, "ip": "10.0.0.7", "ready": True},
]

def matches(selector, labels):
    return all(labels.get(k) == v for k, v in selector.items())

def endpoints(selector, pods):
    return [p["ip"] for p in pods if matches(selector, p["labels"]) and p["ready"]]

pods[1]["ready"] = True
# ['10.0.0.5']
# ['10.0.0.5', '10.0.0.6']
# []

def simulate(health, threshold=3):
    """health: list of True/False probe results. Returns the step at which the probe trips, or None."""
    streak = 0
    for step, ok in enumerate(health):
        streak = 0 if ok else streak + 1
        if streak == threshold:
            return step
    return None

# None
# 3

def boot(ready_after, period=10, threshold=3, startup_threshold=None):
    failures = 0
    for t in range(period, 600, period):
        if t >= ready_after:
            return f"up at {t}s"
        failures += 1
        limit = startup_threshold or threshold
        if failures == limit:
            return f"killed at {t}s"

# killed at 30s
# up at 60s

def outage(liveness_checks_db, pods=4, down_for=6, threshold=3):
    restarts, streak = 0, [0] * pods
    for step in range(10):
        db_up = step >= down_for
        for i in range(pods):
            if liveness_checks_db and not db_up:
                streak[i] += 1
                if streak[i] == threshold:
                    restarts += 1
                    streak[i] = 0
            else:
                streak[i] = 0
    return restarts

# restarts when liveness checks the database: 8
# restarts when liveness checks only itself: 0

def rollout(replicas=4, surge=1, unavailable=0, new_becomes_ready=True, deadline=10):
    old, new, log = replicas, 0, []
    for step in range(1, deadline + 1):
        new += min(replicas - new, replicas + surge - old - new)      # create new pods
        ready_new = new if new_becomes_ready else 0
        old -= min(old, max(0, old + ready_new - (replicas - unavailable)))   # remove old pods
        log.append(f"step {step}: old={old} new={new} ready={old + ready_new}")
        if old == 0 and ready_new == replicas:
            return log + ["complete"]
        if not new_becomes_ready and step == 3:
            return log + ["stuck: progress deadline exceeded"]
    return log

# step 1: old=3 new=1 ready=4
# step 2: old=2 new=2 ready=4
# step 3: old=1 new=3 ready=4
# step 4: old=0 new=4 ready=4
# complete

# step 1: old=4 new=1 ready=4
# step 2: old=4 new=1 ready=4
# step 3: old=4 new=1 ready=4
# stuck: progress deadline exceeded

def desired(current, measured, target, low=2, high=10, tolerance=0.1):
    ratio = measured / target
    if abs(ratio - 1) <= tolerance:
        return current                      # close enough: do not fidget
    return max(low, min(high, ceil(current * ratio)))

for current, cpu in [(4, 90), (4, 63), (4, 30), (4, 5), (8, 100)]:
    print(current, cpu, "->", desired(current, cpu, target=60))
# 4 90 -> 6
# 4 63 -> 4
# 4 30 -> 2
# 4 5 -> 2
# 8 100 -> 10

def stabilised(recommendations, window=3):
    result = []
    for i in range(len(recommendations)):
        result.append(max(recommendations[max(0, i - window + 1): i + 1]))
    return result

encoded = base64.b64encode(b"s3cr3t-password").decode()
# czNjcjN0LXBhc3N3b3Jk
# s3cr3t-password

config = {"LOG_LEVEL": "info"}
env = dict(config)                     # copied at start
config["LOG_LEVEL"] = "debug"

def checksum(data):
    return hashlib.sha256(json.dumps(data, sort_keys=True).encode()).hexdigest()[:8]

# info
# False
```

</details>

1. Which pods does the selector `{"app": "web", "tier": "back"}` match in section 2?
2. With period 10 and threshold 3, how long may a program take to start with only a liveness probe?
3. Run `rollout(replicas=4, surge=0, unavailable=1)`. What is the lowest ready count?
4. Using `desired`, what happens with 3 pods, measured 200, target 50?
5. Why is `replicas` 10 not enough if each pod requests 1 CPU and there are two 4-CPU nodes?
6. How would you make pods restart when a Secret changes?

<details>
<summary>Solutions</summary>

1. ```python no-run
   print(endpoints({"app": "web", "tier": "back"}, pods))   # []
   ```
   None: every label in the selector must match.
2. At most 30 seconds in this model: the check at 30 seconds is the last chance, and failing it is the third failure.
   ```python no-run
   print(boot(29), "|", boot(30), "|", boot(31))   # up at 30s | up at 30s | killed at 30s
   ```
3. ```python no-run
   print("\n".join(rollout(surge=0, unavailable=1)))
   # step 1: old=3 new=0 ready=3
   # step 2: old=2 new=1 ready=3
   # step 3: old=1 new=2 ready=3
   # step 4: old=0 new=3 ready=3
   # step 5: old=0 new=4 ready=4
   # complete
   ```
   Three. With no surge, an old pod must go before its replacement can be created. (This model lets a new pod become ready within one step; a real one takes as long as the program needs.)
4. ```python no-run
   print(desired(3, 200, 50))   # 10
   ```
   The formula asks for 12, and the maximum caps it at 10.
5. The nodes offer at most 8 CPU (less in practice, since system components need some), so at least two pods stay pending.
6. Put a checksum of the Secret's content in the pod template, so a change triggers a rolling update.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Objects, Control Loops and Scheduling](01-objects-control-loops-and-scheduling.md) · [Services, Probes, Rollouts and Configuration](02-services-probes-rollouts-and-configuration.md)
