# Engineering Workflow: One-Page Summary

## Key facts

- **Project layout:** a `src/` package folder plus `pyproject.toml` for metadata, dependencies and tool settings; `pip install -e .` installs it in editable mode.
- **Quality tools:** `ruff check` (lint), `ruff format`, `mypy` (types), `pytest` with `--cov` (tests and coverage).
- **pre-commit:** hooks in `.pre-commit-config.yaml` run the checks before every commit (`pre-commit install`).
- **CI:** a GitHub Actions workflow in `.github/workflows/` runs on push and pull request: install, lint, type-check, test, usually across a Python version matrix.
- **Docker:** a slim base image, copy dependency files before source (layer cache), run as a non-root user, add a `.dockerignore`, one process per container.
- **Publishing:** `python -m build` makes a wheel and an sdist; check with `twine check`; prefer trusted publishing; use semantic versioning.
- **Reproducibility:** pin exact versions for applications (a lock file), allow ranges for libraries, keep development dependencies separate.

## Pitfalls

- Committing secrets or an `.env` file; images that run as root and carry build tools.
- Unpinned dependencies and `latest` tags, so a rebuild changes behaviour.
- Tests that pass only on your machine because CI uses a different Python or clean environment.
- Never testing the built package, only the source tree.
- Keeping the version number in several places.
- Comparing version strings with `<` or `>`.
- Pinning `==` in a **library**, which makes it impossible to combine with other packages.
- No lock file in an **application**, so each deploy can install something different.

## Self-check

- **Why use the `src/` layout?** So tests import the installed package rather than the working directory, catching packaging mistakes and testing what users receive.
- **What goes in `pyproject.toml`?** Project metadata (name, version, dependencies, entry points, Python requirement), the build backend and the settings for tools such as ruff, mypy and pytest.
- **What do ruff, mypy and pytest each check?** Ruff: style and likely bugs (and formatting); mypy: type consistency; pytest: behaviour.
- **What does pre-commit do, and how is it different from CI?** It runs checks locally at commit time so bad changes never reach the repository; CI runs on a clean server for every push and pull request, so it is the shared, authoritative gate.
- **What is a CI matrix?** A set of values (such as Python versions) for which the same job runs in parallel.
- **Why a multi-stage Dockerfile and a non-root user?** The multi-stage build leaves build tools out of the final image (smaller, fewer vulnerabilities); a non-root user limits what a compromised process can do.
- **Why is `"1.10" < "1.9"` as text, and what should you compare?** Text is compared character by character, and `1` sorts before `9`. Parse into numbers (with `packaging.version.Version` in real code).
- **What does each part of `MAJOR.MINOR.PATCH` promise?** MAJOR: breaking change. MINOR: new, compatible features. PATCH: compatible bug fixes. Below 1.0 nothing is promised.
- **What does `~=2.4.1` accept?** Versions that are at least 2.4.1 and still in the 2.4 series.
- **What does a resolver do when two rules on one package cannot both hold?** It backtracks and tries other versions; if none works, it reports a conflict.
- **What can a lock file with hashes protect against, and what can it not?** It stops an unreviewed new version or altered file being installed. It cannot detect code that was already malicious or vulnerable when it was locked.
- **Why should a library avoid exact pins and needless upper bounds?** Every project that uses the library inherits those rules, so tight rules cause conflicts.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Engineering Workflow](01-ci-docker-pre-commit-and-publishing.md) · [Versions, Dependencies and Releases](02-versions-dependencies-and-releases.md)
