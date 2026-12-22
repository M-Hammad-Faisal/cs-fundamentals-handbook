# Usability Evaluation

Usability evaluation finds out whether real people can actually get things done with your design. It replaces "I think this is obvious" with something you watched or measured.

## Detailed lessons

- [Running usability tests](01-running-usability-tests.md): tasks, participants, think-aloud, heuristic evaluation, severity and how many users
- [Measuring usability](02-measuring-usability.md): success rates with confidence intervals, task times, the System Usability Scale, surveys and A/B tests

The rest of this page is the concept overview and quick reference.

## 1. The idea

A chef tastes the soup before serving it, and then watches whether guests finish it. You cannot taste your own interface fairly, because you already know where everything is. Someone else has to try it while you watch.

**Usability** is how effectively, efficiently and satisfyingly specific users reach specific goals in a specific context. This wording follows the idea in the ISO 9241-11 standard; check the current text for the formal definition.

| Aspect | Question | Typical measure |
|---|---|---|
| Effectiveness | Did they succeed? | task success rate, errors |
| Efficiency | How much effort did it take? | time on task, steps |
| Satisfaction | How did it feel? | questionnaire scores, comments |

## 2. Two kinds of purpose

| | Formative | Summative |
|---|---|---|
| Goal | find problems to fix | measure how good it is |
| When | early and often | at milestones or to compare |
| Sample | small, several rounds | larger |
| Output | list of problems with evidence | numbers with uncertainty |

## 3. The main methods

| Method | Who | Good for | Blind spot |
|---|---|---|---|
| Task-based testing | real or representative users | seeing where people fail | small samples, artificial setting |
| Think-aloud | participant narrates | learning *why* | talking can change speed |
| Heuristic evaluation | a few evaluators | cheap early pass | false alarms, misses domain problems |
| Questionnaire (SUS) | users after use | comparing over time | does not say what to fix |
| Survey | many people | opinions and self-reports | people misremember |
| Analytics | all users | what happens at scale | not why |
| A/B test | live traffic | which version performs better | needs volume; only compares what you built |

## 4. A good task

A task gives a goal and a reason, without using the words on the button.

| Weak | Better |
|---|---|
| "Click Settings and change the password." | "You think someone else knows your password. Make your account safe." |
| "Explore the site." | "Find out whether this shop can deliver by Friday." |

Decide before the session what counts as success.

## 5. Small samples need error bars

"4 out of 5 succeeded" is not "80% of users will succeed". A **confidence interval** shows the range of values compatible with the data.

```python
from statistics import NormalDist

def wilson(successes, n, confidence=0.95):
    z = NormalDist().inv_cdf(0.5 + confidence / 2)
    p = successes / n
    centre = (p + z * z / (2 * n)) / (1 + z * z / n)
    half = z * ((p * (1 - p) / n + z * z / (4 * n * n)) ** 0.5) / (1 + z * z / n)
    return centre - half, centre + half

for k, n in [(4, 5), (8, 10), (80, 100)]:
    low, high = wilson(k, n)
    print(f"{k}/{n}: {k / n:.0%}, 95% interval {low:.0%} to {high:.0%}")
# 4/5: 80%, 95% interval 38% to 96%
# 8/10: 80%, 95% interval 49% to 94%
# 80/100: 80%, 95% interval 71% to 87%
```

The same 80% means very different things at 5 and at 100 participants.

## 6. The System Usability Scale

SUS is a ten-statement questionnaire, each answered from 1 (strongly disagree) to 5 (strongly agree). Odd statements are positive and score `answer - 1`; even statements are negative and score `5 - answer`. The total times 2.5 gives 0 to 100.

```python
def sus(answers):
    return 2.5 * sum(a - 1 if i % 2 == 0 else 5 - a for i, a in enumerate(answers))

print(sus([4, 2, 4, 1, 5, 2, 4, 2, 4, 3]))
print(sus([3] * 10))
# 77.5
# 50.0
```

A SUS score is **not a percentage**. Compare it with your own earlier versions; published averages (often quoted as around 68) depend on the collection of studies behind them.

## 7. Ethics and care

Ask for informed consent, say what is recorded and how long it is kept, let people stop at any time, and make clear that the design is being tested, not them. Collect as little personal data as you can, and pay people fairly. Studies may need approval from an ethics body, depending on where you work.

### One round, start to finish

1. Pick one decision, for example "can new users send their first invoice?"
2. Write two or three tasks and a success rule for each.
3. Recruit a few people who resemble real users, and pilot the script once.
4. Observe without helping. Note what happens, not what you think it means.
5. The same day, group the notes into problems and rate their severity.
6. Fix the worst ones, then run the next round with new participants.

| Finding | Evidence | Severity | Next step |
|---|---|---|---|
| Send button is below the fold | some participants scrolled back and forth, one gave up | high | move it, then retest |
| "Net 30" not understood | two asked what it meant | medium | replace with a due date |

The rows above are illustrative.

Keep the task script and success rules with the findings, so that a later round can repeat them exactly and the two results can be compared fairly.

### Choosing a method

No design yet? Interview and observe. Have a sketch? Test it with a few people. Have a live product with plenty of traffic and two concrete options? Consider an A/B test.

## 8. Common mistakes

- Helping the participant the moment they hesitate.
- Writing tasks that contain the answer.
- Testing only colleagues who already know the product.
- Reporting percentages from five people without counts or intervals.
- Asking "would you use this?" and treating the answer as a forecast.
- Stopping an A/B test as soon as it looks significant.
- Collecting findings and never fixing or retesting.

## 9. Where it appears in real systems

Product teams run short rounds of testing between releases, support tickets and session analytics point to where to look, questionnaires track satisfaction across versions, and large services run A/B tests continuously. In regulated areas such as medical devices, documented usability work may be required; check the rules that apply.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What does usability cover? | effectiveness, efficiency, satisfaction, for given users, goals and context |
| Formative or summative? | formative finds problems; summative measures |
| What is think-aloud? | the participant says their thoughts while doing the task |
| What is heuristic evaluation? | experts inspect against principles and rate severity |
| How many users? | a handful per round per user group finds many common problems, never all |
| Interval for success rate? | Wilson or adjusted Wald, always with the raw counts |
| How is SUS scored? | odd: answer-1; even: 5-answer; sum times 2.5 |
| Is SUS a percentage? | no |
| When to A/B test? | enough traffic, one clear metric, sample size fixed in advance |
| What beats a single number? | the observed problem, its severity and a retest |

## Sources

- [NIST glossary: usability](https://csrc.nist.gov/glossary/term/usability): the ISO 9241-11 definition
- [NN/g: thinking aloud](https://www.nngroup.com/articles/thinking-aloud-the-1-usability-tool/): the think-aloud method
- [Think aloud protocol](https://en.wikipedia.org/wiki/Think_aloud_protocol): concurrent and retrospective forms
- [NN/g: ten usability heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/): Nielsen's list
- [NN/g: severity ratings](https://www.nngroup.com/articles/how-to-rate-the-severity-of-usability-problems/): the 0 to 4 scale
- [Cognitive walkthrough](https://en.wikipedia.org/wiki/Cognitive_walkthrough): the method
- [NN/g: why you only need to test with 5 users](https://www.nngroup.com/articles/why-you-only-need-to-test-with-5-users/): the 31 per cent model
- [Latin square](https://en.wikipedia.org/wiki/Latin_square): rotating task order
- [Binomial proportion confidence interval](https://en.wikipedia.org/wiki/Binomial_proportion_confidence_interval): Wald and Wilson intervals
- [Agresti-Coull interval](https://en.wikipedia.org/wiki/Agresti%E2%80%93Coull_interval): the adjusted interval
- [Sauro and Lewis: average task times](https://doi.org/10.1145/1753326.1753679): skewed times and the geometric mean
- [Student's t-distribution](https://en.wikipedia.org/wiki/Student%27s_t-distribution): the t value used for 9 degrees of freedom
- [System usability scale](https://en.wikipedia.org/wiki/System_usability_scale): John Brooke and the scoring formula
- [NN/g: measuring perceived usability](https://www.nngroup.com/articles/measuring-perceived-usability/): the average near 68 and why it is not a percentage
- [Fisher's exact test](https://en.wikipedia.org/wiki/Fisher%27s_exact_test): small-sample comparison
- [Microsoft: diagnosing sample ratio mismatch](https://www.microsoft.com/en-us/research/group/experimentation-platform-exp/articles/diagnosing-sample-ratio-mismatch-in-a-b-testing/): traffic split checks

Back to the [part overview](../README.md).
