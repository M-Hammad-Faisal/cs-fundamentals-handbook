# Career Path: Software Engineering in the Age of AI

A map for three readers: a **second-year student** choosing what to learn, an **early-career engineer** deciding where to go deep, and an **experienced engineer** who wants a fast, honest revision of what still matters. It says which roles are growing, what AI changes about the work, and which parts of this handbook to use for each goal.

> **Read this page as a forecast, not a promise.** The job market moves faster than a handbook. The figures below come from the sources listed at the end (checked in December 2026); most job numbers are for the United States. Treat them as direction, check current job postings in your own market before big decisions, and revisit this page every six months.

## 1. What is happening to the work (2026)

- **AI coding assistants are now normal.** In the [2025 Stack Overflow survey](https://survey.stackoverflow.co/2025/ai), 84% of respondents used or planned to use AI tools and 51% of professional developers used them daily, yet more distrusted their accuracy (46%) than trusted it (33%). Producing a first draft is getting cheaper. Deciding what to build, breaking a problem into parts, spotting subtle bugs, securing and operating the result, and being accountable for it are not.
- **Starting out is harder in AI-exposed work.** A [Stanford study of US payroll data](https://digitaleconomy.stanford.edu/publications/canaries-in-the-coal-mine/) (revised August 2026) found employment of 22 to 25 year olds in AI-exposed occupations 19% below where it would be had it kept pace with less-exposed peers, mainly through reduced hiring, with no comparable gap for experienced workers. It covers more than software, and its authors call the results descriptive, not proof of cause. A [Dice article](https://www.dice.com/career-advice/the-new-junior-developer-harder-to-land-harder-to-replace) reports mixed views among employers, and stresses that juniors still need to read, write and check code.
- **Demand differs by area.** AI engineer ranked first on [LinkedIn's 2026 list of fastest-growing US roles](https://www.dice.com/career-advice/ai-related-jobs-top-linkedins-fastest-growing-roles-list-for-2026). The World Economic Forum's [Future of Jobs Report 2025](https://www.weforum.org/publications/the-future-of-jobs-report-2025/digest/) (a global employer survey) places big data, fintech, AI and machine learning, and software developer roles among the fastest growing in percentage terms to 2030. US government projections for 2025 to 2035 are in the table below.
- **Fundamentals matter more, not less.** This is the author's judgement: if a tool writes the code, your value is in **verifying** it. You cannot review a concurrency fix, a SQL query plan or a threat model you do not understand.

**The durable advice:** be strong on fundamentals (this handbook), be fluent with AI tools, and be able to show real, deployed work.

## 2. Roles that look strong for the next three to five years

"Strong" here means growing demand or a durable need. Where a figure is given, it is from the US Bureau of Labor Statistics (BLS) projection for 2025 to 2035 (average for all occupations: 3%) or a source in section 1; BLS job categories do not match these role names exactly. Everything else in the table is the author's judgement. Every role builds on the same core (parts 01 to 07).

| Role | What you do | Demand outlook | Use these parts of the handbook | A first project |
|------|-------------|----------------|-------------------------------|-----------------|
| **AI / LLM application engineer** | Build products on top of models: retrieval, tool use, evaluation, cost and latency control, safety | AI engineer ranked first on LinkedIn's US list; the author expects it to stay volatile | [AI and machine learning](../12-ai-ml/README.md) (how LLMs work, retrieval), [Python](../08-modern-python/README.md), [web APIs](../08-modern-python/backend-with-fastapi/01-building-a-web-api-with-fastapi.md), [databases](../05-databases/README.md), [testing](../08-modern-python/testing-in-depth/01-pytest-mocking-and-property-testing.md), [observability](../11-distributed-systems/observability/01-observability-logs-metrics-traces-slos.md), [security](../10-security/README.md) | A document question-answering service with an evaluation set, tests and cost tracking |
| **ML engineer / data scientist** | Train, evaluate and ship models; build features and pipelines | [Data scientists: 35%](https://www.bls.gov/ooh/math/data-scientists.htm) (BLS); this handbook gives introductory math (linear algebra, probability, statistics, calculus), so deeper study is your next step | [AI and machine learning](../12-ai-ml/README.md), [NumPy and pandas](../08-modern-python/data-with-numpy-pandas/01-numpy-and-pandas-essentials.md), [math for CS](../00-foundations/math-for-cs/README.md), [algorithms](../03-algorithms/README.md) | A reproducible model with a baseline, honest metrics and a served endpoint |
| **Data engineer** | Pipelines, warehouses, streaming, data quality | No BLS category of its own; the nearest, [database administrators and architects: 4%](https://www.bls.gov/ooh/computer-and-information-technology/database-administrators.htm) | [SQL](../05-databases/relational-sql/README.md), [PostgreSQL](../05-databases/postgresql/README.md), [logs and queues](../11-distributed-systems/messaging-storage/01-logs-queues-and-lsm-trees.md), [concurrency](../08-modern-python/concurrency/01-threads-processes-and-futures.md) | An incremental pipeline from a public API into a database with checks and alerts |
| **Platform / cloud / SRE engineer** | Infrastructure, deployment, reliability, cost; internal platforms (including for AI workloads) | Author's judgement: durable, as software has to be run by someone | [OS](../06-operating-systems/README.md), [containers](../06-operating-systems/containers/01-containers-and-namespaces.md), [networking](../07-networking/README.md), [distributed systems](../11-distributed-systems/README.md), [CI and Docker](../08-modern-python/engineering-workflow/01-ci-docker-pre-commit-and-publishing.md) | Deploy a small service with CI, metrics, an SLO and a rollback |
| **Security engineer** (application, cloud, AI security) | Threat modeling, secure design, detection, supply-chain and AI-system security | [Information security analysts: 21%](https://www.bls.gov/ooh/computer-and-information-technology/information-security-analysts.htm) (BLS) | [Security](../10-security/README.md), [TLS](../07-networking/tls-security/README.md), [debugging with packets](../07-networking/debugging/README.md) | Threat-model and harden a project you own; write the findings up |
| **Backend / distributed systems engineer** | APIs, data models, reliability and scale for products | [Software developers, QA analysts and testers: 10%](https://www.bls.gov/ooh/computer-and-information-technology/software-developers.htm) (BLS, one broad group) | [Databases](../05-databases/README.md), [system design](../09-interview-playbook/system-design-basics/README.md), [distributed systems](../11-distributed-systems/README.md) | A multi-service app with idempotent writes, queues and tests |
| **Full-stack / product engineer** | Features end to end, close to users | [Web developers and digital designers: 5%](https://www.bls.gov/ooh/computer-and-information-technology/web-developers.htm) (BLS); the author expects routine work here to be the most exposed to automation | [Python](../08-modern-python/README.md) plus front-end skills elsewhere | A real product with real users and measured impact |
| **Systems / performance / embedded and edge engineer** | Low-level and performance-critical software, devices, GPUs, runtimes | Author's judgement: niche but durable | [CPU caches](../00-foundations/computer-basics/cpu-caches-and-memory-hierarchy.md), [OS](../06-operating-systems/README.md), [internals](../08-modern-python/internals/01-python-data-model-and-internals.md) plus C, Rust or Go | A small database engine or an HTTP server from sockets |

You can change roles; the shared core is why. **Pick a role by what you enjoy debugging**, not only by headlines.

## 3. Skills that rise in value when AI writes code

This table is the author's judgement.

| Skill | Why it matters more now | Where to build it |
|-------|-------------------------|-------------------|
| **Reading and reviewing code** | Much of your day becomes checking generated or inherited code | [Engineering practice](engineering-practice.md) |
| **Testing and verification** | Tests are how you *know* generated code is right | [Testing in depth](../08-modern-python/testing-in-depth/01-pytest-mocking-and-property-testing.md) |
| **Systems thinking** (failure, scale, cost) | Models do not carry accountability for the 3 a.m. outage | [Distributed systems](../11-distributed-systems/README.md), [system design](../09-interview-playbook/system-design-basics/README.md) |
| **Security judgment** | Generated code often contains the classic bugs, and AI adds new attack surface | [Security](../10-security/README.md) |
| **Data modelling and SQL** | Almost every product, including every AI product, is a data product | [Databases](../05-databases/README.md) |
| **Specification and communication** | Clear problem statements get better results from tools *and* teammates | [Engineering practice](engineering-practice.md) |
| **Fundamentals (complexity, data structures, OS, networking)** | They let you judge what is plausible, fast and safe | Parts [01](../01-complexity/README.md) to [07](../07-networking/README.md) |

**Use AI tools deliberately while learning:** write the first attempt yourself, then compare; ask the tool to explain, not just to produce; always run and test what it gives you. If you cannot explain a line, you do not own it yet.

## 4. Levels: scope of responsibility, not years

| Level | Scope | You are trusted to... |
|-------|-------|------------------------|
| **Junior** | A task | Finish well-defined work with guidance, and verify it |
| **Mid-level** | A feature | Own it end to end: design, build, test, ship, operate |
| **Senior** | A system or service | Make trade-offs, own reliability, unblock and grow others |
| **Staff and beyond** | A domain or several teams | Pick the right problem, set direction, influence without authority |

Titles and years vary by company and by period. As one example, the [Dropbox career framework](https://dropbox.github.io/dbx-career-framework/) separates levels by scope and impact and has separate individual-contributor (IC) and engineering-manager ladders.

## 5. Three ways to use this handbook

For every course on one page, placed by level with a worked example for each, see [learning levels](learning-levels.md). On ethics, licences, maintenance and economics, see [professional practice](professional-practice.md).

### A. You are a second-year student (or earlier): a four-semester map

| When | Focus | Handbook | Build |
|------|-------|----------|-------|
| Now | Programming, tools | [Start here](../00-start-here/README.md), [foundations](../00-foundations/README.md), [complexity](../01-complexity/README.md) | Three small command-line projects on GitHub |
| Next semester | Core CS | [Data structures](../02-data-structures/README.md), [algorithms](../03-algorithms/README.md), [OOP](../04-oop/README.md) | Solve about 60 problems; one project using classes and tests |
| Then | Systems | [Databases](../05-databases/README.md), [OS](../06-operating-systems/README.md), [networking](../07-networking/README.md) | A web API with a database, tests and Docker, deployed |
| Before internships | Professional skills | [Modern Python](../08-modern-python/README.md), [security](../10-security/README.md), [engineering practice](engineering-practice.md) | Polish one project: README, CI, tests, a short design doc |
| Final year | Specialise and interview | A role from section 2; [distributed systems](../11-distributed-systems/README.md), [AI and machine learning](../12-ai-ml/README.md); the [interview playbook](../09-interview-playbook/README.md) | A portfolio piece in your chosen role |

### B. You are early in your career (0 to 3 years)

- **First 90 days at a job:** read the codebase with the method in [engineering practice](engineering-practice.md), fix small bugs, write tests, learn how deploys and incidents work.
- **Then:** pick a role from section 2 and go deep through the matching parts; own a feature end to end; write one design document; get on call and write a postmortem.
- **Habit:** keep a "wins with numbers" document (for example "cut report time from 8 hours to 20 minutes").

### C. You are an experienced engineer revising

You do not need to read in order. Skim the **summaries** (one page each) first, then open the lesson where you hesitate, then run the exercises.

| Your direction | Skim these first |
|----------------|------------------|
| Preparing for interviews | [Playbook](../09-interview-playbook/README.md): patterns, worked problems, system design parts 1 to 3, behavioral |
| Moving towards AI-backed products | [AI and machine learning](../12-ai-ml/README.md), [Python](../08-modern-python/README.md) (typing, async, testing, FastAPI), [databases](../05-databases/README.md), [security](../10-security/README.md), [observability](../11-distributed-systems/observability/01-observability-logs-metrics-traces-slos.md) |
| Moving towards compilers, languages or tooling | [Languages and compilers](../13-languages-compilers/README.md), [theory of computation](../01-complexity/theory-of-computation/README.md), [computer architecture](../00-foundations/computer-architecture/README.md) |
| Moving towards platform or SRE | [OS](../06-operating-systems/README.md), [containers](../06-operating-systems/containers/README.md), [networking](../07-networking/README.md), [distributed systems](../11-distributed-systems/README.md) |
| Moving towards senior or staff | [System design](../09-interview-playbook/system-design-basics/README.md), [distributed systems](../11-distributed-systems/README.md), [engineering practice](engineering-practice.md) |
| Plugging a gap quickly | The [glossary](../GLOSSARY.md), then the [index](../INDEX.md) to find the topic |

A good two-week revision loop: one topic per evening (summary, then exercises without looking at solutions), and the [spaced schedule](../revision/schedule.md) for review.

## 6. Interview readiness checklist

- [ ] I can analyze loops and recursion with Big-O and choose a data structure and justify it.
- [ ] I know the common patterns: two pointers, sliding window, binary search, BFS/DFS, dynamic programming.
- [ ] I can explain OOP, SOLID and common patterns with real examples.
- [ ] I can write and tune SQL and explain indexes, transactions and isolation.
- [ ] I can explain processes versus threads, deadlocks and the GIL, and what happens when you type a URL in a browser.
- [ ] I can design a system (URL shortener, rate limiter, feed, ledger) and discuss failure modes and trade-offs.
- [ ] I can review a piece of code for bugs, tests and security, and explain how I would verify AI-generated code.
- [ ] I can show a deployed project and tell two stories with numbers about real impact.

## 7. Habits that compound

- **Build and ship.** A deployed project with tests, a README and a clear history shows what you can do more directly than a certificate, although some fields (security is one) also value certification.
- **Teach what you learn** (writing exposes gaps quickly) and **read other people's code and design documents**.
- **Measure impact, not effort.**
- **Practice a little every day** (see the [revision schedule](../revision/schedule.md)); rest is part of learning.
- **Revisit your direction** every six months: the tools and the market will have moved.

## 8. How the rest of this part fits

- [Engineering practice](engineering-practice.md): reading code, refactoring, reviews, design documents, estimating, incidents, and a "what next" table.
- Everything else is in the [index](../INDEX.md), in order, with the [progress tracker](../revision/PROGRESS.md) to log what you finish.

## Sources

- [AI, 2025 Stack Overflow Developer Survey](https://survey.stackoverflow.co/2025/ai): AI tool use and trust figures
- [Canaries in the Coal Mine?, Stanford Digital Economy Lab](https://digitaleconomy.stanford.edu/publications/canaries-in-the-coal-mine/): early-career employment in AI-exposed occupations
- [The New Junior Developer, Dice](https://www.dice.com/career-advice/the-new-junior-developer-harder-to-land-harder-to-replace): views on junior hiring
- [LinkedIn's fastest-growing roles for 2026, Dice](https://www.dice.com/career-advice/ai-related-jobs-top-linkedins-fastest-growing-roles-list-for-2026): AI engineer ranking (US)
- [Future of Jobs Report 2025, World Economic Forum](https://www.weforum.org/publications/the-future-of-jobs-report-2025/digest/): global employer expectations to 2030
- [BLS: software developers, QA analysts and testers](https://www.bls.gov/ooh/computer-and-information-technology/software-developers.htm): US projection, 10%
- [BLS: data scientists](https://www.bls.gov/ooh/math/data-scientists.htm): US projection, 35%
- [BLS: database administrators and architects](https://www.bls.gov/ooh/computer-and-information-technology/database-administrators.htm): US projection, 4%
- [BLS: information security analysts](https://www.bls.gov/ooh/computer-and-information-technology/information-security-analysts.htm): US projection, 21%, and certification preference
- [BLS: web developers and digital designers](https://www.bls.gov/ooh/computer-and-information-technology/web-developers.htm): US projection, 5%
- [Dropbox Engineering Career Framework](https://dropbox.github.io/dbx-career-framework/): levels by scope, IC and manager ladders

Back to the [handbook home](../README.md).
