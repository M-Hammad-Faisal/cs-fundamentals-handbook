# Infrastructure As Code: Build A Toy Planner

**Prerequisites:** [cloud basics for this part](../README.md), [topological sort](../../02-data-structures/graphs/02-graph-algorithms.md), [hash tables](../../02-data-structures/hash-tables/README.md). **You will learn:** how a tool turns a file that describes what you want into an ordered list of create, update and delete calls, why it keeps a state file, and how drift, modules and immutable infrastructure fit in, by building a small planner and a fake cloud to run it against.

## 1. In plain words

You want a network, a subnet inside it, and two servers inside the subnet. You could click through a web console, or write a script of commands. Both are lists of **steps**. Infrastructure as code (IaC) usually works the other way round: you write down the **result** you want, and the tool works out the steps.

Analogy: a furniture plan versus a diary of what you did. The plan says "a table with four legs". If one leg is missing, you add one leg. A diary that says "attach four legs" run a second time gives you eight.

The tool repeats one loop:

1. Read the **desired state** (your files).
2. Read what it believes exists (the **state**), and check reality.
3. Compare them and print a **plan**.
4. **Apply** the plan, recording each result.

## 2. A fake cloud to practise on

No account is needed. Our cloud is a dictionary. Creating an object gives it an id chosen by the cloud, which is why one resource cannot know another's id until that other one exists. The cloud also refuses to delete something that is still in use, as real providers often do.

```python
import copy
from graphlib import TopologicalSorter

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
```

## 3. Desired state and the dependency graph

A resource is a name, a kind and some properties. A value such as `"ref:net"` means "the id of the resource called `net`". Those references are the whole dependency graph: you never list the order by hand.

```python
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

print(graph(web_stack()))
# {'net': [], 'sub': ['net'], 'web1': ['sub'], 'web2': ['sub']}
print(order(graph(web_stack())))
# [['net'], ['sub'], ['web1', 'web2']]
```

Each inner list is a **wave**: its members do not depend on each other, so a tool may create them at the same time. A cycle (`a` needs `b`, `b` needs `a`) has no valid order, and the tool must refuse it:

```python
from graphlib import CycleError

try:
    order({"firewall_a": ["firewall_b"], "firewall_b": ["firewall_a"]})
except CycleError as error:
    print("cycle:", " -> ".join(error.args[1]))
# cycle: firewall_a -> firewall_b -> firewall_a
```

The usual fix is to split one object into two: create both groups empty, then add the rules that refer to each other as separate resources.

## 4. State and the plan

The **state** maps each name in your files to the real id in the cloud, plus the properties last applied. Without it the tool could not tell that `web1` is `server-3`, or that a resource you deleted from the file ever existed.

The planner compares desired state with recorded state. Four results are possible for each name:

| Symbol | Action | When |
|--------|--------|------|
| `+` | create | in the files, not in the state |
| `~` | update in place | a property changed that the cloud can edit |
| `-/+` | replace | a property changed that cannot be edited (here: `cidr`, `network`, `subnet`, `image`) |
| `-` | delete | in the state, no longer in the files |

A replaced or new resource has no id yet, so anything that refers to it sees "known after apply". That is how a change travels down the graph.

```python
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
```

Planning changes nothing. It is a preview that a person, or a pipeline, can read before anything happens. The line to look for in real tools is the replacement: a one-word edit can mean destroying a database.

## 5. Apply, and saving progress

Apply walks the plan in order. Two rules keep it safe:

- **Save state after every call**, not once at the end. If step 3 fails, steps 1 and 2 are remembered.
- **Create the new object before deleting the old one** when replacing. The old ids are parked in a `trash` list and removed last, dependants first. This is a choice made by the toy planner: Terraform, which also prints `-/+`, destroys first by default and creates first only with `create_before_destroy`.

```python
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
print(cloud.log)
# ['create network-1', 'create subnet-2', 'create server-3', 'create server-4']
print({name: s["id"] for name, s in state.items()})
# {'net': 'network-1', 'sub': 'subnet-2', 'web1': 'server-3', 'web2': 'server-4'}
show(plan(web_stack(), state))
# no changes
```

The last line is the important property: applying the same files again does nothing. The operation is **idempotent**, so it is safe to run from a pipeline on every merge.

Now change one editable property, then one fixed property:

```python
show(plan(web_stack(size="large"), state))
# ~   web1 size
# ~   web2 size
print("---")
# ---
show(plan(web_stack(image="app-v2"), state))
# -/+ web1 image
# -/+ web2 image
```

### A failure half way

There is no transaction across cloud calls. Below, the second server fails during a fresh build.

```python
cloud2, state2, trash2 = Cloud(), {}, []
try:
    apply(cloud2, web_stack(), state2, trash2, fail_on="web2")
except RuntimeError as error:
    print(error)
# cloud error while working on web2
print(sorted(state2))
# ['net', 'sub', 'web1']
show(plan(web_stack(), state2))
# +   web2
apply(cloud2, web_stack(), state2, trash2)
print(len(cloud2.objects))
# 4
```

Recovery is just "run it again": the plan contains only what is left. A harder case is a crash between the cloud creating an object and the tool recording it. That object is then an **orphan**: it exists, costs money, and no state mentions it. Real tools reduce this with tags or client request tokens, and you sometimes have to import or delete such objects by hand.

## 6. Drift

**Drift** is the difference between the state and reality, usually because someone changed something by hand during an incident. The planner above never looks at the cloud, so it cannot see it. A **refresh** step reads each object first.

```python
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
print(notes)
# ["web1 changed outside the tool: ['size']", 'web2 was deleted outside the tool']
show(plan(web_stack(), seen))
# ~   web1 size
# +   web2
apply(cloud, web_stack(), seen, trash)
state = seen
print(refresh(cloud, state)[1])
# []
```

The plan puts the hand edit **back** to what the files say. If the manual change was right (a bigger server saved the day), copy it into the files before the next apply, or it will be undone. Note also what refresh cannot see: an object created entirely by hand is in no state, so the tool ignores it.

## 7. Modules

A **module** is a reusable group of resources with inputs. It is a function: same inputs, same shape, different names. The prefix keeps the names of two copies from colliding.

```python
def module(prefix, stack):
    def rename(value):
        return f"ref:{prefix}.{value[4:]}" if str(value).startswith("ref:") else value

    return {f"{prefix}.{name}": {"kind": r["kind"],
                                 "props": {k: rename(v) for k, v in r["props"].items()}}
            for name, r in stack.items()}

both = module("staging", web_stack(servers=1)) | module("prod", web_stack(servers=3, size="large"))
print(len(both))
# 8
print(order(graph(both))[0])
# ['prod.net', 'staging.net']
show(plan(both, {})[:3])
# +   prod.net
# +   staging.net
# +   prod.sub
```

Staging and production now differ only in the inputs, which is the point. Keep modules small and give them few inputs: a module with thirty switches is harder to read than the resources it hides. Separate environments also usually get **separate state**, so a mistake in one cannot plan changes to the other.

## 8. Immutable infrastructure

With **mutable** servers you log in and patch them. After a year no two are alike. With **immutable** infrastructure you never patch: you build a new image, start new servers from it and delete the old ones. In our planner that is why `image` is in `FIXED`.

```python
before = sorted(s["id"] for n, s in state.items() if n.startswith("web"))
start = len(cloud.log)
apply(cloud, web_stack(image="app-v2"), state, trash)
after = sorted(s["id"] for n, s in state.items() if n.startswith("web"))
print(before, "->", after)
# ['server-3', 'server-5'] -> ['server-6', 'server-7']
for line in cloud.log[start:]:
    print(line)
# create server-6
# create server-7
# delete server-3
# delete server-5
```

Both new servers exist before either old one is deleted. Real replacement also has to wait for health checks and move traffic, which is the subject of deployment strategies. Data cannot be treated this way: disks and databases are kept and attached to new servers, not rebuilt from an image.

## 9. What changes in real systems

Tools such as Terraform, OpenTofu, CloudFormation and Pulumi follow the same outline with important additions. This example is illustrative and was not run:

```hcl
resource "example_network" "main" {
  cidr = "10.0.0.0/16"
}

resource "example_subnet" "app" {
  network_id = example_network.main.id   # this reference creates the dependency
  cidr       = "10.0.1.0/24"
}
```

- **Remote state with locking**, so two people cannot apply at once. CloudFormation keeps this state on the provider's side.
- **State can contain secrets** in plain form, so store it encrypted with restricted access, and do not commit it to Git.
- **Saved plans**: apply exactly the plan that was reviewed.
- **Providers**: plug-ins that know which properties force replacement, how to wait until an object is ready, and how to retry.
- **Guards** against destroying protected resources, and policy checks that reject a plan.
- **Configuration management** tools such as Ansible set up what is inside a machine. They complement IaC, and immutable images reduce how much is needed.

## 10. Common mistakes

- Approving a plan without reading it, especially lines that replace or delete.
- Changing things in the console and forgetting to update the files.
- Committing the state file to Git, or keeping it only on one laptop.
- Renaming a resource in the files. To the tool that is one delete and one create, unless you tell it the object moved.
- One giant state for everything, so every change risks everything and plans are slow.
- Writing passwords directly into the files instead of referring to a secret store ([secrets and supply chain](../../10-security/secrets-and-supply-chain/README.md)).

## 11. Two real-world examples

**Example 1: rebuilding a test environment.** A team needs a copy of production to reproduce a bug. Because the environment is a module, they instantiate it with smaller sizes and its own state, reproduce the problem, and destroy it the same day.

**Example 2: the midnight firewall rule.** Someone opens a port by hand during an outage. Weeks later a routine plan shows that the rule will be removed. The reviewer now has a clear choice: add it to the files with a comment, or let it go. Without a plan, it would have stayed open unnoticed.

## 12. Practice

1. Draw the waves for: `db` needs `net`, `app` needs `db` and `net`, `dns` needs `app`, `logs` needs nothing.
2. You want to go down to one server without changing the image. What should you pass to `web_stack`, and what does the plan print?
3. The network's address range changes. Which resources are affected, and why?
4. Add a guard: raise an error if a plan would delete or replace a resource named in a `protected` set.
5. Why does `empty_trash` delete in that order? What would happen if it deleted the old subnet first?
6. Write `outputs(state)` returning a sorted list of the ids of all servers.

<details>
<summary>Solutions</summary>

1. `[['logs', 'net'], ['db'], ['app'], ['dns']]`.

```python
print(order({"db": ["net"], "app": ["db", "net"], "dns": ["app"], "logs": []}))
# [['logs', 'net'], ['db'], ['app'], ['dns']]
```

2. The call must pass the current image. Then only `web2` has left the files, so it is deleted and nothing else differs. Forgetting `image="app-v2"` would also plan to replace `web1` with the old image.

```python
show(plan(web_stack(image="app-v2", servers=1), state))
# -   web2
```

3. `net` is replaced because `cidr` is fixed. `sub` refers to the network id, which becomes unknown, and `network` is fixed, so it is replaced too. The same then happens to every server.

```python
moved = web_stack(image="app-v2")
moved["net"]["props"]["cidr"] = "10.9.0.0/16"
show(plan(moved, state))
# -/+ net cidr
# -/+ sub network
# -/+ web1 subnet
# -/+ web2 subnet
```

4. Check the plan before applying it.

```python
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

```python
try:
    cloud.delete(state["sub"]["id"])
except RuntimeError as error:
    print(error)
# subnet-2 is still used by ['server-6', 'server-7']
```

6. Outputs are values a module exposes to its caller.

```python
def outputs(state):
    return sorted(s["id"] for n, s in state.items() if n.split(".")[-1].startswith("web"))

print(outputs(state))
# ['server-6', 'server-7']
```

</details>

## 13. Check yourself

1. What is the difference between a script of steps and a description of desired state?
2. Where does the dependency graph come from?
3. What does the state hold, and why can the tool not do without it?
4. When is a resource replaced rather than updated?
5. Why is state saved after each call?
6. What is drift, and what are the two ways to resolve it?
7. Why can data not be handled like an immutable server?
8. What is an orphan resource?

<details>
<summary>Answers</summary>

1. A script says what to do and may do it twice; a description says what should exist, and the tool computes only the missing steps.
2. From references between resources.
3. The link between names in the files and real ids, plus the last applied properties. Without it the tool cannot match objects or know what to delete.
4. When a property that the provider cannot edit in place changes.
5. So that a failure part way leaves an accurate record and a second run finishes the job.
6. A difference between recorded state and reality. Revert reality by applying, or accept it by editing the files.
7. It cannot be recreated from an image; it has to be kept, migrated or restored.
8. An object that exists in the cloud but in no state, so the tool will neither manage nor delete it.

</details>

[Back to Cloud And DevOps](../README.md)
