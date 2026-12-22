# Cache and Speculation Side Channels

**Prerequisites:** [CPU caches and the memory hierarchy](../../00-foundations/computer-basics/cpu-caches-and-memory-hierarchy.md) and [a tiny CPU: assembly and pipelining](../../00-foundations/computer-architecture/02-a-tiny-cpu-assembly-and-pipelining.md) (for branch prediction). **You will learn:** how a CPU cache turns "which memory did you touch" into "how long did a read take", how a Flush+Reload style probe and a Prime+Probe style probe recover a secret index, and how speculative execution (the idea behind **Spectre** and **Meltdown**) can leave secret-dependent traces in the cache even though the program's results are rolled back. Everything runs on a **toy cache and a toy CPU that count costs** instead of measuring time, so the outputs are exact. It is defensive education: the model leaks a made-up secret from a made-up memory array and touches no real system.

## 1. In plain words

A library keeps a small desk of recently used books next to you (the **cache**) and a huge warehouse far away (main memory). Fetching a book from the desk takes a second; from the warehouse, a minute. Suppose someone else shares your desk. They cannot see which book you read, but if they ask for every book in the library afterwards and notice that exactly one comes back in a second, they know which one **you** just used.

That is a **cache side channel**: the victim's memory access pattern is secret-dependent (it looked up `table[secret]`), the access leaves the line "warm", and a second program that shares the cache can tell which line is warm by timing its own reads.

Speculation adds a twist. A CPU does not wait: it **guesses** the outcome of a decision (a branch) and starts working ahead. If the guess was wrong, it throws the results away (so your program's answers are correct). But the cache is **not** wiped, so work done on a wrong guess can leave a trace that the other program can read. Spectre and Meltdown, disclosed publicly in 2018, are families of attacks built on this.

Our model uses made-up units: a cache hit costs 1, a miss costs 100. Real hardware has noise and real latencies, and real attacks repeat measurements; the **logic** is identical.

## 2. A toy cache

We model a small **set-associative** cache: memory is split into 64-byte lines; each line maps to one **set** (by its address); each set holds a few lines (the **ways**) and evicts the least recently used one when full.

```python
HIT, MISS = 1, 100

class Cache:
    """A tiny set-associative cache with LRU replacement. Costs are made-up units, not real timings."""
    def __init__(self, sets=64, ways=4, line=64):
        self.sets, self.ways, self.line = sets, ways, line
        self.rows = [[] for _ in range(sets)]      # each row lists tags, most recently used last

    def locate(self, addr):
        block = addr // self.line
        return block % self.sets, block // self.sets   # (set index, tag)

    def access(self, addr):
        s, tag = self.locate(addr)
        row = self.rows[s]
        if tag in row:
            row.remove(tag)
            row.append(tag)
            return HIT
        if len(row) == self.ways:
            row.pop(0)                              # evict the least recently used line
        row.append(tag)
        return MISS

    def flush(self, addr):
        s, tag = self.locate(addr)
        if tag in self.rows[s]:
            self.rows[s].remove(tag)

c = Cache()
print([c.access(0), c.access(0), c.access(64), c.access(64)])
# [100, 1, 100, 1]
c.flush(0)
print(c.access(0))
# 100
print(c.locate(0), c.locate(64), c.locate(64 * 64))
# (0, 0) (1, 0) (0, 1)
```

The first access to an address is a miss (100), the second a hit (1). After `flush` it is a miss again. Addresses 0 and `64 * 64` have the same set index 0 (and different tags 0 and 1): they **compete** for the same set. That competition is the basis of Prime+Probe, so let us see it. With 4 ways, a fifth line in one set pushes the least recently used one out:

```python
c = Cache()
stride = c.sets * c.line                   # addresses this far apart share a set
print([c.access(i * stride) for i in range(5)])
# [100, 100, 100, 100, 100]
print([c.access(i * stride) for i in range(5)])
# [100, 100, 100, 100, 100]
c = Cache()
print([c.access(i * stride) for i in range(4)], c.access(0), c.access(4 * stride), c.access(0), c.access(stride))
# [100, 100, 100, 100] 1 100 1 100
```

Cycling through five lines in a four-way set misses every time (each access evicts exactly the line needed next, a known LRU worst case). In the last line, after filling four lines, touching line 0 keeps it warm; the fifth line then evicts the least recently used one, which is line 1 (`stride`), so re-reading it is a miss while line 0 is still a hit.

## 3. Flush+Reload: finding which line the victim touched

Suppose a victim looks up `table[secret]` in a table the attacker can also read (for example, shared library code or deduplicated memory). Each table entry sits on its own cache line.

The attack in three steps:

1. **Flush** every table line from the cache.
2. Let the **victim** run (it reads one line, which becomes cached).
3. **Reload**: read every table line and note the cost. The one cheap read (1) is the line the victim used.

```python
TABLE = 0x10000                              # shared table: 16 entries, one cache line each

def victim_lookup(cache, nibble):
    cache.access(TABLE + nibble * 64)        # secret-dependent memory access

def flush_reload(secret_nibble):
    cache = Cache()
    for v in range(16):
        cache.flush(TABLE + v * 64)          # 1. flush
    victim_lookup(cache, secret_nibble)      # 2. victim runs
    return [cache.access(TABLE + v * 64) for v in range(16)]   # 3. reload and time

t = flush_reload(0xA)
print(t)
# [100, 100, 100, 100, 100, 100, 100, 100, 100, 100, 1, 100, 100, 100, 100, 100]
print(t.index(min(t)), t.count(MISS))
# 10 15
```

Fifteen reads were slow (100) and one was fast (1): index 10, which is `0xA`. The attacker never saw the victim's output; they only timed their own reads.

One lookup reveals 4 bits (one of 16 entries). A byte is two nibbles, so two rounds recover a byte:

```python
def recover_bytes(secret):
    out = bytearray()
    for byte in secret:
        hi = flush_reload(byte >> 4)         # victim looks up the high nibble
        lo = flush_reload(byte & 15)         # then the low nibble
        out.append(hi.index(HIT) * 16 + lo.index(HIT))
    return bytes(out)

print(recover_bytes(b"Key42"))
# b'Key42'
```

Real cryptographic code that used large secret-indexed lookup tables (the classic example is table-based AES implementations) was attacked with exactly this style of probing, which is why modern implementations avoid secret-dependent table indices or use dedicated CPU instructions.

## 4. Prime+Probe: when the attacker does not share the data

Flush+Reload needs shared memory. **Prime+Probe** does not: the attacker only needs to share the **cache**. They fill (prime) every set with their own lines, let the victim run, then time re-reading their own lines. If the victim touched a line that maps to set `s`, it evicted one of the attacker's lines there, so the attacker's re-read of set `s` is slow.

```python
ATT = 0x40000                                # the attacker's own buffer

def prime_probe(secret_nibble):
    cache = Cache()
    for s in range(cache.sets):
        for w in range(cache.ways):
            cache.access(ATT + (w * cache.sets + s) * 64)   # prime: fill every way of every set
    victim_lookup(cache, secret_nibble)                    # victim evicts one attacker line
    cost = []
    for s in range(cache.sets):
        cost.append(sum(cache.access(ATT + (w * cache.sets + s) * 64) for w in range(cache.ways)))
    return cost, cache

cost, cache = prime_probe(11)
slow = [s for s, c in enumerate(cost) if c > cache.ways * HIT]
print(sorted(set(cost)), slow)
# [4, 400] [11]
base_set = (TABLE // 64) % cache.sets
print(cache.locate(TABLE + 11 * 64)[0], (slow[0] - base_set) % cache.sets)
# 11 11
```

Almost every set cost 4 (four hits); exactly one set cost **400**, set 11, which is where the victim's line `TABLE + 11 * 64` lives. Subtracting the table's base set gives the secret, 11.

Why 400 and not 103? When the probe re-reads the first line of that set (which was the least recently used and was evicted), the miss evicts the *next* least recently used line, which the probe needs next, and so on: the whole set misses. Real attackers choose their probe order carefully to avoid this self-eviction, but it does not change the point: one set stands out.

Prime+Probe works across processes and, in cloud settings, in principle across virtual machines sharing a physical cache (it needs no shared memory, only shared hardware). It is noisier than Flush+Reload because other programs also touch the cache.

## 5. A toy speculative CPU

Now the harder idea. Consider this code, a **bounds check**:

```
if x < array1_size:
    y = array2[ array1[x] * 64 ]      # secret-dependent index into a probe array
```

A correct program never reads `array1[x]` when `x` is out of bounds. But the CPU does not know `x < array1_size` yet if `array1_size` has to be fetched from slow memory. So it **predicts** (based on past outcomes) that the branch will be taken and runs the body speculatively. When the real answer arrives (not taken), the CPU discards the register results. But the body already **touched the cache line `array2[secret * 64]`**, and that trace remains.

We model it with the toy cache above (with 256 sets so 256 probe lines each have their own set) and a simple predictor (a 2-bit saturating counter: it predicts "taken" once it has seen the branch taken at least twice recently):

```python
class Predictor:
    def __init__(self):
        self.counter = 0                       # 0..3; predicts "taken" when 2 or more
    def predict(self):
        return self.counter >= 2
    def update(self, taken):
        self.counter = min(3, self.counter + 1) if taken else max(0, self.counter - 1)

ARRAY1_SIZE = 8
SIZE_ADDR = 0x1000                             # where the bound lives in memory
PROBE = 0x100000                               # array2: one cache line per possible byte value
# array1 is the first 8 bytes; the bytes after it are a secret that must never be read via array1
memory = bytearray(b"\x01\x02\x03\x04\x05\x06\x07\x08" + b"S3cret!")

class Machine:
    def __init__(self):
        self.cache = Cache(sets=256, ways=4)
        self.pred = Predictor()
        self.speculated = 0

    def victim(self, x, mode="vulnerable"):
        """if x < ARRAY1_SIZE: touch PROBE[array1[x] * 64]. Returns the architectural result."""
        resolve_cost = self.cache.access(SIZE_ADDR)      # slow if the bound is not cached
        taken_predicted = self.pred.predict()
        actual = x < ARRAY1_SIZE
        if mode == "masked":
            x &= ARRAY1_SIZE - 1                         # mitigation: force the index in range
        # Speculation only gets ahead if the branch resolves slowly and the predictor guessed "taken"
        if taken_predicted and resolve_cost == MISS and mode != "fenced":
            self.speculated += 1
            self.cache.access(PROBE + memory[x] * 64)    # runs even when x is out of bounds
        self.pred.update(actual)
        if actual:
            v = memory[x]
            self.cache.access(PROBE + v * 64)
            return v
        return None                                      # architecturally, nothing is read

    def probe_hits(self):
        return [v for v in range(256) if self.cache.access(PROBE + v * 64) == HIT]
```

Read `victim` carefully. When `x` is out of bounds, the **architectural** result is `None`: no value is returned, no exception, nothing read. The only trace is that the speculative body touched `PROBE + memory[x] * 64`.

The attacker's procedure:

1. **Train** the predictor by calling the victim with in-bounds `x` several times, so it predicts "taken".
2. **Flush** the probe array and the bound (so the branch resolves slowly and a speculation window opens).
3. Call the victim with the out-of-bounds `x` (here 8, the first secret byte).
4. **Probe** the 256 lines; the one fast line is the secret byte value.

```python
def attack(index, mode="vulnerable", trains=6, flush_size=True):
    m = Machine()
    for i in range(trains):
        m.victim(i % ARRAY1_SIZE, mode)                  # 1. train: in-bounds calls
    m.speculated = 0
    for v in range(256):
        m.cache.flush(PROBE + v * 64)                    # 2. flush the probe array...
    if flush_size:
        m.cache.flush(SIZE_ADDR)                         #    ...and the bound
    result = m.victim(index, mode)                       # 3. out-of-bounds call
    return result, m.speculated, m.probe_hits()          # 4. probe

print(attack(8))
# (None, 1, [83])
print(chr(attack(8)[2][0]))
# S
secret = bytes(attack(8 + i)[2][0] for i in range(7))
print(secret)
# b'S3cret!'
```

The victim returned `None` (it never architecturally read anything), the CPU speculated once, and exactly one probe line was fast: value 83, which is `S`. Repeating for the following indices recovered the whole secret `S3cret!`, 7 bytes, **without the program ever returning them**. This is the core idea of Spectre variant 1 (a bounds-check bypass), shrunk to a few lines. Real attacks have to deal with noise, with training the predictor reliably and with finding a useful "gadget" (a code sequence like the body above) in the victim.

## 6. When the attack fails (and what that teaches)

Each ingredient is necessary. Remove one and the leak disappears:

```python
for t in range(4):
    print(t, attack(8, trains=t)[1:])
# 0 (0, [])
# 1 (0, [])
# 2 (1, [83])
# 3 (1, [83])
print(attack(8, flush_size=False))
# (None, 0, [])
```

With 0 or 1 training calls the predictor still says "not taken" and the CPU does not speculate into the body. With 2 or more it does. And if the attacker does not flush the bound, the branch resolves fast (a cache hit), so there is no window and nothing is speculated. These are **modelling choices**, but they match the real pattern: attackers must set up the predictor and widen the speculation window.

Now the mitigations, each modelled in `victim`:

```python
print(attack(8, "fenced"))
# (None, 0, [])
print([attack(8 + i, "masked")[2] for i in range(7)])
# [[1], [2], [3], [4], [5], [6], [7]]
```

- **Fenced** (a speculation barrier, the idea behind instructions such as `lfence` on x86): the CPU does not run the body until the branch is resolved. No speculation, nothing in the cache, no leak.
- **Masked** (index masking, used in some software mitigations): the index is forced into range *before* it can be used, so even the speculative read stays inside `array1`. The probe now shows only values from the legal array (1 to 7), never the secret. The check is replaced by arithmetic that holds even on the wrong path.

## 7. Meltdown, carefully

Spectre-style attacks trick a program into reading data **it is allowed to access in principle** (the victim's own memory) in a way the program would never do. **Meltdown** was a different flaw in many processors at the time: the CPU could execute a load from memory the current code was *not* allowed to access (kernel memory, say) before the permission check finished, and the dependent instructions left the same kind of cache trace; the permission fault arrived afterwards and the results were thrown away. The same probe (section 3) then read the secret.

The fixes were a mix of operating-system changes (making kernel memory unmapped while user code runs, at some performance cost), compiler and browser changes, microcode updates, and new processor designs. The specific details differ by processor family and have changed over time, so check vendor documentation rather than relying on any single summary. The enduring lessons are:

- **Hardware optimisations are part of the attack surface.** A language-level bounds check or an OS permission check does not stop information flowing through microarchitectural state.
- **Correct results are not enough.** The attack succeeded while every architectural result was right.
- **Mitigations cost performance**, which is why they are adopted unevenly.

## 8. Other channels, named

- **Rowhammer:** on some DRAM chips, repeatedly reading neighbouring memory rows has been shown to flip bits in adjacent rows, which can break isolation with no software bug; mitigations include refresh-rate changes, error-correcting memory and hardware defences, with varying success.
- **Power and electromagnetic analysis:** the power a chip draws, or the radio emissions it makes, depend on the data it processes. Smart cards and hardware security devices are tested against this.
- **Acoustic channels:** the faint noise of electronic components has been shown to carry information in research settings.
- **Network traffic analysis and compression oracles:** see the table in the [concept page](README.md).

These all follow the same pattern as this lesson: a physical or microarchitectural effect that depends on a secret, and an observer who measures it.

## 9. What changes in real systems

- **Shared hardware is the risk.** The attacks need the attacker's code to run near the victim: another process, another virtual machine on the same host, a script in the same browser process. Isolation (separate processes, separate machines, site isolation in browsers) reduces what a neighbour can observe.
- **Browsers** reduced the precision of timers and limited some shared-memory features after these attacks, and moved sites into separate processes so one site's script cannot read another's memory even through a speculative read.
- **Operating systems and compilers** gained mitigations such as isolating kernel memory, barriers at risky spots and safer code generation for indirect jumps; processors added new controls and later designs fixed some behaviours in hardware.
- **Cryptographic libraries** avoid secret-dependent branches and table indices (lesson 1), so there is no secret-dependent footprint to probe.
- **Cloud providers** control which tenants share cores and caches for the most sensitive workloads, and patch hosts. As an application developer you rarely fix these yourself, but you should keep systems patched and know the risk model.

## 10. Common mistakes

- Thinking "no output was produced, so nothing leaked": the leak is in the side effect.
- Believing a software bounds check alone stops Spectre-style leaks: the check can be bypassed speculatively.
- Thinking side channels need physical access: cache attacks run from another process, VM or browser script.
- Assuming the cache model here is the real timing: real hits and misses are noisy, vary by processor and need many repeats.
- Disabling or skipping mitigations on shared machines for performance without understanding the exposure.
- Putting secret-dependent array indices in cryptographic code ("it is just a table lookup").
- Treating one mitigation as complete: defence is layered (software, OS, hardware, isolation).

## 11. Two real-world examples

Both are illustrative scenarios, not reports of specific incidents.

**Example 1: A shared cloud host.** Two customers run virtual machines on the same physical server. One customer's code repeatedly primes the shared last-level cache and times its reads; the other customer's workload decrypts data with a table-based routine. In a lab, researchers have shown that this kind of cache probing can leak key material across such boundaries under suitable conditions. Providers respond with scheduling and isolation controls for sensitive tenants, and the library vendor responds with a constant-time implementation that has no secret-dependent lookups, so there is nothing to probe.

**Example 2: A web page and a browser.** A page loads an untrusted ad script in the same process as a sensitive site. Speculative reads could, in principle, let the script read memory it should not see and infer it through a timing probe. Browsers reduced timer precision, restricted features that can build precise timers, and isolated sites into separate processes so that the ad's process simply does not contain the sensitive site's memory. The fix is architectural: remove the secret from the attacker's address space.

## 12. Practice

1. Run `flush_reload` for the nibbles 0, 7 and 15 and print the recovered index for each.
2. Use `recover_bytes` on the two bytes `b"\x00\xff"`. Does it work for the extreme values?
3. Run `prime_probe` for nibbles 0, 7 and 15. For each, print the nibble, the slow set and the recovered value.
4. In `attack`, vary `trains` from 0 to 3 (already shown in section 6). Explain exactly why 2 is the threshold, using the `Predictor` class.
5. What happens when the attacker does not flush the bound (`flush_size=False`)? Explain in terms of the speculation window.
6. For the masked mitigation, what does the attacker learn when they ask for index 8 to 14? Is that a leak of the secret?

<details>
<summary>Solutions</summary>

1. Each run recovers the nibble used by the victim.
   ```python
   print([flush_reload(n).index(HIT) for n in (0, 7, 15)])
   # [0, 7, 15]
   ```
2. Yes: both extremes are recovered.
   ```python
   print(recover_bytes(b"\x00\xff"))
   # b'\x00\xff'
   ```
3. The slow set is the table's base set plus the nibble (the base set here is 0, so they coincide).
   ```python
   for n in (0, 7, 15):
       cost, cache = prime_probe(n)
       slow = [s for s, c in enumerate(cost) if c > cache.ways * HIT]
       print(n, slow, (slow[0] - base_set) % 64)
   # 0 [0] 0
   # 7 [7] 7
   # 15 [15] 15
   ```
4. The counter starts at 0 and each in-bounds (taken) call adds 1. `predict` returns true only when `counter >= 2`, so it takes two in-bounds calls to flip the prediction. With 0 or 1 training calls the CPU predicts "not taken" and never runs the body speculatively.
5. The bound is then a cache hit, so `resolve_cost` is `HIT`: the branch resolves immediately, there is no window to run the body early, and nothing is left in the cache.
   ```python
   print(attack(8, flush_size=False))
   # (None, 0, [])
   ```
6. The attacker sees `[1] ... [7]`, which are the legal values of `array1` selected by the masked index (`x & 7`), not the secret bytes. No secret leaks, because the speculative read can never leave the array. (In real software, masking must be applied to the exact index used in the exact place; it is a careful engineering technique, not a general fix.)
   ```python
   print([attack(8 + i, "masked")[2] for i in range(7)])
   # [[1], [2], [3], [4], [5], [6], [7]]
   ```

</details>

## 13. Check yourself

1. How does a cache turn a memory access pattern into something observable?
2. Describe Flush+Reload in three steps and say what it requires.
3. How does Prime+Probe differ, and what does it require?
4. What is speculative execution, and why does a rollback not erase its cache effects?
5. In the toy attack, what did the victim return, and how did the attacker still learn the secret?
6. Name two ingredients an attacker needs for the bounds-check bypass and how each can be denied.
7. What is the difference between Spectre and Meltdown, in one sentence each?
8. Why are constant-time coding rules (no secret branches, no secret indices) relevant to cache attacks?

<details>
<summary>Answers</summary>

1. A hit is much faster than a miss, so a program can time its own reads; a victim access leaves its line warm, and timing which lines are warm reveals which addresses were touched.
2. Flush the shared lines, let the victim run, reload and time each line; the fast one was used. It requires memory shared between attacker and victim (the same lines).
3. The attacker fills the cache sets with its own lines, lets the victim run, and times re-reads of its own lines; a slow set shows where the victim evicted something. It requires only a shared cache, not shared memory.
4. The CPU runs ahead on a guess (such as a predicted branch) and discards the architectural results if wrong; the cache is a performance structure and is not rolled back, so lines loaded speculatively stay.
5. It returned `None` (the out-of-bounds read never happened architecturally); the attacker probed the probe array and found the one fast line whose number equalled the secret byte.
6. A trained predictor (deny with predictor hardening or by avoiding the pattern) and a speculation window with a gadget that makes a secret-dependent access (deny with barriers, index masking, or removing the secret from the address space). A slow bound also helps the attacker; barriers deny the window itself.
7. Spectre tricks the program or predictor into speculatively reading data the program would not read in a correct run; Meltdown speculatively read data across a permission boundary before the permission check completed, on affected processors.
8. A secret-dependent branch or table index changes which memory the code touches, which is exactly the footprint a cache probe measures; code with a fixed access pattern leaves nothing secret-dependent to find.

</details>

[Back to Security](../README.md)
