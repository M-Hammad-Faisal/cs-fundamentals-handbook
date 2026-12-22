# Part 11: Distributed Systems

How systems made of many machines stay correct and available when networks fail and clocks disagree. Each lesson builds the idea in runnable Python (simulated networks, a Raft cluster, an LSM tree) so you can watch the failures happen and see the fix.

**Prerequisites:** [networking](../07-networking/README.md), [operating systems](../06-operating-systems/README.md), [databases](../05-databases/README.md), and the [system design basics](../09-interview-playbook/system-design-basics/README.md) chapter.

## Topics in this part

Read the topics in this order. Each has an overview, detailed lessons, exercises with solutions and a one-page summary (the full map is in the [index](../INDEX.md)).

<!-- topics:start -->
| Topic | Lessons | Exercises | Summary |
|-------|---------|-----------|---------|
| Foundations of Distributed Systems | [overview](foundations/README.md)<br>[Failures, Time and Clocks in Distributed Systems](foundations/01-failures-time-and-clocks.md)<br>[Consistency Models, CAP and Hybrid Clocks](foundations/02-consistency-models-cap-and-hybrid-clocks.md) | [ex](foundations/exercises.md) | [sum](foundations/summary.md) |
| Replication and Sharding | [overview](replication-sharding/README.md)<br>[Replication, Quorums and Sharding](replication-sharding/01-replication-and-sharding.md)<br>[When Copies Disagree](replication-sharding/02-lag-conflicts-and-crdts.md) | [ex](replication-sharding/exercises.md) | [sum](replication-sharding/summary.md) |
| Consensus | [overview](consensus/README.md)<br>[Consensus and Raft](consensus/01-consensus-and-raft.md)<br>[Raft in Depth](consensus/02-raft-commit-snapshots-membership-reads.md) | [ex](consensus/exercises.md) | [sum](consensus/summary.md) |
| Paxos | [overview](paxos/README.md)<br>[Paxos Step by Step](paxos/01-the-protocol-step-by-step.md)<br>[Paxos Under Faults](paxos/02-faults-safety-testing-and-liveness.md) | [ex](paxos/exercises.md) | [sum](paxos/summary.md) |
| Multi-Paxos and Paxos Variants | [overview](multi-paxos/README.md)<br>[Multi-Paxos](multi-paxos/01-multi-paxos-log-replication.md)<br>[Paxos Versus Raft, Membership, Snapshots and Variants](multi-paxos/02-paxos-vs-raft-and-variants.md) | [ex](multi-paxos/exercises.md) | [sum](multi-paxos/summary.md) |
| Gossip Protocols and Membership | [overview](gossip-and-membership/README.md)<br>[Epidemic Gossip](gossip-and-membership/01-epidemic-gossip.md)<br>[Anti-Entropy, Merkle Trees and Gossiped Membership](gossip-and-membership/02-anti-entropy-and-membership.md) | [ex](gossip-and-membership/exercises.md) | [sum](gossip-and-membership/summary.md) |
| Failure Detection | [overview](failure-detection/README.md)<br>[Heartbeats, Timeouts and the Phi Accrual Detector](failure-detection/01-heartbeats-and-phi-accrual.md)<br>[SWIM](failure-detection/02-swim-and-indirect-probing.md) | [ex](failure-detection/exercises.md) | [sum](failure-detection/summary.md) |
| Leader Election, Leases and Fencing | [overview](leader-election-and-leases/README.md)<br>[Leases and the Paused Leader](leader-election-and-leases/01-leases-and-the-paused-leader.md)<br>[Fencing Tokens and Distributed Locks](leader-election-and-leases/02-fencing-tokens-and-distributed-locks.md)<br>[Classic Election Algorithms](leader-election-and-leases/03-bully-and-ring-election.md) | [ex](leader-election-and-leases/exercises.md) | [sum](leader-election-and-leases/summary.md) |
| Service Discovery | [overview](service-discovery/README.md)<br>[Registries, Health Checks and TTLs](service-discovery/01-registries-health-checks-and-ttls.md)<br>[DNS Discovery and Caching Pitfalls](service-discovery/02-dns-discovery-and-caching-pitfalls.md)<br>[Rolling Deploys, Retries and Circuit Breakers](service-discovery/03-rolling-deploys-retries-and-circuit-breakers.md) | [ex](service-discovery/exercises.md) | [sum](service-discovery/summary.md) |
| Distributed Transactions and Reliability Patterns | [overview](transactions/README.md)<br>[Idempotency, Retries, Circuit Breakers, Sagas and the Outbox](transactions/01-idempotency-retries-and-sagas.md)<br>[Atomic Commit and Isolation Across Services](transactions/02-atomic-commit-and-isolation-across-services.md) | [ex](transactions/exercises.md) | [sum](transactions/summary.md) |
| Messaging and Storage | [overview](messaging-storage/README.md)<br>[Logs, Queues and LSM Trees](messaging-storage/01-logs-queues-and-lsm-trees.md)<br>[Stream Processing](messaging-storage/02-stream-processing-windows-watermarks-and-backpressure.md) | [ex](messaging-storage/exercises.md) | [sum](messaging-storage/summary.md) |
| Observability | [overview](observability/README.md)<br>[Observability](observability/01-observability-logs-metrics-traces-slos.md)<br>[Percentiles, Sampling, Burn-Rate Alerts and Debugging a Slow Request](observability/02-percentiles-sampling-alerting-and-incidents.md) | [ex](observability/exercises.md) | [sum](observability/summary.md) |
<!-- topics:end -->

## How the lessons connect

Failures and clocks (1) explain *why* you need copies and agreement. Replication and sharding (2) scale data; consensus (3) keeps the copies in agreement. Retries, sagas and the outbox (4) keep business operations correct across services. Logs and LSM trees (5) show how the data is actually stored and moved. Observability (6) lets you see all of it in production.

## Related lessons

- [System design basics](../09-interview-playbook/system-design-basics/README.md) and [more designs and reliability](../09-interview-playbook/system-design-basics/02-five-more-designs.md): applying these ideas in interviews
- [Load balancing and resilience lab](../07-networking/load-balancing-cdn/01-load-balancing-and-resilience-lab.md)
- [Transactions and ACID](../05-databases/transactions-acid/README.md) and [NoSQL](../05-databases/nosql/README.md)
- [Security](../10-security/README.md)

Back to the [handbook home](../README.md) · [index](../INDEX.md).
