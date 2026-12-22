# Traffic Control: Security Groups, ACLs, Load Balancers, Private Endpoints And Service Mesh

**Prerequisites:** [virtual networks and routing](01-virtual-networks-subnets-and-routing.md), [load balancing](../../07-networking/load-balancing-cdn/01-load-balancing-and-resilience-lab.md) and [zero trust](../../10-security/zero-trust/README.md). **You will learn:** stateful versus stateless filtering, how cloud load balancers route and check health, how private endpoints keep traffic off the internet, and what a service mesh does.

## 1. In plain words

Routing decides **where** a packet can go. Filtering decides **whether** it may. Balancing decides **which copy** gets it.

Analogy: a route is a road, a security group is a doorman who remembers who he let in, a network ACL is a gate with a fixed list that checks every car in both directions, and a load balancer is the host who seats guests at whichever table is free.

## 2. Security groups: stateful

A **security group** is attached to a machine's network interface. It normally contains **allow** rules only. It is **stateful**: once a connection is allowed in one direction, its replies are allowed back automatically.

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
print(web.receive("198.51.100.7", 52000, 443))
# allow
print(web.send("198.51.100.7", 52000, 443))
# allow (reply)
print(web.receive("198.51.100.7", 52001, 22))
# drop
print(web.send("93.184.216.34", 443, 40000))
# drop
```

The reply is allowed although there are no outbound rules. A connection the server starts itself needs an outbound rule.

### Referring to groups, not addresses

Many clouds let a rule say "allow from members of group X". Machines can then be replaced without editing rules.

```python
members = {"web": {"10.0.16.4", "10.0.16.5"}, "batch": {"10.0.20.9"}}
db_inbound = [{"from_group": "web", "port": 5432}]

def db_allows(ip, port):
    return any(port == r["port"] and ip in members[r["from_group"]] for r in db_inbound)

print(db_allows("10.0.16.5", 5432), db_allows("10.0.20.9", 5432))
# True False
members["web"].add("10.0.16.6")
print(db_allows("10.0.16.6", 5432))
# True
```

## 3. Network ACLs: stateless

A **network ACL** guards a whole subnet. Rules are numbered, checked in order, the **first match wins**, and both allow and deny exist. It is **stateless**: a reply is just another packet and needs its own rule, usually to a high "ephemeral" port chosen by the client.

```python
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

print(round_trip("203.0.113.9", 52000, 443, inbound, outbound))
# reply blocked
print(round_trip("198.51.100.7", 52000, 443, inbound, outbound))
# request blocked
fixed = outbound + [(200, "allow", "0.0.0.0/0", 1024, 65535)]
print(round_trip("203.0.113.9", 52000, 443, inbound, fixed))
# works
```

The first attempt fails in the confusing way: the server got the request, but the client sees a timeout.

| | Security group | Network ACL |
|---|----------------|-------------|
| Attached to | interface or instance | subnet |
| State | stateful | stateless |
| Rules | allow only (usually) | allow and deny |
| Order | all rules considered | first match by number |
| Best for | day-to-day access control | broad blocks, a second layer |

## 4. Load balancers

A load balancer gives clients one address and spreads connections over healthy targets.

| Kind | Sees | Can route on | Typical use |
|------|------|--------------|-------------|
| Layer 4 | TCP or UDP | address and port | databases, any TCP protocol |
| Layer 7 | HTTP | host, path, headers | web APIs, many services behind one address |

```python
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
print([lb.pick() for _ in range(4)])
# ['a', 'b', 'c', 'a']
lb.check({"b": False})
print(lb.healthy())
# ['a', 'b', 'c']
lb.check({"b": False})
print(lb.healthy(), [lb.pick() for _ in range(4)])
# ['a', 'c'] ['a', 'c', 'a', 'c']
lb.check({"b": True})
print(lb.healthy())
# ['a', 'b', 'c']
```

Requiring two failures in a row avoids dropping a target for one unlucky check.

### Layer 7 routing

```python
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
```

Layer 7 balancers often also end TLS, so certificates live in one place. Make health checks cheap but meaningful: a check that only proves the process is up misses a broken database connection, while a check that depends on everything can take all targets out at once.

## 5. Private endpoints

By default, calling a provider's storage or database API may go to a public address, through your NAT gateway. A **private endpoint** places an address for that service **inside your subnet**, and DNS in your network resolves the service name to it.

```python
public_dns = {"storage.example.com": "203.0.113.200"}
private_dns = {"storage.example.com": "10.0.16.50"}

def path_to(name, private_endpoint, table):
    ip = ipaddress.ip_address((private_dns if private_endpoint else public_dns)[name])
    matches = [(ipaddress.ip_network(c), t) for c, t in table if ip in ipaddress.ip_network(c)]
    return str(ip), max(matches, key=lambda m: m[0].prefixlen)[1] if matches else "no route"

data_table = [("10.0.0.0/16", "local")]
print(path_to("storage.example.com", False, data_table))
# ('203.0.113.200', 'no route')
print(path_to("storage.example.com", True, data_table))
# ('10.0.16.50', 'local')
```

The isolated data subnet cannot reach the public address but can reach the endpoint. Benefits: traffic stays off the public internet, no NAT is needed for it, and access can be limited to your network. A common failure is DNS still returning the public address.

## 6. Service mesh

As services multiply, each needs encryption, retries, timeouts, identity checks and metrics. A **service mesh** puts this in a **proxy** beside each service (a sidecar, or one per node) and configures all proxies from a central control plane. Application code calls "orders"; the proxies do the rest.

```python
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
print(proxy_call("web", "orders", Flaky(2), metrics=seen))
# ok
print(proxy_call("web", "payments", Flaky(0), metrics=seen))
# 403
print(proxy_call("orders", "payments", Flaky(5), metrics=seen))
# 503
for row in seen:
    print(row)
# ('web', 'orders', 'ok after 3')
# ('web', 'payments', 'denied')
# ('orders', 'payments', 'failed')
```

Real meshes identify the source by a certificate (**mutual TLS**), not a string.

### Retries multiply

If three layers each try up to 3 times, one request can become many at the bottom.

```python
def worst_case_calls(layers, tries):
    return tries ** layers

print([worst_case_calls(n, 3) for n in (1, 2, 3)])
# [3, 9, 27]
```

Retry in one place, with a budget, and only for operations that are safe to repeat.

**Costs of a mesh:** an extra hop, more memory per service and another system to operate. A handful of services often does not need one.

## 7. What changes in real systems

- Rules are written as code and reviewed; a rule open to `0.0.0.0/0` on an admin port is a common audit finding.
- A web application firewall can inspect HTTP requests at the edge.
- Balancers **drain** connections from a target before removing it during a deployment.
- Flow logs show which rule dropped traffic only indirectly, so change one thing at a time.

## 8. Common mistakes

- Opening SSH or database ports to the whole internet.
- Forgetting ephemeral ports in a network ACL.
- Numbering a broad allow before a narrow deny.
- Health checks that are too deep, removing every target together.
- Creating a private endpoint but leaving DNS pointing at the public address.
- Assuming the mesh makes an application secure without authorisation rules.

## 9. Two real-world examples

**Example 1: A private database.** The database group allows port 5432 only from the application group. Scaling the application adds members, and no rule changes.

**Example 2: Intermittent timeouts after hardening.** A team added a network ACL allowing only inbound 443. Calls made by the servers to another service began timing out, because the replies arrived on ephemeral ports that the inbound rules blocked.

## 10. Practice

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
   ```python
   two = Balancer(["a", "b"])
   two.check({"a": False})
   two.check({"a": False})
   print([two.pick() for _ in range(3)])
   # ['b', 'b', 'b']
   ```
4. Layer 7.
5. DNS still resolves to the public address.
6. 2 to the power 4:
   ```python
   print(worst_case_calls(4, 2))
   # 16
   ```

</details>

## 11. Check yourself

1. What does stateful mean for a firewall?
2. Which of the two supports deny rules?
3. What are ephemeral ports?
4. Why require several failed health checks?
5. What does a layer 4 balancer not see?
6. What two things make a private endpoint work?
7. What is a sidecar?
8. Why can retries make an outage worse?

<details>
<summary>Answers</summary>

1. It remembers allowed connections and permits their replies.
2. The network ACL.
3. High, temporary ports a client picks for its side of a connection.
4. To avoid removing a healthy target over one blip.
5. HTTP details such as paths and headers.
6. An address in your network and DNS that resolves the service name to it.
7. A proxy running next to a service that handles its network traffic.
8. They multiply load on a system that is already struggling.

</details>

[Back to Cloud And DevOps](../README.md)
