# Human-Computer Interaction

Human-computer interaction (HCI) is about designing systems that people can understand and use. It combines what we know about human perception, memory and movement with a repeated cycle of building and testing.

## Detailed lessons

- [How people perceive, remember and act](01-how-people-perceive-and-act.md): grouping, memory, mental models, affordances, feedback, Fitts and Hick
- [Heuristics, errors, undo and the design process](02-heuristics-errors-and-the-design-process.md): Nielsen's heuristics, slips and mistakes, undo, iterative design

The rest of this page is the concept overview and quick reference.

## 1. Two views of one system

The builder knows the database, the states and the code. The person using it sees a screen and guesses. HCI works on the gap: can they work out what to do, and can they tell what happened?

Analogy: a well labelled lift. You know which button to press, and a light shows it was pressed.

## 2. What people bring

| Limit or habit | Design response |
|----------------|-----------------|
| Working memory is small | show options, do not make people remember |
| Eyes group by closeness and likeness | use spacing and consistent style |
| Attention is narrow | put feedback where they are looking |
| Hands are imprecise | large, well spaced targets |
| Expectations from other products | follow conventions |

People read spacing as structure before they read any words. This sketch groups items on a line by the gaps between them.

```python
def group_by_gap(positions, threshold=1):
    out = [[positions[0]]]
    for prev, cur in zip(positions, positions[1:]):
        if cur - prev > threshold:
            out.append([])
        out[-1].append(cur)
    return out

print(group_by_gap([0, 1, 5, 6, 7, 11]))
# [[0, 1], [5, 6, 7], [11]]
```

That is why a label belongs close to its own field and clearly further from the next one.

A useful pair of questions for any screen, from Donald Norman:

| Gap | The person asks | You answer with |
|-----|-----------------|-----------------|
| Gulf of execution | How do I do what I want? | visible, clearly labelled actions |
| Gulf of evaluation | Did it work? | status and feedback |

## 3. Mental models, affordances and feedback

A **mental model** is a person's idea of how something works. An **affordance** is an action that is possible; a **signifier** is the clue that shows it. **Feedback** confirms what happened.

```python
def press(state):
    if state == "idle":
        return "busy", "Saving..."
    return state, "Already saving, please wait"

state, message = press("idle")
print(state, "|", message)
# busy | Saving...
state, message = press(state)
print(state, "|", message)
# busy | Already saving, please wait
```

The second press is harmless and explained.

## 4. Two laws and their limits

**Fitts's law:** time to reach a target grows with `log2(D / W + 1)`, where `D` is distance and `W` width. Far, small targets are slow. It says nothing about finding or choosing the target.

**Hick's law:** time to choose among `n` equally likely options grows with `log2(n + 1)`. It suits simple, practised choices, not reading through an unfamiliar list.

```python
import math

print(round(math.log2(400 / 20 + 1), 2), round(math.log2(400 / 100 + 1), 2))
# 4.39 2.32
print([round(math.log2(n + 1), 2) for n in (3, 7, 15)])
# [2.0, 3.0, 4.0]
```

A wider target lowers the difficulty. Doubling the choices adds only about one bit. Real time constants must be measured.

## 5. Heuristics

Nielsen's ten rules of thumb include: show system status, use familiar language, offer undo, be consistent, prevent errors, prefer recognition to recall, support experts, keep it minimal, explain errors helpfully and provide help. They find many problems cheaply, but do not replace testing with people.

## 6. Errors and undo

- A **slip** is a right goal with a wrong action. A **mistake** is a wrong goal from a wrong understanding.
- Prevent what you can with constraints and forgiving input.
- Prefer **undo** to endless confirmation dialogs.

| Protection | Good when | Weakness |
|------------|-----------|----------|
| Constraint | wrong input can be blocked | cannot catch a valid but unwanted choice |
| Confirmation | the action is rare and irreversible | people click through it |
| Undo | the action can be reversed | needs the old state to be kept |

```python
stack, text = [], ""

for word in ("Hello", " world", " oops"):
    stack.append(text)
    text += word

text = stack.pop()
print(text)
# Hello world
```

## 7. The design process

Understand people and context, specify the problem, design rough solutions, evaluate with users, repeat. Starting with paper is cheap, and cheap things are easy to throw away.

## 8. Common mistakes

- "It is obvious to me, so it is obvious."
- Asking opinions instead of watching behaviour.
- Treating Miller's "seven plus or minus two" as a menu size rule.
- Using colour as the only signal.
- Testing only once, at the end.

## 9. Where you meet it

Command-line tools that suggest the right command, editors with undo, phone apps with large buttons near the thumb, forms that explain an error next to the field, and developer APIs, whose users are programmers with the same limits.

## 10. A five-minute check for any screen

1. Can a first-time user see what they can do?
2. After each action, is it clear what happened?
3. Can a wrong action be reversed?

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What is HCI? | The study and design of how people use computer systems |
| What is a mental model? | A person's own idea of how something works |
| Affordance or signifier? | What can be done, or the clue that shows it |
| Why feedback? | So people know the action was received and what happened |
| What does Fitts's law predict? | Time to move to a target from its distance and width |
| What does Hick's law predict? | Time to choose among options, roughly logarithmic |
| Slip or mistake? | Wrong action, or wrong goal or plan |
| Undo or confirm? | Undo where possible; confirm only for the irreversible |
| What is a heuristic evaluation? | Expert inspection against usability rules of thumb |
| What is the design loop? | Understand, specify, design, evaluate, repeat |

## Sources

- [Principles of grouping](https://en.wikipedia.org/wiki/Principles_of_grouping): Gestalt grouping principles
- [NN/g: common region](https://www.nngroup.com/articles/common-region/): the common region principle
- [NN/g: how users read on the web](https://www.nngroup.com/articles/how-users-read-on-the-web/): scanning
- [NN/g: confirmation dialogs](https://www.nngroup.com/articles/confirmation-dialog/): overused dialogs stop protecting
- [NN/g: change blindness](https://www.nngroup.com/articles/change-blindness-definition/): missed changes
- [The Magical Number Seven, Plus or Minus Two](https://en.wikipedia.org/wiki/The_Magical_Number_Seven,_Plus_or_Minus_Two): Miller's 1956 paper
- [Cowan, The magical number 4 in short-term memory](https://pubmed.ncbi.nlm.nih.gov/11515286/): about four chunks
- [Kempton, Two theories of home heat control](https://doi.org/10.1016/s0364-0213(86)80009-x): the valve theory of thermostats
- [NN/g: the two UX gulfs](https://www.nngroup.com/articles/two-ux-gulfs-evaluation-execution/): gulfs of execution and evaluation
- [Don Norman: Signifiers, not affordances](https://jnd.org/signifiers-not-affordances/): Gibson, affordances and signifiers
- [NN/g: response time limits](https://www.nngroup.com/articles/response-times-3-important-limits/): the 0.1, 1 and 10 second guides
- [MacKenzie: Fitts' law](https://www.yorku.ca/mack/hhci2018.html): the Shannon formulation and its history
- [Fitts's law](https://en.wikipedia.org/wiki/Fitts%27s_law): the 1954 paper and screen edges
- [Hick's law](https://en.wikipedia.org/wiki/Hick%27s_law): the formula, entropy form and limits for searching lists
- [NN/g: ten usability heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/): Nielsen's 1994 list
- [NN/g: how to conduct a heuristic evaluation](https://www.nngroup.com/articles/how-to-conduct-a-heuristic-evaluation/): independent review then merging
- [NN/g: preventing slips](https://www.nngroup.com/articles/slips/): slips and mistakes
- [NIST: human centred design](https://www.nist.gov/itl/iad/human-centered-technologies/human-factors-human-centered-design): ISO 9241-210 and its four activities
- [Design Council: the Double Diamond](https://www.designcouncil.org.uk/our-resources/the-double-diamond/): discover, define, develop, deliver
- [Deceptive patterns](https://en.wikipedia.org/wiki/Dark_pattern): dark patterns and their regulation

Back to the [part overview](../README.md).
