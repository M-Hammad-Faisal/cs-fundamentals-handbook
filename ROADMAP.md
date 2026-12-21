# Roadmap

What could come next, and the limits of what has been checked. Readers can ignore this page; it is for contributors. How the pages are generated and checked is described in [`tools/README.md`](tools/README.md).

## Quality bar for every topic

1. **Prerequisites and learning objectives** at the top.
2. **In plain words** with an everyday analogy.
3. **How it works**, traced step by step on a small example.
4. **Code** that runs, with checked output.
5. **Complexity, trade-offs, when to use it and when not to.**
6. **Common mistakes** and **two real-world examples.**
7. **Practice** (with solutions) and **Check yourself** (with answers).
8. One topic per folder with `README.md`, `exercises.md` and `summary.md` in the standard format (CI enforces it).

## Open items

- **Independent review.** Nobody but the author has read the lessons. Ask a student and a working engineer to read three topics each and mark anything wrong or unclear; also re-check the career-path forecasts, which come from secondary sources.
- **Output comments.** CI proves code runs, not that `# output` comments are right. `tools/check_outputs.py` is advisory and compares single-line `print(...)  # value` comments; moving it into CI needs an allow-list for prose and machine-dependent values.
- **One page is skipped by the checker:** `05-databases/transactions-acid/README.md` (both blocks are fragments of the demo script). Everything else runs.
- **Not executed:** the GitHub Actions and PyPI publishing workflows (checked only for valid YAML), the concurrent and `SERIALIZABLE` behaviour of the PostgreSQL lesson, and Wireshark. Timing figures are examples from one laptop.

## Coverage gaps (audit of December 2026)

A keyword scan of every lesson against the standard computer science curriculum found these missing or only mentioned in passing. Ordered by how much a learner or interviewer would miss them.

| Priority | Area | Missing or thin |
|----------|------|-----------------|
| 1 | AI and machine learning foundations | what machine learning is, linear and logistic regression, overfitting and evaluation, neural networks and gradient descent, embeddings, transformers and large language models, retrieval (RAG, vector search). The career path says AI changes the field, but no lesson explains how it works |
| 1 | Theory of computation | finite automata, regular and context-free languages, Turing machines, decidability and the halting problem, P versus NP, NP-completeness and reductions (currently one-line mentions) |
| 1 | Computer architecture | digital logic, instruction sets and assembly, pipelining, branch prediction, cache coherence, SIMD, IEEE 754 in depth |
| 2 | Math for CS | linear algebra, probability depth (Bayes, distributions, Markov chains), statistics, calculus and gradients, formal graph theory |
| 2 | Programming languages and compilers | type systems and inference, programming paradigms (functional, logic), lambda calculus, garbage collection across languages, lexing and parsing theory, memory models |
| 2 | Data representation and information | compression (Huffman, LZ77), information theory, error detection and correction (CRC, Hamming), serialization formats (Protocol Buffers, Avro) and gRPC |
| 2 | Advanced algorithms and data structures | computational geometry (convex hull, sweep line), meet in the middle, square-root decomposition, branch and bound, approximation algorithms, randomized algorithms (Las Vegas and Monte Carlo), selection (median of medians), k-d trees and quadtrees; skip lists, treaps, sparse tables, Fenwick trees and FFT have a single mention each |
| 2 | Databases | join algorithms (nested loop, hash, sort-merge), the query optimizer, column stores, OLAP and data warehouses, graph databases, stored procedures |
| 3 | Software engineering process | agile and Scrum, requirements and UML, domain-driven design, clean and hexagonal architecture, technical debt, monorepos and trunk-based development |
| 3 | Cloud and DevOps | infrastructure as code (Terraform), serverless, cloud networking (VPC), service mesh, deployment strategies (blue-green, canary), Prometheus-style monitoring |
| 3 | Distributed systems | gossip protocols, Paxos, leader election and distributed locks in practice, service discovery, stream processing |
| 3 | Security | memory safety and buffer overflows, side channels, AEAD and key derivation, zero trust |
| 3 | Graphics, parallel computing and HCI | rasterization and ray tracing, GPUs and CUDA, game loops, human-computer interaction and accessibility |
| 4 | Optional | blockchain, quantum computing basics |

## Ideas for later

| Area | Ideas |
|------|-------|
| Python | async web frameworks end to end (WebSockets with FastAPI, background workers with queues); Django; profiling native extensions; Rust or C extensions; free-threaded Python in practice |
| Security | applied cryptography with the `cryptography` package; CSP in practice and the browser security model; penetration-testing methodology |
| Distributed systems | CRDTs in depth; Spanner-style distributed transactions; Raft membership changes and snapshots |
| Data and ML | a first scikit-learn project; data pipelines |
| Systems | compilers beyond the toy (SSA, optimisation passes); writing a small database engine |
| Quality | a runnable environment per lesson (dev container); translations |

Contributions and ideas for any of these are welcome.
