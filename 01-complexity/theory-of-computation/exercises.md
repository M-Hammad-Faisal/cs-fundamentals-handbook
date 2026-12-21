# Theory of Computation: Exercises

These problems go with the [Theory of Computation lesson](README.md). Try each one before opening its solution.

<details>
<summary>Setup code the solutions use (copied from the lessons)</summary>

```python
import itertools
import re
import random

class DFA:
    def __init__(self, transitions, start, accepting):
        self.transitions, self.start, self.accepting = transitions, start, accepting

    def run(self, text):
        state = self.start
        for ch in text:
            state = self.transitions[(state, ch)]                    # exactly one next state: deterministic
        return state

    def accepts(self, text):
        return self.run(text) in self.accepting

# binary strings with an even number of 1s: remember only "even so far" or "odd so far"
even_ones = DFA({("even", "0"): "even", ("even", "1"): "odd", ("odd", "0"): "odd", ("odd", "1"): "even"},
                "even", {"even"})
# [True, True, False, True, False, False]

ends_01 = DFA({("s", "0"): "z", ("s", "1"): "s", ("z", "0"): "z", ("z", "1"): "o", ("o", "0"): "z", ("o", "1"): "s"},
              "s", {"o"})

def all_strings(max_len, alphabet="01"):
    for n in range(max_len + 1):
        for chars in itertools.product(alphabet, repeat=n):
            yield "".join(chars)

# True
# 2047

class NFA:
    def __init__(self, transitions, start, accepting):
        self.transitions, self.start, self.accepting = transitions, start, accepting

    def step(self, states, ch):                                      # all the places we could be after reading ch
        return frozenset(t for s in states for t in self.transitions.get((s, ch), ()))

    def accepts(self, text):
        states = frozenset({self.start})
        for ch in text:
            states = self.step(states, ch)
        return bool(states & self.accepting)

def third_from_end_is_one(n):                                        # "the n-th symbol from the end is 1"
    t = {(0, "0"): {0}, (0, "1"): {0, 1}}                            # in state 0 we may guess "this 1 is the one"
    for i in range(1, n):
        t[(i, "0")] = {i + 1}
        t[(i, "1")] = {i + 1}
    return NFA(t, 0, {n})

def to_dfa(nfa, alphabet="01"):
    start = frozenset({nfa.start})
    seen, todo = {start}, [start]
    while todo:
        current = todo.pop()
        for ch in alphabet:
            nxt = nfa.step(current, ch)
            if nxt not in seen:
                seen.add(nxt)
                todo.append(nxt)
    return seen                                                      # the reachable DFA states

nfa = third_from_end_is_one(3)
# True False 8
# [(1, 2, 2), (2, 3, 4), (3, 4, 8), (4, 5, 16), (5, 6, 32), (6, 7, 64)]

def confusable_pair(dfa, limit):
    seen = {}
    for i in range(limit + 2):
        state = dfa.run("a" * i)
        if state in seen:
            return seen[state], i                                    # two different counts ended in the same state
        seen[state] = i

counter = DFA({**{(k, "a"): min(k + 1, 3) for k in range(4)},        # count up to 3, then stay at 3
               **{(k, "b"): max(k - 1, 0) if k else "dead" for k in range(4)},
               **{("dead", "a"): "dead", ("dead", "b"): "dead"}}, 0, {0})
# True True False
i, j = confusable_pair(counter, 4)
# 3 4 True True

def balanced(text):
    depth = 0
    for ch in text:
        depth += 1 if ch == "(" else -1
        if depth < 0:                                                # a ")" with nothing open
            return False
    return depth == 0

# [True, False, False, True]

def tokenize(text):
    return re.findall(r"\d+|[-+*/()]", text)

def parse_expr(tokens, pos=0):
    value, pos = parse_term(tokens, pos)
    while pos < len(tokens) and tokens[pos] in "+-":
        op = tokens[pos]
        rhs, pos = parse_term(tokens, pos + 1)
        value = value + rhs if op == "+" else value - rhs
    return value, pos

def parse_term(tokens, pos):
    value, pos = parse_factor(tokens, pos)
    while pos < len(tokens) and tokens[pos] in "*/":
        op = tokens[pos]
        rhs, pos = parse_factor(tokens, pos + 1)
        value = value * rhs if op == "*" else value / rhs
    return value, pos

def parse_factor(tokens, pos):
    if pos >= len(tokens):
        raise SyntaxError("unexpected end of input")
    if tokens[pos] == "(":
        value, pos = parse_expr(tokens, pos + 1)
        if pos >= len(tokens) or tokens[pos] != ")":
            raise SyntaxError("expected )")
        return value, pos + 1
    if not tokens[pos].isdigit():
        raise SyntaxError("unexpected " + tokens[pos])
    return int(tokens[pos]), pos + 1

def evaluate(text):
    tokens = tokenize(text)
    value, pos = parse_expr(tokens)
    if pos != len(tokens):
        raise SyntaxError("unexpected " + tokens[pos])
    return value

# 11 21 2.5
for bad in ("2+", "(2+3", "2 3"):
    try:
        evaluate(bad)
    except SyntaxError as e:
        print(repr(bad), e)
# '2+' unexpected end of input
# '(2+3' expected )
# '2 3' unexpected 3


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

def make_paradox(halts):
    def paradox(f):
        if halts(f, f):                                              # "f(f) stops" -> then loop forever
            while True:
                pass
        return "done"                                                # "f(f) runs forever" -> stop at once
    return paradox

pessimist = lambda f, x: False                                       # a (wrong) halting checker: "nothing ever halts"
p = make_paradox(pessimist)
# done

forever = {("start", "0"): ("start", "0", "R"), ("start", "_"): ("start", "_", "R")}      # walks right forever
# (None, 1000)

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
# (None, 8)
# [(10, 1024), (20, 1048576), (30, 1073741824), (40, 1099511627776), (60, 1152921504606846976)]

def subset_sum_verify(numbers, target, chosen):
    return sum(numbers[i] for i in chosen) == target

numbers = [3, 34, 4, 12, 5, 2]
# True False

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
# 30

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
# 2.0
```

</details>

## Problems

### Automata, Regular Languages and Grammars

1. Build a DFA for **binary strings that represent a number divisible by 3** (the empty string counts as 0). Hint: the state is the remainder so far; reading bit `b` changes remainder `r` to `(2*r + b) % 3`. Check it against Python on all strings up to length 10.
2. How many DFA states does the subset construction produce for "the 10th symbol from the end is 1"? What does that say about using NFAs?
3. Why can a regular expression not check that parentheses are balanced? Give the argument in two sentences.
4. Extend the expression parser to allow a **unary minus** (`-(2+3)*2`, `2*-3`).
5. Why can `(a+)+$` be dangerous in a backtracking regex engine but not in an automaton-based one?
6. Describe a **state machine** for a door that is locked, closed or open with the actions `unlock`, `lock`, `open` and `close`. Which moves are illegal?

<details>
<summary>Solutions</summary>

1. ```python
   mod3 = DFA({(r, b): (2 * r + int(b)) % 3 for r in range(3) for b in "01"}, 0, {0})
   print(all(mod3.accepts(s) == (s == "" or int(s, 2) % 3 == 0) for s in all_strings(10)))
   # True
   ```
   Three states are enough, because only the remainder matters, however long the number is.
2. ```python
   print(len(to_dfa(third_from_end_is_one(10))))
   # 1024
   ```
   The NFA has 11 states and the DFA has `2^10 = 1024`. NFAs can be exponentially more compact than the equivalent DFA, which is why tools simulate the NFA or build DFA states lazily.
3. A DFA has finitely many states, so after reading enough opening brackets two different depths must share a state and become indistinguishable, which breaks the count; balanced brackets need unbounded memory (a stack or counter), which a finite automaton does not have.
4. ```python
   def parse_factor(tokens, pos):
       if pos >= len(tokens):
           raise SyntaxError("unexpected end of input")
       if tokens[pos] == "-":                                       # factor -> "-" factor
           value, pos = parse_factor(tokens, pos + 1)
           return -value, pos
       if tokens[pos] == "(":
           value, pos = parse_expr(tokens, pos + 1)
           if pos >= len(tokens) or tokens[pos] != ")":
               raise SyntaxError("expected )")
           return value, pos + 1
       if not tokens[pos].isdigit():
           raise SyntaxError("unexpected " + tokens[pos])
       return int(tokens[pos]), pos + 1

   print(evaluate("-(2+3)*2"), evaluate("2*-3"))
   # -10 -6
   ```
   One extra rule in the grammar, one extra branch in the function.
5. A backtracking engine tries every way of splitting a run of `a`s between the inner and outer `+`, and when the final `$` fails (say the string ends in `b`) it tries all of them again: the number of ways doubles with every extra `a`, so time is exponential. An automaton engine keeps the set of possible states and does one step per character, so time is linear whatever the pattern.
6. States: `locked`, `closed`, `open`. Legal moves: `locked --unlock--> closed`, `closed --lock--> locked`, `closed --open--> open`, `open --close--> closed`. Illegal: opening a locked door, locking an open door, unlocking a door that is not locked. A transition table makes these impossible by construction: any pair not in the table is rejected.

</details>

### Turing Machines, Decidability and NP-Completeness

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

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Automata, Regular Languages and Grammars](01-automata-languages-and-grammars.md) · [Turing Machines, Decidability and NP-Completeness](02-turing-machines-decidability-and-np.md)
