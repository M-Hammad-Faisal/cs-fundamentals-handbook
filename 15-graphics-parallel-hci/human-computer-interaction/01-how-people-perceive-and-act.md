# How People Perceive, Remember And Act

**Prerequisites:** basic Python; no maths beyond logarithms ([maths for computer science](../../00-foundations/math-for-cs/README.md)). **You will learn:** what limits perception and memory mean for design, what **mental models**, **affordances** and **feedback** are, and how to use **Fitts's law** and **Hick's law** without overstating them.

## 1. In plain words

A program has two halves: what the computer does, and what the person thinks it does. **Human-computer interaction (HCI)** studies the space between them. A person has limited attention, a short memory, imperfect eyes and hands, and expectations formed by years of using other things. Good design works with those limits.

Think of a door. A flat metal plate says "push". A handle says "pull". If a handle must be pushed, people get it wrong every day, and they blame themselves.

## 2. Perception

People do not read a screen pixel by pixel. They see groups first. The **Gestalt principles** describe how.

| Principle | We group things that are | Use in design |
|-----------|-------------------------|---------------|
| Proximity | close together | put a label next to its field |
| Similarity | alike in shape or colour | style all links the same way |
| Common region | inside one boundary | cards and panels |
| Continuity | along a line | aligned columns |
| Closure | nearly forming a shape | simple icons |

Proximity can be simulated. Here a gap of more than one unit starts a new group, which is how the eye reads spacing:

```python
def groups(positions, threshold):
    out = [[positions[0]]]
    for prev, cur in zip(positions, positions[1:]):
        if cur - prev > threshold:
            out.append([])
        out[-1].append(cur)
    return out

print(groups([0, 1, 2, 6, 7, 8, 12, 13, 14], 1))
# [[0, 1, 2], [6, 7, 8], [12, 13, 14]]
print(groups([0, 2, 4, 6, 8, 10], 3))
# [[0, 2, 4, 6, 8, 10]]
```

Even spacing gives one undifferentiated block. Unequal spacing creates structure without any lines.

Other practical points:

- **Change blindness:** people often miss a change that happens away from where they are looking.
- **Colour** must not be the only signal. Some people cannot distinguish certain hues, so add text, shape or position. Check current accessibility guidance.
- **Scanning:** people usually look for words that match their goal and skip the rest.

## 3. Memory and attention

**Working memory** holds what you are using right now, and it is small. Miller's 1956 paper is famous for "seven, plus or minus two", but later work, such as Cowan's, argues for about four chunks when rehearsal is prevented. Neither number is a rule for how many menu items you may have: items on screen do not have to be remembered.

A **chunk** is a meaningful unit. Grouping turns many items into a few:

```python
def chunk(text, size):
    return " ".join(text[i:i + size] for i in range(0, len(text), size))

digits = "4085551234"
print(chunk(digits, 1))
# 4 0 8 5 5 5 1 2 3 4
print(chunk(digits, 3))
# 408 555 123 4
```

Ten single digits become four chunks. This is why long account numbers are shown in groups, and why a field should accept spaces rather than reject them.

The key design rule is **recognition over recall**. Recognising an option in a list is much easier than remembering a command from nothing.

```python
import difflib

commands = ["commit", "checkout", "cherry-pick", "clone", "config"]

def suggest(typed):
    by_prefix = [c for c in commands if c.startswith(typed)]
    return by_prefix or difflib.get_close_matches(typed, commands, n=1)

print(suggest("ch"))
# ['checkout', 'cherry-pick']
print(suggest("comit"))
# ['commit']
```

Autocomplete and "did you mean" turn a recall task into a recognition task.

## 4. Mental models

A **mental model** is a person's own explanation of how something works. It does not have to be correct to be used. The designer has a model too, and the system has its real behaviour. Trouble starts where they differ.

Donald Norman describes two gaps:

- **Gulf of execution:** "I know what I want. How do I do it here?"
- **Gulf of evaluation:** "I did something. What happened?"

A classic mismatch: people who believe a thermostat is a valve turn it to maximum to heat a room faster. A simple thermostat only switches heating on or off, so this does not speed things up (some modern systems do vary their output, so check the one you have).

To find users' models, watch them, ask them to predict what will happen, and listen to the words they use.

## 5. Affordances, signifiers and mapping

| Term | Meaning | Example |
|------|---------|---------|
| **Affordance** | an action that is possible between this person and this object | a button can be pressed |
| **Signifier** | the visible clue that tells you so | a raised edge, an underline |
| **Mapping** | how controls relate to their effects | stove knobs laid out like the burners |
| **Constraint** | a limit that prevents wrong actions | a plug that fits one way |

The word affordance comes from the psychologist James Gibson; Norman brought it to design, and later added "signifier" because people were using one word for both. A flat piece of text that happens to be clickable has an affordance with no signifier, so people never discover it.

## 6. Feedback and response time

**Feedback** tells the person that the system heard them and what it did. Without it, people repeat the action, which can mean paying twice.

Widely quoted rules of thumb, popularised by Jakob Nielsen from older research:

| Delay | How it feels | What to show |
|-------|--------------|--------------|
| up to about 0.1 s | instant | just the result |
| up to about 1 s | flow is kept, delay noticed | usually nothing extra, or a small change |
| up to about 10 s | attention wanders | a progress indicator |
| longer | people turn to other tasks | progress, an estimate, a way to cancel |

```python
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
```

These are guides, not thresholds that human minds obey exactly. Acknowledge a click at once even if the work takes longer.

## 7. Fitts's law

**Fitts's law** (Paul Fitts, 1954) predicts how long it takes to move to a target. A common form, from MacKenzie, is:

`MT = a + b * log2(D / W + 1)`

- `D` is the distance to the target and `W` its width along the direction of movement.
- `log2(D / W + 1)` is the **index of difficulty**, in bits.
- `a` and `b` are constants **measured** for a particular device and group of people.

The constants below are made up for illustration only.

```python
import math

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
```

Doubling both distance and width leaves the difficulty unchanged (compare the last two rows). So: make frequent targets large and near, and keep dangerous ones apart from common ones. A menu at a screen edge is easy to hit, because the pointer stops there.

**Limits.** Fitts's law describes rapid, aimed, practised movement to a visible target. It does not cover finding the target, deciding what to do, or reading. It was first tested with one-dimensional movement; two-dimensional targets need care about which width to use. It does not automatically carry over to every input method, such as eye gaze or game controllers with acceleration.

## 8. Hick's law

**Hick's law** (from Hick and Hyman, early 1950s) says the time to choose among `n` equally likely options grows with the logarithm:

`RT = a + b * log2(n + 1)`

```python
def hick_ms(n, a=200, b=150):              # illustrative constants, not measured
    return a + b * math.log2(n + 1)

for n in (1, 3, 7, 15):
    print(n, round(hick_ms(n)))
# 1 350
# 3 500
# 7 650
# 15 800
```

For unequal probabilities, the law uses the **entropy** of the choice, so a menu where one item is picked most of the time is effectively easier.

```python
def entropy(probs):
    return -sum(p * math.log2(p) for p in probs if p > 0)

print(round(entropy([0.25] * 4), 2), round(entropy([0.85, 0.05, 0.05, 0.05]), 2))
# 2.0 0.85
```

**Limits.** It applies to simple, well practised choices with a clear stimulus. It does **not** mean "fewer options are always better". Searching an unfamiliar list is closer to reading item by item, which grows linearly with `n`. An alphabetical list of 30 countries can be quicker to use than three levels of clever categories.

```python
def linear_search_ms(n, per_item=250):     # illustrative constant
    return per_item * (n + 1) / 2

for n in (4, 16, 64):
    print(n, round(hick_ms(n)), round(linear_search_ms(n)))
# 4 548 625
# 16 813 2125
# 64 1103 8125
```

## 9. What changes in real systems

- Phones are used one-handed, in sunlight, while walking; design for the situation, not the desk.
- Keyboard, screen reader and switch users do not move a pointer, so Fitts's law says nothing about them. Order and labels matter instead.
- Experts and beginners differ. Offer shortcuts without making them necessary.
- Real targets need padding: the clickable area can be larger than the icon.

## 10. Common mistakes

- Citing "seven plus or minus two" to limit menu items.
- Using Fitts's or Hick's constants from another study as if they were yours.
- Hiding actions behind gestures with no signifier.
- Signalling errors with colour alone.
- Assuming users think about the system the way its builders do.

## 11. Two real-world examples (illustrative)

- **Payment button (illustrative).** A shop's button gives no response for several seconds, and some people press it again. Disabling it at once, showing "Processing", and making the server ignore duplicate requests fixes both the confusion and the double charge.
- **Phone contact list (illustrative).** Delete sits next to Call with the same size. Moving delete into a separate screen and keeping Call large and near the thumb reduces slips.

## 12. Practice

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

## 13. Check yourself

1. What is a chunk?
2. Why is recognition easier than recall?
3. What is a mental model?
4. What is the difference between an affordance and a signifier?
5. What do `D` and `W` mean in Fitts's law?
6. Name one thing Fitts's law does not predict.
7. When is Hick's law a poor guide?

<details>
<summary>Answers</summary>

1. A meaningful unit that working memory treats as one item.
2. The options are in front of you, so you only have to match rather than generate.
3. A person's own explanation of how something works.
4. An affordance is what can be done; a signifier is the clue that shows it.
5. Distance to the target and the target's width along the movement.
6. The time to find the target, read it or decide (any one).
7. For unfamiliar, long lists that must be searched item by item, or complex decisions.

</details>

[Back to Graphics, Parallel Computing And HCI](../README.md)
