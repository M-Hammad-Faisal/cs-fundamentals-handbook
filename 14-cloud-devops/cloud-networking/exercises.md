# Cloud Networking: Exercises

These problems go with the [Cloud Networking lesson](README.md). Try each one before opening its solution.

## Problems

### Virtual Networks

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import ipaddress

vpc = ipaddress.ip_network("10.0.0.0/16")
# 65536 255.255.0.0 10.0.0.0 10.0.255.255
# True False

blocks = list(vpc.subnets(new_prefix=20))
# 16
plan = {}
names = [f"{tier}-{zone}" for tier in ("public", "private", "data") for zone in "abc"]
for name, block in zip(names, blocks):
    plan[name] = block
for name, block in plan.items():
    print(f"{name:<10} {str(block):<15} {block.num_addresses}")
# public-a   10.0.0.0/20     4096
# public-b   10.0.16.0/20    4096
# public-c   10.0.32.0/20    4096
# private-a  10.0.48.0/20    4096
# private-b  10.0.64.0/20    4096
# private-c  10.0.80.0/20    4096
# data-a     10.0.96.0/20    4096
# data-b     10.0.112.0/20   4096
# data-c     10.0.128.0/20   4096

def usable(prefix, reserved=5):
    return max(0, 2 ** (32 - prefix) - reserved)

for prefix in (28, 24, 20):
    print(f"/{prefix}", usable(prefix))
# /28 11
# /24 251
# /20 4091

office = ipaddress.ip_network("10.0.8.0/22")
lab = ipaddress.ip_network("10.20.0.0/16")
# True False

def next_hop(table, address):
    ip = ipaddress.ip_address(address)
    matches = [(ipaddress.ip_network(cidr), target) for cidr, target in table
               if ip in ipaddress.ip_network(cidr)]
    if not matches:
        return "drop (no route)"
    return max(matches, key=lambda m: m[0].prefixlen)[1]

public_table = [("10.0.0.0/16", "local"), ("0.0.0.0/0", "internet-gateway")]
private_table = [("10.0.0.0/16", "local"), ("10.20.0.0/16", "peering"), ("0.0.0.0/0", "nat-gateway")]
data_table = [("10.0.0.0/16", "local")]

for address in ("10.0.33.9", "10.20.4.4", "93.184.216.34"):
    print(f"{address:<14}", "public:", next_hop(public_table, address),
          "| private:", next_hop(private_table, address),
          "| data:", next_hop(data_table, address))
# 10.0.33.9      public: local | private: local | data: local
# 10.20.4.4      public: internet-gateway | private: peering | data: drop (no route)
# 93.184.216.34  public: internet-gateway | private: nat-gateway | data: drop (no route)

def reachable_from_internet(machine, table, allowed_ports, port):
    reasons = []
    if not machine.get("public_ip"):
        reasons.append("no public address")
    if ("0.0.0.0/0", "internet-gateway") not in table:
        reasons.append("no route to an internet gateway")
    if port not in allowed_ports:
        reasons.append(f"port {port} blocked")
    return reasons or ["reachable"]

# ['reachable']
# ['no public address', 'no route to an internet gateway']

class Nat:
    def __init__(self, public_ip, first_port=1024, ports=64512):
        self.public_ip = public_ip
        self.next_port = first_port
        self.limit = first_port + ports
        self.out, self.back = {}, {}

    def outbound(self, src_ip, src_port, dst_ip, dst_port):
        key = (src_ip, src_port, dst_ip, dst_port)
        if key not in self.out:
            if self.next_port >= self.limit:
                raise RuntimeError("out of ports")
            self.out[key] = self.next_port
            self.back[(self.next_port, dst_ip, dst_port)] = (src_ip, src_port)
            self.next_port += 1
        return self.public_ip, self.out[key]

    def inbound(self, src_ip, src_port, public_port):
        return self.back.get((public_port, src_ip, src_port), "dropped: nobody asked for this")

nat = Nat("203.0.113.5")
# ('203.0.113.5', 1024)
# ('203.0.113.5', 1025)
# ('10.0.32.8', 50000)
# dropped: nobody asked for this

small = Nat("203.0.113.5", ports=3)
for i in range(4):
    try:
        print(small.outbound("10.0.16.4", 40000 + i, "93.184.216.34", 443)[1])
    except RuntimeError as error:
        print(error)
# 1024
# 1025
# 1026
# out of ports

peers = {("app", "shared"), ("shared", "data")}

def can_talk(a, b):
    return (a, b) in peers or (b, a) in peers

# True False
```

</details>

1. How many `/24` subnets fit in a `/16`, and how many addresses in each?
2. Is `172.20.5.1` inside `172.16.0.0/12`?
3. With `private_table`, where does a packet to `10.20.1.1` go, and why not to `nat-gateway`?
4. Split `10.0.0.0/24` into four equal subnets and list them.
5. A NAT gateway receives a packet for port 1024 from an address it never contacted. What happens?
6. Networks `10.0.0.0/16` and `10.0.128.0/17` need peering. What is the problem?

<details>
<summary>Solutions</summary>

1. 256 subnets of 256 addresses:
   ```python no-run
   print(len(list(ipaddress.ip_network("10.0.0.0/16").subnets(new_prefix=24))), 2 ** 8)
   # 256 256
   ```
2. Yes:
   ```python no-run
   print(ipaddress.ip_address("172.20.5.1") in ipaddress.ip_network("172.16.0.0/12"))
   # True
   ```
3. To `peering`, because `/16` is more specific than `/0`.
   ```python no-run
   print(next_hop(private_table, "10.20.1.1"))
   # peering
   ```
4. Use `new_prefix=26`:
   ```python no-run
   print([str(n) for n in ipaddress.ip_network("10.0.0.0/24").subnets(new_prefix=26)])
   # ['10.0.0.0/26', '10.0.0.64/26', '10.0.0.128/26', '10.0.0.192/26']
   ```
5. It is dropped: there is no matching entry.
6. The second range is inside the first, so they overlap and cannot be routed unambiguously.

</details>

### Traffic Control

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import ipaddress

def rule_matches(rule, ip, port):
    low, high = rule["ports"]
    return ipaddress.ip_address(ip) in ipaddress.ip_network(rule["cidr"]) and low <= port <= high

class SecurityGroup:
    def __init__(self, inbound, outbound):
        self.inbound, self.outbound = inbound, outbound
        self.connections = set()

    def receive(self, src_ip, src_port, dst_port):
        if (src_ip, src_port, dst_port) in self.connections:
            return "allow (reply)"
        if any(rule_matches(r, src_ip, dst_port) for r in self.inbound):
            self.connections.add((src_ip, src_port, dst_port))
            return "allow"
        return "drop"

    def send(self, dst_ip, dst_port, src_port):
        if (dst_ip, dst_port, src_port) in self.connections:
            return "allow (reply)"
        if any(rule_matches(r, dst_ip, dst_port) for r in self.outbound):
            self.connections.add((dst_ip, dst_port, src_port))
            return "allow"
        return "drop"

web = SecurityGroup(inbound=[{"cidr": "0.0.0.0/0", "ports": (443, 443)}], outbound=[])
# allow
# allow (reply)
# drop
# drop

members = {"web": {"10.0.16.4", "10.0.16.5"}, "batch": {"10.0.20.9"}}
db_inbound = [{"from_group": "web", "port": 5432}]

def db_allows(ip, port):
    return any(port == r["port"] and ip in members[r["from_group"]] for r in db_inbound)

# True False
members["web"].add("10.0.16.6")
# True

def acl_check(rules, ip, port):
    for number, action, cidr, low, high in sorted(rules):
        if ipaddress.ip_address(ip) in ipaddress.ip_network(cidr) and low <= port <= high:
            return action
    return "deny"

inbound = [(100, "deny", "198.51.100.0/24", 0, 65535), (200, "allow", "0.0.0.0/0", 443, 443)]
outbound = [(100, "allow", "0.0.0.0/0", 443, 443)]

def round_trip(client_ip, client_port, server_port, inbound, outbound):
    request = acl_check(inbound, client_ip, server_port)
    if request == "deny":
        return "request blocked"
    reply = acl_check(outbound, client_ip, client_port)
    return "works" if reply == "allow" else "reply blocked"

# reply blocked
# request blocked
fixed = outbound + [(200, "allow", "0.0.0.0/0", 1024, 65535)]
# works

class Balancer:
    def __init__(self, targets, fail_after=2):
        self.targets = targets
        self.failures = {t: 0 for t in targets}
        self.fail_after = fail_after
        self.turn = 0

    def check(self, results):
        for target, ok in results.items():
            self.failures[target] = 0 if ok else self.failures[target] + 1

    def healthy(self):
        return [t for t in self.targets if self.failures[t] < self.fail_after]

    def pick(self):
        live = self.healthy()
        if not live:
            raise RuntimeError("no healthy targets")
        target = live[self.turn % len(live)]
        self.turn += 1
        return target

lb = Balancer(["a", "b", "c"])
# ['a', 'b', 'c', 'a']
lb.check({"b": False})
# ['a', 'b', 'c']
lb.check({"b": False})
# ['a', 'c'] ['a', 'c', 'a', 'c']
lb.check({"b": True})
# ['a', 'b', 'c']

def route_request(path, rules, default):
    for prefix, pool in sorted(rules.items(), key=lambda r: -len(r[0])):
        if path.startswith(prefix):
            return pool
    return default

rules = {"/api/": "api-pool", "/api/images/": "image-pool"}
for path in ("/api/users", "/api/images/1", "/index.html"):
    print(path, route_request(path, rules, "web-pool"))
# /api/users api-pool
# /api/images/1 image-pool
# /index.html web-pool

public_dns = {"storage.example.com": "203.0.113.200"}
private_dns = {"storage.example.com": "10.0.16.50"}

def path_to(name, private_endpoint, table):
    ip = ipaddress.ip_address((private_dns if private_endpoint else public_dns)[name])
    matches = [(ipaddress.ip_network(c), t) for c, t in table if ip in ipaddress.ip_network(c)]
    return str(ip), max(matches, key=lambda m: m[0].prefixlen)[1] if matches else "no route"

data_table = [("10.0.0.0/16", "local")]
# ('203.0.113.200', 'no route')
# ('10.0.16.50', 'local')

ALLOWED = {("web", "orders"), ("orders", "payments")}

class Flaky:
    def __init__(self, failures):
        self.failures = failures

    def __call__(self):
        if self.failures:
            self.failures -= 1
            raise ConnectionError("reset")
        return "ok"

def proxy_call(source, destination, handler, retries=2, metrics=None):
    metrics = metrics if metrics is not None else []
    if (source, destination) not in ALLOWED:
        metrics.append((source, destination, "denied"))
        return "403"
    for attempt in range(retries + 1):
        try:
            result = handler()
            metrics.append((source, destination, f"ok after {attempt + 1}"))
            return result
        except ConnectionError:
            pass
    metrics.append((source, destination, "failed"))
    return "503"

seen = []
# ok
# 403
# 503
for row in seen:
    print(row)
# ('web', 'orders', 'ok after 3')
# ('web', 'payments', 'denied')
# ('orders', 'payments', 'failed')

def worst_case_calls(layers, tries):
    return tries ** layers

# [3, 9, 27]
```

</details>

1. A security group allows inbound 80 only. Can the server answer a request?
2. In the ACL lesson, why does rule 100 deny win over rule 200 allow for `198.51.100.7`?
3. With `Balancer(["a","b"])`, two failed checks on `a`: which targets are picked next?
4. Which balancer layer can route `/api` to a different pool?
5. You added a private endpoint but traffic still leaves through NAT. Give one cause.
6. A call chain has 4 layers with 2 tries each. Worst case calls at the bottom?

<details>
<summary>Solutions</summary>

1. Yes: the reply is part of an allowed connection.
2. ACL rules are read in number order and the first match decides.
3. Only `b`:
   ```python no-run
   two = Balancer(["a", "b"])
   two.check({"a": False})
   two.check({"a": False})
   print([two.pick() for _ in range(3)])
   # ['b', 'b', 'b']
   ```
4. Layer 7.
5. DNS still resolves to the public address.
6. 2 to the power 4:
   ```python no-run
   print(worst_case_calls(4, 2))
   # 16
   ```

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Virtual Networks](01-virtual-networks-subnets-and-routing.md) · [Traffic Control](02-filtering-load-balancers-private-endpoints-and-mesh.md)
