# Stream Ciphers, Nonces and Malleability: Why Encryption Alone Is Not Enough

**Prerequisites:** [cryptography and TLS lab](../../07-networking/tls-security/01-cryptography-and-tls-lab.md) (hashes, symmetric versus asymmetric), [authentication](../authentication/README.md) (tokens and signed cookies), [logic gates to an ALU](../../00-foundations/computer-architecture/01-logic-gates-to-an-alu.md) (the XOR gate). **You will learn:** the three goals of cryptography, how a **stream cipher** works (a toy one built from SHA-256, for teaching only), how **block ciphers** differ and why **ECB mode** leaks patterns, why reusing a **nonce** is a disaster (the XOR of two ciphertexts and **crib dragging**), and why ciphertext is **malleable**: an attacker can change a bank amount without ever knowing the key.

> **Warning: never use home-made cryptography in real systems.** Every cipher below is written to be understood and then thrown away. Real code uses a vetted library: libsodium through PyNaCl, or the `cryptography` package with AES-GCM or ChaCha20-Poly1305. Neither package is in the standard library, so this page uses only `hashlib`, `struct` and `itertools`. Demos use fixed keys and nonces so the output is reproducible; real code takes keys and nonces from `secrets` or `os.urandom`.

## 1. In plain words

Imagine posting a letter in a locked box. **Encryption** is the lock: strangers cannot read the letter. But a lock does not stop someone swapping the box, cutting a corner off the letter, or replaying yesterday's letter. For that you need a tamper-evident seal, which the second lesson builds.

This lesson is about the lock itself and the three ways it fails when used carelessly:

- A **stream cipher** makes a long secret scribble (the **keystream**) and mixes it into the message. If you use the same scribble twice, an attacker can peel it off.
- A **block cipher** scrambles fixed-size chunks. If you scramble each chunk independently, identical chunks look identical and the shape of your data shows through.
- Both are **malleable**: change the ciphertext in the right place and the plaintext changes in the right place, with no key and no error.

## 2. The goals, and why encryption alone is not enough

| Goal | Question it answers | Typical tool |
|------|---------------------|--------------|
| **Confidentiality** | Can others read it? | Encryption (AES, ChaCha20) |
| **Integrity** | Was it changed? | MAC or signature |
| **Authenticity** | Who made it? | MAC (shared key) or signature (private key) |

Many people assume "encrypted" means "safe". It does not. Confidentiality and integrity are different properties, and the ciphers in this lesson give only the first. A system that decrypts whatever arrives and believes the result can be made to accept edited messages, and some real attacks recover plaintext only because the system reveals, through error messages or timing, whether a tampered ciphertext decrypted cleanly. The rule that the next lesson turns into code: **always use authenticated encryption, and verify before you decrypt.**

## 3. A stream cipher in plain words (teaching only)

A **stream cipher** produces a long unpredictable byte string, the **keystream**, from a key and a **nonce** ("number used once"), then XORs it with the message. XOR (`^`) flips a bit where the keystream bit is 1 and leaves it alone where it is 0, so XORing twice with the same stream undoes the first XOR: `(p ^ k) ^ k = p`.

Worked example on one byte: plaintext `0100 0001` (the letter `A`) and keystream `0110 1100`.

```python
p, k = 0b01000001, 0b01101100
c = p ^ k
print(format(c, "08b"), format(c ^ k, "08b"))
# 00101101 01000001
```

Here is a toy keystream built from SHA-256 in counter mode: block `i` is `SHA-256(key || nonce || i)`. Encryption and decryption are the same operation.

```python
import hashlib, itertools, struct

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
print(ct.hex())
# b876b97e9fe732fb1a59aef93c8d853dd8692228a0e52e9c4ca662be522659b115c5
print(toy_crypt(key, nonce, ct))
# b'Meet me at the north gate at nine.'
print(len(keystream(key, nonce, 70)))
# 70
```

The ciphertext looks random and the round trip works. A new nonce gives a completely different keystream, so the same message encrypts to something unrelated:

```python
print(toy_crypt(key, b"nonce-0002", pt) == ct)
# False
print(len(set(ct)), len(ct))
# 33 34
```

The 34 ciphertext bytes contain 33 distinct values, with no visible structure from the plaintext (the letter `e` appears many times in the message, yet its ciphertext bytes differ). Real stream ciphers (ChaCha20, or AES in counter mode, which turns a block cipher into a stream cipher) follow exactly this shape with a much better keystream generator.

## 4. Block ciphers, stream ciphers and why ECB leaks patterns

A **block cipher** is a keyed scrambler for one fixed-size chunk, usually 16 bytes (AES). It is a permutation: every 16-byte input maps to exactly one 16-byte output and back again. On its own it can only encrypt one block, so a **mode of operation** says how to handle longer messages.

| | Stream cipher | Block cipher |
|---|---------------|--------------|
| Unit | one byte or bit at a time | fixed block (16 bytes for AES) |
| Needs padding | no | yes, in modes such as ECB and CBC |
| Core idea | keystream XOR message | keyed permutation of a block |
| Examples | ChaCha20, AES-CTR | AES in ECB, CBC, CTR, GCM |

To see a block cipher work without the maths of AES, here is a **toy block cipher**: a four-round **Feistel network** whose round function is SHA-256. A Feistel network splits a block in two halves and repeatedly swaps them, mixing in a keyed function of one half. It is invertible no matter what the round function is, which is why real designs such as DES use it. This toy is for understanding only.

```python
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
print(len(blk), len(e), e.hex())
# 16 16 b82a39834d09abae8aa014aa8b2d2357
print(dec_block(bkey, e))
# b'ATTACK AT DAWN!!'
print(enc_block(bkey, b"ATTACK AT DAWN!?").hex())
# ff845f3260a4ef1fa4e55fd6bafad653
```

Changing one character of the input changes the whole output block (the avalanche effect). So far so good. The trouble starts with the simplest mode, **ECB** (electronic codebook): split the message into blocks, pad the last one, and encrypt each block independently with the same key.

```python
def pad(data, size=16):
    n = size - len(data) % size                 # PKCS#7: n bytes, each of value n
    return data + bytes([n]) * n

def ecb_encrypt(bkey, data):
    data = pad(data)
    return b"".join(enc_block(bkey, data[i:i + 16]) for i in range(0, len(data), 16))

def ecb_decrypt(bkey, ct):
    plain = b"".join(dec_block(bkey, ct[i:i + 16]) for i in range(0, len(ct), 16))
    return plain[:-plain[-1]]

print(pad(b"HELLO"))
# b'HELLO\x0b\x0b\x0b\x0b\x0b\x0b\x0b\x0b\x0b\x0b\x0b'
```

The flaw: **equal plaintext blocks give equal ciphertext blocks**. A small ASCII picture (each row is exactly 16 pixels, so one row is one block) shows what an eavesdropper sees. Below, each distinct ciphertext block gets a letter label:

```python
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
print(len(blocks), len(labels))
# 7 3
```

Seven rows produced only three distinct ciphertext blocks: the attacker cannot read the pixels, but sees which rows are equal, so the outline of the shape (the famous "ECB penguin" effect on real images) leaks. Compare with the stream cipher from section 3, where every 16-byte chunk is XORed with different keystream bytes:

```python
sc = toy_crypt(key, b"img-nonce", data)
print(len({sc[i:i + 16] for i in range(0, len(sc), 16)}))
# 7
```

All seven chunks are different. Block cipher modes fix ECB by making each block's encryption depend on something that changes: **CBC** chains the previous ciphertext block into the next, **CTR** turns the block cipher into a keystream generator (a stream cipher), and **GCM** is CTR plus an authentication tag.

ECB has a second, nastier problem: because blocks are independent, an attacker can **cut and paste** blocks between messages and every block still decrypts correctly.

```python
head = b"TRANSFER  v1    "
m1 = head + b"TO:BOB  AMT:0010"
m2 = head + b"TO:EVE  AMT:9999"
c1, c2 = ecb_encrypt(bkey, m1), ecb_encrypt(bkey, m2)
print(c1[:16] == c2[:16], c1[16:32] == c2[16:32])
# True False
forged = c1[:16] + c2[16:32] + c1[32:]       # take block 2 from the other message
print(ecb_decrypt(bkey, forged))
# b'TRANSFER  v1    TO:EVE  AMT:9999'
```

The attacker never learned the key or the plaintexts. They took the recipient block from a message they captured earlier and produced a valid transfer to themselves. Lesson: **never use ECB for data that has structure**, and remember that no mode of operation by itself stops splicing; authentication does.

## 5. The nonce-reuse disaster

If two messages use the **same key and nonce**, they get the **same keystream** `k`. Then `c1 ^ c2 = (p1 ^ k) ^ (p2 ^ k) = p1 ^ p2`: the key cancels out and the attacker holds the XOR of the two plaintexts. English text has so much structure that this is usually enough to recover both.

```python
m1 = b"Attack the east wall at dawn, bring ropes."
m2 = b"The vault code is 4417 and the guard naps."
c1 = toy_crypt(key, nonce, m1)          # SAME key and nonce: the mistake
c2 = toy_crypt(key, nonce, m2)
print(len(m1), len(m2))
# 42 42
print(xor(c1, c2) == xor(m1, m2))
# True
```

The attacker never touched the key. Now **crib dragging**: guess a word that probably appears in one message (a "crib"), slide it along `x = c1 ^ c2`, and XOR at each offset. At the right offset the result is readable text from the *other* message; at wrong offsets it is junk.

```python
x = xor(c1, c2)
crib = b" the east "                     # a guess about message 1
for i in range(len(x) - len(crib) + 1):
    guess = xor(x[i:i + len(crib)], crib)
    if all(chr(b).isalnum() or b == 32 for b in guess):      # keep only readable-looking hits
        print(i, guess)
# 6 b'ult code i'
```

Only offset 6 survives, and it reveals `ult code i` from message 2. The attacker guesses "vault code", XORs back to learn more of message 1, and the two messages unravel word by word. With a known start such as a protocol header, one message gives away the other directly:

```python
print(xor(x[:11], b"Attack the "))       # the attacker knows (or guesses) how message 1 starts
# b'The vault c'
print(xor(x, m1))                         # if all of one plaintext is known, the other falls out
# b'The vault code is 4417 and the guard naps.'
```

Worse, once an attacker knows one plaintext they hold the **keystream itself**, and can decrypt every other message that used the same (key, nonce), including ones that are not known yet:

```python
ks = xor(c1, m1)                                     # recovered keystream
print(ks == keystream(key, nonce, len(m1)))
# True
c3 = toy_crypt(key, nonce, b"Third message, same nonce, same fate.")
print(xor(c3, ks[:len(c3)]))
# b'Third message, same nonce, same fate.'
```

A **different** nonce gives an unrelated keystream, so the recovered one is useless and the XOR of ciphertexts leaks nothing:

```python
print(xor(toy_crypt(key, b"a", m1), toy_crypt(key, b"b", m2)) == xor(m1, m2))
# False
```

**The rule:** a (key, nonce) pair must never encrypt two different messages. The nonce is not secret (it travels beside the ciphertext), it only has to be unique. Nonce reuse has broken real deployments of several protocols, and the second lesson spends a section on choosing nonces safely.

## 6. Malleability: changing a message without the key

With a stream cipher, flipping ciphertext bit `j` flips plaintext bit `j` after decryption and changes nothing else. If the attacker knows or guesses the message format, they can edit it precisely. Cryptographers call this **malleability**.

```python
order = b"PAY BOB   100 EUR"
c = toy_crypt(key, b"n-order-1", order)
off = order.index(b"100")                          # attacker knows where the amount sits
delta = xor(b"100", b"900")                        # difference between old and new amount
forged = bytearray(c)
for j, d in enumerate(delta):
    forged[off + j] ^= d                           # edit the ciphertext only
print(toy_crypt(key, b"n-order-1", bytes(forged)))  # the receiver decrypts happily
# b'PAY BOB   900 EUR'
```

The amount changed from 100 to 900 with no key and no error. Encryption gave confidentiality and zero integrity. Notice that the attacker needed to know the old text at that position; formats that are fixed and predictable (JSON field names, protocol headers, amounts in a known place) make that easy. Changing the recipient works the same way:

```python
forged = bytearray(c)
for j, d in enumerate(xor(b"BOB", b"EVE")):
    forged[4 + j] ^= d
print(toy_crypt(key, b"n-order-1", bytes(forged)))
# b'PAY EVE   100 EUR'
```

## 7. "Why not just hide a hash inside the message?"

A natural idea: append `SHA-256(message)` to the plaintext before encrypting, so a changed message will not match its hash. It fails, because SHA-256 has **no secret**. The attacker who knows the old message can compute the new hash and flip the ciphertext bits for both the message and the hash:

```python
msg = b"PAY BOB   100 EUR"
packed = msg + hashlib.sha256(msg).digest()             # message plus unkeyed hash
c = toy_crypt(key, b"n-order-2", packed)

new_msg = b"PAY BOB   900 EUR"
new_packed = new_msg + hashlib.sha256(new_msg).digest()
delta = xor(packed, new_packed)                         # attacker can compute this without the key
forged = xor(c, delta)

plain = toy_crypt(key, b"n-order-2", forged)
body, tag = plain[:-32], plain[-32:]
print(body, tag == hashlib.sha256(body).digest())
# b'PAY BOB   900 EUR' True
```

The "integrity check" passes on the forged message. A hash proves nothing about who made the data; only a **keyed** check (a MAC, covered in the next lesson) does, because the attacker cannot compute it.

## 8. What changes in real systems

- **Real ciphers replace the toys.** AES and ChaCha20 have decades of analysis; the SHA-256 counter mode here has none and is only a model of the shape. Real stream-style modes (AES-CTR, ChaCha20) share the properties shown here: nonce reuse is fatal and ciphertext is malleable.
- **The modes you meet in practice** are CBC (older systems), CTR, and the authenticated modes GCM and ChaCha20-Poly1305 (TLS 1.3 uses only authenticated ones). ECB should appear only in cryptographic test code.
- **Nonces are managed by the library** wherever possible (libsodium's `SecretBox`, Fernet). When you must supply one, uniqueness is your job.
- **Do not roll your own.** Use PyNaCl or the `cryptography` package. The point of this lesson is to recognise the failure modes in code review, not to write ciphers.

## 9. Common mistakes

- Treating "encrypted" as "tamper-proof" and decrypting attacker-supplied data without any authentication.
- Reusing a (key, nonce) pair: a counter reset after a crash, a hard-coded initial vector, two servers sharing a key and a counter.
- Using ECB (often by accident, because it is the default of some APIs) for data with structure or repetition.
- Adding an unkeyed hash or CRC inside the ciphertext as the "integrity check".
- Assuming the attacker must guess the whole message: knowing a short header or one field is often enough.
- Treating a nonce as a secret, or hiding it, instead of making it unique.

## 10. Two real-world examples

Both are illustrative scenarios, not reports of specific incidents.

**Example 1: A "secure" message queue that could be edited.** A team encrypts messages with a stream-style cipher so the broker operator cannot read them, and assumes that is enough. A compromised broker cannot read the payload but can flip bytes at known positions: a field such as `"priority":"low"` or an amount can be changed because the format is predictable, and the consumer decrypts it without complaint. The remedy, in the next lesson, is authenticated encryption with the queue name and message id as associated data.

**Example 2: A fixed initial value for every message.** A file-upload service derives one keystream per user and encrypts every file for that user with the same (key, nonce) pair, because "the nonce is not secret anyway". Anyone holding two ciphertexts can XOR them, and the structure of file formats (headers, zero padding) hands over the keystream bytes and then every other file. The fix is a fresh nonce per file, stored beside the ciphertext.

## 11. Practice

1. An attacker holds `c1`, `c2` (same key and nonce) and knows `m1`. Using the variables from section 5, write one expression that recovers `m2` and verify it.
2. Starting from `c = toy_crypt(key, b"n-order-1", b"PAY BOB   100 EUR")`, edit only the ciphertext so it decrypts to `PAY BOB   150 EUR`. Which byte positions change?
3. Encrypt three identical 16-byte blocks with `ecb_encrypt`, then with `toy_crypt`. How many distinct 16-byte blocks does each ciphertext contain?
4. Flip exactly one bit of the plaintext block `b"ATTACK AT DAWN!!"` and count how many of the 128 ciphertext bits of `enc_block` change.
5. Forge the section 7 message so the receiver accepts `b"PAY BOB   500 EUR"` and the embedded SHA-256 check still passes.
6. Write a `NonceGuard` class that remembers every nonce used with a key and raises `ValueError` on a repeat. What is its limitation in a real service with several servers?

<details>
<summary>Solutions</summary>

1. XOR the ciphertexts, then XOR out the known plaintext.
   ```python
   print(xor(xor(c1, c2), m1) == m2)
   # True
   ```
2. Only the middle digit changes (`0` to `5`), so a single byte position is edited.
   ```python
   orig = toy_crypt(key, b"n-order-1", b"PAY BOB   100 EUR")
   off = b"PAY BOB   100 EUR".index(b"100")
   forged = bytearray(orig)
   for j, d in enumerate(xor(b"100", b"150")):
       forged[off + j] ^= d
   print([i for i in range(len(orig)) if forged[i] != orig[i]], toy_crypt(key, b"n-order-1", bytes(forged)))
   # [11] b'PAY BOB   150 EUR'
   ```
3. ECB gives one distinct block (all three equal), the stream cipher three.
   ```python
   three = b"SIXTEEN BYTES!!!" * 3
   e = ecb_encrypt(bkey, three)[:48]
   s = toy_crypt(key, b"n-3", three)
   print(len({e[i:i + 16] for i in range(0, 48, 16)}), len({s[i:i + 16] for i in range(0, 48, 16)}))
   # 1 3
   ```
4. Roughly half of the 128 bits change (the exact count depends on the toy function), which is the avalanche effect.
   ```python
   a = enc_block(bkey, b"ATTACK AT DAWN!!")
   b = enc_block(bkey, bytes([b"ATTACK AT DAWN!!"[0] ^ 1]) + b"TTACK AT DAWN!!")
   print(sum(bin(x ^ y).count("1") for x, y in zip(a, b)), "of 128 bits differ")
   # 79 of 128 bits differ
   ```
5. Compute the new hash yourself, XOR the difference of old and new (message plus hash) into the ciphertext.
   ```python
   c = toy_crypt(key, b"n-order-2", packed)
   target = b"PAY BOB   500 EUR"
   forged = xor(c, xor(packed, target + hashlib.sha256(target).digest()))
   plain = toy_crypt(key, b"n-order-2", forged)
   print(plain[:-32], plain[-32:] == hashlib.sha256(plain[:-32]).digest())
   # b'PAY BOB   500 EUR' True
   ```
6. ```python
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

## 12. Check yourself

1. Name the three goals of cryptography and one tool for each.
2. What exactly do two ciphertexts made with the same key and nonce give an attacker?
3. Why is the nonce not secret, and what is its only requirement?
4. Why does ECB leak patterns, and why is cut-and-paste of blocks possible?
5. Why can an attacker change an encrypted bank amount without the key?
6. Does an unkeyed hash inside the ciphertext stop tampering? Why or why not?
7. What is the difference between a block cipher and a mode of operation?
8. Why is knowing one plaintext enough to break every message under the same (key, nonce)?

<details>
<summary>Answers</summary>

1. Confidentiality (encryption), integrity (MAC or signature), authenticity (MAC with a shared key, or a signature with a private key).
2. The XOR of the two plaintexts, because the keystream cancels. With a known or guessable fragment (crib dragging) the attacker can often recover both messages.
3. It is sent beside the ciphertext and the receiver needs it to decrypt. It only has to be unique per message under one key.
4. Each block is encrypted independently with the same key, so equal plaintext blocks give equal ciphertext blocks, and any ciphertext block decrypts to the same plaintext block wherever it is placed.
5. Stream-style ciphers are malleable: flipping a ciphertext bit flips the same plaintext bit. If the attacker knows the old value at that position they can XOR in the difference to the new value.
6. No. The attacker knows the message, so can compute the new hash and flip both the message and the hash bits. Only a keyed check, such as a MAC, is unforgeable without the key.
7. A block cipher transforms one fixed-size block. A mode (ECB, CBC, CTR, GCM) says how to use it on longer messages, which determines whether patterns leak and whether nonces matter.
8. Known plaintext XOR ciphertext reveals the keystream, and the keystream depends only on key and nonce, so every message using that pair is decrypted by XORing with it.

</details>

[Back to Security](../README.md)
