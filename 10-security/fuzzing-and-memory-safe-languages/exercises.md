# Fuzzing, Sanitisers and Memory-Safe Languages: Exercises

These problems go with the [Fuzzing, Sanitisers and Memory-Safe Languages lesson](README.md). Try each one before opening its solution.

## Problems

### Fuzzing and Property-Based Testing

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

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

# b'abc'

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

# (277, b'REC\xdd\xfa\x03acC\xf2\x03ac')
# [364, 277, 137, 154, 796]

res = [fuzz(s)[0] for s in range(50)]
# 5 154 1638

# (None, None)
# 16777216 5.960464477539063e-08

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

def fuzz_structured(seed, budget=200_000):
    rng = random.Random(seed)
    for runs in range(1, budget + 1):
        data = b"REC" + bytes(rng.randrange(256) for _ in range(rng.randrange(1, 14)))
        try:
            parse_record(data, set())
        except Crash:
            return runs, data
    return None, None

# [6, 6, 3, 3, 8]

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
# 580 17 b'RECbsCbs\x03a\x03a\x03abbs'
small = minimise(found)
# 13 b'RECbs\x03a\x03a\x03abb'
# b'RECAAAAAAAAAA'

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
# 24 265
kept, tags = minimise_corpus(corpus)
# 4 36 ['bad-magic', 'crash', 'len<=8', 'len>8', 'magic-ok', 'payload<=8', 'payload>8']
for k in kept:
    print(k)
# b'RG\x03abc'
# b'REC\x03abc'
# b'REC\xa6\xe4C\x03c'
# b'REC\xfbaC\x03ac\xe4cC\x03ac'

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
# 10 [(2, 300)]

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
# [(2, 256)]
# False True True

def rle_encode_fixed(data):
    out = []
    for value, group in groupby(data):
        n = len(list(group))
        while n > 255:
            out.append((value, 255)); n -= 255
        out.append((value, n))
    return out

# None
# [(5, 255), (5, 45)]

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

# ('rate', 10)
# (4, b'rate=0', 'ZeroDivisionError')
# [25, 4, 12, 12, 91]
```

</details>

1. Run the guided fuzzer with seeds 5 to 9. How variable is the execution count, and why?
2. Fix the parser by rejecting any length byte above 8 (return `None` and record the tag `"rejected-len"`) and run the same guided fuzzer for 20,000 executions on seeds 0 to 4. What does that tell you, and what does it not?
3. Compute the chance that a random input of 1 to 15 bytes starts with `REC`, ignoring length, and say why the blind fuzzer fails.
4. Minimise the bloated crashing input `b"REC" + bytes([200]) + b"x" * 5 + b"junk-junk" + b"!" * 30` and then simplify it.
5. Find a second property that `rle_encode` violates (not the round trip). Write it and test `[0] * 256` against both the buggy and the fixed encoder.
6. Show that `rle_encode_fixed` is **idempotent through a round trip**: `encode(decode(encode(x))) == encode(x)` for 1,000 generated inputs.

<details>
<summary>Solutions</summary>

1. ```python no-run
   print([fuzz(s)[0] for s in range(5, 10)])
   # [50, 37, 626, 19, 1129]
   ```
   The counts range from 19 to 1129. Fuzzing is a random search, so the time to the first crash varies widely from run to run; results are best reported as a distribution over many seeds (or many hours), not a single number.
2. ```python no-run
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
3. ```python no-run
   print(256 ** 3, 1 / 256 ** 3)
   # 16777216 5.960464477539063e-08
   ```
   Each of the first three bytes must hit one value out of 256, so roughly one input in 16.7 million has the right magic (and a one-byte input cannot have it at all). With 20,000 attempts the expected number of valid magics is far below one, so the blind fuzzer never reaches the length logic.
4. ```python no-run
   bloated = b"REC" + bytes([200]) + b"x" * 5 + b"junk-junk" + b"!" * 30
   print(crashes(bloated), len(bloated))
   # True 48
   m = minimise(bloated)
   print(len(m), m, simplify(m))
   # 13 b'RECjunk!!!!!!' b'RECAAAAAAAAAA'
   ```
   From 48 bytes to 13: the magic, the length byte and nine payload bytes, the same minimum as before. The exact characters that remain depend on the order of deletion, which is why `simplify` normalises them.
5. ```python no-run
   def runs_in_range(data, encode):
       return all(1 <= n <= 255 for _, n in encode(data))

   print(runs_in_range([0] * 256, rle_encode), runs_in_range([0] * 256, rle_encode_fixed))
   # False True
   ```
   The buggy encoder emits a run length of 0 (256 modulo 256), which breaks the invariant that every run is between 1 and 255. Invariants on the output often catch a bug before a round trip does, and point to it more directly.
6. ```python no-run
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

### Memory-Safe Languages, Ownership and Sanitisers

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import ctypes
from itertools import permutations

data = [10, 20, 30]
try:
    data[3]
except IndexError:
    print("IndexError: no neighbour was touched")
# IndexError: no neighbour was touched
# 30 [20, 30]
# 18446744073709551617

buf = ctypes.create_string_buffer(4)  # a C-style buffer, but accessed through a checked wrapper
try:
    buf[4]
except IndexError:
    print("ctypes indexing is checked")
# ctypes indexing is checked

def check(program):
    """A toy ownership and borrow checker. Statements (all strings are variable names):
      ("let", x)               x owns a new value
      ("move", x, y)           ownership moves from x to y
      ("borrow", x, r, mode)   r borrows x; mode is "shared" or "mut"
      ("use", x)               read or write x directly
      ("use_ref", r)           use through the borrow r
      ("release", r)           the borrow r ends
      ("drop", x)              x goes out of scope; its value is freed
    Returns a list of (line number, message). An empty list means the program is accepted."""
    owner_alive = {}          # variable -> True while it owns a value
    borrows = {}              # borrow name -> (owner, mode)
    errors = []
    def active(x):
        return [(r, m) for r, (o, m) in borrows.items() if o == x]
    for n, stmt in enumerate(program, 1):
        op = stmt[0]
        if op == "let":
            owner_alive[stmt[1]] = True
        elif op == "move":
            _, x, y = stmt
            if not owner_alive.get(x):
                errors.append((n, f"cannot move {x}: it no longer owns a value"))
            elif active(x):
                errors.append((n, f"cannot move {x} while it is borrowed"))
            else:
                owner_alive[x] = False
                owner_alive[y] = True
        elif op == "borrow":
            _, x, r, mode = stmt
            if not owner_alive.get(x):
                errors.append((n, f"cannot borrow {x}: it no longer owns a value"))
                continue
            current = active(x)
            if mode == "mut" and current:
                errors.append((n, f"cannot borrow {x} as mutable: already borrowed ({current[0][1]})"))
            elif mode == "shared" and any(m == "mut" for _, m in current):
                errors.append((n, f"cannot borrow {x} as shared: already mutably borrowed"))
            else:
                borrows[r] = (x, mode)
        elif op == "use":
            x = stmt[1]
            if not owner_alive.get(x):
                errors.append((n, f"use of {x} after it was moved or dropped"))
            elif any(m == "mut" for _, m in active(x)):
                errors.append((n, f"cannot use {x} while it is mutably borrowed"))
        elif op == "use_ref":
            r = stmt[1]
            if r not in borrows:
                errors.append((n, f"borrow {r} is not valid here"))
        elif op == "release":
            borrows.pop(stmt[1], None)
        elif op == "drop":
            x = stmt[1]
            if not owner_alive.get(x):
                errors.append((n, f"cannot drop {x}: nothing to free (double free)"))
            elif active(x):
                errors.append((n, f"{x} dropped while borrowed: {active(x)[0][0]} would dangle"))
            else:
                owner_alive[x] = False
    return errors

programs = {
 "fine: move then use new owner": [("let","a"),("move","a","b"),("use","b"),("drop","b")],
 "use after move": [("let","a"),("move","a","b"),("use","a")],
 "double drop": [("let","a"),("drop","a"),("drop","a")],
 "dangling borrow": [("let","s"),("borrow","s","r","shared"),("drop","s"),("use_ref","r")],
 "two mutable borrows": [("let","v"),("borrow","v","m1","mut"),("borrow","v","m2","mut")],
 "shared then mutable": [("let","v"),("borrow","v","r","shared"),("borrow","v","m","mut")],
 "many shared are fine": [("let","v"),("borrow","v","r1","shared"),("borrow","v","r2","shared"),("use_ref","r1"),("use","v")],
 "borrow ends then mutate": [("let","v"),("borrow","v","m","mut"),("use_ref","m"),("release","m"),("use","v"),("drop","v")],
 "use while mut borrowed": [("let","v"),("borrow","v","m","mut"),("use","v")],
}
for name, prog in programs.items():
    errs = check(prog)
    print(f"{name}: {'accepted' if not errs else errs}")
# fine: move then use new owner: accepted
# use after move: [(3, 'use of a after it was moved or dropped')]
# double drop: [(3, 'cannot drop a: nothing to free (double free)')]
# dangling borrow: [(3, 's dropped while borrowed: r would dangle')]
# two mutable borrows: [(3, 'cannot borrow v as mutable: already borrowed (mut)')]
# shared then mutable: [(3, 'cannot borrow v as mutable: already borrowed (shared)')]
# many shared are fine: accepted
# borrow ends then mutate: accepted
# use while mut borrowed: [(3, 'cannot use v while it is mutably borrowed')]

arr = (ctypes.c_int * 3)(1, 2, 3)     # an array of three C ints
try:
    arr[3]
except IndexError:
    print("IndexError")
# IndexError
# 3 3

class Sanitiser(Exception):
    pass

class SanitisedHeap:
    """Shadow memory: one state per byte. 'u' = uninitialised, 'i' = initialised, 'r' = red zone, 'f' = freed."""
    REDZONE = 4
    def __init__(self, size=128):
        self.mem = bytearray(size)
        self.shadow = ["r"] * size
        self.top = 0
        self.blocks = {}
    def malloc(self, n):
        start = self.top + self.REDZONE
        for i in range(start, start + n):
            self.shadow[i] = "u"
        self.blocks[start] = n
        self.top = start + n
        return start
    def free(self, ptr):
        if ptr not in self.blocks:
            raise Sanitiser("attempting double-free or invalid free")
        n = self.blocks.pop(ptr)
        for i in range(ptr, ptr + n):
            self.shadow[i] = "f"
            self.mem[i] = 0
    def _check(self, addr, kind):
        s = self.shadow[addr]
        if s == "r":
            raise Sanitiser(f"heap-buffer-overflow on {kind} at {addr}")
        if s == "f":
            raise Sanitiser(f"heap-use-after-free on {kind} at {addr}")
        return s
    def store(self, addr, byte):
        self._check(addr, "write")
        self.mem[addr] = byte
        self.shadow[addr] = "i"
    def load(self, addr):
        s = self._check(addr, "read")
        if s == "u":
            raise Sanitiser(f"use-of-uninitialised-value at {addr}")
        return self.mem[addr]

def run(label, steps):
    h = SanitisedHeap()
    try:
        steps(h)
        print(label, "-> no report")
    except Sanitiser as e:
        print(label, "->", e)

def ok(h):
    p = h.malloc(4)
    for i in range(4):
        h.store(p + i, 65 + i)
    print(bytes(h.load(p + i) for i in range(4)))
    h.free(p)

def overflow(h):
    p = h.malloc(4)
    for i in range(5):
        h.store(p + i, 1)              # the fifth write is one byte too many

def uaf(h):
    p = h.malloc(4); h.store(p, 1); h.free(p); h.load(p)

def dfree(h):
    p = h.malloc(4); h.free(p); h.free(p)

def uninit(h):
    p = h.malloc(4); h.load(p)

def underflow(h):
    p = h.malloc(4); h.store(p - 1, 9)

for label, steps in [("ok", ok), ("overflow", overflow), ("use after free", uaf),
                     ("double free", dfree), ("uninitialised read", uninit), ("underflow", underflow)]:
    run(label, steps)
# b'ABCD'
# ok -> no report
# overflow -> heap-buffer-overflow on write at 8
# use after free -> heap-use-after-free on read at 4
# double free -> attempting double-free or invalid free
# uninitialised read -> use-of-uninitialised-value at 4
# underflow -> heap-buffer-overflow on write at 3

I32_MIN, I32_MAX = -2**31, 2**31 - 1

def add_i32(a, b):
    r = a + b
    if not I32_MIN <= r <= I32_MAX:
        raise Sanitiser(f"signed integer overflow: {a} + {b} cannot be represented in 32 bits")
    return r

# 3
try:
    add_i32(I32_MAX, 1)
except Sanitiser as e:
    print(e)
# signed integer overflow: 2147483647 + 1 cannot be represented in 32 bits

def run_schedule(schedule):
    shared = 0
    local = {"A": None, "B": None}
    pc = {"A": 0, "B": 0}
    for t in schedule:
        if pc[t] == 0:
            local[t] = shared; pc[t] = 1           # load
        else:
            shared = local[t] + 1; pc[t] = 2       # store the incremented value
    return shared

schedules = sorted(set(permutations("AABB")))
outcomes = {}
for s in schedules:
    outcomes.setdefault(run_schedule(s), []).append("".join(s))
# 6 {1: 4, 2: 2}
# ['ABAB', 'ABBA', 'BAAB', 'BABA'] ['AABB', 'BBAA']
```

</details>

1. Add a program to the checker where a mutable borrow is released and the value is then moved. Does it pass? Then change it so the mutable borrow is still active at the move.
2. Write a program with two shared borrows followed by a mutable borrow, then a direct `use`. Which errors does the checker report, and why is only one reported?
3. In the simulated ASan, allocate 6 bytes, write all 6 and then read one byte past the end. What is reported?
4. Show that `add_i32` accepts the two limits (`I32_MIN + 0` and `I32_MAX + 0`) and rejects one step below the minimum.
5. Restrict the thread interleavings so each thread's load and store are one atomic step (as a lock would make them). Which schedules remain and what is the only outcome?
6. In section 2 only the checked parts of `ctypes` were run. List three safe-looking things in a Python program that still depend on unsafe native code, and say what you would do about each.

<details>
<summary>Solutions</summary>

1. ```python no-run
   p1 = [("let", "v"), ("borrow", "v", "m", "mut"), ("release", "m"), ("move", "v", "w"), ("use", "w")]
   print(check(p1))
   # []
   p2 = [("let", "v"), ("borrow", "v", "m", "mut"), ("move", "v", "w")]
   print(check(p2))
   # [(3, 'cannot move v while it is borrowed')]
   ```
   Once the borrow has ended the owner is free to move; while it is still active, moving the value would leave the borrow pointing at the old owner, which is exactly the dangling reference the rules exist to prevent.
2. ```python no-run
   p3 = [("let", "a"), ("borrow", "a", "r1", "shared"), ("borrow", "a", "r2", "shared"),
         ("borrow", "a", "m", "mut"), ("use", "a")]
   print(check(p3))
   # [(4, 'cannot borrow a as mutable: already borrowed (shared)')]
   ```
   The mutable borrow is rejected at line 4. The direct `use` on line 5 is accepted because the rejected borrow was never recorded, so only shared borrows exist and reading is allowed. Real compilers can report several errors; this toy stops one step at a time to keep its state simple.
3. ```python no-run
   h = SanitisedHeap()
   p = h.malloc(6)
   for i in range(6):
       h.store(p + i, 1)
   try:
       h.load(p + 6)
   except Sanitiser as e:
       print(e)
   # heap-buffer-overflow on read at 10
   ```
   The block occupies addresses 4 to 9; address 10 is the red zone after it, so even a one-byte over-read is reported. This is how sanitisers catch out-of-bounds reads that would silently leak data in a normal build.
4. ```python no-run
   print(add_i32(I32_MIN, 0), add_i32(I32_MAX, 0))
   # -2147483648 2147483647
   try:
       add_i32(I32_MIN, -1)
   except Sanitiser as e:
       print(e)
   # signed integer overflow: -2147483648 + -1 cannot be represented in 32 bits
   ```
   Both limits are representable, and one step below the minimum is not. Boundary tests like this are how UBSan-style checks are validated.
5. ```python no-run
   atomic = [s for s in schedules if "".join(s) in ("AABB", "BBAA")]
   print(["".join(s) for s in atomic], {run_schedule(s) for s in atomic})
   # ['AABB', 'BBAA'] {2}
   ```
   With the pair of steps made indivisible, only the two orders where one thread finishes before the other remain, and every one of them ends with 2. A lock or an atomic increment gives exactly that guarantee.
6. Three examples: (a) `numpy` or `pandas`, which are native code, so keep them updated and validate shapes and sizes before passing untrusted data; (b) database or cryptography drivers with C extensions, so use maintained packages from trusted sources and pin versions; (c) a call to a shared C library through `ctypes`, so validate lengths and lifetimes on the Python side and keep that code small and reviewed. In all three the Python code is safe but the native layer is not, so supply-chain hygiene and fuzzing of the boundary matter.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Fuzzing and Property-Based Testing](01-fuzzing-and-property-based-testing.md) · [Memory-Safe Languages, Ownership and Sanitisers](02-memory-safe-languages-and-sanitisers.md)
