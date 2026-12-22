# Memory Safety, Side Channels and Zero Trust: Exercises

These problems go with the [Memory Safety, Side Channels and Zero Trust lesson](README.md). Try each one before opening its solution.

<details>
<summary>Setup code the solutions use (copied from the lessons)</summary>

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
# b'hello\x00' 0xcafe show_menu

f = Frame()
payload = b"A" * 12 + b"\x02"
unsafe_copy(f.mem, 0, payload)
# 0x41414141 2 grant_admin
# 41 41 41 41 41 41 41 41 41 41 41 41 02 00 00 00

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
# {'crash': 998, 'grant_admin': 2}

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

# (277, b'REC\xdd\xfa\x03acC\xf2\x03ac')
# [364, 277, 137, 154, 796]
# (None, None)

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

# (10, [(2, 300)])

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

# (b'k7q2xm9d', 256)
# (b'aaaaaaaa', 288)
# 2821109907456

counts = {c: naive_equal(b"k" + c.encode() + b"??????", SECRET)[1] for c in "7ab"}
# {'7': 3, 'a': 2, 'b': 2}

# True False

def victim(secret_byte, cache):
    cache.add(secret_byte)            # the victim reads table[secret_byte]: that line is now cached

def probe(cache):
    """Attacker times a read of every line: hit = 1 unit, miss = 100 units (made-up costs)."""
    return [1 if line in cache else 100 for line in range(256)]

cache = set()
victim(0x5A, cache)
times = probe(cache)
# 90 255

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

</details>

## Problems

### Memory Safety, Side Channels and Zero Trust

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

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Memory Safety, Side Channels and Zero Trust](01-memory-safety-and-side-channels.md)
