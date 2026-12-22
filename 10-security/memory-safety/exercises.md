# Memory Safety: Exercises

These problems go with the [Memory Safety lesson](README.md). Try each one before opening its solution.

## Problems

### Stack Overflows and Their Defences

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import random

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
# b'hello\x00' 0xcafe show_menu

f = Frame()
payload = b"A" * 12 + b"\x02"
unsafe_copy(f.mem, 0, payload)
# 0x41414141 2 grant_admin
# 41 41 41 41 41 41 41 41 41 41 41 41 02 00 00 00

for n in range(7, 17):
    f = Frame()
    try:
        unsafe_copy(f.mem, 0, b"A" * n, stop_at_nul=False)
        out = f.leave()
    except Segfault:
        out = "Segfault"
    print(f"{n:>3}  {f.saved():#010x} {f.ret():>#12x}  {out}")
# len  saved      ret  outcome
#   7  0x0000cafe          0x1  show_menu
#   8  0x0000cafe          0x1  show_menu
#   9  0x0000ca41          0x1  show_menu
#  10  0x00004141          0x1  show_menu
#  11  0x00414141          0x1  show_menu
#  12  0x41414141          0x1  show_menu
#  13  0x41414141         0x41  Segfault
#  14  0x41414141       0x4141  Segfault
#  15  0x41414141     0x414141  Segfault
#  16  0x41414141   0x41414141  Segfault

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
# 0xcafe show_menu
for n in (6, 7, 8):
    f = Frame()
    try:
        safe_copy(f.mem, 0, b"B" * n, BUF_LEN)
        print(n, "accepted", f.mem[:8])
    except ValueError:
        print(n, "rejected")
# 6 accepted bytearray(b'BBBBBB\x00\x00')
# 7 accepted bytearray(b'BBBBBBB\x00')
# 8 rejected

canary_rng = random.Random(42)

def new_canary():
    return canary_rng.getrandbits(24) << 8        # low byte 0: a string copy cannot write it

f = Frame(canary=new_canary())
# 0xa3b17900
unsafe_copy(f.mem, 0, b"A" * 12 + b"\x02")
try:
    f.leave()
except StackSmashing as e:
    print("detected:", e)
# detected: canary changed: abort before returning
# 41 41 41 41 41 41 41 41 41 41 41 41 02 ca 00 00 01 00 00 00

leaked = 0xA3B17900                      # suppose a separate bug revealed the canary
payload = b"A" * 8 + leaked.to_bytes(4, "little") + b"B" * 4 + (2).to_bytes(4, "little")

f = Frame(canary=leaked)
unsafe_copy(f.mem, 0, payload)                          # a string copy stops at the NUL in the canary
# 41 41 41 41 41 41 41 41 00 79 b1 a3 fe ca 00 00 01 00 00 00
# show_menu

f = Frame(canary=leaked)
unsafe_copy(f.mem, 0, payload, stop_at_nul=False)       # a memcpy-style copy does not stop
# grant_admin

class Fault(Exception):
    pass

class Machine:
    """Two regions: code (read+execute) and stack (read+write). 'Jumping' checks the permission bit."""
    def __init__(self, nx):
        self.nx = nx
        self.regions = {"code": (0x1000, 0x2000, "rx"), "stack": (0x8000, 0x9000, "rw")}
        self.functions = {0x1010: "show_menu", 0x1020: "grant_admin"}

    def region_of(self, addr):
        for name, (lo, hi, perms) in self.regions.items():
            if lo <= addr < hi:
                return name, perms
        raise Fault(f"{addr:#x} is not mapped")

    def jump(self, addr):
        name, perms = self.region_of(addr)
        if self.nx and "x" not in perms:
            raise Fault(f"{addr:#x} is in {name} ({perms}): not executable")
        if name == "stack":
            return "ran bytes the attacker placed on the stack"
        return self.functions.get(addr, f"ran code at {addr:#x}")

for nx in (False, True):
    m = Machine(nx)
    for target in (0x8040, 0x1020):
        try:
            print(nx, hex(target), m.jump(target))
        except Fault as e:
            print(nx, hex(target), "fault:", e)
# False 0x8040 ran bytes the attacker placed on the stack
# False 0x1020 grant_admin
# True 0x8040 fault: 0x8040 is in stack (rw): not executable
# True 0x1020 grant_admin

def make_table(base):
    return {base + 0x10 * i: name for i, name in FUNCTIONS.items()}

def attack_once(seed, layouts=256):
    rng = random.Random(seed)
    base = 0x400000 + rng.randrange(layouts) * 0x1000     # the OS picks one of `layouts` layouts
    table = make_table(base)
    f = Frame(ret=base + 0x10)                             # normal return: show_menu
    guessed = 0x400000 + 0x10 * 2                          # attacker assumes the base 0x400000
    unsafe_copy(f.mem, 0, b"A" * 8 + b"B" * 4 + guessed.to_bytes(4, "little"), stop_at_nul=False)
    try:
        return f.leave(table)
    except Segfault:
        return "crash"

results = [attack_once(s) for s in range(1000)]
# {'crash': 998, 'grant_admin': 2}

for layouts in (256, 4096):
    r = [attack_once(s, layouts) for s in range(20000)]
    print(layouts, {k: r.count(k) for k in sorted(set(r))})
# 256 {'crash': 19914, 'grant_admin': 86}
# 4096 {'crash': 19993, 'grant_admin': 7}

def attack_with_leak(seed):
    rng = random.Random(seed)
    base = 0x400000 + rng.randrange(256) * 0x1000
    table = make_table(base)
    f = Frame(ret=base + 0x10)
    leaked_ret = f.ret()                    # an information leak reveals one real address
    guessed = leaked_ret + 0x10             # same module: grant_admin is a fixed offset away
    unsafe_copy(f.mem, 0, b"A" * 8 + b"B" * 4 + guessed.to_bytes(4, "little"), stop_at_nul=False)
    try:
        return f.leave(table)
    except Segfault:
        return "crash"

res = [attack_with_leak(s) for s in range(1000)]
# {'grant_admin': 1000}
```

</details>

1. In the no-canary frame, send 10 bytes of `A` (no NUL) with `unsafe_copy`. Which fields change, and what are their values afterwards?
2. Suppose the attacker has learned the canary value (`0xa3b17900`). Build a payload that keeps the canary correct but still redirects the return value to function 2. Why does a string copy fail to deliver it, and why does a leak matter for ASLR too?
3. With the canary frame, what is the smallest number of `A` bytes (using `stop_at_nul=False`) that makes `leave()` raise `StackSmashing`? Explain the answer from the layout.
4. Re-run the ASLR demo with 65,536 layouts over 20,000 runs. How many attacks succeed, and does it match the expected rate?
5. Write a `safe_copy` variant that **checks the limit in the right place** for a buffer of 16 bytes and show lengths 14, 15 and 16 being accepted or rejected.
6. Write `trunc_copy(mem, dst, data, limit)` that copies at most `limit - 1` bytes and always writes a terminating NUL, and show that a 12-byte input leaves the saved value and the return value intact in the 8-byte frame.

<details>
<summary>Solutions</summary>

1. ```python no-run
   f = Frame()
   unsafe_copy(f.mem, 0, b"A" * 10)
   print(hex(f.saved()), f.ret())
   # 0x4141 1
   ```
   Eight bytes fill the buffer and the remaining two overwrite the low two bytes of the saved value (`0xcafe` becomes `0x4141`). The return value, 1, is untouched, so control flow is unchanged. Even a small overflow corrupts data; whether it is exploitable depends on what sits next to the buffer.
2. ```python no-run
   f = Frame(canary=0xA3B17900)
   payload = b"A" * 8 + (0xA3B17900).to_bytes(4, "little") + b"B" * 4 + (2).to_bytes(4, "little")
   unsafe_copy(f.mem, 0, payload, stop_at_nul=False)
   print(f.leave())
   # grant_admin
   ```
   The payload writes the correct canary back over itself, so the check passes. A string copy would stop at the NUL byte inside the canary (section 6), so this works only against a `memcpy`-style copy. The same logic applies to ASLR: if a leak reveals the base address, the randomisation no longer hides the target. The fixes are to remove the leak and, better, the overflow.
3. ```python no-run
   for n in range(1, 17):
       f = Frame(canary=0xA3B17900)
       unsafe_copy(f.mem, 0, b"A" * n, stop_at_nul=False)
       try:
           f.leave()
       except StackSmashing:
           print(n)
           break
   # 9
   ```
   The canary starts at offset 8 and its lowest byte is 0, so even one byte beyond the buffer (the ninth) changes it. A canary therefore detects the overflow one byte after the buffer ends, long before the return value is reached.
4. ```python no-run
   r = [attack_once(s, 65536) for s in range(20000)]
   print({k: r.count(k) for k in sorted(set(r))})
   # {'crash': 20000}
   ```
   The expected number of successes is 20000 / 65536, about 0.3, so zero is the likely result. More entropy means the blind attacker needs far more attempts, and every failed attempt is a crash someone can see.
5. ```python no-run
   for n in (14, 15, 16):
       try:
           safe_copy(bytearray(16), 0, b"C" * n, 16)
           print(n, "accepted")
       except ValueError:
           print(n, "rejected")
   # 14 accepted
   # 15 accepted
   # 16 rejected
   ```
   A 16-byte buffer holds 15 characters plus the NUL byte, so 16 characters are rejected. The limit is the size of the buffer, and the `+ 1` for the NUL is applied inside the function, once, so callers cannot forget it.
6. ```python no-run
   def trunc_copy(mem, dst, data, limit):
       n = min(len(data), limit - 1)
       mem[dst:dst + n] = data[:n]
       mem[dst + n] = 0
       return mem

   f = Frame()
   trunc_copy(f.mem, 0, b"A" * 12, BUF_LEN)
   print(bytes(f.mem[:8]), hex(f.saved()), f.leave())
   # b'AAAAAAA\x00' 0xcafe show_menu
   ```
   Seven characters and a NUL fit, the rest are dropped, and the neighbours are unchanged. Truncation is safe for memory but may change meaning, so reject when the input is a path, a name or a key.

</details>

### Heap Bugs, Integer Overflow and Format Strings

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import struct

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
# True
# alice:pw=hunter2
h.write(bob, "bob:card=1234")
# bob:card=1234

h = Heap()
a = h.alloc(); h.free(a); h.free(a)       # the bug: freed twice
x, y = h.alloc(), h.alloc()
# True
h.write(x, "owner X data")
h.write(y, "owner Y data")
# owner Y data

h = Heap()
p, q = h.alloc(), h.alloc()
h.write(q, "q:role=user")
# 0 16 q:role=user

def raw_write(heap, ptr, data):
    heap.mem[ptr:ptr + len(data)] = data       # no size check: like memcpy into a heap block

raw_write(h, p, b"A" * 16 + b"q:role=admin")
# AAAAAAAAAAAAAAAA | q:role=admin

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

h = CheckedHeap()
p = h.alloc(); h.write(p, "alice"); h.free(p)
q = h.alloc(); h.write(q, "bob")
# True bob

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
# (0, 0) (0, 1) True
try:
    h.read(p)
except RuntimeError as e:
    print(e)
# stale handle (0, 0)

for limit in (0, 2):
    h = HardenedHeap(blocks=3, quarantine=limit)
    order = []
    for _ in range(5):
        handle = h.alloc(); h.free(handle); order.append(handle[0] // 16)
    print(limit, order)
# 0 [0, 0, 0, 0, 0]
# 2 [0, 1, 2, 0, 1]

MASK32 = 0xFFFFFFFF

def u32(n):
    return n & MASK32             # keep only the low 32 bits, like a C unsigned int

count, size = 0x10000001, 16      # a client claims it will send 268,435,457 records of 16 bytes
# 4294967312 16
total = u32(count * size)         # the program allocates this many bytes...
fit = total // size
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

# out-of-bounds write at record 1 (16 bytes allocated)
try:
    print(parse_records(0x10000001, 16, [b"x" * 16] * 3, safe=True))
except OverflowError as e:
    print("rejected:", e)
# rejected: count * size does not fit in 32 bits
# 2 records stored

def s32(n):
    n &= MASK32
    return n - (1 << 32) if n & 0x80000000 else n

# -2147483648 -1
n = s32(0xFFFFFFF0)
# -16 True 4294967280

def in_bounds_bad(offset, length, buf_len=100):
    return u32(offset + length) <= buf_len        # the sum can wrap
def in_bounds_good(offset, length, buf_len=100):
    return offset <= buf_len and length <= buf_len - offset

# True False
# True True False False

big = 5_000_000_000
# 705032704 5000000000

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
# Hi hello
evil = "%x.%x.%x"
# deadbeef.41424344.7fff0010
# %x.%x.%x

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

</details>

1. With `CheckedHeap`, allocate a block, free it, then free it again. What does the second call raise, and why is that better than what plain `Heap` does?
2. Write `add_u32(a, b)` that raises `OverflowError` when the sum does not fit in 32 bits, and test `0xFFFFFFFE + 1` and `0xFFFFFFFF + 1`.
3. Confirm that `checked_total` accepts the largest count that fits with a 16-byte size and rejects one more.
4. Run `HardenedHeap(blocks=3, quarantine=1)` through six allocate-then-free cycles and print the block index of each allocation. Explain the pattern.
5. Run `sim_printf("%x%x%x%x", [], stack)`. What happens, and what does it show about the template being the attacker's?
6. Using `buggy_copy`, find the smallest name length that corrupts the level. Then write `fixed_copy` that rejects exactly that length and show that the level stays 5 for lengths 6 to 9.

<details>
<summary>Solutions</summary>

1. ```python no-run
   h = CheckedHeap()
   a = h.alloc(); h.free(a)
   try:
       h.free(a)
   except RuntimeError as e:
       print(e)
   # invalid or double free of 0
   ```
   The checking allocator knows block 0 is no longer live and refuses. Plain `Heap` would silently put the block on the free list a second time and later hand it to two owners.
2. ```python no-run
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
3. ```python no-run
   print(checked_total(MASK32 // 16, 16))
   # 4294967280
   try:
       checked_total(MASK32 // 16 + 1, 16)
   except OverflowError:
       print("overflow")
   # overflow
   ```
   `MASK32 // 16` is the largest count whose product with 16 still fits, so it is accepted and one more is rejected. Exact boundaries are how overflow checks are verified.
4. ```python no-run
   h = HardenedHeap(blocks=3, quarantine=1)
   order = []
   for _ in range(6):
       handle = h.alloc(); h.free(handle); order.append(handle[0] // 16)
   print(order)
   # [0, 1, 0, 1, 0, 1]
   ```
   A freed block waits behind one other free before it can be reused, so blocks 0 and 1 alternate. Block 2 is never touched because the free list is last-in-first-out and always offers the most recently released block first. Real quarantines are larger and break such predictable patterns.
5. ```python no-run
   try:
       print(sim_printf("%x%x%x%x", [], stack))
   except IndexError as e:
       print("IndexError:", e)
   # IndexError: list index out of range
   ```
   Three `%x` directives print the three stack values; the fourth runs off the end. The template decides how much the function reads, so letting the user supply it lets them walk the stack. In C there is no `IndexError`: it would keep reading whatever memory follows.
6. ```python no-run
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

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Stack Overflows and Their Defences](01-stack-overflows-and-defences.md) · [Heap Bugs, Integer Overflow and Format Strings](02-heap-bugs-and-integer-overflow.md)
