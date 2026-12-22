# Fuzzing, Sanitisers and Memory-Safe Languages: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is fuzzing? | Running a program on a huge stream of automatically generated, often malformed inputs and watching for crashes or sanitiser reports. |
| What does coverage feedback add? | The fuzzer keeps inputs that reach new code, so it climbs past staged checks one step at a time instead of guessing. |
| Why is a seed corpus important? | Valid examples get past format checks, so mutations start deep in the code. |
| What is crash minimisation? | Shrinking a crashing input to the smallest one that still crashes, by deleting and simplifying bytes. |
| What is property-based testing? | Checking a statement that must always hold (for example round trip) on many generated inputs, then shrinking any counterexample. |
| What does ASan detect? | Out-of-bounds access, use-after-free, double free and some leaks, using shadow memory and red zones. |
| What do Rust's ownership rules prevent? | Double free, use after move or free, dangling references and data races in safe code. |
| What stays unsafe in Rust and Python? | `unsafe` blocks, FFI, `ctypes`, C extensions, plus logic and injection bugs. |
| Why use sanitisers only in testing? | They cost time and memory; they are meant to make bugs loud during tests and fuzzing. |
| How do teams migrate away from unsafe code? | New code in safe languages, wrap and replace the riskiest components, keep old code hardened, audit the unsafe edges. |

## Pitfalls

- Fuzzing with no coverage feedback, so the fuzzer never gets past the first check.
- A harness that lets expected errors crash the run, or hides real ones.
- Treating `unsafe`, FFI, ctypes and C extensions as automatically safe.
- Skipping sanitisers in tests because they slow things down.
- Thinking memory safety also prevents logic and data-race bugs.

## Self-check

- **What are the four parts of a mutation fuzzer?** A seed corpus, a mutator, an oracle that notices bugs (crash or sanitiser report) and feedback (coverage) that decides which inputs to keep.
- **Why does coverage feedback find bugs that blind random input does not?** It keeps inputs that reach new code, so the fuzzer can pass checks such as a magic number one stage at a time, while blind random input is rejected at the first check.
- **When is a structure-aware generator better than a mutation fuzzer, and what does it cost?** It reaches deep code quickly because it always satisfies the format, but someone must write and maintain it and it only explores what its author imagined. Mutation fuzzing needs no knowledge and finds surprises.
- **What does minimising a crashing input achieve, and how is it done?** A smaller, simpler input that still triggers the same bug, easier to understand and to keep as a regression test. It is done by deleting chunks and simplifying bytes while the crash persists.
- **What is corpus minimisation, and why do it?** Reducing the saved corpus to the smallest set of inputs that still reaches the same coverage, so each round is faster and storage is small.
- **What is a property in property-based testing? Give an example.** A statement that must hold for all inputs, for example "decoding what I encoded returns the original", checked on many generated inputs with a counterexample reported on failure.
- **What does a memory-safe language remove, and how do garbage-collected languages differ from Rust in how they do it?** It removes out-of-bounds access, use-after-free and double free in safe code. Garbage-collected languages check at run time and free memory automatically (costing runtime, memory and pauses); Rust proves the same at compile time using ownership and borrowing, with no collector.
- **What do Rust's ownership and borrowing rules prevent?** Double free (one owner, freed once), use after move or free (a moved or dropped value cannot be used), dangling references (a borrow cannot outlive its owner) and data races in safe code (no mutable access while others are reading).
- **Why can Rust's `&mut` rule (one mutable reference or many shared ones, never both) prevent data races?** A data race needs two threads touching the same data with at least one writing; the rule forbids a mutable reference while any other reference exists, so those two situations cannot arise in safe code.
- **What stays unsafe even in Rust or Python?** `unsafe` blocks, FFI calls into C, C extensions and `ctypes`, plus logic bugs, injection, side channels and unsafe dependencies.
- **What does AddressSanitizer detect, and how does shadow memory help?** It finds out-of-bounds access, use-after-free, double free and some leaks. Shadow memory keeps a state per byte (poisoned red zone, freed, addressable), and each access is checked against it, so the first bad access is reported with its cause.
- **Why are sanitisers used in testing but not usually in production?** They add noticeable time and memory overhead and change behaviour, which suits tests and fuzzing, not production latency and capacity.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Fuzzing and Property-Based Testing](01-fuzzing-and-property-based-testing.md) · [Memory-Safe Languages, Ownership and Sanitisers](02-memory-safe-languages-and-sanitisers.md)
