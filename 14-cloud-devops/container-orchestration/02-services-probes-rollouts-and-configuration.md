# Services, Probes, Rollouts and Configuration

**Prerequisites:** [objects, control loops and scheduling](01-objects-control-loops-and-scheduling.md), [service discovery](../../11-distributed-systems/service-discovery/README.md). **You will learn:** how a **Service** gives a stable address to changing pods, what **liveness**, **readiness** and **startup** probes do, how a **rolling update** uses readiness, how an **autoscaling object** computes a replica count, and how **configuration and secrets** reach a program.

The code is a teaching model in plain Python with Kubernetes names.

## 1. In plain words

A shop has one phone number, and whoever is on shift and ready to answer picks up. The number is the **Service**, the staff are **pods**, "ready to answer" is **readiness**, and "has fainted at the desk and needs replacing" is **liveness**.

## 2. Services and labels

Pods come and go with new addresses. A Service selects pods by **labels** and keeps a list of **endpoints**: the addresses of the matching pods that are ready.

```python
pods = [
    {"name": "web-1", "labels": {"app": "web", "tier": "front"}, "ip": "10.0.0.5", "ready": True},
    {"name": "web-2", "labels": {"app": "web", "tier": "front"}, "ip": "10.0.0.6", "ready": False},
    {"name": "api-1", "labels": {"app": "api"}, "ip": "10.0.0.7", "ready": True},
]

def matches(selector, labels):
    return all(labels.get(k) == v for k, v in selector.items())

def endpoints(selector, pods):
    return [p["ip"] for p in pods if matches(selector, p["labels"]) and p["ready"]]

print(endpoints({"app": "web"}, pods))
pods[1]["ready"] = True
print(endpoints({"app": "web"}, pods))
print(endpoints({"app": "wbe"}, pods))
# ['10.0.0.5']
# ['10.0.0.5', '10.0.0.6']
# []
```

A typo in a selector is not an error: the Service simply has no endpoints. Clients use the Service's name (through cluster DNS), and traffic is spread over the endpoints. Services are the built-in form of [server-side discovery](../../11-distributed-systems/service-discovery/01-registries-health-checks-and-ttls.md). Exposing services outside the cluster uses further objects such as a load-balancer Service or an Ingress or Gateway.

## 3. Probes

The node agent checks each container, by running a command, opening a connection or making an HTTP request.

| Probe | Question | On repeated failure |
|-------|----------|---------------------|
| Startup | has it finished starting? | restart; the other probes wait until it succeeds |
| Readiness | should it get traffic now? | removed from endpoints, not restarted |
| Liveness | is it stuck for good? | container restarted |

A probe acts only after several failures in a row (the **failure threshold**), so one slow reply is forgiven.

```python
def simulate(health, threshold=3):
    """health: list of True/False probe results. Returns the step at which the probe trips, or None."""
    streak = 0
    for step, ok in enumerate(health):
        streak = 0 if ok else streak + 1
        if streak == threshold:
            return step
    return None

print(simulate([True, False, False, True, False, False, True]))
print(simulate([True, False, False, False, True]))
# None
# 3
```

### 3.1 The slow starter

A program that needs 60 seconds to load is checked every 10 seconds with a threshold of 3. With only a liveness probe it is killed before it can finish, forever.

```python
def boot(ready_after, period=10, threshold=3, startup_threshold=None):
    failures = 0
    for t in range(period, 600, period):
        if t >= ready_after:
            return f"up at {t}s"
        failures += 1
        limit = startup_threshold or threshold
        if failures == limit:
            return f"killed at {t}s"

print(boot(60))
print(boot(60, startup_threshold=30))
# killed at 30s
# up at 60s
```

A startup probe with a generous threshold buys time, while the liveness probe stays strict afterwards.

### 3.2 The restart storm

Suppose the liveness probe also checks the database, and the database is unavailable for a while.

```python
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

print("restarts when liveness checks the database:", outage(True))
print("restarts when liveness checks only itself:", outage(False))
# restarts when liveness checks the database: 8
# restarts when liveness checks only itself: 0
```

The restarts achieve nothing: the database is what is broken. Liveness should test only the process itself. A dependency problem belongs in readiness, and even there think twice: if every pod becomes unready, the Service has no endpoints at all.

## 4. Rolling updates

A Deployment changes versions by growing a new ReplicaSet and shrinking the old one, within two limits: `maxSurge` (extra pods allowed) and `maxUnavailable` (pods that may be missing from the ready count). A new pod counts only once it is **ready**.

```python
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

print("\n".join(rollout()))
# step 1: old=3 new=1 ready=4
# step 2: old=2 new=2 ready=4
# step 3: old=1 new=3 ready=4
# step 4: old=0 new=4 ready=4
# complete
```

Now a version that never becomes ready:

```python
print("\n".join(rollout(new_becomes_ready=False)))
# step 1: old=4 new=1 ready=4
# step 2: old=4 new=1 ready=4
# step 3: old=4 new=1 ready=4
# stuck: progress deadline exceeded
```

Four old pods keep serving. The update stalls, is reported as not progressing, and waits for someone (or a tool) to roll back. **This safety depends entirely on the readiness probe telling the truth.** With no probe, a container counts as ready as soon as it starts.

Removing a pod also needs care: it gets a `SIGTERM` and should finish its requests while it drops out of the endpoints. The [service discovery lesson](../../11-distributed-systems/service-discovery/03-rolling-deploys-retries-and-circuit-breakers.md) works through that race.

## 5. The autoscaling object

A **HorizontalPodAutoscaler** is one more declarative object: a target, a minimum and a maximum. Its controller measures and then edits the Deployment's replica count. Its basic rule is to scale in proportion to how far the measurement is from the target.

```python
from math import ceil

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
```

CPU here is the average percentage of each pod's **request**, so a missing request makes the percentage undefined. Scaling down too eagerly causes flapping, so controllers usually remember recent recommendations and use the highest over a window.

```python
def stabilised(recommendations, window=3):
    result = []
    for i in range(len(recommendations)):
        result.append(max(recommendations[max(0, i - window + 1): i + 1]))
    return result

print(stabilised([8, 3, 8, 3, 3, 3, 3]))   # [8, 8, 8, 8, 8, 3, 3]
```

More pods need somewhere to go. Adding **nodes** is a separate job, done by a cluster autoscaler.

## 6. Configuration and secrets

Build one image and run it in every environment; put the differences outside. A **ConfigMap** holds ordinary settings and a **Secret** holds sensitive ones. Pods receive them as environment variables or as files.

A Secret's value is **encoded**, not encrypted.

```python
import base64

encoded = base64.b64encode(b"s3cr3t-password").decode()
print(encoded)
print(base64.b64decode(encoded).decode())
# czNjcjN0LXBhc3N3b3Jk
# s3cr3t-password
```

Anyone who can read the object can decode it. Protect Secrets with access rules, encryption of the stored data, and often an external secret manager. Never commit them to Git.

Environment variables are read when a container starts. Changing the ConfigMap does not change a running process.

```python
import hashlib, json

config = {"LOG_LEVEL": "info"}
env = dict(config)                     # copied at start
config["LOG_LEVEL"] = "debug"
print(env["LOG_LEVEL"])

def checksum(data):
    return hashlib.sha256(json.dumps(data, sort_keys=True).encode()).hexdigest()[:8]

print(checksum(env) == checksum(config))
# info
# False
```

A common technique is to put that checksum into the pod template. A config change then changes the template, and the ordinary rolling update restarts pods safely. Mounted files are updated in place after a delay, but the program must notice and reload them.

## 7. What changes in real systems

- Endpoint changes take time to reach every node, so a removed pod can still receive a few requests.
- Autoscaling can use request rate or queue length, not only CPU.
- A **PodDisruptionBudget** limits how many pods a planned node drain may take at once.
- Databases and other stateful services use **StatefulSets**, with stable names and their own storage.
- **Namespaces** and role-based access control separate teams and limit who can read Secrets.

## 8. Common mistakes

- A liveness probe that depends on a database or another service.
- No readiness probe, so traffic reaches a program that is still loading.
- A Service selector that does not match the pod labels.
- Thinking base64 protects a secret.
- Expecting a ConfigMap edit to reconfigure running processes.
- An autoscaler on a Deployment with no CPU requests, or a `maxReplicas` the nodes cannot hold.
- Setting `replicas` by hand (or in every deploy) while an autoscaler also manages it.

## 9. Two real-world examples

**Example 1: empty Service.** After renaming a label, a team saw connection errors although every pod was healthy. The endpoint list was empty because the selector still used the old label.

**Example 2: the recovery that restarted everything.** A short database fault made all pods fail liveness and restart together, then reconnect together and overload the database again. Moving the check to readiness and adding backoff ended the loop.

## 10. Practice

1. Which pods does the selector `{"app": "web", "tier": "back"}` match in section 2?
2. With period 10 and threshold 3, how long may a program take to start with only a liveness probe?
3. Run `rollout(replicas=4, surge=0, unavailable=1)`. What is the lowest ready count?
4. Using `desired`, what happens with 3 pods, measured 200, target 50?
5. Why is `replicas` 10 not enough if each pod requests 1 CPU and there are two 4-CPU nodes?
6. How would you make pods restart when a Secret changes?

<details>
<summary>Solutions</summary>

1. ```python
   print(endpoints({"app": "web", "tier": "back"}, pods))   # []
   ```
   None: every label in the selector must match.
2. At most 30 seconds in this model: the check at 30 seconds is the last chance, and failing it is the third failure.
   ```python
   print(boot(29), "|", boot(30), "|", boot(31))   # up at 30s | up at 30s | killed at 30s
   ```
3. ```python
   print("\n".join(rollout(surge=0, unavailable=1)))
   # step 1: old=3 new=0 ready=3
   # step 2: old=2 new=1 ready=3
   # step 3: old=1 new=2 ready=3
   # step 4: old=0 new=3 ready=3
   # step 5: old=0 new=4 ready=4
   # complete
   ```
   Three. With no surge, an old pod must go before its replacement can be created. (This model lets a new pod become ready within one step; a real one takes as long as the program needs.)
4. ```python
   print(desired(3, 200, 50))   # 10
   ```
   The formula asks for 12, and the maximum caps it at 10.
5. The nodes offer at most 8 CPU (less in practice, since system components need some), so at least two pods stay pending.
6. Put a checksum of the Secret's content in the pod template, so a change triggers a rolling update.

</details>

## 11. Check yourself

1. What does a Service give you?
2. What happens when readiness fails? When liveness fails?
3. What is a startup probe for?
4. Why can a bad version stall a rollout without an outage?
5. What is the autoscaler's basic formula?
6. Why is there a tolerance and a stabilisation window?
7. Is a Secret encrypted because it is base64?
8. When does a changed environment variable take effect?

<details>
<summary>Answers</summary>

1. A stable name and address in front of the ready pods that match a selector.
2. Readiness: removed from endpoints. Liveness: restarted.
3. To allow a slow start without loosening the liveness probe.
4. New pods never become ready, so old ones are not removed beyond the limit.
5. Current replicas times measured divided by target, rounded up, within the bounds.
6. To stop constant small changes and flapping.
7. No, it is only encoded.
8. When the container is restarted or replaced.

</details>

[Back to Cloud And DevOps](../README.md)
