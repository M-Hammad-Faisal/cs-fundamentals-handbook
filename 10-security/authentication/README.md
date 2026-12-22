# Authentication and Authorization

Authentication proves who you are; authorization decides what you may do. Almost every application needs both, and mistakes in either one hand an attacker other people's data.

## Detailed lessons

- [Authentication and authorization](01-authn-authz-sessions-jwt.md): password hashing, sessions, JWT built and attacked, IDOR, roles, OAuth with PKCE, login throttling
- [MFA, refresh tokens, OpenID Connect and access models](02-mfa-refresh-tokens-oidc-and-access-models.md): TOTP checked against the RFC test vectors, token rotation with reuse detection, ID tokens, RBAC versus ABAC

The rest of this page is the concept overview and quick reference.

## 1. The idea in plain words

Think of a hotel. The front desk checks your passport once and gives you a key card. After that nobody asks for the passport: each door reads the card and decides whether it opens.

| Hotel | Web application | Question |
|-------|-----------------|----------|
| Passport check | Login (password, passkey, second factor) | **Authentication**: who are you? |
| Key card | Session cookie or token | Are you still the person who logged in? |
| Door lock | Permission check in each endpoint | **Authorization**: may you do this? |
| Card expiring at checkout | Expiry and logout | When does the trust end? |

Keep the two words apart. A perfect login does not help if the next page shows any invoice whose number you type.

## 2. Passwords

The server must be able to **check** a password without being able to **read** it. It stores a slow, salted hash: the salt is random per user, and the slowness makes each guess costly if the database leaks.

```python
import hashlib

def slow_hash(password: str, salt: bytes) -> str:
    return hashlib.scrypt(password.encode(), salt=salt, n=2**14, r=8, p=1, dklen=32).hex()

print(slow_hash("sunshine", b"salt-for-ada") == slow_hash("sunshine", b"salt-for-bob"))
# False
```

Real salts come from `os.urandom(16)`; fixed ones are used here only to keep the output predictable. More in [passwords and key derivation](../key-derivation-and-management/01-passwords-kdfs-and-hkdf.md).

**Multi-factor authentication** adds a second *kind* of proof: something you know, have or are. Passkeys are the strongest common choice because they are tied to the real site and so resist phishing; authenticator-app codes come next; SMS codes are the weakest, though still better than a password alone.

## 3. Staying logged in: sessions and tokens

HTTP has no memory, so each request must carry proof of the earlier login. There are two designs.

| | Server session | Signed token (JWT) |
|--|----------------|--------------------|
| What the client holds | a random id | the claims themselves, plus a signature |
| What the server stores | id to user mapping | no per-token record (only the key) |
| Logout and revocation | delete the entry | hard until it expires |
| Can the client read it? | the id means nothing | yes, it is encoded, **not encrypted** |
| Good fit | one application, easy revocation | many services verifying independently |

A common combination is a **short-lived access token** and a **long-lived refresh token** that the server does store, rotates on each use and can revoke.

```python
import base64, json

payload = base64.urlsafe_b64encode(json.dumps({"sub": "ada", "role": "user"}).encode()).decode()
print(json.loads(base64.urlsafe_b64decode(payload)))
# {'sub': 'ada', 'role': 'user'}
```

No key was needed to read it. A signature stops people changing a token, not reading it.

## 4. Authorization

Check permission **on the server, on every request, for the specific object**. Deny unless a rule says yes.

| Model | Rule looks like | Good for |
|-------|-----------------|----------|
| Ownership check | "the note belongs to you" | personal data |
| RBAC (roles) | "editors may publish" | a few stable job types |
| ABAC (attributes) | "managers may approve their department's claims under 5,000, not their own" | context and limits |
| ReBAC (relationships) | "editors of the folder may edit its files" | sharing and nesting |

```python
NOTES = {1: "ada", 2: "bob"}                       # note id -> owner

def can_read(user: str, note_id: int) -> bool:
    return NOTES.get(note_id) == user              # missing and forbidden look the same

print(can_read("bob", 2), can_read("bob", 1), can_read("bob", 99))
# True False False
```

Forgetting this check is called **IDOR** (insecure direct object reference), part of the broader family "broken access control".

## 5. Letting another app in: OAuth and OpenID Connect

**OAuth 2.0** lets you give an app limited access to your account elsewhere without giving it your password. **PKCE** makes an intercepted authorization code useless, and **state** ties the answer to the browser that asked. **OpenID Connect** adds an **ID token** so the app also learns who you are: the "Log in with ..." button.

| Item | Who reads it | What it says |
|------|--------------|--------------|
| Authorization code | your app, once | "exchange me for tokens" |
| Access token | the API | what the caller may do (**scopes**) |
| ID token | your app | who logged in |
| Refresh token | the provider's token endpoint | "give me a new access token" |

## 6. One request, end to end

Ada opens a shared expenses app and approves a claim.

| Step | What happens | What goes wrong without it |
|------|--------------|----------------------------|
| 1. Login | password checked against its slow hash, then a second factor | stolen or guessed password is enough |
| 2. Throttle | repeated failures are slowed or locked | unlimited guessing |
| 3. New session | a fresh random id goes into a protected cookie | session fixation or theft |
| 4. Request | `POST /claims/42/approve` carries the cookie | (the cookie alone can be abused by other sites: see CSRF) |
| 5. Authentication | the server maps the id to Ada and checks expiry | anyone can claim to be Ada |
| 6. Authorization | may Ada approve **claim 42**, right now? | IDOR, self-approval |
| 7. Audit log | who, what, when, allowed or denied | no way to investigate |
| 8. Logout | the server deletes the session or revokes the refresh token | a copied token keeps working |

Steps 5 and 6 run on every request; steps 1 to 3 run once. CSRF is explained in [web vulnerabilities](../web-vulnerabilities/README.md).

A short design checklist:

1. Can I use an existing identity provider or framework feature instead of writing this?
2. How long does each credential live, and how is it revoked?
3. Where is the single function that decides permissions?
4. What happens when a user loses their phone or forgets the password?
5. Which of these paths have a test that expects a refusal?

## 7. Where it appears in real systems

- Website logins: a session id in an `HttpOnly`, `Secure`, `SameSite` cookie.
- Mobile apps and single-page apps: authorization code flow with PKCE.
- Company single sign-on: OpenID Connect or SAML with one identity provider.
- Service-to-service calls: short-lived tokens or mutual TLS instead of a shared password.
- Databases and cloud consoles: roles and attribute-based policies.

## 8. Common mistakes

- Plain or fast hashes (MD5, SHA-256) for passwords.
- Different errors for "no such user" and "wrong password".
- Trusting a role, user id or price sent by the client.
- Checking the role but not whether the object belongs to the caller.
- Accepting a JWT without pinning the algorithm, or with no expiry.
- Sessions or refresh tokens that survive logout or a password change.
- An account recovery path that skips the second factor.
- Writing your own protocol when a maintained library or identity provider exists.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| Authentication versus authorization? | Authentication verifies identity ("who are you"); authorization decides permissions ("what may you do"). |
| Why a salt, and why a *slow* hash? | The salt makes equal passwords hash differently and defeats precomputed tables; a slow hash makes each guess expensive for an attacker with a stolen database. |
| Where is the state in a session, and where is it in a JWT? | In a session the state is on the server (id maps to data); in a JWT the claims travel inside the signed token and the server stores nothing. |
| What is the `alg: none` attack and how do you prevent it? | A verifier that trusts the token's own `alg` can be told "none" and skip the signature; prevent it by pinning the expected algorithm and key on the server. |
| What is an IDOR, and what is the fix? | Insecure direct object reference: using a client-supplied id without checking ownership; fix it with an object-level authorization check on every access. |
| What is TOTP? | HMAC of a shared secret and the current 30-second step, cut down to a few digits; it is not phishing resistant. |
| What is refresh token rotation? | Each use issues a new token; reuse of an old one signals theft, so the whole family is revoked. |
| What does OpenID Connect add to OAuth? | An ID token saying who logged in; the app checks signature, issuer, audience, expiry and nonce. |
| RBAC versus ABAC? | RBAC decides by role; ABAC decides by attributes of the user, resource, action and context. |
| What does PKCE protect against? | A stolen authorization code: it cannot be exchanged without the matching code verifier. |

## Sources

- [OWASP Top 10:2025](https://top10.owasp.org/2025): broken access control ranked first
- [RFC 4226: HOTP](https://www.rfc-editor.org/rfc/rfc4226): the algorithm and its test values
- [RFC 6238: TOTP](https://www.rfc-editor.org/rfc/rfc6238): 30-second steps, SHA-256/512 variants, accept a code once
- [RFC 7636: PKCE](https://www.rfc-editor.org/rfc/rfc7636): the S256 challenge and its example
- [RFC 9700: OAuth 2.0 security](https://www.rfc-editor.org/rfc/rfc9700): refresh token rotation and reuse
- [OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html): ID token checks: issuer, audience, expiry, nonce
- [MDN: Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie): SameSite behaviour
- [NIST SP 800-63B](https://pages.nist.gov/800-63-4/sp800-63b.html): one-time codes are not phishing-resistant

Back to the [part overview](../README.md).
