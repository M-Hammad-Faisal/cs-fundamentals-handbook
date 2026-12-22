# Infrastructure As Code: Exercises

These problems go with the [Infrastructure As Code lesson](README.md). Try each one before opening its solution.

## Problems

### Infrastructure As Code

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import copy
from graphlib import TopologicalSorter
from graphlib import CycleError

class Cloud:
    def __init__(self):
        self.objects, self.counter, self.log = {}, 0, []

    def create(self, kind, props):
        self.counter += 1
        ident = f"{kind}-{self.counter}"
        self.objects[ident] = dict(props)
        self.log.append(f"create {ident}")
        return ident

    def update(self, ident, props):
        self.objects[ident] = dict(props)
        self.log.append(f"update {ident}")

    def delete(self, ident):
        users = sorted(i for i, p in self.objects.items() if ident in p.values())
        if users:
            raise RuntimeError(f"{ident} is still used by {users}")
        del self.objects[ident]
        self.log.append(f"delete {ident}")

def web_stack(image="app-v1", size="small", servers=2):
    stack = {
        "net": {"kind": "network", "props": {"cidr": "10.0.0.0/16"}},
        "sub": {"kind": "subnet", "props": {"network": "ref:net", "cidr": "10.0.1.0/24"}},
    }
    for n in range(1, servers + 1):
        stack[f"web{n}"] = {"kind": "server",
                            "props": {"subnet": "ref:sub", "image": image, "size": size}}
    return stack

def refs(props):
    return sorted(v[4:] for v in props.values() if str(v).startswith("ref:"))

def graph(stack):
    return {name: refs(r["props"]) for name, r in stack.items()}

def order(deps):
    sorter = TopologicalSorter(deps)
    sorter.prepare()
    waves = []
    while sorter.is_active():
        ready = sorted(sorter.get_ready())
        waves.append(ready)
        sorter.done(*ready)
    return waves

# {'net': [], 'sub': ['net'], 'web1': ['sub'], 'web2': ['sub']}
# [['net'], ['sub'], ['web1', 'web2']]

try:
    order({"firewall_a": ["firewall_b"], "firewall_b": ["firewall_a"]})
except CycleError as error:
    print("cycle:", " -> ".join(error.args[1]))
# cycle: firewall_a -> firewall_b -> firewall_a

FIXED = {"cidr", "network", "subnet", "image"}     # cannot be edited in place
UNKNOWN = "(known after apply)"

def resolve(props, ids):
    return {k: ids.get(v[4:], UNKNOWN) if str(v).startswith("ref:") else v
            for k, v in props.items()}

def plan(stack, state):
    actions, ids = [], {name: s["id"] for name, s in state.items()}
    for wave in order(graph(stack)):
        for name in wave:
            if name not in state:
                actions.append(("+", name, []))
                ids.pop(name, None)
                continue
            old = state[name]["props"]
            new = resolve(stack[name]["props"], ids)
            changed = sorted(k for k in new if new[k] != old.get(k))
            if set(changed) & FIXED:
                actions.append(("-/+", name, changed))
                ids.pop(name)
            elif changed:
                actions.append(("~", name, changed))
    doomed = {n: s["needs"] for n, s in state.items() if n not in stack}
    for wave in reversed(order(doomed)):
        actions += [("-", n, []) for n in wave if n in doomed]
    return actions

def show(actions):
    for symbol, name, changed in actions:
        print(f"{symbol:4}{name}", ", ".join(changed))
    if not actions:
        print("no changes")

show(plan(web_stack(), {}))
# +   net
# +   sub
# +   web1
# +   web2

def apply(cloud, stack, state, trash, fail_on=None):
    for symbol, name, _ in plan(stack, state):
        if symbol == "-":
            trash.append((name, state.pop(name)))
            continue
        if name == fail_on:
            raise RuntimeError(f"cloud error while working on {name}")
        kind = stack[name]["kind"]
        props = resolve(stack[name]["props"], {n: s["id"] for n, s in state.items()})
        if symbol == "~":
            cloud.update(state[name]["id"], props)
            ident = state[name]["id"]
        else:
            if symbol == "-/+":
                trash.append((name, state[name]))
            ident = cloud.create(kind, props)
        state[name] = {"id": ident, "props": props, "needs": refs(stack[name]["props"])}
    empty_trash(cloud, trash)

def empty_trash(cloud, trash):
    while trash:
        used = {v for _, old in trash for v in old["props"].values()}
        for i, (name, old) in enumerate(trash):
            if old["id"] not in used:
                cloud.delete(old["id"])
                del trash[i]
                break

cloud, state, trash = Cloud(), {}, []
apply(cloud, web_stack(), state, trash)
# ['create network-1', 'create subnet-2', 'create server-3', 'create server-4']
# {'net': 'network-1', 'sub': 'subnet-2', 'web1': 'server-3', 'web2': 'server-4'}
show(plan(web_stack(), state))
# no changes

show(plan(web_stack(size="large"), state))
# ~   web1 size
# ~   web2 size
# ---
show(plan(web_stack(image="app-v2"), state))
# -/+ web1 image
# -/+ web2 image

cloud2, state2, trash2 = Cloud(), {}, []
try:
    apply(cloud2, web_stack(), state2, trash2, fail_on="web2")
except RuntimeError as error:
    print(error)
# cloud error while working on web2
# ['net', 'sub', 'web1']
show(plan(web_stack(), state2))
# +   web2
apply(cloud2, web_stack(), state2, trash2)
# 4

def refresh(cloud, state):
    seen, notes = copy.deepcopy(state), []
    for name, record in sorted(seen.items()):
        real = cloud.objects.get(record["id"])
        if real is None:
            notes.append(f"{name} was deleted outside the tool")
            del seen[name]
        elif real != record["props"]:
            diff = sorted(k for k in real if real[k] != record["props"].get(k))
            notes.append(f"{name} changed outside the tool: {diff}")
            record["props"] = dict(real)
    return seen, notes

cloud.objects[state["web1"]["id"]]["size"] = "huge"     # a manual edit
del cloud.objects[state["web2"]["id"]]                  # a manual delete

seen, notes = refresh(cloud, state)
# ["web1 changed outside the tool: ['size']", 'web2 was deleted outside the tool']
show(plan(web_stack(), seen))
# ~   web1 size
# +   web2
apply(cloud, web_stack(), seen, trash)
state = seen
# []

def module(prefix, stack):
    def rename(value):
        return f"ref:{prefix}.{value[4:]}" if str(value).startswith("ref:") else value

    return {f"{prefix}.{name}": {"kind": r["kind"],
                                 "props": {k: rename(v) for k, v in r["props"].items()}}
            for name, r in stack.items()}

both = module("staging", web_stack(servers=1)) | module("prod", web_stack(servers=3, size="large"))
# 8
# ['prod.net', 'staging.net']
show(plan(both, {})[:3])
# +   prod.net
# +   staging.net
# +   prod.sub

before = sorted(s["id"] for n, s in state.items() if n.startswith("web"))
start = len(cloud.log)
apply(cloud, web_stack(image="app-v2"), state, trash)
after = sorted(s["id"] for n, s in state.items() if n.startswith("web"))
# ['server-3', 'server-5'] -> ['server-6', 'server-7']
for line in cloud.log[start:]:
    print(line)
# create server-6
# create server-7
# delete server-3
# delete server-5
```

</details>

1. Draw the waves for: `db` needs `net`, `app` needs `db` and `net`, `dns` needs `app`, `logs` needs nothing.
2. You want to go down to one server without changing the image. What should you pass to `web_stack`, and what does the plan print?
3. The network's address range changes. Which resources are affected, and why?
4. Add a guard: raise an error if a plan would delete or replace a resource named in a `protected` set.
5. Why does `empty_trash` delete in that order? What would happen if it deleted the old subnet first?
6. Write `outputs(state)` returning a sorted list of the ids of all servers.

<details>
<summary>Solutions</summary>

1. `[['logs', 'net'], ['db'], ['app'], ['dns']]`.

```python no-run
print(order({"db": ["net"], "app": ["db", "net"], "dns": ["app"], "logs": []}))
# [['logs', 'net'], ['db'], ['app'], ['dns']]
```

2. The call must pass the current image. Then only `web2` has left the files, so it is deleted and nothing else differs. Forgetting `image="app-v2"` would also plan to replace `web1` with the old image.

```python no-run
show(plan(web_stack(image="app-v2", servers=1), state))
# -   web2
```

3. `net` is replaced because `cidr` is fixed. `sub` refers to the network id, which becomes unknown, and `network` is fixed, so it is replaced too. The same then happens to every server.

```python no-run
moved = web_stack(image="app-v2")
moved["net"]["props"]["cidr"] = "10.9.0.0/16"
show(plan(moved, state))
# -/+ net cidr
# -/+ sub network
# -/+ web1 subnet
# -/+ web2 subnet
```

4. Check the plan before applying it.

```python no-run
def guard(actions, protected):
    bad = sorted(n for s, n, _ in actions if s in ("-", "-/+") and n in protected)
    if bad:
        raise ValueError(f"plan would destroy protected resources: {bad}")

try:
    guard(plan(moved, state), {"net"})
except ValueError as error:
    print(error)
# plan would destroy protected resources: ['net']
```

5. An object is deleted only when no other object waiting in the trash refers to it, so servers go before their subnet. Deleting the old subnet first would raise, because the cloud sees servers still using it.

```python no-run
try:
    cloud.delete(state["sub"]["id"])
except RuntimeError as error:
    print(error)
# subnet-2 is still used by ['server-6', 'server-7']
```

6. Outputs are values a module exposes to its caller.

```python no-run
def outputs(state):
    return sorted(s["id"] for n, s in state.items() if n.split(".")[-1].startswith("web"))

print(outputs(state))
# ['server-6', 'server-7']
```

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Infrastructure As Code](01-build-a-toy-planner.md)
