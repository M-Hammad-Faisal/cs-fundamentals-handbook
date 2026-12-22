# Memory Safety, Side Channels and Zero Trust

**Prerequisites:** [Threat modeling](../threat-modeling/README.md), [stack, heap and memory](../../00-foundations/computer-basics/memory-stack-heap.md) and [a tiny CPU: assembly and pipelining](../../00-foundations/computer-architecture/02-a-tiny-cpu-assembly-and-pipelining.md). **You will learn:** why writing past the end of a buffer can hand control to an attacker, how canaries, bounds checks, non-executable memory and ASLR make that harder, how use-after-free and integer overflow work, what memory-safe languages remove, how fuzzing finds these bugs, how a timing difference can leak a secret, and what "zero trust" means in practice. Everything dangerous is **simulated** with a `bytearray` standing in for memory; nothing here touches real software.

## 1. In plain words

Picture a row of numbered mailboxes. You are allowed to put a letter in boxes 1 to 8. A careless clerk puts a nine-page document through the slot and the ninth page lands in box 9, which belongs to someone else. Nobody checked. That is a **buffer overflow**: a program writes more data into a fixed-size area than it can hold, and the extra bytes overwrite whatever sits next to it.

In languages such as **C and C++** the program is trusted to stay inside its boxes: an array has no hidden length check, and the language lets you hold a pointer to memory that was already given back. These are **memory-unsafe** languages. Their speed and control made them the foundation of operating systems, browsers and databases, but a single slip becomes a security hole, because the neighbouring memory may hold a **return address** (where the CPU goes next) or a secret.

In **memory-safe** languages (Python, Java, Go, C#, Swift and Rust, among others) the language itself checks every access, or the compiler proves it is fine. Overflowing a Python list raises `IndexError`; it never silently corrupts a neighbour. Several large vendors have reported that a large share of the serious vulnerabilities they fix each year are memory-safety bugs in C and C++ code. The exact percentage differs by vendor and year, so treat any single number with care, but the pattern is consistent and is why governments and vendors now publish roadmaps for moving to memory-safe languages.

Two other ideas complete the lesson:

- A **side channel** leaks a secret not through the program's output but through how it behaves: how long it takes, or what it leaves in a cache. The letter is sealed, yet you can tell what is inside by how long the clerk took to open it.
- **Zero trust** is the habit of not trusting a request because of *where* it came from (the office network, say), and checking who, what device and what for on every request.

## 2. What goes wrong, in one table

| Bug | Everyday picture | What the attacker gains | Memory-safe language |
|-----|------------------|--------------------------|----------------------|
| Buffer overflow | Document too big for its mailbox | Overwrite neighbours: saved values, return address | Bounds check raises an error |
| Use-after-free | Using a locker after handing back the key | Read or write data now owned by someone else | Garbage collector or ownership rules prevent it |
| Double free | Handing back the same key twice, so two people get it | Two owners of one block | Not possible to express |
| Integer overflow | A car odometer rolling past 999999 to 000000 | A "too small" size passes a check, then too much is written | Python ints never wrap; Rust checks in debug builds and defines wrapping explicitly |
| Format string | Letting a caller choose the template of a form letter | Read or write memory through `%x` and `%n` | Formatting APIs take data, not templates |
| Side channel | Guessing contents from how long opening took | Recover keys or secrets | Not removed by the language (see section 9) |

The last row matters: memory safety removes whole classes of bugs, but not logic bugs, not injection (see [common web vulnerabilities](../web-vulnerabilities/01-owasp-top-ten-in-python.md)) and not side channels.

## 3. A simulated stack frame and a buffer overflow

When a function runs, the CPU keeps its local variables, a saved value from the caller and the **return address** in one **stack frame** (see [stack, heap and memory](../../00-foundations/computer-basics/memory-stack-heap.md)). On the usual layout they sit side by side, and the buffer is at the lower address, so writing past its end walks *towards* the saved value and the return address.

```text
low address  [ buf (8 bytes) | saved value (4) | return address (4) ]  high address
              ^ the copy starts here and runs upwards ------------->
```

We model that with a `bytearray`. The "return address" is an index into a small function table, which is enough to show control flow changing:

```python
import random
import hmac
import struct
from dataclasses import dataclass
from itertools import groupby

BUF_LEN = 8
FUNCTIONS = {0: "return_to_caller", 1: "show_menu", 2: "grant_admin"}

class Segfault(Exception):
    pass

class StackSmashing(Exception):
    pass

class Frame:
    """One simulated stack frame inside a bytearray.
    No canary:  [ buf 0..8 | saved 8..12 | ret 12..16 ]
    Canary:     [ buf 0..8 | canary 8..12 | saved 12..16 | ret 16..20 ]
    """
    def __init__(self, canary=None, ret=1):
        self.canary = canary
        self.saved_at = 8 if canary is None else 12
        self.ret_at = self.saved_at + 4
        self.mem = bytearray(self.ret_at + 4)
        if canary is not None:
            self.mem[8:12] = canary.to_bytes(4, "little")
        self.mem[self.saved_at:self.saved_at + 4] = (0xCAFE).to_bytes(4, "little")
        self.mem[self.ret_at:self.ret_at + 4] = ret.to_bytes(4, "little")

    def saved(self):
        return int.from_bytes(self.mem[self.saved_at:self.saved_at + 4], "little")

    def ret(self):
        return int.from_bytes(self.mem[self.ret_at:self.ret_at + 4], "little")

    def leave(self, table=FUNCTIONS):
        """Function epilogue: check the canary (if any), then 'jump' to the return value."""
        if self.canary is not None:
            if int.from_bytes(self.mem[8:12], "little") != self.canary:
                raise StackSmashing("canary changed: abort before returning")
        if self.ret() not in table:
            raise Segfault(f"jump to unmapped address {self.ret():#x}")
        return table[self.ret()]

def unsafe_copy(mem, dst, data, stop_at_nul=True):
    """strcpy / memcpy style: trusts the data, never asks how big the destination is.
    (A real strcpy also writes a final NUL byte; we leave it out to keep the arithmetic simple.)"""
    for i, byte in enumerate(data):
        if stop_at_nul and byte == 0:
            break
        if dst + i >= len(mem):
            raise Segfault("write past the end of mapped memory")
        mem[dst + i] = byte
    return mem

f = Frame()
unsafe_copy(f.mem, 0, b"hello\x00")
print(bytes(f.mem[:6]), hex(f.saved()), f.leave())
# b'hello\x00' 0xcafe show_menu
```

The normal case works: `hello` fits, the saved value is still `0xcafe` and the function returns to `show_menu`. Now an input longer than the buffer. We send 12 filler bytes (8 for the buffer, 4 for the saved value) and one more byte that lands on the low byte of the return value:

```python
f = Frame()
payload = b"A" * 12 + b"\x02"
unsafe_copy(f.mem, 0, payload)
print(hex(f.saved()), f.ret(), f.leave())
# 0x41414141 2 grant_admin
print(f.mem.hex(" "))
# 41 41 41 41 41 41 41 41 41 41 41 41 02 00 00 00
```

Nothing raised an error. The copy ran through the buffer, trampled the saved value (now `0x41414141`, four letter `A`s) and rewrote the return value from 1 to 2, so the function "returned" into `grant_admin`, a function it was never supposed to reach. In a real program the return address points at machine code, and an attacker who controls it can redirect execution. That is the essence of a **stack-smashing** attack. (The payload stops at one byte after the filler because `strcpy` stops at the first NUL byte and the remaining bytes of the value were already zero. Real attackers must work around that kind of limit, but the limit is a nuisance for them, not a defence.)

The root cause is a single missing check: **the copy never asked how big the destination was**. C functions such as `strcpy`, `gets` and `sprintf` have this flaw by design, which is why they are banned in most modern coding standards.

## 4. Defences, one at a time

### 4.1 Bounds checking (fix the bug)

The only defence that removes the bug is to check the size before copying:

```python
def safe_copy(mem, dst, data, limit):
    if len(data) + 1 > limit:                      # +1 for the terminating NUL
        raise ValueError(f"input of {len(data)} bytes does not fit in {limit}")
    mem[dst:dst + len(data)] = data
    mem[dst + len(data)] = 0
    return mem

f = Frame()
try:
    safe_copy(f.mem, 0, payload, BUF_LEN)
except ValueError as e:
    print("rejected:", e)
# rejected: input of 13 bytes does not fit in 8
print(hex(f.saved()), f.leave())
# 0xcafe show_menu
```

The frame is untouched. Memory-safe languages perform this check for you on every index; in C you must remember it every time, in every function, forever.

### 4.2 Stack canaries (detect the damage)

A **canary** (named after the bird taken into mines to detect gas) is a random value the compiler places between the buffer and the saved data. Before returning, the function checks that the canary is unchanged. A linear overflow cannot reach the saved value or return address without first changing the canary:

```python
canary_rng = random.Random(42)

def new_canary():
    return canary_rng.getrandbits(24) << 8        # low byte 0: a string copy cannot write it

f = Frame(canary=new_canary())
print(hex(f.canary))
# 0xa3b17900
unsafe_copy(f.mem, 0, b"A" * 12 + b"\x02")
try:
    f.leave()
except StackSmashing as e:
    print("detected:", e)
# detected: canary changed: abort before returning
print(f.mem.hex(" "))
# 41 41 41 41 41 41 41 41 41 41 41 41 02 ca 00 00 01 00 00 00
```

The overflow still happened (the `41` bytes are over the canary and the saved value), but the check fires first and the program stops instead of returning into `grant_admin`. The return value (the last four bytes) was never reached. A crash is a far better outcome than a takeover, though it still means the service goes down. The canary is random per run (or per process) so the attacker cannot simply include the right value, and real implementations put a NUL byte in it so string copies cannot reproduce it. A canary does not help if the attacker can **read** it first (see Practice 2), and it does not protect against bugs that write to a chosen location without a linear overflow.

### 4.3 Non-executable memory (NX) and ASLR (make the next step harder)

Two further defences sit in the operating system and CPU rather than in the program:

- **Non-executable memory** (called NX, DEP or W^X, "write xor execute"): a page of memory can be writable or executable, but not both. Data an attacker injects into a buffer cannot simply be run as code. Attackers answered by reusing code that is already in memory and already executable, an approach known as **return-oriented programming**.
- **ASLR** (address space layout randomisation): the OS loads the program, its libraries, the stack and the heap at randomised addresses on each run, so the attacker cannot hard-code "the address of `grant_admin`". The next demo randomises where the function table sits, and an attack that hard-codes one guess works only when the guess happens to be right:

```python
def make_table(base):
    return {base + 0x10 * i: name for i, name in FUNCTIONS.items()}

def attack_once(seed):
    rng = random.Random(seed)
    base = 0x400000 + rng.randrange(256) * 0x1000     # the OS picks one of 256 layouts
    table = make_table(base)
    f = Frame(ret=base + 0x10)                         # normal return: show_menu
    guessed = 0x400000 + 0x10 * 2                      # attacker assumes the base 0x400000
    unsafe_copy(f.mem, 0, b"A" * 8 + b"B" * 4 + guessed.to_bytes(4, "little"), stop_at_nul=False)
    try:
        return f.leave(table)
    except Segfault:
        return "crash"

results = [attack_once(s) for s in range(1000)]
print({k: results.count(k) for k in sorted(set(results))})
# {'crash': 998, 'grant_admin': 2}
```

In 1000 simulated runs the hard-coded address worked twice (the layout happened to match) and the other 998 times the program crashed. That is the real trade-off of ASLR: it turns a reliable attack into a gamble, and the failed attempts are crashes that monitoring can notice. (This demo copies with `stop_at_nul=False`, like `memcpy` or a network read, because real addresses often contain NUL bytes that would stop a string copy.)

### 4.4 Why these raise the cost without removing the bug

Every defence above leaves the **bug** in place. Each one adds a hurdle: the attacker needs a way to leak the canary, a way to find the randomised addresses (an **information leak**, often another bug) and a chain of existing code snippets to run. Skilled attackers combine several bugs to clear all the hurdles, and the protections are only as strong as the weakest link. Defence in depth is right, but the lasting fix is to remove the bug (bounds checks) or the whole class (a memory-safe language).

## 5. Heap bugs: use-after-free and double free

The heap (see [stack, heap and memory](../../00-foundations/computer-basics/memory-stack-heap.md)) holds data that outlives a function call. A **use-after-free** is using a pointer after its memory has been given back. The memory is not erased on `free`; it goes on a list of free blocks, and the next request is likely to reuse it. The simulated allocator below does just that, with fixed 16-byte blocks and a last-in-first-out free list (a common real behaviour, though real allocators are more complicated):

```python
class Heap:
    """Fixed 16-byte blocks. free() puts the block on a LIFO free list and nothing else."""
    BLOCK = 16
    def __init__(self, blocks=4):
        self.mem = bytearray(self.BLOCK * blocks)
        self.free_list = list(range(blocks - 1, -1, -1))   # block 0 is handed out first
    def alloc(self):
        return self.free_list.pop() * self.BLOCK            # 'pointer' = byte offset
    def free(self, ptr):
        self.free_list.append(ptr // self.BLOCK)
    def write(self, ptr, text):
        self.mem[ptr:ptr + self.BLOCK] = text.encode().ljust(self.BLOCK, b"\0")[:self.BLOCK]
    def read(self, ptr):
        return bytes(self.mem[ptr:ptr + self.BLOCK]).rstrip(b"\0").decode()

h = Heap()
alice = h.alloc()
h.write(alice, "alice:pw=hunter2")
h.free(alice)                      # Alice's session ends, but the program keeps the stale pointer
bob = h.alloc()                    # Bob's request gets the recycled block
print(alice == bob)
# True
print(h.read(bob))                 # Bob has not written yet: he can read Alice's leftover secret
# alice:pw=hunter2
h.write(bob, "bob:card=1234")
print(h.read(alice))               # the dangling pointer now shows Bob's data
# bob:card=1234
```

Two different leaks in one picture. Bob read Alice's leftover password because memory is not cleared on reuse (an **uninitialised read**), and Alice's stale pointer now reads Bob's card. In a real program a dangling pointer is often used to *write*, which lets one user's code corrupt another's data, or an object's method table.

A **double free** hands the same block back twice, so the allocator later gives it to two different callers:

```python
h = Heap()
a = h.alloc(); h.free(a); h.free(a)       # the bug: freed twice
x, y = h.alloc(), h.alloc()
print(x == y)                              # two "different" allocations are the same block
# True
h.write(x, "owner X data")
h.write(y, "owner Y data")
print(h.read(x))                           # X's data was silently replaced
# owner Y data
```

A checking allocator catches both bugs by tracking which blocks are live, and clears freed memory so a leftover cannot leak:

```python
class CheckedHeap(Heap):
    def __init__(self, blocks=4):
        super().__init__(blocks)
        self.live = set()
    def alloc(self):
        ptr = super().alloc()
        self.live.add(ptr)
        return ptr
    def free(self, ptr):
        if ptr not in self.live:
            raise RuntimeError(f"invalid or double free of {ptr}")
        self.live.discard(ptr)
        self.mem[ptr:ptr + self.BLOCK] = bytes(self.BLOCK)    # wipe on free
        super().free(ptr)
    def read(self, ptr):
        if ptr not in self.live:
            raise RuntimeError(f"use after free at {ptr}")
        return super().read(ptr)

h = CheckedHeap()
p = h.alloc(); h.write(p, "secret"); h.free(p)
for action in (lambda: h.read(p), lambda: h.free(p)):
    try:
        action()
    except RuntimeError as e:
        print(e)
# use after free at 0
# invalid or double free of 0
```

Tools such as AddressSanitizer do this for real C and C++ code (section 8), at the price of slower, larger programs, which is why they are used in testing rather than production. A subtle point: a checking allocator can only catch the reuse while the block is still free; once another owner holds it, a stale pointer is indistinguishable from a valid one. Real defences therefore also **quarantine** freed blocks for a while, or tag pointers with a generation number.

## 6. Integer overflow, format strings and off-by-one

### 6.1 Integer overflow

C integers have a fixed width. A 32-bit unsigned integer counts from 0 to 4,294,967,295 and then **wraps around** to 0, like an odometer. If a size calculation wraps, a check such as "is there enough room?" passes on the wrapped number while the real loop uses the original one. Python integers never wrap, so we model 32-bit arithmetic explicitly with a bit mask:

```python
MASK32 = 0xFFFFFFFF

def u32(n):
    return n & MASK32             # keep only the low 32 bits, like a C unsigned int

count, size = 0x10000001, 16      # a client claims it will send 268,435,457 records of 16 bytes
print(count * size, u32(count * size))
# 4294967312 16
total = u32(count * size)         # the program allocates this many bytes...
fit = total // size
print(fit, count - fit)           # ...which holds 1 record, while the loop writes all of them
# 1 268435456

def checked_total(count, size):
    if size and count > MASK32 // size:
        raise OverflowError("count * size does not fit in 32 bits")
    return count * size

try:
    checked_total(count, size)
except OverflowError as e:
    print(e)
# count * size does not fit in 32 bits
try:
    struct.pack("<I", 2**32)
except struct.error:
    print("struct.error raised")
# struct.error raised
```

The true product, 4,294,967,312, is 2 to the power 32 plus 16, so it wraps to just 16 bytes: room for exactly one record. The allocation is tiny, the copy loop believes it has 268,435,457 records to write, and 268,435,456 of them land outside the block. The fix is to **check before multiplying** (as `checked_total` does by dividing instead), or to use a language or library that raises on overflow. Python's `struct` module, which converts between Python values and fixed-width C values, refuses a number that does not fit rather than wrapping it.

### 6.2 Format-string bugs (prose only)

C's `printf(user_text)` treats the user's text as the *template*. If it contains directives such as `%x` (print a value from the stack) or `%n` (write to memory), the caller can read stack contents and, in the worst case, write to chosen addresses. The fix is one habit: `printf("%s", user_text)`, so that user text is only ever data. It is the same lesson as SQL injection: never let data choose the instructions.

### 6.3 Off-by-one (prose only)

Writing one byte too many (`<=` instead of `<`, or forgetting the terminating NUL byte in the size) looks harmless. It is not: a single byte can overwrite the low byte of a saved value, a length field or a neighbouring flag. Section 3 shows how little it takes: the whole attack needed only one byte of the return value to change. Off-by-one bugs are a standard reason for always testing the exact boundary values (size 7, 8 and 9 for an 8-byte buffer).

## 7. Memory-safe languages, Rust and what stays unsafe

**Garbage-collected languages** (Python, Java, Go, C#) remove use-after-free and double free because the runtime, not the programmer, decides when memory is reclaimed; and they check every array index. The price is a runtime, extra memory and sometimes pauses.

**Rust** gets memory safety without a garbage collector by moving the checks to compile time using **ownership** and **borrowing**:

- every value has exactly one owner; when the owner goes out of scope the value is freed once (no double free);
- you can **borrow** a reference, either many read-only references *or* exactly one mutable reference at a time, never both;
- a reference cannot outlive the thing it points to (no use-after-free).

A pseudo-demonstration of what the Rust compiler rejects, shown for reading only (this is not Python and is not run here):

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
```

Both programs are the Rust version of the use-after-free from section 5, and they fail *to compile* instead of leaking data at run time. Indexing past the end of a `Vec` panics (stops the program cleanly) rather than corrupting memory.

**What stays unsafe:**

- **`unsafe` blocks** in Rust (and the equivalent in other languages) let the programmer promise that code is safe where the compiler cannot prove it. A bug inside one can break the guarantees; the point is that the unsafe part is small and can be audited.
- **FFI** (foreign function interface): calling C libraries from any language trusts the C code. The safe language protects only its own code.
- **C extensions in Python**: the standard library module `ctypes` and compiled extension modules operate on raw memory. Passing a wrong pointer, a wrong size or a freed buffer to such code can corrupt memory or crash the whole Python interpreter, with no exception to catch. NumPy, many database drivers and the cryptography libraries are native code underneath, so the memory-safety of "my Python app" depends in part on them.
- **Logic bugs, injection, side channels and unsafe dependencies** remain, in every language.

## 8. Finding the bugs: sanitisers, fuzzing and property-based testing

**Sanitisers** are compiler options that add checks to a test build of C or C++ code: **AddressSanitizer** reports out-of-bounds accesses, use-after-free and double free; **UndefinedBehaviorSanitizer** reports things such as signed integer overflow; others cover uninitialised reads and data races. They turn a silent corruption into an immediate, readable crash, at the cost of slower, bigger programs. Our canary check below plays that role in the simulation.

**Fuzzing** feeds a program huge numbers of automatically generated inputs and watches for crashes or sanitiser reports. A **mutation fuzzer** starts from valid sample inputs (the **seed corpus**) and makes small random edits: flip a bit, insert a byte, delete a byte, repeat a chunk. A **coverage-guided** fuzzer (tools such as AFL and libFuzzer work this way) keeps any mutated input that reaches new parts of the code, so the next mutations start from interesting inputs. It is evolution applied to test cases.

Our simulated target is a parser for a tiny format: `REC`, one length byte, then that many payload bytes. It has the classic bug from section 3: it copies the payload into an 8-byte buffer using the length from the input. The frame has a canary, so an overflow shows up as a crash:

```python
class Crash(Exception):
    pass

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
    unsafe_copy(frame.mem, 0, payload, stop_at_nul=False)     # the bug: no check against 8
    try:
        frame.leave()
    except (StackSmashing, Segfault) as e:
        raise Crash(str(e))
    return payload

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
print(fuzz(1, budget=20_000, guided=False))
# (None, None)
```

With seed 1 the guided fuzzer found a crashing input after 277 executions; across five seeds the count ranged from 137 to 796. The crashing input has a length byte of at least 9 and more than 8 payload bytes. The **blind** version, which just throws random bytes at the parser, found nothing in 20,000 executions: a random input has about a one in sixteen million chance of starting with `REC`, so almost every execution is rejected at the first check. Coverage feedback is what lets a fuzzer climb past such checks one step at a time. (Counting executions, not seconds, keeps the result the same on every machine; real fuzzers run millions of executions per hour.)

**Property-based testing** is the fuzzer's close cousin for ordinary code. Instead of picking examples by hand, you state a **property** that must always hold (for example "decoding what I encoded gives back the original") and let a generator try many random inputs, then report a counterexample. In Python the third-party Hypothesis library does this with smart generators and automatic shrinking; the standard-library version below shows the idea. The code under test is a run-length encoder with a bug: it stores a run length in one byte, so a run of 256 or more wraps around, an integer overflow in miniature:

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

def check_roundtrip(trials, seed):
    rng = random.Random(seed)
    for t in range(1, trials + 1):
        data = []
        for _ in range(rng.randrange(0, 4)):
            data += [rng.randrange(3)] * rng.choice([1, 2, 5, 100, 300])
        if rle_decode(rle_encode(data)) != data:
            return t, [(b, len(list(g))) for b, g in groupby(data)]
    return None

print(check_roundtrip(1000, seed=7))
# (10, [(2, 300)])
```

The tenth random input was a run of 300 twos, and the round trip failed. The generator deliberately favours "interesting" sizes (1, 2, 5, 100, 300), which is the same trick fuzzers use with boundary values. Unit tests you write by hand rarely include a run of 300.

## 9. Side channels

A **side channel** leaks information through *how* a computation happens (time taken, power, cache state, sound) instead of through its output. The attacker never breaks the logic; they watch the clerk's behaviour.

### 9.1 Timing attack on string comparison

The ordinary `==` on strings or bytes stops at the **first difference**: comparing `abc` with `xbc` takes one step, while `abc` with `abd` takes three. If a server checks a secret token with `==`, the time to answer tells the attacker how many leading bytes of their guess were right. They can then guess **one byte at a time** instead of the whole secret.

We model time with an operation counter: the number of byte comparisons made. (Real timings are tiny and noisy, so real attackers repeat each guess many times and average; the principle is identical.)

```python
ALPHABET = "abcdefghijklmnopqrstuvwxyz0123456789"
SECRET = b"k7q2xm9d"

def naive_equal(a, b):
    """Returns (equal, number of byte comparisons made): the count stands in for the time taken."""
    if len(a) != len(b):
        return False, 0
    n = 0
    for x, y in zip(a, b):
        n += 1
        if x != y:
            return False, n
    return True, n

def ct_equal(a, b):
    """Models a constant-time compare: always looks at every byte, no early exit."""
    if len(a) != len(b):
        return False, 0
    diff = 0
    for x, y in zip(a, b):
        diff |= x ^ y                    # accumulate differences; never branch on them
    return diff == 0, len(a)

def recover(oracle, length):
    known, guesses = b"", 0
    for pos in range(length):
        best, best_count = None, -1
        for c in ALPHABET:
            guess = known + c.encode() + b"?" * (length - pos - 1)
            ok, count = oracle(guess, SECRET)
            guesses += 1
            if ok:
                return guess, guesses
            if count > best_count:       # more comparisons = more leading bytes were right
                best, best_count = c, count
        known += best.encode()
    return known, guesses

print(recover(naive_equal, 8))
# (b'k7q2xm9d', 256)
print(recover(ct_equal, 8))
# (b'aaaaaaaa', 288)
print(len(ALPHABET) ** 8)
# 2821109907456
```

Against the naive comparison the attacker recovered the whole 8-byte secret in **256 guesses**. Brute force over this 36-letter alphabet would need up to 2,821,109,907,456 (36 to the power 8). Against the constant-work comparison the counts were identical for every guess, so the attacker had no signal and ended with garbage after 288 guesses. The signal is easy to see directly:

```python
counts = {c: naive_equal(b"k" + c.encode() + b"??????", SECRET)[1] for c in "7ab"}
print(counts)
# {'7': 3, 'a': 2, 'b': 2}
```

The guess starting `k7` got 3 comparisons (two bytes right, then a mismatch on the third); starting `ka` or `kb` got 2. That one-comparison difference is the leak.

**The fix in real Python:** use `hmac.compare_digest(a, b)` from the standard library, which is designed not to stop early. Our `ct_equal` only models the idea, because Python's own byte loop is not truly constant-time, but the library function is implemented to be:

```python
print(hmac.compare_digest(SECRET, b"k7q2xm9d"), hmac.compare_digest(SECRET, b"k7q2xm9e"))
# True False
```

Use it for password hashes, API tokens, signatures and HMACs. Two cautions: it does not hide the **length** (comparisons of different lengths can return early), so compare fixed-length values such as hashes or MACs; and it fixes only the comparison, not other timing leaks in the surrounding code.

### 9.2 Cache side channels

A CPU keeps recently used memory in a small, fast **cache** (see [CPU caches and the memory hierarchy](../../00-foundations/computer-basics/cpu-caches-and-memory-hierarchy.md)). Reading something already in the cache is much faster than reading it from main memory, and a program can measure that difference. If a victim's memory access depends on a secret (say, `table[secret_byte]`), the victim leaves a footprint in the cache, and a neighbouring process sharing that cache can find which line is "warm". The toy model below uses a set for the cache and made-up costs (1 unit for a hit, 100 for a miss), not real timings:

```python
def victim(secret_byte, cache):
    cache.add(secret_byte)            # the victim reads table[secret_byte]: that line is now cached

def probe(cache):
    """Attacker times a read of every line: hit = 1 unit, miss = 100 units (made-up costs)."""
    return [1 if line in cache else 100 for line in range(256)]

cache = set()
victim(0x5A, cache)
times = probe(cache)
print(times.index(min(times)), times.count(100))
# 90 255
```

The one fast line is number 90, which is `0x5A`: the secret byte, recovered without the victim ever returning it. Real attacks on cryptographic code (for example against table-based AES implementations) have used the same idea.

### 9.3 Spectre and Meltdown, carefully

Modern CPUs run ahead of themselves: they predict which way a branch will go and execute the instructions after it **speculatively** before knowing whether the guess was right, then discard the results if it was wrong (see branch prediction and pipelining in [a tiny CPU](../../00-foundations/computer-architecture/02-a-tiny-cpu-assembly-and-pipelining.md)). The architectural results (registers, memory) are rolled back, but the speculative work can leave traces in the **cache**, and the cache can be measured as above.

Disclosed publicly in 2018, **Spectre** and **Meltdown** showed how to abuse that. In outline: Spectre tricks a program into speculatively reading data it would never read in a correct run (for example past a bounds check that the CPU has not yet resolved), then uses a cache probe to recover it; Meltdown, which affected many processors at the time, speculatively read memory the running code was not allowed to access before the permission check completed. The effects were mitigated through operating-system, browser and compiler changes and later hardware revisions, with some performance cost. The lasting lesson is that **hardware optimisations are part of the attack surface**, and that a correct language-level bounds check does not stop information from leaking microarchitecturally. A related hardware effect, **Rowhammer**, showed that repeatedly accessing memory rows can, on some DRAM chips, flip bits in neighbouring rows, which breaks isolation without any software bug.

### 9.4 Constant-time coding rules

For code that handles secrets (keys, tokens, passwords):

1. Do not **branch** on secret values (`if secret_bit:`); compute with masks and arithmetic instead.
2. Do not use a secret as an **array index** or memory address, since the access pattern leaves a cache footprint.
3. Avoid operations whose speed depends on the operands (on some CPUs, division and some multiplications).
4. Compare secrets with a constant-time function (`hmac.compare_digest`), and compare MACs or hashes, not raw secrets.
5. Prefer vetted libraries over writing your own cryptography; they are written and reviewed with these rules in mind.
6. Remember that compilers and CPUs may undo careful code, so constant-time properties need testing with dedicated tools, not just reading the source.

## 10. Zero trust

The old model was a **castle and moat**: a firewall around the office network, and everything inside it is trusted. Once an attacker is inside (a stolen laptop, a phished employee, a compromised printer), everything is open. **Zero trust** drops the idea that a network location is a credential: **never trust, always verify**.

| Principle | In plain words | Example |
|-----------|----------------|---------|
| Authenticate and authorise every request | A badge check at every door, not just the front gate | Each API call carries a verified identity and is checked against policy |
| Least privilege | Give the minimum access for the job | A support agent can read tickets, not payroll |
| Micro-segmentation | Many small rooms, not one big hall | The build servers cannot connect to the HR database |
| Assume breach | Design as if an attacker is already inside | Log everything, limit what any one account can reach, rehearse recovery |
| Short-lived credentials | Keys that expire quickly | Tokens valid for minutes, re-issued automatically |
| Check device health | Trust the person *and* the machine | Managed, patched, disk-encrypted laptops only for sensitive systems |

A **policy decision point** takes a request context and returns allow or deny with reasons. This runnable example weighs identity (groups, MFA), device (managed, patched), credential age and resource sensitivity; note that `on_office_network` is **recorded but never trusted**:

```python
@dataclass(frozen=True)
class Request:
    user: str
    groups: frozenset
    mfa: bool
    device_managed: bool
    device_patched: bool
    on_office_network: bool
    credential_age_min: int
    resource: str

SENSITIVITY = {"wiki": "low", "payroll": "high", "build-logs": "medium"}
ALLOWED_GROUPS = {"wiki": {"staff", "contractor"}, "payroll": {"hr"}, "build-logs": {"engineering"}}

def decide(r):
    reasons = []
    if r.credential_age_min > 60:
        return "deny", ["credential older than 60 minutes: sign in again"]
    if not (r.groups & ALLOWED_GROUPS[r.resource]):
        return "deny", ["no group grants access to this resource"]
    level = SENSITIVITY[r.resource]
    if level in ("medium", "high") and not r.mfa:
        reasons.append("MFA required")
    if level == "high" and not (r.device_managed and r.device_patched):
        reasons.append("managed, patched device required")
    return ("allow", ["all checks passed"]) if not reasons else ("deny", reasons)

reqs = [
    Request("ada", frozenset({"staff"}), False, False, False, False, 5, "wiki"),
    Request("ada", frozenset({"staff"}), False, False, False, True, 5, "payroll"),
    Request("hana", frozenset({"hr"}), True, True, True, False, 10, "payroll"),
    Request("hana", frozenset({"hr"}), True, True, False, True, 10, "payroll"),
    Request("eli", frozenset({"engineering"}), True, False, False, False, 90, "build-logs"),
    Request("eli", frozenset({"engineering"}), False, True, True, True, 20, "build-logs"),
]
for r in reqs:
    print(r.user, r.resource, decide(r))
# ada wiki ('allow', ['all checks passed'])
# ada payroll ('deny', ['no group grants access to this resource'])
# hana payroll ('allow', ['all checks passed'])
# hana payroll ('deny', ['managed, patched device required'])
# eli build-logs ('deny', ['credential older than 60 minutes: sign in again'])
# eli build-logs ('deny', ['MFA required'])
```

Read the results as a story. Ada reads the low-sensitivity wiki with no extras. Ada is denied payroll even **from the office network**, because her groups do not grant it. Hana, in the right group on a healthy device, gets in from outside the office; the same Hana on an unpatched device is refused even **from inside** it. Eli is refused once because his credential is 90 minutes old and once because MFA is missing. In a real deployment the policy lives in one place (an identity-aware proxy or authorisation service), is logged for audit, and returns "step up" (ask for MFA again) as well as allow and deny. Zero trust is an architecture and a set of habits, not a product you can buy.

## 11. What changes in real systems

- **Memory-safety roadmaps.** Governments and large vendors have published guidance encouraging new code in memory-safe languages and a plan for the riskiest existing components. The realistic route is gradual: write new components in Rust, Go or another safe language, keep hardened C and C++ behind narrow interfaces, compile with canaries, ASLR and sanitiser-backed tests, and fuzz continuously. Rewriting everything is rarely practical.
- **Defence in depth stays.** Even a memory-safe program has unsafe dependencies and native libraries underneath, so the OS-level protections in section 4 still matter.
- **Supply chain.** Your program is mostly other people's code. A bug or a malicious change in a dependency, a build step or a compiler is as dangerous as one in your own code, and memory-safe languages do not help. Pin and verify dependencies, use lock files with hashes, keep a software bill of materials (SBOM, an inventory of components), build reproducibly where you can and scan for known vulnerabilities (see [secrets, dependencies and hardening](../secrets-and-supply-chain/01-secrets-dependencies-and-hardening.md)).
- **Side channels.** Most application developers will never write constant-time code, but should know the rule "use the library's comparison and crypto, never your own", and that on shared hardware (cloud virtual machines, browsers running untrusted scripts) a neighbour can in principle observe you.
- **Zero trust is incremental.** Start by removing implicit trust from the network, adding MFA, short-lived tokens and per-service identities, then tighten authorisation service by service. It is the application of the [threat-modeling](../threat-modeling/README.md) question "what if the attacker is already inside?".

## 12. Common mistakes

- Believing a memory-safe language makes the application secure: injection, authorisation bugs, secrets in code and unsafe dependencies are unaffected.
- Treating canaries, NX and ASLR as a fix. They make exploitation harder but leave the bug, and they can be bypassed by a leak or a different bug.
- Calling `strcpy`, `gets` or `sprintf` on data of unknown size, instead of size-checked alternatives.
- Doing size arithmetic on untrusted numbers (`count * size`) before checking for overflow.
- Freeing memory and keeping a pointer to it, or freeing on two code paths.
- Comparing secrets with `==`, or writing a "constant-time" comparison that returns early on length or first mismatch.
- Assuming a side channel needs physical access. Timing and cache attacks can run from another process, a browser script or, for timing, across a network.
- Fuzzing only with valid examples or never keeping the crashing inputs as regression tests.
- Trusting "the internal network" as an authentication method.
- Letting Python's `ctypes` or a C extension take unvalidated sizes or pointers, and assuming a Python exception will catch the result.

## 13. Two real-world examples

**Example 1: An image library bug.** A photo-sharing service uses a C library to read the width and height from an uploaded image and then allocates `width * height * 4` bytes in 32-bit arithmetic. An attacker uploads a file whose header claims dimensions that make the product wrap to a small number. The library allocates a few bytes, then decodes the real pixel data into it and overwrites the heap. This is a realistic pattern (an integer overflow in a size calculation leading to a heap overflow) behind many real parser bugs. A fuzzer feeding mutated image headers finds it quickly; the lasting fixes are an overflow check before the multiplication, decoding in a sandboxed process with few privileges, and, over time, a decoder written in a memory-safe language.

**Example 2: A leaky token check.** A small API compares a request's secret token with the expected value using `==`. Over a fast local network an attacker sends the same guess many thousands of times and averages the response times; guesses with a correct leading byte take very slightly longer. Because the signal is tiny, the team concludes it is not exploitable, yet researchers have shown that timing differences of this size can be measured remotely with enough repetitions. The fix costs one line (`hmac.compare_digest`), and a defence in depth adds rate limiting and short-lived tokens so that thousands of guesses are not allowed in the first place.

## 14. Practice

1. In the no-canary frame, send 10 bytes of `A` (no NUL) with `unsafe_copy`. Which fields change, and what are their values afterwards?
2. Suppose the attacker has learned the canary value (`0xa3b17900`) through a separate bug. Build a payload that keeps the canary correct but still redirects the return value to function 2. Why does that break the defence, and why does ASLR matter here?
3. Write a check that makes `checked_total` safe at the boundary: confirm that the largest count that fits in 32 bits with a 16-byte size is accepted and one more is rejected.
4. Run the guided fuzzer with seeds 5 to 9. How variable is the execution count, and why?
5. The comparison in section 9 returns count 0 for a guess of the wrong length. How can an attacker use that to learn the secret's length, and how should the real code avoid revealing it?
6. Add a zero-trust rule: contractors must never access `high` sensitivity resources, even if a group would otherwise allow it. Test it on a request from a user in both `hr` and `contractor`.

<details>
<summary>Solutions</summary>

1. ```python
   f = Frame()
   unsafe_copy(f.mem, 0, b"A" * 10)
   print(hex(f.saved()), f.ret())
   # 0x4141 1
   ```
   Eight bytes fill the buffer and the remaining two overwrite the low two bytes of the saved value (`0xcafe` becomes `0x4141`). The return value, 1, is untouched, so control flow is unchanged. This shows that even a small overflow corrupts data; whether it is exploitable depends on what sits next to the buffer.
2. ```python
   f = Frame(canary=0xA3B17900)
   payload = b"A" * 8 + (0xA3B17900).to_bytes(4, "little") + b"B" * 4 + (2).to_bytes(4, "little")
   unsafe_copy(f.mem, 0, payload, stop_at_nul=False)
   print(f.leave())
   # grant_admin
   ```
   The payload writes the correct canary back over itself, so the check passes. A canary protects only against an attacker who does not know it, which is why information leaks are so valuable to attackers. The same applies to ASLR: if a leak reveals the base address, the randomisation no longer hides the target. The fixes are to remove the leak and, better, the overflow.
3. ```python
   print(checked_total(0xFFFFFFFF // 16, 16))
   # 4294967280
   try:
       checked_total(0xFFFFFFFF // 16 + 1, 16)
   except OverflowError:
       print("overflow")
   # overflow
   ```
   `0xFFFFFFFF // 16` is the largest count whose product with 16 stays within 32 bits, so it is accepted and one more is rejected. Testing exact boundaries is how off-by-one and overflow checks are verified.
4. ```python
   print([fuzz(s)[0] for s in range(5, 10)])
   # [50, 37, 626, 19, 1129]
   ```
   The counts range from 19 to 1129. Fuzzing is a random search, so the time to the first crash varies widely from run to run; results are best reported as a distribution over many seeds (or many hours), not a single number.
5. ```python
   print([n for n in range(1, 17) if naive_equal(b"?" * n, SECRET)[1] > 0])
   # [8]
   ```
   Only guesses of the right length get past the length check and make at least one comparison, so the one length with a non-zero count is the secret's length. The remedy is to compare fixed-length values: hash or MAC both sides (with a key) and compare the digests with `hmac.compare_digest`, so the length of the secret itself never matters.
6. ```python
   def decide2(r):
       if "contractor" in r.groups and SENSITIVITY[r.resource] == "high":
           return "deny", ["contractors may not use high-sensitivity resources"]
       return decide(r)

   r = Request("sam", frozenset({"hr", "contractor"}), True, True, True, False, 5, "payroll")
   print(decide(r)[0], decide2(r)[0])
   # allow deny
   ```
   The original policy allows `sam` because the `hr` group grants payroll; the new rule is an explicit deny that overrides it. Putting explicit denies before allows is the safe order in most policy engines, so a broad grant cannot silently undo a specific restriction.

</details>

## 15. Check yourself

1. What is a buffer overflow, in one sentence, and what single missing check causes it?
2. What does a stack canary detect, and what does it not prevent?
3. Why do NX and ASLR raise the attacker's cost without removing the bug?
4. How does a use-after-free let one user's data leak into another's?
5. How can an integer overflow lead to a buffer overflow?
6. What does Rust's ownership and borrowing prevent, and what stays unsafe even in Rust or Python?
7. How does a coverage-guided fuzzer find bugs that purely random input does not?
8. Why does `==` leak a secret and what should you use instead? Why is zero trust "not a product"?

<details>
<summary>Answers</summary>

1. A program writes more data into a fixed-size area than it holds, overwriting neighbouring memory; the cause is that the copy never checks the destination's size.
2. It detects that a linear overflow changed the value placed before the saved data, so the function can abort before returning to a corrupted address. It does not remove the overflow, does not stop the crash, and fails if the attacker can read the canary or write elsewhere without touching it.
3. NX stops injected data from being executed and ASLR hides addresses, so the attacker needs extra steps (code reuse, a leak), but the underlying memory error remains and can be combined with other bugs.
4. Freed memory is not erased and is reused by the next allocation, so a stale pointer reads or writes whatever the new owner stored, and a new owner can read the previous owner's leftovers.
5. A size calculation wraps to a small number, so a too-small block is allocated and a check on that wrapped value passes, while the code then writes the full, original amount of data past the end of the block.
6. Rust prevents use-after-free, double free and data races at compile time through single ownership and exclusive-or-shared borrowing. `unsafe` blocks, FFI calls into C, C extensions and `ctypes` in Python, and logic or side-channel bugs stay unsafe.
7. It keeps inputs that reach new code paths and mutates those, so it can pass through checks such as a magic number one stage at a time, while blind random input is rejected at the first check.
8. `==` stops at the first difference, so response time reveals how much of a guess was right and lets an attacker guess byte by byte; use `hmac.compare_digest` on fixed-length values. Zero trust is a set of principles (verify every request, least privilege, segmentation, assume breach, short-lived credentials) applied across identity, devices and services, not something one tool provides.

</details>

[Back to Security](../README.md)
