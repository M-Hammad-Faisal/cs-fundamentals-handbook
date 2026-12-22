# Fuzzing, Sanitisers and Memory-Safe Languages

The best defence against memory-safety bugs is not to write them, the second best is to find them before an attacker does. This topic covers both: safe languages that remove whole bug classes, and the tools (fuzzers, sanitisers, property-based tests) that hunt for the bugs that remain. Everything is demonstrated with safe Python simulations.

## Detailed lessons

- [Fuzzing and property-based testing](01-fuzzing-and-property-based-testing.md): a mutation fuzzer finding a bug in a simulated parser, blind versus coverage-guided, crash and corpus minimisation, property-based round-trip testing, and a fuzzing-harness checklist
- [Memory-safe languages, ownership and sanitisers](02-memory-safe-languages-and-sanitisers.md): what Python, Java, Go and Rust remove, Rust ownership and borrowing with a working toy checker, what stays unsafe, simulated ASan, UBSan and TSan, and migration roadmaps

The rest of this page is the concept overview and quick reference.

## 1. The concept: find the bug before the attacker does

Think of testing a lock. You can read the design drawings (code review), or you can hand the lock to a thousand people who each try a different key, a bent wire, a hammer. The second approach finds failures nobody imagined. **Fuzzing** is that thousand people, automated: a program generates a stream of unusual inputs and watches for crashes. **Sanitisers** are the lock's sensors, which make a quiet failure loud. **Memory-safe languages** are a different lock design in which some failures cannot happen at all.

The three work together. A fuzzer produces the hostile inputs; a sanitiser makes silent memory corruption visible; a safe language removes the corruption in the first place. The [memory safety topic](../memory-safety/README.md) explains the bugs; this topic is about what to do about them.

## 2. How fuzzing works

A fuzzer is a loop with four parts:

1. Start from a **seed corpus** of valid inputs.
2. **Mutate** one (flip a bit, insert, delete, repeat a chunk).
3. Run the target. An **oracle** notices a crash, a sanitiser report or a failed assertion.
4. If the run reached **new code** (coverage feedback), keep the input in the corpus.

Step 4 is what makes modern fuzzers effective. Here is the difference in miniature. The target only fails when the input starts with the four bytes `FUZZ`. The coverage signal is the number of leading bytes that matched. A blind fuzzer guesses four random bytes each time; a guided one keeps any input that matched more leading bytes and changes one byte at a time:

```python
import random

def target(data):
    """Returns how many leading bytes of b'FUZZ' matched (the coverage signal); raises on a full match."""
    depth = 0
    for got, want in zip(data, b"FUZZ"):
        if got != want:
            break
        depth += 1
    if depth == 4:
        raise RuntimeError("bug reached")
    return depth

def blind(seed, budget=100_000):
    rng = random.Random(seed)
    for runs in range(1, budget + 1):
        data = bytes(rng.randrange(256) for _ in range(4))
        try:
            target(data)
        except RuntimeError:
            return runs
    return None

def guided(seed, budget=100_000):
    rng = random.Random(seed)
    corpus, best = [b"\x00\x00\x00\x00"], 0
    for runs in range(1, budget + 1):
        data = bytearray(rng.choice(corpus))
        data[rng.randrange(4)] = rng.randrange(256)       # change one byte
        try:
            depth = target(bytes(data))
        except RuntimeError:
            return runs
        if depth > best:                                  # new coverage: keep it
            best = depth
            corpus.append(bytes(data))
    return None

print([blind(s) for s in range(3)])
# [None, None, None]
print([guided(s) for s in range(3)])
# [20985, 12422, 20014]
print(256 ** 4)
# 4294967296
```

Blind guessing needs about 256 to the power 4, roughly 4.3 billion tries, so 100,000 tries found nothing. The guided search solved the same puzzle in about 12,000 to 21,000 executions by climbing one byte at a time, because each partial match was rewarded and remembered. Real parsers are full of such staged checks (a magic number, then a version, then a length), which is why feedback matters.

## 3. Kinds of fuzzers

| Kind | How it makes inputs | Strength | Weakness |
|------|---------------------|----------|----------|
| Blind (random) | Random bytes | Zero setup | Stuck at the first check |
| Mutation, coverage-guided | Edits seeds, keeps what reaches new code | Finds surprises, no format knowledge | Needs good seeds, slow to get deep |
| Generation or grammar-based | Builds inputs from a format description | Reaches deep logic fast | Someone must write the grammar; only explores what it describes |
| Structure-aware harness | Fuzzes a parsed structure, not raw bytes | Good for APIs and protocols | More harness code |
| Property-based testing | Generates typed values and checks a property | Finds logic and overflow bugs in ordinary code | Needs a good property |
| Differential | Runs two implementations on the same input | Finds disagreements without a crash | Needs a second implementation |

## 4. Property-based testing

For ordinary code, the equivalent of a crash is a **failed property**: a statement that must hold for all inputs. The classic property is the round trip: `decode(encode(x)) == x`. The generator tries many inputs, and on a failure a **shrinker** reduces the counterexample to something small. For example, a run-length encoder whose counter is one byte wide fails at exactly 256 repeated values, which the shrinker reports as the smallest failing case. The lesson on [fuzzing and property-based testing](01-fuzzing-and-property-based-testing.md) builds this from scratch and shows the fix.

A few reliable properties: round trip, an invariant of the output (every length is in range), idempotence (doing it twice equals doing it once), agreement with a slow simple version, and "never raises anything but the documented errors".

## 5. Sanitisers

Sanitisers are compiler options for a test build. They are slow and memory-hungry but turn a silent memory error into an exact report.

| Sanitiser | Reports | Typical cost |
|-----------|---------|--------------|
| AddressSanitizer (ASan) | Out-of-bounds, use-after-free, double free, some leaks | Noticeably slower, more memory |
| UndefinedBehaviorSanitizer (UBSan) | Signed overflow, bad shifts, null dereference | Small to moderate |
| MemorySanitizer (MSan) | Reads of uninitialised memory | Larger |
| ThreadSanitizer (TSan) | Data races | Larger |

The rule of thumb: build with ASan and UBSan, run your tests and your fuzzers under them. A fuzzer without a sanitiser misses most memory corruption, because a corrupting write usually does not crash at once. Exact overheads depend on the program and the toolchain, so measure on your own code. The second lesson builds a simulated ASan from shadow memory to show how it works.

## 6. Memory-safe languages

A language is memory-safe when its safe subset cannot read or write memory it does not own. There are two routes:

| Route | Idea | Example | Trade-off |
|-------|------|---------|-----------|
| Check at run time | Bounds checks plus a garbage collector | Python, Java, Go, C# | Runtime cost, pauses |
| Prove at compile time | Ownership and borrowing | Rust | Steeper learning curve |
| Reference counting plus checks | Count owners, check indices | Swift | Counting overhead, cycles |

Rust's central rules: each value has one owner; moving transfers ownership; you may have many shared borrows or one mutable borrow, never both; a borrow cannot outlive its owner. The second lesson implements a toy checker of these rules in about 50 lines and runs it on accept and reject cases.

What stays unsafe: **`unsafe` blocks**, **FFI** calls into C, Python's **`ctypes`** and **C extensions** (NumPy, database drivers, cryptography libraries are native underneath), and every logic, injection and authorisation bug. A safe language shrinks the problem; it does not close it.

## 7. Putting the tools together

```text
write code in a safe language where you can
        |
        v
where you must use C/C++ or unsafe:  review + safe APIs + checked arithmetic
        |
        v
build with ASan + UBSan  --->  run unit tests + fuzzers + property tests
        |                                   |
        v                                   v
keep every crash input as a regression test (minimised)
        |
        v
ship with mitigations (canaries, NX, ASLR) and sandboxing as a last line
```

Each step catches what the previous one missed, and none is sufficient alone.

## 8. A short fuzzing-harness checklist

- Take raw bytes and convert them to the target's input with minimal code.
- Catch only the documented rejection errors; let anything else surface as a finding.
- Add an oracle: sanitiser build, assertion or round-trip property.
- Be deterministic and stateless; bound input size and time.
- Seed with real examples; keep the corpus and every minimised crash under version control.
- Fuzz continuously in CI; never fuzz production systems.

## 9. Where it appears in real systems

- **Open-source security programmes** run fuzzers continuously against widely used libraries and report new findings automatically.
- **Widely used open source projects** are fuzzed continuously, for example through Google's OSS-Fuzz, with sanitisers.
- **Language tooling**: Go has fuzzing support in its standard tooling, Rust has `cargo-fuzz`, Python has Hypothesis and Atheris (check current documentation for details).
- **Safe-language migration**: platform vendors and cloud providers write new components in Rust, Go or similar, and wrap older C and C++ code behind narrow interfaces.
- **CI pipelines**: a short fuzz run on every change, a long run nightly, and sanitiser-built test suites.

## 10. Common mistakes

- Fuzzing without a sanitiser and concluding the code is fine because nothing crashed.
- A harness that catches every exception, hiding the bugs.
- No seed corpus, or a corpus of only trivial inputs.
- Not minimising or saving crashing inputs, so the same bug returns.
- Using sanitisers only on the happy path.
- Treating "the fuzzer found nothing" as proof of safety.
- Believing a safe language removes every security bug, or ignoring its `unsafe` and FFI edges.
- Property tests whose generators never reach boundary values such as 0, 255, 256 or huge sizes.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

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

## Sources

- [Go fuzzing](https://go.dev/doc/security/fuzz/): fuzzing in the standard toolchain
- [libFuzzer](https://llvm.org/docs/LibFuzzer.html): coverage guidance, sanitisers, dictionaries
- [Atheris](https://github.com/google/atheris): coverage-guided fuzzing for Python
- [OSS-Fuzz](https://google.github.io/oss-fuzz/): continuous fuzzing of open source projects
- [AddressSanitizer](https://clang.llvm.org/docs/AddressSanitizer.html): bug classes detected and slowdown
- [The Rust Book: references and borrowing](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html): borrowing rules
- [The Rustonomicon: races](https://doc.rust-lang.org/nomicon/races.html): data races prevented, deadlocks and race conditions not
- [CISA: The Case for Memory Safe Roadmaps](https://www.cisa.gov/resources-tools/resources/case-memory-safe-roadmaps): agency guidance
- [Android memory safety, 2024](https://security.googleblog.com/2024/09/eliminating-memory-safety-vulnerabilities-Android.html?m=1): the 76% and 24% figures
- [CHERI (Cambridge)](https://www.cl.cam.ac.uk/research/security/ctsrd/cheri/): capability hardware and its research status
- [Linux: Arm Memory Tagging Extension](https://docs.kernel.org/arch/arm64/memory-tagging-extension.html): memory tagging

Back to the [part overview](../README.md).
