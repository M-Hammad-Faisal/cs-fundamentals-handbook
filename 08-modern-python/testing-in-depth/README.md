# Testing in Depth

A test runs your code and checks the answer, so that you can change the code without fear. This topic covers pytest, fixtures, mocking, property-based testing with Hypothesis, and how to test the awkward parts of a program.

## Detailed lessons

- [Testing in depth: pytest, fixtures, mocking and property-based testing](01-pytest-mocking-and-property-testing.md): writing tests, sharing setup, replacing dependencies, generated inputs, coverage
- [Test design and hard-to-test code](02-test-design-and-hard-to-test-code.md): fakes and contract tests, database rollback, command lines, time and `async`, stateful tests, flakiness

The rest of this page is the concept overview and quick reference. For the first steps with `unittest` and pytest, see [exceptions, logging and testing](../exceptions-logging-testing/README.md).

## 1. The idea

A test is like the spare key check before you leave home: cheap to do, expensive to skip. Each one states an expectation and lets the computer verify it every time the code changes.

Every test has the same three parts:

```python
def add_tax(cents, percent):
    return cents + cents * percent // 100

def test_add_tax():
    price = 1000                          # arrange
    total = add_tax(price, 20)            # act
    assert total == 1200                  # assert

test_add_tax()
print("passed")
# passed
```

pytest finds functions named `test_*` in files named `test_*.py` and runs them for you.

## 2. What to test

Choose inputs where behaviour **changes**. For a rule such as "free delivery from 50", the interesting values are just below, exactly at and just above.

```python
def delivery_fee(total):
    if total < 0:
        raise ValueError("total cannot be negative")
    return 0 if total >= 50 else 5

for total, expected in [(0, 5), (49.99, 5), (50, 0), (500, 0)]:
    assert delivery_fee(total) == expected
try:
    delivery_fee(-1)
except ValueError as error:
    print(error)
# total cannot be negative
```

| Case | Examples |
|------|----------|
| Typical | One normal order |
| Boundary | 0, 1, the limit, limit plus or minus one |
| Empty and large | No items, very many items |
| Invalid | Wrong sign, wrong format, missing value |
| Failure of a dependency | Timeout, file missing, duplicate key |

## 3. Levels of tests

| Level | What it runs | Speed | Catches |
|-------|--------------|-------|---------|
| Unit | One function or class | Very fast | Logic errors |
| Integration | Your code with a real database, file or service | Slower | Wrong queries, wrong assumptions |
| End to end | The whole system as a user would | Slowest | Wiring and configuration |

Have many of the first, fewer of the second and a few of the third.

## 4. Test doubles

When a dependency is slow or unpredictable, a test passes in a stand-in.

| Double | What it does | Example |
|--------|--------------|---------|
| Stub | Returns a fixed answer | A clock that always says noon |
| Fake | A small working version | A dictionary instead of a database |
| Mock | Records calls so you can check them | "Was `send` called once?" |

Passing the dependency as an argument (**dependency injection**) is usually all you need:

```python
def reminder(get_hour):
    return "drink water" if 9 <= get_hour() < 17 else "rest"

print(reminder(lambda: 10), "|", reminder(lambda: 22))
# drink water | rest
```

Patching replaces a name at run time. Patch it where it is **looked up**, and keep a few real integration tests so the doubles cannot lie unnoticed.

## 5. Properties instead of examples

An example test checks one input. A **property** states something true for every input, and Hypothesis tries many, then **shrinks** any failure to a small one. Good properties: a round trip gives back the original, sorting keeps the length, a fast version agrees with a slow obvious one.

You can feel the idea with plain `random`:

```python
import random

def clamp(x, low, high):
    return max(low, min(x, high))

rng = random.Random(0)
for _ in range(1000):
    result = clamp(rng.randint(-100, 100), -10, 10)
    assert -10 <= result <= 10
print("1000 random inputs stayed in range")
# 1000 random inputs stayed in range
```

Hypothesis adds edge-case generation, shrinking and a memory of past failures.

## 6. Coverage

**Coverage** reports which lines ran during the tests. It shows what was **not** tested; it cannot show that what ran was checked properly. A test with no assertion still counts.

## 7. Keeping tests trustworthy

A good test is fast, deterministic (same result every run), independent (any order) and clear about what broke. A **flaky** test, which fails now and then, usually depends on shared state, real time, randomness, ordering or the network. Fix it quickly, or people stop believing red results.

When you find a bug, write the failing test first, then fix it. It stays fixed.

## 8. Common mistakes

- Tests that rely on each other or on running order.
- Asserting too little (`assert result`) or every internal call.
- Mocking your own logic until the test checks only the mocks.
- Sleeping or reading the real clock.
- Catching the exception in the test and ignoring it; use `pytest.raises`.
- Chasing a coverage number.

## 9. Where it appears in real systems

Continuous integration runs the suite on every push and blocks merging when it fails ([CI and workflow](../engineering-workflow/01-ci-docker-pre-commit-and-publishing.md)). Web applications are tested through an in-process client ([FastAPI](../backend-with-fastapi/README.md)). Parsers, money calculations and serialisers are good homes for property tests.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What is the arrange-act-assert pattern? | Set up inputs, call the code under test, then check the result. |
| What do `parametrize` and fixtures each give you? | `parametrize` runs one test body over many input rows as separate tests; fixtures supply (and clean up) the objects tests need, injected by parameter name. |
| Why prefer dependency injection over patching? | A fake passed as an argument needs no patching magic, keeps tests readable and keeps the code more modular. |
| Where should you patch a name, and why? | Where the name is looked up (the module under test), because that is the reference being replaced. |
| What is a property-based test and what is shrinking? | A test that states a rule holding for all inputs, with generated inputs; shrinking reduces a failing input to the smallest one that still fails. |
| What does a contract test do? | Runs the same tests against a fake and the real implementation so the fake stays honest. |
| How can database tests stay independent and fast? | Create the schema once and roll back a transaction after each test, unless the code commits. |
| What does 100 percent coverage not prove? | That the assertions are meaningful or the logic is correct. |
| What usually makes a test flaky? | Shared state, real time, randomness, ordering or the network. |

Back to the [part overview](../README.md).
