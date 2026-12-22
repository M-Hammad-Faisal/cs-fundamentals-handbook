# Theory of Computation

Theory of computation asks what a machine can work out at all, how much memory that takes, and which problems are too expensive to solve exactly in practice.

## Detailed lessons

- [Automata, Regular Languages and Grammars: What Simple Machines Can Recognise](01-automata-languages-and-grammars.md): DFAs, NFAs, regular expressions, what finite memory cannot do, and recursive-descent parsing.
- [Turing Machines, Decidability and NP-Completeness: What Can and Cannot Be Computed](02-turing-machines-decidability-and-np.md): a Turing machine simulator, the halting problem, P and NP, reductions and coping with hard problems.

The rest of this page is the concept overview and quick reference.

## 1. Three questions

Imagine you are asked to build a tool. Before writing code, the theory lets you ask:

| Question | Name of the area | Possible answer |
|----------|------------------|-----------------|
| How much memory does this need? | **automata** and formal languages | a few states, a stack, or unlimited storage |
| Can any program do it at all? | **computability** | yes, or no program ever will |
| Can it be done quickly? | **complexity** | polynomial time, or only known exponential methods |

A **decision problem** is a question with a yes or no answer. A **language** is the set of inputs whose answer is yes. So "is this string a valid date format?" and "does this graph have a triangle?" are both languages, and solving them means recognising members.

## 2. Machines ordered by memory

Think of a doorman checking a queue.

| Machine | Doorman who... | Can check | Cannot check |
|---------|----------------|-----------|--------------|
| **Finite automaton** | remembers only which of a few moods he is in | "an even number of red hats" | "as many red hats as blue" (unbounded queue) |
| **Pushdown automaton** | also keeps a stack of tickets (reads only the top) | properly nested brackets | three counts all equal (`a^n b^n c^n`) |
| **Turing machine** | has an unlimited notebook he can read and rewrite | anything an algorithm can | the undecidable problems |

The first row is small but everywhere. This three-state machine tracks a traffic light:

```python
next_light = {"red": "green", "green": "amber", "amber": "red"}
state = "red"
history = []
for _ in range(5):
    history.append(state)
    state = next_light[state]
print(history)
# ['red', 'green', 'amber', 'red', 'green']
```

## 3. Regular languages and grammars

A **regular expression** and a **finite automaton** describe the same class of languages. They are good at flat patterns. Some programming-language regex engines add extras such as back-references that go beyond regular languages.

Nesting needs memory that grows with the input. A stack is enough:

```python
def matched(text):
    pairs = {")": "(", "]": "["}
    stack = []
    for ch in text:
        if ch in "([":
            stack.append(ch)
        elif ch in pairs:
            if not stack or stack.pop() != pairs[ch]:
                return False
    return not stack

print(matched("[(a)(b)]"), matched("[(])"), matched("(("))
# True False False
```

A **context-free grammar** states such nesting as recursive rules, for example `list -> "[" (item ("," item)*)? "]"` where an `item` may itself be a `list`. A **parser** turns the rules into code.

## 4. The Turing machine and the limits of computing

A **Turing machine** is a finite set of rules, a head and an unlimited tape. It is deliberately primitive, so that statements proved about it apply to every programming language. The **Church-Turing thesis** says it captures everything any step-by-step procedure can compute. It is a thesis, not a theorem, because "procedure" is an informal idea.

Some questions have no algorithm. The best known is the **halting problem**: does this program, on this input, ever stop? You can run it and wait, but a long wait never tells you it will run for ever. Here is a loop whose halting for **every** positive start is a well-known open question (the Collatz conjecture):

```python
def collatz_steps(n):
    steps = 0
    while n != 1:
        n = n // 2 if n % 2 == 0 else 3 * n + 1
        steps += 1
    return steps

print(collatz_steps(6), collatz_steps(27))
# 8 111
```

It is not proved undecidable; it shows that even a few lines can be hard to reason about. **Rice's theorem** widens the halting result: no program can correctly decide any non-trivial property of what arbitrary programs do. Real analysis tools therefore approximate.

## 5. Easy, hard and unknown

| Class | Plain meaning | Example |
|-------|---------------|---------|
| **P** | can be solved in polynomial time | is there a path between two nodes? |
| **NP** | a "yes" comes with a proof that can be checked in polynomial time | is there a subset adding to 30? |
| **NP-complete** | in NP, and every NP problem reduces to it | SAT, clique |
| **NP-hard** | at least that hard; need not be in NP | finding the shortest tour |
| **Undecidable** | no algorithm at all | halting |

Like a jigsaw: checking a finished one takes a glance, solving it takes far longer. Whether that gap is real for NP problems (**P versus NP**) is still open.

The difference in growth is what matters:

```python
for n in (10, 30, 50):
    print(n, n ** 3, 2 ** n)
# 10 1000 1024
# 30 27000 1073741824
# 50 125000 1125899906842624
```

A **reduction** rewrites one problem as another. To show your problem B is hard, rewrite a known hard problem A **as** B: if B were easy, A would be too.

## 6. Where you meet this in real systems

| Situation | Idea behind it |
|-----------|----------------|
| Input validation and tokenising source code | regular languages |
| Parsing JSON, SQL or program code | context-free grammars |
| Order, payment and connection statuses | finite state machines ([State pattern](../../04-oop/design-patterns/behavioral/state.md)) |
| Request timeouts and watchdogs | you cannot tell "slow" from "never" |
| Linters that give false alarms | undecidability forces approximation |
| Timetabling, packing, dependency resolution | NP-hard problems, solved with heuristics and solvers |

When a problem is NP-hard you still have choices: keep inputs small, prune the search, use a special case, approximate, or hand it to a solver.

## 7. Common mistakes

- Using a regular expression for nested data such as HTML or JSON.
- Reading NP as "not polynomial". It means checkable in polynomial time.
- Treating NP-hard as impossible. Many instances are easy.
- Confusing **undecidable** (no algorithm) with **intractable** (an algorithm that is too slow).
- Reducing in the wrong direction when arguing that a problem is hard.
- Saying a timeout proves a program loops for ever. It only says "unknown".

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What does a DFA remember? | Only which of a fixed number of states it is in, so it cannot count without bound. |
| What are regular languages? | Exactly the languages recognised by finite automata and described by regular expressions. |
| Why can a regex not match balanced brackets? | Nesting needs unbounded memory (a stack); a finite automaton cannot tell depth `i` from depth `j` once they share a state. (Some engines add recursion, which goes beyond true regular expressions.) |
| What does a context-free grammar add? | Recursive rules for nested structure; implemented by a pushdown automaton or a recursive-descent parser. |
| What is the Church-Turing thesis? | Anything computable by any reasonable procedure is computable by a Turing machine. |
| What does the halting problem say? | No program can decide, for every program and input, whether it eventually stops; so no tool can find all bugs. |
| What are P and NP? | P: solvable in polynomial time. NP: a yes-answer can be checked in polynomial time. Whether they are equal is open. |
| What is NP-complete? | In NP and at least as hard as every problem in NP; a fast algorithm for one would give one for all (SAT, clique, decision form of travelling salesman). |
| What does a reduction show? | If A reduces to B (efficiently), B is at least as hard as A. |
| What can you do with an NP-hard problem? | Limit size, prune, use special cases, approximate, or use heuristics and solvers. |

Back to the [part overview](../README.md).
