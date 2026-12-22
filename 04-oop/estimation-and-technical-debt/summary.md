# Estimation, Prioritisation and Technical Debt: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is the cone of uncertainty? | The plausible range of the final effort is widest at the start and narrows as you decide and build, so early estimates must be wide. |
| Why are single estimates usually too low? | Durations are right-skewed and people picture the smooth path (planning fallacy); a "typical" estimate is met about half the time. |
| Story points vs time? | Points are a relative size, valid within one team; forecasts use the team's own throughput history. |
| How does a Monte Carlo forecast work? | Replay randomly drawn past sprints until the backlog is empty, repeat thousands of times, read percentiles. |
| Why is backlog / average speed only a 50% date? | The average describes the middle, so about half of real futures take longer. |
| PERT mean and standard deviation? | Mean (O + 4M + P) / 6; standard deviation (P - O) / 6; never add up the optimistic or most-likely values. |
| What is WSJF? | Order by cost of delay divided by duration; optimal for one worker with independent items. |
| MoSCoW vs RICE? | MoSCoW buckets items for a fixed deadline; RICE scores reach x impact x confidence / effort. |
| What are principal, interest and payback in technical debt? | Principal is the work skipped, interest the extra cost per sprint, payback is principal divided by interest. |
| When is a shortcut worth it? | When delivering sooner is worth more than the interest over the code's lifetime, and a repayment plan exists. |

## Pitfalls

- Treating an estimate as a commitment, or a single average as a forecast.
- Summing optimistic task estimates and expecting the total to hold.
- Forecasting from a stale or very short throughput history.
- Ordering work first-come first-served instead of by cost of delay.
- Taking on debt with no repayment plan, or never telling stakeholders what it costs.

## Self-check

- **What is the cone of uncertainty and what does it say about early estimates?** The plausible range of the final effort is very wide at the start and narrows as decisions are made and work is done; so an early estimate must be a wide range, and a single number from that stage is not trustworthy.
- **Why do single-number estimates of individual tasks tend to be too low?** Durations are right-skewed (they cannot drop below zero but can run very long), people estimate the smooth path (the planning fallacy), and a "typical" estimate is met only about half the time.
- **Why is the median of a task's duration lower than its mean, and why does that matter when adding tasks?** The long upper tail pulls the mean above the median. A plan built from the sum of typical durations ignores that every task's mean is higher, so the total is met only a minority of the time.
- **Why are story points relative, and why can they not be compared between teams?** Points are a relative size judged against a reference story, so they depend on the team's own scale and habits; the forecast is based on that team's own throughput in the same unit, so the unit cancels out, but a point from one team is not worth a point from another.
- **How does a Monte Carlo forecast from throughput work, and what does "80 percent confident by sprint N" mean?** It replays the team's real historical throughput by drawing random sprints with replacement until the backlog is empty, repeats this thousands of times, and reads percentiles from the distribution of sprint counts. "80 percent confident by sprint N" means 80 percent of the simulated futures finished by then.
- **Why is "40 items divided by 5 items per sprint is 8 sprints" only about a 50 percent forecast?** The average only describes the middle: about half of the real futures take longer than the figure computed from it, so it is a median-like answer, and the naive method gives no way to ask for a higher confidence.
- **What is the cost of delay, and why does dividing it by duration give a good ordering?** The cost of delay is what it costs per week not to have the item. Dividing by duration tells you how much delay cost you stop per week of work, and doing the highest ratio first minimises total waiting cost, because any neighbouring pair in the wrong order can be swapped to improve the total.
- **Why is WSJF optimal for a single worker when items can be done in any order, and what does the brute-force check show?** By the pairwise swap argument, sorting by cost of delay divided by duration cannot be improved by swapping neighbours. The brute force over all 720 orders found the same minimum (279) as WSJF, which is far below the first-come order (777).
- **How can dependencies make a plain greedy WSJF ordering wrong, and what is the fix?** A low-ratio item may unlock a high-ratio one, so greedy picks the wrong item first. The fix is to value the chain: treat the prerequisite and the item it unlocks as one bundle with the combined cost of delay and duration.
- **How do MoSCoW and RICE differ, and what is the purpose of the confidence term in RICE?** MoSCoW sorts into buckets for a fixed time box and needs only judgement; RICE gives a numeric score from reach, impact, confidence and effort. The confidence term discounts items whose inputs are guesses so that a wild claim does not outrank a well-understood one.
- **In the technical-debt model, what are principal and interest, and what does the crossover mean?** Principal is the proper work skipped; interest is the extra cost per sprint of living with it. The crossover is the sprint at which the cumulative output of the shortcut team falls below that of the clean team because the interest has overtaken the head start.
- **Why can the same shortcut be right for a prototype and wrong for a core module?** Interest accumulates over the lifetime of the code. A prototype or a launch-window feature may be gone before the debt comes due; a core module will pay the interest for years.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Estimating and Forecasting Under Uncertainty](01-estimating-and-forecasting.md) · [Prioritisation and Technical Debt](02-prioritisation-and-technical-debt.md)
