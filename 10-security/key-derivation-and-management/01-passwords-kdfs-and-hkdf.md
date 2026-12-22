# Passwords, Key Derivation Functions and HKDF

**Prerequisites:** [Key derivation, randomness and key management](README.md), [cryptography and TLS lab](../../07-networking/tls-security/01-cryptography-and-tls-lab.md) (hashes and HMAC), [authentication](../authentication/README.md) (how logins use stored passwords). **You will learn (by running real code):** why a password is never a key, how **salts** defeat precomputed tables, how slow salted functions (**scrypt**, **PBKDF2**) make every guess expensive, how to store and verify a password record, how long guessing takes for different passwords, and how **HKDF** (RFC 5869) turns one good secret into many good keys, checked against the published test vector.

> **Warning: never use home-made cryptography in real systems.** The HKDF and password-record code below is written to be understood, and to be checked against a standard test vector. Real code uses a vetted library: `argon2-cffi`, `bcrypt` or the `cryptography` package (`Scrypt`, `PBKDF2HMAC`, `HKDF`), or libsodium through PyNaCl. Those are not in the standard library, so this page uses only `hashlib`, `hmac` and `os`. Salts are fixed here so the output is reproducible; real code takes them from `os.urandom` or `secrets`. The KDF costs are **deliberately low for the demo**, so everything runs instantly.

## 1. In plain words

A **key** is a long string of random bits that a cipher or a MAC needs. A **password** is something a human can remember. They look similar (both are secrets) but they are very different objects.

Think of a hotel. A **key** is the plastic card cut at random by the front desk: nobody could guess it. A **password** is "the room number plus your birthday": you can remember it, and so can anyone who knows you. If the lock accepted "room number plus birthday" directly, a burglar would simply try the likely combinations.

A **key derivation function (KDF)** is the front-desk machine that turns a memorable password into a proper card. For passwords it is deliberately slow and unique per user, so trying a million guesses costs the burglar a lot. A second kind of KDF, **HKDF**, starts from something that is *already* a good random secret (a master key, a Diffie-Hellman result) and cuts as many separate cards from it as you need, one per purpose.

| You start with | You need | Use |
|----------------|----------|-----|
| A password or passphrase (low entropy, human) | A key, or a stored verifier | A **slow, salted** KDF: scrypt, Argon2id, bcrypt, PBKDF2 |
| A random master key or a shared secret (high entropy) | Several independent keys | **HKDF** (fast, no slowness needed) |
| Nothing | A fresh key | Random bytes from `secrets` or `os.urandom` (see the next lesson) |

## 2. Why a password is not a key

The measure that matters is **entropy**: roughly "how many guesses, on average, to hit the secret". A secret chosen uniformly from `N` possibilities has `log2(N)` bits of entropy, and an attacker needs about `N / 2` guesses on average.

```python
import hashlib, hmac, os, math

def bits(alphabet_size, length):
    """Entropy in bits of `length` symbols, each chosen uniformly at random from `alphabet_size` symbols."""
    return length * math.log2(alphabet_size)

print(round(bits(26, 8), 1))       # 37.6   8 random lowercase letters
print(round(bits(95, 12), 1))      # 78.8   12 random printable ASCII characters
print(round(bits(2048, 4), 1))     # 44.0   4 words drawn at random from a 2048-word list
print(round(bits(2048, 6), 1))     # 66.0   6 such words
print(bits(2, 256))                # 256.0  a 256-bit random key
```

Two warnings. First, the numbers above assume every symbol is picked **randomly**. Human-chosen passwords are far weaker than their length suggests: people choose `hunter2`, a pet name plus a year, a keyboard walk. Second, a 256-bit key is out of reach for any attacker, while even a good human password is dozens of bits short of it. So you must not simply hand the password to the cipher as a key, and you must not use a plain fast hash as the "key":

```python
wordlist = ["123456", "password", "letmein", "hunter2", "qwerty", "dragon", "monkey", "sunshine"]
stolen = hashlib.sha256(b"hunter2").hexdigest()          # what an unsalted site might have stored
print(stolen)                                            # f52fbd32b2b3b86ff88ef6c490628285f482af15ddcb29541f94bcf526a3f6c7

table = {hashlib.sha256(w.encode()).hexdigest(): w for w in wordlist}      # the attacker's lookup table
print(table.get(stolen))                                 # hunter2
```

Eight words is a toy list. Real attackers use lists of billions of leaked and generated passwords, and SHA-256 is built to be fast, so they test billions of candidates per second on graphics hardware. The attack needs no cleverness: hash every likely password once, then look up any stolen hash.

## 3. Salts: one table per user, not one table for everyone

A **salt** is a random value stored beside the hash and mixed into it. Two users with the same password then get different records, and a table built for one salt is useless for another.

```python
def unsalted(pw):
    return hashlib.sha256(pw.encode()).hexdigest()

def salted(pw, salt):
    return hashlib.sha256(salt + pw.encode()).hexdigest()

accounts = [("ann", "hunter2"), ("bob", "hunter2"), ("cy", "qwerty")]

plain_db = {name: unsalted(pw) for name, pw in accounts}
print(plain_db["ann"] == plain_db["bob"])                 # True   equal hashes reveal equal passwords
print({name: table.get(h) for name, h in plain_db.items()})   # {'ann': 'hunter2', 'bob': 'hunter2', 'cy': 'qwerty'}

salts = {name: hashlib.sha256(name.encode()).digest()[:16] for name, _ in accounts}   # DEMO ONLY; real: os.urandom(16)
salted_db = {name: salted(pw, salts[name]) for name, pw in accounts}
print(salted_db["ann"] == salted_db["bob"])               # False  same password, different records
print({name: table.get(h) for name, h in salted_db.items()})  # {'ann': None, 'bob': None, 'cy': None}
```

With the unsalted database, one lookup table cracked all three accounts, and the duplicate hash even told the attacker that Ann and Bob share a password. With salts the shared table finds nothing. The attacker must now run the guesses separately against every user, paying the cost each time.

A salt is **not a secret**: it sits next to the hash. Its jobs are uniqueness and defeating precomputation. It should be random, unique per record and at least 16 bytes. A salt alone does not make guessing slow, though: SHA-256 with a salt is still billions of guesses per second. That is the next fix.

## 4. Slow, salted KDFs: scrypt and PBKDF2

A password KDF repeats work on purpose. **PBKDF2** applies HMAC many thousands of times (the **iteration count**). **scrypt** also needs a large block of **memory** (controlled by `n`), which makes cheap parallel hardware much less effective. **Argon2id** and **bcrypt** are other widely used designs. The standard library has `hashlib.scrypt` and `hashlib.pbkdf2_hmac`.

```python
pw = b"hunter2"
salt = bytes.fromhex("00112233445566778899aabbccddeeff")      # real code: os.urandom(16), stored beside the result
k1 = hashlib.scrypt(pw, salt=salt, n=2**12, r=8, p=1, dklen=32)
k2 = hashlib.scrypt(pw, salt=salt, n=2**12, r=8, p=1, dklen=32)
k3 = hashlib.scrypt(pw, salt=bytes(16), n=2**12, r=8, p=1, dklen=32)
print(k1.hex())                          # 9c4a3b8c0a09519fedb2ab5351aa96f25d7de74c9ad06e4c6bc8d6e66dbdfa19
print(k1 == k2, k1 == k3)                # True False
print(hashlib.pbkdf2_hmac("sha256", pw, salt, 1000, 32).hex())     # 7565f4d66ef6cfaafc300808e5b75c36c3201244948697acfbd349ae21c10d63
print(hashlib.pbkdf2_hmac("sha256", pw, salt, 1001, 32).hex()[:16])  # 0a0d6e5eabe6f8ff
```

Same password and same salt and same parameters always give the same key, so you can derive it again at login or when decrypting. Change the salt or even the iteration count by one and the output is completely different. That also means **the parameters are part of the record**: if you forget which `n` you used you can never reproduce the key.

What do the scrypt knobs mean? `n` is the CPU and memory cost (a power of two), `r` the block size, `p` the parallelism. Memory use is about `128 * n * r` bytes:

```python
for n in (2**10, 2**12, 2**14):
    print(n, 128 * n * 8)                # 1024 1048576
                                         # 4096 4194304
                                         # 16384 16777216
```

At the demo setting `n = 2**12` the memory is 4 MiB. Real deployments use much more. When this page was last checked, the OWASP Password Storage Cheat Sheet listed as minimums: Argon2id with 19 MiB of memory and 2 iterations; scrypt with `n = 2**17`, `r = 8`, `p = 1`; or, where FIPS compliance is required, PBKDF2-HMAC-SHA256 with 600,000 iterations. These figures change, so check the current page, and tune so one derivation takes a noticeable fraction of a second on your own server.

### A complete password record

For logins you do not store the password or the derived key as a secret; you store a **verifier** that includes everything needed to recompute it. A common pattern is one string with the scheme, parameters, salt and hash separated by `$`:

```python
def hash_password(password, salt, n=2**12, r=8, p=1):
    dk = hashlib.scrypt(password.encode(), salt=salt, n=n, r=r, p=p, dklen=32)
    return f"scrypt${n}${r}${p}${salt.hex()}${dk.hex()}"

def verify_password(password, record):
    scheme, n, r, p, salt_hex, dk_hex = record.split("$")
    again = hashlib.scrypt(password.encode(), salt=bytes.fromhex(salt_hex),
                           n=int(n), r=int(r), p=int(p), dklen=32)
    return hmac.compare_digest(again.hex(), dk_hex)     # constant-time comparison

record = hash_password("correct horse", bytes.fromhex("0102030405060708090a0b0c0d0e0f10"))
print(record)       # scrypt$4096$8$1$0102030405060708090a0b0c0d0e0f10$715cd1b5144bc7613ec7ce2b6bf7832f19df81cdd3e57bc2e5edee78db7e5922
print(verify_password("correct horse", record), verify_password("correct horsf", record))    # True False
print(len(os.urandom(16)))                      # 16   what a real salt looks like (the value changes each run)
```

Because the parameters travel with the record, you can raise `n` next year and still verify old records. A common practice is to **rehash on successful login**: after the user proves the password, recompute with the new parameters and overwrite the old record.

### What "slow" means in code

The idea behind PBKDF2 fits in four lines. This is not the real algorithm (that uses HMAC and XORs every round), but it shows why more rounds mean more attacker work and the same extra work for you only once per login:

```python
def slow_hash(password, salt, rounds):
    h = salt + password
    for _ in range(rounds):
        h = hashlib.sha256(h).digest()
    return h

print(slow_hash(b"hunter2", salt, 1000).hex()[:16])      # 8bcff08e6ba3b029
```

A user logging in once pays 1000 hashes (a fraction of a millisecond). An attacker testing a billion guesses pays a trillion. That asymmetry is the whole point.

## 5. How long does guessing take?

Average guessing time is `2^(bits-1) / rate`. The rates below are **illustrative assumptions, not measurements**: `1e10` guesses per second stands for an attacker with fast hardware against a plain fast hash, and `1e3` for the same attacker against a well-tuned slow KDF.

```python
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
print(f"{'password':34}{'bits':>6}  {'fast hash 1e10/s':>20}  {'slow KDF 1e3/s':>18}")
for label, alphabet, n in cases:
    b = bits(alphabet, n)
    print(f"{label:34}{b:6.1f}  {human(avg_seconds(b, 1e10)):>20}  {human(avg_seconds(b, 1e3)):>18}")
# password                            bits      fast hash 1e10/s      slow KDF 1e3/s
# 8 lowercase letters                 37.6          10.4 seconds          3.31 years
# 8 chars, 95 printable               52.6             3.84 days      1.05e+05 years
# 12 chars, 95 printable              78.8          8.57e+05 years       8.6e+12 years
# 4 random words (2048-word list)     44.0          14.7 minutes           279 years
# 6 random words                      66.0             117 years       1.2e+09 years
```

Read the table sideways and downwards. Moving from a fast hash to a slow KDF multiplies the attacker's time by seven orders of magnitude here, which rescues a weak-looking 8-letter password for years but not for hours. Adding length helps more than adding symbol types: 4 random words (44 bits) beat 8 random lowercase letters (37.6 bits) and are far easier to remember, and 6 words reach 66 bits. All of this assumes the secret is truly random; a password the attacker's wordlist already contains falls in seconds whatever its length.

## 6. HKDF: from one good secret to many good keys

If the input is already high-entropy (a random master key, a Diffie-Hellman result), you do not need slowness. You need to **extract** a clean uniform key from it and **expand** that into as many keys as you like. **HKDF** (RFC 5869) does this with two HMAC steps:

1. **Extract:** `PRK = HMAC(salt, IKM)`. The salt is optional, non-secret and may be empty (then it is a block of zero bytes). It concentrates the entropy of the input keying material (IKM) into a fixed-size, uniform pseudorandom key.
2. **Expand:** `T(1) = HMAC(PRK, info || 0x01)`, `T(2) = HMAC(PRK, T(1) || info || 0x02)`, and so on. Concatenate the blocks and cut to the length you need. The **info** string says what the key is *for* ("v1/encryption", "v1/mac"), so different purposes get unrelated keys.

```python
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
print(prk.hex())            # 077709362c2e32df0ddc3f0dc47bba6390b6c73bb50f9c3122ec844ad7c2b3e5
okm = hkdf_expand(prk, info, 42)
print(okm.hex())            # 3cb25f25faacd57a90434f64d0362f2a2d2d0a90cf1a5a4c5db02d56ecc4c5bf34007208d5b887185865
print(okm.hex() == "3cb25f25faacd57a90434f64d0362f2a2d2d0a90cf1a5a4c5db02d56ecc4c5bf34007208d5b887185865")   # True
```

The output matches the published RFC 5869 test case 1 exactly. A second vector from the same RFC (test case 3) uses an empty salt and empty info:

```python
print(hkdf(ikm, b"", b"", 42).hex())      # 8da4e775a563c18f715f802a063c5a31b8a11f5c5ee1879ec3454e5f3c738d2d9d201395faa4b61a96c8
print(hkdf(ikm, b"", b"", 42).hex() == "8da4e775a563c18f715f802a063c5a31b8a11f5c5ee1879ec3454e5f3c738d2d9d201395faa4b61a96c8")   # True
```

Matching published test vectors is how you know a hand-written primitive is *correct*. It does **not** make it *safe to ship*: there has been no side-channel review or audit. Real code calls a library.

### Properties worth seeing

```python
print(hkdf(ikm, hk_salt, b"a", 16).hex())        # ce36e13cb8edb491b9da0ee4d73fb234
print(hkdf(ikm, hk_salt, b"b", 16).hex())        # 45eccdd6e91737d151eba2ac69d331cc
print(hkdf(ikm, hk_salt, info, 64)[:32] == hkdf(ikm, hk_salt, info, 32))     # True
try:
    hkdf_expand(prk, info, 255 * 32 + 1)
except ValueError as e:
    print(e)                                      # too long
print(len(hkdf(ikm, hk_salt, info, 255 * 32)))    # 8160
```

- Different `info` labels give unrelated keys from the same secret (the first two lines).
- A longer output starts with the shorter one: HKDF-Expand produces blocks in sequence, so asking for 64 bytes does not change the first 32.
- The hard limit is `255 * 32 = 8160` bytes with SHA-256. That is a hint about use: HKDF makes *keys*, not megabytes of keystream.

### HKDF versus a password KDF

HKDF is fast and has **no work factor**. Feeding it a password would let an attacker test guesses at HMAC speed. Rule: **low-entropy input goes through scrypt, Argon2id or PBKDF2; high-entropy input goes through HKDF**. They combine well: derive a 32-byte master key from a passphrase with scrypt, then use HKDF with different `info` labels to split it into an encryption key and a MAC key. The next lesson builds that hierarchy.

## 7. A password policy and credential-storage checklist

| Area | Do | Do not |
|------|----|--------|
| **Storing** | Store only a salted verifier from a slow KDF (Argon2id, scrypt, bcrypt or PBKDF2 with a high count), with parameters in the record | Store the password, a reversible encryption of it, or a plain SHA-256 or MD5 hash |
| **Salt** | A fresh random salt of at least 16 bytes per password | Reuse one salt for all users, or derive it from the username only (as the demo above does for brevity) |
| **Comparing** | `hmac.compare_digest` on the derived values | `==` on secrets in code that attackers can time |
| **Cost** | Tune the cost to your hardware, and raise it over time (rehash on login) | Copy last decade's numbers from a blog post |
| **Policy** | Favour length (long passphrases), allow all characters and paste, check new passwords against lists of breached passwords, support a password manager | Force composition rules ("one symbol, one capital"), force frequent changes, set a short maximum length |
| **Changes** | Require a password change after a **suspected breach**, not on a timer | Keep silently accepting a password known to be leaked |
| **Guessing** | Rate-limit and lock out per account and per source; offer multi-factor authentication | Rely on password strength alone |
| **Reset** | Single-use, short-lived, random reset tokens; store only their hash | Email the old password, or use guessable reset links |
| **Errors** | One generic "wrong username or password" message and similar timing | Tell the attacker which usernames exist |
| **Logs** | Never log passwords or reset tokens | Dump request bodies into debug logs |

One practical limit: some algorithms such as bcrypt have a maximum input length (commonly 72 bytes), so long passphrases may be truncated silently. Check your library's documentation, or pre-hash carefully as the library recommends.

## 8. What changes in real systems

- **Use a library, and a modern algorithm.** Argon2id is the usual recommendation for new designs; scrypt and bcrypt remain in wide use; PBKDF2 is common where a standard such as FIPS requires it. Frameworks (Django, Flask extensions, Rails) ship password hashers whose records look like the `$`-separated string above, with rehash-on-login support built in.
- **A pepper** is an extra secret added to every hash and kept outside the database (for example in a key management service). It helps if only the database leaks, but it is one more secret to rotate, so treat it as optional hardening, not a substitute for a slow KDF.
- **Passwords are the weakest link.** The strongest designs reduce reliance on them: multi-factor authentication, hardware security keys and passkeys (public-key logins) remove the guessable secret from the server entirely.
- **Key derivation from passwords for encryption** (disk and file encryption, password managers) has the same shape as login hashing, with one difference: the derived key is used immediately and not stored, and the salt and cost parameters are stored beside the ciphertext.

## 9. Common mistakes

- Using a password directly as an encryption key, or `sha256(password)` as a key.
- Storing unsalted fast hashes (MD5, SHA-1, SHA-256) of passwords.
- Reusing one salt for every user, or a salt that is not random.
- Forgetting to store the KDF parameters, so old records cannot be verified after a change.
- Setting the cost so low that it feels instant, or so high that a few logins can starve the server (a denial-of-service opportunity: rate-limit the login endpoint).
- Comparing derived values with `==` instead of `hmac.compare_digest`.
- Feeding a password to HKDF, or feeding a random key to a slow KDF and expecting extra security.
- Expecting HKDF to produce megabytes of output.
- Treating a matching test vector as proof that home-made code is safe to ship.

## 10. Two real-world examples

Both are illustrative scenarios, not reports of specific incidents.

**Example 1: A leaked user table.** A web shop's database is copied by an attacker. Every password is stored as an unsalted fast hash. Within hours the attacker has recovered most of the accounts, starting with the duplicated hashes (the same hash means the same, usually weak, password) and using the same table for every user. The same breach against salted, slow records forces the attacker to spend real compute per account, and the strongest passwords survive. The lesson is about the *storage choice made years earlier*, which no after-the-fact fix can change; the only remedy is to force resets and rehash.

**Example 2: Encrypting a backup with a passphrase.** A backup tool asks for a passphrase. It generates a random 16-byte salt, derives a 32-byte master key with scrypt, then uses HKDF with the labels `"backup/enc"` and `"backup/mac"` to get an encryption key and an authentication key. The salt and the scrypt parameters are written into the file header, so the same passphrase reproduces the keys at restore time. If the header said nothing about the cost, a future version of the tool that wants a higher cost could not read old backups.

## 11. Practice

1. How many bits of entropy does a 5-word passphrase from a 2048-word list have, and how many does a random 6-digit PIN have?
2. Write `crack(stolen_hash, wordlist)` that attacks an **unsalted** SHA-256 hash, and show it fails on a salted record of the same password.
3. Derive a 32-byte key from the password `b"hunter2"` with `pbkdf2_hmac`, 2000 iterations and the salt from section 4. Show that two runs agree and that 2001 iterations disagree.
4. Write `needs_rehash(record, target_n)` that says whether a stored scrypt record uses a smaller `n` than the current target, and use it on `record` from section 4.
5. From one scrypt-derived master key, derive an encryption key and a MAC key with `hkdf` and the labels `b"enc"` and `b"mac"`. Show they differ and are 32 bytes each.
6. What is the largest output `hkdf_expand` accepts with SHA-256, and what happens if you ask for one byte more?

<details>
<summary>Solutions</summary>

1. `5 * log2(2048) = 55.0` bits; a 6-digit PIN has `log2(10**6) = 19.9` bits, which is why a PIN needs a strict lockout.
   ```python
   print(round(bits(2048, 5), 1), round(bits(10, 6), 1))       # 55.0 19.9
   ```
2. The attack hashes each candidate and compares; with a salt the stored value no longer equals any plain hash.
   ```python
   def crack(stolen, words):
       for w in words:
           if hashlib.sha256(w.encode()).hexdigest() == stolen:
               return w
       return None

   print(crack(unsalted("hunter2"), wordlist))                 # hunter2
   print(crack(salted("hunter2", salts["ann"]), wordlist))     # None
   ```
3. ```python
   a = hashlib.pbkdf2_hmac("sha256", b"hunter2", salt, 2000, 32)
   b = hashlib.pbkdf2_hmac("sha256", b"hunter2", salt, 2000, 32)
   c = hashlib.pbkdf2_hmac("sha256", b"hunter2", salt, 2001, 32)
   print(a == b, a == c, a.hex()[:16])                         # True False 2bb227f424c9ab67
   ```
4. ```python
   def needs_rehash(rec, target_n):
       return int(rec.split("$")[1]) < target_n

   print(needs_rehash(record, 2**15), needs_rehash(record, 2**12))    # True False
   ```
   On a successful login with a record where this returns `True`, recompute with the new parameters and overwrite the stored record.
5. ```python
   master = hashlib.scrypt(b"correct horse", salt=salt, n=2**12, r=8, p=1, dklen=32)
   k_enc, k_mac = hkdf(master, b"", b"enc", 32), hkdf(master, b"", b"mac", 32)
   print(len(k_enc), len(k_mac), k_enc != k_mac)               # 32 32 True
   ```
6. `255 * 32 = 8160` bytes; one more raises `ValueError` in our code (the RFC forbids it).
   ```python
   print(len(hkdf_expand(prk, b"", 8160)))                     # 8160
   ```

</details>

## 12. Check yourself

1. Why is a password not a key, and what property of a key does it lack?
2. What does a salt protect against, and is it secret?
3. What two things make a password KDF "slow", and why does a fast hash fail at this job?
4. What must be stored in a password record besides the hash?
5. When do you use HKDF and when scrypt or Argon2id?
6. What do the `salt` and `info` arguments of HKDF do?
7. Why does matching RFC 5869 test case 1 not make the code safe to deploy?
8. Why is "force a password change every 90 days" no longer recommended practice?

<details>
<summary>Answers</summary>

1. A password has low entropy and structure, so an attacker tests likely guesses. A key must be long, uniformly random and unguessable.
2. It defeats precomputed tables and makes equal passwords produce different records, so the attacker must attack each record separately. It is not secret; it is stored beside the hash.
3. Many iterations (PBKDF2) and a large memory requirement (scrypt, Argon2id). A fast hash lets attackers try billions of guesses per second; a slow KDF multiplies their cost per guess.
4. The scheme name, the cost parameters and the salt, so the hash can be recomputed and the cost raised later.
5. HKDF for a secret that is already high entropy (master key, key-exchange result) that must be split into purpose-specific keys. A slow KDF for human-chosen passwords.
6. The salt (optional, non-secret) randomises the extraction step; the info label binds each output key to its purpose, so different labels give independent keys.
7. A test vector shows the maths is right. It says nothing about timing leaks, memory handling, misuse resistance or review; use a vetted library.
8. Forced rotation makes people choose predictable variants (`Summer1`, `Summer2`). Current guidance favours long passphrases, breached-password checks, multi-factor authentication, and changes after a suspected compromise.

</details>

[Back to Security](../README.md)
