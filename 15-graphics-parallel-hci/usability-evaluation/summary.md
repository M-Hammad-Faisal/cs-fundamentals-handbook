# Usability Evaluation: One-Page Summary

## Key facts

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

## Pitfalls

- Asking leading questions.
- Defending the design during the session.
- Testing a task that nobody does in real life.
- Percentages without counts.
- Using the Wald interval on tiny samples.
- Averaging times that include abandoned tasks.

## Self-check

- **What is a task-based test?** Representative users attempt realistic tasks while being observed.
- **Why run a pilot?** To catch unclear tasks and technical faults before real sessions.
- **What is the drawback of concurrent think-aloud?** Talking can change how long tasks take and sometimes how people act.
- **What does a severity rating express?** How serious the problem is for users.
- **What does the formula `1 - (1 - p) ** n` assume?** Every participant has the same chance p of meeting the problem, independently.
- **Why is "five users" not enough to report a success percentage precisely?** The confidence interval is very wide at that size.
- **Why is the Wald interval poor for small samples?** It can give zero width or go outside 0 to 100%, and often covers the truth far less than promised.
- **What does a 95% confidence interval promise?** The method captures the true value in about 95% of repeated studies.
- **How are odd and even SUS items scored?** Odd: answer minus 1. Even: 5 minus answer. The sum is multiplied by 2.5.
- **Why might a large survey still be wrong?** The people who reply may differ from the people you care about.
- **When is Fisher's exact test useful?** For comparing success counts from small groups.
- **What is a sample ratio mismatch?** An observed traffic split that differs from the planned one by more than chance explains.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Running Usability Tests](01-running-usability-tests.md) · [Measuring Usability](02-measuring-usability.md)
