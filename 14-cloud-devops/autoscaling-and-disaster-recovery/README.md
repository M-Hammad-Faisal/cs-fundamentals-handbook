# Autoscaling And Disaster Recovery

How a service keeps up with changing load, and how it comes back after something goes badly wrong.

## Detailed lessons

- [Autoscaling policies and capacity](01-autoscaling-policies-and-capacity.md): capacity arithmetic, target tracking and step policies, startup delay, oscillation and how to damp it
- [Backups, recovery and chaos testing](02-backups-recovery-and-chaos.md): RPO and RTO, backup chains, point-in-time recovery, restore tests, multi-region strategies, chaos experiments

The rest of this page is the concept overview and quick reference.

## 1. The idea

A restaurant calls in extra staff for a busy evening; that is **autoscaling**. It also has a plan for a kitchen fire: where the recipes are copied, where to cook instead and how soon it can reopen; that is **disaster recovery**. One handles expected change, the other unexpected loss. Both are only trustworthy if they are rehearsed.

## 2. Capacity and headroom

```python
import math

load, per_instance, target = 900, 100, 0.6
print(math.ceil(load / (per_instance * target)), "instances")
# 15 instances
```

The 40 percent left idle is **headroom**, for bursts, failures and the minutes new instances take to start. Running close to full makes latency climb steeply.

## 3. Scaling policies

| Policy | Idea |
|--------|------|
| Target tracking | keep a metric at a target: `ceil(current * metric / target)` |
| Step | bigger changes the further past a threshold |
| Scheduled | change size at known times |
| Predictive | forecast from history, with a reactive rule as a safety net |

**Vertical** scaling means a bigger machine; **horizontal** means more of them. Always set a minimum and a maximum.

```python
def desired(current, metric, target, low=2, high=20):
    return min(high, max(low, math.ceil(current * metric / target - 1e-9)))

for metric in (0.1, 0.6, 0.9, 3.0):
    print(f"{metric:>4} -> {desired(8, metric, 0.6)}")
#  0.1 -> 2
#  0.6 -> 8
#  0.9 -> 12
#  3.0 -> 20
```

Pick a signal that falls when you add instances. CPU suits compute; backlog suits workers.

## 4. Oscillation

An autoscaler changes what it measures. React to every wobble and the fleet swings up and down.

| Remedy | Effect |
|--------|--------|
| Tolerance band | ignores small differences |
| Cooldown | spaces out actions |
| Stabilisation window | scales down only if recent history agrees |
| Fast up, slow down | protects users first |

Startup delay makes it worse: count instances already starting, or you order them twice.

## 5. RPO and RTO

**RPO** is how much recent data you can afford to lose. **RTO** is how long you can afford to be down. They choose your design and your bill.

```python
last_copy, failure, restored = 120, 185, 260               # minutes on a clock
print("data lost:", failure - last_copy, "min | downtime:", restored - failure, "min")
# data lost: 65 min | downtime: 75 min
```

## 6. Backups

| Type | Holds |
|------|-------|
| Full | everything |
| Incremental | changes since the previous backup |
| Differential | changes since the last full |
| Change log | every change, for point-in-time recovery |

Keep copies on different hardware, in another place and under separate credentials. A **replica is not a backup**: it copies your mistake. A backup counts only once a **restore test** has checked the content.

## 7. Multi-region strategies

From cheapest and slowest to dearest and fastest:

1. **Backup and restore:** rebuild from copies.
2. **Pilot light:** data is replicating, compute is mostly off.
3. **Warm standby:** a small copy is running.
4. **Active-active:** both regions serve users, and writes can conflict.

Failover needs a clear decision maker to avoid two primaries, and you need a plan to fail back.

## 8. Chaos testing

Break something on purpose, in a controlled way: state what "healthy" looks like, predict what will happen, limit the blast radius, set an abort condition, then fix what you learned.

```python
def survives(replicas, lost, needed):
    return replicas - lost >= needed

for lost in (0, 1, 2):
    print(lost, "lost ->", "ok" if survives(3, lost, needed=2) else "overloaded")
# 0 lost -> ok
# 1 lost -> ok
# 2 lost -> overloaded
```

A drill tests whether the real system agrees with this arithmetic.

## 9. Where it appears in real systems

| Feature | Examples of the idea |
|---------|----------------------|
| Instance groups with scaling rules | offered by the major cloud providers |
| Pod autoscaling | Kubernetes Horizontal Pod Autoscaler |
| Point-in-time recovery | database write-ahead or binary logs |
| Immutable or locked storage | object-storage retention settings |
| Fault injection | chaos engineering tools, or simply switching an instance off |

Related: [monitoring and alerting](../monitoring-and-alerting/README.md), [replication and sharding](../../11-distributed-systems/replication-sharding/README.md), [observability](../../11-distributed-systems/observability/README.md).

## 10. Common mistakes

- No headroom or no maximum.
- Scaling down as eagerly as up.
- Scaling the web tier into a database that cannot keep up.
- Backups never restored.
- Treating replication as backup.
- A recovery plan stored only in the system that is down.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| How many instances? | `ceil(load / (per-instance capacity * target utilisation))`, plus spare for failures. |
| What is target tracking? | `desired = ceil(current * metric / target)`, within a minimum and maximum. |
| Why do autoscalers oscillate? | They react to noise or before their last change has taken effect. |
| How is flapping damped? | Tolerance, cooldown, stabilisation window, slow scale-down. |
| RPO versus RTO? | Data you may lose versus time you may be down. |
| Full, incremental, differential? | Everything; changes since the last backup; changes since the last full. |
| Is a replica a backup? | No. It copies deletions and corruption too. |
| Four multi-region strategies? | Backup and restore, pilot light, warm standby, active-active. |
| What makes chaos testing safe? | Steady state, hypothesis, small blast radius and an abort condition. |

## Sources

- [Kubernetes: Horizontal Pod Autoscaling](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/): formula, tolerance, stabilisation
- [EC2 Auto Scaling: predictive scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-predictive-scaling.html): forecasting from history
- [M/M/1 queue](https://en.wikipedia.org/wiki/M/M/1_queue): response time near full utilisation
- [NIST glossary: recovery point objective](https://csrc.nist.gov/glossary/term/recovery_point_objective): RPO
- [NIST glossary: recovery time objective](https://csrc.nist.gov/glossary/term/recovery_time_objective): RTO
- [AWS: disaster recovery options](https://docs.aws.amazon.com/whitepapers/latest/disaster-recovery-workloads-on-aws/disaster-recovery-options-in-the-cloud.html): the four strategies
- [PostgreSQL: continuous archiving and PITR](https://www.postgresql.org/docs/current/continuous-archiving.html): write-ahead log recovery
- [MariaDB: binary log](https://mariadb.com/docs/server/server-management/server-monitoring-logs/binary-log): binary log recovery
- [PostgreSQL: standby servers](https://www.postgresql.org/docs/current/warm-standby.html): synchronous replication
- [Backblaze: the 3-2-1 backup strategy](https://www.backblaze.com/blog/the-3-2-1-backup-strategy/): the 3-2-1 rule of thumb
- [Amazon S3: Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html): locked storage
- [Principles of Chaos Engineering](https://principlesofchaos.org/): steady state, hypothesis, blast radius

Back to the [part overview](../README.md).
