# Paradigms and Types

How languages let you think (imperative, object-oriented, functional, declarative), the lambda calculus underneath them, and how type systems catch mistakes before a program runs, including a working type-inference engine.

## Detailed lessons

- [Programming Paradigms, Lambda Calculus and Functional Ideas](01-paradigms-lambda-calculus-and-functional-ideas.md)
- [Type Systems and Type Inference: Catching Mistakes Before the Program Runs](02-type-systems-and-type-inference.md)

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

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

Back to the [part overview](../README.md).
