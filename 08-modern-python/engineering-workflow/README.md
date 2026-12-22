# Engineering Workflow

Project layout, quality tools, CI, Docker and publishing a package: the routine that takes code from your laptop to other people's machines and keeps it working there.

## Detailed lessons

- [CI, Docker and publishing](01-ci-docker-pre-commit-and-publishing.md): one demo project with `src/` layout, ruff, mypy, pytest, pre-commit, GitHub Actions, a Dockerfile and a built package
- [Versions, dependencies and releases](02-versions-dependencies-and-releases.md): version ordering, specifiers, a small resolver, lock files, changelogs and deprecation

The rest of this page is the concept overview and quick reference.

## 1. The idea in one picture

Think of a kitchen that serves the public. The chef tastes while cooking, a second person checks the plate, and the food leaves in a sealed box with a label. Software does the same.

```text
edit -> save (editor shows errors) -> commit (pre-commit) -> push (CI) -> merge -> build -> publish or deploy
        seconds                       seconds               minutes               once
```

The rule behind every tool here: **catch each mistake at the earliest and cheapest step**. An unused import found by your editor costs seconds. The same mistake found in production costs a release.

A second rule: **automate what you would otherwise have to remember**. People forget steps on busy days; a script does not.

## 2. The layers of checking

| Layer | Question it answers | Tool | What it cannot see |
|-------|---------------------|------|--------------------|
| Format | Is the style consistent? | `ruff format` | whether the code is right |
| Lint | Is there a likely mistake? | `ruff check` | wrong logic |
| Types | Do the values fit together? | `mypy` | wrong values of the right type |
| Tests | Does it behave as intended? | `pytest` | cases nobody wrote |
| Review | Is this the right change? | a colleague | whatever they did not notice |

Each layer catches something the others miss, so they add up. For example, this code has valid style and valid types, yet it is wrong:

```python
def average(values: list[float]) -> float:
    return sum(values) / (len(values) + 1)

print(average([2.0, 4.0]))
# 2.0
```

Only a test that states the expected answer (`3.0`) finds it. See [testing in depth](../testing-in-depth/README.md) and [type hints](../typing-hints/README.md).

## 3. Project layout

```text
project/
  pyproject.toml      one file for metadata and tool settings
  README.md           how to install, run and test
  src/package/        the code that ships
  tests/              the code that does not ship
```

`pyproject.toml` is data, so programs can read it. That is how tools find their own settings:

```python
import tomllib

text = """
[project]
name = "demo"
dependencies = ["requests>=2.31,<3"]

[tool.ruff]
line-length = 100
"""
config = tomllib.loads(text)
print(config["project"]["dependencies"], config["tool"]["ruff"]["line-length"])
# ['requests>=2.31,<3'] 100
```

Virtual environments and module imports are covered in [packaging and tooling](../packaging-tooling/README.md).

## 4. Local hooks and continuous integration

A **pre-commit hook** runs on your machine when you commit. **Continuous integration** (CI) runs on a clean server when you push.

| | pre-commit | CI |
|--|-----------|----|
| Where | your machine | a fresh server |
| Can be skipped? | yes (`git commit --no-verify`) | not by the author, if the check is required |
| Best for | fast fixes: format, lint, secrets | full tests, several Python versions, builds |

A hook is a convenience; CI is the gate. Both should run the **same commands** as you do by hand, or you will chase failures that only one of them has.

A CI pipeline is a list of stages where a failure stops everything after it. That behaviour is simple enough to model:

```python
def run_pipeline(stages):
    for number, (name, passed) in enumerate(stages):
        print(name, "ok" if passed else "FAILED")
        if not passed:
            print("skipped:", [n for n, _ in stages[number + 1:]])
            return False
    return True

run_pipeline([("lint", True), ("types", True), ("test", False), ("build", True), ("publish", True)])
# lint ok
# types ok
# test FAILED
# skipped: ['build', 'publish']
```

Order the stages from fastest to slowest so that a bad change fails quickly. A **matrix** repeats one job for several settings, and the number of jobs multiplies:

```python
from itertools import product

jobs = list(product(["3.12", "3.13", "3.14"], ["linux", "windows"]))
print(len(jobs))
# 6
```

## 5. Artifacts: what you actually ship

| Artifact | Contains | Who uses it |
|----------|----------|-------------|
| **sdist** | source code | people or tools that build it themselves |
| **wheel** | ready-to-install package | `pip`, `uv` |
| **container image** | your app, Python, system libraries | servers ([containers](../../06-operating-systems/containers/README.md)) |

Two habits make releases trustworthy:

- **Build once, promote the same file.** Test the exact file you will deploy; rebuilding later may pick up different dependencies.
- **Never change a released version.** A fix gets a new number.

In a Dockerfile, each step is cached until its inputs change. So copy and install dependencies **before** copying source code. Use several stages to leave build tools behind, and run as a non-root user.

## 6. Versions and dependencies

| Thing | Purpose |
|-------|---------|
| `MAJOR.MINOR.PATCH` | tells users how risky an upgrade is |
| Specifier (`>=2,<3`) | says which versions you accept |
| Resolver | picks one version of each package satisfying all rules |
| Lock file | records that choice, with hashes, so installs repeat |

Libraries declare **ranges**; applications also commit a **lock file**. Versions are numbers, not text:

```python
def parts(version):
    return tuple(map(int, version.split(".")))

versions = ["1.9.0", "1.10.0", "1.2.0"]
print(sorted(versions))
# ['1.10.0', '1.2.0', '1.9.0']
print(sorted(versions, key=parts))
# ['1.2.0', '1.9.0', '1.10.0']
```

## 7. Secrets and least privilege

- Never commit a password or token. Read configuration from the environment.
- Give the CI token only the permissions the job needs.
- Prefer **trusted publishing** (short-lived credentials) to a stored API token.
- Treat every dependency and every third-party CI action as code you are running.

The details are in [secrets and supply chain](../../10-security/secrets-and-supply-chain/README.md).

## 8. Where this appears

| Setting | What the workflow looks like |
|---------|------------------------------|
| Open-source library | tests on several Python versions, publish on a tagged release |
| Web service | build one image, deploy it to staging, then the same image to production |
| Data pipeline | locked dependencies so that last month's result can be reproduced |
| Team monorepo | run only the checks for the parts that changed, plus a full run on a schedule |

## 9. Common mistakes

- CI that runs different commands from developers.
- Leaving the main branch red and getting used to it.
- Relying on hooks alone, which anyone can skip.
- Tests that pass only because they import the source folder, not the installed package.
- Dependencies that are never updated, or updated all at once after a year.
- Secrets in an image layer: deleting the file in a later step does not remove it from the earlier layer.
- A release process that lives in one person's head.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| Why use the `src/` layout? | So tests import the installed package rather than the working directory, catching packaging mistakes and testing what users receive. |
| What goes in `pyproject.toml`? | Project metadata (name, version, dependencies, entry points, Python requirement), the build backend and the settings for tools such as ruff, mypy and pytest. |
| What do ruff, mypy and pytest each check? | Ruff: style and likely bugs (and formatting); mypy: type consistency; pytest: behaviour. |
| What does pre-commit do, and how is it different from CI? | It runs checks locally at commit time so bad changes do not reach the repository (it can be skipped); CI runs on a clean server for every push and pull request, so it is the shared, authoritative gate. |
| What is a CI matrix? | A set of values (such as Python versions) for which the same job runs, usually in parallel. |
| Wheel versus sdist? | A wheel is pre-built and installs by unpacking; an sdist is source that must be built first. |
| Why a multi-stage Dockerfile and a non-root user? | Build tools stay out of the final image, and a compromised process has less power. |
| What does `MAJOR.MINOR.PATCH` mean? | Breaking change, compatible feature, compatible bug fix (no promises below 1.0). |
| Ranges or a lock file? | Libraries declare ranges; applications declare ranges and commit a lock file so installs repeat. |
| What is trusted publishing? | Publishing with short-lived credentials issued to a specific CI workflow, with no stored API token. |

Back to the [part overview](../README.md).
