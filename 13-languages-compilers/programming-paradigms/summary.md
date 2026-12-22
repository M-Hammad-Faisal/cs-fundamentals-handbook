# Programming Paradigms: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is a paradigm? | A style of programming: imperative, object-oriented, functional, declarative or logic. |
| What is a pure function? | One whose result depends only on its arguments and which has no side effects. |
| What is immutability? | Never changing data after creating it; you build new values instead. |
| What is a closure? | A function plus the variables it captured from where it was defined. |
| What is a fold? | Combining a sequence into one value by applying a function to an accumulator. |
| What is an algebraic data type? | A type made of alternative cases (sum), each with fields (product), taken apart by pattern matching. |
| What does the lambda calculus show? | Functions and application alone can express all computation, including numbers and recursion. |
| Eager or lazy? | Eager evaluates arguments before the call; lazy only when needed; `and`, `or` and `if` skip work even in eager languages. |

## Pitfalls

- Memoising a function that has side effects or depends on hidden state.
- Mutating arguments (lists, dicts) in place and surprising the caller.
- The late-binding trap: closures in a loop all seeing the last loop value.
- Writing an `if`-like helper as an ordinary function and evaluating both branches (use a thunk or the real `if`).
- Passing `expensive()` (already computed) where `expensive` or `lambda: expensive()` (computed later) was meant.
- Reading a generator twice and getting nothing the second time.

## Self-check

- **Name four programming paradigms and what each emphasises.** Imperative (steps that change state), object-oriented (objects bundling data and behaviour), functional (expressions and functions, avoiding mutation), declarative (describe the result, not the steps); also logic (facts and rules).
- **What is a pure function and why is it useful?** A function whose result depends only on its arguments and which has no side effects; it is easy to test, safe to run in parallel and safe to cache.
- **What is a closure?** A function together with the variables of the scope where it was defined, which it can still use after that scope has ended.
- **What is an algebraic data type, and what does pattern matching add?** A type that is one of several shapes, each with fields; pattern matching takes values apart by shape, and a static checker can check that every case is handled.
- **Why is the late-binding closure behaviour surprising?** Because the closure captures the variable and not its value at the time of creation, so every closure in a loop sees the variable's final value.
- **What do you write in a logic program, and what does the system do for you?** Facts, rules and a query. The system searches for the answers, so you do not write the loops.
- **What is beta reduction, and what is a normal form?** Beta reduction replaces the parameter in a function body with the argument. A term is in normal form when no such step remains.
- **Why can normal order finish when applicative order loops?** Normal order passes arguments unevaluated, so an argument that is never used (even an endless one) is never reduced.
- **How does call by need differ from call by name?** Call by name re-evaluates the argument at every use; call by need evaluates it at the first use and remembers the result.
- **What is a thunk?** A computation wrapped up (in Python, as a function with no arguments) so that it runs later, when called.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Programming Paradigms and Functional Ideas](01-paradigms-and-functional-programming.md) · [Lambda Calculus and Evaluation Strategies](02-lambda-calculus-and-evaluation.md)
