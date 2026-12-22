# Key Hierarchies, Randomness and Rotation

**Prerequisites:** [Key derivation, randomness and key management](README.md), [Passwords, KDFs and HKDF](01-passwords-kdfs-and-hkdf.md) (HKDF is re-used here, and copied in so this page runs on its own), [cryptography and TLS lab](../../07-networking/tls-security/01-cryptography-and-tls-lab.md). **You will learn (by running real code):** how to split one master key into purpose-specific **subkeys**, how a toy **key-wrapping** scheme works, how **envelope encryption** lets you rotate a master key by touching a few hundred bytes instead of terabytes, why `random` is predictable and `secrets` is not (you will clone a Mersenne Twister), how **entropy and key length** relate to guessing time, what **KMS and HSM** services do, and why wiping secrets from memory in Python is only a partial measure.

> **Warning: never use home-made cryptography in real systems.** The wrapping scheme and the encryption helper below are built from SHA-256 and HMAC to show the *shape* of a key hierarchy, then thrown away. Real code uses a key-management service (KMS) and a vetted library: libsodium through PyNaCl, or the `cryptography` package (AES-GCM, ChaCha20-Poly1305, Fernet, AES key wrap). Those are not in the standard library, so this page uses only `hashlib`, `hmac`, `secrets`, `os`, `struct` and `random.Random` with fixed seeds for repeatable demos. Real code never seeds anything that makes keys.

## 1. In plain words

A bank does not use one key for everything. The vault door, the safe-deposit boxes and the cash drawers all have different keys, and the keys to the boxes live in a locked drawer opened by a master key kept somewhere much safer. If a cashier loses a drawer key, only the drawer is at risk. If the master key must be replaced, you do not empty every box and refill it: you re-label the small set of box keys.

Cryptographic systems copy this design:

- **Key separation:** one key per job. A key that encrypts must not also authenticate, and the key for feature A must not be the key for feature B.
- **A hierarchy:** a small, well-guarded **master key** (or key-encryption key, KEK) protects many **data keys** (DEKs), and each data key protects some data.
- **Rotation:** replacing keys regularly and after any suspected leak, in a way that is cheap enough to actually do.
- **Good randomness:** every one of those keys must come from an unpredictable source.

## 2. Key separation with HKDF

If one key serves two purposes, a weakness in one use can compromise the other. Instead derive a distinct subkey per purpose from one master key by changing the HKDF `info` label. This page repeats the small HKDF implementation (RFC 5869, verified in the previous lesson) so the code runs by itself.

```python
import hashlib, hmac, os, secrets, random, struct, itertools, math

def hkdf_extract(salt, ikm):
    return hmac.new(salt or bytes(32), ikm, hashlib.sha256).digest()

def hkdf_expand(prk, info, length):
    okm, t = b"", b""
    for i in range(1, -(-length // 32) + 1):
        t = hmac.new(prk, t + info + bytes([i]), hashlib.sha256).digest()
        okm += t
    return okm[:length]

def hkdf(ikm, salt, info, length):
    return hkdf_expand(hkdf_extract(salt, ikm), info, length)

master = bytes(range(32))                         # demo master key; real code: secrets.token_bytes(32) from a KMS
for lab in (b"app/v1/encryption", b"app/v1/mac", b"app/v1/cookies"):
    print(lab, hkdf(master, b"", lab, 32).hex()[:16])
# b'app/v1/encryption' 433f432bc1201e05
# b'app/v1/mac' aaa44dc1356ef6de
# b'app/v1/cookies' 89bb93b4fcb7c308
print(hkdf(master, b"", b"app/v1/encryption", 32) == hkdf(master, b"", b"app/v1/encryption", 32))   # True
print(hkdf(master, b"", b"app/v2/encryption", 32).hex()[:16])      # 65701a5b3fb650cb
```

Three properties to notice. The subkeys are unrelated to each other (leaking the cookie key tells you nothing about the encryption key). The same inputs always give the same subkey, so you do not store subkeys: you re-derive them when needed. And putting a **version** in the label (`v1`, `v2`) gives you a clean way to roll to a new key without touching the master.

Include **context** in the label too: the application, the purpose, the version, sometimes the tenant or record. A label such as `b"billing-service/v2/pdf-encryption"` makes it hard to accidentally use the same key in two places.

## 3. A toy authenticated encryption, just enough for wrapping

Wrapping a key means encrypting it **and** authenticating it. To keep this page self-contained, here is a compact toy: a SHA-256 keystream XORed with the data, then an HMAC tag over the associated data, nonce and ciphertext, using separate subkeys. It is teaching code with a fixed shape (`nonce || ciphertext || tag`); the full treatment of why each piece exists belongs to the topic on authenticated encryption.

```python
def xor(a, b):
    return bytes(x ^ y for x, y in zip(a, b))

def keystream(key, nonce, n):
    out = b""
    for counter in itertools.count():
        if len(out) >= n:
            break
        out += hashlib.sha256(key + nonce + struct.pack(">Q", counter)).digest()
    return out[:n]

def toy_crypt(key, nonce, data):
    return xor(data, keystream(key, nonce, len(data)))

def seal(master_key, nonce, plaintext, aad=b""):
    k_enc, k_mac = hkdf(master_key, b"", b"enc", 32), hkdf(master_key, b"", b"mac", 32)   # key separation again
    ct = toy_crypt(k_enc, nonce, plaintext)
    body = struct.pack(">Q", len(aad)) + aad + nonce + ct
    return nonce + ct + hmac.new(k_mac, body, hashlib.sha256).digest()

def open_(master_key, blob, aad=b""):
    nonce, ct, tag = blob[:12], blob[12:-32], blob[-32:]
    k_enc, k_mac = hkdf(master_key, b"", b"enc", 32), hkdf(master_key, b"", b"mac", 32)
    body = struct.pack(">Q", len(aad)) + aad + nonce + ct
    if not hmac.compare_digest(tag, hmac.new(k_mac, body, hashlib.sha256).digest()):    # verify before decrypting
        raise ValueError("authentication failed")
    return toy_crypt(k_enc, nonce, ct)
```

The `aad` (associated data) is context that is authenticated but not encrypted. We will use it to tie a wrapped key to the record it belongs to.

## 4. A toy key-wrapping scheme

**Key wrapping** is "encrypting a key with another key". Keys are random and short, and each is wrapped only a few times, which allows a neat trick: derive the nonce from the key itself, so there is no counter to lose and no nonce to repeat. This is the idea behind "synthetic IV" designs. The nonce is an HMAC of the wrapping key, the label and the key being wrapped:

```python
def wrap_key(kek, key, label):
    nonce = hmac.new(kek, b"wrap-nonce" + label + key, hashlib.sha256).digest()[:12]
    return seal(kek, nonce, key, aad=label)

def unwrap_key(kek, wrapped, label):
    return open_(kek, wrapped, aad=label)

kek = hkdf(master, b"", b"kek/v1", 32)
rng = random.Random(1)                            # DEMO ONLY, deterministic; real code: secrets.token_bytes(32)
dek = rng.randbytes(32)
w = wrap_key(kek, dek, b"rec-1")
print(len(w), unwrap_key(kek, w, b"rec-1") == dek)     # 76 True
print(wrap_key(kek, dek, b"rec-1") == w)                # True   deterministic for the same inputs
```

The wrapped key is 76 bytes: 12 bytes of nonce, the 32-byte key and a 32-byte tag. Now try to abuse it. A wrapped key moved to a different record, or with one flipped bit, must be rejected:

```python
def attempt(label, fn):
    try:
        print(label, fn())
    except ValueError as e:
        print(label, "rejected:", e)

attempt("other record:", lambda: unwrap_key(kek, w, b"rec-2"))      # other record: rejected: authentication failed
tampered = bytearray(w); tampered[20] ^= 1
attempt("bit flipped:", lambda: unwrap_key(kek, bytes(tampered), b"rec-1"))    # bit flipped: rejected: authentication failed
attempt("wrong kek:", lambda: unwrap_key(hkdf(master, b"", b"kek/v2", 32), w, b"rec-1"))   # wrong kek: rejected: authentication failed
```

Real systems use standardised constructions for this job (AES Key Wrap from RFC 3394 and RFC 5649, or an AEAD cipher with a carefully managed nonce). The point here is the **interface**: `wrap(KEK, key, context)` and `unwrap(KEK, wrapped, context)`, with the context bound in so wrapped keys cannot be shuffled between records.

## 5. Envelope encryption and rotation

Encrypting a terabyte with one master key has two problems. Changing that key means re-encrypting the terabyte, and the master key is used (and exposed) on every operation. **Envelope encryption** fixes both:

1. Each record gets its own random **data key (DEK)** that encrypts the data.
2. A **key-encryption key (KEK)** from the key store wraps each DEK. The wrapped DEK is stored beside the data, with a **key version**.
3. To read: unwrap the DEK with the right KEK version, then decrypt the data.
4. **To rotate the KEK:** unwrap each small DEK with the old KEK and wrap it with the new one. The bulk data is never touched.

```python
class Vault:
    def __init__(self, master_key, seed):
        self.master = master_key
        self.rng = random.Random(seed)          # DEMO ONLY; real code: secrets.token_bytes(32) for each DEK
        self.version = 1
        self.records = {}

    def kek(self, version):
        return hkdf(self.master, b"", b"kek/v%d" % version, 32)

    def put(self, rid, data):
        dek = self.rng.randbytes(32)            # a fresh data key for every write, so a fixed nonce is safe below
        self.records[rid] = {
            "v": self.version,
            "wrapped": wrap_key(self.kek(self.version), dek, rid.encode()),
            "blob": seal(dek, bytes(12), data, aad=rid.encode()),
        }

    def get(self, rid):
        r = self.records[rid]
        dek = unwrap_key(self.kek(r["v"]), r["wrapped"], rid.encode())
        return open_(dek, r["blob"], aad=rid.encode())

    def rotate(self):
        self.version += 1
        touched = 0
        for rid, r in self.records.items():
            dek = unwrap_key(self.kek(r["v"]), r["wrapped"], rid.encode())
            r["wrapped"] = wrap_key(self.kek(self.version), dek, rid.encode())
            r["v"] = self.version
            touched += len(r["wrapped"])
        return touched

vault = Vault(master, 7)
vault.put("rec-1", b"card ending 4242" * 100)
vault.put("rec-2", b"passport X1234567")
vault.put("rec-3", b"x" * 100000)
before = {k: r["blob"] for k, r in vault.records.items()}
print({k: (r["v"], len(r["wrapped"]), len(r["blob"])) for k, r in vault.records.items()})
# {'rec-1': (1, 76, 1644), 'rec-2': (1, 76, 61), 'rec-3': (1, 76, 100044)}
print(vault.get("rec-2"))                        # b'passport X1234567'
```

Each record holds a 76-byte wrapped key and a data blob of very different size. Now rotate the master key:

```python
print(vault.rotate())                            # 228   bytes of wrapped keys rewritten (3 x 76)
print({k: (r["v"], len(r["wrapped"]), len(r["blob"])) for k, r in vault.records.items()})
# {'rec-1': (2, 76, 1644), 'rec-2': (2, 76, 61), 'rec-3': (2, 76, 100044)}
print(all(before[k] == vault.records[k]["blob"] for k in before))      # True   the bulk data was not touched
print(vault.get("rec-2"), len(vault.get("rec-3")))                      # b'passport X1234567' 100000
attempt("old kek:", lambda: unwrap_key(vault.kek(1), vault.records["rec-2"]["wrapped"], b"rec-2"))   # old kek: rejected: authentication failed
vault.records["rec-1"]["wrapped"], vault.records["rec-2"]["wrapped"] = vault.records["rec-2"]["wrapped"], vault.records["rec-1"]["wrapped"]
attempt("swapped wrapped keys:", lambda: vault.get("rec-1"))      # swapped wrapped keys: rejected: authentication failed
```

Rotation rewrote 228 bytes; the 100 000-byte record's ciphertext is identical before and after. The last test shows the context binding at work: swapping two wrapped keys breaks both records loudly instead of silently decrypting the wrong data.

### Two kinds of rotation

| Rotation | What changes | Cost | When |
|----------|--------------|------|------|
| **Re-wrap** (KEK rotation) | Only the wrapped DEKs | Tiny: one unwrap and wrap per record | Routine schedule, staff change, suspected exposure of the KEK |
| **Re-encrypt** (DEK rotation) | The data itself, under new DEKs | Proportional to the data | After a **DEK** leak, or when a key's usage limit nears; also lazily, on every normal write |

Re-wrapping protects against a *future* KEK leak only for data whose old wrapped DEKs you no longer keep. If an attacker already copied the old wrapped DEKs and later steals the **old** KEK, re-wrapping did not help: the stolen copy still opens. That is why a confirmed compromise needs re-encryption, not just re-wrapping, and why old KEK versions are retired (decrypt-only, then deleted) on a schedule.

### Operational notes

- Keep a **version number** beside every wrapped key and every ciphertext, so you can find what needs migrating and decrypt old data while you migrate.
- Rotate on a schedule **and** on events (a departing administrator, a leaked log, an incident). A rotation you have never rehearsed will fail the first time you need it.
- Rotation must be **idempotent and resumable**: if the job dies half-way, running it again must be safe (records carry their own version, so it is).

## 6. Randomness: `secrets`, not `random`

Keys, nonces, salts, session tokens and password-reset links must be unpredictable. Python's `random` module uses the **Mersenne Twister**, a fast generator for simulations. Seeding it makes it fully deterministic:

```python
a = random.Random(7); b = random.Random(7)
print([a.randrange(100) for _ in range(5)], [b.randrange(100) for _ in range(5)])     # [41, 19, 50, 83, 6] [41, 19, 50, 83, 6]
print(len(secrets.token_bytes(16)), len(secrets.token_hex(16)), len(secrets.token_urlsafe(16)))     # 16 32 22
print(secrets.token_bytes(16) == secrets.token_bytes(16))        # False
```

Two generators with the same seed give identical "random" numbers, which is ideal for reproducible tests and fatal for secrets. `secrets` (and `os.urandom`) read from the operating system's cryptographically secure generator, which collects unpredictable events from hardware and the kernel.

### Why Mersenne Twister is predictable

The generator's whole state is 624 numbers of 32 bits. Each output is that state passed through a fixed, **invertible** scrambling step ("tempering"). Anyone who observes **624 consecutive 32-bit outputs** can undo the scrambling, rebuild the state exactly, and then predict every future output. Seeing it once makes the warning concrete:

```python
def untemper(y):
    y ^= y >> 18
    y ^= (y << 15) & 0xefc60000
    r = y
    for _ in range(5):                       # undo y ^= (y << 7) & 0x9d2c5680
        r = y ^ ((r << 7) & 0x9d2c5680)
    y = r & 0xffffffff
    r = y
    for _ in range(3):                       # undo y ^= y >> 11
        r = y ^ (r >> 11)
    return r & 0xffffffff

victim = random.Random(2024)
seen = [victim.getrandbits(32) for _ in range(624)]        # what an attacker could collect, e.g. from tokens
clone = random.Random()
clone.setstate((3, tuple(untemper(x) for x in seen) + (624,), None))
print([victim.getrandbits(32) for _ in range(3)])     # [3492274810, 560667433, 2899392033]
print([clone.getrandbits(32) for _ in range(3)])      # [3492274810, 560667433, 2899392033]
```

The clone, knowing nothing but 624 outputs, predicts the victim's next three. If those outputs were session tokens, the attacker would predict the next user's token. (This is the standard textbook state-recovery attack, shown here on your own generator for defence.) `secrets` has no such weakness because its output is never a function of state you can observe.

### Which function for which job

| Need | Use | Do not use |
|------|-----|-----------|
| A raw key, salt or nonce | `secrets.token_bytes(n)` or `os.urandom(n)` | `random.randbytes`, `random.getrandbits` |
| A token in a URL or cookie | `secrets.token_urlsafe(n)` (about `1.3 * n` characters) | `random.choices`, `uuid.uuid1`, timestamps |
| A hex string | `secrets.token_hex(n)` | `hex(random.getrandbits(...))` |
| A random choice that must be unguessable | `secrets.choice(seq)` or `random.SystemRandom().choice(seq)` | `random.choice` |
| An unbiased number in a range | `secrets.randbelow(n)` | `random.randrange` for secrets |
| Compare two secrets | `hmac.compare_digest(a, b)` | `==` |
| Shuffling a game deck, test data, simulations | `random` with a seed is fine and repeatable | (not a security context) |

Rule: **if an attacker guessing it would hurt, use `secrets`.** Take care that the *amount* of randomness is right as well: a "random" token that is 6 digits has about 20 bits of entropy however good the source.

## 7. Entropy and key length

A key of `b` bits is found by exhaustive search in about `2^(b-1)` guesses on average. Every extra bit doubles the work. The table below turns that into time, for three **assumed** guess rates: a single machine (`1e9` per second), a very large cluster (`1e12`) and an extreme, probably unreachable `1e18` per second. The rates are illustrations, not measurements.

```python
def human(seconds):
    if seconds < 1:
        return "under 1 second"
    for name, size, limit in (("seconds", 1, 60), ("minutes", 60, 60), ("hours", 3600, 24), ("days", 86400, 365)):
        if seconds < size * limit:
            return f"{seconds / size:.3g} {name}"
    years = seconds / (365 * 86400)
    return f"{years:.3g} years" if years < 1e6 else f"{years:.1e} years"

rates = [("1e9/s", 1e9), ("1e12/s", 1e12), ("1e18/s", 1e18)]
print(f"{'key bits':>8}  " + "  ".join(f"{name:>14}" for name, _ in rates))
for key_bits in (40, 56, 64, 80, 96, 112, 128, 192, 256):
    row = [human(2 ** (key_bits - 1) / rate) for _, rate in rates]
    print(f"{key_bits:>8}  " + "  ".join(f"{cell:>14}" for cell in row))
#  key bits           1e9/s          1e12/s          1e18/s
#        40    9.16 minutes  under 1 second  under 1 second
#        56      1.14 years        10 hours  under 1 second
#        64       292 years        107 days    9.22 seconds
#        80   1.9e+07 years  1.92e+04 years          7 days
#        96   1.3e+12 years   1.3e+09 years  1.26e+03 years
#       112   8.2e+16 years   8.2e+13 years   8.2e+07 years
#       128   5.4e+21 years   5.4e+18 years   5.4e+12 years
#       192   1.0e+41 years   1.0e+38 years   1.0e+32 years
#       256   1.8e+60 years   1.8e+57 years   1.8e+51 years
```

Reading the table: 56-bit keys (the size of the old DES cipher) are within reach of dedicated hardware, and are long retired. By 80 bits you are leaning on assumptions about future hardware. At 128 bits, even the fantasy rate of `1e18` guesses per second needs about `5.4e12` years, about 390 times the age of the universe (roughly 1.4e10 years):

```python
years = 2 ** 127 / 1e18 / (365 * 86400)
print(f"{years:.2e}", f"{years / 1.38e10:.2e}")      # 5.40e+12 3.91e+02
print(2 ** 128)                                      # 340282366920938463463374607431768211456
```

So **128 bits is enough against brute force** for symmetric keys, and 256 bits is a comfortable margin (and is what is often chosen for long-term data and as a hedge against future quantum speed-ups of search). Brute force is almost never how real systems fall: they fall to weak randomness, reused nonces, leaked keys and bad passwords. The table is about the *ceiling*; the other sections are about not falling through the floor.

Public-key sizes are not comparable bit for bit, because their best attacks are cleverer than brute force. As a rough, commonly cited guide: a 2048-bit RSA key offers about 112 bits of strength, 3072-bit RSA about 128 bits, and a 256-bit elliptic-curve key such as P-256 or X25519 about 128 bits. Check current national guidance for exact minimums.

## 8. Key storage: from source code to hardware

Where a key lives decides who can steal it. Roughly from worst to best:

| Where | Risk | Verdict |
|-------|------|---------|
| In source code or a committed config file | Anyone with repository, fork or backup access; stays in Git history after deletion | Never |
| In a plain file or environment variable on the server | Any process or person with host access; leaks in crash dumps, logs, `/proc` | Acceptable for low-value secrets, with care |
| In a **secrets manager** (cloud secret stores, Vault-style tools) | Access controlled and audited per secret; fetched at runtime; rotation support | Good default for application secrets |
| In a **KMS** (key management service) | The key never leaves the service; your code asks it to wrap, unwrap, sign or decrypt, with every call logged and access policy enforced | Preferred for master keys and KEKs |
| In an **HSM** (hardware security module) | A tamper-resistant device that performs the operations internally; the key material cannot be exported | For the highest-value keys and regulated settings |

The KMS pattern is exactly the envelope design above: the service holds the KEK, your application receives a fresh DEK (plus the wrapped copy to store), uses the DEK locally, then discards it. To read data later your application sends the wrapped DEK to the service, which checks permission and returns the plaintext DEK. Control is then centralised: revoke the application's permission and old data becomes unreadable to it, even though the ciphertext still sits in the database. The details differ between providers, so read the documentation of the one you use.

A **key lifecycle** has stages you should design for from the start: generate, distribute, store, use, rotate, revoke, archive and destroy. Most failures are in the stages people forget (rotate, revoke, destroy).

## 9. Wiping secrets from memory in Python: what is possible

In languages like C you overwrite a key with zeros when finished (and take care that the compiler does not remove the write). In Python this is only partly achievable:

```python
key_bytes = bytes(range(8))                  # an immutable bytes object: cannot be wiped in place
ba = bytearray(key_bytes)                    # a mutable copy
copy = bytes(ba)                             # ANY conversion makes yet another copy
ba[:] = bytes(len(ba))                       # overwrite the bytearray in place
print(ba.hex(), copy.hex(), key_bytes.hex())     # 0000000000000000 0001020304050607 0001020304050607
```

The `bytearray` was wiped, but `copy` and the original `key_bytes` still hold the secret. Facts to keep in mind:

- `bytes` and `str` are **immutable**. You cannot overwrite them, and `del` only removes a name; the memory is freed later and not erased.
- Many operations quietly copy: slicing, `bytes(...)`, `.hex()`, `.decode()`, string formatting, passing through libraries, and logging or printing.
- The garbage collector, memory allocator and any swap file or crash dump may keep copies outside your control.
- Keeping a key in a `bytearray` and zeroing it after use **reduces** the window, and is worth doing for long-lived secrets, but it is not a guarantee. Treat it as defence in depth.

The stronger approach is to **limit where secrets exist**: keep keys in a KMS or HSM so your process never sees the master key; fetch short-lived data keys only when needed; keep processes short-lived for the most sensitive jobs; disable core dumps and swap for sensitive services; and never log secrets. Libraries written in C (libsodium exposes secure-memory helpers) can do wiping properly; pure Python cannot promise it.

## 10. What changes in real systems

- **A KMS does the wrapping** (see section 8). You call something like "generate data key" and "decrypt data key"; you do not implement the wrap yourself.
- **Standard algorithms** replace our toys: AES Key Wrap or AES-GCM for wrapping; AES-GCM, ChaCha20-Poly1305 or XChaCha20-Poly1305 for data; HKDF from a vetted library.
- **Rotation is automated** and tested: scheduled re-wraps, per-record version tags, dashboards for "records still on version N".
- **Access policies** (who can call decrypt, from where, for which keys) matter as much as the cryptography. A perfect cipher with an over-broad permission is just a slow database.
- **Randomness** is simply `secrets` or the library's own generator. Containers and virtual machines cloned from one snapshot can briefly share generator state, so well-built systems reseed after cloning; this is one more reason to use the OS generator and not roll your own.

## 11. Common mistakes

- Using one key for encryption, authentication and unrelated features.
- Storing derived subkeys instead of re-deriving them, or forgetting the version in the label so rotation is impossible.
- Wrapping keys with no context binding, so wrapped keys can be moved between records.
- Rotating the KEK but keeping the old KEK and old wrapped copies forever (the rotation then protects nothing).
- Using `random` for tokens, keys, salts or password-reset codes, or seeding with the time.
- Short "random" codes (6 digits, 8 hex characters) used as secrets, with no rate limit.
- Hard-coding keys, committing `.env` files, or logging keys and tokens.
- Believing `del key` or setting a variable to `None` erases a secret.
- Never rehearsing rotation, so the first real attempt happens during an incident.

## 12. Two real-world examples

Both are illustrative scenarios, not reports of specific incidents.

**Example 1: Encrypting a customer database.** An application stores identity documents. Each document is encrypted under its own random data key; the data key is wrapped by a master key held in the cloud provider's key service and stored beside the document with a version number. A security review asks for yearly master key rotation. The team runs a job that re-wraps every data key: it rewrites a few dozen bytes per record and touches no document. A year later an engineer's laptop is stolen; because the laptop never held the master key (only permission to call the key service, revoked within minutes), the documents stay protected.

**Example 2: Predictable password-reset links.** A small site builds reset tokens with `random.randint` seeded at start-up. An attacker requests many reset emails for their own accounts, collects enough consecutive outputs, reconstructs the generator state as in section 6, and predicts the token that will be issued for a victim's reset request a moment later. The fix is one line: generate tokens with `secrets.token_urlsafe(32)`, store only their hash, make them single-use and short-lived, and rate-limit requests.

## 13. Practice

1. Derive three subkeys from `master` with the labels `b"a"`, `b"b"`, `b"c"` and show that they are all different and 32 bytes each.
2. Rotate the vault from section 5 a second time. What is the version of each record, and can you still read `rec-2`?
3. Compute how many years an average brute-force search of a 90-bit key takes at `1e12` guesses per second, and how much longer a 91-bit key takes.
4. Use `untemper` to predict the next five outputs of `random.Random(5)` after you have observed 624 of them. Compare with the real generator.
5. Write `new_api_key(prefix)` that returns `prefix + "_" + secrets.token_urlsafe(32)`, and report the length of the random part. How many bits of entropy does it carry?
6. Write `wipe(ba)` that overwrites a `bytearray` with zeros, and show why wiping it does not clear a `bytes` copy you made earlier.

<details>
<summary>Solutions</summary>

1. ```python
   subkeys = [hkdf(master, b"", lab, 32) for lab in (b"a", b"b", b"c")]
   print([len(k) for k in subkeys], len(set(subkeys)))      # [32, 32, 32] 3
   ```
2. ```python
   vault.records["rec-1"]["wrapped"], vault.records["rec-2"]["wrapped"] = vault.records["rec-2"]["wrapped"], vault.records["rec-1"]["wrapped"]    # undo the swap from section 5
   print(vault.rotate())                                     # 228
   print({k: r["v"] for k, r in vault.records.items()})      # {'rec-1': 3, 'rec-2': 3, 'rec-3': 3}
   print(vault.get("rec-2"))                                 # b'passport X1234567'
   ```
   The earlier test swapped two wrapped keys, so the first line puts them back; each rotation then moves every record one version forward.
3. Each extra bit doubles the work, so 91 bits takes exactly twice as long.
   ```python
   y90 = 2 ** 89 / 1e12 / (365 * 86400)
   print(f"{y90:.3g}", f"{2 * y90:.3g}")                    # 1.96e+07 3.93e+07
   ```
4. ```python
   v5 = random.Random(5)
   seen5 = [v5.getrandbits(32) for _ in range(624)]
   c5 = random.Random()
   c5.setstate((3, tuple(untemper(x) for x in seen5) + (624,), None))
   print([c5.getrandbits(32) for _ in range(5)] == [v5.getrandbits(32) for _ in range(5)])    # True
   ```
5. 32 random bytes give 256 bits of entropy, encoded as 43 URL-safe characters.
   ```python
   def new_api_key(prefix):
       return prefix + "_" + secrets.token_urlsafe(32)

   token = new_api_key("sk").split("_", 1)[1]
   print(len(token), len(new_api_key("sk")) == 3 + len(token))      # 43 True
   ```
6. ```python
   def wipe(buf):
       for i in range(len(buf)):
           buf[i] = 0

   secret = bytearray(b"hunter2!")
   leaked = bytes(secret)
   wipe(secret)
   print(secret.hex(), leaked)                              # 0000000000000000 b'hunter2!'
   ```
   The `bytes` copy is a separate object; only the memory you hold a mutable reference to can be overwritten.

</details>

## 14. Check yourself

1. Why derive separate subkeys for encryption and authentication from one master key?
2. What is the difference between a KEK and a DEK, and why use both?
3. When you rotate a KEK, what do you rewrite, and what is left untouched?
4. When is re-wrapping not enough after a compromise?
5. Why is `random` unsafe for tokens, and what does an attacker need to predict it?
6. What is the guessing time of a 128-bit key at an absurd `1e18` guesses per second, and what does it tell you?
7. What does a KMS keep that your application does not?
8. Why can Python not promise to wipe a key from memory?

<details>
<summary>Answers</summary>

1. A weakness or misuse of a key in one role then cannot compromise its use in another, and the keys can be rotated independently. HKDF with different `info` labels gives independent subkeys.
2. A DEK encrypts the data (one per record or file); a KEK wraps DEKs and lives in a KMS or HSM. Using both means the master key is exposed rarely, a DEK leak affects one record, and rotation is cheap.
3. Only the small wrapped DEKs (unwrap with the old KEK, wrap with the new one, update the version). The bulk ciphertext is untouched.
4. When the attacker already holds copies of old wrapped DEKs and can obtain the old KEK: the copies still open. You must re-encrypt the data under new DEKs and retire the old KEK.
5. Mersenne Twister's state can be rebuilt from 624 consecutive 32-bit outputs, after which future outputs are known. `secrets` draws from the OS generator and has no such observable state.
6. About `5.4e12` years, hundreds of times the age of the universe. Brute-forcing a 128-bit key is not a realistic attack; real failures come from weak randomness, key leaks and reuse.
7. The master key material: it is generated and held inside the service (or HSM), which performs wrap, unwrap, sign or decrypt on request, enforces access policy and logs every use.
8. `bytes` and `str` are immutable; operations copy data freely; the allocator, garbage collector, swap and core dumps may retain copies. A `bytearray` can be zeroed but that only covers that one object.

</details>

[Back to Security](../README.md)
