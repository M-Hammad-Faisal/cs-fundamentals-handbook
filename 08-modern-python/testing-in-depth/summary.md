# Testing in Depth: One-Page Summary

## Key facts

- **pytest basics:** plain `assert`, functions named `test_*`, `pytest.raises(Error)`, `@pytest.mark.parametrize`, fixtures with `yield` for teardown, built-ins `tmp_path` and `monkeypatch`, shared fixtures in `conftest.py`.
- **Isolation:** inject dependencies first (pass the clock, client or `sleep` function), mock second; `Mock(spec=Cls)` rejects calls that do not exist; patch a name where it is used, not where it is defined.
- **Property-based tests:** Hypothesis `@given(strategies)` generates inputs and shrinks failures; useful properties are round-trips, idempotence, invariants and agreement with a slow reference.
- **Coverage:** `pytest --cov` shows which lines ran, not whether they were checked; branch coverage is stricter.
- **Suite design:** many fast unit tests, fewer integration tests, very few end-to-end; tests are independent, deterministic and follow arrange, act, assert.

## Pitfalls

- Over-mocking, so the test only checks the mock; patching the wrong import path.
- Tests that depend on order, wall-clock time or the network; real `sleep` calls.
- Asserting private implementation details instead of behaviour.
- Chasing 100% coverage while skipping edge cases; ignoring flaky tests.
- A fake nobody compares with the real implementation.
- Committing in a test that relies on rollback.
- Testing a command line only through subprocesses (slow) or never through one (wiring untested).

## Self-check

- **What is the arrange-act-assert pattern?** Set up inputs, call the code under test, then check the result.
- **What do `parametrize` and fixtures each give you?** `parametrize` runs one test body over many input rows as separate tests; fixtures supply (and clean up) the objects tests need, injected by parameter name.
- **Why prefer dependency injection over patching?** A fake passed as an argument needs no patching magic, keeps tests readable and keeps the code more modular.
- **Where should you patch a name, and why?** Where the name is looked up (the module under test), because that is the reference being replaced.
- **What is a property-based test and what is shrinking?** A test that states a rule holding for all inputs, with generated inputs; shrinking reduces a failing input to the smallest one that still fails.
- **What does 100 percent line coverage prove, and what does it not?** It proves every line ran at least once; it does not prove assertions were meaningful or that logic is correct.
- **How do a stub, a mock and a fake differ?** A stub gives canned answers, a mock records how it was used, a fake is a simplified working implementation.
- **What problem does a contract test solve?** It keeps a fake behaving like the real implementation by running the same tests on both.
- **How does rolling back a transaction keep tests independent, and when does it fail?** Each test's changes are discarded; it fails if the code commits on its own.
- **How can you test a command-line tool without starting a process?** Give it a `main(argv)` that returns an exit code and use `capsys` for output.
- **What should you do about code that reads the current time?** Pass the clock or time in, so the test chooses it.
- **What can a stateful property test find that single-call properties may miss?** Bugs that depend on the order of several operations.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Testing in Depth](01-pytest-mocking-and-property-testing.md) · [Test Design](02-test-design-and-hard-to-test-code.md)
