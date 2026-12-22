# Cloud Networking

A cloud network is a private network described in software. This page covers how you carve up addresses, steer packets, filter them and spread them across servers.

## Detailed lessons

- [Virtual networks, subnets and routing](01-virtual-networks-subnets-and-routing.md): CIDR planning, route tables, internet gateways, NAT and peering
- [Traffic control](02-filtering-load-balancers-private-endpoints-and-mesh.md): security groups, network ACLs, load balancers, private endpoints and service mesh

The rest of this page is the concept overview and quick reference.

## 1. The picture

Think of an office building. The **virtual network** is the building, **subnets** are floors, **route tables** are signposts, **filters** are doormen and a **load balancer** is the receptionist who sends each visitor to a free desk.

```text
internet -> internet gateway -> [public subnet: load balancer, NAT]
                                       |
                                [private subnet: application]
                                       |
                                [data subnet: database]
```

Basics of addressing are in [packets and subnets](../../07-networking/tcp-ip-osi/01-packets-addressing-and-subnets.md).

## 2. Address ranges

A block is written as **CIDR**: `10.0.0.0/16` fixes 16 bits and leaves 16 for hosts.

```python
import ipaddress

vpc = ipaddress.ip_network("10.0.0.0/16")
print(vpc.num_addresses)
# 65536
print([str(n) for n in vpc.subnets(new_prefix=18)])
# ['10.0.0.0/18', '10.0.64.0/18', '10.0.128.0/18', '10.0.192.0/18']
```

A shorter prefix means a bigger block. Plan ranges that do not overlap with other networks you may connect to, and leave room to grow.

## 3. Subnets and zones

In AWS each subnet lives in one zone; in Azure and Google Cloud a subnet can span the zones of its region. In every case, run each tier in several zones so that losing one leaves the others working. The layout below follows the AWS style.

| Subnet | Holds | Default route |
|--------|-------|---------------|
| Public | load balancer, NAT gateway | internet gateway |
| Private | application servers | NAT gateway |
| Data | databases | none |

## 4. Route tables

The most specific matching route wins.

```python
def next_hop(table, address):
    ip = ipaddress.ip_address(address)
    hits = [(ipaddress.ip_network(c), t) for c, t in table if ip in ipaddress.ip_network(c)]
    return max(hits, key=lambda h: h[0].prefixlen)[1] if hits else "drop"

table = [("10.0.0.0/16", "local"), ("0.0.0.0/0", "nat-gateway")]
print(next_hop(table, "10.0.4.4"), next_hop(table, "93.184.216.34"))
# local nat-gateway
```

## 5. NAT

A **NAT gateway** lets private machines start connections to the internet while outsiders cannot start connections to them. It swaps the private source address for its own and remembers the mapping. It has limited ports per address.

## 6. Filtering

| | Security group | Network ACL |
|---|----------------|-------------|
| Guards | a machine's interface | a subnet |
| Stateful? | yes | no |
| Rules | allow | allow and deny, in order |

Stateless means replies need their own rule, usually for high ephemeral ports.

```python
def acl(rules, port):
    for low, high, action in rules:
        if low <= port <= high:
            return action
    return "deny"

only_https = [(443, 443, "allow")]
print(acl(only_https, 443), acl(only_https, 52000))
# allow deny
```

The second result is why a reply to a client on port 52000 would be dropped.

## 7. Load balancers

They give one stable address, check health and spread traffic. **Layer 4** forwards connections by address and port; **layer 7** understands HTTP and can route by host or path and end TLS.

```python
targets, down = ["a", "b", "c"], {"b"}
live = [t for t in targets if t not in down]
print([live[i % len(live)] for i in range(4)])
# ['a', 'c', 'a', 'c']
```

## 8. Private endpoints

An address inside your subnet for a provider or partner service, with DNS pointing to it. Traffic stays private and needs no NAT.

## 9. Service mesh

Proxies beside every service handle mutual TLS, authorisation between services, retries, timeouts and metrics, configured centrally. It helps when there are many services and costs extra hops and operational effort.

## 10. Debugging "I cannot connect"

Work outwards in order, changing one thing at a time:

1. **Name:** does DNS give the address you expect?
2. **Route:** does the source subnet have a route there, and is there a route back?
3. **Filters:** security group on both ends, then network ACLs in both directions.
4. **Listener:** is the program listening on that port and on the right interface?
5. **Health:** does the load balancer consider the target healthy?

A **timeout** often points to a dropped packet (route or filter); **connection refused** usually means the machine was reached but nothing is listening.

## 11. Common mistakes

- Overlapping or tiny address ranges.
- Admin ports open to `0.0.0.0/0`.
- Forgetting return traffic in network ACLs.
- One zonal NAT gateway serving all zones (AWS also offers a regional NAT gateway that spans zones).
- Assuming peering is transitive.
- DNS not updated for a private endpoint.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What is a virtual network? | Your private address space and routing inside a cloud. |
| What does `/20` mean? | 20 fixed bits, leaving 12, so 4096 addresses. |
| What makes a subnet public? | A route to an internet gateway. |
| Which route wins? | The most specific (longest prefix). |
| What is NAT for? | Outbound access for private machines without inbound access. |
| Security group versus ACL? | Stateful per interface versus stateless ordered rules per subnet. |
| Layer 4 versus layer 7? | Address and port versus HTTP-aware routing. |
| What is a private endpoint? | A private address in your network for a service. |
| What does a mesh add? | Encryption, identity, retries and metrics between services via proxies. |
| Timeout or refused? | Timeout suggests a drop; refused suggests nothing is listening. |

## Sources

- [RFC 1918](https://datatracker.ietf.org/doc/html/rfc1918): private address blocks
- [AWS VPC: subnet sizing](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-sizing.html): reserved addresses
- [AWS VPC: subnets](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html): one zone per subnet and public subnets
- [Azure virtual networks overview](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview): Azure subnets span zones
- [Azure virtual network FAQ](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-faq): reserved addresses and non-transitive peering
- [Google Cloud: subnets](https://docs.cloud.google.com/vpc/docs/subnets): subnets are regional
- [AWS NAT gateway basics](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-basics.html): connection limits and per-zone advice
- [AWS regional NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateways-regional.html): NAT spanning zones
- [AWS egress-only internet gateway](https://docs.aws.amazon.com/vpc/latest/userguide/egress-only-internet-gateway.html): outbound-only IPv6
- [AWS VPC peering basics](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-basics.html): no transitive or overlapping peering
- [AWS VPC: infrastructure security](https://docs.aws.amazon.com/vpc/latest/userguide/infrastructure-security.html): security groups versus network ACLs
- [AWS VPC: custom network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/custom-network-acl.html): ephemeral ports
- [Elastic Load Balancing: how it works](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/how-elastic-load-balancing-works.html): health checks and layer 4 versus 7
- [AWS PrivateLink: access AWS services](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-aws-services.html): private endpoints and DNS
- [Istio: data plane modes](https://istio.io/latest/docs/overview/dataplane-modes/): sidecar and ambient mesh, mutual TLS

Back to the [part overview](../README.md).
