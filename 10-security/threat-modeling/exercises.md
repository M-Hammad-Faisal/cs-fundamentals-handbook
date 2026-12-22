# Threat Modeling and Secure Python: Exercises

These problems go with the [Threat Modeling and Secure Python lesson](README.md). Try each one before opening its solution.

## Problems

### Threat Modeling and Secure Python

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
from dataclasses import dataclass
import pickle
import json
import ast
import subprocess
import random, secrets
import hmac, hashlib
import re

@dataclass
class Threat:
    where: str
    stride: str
    what: str
    likelihood: int     # 1 (rare) to 5 (expected)
    impact: int         # 1 (annoying) to 5 (catastrophic)
    mitigation: str

    @property
    def risk(self) -> int:
        return self.likelihood * self.impact

threats = [
    Threat("browser -> API", "Spoofing", "stolen session cookie used by attacker", 3, 4, "short expiry, HttpOnly+Secure cookies, rotate on login"),
    Threat("browser -> API", "Tampering", "user edits note id in URL to read another user's note (IDOR)", 5, 4, "check owner on every read"),
    Threat("API -> database", "Information disclosure", "SQL injection dumps the users table", 3, 5, "parameterized queries, least-privilege DB user"),
    Threat("API", "Denial of service", "one client floods the login endpoint", 4, 3, "rate limit per IP and per account"),
    Threat("API logs", "Information disclosure", "passwords written to logs on error", 3, 3, "redact fields, never log request bodies for /login"),
    Threat("whole system", "Repudiation", "admin deletes a note and denies it", 2, 3, "append-only audit log"),
]
for t in sorted(threats, key=lambda t: t.risk, reverse=True):
    print(f"{t.risk:>2}  {t.where:<16} {t.stride:<22} {t.what}")
# 20  browser -> API   Tampering              user edits note id in URL to read another user's note (IDOR)
# 15  API -> database  Information disclosure SQL injection dumps the users table
# 12  browser -> API   Spoofing               stolen session cookie used by attacker
# 12  API              Denial of service      one client floods the login endpoint
#  9  API logs         Information disclosure passwords written to logs on error
#  6  whole system     Repudiation            admin deletes a note and denies it

class Evil:
    def __reduce__(self):
        return (print, ("!!! attacker code ran during pickle.loads",))

payload = pickle.dumps(Evil())
pickle.loads(payload)
# !!! attacker code ran during pickle.loads

data = json.loads('{"user": "ada", "admin": false}')       # only dicts, lists, strings, numbers, booleans, None
# {'user': 'ada', 'admin': False}

safe_parse = ast.literal_eval                                # parses literals only, never runs code
# [1, 2, {'a': 3}]

malicious = "__import__('os').getcwd()"                      # imagine this came from a form
try:
    safe_parse(malicious)
except ValueError as e:
    print("refused:", type(e).__name__)
# refused: ValueError

filename = "report.txt; echo INJECTED"           # attacker-controlled
# VULNERABLE: the shell sees two commands separated by ';'
subprocess.run(f"echo converting {filename}", shell=True)
# converting report.txt
# INJECTED

# SAFE: no shell; the whole string is ONE argument, never interpreted
subprocess.run(["echo", "converting", filename])
# converting report.txt; echo INJECTED

random.seed(1234)
a = [random.randint(0, 9) for _ in range(5)]
random.seed(1234)
b = [random.randint(0, 9) for _ in range(5)]
# True

token = secrets.token_urlsafe(32)                 # 32 random bytes, URL-safe text
# 43 False
# True

SECRET = b"server-side-key"

def sign(message: bytes) -> str:
    return hmac.new(SECRET, message, hashlib.sha256).hexdigest()

def verify(message: bytes, signature: str) -> bool:
    return hmac.compare_digest(sign(message), signature)      # constant-time comparison

sig = sign(b"user=ada;admin=false")
# True
# False

USERNAME = re.compile(r"[a-z][a-z0-9_]{2,19}")          # 3 to 20 chars, starts with a letter

def valid_username(s: str) -> bool:
    return USERNAME.fullmatch(s) is not None             # fullmatch: the WHOLE string must fit

# [True, False, False, False, True]
```

</details>

1. Add two threats to the notes-API table (one Elevation of privilege, one Tampering), score them and see where they rank.
2. Write `safe_ping(host)` that validates `host` against an allow-list pattern and calls `subprocess.run(["ping", "-c", "1", host])` without a shell. What happens if `host` is `"x; rm -rf /"`?
3. Generate a 6-digit one-time code securely. Why is `random.randint` wrong here?
4. Sign a cookie value `"user=ada"` with HMAC and write a `load_cookie` that returns the value only if the signature is valid.
5. Why is `ast.literal_eval` safer than the `eval` built-in, and what can it *not* do?

<details>
<summary>Solutions</summary>

1. ```python no-run
   threats += [
       Threat("API", "Elevation of privilege", "normal user calls an /admin endpoint", 3, 5, "role check on every route"),
       Threat("browser -> API", "Tampering", "client sets price in the order request", 4, 4, "ignore client prices; look them up server-side"),
   ]
   print(sorted(t.risk for t in threats))
   # [6, 9, 12, 12, 15, 15, 16, 20]
   ```
2. ```python no-run
   import re, subprocess
   HOST = re.compile(r"[A-Za-z0-9.-]{1,253}")
   def safe_ping(host: str):
       if not HOST.fullmatch(host):
           raise ValueError("invalid host")
       return subprocess.run(["ping", "-c", "1", host])
   # safe_ping("x; rm -rf /") raises ValueError: the ';' and spaces are not in the allow-list
   ```
3. ```python no-run
   import secrets
   code = f"{secrets.randbelow(1_000_000):06d}"
   print(len(code), code.isdigit())
   # 6 True
   ```
   `random.randint` is predictable, so an attacker who observes outputs could predict future codes.
4. ```python no-run
   import hmac, hashlib
   KEY = b"k"
   def dump_cookie(value: str) -> str:
       return value + "." + hmac.new(KEY, value.encode(), hashlib.sha256).hexdigest()
   def load_cookie(cookie: str):
       value, _, sig = cookie.rpartition(".")
       good = hmac.new(KEY, value.encode(), hashlib.sha256).hexdigest()
       return value if hmac.compare_digest(sig, good) else None
   c = dump_cookie("user=ada")
   print(load_cookie(c), load_cookie(c.replace("ada", "root")))
   # user=ada None
   ```
5. `literal_eval` only accepts Python literals (numbers, strings, lists, dicts, tuples, sets, booleans, `None`), so it cannot call functions or import modules. It cannot evaluate names, arithmetic on variables or any call, which is exactly why it is safe.

</details>

### Data Flow Diagrams, Attack Trees and Risk Scoring

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
from dataclasses import dataclass
import secrets

@dataclass(frozen=True)
class Element:
    name: str
    kind: str          # "external", "process" or "store"
    zone: str

@dataclass(frozen=True)
class Flow:
    src: str
    dst: str
    data: str
    encrypted: bool = False

elements = {e.name: e for e in [
    Element("browser", "external", "internet"),
    Element("api", "process", "app"),
    Element("worker", "process", "app"),
    Element("db", "store", "data"),
    Element("mailer", "external", "third party"),
]}
flows = [
    Flow("browser", "api", "login form", encrypted=True),
    Flow("api", "db", "queries", encrypted=False),
    Flow("api", "worker", "reset job", encrypted=False),
    Flow("worker", "mailer", "reset email", encrypted=True),
]

def crosses(f: Flow) -> bool:
    return elements[f.src].zone != elements[f.dst].zone

for f in flows:
    mark = "CROSSES" if crosses(f) else "inside "
    print(f"{mark}  {f.src:>7} -> {f.dst:<7} {f.data}")
# CROSSES  browser -> api     login form
# CROSSES      api -> db      queries
# inside       api -> worker  reset job
# CROSSES   worker -> mailer  reset email

APPLIES = {"external": "SR", "process": "STRIDE", "store": "TID", "flow": "TID"}
NAMES = {"S": "Spoofing", "T": "Tampering", "R": "Repudiation",
         "I": "Information disclosure", "D": "Denial of service", "E": "Elevation of privilege"}

def questions():
    for e in elements.values():
        for letter in APPLIES[e.kind]:
            yield e.name, letter
    for f in flows:
        if crosses(f):                                   # start with flows that cross a boundary
            for letter in APPLIES["flow"]:
                if f.encrypted and letter in "TI":       # TLS already covers tampering and reading in transit
                    continue
                yield f"{f.src}->{f.dst}", letter

todo = list(questions())
# 24 questions
for name, letter in [q for q in todo if q[0] == "api->db"]:
    print(name, NAMES[letter])
# api->db Tampering
# api->db Information disclosure
# api->db Denial of service

@dataclass
class Node:
    name: str
    gate: str = "LEAF"                  # "OR", "AND" or "LEAF"
    cost: float = 0
    children: tuple = ()

def cheapest(node: Node):
    """Return (cost, list of leaf actions) for the cheapest way to achieve node."""
    if node.gate == "LEAF":
        return node.cost, [node.name]
    results = [cheapest(c) for c in node.children]
    if node.gate == "OR":
        return min(results, key=lambda r: r[0])
    return sum(r[0] for r in results), [leaf for r in results for leaf in r[1]]

guess = Node("guess password", cost=8)
phish = Node("phish password", cost=3)
second = Node("relay the one-time code", cost=4)
mailbox = Node("read victim mailbox", cost=9)
token = Node("predict reset token", cost=2)

tree = Node("take over account", "OR", children=(
    guess,
    Node("phish route", "AND", children=(phish, second)),
    Node("reset route", "OR", children=(mailbox, token)),
))
# (2, ['predict reset token'])

INF = float("inf")
token.cost = INF                        # random 256-bit token: treat guessing as infeasible
# (7, ['phish password', 'relay the one-time code'])
second.cost = INF                       # phishing-resistant second factor (for example a passkey)
# (8, ['guess password'])
guess.cost = 40                         # rate limiting and lockout on login
# (9, ['read victim mailbox'])

risks = [("database dumped", 1, 5), ("login page flooded", 5, 1), ("IDOR on notes", 4, 4)]
for name, likelihood, impact in risks:
    print(f"{name:<20} {likelihood} x {impact} = {likelihood * impact}")
# database dumped      1 x 5 = 5
# login page flooded   5 x 1 = 5
# IDOR on notes        4 x 4 = 16

def rank(r):
    name, likelihood, impact = r
    return (impact == 5, likelihood * impact)     # catastrophic items jump the queue

# ['database dumped', 'IDOR on notes', 'login page flooded']

def annual_loss(events_per_year, cost_per_event):
    return events_per_year * cost_per_event

before = annual_loss(0.5, 20_000)
after = annual_loss(0.05, 20_000)
control_cost = 3_000                      # per year
# 10000.0 1000.0 6000.0

class ResetTokens:
    def __init__(self):
        self.live = {}
    def issue(self, user, now):
        t = secrets.token_urlsafe(32)
        self.live[t] = (user, now + 900)          # 15 minutes
        return t
    def redeem(self, token, now):
        user, expires = self.live.pop(token, (None, 0))     # pop: single use
        return user if now <= expires else None

r = ResetTokens()
t = r.issue("ada", now=0)
# ada
# None
# None

@dataclass
class Item:
    target: str
    letter: str
    text: str
    likelihood: int
    impact: int
    decision: str = ""          # mitigate / accept / transfer / eliminate
    note: str = ""

    @property
    def risk(self):
        return self.likelihood * self.impact

register = [
    Item("api->db", "I", "queries readable on the internal network", 2, 4, "mitigate", "require TLS"),
    Item("api", "E", "normal user reaches admin route", 3, 5, "mitigate", "role check in one middleware"),
    Item("mailer", "S", "lookalike sender phishes users", 4, 3),
    Item("db", "D", "disk fills with old jobs", 2, 3, "accept", "alert at 80 percent"),
]

def check(register, threshold=10):
    problems = []
    known = set(todo)
    for i in register:
        if (i.target, i.letter) not in known:
            problems.append(f"{i.target}/{i.letter}: not in the diagram")
        if i.risk >= threshold and not i.decision:
            problems.append(f"{i.target}/{i.letter}: risk {i.risk} has no decision")
    return problems

for line in check(register):
    print(line)
# mailer/S: risk 12 has no decision

covered = {(i.target, i.letter) for i in register}
# 4 of 24 questions answered
```

</details>

1. Add a `Flow("browser", "api", "avatar upload", encrypted=False)`. Which STRIDE questions does it add to the list?
2. Add a leaf "bribe a support agent" (cost 6) as another child of the root. After all the mitigations in section 4, what is the cheapest attack now?
3. Write `probability(node, p)` for attack trees, where `p` maps leaf names to probabilities and children are independent. Use it on an OR of two leaves with 0.5 each, and an AND of the same.
4. Two risks score 2 × 5 and 5 × 2. Give a rule that separates them and say why.
5. Write two abuse cases for a "share a note by link" feature that are not in the table.
6. Extend `check` to report an `accept` decision that has no note.

<details>
<summary>Solutions</summary>

1. ```python no-run
   flows.append(Flow("browser", "api", "avatar upload", encrypted=False))
   extra = list(questions())[len(todo):]
   print([NAMES[letter] for _, letter in extra])
   # ['Tampering', 'Information disclosure', 'Denial of service']
   flows.pop()
   ```
2. ```python no-run
   bigger = Node("take over account", "OR", children=tree.children + (Node("bribe a support agent", cost=6),))
   print(cheapest(bigger))
   # (6, ['bribe a support agent'])
   ```
   Technical fixes moved the attacker to people, so support staff need verification steps and audit logs.
3. ```python no-run
   from math import prod
   def probability(node, p):
       if node.gate == "LEAF":
           return p[node.name]
       ps = [probability(c, p) for c in node.children]
       return prod(ps) if node.gate == "AND" else 1 - prod(1 - x for x in ps)
   pair = (Node("a"), Node("b"))
   p = {"a": 0.5, "b": 0.5}
   print(probability(Node("or", "OR", children=pair), p), probability(Node("and", "AND", children=pair), p))
   # 0.75 0.25
   ```
4. Rank the higher impact first (2 × 5 before 5 × 2): the worst outcome is harder to recover from, and likelihood estimates for rare events are the least reliable. Another team may choose differently, but should write the rule down.
5. Examples: a revoked link still works because of a cache; a link leaks through the `Referer` header or browser history; the shared view also exposes the owner's email address; a script creates millions of links.
6. ```python no-run
   def check2(register):
       return check(register) + [f"{i.target}/{i.letter}: accepted without a reason"
                                 for i in register if i.decision == "accept" and not i.note]
   print(check2([Item("db", "D", "disk fills", 2, 3, "accept")]))
   # ['db/D: accepted without a reason']
   ```

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Threat Modeling and Secure Python](01-threat-modeling-and-secure-python.md) · [Data Flow Diagrams, Attack Trees and Risk Scoring](02-diagrams-attack-trees-and-risk.md)
