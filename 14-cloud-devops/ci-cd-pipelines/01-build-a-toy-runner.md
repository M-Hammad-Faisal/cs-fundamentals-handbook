# CI/CD Pipelines: Build A Toy Runner

**Prerequisites:** [engineering workflow](../../08-modern-python/engineering-workflow/README.md), [topological sort](../../02-data-structures/graphs/02-graph-algorithms.md), [hash tables](../../02-data-structures/hash-tables/README.md). **You will learn:** how a pipeline runs as a graph of jobs, how caching decides what to skip, why one built artefact is promoted through environments, how to order test stages, how to treat secrets, and how GitOps deploys by reconciling with a repository, by building each idea in Python.

The workflow lesson linked above shows a real workflow file, a Dockerfile and publishing. This lesson looks inside the machine that runs such a file.

## 1. In plain words

**Continuous integration** (CI) checks every change on a clean machine. **Continuous delivery** keeps the result ready to release; **continuous deployment** releases it with no manual step. A **pipeline** is the list of jobs that does this.

Analogy: a restaurant kitchen. Vegetables can be chopped while the sauce simmers, but nothing is plated before both are done. A dish that fails the taste check never reaches the table.

## 2. A pipeline is a graph

Each job names the jobs it **needs**. That makes a directed acyclic graph (DAG). Jobs with no path between them may run at the same time.

```python
from graphlib import TopologicalSorter

PIPELINE = {
    "lint": [],
    "unit": [],
    "build": ["lint", "unit"],
    "integration": ["build"],
    "docs": ["lint"],
    "deploy": ["integration"],
}

def waves(jobs):
    sorter = TopologicalSorter(jobs)
    sorter.prepare()
    result = []
    while sorter.is_active():
        ready = sorted(sorter.get_ready())
        result.append(ready)
        sorter.done(*ready)
    return result

for wave in waves(PIPELINE):
    print(wave)
# ['lint', 'unit']
# ['build', 'docs']
# ['integration']
# ['deploy']
```

### Failure stops only what depends on it

When a job fails, everything downstream is skipped. Unrelated branches can still finish, which tells the author more in one run.

```python
def run(jobs, failing=()):
    status = {}
    for wave in waves(jobs):
        for name in wave:
            if any(status[need] != "ok" for need in jobs[name]):
                status[name] = "skipped"
            else:
                status[name] = "failed" if name in failing else "ok"
    return status

print(run(PIPELINE, failing={"unit"}))
# {'lint': 'ok', 'unit': 'failed', 'build': 'skipped', 'docs': 'ok', 'integration': 'skipped', 'deploy': 'skipped'}
```

### The critical path

With enough machines, the pipeline takes as long as its longest chain, the **critical path**, not the sum of all jobs. The numbers below are made-up cost units.

```python
COST = {"lint": 1, "unit": 4, "build": 3, "integration": 8, "docs": 2, "deploy": 2}

def critical_path(jobs, cost):
    best = {}
    for wave in waves(jobs):
        for name in wave:
            before = max((best[n] for n in jobs[name]), default=(0, []))
            best[name] = (before[0] + cost[name], before[1] + [name])
    return max(best.values())

print(sum(COST.values()))
# 20
print(critical_path(PIPELINE, COST))
# (17, ['unit', 'build', 'integration', 'deploy'])
```

Speeding up `docs` changes nothing. Only work on the critical path, or removing an edge from it, shortens the pipeline.

## 3. Caching: skip work whose inputs did not change

A job is worth skipping if it would produce the same result. So compute a **cache key** from everything the result depends on: the command, the contents of its input files, and the keys of the jobs it needs. Same key, reuse the result.

```python
import hashlib
import json

def digest(*parts):
    return hashlib.sha256(json.dumps(parts, sort_keys=True).encode()).hexdigest()[:12]

JOBS = {
    "lint": {"needs": [], "files": ["app.py"], "cmd": "lint v1"},
    "unit": {"needs": [], "files": ["app.py", "test_app.py"], "cmd": "test v1"},
    "build": {"needs": ["lint", "unit"], "files": ["app.py"], "cmd": "build v1"},
    "docs": {"needs": [], "files": ["guide.md"], "cmd": "docs v1"},
}

def cached_run(jobs, repo, cache):
    keys, ran = {}, []
    for wave in waves({n: j["needs"] for n, j in jobs.items()}):
        for name in wave:
            job = jobs[name]
            keys[name] = digest(job["cmd"], {f: repo[f] for f in job["files"]},
                                [keys[n] for n in job["needs"]])
            if keys[name] not in cache:
                ran.append(name)
                cache[keys[name]] = f"output of {name}"
    return ran

repo = {"app.py": "print(1)", "test_app.py": "assert True", "guide.md": "Hello"}
cache = {}
print(cached_run(JOBS, repo, cache))
# ['docs', 'lint', 'unit', 'build']
print(cached_run(JOBS, repo, cache))
# []
print(cached_run(JOBS, repo | {"guide.md": "Hello, world"}, cache))
# ['docs']
print(cached_run(JOBS, repo | {"test_app.py": "assert 1"}, cache))
# ['unit', 'build']
```

The last line shows the chain: only a test file changed, yet `build` ran again, because it includes the key of `unit`. That is safe but cautious. A build tool may instead key on the **output** of the dependency, so that an unchanged output stops the chain.

### The dangerous mistake: a missing input

If a job reads a file that is not in its key, the cache returns an old result and the pipeline stays green.

```python
repo_b = repo | {"config.txt": "mode=fast"}
leaky = {"build": {"needs": [], "files": ["app.py"], "cmd": "build, also reads config.txt"}}
store = {}
print(cached_run(leaky, repo_b, store))
# ['build']
print(cached_run(leaky, repo_b | {"config.txt": "mode=safe"}, store))
# []
```

The second run did nothing, although the true input changed. Declare every input, including tool versions and environment variables that affect the output. Also restrict **who can write** to a shared cache: whoever can write an entry can decide what later builds contain.

## 4. Artefacts: build once, promote the same thing

An **artefact** is the thing you ship: a package, a binary, a container image. Name it by the hash of its bytes, a **digest**. Then the same name always means the same content.

Why not rebuild for each environment? Because a build may not give the same bytes twice. Here a dependency was released between two builds of identical source:

```python
def build(source, registry_of_libraries):
    return f"{source} + lib {registry_of_libraries['lib']}"

libraries = {"lib": "1.0"}
tested = build("app@abc123", libraries)
libraries["lib"] = "1.1"                      # someone publishes a new version
rebuilt = build("app@abc123", libraries)
print(digest(tested) == digest(rebuilt))
# False
```

So build once, store the artefact, and **promote** that digest from one environment to the next. Configuration (addresses, feature switches) is supplied by the environment, not baked in.

```python
STAGES = ["dev", "staging", "production"]

def promote(envs, artefact, to, passed):
    previous = STAGES[STAGES.index(to) - 1] if STAGES.index(to) else None
    if previous and (envs.get(previous) != artefact or (artefact, previous) not in passed):
        return f"refused: not verified in {previous}"
    envs[to] = artefact
    return f"{to} now runs {artefact}"

envs, passed = {}, set()
image = digest(tested)
print(promote(envs, image, "production", passed))
# refused: not verified in staging
print(promote(envs, image, "dev", passed))
# dev now runs 5753e3e7340c
passed.add((image, "dev"))
print(promote(envs, image, "staging", passed))
# staging now runs 5753e3e7340c
passed.add((image, "staging"))
print(promote(envs, image, "production", passed))
# production now runs 5753e3e7340c
```

## 5. Test stages: fail early and cheaply

| Stage | Checks | Cost | Typical trigger |
|-------|--------|------|-----------------|
| Static | format, lint, types | very low | every push |
| Unit | one function or class | low | every push |
| Integration | code with a database or queue | medium | every pull request |
| End to end | the whole system as a user | high, and flakier | before release |
| Smoke | "is it alive?" after deploy | low | after each deployment |

If stages run one after another and stop at the first failure, order matters. Put first the stage that is cheap and likely to fail. Sorting by *chance of failing per unit of cost* minimises the expected cost when failures are independent.

```python
CHECKS = {"e2e": (20, 0.10), "unit": (4, 0.20), "lint": (1, 0.15)}   # (cost, chance to fail)

def expected_cost(order_of_checks):
    total, reach = 0.0, 1.0
    for name in order_of_checks:
        cost, fail = CHECKS[name]
        total += reach * cost
        reach *= 1 - fail
    return round(total, 2)

smart = sorted(CHECKS, key=lambda n: CHECKS[n][1] / CHECKS[n][0], reverse=True)
print(expected_cost(["e2e", "unit", "lint"]))
# 24.32
print(smart, expected_cost(smart))
# ['lint', 'unit', 'e2e'] 18.0
```

### Flaky tests

A **flaky** test fails sometimes with no change in the code. Retrying hides it, and also hides real intermittent bugs. The arithmetic shows why a suite suffers even when each test is mostly reliable:

```python
for tests in (1, 50, 500):
    print(tests, round(0.999 ** tests, 3))
# 1 0.999
# 50 0.951
# 500 0.606
```

With 500 tests that each pass 99.9% of the time, only about six runs in ten are green. Track flaky tests, quarantine them with an owner and a deadline, and fix the cause: shared state, real time, network, ordering.

## 6. Secrets in CI

A pipeline needs passwords and tokens, and it runs code that arrives in pull requests. That is a risky mix.

- Give a secret only to the job that needs it, not to the whole pipeline.
- Do not give secrets to builds of code from untrusted forks.
- Never put a secret in the repository, the artefact or a command line that gets logged.

Runners often **mask** known secrets in logs. Masking is a safety net with holes:

```python
import base64

def mask(line, secrets):
    for secret in secrets:
        line = line.replace(secret, "***")
    return line

token = "s3cr3t-demo-value"                          # a made-up value
print(mask(f"connecting with {token}", [token]))
# connecting with ***
encoded = base64.b64encode(token.encode()).decode()
print(mask(f"debug header {encoded}", [token]))
# debug header czNjcjN0LWRlbW8tdmFsdWU=
```

The encoded form slips through, and anyone can decode it.

Better than a stored long-lived password is a **short-lived token** issued to one job: the CI system signs a statement of who is asking, and the cloud checks the signature, the scope and the expiry. Real systems usually do this with OpenID Connect (OIDC) and public-key signatures. The toy below uses a shared key (HMAC) to stay short.

```python
import hmac

KEY = b"demo-signing-key"                            # a made-up value

def issue(job, branch, now, lifetime=300):
    claim = f"{job}|{branch}|{now + lifetime}"
    return claim + "|" + hmac.new(KEY, claim.encode(), "sha256").hexdigest()

def cloud_accepts(token, now):
    claim, _, signature = token.rpartition("|")
    if not hmac.compare_digest(signature, hmac.new(KEY, claim.encode(), "sha256").hexdigest()):
        return "bad signature"
    job, branch, expires = claim.split("|")
    if now >= int(expires):
        return "expired"
    if (job, branch) != ("deploy", "main"):
        return "not allowed to deploy"
    return "accepted"

good = issue("deploy", "main", now=1000)
print(cloud_accepts(good, now=1100))
# accepted
print(cloud_accepts(good, now=2000))
# expired
print(cloud_accepts(issue("deploy", "my-experiment", now=1000), now=1100))
# not allowed to deploy
print(cloud_accepts(good.replace("main", "evil"), now=1100))
# bad signature
```

## 7. GitOps: deploy by reconciling

In a **push** pipeline the CI job holds credentials and runs the deploy. In **GitOps** the desired state of each environment is kept in a Git repository, and an agent inside the environment **pulls** it and keeps making reality match. Deploying is a commit; rolling back is a revert. It is the same reconcile idea as [infrastructure as code](../infrastructure-as-code/README.md), run continuously.

```python
def reconcile(desired, cluster):
    changes = []
    for app in sorted(desired.keys() | cluster.keys()):
        if app not in desired:
            del cluster[app]
            changes.append(f"remove {app}")
        elif cluster.get(app) != desired[app]:
            cluster[app] = desired[app]
            changes.append(f"set {app}={desired[app]}")
    return changes

history = [{"shop": "v1"}]
cluster = {}
print(reconcile(history[-1], cluster))
# ['set shop=v1']

history.append({"shop": "v2"})                  # deploy: a commit
print(reconcile(history[-1], cluster))
# ['set shop=v2']

cluster["shop"] = "v2-hotfix-by-hand"           # drift
print(reconcile(history[-1], cluster))
# ['set shop=v2']

history.append(dict(history[-2]))               # roll back: revert
print(reconcile(history[-1], cluster), len(history))
# ['set shop=v1'] 3
```

The history of the repository is now the record of what was deployed, and when. A revert restores the *declared* versions; it does not undo a database migration or data already written.

## 8. What changes in real systems

Real runners (GitHub Actions, GitLab CI, Jenkins and others) add isolated virtual machines or containers for each job, artefact storage, manual approvals, limits on concurrent deployments, and logs. Argo CD and Flux are two well-known GitOps agents for Kubernetes. This fragment is illustrative and was not run:

```yaml
deploy:
  needs: [integration]
  environment: production      # can require an approval
  concurrency: production      # one deployment at a time
```

Also pin third-party actions and images to an exact version or digest, because a moving tag lets someone else change what your pipeline runs. See [the software supply chain](../../10-security/secrets-and-supply-chain/02-software-supply-chain-in-depth.md).

## 9. Common mistakes

- Running every job in one long chain when most could run in parallel.
- Cache keys that miss an input, or a cache that untrusted builds can write to.
- Rebuilding for production instead of promoting what was tested.
- Deploying by tag such as `latest`, so nobody knows what is running.
- Trusting log masking, or giving every job every secret.
- Pressing "re-run" until a flaky test passes.
- Letting two deployments to one environment run at once.

## 10. Two real-world examples

**Example 1: the slow pipeline.** A team splits its test suite into several parallel jobs and adds a dependency cache. They then find that one end-to-end job alone sets the critical path, so further splitting of unit tests would not help.

**Example 2: a clean rollback.** A release misbehaves. Because production runs a digest recorded in Git, the team reverts one commit and the agent restores the previous digest. Nothing needs rebuilding under pressure.

## 11. Practice

1. Add a `scan` job that needs `build`, and make `deploy` need it too. Print the waves.
2. In `PIPELINE`, which jobs are skipped if `lint` fails?
3. `integration` is made cheaper, from 8 to 1. What is the new critical path?
4. In `JOBS`, predict what runs when only the command of `lint` changes, starting from a warm cache.
5. Write `rollback(log)` that returns the previous distinct version in a deployment log.
6. A job prints a secret one character per line. Does `mask` help? Show it.

<details>
<summary>Solutions</summary>

1. `scan` sits beside `integration`.

```python
with_scan = PIPELINE | {"scan": ["build"], "deploy": ["integration", "scan"]}
print(waves(with_scan))
# [['lint', 'unit'], ['build', 'docs'], ['integration', 'scan'], ['deploy']]
```

2. `build` and `docs` directly, then `integration` and `deploy`.

```python
print([n for n, s in run(PIPELINE, failing={"lint"}).items() if s == "skipped"])
# ['build', 'docs', 'integration', 'deploy']
```

3. The chain through `integration` is still the longest, but shorter.

```python
print(critical_path(PIPELINE, COST | {"integration": 1}))
# (10, ['unit', 'build', 'integration', 'deploy'])
```

4. `lint`, then `build`, because the key of `build` includes the key of `lint`.

```python
warm = {}
cached_run(JOBS, repo, warm)
changed = JOBS | {"lint": JOBS["lint"] | {"cmd": "lint v2"}}
print(cached_run(changed, repo, warm))
# ['lint', 'build']
```

5. Walk backwards until the version differs.

```python
def rollback(log):
    return next((v for v in reversed(log) if v != log[-1]), None)

print(rollback(["v1", "v2", "v3", "v3"]))
# v2
```

6. No: the whole string never appears.

```python
print([mask(c, [token]) for c in token[:4]])
# ['s', '3', 'c', 'r']
```

</details>

## 12. Check yourself

1. What is the difference between continuous delivery and continuous deployment?
2. What sets the shortest possible duration of a pipeline with unlimited machines?
3. What should go into a cache key?
4. Why promote one artefact instead of rebuilding?
5. Which stage should run first, and why?
6. Why is log masking not enough to protect a secret?
7. In GitOps, who applies the change and how do you roll back?
8. Why are short-lived tokens safer than stored passwords?

<details>
<summary>Answers</summary>

1. Delivery keeps each change releasable, with a person deciding when; deployment releases automatically.
2. The critical path, the most expensive chain of dependent jobs.
3. Everything that affects the output: command, tool versions, input contents, relevant environment and dependency results.
4. A rebuild may differ, and then production runs something that was never tested.
5. A cheap one that is likely to fail, so bad changes are rejected quickly.
6. Encoded, split or transformed forms of the secret are not recognised.
7. An agent in the environment pulls the repository and reconciles; reverting the commit rolls back the declared state.
8. They expire soon and are limited to one job and purpose, so a leak is worth much less.

</details>

[Back to Cloud And DevOps](../README.md)
