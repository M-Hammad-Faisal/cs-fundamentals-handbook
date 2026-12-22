# CI/CD Pipelines: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is CI? | Frequent merging, with automatic checks on a clean machine |
| Delivery or deployment? | Delivery is ready to release; deployment releases automatically |
| Why is a pipeline a DAG? | Jobs depend on others, with no cycles, so independent ones run in parallel |
| What limits its speed? | The critical path |
| What goes in a cache key? | Everything that can change the output |
| Why promote an artefact? | Production gets exactly what was tested |
| Which tests run first? | Cheap ones that catch the most |
| How to handle secrets? | Least privilege, short-lived, none for untrusted code |
| What is GitOps? | Desired state in Git, reconciled by an agent |

## Pitfalls

- Running every job in one long chain when most could run in parallel.
- Cache keys that miss an input, or a cache that untrusted builds can write to.
- Rebuilding for production instead of promoting what was tested.
- Deploying by tag such as `latest`, so nobody knows what is running.
- Trusting log masking, or giving every job every secret.
- Pressing "re-run" until a flaky test passes.

## Self-check

- **What is the difference between continuous delivery and continuous deployment?** Delivery keeps each change releasable, with a person deciding when; deployment releases automatically.
- **What sets the shortest possible duration of a pipeline with unlimited machines?** The critical path, the most expensive chain of dependent jobs.
- **What should go into a cache key?** Everything that affects the output: command, tool versions, input contents, relevant environment and dependency results.
- **Why promote one artefact instead of rebuilding?** A rebuild may differ, and then production runs something that was never tested.
- **Which stage should run first, and why?** A cheap one that is likely to fail, so bad changes are rejected quickly.
- **Why is log masking not enough to protect a secret?** Encoded, split or transformed forms of the secret are not recognised.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [CI/CD Pipelines](01-build-a-toy-runner.md)
