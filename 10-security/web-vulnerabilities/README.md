# Web Vulnerabilities

A web vulnerability is a gap between what a program assumes about a request and what an attacker can actually send. Most of the common ones are few in kind, old, and preventable.

## Detailed lessons

- [Common web vulnerabilities](01-owasp-top-ten-in-python.md): injection, XSS, SSRF, path traversal, zip-slip, open redirect, mass assignment, headers and ReDoS, each vulnerable and fixed
- [Browser security](02-browser-security-csrf-cors-cookies-clickjacking.md): origins, the same-origin policy, CORS, CSRF, cookie flags and clickjacking, simulated in Python

The rest of this page is the concept overview and quick reference.

## 1. The idea in plain words

Picture a clerk who does whatever is written on the forms handed over. An honest customer writes their name in the "name" box. A dishonest one writes "Ada, and also empty the safe". If the clerk cannot tell **data** from **instructions**, the safe gets emptied. The second classic failure is a clerk who never asks "is this yours?" before handing over a file.

Two rules cover most of the ground:

1. **Everything from outside is untrusted**: form fields, URLs, headers, cookies, file names, uploaded files, responses from other services.
2. **Decide on the server.** Anything in the browser can be changed by the person using it.

## 2. The map

| Family | What goes wrong | Main fix |
|--------|-----------------|----------|
| Injection (SQL, shell) | input becomes part of a command | pass values separately (placeholders, argument lists) |
| Cross-site scripting | input becomes page script | escape for the output context |
| Broken access control | no ownership or permission check | check every object on the server |
| SSRF | server fetches an attacker's address | allow-list, validate the address used |
| Path traversal, zip-slip | a file name escapes its folder | resolve and contain, or generate names |
| CSRF | another site sends requests with your cookie | `SameSite` plus token or origin check |
| Clickjacking | your page is hidden in someone's frame | `frame-ancestors` |
| Misconfiguration | debug mode, defaults, missing headers | secure defaults, automated checks |
| Denial of service | one cheap request costs a lot | limits on size, time and rate |

These line up loosely with the **OWASP Top 10**, a widely used awareness list that is revised every few years. It is a starting point, not a complete checklist.

## 3. Data versus instructions

The cure for injection is to hand the command and the data over **separately**, so the data can never be read as code. With SQL, that means placeholders. The quote characters below stay ordinary text:

```python
import html, sqlite3

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE users (name TEXT)")
db.execute("INSERT INTO users VALUES ('ada')")
evil = "x' OR '1'='1"
print(db.execute("SELECT * FROM users WHERE name = ?", (evil,)).fetchall())
# []
print(db.execute("SELECT * FROM users WHERE name = ?", ("ada",)).fetchall())
# [('ada',)]
print(html.escape("<script>alert(1)</script>"))
# &lt;script&gt;alert(1)&lt;/script&gt;
```

The last line is the same idea for HTML. Lesson 01 shows what happens when input is pasted into the query or the page instead.

## 4. What the browser does and does not protect

The **same-origin policy** stops one website's script from **reading** another's responses. It largely does **not** stop it from **sending** requests, and the browser may attach your cookies to them.

| Mechanism | Controls | Is not |
|-----------|----------|--------|
| Same-origin policy | which pages can read what | protection for your server |
| CORS | which other origins may read your responses | authentication |
| `SameSite` cookies | when cookies go with cross-site requests | protection between subdomains |
| `HttpOnly` | whether script can read a cookie | a cure for XSS |
| `frame-ancestors` | who may embed your page | a CSRF defence |

```python
from urllib.parse import urlsplit

def origin(url):
    p = urlsplit(url)
    return (p.scheme, p.hostname, p.port or {"http": 80, "https": 443}[p.scheme])

print(origin("https://shop.example/a") == origin("https://shop.example:443/b"))
# True
print(origin("https://shop.example/") == origin("https://api.shop.example/"))
# False
```

## 5. Validating input

Prefer **allow-lists** (what is permitted) to block-lists (what is forbidden), because you cannot list every bad input. Validate shape and size at the boundary, then still encode at the point of use: validation and escaping are different jobs.

```python
import re

USERNAME = re.compile(r"[a-z0-9_]{3,20}")
print([bool(USERNAME.fullmatch(s)) for s in ["ada_99", "ab", "ada; rm -rf /"]])
# [True, False, False]
```

## 6. Where it appears in real systems

- Search boxes, comments and profile pages (XSS).
- Reporting and filtering screens that build queries (injection).
- Link previews, webhooks and "import from URL" (SSRF).
- Uploads, downloads and archive import (traversal, zip-slip).
- Settings and payment forms (CSRF, clickjacking).
- APIs that accept a whole JSON object and save it (mass assignment).

## 7. Finding them before an attacker does

| Method | Finds |
|--------|-------|
| Code review with the table in section 2 | missing checks, string-built queries |
| Tests that expect a refusal | access control, traversal, CSRF |
| Static analysis and dependency scanning | known risky patterns and libraries |
| Fuzzing | crashes and unexpected behaviour ([fuzzing](../fuzzing-and-memory-safe-languages/README.md)) |
| [Threat modeling](../threat-modeling/README.md) | design flaws before code exists |

Test only systems you own or are authorised to test.

## 8. Questions to ask of any endpoint

Take `POST /profile/photo?from_url=...` as an example and go down the list.

| Question | Risk if the answer is weak |
|----------|----------------------------|
| Who may call this, and on whose object? | broken access control |
| Could another website trigger it with the user's cookie? | CSRF |
| Does any input reach a query, command, page or file path? | injection, XSS, traversal |
| Does the server fetch something the caller chose? | SSRF |
| Which fields can the caller set? | mass assignment |
| How large and how frequent may requests be? | denial of service |
| What do errors and logs reveal? | information leaks |

A few minutes with these questions during design is far cheaper than a fix after release.

## 9. Common mistakes

- Cleaning input once on the way in and trusting it everywhere after.
- Writing your own sanitiser instead of using placeholders and auto-escaping.
- Hiding a button and calling that access control.
- Treating CORS as a server-side lock.
- Internal services with no checks because "nobody can reach them".
- Showing stack traces to users and leaving debug mode on.
- Fixing one reported instance and not searching for the same pattern elsewhere.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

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

## Sources

- [OWASP Top 10:2025](https://top10.owasp.org/2025): the categories
- [OWASP A01:2025](https://top10.owasp.org/2025/A01_2025-Broken_Access_Control/): SSRF, path traversal, open redirect and CSRF are grouped here
- [AWS: instance metadata service](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html): IMDSv2
- [Python: tarfile filters](https://docs.python.org/3/library/tarfile.html#extraction-filters)
- [OWASP: ReDoS](https://community.owasp.org/attacks/Regular_expression_Denial_of_Service_-_ReDoS)
- [MDN: CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS): preflight rules
- [MDN: Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie): cookie attributes and SameSite
- [MDN: Sec-Fetch-Site](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Sec-Fetch-Site): page scripts cannot set it
- [MDN: frame-ancestors](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/frame-ancestors): not allowed in meta; checks every ancestor
- [Public Suffix List](https://publicsuffix.org/)
- [OWASP CSRF cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html): tokens first, SameSite as a second layer

Back to the [part overview](../README.md).
