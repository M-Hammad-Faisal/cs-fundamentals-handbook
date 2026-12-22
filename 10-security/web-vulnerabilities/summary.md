# Web Vulnerabilities: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What single habit prevents SQL injection, and what does it not cover? | Parameterized queries; they bind values but not identifiers, so column and table names still need allow-lists. |
| What does escaping for context mean, and why is "sanitize on input" weaker? | Encoding data correctly for where it is inserted (HTML, attribute, JavaScript, URL, SQL). Data can reach several contexts, so input sanitization cannot be right for all of them; output encoding is. |
| What is SSRF, and why are DNS rebinding and redirects a problem for URL checks? | The server is tricked into fetching an attacker-chosen (often internal) URL. A host can resolve to a safe address at check time and an internal one at fetch time, and a safe URL can redirect to an internal one, so check the address actually used and control redirects. |
| How do you stop path traversal and zip-slip? | Resolve the final path and verify it stays inside the allowed directory (check every archive member); prefer generated names over user-supplied ones. |
| What is mass assignment, and what is the fix? | Copying all client-supplied fields into a model so users can set privileged fields; accept only an explicit allow-list or schema. |
| What is an origin? | Scheme, host and port; the same-origin policy stops pages reading across origins. |
| What does CORS do? | It lets a server permit chosen origins to read its responses in a browser; it is not authentication. |
| What is CSRF and how do you stop it? | Another site makes your browser send an authenticated request; use `SameSite` cookies plus a CSRF token or an origin check. |
| What do `HttpOnly`, `Secure` and `SameSite` do? | Hide the cookie from script, send it only over HTTPS, and limit cross-site sending. |
| What is clickjacking and its fix? | Tricking a click onto your framed page; forbid framing with CSP `frame-ancestors` (and `X-Frame-Options`). |

## Pitfalls

- Escaping once at input instead of at output, for the context where the data lands.
- Blocking `localhost` by name but not by resolved address (DNS tricks, redirects, `0x7f.1`).
- Checking a path string for `..` instead of resolving it.
- Trusting client-sent fields such as `role`, `price` or `is_admin`.
- Relying on client-side validation alone.
- Thinking CORS protects the server, or that a CORS error means the request never arrived.
- Reflecting the `Origin` header, or allowing `null`, together with credentials.
- Changing state on `GET`.

## Self-check

- **What single habit prevents SQL injection, and what does it not cover?** Parameterized queries; they bind values but not identifiers, so column and table names still need allow-lists.
- **What does escaping for context mean, and why is "sanitize on input" weaker?** Encoding data correctly for where it is inserted (HTML, attribute, JavaScript, URL, SQL). Data can reach several contexts, so input sanitization cannot be right for all of them; output encoding is.
- **What is SSRF, and why are DNS rebinding and redirects a problem for URL checks?** The server is tricked into fetching an attacker-chosen (often internal) URL. A host can resolve to a safe address at check time and an internal one at fetch time, and a safe URL can redirect to an internal one, so check the address actually used and control redirects.
- **How do you stop path traversal and zip-slip?** Resolve the final path and verify it stays inside the allowed directory (check every archive member); prefer generated names over user-supplied ones.
- **What is mass assignment, and what is the fix?** Copying all client-supplied fields into a model so users can set privileged fields; accept only an explicit allow-list or schema.
- **Why can a short regex be an availability vulnerability?** Nested quantifiers cause exponential backtracking, so one crafted input can consume a CPU for seconds or hours.
- **What three things make up an origin, and how is a site different?** Scheme, host and port; a site is roughly scheme plus registrable domain, so subdomains and ports share it.
- **Does the same-origin policy stop a page from sending a form to another origin?** No. It mainly stops reading the response; sending is often allowed.
- **When does a browser send a CORS preflight?** When the request is not "simple": another method, a content type such as JSON, or a custom header.
- **Why is reflecting the `Origin` header with credentials dangerous?** Every website is then allowed to read responses made with the user's cookies.
- **Why can the attacker's page not supply a valid CSRF token?** It cannot read the target site's pages or responses, so it never learns the token.
- **What do `HttpOnly`, `Secure` and `SameSite` each do?** `HttpOnly` hides the cookie from script, `Secure` restricts it to HTTPS, `SameSite` limits sending it with cross-site requests.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Common Web Vulnerabilities in Python](01-owasp-top-ten-in-python.md) · [Browser Security](02-browser-security-csrf-cors-cookies-clickjacking.md)
