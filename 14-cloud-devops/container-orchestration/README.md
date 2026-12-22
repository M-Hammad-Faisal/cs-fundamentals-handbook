# Container Orchestration

An orchestrator runs containers on many machines. You describe what should be running, and it keeps working to make that true: placing, restarting, connecting, updating and scaling.

## Detailed lessons

- [Objects, control loops and scheduling](01-objects-control-loops-and-scheduling.md): declarative objects, controllers, level-triggered reconciliation, filtering and scoring, node failure
- [Services, probes, rollouts and configuration](02-services-probes-rollouts-and-configuration.md): endpoints, liveness and readiness, rolling updates, the autoscaling object, config and secrets

The rest of this page is the concept overview and quick reference.

## 1. The idea

[One container](../../06-operating-systems/containers/README.md) is easy. A hundred on twenty machines is not: machines fail, traffic changes and new versions arrive. Think of a thermostat. You set 20 degrees; it keeps measuring and correcting. An orchestrator does that for "three copies of version 2, reachable under this name".

## 2. The vocabulary

Kubernetes is the best-known orchestrator, so its names are used here.

| Object | Plain meaning |
|--------|---------------|
| Node | a machine |
| Pod | containers placed together, sharing an address |
| Deployment | "keep N pods of this version, and update them gradually" |
| Service | a stable name in front of the ready pods |
| ConfigMap / Secret | settings / sensitive settings |
| HorizontalPodAutoscaler | change the pod count to follow load |

```text
you -> API -> stored objects <- controllers (compare and correct)
                      ^
                      +------- scheduler (picks a node) and node agents (run containers)
```

## 3. Declarative objects and control loops

```python
desired = {"web": 3, "worker": 2}
actual = {"web": 1, "worker": 4, "old": 1}

def reconcile(desired, actual):
    actions = []
    for name in sorted(set(desired) | set(actual)):
        gap = desired.get(name, 0) - actual.get(name, 0)
        if gap:
            actions.append(f"{'start' if gap > 0 else 'stop'} {abs(gap)} {name}")
    return actions

print(reconcile(desired, actual))
print(reconcile(desired, desired))
# ['stop 1 old', 'start 2 web', 'stop 2 worker']
# []
```

The loop looks at the current **state**, not at a history of events, so a lost message or a controller restart does no lasting harm.

## 4. Scheduling

Filter the nodes that can take a pod, then score them. Decisions use **requests** (reserved amounts).

```python
free = {"n1": 1500, "n2": 3000, "n3": 500}          # unreserved millicores

def place(request, free):
    fitting = [n for n in sorted(free) if free[n] >= request]
    return max(fitting, key=free.get) if fitting else "pending"

print(place(1000, free), place(2000, free), place(4000, free))   # n2 n2 pending
```

| Term | Meaning |
|------|---------|
| Request | reserved when placing the pod |
| Limit | ceiling while running: too much memory gets the container killed, too much CPU gets it slowed |
| Taint / toleration | a node repels pods / a pod is allowed anyway |
| Affinity / anti-affinity | prefer to sit together / apart |

## 5. Services and health

| Probe | Failing means |
|-------|---------------|
| Readiness | no traffic for now |
| Liveness | restart the container |
| Startup | still starting; be patient up to a limit |

```python
pods = [("web-1", True), ("web-2", False), ("web-3", True)]
print([name for name, ready in pods if ready])   # ['web-1', 'web-3']
```

Keep liveness checks about the process itself. Otherwise one broken dependency restarts every copy.

## 6. Updates, scaling and settings

A rolling update starts new pods, waits for readiness, then removes old ones. If the new ones never become ready, the old ones stay. [Deployment strategies](../deployment-strategies/README.md) compares this with blue-green and canary releases.

The autoscaler's basic rule is proportional:

```python
from math import ceil

def wanted(pods, measured, target):
    return ceil(pods * measured / target)

print(wanted(4, 90, 60), wanted(6, 20, 60))   # 6 2
```

ConfigMaps and Secrets keep settings out of the image. A Secret is encoded, not automatically encrypted. Environment variables are read at container start.

### 6.1 Following one change through

You edit the image version from `web:1` to `web:2` and submit it. Here is what happens next.

| Step | Who | What |
|------|-----|------|
| 1 | API | checks and stores the new desired state |
| 2 | Deployment controller | creates a new ReplicaSet and starts growing it |
| 3 | Scheduler | picks a node for each new pod |
| 4 | Node agent | pulls the image and starts the containers |
| 5 | Readiness probe | passes, so the pod joins the Service endpoints |
| 6 | Deployment controller | shrinks the old ReplicaSet; repeat until done |

No component gives orders to the next. Each watches the stored objects and does its own part, which is why any of them can restart and carry on.

## 7. When not to use it

A cluster is a system to learn, secure and upgrade. One application on one machine, or a managed application platform, may be enough. Managed Kubernetes services run the control plane for you, but your objects, probes and limits are still your job.

## 8. Where you meet this

Microservice platforms, batch and machine-learning jobs, and CI runners. The same reconcile-to-desired-state idea appears in infrastructure as code and in autoscaling groups. See also [service discovery](../../11-distributed-systems/service-discovery/README.md).

## 9. Common mistakes

- Treating pods as permanent machines.
- No requests and limits.
- Liveness checks that depend on other services.
- No readiness check.
- Believing Secrets are encrypted by default.
- Changing running objects by hand and not updating the files in version control.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What is declarative configuration? | you state the result you want, not the steps |
| What is a control loop? | compare desired with actual, act on the difference, repeat |
| What is a pod? | containers placed together with one network address |
| What does the scheduler use? | requests, filters and scores |
| What does a Service do? | a stable name for the ready pods matching its labels |
| Liveness or readiness? | restart, versus withhold traffic |
| What protects a rolling update? | readiness checks and the surge and unavailability limits |
| How is the pod count autoscaled? | ceil(current x measured / target), within bounds |
| Is a Secret encrypted? | not merely by being base64; add access control and encryption |

Back to the [part overview](../README.md).
