# Human-Computer Interaction: Exercises

These problems go with the [Human-Computer Interaction lesson](README.md). Try each one before opening its solution.

## Problems

### How People Perceive, Remember And Act

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import difflib
import math

def groups(positions, threshold):
    out = [[positions[0]]]
    for prev, cur in zip(positions, positions[1:]):
        if cur - prev > threshold:
            out.append([])
        out[-1].append(cur)
    return out

# [[0, 1, 2], [6, 7, 8], [12, 13, 14]]
# [[0, 2, 4, 6, 8, 10]]

def chunk(text, size):
    return " ".join(text[i:i + size] for i in range(0, len(text), size))

digits = "4085551234"
# 4 0 8 5 5 5 1 2 3 4
# 408 555 123 4

commands = ["commit", "checkout", "cherry-pick", "clone", "config"]

def suggest(typed):
    by_prefix = [c for c in commands if c.startswith(typed)]
    return by_prefix or difflib.get_close_matches(typed, commands, n=1)

# ['checkout', 'cherry-pick']
# ['commit']

def feedback_for(seconds):
    if seconds <= 0.1:
        return "result only"
    if seconds <= 1:
        return "subtle busy state"
    if seconds <= 10:
        return "progress indicator"
    return "progress, estimate and cancel"

for s in (0.05, 0.6, 4, 90):
    print(s, feedback_for(s))
# 0.05 result only
# 0.6 subtle busy state
# 4 progress indicator
# 90 progress, estimate and cancel

def index_of_difficulty(d, w):
    return math.log2(d / w + 1)

def fitts_ms(d, w, a=100, b=150):          # illustrative constants, not measured
    return a + b * index_of_difficulty(d, w)

for d, w in [(100, 100), (700, 100), (700, 20), (1400, 40)]:
    print(d, w, round(index_of_difficulty(d, w), 2), round(fitts_ms(d, w)))
# 100 100 1.0 250
# 700 100 3.0 550
# 700 20 5.17 875
# 1400 40 5.17 875

def hick_ms(n, a=200, b=150):              # illustrative constants, not measured
    return a + b * math.log2(n + 1)

for n in (1, 3, 7, 15):
    print(n, round(hick_ms(n)))
# 1 350
# 3 500
# 7 650
# 15 800

def entropy(probs):
    return -sum(p * math.log2(p) for p in probs if p > 0)

# 2.0 0.85

def linear_search_ms(n, per_item=250):     # illustrative constant
    return per_item * (n + 1) / 2

for n in (4, 16, 64):
    print(n, round(hick_ms(n)), round(linear_search_ms(n)))
# 4 548 625
# 16 813 2125
# 64 1103 8125
```

</details>

1. Which Gestalt principle explains why a label far from its field is confusing?
2. Compute the index of difficulty for `D = 300`, `W = 100`.
3. With `a = 100` and `b = 150`, what is the predicted time for that target?
4. Using `log2(n + 1)`, how many bits for 31 equally likely choices?
5. A user clicks "Save" and nothing visibly changes. Which gulf is this, and what would you add?
6. Name an affordance with no signifier that you have met, and suggest a signifier.

<details>
<summary>Solutions</summary>

1. Proximity: distance suggests they are unrelated.
2. `log2(300 / 100 + 1) = log2(4) = 2` bits.
3. `100 + 150 * 2 = 400` ms (with these made-up constants).
4. `log2(32) = 5` bits.
5. The gulf of evaluation. Add visible confirmation, such as "Saved" with the time.
6. One example: swiping a list row to delete it. A small visible handle or an edit button shows that the action exists.

</details>

### Heuristics, Errors, Undo And The Design Process

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import random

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
# ['milk', 'tea']
# undid delete eggs ['milk', 'eggs', 'tea']
# redid delete eggs ['milk', 'tea']
history.undo()
add("jam")
# nothing to redo ['milk', 'eggs', 'tea', 'jam']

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
# ['report']
restore("photo")
# ['photo', 'report']
soft_delete("report", day=5)
purge(today=40)
# ['photo']

def chance_seen(p, n):
    return 1 - (1 - p) ** n

for p in (0.5, 0.3, 0.05):
    print(p, [round(chance_seen(p, n), 2) for n in (1, 3, 5, 10)])
# 0.5 [0.5, 0.88, 0.97, 1.0]
# 0.3 [0.3, 0.66, 0.83, 0.97]
# 0.05 [0.05, 0.14, 0.23, 0.4]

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

</details>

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
   ```python no-run
   print(round(chance_seen(0.2, 5), 2))
   # 0.67
   ```
6. Understand, specify, design, evaluate.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [How People Perceive, Remember And Act](01-how-people-perceive-and-act.md) · [Heuristics, Errors, Undo And The Design Process](02-heuristics-errors-and-the-design-process.md)
