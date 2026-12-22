# Authenticated Encryption: Exercises

These problems go with the [Authenticated Encryption lesson](README.md). Try each one before opening its solution.

## Problems

### Stream Ciphers, Nonces and Malleability

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import hashlib, itertools, struct

p, k = 0b01000001, 0b01101100
c = p ^ k
# 00101101 01000001

def keystream(key, nonce, n):
    """n bytes of keystream: SHA-256(key || nonce || counter), counter = 0, 1, 2, ..."""
    out = b""
    for counter in itertools.count():
        if len(out) >= n:
            break
        out += hashlib.sha256(key + nonce + struct.pack(">Q", counter)).digest()
    return out[:n]

def xor(a, b):
    return bytes(x ^ y for x, y in zip(a, b))

def toy_crypt(key, nonce, data):
    """Encrypt and decrypt are the same operation: XOR with the keystream."""
    return xor(data, keystream(key, nonce, len(data)))

key = b"k" * 32
nonce = b"nonce-0001"
pt = b"Meet me at the north gate at nine."
ct = toy_crypt(key, nonce, pt)
# b876b97e9fe732fb1a59aef93c8d853dd8692228a0e52e9c4ca662be522659b115c5
# b'Meet me at the north gate at nine.'
# 70

# False
# 33 34

def round_fn(bkey, rnd, half):
    return hashlib.sha256(bkey + bytes([rnd]) + half).digest()[:8]

def enc_block(bkey, block):            # 16-byte block in, 16-byte block out
    left, right = block[:8], block[8:]
    for rnd in range(4):
        left, right = right, xor(left, round_fn(bkey, rnd, right))
    return left + right

def dec_block(bkey, block):
    left, right = block[:8], block[8:]
    for rnd in reversed(range(4)):
        left, right = xor(right, round_fn(bkey, rnd, left)), left
    return left + right

bkey = bytes(range(16))
blk = b"ATTACK AT DAWN!!"
e = enc_block(bkey, blk)
# 16 16 b82a39834d09abae8aa014aa8b2d2357
# b'ATTACK AT DAWN!!'
# ff845f3260a4ef1fa4e55fd6bafad653

def pad(data, size=16):
    n = size - len(data) % size                 # PKCS#7: n bytes, each of value n
    return data + bytes([n]) * n

def ecb_encrypt(bkey, data):
    data = pad(data)
    return b"".join(enc_block(bkey, data[i:i + 16]) for i in range(0, len(data), 16))

def ecb_decrypt(bkey, ct):
    plain = b"".join(dec_block(bkey, ct[i:i + 16]) for i in range(0, len(ct), 16))
    return plain[:-plain[-1]]

# b'HELLO\x0b\x0b\x0b\x0b\x0b\x0b\x0b\x0b\x0b\x0b\x0b'

img = ["................",
       "....########....",
       "...##......##...",
       "...##......##...",
       "....########....",
       "................",
       "................"]
data = "".join(img).encode()
ct = ecb_encrypt(bkey, data)
blocks = [ct[i:i + 16] for i in range(0, len(data), 16)]    # skip the final padding block
labels = {}
for b in blocks:
    labels.setdefault(b, "ABCDEFGH"[len(labels)])
for row, b in zip(img, blocks):
    print(row, b.hex()[:8], labels[b])
# ................ 836faf87 A
# ....########.... 68d400f7 B
# ...##......##... 1c6abbcf C
# ...##......##... 1c6abbcf C
# ....########.... 68d400f7 B
# ................ 836faf87 A
# ................ 836faf87 A
# 7 3

sc = toy_crypt(key, b"img-nonce", data)
# 7

head = b"TRANSFER  v1    "
m1 = head + b"TO:BOB  AMT:0010"
m2 = head + b"TO:EVE  AMT:9999"
c1, c2 = ecb_encrypt(bkey, m1), ecb_encrypt(bkey, m2)
# True False
forged = c1[:16] + c2[16:32] + c1[32:]       # take block 2 from the other message
# b'TRANSFER  v1    TO:EVE  AMT:9999'

m1 = b"Attack the east wall at dawn, bring ropes."
m2 = b"The vault code is 4417 and the guard naps."
c1 = toy_crypt(key, nonce, m1)          # SAME key and nonce: the mistake
c2 = toy_crypt(key, nonce, m2)
# 42 42
# True

x = xor(c1, c2)
crib = b" the east "                     # a guess about message 1
for i in range(len(x) - len(crib) + 1):
    guess = xor(x[i:i + len(crib)], crib)
    if all(chr(b).isalnum() or b == 32 for b in guess):      # keep only readable-looking hits
        print(i, guess)
# 6 b'ult code i'

# b'The vault c'
# b'The vault code is 4417 and the guard naps.'

ks = xor(c1, m1)                                     # recovered keystream
# True
c3 = toy_crypt(key, nonce, b"Third message, same nonce, same fate.")
# b'Third message, same nonce, same fate.'

# False

order = b"PAY BOB   100 EUR"
c = toy_crypt(key, b"n-order-1", order)
off = order.index(b"100")                          # attacker knows where the amount sits
delta = xor(b"100", b"900")                        # difference between old and new amount
forged = bytearray(c)
for j, d in enumerate(delta):
    forged[off + j] ^= d                           # edit the ciphertext only
# b'PAY BOB   900 EUR'

forged = bytearray(c)
for j, d in enumerate(xor(b"BOB", b"EVE")):
    forged[4 + j] ^= d
# b'PAY EVE   100 EUR'

msg = b"PAY BOB   100 EUR"
packed = msg + hashlib.sha256(msg).digest()             # message plus unkeyed hash
c = toy_crypt(key, b"n-order-2", packed)

new_msg = b"PAY BOB   900 EUR"
new_packed = new_msg + hashlib.sha256(new_msg).digest()
delta = xor(packed, new_packed)                         # attacker can compute this without the key
forged = xor(c, delta)

plain = toy_crypt(key, b"n-order-2", forged)
body, tag = plain[:-32], plain[-32:]
# b'PAY BOB   900 EUR' True
```

</details>

1. An attacker holds `c1`, `c2` (same key and nonce) and knows `m1`. Using the variables from section 5, write one expression that recovers `m2` and verify it.
2. Starting from `c = toy_crypt(key, b"n-order-1", b"PAY BOB   100 EUR")`, edit only the ciphertext so it decrypts to `PAY BOB   150 EUR`. Which byte positions change?
3. Encrypt three identical 16-byte blocks with `ecb_encrypt`, then with `toy_crypt`. How many distinct 16-byte blocks does each ciphertext contain?
4. Flip exactly one bit of the plaintext block `b"ATTACK AT DAWN!!"` and count how many of the 128 ciphertext bits of `enc_block` change.
5. Forge the section 7 message so the receiver accepts `b"PAY BOB   500 EUR"` and the embedded SHA-256 check still passes.
6. Write a `NonceGuard` class that remembers every nonce used with a key and raises `ValueError` on a repeat. What is its limitation in a real service with several servers?

<details>
<summary>Solutions</summary>

1. XOR the ciphertexts, then XOR out the known plaintext.
   ```python no-run
   print(xor(xor(c1, c2), m1) == m2)
   # True
   ```
2. Only the middle digit changes (`0` to `5`), so a single byte position is edited.
   ```python no-run
   orig = toy_crypt(key, b"n-order-1", b"PAY BOB   100 EUR")
   off = b"PAY BOB   100 EUR".index(b"100")
   forged = bytearray(orig)
   for j, d in enumerate(xor(b"100", b"150")):
       forged[off + j] ^= d
   print([i for i in range(len(orig)) if forged[i] != orig[i]], toy_crypt(key, b"n-order-1", bytes(forged)))
   # [11] b'PAY BOB   150 EUR'
   ```
3. ECB gives one distinct block (all three equal), the stream cipher three.
   ```python no-run
   three = b"SIXTEEN BYTES!!!" * 3
   e = ecb_encrypt(bkey, three)[:48]
   s = toy_crypt(key, b"n-3", three)
   print(len({e[i:i + 16] for i in range(0, 48, 16)}), len({s[i:i + 16] for i in range(0, 48, 16)}))
   # 1 3
   ```
4. Roughly half of the 128 bits change (the exact count depends on the toy function), which is the avalanche effect.
   ```python no-run
   a = enc_block(bkey, b"ATTACK AT DAWN!!")
   b = enc_block(bkey, bytes([b"ATTACK AT DAWN!!"[0] ^ 1]) + b"TTACK AT DAWN!!")
   print(sum(bin(x ^ y).count("1") for x, y in zip(a, b)), "of 128 bits differ")
   # 79 of 128 bits differ
   ```
5. Compute the new hash yourself, XOR the difference of old and new (message plus hash) into the ciphertext.
   ```python no-run
   c = toy_crypt(key, b"n-order-2", packed)
   target = b"PAY BOB   500 EUR"
   forged = xor(c, xor(packed, target + hashlib.sha256(target).digest()))
   plain = toy_crypt(key, b"n-order-2", forged)
   print(plain[:-32], plain[-32:] == hashlib.sha256(plain[:-32]).digest())
   # b'PAY BOB   500 EUR' True
   ```
6. ```python no-run
   class NonceGuard:
       def __init__(self):
           self.used = set()
       def use(self, nonce):
           if nonce in self.used:
               raise ValueError("nonce reuse")
           self.used.add(nonce)
           return nonce

   g = NonceGuard()
   g.use(b"n1"); g.use(b"n2")
   try:
       g.use(b"n1")
   except ValueError as e:
       print("rejected:", e)
   # rejected: nonce reuse
   ```
   The set lives in one process's memory: it is lost after a crash and does not see nonces used by other servers sharing the key. A real fix is a persistent counter per sender, a per-server key or nonce prefix, or a large random nonce.

</details>

### MACs, AEAD and Nonce Management

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import hashlib, hmac, itertools, math, random, struct

def hmac_manual(key, msg, h=hashlib.sha256, block=64):
    if len(key) > block:
        key = h(key).digest()
    key = key.ljust(block, b"\x00")
    ipad = bytes(b ^ 0x36 for b in key)
    opad = bytes(b ^ 0x5c for b in key)
    return h(opad + h(ipad + msg).digest()).digest()

k = bytes([0x0b]) * 20                       # RFC 4231, test case 1
# b0344c61d8db38535ca8afceaf0bf12b881dc200c9833da726e9376c2e32cff7
# True
# True

# False

def naive_tag(key, aad, ct):
    return hmac.new(key, aad + ct, hashlib.sha256).hexdigest()[:16]

def good_tag(key, aad, ct):
    return hmac.new(key, struct.pack(">Q", len(aad)) + aad + ct, hashlib.sha256).hexdigest()[:16]

mk = b"m" * 32
# bbfb4bc3aebb2675 bbfb4bc3aebb2675
# 79fdbe5497e232e5 8e2c3b03a153ca1f

def keystream(key, nonce, n):
    out = b""
    for counter in itertools.count():
        if len(out) >= n:
            break
        out += hashlib.sha256(key + nonce + struct.pack(">Q", counter)).digest()
    return out[:n]

def xor(a, b):
    return bytes(x ^ y for x, y in zip(a, b))

def toy_crypt(key, nonce, data):
    return xor(data, keystream(key, nonce, len(data)))

def derive(master, label):
    return hmac.new(master, label, hashlib.sha256).digest()

def seal(master, nonce, plaintext, aad=b""):
    k_enc, k_mac = derive(master, b"enc"), derive(master, b"mac")
    ct = toy_crypt(k_enc, nonce, plaintext)
    body = struct.pack(">Q", len(aad)) + aad + nonce + ct      # length prefix: aad/ct boundary is unambiguous
    tag = hmac.new(k_mac, body, hashlib.sha256).digest()
    return nonce + ct + tag

def open_(master, blob, aad=b"", nonce_len=12):
    if len(blob) < nonce_len + 32:
        raise ValueError("message too short")
    nonce, ct, tag = blob[:nonce_len], blob[nonce_len:-32], blob[-32:]
    k_enc, k_mac = derive(master, b"enc"), derive(master, b"mac")
    body = struct.pack(">Q", len(aad)) + aad + nonce + ct
    expected = hmac.new(k_mac, body, hashlib.sha256).digest()
    if not hmac.compare_digest(tag, expected):                 # verify FIRST, in constant time
        raise ValueError("authentication failed")
    return toy_crypt(k_enc, nonce, ct)

master = bytes(range(32))
n12 = bytes(12)
aad = b"user=alice;msg=1"
blob = seal(master, n12, b"PAY BOB   100 EUR", aad=aad)
# 61 b'PAY BOB   100 EUR'

def attempt(label, fn):
    try:
        print(label, fn())
    except ValueError as e:
        print(label, "rejected:", e)

def flip(data, i):
    data = bytearray(data)
    data[i] ^= 1
    return bytes(data)

attempt("tamper ciphertext", lambda: open_(master, flip(blob, 12 + 11), aad))
# tamper ciphertext rejected: authentication failed
attempt("tamper nonce", lambda: open_(master, flip(blob, 0), aad))
# tamper nonce rejected: authentication failed
attempt("tamper tag", lambda: open_(master, flip(blob, len(blob) - 1), aad))
# tamper tag rejected: authentication failed
attempt("wrong key", lambda: open_(bytes(32), blob, aad))
# wrong key rejected: authentication failed
attempt("truncated", lambda: open_(master, blob[:-5], aad))
# truncated rejected: authentication failed
attempt("extended", lambda: open_(master, blob + b"\x00", aad))
# extended rejected: authentication failed
attempt("too short", lambda: open_(master, blob[:20], aad))
# too short rejected: message too short
attempt("aad swapped", lambda: open_(master, blob, b"user=alice;msg=2"))
# aad swapped rejected: authentication failed
attempt("aad missing", lambda: open_(master, blob, b""))
# aad missing rejected: authentication failed

class ToyAEAD:
    """Same call shape as the AEAD classes in the `cryptography` package. Teaching only."""
    def __init__(self, key):
        self.key = key
    def encrypt(self, nonce, data, aad=b""):
        return seal(self.key, nonce, data, aad)[len(nonce):]
    def decrypt(self, nonce, data, aad=b""):
        return open_(self.key, nonce + data, aad)

aead = ToyAEAD(master)
boxed = aead.encrypt(n12, b"hello", b"hdr")
# 37 b'hello'

for bits in (32, 64, 96, 128, 192):
    N = 2 ** bits
    n = math.sqrt(2 * N * math.log(1 / (1 - 2 ** -32)))
    print(bits, "bit nonce: about 2^%.1f messages" % math.log2(n))
# 32 bit nonce: about 2^0.5 messages
# 64 bit nonce: about 2^16.5 messages
# 96 bit nonce: about 2^32.5 messages
# 128 bit nonce: about 2^48.5 messages
# 192 bit nonce: about 2^80.5 messages

def first_collision(bits, seed):
    rng = random.Random(seed)
    seen = set()
    while True:
        v = rng.getrandbits(bits)
        if v in seen:
            return len(seen) + 1
        seen.add(v)

runs = [first_collision(32, s) for s in range(20)]
# [24941, 26290, 36512, 47564, 51521]
# 88689 82137

used = set()
counter = 0
for _ in range(5):                     # five messages sent
    counter += 1
    used.add(counter)
snapshot = counter                     # a backup is taken here
for _ in range(3):                     # three more messages, then the machine is restored from the backup
    counter += 1
    used.add(counter)
counter = snapshot
repeats = 0
for _ in range(5):
    counter += 1
    if counter in used:
        repeats += 1
    used.add(counter)
# 3

def siv_seal(master, nonce, pt, aad=b""):
    k_enc, k_mac = derive(master, b"siv-enc"), derive(master, b"siv-mac")
    tag = hmac.new(k_mac, struct.pack(">Q", len(aad)) + aad + nonce + pt, hashlib.sha256).digest()
    return tag + toy_crypt(k_enc, tag[:16], pt)

def siv_open(master, blob, nonce, aad=b""):
    k_enc, k_mac = derive(master, b"siv-enc"), derive(master, b"siv-mac")
    tag, ct = blob[:32], blob[32:]
    pt = toy_crypt(k_enc, tag[:16], ct)
    expected = hmac.new(k_mac, struct.pack(">Q", len(aad)) + aad + nonce + pt, hashlib.sha256).digest()
    if not hmac.compare_digest(tag, expected):
        raise ValueError("authentication failed")
    return pt

m1 = b"Attack the east wall at dawn, bring ropes."
m2 = b"The vault code is 4417 and the guard naps."
rep = bytes(12)                                            # the SAME nonce twice: a bug
e1, e2 = seal(master, rep, m1), seal(master, rep, m2)
s1, s2 = siv_seal(master, rep, m1), siv_seal(master, rep, m2)
# True
# False
# True True

shared = b"shared-secret-of-alice-and-bob!!"
msg = b"transfer 100 to carol"
by_alice = hmac.new(shared, msg, hashlib.sha256).digest()
by_bob = hmac.new(shared, msg, hashlib.sha256).digest()
# True
# True
```

</details>

1. Compute `HMAC-SHA256` of `b"order=17"` with a 100-byte key by hand using `hmac_manual`, and check it against `hmac.new`. Why does a key longer than the block size get hashed first?
2. Find a different split of `b"user=alice;msg=1"` into (AAD, ciphertext) that gives the same `naive_tag` as `(b"user=alice;", b"msg=1")`, and show that `good_tag` tells them apart.
3. How many random messages until a one-in-a-million chance of a repeat for a 128-bit nonce, and for a 64-bit nonce? (Use `n ≈ sqrt(2 N p)`.)
4. Write a `Receiver` that opens messages with `ToyAEAD`, placing a message counter in the AAD (`b"msg=" + str(counter)`), and rejects replays of an old message. Show a valid message accepted once and rejected the second time.
5. Flip every single bit of `blob` (one at a time) and count how many of the modified blobs `open_` still accepts.
6. Pick the right tool (hash, MAC, signature, AEAD) for each: (a) verifying a downloaded installer against a vendor's published value, (b) a webhook that your server must verify came from a payment provider that shares a secret with you, (c) proving to auditors that a release was approved by a named person, (d) storing a customer's card number in your database.

<details>
<summary>Solutions</summary>

1. A key longer than the block size is hashed down so it fits, and then padded with zeros; the result matches the library.
   ```python no-run
   print(hmac_manual(b"K" * 100, b"order=17") == hmac.new(b"K" * 100, b"order=17", hashlib.sha256).digest())
   # True
   ```
2. Move one byte across the boundary: the naive concatenation is identical, the length-prefixed one is not.
   ```python no-run
   same_naive = naive_tag(mk, b"user=alice;", b"msg=1") == naive_tag(mk, b"user=alice", b";msg=1")
   same_good = good_tag(mk, b"user=alice;", b"msg=1") == good_tag(mk, b"user=alice", b";msg=1")
   print(same_naive, same_good)
   # True False
   ```
3. ```python no-run
   for bits in (128, 64):
       print(bits, "%.3g" % math.sqrt(2 * 2 ** bits * 1e-6))
   # 128 2.61e+16
   # 64 6.07e+06
   ```
   The 64-bit space reaches a one-in-a-million risk after only about 6 million messages, while 128 bits is far beyond any workload.
4. ```python no-run
   class Receiver:
       def __init__(self, key):
           self.aead, self.last = ToyAEAD(key), 0
       def receive(self, nonce, boxed, counter):
           pt = self.aead.decrypt(nonce, boxed, b"msg=" + str(counter).encode())
           if counter <= self.last:
               raise ValueError("replay")
           self.last = counter
           return pt

   rx = Receiver(master)
   boxed = ToyAEAD(master).encrypt(bytes(12), b"pay 5", b"msg=1")
   print(rx.receive(bytes(12), boxed, 1))
   try:
       rx.receive(bytes(12), boxed, 1)
   except ValueError as e:
       print("rejected:", e)
   # rejected: replay
   ```
   The counter in the AAD stops an attacker relabelling an old message as a new one; the receiver's stored `last` stops resending it unchanged.
5. Every modification should be rejected.
   ```python no-run
   accepted = 0
   for i in range(len(blob) * 8):
       bad = bytearray(blob)
       bad[i // 8] ^= 1 << (i % 8)
       try:
           open_(master, bytes(bad), aad)
           accepted += 1
       except ValueError:
           pass
   print(accepted, "of", len(blob) * 8, "bit flips accepted")
   # 0 of 488 bit flips accepted
   ```
6. (a) A **hash** (SHA-256) published by the vendor over a channel you trust, or better a **signature**, because a plain hash on the same page as the file proves nothing if the page is compromised. (b) A **MAC** (HMAC-SHA256 over the request body, compared with `compare_digest`), since both sides hold the secret. (c) A **signature**, because only the named person holds the private key and anyone can verify. (d) **AEAD encryption** (AES-GCM or ChaCha20-Poly1305) with the record id as associated data, with the key held in a key-management service.

</details>

### Order of Operations and the Padding Oracle

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import hashlib, hmac, itertools, struct

def keystream(key, nonce, n):
    out = b""
    for counter in itertools.count():
        if len(out) >= n:
            break
        out += hashlib.sha256(key + nonce + struct.pack(">Q", counter)).digest()
    return out[:n]

def xor(a, b):
    return bytes(x ^ y for x, y in zip(a, b))

def toy_crypt(key, nonce, data):
    return xor(data, keystream(key, nonce, len(data)))

def derive(master, label):
    return hmac.new(master, label, hashlib.sha256).digest()

def seal(master, nonce, plaintext, aad=b""):                   # encrypt-then-MAC
    k_enc, k_mac = derive(master, b"enc"), derive(master, b"mac")
    ct = toy_crypt(k_enc, nonce, plaintext)
    body = struct.pack(">Q", len(aad)) + aad + nonce + ct
    return nonce + ct + hmac.new(k_mac, body, hashlib.sha256).digest()

def eam_seal(master, nonce, pt):                               # encrypt-and-MAC: the tag covers the PLAINTEXT
    k_enc, k_mac = derive(master, b"enc"), derive(master, b"mac")
    return nonce + toy_crypt(k_enc, nonce, pt) + hmac.new(k_mac, pt, hashlib.sha256).digest()

master = bytes(range(32))
b1 = eam_seal(master, bytes([1]) * 12, b"vote: yes")
b2 = eam_seal(master, bytes([2]) * 12, b"vote: yes")
b3 = eam_seal(master, bytes([3]) * 12, b"vote: no!")
# False True False
f1, f2 = seal(master, bytes([1]) * 12, b"vote: yes"), seal(master, bytes([2]) * 12, b"vote: yes")
# False

def round_fn(bkey, rnd, half):
    return hashlib.sha256(bkey + bytes([rnd]) + half).digest()[:8]

def enc_block(bkey, block):
    left, right = block[:8], block[8:]
    for rnd in range(4):
        left, right = right, xor(left, round_fn(bkey, rnd, right))
    return left + right

def dec_block(bkey, block):
    left, right = block[:8], block[8:]
    for rnd in reversed(range(4)):
        left, right = xor(right, round_fn(bkey, rnd, left)), left
    return left + right

def pad(data, size=16):
    n = size - len(data) % size
    return data + bytes([n]) * n

def padding_ok(plain):
    n = plain[-1]
    return 1 <= n <= 16 and plain[-n:] == bytes([n]) * n

def cbc_encrypt(bkey, iv, data):
    data, prev, out = pad(data), iv, b""
    for i in range(0, len(data), 16):
        prev = enc_block(bkey, xor(data[i:i + 16], prev))      # each block is mixed with the previous ciphertext
        out += prev
    return out

def cbc_decrypt_raw(bkey, iv, ct):
    prev, out = iv, b""
    for i in range(0, len(ct), 16):
        out += xor(dec_block(bkey, ct[i:i + 16]), prev)
        prev = ct[i:i + 16]
    return out

bkey, iv = bytes(range(16)), bytes(range(100, 116))
# [16, 16, 32]
# b'HELLO\x0b\x0b\x0b\x0b\x0b\x0b\x0b\x0b\x0b\x0b\x0b'
same = b"SIXTEEN BYTES!!!" * 3
cbc_same = cbc_encrypt(bkey, iv, same)
# 3
# True

msg = b"A" * 16 + b"admin=0;pad=XXXX"                # two blocks; the attacker knows the second block's layout
c = bytearray(cbc_encrypt(bkey, iv, msg))
c[6] ^= ord("0") ^ ord("1")                          # edit byte 6 of ciphertext block 0
out = cbc_decrypt_raw(bkey, iv, bytes(c))
# False b'admin=1;pad=XXXX'

mkey = b"M" * 32

def mte_seal(pt):
    return iv + cbc_encrypt(bkey, iv, pt + hmac.new(mkey, pt, hashlib.sha256).digest())

def mte_open(blob):
    plain = cbc_decrypt_raw(bkey, blob[:16], blob[16:])
    if not padding_ok(plain):
        raise ValueError("bad padding")
    body = plain[:-plain[-1]]
    pt, tag = body[:-32], body[-32:]
    if not hmac.compare_digest(tag, hmac.new(mkey, pt, hashlib.sha256).digest()):
        raise ValueError("bad mac")
    return pt

def etm_seal(pt):
    body = iv + cbc_encrypt(bkey, iv, pt)
    return body + hmac.new(mkey, body, hashlib.sha256).digest()

def etm_open(blob):
    body, tag = blob[:-32], blob[-32:]
    if not hmac.compare_digest(tag, hmac.new(mkey, body, hashlib.sha256).digest()):
        raise ValueError("authentication failed")              # one error for every kind of failure
    plain = cbc_decrypt_raw(bkey, body[:16], body[16:])
    return plain[:-plain[-1]]

secret = b"session=alice;admin=0"
blob = mte_seal(secret)
# 21 80 b'session=alice;admin=0'
# b'session=alice;admin=0'

def responses(open_fn, guesses=range(256)):
    seen = set()
    for g in guesses:
        forged_prev = bytes(15) + bytes([g])
        try:
            open_fn(forged_prev + blob[16:32])               # attacker-chosen IV, one real ciphertext block
            seen.add("ok")
        except ValueError as e:
            seen.add(str(e))
    return sorted(seen)

# ['bad mac', 'bad padding']
# ['authentication failed']

class PaddingOracle:
    def __init__(self):
        self.count = 0
    def __call__(self, prev_block, block):
        self.count += 1
        try:
            mte_open(prev_block + block)
        except ValueError as e:
            return str(e) != "bad padding"          # True means the padding was valid
        return True

def recover_block(oracle, prev, block):
    inter = bytearray(16)                           # D(block): what the block decrypts to before the XOR with prev
    for pos in range(15, -1, -1):
        want = 16 - pos                             # padding value we are forcing: 01, 02, 03, ...
        forged = bytearray(16)
        for j in range(pos + 1, 16):
            forged[j] = inter[j] ^ want             # already-known bytes now decrypt to `want`
        for guess in range(256):
            forged[pos] = guess
            if oracle(bytes(forged), block):
                if pos == 15:                       # rule out accidental longer padding such as 02 02
                    probe = bytearray(forged)
                    probe[14] ^= 1
                    if not oracle(bytes(probe), block):
                        continue
                inter[pos] = guess ^ want
                break
        else:
            return None
    return xor(bytes(inter), prev)                  # real plaintext = D(block) XOR the true previous block

oracle = PaddingOracle()
parts = [blob[i:i + 16] for i in range(0, len(blob), 16)]
recovered = b"".join(recover_block(oracle, parts[i], parts[i + 1]) for i in range(len(parts) - 1))
# b'session=alice;admin=0' 64
# 6257
```

</details>

1. Using `eam_seal`, encrypt six messages that alternate `b"vote: yes"` and `b"vote: no!"` with six different nonces, and count the distinct tags. Do the same with `seal`.
2. Run `recover_block` on only the **first** ciphertext block of the session token (`parts[0]` as `prev`, `parts[1]` as `block`) with a fresh `PaddingOracle`. What plaintext and how many queries?
3. In CBC, flip one bit of ciphertext block 0 in a two-block message and decrypt. Which plaintext block is garbled and which shows a predictable change?
4. Make `mte_open` return one error text, `"invalid"`, for both failures, and re-run `responses`. Does this fully close the hole?
5. Show that ECB (independent blocks) and CBC treat three identical blocks differently by counting distinct ciphertext blocks. (Use `enc_block` directly for the ECB case.)
6. Why does PKCS#7 add a full block of padding to a 16-byte message? Show what `pad` returns for 16 bytes.

<details>
<summary>Solutions</summary>

1. Encrypt-and-MAC gives two distinct tags (one per vote value); encrypt-then-MAC gives six.
   ```python no-run
   votes = [b"vote: yes", b"vote: no!"] * 3
   tags_eam = {eam_seal(master, bytes([i]) * 12, v)[-32:] for i, v in enumerate(votes)}
   tags_etm = {seal(master, bytes([i]) * 12, v)[-32:] for i, v in enumerate(votes)}
   print(len(tags_eam), len(tags_etm))
   # 2 6
   ```
2. ```python no-run
   one = PaddingOracle()
   print(recover_block(one, parts[0], parts[1]))
   # b'session=alice;ad'
   print(one.count)
   # 376
   ```
   The block is `session=alice;ad`. This first block is cheap because our demo IV bytes happen to be close to the ASCII text, so the values being searched for are small numbers; blocks chained to random ciphertext need about 128 guesses per byte on average, so on the order of two thousand queries per block (the full four-block run above averaged about 1,560 per block).
3. Block 0 becomes unrelated bytes (its decryption is changed everywhere) and block 1 shows exactly the flipped bit.
   ```python no-run
   m2 = b"A" * 16 + b"B" * 16
   c2 = bytearray(cbc_encrypt(bkey, iv, m2))
   c2[3] ^= 1
   out = cbc_decrypt_raw(bkey, iv, bytes(c2))
   print(out[:16] == b"A" * 16, out[16:32])
   # False b'BBBCBBBBBBBBBBBB'
   ```
4. ```python no-run
   def mte_open_uniform(blob):
       try:
           return mte_open(blob)
       except ValueError:
           raise ValueError("invalid") from None

   def responses2(guesses=range(256)):
       seen = set()
       for g in guesses:
           try:
               mte_open_uniform(bytes(15) + bytes([g]) + blob[16:32])
               seen.add("ok")
           except ValueError as e:
               seen.add(str(e))
       return sorted(seen)

   print(responses2())
   # ['invalid']
   ```
   The text is now uniform, but the server still does less work when the padding is bad (it never reaches the MAC check), and that timing difference is another oracle. The real fix is to verify a MAC over the ciphertext first, or use an AEAD.
5. ```python no-run
   blk = b"SIXTEEN BYTES!!!"
   ecb = [enc_block(bkey, blk) for _ in range(3)]
   print(len(set(ecb)), len({cbc_same[i:i + 16] for i in range(0, 48, 16)}))
   # 1 3
   ```
6. If a 16-byte message were left unpadded, the receiver could not tell whether a last byte of `01` is padding or data. Always adding at least one padding byte makes stripping unambiguous.
   ```python no-run
   print(pad(b"A" * 16)[16:])
   # b'\x10\x10\x10\x10\x10\x10\x10\x10\x10\x10\x10\x10\x10\x10\x10\x10'
   ```

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Stream Ciphers, Nonces and Malleability](01-stream-ciphers-nonces-and-malleability.md) · [MACs, AEAD and Nonce Management](02-macs-aead-and-nonce-management.md) · [Order of Operations and the Padding Oracle](03-order-of-operations-and-the-padding-oracle.md)
