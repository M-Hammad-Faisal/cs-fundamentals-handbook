# Routing: Exercises

These problems go with the [Routing lesson](README.md). Try each one before opening its solution.

<details>
<summary>Setup code the solutions use (copied from the lessons)</summary>

```python
LINKS = {("A", "B"): 1, ("B", "C"): 2, ("A", "D"): 5, ("C", "D"): 1, ("D", "E"): 3, ("C", "E"): 4}

def neighbors_of(links):
    adj = {}
    for (a, b), cost in links.items():
        adj.setdefault(a, {})[b] = cost
        adj.setdefault(b, {})[a] = cost
    return adj

INF = 16                                                # RIP's "infinity": 16 hops means unreachable

def distance_vector(links, max_rounds=50):
    adj = neighbors_of(links)
    table = {r: {r: (0, None)} for r in adj}             # router -> destination -> (cost, next hop)
    for rounds in range(1, max_rounds + 1):
        snapshot = {r: dict(t) for r, t in table.items()}    # everybody sends the table they had at the start of the round
        changed = False
        for r in adj:
            for n, w in adj[r].items():
                for dest, (c, _) in snapshot[n].items():
                    new = w + c
                    if new < table[r].get(dest, (INF * 100, None))[0]:
                        table[r][dest] = (new, n)
                        changed = True
        if not changed:
            return table, rounds                         # converged: a full round without any update
    return table, max_rounds

CUSTOMER, PEER, PROVIDER = "customer", "peer", "provider"       # how a route was learned (relative to the receiving AS)
RANK = {CUSTOMER: 3, PEER: 2, PROVIDER: 1, "origin": 4}         # local preference: customer > peer > provider

class Internet:
    def __init__(self, customer_of=(), peers=()):
        self.rel = {}                                            # rel[a][b] = what b is TO a ("customer", "peer", "provider")
        for cust, prov in customer_of:
            self.rel.setdefault(cust, {})[prov] = PROVIDER
            self.rel.setdefault(prov, {})[cust] = CUSTOMER
        for a, b in peers:
            self.rel.setdefault(a, {})[b] = PEER
            self.rel.setdefault(b, {})[a] = PEER

    def propagate(self, origin):
        """Return {asn: (path, learned_from)} after BGP converges for a prefix originated by `origin`."""
        best = {origin: ((origin,), "origin")}
        changed = True
        while changed:
            changed = False
            for sender in list(best):
                path, learned_from = best[sender]
                for receiver, role_of_receiver in self.rel[sender].items():
                    # EXPORT rule (sender's side): customer/own routes go to everyone; peer/provider routes go to customers only
                    if learned_from not in (CUSTOMER, "origin") and role_of_receiver != CUSTOMER:
                        continue
                    if receiver in path:
                        continue                                # LOOP PREVENTION: my own AS is already in the path
                    candidate = ((receiver,) + path, self.rel[receiver][sender])      # prepend myself; how I learned it = what the sender is to me
                    current = best.get(receiver)
                    # SELECTION: higher local-pref first, then shorter AS path, then lowest neighbor AS number as a tie-break
                    key = lambda route: (-RANK[route[1]], len(route[0]), route[0][1] if len(route[0]) > 1 else 0)
                    if current is None or key(candidate) < key(current):
                        best[receiver] = candidate
                        changed = True
        return best

net = Internet(customer_of=[(3, 1), (7, 1), (4, 2), (5, 3), (5, 4)], peers=[(1, 2)])
```

</details>

## Problems

1. Run `distance_vector` after removing the `D-E` link. Which destinations become unreachable from `E`, if any, and how does the table at `A` change for `E`?
2. In the three-router chain `A - B - C` (cost 1 each), how many rounds does count-to-infinity take with `infinity = 16`? Why does poison reverse stop it immediately?
3. Why does OSPF flood LSAs with **sequence numbers**?
4. Add an `AS8` that is a customer of `AS2` and run `propagate(origin=8)`. What path does AS5 choose?
5. Write `valley_free(path, net)` that checks an AS path goes up (customer to provider) zero or more times, across at most one peer link, then down.
6. Which BGP route wins: (a) a customer route with AS path length 5, (b) a peer route with length 2, (c) a provider route with length 1? Why?
7. How does RPKI prevent the `/25` hijack above, and what does it not protect against?
8. Why is link-state preferred over distance vector in large networks?

<details>
<summary>Solutions</summary>

1. ```python
   no_de = {k: v for k, v in LINKS.items() if k != ("D", "E")}
   table, rounds = distance_vector(no_de)
   print(table["E"], rounds)
   # {'E': (0, None), 'C': (4, 'C'), 'B': (6, 'C'), 'D': (5, 'C'), 'A': (7, 'C')} 4
   print(table["A"]["E"])                                 # (7, 'B')
   ```
   `E` is still reachable (through `C`, cost 4): nothing becomes unreachable. `A`'s route to `E` is unchanged (cost 7 via `B`), because `A` never used the `D-E` link.
2. The costs grow by two per round (A: 2, 4, 6, ... and B: 3, 5, 7, ...), so reaching 16 takes **8 rounds** in our simulation, with a loop the whole time. With poison reverse, A tells B "C costs 16 (unreachable)" because A's route to C goes through B, so B immediately learns C is gone and the loop never forms.
3. Because the same LSA may arrive over several paths and routers must tell **new from old**: a higher sequence number means newer information; equal or lower is a duplicate to drop (this also stops flooding loops).
4. ```python
   net8 = Internet(customer_of=[(3, 1), (7, 1), (4, 2), (5, 3), (5, 4), (8, 2)], peers=[(1, 2)])
   routes8 = net8.propagate(origin=8)
   print(list(routes8[5][0]), routes8[5][1])             # [5, 4, 2, 8] provider
   ```
   AS5 hears AS8 via AS4 (`[5,4,2,8]`, length 4) and via AS3 (`[5,3,1,2,8]`, length 5): both from providers, so the shorter one through AS4 wins.
5. ```python
   def valley_free(path, net):
       phase = "up"                                        # going up through providers
       peers_used = 0
       for a, b in zip(path, path[1:]):
           role = net.rel[a][b]                            # what b is to a
           if role == PROVIDER:                            # a -> its provider: only allowed while still going up
               if phase != "up":
                   return False
           elif role == PEER:                              # at most one peer hop, only at the top
               peers_used += 1
               if phase != "up" or peers_used > 1:
                   return False
               phase = "down"
           else:                                           # a -> its customer: going down; no more climbing afterwards
               phase = "down"
       return True
   print(valley_free([7, 1, 3, 5], net), valley_free([5, 3, 1, 2, 4], net), valley_free([3, 5, 4], net))
   # True True False      (the last path goes down to AS5 and then up to AS4: a "valley")
   ```
6. The **customer route (a)** wins: local preference (customer over peer over provider) is checked **before** AS-path length, because customer routes earn money and provider routes cost money.
7. With a ROA for `203.0.113.0/24` (origin AS64500, max length 24), routers doing ROV mark `203.0.113.0/25 from AS666` **invalid** (wrong origin and too long) and drop it. RPKI validates only the **origin** of a prefix: it does not stop an attacker who forges the correct origin by *appending* the legitimate AS to a bogus path, nor does it stop **route leaks** with valid origins; path validation (ASPA/BGPsec) is needed for that.
8. Each router has the full topology (no stale rumors), so convergence is fast and loop-free; updates are incremental and flooded only on change; costs can be flexible; and areas bound the size of the flooding domain. Distance vector can loop and counts slowly to infinity.

</details>

### Inside the Router

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import ipaddress
import random
import hashlib

class Node:
    __slots__ = ("children", "hop")
    def __init__(self):
        self.children = [None, None]
        self.hop = None

def bits(address, length):
    value = int(address)
    return [(value >> (31 - i)) & 1 for i in range(length)]

class Trie:
    def __init__(self):
        self.root, self.nodes = Node(), 1

    def insert(self, prefix, hop):
        net = ipaddress.ip_network(prefix)
        node = self.root
        for bit in bits(net.network_address, net.prefixlen):
            if node.children[bit] is None:
                node.children[bit] = Node()
                self.nodes += 1
            node = node.children[bit]
        node.hop = hop

    def lookup(self, address):
        node, best, steps = self.root, self.root.hop, 0
        for bit in bits(ipaddress.ip_address(address), 32):
            node = node.children[bit]
            if node is None:
                break
            steps += 1
            if node.hop is not None:
                best = node.hop
        return best, steps

ROUTES = [("0.0.0.0/0", "isp"), ("10.0.0.0/8", "corp"), ("10.20.0.0/16", "dc-a"),
          ("10.20.5.0/24", "rack-5"), ("10.20.5.128/25", "rack-5b")]
fib = Trie()
for prefix, hop in ROUTES:
    fib.insert(prefix, hop)

for address in ("10.20.5.200", "10.20.5.77", "10.20.9.1", "10.99.0.1", "8.8.8.8"):
    print(address, fib.lookup(address))
# 10.20.5.200 ('rack-5b', 25)
# 10.20.5.77 ('rack-5', 24)
# 10.20.9.1 ('dc-a', 20)
# 10.99.0.1 ('corp', 9)
# 8.8.8.8 ('isp', 6)

def linear_lookup(routes, address):
    ip = ipaddress.ip_address(address)
    matches = [(ipaddress.ip_network(p).prefixlen, hop) for p, hop in routes if ip in ipaddress.ip_network(p)]
    return max(matches)[1] if matches else None

rng = random.Random(7)
table = {"0.0.0.0/0": "default"}
while len(table) < 300:
    length = rng.randint(8, 28)
    base = (10 << 24) | rng.getrandbits(24)
    net = ipaddress.ip_network((base >> (32 - length) << (32 - length), length))
    table[str(net)] = f"hop{rng.randint(1, 4)}"
big = Trie()
for prefix, hop in table.items():
    big.insert(prefix, hop)
probes = [str(ipaddress.ip_address((10 << 24) | rng.getrandbits(24))) for _ in range(500)]
routes = list(table.items())

DISTANCE = {"connected": 0, "static": 1, "ebgp": 20, "ospf": 110, "rip": 120, "ibgp": 200}

offers = [
    ("192.0.2.0/24", "rip",    2, "via R1"),
    ("192.0.2.0/24", "ospf",  20, "via R2"),
    ("192.0.2.0/24", "ospf",  20, "via R3"),
    ("192.0.2.0/24", "ospf",  30, "via R4"),
    ("198.51.100.0/24", "rip", 5, "via R1"),
    ("198.51.100.0/24", "static", 0, "via R9"),
]

def build_fib(offers):
    best = {}
    for prefix, source, metric, hop in offers:
        rank = (DISTANCE[source], metric)
        if prefix not in best or rank < best[prefix][0]:
            best[prefix] = (rank, [hop])
        elif rank == best[prefix][0]:
            best[prefix][1].append(hop)
    return {prefix: hops for prefix, (_, hops) in sorted(best.items())}

# {'192.0.2.0/24': ['via R2', 'via R3'], '198.51.100.0/24': ['via R9']}

def flow_hash(flow):
    return int.from_bytes(hashlib.sha256(repr(flow).encode()).digest()[:4], "big")

def pick(flow, hops):
    return hops[flow_hash(flow) % len(hops)]

flows = [("10.0.0.%d" % (i % 20), "203.0.113.9", "tcp", 40000 + i, 443) for i in range(2000)]
hops = ["A", "B", "C", "D"]
load = {h: 0 for h in hops}
for flow in flows:
    load[pick(flow, hops)] += 1
moved = sum(pick(f, hops) != pick(f, hops[:3]) for f in flows)

def rendezvous(flow, hops):
    return max(hops, key=lambda h: hashlib.sha256(f"{h}|{flow}".encode()).digest())

on_removed = sum(rendezvous(f, hops) == "D" for f in flows)
moved = sum(rendezvous(f, hops) != rendezvous(f, hops[:3]) for f in flows)

class Nat:
    def __init__(self, public_ip, first_port=40000, idle_timeout=60):
        self.public_ip, self.next_port, self.idle = public_ip, first_port, idle_timeout
        self.out = {}          # (private_ip, private_port, remote) -> public_port
        self.back = {}         # (public_port, remote) -> (private_ip, private_port)
        self.seen = {}         # public_port -> time last used
        self.forwards = {}     # public_port -> (private_ip, private_port)

    def outbound(self, now, src, sport, remote):
        self.expire(now)
        key = (src, sport, remote)
        if key not in self.out:
            self.out[key] = self.next_port
            self.back[(self.next_port, remote)] = (src, sport)
            self.next_port += 1
        port = self.out[key]
        self.seen[port] = now
        return (self.public_ip, port)

    def inbound(self, now, remote, public_port):
        self.expire(now)
        if (public_port, remote) in self.back:
            self.seen[public_port] = now
            return self.back[(public_port, remote)]
        return self.forwards.get(public_port)          # None means: drop

    def expire(self, now):
        for key, port in list(self.out.items()):
            if now - self.seen[port] > self.idle:
                del self.out[key], self.back[(port, key[2])], self.seen[port]

nat = Nat("203.0.113.5")
server = ("198.51.100.7", 443)

nat.forwards[8080] = ("192.168.1.20", 80)

def best_route(routes, local_pref):
    def key(r):
        return (-local_pref.get(r["from"], 100), len(r["path"]), r["from"])
    return min(routes, key=key)

# AS 65000 hears the same prefix (originated by AS 64500) from two providers
via_one = {"from": "ISP1", "path": [64601, 64500]}
via_two = {"from": "ISP2", "path": [64602, 64603, 64500]}

prepended = {"from": "ISP1", "path": [64601, 64500, 64500, 64500]}

def export(route, neighbour):
    if f"no-export-to:{neighbour}" in route["communities"]:
        return None
    return {**route, "path": [64700] + route["path"]}

route = {"path": [65000], "communities": {"no-export-to:PeerB"}}
```

</details>

1. Using `ROUTES`, what are the next hops for `10.20.5.127` and `10.20.5.128`? Explain the difference.
2. Add a route `10.20.5.200/32` with hop `test-host`. Which lookups change, and how many steps does that lookup take?
3. Write `aggregate(prefixes)` that merges prefixes sharing a next hop, using `ipaddress.collapse_addresses`, and apply it to four adjacent `/26` blocks.
4. Offers for one prefix are: iBGP, OSPF cost 10, eBGP. Which wins? What if the eBGP session drops?
5. A NAT has one public address and one remote server address and port. Using ports 1024 to 65535, how many simultaneous connections to that server can it map, and why can it map more if the remotes differ?
6. You want most inbound traffic on provider A. Name two ways to encourage it, and say which is stronger and what it costs.

<details>
<summary>Solutions</summary>

1. ```python
   print(fib.lookup("10.20.5.127")[0], fib.lookup("10.20.5.128")[0])   # rack-5 rack-5b
   ```
   `10.20.5.128/25` covers `.128` to `.255`; `.127` falls back to the `/24`.
2. ```python
   fib.insert("10.20.5.200/32", "test-host")
   print(fib.lookup("10.20.5.200"))        # ('test-host', 32)
   print(fib.lookup("10.20.5.201")[0])     # rack-5b
   ```
   Only that one address changes; it needs all 32 steps.
3. ```python
   def aggregate(prefixes):
       return [str(n) for n in ipaddress.collapse_addresses(ipaddress.ip_network(p) for p in prefixes)]

   print(aggregate(["10.1.0.0/26", "10.1.0.64/26", "10.1.0.128/26", "10.1.0.192/26"]))   # ['10.1.0.0/24']
   ```
4. eBGP (distance 20) beats OSPF (110) and iBGP (200). If the eBGP session drops, OSPF cost 10 takes over.
5. 64,512 ports (65535 minus 1024 plus 1). A mapping is identified by public port **and** remote, so a NAT may reuse a public port for a different remote address or port. Many do; the simple class above hands out a fresh port each time.
6. Prepend your AS on the announcement to provider B (a hint that others can override), or announce more specific prefixes only via A (stronger, because longest prefix match beats preference, but it enlarges the global table and A's failure needs the covering prefix to still be announced through B).

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Routing Protocols](01-routing-protocols.md) · [Inside the Router](02-forwarding-nat-and-policy.md)
