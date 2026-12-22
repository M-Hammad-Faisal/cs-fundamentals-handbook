# Fuzzing and Property-Based Testing

**Prerequisites:** [Stack overflows and their defences](../memory-safety/01-stack-overflows-and-defences.md) (helpful for the simulated stack frame). **You will learn:** how a mutation fuzzer finds a memory-safety bug automatically, why coverage feedback beats blind random input, how to shrink a crashing input and a whole corpus, how property-based testing finds logic and overflow bugs in ordinary code, and a checklist for writing a good fuzz harness. The target is a **simulated** parser built on a `bytearray`; nothing here touches real software.

## 1. In plain words

Writing tests by hand means imagining the inputs that might break your code. **Fuzzing** is the opposite: a program generates a huge number of inputs, runs your code on each, and reports anything that crashes. It is like a toddler pressing every button on a remote control: not clever, but far more patient than you, and it will press combinations you never thought of.

A smarter fuzzer remembers which inputs reached **new parts of the code** and keeps editing those. That feedback turns a blind search into something like evolution: inputs that get further survive and breed. Tools such as AFL and libFuzzer work this way on real C and C++ programs, usually with a sanitiser switched on so a silent memory error becomes a visible crash.

**Property-based testing** is the same idea for ordinary code. You write a statement that must always be true (a **property**, for example "decoding what I encoded gives back the original") and a generator tries many random inputs and reports a counterexample.

## 2. The four parts of a fuzzer

| Part | What it is | In our simulation |
|------|------------|-------------------|
| Seed corpus | Valid example inputs to start from | `b"REC\x03abc"` |
| Mutator | Small random edits: flip a bit, replace, insert, delete, repeat a chunk | `mutate` |
| Oracle | How a bug is noticed: crash, sanitiser report, failed assertion | `Crash` raised by a canary check |
| Feedback | Which parts of the code an input reached, to decide what to keep | A set of coverage tags |

Real fuzzers get coverage from compiler instrumentation (which branches ran). Our parser records named tags such as `"magic-ok"`, which gives the same idea in a form you can read.

## 3. The simulated target

The target parses a tiny format: the bytes `REC`, one **length byte**, then that many payload bytes. It has the classic bug from the stack-overflow lesson: it copies the payload into an 8-byte buffer using the length from the input and never checks it against 8. The frame has a canary, so an overflow shows up as a crash.

```python
import random
from itertools import groupby

class Segfault(Exception):
    pass

class StackSmashing(Exception):
    pass

class Crash(Exception):
    pass

class Frame:
    """[ buf 0..8 | canary 8..12 | saved 12..16 | ret 16..20 ]"""
    def __init__(self, canary, ret=1):
        self.canary = canary
        self.mem = bytearray(20)
        self.mem[8:12] = canary.to_bytes(4, "little")
        self.mem[12:16] = (0xCAFE).to_bytes(4, "little")
        self.mem[16:20] = ret.to_bytes(4, "little")

    def leave(self):
        if int.from_bytes(self.mem[8:12], "little") != self.canary:
            raise StackSmashing("canary changed: abort before returning")
        if int.from_bytes(self.mem[16:20], "little") != 1:
            raise Segfault("return address changed")
        return "ok"

def unsafe_copy(mem, dst, data):
    """memcpy style: trusts the length, never asks how big the destination is."""
    for i, byte in enumerate(data):
        if dst + i >= len(mem):
            raise Segfault("write past the end of mapped memory")
        mem[dst + i] = byte
    return mem

def parse_record(data, cov):
    """Format: b'REC', one length byte, then that many payload bytes."""
    if data[:3] != b"REC":
        cov.add("bad-magic"); return None
    cov.add("magic-ok")
    if len(data) < 4:
        cov.add("short"); return None
    n = data[3]
    payload = data[4:4 + n]
    cov.add("len>8" if n > 8 else "len<=8")
    cov.add("payload>8" if len(payload) > 8 else "payload<=8")
    frame = Frame(canary=0xA3B17900)
    try:
        unsafe_copy(frame.mem, 0, payload)             # the bug: no check against 8
        frame.leave()
    except (StackSmashing, Segfault) as e:
        raise Crash(str(e))
    return payload

print(parse_record(b"REC\x03abc", set()))
# b'abc'
```

A valid record is accepted. Anything with a payload longer than 8 bytes writes over the canary (and beyond) and is reported as a `Crash`.

## 4. A mutation fuzzer finds the bug

The mutator makes one to three small random edits. The fuzzer keeps any input that reaches a coverage tag it has not seen, so later mutations start from interesting inputs:

```python
def mutate(rng, data):
    data = bytearray(data)
    for _ in range(rng.choice([1, 1, 2, 3])):
        op = rng.randrange(5)
        if op == 0 and data:
            data[rng.randrange(len(data))] ^= 1 << rng.randrange(8)     # flip a bit
        elif op == 1 and data:
            data[rng.randrange(len(data))] = rng.randrange(256)         # replace a byte
        elif op == 2:
            data.insert(rng.randrange(len(data) + 1), rng.randrange(256))
        elif op == 3 and data:
            del data[rng.randrange(len(data))]
        else:                                                            # repeat a small chunk
            i = rng.randrange(len(data) + 1)
            data[i:i] = data[rng.randrange(len(data) + 1):][:rng.randrange(1, 6)]
    return bytes(data)

def fuzz(seed, budget=200_000, guided=True):
    rng = random.Random(seed)
    corpus = [b"REC\x03abc"]                  # one valid example is the whole seed corpus
    seen = set()
    for runs in range(1, budget + 1):
        if guided:
            data = mutate(rng, rng.choice(corpus))
        else:
            data = bytes(rng.randrange(256) for _ in range(rng.randrange(1, 16)))
        cov = set()
        try:
            parse_record(data, cov)
        except Crash:
            return runs, data
        if not cov <= seen:                   # reached something new: keep this input
            seen |= cov
            corpus.append(data)
    return None, None

print(fuzz(1))
# (277, b'REC\xdd\xfa\x03acC\xf2\x03ac')
print([fuzz(s)[0] for s in range(5)])
# [364, 277, 137, 154, 796]
```

With seed 1 the guided fuzzer found a crashing input after 277 executions; across five seeds the count ranged from 137 to 796. The crashing input has a length byte of at least 9 and more than 8 payload bytes. (Counting executions, not seconds, keeps the result the same on every machine; real fuzzers run millions of executions per hour.)

How variable is that? Over 50 seeds:

```python
res = [fuzz(s)[0] for s in range(50)]
print(min(res), sorted(res)[len(res) // 2], max(res))
# 5 154 1638
```

The fastest run needed 5 executions and the slowest 1,638, with a middle value of 154. A fuzzer is a random search, so the time to the first crash varies widely; compare tools over many seeds or many hours, never on a single run.

## 5. Blind random versus coverage-guided

The **blind** version throws random bytes at the parser and keeps nothing:

```python
print(fuzz(1, budget=20_000, guided=False))
# (None, None)
print(256 ** 3, 1 / 256 ** 3)
# 16777216 5.960464477539063e-08
```

Nothing in 20,000 executions. A random input starts with the three magic bytes `REC` with probability one in 256 cubed, about one in 16.7 million, so almost every execution is rejected at the first check and learns nothing. Coverage feedback lets a fuzzer climb past such checks one step at a time. Here is the order in which the guided fuzzer with seed 1 discovered new behaviour (each line is: execution number, new coverage tags, corpus size afterwards):

```python
def trace(seed, budget=400):
    rng = random.Random(seed)
    corpus = [b"REC\x03abc"]
    seen = set()
    events = []
    for runs in range(1, budget + 1):
        data = mutate(rng, rng.choice(corpus))
        cov = set()
        try:
            parse_record(data, cov)
        except Crash:
            events.append((runs, "CRASH", len(corpus)))
            return events
        if not cov <= seen:
            events.append((runs, sorted(cov - seen), len(corpus) + 1))
            seen |= cov
            corpus.append(data)
    return events

for event in trace(1):
    print(event)
# (1, ['bad-magic'], 2)
# (8, ['len<=8', 'magic-ok', 'payload<=8'], 3)
# (20, ['len>8'], 4)
# (277, 'CRASH', 4)
```

Read it as a story: the very first mutation damaged the magic (new tag `bad-magic`, kept). By execution 8 a mutation had kept the magic intact and reached the length checks. At execution 20 a mutation produced a length byte above 8. It then took until execution 277 for a mutation to deliver a payload actually longer than 8 bytes. The seed corpus matters: starting from a valid record meant the fuzzer never had to guess `REC`.

There is a third option: a fuzzer that **knows the format**. It always writes the magic and only randomises the rest:

```python
def fuzz_structured(seed, budget=200_000):
    rng = random.Random(seed)
    for runs in range(1, budget + 1):
        data = b"REC" + bytes(rng.randrange(256) for _ in range(rng.randrange(1, 14)))
        try:
            parse_record(data, set())
        except Crash:
            return runs, data
    return None, None

print([fuzz_structured(s)[0] for s in range(5)])
# [6, 6, 3, 3, 8]
```

Format knowledge finds the bug in a handful of executions, far faster than the mutation fuzzer. The trade-off is effort: someone must write and maintain the generator, and it only explores what its author imagined (it would never find a bug that needs a damaged magic). Mutation with coverage feedback needs no knowledge and finds surprises; structure-aware generation reaches deep code quickly. Mature fuzzing uses both.

## 6. Shrinking: crash minimisation and corpus minimisation

A crashing input found by mutation is full of noise. Before reporting it, **minimise** it: repeatedly try deleting chunks and keep any smaller input that still crashes (a simplified version of delta debugging). First, a crash that came out longer than necessary:

```python
def crashes(data):
    try:
        parse_record(data, set())
    except Crash:
        return True
    return False

def minimise(data):
    """Try deleting chunks (halving the chunk size) while the input still crashes."""
    assert crashes(data)
    chunk = max(1, len(data) // 2)
    while chunk >= 1:
        i = 0
        while i < len(data):
            trial = data[:i] + data[i + chunk:]
            if crashes(trial):
                data = trial
            else:
                i += chunk
        chunk //= 2
    return data

def simplify(data):
    """Replace each byte with 'A' where the input still crashes."""
    data = bytearray(data)
    for i in range(len(data)):
        old = data[i]
        data[i] = ord("A")
        if not crashes(bytes(data)):
            data[i] = old
    return bytes(data)

runs, found = fuzz(20)
print(runs, len(found), found)
# 580 17 b'RECbsCbs\x03a\x03a\x03abbs'
small = minimise(found)
print(len(small), small)
# 13 b'RECbs\x03a\x03a\x03abb'
print(simplify(small))
# b'RECAAAAAAAAAA'
```

Seed 20 found a 17-byte crash after 580 executions; minimisation reduced it to 13 bytes, and simplification turned the noise into a readable pattern: the magic, a length byte, and nine payload bytes. That is the shortest possible crash for this parser (three magic bytes, a length byte and the nine bytes it takes to exceed 8). A short, readable input is much easier to reason about, to turn into a regression test and to attach to a bug report.

**Corpus minimisation** is the same idea for the whole collection of interesting inputs. Over time a fuzzer's corpus grows with near-duplicates. A greedy **set cover** keeps the smallest inputs that still reach every coverage tag seen:

```python
def run_cov(data):
    cov = set()
    try:
        parse_record(data, cov)
    except Crash:
        cov.add("crash")
    return cov

def collect_fat(seed, budget):
    """A deliberately bloated corpus: keep inputs that add coverage, plus every 20th input."""
    rng = random.Random(seed)
    corpus = [b"REC\x03abc"]
    seen = set()
    for i in range(budget):
        data = mutate(rng, rng.choice(corpus))
        cov = run_cov(data)
        if not cov <= seen or i % 20 == 0:
            seen |= cov
            corpus.append(data)
    return corpus

def minimise_corpus(corpus):
    target = set().union(*(run_cov(d) for d in corpus))
    kept, covered = [], set()
    for d in sorted(corpus, key=len):              # prefer short inputs
        c = run_cov(d)
        if not c <= covered:
            kept.append(d); covered |= c
        if covered == target:
            break
    return kept, sorted(target)

corpus = collect_fat(2, 400)
print(len(corpus), sum(map(len, corpus)))
# 24 265
kept, tags = minimise_corpus(corpus)
print(len(kept), sum(map(len, kept)), tags)
# 4 36 ['bad-magic', 'crash', 'len<=8', 'len>8', 'magic-ok', 'payload<=8', 'payload>8']
for k in kept:
    print(k)
# b'RG\x03abc'
# b'REC\x03abc'
# b'REC\xa6\xe4C\x03c'
# b'REC\xfbaC\x03ac\xe4cC\x03ac'
```

The corpus shrank from 24 inputs (265 bytes) to 4 inputs (36 bytes) with exactly the same coverage. Smaller corpora make each fuzzing round faster and are cheap to store in the repository as regression tests. Real tools do the same job with finer-grained coverage, and often prefer inputs that run faster as well as shorter ones.

## 7. Property-based testing

Property-based testing is the fuzzer's close cousin for ordinary code. Instead of picking examples by hand, you state a **property** that must always hold and let a generator try many random inputs. In Python the third-party Hypothesis library does this with smart generators and automatic shrinking; the standard-library version below shows the idea. The code under test is a run-length encoder with a bug: it stores a run length in one byte, so a run of 256 or more wraps around, an integer overflow in miniature:

```python
def rle_encode(data):
    out, i = [], 0
    while i < len(data):
        j = i
        while j < len(data) and data[j] == data[i]:
            j += 1
        out.append((data[i], (j - i) % 256))     # BUG: a run of 256 or more wraps around
        i = j
    return out

def rle_decode(pairs):
    return [b for b, n in pairs for _ in range(n)]

def gen(rng):
    data = []
    for _ in range(rng.randrange(0, 4)):
        data += [rng.randrange(3)] * rng.choice([1, 2, 5, 100, 300])
    return data

def check_roundtrip(trials, seed, encode=rle_encode):
    rng = random.Random(seed)
    for t in range(1, trials + 1):
        data = gen(rng)
        if rle_decode(encode(data)) != data:
            return t, data
    return None

t, data = check_roundtrip(1000, seed=7)
print(t, [(b, len(list(g))) for b, g in groupby(data)])
# 10 [(2, 300)]
```

The tenth random input was a run of 300 twos, and the round trip failed. The generator deliberately favours "interesting" sizes (1, 2, 5, 100, 300), which is the same trick fuzzers use with boundary values. Unit tests you write by hand rarely include a run of 300.

The counterexample is noisy, so **shrink** it, exactly as in section 6, with the property as the "still fails" test:

```python
def fails(data, encode=rle_encode):
    return rle_decode(encode(data)) != data

def shrink(data, encode=rle_encode):
    chunk = max(1, len(data) // 2)
    while chunk >= 1:
        i = 0
        while i < len(data):
            trial = data[:i] + data[i + chunk:]
            if fails(trial, encode):
                data = trial
            else:
                i += chunk
        chunk //= 2
    return data

small = shrink(data)
print([(b, len(list(g))) for b, g in groupby(small)])
# [(2, 256)]
print(fails([0] * 255), fails([0] * 256), fails([0] * 257))
# False True True
```

The 300-element counterexample shrank to a run of exactly 256, the smallest failing size, which points straight at the cause: a one-byte counter. Now fix the encoder by splitting long runs into pieces of at most 255 and re-run the same property:

```python
def rle_encode_fixed(data):
    out = []
    for value, group in groupby(data):
        n = len(list(group))
        while n > 255:
            out.append((value, 255)); n -= 255
        out.append((value, n))
    return out

print(check_roundtrip(1000, seed=7, encode=rle_encode_fixed))
# None
print(rle_encode_fixed([5] * 300))
# [(5, 255), (5, 45)]
```

`None` means no counterexample in 1,000 trials. Passing 1,000 random trials is evidence, not proof, but a regression test built from the shrunk case (`[0] * 256`) keeps this specific bug from returning.

Useful properties to look for in your own code:

| Property | Example |
|----------|---------|
| Round trip | `decode(encode(x)) == x` |
| Invariant on the output | every run length is in 1..255 |
| Idempotence | normalising twice equals normalising once |
| Compare with a simple version | a fast sort equals `sorted` |
| No crash | any input gives a result or a documented error, never an unexpected exception |

## 8. A fuzz harness and its checklist

A **harness** is the small function the fuzzer calls with raw bytes. Its job is to decide which failures are *expected* (bad input is rejected with a documented error) and which are *bugs* (anything else). Here is a target whose documented failure is `ValueError`, with an undocumented bug: a zero rate divides by zero.

```python
def parse_kv(data):
    """Documented failures are ValueError only. Format: ascii 'key=number'; returns key and 100 // number."""
    text = data.decode("ascii")                  # UnicodeDecodeError is a ValueError: expected
    key, value = text.split("=")                 # wrong number of parts: ValueError: expected
    return key, 100 // int(value)                # BUG: value 0 raises ZeroDivisionError

def harness(data, expected=(ValueError,)):
    try:
        parse_kv(data)
    except expected:
        pass                                     # rejecting bad input is correct behaviour

def fuzz_harness(seed, budget=5000):
    rng = random.Random(seed)
    corpus = [b"rate=10"]
    for runs in range(1, budget + 1):
        data = mutate(rng, rng.choice(corpus))
        try:
            harness(data)
        except Exception as e:                   # anything not expected is a finding
            return runs, data, type(e).__name__
    return None

print(parse_kv(b"rate=10"))
# ('rate', 10)
print(fuzz_harness(1))
# (4, b'rate=0', 'ZeroDivisionError')
print([fuzz_harness(s)[0] for s in range(5)])
# [25, 4, 12, 12, 91]
```

The fuzzer found `rate=0` in 4 executions with seed 1, and in at most 91 across five seeds. Note what made that possible: the harness let bad-input errors pass silently and surfaced the unexpected one. If it had caught `Exception`, the bug would have been hidden. A checklist for a good harness:

- **Take raw bytes** and do the minimum to turn them into the target's input.
- **Define "expected" precisely.** Catch only the documented rejection errors; let every other exception through.
- **Add an oracle where you can**: a sanitiser build, assertions, a round-trip property, or comparison with a trusted slower implementation.
- **Be deterministic.** No clocks, no random without a seed, no network, no files that persist between runs, or crashes cannot be reproduced.
- **Be fast and stateless.** Reset state each call; avoid sleeps and slow I/O so you get millions of runs.
- **Bound the work.** Limit input size and recursion so a slow input is not mistaken for a hang or a memory bomb, and decide how timeouts are reported.
- **Seed with real examples**, including awkward valid ones, and keep the corpus in version control.
- **Keep every crashing input** as a regression test; minimise it first.
- **Fuzz continuously in CI**, with a short run on every change and long runs overnight.
- **Do not fuzz production systems** or anything that sends real messages. Use an isolated test build.

## 9. What changes in real systems

- **Tools**: AFL++, libFuzzer and honggfuzz for native code, Go's built-in fuzzing, `cargo-fuzz` for Rust, Atheris and Hypothesis for Python. Names and features change, so check current documentation.
- **Sanitisers are the oracle**: a fuzzer finds the input, a sanitiser (see the [next lesson](02-memory-safe-languages-and-sanitisers.md)) notices the silent corruption. Fuzzing without one misses most memory bugs.
- **Dictionaries and grammars** give a fuzzer the keywords and structure of a format (for example `REC`) so it can skip the first hurdle.
- **Continuous fuzzing services** run harnesses for open-source projects around the clock and report new findings; they have found a very large number of bugs in widely used libraries.
- **Fuzzing is not proof.** It finds bugs; it cannot show their absence. Combine it with code review, safe languages and static analysis.

## 10. Common mistakes

- Fuzzing only with valid examples and never with mutated or hostile ones, or the reverse, with no seed corpus at all.
- Writing a harness that catches every exception, so real bugs are swallowed.
- Running without a sanitiser, so silent memory errors never produce a crash.
- Non-deterministic harnesses (clock, random without a seed), making crashes impossible to reproduce.
- Not saving crashing inputs as regression tests, so the bug returns.
- Reporting an unminimised crash full of noise.
- Treating "no crash after an hour" as "no bugs".
- Property tests whose generator never produces boundary sizes (0, 1, 255, 256, a huge value).
- Using one random seed and reporting a single run as the result.

## 11. Two real-world examples

Both are illustrative scenarios, not reports of specific incidents.

**Example 1: A file-format library.** A team maintains a C library that parses an image format. They add a 30-line fuzz harness that passes bytes to the decoder, build it with AddressSanitizer, and seed it with a dozen sample files. Within minutes the fuzzer reports a heap out-of-bounds read from a header field; after fixing it, the minimised crashing file is added to the test suite. Over the following weeks a nightly run finds two more bugs in rarely used code paths. None of the bugs would have appeared in the examples the team wrote by hand.

**Example 2: A serialiser in a safe language.** A team writes a compact binary encoder in Python and tests it with a handful of example values. A property test generates random nested structures and checks `decode(encode(x)) == x`. After a few hundred cases it finds that strings longer than 255 bytes are mis-encoded because the length is stored in a single byte, the same family of bug as the run-length example. The shrunk counterexample is a 256-character string. No memory is corrupted, because Python is memory-safe, but the data is silently wrong, which is why property-based testing matters even where fuzzing for memory errors does not apply.

## 12. Practice

1. Run the guided fuzzer with seeds 5 to 9. How variable is the execution count, and why?
2. Fix the parser by rejecting any length byte above 8 (return `None` and record the tag `"rejected-len"`) and run the same guided fuzzer for 20,000 executions on seeds 0 to 4. What does that tell you, and what does it not?
3. Compute the chance that a random input of 1 to 15 bytes starts with `REC`, ignoring length, and say why the blind fuzzer fails.
4. Minimise the bloated crashing input `b"REC" + bytes([200]) + b"x" * 5 + b"junk-junk" + b"!" * 30` and then simplify it.
5. Find a second property that `rle_encode` violates (not the round trip). Write it and test `[0] * 256` against both the buggy and the fixed encoder.
6. Show that `rle_encode_fixed` is **idempotent through a round trip**: `encode(decode(encode(x))) == encode(x)` for 1,000 generated inputs.

<details>
<summary>Solutions</summary>

1. ```python
   print([fuzz(s)[0] for s in range(5, 10)])
   # [50, 37, 626, 19, 1129]
   ```
   The counts range from 19 to 1129. Fuzzing is a random search, so the time to the first crash varies widely from run to run; results are best reported as a distribution over many seeds (or many hours), not a single number.
2. ```python
   def parse_record_fixed(data, cov):
       if data[:3] != b"REC":
           cov.add("bad-magic"); return None
       cov.add("magic-ok")
       if len(data) < 4:
           cov.add("short"); return None
       n = data[3]
       if n > 8:
           cov.add("rejected-len"); return None
       payload = data[4:4 + n]
       frame = Frame(canary=0xA3B17900)
       unsafe_copy(frame.mem, 0, payload)
       return payload

   def fuzz_target(seed, target, budget):
       rng = random.Random(seed)
       corpus = [b"REC\x03abc"]
       seen = set()
       for runs in range(1, budget + 1):
           data = mutate(rng, rng.choice(corpus))
           cov = set()
           try:
               target(data, cov)
           except Crash:
               return runs, data
           if not cov <= seen:
               seen |= cov; corpus.append(data)
       return None, None

   print([fuzz_target(s, parse_record_fixed, 20000)[0] for s in range(5)])
   # [None, None, None, None, None]
   ```
   No crash in 20,000 executions on each of five seeds, which fits a fixed parser, and the same function in its buggy form crashes within a few hundred. It does not prove the fixed parser has no bugs: it is evidence from a limited search over a tiny target.
3. ```python
   print(256 ** 3, 1 / 256 ** 3)
   # 16777216 5.960464477539063e-08
   ```
   Each of the first three bytes must hit one value out of 256, so roughly one input in 16.7 million has the right magic (and a one-byte input cannot have it at all). With 20,000 attempts the expected number of valid magics is far below one, so the blind fuzzer never reaches the length logic.
4. ```python
   bloated = b"REC" + bytes([200]) + b"x" * 5 + b"junk-junk" + b"!" * 30
   print(crashes(bloated), len(bloated))
   # True 48
   m = minimise(bloated)
   print(len(m), m, simplify(m))
   # 13 b'RECjunk!!!!!!' b'RECAAAAAAAAAA'
   ```
   From 48 bytes to 13: the magic, the length byte and nine payload bytes, the same minimum as before. The exact characters that remain depend on the order of deletion, which is why `simplify` normalises them.
5. ```python
   def runs_in_range(data, encode):
       return all(1 <= n <= 255 for _, n in encode(data))

   print(runs_in_range([0] * 256, rle_encode), runs_in_range([0] * 256, rle_encode_fixed))
   # False True
   ```
   The buggy encoder emits a run length of 0 (256 modulo 256), which breaks the invariant that every run is between 1 and 255. Invariants on the output often catch a bug before a round trip does, and point to it more directly.
6. ```python
   rng = random.Random(3)
   bad = 0
   for _ in range(1000):
       d = gen(rng)
       e = rle_encode_fixed(d)
       if rle_encode_fixed(rle_decode(e)) != e:
           bad += 1
   print(bad)
   # 0
   ```
   No counterexamples: re-encoding what was just decoded gives the same encoding. This is a second, independent property; a different bug (for example, inconsistent splitting of long runs) could pass the round trip yet fail this one.

</details>

## 13. Check yourself

1. What are the four parts of a mutation fuzzer?
2. Why does coverage feedback find bugs that blind random input does not?
3. When is a structure-aware generator better than a mutation fuzzer, and what does it cost?
4. What does minimising a crashing input achieve, and how is it done?
5. What is corpus minimisation, and why do it?
6. What is a property in property-based testing? Give an example.
7. Why must a harness catch only the expected exceptions?
8. Why is "the fuzzer found nothing" not proof that the code is safe?

<details>
<summary>Answers</summary>

1. A seed corpus, a mutator, an oracle that notices bugs (crash or sanitiser report) and feedback (coverage) that decides which inputs to keep.
2. It keeps inputs that reach new code, so the fuzzer can pass checks such as a magic number one stage at a time, while blind random input is rejected at the first check.
3. It reaches deep code quickly because it always satisfies the format, but someone must write and maintain it and it only explores what its author imagined. Mutation fuzzing needs no knowledge and finds surprises.
4. A smaller, simpler input that still triggers the same bug, easier to understand and to keep as a regression test. It is done by deleting chunks and simplifying bytes while the crash persists.
5. Reducing the saved corpus to the smallest set of inputs that still reaches the same coverage, so each round is faster and storage is small.
6. A statement that must hold for all inputs, for example "decoding what I encoded returns the original", checked on many generated inputs with a counterexample reported on failure.
7. Catching everything hides real bugs; catching only the documented rejection errors lets unexpected exceptions surface as findings.
8. Fuzzing explores a tiny part of the input space, so it can only show the presence of bugs; combine it with sanitisers, review, static analysis and safe languages.

</details>

[Back to Security](../README.md)
