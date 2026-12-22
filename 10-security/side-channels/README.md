# Side Channels and Constant-Time Code

A **side channel** leaks a secret through *how* a computation happens (time taken, cache state, power, message sizes) instead of through its answer. This topic explains the main kinds, shows each with a simulation that counts operations instead of measuring time, and teaches the coding and design habits that close them.

## Detailed lessons

- [Timing attacks and constant-time code](01-timing-attacks-and-constant-time.md): early-exit comparison, byte-by-byte secret recovery, noise and averaging, `hmac.compare_digest`, branch-free select
- [Cache and speculation side channels](02-cache-and-speculation-side-channels.md): a toy cache, Flush+Reload and Prime+Probe, a simulated speculative CPU that leaks through the cache, Spectre and Meltdown explained carefully, mitigations

The rest of this page is the concept overview and quick reference.

## 1. The idea: the channel nobody designed

Every system has **intended channels**: the response to a request, the file you write. A security design controls those. A **side channel** is an *unintended* channel that exists because computation has physical and performance consequences: it takes time, uses memory, draws power, sends packets of a certain size.

Analogy: a sealed envelope. Nobody can read the letter. But the envelope's weight tells you whether it has one page or ten, and how long the clerk took to find it in the files tells you whether it was recent. You never broke the seal.

Three facts make side channels a distinct topic:

1. They do **not** need a bug in the logic. A perfectly correct program can leak.
2. They are **not** removed by memory-safe languages, type systems or access control, because the leak is in the behaviour, not the data access.
3. The leak is usually **small and noisy**, but attackers repeat measurements and average. A small leak is still a leak.

## 2. The channel zoo

| Channel | What the attacker observes | Typical secret that leaks | Typical defence |
|---------|----------------------------|---------------------------|-----------------|
| **Timing** | How long an operation takes | Tokens, MACs, key bits | Constant-time code, fixed-length compares |
| **Cache** | Which memory lines are warm (fast to read) | Table indices, key bytes | No secret-dependent indices; isolation |
| **Speculative execution** | Cache traces from work the CPU later discards | Memory the program should not read | Barriers, index masking, isolation, microcode and hardware fixes |
| **Power / electromagnetic** | Power draw or radio emission of a chip | Keys on smart cards and devices | Hardware masking, noise, shielding |
| **Acoustic** | Sound of electronic components | Some key material (research) | Distance, noise, avoiding sensitive work near microphones |
| **Fault / Rowhammer** | Bit flips in memory from repeated neighbouring accesses (on some DRAM chips) | Breaks isolation without a software bug | Hardware and firmware mitigations, error-correcting memory |
| **Network traffic analysis** | Sizes, timing and direction of encrypted messages | Which page, video or query was used | Padding, batching, constant-rate cover traffic |
| **Compression oracle** | Size of a compressed message that mixes secret and attacker data | Cookies and tokens inside responses | Do not compress secrets with attacker data; mask tokens |

This page works through the three you can reproduce in a few lines: timing, compression and traffic analysis. The cache and speculation channels have their [own lesson](02-cache-and-speculation-side-channels.md).

## 3. Timing: early exit leaks

A comparison that stops at the first difference does less work when the guess is further from the truth. Count the work and the leak is visible.

```python
import hmac
import hashlib
import math
import zlib

def naive_equal(a, b):
    """Returns (equal, comparisons made). The count stands in for time."""
    if len(a) != len(b):
        return False, 0
    n = 0
    for x, y in zip(a, b):
        n += 1
        if x != y:
            return False, n
    return True, n

SECRET = b"k7q2xm9d"
for guess in (b"a???????", b"k???????", b"k7??????", b"k7q2xm9d"):
    print(guess, naive_equal(guess, SECRET))
# b'a???????' (False, 1)
# b'k???????' (False, 2)
# b'k7??????' (False, 3)
# b'k7q2xm9d' (True, 8)
```

Each correct leading byte adds one comparison, so an attacker confirms the secret **one byte at a time**: about `36 * 8 = 288` guesses over a 36-letter alphabet instead of up to `36^8` (more than 2.8 trillion). The fix is a comparison whose work does not depend on the data (`hmac.compare_digest`), applied to **fixed-length** values such as MACs. The [first lesson](01-timing-attacks-and-constant-time.md) builds the attack, shows noise being averaged away and writes branch-free code.

## 4. Compression oracles: CRIME and BREACH, carefully

Compression shrinks data by replacing repeated text with short references. That means **the compressed size depends on how much repetition there is**. If a response contains a secret (a session cookie, an anti-forgery token) *and* text the attacker controls (a reflected search term), then guessing the secret correctly makes the attacker's text repeat the secret, so the response compresses to a slightly smaller size. An eavesdropper who can see only the **length** of the encrypted response, and can make the victim's browser send many requests, can recover the secret one character at a time.

Two well-known attacks used this idea (known as **CRIME** against compression inside TLS and **BREACH** against HTTP-level compression; the details differ and TLS-level compression has since been disabled in practice). The simulation below uses Python's `zlib` and a made-up page; the sizes are real:

```python
SECRET_COOKIE = "sessionid=7Hq29xPz"

def page(user_input):
    return f"<html>Hello! Your search: {user_input}\n<script>var c='{SECRET_COOKIE}';</script></html>"

def size(user_input):
    return len(zlib.compress(page(user_input).encode()))

print(size("sessionid=7Hq29xPz"), size("sessionid=7Hq29xPy"), size("sessionid=ZZZZZZZZ"))
# 79 80 81

ALPHA = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"
known = ""
for i in range(8):
    sizes = {c: size("sessionid=" + known + c) for c in ALPHA}
    smallest = min(sizes.values())
    best = sorted(c for c, s in sizes.items() if s == smallest)
    known += best[0]
print(known)
# 7Hq29xPz
```

The correct guess (the full cookie echoed back) compressed to 79 bytes; one wrong last character gave 80 and a wrong value gave 81. The loop then recovered the 8 secret characters one at a time by always choosing the guess that compressed smallest. In this run the best guess was unique at every step; real attacks must cope with ties and noise (padding, other content), usually by trying two guesses per character and repeating.

**Defences:** do not compress responses that mix secrets with attacker-controlled text; keep secrets out of reflected pages; **mask** anti-forgery tokens with a fresh random value per response so the bytes differ every time; rate-limit repeated requests; and add random padding as a partial measure.

## 5. Traffic analysis: encryption hides content, not size

TLS encrypts the bytes but the observer still sees how many, when and where. If every page on a site has a different size, the size alone names the page, even without reading it.

```python
PAGES = {"/home": 5200, "/symptoms/flu": 8300, "/symptoms/diabetes": 9100, "/contact": 2100}
OVERHEAD = 29                                  # made-up per-message encryption overhead

def wire_size(path, pad_to=None):
    n = PAGES[path] + OVERHEAD
    if pad_to:
        n = math.ceil(n / pad_to) * pad_to     # pad up to a multiple of pad_to
    return n

print({p: wire_size(p) for p in sorted(PAGES)})
# {'/contact': 2129, '/home': 5229, '/symptoms/diabetes': 9129, '/symptoms/flu': 8329}
print({p: wire_size(p, 4096) for p in sorted(PAGES)})
# {'/contact': 4096, '/home': 8192, '/symptoms/diabetes': 12288, '/symptoms/flu': 12288}

def guess(size, pad_to=None):
    return sorted(p for p in PAGES if wire_size(p, pad_to) == size)

print(guess(8329), guess(12288, 4096))
# ['/symptoms/flu'] ['/symptoms/diabetes', '/symptoms/flu']
print(math.log2(len({wire_size(p) for p in PAGES})), math.log2(len({wire_size(p, 4096) for p in PAGES})))
# 2.0 1.584962500721156
```

Without padding, a size of 8329 identifies the flu page exactly (2 bits distinguish four pages). With padding to multiples of 4096, the flu and diabetes pages both become 12288, so an observer cannot tell them apart and the information drops to about 1.58 bits (three distinguishable classes). Padding costs bandwidth, and it only hides what the padding bucket hides, so it is a trade-off, not a cure. Real systems also leak through **timing and direction** of messages (a voice call, an autocomplete query), which is harder to hide.

## 6. Why the language and the access control cannot save you

Memory safety stops a program from reading memory it should not. A side channel never reads it; it **infers** it. Access control decides who may call a function; a timing channel lets an allowed caller learn more than the answer. Encryption hides content; the length remains. That is why side channels are a **cross-cutting** concern, found with threat modelling ("what can the attacker observe besides the output?") rather than with a scanner.

| Defence layer | Stops | Does not stop |
|---------------|-------|---------------|
| Memory-safe language | Out-of-bounds reads and writes | Timing, cache and traffic leaks |
| Access control | Unauthorised calls | Information leaking to authorised callers |
| Encryption | Reading content on the wire | Message sizes and timing |
| Constant-time code | Timing and cache leaks from the code | Hardware-level effects such as speculative reads |
| Isolation and patching | Observing a neighbour | Leaks the victim sends deliberately |

## 7. Defensive design checklist

Use this as a review checklist for any component that handles a secret:

| Question | Good answer |
|----------|-------------|
| Do we compare secrets with `==`? | No: `hmac.compare_digest` on fixed-length MACs or hashes |
| Does any branch depend on a secret value? | No: masks and arithmetic, or the work is public |
| Is any array indexed by a secret? | No: scan the whole table, or use a design with no secret tables |
| Do error messages, status codes or response times differ for "no such user" and "wrong password"? | No: same message, similar work (hash a dummy password) |
| Can an attacker make many guesses cheaply? | No: rate limits, lockouts, short-lived tokens, high-entropy secrets |
| Is a secret compressed together with attacker-controlled text? | No: separate it, mask it, or do not compress |
| Do message sizes reveal which record or page was used? | Padded, bucketed or accepted as a known leak |
| Do untrusted and trusted code share a core, cache or process? | Isolated by process, VM or machine for the sensitive part |
| Are we using vetted crypto libraries rather than our own? | Yes, and patched |
| Are mitigations (patches, microcode, browser features) kept enabled? | Yes, with the performance cost understood |
| Did we test, not just read the code? | Constant-time and leakage tests are part of review |

## 8. Where it appears in real systems

- **API authentication:** webhook signatures, API keys and reset codes compared with a constant-time function.
- **Login flows:** both "unknown user" and "wrong password" paths do the same work, so response time does not reveal which accounts exist.
- **Cryptographic libraries:** constant-time big-number code, no secret-indexed S-boxes, hardware AES instructions.
- **Browsers:** coarse timers, process-per-site isolation, careful handling of shared memory after the speculative-execution attacks of 2018.
- **Cloud platforms:** scheduling policies and isolation for tenants who must not share cores, plus rapid patching of hosts.
- **Privacy tools:** padding and cover traffic to reduce the information in message sizes and timing.

## 9. Common mistakes

- Treating side channels as exotic: the timing leak in `==` is in everyday code.
- Thinking a leak is safe because it is tiny or noisy; attackers repeat and average.
- Writing your own constant-time loop in a high-level language and trusting it.
- Fixing the comparison but leaving a branch on the secret, a secret-indexed table or a different error path.
- Assuming encryption hides everything (size and timing remain) or that memory safety covers it.
- Compressing secrets with attacker-controlled text in the same response.
- Disabling mitigations on shared machines for speed without a risk assessment.
- Believing an attack needs physical access, when cache and timing attacks can run from another process or script.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What is a side channel? | A leak through behaviour (time, cache, power, sizes), not through the program's output |
| Why does `==` on secrets leak? | It exits at the first difference, so work reveals how many leading bytes were right |
| How much does the byte-by-byte attack save? | About `alphabet * length` guesses instead of `alphabet ** length` |
| Does noise make a timing leak safe? | No: repeating and averaging shrinks the noise with the square root of the repeats |
| What is the correct comparison in Python? | `hmac.compare_digest` on fixed-length values (compare MACs, not raw secrets) |
| What are the two main constant-time rules? | No branches on secrets; no memory indices from secrets |
| How does a cache channel work? | Fast hits versus slow misses reveal which lines a victim touched (Flush+Reload, Prime+Probe) |
| What is the idea behind Spectre? | The CPU speculatively runs code on a wrong guess; results are discarded but cache traces remain |
| What do CRIME and BREACH exploit? | Compressed size reveals repetition between a secret and attacker-controlled text |
| Does encryption hide message length? | No: padding or bucketing reduces, but does not remove, the leak |

## Sources

- [Python: hmac](https://docs.python.org/3/library/hmac.html): compare_digest
- [Node.js: crypto](https://nodejs.org/api/crypto.html#cryptotimingsafeequala-b): timingSafeEqual exists
- [Go: crypto/subtle](https://pkg.go.dev/crypto/subtle#ConstantTimeCompare)
- [Meltdown and Spectre](https://meltdownattack.com/): what each attack breaks
- [Linux: Spectre mitigations](https://www.kernel.org/doc/html/latest/admin-guide/hw-vuln/spectre.html): barriers, safer indirect branches
- [Chromium: site isolation](https://www.chromium.org/Home/chromium-security/site-isolation/)
- [MDN: SharedArrayBuffer](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/SharedArrayBuffer): shared memory and timer restrictions after Spectre
- [Tromer, Osvik, Shamir: cache attacks on AES](https://cs-people.bu.edu/tromer/papers/cache-joc-20090619.pdf): attacks on table-based AES
- [Rowhammer](https://en.wikipedia.org/wiki/Row_hammer)
- [Side-channel attack](https://en.wikipedia.org/wiki/Side-channel_attack): power, electromagnetic and acoustic channels
- [CRIME](https://en.wikipedia.org/wiki/CRIME): compression leaking secrets

Back to the [part overview](../README.md).
