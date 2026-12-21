# Automata, Regular Languages and Grammars: What Simple Machines Can Recognise

**Prerequisites:** [Python fundamentals](../../00-foundations/python-fundamentals/README.md), [logic, sets and proofs](../../00-foundations/math-for-cs/README.md) and [Big-O](../big-o/README.md). No earlier theory is needed.

## 1. In plain words

**Theory of computation** asks two plain questions about programs: *what can a computer do at all*, and *what can it do efficiently*? This lesson builds the answer from the bottom with the weakest machines, which are still useful every day: the engine inside a regular expression, a tokenizer, a protocol state machine, a parser.

A **language**, in this subject, is just a **set of strings** over some alphabet (for example, all binary strings with an even number of 1s). A machine **recognises** a language if it says "accept" for exactly the strings in the set. The more memory a machine has, the more languages it can recognise:

| Machine | Memory | Recognises | Everyday example |
|---------|--------|------------|------------------|
| **Finite automaton** (DFA, NFA) | a fixed number of states | **regular** languages | regular expressions, lexers, traffic lights, protocol states |
| **Pushdown automaton** | states plus one stack | **context-free** languages | programming-language syntax, JSON, balanced brackets |
| **Turing machine** | states plus an unlimited tape | everything computable | any program ([next lesson](02-turing-machines-decidability-and-np.md)) |

## 2. Deterministic finite automata (DFA)

A **DFA** is a set of **states**, a start state, some **accepting** states, and a rule that says which state to move to for each input symbol. It reads the string left to right, one symbol at a time, remembers nothing except the current state, and accepts if it ends in an accepting state. A vending machine, a turnstile (locked/unlocked) and a login flow (anonymous, logged in, locked out) are all DFAs.

```python
import itertools
import re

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
print([even_ones.accepts(s) for s in ["", "0", "1", "11", "1011", "10101"]])
# [True, True, False, True, False, False]
```

Two states are enough to track the parity of the 1s however long the string is: a fixed amount of memory handles an unbounded input. Now a slightly harder language, "strings that end in `01`". The automaton remembers the last thing it saw: nothing useful yet (`s`), a trailing 0 (`z`), or a trailing `01` (`o`).

```python
ends_01 = DFA({("s", "0"): "z", ("s", "1"): "s", ("z", "0"): "z", ("z", "1"): "o", ("o", "0"): "z", ("o", "1"): "s"},
              "s", {"o"})

def all_strings(max_len, alphabet="01"):
    for n in range(max_len + 1):
        for chars in itertools.product(alphabet, repeat=n):
            yield "".join(chars)

print(all(ends_01.accepts(s) == bool(re.fullmatch(r"[01]*01", s)) for s in all_strings(10)))
# True
print(sum(1 for _ in all_strings(10)))
# 2047
```

The hand-built DFA agrees with the regular expression `[01]*01` on all 2,047 binary strings of length 0 to 10. That is not a coincidence, as section 4 explains. Exhaustively testing a small domain like this is a good habit whenever you implement something that has a simpler specification.

## 3. Nondeterminism and the subset construction

An **NFA** may have several possible next states for a symbol (or none). It accepts if **some** way of choosing leads to acceptance. Nondeterminism is a convenience for describing patterns: "the third symbol from the end is a 1" is easy to state ("guess that this is the third from last, then check that exactly two symbols follow").

You can simulate an NFA by tracking the **set** of states it could be in. That idea converts any NFA into an equivalent DFA whose states are *sets* of NFA states (the **subset construction**), so NFAs are no more powerful than DFAs, only more compact.

```python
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
print(nfa.accepts("0100"), nfa.accepts("0010"), len(to_dfa(nfa)))
# True False 8
print([(n, n + 1, len(to_dfa(third_from_end_is_one(n)))) for n in (1, 2, 3, 4, 5, 6)])
# [(1, 2, 2), (2, 3, 4), (3, 4, 8), (4, 5, 16), (5, 6, 32), (6, 7, 64)]
```

Each tuple is `(n, NFA states, DFA states)`. The NFA grows by one state per step but the equivalent DFA **doubles**: `2^n` states. For "the 30th symbol from the end is 1" the DFA would need over a billion states. This blow-up is real, and it explains a design choice you will meet in practice: regex engines either simulate the NFA directly (no blow-up, a little slower per character) or build DFA states lazily as needed.

## 4. Regular expressions are finite automata

A **regular expression** (concatenation, alternation `|`, repetition `*`) describes exactly the languages that DFAs and NFAs recognise: these are the **regular languages**. Compilers turn a pattern into an automaton, then run the text through it.

Two engineering consequences:

- **Matching with an automaton takes time proportional to the length of the text**, whatever the pattern (the DFA does one table lookup per character).
- Many popular engines (Python's `re`, Java, JavaScript, PCRE) are **backtracking** matchers: they try alternatives one after another and can take **exponential time** on nested repetitions such as `(a+)+$` applied to a long string of `a`s followed by `b`. That is the **ReDoS** attack covered in [web vulnerabilities](../../10-security/web-vulnerabilities/README.md). Engines based on automata (Go's `regexp`, RE2, Rust's `regex`) avoid it, at the price of not supporting a few features such as back-references.

## 5. What finite memory cannot do

Is "some `a`s followed by exactly the same number of `b`s" (`ab`, `aabb`, `aaabbb`, and so on) a regular language? No, and the reason is the **pigeonhole principle**. A DFA with `k` states reading `a`, `aa`, `aaa`, ... must reach the same state after two different counts `i < j ≤ k`, because there are more prefixes than states. From then on it cannot tell `a^i` from `a^j`, so whatever it does with `a^i b^i` it will do with `a^j b^i`, and one of them is wrong.

We can see this with a DFA that tries to count by having a state per count, up to 3:

```python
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
print(counter.accepts("aabb"), counter.accepts("aaabbb"), counter.accepts("aaaabbbb"))
# True True False
i, j = confusable_pair(counter, 4)
print(i, j, counter.accepts("a" * i + "b" * i), counter.accepts("a" * j + "b" * i))
# 3 4 True True
```

The machine handles up to three pairs and fails on `aaaabbbb` (four of each), as it must: a fixed number of states cannot count without bound. The second check shows the contradiction: `a^3 b^3` belongs to the language and is accepted, but `a^4 b^3` (not in the language) is **also** accepted because `a^3` and `a^4` ended in the same state. Giving the DFA more states only moves the failure further out. The same argument shows that **balanced parentheses** are not regular, which is why regular expressions cannot check nested structure, and why "parse HTML with a regex" is a famous trap.

## 6. Context-free grammars and parsers

To handle nesting a machine needs a **stack**. Balanced parentheses need just a counter, which is the simplest stack:

```python
def balanced(text):
    depth = 0
    for ch in text:
        depth += 1 if ch == "(" else -1
        if depth < 0:                                                # a ")" with nothing open
            return False
    return depth == 0

print([balanced(s) for s in ["(())()", "(()", ")(", ""]])
# [True, False, False, True]
```

The general tool is a **context-free grammar (CFG)**: rules that say how a symbol expands into others. Arithmetic expressions:

```
expr   -> term   (("+" | "-") term)*
term   -> factor (("*" | "/") factor)*
factor -> NUMBER | "(" expr ")"
```

The rule structure encodes **precedence**: `*` binds tighter than `+` because terms are built from factors but expressions from terms. A **recursive-descent parser** turns each rule into a function; recursion in the grammar becomes recursion in the code (the call stack is the pushdown automaton's stack).

```python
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

print(evaluate("2+3*(4-1)"), evaluate("(1+2)*(3+4)"), evaluate("10/4"))
# 11 21 2.5
for bad in ("2+", "(2+3", "2 3"):
    try:
        evaluate(bad)
    except SyntaxError as e:
        print(repr(bad), e)
# '2+' unexpected end of input
# '(2+3' expected )
# '2 3' unexpected 3
```

Note the two stages every language tool uses: a **tokenizer** (a regular-language job, done with a regex) turns text into tokens, then a **parser** (a context-free job) turns tokens into structure. The tiny interpreter in [Python internals](../../08-modern-python/internals/02-build-a-tiny-interpreter.md) builds the same pieces and goes on to execute the result. Real parser generators (ANTLR, PEG libraries, Python's own `ast` module) automate this from a grammar.

## 7. The Chomsky hierarchy

Each step up in memory recognises strictly more languages:

| Level | Language class | Machine | Example language | Used for |
|-------|---------------|---------|------------------|----------|
| 3 | Regular | Finite automaton | strings ending in `01`; valid identifiers | tokenizers, input validation, protocols |
| 2 | Context-free | Pushdown automaton | balanced brackets; `a^n b^n`; most programming-language syntax | parsers |
| 1 | Context-sensitive | Linear-bounded automaton | `a^n b^n c^n` | some natural-language and type-checking models |
| 0 | Recursively enumerable | Turing machine | halting behaviour of programs | everything a computer can compute |

Real languages are usually handled in layers: a regular tokenizer, a context-free grammar for structure, and then extra checks (types, "variable declared before use") that go beyond context-free.

## 8. Why engineers care

- **Choosing the right tool:** a regex for flat patterns, a parser for nesting. Never validate or parse nested formats (HTML, JSON, source code) with a regex.
- **State machines in design:** an order is `placed -> paid -> shipped -> delivered` (or cancelled). Writing the allowed transitions as a table (a DFA) makes illegal states impossible and every case testable. The [State pattern](../../04-oop/design-patterns/behavioral/state.md) is this idea in object form.
- **Understanding performance and security:** backtracking versus automaton regex engines is the difference between linear time and a denial-of-service bug.
- **Language tooling:** lexers, linters, formatters, compilers and template engines are all built from these pieces.

## 9. Common mistakes

- Using a regular expression to parse nested or recursive structure (HTML, JSON, arithmetic with brackets).
- Writing a regex with nested quantifiers such as `(a+)+` or `(a|aa)+` and running it on untrusted input in a backtracking engine.
- Forgetting a "dead" state: a DFA needs a defined move for every state and symbol (here `dead` absorbs invalid input).
- Describing a state machine in `if` statements scattered through the code instead of one explicit transition table.
- Confusing `re.match` (anchored at the start only) with `re.fullmatch` (the whole string) when using a regex as a recogniser.
- Assuming that more states always help: some languages need unbounded memory, so no finite automaton works.

## 10. Two real-world examples

**Example 1: The email regex.** A team validated email addresses with a 400-character regular expression copied from a forum. It rejected valid addresses with `+` in them, accepted some invalid ones, and one malformed input made the server spin at 100 percent CPU because of backtracking. The fix was to stop trying to define "valid" with a regex: check for one `@` and a non-empty part on each side, then send a confirmation email, which proves the address works. A recogniser for a language this irregular is the wrong tool; the real validation is the round trip.

**Example 2: A payment state machine.** A payments service tracked status in a free-text column and had bugs such as refunding an order that was never captured. Rewriting the flow as an explicit transition table (`authorised -> captured -> refunded`, `authorised -> voided`) with one function that rejected any move not in the table removed the whole class of bugs, and the table doubled as documentation and as the list of test cases.

## 11. Practice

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

## 12. Check yourself

1. What is a formal "language", and what does it mean for a machine to recognise one?
2. What can a DFA remember, and what is its limit?
3. What does an NFA allow that a DFA does not, and does it recognise more languages?
4. What is the relation between regular expressions and finite automata?
5. Why is `a^n b^n` not regular?
6. What does a context-free grammar add, and which tool implements it in code?
7. Name the four levels of the Chomsky hierarchy with their machines.
8. Why do backtracking regex engines allow denial-of-service attacks?

<details>
<summary>Answers</summary>

1. A set of strings over an alphabet; a machine recognises it if it accepts exactly the strings in the set and rejects all others.
2. Only which of a fixed, finite number of states it is in; so it cannot count without bound or remember arbitrarily long history.
3. Several possible next moves (a choice); it accepts if any path accepts. It recognises the same languages as a DFA, but may need exponentially fewer states.
4. They describe exactly the same class of languages (the regular languages); a regex can be compiled into an automaton and back.
5. A DFA with `k` states cannot tell `a^i` from `a^j` once two counts lead to the same state, so it cannot match the number of `b`s to the number of `a`s for large `n`.
6. Recursive rules, which allow nested structure; implemented with a pushdown automaton or, in code, a recursive-descent parser (the call stack is the stack).
7. Regular (finite automaton), context-free (pushdown automaton), context-sensitive (linear-bounded automaton), recursively enumerable (Turing machine).
8. They try alternatives one after another and, on patterns with nested repetition, the number of attempts can grow exponentially with the input length, so a short crafted string can use a lot of CPU time.

</details>

[Back to Complexity](../README.md)
