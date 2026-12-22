# Order of Operations and the Padding Oracle: Why Verify Before You Decrypt

**Prerequisites:** [stream ciphers, nonces and malleability](01-stream-ciphers-nonces-and-malleability.md) (the toy block cipher, malleability), [MACs, AEAD and nonce management](02-macs-aead-and-nonce-management.md) (HMAC, encrypt-then-MAC). **You will learn:** the three ways to combine encryption and a MAC (**encrypt-then-MAC**, **MAC-then-encrypt**, **encrypt-and-MAC**) and which is safe, how **CBC mode** chains blocks and why it needs padding, how a **padding oracle** (a simulated one, defensive framing) recovers a secret from nothing but an error message, why one uniform error and verify-first close the hole, and how **CBC, CTR and GCM** compare.

> **Warning: never use home-made cryptography in real systems.** The padding-oracle simulation below runs against a toy server that you control, to show *why* the real rules exist. Real code uses a vetted AEAD (AES-GCM or ChaCha20-Poly1305 through the `cryptography` package, or libsodium through PyNaCl); neither is in the standard library, so the demos use `hashlib`, `hmac` and `struct`. Keys and nonces are fixed so output is reproducible; real code takes them from `secrets`.

## 1. In plain words

You have a message and two jobs: lock it (encrypt) and seal it (MAC). There are three orders, like three ways of packing a parcel. You can lock the box and then seal the **outside** of the locked box (encrypt-then-MAC). You can seal the letter, then lock letter and seal together (MAC-then-encrypt). Or you can lock the letter and separately stick a seal that describes the **letter inside** on the outside (encrypt-and-MAC).

Only the first order lets the receiver inspect the seal **before** opening the box. In the other two, the receiver must open the box first, and how the opening goes wrong (an error message, a pause) can tell an attacker secrets about what is inside. That leak is the padding oracle.

## 2. The three compositions

| Composition | What it does | Verdict |
|-------------|--------------|---------|
| **Encrypt-then-MAC** | `c = E(m)`, `tag = MAC(c)`; verify the tag first | Safe. Garbage is rejected before decryption. |
| **MAC-then-encrypt** | `t = MAC(m)`, `c = E(m \|\| t)`; decrypt, then verify | Fragile. You must decrypt (and unpad) untrusted data before you can verify. |
| **Encrypt-and-MAC** | `c = E(m)`, `tag = MAC(m)`; send both | Leaky. The tag is a function of the plaintext. |

**Encrypt-and-MAC leaks equality.** A deterministic tag over the plaintext is identical whenever the plaintext is identical, even though the nonces (and so the ciphertexts) differ. Here are the helper functions (the toy stream cipher and encrypt-then-MAC from the previous lessons, copied so this page runs on its own) and the comparison:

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
print(b1[12:21] == b2[12:21], b1[-32:] == b2[-32:], b1[-32:] == b3[-32:])
# False True False
f1, f2 = seal(master, bytes([1]) * 12, b"vote: yes"), seal(master, bytes([2]) * 12, b"vote: yes")
print(f1[-32:] == f2[-32:])
# False
```

The ciphertexts of blobs 1 and 2 differ (first value), but their tags are equal (second value), so an observer learns that two votes are identical without breaking anything. Blob 3, a different vote, has a different tag. With encrypt-then-MAC the tags differ because the nonce and ciphertext differ.

## 3. CBC mode in plain words

**CBC** (cipher block chaining) is a block-cipher mode with no keystream. Each plaintext block is XORed with the **previous ciphertext block** (the first with a random **IV**) and then encrypted. Chaining means identical plaintext blocks no longer give identical ciphertext blocks, which fixes the ECB pattern leak from the first lesson. Decryption reverses it: `P[i] = Decrypt(C[i]) XOR C[i-1]`.

Because the cipher only handles whole 16-byte blocks, the message is **padded**. The common scheme, **PKCS#7**, appends `n` bytes each of value `n` (so 5 bytes of padding are `05 05 05 05 05`). The receiver strips the padding after decrypting, first checking that it is well formed. That check is the weak spot.

Here is toy CBC on the toy Feistel block cipher from the first lesson (copied again; teaching only):

```python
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
print([len(pad(b"A" * n)) for n in (0, 15, 16)])
# [16, 16, 32]
print(pad(b"HELLO"))
# b'HELLO\x0b\x0b\x0b\x0b\x0b\x0b\x0b\x0b\x0b\x0b\x0b'
same = b"SIXTEEN BYTES!!!" * 3
cbc_same = cbc_encrypt(bkey, iv, same)
print(len({cbc_same[i:i + 16] for i in range(0, 48, 16)}))
# 3
print(cbc_decrypt_raw(bkey, iv, cbc_same)[:48] == same)
# True
```

Three identical blocks encrypt to three different ciphertext blocks, so the repeat does not show. Note that a 16-byte message gets a whole extra padding block (lengths 16, 16 and 32 for inputs of 0, 15 and 16 bytes): without it the receiver could not tell a real trailing `01` from padding.

CBC is still **malleable**, in a way worth knowing: flipping a bit in ciphertext block `i` garbles plaintext block `i` and flips *the same bit* in block `i+1`.

```python
msg = b"A" * 16 + b"admin=0;pad=XXXX"                # two blocks; the attacker knows the second block's layout
c = bytearray(cbc_encrypt(bkey, iv, msg))
c[6] ^= ord("0") ^ ord("1")                          # edit byte 6 of ciphertext block 0
out = cbc_decrypt_raw(bkey, iv, bytes(c))
print(out[:16] == b"A" * 16, out[16:32])
# False b'admin=1;pad=XXXX'
```

Block 1 now reads `admin=1`: byte 6 changed by exactly the XOR we applied, while block 0 (first value `False`) decrypts to unrelated bytes. An attacker who tolerates one garbled block can still steer the next one, which is why CBC without a MAC is not safe either.

## 4. MAC-then-encrypt and the padding oracle

If the receiver decrypts first and then checks the padding and the MAC, two different failure messages ("bad padding" and "bad mac") tell an attacker whether a modified ciphertext decrypted to valid padding. That single yes-or-no answer, asked a few thousand times, lets the attacker recover the plaintext **without the key**. This is the **padding oracle** attack. Variants of it have broken real TLS and web-framework deployments (the Lucky Thirteen timing attack on TLS, and Microsoft's ASP.NET fix MS10-070). TLS 1.3 keeps only AEAD cipher suites, so it has no CBC suites. The simulation below is defensive: it shows why verify-first and uniform errors are rules and not style.

Two toy servers keep a session token. The first is MAC-then-encrypt (it decrypts, checks padding, then checks the MAC and reports different errors). The second is encrypt-then-MAC (it verifies a tag over IV and ciphertext first and reports one error):

```python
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
print(len(secret), len(blob), mte_open(blob))
# 21 80 b'session=alice;admin=0'
print(etm_open(etm_seal(secret)))
# b'session=alice;admin=0'
```

The attacker can only call the server with chosen ciphertexts and read the error text. For each guess `g` for the last byte of a forged previous block, the response is either "bad padding" or something else. Across all 256 guesses:

```python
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

print(responses(mte_open))
# ['bad mac', 'bad padding']
print(responses(lambda b: etm_open(b + bytes(32))))
# ['authentication failed']
```

The MAC-then-encrypt server answers with two different messages, and the difference **is** the oracle. The encrypt-then-MAC server gives one answer to every tampered input, so there is nothing to learn. (A server that returns the same text but takes visibly longer in one case still leaks, hence verify-first and constant-time checks.)

Now the attack against the leaky server, counting queries. The attacker modifies the previous block `prev` so that the target block decrypts to padding they control, and learns the block's decrypted ("intermediate") value one byte at a time, from the last byte backwards:

```python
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
print(recovered[:21], len(recovered))
# b'session=alice;admin=0' 64
print(oracle.count)
# 6257
```

Without ever seeing the key, the attacker recovered the session token (the first 21 bytes) and the MAC and padding bytes after it, with about six thousand requests (at most 256 guesses per byte, half that on average), exploiting nothing but the error difference. Against the encrypt-then-MAC server the attacker cannot start, because every probe yields the same answer.

## 5. How to close the hole

1. **Verify before you decrypt** (encrypt-then-MAC), so forged ciphertext never reaches the padding code.
2. **Return one generic error** for every failure, and make the failure paths take the same time (`hmac.compare_digest`, no early exits).
3. **Use an AEAD** (AES-GCM, ChaCha20-Poly1305), which has no padding and does the verify-first for you.
4. Avoid CBC in new designs. If a legacy protocol needs it, use encrypt-then-MAC and a library.

## 6. CBC versus CTR versus GCM

| | **CBC** | **CTR** | **GCM / ChaCha20-Poly1305** |
|---|---------|---------|------------------------------|
| Kind | block mode with chaining | block cipher turned into a stream cipher | CTR (or ChaCha20) plus an authentication tag |
| Needs padding | yes | no | no |
| Nonce or IV | unpredictable IV | unique nonce, never repeated | unique nonce, never repeated |
| Authenticates | no | no | **yes** (AEAD) |
| Parallel encryption | no (chained) | yes | yes |
| Malleable | yes (garbles one block, flips a bit in the next) | yes (bit flips map directly) | no: any change fails the tag |
| Famous failures | padding oracle, predictable IV | nonce reuse | nonce reuse (catastrophic for GCM) |
| Use today | legacy only, with encrypt-then-MAC | as a building block | the default choice |

## 7. What changes in real systems

- **Libraries hide this.** `AESGCM(key).decrypt(nonce, data, aad)` verifies the tag first and raises one `InvalidTag` error for every failure; you cannot make the CBC mistake because the API has no padding step.
- **Where CBC survives** (old TLS versions, file formats, some hardware) the safe pattern is encrypt-then-MAC, and protocol designers have added extensions to force it. Check what your stack negotiates instead of trusting defaults.
- **Timing is part of the interface.** Even with identical error text, code paths that do more work for one kind of failure can be told apart by response time, so the verification step must be the first and a constant-time one.
- **Logging is a channel too.** An error log or monitoring metric that distinguishes "bad padding" from "bad MAC" and is visible to the sender recreates the oracle.

## 8. Common mistakes

- Decrypting before verifying, or "validating" decrypted data and returning detailed error messages.
- Different errors, status codes or response times for padding failure versus MAC failure.
- MAC-then-encrypt, or MACing only the plaintext, in a home-made scheme.
- Using CBC with a predictable or constant IV.
- Encrypt-and-MAC with a deterministic tag over the plaintext (leaks which messages are equal).
- Assuming "it is TLS-like, so it is fine" for an application-layer protocol built on raw CBC.

## 9. Two real-world examples

Both are illustrative scenarios, not reports of specific incidents.

**Example 1: A signed-and-encrypted cookie that leaked through its error messages.** A web framework stores a session in a cookie encrypted with CBC and followed by a MAC computed over the plaintext. On a bad cookie the server answers "invalid padding" in one case and "invalid signature" in another. An attacker who can send any number of cookies recovers the session contents without the key, as in section 4. The fix is encrypt-then-MAC (or an AEAD such as AES-GCM through the framework's API) with a single generic failure response.

**Example 2: A voting tally that leaked through its tags.** A system encrypts each ballot and attaches `HMAC(key, ballot)` so the tally server can check integrity. Because the tag is over the plaintext, a database administrator who cannot decrypt anything can still group ballots by tag and count how many voters chose each option. Switching to encrypt-then-MAC (tag over nonce and ciphertext) makes every tag unique.

## 10. Practice

1. Using `eam_seal`, encrypt six messages that alternate `b"vote: yes"` and `b"vote: no!"` with six different nonces, and count the distinct tags. Do the same with `seal`.
2. Run `recover_block` on only the **first** ciphertext block of the session token (`parts[0]` as `prev`, `parts[1]` as `block`) with a fresh `PaddingOracle`. What plaintext and how many queries?
3. In CBC, flip one bit of ciphertext block 0 in a two-block message and decrypt. Which plaintext block is garbled and which shows a predictable change?
4. Make `mte_open` return one error text, `"invalid"`, for both failures, and re-run `responses`. Does this fully close the hole?
5. Show that ECB (independent blocks) and CBC treat three identical blocks differently by counting distinct ciphertext blocks. (Use `enc_block` directly for the ECB case.)
6. Why does PKCS#7 add a full block of padding to a 16-byte message? Show what `pad` returns for 16 bytes.

<details>
<summary>Solutions</summary>

1. Encrypt-and-MAC gives two distinct tags (one per vote value); encrypt-then-MAC gives six.
   ```python
   votes = [b"vote: yes", b"vote: no!"] * 3
   tags_eam = {eam_seal(master, bytes([i]) * 12, v)[-32:] for i, v in enumerate(votes)}
   tags_etm = {seal(master, bytes([i]) * 12, v)[-32:] for i, v in enumerate(votes)}
   print(len(tags_eam), len(tags_etm))
   # 2 6
   ```
2. ```python
   one = PaddingOracle()
   print(recover_block(one, parts[0], parts[1]))
   # b'session=alice;ad'
   print(one.count)
   # 376
   ```
   The block is `session=alice;ad`. This first block is cheap because our demo IV bytes happen to be close to the ASCII text, so the values being searched for are small numbers; blocks chained to random ciphertext need about 128 guesses per byte on average, so on the order of two thousand queries per block (the full four-block run above averaged about 1,560 per block).
3. Block 0 becomes unrelated bytes (its decryption is changed everywhere) and block 1 shows exactly the flipped bit.
   ```python
   m2 = b"A" * 16 + b"B" * 16
   c2 = bytearray(cbc_encrypt(bkey, iv, m2))
   c2[3] ^= 1
   out = cbc_decrypt_raw(bkey, iv, bytes(c2))
   print(out[:16] == b"A" * 16, out[16:32])
   # False b'BBBCBBBBBBBBBBBB'
   ```
4. ```python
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
5. ```python
   blk = b"SIXTEEN BYTES!!!"
   ecb = [enc_block(bkey, blk) for _ in range(3)]
   print(len(set(ecb)), len({cbc_same[i:i + 16] for i in range(0, 48, 16)}))
   # 1 3
   ```
6. If a 16-byte message were left unpadded, the receiver could not tell whether a last byte of `01` is padding or data. Always adding at least one padding byte makes stripping unambiguous.
   ```python
   print(pad(b"A" * 16)[16:])
   # b'\x10\x10\x10\x10\x10\x10\x10\x10\x10\x10\x10\x10\x10\x10\x10\x10'
   ```

</details>

## 11. Check yourself

1. Name the three ways to combine encryption and a MAC and give the verdict on each.
2. Why does encrypt-and-MAC leak information?
3. What is a padding oracle, in one sentence?
4. Why does "decrypt first, verify later" create one?
5. Why is returning the same error text not enough on its own?
6. Why does CBC need padding while CTR and GCM do not?
7. How is CBC malleable, and why is that still a problem?
8. Why do AEAD APIs make this attack impossible by design?

<details>
<summary>Answers</summary>

1. Encrypt-then-MAC is safe; MAC-then-encrypt is fragile because the receiver must decrypt untrusted data before verifying; encrypt-and-MAC leaks because the tag is a function of the plaintext.
2. A deterministic MAC over the plaintext is equal for equal plaintexts, so an observer can tell which messages are identical even when the ciphertexts differ.
3. A padding oracle is any signal (an error message, a status code, a response time) that tells an attacker whether a ciphertext they modified decrypted to validly padded plaintext, which lets them recover the plaintext without the key.
4. The receiver must unpad and parse attacker-chosen data before it can check authenticity, so its behaviour on that data reveals information about the key-protected plaintext.
5. Work done on one failure path but not the other can be measured, and logs or metrics visible to the sender can distinguish them. All failure paths must be indistinguishable, which is easiest when the tag is verified first.
6. CBC encrypts whole blocks, so the message length must be a multiple of the block size. CTR and GCM XOR a keystream with the data, so they handle any length.
7. Flipping a bit in ciphertext block `i` garbles block `i` and flips the same bit in block `i+1`, so an attacker who can tolerate one garbled block can steer the next one, and without a MAC nothing detects it.
8. They verify the authentication tag before producing any plaintext, have no padding step to leak, and raise a single error for every failure.

</details>

[Back to Security](../README.md)
