# CI/CD Pipelines: Exercises

These problems go with the [CI/CD Pipelines lesson](README.md). Try each one before opening its solution.

## Problems

### CI/CD Pipelines

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
from graphlib import TopologicalSorter
import hashlib
import json
import base64
import hmac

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

def run(jobs, failing=()):
    status = {}
    for wave in waves(jobs):
        for name in wave:
            if any(status[need] != "ok" for need in jobs[name]):
                status[name] = "skipped"
            else:
                status[name] = "failed" if name in failing else "ok"
    return status

# {'lint': 'ok', 'unit': 'failed', 'build': 'skipped', 'docs': 'ok', 'integration': 'skipped', 'deploy': 'skipped'}

COST = {"lint": 1, "unit": 4, "build": 3, "integration": 8, "docs": 2, "deploy": 2}

def critical_path(jobs, cost):
    best = {}
    for wave in waves(jobs):
        for name in wave:
            before = max((best[n] for n in jobs[name]), default=(0, []))
            best[name] = (before[0] + cost[name], before[1] + [name])
    return max(best.values())

# 20
# (17, ['unit', 'build', 'integration', 'deploy'])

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
# ['docs', 'lint', 'unit', 'build']
# []
# ['docs']
# ['unit', 'build']

repo_b = repo | {"config.txt": "mode=fast"}
leaky = {"build": {"needs": [], "files": ["app.py"], "cmd": "build, also reads config.txt"}}
store = {}
# ['build']
# []

def build(source, registry_of_libraries):
    return f"{source} + lib {registry_of_libraries['lib']}"

libraries = {"lib": "1.0"}
tested = build("app@abc123", libraries)
libraries["lib"] = "1.1"                      # someone publishes a new version
rebuilt = build("app@abc123", libraries)
# False

STAGES = ["dev", "staging", "production"]

def promote(envs, artefact, to, passed):
    previous = STAGES[STAGES.index(to) - 1] if STAGES.index(to) else None
    if previous and (envs.get(previous) != artefact or (artefact, previous) not in passed):
        return f"refused: not verified in {previous}"
    envs[to] = artefact
    return f"{to} now runs {artefact}"

envs, passed = {}, set()
image = digest(tested)
# refused: not verified in staging
# dev now runs 5753e3e7340c
passed.add((image, "dev"))
# staging now runs 5753e3e7340c
passed.add((image, "staging"))
# production now runs 5753e3e7340c

CHECKS = {"e2e": (20, 0.10), "unit": (4, 0.20), "lint": (1, 0.15)}   # (cost, chance to fail)

def expected_cost(order_of_checks):
    total, reach = 0.0, 1.0
    for name in order_of_checks:
        cost, fail = CHECKS[name]
        total += reach * cost
        reach *= 1 - fail
    return round(total, 2)

smart = sorted(CHECKS, key=lambda n: CHECKS[n][1] / CHECKS[n][0], reverse=True)
# 24.32
# ['lint', 'unit', 'e2e'] 18.0

for tests in (1, 50, 500):
    print(tests, round(0.999 ** tests, 3))
# 1 0.999
# 50 0.951
# 500 0.606

def mask(line, secrets):
    for secret in secrets:
        line = line.replace(secret, "***")
    return line

token = "s3cr3t-demo-value"                          # a made-up value
# connecting with ***
encoded = base64.b64encode(token.encode()).decode()
# debug header czNjcjN0LWRlbW8tdmFsdWU=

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
# accepted
# expired
# not allowed to deploy
# bad signature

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
# ['set shop=v1']

history.append({"shop": "v2"})                  # deploy: a commit
# ['set shop=v2']

cluster["shop"] = "v2-hotfix-by-hand"           # drift
# ['set shop=v2']

history.append(dict(history[-2]))               # roll back: revert
# ['set shop=v1'] 3
```

</details>

1. Add a `scan` job that needs `build`, and make `deploy` need it too. Print the waves.
2. In `PIPELINE`, which jobs are skipped if `lint` fails?
3. `integration` is made cheaper, from 8 to 1. What is the new critical path?
4. In `JOBS`, predict what runs when only the command of `lint` changes, starting from a warm cache.
5. Write `rollback(log)` that returns the previous distinct version in a deployment log.
6. A job prints a secret one character per line. Does `mask` help? Show it.

<details>
<summary>Solutions</summary>

1. `scan` sits beside `integration`.

```python no-run
with_scan = PIPELINE | {"scan": ["build"], "deploy": ["integration", "scan"]}
print(waves(with_scan))
# [['lint', 'unit'], ['build', 'docs'], ['integration', 'scan'], ['deploy']]
```

2. `build` and `docs` directly, then `integration` and `deploy`.

```python no-run
print([n for n, s in run(PIPELINE, failing={"lint"}).items() if s == "skipped"])
# ['build', 'docs', 'integration', 'deploy']
```

3. The chain through `integration` is still the longest, but shorter.

```python no-run
print(critical_path(PIPELINE, COST | {"integration": 1}))
# (10, ['unit', 'build', 'integration', 'deploy'])
```

4. `lint`, then `build`, because the key of `build` includes the key of `lint`.

```python no-run
warm = {}
cached_run(JOBS, repo, warm)
changed = JOBS | {"lint": JOBS["lint"] | {"cmd": "lint v2"}}
print(cached_run(changed, repo, warm))
# ['lint', 'build']
```

5. Walk backwards until the version differs.

```python no-run
def rollback(log):
    return next((v for v in reversed(log) if v != log[-1]), None)

print(rollback(["v1", "v2", "v3", "v3"]))
# v2
```

6. No: the whole string never appears.

```python no-run
print([mask(c, [token]) for c in token[:4]])
# ['s', '3', 'c', 'r']
```

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [CI/CD Pipelines](01-build-a-toy-runner.md)
