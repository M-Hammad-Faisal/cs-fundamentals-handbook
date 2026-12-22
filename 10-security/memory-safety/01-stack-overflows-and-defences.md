# Stack Overflows and Their Defences: Bounds Checks, Canaries, NX and ASLR

**Prerequisites:** [Threat modeling](../threat-modeling/README.md), [stack, heap and memory](../../00-foundations/computer-basics/memory-stack-heap.md) and [a tiny CPU: assembly and pipelining](../../00-foundations/computer-architecture/02-a-tiny-cpu-assembly-and-pipelining.md). **You will learn:** why memory-unsafe languages produce so many serious vulnerabilities, how writing past the end of a buffer can change where a function returns, and how bounds checks, stack canaries, non-executable memory and ASLR each make that harder. Everything dangerous is **simulated** with a `bytearray` standing in for memory; nothing here touches real software, and the lesson is about **defence**: seeing a bug precisely is how you learn to prevent it.

## 1. In plain words

Picture a row of numbered mailboxes. You are allowed to put a letter in boxes 1 to 8. A careless clerk puts a nine-page document through the slot and the ninth page lands in box 9, which belongs to someone else. Nobody checked. That is a **buffer overflow**: a program writes more data into a fixed-size area than it can hold, and the extra bytes overwrite whatever sits next to it.

In languages such as **C and C++** the program is trusted to stay inside its boxes: an array has no hidden length check. These are **memory-unsafe** languages. Their speed and control made them the foundation of operating systems, browsers and databases, but a single slip becomes a security hole, because the neighbouring memory may hold a **return address** (where the CPU goes next) or a secret.

In **memory-safe** languages the language itself checks every access, or the compiler proves it is fine. Overflowing a Python list raises `IndexError`; it never silently corrupts a neighbour. Several large vendors have reported that a large share of the serious vulnerabilities they fix each year are memory-safety bugs in C and C++ code. The exact percentage differs by vendor, product and year, so treat any single number with care, but the pattern is consistent.

## 2. What goes wrong, in one table

| Bug | Everyday picture | What the attacker gains |
|-----|------------------|--------------------------|
| Stack buffer overflow | Document too big for its mailbox | Overwrite neighbours: saved values, return address |
| Heap overflow | Same, in a shared storage room | Corrupt another object's data or its function pointers |
| Use-after-free | Using a locker after handing back the key | Read or write data now owned by someone else |
| Integer overflow | A car odometer rolling past 999999 to 000000 | A "too small" size passes a check, then too much is written |
| Format string | Letting a caller choose the template of a form letter | Read or write memory through `%x` and `%n` |

This lesson covers the first row in depth. The [heap lesson](02-heap-bugs-and-integer-overflow.md) covers the rest.

## 3. A simulated stack frame and a buffer overflow

When a function runs, the CPU keeps its local variables, a saved value from the caller and the **return address** in one **stack frame**. On the usual layout they sit side by side, and the buffer is at the lower address, so writing past its end walks *towards* the saved value and the return address.

```text
low address  [ buf (8 bytes) | saved value (4) | return address (4) ]  high address
              ^ the copy starts here and runs upwards ------------->
```

We model that with a `bytearray`. The "return address" is an index into a small function table, which is enough to show control flow changing:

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

The root cause is a single missing check: **the copy never asked how big the destination was**. C functions such as `strcpy`, `gets` and `sprintf` have this flaw by design, which is why many projects and coding guidelines ban or restrict them.

## 4. Sweeping the boundary: what each extra byte damages

The best way to feel an overflow is to send every length from 7 to 16 and watch which fields change. This is also exactly the boundary testing a tester or fuzzer does:

```python
print("len  saved      ret  outcome")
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
```

Read it as three zones:

- **7 and 8 bytes**: inside the buffer, nothing is damaged. (A real C string also needs one byte for the terminating NUL, so 8 characters would already be one too many; our simulated copy leaves the NUL out.)
- **9 to 12 bytes**: the saved value is corrupted one byte at a time, but control flow is unchanged. The program may misbehave later, silently.
- **13 bytes and more**: the return value changes. With filler bytes the new value points nowhere, so the program crashes; with a carefully chosen byte, as in the payload above, it points at something useful to an attacker.

Two lessons come out of the table. First, a **one-byte** overflow (length 9) already corrupts data, which is why off-by-one errors matter. Second, a crash is the *good* outcome of an overflow; the dangerous case is the one that appears to work.

## 5. Defence 1: bounds checking (fix the bug)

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
```

The frame is untouched. The boundary test shows the `+ 1`: an 8-byte buffer holds at most 7 characters plus the terminating NUL. Forgetting that byte is the classic off-by-one. There are two policies for too-long input: **reject** it (as above) or **truncate** it (`strncpy`-style, see Practice 6). Rejecting is usually safer, because silently cutting a path or a username can change its meaning.

Memory-safe languages perform this check for you on every index; in C you must remember it every time, in every function, forever.

## 6. Defence 2: stack canaries (detect the damage)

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

The overflow still happened (the `41` bytes are over the canary and the saved value), but the check fires first and the program stops instead of returning into `grant_admin`. The return value (the last four bytes) was never reached. A crash is a far better outcome than a takeover, though it still means the service goes down.

The canary is random per run (or per process) so the attacker cannot simply include the right value, and real implementations put a NUL byte in it so string copies cannot reproduce it. Two things limit canaries:

```python
leaked = 0xA3B17900                      # suppose a separate bug revealed the canary
payload = b"A" * 8 + leaked.to_bytes(4, "little") + b"B" * 4 + (2).to_bytes(4, "little")

f = Frame(canary=leaked)
unsafe_copy(f.mem, 0, payload)                          # a string copy stops at the NUL in the canary
print(f.mem.hex(" "))
# 41 41 41 41 41 41 41 41 00 79 b1 a3 fe ca 00 00 01 00 00 00
print(f.leave())
# show_menu

f = Frame(canary=leaked)
unsafe_copy(f.mem, 0, payload, stop_at_nul=False)       # a memcpy-style copy does not stop
print(f.leave())
# grant_admin
```

First, the NUL byte in the canary really does stop a *string* copy: the copy halted at the zero byte and the return value was never reached. Second, a `memcpy`-style copy (for example, a network read of a given length) does not stop, and an attacker who has **read the canary** through another bug writes it straight back, so the check passes. A canary also does nothing against bugs that write to a chosen location without a linear overflow.

## 7. Defence 3: non-executable memory (NX)

Early attacks put their own machine code into the buffer and pointed the return address at it. **Non-executable memory** (called NX, DEP or W^X, "write xor execute") stops that: a page of memory can be writable or executable, but not both. The CPU refuses to run bytes from a data page. The next code models a machine with two regions and a permission check on every jump:

```python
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
```

With NX off, a jump into the stack runs attacker-supplied bytes. With NX on, that jump faults, but a jump to code that is **already there and already executable** (`0x1020`) still works. Attackers answered NX by reusing existing code, which leads to the next section.

## 8. Code reuse and return-oriented programming (prose only)

**Return-oriented programming (ROP)** is the name for chaining small pieces of code that already exist in the program or its libraries. Each piece ends in a return instruction, so an attacker who controls a run of return addresses on the stack can make the CPU execute piece after piece, each doing a tiny job, without injecting any code at all. Because every byte executed is legitimate, executable code, NX does not object. This lesson deliberately contains no working technique and no real addresses; the point for a defender is conceptual:

- NX alone does not end stack-smashing attacks; it changes the attacker's method.
- Code reuse needs to know **where the existing code is**. That is exactly the gap ASLR attacks.
- Hardware and compiler features that check where a return goes (shadow stacks, control-flow integrity, pointer authentication) target this step. They are available on some platforms; coverage and cost vary, so check what your own toolchain and CPU support rather than assuming.

Related names you will meet: **information leak** (a bug that reveals an address or a canary), **heap spraying** (filling a large part of the heap with copies of attacker data to raise the chance that a guessed address lands on it) and **type confusion** (making the program treat an object of one type as another). They are covered in prose in the [heap lesson](02-heap-bugs-and-integer-overflow.md) and the topic overview.

## 9. Defence 4: ASLR (make the target move)

**ASLR** (address space layout randomisation) loads the program, its libraries, the stack and the heap at randomised addresses on each run, so an attacker cannot hard-code "the address of `grant_admin`". The next demo randomises where the function table sits, and an attack that hard-codes one guess works only when the guess happens to be right:

```python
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
print({k: results.count(k) for k in sorted(set(results))})
# {'crash': 998, 'grant_admin': 2}
```

In 1000 simulated runs the hard-coded address worked twice (the layout happened to match) and the other 998 times the program crashed. That is the real trade-off of ASLR: it turns a reliable attack into a gamble, and the failed attempts are crashes that monitoring can notice. (This demo copies with `stop_at_nul=False`, like `memcpy` or a network read, because real addresses often contain NUL bytes that would stop a string copy.)

More randomness means worse odds for a blind guess. Compare 256 layouts with 4096, over 20,000 runs each:

```python
for layouts in (256, 4096):
    r = [attack_once(s, layouts) for s in range(20000)]
    print(layouts, {k: r.count(k) for k in sorted(set(r))})
# 256 {'crash': 19914, 'grant_admin': 86}
# 4096 {'crash': 19993, 'grant_admin': 7}
```

The successes drop from about 1 in 256 to about 1 in 4096, as the arithmetic predicts. Real systems have far more bits of randomness than this toy, and on some (especially 32-bit) platforms noticeably fewer, which is one reason attackers have succeeded by simply retrying.

What ASLR cannot survive is a **leak**. If a bug reveals one real address, every other address in the same module is at a fixed offset from it:

```python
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
print({k: res.count(k) for k in sorted(set(res))})
# {'grant_admin': 1000}
```

With the leak, all 1000 layouts fall. The randomisation was never the real obstacle; the leak removed it. That is why defenders treat information leaks as serious bugs in their own right.

## 10. Why these raise the cost without removing the bug

Every defence above except bounds checking leaves the **bug** in place. Each one adds a hurdle: the attacker needs a way to leak the canary, a way to find the randomised addresses and a chain of existing code snippets to run. Skilled attackers combine several bugs to clear all the hurdles, and the protections are only as strong as the weakest link. Defence in depth is right, but the lasting fix is to remove the bug (bounds checks) or the whole class (a memory-safe language, see [the second topic](../fuzzing-and-memory-safe-languages/README.md)).

| Defence | Stops | Does not stop |
|---------|-------|---------------|
| Bounds check | The overflow itself | Logic bugs elsewhere |
| Canary | Linear overflow reaching the return value | A leaked canary, non-linear writes |
| NX | Running injected data | Reusing existing code |
| ASLR | Hard-coded addresses | Leaks, brute force with restarts |

## 11. What changes in real systems

- **Compilers add the checks.** Most mainstream toolchains can insert canaries, mark stacks non-executable and build position-independent code so ASLR works. Some are on by default (Microsoft's compiler enables its `/GS` stack check by default, and many Linux distributions configure their compilers similarly), but embedded and older systems may lack them, so check your build flags rather than assume.
- **Safer library functions.** Size-aware functions (`snprintf`, `strlcpy` where available, length-prefixed strings, C++ `std::string` and `std::vector::at`) remove the main source of these bugs for new code.
- **Crashes are signals.** A canary abort or a segmentation fault from an input is a security event: log it, keep the input and treat repeated crashes from one source as probing.
- **Sandboxing.** Run parsers for untrusted files in a process with few privileges, so that a successful attack gains little.
- **Real frames are bigger.** Real stacks hold registers, alignment padding and many locals, and the layout depends on the compiler and platform. The simulation keeps only the idea.

## 12. Common mistakes

- Calling `strcpy`, `gets` or `sprintf` on data of unknown size, instead of size-checked alternatives.
- Forgetting the byte for the terminating NUL when computing how much fits.
- Treating canaries, NX and ASLR as a fix. They make exploitation harder but leave the bug.
- Truncating silently instead of rejecting, so that a long input changes meaning (a path, a user name).
- Leaking pointers or stack contents in error messages and logs, which hands over canary values and addresses.
- Ignoring crashes found in testing because "it only crashes".
- Testing only typical sizes and never the exact boundary values (7, 8 and 9 for an 8-byte buffer).

## 13. Two real-world examples

Both are illustrative scenarios, not reports of specific incidents.

**Example 1: A network service that echoes names.** A small server copies a client-supplied name into a fixed local buffer before printing a greeting, trusting the length given by the client. Testers send names of length 7, 8 and 9 and see nothing, but a name of 40 bytes crashes the service. The crash itself is the evidence: it means the saved frame data was overwritten. Compiling with canaries turns the silent corruption into a clean abort and an alert, while the actual fix is a length check or a safer string type. If the crash can be repeated by any anonymous client, it is also a denial-of-service bug, even before anyone studies exploitability.

**Example 2: A file viewer that parses a header.** A viewer reads a header whose length field says how many bytes of metadata follow and copies them into a stack buffer. A malformed file claims a metadata length larger than the buffer. On a system with canaries and ASLR the viewer crashes when opening the file, which a user reports as "the program closes when I open this file". Treating that crash report as a security finding (reduce the file, find the missing check, add a regression test) is what separates a patched bug from one an attacker later weaponises.

## 14. Practice

1. In the no-canary frame, send 10 bytes of `A` (no NUL) with `unsafe_copy`. Which fields change, and what are their values afterwards?
2. Suppose the attacker has learned the canary value (`0xa3b17900`). Build a payload that keeps the canary correct but still redirects the return value to function 2. Why does a string copy fail to deliver it, and why does a leak matter for ASLR too?
3. With the canary frame, what is the smallest number of `A` bytes (using `stop_at_nul=False`) that makes `leave()` raise `StackSmashing`? Explain the answer from the layout.
4. Re-run the ASLR demo with 65,536 layouts over 20,000 runs. How many attacks succeed, and does it match the expected rate?
5. Write a `safe_copy` variant that **checks the limit in the right place** for a buffer of 16 bytes and show lengths 14, 15 and 16 being accepted or rejected.
6. Write `trunc_copy(mem, dst, data, limit)` that copies at most `limit - 1` bytes and always writes a terminating NUL, and show that a 12-byte input leaves the saved value and the return value intact in the 8-byte frame.

<details>
<summary>Solutions</summary>

1. ```python
   f = Frame()
   unsafe_copy(f.mem, 0, b"A" * 10)
   print(hex(f.saved()), f.ret())
   # 0x4141 1
   ```
   Eight bytes fill the buffer and the remaining two overwrite the low two bytes of the saved value (`0xcafe` becomes `0x4141`). The return value, 1, is untouched, so control flow is unchanged. Even a small overflow corrupts data; whether it is exploitable depends on what sits next to the buffer.
2. ```python
   f = Frame(canary=0xA3B17900)
   payload = b"A" * 8 + (0xA3B17900).to_bytes(4, "little") + b"B" * 4 + (2).to_bytes(4, "little")
   unsafe_copy(f.mem, 0, payload, stop_at_nul=False)
   print(f.leave())
   # grant_admin
   ```
   The payload writes the correct canary back over itself, so the check passes. A string copy would stop at the NUL byte inside the canary (section 6), so this works only against a `memcpy`-style copy. The same logic applies to ASLR: if a leak reveals the base address, the randomisation no longer hides the target. The fixes are to remove the leak and, better, the overflow.
3. ```python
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
4. ```python
   r = [attack_once(s, 65536) for s in range(20000)]
   print({k: r.count(k) for k in sorted(set(r))})
   # {'crash': 20000}
   ```
   The expected number of successes is 20000 / 65536, about 0.3, so zero is the likely result. More entropy means the blind attacker needs far more attempts, and every failed attempt is a crash someone can see.
5. ```python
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
6. ```python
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

## 15. Check yourself

1. What is a buffer overflow, in one sentence, and what single missing check causes it?
2. Why is a one-byte overflow still dangerous?
3. What does a stack canary detect, and what does it not prevent?
4. Why does a NUL byte in the canary help against string copies, and when does that help vanish?
5. What does non-executable memory stop, and why did it not end stack-smashing attacks?
6. In one or two sentences, what is return-oriented programming and what does it tell a defender?
7. Why do NX and ASLR raise the attacker's cost without removing the bug?
8. Why is an information leak so valuable to an attacker, and what is the lasting fix for the whole bug class?

<details>
<summary>Answers</summary>

1. A program writes more data into a fixed-size area than it holds, overwriting neighbouring memory; the cause is that the copy never checks the destination's size.
2. It can change the low byte of a saved value, a length field or a flag next to the buffer, and in the simulation one byte was enough to redirect the return value. Corruption is dangerous even when it does not crash.
3. It detects that a linear overflow changed the value placed before the saved data, so the function can abort before returning to a corrupted address. It does not remove the overflow, does not stop the crash, and fails if the attacker can read the canary or write elsewhere without touching it.
4. A string copy stops at the first NUL byte, so it cannot write a canary that contains one. The help vanishes when the copy is length-based (`memcpy`, a network read) and the attacker already knows the canary.
5. NX stops bytes in a data page from being executed. Attackers switched to reusing code that is already executable, so control-flow hijacking survived.
6. It chains small existing pieces of code, each ending in a return, by controlling a series of return addresses. A defender learns that preventing code injection is not enough and that hiding addresses and checking where returns go also matter.
7. NX stops injected data from being executed and ASLR hides addresses, so the attacker needs extra steps (code reuse, a leak), but the underlying memory error remains and can be combined with other bugs.
8. A leak reveals a canary or a real address, which defeats canaries and ASLR at once. The lasting fix is to remove the bug (bounds checks) or the whole class by using a memory-safe language, with the other defences as backup.

</details>

[Back to Security](../README.md)
