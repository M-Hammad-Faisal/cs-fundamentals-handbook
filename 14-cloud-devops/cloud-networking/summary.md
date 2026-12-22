# Cloud Networking: One-Page Summary

## Key facts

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

## Pitfalls

- A range so small that autoscaling runs out of addresses.
- Using the same `10.0.0.0/16` everywhere and then needing to peer them.
- Calling a subnet private while its table has a route to an internet gateway.
- Opening SSH or database ports to the whole internet.
- Forgetting ephemeral ports in a network ACL.
- Numbering a broad allow before a narrow deny.

## Self-check

- **What makes a subnet public?** Its route table sends internet traffic to an internet gateway.
- **How does a router choose between two matching routes?** The longest (most specific) prefix wins.
- **Why leave unused blocks in an address plan?** For new tiers or zones; resizing later is hard.
- **What does a NAT gateway remember, and why?** The mapping from public port to private address and port, so replies reach the right machine.
- **Why can NAT run out of ports?** Each connection to a destination uses a port, and there are about 65 thousand per address, and a provider may allow fewer.
- **Is peering transitive?** Usually not.
- **What does stateful mean for a firewall?** It remembers allowed connections and permits their replies.
- **Which of the two supports deny rules?** The network ACL.
- **What are ephemeral ports?** High, temporary ports a client picks for its side of a connection.
- **Why require several failed health checks?** To avoid removing a healthy target over one blip.
- **What does a layer 4 balancer not see?** HTTP details such as paths and headers.
- **What two things make a private endpoint work?** An address in your network and DNS that resolves the service name to it.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Virtual Networks](01-virtual-networks-subnets-and-routing.md) · [Traffic Control](02-filtering-load-balancers-private-endpoints-and-mesh.md)
