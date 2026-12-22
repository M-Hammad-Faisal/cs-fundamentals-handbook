# Running Usability Tests

**Prerequisites:** [strings, lists and dictionaries](../../00-foundations/python-fundamentals/04-strings-lists-dicts-sets.md), [counting and probability](../../00-foundations/math-for-cs/counting-and-probability.md) (for section 7).

## 1. In plain words

Give a friend a flat-pack shelf and the instructions, then stay quiet. Where they pause, turn a part over or sigh is where the instructions fail. A usability test does this with software: representative people attempt realistic tasks while you observe and take notes.

## 2. Plan the study

| Item | Question to answer |
|---|---|
| Goal | what decision will this inform? |
| Users | who really uses it? include disabled users and first-timers |
| Tasks | the few things that matter most |
| Success rule | what counts as done, partly done, failed |
| Measures | success, time, errors, comments |
| Setting | in person or remote; moderated or not |

Run a **pilot** with one person first. It reliably reveals a confusing task or a broken test account before it wastes a real session.

A **moderated** session has a facilitator who can ask follow-up questions. An **unmoderated** one is cheaper and larger, but you cannot probe, and unclear tasks go unnoticed.

## 3. Writing tasks

A task states a situation and a goal in the user's words, not the interface's.

```python
ui_words = {"checkout", "coupon", "apply", "settings", "submit"}

def giveaways(task):
    words = {w.strip(".,?!").lower() for w in task.split()}
    return sorted(words & ui_words)

for task in ["Apply the coupon at checkout.",
             "A friend sent you the code SPRING. Pay less for the mug you chose."]:
    print(giveaways(task))
# ['apply', 'checkout', 'coupon']
# []
```

The first task turns the test into a word search. The second leaves people to find the way.

Order matters: people learn during a session, so later tasks look easier. Rotate the order between participants. A **Latin square** puts each task in each position once.

```python
tasks = ["search", "compare", "pay", "return"]
for p in range(len(tasks)):
    print(f"P{p + 1}", tasks[p:] + tasks[:p])
# P1 ['search', 'compare', 'pay', 'return']
# P2 ['compare', 'pay', 'return', 'search']
# P3 ['pay', 'return', 'search', 'compare']
# P4 ['return', 'search', 'compare', 'pay']
```

This simple rotation balances positions, not which task follows which; a balanced Latin square handles that too.

## 4. Think-aloud

Ask participants to say what they are looking for, what they expect and what confuses them. Demonstrate once on something unrelated, such as finding a recipe.

| Say | Avoid |
|---|---|
| "What are you thinking now?" | "Did you see the blue button?" |
| "What did you expect to happen?" | "Was that easy?" |
| "What would you do if I were not here?" | "Good, that is right." |

**Concurrent** think-aloud happens during the task and shows reasoning as it unfolds, but it can change task time. **Retrospective** think-aloud happens afterwards, often with a recording, and relies on memory. If timing is a key measure, prefer quiet tasks and ask questions afterwards.

The facilitator's hardest job is silence. Once you help, record that the task was completed **with assistance**, not as a success.

## 5. Recording observations

Write what happened, not what you concluded. "Clicked the logo three times looking for the basket" is an observation; "the header is bad" is an interpretation.

```python
from collections import Counter

notes = [
    ("P1", "pay", "fail", "could not find coupon field"),
    ("P2", "pay", "assisted", "could not find coupon field"),
    ("P3", "pay", "success", ""),
    ("P4", "pay", "fail", "read delivery fee as discount"),
    ("P5", "pay", "success", "could not find coupon field"),
]
print(Counter(outcome for _, _, outcome, _ in notes).most_common())
problems = {}
for who, _, _, problem in notes:
    if problem:
        problems.setdefault(problem, set()).add(who)
for problem, people in sorted(problems.items(), key=lambda item: -len(item[1])):
    print(len(people), problem, sorted(people))
# [('fail', 2), ('success', 2), ('assisted', 1)]
# 3 could not find coupon field ['P1', 'P2', 'P5']
# 1 read delivery fee as discount ['P4']
```

P5 succeeded and still hit the problem, which is why success rate alone hides things.

## 6. Heuristic evaluation

A few evaluators inspect the design against known principles. A widely used list is Jakob Nielsen's ten heuristics:

| # | Heuristic | Example violation |
|---|---|---|
| 1 | Visibility of system status | no sign that an upload is running |
| 2 | Match between system and the real world | error codes instead of words |
| 3 | User control and freedom | no undo |
| 4 | Consistency and standards | "Delete" here, "Remove" there, same action |
| 5 | Error prevention | date field that accepts 31 February |
| 6 | Recognition rather than recall | must remember a code from another screen |
| 7 | Flexibility and efficiency of use | no shortcuts for frequent work |
| 8 | Aesthetic and minimalist design | important button lost among banners |
| 9 | Help users recognise, diagnose and recover from errors | "Something went wrong" |
| 10 | Help and documentation | no way to find instructions when needed |

Each evaluator works **alone first**, so they do not copy each other, then findings are merged and rated. A common severity scale runs 0 (not a problem) to 4 (catastrophe).

```python
from statistics import median

findings = {                          # problem: (heuristic, ratings from three evaluators)
    "no upload progress": (1, [3, 3, 2]),
    "no undo on delete": (3, [4, 3, 4]),
    "Delete vs Remove": (4, [1, 2, 1]),
    "vague error message": (9, [3, 2, 4]),
}
ranked = sorted(findings.items(), key=lambda kv: (-median(kv[1][1]), kv[0]))
for name, (heuristic, ratings) in ranked:
    print(f"severity {median(ratings)}  H{heuristic}  {name}")
# severity 4  H3  no undo on delete
# severity 3  H1  no upload progress
# severity 3  H9  vague error message
# severity 1  H4  Delete vs Remove
```

Heuristic evaluation is quick and needs no recruiting, but it predicts problems rather than showing them. Use it to clean up obvious issues, then test with users. A **cognitive walkthrough** is a related method: step through a task asking at each step whether a newcomer would know what to do and see that it worked.

## 7. How many participants?

A simple model: if each participant meets a given problem with probability `p`, independently, the chance that `n` participants reveal it at least once is `1 - (1 - p) ** n`.

```python
def found(p, n):
    return 1 - (1 - p) ** n

print("n   p=0.31  p=0.10")
for n in [1, 3, 5, 10, 20]:
    print(f"{n:<3} {found(0.31, n):6.0%}  {found(0.10, n):6.0%}")
# n   p=0.31  p=0.10
# 1      31%     10%
# 3      67%     27%
# 5      84%     41%
# 10     98%     65%
# 20    100%     88%
```

The often repeated "five users find most problems" comes from models like this with a value of p near 0.31. It is a rule of thumb for **finding** problems in one user group and one set of tasks, not for measuring success rates, and rare problems are easy to miss. (The 100% above is 99.9% rounded.) Several small rounds with fixes in between usually teach more than one large round.

A simulation shows the spread that the average hides.

```python
import random

rng = random.Random(7)
probabilities = [0.5, 0.3, 0.3, 0.15, 0.1, 0.05, 0.05, 0.02]

def study(n):
    return sum(any(rng.random() < p for _ in range(n)) for p in probabilities)

results = [study(5) for _ in range(1000)]
print(min(results), sum(results) / len(results), max(results))
print(round(sum(found(p, 5) for p in probabilities), 2))
# 1 4.168 8
# 4.15
```

On average five people reveal a little over 4 of the 8 problems, but one unlucky study saw only 1.

## 8. From findings to fixes

Prioritise by severity and frequency together, and do not let frequency bury a rare disaster.

```python
issues = [("coupon field hidden", 3, 3), ("typo in footer", 5, 1), ("card charged twice", 1, 4)]
for name, hits, severity in sorted(issues, key=lambda i: (-i[2], -i[1])):
    print(f"severity {severity}, seen by {hits}: {name}")
# severity 4, seen by 1: card charged twice
# severity 3, seen by 3: coupon field hidden
# severity 1, seen by 5: typo in footer
```

Report each problem with evidence (what happened, a short quote), why it matters and a suggested direction. Then retest: a fix can create a new problem.

## 9. What changes in real systems

- Recruiting can be the slowest part. Keep a panel and a screener (a short questionnaire that selects suitable people).
- Recordings hold personal data. Get consent, restrict access and delete on schedule.
- Remote sessions bring the participant's own device and settings, including assistive technology.
- Invite developers to watch: seeing someone struggle persuades more than a report.
- Support tickets and analytics suggest which tasks to test.

## 10. Common mistakes

- Asking leading questions.
- Defending the design during the session.
- Testing a task that nobody does in real life.
- Changing the prototype between participants without noting it.
- Treating participants' design suggestions as requirements; look for the underlying problem.
- Counting assisted completions as successes.

## 11. Two real-world examples (illustrative)

**Example 1: The invisible save.** A form saved automatically. Participants kept searching for a save button and re-entering data. A visible "Saved" status next to the field addressed the first heuristic.

**Example 2: Booking a room.** Heuristic evaluators flagged the colour scheme. User testing instead showed that people could not tell which time zone the slots used, a problem no evaluator had listed. The two methods find different things.

## 12. Practice

1. Rewrite "Use the filter to sort by price" as a goal.
2. With `p = 0.2`, how many participants are needed for at least a 90% chance of seeing a problem?
3. Classify: "she frowned and scrolled up twice" and "the menu is confusing".
4. Why should heuristic evaluators work alone first?
5. Write the participant orders for three tasks with simple rotation.
6. A participant asks "Should I click this?" What do you say?

<details>
<summary>Solutions</summary>

1. "You have 20 pounds. Find the cheapest kettle you could buy."
2. ```python
   n = 1
   while found(0.2, n) < 0.9:
       n += 1
   print(n, round(found(0.2, n), 3))
   # 11 0.914
   ```
3. The first is an observation; the second is an interpretation.
4. So one person's opinion does not narrow what the others notice.
5. ```python
   three = ["a", "b", "c"]
   print([three[i:] + three[:i] for i in range(3)])
   # [['a', 'b', 'c'], ['b', 'c', 'a'], ['c', 'a', 'b']]
   ```
6. "What would you do if I were not here?" Then stay quiet.

</details>

## 13. Check yourself

1. What is a task-based test?
2. Why run a pilot?
3. What is the drawback of concurrent think-aloud?
4. What does a severity rating express?
5. What does the formula `1 - (1 - p) ** n` assume?
6. Why is "five users" not enough to report a success percentage precisely?
7. Name one difference between heuristic evaluation and user testing.

<details>
<summary>Answers</summary>

1. Representative users attempt realistic tasks while being observed.
2. To catch unclear tasks and technical faults before real sessions.
3. Talking can change how long tasks take and sometimes how people act.
4. How serious the problem is for users.
5. Every participant has the same chance p of meeting the problem, independently.
6. The confidence interval is very wide at that size.
7. Inspection predicts problems from principles; testing observes real behaviour.

</details>

[Back to Graphics, Parallel Computing And HCI](../README.md)
