# Authentication and Authorization: One-Page Summary

## Key facts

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

## Pitfalls

- Fast hashes (MD5, SHA-256) for passwords; encryption instead of hashing.
- Putting secrets or private data in a JWT payload (it is only signed, not encrypted).
- Authorizing in the UI only, or checking the role but not the owner.
- Long-lived tokens with no revocation path.
- Comparing tokens with `==` (timing leak).
- Treating a password plus a security question as two factors (both are "something you know").
- Accepting a TOTP code twice, or allowing unlimited guesses.
- Storing refresh tokens in plain text on the server, or never expiring them.

## Self-check

- **Authentication versus authorization?** Authentication verifies identity ("who are you"); authorization decides permissions ("what may you do").
- **Why a salt, and why a *slow* hash?** The salt makes equal passwords hash differently and defeats precomputed tables; a slow hash makes each guess expensive for an attacker with a stolen database.
- **Where is the state in a session, and where is it in a JWT?** In a session the state is on the server (id maps to data); in a JWT the claims travel inside the signed token and the server stores nothing.
- **What is the `alg: none` attack and how do you prevent it?** A verifier that trusts the token's own `alg` can be told "none" and skip the signature; prevent it by pinning the expected algorithm and key on the server.
- **What is an IDOR, and what is the fix?** Insecure direct object reference: using a client-supplied id without checking ownership; fix it with an object-level authorization check on every access.
- **Name three cookie attributes and what each prevents.** `HttpOnly` (blocks script access, limiting XSS damage), `Secure` (HTTPS only), `SameSite` (limits cross-site sending, defending against CSRF).
- **What are the three kinds of authentication factor?** Something you know, something you have, something you are.
- **What is the only difference between HOTP and TOTP?** The counter: HOTP uses an event counter, TOTP uses the number of time steps (usually 30 seconds) since the Unix epoch.
- **Why should a TOTP code be rejected the second time?** Otherwise someone who saw or intercepted it could use it again during the same time window.
- **Why is a passkey resistant to phishing when a TOTP code is not?** The passkey's signature covers the origin the browser is actually on; a TOTP code carries no information about where it was typed, so it can be relayed.
- **What should happen when an already-used refresh token is presented, and why?** Revoke the whole token family: reuse means two parties hold the same token and the server cannot tell which is honest.
- **Which token tells the app who logged in, and which claims must the app check?** The OIDC ID token; verify the signature, then `iss`, `aud`, `exp` and `nonce`.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Authentication and Authorization](01-authn-authz-sessions-jwt.md) · [MFA and TOTP, Refresh Tokens, OpenID Connect, RBAC and ABAC](02-mfa-refresh-tokens-oidc-and-access-models.md)
