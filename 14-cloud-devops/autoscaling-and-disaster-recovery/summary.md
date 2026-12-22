# Autoscaling And Disaster Recovery: One-Page Summary

## Key facts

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

## Pitfalls

- No headroom, so every scale-up is late.
- Ignoring startup time.
- Counting only ready instances and ordering again.
- Never restoring a backup until the emergency.
- Treating replicas as backups.
- Backups in the same account or region as the data.

## Self-check

- **What is headroom for?** To absorb bursts and failures while new capacity starts.
- **State the target-tracking formula.** `desired = ceil(current * metric / target)`.
- **Why does startup delay matter?** Capacity ordered now only helps later, so demand in between must be covered by headroom.
- **Why do autoscalers oscillate?** They act on noise, or act again before the previous action has had an effect.
- **Why scale down more slowly than up?** A late removal costs a little money; an early removal can cause errors.
- **When is CPU a poor signal?** When the work is waiting on something else rather than computing.
- **Define RPO and RTO.** RPO: how much recent data may be lost. RTO: how long the service may be down.
- **What does restoring from incrementals need?** The full backup and every incremental after it, in order.
- **How does point-in-time recovery work?** Restore a base copy, then replay the change log up to the chosen time.
- **Why is a successful backup job not enough?** It does not show that the data can be restored or that it is the right data.
- **Why is replication not a backup?** It copies deletions and corruption as faithfully as good writes.
- **Order the four multi-region strategies by cost.** Backup and restore, pilot light, warm standby, active-active.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Autoscaling Policies, Oscillation And Capacity](01-autoscaling-policies-and-capacity.md) · [Backups, Disaster Recovery, Multi-Region And Chaos Testing](02-backups-recovery-and-chaos.md)
