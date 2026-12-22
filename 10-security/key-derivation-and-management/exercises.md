# Key Derivation, Randomness and Key Management: Exercises

These problems go with the [Key Derivation, Randomness and Key Management lesson](README.md). Try each one before opening its solution.

## Problems

### Passwords, Key Derivation Functions and HKDF

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import hashlib, hmac, os, math

def bits(alphabet_size, length):
    """Entropy in bits of `length` symbols, each chosen uniformly at random from `alphabet_size` symbols."""
    return length * math.log2(alphabet_size)

wordlist = ["123456", "password", "letmein", "hunter2", "qwerty", "dragon", "monkey", "sunshine"]
stolen = hashlib.sha256(b"hunter2").hexdigest()          # what an unsalted site might have stored

table = {hashlib.sha256(w.encode()).hexdigest(): w for w in wordlist}      # the attacker's lookup table

def unsalted(pw):
    return hashlib.sha256(pw.encode()).hexdigest()

def salted(pw, salt):
    return hashlib.sha256(salt + pw.encode()).hexdigest()

accounts = [("ann", "hunter2"), ("bob", "hunter2"), ("cy", "qwerty")]

plain_db = {name: unsalted(pw) for name, pw in accounts}

salts = {name: hashlib.sha256(name.encode()).digest()[:16] for name, _ in accounts}   # DEMO ONLY; real: os.urandom(16)
salted_db = {name: salted(pw, salts[name]) for name, pw in accounts}

pw = b"hunter2"
salt = bytes.fromhex("00112233445566778899aabbccddeeff")      # real code: os.urandom(16), stored beside the result
k1 = hashlib.scrypt(pw, salt=salt, n=2**12, r=8, p=1, dklen=32)
k2 = hashlib.scrypt(pw, salt=salt, n=2**12, r=8, p=1, dklen=32)
k3 = hashlib.scrypt(pw, salt=bytes(16), n=2**12, r=8, p=1, dklen=32)

for n in (2**10, 2**12, 2**14):
    print(n, 128 * n * 8)                # 1024 1048576
                                         # 4096 4194304
                                         # 16384 16777216

def hash_password(password, salt, n=2**12, r=8, p=1):
    dk = hashlib.scrypt(password.encode(), salt=salt, n=n, r=r, p=p, dklen=32)
    return f"scrypt${n}${r}${p}${salt.hex()}${dk.hex()}"

def verify_password(password, record):
    scheme, n, r, p, salt_hex, dk_hex = record.split("$")
    again = hashlib.scrypt(password.encode(), salt=bytes.fromhex(salt_hex),
                           n=int(n), r=int(r), p=int(p), dklen=32)
    return hmac.compare_digest(again.hex(), dk_hex)     # constant-time comparison

record = hash_password("correct horse", bytes.fromhex("0102030405060708090a0b0c0d0e0f10"))

def slow_hash(password, salt, rounds):
    h = salt + password
    for _ in range(rounds):
        h = hashlib.sha256(h).digest()
    return h

def human(seconds):
    if seconds < 1:
        return "under 1 second"
    for name, size, limit in (("seconds", 1, 60), ("minutes", 60, 60), ("hours", 3600, 24), ("days", 86400, 365)):
        if seconds < size * limit:
            return f"{seconds / size:.3g} {name}"
    years = seconds / (365 * 86400)
    return f"{years:.3g} years" if years < 1e6 else f"{years:.1e} years"

def avg_seconds(bits_of_entropy, rate):
    return 2 ** (bits_of_entropy - 1) / rate

cases = [("8 lowercase letters", 26, 8), ("8 chars, 95 printable", 95, 8), ("12 chars, 95 printable", 95, 12),
         ("4 random words (2048-word list)", 2048, 4), ("6 random words", 2048, 6)]
for label, alphabet, n in cases:
    b = bits(alphabet, n)
    print(f"{label:34}{b:6.1f}  {human(avg_seconds(b, 1e10)):>20}  {human(avg_seconds(b, 1e3)):>18}")
# password                            bits      fast hash 1e10/s      slow KDF 1e3/s
# 8 lowercase letters                 37.6          10.4 seconds          3.31 years
# 8 chars, 95 printable               52.6             3.84 days      1.05e+05 years
# 12 chars, 95 printable              78.8          8.57e+05 years       8.6e+12 years
# 4 random words (2048-word list)     44.0          14.7 minutes           279 years
# 6 random words                      66.0             117 years       1.2e+09 years

def hkdf_extract(salt, ikm):
    if not salt:
        salt = bytes(32)                      # RFC 5869: empty salt means HashLen zero bytes
    return hmac.new(salt, ikm, hashlib.sha256).digest()

def hkdf_expand(prk, info, length):
    if length > 255 * 32:
        raise ValueError("too long")          # the RFC allows at most 255 blocks
    okm, t = b"", b""
    for i in range(1, -(-length // 32) + 1):  # ceil(length / 32) blocks
        t = hmac.new(prk, t + info + bytes([i]), hashlib.sha256).digest()
        okm += t
    return okm[:length]

def hkdf(ikm, salt, info, length):
    return hkdf_expand(hkdf_extract(salt, ikm), info, length)

# RFC 5869, test case 1
ikm = bytes([0x0b]) * 22
hk_salt = bytes.fromhex("000102030405060708090a0b0c")
info = bytes.fromhex("f0f1f2f3f4f5f6f7f8f9")
prk = hkdf_extract(hk_salt, ikm)
okm = hkdf_expand(prk, info, 42)

try:
    hkdf_expand(prk, info, 255 * 32 + 1)
except ValueError as e:
    print(e)                                      # too long
```

</details>

1. How many bits of entropy does a 5-word passphrase from a 2048-word list have, and how many does a random 6-digit PIN have?
2. Write `crack(stolen_hash, wordlist)` that attacks an **unsalted** SHA-256 hash, and show it fails on a salted record of the same password.
3. Derive a 32-byte key from the password `b"hunter2"` with `pbkdf2_hmac`, 2000 iterations and the salt from section 4. Show that two runs agree and that 2001 iterations disagree.
4. Write `needs_rehash(record, target_n)` that says whether a stored scrypt record uses a smaller `n` than the current target, and use it on `record` from section 4.
5. From one scrypt-derived master key, derive an encryption key and a MAC key with `hkdf` and the labels `b"enc"` and `b"mac"`. Show they differ and are 32 bytes each.
6. What is the largest output `hkdf_expand` accepts with SHA-256, and what happens if you ask for one byte more?

<details>
<summary>Solutions</summary>

1. `5 * log2(2048) = 55.0` bits; a 6-digit PIN has `log2(10**6) = 19.9` bits, which is why a PIN needs a strict lockout.
   ```python no-run
   print(round(bits(2048, 5), 1), round(bits(10, 6), 1))       # 55.0 19.9
   ```
2. The attack hashes each candidate and compares; with a salt the stored value no longer equals any plain hash.
   ```python no-run
   def crack(stolen, words):
       for w in words:
           if hashlib.sha256(w.encode()).hexdigest() == stolen:
               return w
       return None

   print(crack(unsalted("hunter2"), wordlist))                 # hunter2
   print(crack(salted("hunter2", salts["ann"]), wordlist))     # None
   ```
3. ```python no-run
   a = hashlib.pbkdf2_hmac("sha256", b"hunter2", salt, 2000, 32)
   b = hashlib.pbkdf2_hmac("sha256", b"hunter2", salt, 2000, 32)
   c = hashlib.pbkdf2_hmac("sha256", b"hunter2", salt, 2001, 32)
   print(a == b, a == c, a.hex()[:16])                         # True False 2bb227f424c9ab67
   ```
4. ```python no-run
   def needs_rehash(rec, target_n):
       return int(rec.split("$")[1]) < target_n

   print(needs_rehash(record, 2**15), needs_rehash(record, 2**12))    # True False
   ```
   On a successful login with a record where this returns `True`, recompute with the new parameters and overwrite the stored record.
5. ```python no-run
   master = hashlib.scrypt(b"correct horse", salt=salt, n=2**12, r=8, p=1, dklen=32)
   k_enc, k_mac = hkdf(master, b"", b"enc", 32), hkdf(master, b"", b"mac", 32)
   print(len(k_enc), len(k_mac), k_enc != k_mac)               # 32 32 True
   ```
6. `255 * 32 = 8160` bytes; one more raises `ValueError` in our code (the RFC forbids it).
   ```python no-run
   print(len(hkdf_expand(prk, b"", 8160)))                     # 8160
   ```

</details>

### Key Hierarchies, Randomness and Rotation

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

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

def wrap_key(kek, key, label):
    nonce = hmac.new(kek, b"wrap-nonce" + label + key, hashlib.sha256).digest()[:12]
    return seal(kek, nonce, key, aad=label)

def unwrap_key(kek, wrapped, label):
    return open_(kek, wrapped, aad=label)

kek = hkdf(master, b"", b"kek/v1", 32)
rng = random.Random(1)                            # DEMO ONLY, deterministic; real code: secrets.token_bytes(32)
dek = rng.randbytes(32)
w = wrap_key(kek, dek, b"rec-1")

def attempt(label, fn):
    try:
        print(label, fn())
    except ValueError as e:
        print(label, "rejected:", e)

attempt("other record:", lambda: unwrap_key(kek, w, b"rec-2"))      # other record: rejected: authentication failed
tampered = bytearray(w); tampered[20] ^= 1
attempt("bit flipped:", lambda: unwrap_key(kek, bytes(tampered), b"rec-1"))    # bit flipped: rejected: authentication failed
attempt("wrong kek:", lambda: unwrap_key(hkdf(master, b"", b"kek/v2", 32), w, b"rec-1"))   # wrong kek: rejected: authentication failed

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
# {'rec-1': (1, 76, 1644), 'rec-2': (1, 76, 61), 'rec-3': (1, 76, 100044)}

# {'rec-1': (2, 76, 1644), 'rec-2': (2, 76, 61), 'rec-3': (2, 76, 100044)}
attempt("old kek:", lambda: unwrap_key(vault.kek(1), vault.records["rec-2"]["wrapped"], b"rec-2"))   # old kek: rejected: authentication failed
vault.records["rec-1"]["wrapped"], vault.records["rec-2"]["wrapped"] = vault.records["rec-2"]["wrapped"], vault.records["rec-1"]["wrapped"]
attempt("swapped wrapped keys:", lambda: vault.get("rec-1"))      # swapped wrapped keys: rejected: authentication failed

a = random.Random(7); b = random.Random(7)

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

def human(seconds):
    if seconds < 1:
        return "under 1 second"
    for name, size, limit in (("seconds", 1, 60), ("minutes", 60, 60), ("hours", 3600, 24), ("days", 86400, 365)):
        if seconds < size * limit:
            return f"{seconds / size:.3g} {name}"
    years = seconds / (365 * 86400)
    return f"{years:.3g} years" if years < 1e6 else f"{years:.1e} years"

rates = [("1e9/s", 1e9), ("1e12/s", 1e12), ("1e18/s", 1e18)]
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

years = 2 ** 127 / 1e18 / (365 * 86400)

key_bytes = bytes(range(8))                  # an immutable bytes object: cannot be wiped in place
ba = bytearray(key_bytes)                    # a mutable copy
copy = bytes(ba)                             # ANY conversion makes yet another copy
ba[:] = bytes(len(ba))                       # overwrite the bytearray in place
```

</details>

1. Derive three subkeys from `master` with the labels `b"a"`, `b"b"`, `b"c"` and show that they are all different and 32 bytes each.
2. Rotate the vault from section 5 a second time. What is the version of each record, and can you still read `rec-2`?
3. Compute how many years an average brute-force search of a 90-bit key takes at `1e12` guesses per second, and how much longer a 91-bit key takes.
4. Use `untemper` to predict the next five outputs of `random.Random(5)` after you have observed 624 of them. Compare with the real generator.
5. Write `new_api_key(prefix)` that returns `prefix + "_" + secrets.token_urlsafe(32)`, and report the length of the random part. How many bits of entropy does it carry?
6. Write `wipe(ba)` that overwrites a `bytearray` with zeros, and show why wiping it does not clear a `bytes` copy you made earlier.

<details>
<summary>Solutions</summary>

1. ```python no-run
   subkeys = [hkdf(master, b"", lab, 32) for lab in (b"a", b"b", b"c")]
   print([len(k) for k in subkeys], len(set(subkeys)))      # [32, 32, 32] 3
   ```
2. ```python no-run
   vault.records["rec-1"]["wrapped"], vault.records["rec-2"]["wrapped"] = vault.records["rec-2"]["wrapped"], vault.records["rec-1"]["wrapped"]    # undo the swap from section 5
   print(vault.rotate())                                     # 228
   print({k: r["v"] for k, r in vault.records.items()})      # {'rec-1': 3, 'rec-2': 3, 'rec-3': 3}
   print(vault.get("rec-2"))                                 # b'passport X1234567'
   ```
   The earlier test swapped two wrapped keys, so the first line puts them back; each rotation then moves every record one version forward.
3. Each extra bit doubles the work, so 91 bits takes exactly twice as long.
   ```python no-run
   y90 = 2 ** 89 / 1e12 / (365 * 86400)
   print(f"{y90:.3g}", f"{2 * y90:.3g}")                    # 1.96e+07 3.93e+07
   ```
4. ```python no-run
   v5 = random.Random(5)
   seen5 = [v5.getrandbits(32) for _ in range(624)]
   c5 = random.Random()
   c5.setstate((3, tuple(untemper(x) for x in seen5) + (624,), None))
   print([c5.getrandbits(32) for _ in range(5)] == [v5.getrandbits(32) for _ in range(5)])    # True
   ```
5. 32 random bytes give 256 bits of entropy, encoded as 43 URL-safe characters.
   ```python no-run
   def new_api_key(prefix):
       return prefix + "_" + secrets.token_urlsafe(32)

   token = new_api_key("sk").split("_", 1)[1]
   print(len(token), len(new_api_key("sk")) == 3 + len(token))      # 43 True
   ```
6. ```python no-run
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

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Passwords, Key Derivation Functions and HKDF](01-passwords-kdfs-and-hkdf.md) · [Key Hierarchies, Randomness and Rotation](02-key-hierarchies-randomness-and-rotation.md)
