# Learning Levels: What To Learn As A Beginner, Second-Year Student, Engineer, Senior And Architect

One page with every course in the handbook, placed at the level where you first need it, with a worked example for each level and the sources behind it.

> **What is sourced and what is judgement.** The list of subjects comes from two published bodies of knowledge, and the idea that levels differ by scope matches a public company ladder (section 4). **Which topic sits at which level is the author's judgement**, not a standard. Titles and expectations differ between companies.

## 1. The five levels at a glance

| Level | You can... | Move on when you can, unaided |
|-------|-----------|-------------------------------|
| **Beginner** | Write small programs and save them in Git | Write a 100-line program with functions, a list and a dictionary, and explain each line |
| **Second year** | Choose data structures, reason about cost, use a database | Implement a hash table or tree, state its cost, and test it |
| **Software engineer** | Deliver a feature from design to rollout | Ship a service with tests, a database, CI and monitoring |
| **Senior** | Own a system and its trade-offs, and help others grow | Write a design with numbers, failure modes and a rollback plan, and defend it |
| **Architect** | Make the costly-to-change decisions across systems and teams | State the qualities that matter, record the options and why one won, and plan a migration without a big-bang rewrite |

Levels build on each other. An experienced engineer can jump to any level and use the topics' `summary.md` pages to check for gaps.

## 2. One problem at five levels: a link shortener

The task never changes: turn a long address into a short code and back. What changes is what you worry about.

### Beginner: make it work

```python
links = {}

def shorten(url):
    code = "c" + str(len(links) + 1)
    links[code] = url
    return code

code = shorten("https://example.com/a/very/long/path")
print(code)          # c1
print(links[code])   # https://example.com/a/very/long/path
```

Learned: variables, functions, dictionaries. Missing: the data vanishes when the program stops, and the same address gets a new code each time.

### Second year: choose structures and test

```python
ALPHABET = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"

def base62(number):
    digits = ""
    while True:
        number, remainder = divmod(number, 62)
        digits = ALPHABET[remainder] + digits
        if number == 0:
            return digits

class Shortener:
    def __init__(self):
        self.by_code, self.by_url = {}, {}

    def shorten(self, url):
        if url not in self.by_url:
            code = base62(len(self.by_code) + 1)
            self.by_url[url] = code
            self.by_code[code] = url
        return self.by_url[url]

s = Shortener()
assert s.shorten("https://example.com") == s.shorten("https://example.com")
assert base62(61) == "Z" and base62(62) == "10"
print(62 ** 7)   # 3521614606208
```

Learned: two dictionaries give average O(1) lookups both ways; base 62 keeps codes short (seven characters cover about 3.5 trillion); assertions catch mistakes. Missing: still in memory, and any input is accepted.

### Software engineer: keep it, validate it, make retries safe

```python
import sqlite3
from urllib.parse import urlsplit

db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE link (id INTEGER PRIMARY KEY, url TEXT NOT NULL UNIQUE)")

def create(url):
    parts = urlsplit(url)
    if parts.scheme not in {"http", "https"} or not parts.netloc:
        raise ValueError("only http and https addresses")
    with db:
        db.execute("INSERT INTO link (url) VALUES (?) ON CONFLICT (url) DO NOTHING", (url,))
    return db.execute("SELECT id FROM link WHERE url = ?", (url,)).fetchone()[0]

print(create("https://example.com/a"), create("https://example.com/a"))   # 1 1
try:
    create("javascript:alert(1)")
except ValueError as error:
    print(error)   # only http and https addresses
```

Learned: the database enforces uniqueness, so a retried request is harmless; `?` placeholders prevent SQL injection; unsafe schemes are refused. A real service also needs tests, logs, metrics and a deployment.

### Senior: numbers, limits and failure

Start with an estimate. All inputs below are **assumptions to be challenged**, not facts.

```python
new_per_day, reads_per_write, bytes_per_row, years = 100_000, 100, 500, 5
writes_per_second = new_per_day / 86_400
rows = new_per_day * 365 * years
print(round(writes_per_second, 1), round(writes_per_second * reads_per_write))   # 1.2 116
print(rows, f"{rows * bytes_per_row / 1e9:.0f} GB")   # 182500000 91 GB

def error_budget_minutes(target, days=30):
    return (1 - target) * days * 24 * 60

print(round(error_budget_minutes(0.999), 1), round(error_budget_minutes(0.9999), 1))   # 43.2 4.3

class TokenBucket:
    def __init__(self, rate, burst):
        self.rate, self.burst, self.tokens, self.last = rate, burst, burst, 0.0

    def allow(self, now):
        self.tokens = min(self.burst, self.tokens + (now - self.last) * self.rate)
        self.last = now
        if self.tokens >= 1:
            self.tokens -= 1
            return True
        return False

bucket = TokenBucket(rate=1, burst=2)
print([bucket.allow(t) for t in (0, 0, 0, 1.0)])   # [True, True, False, True]
```

What the numbers decide: about one write and a hundred-odd reads a second on average fits a single database with a cache; do not shard yet. 99.99% allows a tenth of the downtime of 99.9%, so ask whether the users need it before paying for it. Then write down: what happens if the database is down, how abuse is limited, how a bad release is rolled back, and what would make you redesign.

| Level | Main question | Read |
|-------|---------------|------|
| Beginner | Does it work? | [Python fundamentals](../00-foundations/python-fundamentals/README.md) |
| Second year | Is it the right structure, and is it tested? | [Hash tables](../02-data-structures/hash-tables/README.md) |
| Engineer | Does it survive real input and retries? | [Database access](../08-modern-python/database-access/README.md) |
| Senior | What happens at scale and when it breaks? | [System design](../09-interview-playbook/system-design-basics/README.md) |

At **architect** level the same shortener raises different questions: which qualities win if availability and consistency conflict, who owns the link data, whether analytics reads it directly or from published events, and how to change the code format without breaking old links. See [software architecture](../16-software-architecture/README.md).

## 3. All courses, by level

163 topics. Each appears once, at the level where you first need it. Senior work uses everything above it.

### 1. Beginner: 13 topics

| Part | Topics to learn at this level |
|------|------------------------------|
| 00 Foundations | [Setting Up Your Computer for This Handbook](../00-foundations/setup/README.md), [Computer Basics](../00-foundations/computer-basics/README.md), [Python Fundamentals](../00-foundations/python-fundamentals/README.md), [Command Line and Git](../00-foundations/command-line-and-git/README.md) |
| 01 Complexity | [What Is an Algorithm?](../01-complexity/01-what-is-an-algorithm.md), [Counting Steps and Understanding Growth](../01-complexity/02-counting-steps-and-growth.md) |
| 02 Data structures | [Arrays and Strings](../02-data-structures/arrays-strings/README.md), [Stacks and Queues](../02-data-structures/stacks-queues/README.md) |
| 03 Algorithms | [Sorting](../03-algorithms/sorting/README.md), [Searching](../03-algorithms/searching/README.md) |
| 04 Object-oriented design | [OOP From Scratch](../04-oop/00-oop-from-scratch.md), [Classes and Objects in Depth](../04-oop/classes-objects/README.md) |
| 05 Databases | [What Is a Database](../05-databases/00-what-is-a-database-and-er-modeling.md) |

### 2. Second year: 50 topics

| Part | Topics to learn at this level |
|------|------------------------------|
| 00 Foundations | [Computer Architecture](../00-foundations/computer-architecture/README.md), [Information Theory and Compression](../00-foundations/information-theory-and-compression/README.md), [Error Detection and Correction](../00-foundations/error-detection-and-correction/README.md), [Math for Computer Science](../00-foundations/math-for-cs/README.md) |
| 01 Complexity | [Big-O, Omega and Theta](../01-complexity/03-big-o-omega-theta.md), [Analyzing Loops and Recursion Step by Step](../01-complexity/04-analyzing-loops-and-recursion.md), [Space Complexity](../01-complexity/05-space-complexity.md), [Best, Average, Worst Case and Amortized Analysis](../01-complexity/06-cases-and-amortized-analysis.md), [Complexity of Python's Built-in Operations](../01-complexity/07-python-operations-cheat-sheet.md), [Big-O and Complexity Analysis](../01-complexity/big-o/README.md), [Theory of Computation](../01-complexity/theory-of-computation/README.md) |
| 02 Data structures | [Linked Lists](../02-data-structures/linked-lists/README.md), [Hash Tables](../02-data-structures/hash-tables/README.md), [Trees](../02-data-structures/trees/README.md), [Heaps and Priority Queues](../02-data-structures/heaps/README.md), [Tries](../02-data-structures/tries/README.md), [Graphs](../02-data-structures/graphs/README.md) |
| 03 Algorithms | [Recursion and Backtracking](../03-algorithms/recursion-backtracking/README.md), [Divide and Conquer](../03-algorithms/divide-and-conquer/README.md), [Dynamic Programming](../03-algorithms/dynamic-programming/README.md), [Greedy Algorithms](../03-algorithms/greedy/README.md), [Advanced Graph Algorithms](../03-algorithms/graph-algorithms/README.md) |
| 04 Object-oriented design | [UML and Class Diagrams](../04-oop/01-uml-and-class-diagrams.md), [Encapsulation and Abstraction](../04-oop/encapsulation-abstraction/README.md), [Inheritance, Method Resolution Order and Multiple Inheritance](../04-oop/inheritance-mro/README.md), [Polymorphism and the Python Data Model](../04-oop/polymorphism-dunder/README.md), [Composition, Delegation, Coupling and Object Design](../04-oop/composition-design/README.md) |
| 05 Databases | [The Relational Model and SQL](../05-databases/relational-sql/README.md), [Indexes and Query Plans](../05-databases/indexes-query-plans/README.md), [Normalization and Schema Design](../05-databases/normalization-schema-design/README.md) |
| 06 Operating systems | [What Is an Operating System?](../06-operating-systems/00-what-is-an-operating-system.md), [Processes and Threads](../06-operating-systems/processes-threads/README.md), [CPU Scheduling](../06-operating-systems/scheduling/README.md), [Memory Management and Virtual Memory](../06-operating-systems/memory-virtual-memory/README.md), [Concurrency, Synchronization and Deadlocks](../06-operating-systems/concurrency-deadlocks/README.md), [File Systems and I/O](../06-operating-systems/file-systems-io/README.md) |
| 07 Networking | [The Network Stack](../07-networking/tcp-ip-osi/README.md), [DNS and HTTP](../07-networking/dns-http/README.md) |
| 08 Modern Python | [From Python Fundamentals to Modern Python](../08-modern-python/00-from-fundamentals-to-modern-python.md), [Type Hints and Static Typing](../08-modern-python/typing-hints/README.md), [Dataclasses, NamedTuple and Enums](../08-modern-python/dataclasses-enums/README.md), [Iterators, Generators, Comprehensions and Functional Tools](../08-modern-python/generators-functional/README.md), [Exceptions, Logging and Testing](../08-modern-python/exceptions-logging-testing/README.md) |
| 09 Interview playbook | [Problem-Solving Patterns for Coding Interviews](../09-interview-playbook/problem-solving-patterns/README.md) |
| 13 Languages and compilers | [Programming Paradigms](../13-languages-compilers/programming-paradigms/README.md), [Type Systems](../13-languages-compilers/type-systems/README.md) |
| 15 Graphics, parallel computing and HCI | [Transforms And Cameras](../15-graphics-parallel-hci/transforms-and-cameras/README.md), [Rasterisation](../15-graphics-parallel-hci/rasterization/README.md), [Human-Computer Interaction](../15-graphics-parallel-hci/human-computer-interaction/README.md), [Accessibility](../15-graphics-parallel-hci/accessibility/README.md) |

### 3. Engineer: 50 topics

| Part | Topics to learn at this level |
|------|------------------------------|
| 00 Foundations | [Serialization Formats](../00-foundations/serialization-formats/README.md) |
| 01 Complexity | [Beyond Big-O](../01-complexity/08-beyond-big-o.md) |
| 03 Algorithms | [Number Theory](../03-algorithms/number-theory/README.md), [String Algorithms](../03-algorithms/string-algorithms/README.md) |
| 04 Object-oriented design | [SOLID Principles and Other Design Principles](../04-oop/solid/README.md), [Design Patterns](../04-oop/design-patterns/README.md), [Requirements, Agile Delivery and Flow](../04-oop/agile-delivery-and-flow/README.md), [Estimation, Prioritisation and Technical Debt](../04-oop/estimation-and-technical-debt/README.md) |
| 05 Databases | [Transactions, ACID and Isolation](../05-databases/transactions-acid/README.md), [NoSQL and Choosing a Database](../05-databases/nosql/README.md), [PostgreSQL](../05-databases/postgresql/README.md) |
| 06 Operating systems | [Boot and Startup](../06-operating-systems/boot-and-startup/README.md), [Containers](../06-operating-systems/containers/README.md) |
| 07 Networking | [TLS and Security Basics](../07-networking/tls-security/README.md), [Load Balancing, Proxies, CDNs and Resilience](../07-networking/load-balancing-cdn/README.md), [APIs and Real-Time Communication](../07-networking/apis-realtime/README.md), [Network Debugging](../07-networking/debugging/README.md) |
| 08 Modern Python | [Concurrency in Python](../08-modern-python/async-concurrency/README.md), [Threads, Processes and Futures](../08-modern-python/concurrency/README.md), [Modern Python Language Features](../08-modern-python/modern-syntax/README.md), [Performance, Profiling and Memory](../08-modern-python/performance-profiling/README.md), [Testing in Depth](../08-modern-python/testing-in-depth/README.md), [Packaging, Environments and Developer Tooling](../08-modern-python/packaging-tooling/README.md), [Engineering Workflow](../08-modern-python/engineering-workflow/README.md), [Standard Library Toolbox](../08-modern-python/stdlib-toolbox/README.md), [Backend with FastAPI](../08-modern-python/backend-with-fastapi/README.md), [Database Access](../08-modern-python/database-access/README.md), [Data with NumPy and pandas](../08-modern-python/data-with-numpy-pandas/README.md) |
| 09 Interview playbook | [Worked Problems](../09-interview-playbook/worked-problems/README.md), [System Design Basics](../09-interview-playbook/system-design-basics/README.md), [Rapid-Fire Python and CS Questions](../09-interview-playbook/python-and-cs-rapid-fire/README.md), [Behavioral Interviews, the Hiring Process and Your Preparation Plan](../09-interview-playbook/behavioral-and-process/README.md) |
| 10 Security | [Threat Modeling and Secure Python](../10-security/threat-modeling/README.md), [Authentication and Authorization](../10-security/authentication/README.md), [Authenticated Encryption](../10-security/authenticated-encryption/README.md), [Web Vulnerabilities](../10-security/web-vulnerabilities/README.md), [Memory Safety](../10-security/memory-safety/README.md), [Secrets and Supply Chain](../10-security/secrets-and-supply-chain/README.md) |
| 11 Distributed systems | [Observability](../11-distributed-systems/observability/README.md) |
| 12 AI and machine learning | [Machine Learning Foundations](../12-ai-ml/ml-foundations/README.md), [Large Language Models and Retrieval](../12-ai-ml/llms-and-retrieval/README.md) |
| 13 Languages and compilers | [The Call Stack and Closures](../13-languages-compilers/call-stack-and-closures/README.md), [Garbage Collection](../13-languages-compilers/garbage-collection/README.md) |
| 14 Cloud and DevOps | [Cloud Fundamentals](../14-cloud-devops/cloud-fundamentals/README.md), [Cloud Networking](../14-cloud-devops/cloud-networking/README.md), [Infrastructure As Code](../14-cloud-devops/infrastructure-as-code/README.md), [CI/CD Pipelines](../14-cloud-devops/ci-cd-pipelines/README.md), [Deployment Strategies](../14-cloud-devops/deployment-strategies/README.md), [Monitoring And Alerting](../14-cloud-devops/monitoring-and-alerting/README.md) |
| 15 Graphics, parallel computing and HCI | [Usability Evaluation](../15-graphics-parallel-hci/usability-evaluation/README.md) |

### 4. Senior: 43 topics

| Part | Topics to learn at this level |
|------|------------------------------|
| 02 Data structures | [Skip Lists and Treaps](../02-data-structures/skip-lists-and-treaps/README.md), [Range Query Structures](../02-data-structures/range-query-structures/README.md), [Spatial Data Structures](../02-data-structures/spatial-structures/README.md) |
| 03 Algorithms | [Randomised Algorithms](../03-algorithms/randomized-algorithms/README.md), [Approximation and Clever Exact Algorithms](../03-algorithms/approximation-algorithms/README.md), [Computational Geometry](../03-algorithms/computational-geometry/README.md) |
| 04 Object-oriented design | [Clean Architecture](../04-oop/clean-architecture/README.md), [Domain-Driven Design](../04-oop/domain-driven-design/README.md) |
| 05 Databases | [Query Execution and Optimisation](../05-databases/query-execution-and-optimization/README.md), [Storage Layouts and Analytics](../05-databases/storage-layouts-and-olap/README.md) |
| 07 Networking | [Routing](../07-networking/routing/README.md) |
| 08 Modern Python | [Python Internals](../08-modern-python/internals/README.md) |
| 10 Security | [Key Derivation, Randomness and Key Management](../10-security/key-derivation-and-management/README.md), [Key Exchange, Signatures and Using Crypto Safely](../10-security/key-exchange-and-signatures/README.md), [Fuzzing, Sanitisers and Memory-Safe Languages](../10-security/fuzzing-and-memory-safe-languages/README.md), [Side Channels and Constant-Time Code](../10-security/side-channels/README.md), [Zero Trust and Defence in Depth](../10-security/zero-trust/README.md) |
| 11 Distributed systems | [Foundations of Distributed Systems](../11-distributed-systems/foundations/README.md), [Replication and Sharding](../11-distributed-systems/replication-sharding/README.md), [Consensus](../11-distributed-systems/consensus/README.md), [Paxos](../11-distributed-systems/paxos/README.md), [Multi-Paxos and Paxos Variants](../11-distributed-systems/multi-paxos/README.md), [Gossip Protocols and Membership](../11-distributed-systems/gossip-and-membership/README.md), [Failure Detection](../11-distributed-systems/failure-detection/README.md), [Leader Election, Leases and Fencing](../11-distributed-systems/leader-election-and-leases/README.md), [Service Discovery](../11-distributed-systems/service-discovery/README.md), [Distributed Transactions and Reliability Patterns](../11-distributed-systems/transactions/README.md), [Messaging and Storage](../11-distributed-systems/messaging-storage/README.md) |
| 12 AI and machine learning | [Neural Networks](../12-ai-ml/neural-networks/README.md) |
| 13 Languages and compilers | [Lexing and Parsing](../13-languages-compilers/lexing-and-parsing/README.md), [Semantic Analysis and Interpreters](../13-languages-compilers/semantic-analysis-and-interpreters/README.md), [Intermediate Representation and Optimisation](../13-languages-compilers/ir-and-optimisation/README.md), [Code Generation](../13-languages-compilers/code-generation/README.md), [Bytecode and JIT Compilation](../13-languages-compilers/bytecode-and-jit/README.md) |
| 14 Cloud and DevOps | [Container Orchestration](../14-cloud-devops/container-orchestration/README.md), [Serverless](../14-cloud-devops/serverless/README.md), [Autoscaling And Disaster Recovery](../14-cloud-devops/autoscaling-and-disaster-recovery/README.md), [Cloud Cost Management](../14-cloud-devops/cloud-cost-management/README.md) |
| 15 Graphics, parallel computing and HCI | [Shading And Colour](../15-graphics-parallel-hci/shading-and-colour/README.md), [Ray Tracing](../15-graphics-parallel-hci/ray-tracing/README.md), [Game Loops](../15-graphics-parallel-hci/game-loops/README.md), [GPU Computing](../15-graphics-parallel-hci/gpu-computing/README.md), [Parallel Algorithms](../15-graphics-parallel-hci/parallel-algorithms/README.md) |

### 5. Architect: 7 topics

| Part | Topics to learn at this level |
|------|------------------------------|
| 16 Software architecture | [Quality Attributes and Trade-offs](../16-software-architecture/quality-attributes-and-trade-offs/README.md), [Views and Decision Records](../16-software-architecture/views-and-decision-records/README.md), [Architecture Styles](../16-software-architecture/architecture-styles/README.md), [Event-Driven Architecture](../16-software-architecture/event-driven-architecture/README.md), [Data Architecture](../16-software-architecture/data-architecture/README.md), [Evolution and Migration](../16-software-architecture/evolution-and-migration/README.md), [Teams and Architecture](../16-software-architecture/teams-and-architecture/README.md) |

Alongside these, at every level: [engineering practice](engineering-practice.md) and [professional practice](professional-practice.md).

## 4. What backs this

**Company ladder.** The public [Dropbox Engineering Career Framework](https://dropbox.github.io/dbx-career-framework/) separates levels by scope. In summary, its first software level works on defined tasks with direction, the next delivers projects from design to rollout, and the two after that own progressively wider product areas, systems and team goals. That is one company's ladder, and its level numbers do not map exactly to the names used here.

**Computer science curriculum.** [CS2023](https://csed.acm.org/knowledge-areas/) (ACM, IEEE-CS and AAAI) names 17 knowledge areas. Coverage here means "there are lessons on it", not that every topic in the area is taught.

| CS2023 area | Where | Coverage |
|-------------|-------|----------|
| Algorithmic foundations | Parts 01 to 03 | Covered |
| Architecture and organisation | Part 00, computer architecture | Covered at introductory depth |
| Artificial intelligence | Part 12 | Partial: machine learning, networks, language models; little classical AI |
| Data management | Part 05 | Covered |
| Programming languages | Part 13 | Covered |
| Graphics and interactive techniques | Part 15 | Introductory |
| Human-computer interaction | Part 15 | Introductory |
| Mathematical and statistical foundations | Part 00, math for CS | Introductory |
| Networking and communication | Part 07 | Covered |
| Operating systems | Part 06 | Covered |
| Parallel and distributed computing | Parts 11 and 15 | Covered |
| Security | Part 10 | Covered |
| Society, ethics and the profession | [Professional practice](professional-practice.md) | Thin: one page |
| Software development fundamentals | Parts 00 and 04 | Covered |
| Software engineering | Parts 04, 08 and 14 | Covered |
| Specialised platform development | Web APIs, cloud, game loops | Partial: no mobile development |
| Systems fundamentals | Parts 00 and 06 | Covered |

**Software engineering body of knowledge.** The [SWEBOK Guide v4.0](https://www.computer.org/education/bodies-of-knowledge/software-engineering/topics) (IEEE Computer Society) has 18 knowledge areas.

| SWEBOK area | Where | Coverage |
|-------------|-------|----------|
| Requirements | [Agile delivery](../04-oop/agile-delivery-and-flow/README.md) | Introductory |
| Architecture, design | Parts 04 and 16, system design | Covered |
| Construction | Parts 04 and 08 | Covered |
| Testing | [Testing in depth](../08-modern-python/testing-in-depth/README.md) | Covered |
| Operations | Part 14 | Covered |
| Maintenance | [Engineering](engineering-practice.md) and [professional practice](professional-practice.md) | Introductory |
| Configuration management | Git, packaging, CI/CD | Covered |
| Management, process | Estimation and agile delivery | Introductory |
| Models and methods | UML, domain-driven design | Partial |
| Quality | Testing and code review | Partial |
| Security | Part 10 | Covered |
| Professional practice, economics | [Professional practice](professional-practice.md) | Introductory |
| Computing and mathematical foundations | Parts 00 to 07 | Covered |
| Engineering foundations | Statistics and measurement in places | Thin |

## 5. What this page does not promise

Reading is not the same as doing: hiring and promotion depend on what you have built and how you work with people. The handbook has had no independent review ([roadmap](../ROADMAP.md)).

## Sources

- [Dropbox Engineering Career Framework](https://dropbox.github.io/dbx-career-framework/ic2_software_engineer.html): how scope differs between software levels.
- [CS2023 knowledge areas](https://csed.acm.org/knowledge-areas/): the 17 areas in the first coverage table.
- [SWEBOK Guide v4.0 topics](https://www.computer.org/education/bodies-of-knowledge/software-engineering/topics): the 18 areas in the second coverage table.

Back to [Career path](README.md).
