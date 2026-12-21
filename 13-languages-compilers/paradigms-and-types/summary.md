# Paradigms and Types: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is a paradigm? | A style of programming: imperative (steps), object-oriented (objects), functional (functions, no hidden mutation), declarative (describe the result). |
| What is a pure function? | One whose result depends only on its arguments and which has no side effects: easy to test, parallelise and cache. |
| What is a closure? | A function plus the variables it captured from where it was defined. |
| What does the lambda calculus show? | Functions alone (with application) can express all computation, including numbers, booleans and recursion. |
| Eager or lazy? | Eager languages evaluate arguments before the call; lazy ones only when needed; `and`, `or` and `if` are lazy even in eager languages. |
| Static or dynamic typing? | Static checks types before running (compile time); dynamic checks them while running. Strong versus weak is a separate question: how freely values are silently converted. |
| What does type inference do? | Works out types you did not write by generating equations from the code and solving them by unification. |
| What is let-polymorphism? | A let-bound function such as the identity can be used at several different types. |

## Pitfalls

- Memoising a function with side effects or hidden state: the cache skips the effect or returns a stale value.
- Mutating arguments in place and surprising the caller; prefer building new values.
- The late-binding trap: closures created in a loop all see the loop variable's final value.
- Writing an `if`-like helper as an ordinary function in an eager language, so both branches run; use a thunk or the real `if`.
- Treating type hints as run-time checks: Python ignores them unless a checker or a library enforces them.
- Letting `Any`, casts and untyped libraries silently switch checking off; confusing strong with static typing.
- Over-trusting inference at API boundaries: annotate public functions so errors stay local and the contract is documented.

## Self-check

- **Name four programming paradigms and what each emphasises.** Imperative (steps that change state), object-oriented (objects bundling data and behaviour), functional (expressions and functions, avoiding mutation), declarative (describe the result, not the steps); also logic (facts and rules).
- **What is a pure function and why is it useful?** A function whose result depends only on its arguments and which has no side effects; it is easy to test, safe to run in parallel and safe to cache.
- **What is a closure?** A function together with the variables of the scope where it was defined, which it can still use after that scope has ended.
- **What does the lambda calculus show about what a language needs?** That functions (with closures and application) are enough to express all computation: numbers, booleans, data structures and even recursion can be built from them.
- **What is the difference between eager and lazy evaluation?** Eager languages evaluate arguments before the call; lazy languages evaluate an expression only when its value is needed.
- **What is short-circuit evaluation?** Evaluating the second operand of `and`/`or` only if the first does not already decide the result, so unneeded (or dangerous) work is skipped.
- **What is the difference between static and dynamic checking, and between strong and weak typing?** Static checking happens before the program runs; dynamic checking happens as each operation executes. Strong typing means the language refuses to mix unrelated types silently; weak typing converts between them implicitly. They are independent: Python is dynamic and strong, C is static and weak.
- **What is the difference between nominal and structural typing? Which one is Python's `Protocol`?** Nominal: types are compatible when declared so (by name or inheritance). Structural: compatible when they have the required shape. A `Protocol` is structural.
- **What does "type erasure" mean, and what follows for `isinstance(x, list[int])`?** The types are checked and then discarded, so at run time `list[int]` and `list[str]` are both just `list`. That is why `isinstance(x, list[int])` is not allowed (it raises `TypeError` in Python).
- **Why does an Option type (such as `str | None`) help avoid null errors?** It writes "may be missing" into the type, so a checker makes the caller handle the missing case before the value can be used.
- **In HM inference, what is a type variable, and what does unification do?** A type variable is a placeholder for a not-yet-known type. Unification makes two types equal by binding variables, or reports a clash if they cannot be made equal.
- **What does the occurs check prevent, and which term in this lesson triggers it?** It prevents binding a variable to a type that contains that variable, which would be an infinite type. Self-application, `\x. x x`, triggers it.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Programming Paradigms, Lambda Calculus and Functional Ideas](01-paradigms-lambda-calculus-and-functional-ideas.md) · [Type Systems and Type Inference](02-type-systems-and-type-inference.md)
