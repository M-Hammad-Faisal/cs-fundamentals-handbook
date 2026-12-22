# Authentication and Authorization: Exercises

These problems go with the [Authentication and Authorization lesson](README.md). Try each one before opening its solution.

## Problems

### Authentication and Authorization

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import hashlib, hmac, os, time
import secrets, time
import base64, hashlib, hmac, json, time
from functools import wraps
import base64, hashlib, secrets
import time

def hash_password(password: str) -> str:
    salt = os.urandom(16)                                   # unique per user: identical passwords hash differently
    digest = hashlib.scrypt(password.encode(), salt=salt, n=2**14, r=8, p=1, dklen=32)
    return f"scrypt${salt.hex()}${digest.hex()}"            # store the algorithm and salt WITH the hash

def verify_password(password: str, stored: str) -> bool:
    _, salt_hex, digest_hex = stored.split("$")
    digest = hashlib.scrypt(password.encode(), salt=bytes.fromhex(salt_hex), n=2**14, r=8, p=1, dklen=32)
    return hmac.compare_digest(digest.hex(), digest_hex)    # constant-time comparison

stored = hash_password("correct horse battery staple")
# True False
# False

start = time.perf_counter(); verify_password("x", stored); ms = (time.perf_counter() - start) * 1000
# one check takes tens of milliseconds: True

class SessionStore:
    def __init__(self, ttl_seconds=1800):
        self.ttl = ttl_seconds
        self.data = {}                                    # session_id -> (user, expires_at)

    def create(self, user: str) -> str:
        sid = secrets.token_urlsafe(32)                   # unguessable
        self.data[sid] = (user, time.time() + self.ttl)
        return sid

    def user_for(self, sid: str, now=None):
        entry = self.data.get(sid)
        if entry is None:
            return None
        user, expires = entry
        if (now or time.time()) > expires:
            del self.data[sid]                            # expired
            return None
        return user

    def destroy(self, sid: str):
        self.data.pop(sid, None)                          # logout really logs out

store = SessionStore(ttl_seconds=60)
sid = store.create("ada")
# ada None
# None

KEY = b"server-secret-key-change-me"

def b64e(b: bytes) -> str:
    return base64.urlsafe_b64encode(b).rstrip(b"=").decode()

def b64d(s: str) -> bytes:
    return base64.urlsafe_b64decode(s + "=" * (-len(s) % 4))

def make_jwt(claims: dict, key=KEY) -> str:
    header = {"alg": "HS256", "typ": "JWT"}
    signing_input = b64e(json.dumps(header).encode()) + "." + b64e(json.dumps(claims).encode())
    sig = hmac.new(key, signing_input.encode(), hashlib.sha256).digest()
    return signing_input + "." + b64e(sig)

def verify_jwt(token: str, key=KEY) -> dict:
    header_b64, payload_b64, sig_b64 = token.split(".")
    header = json.loads(b64d(header_b64))
    if header.get("alg") != "HS256":                     # PIN the algorithm: never trust the token's own claim
        raise ValueError("unexpected algorithm")
    expected = hmac.new(key, f"{header_b64}.{payload_b64}".encode(), hashlib.sha256).digest()
    if not hmac.compare_digest(expected, b64d(sig_b64)):
        raise ValueError("bad signature")
    claims = json.loads(b64d(payload_b64))
    if claims.get("exp", 0) < time.time():
        raise ValueError("token expired")
    return claims

token = make_jwt({"sub": "ada", "role": "user", "exp": time.time() + 900})
# 2 ada

# Attack 1: change the role in the payload but keep the old signature
h, p, s = token.split(".")
forged_claims = json.loads(b64d(p)); forged_claims["role"] = "admin"
tampered = f"{h}.{b64e(json.dumps(forged_claims).encode())}.{s}"
try:
    verify_jwt(tampered)
except ValueError as e:
    print("tampered:", e)
# tampered: bad signature

# Attack 2: expired token
try:
    verify_jwt(make_jwt({"sub": "ada", "exp": time.time() - 1}))
except ValueError as e:
    print("old token:", e)
# old token: token expired

def naive_verify(token: str, key=KEY) -> dict:             # VULNERABLE: obeys the token's own "alg"
    header_b64, payload_b64, sig_b64 = token.split(".")
    if json.loads(b64d(header_b64))["alg"] == "none":
        return json.loads(b64d(payload_b64))                # no signature check at all
    return verify_jwt(token, key)

evil = b64e(json.dumps({"alg": "none", "typ": "JWT"}).encode()) + "." + b64e(json.dumps({"sub": "admin", "exp": 9e12}).encode()) + "."
# admin
try:
    verify_jwt(evil)                                        # our pinned-algorithm verifier
except ValueError as e:
    print("safe verifier:", e)
# safe verifier: unexpected algorithm

NOTES = {1: {"owner": "ada", "text": "ada's secret plan"}, 2: {"owner": "bob", "text": "bob's shopping list"}}

def get_note_vulnerable(user: str, note_id: int):
    return NOTES[note_id]["text"]                       # any logged-in user can read ANY note by guessing ids

def get_note_safe(user: str, note_id: int):
    note = NOTES.get(note_id)
    if note is None or note["owner"] != user:           # same answer for "missing" and "not yours": no information leak
        raise LookupError("not found")
    return note["text"]

# ada's secret plan
try:
    get_note_safe("bob", 1)
except LookupError as e:
    print("safe:", e)
# safe: not found
# ada's secret plan

ROLE_PERMISSIONS = {"viewer": {"read"}, "editor": {"read", "write"}, "admin": {"read", "write", "delete", "manage_users"}}

def requires(permission: str):
    def decorator(fn):
        @wraps(fn)
        def wrapper(user: dict, *args, **kwargs):
            if permission not in ROLE_PERMISSIONS.get(user["role"], set()):
                raise PermissionError(f"{user['name']} ({user['role']}) lacks '{permission}'")
            return fn(user, *args, **kwargs)
        return wrapper
    return decorator

@requires("delete")
def delete_post(user, post_id):
    return f"post {post_id} deleted by {user['name']}"

# post 7 deleted by root
try:
    delete_post({"name": "vic", "role": "viewer"}, 7)
except PermissionError as e:
    print(e)
# vic (viewer) lacks 'delete'

def pkce_challenge(verifier: str) -> str:
    return base64.urlsafe_b64encode(hashlib.sha256(verifier.encode()).digest()).rstrip(b"=").decode()

rfc_verifier = "dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk"
# E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM        (matches the RFC 7636 example)

class FakeProvider:
    """Just enough of an authorization server to show why PKCE works."""
    def __init__(self):
        self.pending = {}
    def authorize(self, user: str, challenge: str) -> str:            # step 2: user approved
        code = secrets.token_urlsafe(16)
        self.pending[code] = (user, challenge)
        return code
    def token(self, code: str, verifier: str) -> str:                 # step 3
        user, challenge = self.pending.pop(code)                      # codes are single-use
        if pkce_challenge(verifier) != challenge:
            raise PermissionError("verifier does not match challenge")
        return f"access-token-for-{user}"

provider = FakeProvider()
verifier = secrets.token_urlsafe(32)
code = provider.authorize("ada", pkce_challenge(verifier))
# access-token-for-ada

stolen_code = provider.authorize("ada", pkce_challenge(secrets.token_urlsafe(32)))
try:
    provider.token(stolen_code, "attacker guesses a verifier")       # attacker has the code, not the verifier
except PermissionError as e:
    print("attack blocked:", e)
# attack blocked: verifier does not match challenge

class LoginThrottle:
    def __init__(self, max_failures=3, lock_seconds=60):
        self.max, self.lock = max_failures, lock_seconds
        self.fails = {}                                 # username -> (count, first_fail_time)

    def allowed(self, username: str, now: float) -> bool:
        count, first = self.fails.get(username, (0, now))
        if count >= self.max and now - first < self.lock:
            return False
        if now - first >= self.lock:
            self.fails.pop(username, None)
        return True

    def record_failure(self, username: str, now: float):
        count, first = self.fails.get(username, (0, now))
        self.fails[username] = (count + 1, first)

t = LoginThrottle()
for i in range(3):
    t.record_failure("ada", now=100.0 + i)
# False True
```

</details>

1. Write `needs_rehash(stored)` that returns `True` if a stored hash uses fewer scrypt cost parameters than today's. Why store parameters with the hash?
2. Add a `role` claim check to `verify_jwt` through a helper `require_role(token, "admin")`.
3. Show that two users with the same password get different stored hashes.
4. Fix the following IDOR: `def delete_note(user, note_id): del NOTES[note_id]`.
5. Why must the OAuth `state` value be unguessable and checked on return?
6. A JWT lasts 24 hours and a user's account is stolen. What can you do, and what design would have made this easier?

<details>
<summary>Solutions</summary>

1. The string from `hash_password` records only the algorithm name, so first add the cost parameters to it (`scrypt$n$r$p$salt$digest`), then compare them with today's values.
   ```python no-run
   def needs_rehash(stored: str, n: int = 2**14, r: int = 8, p: int = 1) -> bool:
       parts = stored.split("$")
       if parts[0] != "scrypt" or len(parts) != 6:
           return True                                    # other algorithm, or an old format without parameters
       return int(parts[1]) < n or int(parts[2]) < r or int(parts[3]) < p
   print(needs_rehash("scrypt$16384$8$1$aa$bb"), needs_rehash("scrypt$4096$8$1$aa$bb"), needs_rehash("md5$abc"))
   # False True True
   ```
   Storing the algorithm and its parameters lets you raise the cost over time and re-hash a user's password at their next successful login.
2. ```python no-run
   def require_role(token: str, role: str) -> dict:
       claims = verify_jwt(token)
       if claims.get("role") != role:
           raise PermissionError("forbidden")
       return claims
   admin_token = make_jwt({"sub": "root", "role": "admin", "exp": time.time() + 60})
   print(require_role(admin_token, "admin")["sub"])
   # root
   ```
3. ```python no-run
   print(hash_password("same") != hash_password("same"))
   # True
   ```
4. ```python no-run
   def delete_note(user, note_id):
       note = NOTES.get(note_id)
       if note is None or note["owner"] != user:
           raise LookupError("not found")
       del NOTES[note_id]
   delete_note("bob", 2)
   print(sorted(NOTES))
   # [1]
   ```
5. `state` binds the response to the request the user started. If it is guessable or unchecked, an attacker can trick a victim's browser into completing the attacker's login (login CSRF), linking the attacker's account to the victim's session.
6. A JWT cannot be recalled before it expires; you can add its id to a deny-list the server checks, or rotate the signing key (logging everyone out). Short-lived access tokens (5 to 15 minutes) with a revocable refresh token make this easy.

</details>

### MFA and TOTP, Refresh Tokens, OpenID Connect, RBAC and ABAC

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import base64, hashlib, hmac, struct
import hashlib, secrets
import json

def hotp(secret: bytes, counter: int, digits: int = 6, algorithm=hashlib.sha1) -> str:
    mac = hmac.new(secret, struct.pack(">Q", counter), algorithm).digest()
    offset = mac[-1] & 0x0F                                          # step 2
    number = struct.unpack(">I", mac[offset:offset + 4])[0] & 0x7FFFFFFF    # step 3
    return str(number % 10**digits).zfill(digits)                    # step 4, keep leading zeros

SECRET = b"12345678901234567890"                                     # the secret used in the RFC test vectors
# ['755224', '287082', '359152', '969429']

def totp(secret: bytes, unix_time: int, step: int = 30, digits: int = 6, algorithm=hashlib.sha1) -> str:
    return hotp(secret, int(unix_time) // step, digits, algorithm)

# RFC 6238 Appendix B, SHA-1 rows (8 digits)
VECTORS = {59: "94287082", 1111111109: "07081804", 1111111111: "14050471",
           1234567890: "89005924", 2000000000: "69279037"}
for t, expected in VECTORS.items():
    got = totp(SECRET, t, digits=8)
    print(t, got, got == expected)
# 59 94287082 True
# 1111111109 07081804 True
# 1111111111 14050471 True
# 1234567890 89005924 True
# 2000000000 69279037 True

# 46119246
# 90693936

text = base64.b32encode(SECRET).decode()
# GEZDGNBVGY3TQOJQGEZDGNBVGY3TQOJQ
# True

class TotpVerifier:
    def __init__(self, secret: bytes, window: int = 1, step: int = 30):
        self.secret, self.window, self.step = secret, window, step
        self.last_used_step = -1                                   # per user, stored in the database

    def verify(self, code: str, now: int) -> bool:
        current = now // self.step
        for candidate in range(current - self.window, current + self.window + 1):
            if candidate <= self.last_used_step:
                continue                                           # already used: no replay
            if hmac.compare_digest(hotp(self.secret, candidate), code):
                self.last_used_step = candidate
                return True
        return False

v = TotpVerifier(SECRET)
code = totp(SECRET, 1_000_000_000)
# 864010
# True
# False
late = TotpVerifier(SECRET)
# False

class RefreshService:
    def __init__(self, lifetime=1_000_000):
        self.lifetime = lifetime
        self.tokens = {}                                    # sha256(token) -> record
        self.revoked_families = set()

    def _issue(self, user, family, now):
        token = secrets.token_urlsafe(32)
        key = hashlib.sha256(token.encode()).hexdigest()    # store only the hash
        self.tokens[key] = {"user": user, "family": family, "used": False, "expires": now + self.lifetime}
        return token

    def login(self, user, now=0):
        return self._issue(user, secrets.token_hex(8), now)

    def refresh(self, token, now=0):
        record = self.tokens.get(hashlib.sha256(token.encode()).hexdigest())
        if record is None or now > record["expires"]:
            raise PermissionError("unknown or expired")
        if record["family"] in self.revoked_families:
            raise PermissionError("family revoked")
        if record["used"]:
            self.revoked_families.add(record["family"])
            raise PermissionError("reuse detected: family revoked")
        record["used"] = True
        return self._issue(record["user"], record["family"], now)

service = RefreshService()
first = service.login("ada")
second = service.refresh(first)              # the real app rotates normally

def attempt(token):
    try:
        service.refresh(token)
        print("ok")
    except PermissionError as e:
        print(e)

attempt(first)                               # a thief replays the old token
# reuse detected: family revoked
attempt(second)                              # the real user's current token now fails too
# family revoked

def b64e(raw: bytes) -> str:
    return base64.urlsafe_b64encode(raw).rstrip(b"=").decode()

def b64d(text: str) -> bytes:
    return base64.urlsafe_b64decode(text + "=" * (-len(text) % 4))

KEY = b"demo-key-shared-with-the-provider"

def sign(claims: dict) -> str:
    body = b64e(json.dumps({"alg": "HS256"}).encode()) + "." + b64e(json.dumps(claims).encode())
    return body + "." + b64e(hmac.new(KEY, body.encode(), hashlib.sha256).digest())

def check_id_token(token: str, *, issuer: str, client_id: str, nonce: str, now: int) -> str:
    head, payload, signature = token.split(".")
    if json.loads(b64d(head)).get("alg") != "HS256":
        raise ValueError("unexpected algorithm")
    expected = hmac.new(KEY, f"{head}.{payload}".encode(), hashlib.sha256).digest()
    if not hmac.compare_digest(expected, b64d(signature)):
        raise ValueError("bad signature")
    claims = json.loads(b64d(payload))
    for label, ok in [("iss", claims["iss"] == issuer), ("aud", claims["aud"] == client_id),
                      ("exp", claims["exp"] > now), ("nonce", claims["nonce"] == nonce)]:
        if not ok:
            raise ValueError(f"bad {label}")
    return claims["sub"]

good = {"iss": "https://id.example", "aud": "notes-app", "sub": "u-42", "exp": 2000, "nonce": "n-1"}
expect = dict(issuer="https://id.example", client_id="notes-app", nonce="n-1", now=1000)
# u-42
for change in [{"aud": "other-app"}, {"iss": "https://evil.example"}, {"exp": 500}, {"nonce": "n-9"}]:
    try:
        check_id_token(sign(good | change), **expect)
    except ValueError as e:
        print(e)
# bad aud
# bad iss
# bad exp
# bad nonce

ROLE_PERMISSIONS = {"clerk": {"invoice:read"}, "manager": {"invoice:read", "invoice:approve"}}

def rbac(user, action):
    return action in ROLE_PERMISSIONS.get(user["role"], set())

POLICIES = {
    "invoice:read":    [lambda u, r, c: u["dept"] == r["dept"]],
    "invoice:approve": [lambda u, r, c: u["role"] == "manager",
                        lambda u, r, c: u["dept"] == r["dept"],
                        lambda u, r, c: r["created_by"] != u["name"],     # no approving your own
                        lambda u, r, c: r["amount"] <= u["limit"],
                        lambda u, r, c: c["mfa"]],
}

def abac(user, action, resource, context):
    rules = POLICIES.get(action)                                   # unknown action: deny by default
    return bool(rules) and all(rule(user, resource, context) for rule in rules)

mia = {"name": "mia", "role": "manager", "dept": "sales", "limit": 5000}
invoices = {
    "normal":   {"dept": "sales", "created_by": "sam", "amount": 900},
    "own":      {"dept": "sales", "created_by": "mia", "amount": 900},
    "too big":  {"dept": "sales", "created_by": "sam", "amount": 90000},
    "other":    {"dept": "legal", "created_by": "lee", "amount": 900},
}
for name, invoice in invoices.items():
    print(f"{name:<8} rbac={rbac(mia, 'invoice:approve')!s:<5} abac={abac(mia, 'invoice:approve', invoice, {'mfa': True})}")
# normal   rbac=True  abac=True
# own      rbac=True  abac=False
# too big  rbac=True  abac=False
# other    rbac=True  abac=False
```

</details>

1. Without looking at section 2, what does `hotp` return for counter 4 with `SECRET`? Run it, and explain where the offset comes from.
2. Write `otpauth_uri(account, issuer, secret)` producing `otpauth://totp/...` text for a QR code.
3. Generate five recovery codes, store only their hashes, and make each usable once.
4. Show that `TotpVerifier` accepts a code from the previous step but not from two steps ago.
5. Add a method `logout_everywhere(user)` to `RefreshService`.
6. Add an ABAC rule that allows approval only between 09:00 and 17:00, using `context["hour"]`.

<details>
<summary>Solutions</summary>

1. ```python no-run
   print(hotp(SECRET, 4))
   # 338314
   ```
   The offset is the low 4 bits of the last byte of the HMAC ("dynamic truncation"), so it differs from code to code.
2. ```python no-run
   from urllib.parse import quote, urlencode
   def otpauth_uri(account: str, issuer: str, secret: bytes) -> str:
       query = urlencode({"secret": base64.b32encode(secret).decode().rstrip("="), "issuer": issuer})
       return f"otpauth://totp/{quote(issuer)}:{quote(account)}?{query}"
   print(otpauth_uri("ada", "Notes", b"12345678901234567890"))
   # otpauth://totp/Notes:ada?secret=GEZDGNBVGY3TQOJQGEZDGNBVGY3TQOJQ&issuer=Notes
   ```
3. ```python no-run
   codes = [secrets.token_hex(5) for _ in range(5)]                   # shown to the user once
   stored = {hashlib.sha256(c.encode()).hexdigest() for c in codes}
   def use_recovery(code: str) -> bool:
       digest = hashlib.sha256(code.encode()).hexdigest()
       if digest in stored:
           stored.remove(digest)
           return True
       return False
   print(use_recovery(codes[0]), use_recovery(codes[0]), len(stored))
   # True False 4
   ```
4. ```python no-run
   now = 1_000_000_000
   print(TotpVerifier(SECRET).verify(totp(SECRET, now - 30), now),
         TotpVerifier(SECRET).verify(totp(SECRET, now - 60), now))
   # True False
   ```
5. ```python no-run
   def logout_everywhere(svc, user: str) -> None:
       for record in svc.tokens.values():
           if record["user"] == user:
               svc.revoked_families.add(record["family"])
   RefreshService.logout_everywhere = logout_everywhere
   phone, laptop = service.login("bob"), service.login("bob")
   service.logout_everywhere("bob")
   attempt(phone)
   # family revoked
   attempt(laptop)
   # family revoked
   ```
6. ```python no-run
   POLICIES["invoice:approve"].append(lambda u, r, c: 9 <= c["hour"] < 17)
   print(abac(mia, "invoice:approve", invoices["normal"], {"mfa": True, "hour": 10}),
         abac(mia, "invoice:approve", invoices["normal"], {"mfa": True, "hour": 22}))
   # True False
   ```

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Authentication and Authorization](01-authn-authz-sessions-jwt.md) · [MFA and TOTP, Refresh Tokens, OpenID Connect, RBAC and ABAC](02-mfa-refresh-tokens-oidc-and-access-models.md)
