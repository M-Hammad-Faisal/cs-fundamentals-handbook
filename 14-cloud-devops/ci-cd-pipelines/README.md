# CI/CD Pipelines

A CI/CD pipeline takes a change from a repository to running software: it checks, builds and releases it the same way every time. It is a graph of jobs with a gate at each step.

## Detailed lessons

- [Build a toy runner](01-build-a-toy-runner.md): job graph, critical path, caching, artefact promotion, test ordering, secrets and GitOps, all runnable

The rest of this page is the concept overview and quick reference.

## 1. The idea

Think of airport security before boarding. Every passenger passes the same checks in the same order, and failing one stops you there.

| Term | Meaning |
|------|---------|
| **Continuous integration** | merge small changes often; a clean machine builds and tests each one |
| **Continuous delivery** | every passing change is ready to release; a person decides when |
| **Continuous deployment** | every passing change is released automatically |

Small changes are the point: when something breaks, there is little to search through. Workflow files, pre-commit hooks and Docker builds are shown in [engineering workflow](../../08-modern-python/engineering-workflow/README.md); this page is about how the pipeline itself behaves.

## 2. A pipeline is a graph

Each job lists what it needs. Independent jobs run in parallel; a failure skips everything downstream.

```python
from graphlib import TopologicalSorter

needs = {"lint": [], "test": [], "build": ["lint", "test"], "deploy": ["build"]}
sorter = TopologicalSorter(needs)
sorter.prepare()
while sorter.is_active():
    ready = sorted(sorter.get_ready())
    print(ready)
    sorter.done(*ready)
# ['lint', 'test']
# ['build']
# ['deploy']
```

The longest dependent chain, the **critical path**, limits how fast the pipeline can be. Parallel jobs cost more machine time but less waiting.

### What one run looks like

| Step | What happens | If it fails |
|------|--------------|-------------|
| Trigger | a push, a pull request, a tag or a timer starts the run | nothing runs |
| Check out | a fresh machine fetches exactly one commit | the run stops |
| Verify | lint, types and tests | the change cannot merge |
| Package | one artefact is built and stored | nothing to release |
| Release | the artefact is deployed and smoke tested | roll back to the previous one |

A fresh machine matters: it proves the result does not depend on something left on a laptop or an earlier run.

## 3. Caching

A cache reuses a result when the **inputs** are the same. The key is a hash of everything that can change the output.

```python
import hashlib

def key(command, source):
    return hashlib.sha256(f"{command}\n{source}".encode()).hexdigest()

print(key("build", "x = 1") == key("build", "x = 1"))
# True
print(key("build", "x = 1") == key("build", "x = 2"))
# False
```

Miss an input and you get a stale result with a green tick. A cache is an optimisation: the pipeline must still be correct with an empty one.

## 4. Artefacts and promotion

| Practice | Why |
|----------|-----|
| Build once | every environment runs identical bytes |
| Name by digest | a digest cannot be moved; a tag can |
| Promote dev, staging, production | each step needs evidence from the one before |
| Configure from outside | the same artefact works everywhere |
| Keep old artefacts | rollback means redeploying, not rebuilding |

How traffic moves to a new version (rolling, blue-green, canary) is a deployment strategy, a separate topic in this part.

## 5. Test stages

Order gates so that cheap and informative ones come first: static checks, unit tests, integration tests, then end-to-end tests, followed by a smoke test after deployment. Many fast tests and few slow ones is the usual shape, often drawn as a **test pyramid**. A test that fails at random teaches people to ignore red, so treat flakiness as a bug. See [testing in depth](../../08-modern-python/testing-in-depth/README.md).

## 6. Secrets

A pipeline holds powerful credentials and runs code from many authors. Apply **least privilege**: each job gets only what it needs, for as long as it needs it. Prefer short-lived identity tokens to stored passwords, keep secrets away from untrusted pull requests, and do not rely on log masking. More in [secrets and supply chain](../../10-security/secrets-and-supply-chain/README.md).

```python
allowed = {"test": [], "publish": ["registry"], "deploy": ["cloud"]}

def secrets_for(job, from_fork):
    return [] if from_fork else allowed[job]

print(secrets_for("deploy", from_fork=False))
# ['cloud']
print(secrets_for("deploy", from_fork=True))
# []
```

## 7. Push and pull delivery

| | Push pipeline | GitOps (pull) |
|--|---------------|---------------|
| Who changes the environment | the CI job | an agent running inside it |
| Credentials live | in the CI system | in the environment |
| Manual edits | stay until the next deploy | detected, and reverted if configured |
| Rollback | run an earlier deploy | revert a commit |
| Costs | simple to start | another component to run and monitor |

## 8. Where this appears and common mistakes

GitHub Actions, GitLab CI and Jenkins are common pipeline runners; Argo CD and Flux are GitOps agents. Their features differ and change, so check their documentation.

- A pipeline so slow that people batch up changes.
- Rebuilding for each environment.
- A cache that hides a missing input.
- Every job receiving every secret.
- Re-running until green.
- No tested way to roll back.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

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

## Sources

- [Martin Fowler: Continuous Integration](https://martinfowler.com/articles/continuousIntegration.html): frequent merging
- [Martin Fowler: Continuous Delivery](https://martinfowler.com/bliki/ContinuousDelivery.html): delivery versus deployment
- [The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html): test pyramid
- [Martin Fowler: non-determinism in tests](https://martinfowler.com/articles/nonDeterminism.html): flaky tests
- [Bazel: remote caching](https://bazel.build/remote/caching): caching build outputs by hash
- [GitHub Actions: secure use](https://docs.github.com/en/actions/reference/security/secure-use): masking is not guaranteed, pinning to a commit SHA
- [GitHub Actions: events](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows): secrets and forked pull requests
- [GitHub Actions: OpenID Connect](https://docs.github.com/en/actions/concepts/security/openid-connect): short-lived tokens
- [GitHub Actions: workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax): concurrency and environments
- [OpenGitOps](https://opengitops.dev/): GitOps principles
- [Argo CD: automated sync](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/): optional self-healing
- [Flux: core concepts](https://fluxcd.io/flux/concepts/): reconciliation
- [Jenkins: Pipeline](https://www.jenkins.io/doc/book/pipeline/): Jenkins pipelines

Back to the [part overview](../README.md).
