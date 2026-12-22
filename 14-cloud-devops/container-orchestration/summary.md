# Container Orchestration: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is declarative configuration? | you state the result you want, not the steps |
| What is a control loop? | compare desired with actual, act on the difference, repeat |
| What is a pod? | containers placed together with one network address |
| What does the scheduler use? | requests, filters and scores |
| What does a Service do? | a stable name for the ready pods matching its labels |
| Liveness or readiness? | restart, versus withhold traffic |
| What protects a rolling update? | readiness checks and the surge and unavailability limits |
| How is the pod count autoscaled? | ceil(current x measured / target), within bounds |
| Is a Secret encrypted? | not merely by being base64; add access control and encryption |

## Pitfalls

- Creating bare pods in production: nothing replaces them.
- Editing a pod by hand and expecting the change to survive.
- Setting no requests, so the scheduler thinks every node has room.
- A liveness probe that depends on a database or another service.
- No readiness probe, so traffic reaches a program that is still loading.
- A Service selector that does not match the pod labels.

## Self-check

- **What is the difference between spec and status?** Spec is what you want; status is what is observed.
- **What is a pod?** One or more containers placed together that share a network address.
- **What three things does a control loop do?** Read desired state, read actual state, act on the difference.
- **Why is level-triggered logic robust?** It looks at current state, so lost or duplicated messages do not matter.
- **What are the two phases of scheduling?** Filtering nodes that can take the pod, then scoring them.
- **Does the scheduler look at requests or at current use?** Requests.
- **What does a Service give you?** A stable name and address in front of the ready pods that match a selector.
- **What happens when readiness fails? When liveness fails?** Readiness: removed from endpoints. Liveness: restarted.
- **What is a startup probe for?** To allow a slow start without loosening the liveness probe.
- **Why can a bad version stall a rollout without an outage?** New pods never become ready, so old ones are not removed beyond the limit.
- **What is the autoscaler's basic formula?** Current replicas times measured divided by target, rounded up, within the bounds.
- **Why is there a tolerance and a stabilisation window?** To stop constant small changes and flapping.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Objects, Control Loops and Scheduling](01-objects-control-loops-and-scheduling.md) · [Services, Probes, Rollouts and Configuration](02-services-probes-rollouts-and-configuration.md)
