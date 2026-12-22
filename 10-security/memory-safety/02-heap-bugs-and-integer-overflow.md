# Heap Bugs, Integer Overflow and Format Strings

**Prerequisites:** [Stack overflows and their defences](01-stack-overflows-and-defences.md) (helpful), [stack, heap and memory](../../00-foundations/computer-basics/memory-stack-heap.md). **You will learn:** how use-after-free, double free and heap overflow work on a simulated allocator, how a checking allocator and a hardened allocator (quarantine, generation-tagged handles) catch them, how integer overflow in a size calculation leads to a too-small allocation, and how format-string and off-by-one bugs fit in. Everything dangerous is **simulated** with `bytearray` and plain Python; nothing here touches real software, and the aim is to understand the bugs well enough to prevent them.

## 1. In plain words

The **heap** holds data that outlives a function call: a user session, a parsed file, a network buffer. The program asks an **allocator** for a block (`malloc`, `new`) and later hands it back (`free`, `delete`). Think of a cloakroom: you hand in a coat, get a numbered ticket, and later return the ticket. Heap bugs are what happens when tickets are misused:

- **Use-after-free**: you keep using your ticket after you have returned it. The cloakroom has already given your hook to someone else.
- **Double free**: you return the same ticket twice, so the cloakroom hands the same hook to two different customers.
- **Heap overflow**: a coat too big for its hook spills onto the next hook and crushes someone else's.
- **Integer overflow**: the attendant counts hooks on a counter that wraps back to zero, so a request for a vast number of hooks is recorded as a tiny number.

These bugs matter for security because the damaged memory often belongs to another user, or holds something the program trusts, such as a length, a permission flag or a pointer to code.

## 2. A simulated allocator

The allocator below hands out fixed 16-byte blocks from a `bytearray` and keeps freed blocks on a last-in-first-out free list (a common real behaviour, though real allocators are much more complicated). A "pointer" is a byte offset. Notice what `free` does: it records the block as available and **nothing else**; the bytes stay where they were.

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

## 3. Use-after-free, step by step

Two different leaks hide in that picture:

1. Bob read Alice's leftover password because memory is not cleared on reuse (an **uninitialised read**).
2. Alice's stale pointer now reads Bob's card. This is the **use-after-free** proper: the program still believes the block is Alice's.

In a real program a dangling pointer is often used to *write*, which lets one user's code corrupt another's data, or an object's method table. If the new owner is an object that holds a pointer to code, a stale writer can change which code runs, which is why use-after-free is among the most serious bug classes.

## 4. Double free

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

The free list now holds the block twice, so two consecutive `alloc` calls both receive it. Many real allocators keep their bookkeeping inside the free blocks themselves, which makes a double free even worse, because corrupting that bookkeeping can let an attacker steer where the allocator hands out memory next. The simulation keeps only the first effect, the shared block.

## 5. Heap overflow: the neighbour pays

Heap blocks sit side by side, so writing past the end of one lands in the next. Here a "name" is copied into one block with no size check, and spills into the adjacent block that holds a role:

```python
h = Heap()
p, q = h.alloc(), h.alloc()
h.write(q, "q:role=user")
print(p, q, h.read(q))
# 0 16 q:role=user

def raw_write(heap, ptr, data):
    heap.mem[ptr:ptr + len(data)] = data       # no size check: like memcpy into a heap block

raw_write(h, p, b"A" * 16 + b"q:role=admin")
print(h.read(p), "|", h.read(q))
# AAAAAAAAAAAAAAAA | q:role=admin
```

The block at offset 0 was only 16 bytes, but the write was 28, so the extra 12 bytes rewrote the neighbour's role. This is the heap analogue of the stack overflow: the missing check is the same, the victim is different. Whether the neighbour is useful to an attacker depends on what the allocator places next to what, which is why attackers study allocator behaviour.

## 6. A checking allocator

A checking allocator tracks which blocks are live. It catches use-after-free and double free, and it clears freed memory so a leftover cannot leak:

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

Tools such as AddressSanitizer do this for real C and C++ code, at the price of slower, larger programs, which is why they are used in testing rather than production (see [the sanitiser lesson](../fuzzing-and-memory-safe-languages/02-memory-safe-languages-and-sanitisers.md)). But there is a gap:

```python
h = CheckedHeap()
p = h.alloc(); h.write(p, "alice"); h.free(p)
q = h.alloc(); h.write(q, "bob")
print(p == q, h.read(p))           # the block is live again, so the stale pointer looks valid
# True bob
```

A checking allocator can only catch the misuse **while the block is still free**. Once another owner holds it, the stale pointer is indistinguishable from a valid one.

## 7. Allocator hardening: quarantine and generation tags

Two ideas close that gap. A **quarantine** delays reuse: freed blocks wait in a queue so a stale pointer is more likely to hit a block that is still free (and gets caught). A **generation tag** (also called a version or epoch) makes a pointer carry the block's "generation" and bumps the generation on every free, so an old pointer to a reused block no longer matches. The hardened heap below uses a handle `(offset, generation)` and has both:

```python
class HardenedHeap:
    """Handles are (offset, generation). Freed blocks wait in a FIFO quarantine before reuse."""
    BLOCK = 16
    def __init__(self, blocks=6, quarantine=2):
        self.mem = bytearray(self.BLOCK * blocks)
        self.gen = [0] * blocks
        self.live = [False] * blocks
        self.free_list = list(range(blocks - 1, -1, -1))
        self.quarantine = []
        self.q_limit = quarantine
    def alloc(self):
        i = self.free_list.pop()
        self.live[i] = True
        return (i * self.BLOCK, self.gen[i])
    def _check(self, handle):
        i, g = handle[0] // self.BLOCK, handle[1]
        if not self.live[i] or self.gen[i] != g:
            raise RuntimeError(f"stale handle {handle}")
        return i
    def free(self, handle):
        i = self._check(handle)
        self.live[i] = False
        self.gen[i] += 1                                   # old handles for this block are now invalid
        self.mem[i * self.BLOCK:(i + 1) * self.BLOCK] = bytes(self.BLOCK)
        self.quarantine.append(i)
        if len(self.quarantine) > self.q_limit:
            self.free_list.append(self.quarantine.pop(0))  # oldest block finally becomes reusable
    def write(self, handle, text):
        i = self._check(handle)
        self.mem[i * self.BLOCK:(i + 1) * self.BLOCK] = text.encode().ljust(self.BLOCK, b"\0")[:self.BLOCK]
    def read(self, handle):
        i = self._check(handle)
        return bytes(self.mem[i * self.BLOCK:(i + 1) * self.BLOCK]).rstrip(b"\0").decode()

h = HardenedHeap()
p = h.alloc(); h.write(p, "alice"); h.free(p)
q = h.alloc(); h.write(q, "bob")
print(p[0] == q[0], p, q)          # quarantine: the freed block was NOT handed out again
# False (0, 0) (16, 0)
for action in (lambda: h.read(p), lambda: h.free(p)):
    try:
        action()
    except RuntimeError as e:
        print(e)
# stale handle (0, 0)
# stale handle (0, 0)

h = HardenedHeap(blocks=3, quarantine=0)      # no quarantine: immediate reuse
p = h.alloc(); h.free(p); q = h.alloc()
print(p, q, p[0] == q[0])                     # same block, different generation
# (0, 0) (0, 1) True
try:
    h.read(p)
except RuntimeError as e:
    print(e)
# stale handle (0, 0)
```

With the quarantine, Alice's stale handle points at a block that is still free and is rejected. With no quarantine the block *is* reused at once, but the generation differs (`(0, 0)` against `(0, 1)`), so the stale handle is still rejected. Together they catch the use-after-free that the plain checking allocator missed. Real implementations make the same trade: extra memory for the quarantine and extra bits for the tag, in exchange for turning silent corruption into a clean error. The block order shows quarantine at work:

```python
for limit in (0, 2):
    h = HardenedHeap(blocks=3, quarantine=limit)
    order = []
    for _ in range(5):
        handle = h.alloc(); h.free(handle); order.append(handle[0] // 16)
    print(limit, order)
# 0 [0, 0, 0, 0, 0]
# 2 [0, 1, 2, 0, 1]
```

Without quarantine the same block is recycled instantly (the best case for an attacker who wants a stale pointer to hit the new owner). With a quarantine of two the allocator cycles through blocks, so reuse is delayed.

## 8. Integer overflow into a too-small allocation

C integers have a fixed width. A 32-bit unsigned integer counts from 0 to 4,294,967,295 and then **wraps around** to 0, like an odometer. If a size calculation wraps, a check such as "is there enough room?" passes on the wrapped number while the real loop uses the original one. Python integers never wrap, so we model 32-bit arithmetic explicitly with a bit mask:

```python
import struct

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

The true product, 4,294,967,312, is 2 to the power 32 plus 16, so it wraps to just 16 bytes: room for exactly one record. The allocation is tiny, the copy loop believes it has 268,435,457 records to write, and 268,435,456 of them land outside the block. The fix is to **check before multiplying** (as `checked_total` does by dividing instead), or to use a language or library that raises on overflow. Python's `struct` module refuses a number that does not fit rather than wrapping it.

Here is the whole chain in one function, a record parser that allocates from the claimed count. The simulated parser reports the out-of-bounds write instead of performing it:

```python
class SimHeap:
    def __init__(self, n):
        self.brk = 0
    def alloc(self, n):
        ptr = self.brk
        self.brk += n
        return ptr

def parse_records(count, size, records, safe):
    heap = SimHeap(64)
    total = checked_total(count, size) if safe else u32(count * size)
    p = heap.alloc(total)
    written = 0
    for i in range(min(count, len(records))):
        off = p + i * size
        if off + size > p + total:
            return f"out-of-bounds write at record {i} ({total} bytes allocated)"
        written += 1
    return f"{written} records stored"

print(parse_records(0x10000001, 16, [b"x" * 16] * 3, safe=False))
# out-of-bounds write at record 1 (16 bytes allocated)
try:
    print(parse_records(0x10000001, 16, [b"x" * 16] * 3, safe=True))
except OverflowError as e:
    print("rejected:", e)
# rejected: count * size does not fit in 32 bits
print(parse_records(2, 16, [b"x" * 16] * 3, safe=True))
# 2 records stored
```

The unsafe version stores the first record and the second one would already be outside the 16-byte block. The safe version refuses the absurd count outright and still handles a normal one.

### 8.1 Variants of the same mistake

Wrapping is not only about multiplication. These four patterns cause the same kind of bug:

```python
def s32(n):
    n &= MASK32
    return n - (1 << 32) if n & 0x80000000 else n

print(s32(2**31 - 1 + 1), s32(-1 & MASK32))      # signed wrap and reinterpretation
# -2147483648 -1
n = s32(0xFFFFFFF0)
print(n, n <= 64, u32(n))                         # a "negative" length passes a max-only check
# -16 True 4294967280

def in_bounds_bad(offset, length, buf_len=100):
    return u32(offset + length) <= buf_len        # the sum can wrap
def in_bounds_good(offset, length, buf_len=100):
    return offset <= buf_len and length <= buf_len - offset

print(in_bounds_bad(0xFFFFFFF8, 16), in_bounds_good(0xFFFFFFF8, 16))
# True False
print(in_bounds_bad(90, 10), in_bounds_good(90, 10), in_bounds_bad(90, 11), in_bounds_good(90, 11))
# True True False False

big = 5_000_000_000
print(u32(big), big)                              # truncating a 64-bit size to 32 bits
# 705032704 5000000000
```

- **Signed versus unsigned**: a length of `0xFFFFFFF0` is minus 16 as a signed integer, so a check that only tests "not larger than 64" passes, and the same bits are about 4.29 billion once used as an unsigned size.
- **Addition wrap**: `offset + length <= size` can wrap and pass; subtracting instead (`length <= size - offset`, after checking `offset <= size`) cannot.
- **Truncation**: storing a 64-bit size in a 32-bit variable silently keeps the low bits.

## 9. Format strings (a safe simulation)

C's `printf(user_text)` treats the user's text as the *template*. If the text contains directives such as `%x` (print a value from the stack), the caller can read stack contents, and with `%n` (which writes the number of characters printed so far to an address) can in the worst case write to chosen addresses. The fix is one habit: `printf("%s", user_text)`, so that user text is only ever data. A tiny simulation of the **read** half shows the idea; there is no `%n` here and the "stack" is a Python list:

```python
def sim_printf(template, args, stack):
    out, i, ai, si = [], 0, 0, 0
    while i < len(template):
        c = template[i]
        if c == "%" and i + 1 < len(template):
            d = template[i + 1]
            if d == "s":
                out.append(str(args[ai])); ai += 1
            elif d == "x":
                out.append(f"{stack[si]:x}"); si += 1      # takes the next value from the 'stack'
            elif d == "%":
                out.append("%")
            i += 2
            continue
        out.append(c); i += 1
    return "".join(out)

stack = [0xDEADBEEF, 0x41424344, 0x7FFF0010]     # pretend these are nearby secrets
user = "hello"
print(sim_printf("Hi %s", [user], stack))                 # the template is fixed, the data is data
# Hi hello
evil = "%x.%x.%x"
print(sim_printf(evil, [], stack))                        # the BUG: user text used as the template
# deadbeef.41424344.7fff0010
print(sim_printf("%s", [evil], stack))                    # the FIX: user text is only an argument
# %x.%x.%x
```

It is the same lesson as SQL injection: never let data choose the instructions. Python's `str.format` has a related issue when the *format string* is attacker-controlled (attribute lookups such as `{0.__class__}` can expose internals), so keep templates in your code, not in user input.

## 10. Off-by-one

Writing one byte too many (`<=` instead of `<`, or forgetting the terminating NUL byte in the size) looks harmless. It is not. In this record, an 8-byte name sits directly before a one-byte privilege level, and the buggy length check allows a name of exactly 8 characters even though the NUL needs a ninth byte:

```python
class Record:
    """name[8] followed by a 1-byte privilege level in the same memory."""
    def __init__(self):
        self.mem = bytearray(9)
        self.mem[8] = 5

def buggy_copy(rec, name):
    if len(name) > 8:                      # BUG: should be > 7, because the NUL needs a byte too
        raise ValueError("too long")
    rec.mem[:len(name)] = name
    rec.mem[len(name)] = 0

for n in range(6, 10):
    r = Record()
    try:
        buggy_copy(r, b"N" * n)
        print(n, "level", r.mem[8])
    except ValueError:
        print(n, "rejected")
# 6 level 5
# 7 level 5
# 8 level 0
# 9 rejected
```

A name of exactly 8 characters resets the level from 5 to 0 with a single NUL byte. Here the damage lowers the level, but the same shape can raise one, clear a flag that means "locked" or change the low byte of a length or a pointer. This is why boundary values (7, 8 and 9 for an 8-byte buffer) are always tested.

## 11. Heap spraying, type confusion and allocator hardening (prose)

Two named techniques, described only conceptually:

- **Heap spraying**: when the attacker cannot know exactly where their data will land, they allocate many copies of it so a large share of the heap holds it, and a corrupted pointer is likely to land on one. It is a gamble that turns an imprecise bug into a likely one, and it is the same trade ASLR makes in reverse.
- **Type confusion**: the program treats a block of one type as another, for example after a use-after-free where the freed block was reused for an object of a different type. Fields then overlap: a number the attacker controls is read as a pointer, or the reverse.

Allocator-level ideas that make such bugs harder, several of which you saw above:

| Idea | What it does | Cost |
|------|--------------|------|
| Zero on free | A reused block holds no leftovers | Slower frees |
| Quarantine | Delays reuse so stale pointers hit free memory | Extra memory |
| Generation or tag checks | Old pointers no longer match a reused block | Extra bits per pointer |
| Randomised placement | Neighbours are unpredictable | Weaker locality |
| Guard pages and red zones | Overflows hit unmapped or poisoned bytes | Memory and slower allocation |
| Metadata integrity checks | Detect a double free or corrupted bookkeeping | Small CPU cost |
| Type-separated heaps | A freed object is only reused for the same type | Fragmentation |

Mainstream allocators and operating systems include some of these, in varying strength. They reduce exploitability; they do not fix the bug.

## 12. What changes in real systems

- **Debug allocators and sanitisers** (AddressSanitizer, platform debug heaps) do what `CheckedHeap` does for real programs. Run your tests under them.
- **Memory-safe languages remove the bug classes.** Use-after-free, double free and out-of-bounds writes cannot be expressed in safe code; see the [memory-safe languages lesson](../fuzzing-and-memory-safe-languages/02-memory-safe-languages-and-sanitisers.md).
- **Size arithmetic is a recurring bug source.** Prefer APIs that take count and size separately and check overflow (`calloc`-style), or overflow-checking helpers and builtins your compiler provides.
- **Parse untrusted data in a small, isolated process.** Then a heap bug in an image or document decoder reaches a process with little privilege.
- **Mitigation is not the same as fixing.** Hardened allocators make some exploits unreliable; the patch still has to remove the bug.

## 13. Common mistakes

- Freeing a block and keeping the pointer, or freeing on two code paths (for example in both a handler and a cleanup function).
- Reading uninitialised memory or relying on a freshly allocated block being zero.
- Doing size arithmetic on untrusted numbers (`count * size`, `offset + length`) before checking for overflow.
- Checking a signed length against a maximum but not against zero.
- Forgetting the terminating NUL when sizing a buffer.
- Passing user text as a format string to `printf`-style functions.
- Assuming a checking allocator or a sanitiser catches stale pointers after the block has been reused.
- Using a checking mode only in tests that never exercise error paths, where most double frees hide.

## 14. Two real-world examples

Both are illustrative scenarios, not reports of specific incidents.

**Example 1: An image library bug.** A photo-sharing service uses a C library to read the width and height from an uploaded image and then allocates `width * height * 4` bytes in 32-bit arithmetic. An attacker uploads a file whose header claims dimensions that make the product wrap to a small number. The library allocates a few bytes, then decodes the real pixel data into it and overwrites the heap. This is a realistic pattern (an integer overflow in a size calculation leading to a heap overflow) behind many real parser bugs. A fuzzer feeding mutated image headers finds it quickly; the lasting fixes are an overflow check before the multiplication, decoding in a sandboxed process with few privileges, and, over time, a decoder written in a memory-safe language.

**Example 2: A session object reused too soon.** A server keeps one object per logged-in session and frees it when the session ends, but one error path frees the object and then still reads a field from it to write a log line. In testing, nothing seems wrong because the freed memory is usually left alone for a moment. Under heavy load the freed block is reused immediately for a new session, so the log line shows another user's data, or worse, a write through the stale pointer changes another user's session. Debug allocators and sanitisers find this on the first run that hits the error path, and a memory-safe language would reject the program. The practical lessons are to test error paths and to run tests under a checking allocator.

## 15. Practice

1. With `CheckedHeap`, allocate a block, free it, then free it again. What does the second call raise, and why is that better than what plain `Heap` does?
2. Write `add_u32(a, b)` that raises `OverflowError` when the sum does not fit in 32 bits, and test `0xFFFFFFFE + 1` and `0xFFFFFFFF + 1`.
3. Confirm that `checked_total` accepts the largest count that fits with a 16-byte size and rejects one more.
4. Run `HardenedHeap(blocks=3, quarantine=1)` through six allocate-then-free cycles and print the block index of each allocation. Explain the pattern.
5. Run `sim_printf("%x%x%x%x", [], stack)`. What happens, and what does it show about the template being the attacker's?
6. Using `buggy_copy`, find the smallest name length that corrupts the level. Then write `fixed_copy` that rejects exactly that length and show that the level stays 5 for lengths 6 to 9.

<details>
<summary>Solutions</summary>

1. ```python
   h = CheckedHeap()
   a = h.alloc(); h.free(a)
   try:
       h.free(a)
   except RuntimeError as e:
       print(e)
   # invalid or double free of 0
   ```
   The checking allocator knows block 0 is no longer live and refuses. Plain `Heap` would silently put the block on the free list a second time and later hand it to two owners.
2. ```python
   def add_u32(a, b):
       r = a + b
       if r > MASK32:
           raise OverflowError(f"{a} + {b} does not fit in 32 bits")
       return r

   print(add_u32(MASK32 - 1, 1))
   # 4294967295
   try:
       add_u32(MASK32, 1)
   except OverflowError as e:
       print(e)
   # 4294967295 + 1 does not fit in 32 bits
   ```
   Python integers do not wrap, so the check is simply "is the true sum larger than the maximum?". In C the equivalent compares `a > MAX - b` instead, because the sum itself would already have wrapped.
3. ```python
   print(checked_total(MASK32 // 16, 16))
   # 4294967280
   try:
       checked_total(MASK32 // 16 + 1, 16)
   except OverflowError:
       print("overflow")
   # overflow
   ```
   `MASK32 // 16` is the largest count whose product with 16 still fits, so it is accepted and one more is rejected. Exact boundaries are how overflow checks are verified.
4. ```python
   h = HardenedHeap(blocks=3, quarantine=1)
   order = []
   for _ in range(6):
       handle = h.alloc(); h.free(handle); order.append(handle[0] // 16)
   print(order)
   # [0, 1, 0, 1, 0, 1]
   ```
   A freed block waits behind one other free before it can be reused, so blocks 0 and 1 alternate. Block 2 is never touched because the free list is last-in-first-out and always offers the most recently released block first. Real quarantines are larger and break such predictable patterns.
5. ```python
   try:
       print(sim_printf("%x%x%x%x", [], stack))
   except IndexError as e:
       print("IndexError:", e)
   # IndexError: list index out of range
   ```
   Three `%x` directives print the three stack values; the fourth runs off the end. The template decides how much the function reads, so letting the user supply it lets them walk the stack. In C there is no `IndexError`: it would keep reading whatever memory follows.
6. ```python
   def fixed_copy(rec, name):
       if len(name) > 7:
           raise ValueError("too long")
       rec.mem[:len(name)] = name
       rec.mem[len(name)] = 0

   for n in range(6, 10):
       r = Record()
       try:
           fixed_copy(r, b"N" * n)
       except ValueError:
           pass
       print(n, r.mem[8])
   # 6 5
   # 7 5
   # 8 5
   # 9 5
   ```
   The smallest corrupting length is 8 (see the loop in section 10). With the limit corrected to 7, length 8 is rejected before anything is written, so the level is 5 for every length.

</details>

## 16. Check yourself

1. How does a use-after-free let one user's data reach another user?
2. Why can a double free hand one block to two owners?
3. How does a heap overflow differ from a stack overflow, and what is the missing check?
4. How can an integer overflow lead to a heap overflow?
5. Why does a plain checking allocator miss a stale pointer after the block is reused, and how do quarantine and generation tags fix that?
6. Why is `offset + length <= size` a risky bounds check?
7. What is wrong with `printf(user_text)`, and what is the one-line fix?
8. What are heap spraying and type confusion, in one sentence each?

<details>
<summary>Answers</summary>

1. Freed memory is not erased and is reused by the next allocation, so a stale pointer reads or writes whatever the new owner stored, and a new owner can read the previous owner's leftovers.
2. The free list records the block twice, so two consecutive allocations return the same block and each owner overwrites the other.
3. The heap overflow corrupts a neighbouring heap block (another object or the allocator's bookkeeping) rather than a saved return value; the missing check is the same, that the write never compares its length with the block's size.
4. A size calculation wraps to a small number, a too-small block is allocated, a check on the wrapped value passes, and the code then writes the full original amount past the end of the block.
5. Once the block is live again, the stale pointer looks valid. A quarantine delays reuse so the pointer hits still-free memory, and a generation tag changes on every free so the old pointer no longer matches even after reuse.
6. The sum can wrap around in fixed-width arithmetic and appear small. Check `offset <= size` and then `length <= size - offset`, which cannot wrap.
7. It treats user text as the template, so directives such as `%x` and `%n` let the caller read or write memory. Use `printf("%s", user_text)` so user text is only data.
8. Heap spraying fills much of the heap with copies of attacker data so a corrupted pointer is likely to land on it; type confusion makes the program treat an object of one type as another, so fields overlap in unintended ways.

</details>

[Back to Security](../README.md)
