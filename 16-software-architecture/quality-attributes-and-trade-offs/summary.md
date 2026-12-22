# Quality Attributes and Trade-offs: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is a quality attribute? | A property describing how well the system works, not what it does |
| What makes it testable? | Stimulus, conditions and a numeric measure |
| Six scenario parts? | Source, stimulus, artefact, environment, response, measure |
| Availability of required parts? | Multiply them |
| Availability of redundant copies? | 1 minus the product of failure chances, if independent |
| 99.9% over 30 days? | About 43 minutes of downtime |
| Availability from repair times? | MTBF / (MTBF + MTTR) |
| What is a trade-off point? | A decision that helps one quality and harms another |
| Can a scoring matrix decide? | No: check gates, dominance and sensitivity to weights |

## Pitfalls

- Writing "highly available" with no number, window or measuring point.
- Multiplying redundant copies as if nothing is shared between them.
- Reporting the mean latency and ignoring the slowest requests.
- Adjusting weights until the favourite wins, then calling the result objective.
- Treating a difference of 0.1 between totals as meaningful.
- Letting a strong score hide a failed must-have.

## Self-check

- **Which part of a quality scenario is most often missing?** The response measure.
- **Why is a percentile more useful than a mean for latency?** A few very slow requests barely move the mean, or move it without saying how many people suffered.
- **How much downtime does 99.9% allow in 30 days?** 43.2 minutes.
- **Do availabilities in series make the result better or worse than the weakest part?** Worse (or at best equal): every required part can only subtract.
- **What assumption lies under the parallel formula?** The copies fail independently.
- **Name two ways to raise MTBF / (MTBF + MTTR).** Fail less often (raise MTBF) or recover faster (lower MTTR).
- **What is the difference between a gate and a weighted criterion?** A gate is pass or fail; a criterion can be outweighed by others.
- **What does a sensitivity analysis tell you?** Whether the winner survives reasonable changes to weights or scores.
- **What does it mean for one option to dominate another?** It is no worse on every criterion and better on at least one.
- **What is rank reversal?** Adding or removing an option changes the order of the others.
- **Why are 1-to-5 scores risky to add up?** They give order only; the size of the gaps is an assumption.
- **What is a trade-off point?** A decision that helps one quality and harms another.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Quality scenarios and availability arithmetic](01-scenarios-and-availability.md) · [Trade-off analysis and the limits of scoring](02-trade-off-scoring.md)
