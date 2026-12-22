# Memory-Safe Languages, Ownership and Sanitisers

**Prerequisites:** [Stack overflows and their defences](../memory-safety/01-stack-overflows-and-defences.md), [heap bugs and integer overflow](../memory-safety/02-heap-bugs-and-integer-overflow.md) (both helpful), [fuzzing and property-based testing](01-fuzzing-and-property-based-testing.md). **You will learn:** what Python, Java, Go and Rust each remove, how Rust's ownership and borrowing rules prevent use-after-free and data races at compile time (with a tiny working checker in Python), what always stays unsafe (`unsafe` blocks, FFI, `ctypes`, C extensions), how sanitisers such as ASan, UBSan, MSan and TSan work (with a simulated ASan), and how organisations plan a move to safer languages. Everything is **simulated** in plain Python; nothing here touches real software.

## 1. In plain words

The earlier lessons showed bugs that happen because a language trusts the programmer to stay in bounds and to track lifetimes. A **memory-safe language** takes that job away from the programmer: either the runtime checks every access while the program runs, or the compiler proves that unsafe accesses cannot happen before the program ever runs. Think of the difference between a library where a librarian checks every book you take out (run-time checks) and one whose layout makes it impossible to reach the wrong shelf (compile-time proof).

**Sanitisers** are the other side of the coin: where you must keep using C or C++, they instrument a test build so that the same mistakes produce an immediate, readable report instead of silent corruption.

## 2. What each language family removes

| Mechanism | Languages (examples) | Out-of-bounds access | Use-after-free and double free | Data races | Cost |
|-----------|----------------------|----------------------|--------------------------------|------------|------|
| Run-time checks and garbage collection | Python, Java, C#, Go, JavaScript | Exception or panic | Not possible (collector decides when to free) | Possible in Java, C#, Go and Python (logic races remain) | Runtime, memory, pauses |
| Ownership and borrowing, checked at compile time | Rust | Panic on indexing; checked | Rejected by the compiler | Rejected in safe code | Learning curve, longer compile |
| Reference counting plus checks | Swift | Trap | Mostly prevented; cycles can leak | Possible | Counting overhead |
| Manual | C, C++ | Undefined behaviour | Possible | Possible | None; the bugs are the price |

Notes: in Java and Python a data race is mostly a logic bug rather than a memory-corruption bug, while in Go a race on a multi-word value can in some cases break memory safety, so racy code is never harmless. Rust prevents data races (two threads touching the same data with at least one writing) in safe code, though not every concurrency bug, such as a deadlock. The `unsafe` escape hatches covered in section 5 apply to all of them.

A few quick checks in Python show the safe behaviour, and what safe still allows:

```python
import ctypes

data = [10, 20, 30]
try:
    data[3]
except IndexError:
    print("IndexError: no neighbour was touched")
# IndexError: no neighbour was touched
print(data[-1], data[1:99])           # negative indices and slices never raise: easy to misuse, but still in bounds
# 30 [20, 30]
print(2 ** 64 + 1)                    # Python integers never wrap
# 18446744073709551617

buf = ctypes.create_string_buffer(4)  # a C-style buffer, but accessed through a checked wrapper
try:
    buf[4]
except IndexError:
    print("ctypes indexing is checked")
# ctypes indexing is checked
```

Python's `ctypes` is the bridge to C. Plain indexing through it is checked, as above, but functions that take raw pointers and sizes (section 5) are not.

## 3. Rust: ownership and borrowing in prose

**Rust** gets memory safety without a garbage collector by moving the checks to compile time using **ownership** and **borrowing**:

- Every value has exactly one **owner**. When the owner goes out of scope the value is freed, once. That removes double free.
- Assigning or passing a value **moves** ownership; the old name can no longer be used. That removes use-after-move, the kind of stale-pointer bug behind use-after-free.
- You can **borrow** a reference, either many read-only (shared) references **or** exactly one mutable reference at a time, never both. That removes iterator invalidation and data races: nobody can change data while others are reading it.
- A reference cannot outlive the thing it points to (the compiler tracks **lifetimes**). That removes dangling pointers.

A pseudo-demonstration of what the Rust compiler rejects, shown for reading only (this is Rust, not Python, and is not run here):

```rust
let a = String::from("alice:pw=hunter2");
let b = a;                    // ownership MOVES to b
println!("{}", a);            // compile error: a was moved, it cannot be used

let r;
{
    let s = String::from("short-lived");
    r = &s;                   // borrow s...
}                             // ...s is freed here
println!("{}", r);            // compile error: r would outlive s (a dangling reference)

let mut v = vec![1, 2, 3];
let first = &v[0];            // shared borrow of v
v.push(4);                    // compile error: cannot borrow v as mutable while it is borrowed
println!("{}", first);
```

The first two programs are the Rust version of the use-after-free from the heap lesson; the third is the classic "pointer into a vector that gets reallocated" bug. They fail *to compile* instead of leaking data at run time. Indexing past the end of a `Vec` panics (stops the program cleanly) rather than corrupting memory. In debug builds, integer overflow also panics; in release builds the default is two's-complement wrapping unless you ask for checked or saturating arithmetic, so size calculations still deserve explicit checked operations.

## 4. A tiny ownership and borrow checker in Python

The compiler's rules are mechanical enough to model. The checker below reads a toy program (a list of statements) and reports errors the way Rust would reject them. It is a teaching model, not Rust: it tracks who owns a value, which borrows are active and in what mode, and checks each statement against those rules.

```python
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
```

Each rejected program is one of the bug classes from the heap lesson, caught **before** anything runs: `use after move` is the stale pointer, `double drop` is the double free, `dangling borrow` is the use-after-free, and the two borrow-mode errors are the rule that makes data races and iterator invalidation impossible in safe code. The accepted programs show that the rules are not "no sharing": any number of shared borrows is fine, and a mutable borrow is fine once it has been released (the `borrow ends then mutate` case). The real Rust compiler infers when a borrow ends from how the reference is last used; here the `release` statement says it explicitly to keep the model small.

## 5. What stays unsafe

Memory safety is a property of the **safe parts** of a program. Where a program leaves them, the guarantees stop.

- **`unsafe` blocks** in Rust (and the equivalent in other languages: `unsafe` in C#, `sun.misc.Unsafe`-style APIs in Java, the `unsafe` package in Go) let the programmer promise that code is safe where the compiler cannot prove it. A bug inside one can break the guarantees for the whole program. The point is that the unsafe part is small, marked and can be audited.
- **FFI** (foreign function interface): calling C libraries from any language trusts the C code. The safe language protects only its own code.
- **C extensions in Python**: the standard library module `ctypes` and compiled extension modules operate on raw memory. Passing a wrong pointer, a wrong size or a freed buffer to such code can corrupt memory or crash the whole Python interpreter, with no exception to catch. NumPy, many database drivers and the cryptography libraries are native code underneath, so the memory safety of "my Python app" depends in part on them.
- **Logic bugs, injection, authorisation mistakes, side channels and unsafe dependencies** remain in every language. A memory-safe program can still hand out the wrong data.

The checked part of `ctypes` looks like this; the unchecked part is described rather than run:

```python
arr = (ctypes.c_int * 3)(1, 2, 3)     # an array of three C ints
try:
    arr[3]
except IndexError:
    print("IndexError")
# IndexError
print(len(arr), arr[2])
# 3 3
```

Indexing the array object is checked. But `ctypes.memmove(dst, src, n)` or passing a pointer plus a length to a C function trusts `n` completely; Python cannot know whether `n` fits, and the result of a wrong value is a corrupted process, not an exception. The practical rule is to treat every FFI boundary like untrusted-input handling: validate sizes and lifetimes on the safe side before crossing.

## 6. Sanitisers: turning silent corruption into a report

**Sanitisers** are compiler options that add checks to a test build of C or C++ code (and some other languages). They trade speed and memory for detection, so they are used in testing and fuzzing, rarely in production.

| Sanitiser | Finds | How, in one line |
|-----------|-------|------------------|
| AddressSanitizer (ASan) | Out-of-bounds access on stack, heap and globals, use-after-free, double free, some leaks | Pads allocations with poisoned red zones, quarantines freed memory, and checks a shadow map on each access |
| UndefinedBehaviorSanitizer (UBSan) | Signed integer overflow, bad shifts, null dereference, misaligned access, and other undefined behaviour | Inserts checks at the operations where the language says the result is undefined |
| MemorySanitizer (MSan) | Reads of uninitialised memory | Tracks which bits have been written |
| ThreadSanitizer (TSan) | Data races | Tracks which accesses are ordered by synchronisation and reports unordered conflicting ones |

Availability and exact coverage vary by compiler and platform, so check your toolchain's documentation. They generally cannot be combined freely (ASan and MSan, for example, are separate builds), so teams run the test suite several times with different sanitisers.

### 6.1 A simulated AddressSanitizer

The idea behind ASan is **shadow memory**: for every byte of the program's memory a second table records whether it is safe to touch. Red zones around each allocation and freed blocks are marked "poisoned", and every load and store consults the table first. The simulation below also tracks "uninitialised" bytes, which is the MSan idea, in the same table:

```python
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
```

Each bug is reported at the very first bad access, with the kind of bug and the address, instead of at some later, unrelated crash. That is the real value of a sanitiser: it moves the failure to the cause. The cost is also visible: the shadow table doubles the bookkeeping, and every access pays for a check.

The same limits apply as in the heap lesson: this simulated ASan never reuses a freed block, which is the "quarantine" trick; a real ASan has a finite quarantine, so a use-after-free that happens long after the free can slip by.

### 6.2 UBSan and TSan, in miniature

UBSan inserts a check where a C operation would be undefined. Signed integer overflow is the commonest; we model it with a checked 32-bit signed add:

```python
I32_MIN, I32_MAX = -2**31, 2**31 - 1

def add_i32(a, b):
    r = a + b
    if not I32_MIN <= r <= I32_MAX:
        raise Sanitiser(f"signed integer overflow: {a} + {b} cannot be represented in 32 bits")
    return r

print(add_i32(1, 2))
# 3
try:
    add_i32(I32_MAX, 1)
except Sanitiser as e:
    print(e)
# signed integer overflow: 2147483647 + 1 cannot be represented in 32 bits
```

TSan looks for **data races**: two threads touching the same variable without ordering, at least one writing. The classic race is `counter += 1`, which is really three steps (load, add, store). Two threads running it can interleave badly. We enumerate every interleaving of two threads that each do `load` then `store` of `shared + 1`:

```python
from itertools import permutations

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
print(len(schedules), {k: len(v) for k, v in sorted(outcomes.items())})
# 6 {1: 4, 2: 2}
print(outcomes[1], outcomes[2])
# ['ABAB', 'ABBA', 'BAAB', 'BABA'] ['AABB', 'BBAA']
```

There are six ways to interleave the two threads' steps. Only two of them (one thread fully before the other) give the correct total of 2; the other four lose an update and leave 1. A test that runs the program a few times may easily see only the good orders, which is why races are notoriously intermittent and why a tool that reasons about *possible* orders (TSan) beats testing alone. The fix is to make the read-modify-write one atomic step, for example with a lock, and then only the two good schedules remain.

## 7. Migration roadmaps and hardware ideas

Rewriting everything in a safe language is rarely practical, so roadmaps are gradual. Several government agencies and large vendors have published guidance encouraging memory-safe languages for new code and a plan for the riskiest existing components; read the current text from the source, as recommendations evolve. A realistic plan has these steps:

1. **Stop adding new unsafe code where a safe option exists**: write new components, especially parsers and network-facing code, in Rust, Go, Java, C# or Swift (whichever fits the platform).
2. **Rank the existing code by exposure**: code that parses untrusted input and runs with high privilege goes first.
3. **Wrap, then replace**: put a narrow, well-tested interface around old C or C++ code and replace the inside piece by piece, rather than a big-bang rewrite.
4. **Keep the old code hardened while it lives**: compile with canaries, NX and ASLR, run sanitiser-backed tests, fuzz it continuously and sandbox it.
5. **Audit the unsafe edges**: list every `unsafe` block, FFI call and native dependency, and review those with extra care.
6. **Measure**: track memory-safety bugs found per release, and the share of new code in safe languages, to see whether the plan works.

**Hardware ideas** attack the same problem below the language. Experimental **capability architectures** such as CHERI attach bounds and permissions to pointers so that hardware itself refuses an out-of-bounds or forged access; prototypes exist and research results are promising, but at the time of writing they are not in mainstream general-purpose processors, so treat them as an area to watch rather than something to rely on. Some mainstream processors offer **memory tagging** (tagging memory and pointers and comparing them on access, which catches many use-after-free and overflow bugs probabilistically) and **pointer authentication**; support and coverage differ by vendor and operating system, so check what your own platform provides.

## 8. What changes in real systems

- **Language choice is a security decision.** For code that parses untrusted data, a safe language is often the cheapest security control.
- **Unsafe code is concentrated and reviewed.** Projects that use `unsafe` track and review it separately, and prefer well-tested libraries over hand-written unsafe code.
- **Sanitisers run in CI and in fuzzing.** The standard recipe is: build with ASan and UBSan, fuzz, keep every crashing input as a regression test.
- **Mixed systems are the norm.** A Python service calling C libraries, or a Rust service with C dependencies, has a safe core and an unsafe perimeter. Defence in depth (sandboxing, least privilege, mitigations) still applies to the perimeter.
- **Safe languages move bugs, they do not remove them all.** Google reported that the memory-safety share of Android vulnerabilities fell from 76% in 2019 to 24% in 2024 as new development moved to memory-safe languages. The other classes (logic, authorisation and dependency bugs) remain, so keep the other controls: input validation, review and [supply-chain hygiene](../secrets-and-supply-chain/01-secrets-dependencies-and-hardening.md).

## 9. Common mistakes

- Believing a memory-safe language makes the application secure: injection, authorisation bugs, secrets in code and unsafe dependencies are unaffected.
- Forgetting that `unsafe`, FFI, `ctypes` and C extensions bring unsafe behaviour back, and not reviewing them.
- Using sanitisers only on happy-path tests, so the error paths never run under them.
- Running ASan in production without understanding its overhead and its effect on attack surface; it is built for testing.
- Treating "it compiles in Rust" as "it is correct": ownership prevents memory errors, not logic errors, deadlocks or wrong arithmetic.
- Using unchecked integer arithmetic for sizes in a safe language, then passing the result to a native library.
- Starting a rewrite with the safest, least-exposed code instead of the parsers and network-facing code.
- Assuming hardware features exist or are enabled on your platform without checking.

## 10. Two real-world examples

Both are illustrative scenarios, not reports of specific incidents.

**Example 1: A parser rewritten behind an interface.** A product uses a C library to read a complex document format. Fuzzing with sanitisers keeps finding new memory bugs, each fixed and each followed by another. The team puts a narrow interface around the parser (bytes in, a simple data structure out), runs it in a low-privilege child process, and writes a new parser in a memory-safe language behind the same interface. For a period both run and their outputs are compared; the old one is removed once the results match. The migration is incremental, the interface is the safety net, and the sandboxed process limits damage if an old bug is exploited in the meantime.

**Example 2: A race that only appears under load.** A service in a memory-safe language keeps a request counter that two worker threads update with a read-modify-write. Tests pass because they run one request at a time. In production under load, the counter sometimes lags and a rate limiter based on it lets too many requests through. No memory is corrupted, so the language did not prevent the bug, but a thread sanitiser or a lock (or an atomic counter) would have. The lesson is that safety from memory errors and safety from races are different guarantees, and that tools which explore possible interleavings find what ordinary tests miss.

## 11. Practice

1. Add a program to the checker where a mutable borrow is released and the value is then moved. Does it pass? Then change it so the mutable borrow is still active at the move.
2. Write a program with two shared borrows followed by a mutable borrow, then a direct `use`. Which errors does the checker report, and why is only one reported?
3. In the simulated ASan, allocate 6 bytes, write all 6 and then read one byte past the end. What is reported?
4. Show that `add_i32` accepts the two limits (`I32_MIN + 0` and `I32_MAX + 0`) and rejects one step below the minimum.
5. Restrict the thread interleavings so each thread's load and store are one atomic step (as a lock would make them). Which schedules remain and what is the only outcome?
6. In section 2 only the checked parts of `ctypes` were run. List three safe-looking things in a Python program that still depend on unsafe native code, and say what you would do about each.

<details>
<summary>Solutions</summary>

1. ```python
   p1 = [("let", "v"), ("borrow", "v", "m", "mut"), ("release", "m"), ("move", "v", "w"), ("use", "w")]
   print(check(p1))
   # []
   p2 = [("let", "v"), ("borrow", "v", "m", "mut"), ("move", "v", "w")]
   print(check(p2))
   # [(3, 'cannot move v while it is borrowed')]
   ```
   Once the borrow has ended the owner is free to move; while it is still active, moving the value would leave the borrow pointing at the old owner, which is exactly the dangling reference the rules exist to prevent.
2. ```python
   p3 = [("let", "a"), ("borrow", "a", "r1", "shared"), ("borrow", "a", "r2", "shared"),
         ("borrow", "a", "m", "mut"), ("use", "a")]
   print(check(p3))
   # [(4, 'cannot borrow a as mutable: already borrowed (shared)')]
   ```
   The mutable borrow is rejected at line 4. The direct `use` on line 5 is accepted because the rejected borrow was never recorded, so only shared borrows exist and reading is allowed. Real compilers can report several errors; this toy stops one step at a time to keep its state simple.
3. ```python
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
4. ```python
   print(add_i32(I32_MIN, 0), add_i32(I32_MAX, 0))
   # -2147483648 2147483647
   try:
       add_i32(I32_MIN, -1)
   except Sanitiser as e:
       print(e)
   # signed integer overflow: -2147483648 + -1 cannot be represented in 32 bits
   ```
   Both limits are representable, and one step below the minimum is not. Boundary tests like this are how UBSan-style checks are validated.
5. ```python
   atomic = [s for s in schedules if "".join(s) in ("AABB", "BBAA")]
   print(["".join(s) for s in atomic], {run_schedule(s) for s in atomic})
   # ['AABB', 'BBAA'] {2}
   ```
   With the pair of steps made indivisible, only the two orders where one thread finishes before the other remain, and every one of them ends with 2. A lock or an atomic increment gives exactly that guarantee.
6. Three examples: (a) `numpy` or `pandas`, which are native code, so keep them updated and validate shapes and sizes before passing untrusted data; (b) database or cryptography drivers with C extensions, so use maintained packages from trusted sources and pin versions; (c) a call to a shared C library through `ctypes`, so validate lengths and lifetimes on the Python side and keep that code small and reviewed. In all three the Python code is safe but the native layer is not, so supply-chain hygiene and fuzzing of the boundary matter.

</details>

## 12. Check yourself

1. What does a memory-safe language remove, and how do garbage-collected languages differ from Rust in how they do it?
2. What do Rust's ownership and borrowing rules prevent?
3. Why can Rust's `&mut` rule (one mutable reference or many shared ones, never both) prevent data races?
4. What stays unsafe even in Rust or Python?
5. What does AddressSanitizer detect, and how does shadow memory help?
6. Why are sanitisers used in testing but not usually in production?
7. Why is a data race hard to find by testing, and what does TSan do differently?
8. Why are migration roadmaps gradual, and what is the role of hardware ideas such as CHERI?

<details>
<summary>Answers</summary>

1. It removes out-of-bounds access, use-after-free and double free in safe code. Garbage-collected languages check at run time and free memory automatically (costing runtime, memory and pauses); Rust proves the same at compile time using ownership and borrowing, with no collector.
2. Double free (one owner, freed once), use after move or free (a moved or dropped value cannot be used), dangling references (a borrow cannot outlive its owner) and data races in safe code (no mutable access while others are reading).
3. A data race needs two threads touching the same data with at least one writing; the rule forbids a mutable reference while any other reference exists, so those two situations cannot arise in safe code.
4. `unsafe` blocks, FFI calls into C, C extensions and `ctypes`, plus logic bugs, injection, side channels and unsafe dependencies.
5. It finds out-of-bounds access, use-after-free, double free and some leaks. Shadow memory keeps a state per byte (poisoned red zone, freed, addressable), and each access is checked against it, so the first bad access is reported with its cause.
6. They add noticeable time and memory overhead and change behaviour, which suits tests and fuzzing, not production latency and capacity.
7. Races depend on the exact interleaving, which tests rarely hit; TSan tracks which accesses are ordered by synchronisation and reports any unordered conflicting pair, whether or not it caused wrong output this time.
8. Rewriting everything is rarely practical, so teams write new code in safe languages, wrap and replace the riskiest old components and harden the rest. Hardware ideas such as CHERI and memory tagging aim to catch the same bugs below the language, but availability varies, so treat them as a supplement.

</details>

[Back to Security](../README.md)
