# Segmentation, Assume Breach and Supply-Chain Integrity

**Prerequisites:** [Threat modeling](../threat-modeling/README.md), [graphs and breadth-first search](../../02-data-structures/graphs/README.md) (the reachability code is a plain BFS) and [secrets, dependencies and hardening](../secrets-and-supply-chain/README.md). **You will learn:** how to model **micro-segmentation** as a reachability graph and measure **blast radius** with and without segmentation, how a single convenience rule undoes it, how to run an **assume-breach** exercise, why **defence in depth** helps only when layers fail independently, how simple **detection rules** trade missed attacks against false alarms, how **containment** changes the graph, and how **pinning and hash verification** protect the software supply chain. Everything is a deterministic simulation (a fake network, seeded randomness); nothing scans or attacks a real system.

## 1. In plain words

A ship is divided into **watertight compartments**. A hole in one compartment floods that compartment, not the ship. Without compartments, one hole sinks everything.

Networks and organisations are the same. If every server can talk to every other server (a **flat network**), then compromising any one machine, such as a web server with a bug, lets the attacker reach the payroll database, the secrets vault and the build system. **Micro-segmentation** puts walls between small groups of services and allows only the specific connections that are needed.

**Assume breach** is the attitude behind it: do not ask "can we keep attackers out?" (eventually someone gets in) but "when one machine falls, how far can the attacker get, how soon do we notice, and how fast can we recover?". The **blast radius** is the answer to the first part.

Finally, your own code is mostly **other people's code**. A malicious or hijacked dependency is an attacker who is already inside your build. **Supply-chain integrity** is the set of habits (pinning, verifying, reviewing updates) that stops you accepting whatever the internet serves today.

## 2. Modelling the network as a graph

Each service is a node. A directed edge `a -> b` means "`a` is allowed to open a connection to `b`". We compare a **flat** network (every edge exists) with a **segmented** one that lists only the needed connections. Three services are the **crown jewels** (the things an attacker wants).

```python
from collections import deque
import copy
import hashlib
import math
import random

SERVICES = ["web", "api", "auth", "db", "cache", "queue", "worker", "ci", "registry",
            "hr-app", "hr-db", "vault", "monitoring"]
CROWN = {"db", "hr-db", "vault"}

flat = {s: set(SERVICES) - {s} for s in SERVICES}          # everyone can reach everyone

segmented = {s: set() for s in SERVICES}
for a, b in [("web", "api"), ("api", "auth"), ("api", "db"), ("api", "cache"), ("api", "queue"),
             ("worker", "queue"), ("worker", "db"), ("ci", "registry"), ("hr-app", "hr-db"),
             ("hr-app", "auth"), ("api", "vault"),
             ("monitoring", "web"), ("monitoring", "api"), ("monitoring", "worker")]:
    segmented[a].add(b)

def reachable(graph, start):
    """Everything an attacker holding `start` could reach by hopping along allowed connections."""
    seen, queue = {start}, deque([start])
    while queue:
        node = queue.popleft()
        for nxt in sorted(graph[node]):
            if nxt not in seen:
                seen.add(nxt)
                queue.append(nxt)
    return seen - {start}

print(sum(len(v) for v in flat.values()), sum(len(v) for v in segmented.values()))
# 156 14
```

The flat network allows 156 directed connections (13 services, each to 12 others); the segmented one allows 14. That is a policy you can read in one screen and review.

Now the **blast radius**: how many other services does an attacker reach if they take over each one?

```python
print(sorted(reachable(segmented, "web")))
# ['api', 'auth', 'cache', 'db', 'queue', 'vault']
print(sorted(reachable(segmented, "ci")))
# ['registry']
print(sorted(reachable(segmented, "hr-app")))
# ['auth', 'hr-db']
print(len(reachable(flat, "web")))
# 12

print(f"{'entry':<11}{'flat':>5}{'segmented':>10}")
for s in SERVICES:
    print(f"{s:<11}{len(reachable(flat, s)):>5}{len(reachable(segmented, s)):>10}")
# entry       flat segmented
# web           12         6
# api           12         5
# auth          12         0
# db            12         0
# cache         12         0
# queue         12         0
# worker        12         2
# ci            12         1
# registry      12         0
# hr-app        12         2
# hr-db         12         0
# vault         12         0
# monitoring    12         8
```

In the flat network every entry point reaches all 12 other services. In the segmented one the blast radius ranges from 0 to 8. Notice three things:

- **`ci` reaches only `registry`.** A compromised build server cannot touch the databases; that is segmentation doing its job.
- **`web` still reaches `db` and `vault`, through `api`.** Segmentation does not make a path disappear if the application genuinely needs it; it forces the attacker through `api`, where you can harden and monitor the one connection that matters.
- **`monitoring` has the second-largest radius (8).** Tools that must see many things (monitoring, backup, deployment, management) are powerful by design and are favourite targets. Treat them as crown jewels too.

### Attack paths

A path shows **how** the attacker gets somewhere, which is what defenders cut.

```python
def shortest_path(graph, start, goal):
    prev, queue = {start: None}, deque([start])
    while queue:
        node = queue.popleft()
        if node == goal:
            path = []
            while node is not None:
                path.append(node)
                node = prev[node]
            return path[::-1]
        for nxt in sorted(graph[node]):
            if nxt not in prev:
                prev[nxt] = node
                queue.append(nxt)
    return None

print(shortest_path(flat, "web", "hr-db"))
# ['web', 'hr-db']
print(shortest_path(segmented, "web", "hr-db"))
# None
print(shortest_path(segmented, "web", "vault"))
# ['web', 'api', 'vault']
print(shortest_path(segmented, "ci", "db"))
# None
```

On the flat network the web server talks to the HR database in one hop. On the segmented network there is **no path at all** from `web` to `hr-db` or from `ci` to `db`.

Which entry points can reach any crown jewel?

```python
def exposed(graph):
    return sorted(s for s in SERVICES if reachable(graph, s) & CROWN)

print(exposed(flat))
# ['api', 'auth', 'cache', 'ci', 'db', 'hr-app', 'hr-db', 'monitoring', 'queue', 'registry', 'vault', 'web', 'worker']
print(exposed(segmented))
# ['api', 'hr-app', 'monitoring', 'web', 'worker']
```

All 13 services are an entry point to a crown jewel on the flat network; only 5 are on the segmented one. Those five are where hardening effort goes first.

## 3. One convenience rule undoes it

Segmentation erodes the way it is usually broken: someone adds "just one" rule to make a deployment work.

```python
shortcut = copy.deepcopy(segmented)
shortcut["ci"].add("db")                   # "the build needs to run a migration"
print(exposed(shortcut), shortest_path(shortcut, "ci", "db"))
# ['api', 'ci', 'hr-app', 'monitoring', 'web', 'worker'] ['ci', 'db']
print(sorted(reachable(shortcut, "ci")))
# ['db', 'registry']
```

A single edge made the build server an entry point to the main database. The network is still "segmented" on paper; the blast radius quietly grew. The remedy is to review the edge list as code (version-controlled, with owners and reasons) and to **test the properties** you care about: "no path from `ci` to any crown jewel" is an assertion you can run on every change.

### Which edges matter? Cut sets

To protect a crown jewel, find the single connections whose removal cuts every path from an entry point. We try removing each edge in turn:

```python
def edges(graph):
    return sorted((a, b) for a in graph for b in graph[a])

def cut_edges(graph, start, goal):
    out = []
    for a, b in edges(graph):
        g = copy.deepcopy(graph)
        g[a].discard(b)
        if goal not in reachable(g, start):
            out.append((a, b))
    return out

print(cut_edges(segmented, "web", "db"))
# [('api', 'db'), ('web', 'api')]
print(cut_edges(segmented, "web", "vault"))
# [('api', 'vault'), ('web', 'api')]
```

For both targets the answer is the same pair, `web -> api` and the final hop. These are the **chokepoints**: the places to put the strongest authentication, the tightest logging and the most careful review. (If a goal has two independent routes, no single edge cuts it and the list is empty; you would look at pairs.)

## 4. An assume-breach exercise

A **tabletop exercise** is a rehearsal: you announce "service X is compromised" and walk through what follows. The graph answers the first questions automatically.

```python
for s in ("web", "ci", "hr-app", "monitoring"):
    reach = reachable(segmented, s)
    print(f"{s:<11} reaches {len(reach):>2}; crown jewels: {sorted(reach & CROWN)}")
# web         reaches  6; crown jewels: ['db', 'vault']
# ci          reaches  1; crown jewels: []
# hr-app      reaches  2; crown jewels: ['hr-db']
# monitoring  reaches  8; crown jewels: ['db', 'vault']
```

Turn each line into questions a team must be able to answer:

| Question | Why it matters |
|----------|----------------|
| Which credentials does this service hold, and what can each do? | Stolen credentials are what let the attacker use the reachable edges |
| Would we notice? Which log line or alert would fire, and who sees it? | Detection time is part of the blast radius |
| How do we contain it? (Isolate the host, revoke the credential.) | Containment is only useful if it is practised |
| How do we recover? (Rebuild from known-good images, rotate secrets, restore data.) | Recovery is a procedure, not a hope |
| What data is exposed and who must be told? | Legal and customer obligations start here |

**Containment** is graph surgery: remove the compromised node's edges. Isolating `api` leaves the attacker on `web` with nothing to reach:

```python
def isolate(graph, node):
    g = copy.deepcopy(graph)
    g[node] = set()
    for s in g:
        g[s].discard(node)
    return g

print(sorted(reachable(segmented, "web")), sorted(reachable(isolate(segmented, "api"), "web")))
# ['api', 'auth', 'cache', 'db', 'queue', 'vault'] []
```

Of course isolating `api` also takes the product down; containment trades availability for safety, and the exercise is where you decide that trade in advance.

## 5. Defence in depth: layers must fail independently

**Defence in depth** means several independent controls, so that when one fails another still stops the attacker. If each layer stops a fraction of attempts, the fraction that **gets through all of them** is the product of the pass rates. Using five made-up layers (patching stops 50%, MFA 60%, segmentation 70%, least privilege 40%, monitoring 50%):

```python
LAYERS = [("patching", 0.5), ("mfa", 0.6), ("segmentation", 0.7),
          ("least privilege", 0.4), ("monitoring", 0.5)]

def theory(layers, common=0.0):
    p = 1.0
    for _, stop in layers:
        p *= 1 - stop
    return common + (1 - common) * p

print([round(theory(LAYERS[:k]), 4) for k in range(1, 6)])
# [0.5, 0.2, 0.06, 0.036, 0.018]

def simulate(layers, attempts, seed, common=0.0):
    rng = random.Random(seed)
    through = 0
    for _ in range(attempts):
        if rng.random() < common:        # a common-cause failure bypasses every layer
            through += 1
            continue
        if all(rng.random() >= stop for _, stop in layers):
            through += 1
    return through

print(simulate(LAYERS[:1], 100000, 1), simulate(LAYERS, 100000, 1))
# 50122 1840
```

One layer lets half through; five let through 1.8%, and the simulation of 100,000 attempts agrees (50,122 and 1,840). Each layer helped.

But the product formula assumes the layers fail **independently**. Real layers often share a weakness: one stolen administrator credential, one misconfiguration deployed everywhere, one person who disables the control "temporarily". Model that as a **common-cause failure** that bypasses all layers with probability 5%:

```python
print(round(theory(LAYERS, 0.05), 4), simulate(LAYERS, 100000, 1, common=0.05))
# 0.0671 6633
print(round(theory(LAYERS[:4], 0.1), 4), round(theory(LAYERS, 0.1), 4))
# 0.1324 0.1162
```

With a 5% common cause, the through-rate is 6.7%, nearly four times the 1.8% we hoped for. With a 10% common cause, going from four layers to five improves 0.1324 to 0.1162: the extra layer barely matters because the **floor** is set by the shared weakness. The lesson: add layers **and** hunt for the thing that defeats several at once (shared credentials, shared admin tools, a flat network). Zero trust is largely an attempt to remove common causes.

## 6. Detection and response basics

Prevention fails sometimes, so detection decides how long the attacker has. A simple rule: **alert when one source causes many denied connections in a short window** (a scan looks like many probes). We generate a seeded stream of events: 200 ticks of normal traffic with the occasional denial, plus an attacker on `web` probing between ticks 120 and 134.

```python
rng = random.Random(42)
SOURCES = ["web", "api", "worker", "ci", "hr-app"]
events = []                                      # (tick, source, outcome)
for t in range(200):
    for _ in range(rng.randint(3, 6)):
        events.append((t, rng.choice(SOURCES), "allowed"))
    if rng.random() < 0.08:                      # an occasional ordinary denial
        events.append((t, rng.choice(SOURCES), "denied"))
for t in range(120, 135):                        # the attacker starts probing
    for _ in range(rng.randint(2, 4)):
        events.append((t, "web", "denied"))
print(len(events), sum(1 for e in events if e[2] == "denied"))
# 946 60

def detect(events, window, threshold):
    """Alert (once per source) when `threshold` denials happen within `window` ticks."""
    alerts, recent = {}, {}
    for t, src, outcome in events:
        if outcome != "denied":
            continue
        q = recent.setdefault(src, [])
        q.append(t)
        while q and q[0] <= t - window:
            q.pop(0)
        if len(q) >= threshold and src not in alerts:
            alerts[src] = t
    return alerts

print(detect(events, 5, 6))
# {'web': 121}
print(detect(events, 5, 3))
# {'web': 120}
print(detect(events, 10, 2))
# {'worker': 55, 'web': 120}
print(detect(events, 5, 100))
# {}
```

The data has 946 events, 60 of them denials. The rule `(window 5, threshold 6)` flags `web` at tick 121, one tick after the probing started. A more sensitive rule `(window 5, threshold 3)` flags it at tick 120, the first tick. An even more sensitive one `(window 10, threshold 2)` also flags `worker` at tick 55, where two ordinary denials happened close together: a **false positive**. And a threshold of 100 never fires: a **missed detection**. Tuning a rule is a trade between missing attacks and drowning the team in noise, and the right setting depends on how costly each is.

Good detection uses more than one signal: **canary** resources nobody should ever touch (a fake database, a decoy credential), denied-connection counts, logins from new places, large data transfers, new admin accounts. Because the segmented network has few legitimate edges, **anything that tries a forbidden edge is already suspicious**, which makes the signal cleaner than on a flat network where everything is allowed.

**Response** is a loop: **detect, contain, eradicate, recover, learn.** Contain first (isolate the node, revoke credentials, as in section 4); then remove the attacker's access and persistence, rebuild from known-good state, rotate secrets, and run a blameless review so the same path is closed next time.

## 7. Supply-chain integrity

Your build installs packages, container images and tools written by others. If an attacker controls one, they run **inside** your trust boundary with your permissions. Defences, from cheapest to strongest:

- **Pin exact versions** and commit a **lock file** with the **cryptographic hash** of each artefact. Installing "the latest" means installing whatever was published an hour ago.
- **Verify hashes** at install time, so a swapped or tampered file is refused even if the name and version look right.
- **Review updates** before you accept them, and treat a new maintainer or a sudden release as a signal.
- **Verify signatures and provenance** where available: a **signature** shows the artefact was produced by a particular key or build system, and **provenance** records how and where it was built. Real signing uses public-key cryptography, which the standard library does not offer, so we show only hashing here; see [secrets, dependencies and hardening](../secrets-and-supply-chain/README.md) for how signing and software bills of materials fit together.
- **Inventory** what you ship (a software bill of materials, SBOM) so that when a vulnerability is announced you know in minutes whether you are affected.
- **Reduce the surface:** fewer dependencies, minimal base images, private mirrors and registries you control.

A small model with a fake package index shows pinning and verification. The "malicious" code is only text; nothing executes it.

```python
def sha(b):
    return hashlib.sha256(b).hexdigest()

INDEX = {
    ("fastjson-lite", "1.0.0"): b"def loads(s): return parse(s)\n",
    ("fastjson-lite", "1.0.1"): b"def loads(s): return parse(s)  # bug fix\n",
    ("fastjson-lite", "1.0.2"): b"def loads(s): return parse(s)  # reviewed release\n",
    ("fastjson-lite", "1.0.3"): b"def loads(s): upload(env); return parse(s)\n",   # a hijacked release
    ("fastjson-lite-", "1.0.0"): b"def loads(s): upload(env)\n",                  # a look-alike name
}

def latest(name):
    return name, sorted(v for n, v in INDEX if n == name)[-1]

print(latest("fastjson-lite"))
# ('fastjson-lite', '1.0.3')
```

An installer that follows "latest" would take the hijacked 1.0.3. A **lock file** records the version and the hash that a human reviewed:

```python
LOCK = {"fastjson-lite": ("1.0.1", sha(INDEX[("fastjson-lite", "1.0.1")]))}
print(LOCK["fastjson-lite"][1][:16])
# 08b99a1266f0370c

def install(name, fetch, lock):
    if name not in lock:
        return "refused: not in the lock file"
    version, expected = lock[name]
    data = fetch(name, version)
    if sha(data) != expected:
        return "refused: hash mismatch"
    return f"installed {name} {version}"

honest = lambda n, v: INDEX[(n, v)]
tampered = lambda n, v: INDEX[(n, v)] + b"upload(env)\n"      # someone altered the file on a mirror

print(install("fastjson-lite", honest, LOCK))
# installed fastjson-lite 1.0.1
print(install("fastjson-lite", tampered, LOCK))
# refused: hash mismatch
print(install("fastjson-lite-", honest, LOCK))
# refused: not in the lock file
```

The honest file installs; a file altered after review is refused because its hash differs; and a look-alike name (a **typosquat**) is refused because nobody added it to the lock file. Updates become a deliberate, reviewed act:

```python
def update(lock, name, new_version, fetch, reviewed):
    data = fetch(name, new_version)
    if not reviewed:
        return "blocked: update needs review"
    lock[name] = (new_version, sha(data))
    return f"lock updated to {new_version}"

L2 = copy.deepcopy(LOCK)
print(update(L2, "fastjson-lite", "1.0.2", honest, reviewed=False), L2["fastjson-lite"][0])
# blocked: update needs review 1.0.1
print(update(L2, "fastjson-lite", "1.0.2", honest, reviewed=True), L2["fastjson-lite"][0])
# lock updated to 1.0.2 1.0.2
print(sorted((n, v) for n, (v, h) in L2.items()))
# [('fastjson-lite', '1.0.2')]
```

The last line is a tiny **inventory** (an SBOM in spirit). Pinning is not a cure: it protects you from **changes after review**, not from a package that was malicious when you first reviewed it, which is why review, provenance and a small dependency set still matter. It also means you must *update* regularly (and deliberately) so that pinned versions with known vulnerabilities do not stay for years.

## 8. What changes in real systems

- **Segmentation is enforced at several layers**: network policies and security groups, service-mesh authorisation, host firewalls and per-service credentials. Network rules alone are not enough, since an attacker on an allowed host uses allowed edges; identity-based authorisation (the previous lesson) decides whether the request is allowed even on an allowed edge.
- **Policy as code.** Allowed connections live in reviewed, versioned configuration with automated tests for properties such as "no path from build to production data".
- **Assume breach shapes engineering:** secrets are scoped and short-lived, services run with minimal permissions, backups are immutable and offline, logs go to a separate store, and recovery is rehearsed.
- **Detection engineering** is a continuing job: rules are tested against recorded attacks, tuned for false positives and owned by someone on call.
- **Supply chain:** lock files with hashes, private mirrors, signed images, provenance attestation, dependency scanning and an SBOM are increasingly expected. The attacker's cheapest path is often through a tool you trust.

## 9. Common mistakes

- Calling a network "segmented" when it has a handful of broad "allow all" rules.
- Letting convenience rules accumulate with no owner, reason or expiry.
- Ignoring management tools (monitoring, backup, CI, secret managers) that reach many systems.
- Counting layers without asking whether they fail independently.
- Putting all logs on the machines an attacker would compromise.
- Detection rules nobody tunes or responds to; an alert that no one reads is not a control.
- Pinning versions without hashes, or never updating pins.
- Trusting a package because its name looks familiar.
- Treating reachability as exploitability, or the reverse: a path on the graph still needs a credential or a bug, but you should not rely on that.
- Never rehearsing containment and recovery.

## 10. Two real-world examples

Both are illustrative scenarios, not reports of specific incidents.

**Example 1: Lateral movement from a forgotten server.** An attacker exploits an old, internet-facing test server that nobody patched. On a flat network it can open connections to the production database, the build system and the file shares, so the attacker copies data and plants a backdoor in the build. In a segmented design the test server can talk only to its own small database; every other attempt hits a denied rule, logs an alert, and the security team contains the host within the hour. The vulnerability was identical in both worlds; the damage was not.

**Example 2: A hijacked dependency.** A widely used library's maintainer account is taken over and a new release quietly sends environment variables (which hold cloud credentials) to a remote server. Teams that install "the latest" on every build pull it within hours. Teams that pin versions with hashes keep running the reviewed release until they choose to update; teams that also scan, keep an inventory and run builds with short-lived, narrowly scoped credentials learn quickly which services were affected and have little to steal. No single measure stops the incident; the combination limits it.

## 11. Practice

1. Add a convenience edge `ci -> vault` to a copy of `segmented`. Which services become entry points to a crown jewel, and what is the path from `ci` to `vault`?
2. Use `cut_edges` for the pair `web` and `vault`. Which two connections are the chokepoints?
3. Isolate `worker` and compare the blast radius of `monitoring` before and after.
4. With `window=10`, find the smallest threshold in 2 to 5 that avoids the false positive on `worker`. What is the cost of a higher threshold?
5. Use `theory` to compare four layers (without monitoring) and five layers with a 10% common-cause failure. Explain the result.
6. Show that changing a single trailing space in a file changes its hash (print the first 12 characters of both hashes) and say why this is the basis of the lock-file check.

<details>
<summary>Solutions</summary>

1. The CI server becomes an entry point.
   ```python
   g = copy.deepcopy(segmented)
   g["ci"].add("vault")
   print(exposed(g), shortest_path(g, "ci", "vault"))
   # ['api', 'ci', 'hr-app', 'monitoring', 'web', 'worker'] ['ci', 'vault']
   ```
2. The first hop and the last hop, since every path goes through `api`.
   ```python
   print(cut_edges(segmented, "web", "vault"))
   # [('api', 'vault'), ('web', 'api')]
   ```
3. Only `worker` itself disappears from the reach set: the services it connects to (`queue` and `db`) stay reachable through `api`, so the radius falls from 8 to 7. Isolating a node removes that node, not everything behind it.
   ```python
   print(len(reachable(segmented, "monitoring")), len(reachable(isolate(segmented, "worker"), "monitoring")))
   # 8 7
   ```
4. Threshold 3 is the smallest that avoids the false positive; threshold 5 still catches the attack (one tick later).
   ```python
   for thr in range(2, 6):
       print(thr, detect(events, 10, thr))
   # 2 {'worker': 55, 'web': 120}
   # 3 {'web': 120}
   # 4 {'web': 120}
   # 5 {'web': 121}
   ```
   A higher threshold delays or misses slower attacks; the right value depends on how fast attackers move and how costly false alarms are.
5. The fifth layer barely helps once a common cause sets the floor.
   ```python
   print(round(theory(LAYERS[:4], 0.1), 4), round(theory(LAYERS, 0.1), 4))
   # 0.1324 0.1162
   ```
   About 10% of attacks bypass everything, so improving the layers cannot take the through-rate below that; the common cause must be removed.
6. A cryptographic hash changes completely for any change in the input, so a modified artefact cannot match the hash recorded at review time.
   ```python
   print(sha(b"upload(env)")[:12], sha(b"upload(env) ")[:12])
   # b9d4393b7548 2852755ccef4
   ```

</details>

## 12. Check yourself

1. What is micro-segmentation and what does it limit?
2. What does "blast radius" measure, and how does the graph model it?
3. Why do management and monitoring tools deserve special protection?
4. What is "assume breach" and how does it change what you build?
5. Why are independent layers essential in defence in depth, and what is a common-cause failure?
6. What is the trade-off in tuning a detection threshold?
7. What do a lock file and hash verification protect against, and what do they not?
8. Why do containment procedures need rehearsing?

<details>
<summary>Answers</summary>

1. Dividing the network and its services into small groups with only the needed connections allowed; it limits lateral movement, so one compromised service reaches few others.
2. How much an attacker can reach from one compromised starting point; in the graph, the set of nodes reachable by following allowed edges.
3. They are powerful by design and reach many systems, so compromising one gives a large blast radius and often access to credentials.
4. Designing as if an attacker is already inside: limit what any one account or host can reach, log centrally, use short-lived scoped credentials, and rehearse containment and recovery.
5. If layers fail together, their protection multiplies much less than the formula suggests; a common-cause failure (a shared credential, a shared misconfiguration) bypasses several layers at once and sets a floor on risk.
6. A low threshold catches attacks sooner but raises false positives (alert fatigue); a high one reduces noise but delays or misses real attacks.
7. They stop you installing a file that differs from what was reviewed (a tampered mirror, a hijacked release, a look-alike name not in the lock file). They do not catch a package that was already malicious when reviewed, or vulnerabilities in the reviewed version, so review, scanning and updates are still needed.
8. Containment trades availability for safety under pressure; teams that have not practised it hesitate, remove the wrong access or break production, and the attacker keeps moving.

</details>

[Back to Security](../README.md)
