# Part 14: Cloud And DevOps

How software gets from a repository to running on rented machines, and stays running: cloud building blocks, infrastructure as code, delivery pipelines, deployment, orchestration, monitoring, scaling, recovery and cost. The ideas are simulated in small Python programs, so no cloud account or bill is needed, and they apply to any provider.

**Prerequisites:** [command line and Git](../00-foundations/command-line-and-git/README.md), [operating systems: containers](../06-operating-systems/containers/README.md) and [networking](../07-networking/README.md). A second-year student can follow the part in order; an engineer revising can go to the summaries.

## Topics in this part

Read the topics in this order. Each has an overview, detailed lessons, exercises with solutions and a one-page summary (the full map is in the [index](../INDEX.md)).

<!-- topics:start -->
| Topic | Lessons | Exercises | Summary |
|-------|---------|-----------|---------|
| Cloud Fundamentals | [overview](cloud-fundamentals/README.md)<br>[Cloud Building Blocks](cloud-fundamentals/01-cloud-building-blocks.md)<br>[Identity And Access](cloud-fundamentals/02-identity-and-access-policies.md) | [ex](cloud-fundamentals/exercises.md) | [sum](cloud-fundamentals/summary.md) |
| Cloud Networking | [overview](cloud-networking/README.md)<br>[Virtual Networks](cloud-networking/01-virtual-networks-subnets-and-routing.md)<br>[Traffic Control](cloud-networking/02-filtering-load-balancers-private-endpoints-and-mesh.md) | [ex](cloud-networking/exercises.md) | [sum](cloud-networking/summary.md) |
| Infrastructure As Code | [overview](infrastructure-as-code/README.md)<br>[Infrastructure As Code](infrastructure-as-code/01-build-a-toy-planner.md) | [ex](infrastructure-as-code/exercises.md) | [sum](infrastructure-as-code/summary.md) |
| CI/CD Pipelines | [overview](ci-cd-pipelines/README.md)<br>[CI/CD Pipelines](ci-cd-pipelines/01-build-a-toy-runner.md) | [ex](ci-cd-pipelines/exercises.md) | [sum](ci-cd-pipelines/summary.md) |
| Deployment Strategies | [overview](deployment-strategies/README.md)<br>[Rollout Strategies and Canary Analysis](deployment-strategies/01-rollout-strategies-and-canary-analysis.md)<br>[Feature Flags, Safe Database Changes and Rollback](deployment-strategies/02-feature-flags-database-changes-and-rollback.md) | [ex](deployment-strategies/exercises.md) | [sum](deployment-strategies/summary.md) |
| Container Orchestration | [overview](container-orchestration/README.md)<br>[Objects, Control Loops and Scheduling](container-orchestration/01-objects-control-loops-and-scheduling.md)<br>[Services, Probes, Rollouts and Configuration](container-orchestration/02-services-probes-rollouts-and-configuration.md) | [ex](container-orchestration/exercises.md) | [sum](container-orchestration/summary.md) |
| Serverless | [overview](serverless/README.md)<br>[Functions, Events, Cold Starts And Concurrency](serverless/01-functions-events-and-cold-starts.md)<br>[Queues, Retries And Idempotent Handlers](serverless/02-queues-and-idempotent-handlers.md) | [ex](serverless/exercises.md) | [sum](serverless/summary.md) |
| Monitoring And Alerting | [overview](monitoring-and-alerting/README.md)<br>[Metrics, Time Series And A Tiny Time-Series Database](monitoring-and-alerting/01-metrics-time-series-and-a-tiny-tsdb.md)<br>[Recording Rules, Alert Rules And Alert Routing](monitoring-and-alerting/02-rules-and-alert-routing.md) | [ex](monitoring-and-alerting/exercises.md) | [sum](monitoring-and-alerting/summary.md) |
| Autoscaling And Disaster Recovery | [overview](autoscaling-and-disaster-recovery/README.md)<br>[Autoscaling Policies, Oscillation And Capacity](autoscaling-and-disaster-recovery/01-autoscaling-policies-and-capacity.md)<br>[Backups, Disaster Recovery, Multi-Region And Chaos Testing](autoscaling-and-disaster-recovery/02-backups-recovery-and-chaos.md) | [ex](autoscaling-and-disaster-recovery/exercises.md) | [sum](autoscaling-and-disaster-recovery/summary.md) |
| Cloud Cost Management | [overview](cloud-cost-management/README.md)<br>[Bills, Tags And Unit Economics](cloud-cost-management/01-bills-tags-and-unit-economics.md)<br>[Rightsizing, Purchase Options And Storage Lifecycle](cloud-cost-management/02-rightsizing-commitments-and-storage-lifecycle.md) | [ex](cloud-cost-management/exercises.md) | [sum](cloud-cost-management/summary.md) |
<!-- topics:end -->

## How the lessons connect

Cloud fundamentals and cloud networking describe what you rent and how it is wired together. Infrastructure as code describes it in files, and CI/CD pipelines and deployment strategies move new versions onto it safely. Container orchestration and serverless are two ways of running the code. Monitoring, autoscaling and disaster recovery keep it healthy, and cost management keeps it affordable.

## Related lessons

- [Observability](../11-distributed-systems/observability/README.md): logs, metrics, traces and SLOs
- [Zero trust](../10-security/zero-trust/README.md): securing what you deploy
- [Engineering workflow](../08-modern-python/engineering-workflow/README.md): CI, Docker and releases for a Python project
- [System design basics](../09-interview-playbook/system-design-basics/README.md)

Back to the [handbook home](../README.md) · [index](../INDEX.md).
