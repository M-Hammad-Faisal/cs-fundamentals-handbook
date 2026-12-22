# Versions, Dependencies and Releases

**Prerequisites:** [CI, Docker and publishing](01-ci-docker-pre-commit-and-publishing.md), [packaging, environments and tooling](../packaging-tooling/README.md), [secrets and supply chain](../../10-security/secrets-and-supply-chain/01-secrets-dependencies-and-hardening.md). **You will learn:** how version numbers are ordered, what **specifiers** such as `>=2,<3` and `~=2.4` accept, how an installer **resolves** a set of requirements (you will write a small one), what a **lock file** protects, and how to cut a **release** and retire old features without surprising users.

## 1. In plain words

A version number is a **label on a box**. A requirement is a **shopping rule**: "any box labelled 2.something, but not older than 2.4". The installer is the shopper who must satisfy every rule at once, including the rules written inside the boxes it picks up. A lock file is the **receipt**: exactly which boxes came home, so next week you can buy the same ones.

| Word | Meaning |
|------|---------|
| **Release** | One published, numbered snapshot of a package. It should never change afterwards |
| **Specifier** | A rule on version numbers, such as `>=1.2` |
| **Resolver** | The part of an installer that chooses one version per package satisfying all rules |
| **Lock file** | The resolver's answer, written down and committed |
| **Deprecation** | "This still works, but it will be removed; here is the replacement" |

## 2. Version numbers are not strings

Comparing versions as text goes wrong as soon as a part reaches two digits, because text is compared character by character.

```python
print("1.10.0" > "1.9.0")
# False
print((1, 10, 0) > (1, 9, 0))
# True
```

Python packages follow a standard called **PEP 440**. The common forms, oldest first:

| Version | Kind |
|---------|------|
| `2.0.0.dev1` | development snapshot |
| `2.0.0a1` | alpha |
| `2.0.0b1` | beta |
| `2.0.0rc1` | release candidate |
| `2.0.0` | final release |
| `2.0.0.post1` | post-release (for example a packaging fix) |
| `2.0.1` | next patch |

The function below turns a version into a tuple that sorts correctly. It handles the forms in the table only. Real code should use the `packaging` library (`packaging.version.Version`), which handles the whole standard.

```python
import re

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
print()
# 1.9.0 | 1.10.0 | 2.0.0.dev1 | 2.0.0a1 | 2.0.0b1 | 2.0.0rc1 | 2.0.0 | 2.0.0.post1 | 2.0.1 |
print(key("2.0") == key("2.0.0"))
# True
```

## 3. Semantic versioning: a promise about change

**Semantic versioning** (SemVer) gives the three numbers a meaning: `MAJOR.MINOR.PATCH`.

| You changed | Bump | Example from `1.4.2` | Should users worry? |
|-------------|------|----------------------|---------------------|
| Fixed a bug, same interface | PATCH | `1.4.3` | No |
| Added a feature, old code still works | MINOR | `1.5.0` | Rarely |
| Removed or changed something users rely on | MAJOR | `2.0.0` | Yes, read the changelog |

```python
def bump(version, level):
    major, minor, patch = (int(part) for part in version.split("."))
    if level == "major":
        return f"{major + 1}.0.0"
    if level == "minor":
        return f"{major}.{minor + 1}.0"
    if level == "patch":
        return f"{major}.{minor}.{patch + 1}"
    raise ValueError(level)

print(bump("1.4.2", "patch"), bump("1.4.2", "minor"), bump("1.4.2", "major"))
# 1.4.3 1.5.0 2.0.0
```

Two honest limits. First, under SemVer a `0.x` version makes **no stability promise**: anything may change. Second, the promise is made by humans, so a "patch" release can still break you (someone relied on the bug). That is why tests and lock files matter even when everyone follows the rules. Some projects use **calendar versioning** instead (`2026.3`), which says when a release happened and nothing about compatibility.

## 4. Specifiers: the rules you write

| Specifier | Accepts | Typical use |
|-----------|---------|-------------|
| `==2.4.1` | that version only | applications, lock files |
| `!=2.4.1` | anything but it | skip a known broken release |
| `>=2.4` | 2.4 and newer | "I need a feature added in 2.4" |
| `<3` | anything before 3 | guard against a breaking major |
| `==2.4.*` | every 2.4.x | stay on one minor series |
| `~=2.4` | `>=2.4` and `==2.*` | compatible release |
| `~=2.4.1` | `>=2.4.1` and `==2.4.*` | compatible patch releases |

Commas mean **and**. The `~=` operator means "at least this, but keep every part except the last the same". The matcher below reuses `key`; it is a teaching subset and ignores the special rules for pre-releases and post-releases.

```python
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
```

Real installers also **leave out pre-releases** unless you ask for one, or unless nothing else satisfies the rule.

## 5. Resolution: satisfying everyone at once

Your project lists **direct** dependencies. Each of those lists its own, and so on: the **transitive** dependencies. A Python environment holds **one version of each package**, so all the rules on a package must be satisfied by a single choice.

A small invented index: package, then version, then what that version requires.

```python
INDEX = {
    "web":    {"1.0": {"json-kit": ">=1,<2"}, "2.0": {"json-kit": ">=2"}},
    "report": {"1.0": {"json-kit": "<2"}},
    "json-kit": {"1.4": {}, "1.9": {}, "2.1": {}},
}
```

The resolver tries the newest version first. If a later rule cannot be met, it **backtracks**: it undoes the last choice and tries an older one.

```python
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
print(resolve([("web", ""), ("report", "")], log=steps))
# {'web': '1.0', 'report': '1.0', 'json-kit': '1.9'}
for step in steps:
    print(step)
# try web 2.0
# try report 1.0
# try json-kit 2.1
# try web 1.0
# try report 1.0
# try json-kit 1.9
```

Read the log: `web 2.0` needs `json-kit>=2`, `report` needs `json-kit<2`, so no single `json-kit` works and the resolver falls back to `web 1.0`. You asked for "web" and silently got the **old** one. A lower bound (`web>=2`) turns that surprise into a clear failure:

```python
print(resolve([("web", ">=2"), ("report", "")]))
# None
```

This is the **diamond conflict**. Fixes, in order of preference: upgrade the package that holds the tight upper bound, relax the bound if it was only caution, or replace one of the two libraries. It is also why a **library** should not add upper bounds without a reason: its bound constrains every project that uses it.

Real resolvers do the same search with much better bookkeeping: they learn from each conflict so that they do not try the same dead end twice.

## 6. Lock files and hashes

The same `pyproject.toml` can resolve to different versions next month, because new releases appear. A **lock file** freezes the answer. Adding a **hash** of each downloaded file means a file with the same version but different bytes is rejected.

```python
import hashlib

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
```

Two checks keep a lock honest: is it **stale** (the requirements changed since it was made), and does each downloaded file **match**?

```python
def is_stale(lock, requirements):
    return lock["inputs"] != digest(repr(sorted(requirements)).encode())

def verify(lock, name, data):
    return digest(data) == lock["packages"][name][1]

print(is_stale(lock, requirements), is_stale(lock, requirements + [("json-kit", "<2")]))
# False True
print(verify(lock, "web", b"web code v1.0"), verify(lock, "web", b"web code v1.0 plus a surprise"))
# True False
```

| | Library | Application |
|--|---------|-------------|
| `pyproject.toml` | loose ranges | ranges |
| Lock file | useful for its own CI, never imposed on users | committed, used for every deploy |
| Updating | test against oldest and newest allowed | scheduled, reviewed pull requests |

A hash proves the bytes did not change. It does not prove they were safe to begin with: see [the software supply chain](../../10-security/secrets-and-supply-chain/02-software-supply-chain-in-depth.md).

## 7. One source of truth for the version

If the version is typed in two places, one of them will be wrong. Put it in `pyproject.toml` and let the code **ask the installed metadata**. The example fakes an installed package in a temporary folder so that you can run it anywhere.

```python
import sys, tempfile
from importlib import metadata
from pathlib import Path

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
```

Another common choice is to derive the version from the **git tag** at build time, with a plugin such as `setuptools-scm`.

## 8. Cutting a release

If commit messages follow a convention (here **Conventional Commits**: `fix:`, `feat:`, and `!` for a breaking change), a script can choose the next number and draft the changelog.

```python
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
print(changelog(new_version, commits))
# ## 1.5.0
# ### Added
# - add --shout flag
# ### Fixed
# - handle empty name
# - correct exit code
print(next_level(commits + ["feat!: remove the --loud flag"]))
# major
```

The release steps, in order:

1. Make sure CI is green on the commit you will release.
2. Update the version and the changelog in one pull request.
3. Tag the merged commit (`git tag v1.5.0`) and push the tag.
4. Let CI build **once** from the tag and publish that file ([publishing](01-ci-docker-pre-commit-and-publishing.md)).
5. If it is broken, release `1.5.1`. Do not replace `1.5.0`; on PyPI you can **yank** a release, which tells installers to avoid it unless it is pinned exactly.

## 9. Retiring a feature

Removing something is a two-step change: first **warn** (in a minor release), later **remove** (in a major one). Since Python 3.13, `warnings.deprecated` marks a function, and type checkers can flag its callers too.

```python
import warnings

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

`DeprecationWarning` is **hidden by default** in much of a program's code, so run your tests with `python -W error::DeprecationWarning -m pytest` (or set `filterwarnings` in the pytest settings) to find out early.

## 10. What changes in real systems

- **Environment markers** make a dependency conditional (`tomli; python_version < "3.11"`), and **extras** add optional groups (`package[dev]`).
- Lock files for several platforms must record different files for each; tools such as uv, Poetry and pip-tools differ in how they do it. There is a standard lock format, `pylock.toml` (PEP 751), whose tool support varies.
- Large teams update dependencies with a bot that opens one pull request per change, so CI tests each upgrade separately.
- A private package index needs care, so that a public package with the same name cannot be chosen instead ([dependency confusion](../../10-security/secrets-and-supply-chain/02-software-supply-chain-in-depth.md)).

## 11. Common mistakes

- Comparing version strings with `<` or `>`.
- Pinning `==` in a **library**, which makes it impossible to combine with other packages.
- No lock file in an **application**, so each deploy can install something different.
- Editing the lock file by hand, or never regenerating it.
- Adding upper bounds everywhere "to be safe", then hitting conflicts you created yourself.
- Writing the version number in two places.
- Releasing from a laptop with uncommitted changes, so nobody can rebuild what shipped.
- Removing a public function with no deprecation period.

## 12. Two real-world examples

**Example 1: The upgrade that would not install.** A service needed a newer web library for a security fix, but the installer reported a conflict. The dependency tree showed that an old reporting package capped a shared library below version 2. Upgrading the reporting package removed the cap, and the fix went in the same day.

**Example 2: The patch that was not a patch.** A date library changed how it parsed two-digit years in a patch release. Projects without lock files picked it up on their next deploy. Projects with lock files saw it in a dependency-update pull request, where a failing test described the problem before any user did.

## 13. Practice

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

## 14. Check yourself

1. Why is `"1.10" < "1.9"` as text, and what should you compare?
2. What does each part of `MAJOR.MINOR.PATCH` promise?
3. What does `~=2.4.1` accept?
4. What does a resolver do when two rules on one package cannot both hold?
5. What can a lock file with hashes protect against, and what can it not?
6. Why should a library avoid exact pins and needless upper bounds?
7. Where should the version number live?
8. How do you remove a public function politely?

<details>
<summary>Answers</summary>

1. Text is compared character by character, and `1` sorts before `9`. Parse into numbers (with `packaging.version.Version` in real code).
2. MAJOR: breaking change. MINOR: new, compatible features. PATCH: compatible bug fixes. Below 1.0 nothing is promised.
3. Versions that are at least 2.4.1 and still in the 2.4 series.
4. It backtracks and tries other versions; if none works, it reports a conflict.
5. It stops an unreviewed new version or altered file being installed. It cannot detect code that was already malicious or vulnerable when it was locked.
6. Every project that uses the library inherits those rules, so tight rules cause conflicts.
7. In one place, usually `pyproject.toml` (or the git tag), with code reading it from the installed metadata.
8. Deprecate it with a warning that names the replacement, keep it working for at least one release, then remove it in a major release and record it in the changelog.

</details>

[Back to Modern Python](../README.md)
