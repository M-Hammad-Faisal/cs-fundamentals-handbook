# Objects, Control Loops and Scheduling

**Prerequisites:** [containers](../../06-operating-systems/containers/README.md) and [images, networking and orchestration](../../06-operating-systems/containers/02-images-networking-and-orchestration.md). **You will learn:** how an orchestrator stores **declarative objects**, how **control loops** turn them into running containers, why those loops compare states instead of reacting to events, and how a **scheduler** chooses a machine.

The names follow Kubernetes, the most widely used orchestrator. The code is a teaching model in plain Python, not how Kubernetes is written.

## 1. In plain words

You tell a restaurant manager "keep three waiters on the floor". You do not phone to say "call Sam in" each time somebody goes home sick. The manager counts, notices the gap and fills it. That standing instruction is **declarative**. "Call Sam in" is **imperative**.

## 2. Declarative objects

An object is a record with a name, a **spec** (what you want) and a **status** (what is true now). In a real cluster you write it as YAML. This example is illustrative and is not run here:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels: {app: web}
  template:
    metadata:
      labels: {app: web}
    spec:
      containers:
        - name: web
          image: example/web:1.4
          resources:
            requests: {cpu: "250m", memory: "256Mi"}
```

`250m` means 250 thousandths of a CPU core, and `Mi` means units of 1,048,576 bytes.

| Object | Meaning |
|--------|---------|
| **Pod** | one or more containers that share a network address and are placed together; the unit of scheduling |
| **ReplicaSet** | keep N pods that match a label selector |
| **Deployment** | manage ReplicaSets so that versions can be rolled out and back |
| **Node** | a machine that runs pods |

Pods are disposable. They are not repaired; they are replaced, with a new name and usually a new address.

## 3. The store of desired state

Everything goes through one API, which saves objects in a replicated database. Each object carries a version number. An update must say which version it read, so two writers cannot silently overwrite each other (**optimistic concurrency**).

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
```

The loser reads again and reapplies its change. Without the check, the scale-up to 5 would have vanished.

## 4. Control loops

A **controller** repeats three things: read desired state, read actual state, act to close the gap. Kubernetes runs many small controllers, each caring about one kind of object, and they cooperate only through the store.

```python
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
print("\n".join(run(store, loops)))
# deployment: set ReplicaSet web-web-1 to 2
# replicaset: create pod web-web-1-1
# replicaset: create pod web-web-1-2
# scheduler: put web-web-1-1 on n1
# scheduler: put web-web-1-2 on n2
```

Nothing called anything else directly. The Deployment controller wrote a ReplicaSet; the ReplicaSet controller saw it and wrote pods; the scheduler saw pods with no node. On each node an agent (the **kubelet**) then starts the containers.

### 4.1 Self-healing

Delete a pod and run the same loops.

```python
store.delete("Pod", "web-web-1-1")
print("\n".join(run(store, loops)))
# replicaset: create pod web-web-1-1
# scheduler: put web-web-1-1 on n1
print(run(store, loops))   # []
```

(Our model reuses the free number; a real cluster gives the replacement a fresh random suffix.) The second run does nothing: when actual equals desired, a controller is idle. This property is called **idempotence**.

### 4.2 Why compare levels, not react to events

An **edge-triggered** design reacts to each change message. A **level-triggered** design looks at the current state. Lose one message and see.

```python
def edge_triggered(running, events):
    for event in events:
        if event == "pod died":
            running += 1          # start a replacement
    return running

def level_triggered(running, desired=3):
    return running + (desired - running)

running = 3 - 2                                       # two pods died
print("edge:", edge_triggered(running, ["pod died"]))   # only one message arrived
print("level:", level_triggered(running))
# edge: 2
# level: 3
```

Controllers still use change notifications to wake up quickly, but each pass compares full states, so a missed or repeated message does no harm. A periodic resync catches anything else.

## 5. Scheduling

The scheduler takes each unassigned pod and does two things.

1. **Filter**: remove nodes that cannot take it (not enough unrequested CPU or memory, a restriction it does not tolerate, a required label missing).
2. **Score**: rank the rest and pick the best.

It works from **requests**, the amounts a pod reserves, not from what is being used at that moment.

```python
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
```

CPU is counted in millicores and memory in mebibytes. The third copy is left **pending**: two nodes already hold a copy and the third has a **taint**, a mark that repels pods unless they carry a matching **toleration**. A pending pod is not an error state; the scheduler tries again when something changes.

```python
train = {"app": "train", "cpu": 6000, "mem": 8192, "tolerations": ("gpu",)}
print(schedule(train, nodes, placement))
print(schedule({"app": "db", "cpu": 500, "mem": 512, "selector": "ssd"}, nodes, placement))
# ('g', {'a': 'not enough CPU', 'b': 'not enough CPU'})
# ('a', {'b': 'missing label ssd', 'g': 'taint gpu'})
```

A toleration **allows** a tainted node; it does not require it. To require a node, use a selector or affinity rule.

### 5.1 Fragmentation

Free capacity can be plentiful in total and useless in pieces.

```python
small = {name: {"cpu": 4000, "mem": 8192} for name in ("a", "b", "c")}
filled = {name: [{"app": "x", "cpu": 3000, "mem": 1024}] for name in small}
print(sum(small[n]["cpu"] - 3000 for n in small), "millicores free in total")
print(schedule({"app": "y", "cpu": 2000, "mem": 512}, small, filled)[0])
# 3000 millicores free in total
# None
```

Packing tightly (choosing the fullest node that fits) leaves large holes for large pods; spreading survives a node failure better. Real schedulers weigh several scores together.

### 5.2 When a node dies

The control plane stops hearing from the node, marks it not ready, and after a delay its pods are removed and replaced elsewhere. The delay exists because a silent node may only be cut off: it cannot be told apart from a dead one. See [failure detection](../../11-distributed-systems/failure-detection/README.md).

```python
placement = {"a": ["web-1", "web-2"], "b": ["web-3"]}
def evict(placement, dead):
    lost = placement.pop(dead)
    for pod in lost:
        target = min(sorted(placement), key=lambda n: len(placement[n]))
        placement[target].append(pod + "-new")
    return placement

print(evict(placement, "a"))   # {'b': ['web-3', 'web-1-new', 'web-2-new']}
```

## 6. What changes in real systems

- The API server is the only component that talks to the database (etcd in Kubernetes), which uses [consensus](../../11-distributed-systems/README.md) so that the cluster survives losing a member.
- Controllers **watch** for changes instead of rescanning everything, and put work into queues with retries and backoff.
- Ownership references let deleting a Deployment delete its ReplicaSets and pods.
- **Custom resources** plus your own controller (an **operator**) apply the same pattern to databases and other systems.
- Priorities let an important pod **preempt** less important ones.

## 7. Common mistakes

- Creating bare pods in production: nothing replaces them.
- Editing a pod by hand and expecting the change to survive.
- Setting no requests, so the scheduler thinks every node has room.
- Requests far above real use, so the cluster looks full while idle.
- Believing a toleration attracts a pod to a node.
- Labels that overlap between two selectors, so two controllers fight over the same pods.

## 8. Two real-world examples

**Example 1: the pod that would not start.** A new service stayed pending. The events showed that no node had enough unrequested memory: the team had copied a request of several gigabytes from another service.

**Example 2: the manual fix that vanished.** Someone deleted a misbehaving pod and patched another by hand. The replacement came from the template without the patch. The lasting fix was to change the template.

## 9. Practice

1. In section 4, scale `web` to 0 and run the loops. What happens?
2. Change the image to `web:2` with `replicas` 2 and run the loops. Which objects exist afterwards? What is wrong?
3. Fix problem 2: write a controller that sets older ReplicaSets of the same owner to 0 replicas.
4. Nodes of 1000 and 4000 millicores are both empty. Where does a 500 millicore pod go with the spread score?
5. Why does `Store.put` with `expected` matter for two controllers?
6. Give one reason a pod can be pending while the cluster has free CPU.

<details>
<summary>Solutions</summary>

1. ```python
   store.put("Deployment", "web", {"replicas": 0, "image": "web:1"})
   print(run(store, loops))
   # ['deployment: set ReplicaSet web-web-1 to 0', 'replicaset: delete pod web-web-1-2', 'replicaset: delete pod web-web-1-1']
   ```
2. ```python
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
3. ```python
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

## 10. Check yourself

1. What is the difference between spec and status?
2. What is a pod?
3. What three things does a control loop do?
4. Why is level-triggered logic robust?
5. What are the two phases of scheduling?
6. Does the scheduler look at requests or at current use?
7. What do a taint and a toleration do?

<details>
<summary>Answers</summary>

1. Spec is what you want; status is what is observed.
2. One or more containers placed together that share a network address.
3. Read desired state, read actual state, act on the difference.
4. It looks at current state, so lost or duplicated messages do not matter.
5. Filtering nodes that can take the pod, then scoring them.
6. Requests.
7. A taint repels pods from a node; a toleration lets a pod ignore that taint.

</details>

[Back to Cloud And DevOps](../README.md)
