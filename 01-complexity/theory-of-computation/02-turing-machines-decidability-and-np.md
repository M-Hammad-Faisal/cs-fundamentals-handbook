# Turing Machines, Decidability and NP-Completeness: What Can and Cannot Be Computed

**Prerequisites:** [Automata, languages and grammars](01-automata-languages-and-grammars.md), [Big-O](../big-o/README.md) and [recursion](../../03-algorithms/recursion-backtracking/README.md). Graphs appear briefly (see [graphs](../../02-data-structures/graphs/README.md)).

## 1. In plain words

The previous lesson climbed from machines with no memory to machines with a stack. This lesson reaches the top and then asks two questions that matter to every programmer:

1. **Computability:** are there problems that **no program** can solve, however much time it gets? Yes, and the most famous is the **halting problem**.
2. **Complexity:** among problems that can be solved, which ones can be solved **efficiently**? This is the **P versus NP** question, the most famous open problem in computer science, and its practical face is knowing when to stop searching for a perfect fast algorithm and settle for a good-enough one.

## 2. The Turing machine

In 1936 Alan Turing described the simplest machine that can compute anything computable: an unlimited **tape** of cells (each holding a symbol), a **head** that reads and writes one cell and moves left or right, and a finite set of **rules** of the form "in state `q` seeing symbol `s`: write `w`, move `m`, go to state `q'`". That is all. The **Church-Turing thesis** says that anything that can be computed by any reasonable procedure can be computed by such a machine. Every programming language, from assembly to Python, can compute exactly the same functions as a Turing machine (they differ only in convenience and speed). A **universal** Turing machine takes another machine's rules as input and simulates it, which is the idea of a stored-program computer.

The simulator below is about fifteen lines, and the machine it runs adds 1 to a binary number: walk to the right end, then turn around and carry.

```python
import itertools
import random

def run_tm(rules, tape_text, start="start", accept="halt", blank="_", max_steps=10_000):
    tape = dict(enumerate(tape_text))                                # a sparse tape: missing cells are blank
    state, head, steps = start, 0, 0
    while state != accept:
        if steps >= max_steps:
            return None, steps                                       # gave up: we cannot tell if it would ever stop
        symbol = tape.get(head, blank)
        if (state, symbol) not in rules:
            return None, steps                                       # no rule: the machine is stuck (rejects)
        state, write, move = rules[(state, symbol)]
        tape[head] = write
        head += {"R": 1, "L": -1, "S": 0}[move]
        steps += 1
    lo, hi = min(tape), max(tape)
    return "".join(tape.get(i, blank) for i in range(lo, hi + 1)).strip(blank), steps

increment = {
    ("start", "0"): ("start", "0", "R"), ("start", "1"): ("start", "1", "R"),     # scan right to the end
    ("start", "_"): ("carry", "_", "L"),                                          # past the end: turn around
    ("carry", "1"): ("carry", "0", "L"),                                          # 1 + carry = 0, carry on
    ("carry", "0"): ("halt", "1", "S"), ("carry", "_"): ("halt", "1", "S"),       # 0 + carry = 1, done
}
for number in ("1011", "111", "0", "1001"):
    print(number, run_tm(increment, number))
# 1011 ('1100', 8)
# 111 ('1000', 8)
# 0 ('1', 3)
# 1001 ('1010', 7)
```

`1011` (eleven) becomes `1100` (twelve) in 8 steps; `111` carries all the way to `1000`. A table of rules this small is a complete program. The machine's step count grows with the length of the number, which is how complexity is measured: **the number of steps as a function of the input size**.

## 3. The halting problem: what no program can do

Some problems have no algorithm at all. The **halting problem** asks: given a program and an input, will the program eventually stop, or run forever? It would be wonderful to have a function `halts(program, input)` that answers correctly every time (a perfect infinite-loop detector). **Turing proved it cannot exist.** The proof is a short argument by contradiction, and you can write it in Python.

Suppose someone hands you a function `halts(f, x)` that claims to answer "does `f(x)` stop?". Build this program:

```python
def make_paradox(halts):
    def paradox(f):
        if halts(f, f):                                              # "f(f) stops" -> then loop forever
            while True:
                pass
        return "done"                                                # "f(f) runs forever" -> stop at once
    return paradox
```

Now ask what happens when `paradox` is run on itself, `paradox(paradox)`:

- If `halts(paradox, paradox)` says **True** ("it stops"), then `paradox` takes the `while True` branch and runs **forever**. The checker was wrong.
- If it says **False** ("it runs forever"), then `paradox` returns `"done"` immediately and **stops**. The checker was wrong again.

Either answer is wrong, so no correct `halts` can exist. Here is the second case running for real, with a checker that always answers "never halts":

```python
pessimist = lambda f, x: False                                       # a (wrong) halting checker: "nothing ever halts"
p = make_paradox(pessimist)
print(p(p))
# done
```

The checker claimed `p(p)` never stops, yet it printed `done` and stopped. Any candidate, however clever, is defeated by its own `paradox`.

**What this means in practice**

- **No tool can find every infinite loop or every bug.** By **Rice's theorem**, *any* non-trivial question about what a program does ("is this variable ever null?", "does it ever leak memory?", "is this code dead?") is undecidable in general. Linters, type checkers and static analysers work by being **approximate**: they accept some false alarms or miss some bugs, or restrict the language so the question becomes decidable.
- **Halting is semi-decidable.** If a program does stop, running it long enough will prove it. If it does not, you can never be sure, because you cannot tell "slow" from "never". That is why a watchdog uses a **timeout** (a step limit) instead of a proof:

```python
forever = {("start", "0"): ("start", "0", "R"), ("start", "_"): ("start", "_", "R")}      # walks right forever
print(run_tm(forever, "0", max_steps=1000))
# (None, 1000)
```

After 1,000 steps the simulator gives up with "unknown". It does not know whether step 1,001 would have halted. Every `timeout` in real software is an answer to this impossibility.

## 4. Efficiency: P and NP

From here on assume the problems are solvable and ask about **time**. Computer scientists focus on **decision problems** (yes/no answers), because optimisation problems ("find the best route") turn into them ("is there a route shorter than 100?").

- **P** is the set of decision problems solvable in **polynomial time**: `O(n)`, `O(n log n)`, `O(n²)`, `O(n^k)` for some fixed `k`. Sorting, shortest paths, searching and matching all live here. "Polynomial" is the textbook meaning of "efficient".
- **NP** is the set of decision problems where a "yes" answer can be **checked** quickly given a proof (a **certificate**). It does *not* mean "not polynomial" (the name stands for nondeterministic polynomial time). Every problem in P is also in NP.

The classic example is **Boolean satisfiability (SAT)**: given a formula written as AND of clauses, each an OR of variables (or their negations), is there a true/false assignment that makes it true? Checking a proposed assignment is easy; finding one by brute force means trying `2^n` assignments.

```python
def satisfies(clauses, assignment):                                  # the verifier: fast, linear in the formula size
    return all(any(assignment[abs(lit) - 1] == (lit > 0) for lit in clause) for clause in clauses)

def brute_force_sat(clauses, n):                                     # the search: up to 2^n tries
    tried = 0
    for assignment in itertools.product([False, True], repeat=n):
        tried += 1
        if satisfies(clauses, assignment):
            return assignment, tried
    return None, tried

unsat3 = [(1, 2, 3), (1, 2, -3), (1, -2, 3), (1, -2, -3), (-1, 2, 3), (-1, 2, -3), (-1, -2, 3), (-1, -2, -3)]
print(brute_force_sat(unsat3, 3))
# (None, 8)
print([(n, 2 ** n) for n in (10, 20, 30, 40, 60)])
# [(10, 1024), (20, 1048576), (30, 1073741824), (40, 1099511627776), (60, 1152921504606846976)]
```

A literal `3` means variable 3 is true and `-3` means it is false. The formula `unsat3` contains every sign pattern of three variables, so no assignment satisfies it, and the search had to try all 8 before concluding "no". At a billion tries per second, 30 variables take about one second and 60 variables take about **37 years**. Another NP problem, **subset sum** ("do some of these numbers add up to the target?"), has the same shape: finding the subset is hard, checking one is trivial:

```python
def subset_sum_verify(numbers, target, chosen):
    return sum(numbers[i] for i in chosen) == target

numbers = [3, 34, 4, 12, 5, 2]
print(subset_sum_verify(numbers, 9, [2, 4]), subset_sum_verify(numbers, 9, [0, 1]))
# True False
```

The numbers at positions 2 and 4 (4 and 5) add up to 9; positions 0 and 1 (3 and 34) do not. **P versus NP asks: if a solution can be checked quickly, can it always be found quickly?** Almost everyone believes the answer is no (some problems are genuinely harder to solve than to check), but nobody has proved it, and a proof either way would be a landmark result (it carries a million-dollar prize). If P = NP, much of modern cryptography would collapse.

## 5. Reductions and NP-completeness

A **reduction** converts one problem into another: if you can solve problem B, you can solve problem A by translating A's inputs into B's inputs. If A is known to be hard, then B must be at least as hard. Here is a concrete one. A **clique** is a set of vertices all connected to each other; an **independent set** is a set of vertices none of which is connected to another. Take the **complement graph** (draw an edge exactly where the original had none): a clique in the original is an independent set in the complement, and vice versa. So any algorithm for one problem solves the other. We can check this by brute force on random graphs:

```python
def random_graph(n, p, rng):
    return {(i, j) for i in range(n) for j in range(i + 1, n) if rng.random() < p}

def is_clique(edges, nodes):
    return all((a, b) in edges or (b, a) in edges for a, b in itertools.combinations(sorted(nodes), 2))

def is_independent(edges, nodes):
    return all((a, b) not in edges and (b, a) not in edges for a, b in itertools.combinations(sorted(nodes), 2))

def max_subset(n, ok):
    for size in range(n, 0, -1):
        if any(ok(set(c)) for c in itertools.combinations(range(n), size)):
            return size
    return 0

def complement(n, edges):
    return {(i, j) for i in range(n) for j in range(i + 1, n) if (i, j) not in edges}

rng = random.Random(5)
agree = 0
for _ in range(30):
    n = rng.randint(4, 8)
    edges = random_graph(n, 0.5, rng)
    biggest_clique = max_subset(n, lambda s: is_clique(edges, s))
    biggest_independent_in_complement = max_subset(n, lambda s: is_independent(complement(n, edges), s))
    agree += biggest_clique == biggest_independent_in_complement
print(agree)
# 30
```

All 30 random graphs agree: the biggest clique in a graph always equals the biggest independent set in its complement. A third problem joins the family: the vertices **not** in a **vertex cover** (a set touching every edge) always form an independent set, so vertex cover reduces to independent set too.

A problem is **NP-hard** if every problem in NP reduces to it (it is at least as hard as anything in NP), and **NP-complete** if it is also in NP itself. In 1971 **Cook and Levin** proved that SAT is NP-complete; then Karp and others showed, by chains of reductions like the one above, that hundreds of problems are too. They form one family: **an efficient algorithm for any one would give an efficient algorithm for all of them.**

| Well-known NP-complete problems | What it asks |
|----------------------------------|--------------|
| SAT, 3-SAT | Is there a true/false assignment satisfying the formula? |
| Subset sum, partition, knapsack (decision form) | Can some of these numbers reach a target? |
| Clique, independent set, vertex cover | Is there a set of `k` vertices with this property? |
| Travelling salesman (decision form) | Is there a tour shorter than `L`? |
| Graph colouring (3 or more colours) | Can we colour the vertices so neighbours differ? |
| Hamiltonian path | Is there a path visiting every vertex exactly once? |
| Scheduling with deadlines and dependencies | Can all jobs finish in time? |

## 6. What to do when your problem is NP-hard

Recognising an NP-hard problem is useful because it tells you **not to search for a perfect fast algorithm**. Practical options:

1. **Check the input size.** `2^n` is fine for `n = 20` and impossible for `n = 60`. Exponential algorithms with pruning (backtracking, branch and bound, dynamic programming such as the knapsack table) solve many real instances.
2. **Look for a special case.** Many problems become easy on trees, on small graphs, with small numbers, or with extra structure (knapsack is "pseudo-polynomial" when the numbers are small).
3. **Approximate.** Accept an answer within a guaranteed factor of the best. A classic: repeatedly take any uncovered edge and put **both** its ends into the cover. The cover is valid and **at most twice** the optimal size, because the chosen edges share no vertex and the optimum needs at least one end of each.
4. **Use a heuristic or a solver.** Greedy rules, local search, simulated annealing, genetic algorithms, and modern **SAT / SMT / integer-programming solvers**, which routinely solve industrial problems with millions of variables even though the worst case is exponential.

```python
def vertex_cover_exact(n, edges):
    for size in range(n + 1):
        for cover in itertools.combinations(range(n), size):
            if all(a in cover or b in cover for a, b in edges):
                return size

def vertex_cover_approx(edges):
    cover, remaining = set(), set(edges)
    while remaining:
        a, b = next(iter(sorted(remaining)))                         # any uncovered edge
        cover |= {a, b}                                              # take both endpoints
        remaining = {(x, y) for x, y in remaining if x not in cover and y not in cover}
    return len(cover)

rng = random.Random(1)
worst = 0.0
for _ in range(40):
    n = rng.randint(5, 9)
    edges = random_graph(n, 0.4, rng)
    if not edges:
        continue
    worst = max(worst, vertex_cover_approx(edges) / vertex_cover_exact(n, edges))
print(round(worst, 2))
# 2.0
```

Over 40 random graphs the approximation was never worse than twice the exact answer (the guarantee), and on at least one graph it reached exactly 2.0. The exact search is exponential and only feasible on these tiny graphs; the approximation runs in polynomial time on any graph.

## 7. A map of the classes

| Class | Informal meaning | Examples |
|-------|------------------|----------|
| **P** | solvable in polynomial time | sorting, shortest path, primality testing |
| **NP** | a "yes" can be verified in polynomial time | SAT, subset sum, clique |
| **NP-complete** | the hardest problems in NP | SAT, travelling salesman (decision), 3-colouring |
| **PSPACE** | solvable with polynomial memory (time may be huge) | deciding whether a quantified Boolean formula is true, generalised Hex |
| **EXPTIME** | needs exponential time | generalised chess and checkers |
| **Undecidable** | no algorithm exists | the halting problem, "do these two programs always behave the same?" |

(Known inclusions: P ⊆ NP ⊆ PSPACE ⊆ EXPTIME, and it is unknown which of the first three inclusions are strict; P ≠ EXPTIME is proved.)

## 8. Common mistakes

- Reading "NP" as "not polynomial". It means "checkable in polynomial time".
- Assuming "NP-hard" means "impossible". It means "no known fast algorithm for the worst case"; many instances are easy, and approximations and solvers work well.
- Trying to write a perfect static analyser, linter or "will this loop end" checker without accepting false positives or negatives.
- Claiming an algorithm is polynomial when its running time depends on the **value** of a number rather than the **number of bits** (the knapsack table is `O(n * W)`, which is exponential in the bits of `W`).
- Using a reduction in the wrong direction: to show a new problem is hard, reduce a *known hard* problem **to** it, not the other way round.
- In interviews, forcing a brute-force or dynamic-programming answer for a problem that is NP-hard in general without saying so; naming the hardness and then giving a sensible approach is the stronger answer.
- Confusing "undecidable" (no algorithm at all) with "intractable" (an algorithm exists but is too slow).

## 9. Two real-world examples

**Example 1: The perfect timetable.** A school asked for software that schedules every teacher, room and class with no clashes and every preference honoured. The first developer spent weeks looking for the algorithm. Timetabling with conflicts is a graph-colouring problem, which is NP-complete, so there is no known fast method guaranteed to find the best answer. The second developer modelled it as constraints for a solver (a SAT/constraint-programming tool), asked for a **good** timetable within two minutes and let the school adjust the rules. The lesson was knowing which wall they had hit.

**Example 2: The package manager.** Choosing versions of software packages that satisfy everyone's version constraints is NP-complete (it can express SAT). Real package managers either use a SAT solver or a carefully pruned backtracking search with heuristics; a pathological set of constraints can make resolution very slow, which users see as "resolving dependencies..." taking minutes. Knowing the problem is NP-hard explains why no amount of tuning makes the worst case go away, and why tools restrict what constraints are allowed.

## 10. Practice

1. Write the rules of a Turing machine that **inverts every bit** of a binary string (`10110` becomes `01001`) and run it with `run_tm`. How many steps does it take?
2. At a billion assignments per second, about how long does brute-force SAT take for 30, 60 and 100 variables?
3. Write a function `verify_clique(edges, nodes, k)` that checks a proposed clique of size `k`. Why does this show that clique is in NP?
4. In a path graph `0-1-2-3-4`, the set `{1, 3}` is a vertex cover. Show that the remaining vertices form an independent set.
5. Why does the "take both ends of an uncovered edge" algorithm give a cover at most twice the optimal size?
6. Explain the difference between NP-hard and NP-complete, and between undecidable and intractable.

<details>
<summary>Solutions</summary>

1. ```python
   invert = {("start", "0"): ("start", "1", "R"), ("start", "1"): ("start", "0", "R"), ("start", "_"): ("halt", "_", "S")}
   print(run_tm(invert, "10110"))
   # ('01001', 6)
   ```
   One step per bit (5) plus one to notice the end of the input: 6 steps, linear in the input size.
2. ```python
   seconds_30 = 2 ** 30 / 1e9
   years_60 = 2 ** 60 / 1e9 / 3600 / 24 / 365
   print(round(seconds_30, 2), round(years_60, 1))
   # 1.07 36.6
   ```
   About a second for 30 variables, about 37 years for 60, and for 100 variables about 4 times 10^13 years, thousands of times the age of the universe. Each extra variable doubles the work.
3. ```python
   def verify_clique(edges, nodes, k):
       return len(nodes) >= k and all((a, b) in edges or (b, a) in edges
                                      for a, b in itertools.combinations(sorted(nodes), 2))

   edges = {(0, 1), (0, 2), (1, 2), (2, 3)}
   print(verify_clique(edges, {0, 1, 2}, 3), verify_clique(edges, {0, 1, 3}, 3))
   # True False
   ```
   The check looks at each pair once, so it takes polynomial time; a certificate (the list of vertices) that can be verified this fast is exactly what membership in NP requires.
4. ```python
   path = {(0, 1), (1, 2), (2, 3), (3, 4)}
   rest = set(range(5)) - {1, 3}
   print(all(not ((a, b) in path or (b, a) in path) for a, b in itertools.combinations(sorted(rest), 2)))
   # True
   ```
   Every edge has an end in the cover, so no edge can join two vertices outside it. This is why vertex cover and independent set are the same problem seen from opposite sides.
5. The edges the algorithm picks share no endpoint (each pick removes every edge touching its vertices), so they are a **matching**. Any cover must contain at least one end of each matched edge, so the optimum has at least `m` vertices where `m` is the number of picked edges, while the algorithm uses exactly `2m`.
6. NP-hard: at least as hard as every problem in NP (it may not even be in NP). NP-complete: NP-hard **and** in NP, so its solutions can also be checked quickly. Undecidable: no algorithm can solve it for all inputs, whatever the time. Intractable: an algorithm exists but needs impractical (for example exponential) time.

</details>

## 11. Check yourself

1. What are the parts of a Turing machine, and what does the Church-Turing thesis claim?
2. State the halting problem, and give the idea of why it cannot be solved.
3. Why is halting called semi-decidable, and how does a timeout relate to it?
4. What do P and NP stand for informally, and how are they related?
5. What is a certificate? Give one for subset sum.
6. What does a reduction from A to B tell you?
7. What is the difference between NP-hard and NP-complete?
8. Name three ways to cope with an NP-hard problem in practice.

<details>
<summary>Answers</summary>

1. An unbounded tape, a read/write head, a finite set of states and rules; the thesis claims that anything computable by any reasonable procedure can be computed by a Turing machine.
2. Given a program and an input, decide whether it stops. A program that did this could be fed a program built to do the opposite of whatever it predicts about itself, so any answer it gives is wrong: contradiction.
3. If the program halts, running it eventually shows that; if it does not, no finite run proves it. A timeout is a practical stand-in: it gives up with "unknown" after a step or time limit.
4. P: problems solvable in polynomial time. NP: problems whose yes-answers can be checked in polynomial time. P is contained in NP; whether they are equal is the open P versus NP question.
5. A short proof of a "yes" answer that can be checked quickly; for subset sum it is the list of chosen numbers, whose sum you simply add up.
6. That if you can solve B you can solve A (translate A's inputs into B's), so B is at least as hard as A; used to prove new problems hard by reducing a known hard problem to them.
7. NP-hard: every problem in NP reduces to it. NP-complete: it is NP-hard and also in NP.
8. Any three of: limit the input size or use pruned exponential search; exploit a special case; use an approximation with a guarantee; use a heuristic; use a SAT, constraint or integer-programming solver.

</details>

[Back to Complexity](../README.md)
