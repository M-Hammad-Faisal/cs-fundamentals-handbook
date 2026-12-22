# Engineering Workflow: Exercises

These problems go with the [Engineering Workflow lesson](README.md). Try each one before opening its solution.

## Problems

1. Add a `--shout` flag to the CLI that upper-cases the greeting, with a test, and make sure `ruff check`, `mypy src` and `pytest` all pass.
2. Add a CI step that fails the build if test coverage is below 90 percent (`pytest --cov=greeter --cov-fail-under=90`).
3. Write a `.pre-commit-config.yaml` hook list that includes a check for private keys and large files.
4. In the Dockerfile, why are the `COPY pyproject.toml README.md ./` and `COPY src ./src` lines separate from the build command? Reorder them to improve layer caching if you also had a `requirements.lock` file.
5. List three differences between a wheel and an sdist.
6. Why is trusted publishing safer than a PyPI API token in a repository secret?

<details>
<summary>Solutions</summary>

1. ```python
   # in cli.py, after parser.add_argument("--excited", ...):
   #     parser.add_argument("--shout", action="store_true")
   # and replace the print with:
   #     message = greet(args.name, args.excited)
   #     print(message.upper() if args.shout else message)
   # test:
   #     def test_shout(capsys):
   #         assert main(["--name", "Bo", "--shout"]) == 0
   #         assert capsys.readouterr().out == "HELLO, BO.\n"
   ```
2. In the workflow, change the test step to `run: pytest -q --cov=greeter --cov-fail-under=90` and add `pytest-cov` to the `dev` extras.
3. ```yaml
   repos:
     - repo: https://github.com/pre-commit/pre-commit-hooks
       rev: v5.0.0
       hooks:
         - id: detect-private-key
         - id: check-added-large-files
           args: [--maxkb=500]
   ```
4. Docker caches each layer and reuses it until the input of that line changes. Copying the rarely changing files (`pyproject.toml`, a lock file) and installing dependencies **before** copying the frequently changing source means editing code does not re-run the dependency installation. With a lock file: `COPY requirements.lock ./`, `RUN pip install -r requirements.lock`, **then** `COPY src ./src`.
5. A wheel is a pre-built archive that installs by unpacking (no build step, can contain compiled code for one platform); an sdist contains the source and must be built on the user's machine (needs build tools); an sdist is platform-independent and is the fallback when no matching wheel exists.
6. There is no long-lived secret to leak or steal: PyPI issues access only to the specific workflow in the specific repository, for minutes, so a compromised secrets store or a malicious pull request cannot reuse it later.

</details>

### Versions, Dependencies and Releases

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import re
import hashlib
import sys, tempfile
from importlib import metadata
from pathlib import Path
import warnings

# False
# True

PATTERN = re.compile(r"(\d+(?:\.\d+)*)(?:(a|b|rc)(\d+))?(?:\.post(\d+))?(?:\.dev(\d+))?")
PRE_RANK = {"a": 0, "b": 1, "rc": 2}

def key(text):
    match = PATTERN.fullmatch(text)
    if match is None:
        raise ValueError(f"not a version this parser knows: {text}")
    release, pre, pre_n, post, dev = match.groups()
    numbers = [int(part) for part in release.split(".")]
    while len(numbers) > 1 and numbers[-1] == 0:
        numbers.pop()                                    # 2.0 and 2.0.0 are the same version
    if pre:
        stage = (PRE_RANK[pre], int(pre_n))
    elif dev is not None and post is None:
        stage = (-1, 0)                                  # a bare .dev comes before every alpha
    else:
        stage = (3, 0)                                   # a final release comes after every rc
    post_key = -1 if post is None else int(post)
    dev_key = float("inf") if dev is None else int(dev)
    return tuple(numbers), stage, post_key, dev_key

mixed = ["2.0.1", "2.0.0", "2.0.0rc1", "2.0.0.post1", "2.0.0a1", "2.0.0.dev1", "2.0.0b1", "1.10.0", "1.9.0"]
for version in sorted(mixed, key=key):
    print(version, end=" | ")
# 1.9.0 | 1.10.0 | 2.0.0.dev1 | 2.0.0a1 | 2.0.0b1 | 2.0.0rc1 | 2.0.0 | 2.0.0.post1 | 2.0.1 |
# True

def bump(version, level):
    major, minor, patch = (int(part) for part in version.split("."))
    if level == "major":
        return f"{major + 1}.0.0"
    if level == "minor":
        return f"{major}.{minor + 1}.0"
    if level == "patch":
        return f"{major}.{minor}.{patch + 1}"
    raise ValueError(level)

# 1.4.3 1.5.0 2.0.0

def release_parts(text):
    return [int(part) for part in re.match(r"\d+(?:\.\d+)*", text).group().split(".")]

def same_prefix(version, prefix):
    have = release_parts(version)
    have += [0] * (len(prefix) - len(have))
    return have[:len(prefix)] == prefix

def satisfies(version, spec):
    for clause in spec.split(","):
        op, wanted = re.fullmatch(r"\s*(==|!=|>=|<=|~=|>|<)\s*(\S+)\s*", clause).groups()
        if wanted.endswith(".*"):
            matched = same_prefix(version, release_parts(wanted[:-2]))
            ok = matched if op == "==" else not matched
        elif op == "~=":
            ok = key(version) >= key(wanted) and same_prefix(version, release_parts(wanted)[:-1])
        else:
            have, want = key(version), key(wanted)
            ok = {"==": have == want, "!=": have != want, ">=": have >= want,
                  "<=": have <= want, ">": have > want, "<": have < want}[op]
        if not ok:
            return False
    return True

published = ["2.3.9", "2.4.0", "2.4.1", "2.4.7", "2.5.0", "3.0.0"]
for spec in [">=2.4,<3", "~=2.4", "~=2.4.1", "==2.4.*", ">=2.4,!=2.4.1,<2.5"]:
    print(f"{spec:<20}", [v for v in published if satisfies(v, spec)])
# >=2.4,<3             ['2.4.0', '2.4.1', '2.4.7', '2.5.0']
# ~=2.4                ['2.4.0', '2.4.1', '2.4.7', '2.5.0']
# ~=2.4.1              ['2.4.1', '2.4.7']
# ==2.4.*              ['2.4.0', '2.4.1', '2.4.7']
# >=2.4,!=2.4.1,<2.5   ['2.4.0', '2.4.7']

INDEX = {
    "web":    {"1.0": {"json-kit": ">=1,<2"}, "2.0": {"json-kit": ">=2"}},
    "report": {"1.0": {"json-kit": "<2"}},
    "json-kit": {"1.4": {}, "1.9": {}, "2.1": {}},
}

def resolve(wanted, chosen=None, log=None):
    """wanted: list of (name, spec). Returns {name: version} or None."""
    chosen = dict(chosen or {})
    if not wanted:
        return chosen
    (name, spec), rest = wanted[0], wanted[1:]
    if name in chosen:                                   # already picked: it must satisfy this rule too
        return resolve(rest, chosen, log) if satisfies(chosen[name], spec) else None
    for version in sorted(INDEX[name], key=key, reverse=True):
        if spec and not satisfies(version, spec):
            continue
        if log is not None:
            log.append(f"try {name} {version}")
        needs = list(INDEX[name][version].items())
        result = resolve(rest + needs, {**chosen, name: version}, log)
        if result is not None:
            return result
    return None

steps = []
# {'web': '1.0', 'report': '1.0', 'json-kit': '1.9'}
for step in steps:
    print(step)
# try web 2.0
# try report 1.0
# try json-kit 2.1
# try web 1.0
# try report 1.0
# try json-kit 1.9

# None

def digest(data):
    return hashlib.sha256(data).hexdigest()

FILES = {("web", "1.0"): b"web code v1.0", ("report", "1.0"): b"report code v1.0",
         ("json-kit", "1.9"): b"json code v1.9"}

def make_lock(requirements):
    pins = resolve(requirements)
    return {
        "inputs": digest(repr(sorted(requirements)).encode()),
        "packages": {name: (version, digest(FILES[name, version])) for name, version in sorted(pins.items())},
    }

requirements = [("web", ""), ("report", "")]
lock = make_lock(requirements)
for name, (version, file_hash) in lock["packages"].items():
    print(f"{name}=={version}  sha256:{file_hash[:12]}...")
# json-kit==1.9  sha256:fb3ff03eb24d...
# report==1.0  sha256:e78ad95ef180...
# web==1.0  sha256:2050270ef4d2...

def is_stale(lock, requirements):
    return lock["inputs"] != digest(repr(sorted(requirements)).encode())

def verify(lock, name, data):
    return digest(data) == lock["packages"][name][1]

# False True
# True False

with tempfile.TemporaryDirectory() as folder:
    info = Path(folder) / "greeter_demo-1.5.0.dist-info"
    info.mkdir()
    (info / "METADATA").write_text("Metadata-Version: 2.1\nName: greeter-demo\nVersion: 1.5.0\n")
    sys.path.insert(0, folder)
    print(metadata.version("greeter-demo"))
    sys.path.remove(folder)
# 1.5.0

try:
    metadata.version("surely-not-installed-package")
except metadata.PackageNotFoundError:
    print("not installed")
# not installed

commits = [
    "fix: handle empty name",
    "feat: add --shout flag",
    "docs: explain installation",
    "fix: correct exit code",
]

def next_level(messages):
    if any(re.match(r"\w+(\(.+\))?!:", m) for m in messages):
        return "major"
    if any(m.startswith("feat") for m in messages):
        return "minor"
    return "patch"

def changelog(version, messages):
    lines = [f"## {version}"]
    for title, prefix in [("Added", "feat"), ("Fixed", "fix")]:
        items = [m.split(": ", 1)[1] for m in messages if m.startswith(prefix)]
        if items:
            lines.append(f"### {title}")
            lines += [f"- {item}" for item in items]
    return "\n".join(lines)

new_version = bump("1.4.2", next_level(commits))
# ## 1.5.0
# ### Added
# - add --shout flag
# ### Fixed
# - handle empty name
# - correct exit code
# major

def greet(name):
    return f"Hello, {name}."

@warnings.deprecated("say_hello() will be removed in 2.0; use greet()")
def say_hello(name):
    return greet(name)

with warnings.catch_warnings(record=True) as caught:
    warnings.simplefilter("always")
    print(say_hello("Ada"))
    print(caught[0].category.__name__, "-", caught[0].message)
# Hello, Ada.
# DeprecationWarning - say_hello() will be removed in 2.0; use greet()
```

</details>

1. Sort `["1.0.post1", "1.0", "1.0rc2", "1.0.1", "0.9"]` with `key`.
2. Which of `1.2.0`, `1.9.5`, `2.0.0` satisfy `~=1.2`? And `~=1.2.0`?
3. Add `"report": {"2.0": {"json-kit": ">=2"}}` as a second report release. What does resolving `web` and `report` return now?
4. Write `outdated(lock)` that returns the packages for which the index has a newer version than the locked one.
5. Extend `next_level` so that a message containing `BREAKING CHANGE` also counts as major.
6. A version is `0.3.1` and you remove a function. What do SemVer's rules require, and what would you do for your users?

<details>
<summary>Solutions</summary>

1. ```python
   print(sorted(["1.0.post1", "1.0", "1.0rc2", "1.0.1", "0.9"], key=key))
   # ['0.9', '1.0rc2', '1.0', '1.0.post1', '1.0.1']
   ```
2. ```python
   candidates = ["1.2.0", "1.9.5", "2.0.0"]
   print([v for v in candidates if satisfies(v, "~=1.2")])
   print([v for v in candidates if satisfies(v, "~=1.2.0")])
   # ['1.2.0', '1.9.5']
   # ['1.2.0']
   ```
3. ```python
   INDEX["report"]["2.0"] = {"json-kit": ">=2"}
   print(resolve([("web", ""), ("report", "")]))
   del INDEX["report"]["2.0"]                    # restore the index for the next solutions
   # {'web': '2.0', 'report': '2.0', 'json-kit': '2.1'}
   ```
   The newest of everything now agrees, so nothing needs to backtrack.
4. ```python
   def outdated(lock):
       return [name for name, (version, _) in sorted(lock["packages"].items())
               if key(max(INDEX[name], key=key)) > key(version)]

   print(outdated(lock))
   # ['json-kit', 'web']
   ```
5. ```python
   def next_level_2(messages):
       if any("BREAKING CHANGE" in m for m in messages):
           return "major"
       return next_level(messages)

   print(next_level_2(["fix: x\n\nBREAKING CHANGE: config format"]))
   # major
   ```
6. SemVer requires nothing for `0.x`: anything may change. In practice, bump the minor number (`0.4.0`), say so clearly in the changelog and, if people depend on the function, deprecate it for a release first.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Engineering Workflow](01-ci-docker-pre-commit-and-publishing.md) · [Versions, Dependencies and Releases](02-versions-dependencies-and-releases.md)
