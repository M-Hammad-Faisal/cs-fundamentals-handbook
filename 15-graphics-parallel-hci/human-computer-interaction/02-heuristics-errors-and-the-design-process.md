# Heuristics, Errors, Undo And The Design Process

**Prerequisites:** [how people perceive and act](01-how-people-perceive-and-act.md). **You will learn:** Nielsen's ten usability heuristics, how to tell **slips** from **mistakes**, how to build **undo**, and how a **human-centred design process** loops.

## 1. In plain words

Nobody gets a design right first time. You make a guess, try it on people, see where they stumble and change it. Heuristics are a checklist for catching obvious problems early. Error handling and undo accept that people will slip.

Analogy: a cook tastes the soup while cooking, not only after serving it.

## 2. Nielsen's ten heuristics

Jakob Nielsen's list (1994 version) is a widely used set of rules of thumb.

| No. | Heuristic | In a sentence |
|-----|-----------|---------------|
| 1 | Visibility of system status | show what is going on |
| 2 | Match between system and the real world | use the users' words |
| 3 | User control and freedom | offer a way out, and undo |
| 4 | Consistency and standards | same thing, same name, same place |
| 5 | Error prevention | stop problems before they happen |
| 6 | Recognition rather than recall | show options |
| 7 | Flexibility and efficiency of use | shortcuts for experts |
| 8 | Aesthetic and minimalist design | remove what does not help |
| 9 | Help users recognise, diagnose and recover from errors | plain message and a next step |
| 10 | Help and documentation | searchable, task based |

In a **heuristic evaluation**, a few reviewers inspect the interface separately, note problems against this list, rate severity, then merge. It is quick and cheap, but it is not a substitute for watching real users: experts can miss problems and also report ones that do not bother anyone.

```python
findings = [
    ("no progress bar on upload", 1, 3),
    ("delete has no undo", 3, 4),
    ("icon has no label", 6, 2),
    ("error says 'code 17'", 9, 3),
    ("inconsistent button names", 4, 2),
]

for text, heuristic, severity in sorted(findings, key=lambda f: (-f[2], f[1])):
    print(severity, f"H{heuristic}", text)
# 4 H3 delete has no undo
# 3 H1 no progress bar on upload
# 3 H9 error says 'code 17'
# 2 H4 inconsistent button names
# 2 H6 icon has no label
```

Severity here is a team's own 1 to 4 scale. Agree what the numbers mean before rating.

## 3. Slips and mistakes

Human error research (Norman, Reason) separates two kinds:

| Kind | What happened | Example | Better defence |
|------|---------------|---------|----------------|
| **Slip** | right goal, wrong action | tapped Delete when aiming for Reply | spacing, confirmation of the unusual, undo |
| **Mistake** | wrong goal, from a wrong understanding | deleted the only copy, believing it was synced | clearer status, preview of consequences |

"The user made an error" is usually the start of the investigation, not the end of it.

## 4. Preventing errors

**Constraints** make wrong input impossible or harmless. **Forgiving input** accepts reasonable variations and normalises them.

```python
def parse_quantity(text):
    cleaned = text.strip().replace(",", "")
    if not cleaned.isdigit():
        return None, "Enter a whole number, for example 3."
    n = int(cleaned)
    if not 1 <= n <= 1000:
        return None, "Enter a number from 1 to 1,000."
    return n, None

for raw in (" 12 ", "1,000", "0", "twelve", "-4"):
    print(repr(raw), parse_quantity(raw))
# ' 12 ' (12, None)
# '1,000' (1000, None)
# '0' (None, 'Enter a number from 1 to 1,000.')
# 'twelve' (None, 'Enter a whole number, for example 3.')
# '-4' (None, 'Enter a whole number, for example 3.')
```

A good error message says what went wrong, in plain words, next to the field, and what to do next. Keep what the person typed, and do not blame them.

## 5. Undo

**Confirmation dialogs** are easy to add, but people learn to click OK without reading. **Undo** lets them act quickly and repair afterwards. Use confirmation for the few actions that truly cannot be undone.

One simple design stores, for each action, how to reverse it:

```python
class History:
    def __init__(self):
        self.done, self.undone = [], []

    def do(self, do_fn, undo_fn, label):
        do_fn()
        self.done.append((do_fn, undo_fn, label))
        self.undone.clear()                     # a new action discards the redo list

    def undo(self):
        if not self.done:
            return "nothing to undo"
        do_fn, undo_fn, label = self.done.pop()
        undo_fn()
        self.undone.append((do_fn, undo_fn, label))
        return "undid " + label

    def redo(self):
        if not self.undone:
            return "nothing to redo"
        do_fn, undo_fn, label = self.undone.pop()
        do_fn()
        self.done.append((do_fn, undo_fn, label))
        return "redid " + label

notes, history = [], History()

def add(note):
    history.do(lambda: notes.append(note), lambda: notes.pop(), "add " + note)

def delete(i):
    removed = notes[i]
    history.do(lambda: notes.pop(i), lambda: notes.insert(i, removed), "delete " + removed)

add("milk"); add("eggs"); add("tea")
delete(1)
print(notes)
# ['milk', 'tea']
print(history.undo(), notes)
# undid delete eggs ['milk', 'eggs', 'tea']
print(history.redo(), notes)
# redid delete eggs ['milk', 'tea']
history.undo()
add("jam")
print(history.redo(), notes)
# nothing to redo ['milk', 'eggs', 'tea', 'jam']
```

The undo of a delete must remember **both** the item and its position. Note the last line: after a new action, redo is cleared, which is the common behaviour in editors.

An alternative is **soft delete**: mark the item as deleted and remove it later.

```python
items = {"report": None, "photo": None}      # value: day deleted, or None

def soft_delete(name, day):
    items[name] = day

def restore(name):
    items[name] = None

def visible():
    return sorted(k for k, v in items.items() if v is None)

def purge(today, keep_days=30):
    for k in [k for k, v in items.items() if v is not None and today - v >= keep_days]:
        del items[k]

soft_delete("photo", day=1)
print(visible())
# ['report']
restore("photo")
print(visible())
# ['photo', 'report']
soft_delete("report", day=5)
purge(today=40)
print(sorted(items))
# ['photo']
```

Some actions, such as sending an email, cannot be reversed once they leave. A short delay with a cancel button gives a window before that happens.

## 6. The design process

**Human-centred design** (described in the ISO 9241-210 standard; check the current edition) repeats a loop:

1. **Understand** the people and the context: observe and interview.
2. **Specify** the problem and requirements.
3. **Design** solutions, starting rough: sketches, paper prototypes.
4. **Evaluate** with users, then go round again.

The UK Design Council's **double diamond** draws the same idea as two widenings and narrowings: discover and define the problem, then develop and deliver a solution.

**Fidelity** should match the question:

| Prototype | Good for | Weak at |
|-----------|----------|---------|
| Paper sketch | layout, flow, early ideas | timing, fine detail |
| Clickable mock-up | navigation and wording | real data and performance |
| Working build | real behaviour | costly to change |

Methods for learning about users include interviews, observation, surveys and analytics. What people say and what they do can differ, so watch the doing.

Small rounds of testing are useful because early rounds find the most common problems. A simple model says the chance that at least one of `n` testers meets a problem that affects a fraction `p` of users is `1 - (1 - p) ** n`.

```python
def chance_seen(p, n):
    return 1 - (1 - p) ** n

for p in (0.5, 0.3, 0.05):
    print(p, [round(chance_seen(p, n), 2) for n in (1, 3, 5, 10)])
# 0.5 [0.5, 0.88, 0.97, 1.0]
# 0.3 [0.3, 0.66, 0.83, 0.97]
# 0.05 [0.05, 0.14, 0.23, 0.4]
```

Five testers very likely reveal a common problem and probably miss a rare one. The model assumes testers are independent, similar to real users and always noticed by the observer, none of which is guaranteed.

A simulation shows the same idea across several problems:

```python
import random

problems = {"A": 0.6, "B": 0.3, "C": 0.1, "D": 0.05}

def run_round(testers, rng):
    return sorted(name for name, p in problems.items()
                  if any(rng.random() < p for _ in range(testers)))

rng = random.Random(3)
for i in range(4):
    print("round", i + 1, run_round(5, rng))
# round 1 ['A', 'B', 'C']
# round 2 ['A', 'B', 'D']
# round 3 ['A', 'C']
# round 4 ['A']
```

Each round finds a different set, and rare problems come and go. This is why testing is repeated after changes.

## 7. Ethics

Design influences behaviour. **Dark patterns** (also called deceptive design) trick people, for example by making cancellation much harder than signing up or by pre-ticking paid extras. Some are restricted by consumer or privacy law, which differs by country. Ask: would the user still agree if they saw clearly what was happening?

## 8. What changes in real systems

- Undo across several users is harder: someone else may have edited the item since. Systems then undo only your own change, or show a conflict.
- Platforms have their own conventions, so follow them unless you have a reason not to.
- Heuristics meet business limits; record the problems you chose not to fix.
- Include people with disabilities in research and testing from the start.

## 9. Common mistakes

- Designing for yourself and calling it intuitive.
- Asking "would you use this?" instead of watching someone try.
- Adding a confirmation dialog to everything.
- Error messages that show internal codes only.
- Treating a heuristic evaluation as proof that the design is good.

## 10. Two real-world examples (illustrative)

- **File manager (illustrative).** Moving files to a bin, with an "Undo" notice, replaced a dialog for every deletion. Permanent deletion still asks, naming how many files.
- **Booking form (illustrative).** A form rejected phone numbers with spaces and cleared all fields on error. Accepting spaces and keeping the input removed the most common complaint.

## 11. Practice

1. Which heuristic does a greyed-out "Pay" button with a short reason beside it mostly support?
2. A user types their password with caps lock on. Slip or mistake, and how would you help?
3. Rewrite "Error 422: invalid input" for a date field.
4. In `History`, why is `undone` cleared in `do`?
5. With `p = 0.2`, what is the chance that 5 testers see the problem at least once?
6. Name the four steps of the human-centred design loop.

<details>
<summary>Solutions</summary>

1. Visibility of system status (error prevention is also reasonable).
2. A slip. Show a caps lock warning beside the field.
3. For example: "Enter the date as day, month, year, such as 04/11/2027."
4. After a new change, the old redo steps may no longer apply to the current state.
5. `1 - 0.8^5`:
   ```python
   print(round(chance_seen(0.2, 5), 2))
   # 0.67
   ```
6. Understand, specify, design, evaluate.

</details>

## 12. Check yourself

1. What is a heuristic evaluation, and what can it not replace?
2. What distinguishes a slip from a mistake?
3. Why can confirmation dialogs be weak protection?
4. What must the undo of a delete remember?
5. What is a soft delete?
6. Why start with a rough prototype?
7. What is a dark pattern?

<details>
<summary>Answers</summary>

1. Reviewers checking an interface against rules of thumb; it cannot replace testing with real users.
2. A slip is a wrong action for a right goal; a mistake is a wrong goal or plan.
3. People learn to accept them without reading.
4. The removed item and where it was.
5. Marking an item as deleted while keeping it for a while, so it can be restored.
6. It is cheap to change, and people may feel freer to criticise it.
7. A design that tricks people into choices they would not otherwise make.

</details>

[Back to Graphics, Parallel Computing And HCI](../README.md)
