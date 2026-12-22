# Worked Problems

A worked problem shows the whole journey from a vague question to tested code, not only the final answer. These pages walk through classic interview problems the way a strong candidate thinks aloud.

## Detailed lessons

- [Ten worked interview problems](01-ten-worked-interview-problems.md): Two Sum, longest unique substring, merge intervals, valid parentheses, top K frequent, number of islands, course schedule, coin change, LRU cache, rotated-array search. Every solution is randomly tested against a brute-force or independent implementation.
- [Graphs, string DP and design-pattern rounds](02-graph-string-dp-and-design-rounds.md): word ladder (BFS), network delay (Dijkstra), cycle detection, edit distance, longest common subsequence, longest palindromic substring, and Strategy, Observer and State design rounds. The algorithm solutions are tested against independent slow solutions.

The rest of this page is the concept overview and quick reference.

## 1. The loop

`clarify -> example -> brute force -> bottleneck -> pattern -> code -> analyze -> test`

Think of a doctor: ask questions, examine, form a simple explanation, then treat and check the result. Jumping straight to treatment (code) is how the wrong problem gets solved.

| Step | Say out loud | Output of the step |
|------|--------------|--------------------|
| Clarify | "Can it be empty? Duplicates? Negatives?" | agreed rules |
| Example | "For this input I expect..." | one normal case and one edge case |
| Brute force | "The direct way is..." | a correct baseline and its cost |
| Bottleneck | "The repeated work is..." | the thing to remove |
| Pattern | "A window avoids rescanning..." | a plan the interviewer accepts |
| Code | name things, narrate choices | a solution |
| Analyze | "Time is..., space is..., because..." | justified costs |
| Test | trace the example, then edges | bugs found before they are pointed out |

## 2. One problem, start to finish

**Question:** "Given a list of daily temperatures, what is the largest rise from one day to a later day?"

**Clarify:** fewer than two days, or only falls, gives `0`. **Example:** `[12, 9, 15, 11, 18]` gives `9` (from 9 to 18).

**Brute force:** compare every earlier day with every later day, `O(n²)`.

```python
def rise_slow(temps):
    rises = (temps[j] - temps[i] for i in range(len(temps)) for j in range(i + 1, len(temps)))
    return max(rises, default=0)                                     # no pairs: 0

print(max(0, rise_slow([12, 9, 15, 11, 18])))
# 9
```

**Bottleneck:** for each later day we search again for the coldest earlier day. **Idea:** remember that minimum as we go.

```python
def rise(temps):
    lowest, best = float("inf"), 0
    for t in temps:
        lowest = min(lowest, t)
        best = max(best, t - lowest)
    return best

print(rise([12, 9, 15, 11, 18]), rise([]), rise([5]), rise([9, 7, 3]))
# 9 0 0 0
```

**Analyze:** one pass, `O(n)` time and `O(1)` space.

## 3. Test against the simple version

The brute force is now an answer key. Feed both functions many small random inputs:

```python
import random

rng = random.Random(7)
for trial in range(1000):
    temps = [rng.randint(-5, 5) for _ in range(rng.randint(0, 6))]
    assert rise(temps) == max(0, rise_slow(temps)), temps
print("1000 random tests passed")
# 1000 random tests passed
```

Small inputs with a narrow range of values produce many ties and edge cases. Passing is strong evidence, not a proof. For the proof, state the **invariant**: after each day, `best` is the largest rise ending at or before that day.

Note the `max(0, ...)` around the slow version: on `[9, 7, 3]` the raw maximum is negative, which is exactly why "what if it only falls?" belongs in the clarify step.

## 4. Reading the clue in the question

| Clue in the wording | Try first |
|---------------------|-----------|
| "have we seen", "pair that sums to" | hash map or set |
| "contiguous", "substring", "subarray" | sliding window or prefix sums |
| "sorted", or a yes/no property that flips once | binary search |
| "next greater", "matching brackets" | stack |
| "top k", "k-th" | heap (or counting) |
| "fewest steps" with equal costs / weighted costs | BFS / Dijkstra |
| "prerequisites", "order" | topological sort |
| "fewest", "count the ways", overlapping choices | dynamic programming |
| "all combinations" | backtracking |

A clue is a first guess, not a rule. Check it against your example. The [problem-solving patterns](../problem-solving-patterns/README.md) page gives the full catalogue.

Input size is a second clue. As a rough guide, `n` up to about 20 allows `2^n`, a few thousand allows `O(n²)`, and around a million needs `O(n)` or `O(n log n)`; Python is slower than compiled languages, so leave a margin.

## 5. Design rounds

Some questions ask for classes, not an algorithm ("design a vending machine"). The loop still applies: clarify the requirements, give the simplest design, then find what **changes often** and isolate it.

| What varies | Pattern to consider |
|-------------|---------------------|
| the calculation rule | Strategy |
| who needs to hear about an event | Observer |
| what is allowed in each stage | State |

Do not add a pattern that nothing calls for. For services and scale, see [system design basics](../system-design-basics/README.md).

## 6. When you get stuck

Being stuck is normal and is often part of what is being assessed. Work through these in order, aloud:

| Try | Why it helps |
|-----|--------------|
| Solve a smaller input by hand | your own shortcut often is the algorithm |
| Ask what you would precompute or remember | points to a hash map, prefix sums or a table |
| Sort the input and look again | order often exposes two pointers or a greedy rule |
| Think backwards from the answer | suggests dynamic programming or searching on the answer |
| Ask for a hint, saying what you have tried | shows how you collaborate |

If time is running out, finish the brute force cleanly and describe the better idea. Working code plus a clear plan says more than half of a clever solution.

## 7. How to practise

- Pick one problem and set a timer (30 to 45 minutes is a common round length, though formats vary).
- Speak every step, or write it as comments before the code.
- Solve it again a few days later without looking.
- Keep a short log: the clue you missed and the bug you made.

## 8. Common mistakes

- Coding before the rules are agreed.
- Skipping the brute force and then having nothing when the clever idea fails.
- Working in silence, so the interviewer cannot help.
- Stating a complexity without saying which loop causes it.
- Testing only the example from the question.
- Memorising solutions instead of the bottleneck each pattern removes.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What are the eight steps of the interview loop? | Clarify, example, brute force, bottleneck, pattern, code, analyze, test. |
| Why state the brute force first? | It is a correct baseline, shows you understand the problem, exposes the bottleneck to attack, and gives you a fallback and a tester. |
| Name the pattern for: (a) pair summing to a target, (b) longest substring with a property, (c) overlapping meetings, (d) ordering with dependencies, (e) fewest coins. | (a) hash map, (b) sliding window, (c) sort then sweep (or heap), (d) topological sort, (e) dynamic programming. |
| Why test against a brute force with random inputs? | It finds edge-case bugs automatically and gives strong evidence, though not proof, that the clever solution is correct. |
| What is the signal that a problem wants binary search even though the data is not sorted? | The data (or the answer space) is monotonic (a yes/no property flips once), such as "smallest capacity that works", or it splits into sorted halves, such as a rotated sorted array. |
| Which edge cases should you try by default? | Empty, one item, duplicates, all equal, negatives, already sorted or reversed, and very large. |
| BFS or Dijkstra? | BFS when every step costs the same; Dijkstra when costs differ and none is negative. |
| What should a design answer isolate? | The part that changes often: rules (Strategy), listeners (Observer) or stages (State). |

Back to the [interview playbook](../README.md).
