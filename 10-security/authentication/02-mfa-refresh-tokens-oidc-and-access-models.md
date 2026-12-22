# MFA and TOTP, Refresh Tokens, OpenID Connect, RBAC and ABAC

**Prerequisites:** [Authentication and authorization](01-authn-authz-sessions-jwt.md) (passwords, sessions, JWT, PKCE), [cryptography and TLS lab](../../07-networking/tls-security/01-cryptography-and-tls-lab.md) (HMAC). **You will learn:** how the six-digit code in an authenticator app is computed (and check yours against the published test vectors), why some second factors resist phishing and others do not, how **refresh tokens** rotate and catch theft, what **OpenID Connect** adds to OAuth, and when roles (**RBAC**) stop being enough and you need attributes (**ABAC**).

## 1. In plain words

A password is one secret, and secrets leak. **Multi-factor authentication (MFA)** asks for proof of a second *kind*: something you **know** (password), something you **have** (phone, security key) or something you **are** (fingerprint). Two passwords are still one factor.

Think of a gym membership. Your card (the **access token**) opens the door but is printed with an expiry of today. At the desk you keep a voucher (the **refresh token**) that buys tomorrow's card, and each voucher works once. If two people present the same voucher, one of them copied it, so the desk cancels the whole membership.

## 2. HOTP: a code from a shared secret and a counter

At enrolment the server and your app share a random secret (usually shown as a QR code). **HOTP** (RFC 4226) turns that secret plus a counter into a short code:

1. Compute `HMAC-SHA1(secret, counter as 8 bytes)`, giving 20 bytes.
2. Take the low 4 bits of the last byte as an **offset** (0 to 15).
3. Read 4 bytes at that offset and clear the top bit, giving a 31-bit number.
4. Keep the last `digits` decimal digits.

```python
import base64, hashlib, hmac, struct

def hotp(secret: bytes, counter: int, digits: int = 6, algorithm=hashlib.sha1) -> str:
    mac = hmac.new(secret, struct.pack(">Q", counter), algorithm).digest()
    offset = mac[-1] & 0x0F                                          # step 2
    number = struct.unpack(">I", mac[offset:offset + 4])[0] & 0x7FFFFFFF    # step 3
    return str(number % 10**digits).zfill(digits)                    # step 4, keep leading zeros

SECRET = b"12345678901234567890"                                     # the secret used in the RFC test vectors
print([hotp(SECRET, c) for c in range(4)])
# ['755224', '287082', '359152', '969429']
```

Those four values match the table in RFC 4226. A test vector is how you know your crypto code is right: "it produces six digits" proves nothing.

## 3. TOTP: the counter is the clock

**TOTP** (RFC 6238) is HOTP where the counter is the number of 30-second steps since 1 January 1970 (Unix time). Both sides have a clock, so nothing needs to be transmitted or kept in step by counting.

```python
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
```

The RFC also lists SHA-256 and SHA-512 rows. They use **longer secrets** (32 and 64 bytes, the same digits repeated), which is easy to miss:

```python
print(totp(b"12345678901234567890123456789012", 59, digits=8, algorithm=hashlib.sha256))
# 46119246
print(totp((b"1234567890" * 7)[:64], 59, digits=8, algorithm=hashlib.sha512))
# 90693936
```

Authenticator apps receive the secret as **base32** text, because people can type it:

```python
text = base64.b32encode(SECRET).decode()
print(text)
# GEZDGNBVGY3TQOJQGEZDGNBVGY3TQOJQ
print(base64.b32decode(text) == SECRET)
# True
```

## 4. Verifying a code properly

A naive `code == totp(secret, now)` has three problems: clocks drift, the comparison is not constant time, and the same code can be **replayed** for the rest of its 30 seconds. A good verifier allows one step either side, compares with `compare_digest`, and remembers the last step it accepted.

```python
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
print(code)
# 864010
print(v.verify(code, 1_000_000_010))                      # ten seconds later: accepted
# True
print(v.verify(code, 1_000_000_015))                      # replay of the same code
# False
late = TotpVerifier(SECRET)
print(late.verify(code, 1_000_000_000 + 90))              # three steps too late
# False
```

Six digits give one million possibilities and the window accepts three of them, so the server **must rate limit** guesses (see the login throttle in lesson 01). The shared secret must be encrypted at rest: unlike a password, it cannot be stored as a hash, because the server needs it to compute the code. Also issue one-time **recovery codes** (stored hashed) for a lost phone.

## 5. Which second factor?

| Factor | How it works | Phishing resistant? | Main weakness |
|--------|--------------|---------------------|---------------|
| SMS code | code sent to a phone number | No | number can be moved to an attacker's SIM; messages can be intercepted |
| TOTP app | shared secret plus clock | No | a fake site can relay the code within 30 seconds |
| Push approval | tap "yes" on the phone | No (unless number matching and context) | users approve repeated prompts to make them stop |
| Passkey / security key (WebAuthn) | private key signs a challenge bound to the site's origin | **Yes** | recovery and enrolment need care |

The difference is **origin binding**. A TOTP code says nothing about where you typed it. A passkey signs data that includes the site the browser is really on, so a signature made for a look-alike domain fails at the real one. (Signatures are covered in [key exchange and signatures](../key-exchange-and-signatures/02-signatures-certificates-and-safe-practice.md).)

## 6. Refresh tokens with rotation and reuse detection

Short access tokens limit the damage of theft, but nobody wants to log in every ten minutes. A **refresh token** is a long-lived, random, **server-stored** secret used only at the token endpoint. With **rotation**, each use returns a new one and retires the old. If a retired token appears again, either the thief or the real user is replaying it, and the server cannot tell which, so it revokes the whole **family** (every token descended from that login).

```python
import hashlib, secrets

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
```

The user has to log in again, which is the intended cost. A fast hash (SHA-256) is fine for storing these tokens, unlike passwords, because a 256-bit random value cannot be guessed. Where to keep it: in a browser, an `HttpOnly`, `Secure`, `SameSite` cookie (see [web vulnerabilities](../web-vulnerabilities/README.md)) or a server-side backend; on mobile, the operating system's secure storage.

## 7. OpenID Connect: OAuth plus "who logged in"

OAuth 2.0 answers "may this app call that API?". It does not define how the app learns who the user is. **OpenID Connect (OIDC)** adds an **ID token**, a JWT addressed to the *app*, along with the access token meant for the *API*.

| | ID token | Access token |
|--|----------|--------------|
| Audience | your app (the client) | the API |
| Purpose | proves who logged in | grants access within scopes |
| Format | always a JWT | opaque string or JWT |
| Send it to an API? | No | Yes |

The app must check the signature and then these claims: `iss` (who issued it), `aud` (it is for **this** app), `exp` (not expired) and `nonce` (it belongs to the login **this browser** started). Real providers usually sign with a private key (RS256 or ES256) and publish the public keys; to stay in the standard library this demo uses HMAC, which changes only the signature step.

```python
import json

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
print(check_id_token(sign(good), **expect))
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
```

Identify users by the pair `(iss, sub)`, not by email address: emails change and can be reassigned. (This demo takes `aud` as a single string; the specification also allows a list.)

## 8. RBAC versus ABAC

**Role-based access control** asks "what role does this user have?". **Attribute-based access control** asks "do the attributes of the **user**, the **resource**, the **action** and the **context** satisfy the policy?".

```python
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

| | RBAC | ABAC |
|--|------|------|
| Decision uses | role | attributes of user, resource, action, context |
| Easy to audit "who can do X?" | Yes | Harder: evaluate the rules |
| Fine-grained rules | leads to "role explosion" (`sales-manager-under-5000`) | natural |
| Good for | a few stable job types | ownership, tenancy, limits, time, device |

Most systems combine them: a role gates the feature and attribute checks gate the object. A third style, **relationship-based** access control (ReBAC), decides from links such as "editor of the folder that contains this file". Central policy decision points are covered in [zero trust](../zero-trust/01-zero-trust-principles-and-policy.md).

## 9. What changes in real systems

- Use a maintained library and your identity provider's SDK; the code here is for understanding.
- Encrypt TOTP secrets, rate limit codes, and log MFA enrolment and removal. Ask for a fresh second factor (**step-up**) before changing email, password or MFA settings.
- Account recovery is part of the authentication system. A reset that skips MFA makes MFA optional for an attacker.
- Network delays can make an honest app send the same refresh token twice; some services allow a very short grace period, which trades a little safety for fewer surprise logouts.

## 10. Common mistakes

- Treating a password plus a security question as two factors (both are "something you know").
- Accepting a TOTP code twice, or allowing unlimited guesses.
- Storing refresh tokens in plain text on the server, or never expiring them.
- Using an ID token to call an API, or accepting an ID token without checking `aud`.
- Matching OIDC accounts by unverified email, which lets someone with a matching address take over an account.
- Writing role checks (`if user.role == "admin"`) all over the code instead of in one policy function.

## 11. Two real-world examples

Both are illustrative scenarios, not reports of specific incidents.

**Example 1: The relayed code.** A user received a message about a locked account and followed it to a copy of the login page. The copy forwarded the password and the TOTP code to the real site within seconds and kept the resulting session. TOTP worked as designed; it simply does not know which site you typed the code into. Moving administrators to passkeys closed this route.

**Example 2: The approval loop.** An expenses tool gave every manager the "approve" permission. One manager could submit a claim and approve it themselves, which the role check happily allowed. Adding the attribute rule "approver is not the creator", plus an amount limit, fixed it without inventing new roles.

## 12. Practice

1. Without looking at section 2, what does `hotp` return for counter 4 with `SECRET`? Run it, and explain where the offset comes from.
2. Write `otpauth_uri(account, issuer, secret)` producing `otpauth://totp/...` text for a QR code.
3. Generate five recovery codes, store only their hashes, and make each usable once.
4. Show that `TotpVerifier` accepts a code from the previous step but not from two steps ago.
5. Add a method `logout_everywhere(user)` to `RefreshService`.
6. Add an ABAC rule that allows approval only between 09:00 and 17:00, using `context["hour"]`.

<details>
<summary>Solutions</summary>

1. ```python
   print(hotp(SECRET, 4))
   # 338314
   ```
   The offset is the low 4 bits of the last byte of the HMAC ("dynamic truncation"), so it differs from code to code.
2. ```python
   from urllib.parse import quote, urlencode
   def otpauth_uri(account: str, issuer: str, secret: bytes) -> str:
       query = urlencode({"secret": base64.b32encode(secret).decode().rstrip("="), "issuer": issuer})
       return f"otpauth://totp/{quote(issuer)}:{quote(account)}?{query}"
   print(otpauth_uri("ada", "Notes", b"12345678901234567890"))
   # otpauth://totp/Notes:ada?secret=GEZDGNBVGY3TQOJQGEZDGNBVGY3TQOJQ&issuer=Notes
   ```
3. ```python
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
4. ```python
   now = 1_000_000_000
   print(TotpVerifier(SECRET).verify(totp(SECRET, now - 30), now),
         TotpVerifier(SECRET).verify(totp(SECRET, now - 60), now))
   # True False
   ```
5. ```python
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
6. ```python
   POLICIES["invoice:approve"].append(lambda u, r, c: 9 <= c["hour"] < 17)
   print(abac(mia, "invoice:approve", invoices["normal"], {"mfa": True, "hour": 10}),
         abac(mia, "invoice:approve", invoices["normal"], {"mfa": True, "hour": 22}))
   # True False
   ```

</details>

## 13. Check yourself

1. What are the three kinds of authentication factor?
2. What is the only difference between HOTP and TOTP?
3. Why should a TOTP code be rejected the second time?
4. Why is a passkey resistant to phishing when a TOTP code is not?
5. What should happen when an already-used refresh token is presented, and why?
6. Which token tells the app who logged in, and which claims must the app check?
7. When does RBAC stop being enough?
8. Why can a server store password hashes but not TOTP secret hashes?

<details>
<summary>Answers</summary>

1. Something you know, something you have, something you are.
2. The counter: HOTP uses an event counter, TOTP uses the number of time steps (usually 30 seconds) since the Unix epoch.
3. Otherwise someone who saw or intercepted it could use it again during the same time window.
4. The passkey's signature covers the origin the browser is actually on; a TOTP code carries no information about where it was typed, so it can be relayed.
5. Revoke the whole token family: reuse means two parties hold the same token and the server cannot tell which is honest.
6. The OIDC ID token; verify the signature, then `iss`, `aud`, `exp` and `nonce`.
7. When the decision depends on the particular object or circumstances (owner, department, amount, time), which roles cannot express without multiplying.
8. Checking a password only needs to compare hashes of what the user sent; computing the expected TOTP code needs the secret itself, so it must be stored recoverably (encrypted).

</details>

[Back to Security](../README.md)
