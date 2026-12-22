# Browser Security: Same-Origin Policy, CORS, CSRF, Cookies and Clickjacking

**Prerequisites:** [Common web vulnerabilities](01-owasp-top-ten-in-python.md) (XSS, headers), [authentication and authorization](../authentication/01-authn-authz-sessions-jwt.md) (session cookies), [HTTP from scratch](../../07-networking/dns-http/01-http-from-scratch.md). **You will learn:** the rules your browser enforces between websites, what CORS does and does not protect, how CSRF abuses cookies and how to stop it, what each cookie flag changes, and how clickjacking works. The browser is **simulated** in small Python functions: they are teaching models of the main rules, not a full copy of any browser.

## 1. In plain words

Your browser is one person doing errands for many strangers. It holds your keys (cookies) for your bank, and at the same moment runs code from any page you happen to open. Two habits keep that safe or make it dangerous:

- **Reading** across sites is normally forbidden: a random page cannot read your bank balance (the **same-origin policy**).
- **Sending** across sites is often allowed: a random page can make your browser *send* a request to your bank, and the browser may attach your cookie (**CSRF**).

Almost everything in this lesson follows from "cannot read, but can send".

## 2. Origins and sites

An **origin** is the triple *(scheme, host, port)*. A **site** is coarser: roughly the scheme plus the registrable domain (`example.com`), so subdomains share a site but not an origin.

```python
from urllib.parse import urlsplit

DEFAULT_PORTS = {"http": 80, "https": 443}

def origin(url: str) -> tuple:
    p = urlsplit(url)
    return (p.scheme, p.hostname, p.port or DEFAULT_PORTS[p.scheme])

def site(url: str) -> tuple:
    scheme, host, _ = origin(url)
    return (scheme, ".".join(host.split(".")[-2:]))       # simplification: real browsers use the Public Suffix List

base = "https://app.example.com/account"
for other in ["https://app.example.com:443/help", "http://app.example.com/",
              "https://api.example.com/", "https://app.example.com:8443/", "https://evil.test/"]:
    print(f"{other:<34} same-origin={origin(base) == origin(other)!s:<5} same-site={site(base) == site(other)}")
# https://app.example.com:443/help   same-origin=True  same-site=True
# http://app.example.com/            same-origin=False same-site=False
# https://api.example.com/           same-origin=False same-site=True
# https://app.example.com:8443/      same-origin=False same-site=True
# https://evil.test/                 same-origin=False same-site=False
```

The "last two labels" shortcut is wrong for names such as `shop.co.uk`, where the registrable domain has three labels. That is what the Public Suffix List is for.

| Action from page A against origin B | Allowed by default? |
|-------------------------------------|---------------------|
| Link to it, or navigate there | Yes |
| Submit a form to it | Yes |
| Show its image, run its script, apply its stylesheet | Yes (running a script gives it **your** page's powers) |
| Embed it in a frame | Yes, unless B forbids it (section 7) |
| Read a `fetch` response from it | **No**, unless B allows it with CORS |
| Read its cookies, storage or page content | **No** |

## 3. CORS: the server relaxes the rule

**Cross-Origin Resource Sharing** lets B say "pages from A may read my responses", using response headers. For requests that could not have been made by a plain HTML form (for example `PUT`, `DELETE`, a JSON content type or a custom header), the browser first sends an `OPTIONS` **preflight** asking permission, and sends the real request only if allowed.

```python
SIMPLE_METHODS = {"GET", "HEAD", "POST"}
SIMPLE_TYPES = {"application/x-www-form-urlencoded", "multipart/form-data", "text/plain"}

def needs_preflight(method: str, headers: dict) -> bool:
    if method not in SIMPLE_METHODS:
        return True
    for name, value in headers.items():
        if name == "Content-Type":
            if value not in SIMPLE_TYPES:
                return True
        elif name not in {"Accept", "Accept-Language", "Content-Language"}:
            return True
    return False

print(needs_preflight("POST", {"Content-Type": "text/plain"}))
# False
print(needs_preflight("POST", {"Content-Type": "application/json"}))
# True
print(needs_preflight("DELETE", {}))
# True
```

Now the part that decides whether JavaScript may read the response:

```python
def can_read(page_origin: str, response_headers: dict, with_credentials: bool) -> bool:
    allow = response_headers.get("Access-Control-Allow-Origin")
    if with_credentials:                                    # cookies were sent
        return allow == page_origin and response_headers.get("Access-Control-Allow-Credentials") == "true"
    return allow in (page_origin, "*")

A = "https://app.example.com"
print(can_read(A, {}, False))
# False
print(can_read(A, {"Access-Control-Allow-Origin": "*"}, False))
# True
print(can_read(A, {"Access-Control-Allow-Origin": "*", "Access-Control-Allow-Credentials": "true"}, True))
# False
```

The last line is a real browser rule: the wildcard cannot be combined with credentials. The dangerous way round it is to **echo back** whatever `Origin` arrived:

```python
ALLOWED = {"https://app.example.com", "https://admin.example.com"}

def cors_reflecting(origin_header: str) -> dict:           # VULNERABLE: trusts every website
    return {"Access-Control-Allow-Origin": origin_header, "Access-Control-Allow-Credentials": "true"}

def cors_allow_list(origin_header: str) -> dict:
    if origin_header not in ALLOWED:                       # exact match, never startswith or a loose regex
        return {}
    return {"Access-Control-Allow-Origin": origin_header, "Access-Control-Allow-Credentials": "true",
            "Vary": "Origin"}                              # so caches do not reuse it for another origin

evil = "https://evil.test"
print(can_read(evil, cors_reflecting(evil), True))
# True
print(can_read(evil, cors_allow_list(evil), True))
# False
print(can_read(A, cors_allow_list(A), True))
# True
```

Remember what CORS is **not**: it does not stop `curl`, scripts or servers from calling your API, and it does not stop a simple cross-origin request from being **sent** and acted on. It only controls what a browser lets a page read. It is not authentication and not CSRF protection by itself.

## 4. CSRF: your cookie, their request

**Cross-site request forgery**: you are logged in to a bank; a different site makes your browser send `POST /transfer`; the browser attaches the bank cookie; the bank sees a valid session. The attacker never reads anything and does not need to.

This toy model includes the `SameSite` cookie rules:

```python
import hashlib, hmac, secrets

class Bank:
    def __init__(self, check_token=False, check_origin=False):
        self.sessions = {"sid-ada": "ada"}
        self.balance = {"ada": 100, "mallory": 0}
        self.check_token, self.check_origin = check_token, check_origin
        self.secret = secrets.token_bytes(32)

    def token_for(self, sid: str) -> str:                  # CSRF token bound to this session
        return hmac.new(self.secret, sid.encode(), hashlib.sha256).hexdigest()

    def transfer(self, cookies: dict, headers: dict, form: dict) -> str:
        user = self.sessions.get(cookies.get("sid"))
        if user is None:
            return "401 not logged in"
        if self.check_origin and headers.get("Origin") != "https://bank.test":
            return "403 wrong origin"
        if self.check_token and not hmac.compare_digest(form.get("csrf", ""), self.token_for(cookies["sid"])):
            return "403 bad token"
        amount = int(form["amount"])
        self.balance[user] -= amount
        self.balance[form["to"]] += amount
        return "200 ok"

def cookies_sent(samesite: str, cross_site: bool, method: str, top_level: bool) -> dict:
    cookie = {"sid": "sid-ada"}
    if not cross_site or samesite == "None":
        return cookie
    if samesite == "Lax" and top_level and method == "GET":
        return cookie
    return {}

def forged_post(bank: Bank, samesite: str) -> str:
    cookies = cookies_sent(samesite, cross_site=True, method="POST", top_level=True)
    return bank.transfer(cookies, {"Origin": "https://evil.test"}, {"to": "mallory", "amount": "50"})

naive = Bank()
print(forged_post(naive, "None"), naive.balance)
# 200 ok {'ada': 50, 'mallory': 50}
for label, bank, samesite in [("SameSite=Lax", Bank(), "Lax"),
                              ("CSRF token", Bank(check_token=True), "None"),
                              ("Origin check", Bank(check_origin=True), "None")]:
    print(f"{label:<13} {forged_post(bank, samesite)}  ada={bank.balance['ada']}")
# SameSite=Lax  401 not logged in  ada=100
# CSRF token    403 bad token  ada=100
# Origin check  403 wrong origin  ada=100
```

The real page still works, because it can read its own token and its browser sends its own origin:

```python
bank = Bank(check_token=True, check_origin=True)
form = {"to": "mallory", "amount": "10", "csrf": bank.token_for("sid-ada")}
print(bank.transfer({"sid": "sid-ada"}, {"Origin": "https://bank.test"}, form))
# 200 ok
```

Why the token works: the same-origin policy stops the attacker's page from **reading** the bank's pages, so it cannot learn the token. It follows that **XSS defeats CSRF protection**, since injected script runs inside your origin.

`Lax` still sends the cookie on a top-level `GET` (that is what keeps you logged in when you follow a link), so a state-changing `GET` stays exposed:

```python
print(cookies_sent("Lax", cross_site=True, method="GET", top_level=True))
# {'sid': 'sid-ada'}
print(cookies_sent("Strict", cross_site=True, method="GET", top_level=True))
# {}
```

`SameSite` is about **sites**, not origins: a compromised or attacker-controlled subdomain is same-site. Use `SameSite` **plus** a token or an origin check.

| Defence | Stops | Limits |
|---------|-------|--------|
| `SameSite=Lax`/`Strict` | cookies on most cross-site requests | same-site subdomains; `GET` with `Lax` |
| CSRF token | requests from anyone who cannot read your pages | needs care in every form; bypassed by XSS |
| `Origin` / `Sec-Fetch-Site` check | requests whose source the browser reports as foreign | decide what to do when the header is absent |
| Re-authentication for critical actions | silent money moves | annoying if overused |
| Token in `Authorization` header instead of a cookie | the browser never attaches it automatically | the token must live where script can read it |

## 5. Cookie flags

A cookie is set with `Set-Cookie: name=value; attributes`. Python can build the header:

```python
from http.cookies import SimpleCookie

c = SimpleCookie()
c["__Host-sid"] = "abc123"
morsel = c["__Host-sid"]
morsel["path"], morsel["secure"], morsel["httponly"], morsel["samesite"], morsel["max-age"] = "/", True, True, "Lax", 1800
print(morsel.OutputString())
# __Host-sid=abc123; HttpOnly; Max-Age=1800; Path=/; SameSite=Lax; Secure
```

| Attribute | Effect | Does not |
|-----------|--------|----------|
| `HttpOnly` | hidden from `document.cookie` | stop injected script from *making requests* with it |
| `Secure` | sent only over HTTPS | encrypt the stored value |
| `SameSite` | limits cross-site sending | separate subdomains from each other |
| `Domain` omitted | only the exact host receives it | |
| `Domain=example.com` | every subdomain receives it | narrow anything: it **widens** |
| `Path` | limits which paths receive it | act as a security boundary |
| `Max-Age` / `Expires` | how long the browser keeps it | end the session on the server |
| `__Host-` name prefix | browser requires `Secure`, `Path=/`, no `Domain` | |

A small model of what a browser would do with each cookie:

```python
def sent_to(cookie: dict, url: str) -> bool:
    p = urlsplit(url)
    host = p.hostname
    if cookie.get("domain"):
        if host != cookie["domain"] and not host.endswith("." + cookie["domain"]):
            return False
    elif host != cookie["set_by"]:
        return False                                        # host-only cookie
    return not (cookie.get("secure") and p.scheme != "https")

def script_can_read(cookie: dict) -> bool:
    return not cookie.get("httponly")

strict = {"set_by": "app.example.com", "secure": True, "httponly": True}
loose = {"set_by": "app.example.com", "domain": "example.com"}
for url in ["https://app.example.com/", "http://app.example.com/", "https://blog.example.com/", "https://badexample.com/"]:
    print(f"{url:<27} strict={sent_to(strict, url)!s:<5} loose={sent_to(loose, url)}")
# https://app.example.com/    strict=True  loose=True
# http://app.example.com/     strict=False loose=True
# https://blog.example.com/   strict=False loose=True
# https://badexample.com/     strict=False loose=False
print(script_can_read(strict), script_can_read(loose))
# False True
```

The loose cookie leaks twice: over plain HTTP and to every subdomain.

## 6. What the browser adds for you

Modern browsers send **Fetch Metadata** headers such as `Sec-Fetch-Site: cross-site`, which page scripts cannot forge. A server can reject cross-site state changes with a few lines:

```python
def allow_request(method: str, headers: dict) -> bool:
    if method in {"GET", "HEAD", "OPTIONS"}:
        return True                                         # these must not change anything
    fetch_site = headers.get("Sec-Fetch-Site")
    if fetch_site is not None:
        return fetch_site in {"same-origin", "none"}
    return headers.get("Origin") == "https://bank.test"     # older browsers: fall back, and deny if unsure

print([allow_request("POST", h) for h in [{"Sec-Fetch-Site": "same-origin"}, {"Sec-Fetch-Site": "cross-site"},
                                           {"Sec-Fetch-Site": "same-site"}, {"Origin": "https://bank.test"}, {}]])
# [True, False, False, True, False]
```

Non-browser clients send neither header, so an API used by scripts should authenticate them with a token header rather than cookies.

## 7. Clickjacking

An attacker loads your real page in a **transparent frame** over their own page. You think you are clicking "Play"; you are clicking "Delete account" on your own logged-in session. CSRF tokens do not help, because the request comes from your genuine page. The fix is to tell the browser who may frame you: CSP `frame-ancestors`, with the older `X-Frame-Options` for legacy browsers.

```python
def may_frame(headers: dict, page: str, framer: str) -> bool:
    csp = headers.get("Content-Security-Policy", "")
    for directive in csp.split(";"):
        words = directive.split()
        if words and words[0] == "frame-ancestors":         # when present, it replaces X-Frame-Options
            allowed = words[1:]
            return any((w == "'self'" and origin(framer) == origin(page)) or
                       (w.startswith("http") and origin(w) == origin(framer)) for w in allowed)
    xfo = headers.get("X-Frame-Options", "").upper()
    if xfo == "DENY":
        return False
    if xfo == "SAMEORIGIN":
        return origin(framer) == origin(page)
    return True                                             # no header: anyone may frame it

page = "https://bank.test/settings"
for headers in [{}, {"X-Frame-Options": "SAMEORIGIN"},
                {"Content-Security-Policy": "frame-ancestors 'none'"},
                {"Content-Security-Policy": "frame-ancestors 'self' https://partner.test"}]:
    print([may_frame(headers, page, f) for f in ["https://bank.test/", "https://partner.test/", "https://evil.test/"]])
# [True, True, True]
# [True, False, False]
# [False, False, False]
# [True, True, False]
```

This model handles exact origins only (real CSP also accepts wildcards and schemes) and checks one level of framing (real browsers check every ancestor). `SameSite=Lax` or `Strict` also helps, because a cross-site frame then has no session cookie.

## 8. What changes in real systems

- Frameworks already provide CSRF middleware and cookie settings; turn them on rather than writing your own.
- Put security headers in one place (middleware or the reverse proxy) and test that they are present.
- `localhost` development often uses different origins for front end and back end, which is where "just allow everything" CORS settings are born; keep a per-environment allow-list.
- Behaviour for cookies without `SameSite` differs between browsers and has changed over time, so always set it explicitly.

## 9. Common mistakes

- Thinking CORS protects the server, or that a CORS error means the request never arrived.
- Reflecting the `Origin` header, or allowing `null`, together with credentials.
- Changing state on `GET`.
- Relying on `SameSite` alone, or setting `Domain` to the parent domain without need.
- Keeping long-lived tokens in `localStorage`, where any injected script can read them.
- Setting `frame-ancestors` in a `<meta>` tag (browsers ignore it there; it must be a response header).

## 10. Two real-world examples

Both are illustrative scenarios, not reports of specific incidents.

**Example 1: The forwarding rule.** A webmail settings form accepted a plain `POST` with no token. A page the user visited submitted a hidden form that added a forwarding address, and copies of their mail then left quietly. A token and `SameSite` cookies closed it.

**Example 2: The friendly API.** A team fixed a front-end CORS error by echoing the request origin and allowing credentials. It worked for their app and for every other website their users visited, which could now read account data. An exact allow-list fixed it.

## 11. Practice

1. Are `https://example.com` and `https://www.example.com` the same origin? The same site?
2. Write `is_allowed(origin_header)` that allows `https://app.example.com` and any port on `http://localhost`, without string prefix checks.
3. Show with `forged_post` that `SameSite=Strict` stops the attack even with no token.
4. A route `GET /unsubscribe?user=7` changes data. Show that `Lax` does not protect it, and say how to redesign it.
5. Write `check_cookie(name, attrs)` returning a list of problems for a session cookie.
6. Which `may_frame` result do you get with `X-Frame-Options: DENY` plus `frame-ancestors 'self'`, when the framer is the same origin? Why?

<details>
<summary>Solutions</summary>

1. ```python
   a, b = "https://example.com", "https://www.example.com"
   print(origin(a) == origin(b), site(a) == site(b))
   # False True
   ```
2. ```python
   def is_allowed(origin_header: str) -> bool:
       p = urlsplit(origin_header)
       if origin_header == "https://app.example.com":
           return True
       return p.scheme == "http" and p.hostname == "localhost"
   print(is_allowed("http://localhost:5173"), is_allowed("http://localhost.evil.test"))
   # True False
   ```
   Use the `localhost` rule only in development.
3. ```python
   bank = Bank()
   print(forged_post(bank, "Strict"))
   # 401 not logged in
   ```
4. ```python
   print(cookies_sent("Lax", cross_site=True, method="GET", top_level=True))
   # {'sid': 'sid-ada'}
   ```
   Make `GET` show a confirmation page and perform the change with a `POST` carrying a token. For email links, use a signed, single-purpose token in the link instead of the session.
5. ```python
   def check_cookie(name: str, attrs: dict) -> list:
       problems = [f"missing {flag}" for flag in ("Secure", "HttpOnly", "SameSite") if flag not in attrs]
       if "Domain" in attrs:
           problems.append("Domain shares it with subdomains")
       if not name.startswith("__Host-"):
           problems.append("consider the __Host- prefix")
       return problems
   print(check_cookie("sid", {"Secure": True, "Domain": "example.com"}))
   # ['missing HttpOnly', 'missing SameSite', 'Domain shares it with subdomains', 'consider the __Host- prefix']
   ```
6. ```python
   both = {"X-Frame-Options": "DENY", "Content-Security-Policy": "frame-ancestors 'self'"}
   print(may_frame(both, page, "https://bank.test/"))
   # True
   ```
   Browsers that support `frame-ancestors` use it and ignore `X-Frame-Options`; keep the two consistent.

</details>

## 12. Check yourself

1. What three things make up an origin, and how is a site different?
2. Does the same-origin policy stop a page from sending a form to another origin?
3. When does a browser send a CORS preflight?
4. Why is reflecting the `Origin` header with credentials dangerous?
5. Why can the attacker's page not supply a valid CSRF token?
6. What do `HttpOnly`, `Secure` and `SameSite` each do?
7. Why does a CSRF token not stop clickjacking, and what does?
8. Why does XSS undermine CSRF defences?

<details>
<summary>Answers</summary>

1. Scheme, host and port; a site is roughly scheme plus registrable domain, so subdomains and ports share it.
2. No. It mainly stops reading the response; sending is often allowed.
3. When the request is not "simple": another method, a content type such as JSON, or a custom header.
4. Every website is then allowed to read responses made with the user's cookies.
5. It cannot read the target site's pages or responses, so it never learns the token.
6. `HttpOnly` hides the cookie from script, `Secure` restricts it to HTTPS, `SameSite` limits sending it with cross-site requests.
7. The click happens on your real page, which includes a valid token; restrict framing with `frame-ancestors` (and `X-Frame-Options`).
8. Injected script runs inside your origin, so it can read the token and send same-origin requests.

</details>

[Back to Security](../README.md)
