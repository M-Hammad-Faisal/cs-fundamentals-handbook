# Type Systems: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| Static or dynamic? | Static checks types before running; dynamic checks them while running. |
| Strong or weak? | A separate, informal axis: how freely values are silently converted. |
| Nominal or structural? | Compatible by declared name, or by having the required shape. |
| What are generics? | One definition that works for any type, keeping the relationship between input and output. |
| What is variance? | How subtyping of parts carries over: covariant (read), contravariant (write), invariant (both). |
| What is type erasure? | Types are checked, then not kept at run time, so `list[int]` is just `list`. |
| What does type inference do? | Works out unwritten types by generating constraints and solving them by unification. |
| What is let-polymorphism? | A let-bound function such as the identity can be used at several different types. |

## Pitfalls

- **Treating hints as run-time checks.** Python ignores annotations when running (see `add("ab", "cd")`). If data comes from outside (JSON, a form), validate it at run time with a library, and use hints for the code you control.
- **`Any` leaks.** One `Any` (or an untyped import) silently turns checking off for everything it touches. Use it sparingly and convert at the boundary into a real type.
- **Confusing strong with static (and weak with dynamic).** Python is dynamic *and* strong; C is static *and* weak. They are separate axes.
- **Over-trusting inference and the checker.** Types prove the *kinds* of things you check, not that the logic is right. A passing checker means no type errors, not no bugs, and an unsound system (casts, `Any`) can still fail at run time.
- **Confusing strong with static (and weak with dynamic).** Python is dynamic *and* strong; C is static *and* weak. They are separate axes.
- **Assuming a more general type is "less typed".** `a -> a` is the *most informative* type for the identity function: it says the function can do nothing with the value except return it.

## Self-check

- **What is the difference between static and dynamic checking, and between strong and weak typing?** Static checking happens before the program runs; dynamic checking happens as each operation executes. Strong typing means the language refuses to mix unrelated types silently; weak typing converts between them implicitly. They are independent: Python is dynamic and strong, C is static and weak.
- **What is the difference between nominal and structural typing? Which one is Python's `Protocol`?** Nominal: types are compatible when declared so (by name or inheritance). Structural: compatible when they have the required shape. A `Protocol` is structural.
- **What does "type erasure" mean, and what follows for `isinstance(x, list[int])`?** The types are checked and then discarded, so at run time `list[int]` and `list[str]` are both just `list`. That is why `isinstance(x, list[int])` is not allowed (it raises `TypeError` in Python).
- **Why does an Option type (such as `str | None`) help avoid null errors?** It writes "may be missing" into the type, so a checker makes the caller handle the missing case before the value can be used.
- **What is the difference between covariant, contravariant and invariant?** Covariant keeps the subtype direction (`tuple[Cat]` is a `tuple[Animal]`), contravariant reverses it (function parameters), invariant allows neither (`list`).
- **Why is a mutable list invariant?** Code holding it as `list[Animal]` could put a `Dog` into what the owner believes is a list of cats.
- **In HM inference, what is a type variable, and what does unification do?** A type variable is a placeholder for a not-yet-known type. Unification makes two types equal by binding variables, or reports a clash if they cannot be made equal.
- **What does the occurs check prevent, and which term in this lesson triggers it?** It prevents binding a variable to a type that contains that variable, which would be an infinite type. Self-application, `\x. x x`, triggers it.
- **Why can `let id = \x. x in ...` use `id` at two types while a lambda parameter cannot?** `let` generalises: the bound variable's type becomes a scheme with quantified variables, and each use instantiates a fresh copy. A lambda parameter has one monomorphic type shared by every use inside its body.
- **Where do real languages place type annotations even when they have inference, and why?** At boundaries: function signatures (Rust), top-level definitions (Haskell, by convention) and module interfaces. Annotations there document intent, give clearer error messages and stop an inference mistake from spreading across a codebase.
- **What is the difference between generalisation and instantiation?** Generalisation, at `let`, quantifies the variables the environment does not mention; instantiation, at each use, replaces them with fresh ones.
- **What type does the lesson's `compose` get, and where did the `int` in `inc`'s type come from?** `(a -> b) -> (c -> a) -> c -> b`; the `int` came from the type of the built-in `+`.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Type System Fundamentals](01-type-system-fundamentals.md) · [Type Inference](02-type-inference-hindley-milner.md)
