# Estimating and Forecasting Under Uncertainty

**Prerequisites:** [Engineering practice](../../00-career-path/engineering-practice.md) (the short section on honest estimates), [Statistics for programmers](../../00-foundations/math-for-cs/statistics-for-programmers.md) (mean, median, percentiles) and [Probability distributions and Bayes](../../00-foundations/math-for-cs/probability-distributions-and-bayes.md). All code is standard-library Python and runs offline. The random samplers are written by hand from `random.Random(seed).random()`, so every output below is reproducible.

## 1. In plain words

"When will it be done?" is the question every engineer dreads, because the honest answer is "it depends". An **estimate** is a prediction about the future with incomplete information. A good one is a **range with a confidence level** ("80 percent sure by the end of sprint 9"), not a single number that everyone will remember as a promise.

Think of planning a road trip. You know the distance, but not the traffic, the roadworks or how often you will stop for coffee. A good traveller says "between 6 and 8 hours, 7 is most likely", checks progress at every junction and re-plans. A software team can do the same, and this lesson shows how with numbers you can run:

- why early estimates must be wide (the **cone of uncertainty**),
- why people are systematically too optimistic (the **planning fallacy**) and why durations are skewed,
- how **story points** compare with time,
- how to forecast from your own history with a **Monte Carlo simulation**,
- how **three-point (PERT)** estimates work and why adding up the optimistic numbers fails,
- how **scope creep** moves a forecast, and how to check that your forecasts are calibrated.

## 2. The cone of uncertainty

At the start of a project you know little, so the honest range for the final effort is huge. As you decide requirements, design and build, the range narrows. The idea is old (often credited to Barry Boehm's work in the 1980s and popularised by Steve McConnell); the exact multipliers below are **illustrative**, not laws.

```python
import bisect
import math
import random
import statistics

cone = [("idea only", 0.25, 4.0), ("requirements agreed", 0.5, 2.0), ("design done", 0.8, 1.25), ("code nearly done", 0.9, 1.1)]
estimate = 40                                                       # the single-number estimate, in days
for stage, low, high in cone:
    print(f"{stage:<20} {estimate * low:>4.0f} to {estimate * high:>4.0f} days")
# idea only              10 to  160 days
# requirements agreed    20 to   80 days
# design done            32 to   50 days
# code nearly done       36 to   44 days
```

If someone asks "is it 40 days?" at the first stage, the honest answer is "somewhere between 10 and 160", and the question is not a fair one. The practical rules that follow are: quote **wide ranges early**, narrow them only when something has actually been learned, and spend the first weeks **reducing uncertainty** (prototype the risky part, talk to the user) rather than refining the number.

## 3. The planning fallacy and why durations are skewed

People predict how long their own task will take by imagining the smooth path and forgetting the interruptions, review rounds and surprises. Kahneman and Tversky named this the **planning fallacy** in the 1970s, and **Hofstadter's law** ("it always takes longer than you expect, even when you take into account Hofstadter's law") is the programmer's joke version.

There is also plain arithmetic. A task's duration cannot go below zero, but it can stretch a long way up, so durations are **right-skewed**. A convenient model for this shape is the **lognormal** distribution (the logarithm of the duration is bell-shaped). We build a sampler ourselves: the **Box-Muller** transform turns two uniform random numbers into one normal one, and exponentiating gives a lognormal duration.

```python
def normal(rng):                                                    # Box-Muller: two uniforms in, one standard normal out
    u1 = 1.0 - rng.random()                                         # in (0, 1], so the logarithm is defined
    u2 = rng.random()
    return math.sqrt(-2.0 * math.log(u1)) * math.cos(2.0 * math.pi * u2)

def lognormal(rng, median, sigma):
    return median * math.exp(sigma * normal(rng))

def percentile(sorted_values, p):
    return sorted_values[math.ceil(p / 100 * len(sorted_values)) - 1]

rng = random.Random(7)
actual = sorted(lognormal(rng, 3, 0.6) for _ in range(10_000))       # 10,000 runs of a "3 day" task
print(f"median {statistics.median(actual):.2f}, mean {statistics.fmean(actual):.2f}, 95th percentile {percentile(actual, 95):.2f}, longest {max(actual):.1f}")  # median 3.01, mean 3.61, 95th percentile 8.08, longest 32.7
print(f"finished within 3 days: {sum(a <= 3 for a in actual) / len(actual):.0%}; took more than double: {sum(a > 6 for a in actual) / len(actual):.0%}")  # finished within 3 days: 50%; took more than double: 12%
```

So a "3 day" estimate (the median) is a coin flip, the long tail drags the mean above it, and a noticeable share of runs take more than twice as long. Asking "how long will it take?" usually produces the typical case; planning needs a **higher percentile**. How much buffer you must add depends on how bad the tail is:

```python
for p in (50, 80, 90, 95):
    print(f"to be {p}% sure, quote {percentile(actual, p):.1f} days for a task whose typical duration is 3")
# to be 50% sure, quote 3.0 days for a task whose typical duration is 3
# to be 80% sure, quote 5.0 days for a task whose typical duration is 3
# to be 90% sure, quote 6.5 days for a task whose typical duration is 3
# to be 95% sure, quote 8.1 days for a task whose typical duration is 3
```

The same skew makes sums of tasks drift late. Eight independent tasks that each have a median of 3 days add up to a plan of 24 days, but the **sum** of eight skewed durations rarely lands there:

```python
rng = random.Random(21)
totals = sorted(sum(lognormal(rng, 3, 0.6) for _ in range(8)) for _ in range(10_000))
print(f"plan of 8 x 3 = 24 days: finished by then in {sum(t <= 24 for t in totals) / len(totals):.1%} of runs")  # plan of 8 x 3 = 24 days: finished by then in 25.5% of runs
print(f"median total {statistics.median(totals):.1f}, 80th percentile {percentile(totals, 80):.1f}, 95th {percentile(totals, 95):.1f}")  # median total 27.8, 80th percentile 33.7, 95th 40.4
```

Adding up typical cases gives a plan that is met only a minority of the time, because every task's mean sits above its median. This is the mathematical core of "everything always takes longer".

**Inside view versus outside view.** The cure Kahneman suggests is the **outside view**: instead of reasoning about this task's details, ask how long **similar tasks actually took** in the past (a *reference class*) and quote from that distribution.

```python
past_similar = [4, 6, 5, 9, 5, 7, 12, 6, 5, 8, 6, 15]               # actual days for the last twelve "add a report page" tasks
past_similar.sort()
print("typical:", statistics.median(past_similar), "| 80th percentile:", percentile(past_similar, 80), "| worst:", past_similar[-1])  # typical: 6.0 | 80th percentile: 9 | worst: 15
```

If your gut says "3 days" and your own history says "usually 6, sometimes 12", trust the history.

## 4. Story points, time and velocity

**Why not estimate in days?** A day figure invites comparison with the calendar and gets mistaken for a commitment. **Story points** are a *relative* size ("about twice that one") on a rough scale such as 1, 2, 3, 5, 8, 13, whose widening gaps reflect that big items are less certain. Estimating by comparison is more reliable than estimating in absolute units, a result familiar from psychology: people judge "heavier than" better than "weighs 2.3 kg".

```python
SCALE = [1, 2, 3, 5, 8, 13]

def snap(value):
    return min(SCALE, key=lambda s: (abs(s - value), s))             # nearest point on the scale, the smaller on a tie

reference = ("add a form field", 3)                                  # the team agrees: this is a 3
ratios = {"add a form field": 1.0, "password reset": 1.8, "export to CSV": 0.6, "payment integration": 4.2, "rewrite search": 8.0}
for name, ratio in ratios.items():
    print(f"{name:<20} about {ratio:>3}x the reference -> {snap(reference[1] * ratio)} points")
# add a form field     about 1.0x the reference -> 3 points
# password reset       about 1.8x the reference -> 5 points
# export to CSV        about 0.6x the reference -> 2 points
# payment integration  about 4.2x the reference -> 13 points
# rewrite search       about 8.0x the reference -> 13 points
```

Points mean something only **inside one team**, so never compare teams or turn them into a performance score. What makes them useful is the team's own **history**: how many points (or simply how many finished items) it completes per sprint. That history is the forecasting rate, and two teams with different point scales still give the same forecast:

```python
backlog_items = [3, 5, 2, 8, 3, 5, 5, 2, 3, 8]                       # sizes on team A's scale
team_a_velocity = [18, 21, 15, 20, 17, 19]                           # points per sprint, team A
scale_b = 1.7                                                        # team B calls the same work 1.7 times as many points
team_b_backlog = sum(backlog_items) * scale_b
team_b_velocity = [round(v * scale_b) for v in team_a_velocity]
sprints_a = sum(backlog_items) / statistics.fmean(team_a_velocity)
sprints_b = team_b_backlog / statistics.fmean(team_b_velocity)
print(sum(backlog_items), round(team_b_backlog, 1), round(sprints_a, 2), round(sprints_b, 2))  # 44 74.8 2.4 2.39
```

The numbers differ, the forecast does not: the unit cancels out. Many teams now skip points and just **count finished items**, which works well when items are sliced to a similar size, and avoids debates about whether something is a 5 or an 8.

## 5. Monte Carlo forecasts from throughput

A team finished these numbers of items in its last 12 sprints. A naive forecast divides the backlog by the average. A **Monte Carlo forecast** replays history many times:

1. Start a simulated project with the remaining backlog (40 items) and sprint count 0.
2. Add one sprint. Draw a random sprint from the history (with replacement) and subtract its throughput.
3. Repeat step 2 until nothing is left. The sprint count is one simulated outcome.
4. Do this 10,000 times, sort the outcomes, and read off percentiles. The 80th percentile is "80 percent of simulated futures finished by this sprint".

```python
history = [4, 7, 3, 6, 5, 8, 2, 6, 5, 4, 7, 3]                      # items finished in each of the last 12 sprints
backlog = 40

def pick(rng, values):
    return values[int(rng.random() * len(values))]                   # a uniform draw with replacement

def forecast(history, backlog, runs=10_000, added=0, seed=1, cap=200):
    rng = random.Random(seed)
    results = []
    for _ in range(runs):
        remaining, sprints = backlog, 0
        while sprints < cap:
            sprints += 1
            remaining -= pick(rng, history)                          # one sprint, drawn from the real past
            if remaining <= 0:
                break
            remaining += added                                       # new scope arriving each sprint (0 by default)
        results.append(sprints)
    return sorted(results)

average = statistics.fmean(history)
print(average, math.ceil(backlog / average))                         # naive: average throughput, and sprints needed
# 5.0 8
runs = forecast(history, backlog)
print({p: percentile(runs, p) for p in (50, 80, 95)})  # {50: 8, 80: 9, 95: 10}
print(f"{sum(r <= 8 for r in runs) / len(runs):.0%} of simulated futures finish by sprint 8")  # 54% of simulated futures finish by sprint 8
```

The naive answer is 8 sprints (40 items / 5 per sprint). The Monte Carlo forecast shows that this number is not a 100 percent date: only about half of the simulated futures finish by sprint 8, you can be **80 percent confident by sprint 9**, and 95 percent confident by sprint 10. The naive number is really a 50/50 bet, which is not what a stakeholder hears when you say "8 sprints". Notice that the real answer is a *distribution*, and you choose the confidence level to match the risk you can tolerate.

The method has assumptions: the future resembles the past (same team, same kind of work), sprints are independent, and the history is long enough to represent the variation. Re-run it every sprint as the backlog shrinks. A history with no variation gives a false sense of certainty:

```python
flat = forecast([5, 5, 5], 25)
print({p: percentile(flat, p) for p in (50, 80, 95)})  # {50: 5, 80: 5, 95: 5}
```

Every percentile is 5 sprints, because the history has no variation, so the simulation can only repeat it. Three data points cannot justify that certainty. Use more history, or widen the range by judgement.

## 6. Three-point (PERT) estimates

A **three-point estimate** asks for an optimistic (O), most likely (M) and pessimistic (P) duration. The **PERT** formulas give a mean of `(O + 4M + P) / 6` and a standard deviation of `(P - O) / 6`. The mean is weighted towards the most likely value but is pulled up by a long pessimistic tail, exactly as in section 3. Behind the formulas sits the **Beta** distribution stretched between O and P. We sample it by building a table of the distribution's cumulative shape and inverting it (the *inverse CDF* method):

```python
def make_beta_sampler(a, b, n=2000):
    xs = [(i + 0.5) / n for i in range(n)]                           # n slices of the interval (0, 1)
    density = [x ** (a - 1) * (1 - x) ** (b - 1) for x in xs]
    total, running, cdf = sum(density), 0.0, []
    for d in density:
        running += d
        cdf.append(running / total)                                  # cumulative probability up to this slice
    return lambda u: xs[min(bisect.bisect_left(cdf, u), n - 1)]

def triangular_sample(rng, o, m, p):                                 # simpler alternative with the same three inputs
    u, c = rng.random(), (m - o) / (p - o)
    return o + math.sqrt(u * (p - o) * (m - o)) if u < c else p - math.sqrt((1 - u) * (p - o) * (p - m))
```

Building the table for every draw is wasteful, so below we build each task's sampler once. Eight tasks, (O, M, P) in days. The usual mistake is to add up the optimistic or the most likely numbers:

```python
tasks = [(1, 2, 8), (1, 3, 9), (2, 4, 10), (1, 2, 6), (2, 3, 12), (1, 1, 5), (2, 5, 14), (1, 2, 7)]
optimistic = sum(t[0] for t in tasks)
likely = sum(t[1] for t in tasks)
pert_mean = sum((o + 4 * m + p) / 6 for o, m, p in tasks)
pert_sd = math.sqrt(sum(((p - o) / 6) ** 2 for o, m, p in tasks))   # independent tasks: variances add
print(optimistic, likely, round(pert_mean, 1), round(pert_sd, 1))  # 11 22 28.3 3.7

samplers = [(o, p, make_beta_sampler(1 + 4 * (m - o) / (p - o), 1 + 4 * (p - m) / (p - o))) for o, m, p in tasks]
rng = random.Random(11)
totals = sorted(sum(o + (p - o) * s(rng.random()) for o, p, s in samplers) for _ in range(10_000))
print(f"simulated mean {statistics.fmean(totals):.1f} days")  # simulated mean 28.3 days
for label, plan in (("sum of optimistic", optimistic), ("sum of most likely", likely), ("sum of PERT means", pert_mean)):
    print(f"{label:<19} {plan:>5.1f} days: finished by then in {sum(t <= plan for t in totals) / len(totals):.1%} of runs")
# sum of optimistic    11.0 days: finished by then in 0.0% of runs
# sum of most likely   22.0 days: finished by then in 4.3% of runs
# sum of PERT means    28.3 days: finished by then in 51.8% of runs
print(round(percentile(totals, 80), 1), round(percentile(totals, 95), 1))  # 31.5 34.9
print(round(pert_mean + 0.84 * pert_sd, 1), round(pert_mean + 1.645 * pert_sd, 1))  # 31.5 34.5
```

The sum of the optimistic numbers was never enough, and the sum of the most-likely numbers was enough in only a few percent of runs. Why? Each most-likely value is the single *mode*, but the pessimistic side is long, so the **mean** of every task sits above its mode, and the project total is the sum of the means. Adding the PERT means gives roughly a coin flip: honest as an average, but still a 50 percent plan. For 80 percent confidence plan for the 80th percentile, and for 95 percent the 95th. The last line shows that the quick normal approximation (mean plus 0.84 standard deviations, or plus 1.645) lands close to the simulated percentiles, which is why the shortcut in the career-path lesson is useful.

Two cautions. The spread of the total is smaller, in relative terms, than that of a single task because independent errors partly cancel. But **dependent** tasks (the same unclear requirement, the same overloaded reviewer) do not cancel, so do not trust the formula blindly. And the choice of distribution matters a little: the triangular shape, with the same three numbers, has a much larger mean (the sum of `(O + M + P) / 3` instead of `(O + 4M + P) / 6`):

```python
rng = random.Random(5)
tri_totals = sorted(sum(triangular_sample(rng, o, m, p) for o, m, p in tasks) for _ in range(10_000))
tri_mean = sum((o + m + p) / 3 for o, m, p in tasks)
print(f"triangular mean {tri_mean:.1f} (simulated {statistics.fmean(tri_totals):.1f}), 80th percentile {percentile(tri_totals, 80):.1f}, 95th {percentile(tri_totals, 95):.1f}")  # triangular mean 34.7 (simulated 34.7), 80th percentile 38.8, 95th 42.9
```

The triangular plan is far more cautious because it gives the long pessimistic tail more weight; neither shape is "right", and the choice should be a conscious one. The three-point methods are tools for thinking about ranges, not precise instruments: their value is that they force someone to write down the pessimistic case.

## 7. Scope creep and its effect on a forecast

The forecast function has an `added` argument: new items arriving every sprint. Real backlogs grow, because stakeholders think of things, bugs are found and requirements are discovered. A little growth moves the answer more than most people expect:

```python
for added in (0, 1, 2):
    print(f"{added} new item(s) per sprint: 80 percent confident by sprint {percentile(forecast(history, backlog, added=added), 80)}")
# 0 new item(s) per sprint: 80 percent confident by sprint 9
# 1 new item(s) per sprint: 80 percent confident by sprint 11
# 2 new item(s) per sprint: 80 percent confident by sprint 15
```

With the team finishing 5 items per sprint on average, one new item per sprint cuts the **net** progress to 4, and two cuts it to 3, so the 80 percent date moves from sprint 9 to sprint 11 and then to sprint 15. There are two lessons. Track **how fast the backlog grows** (items added per sprint) next to how fast it shrinks, and show the stakeholder both. And when someone says "we only need to add this one small thing", turn it into a number: one item per sprint is not small.

## 8. Is your forecast calibrated?

A forecast that says "80 percent" should be right about 80 percent of the time. You can test that with a **backtest**: build many teams from a known process, forecast each from a short history, then let reality play out and count how often the forecast was met. Below the true process finishes about 5 items per sprint with real variation. Each of 200 teams forecasts a 40-item backlog from `history_length` past sprints, and we record how often the promised 80th-percentile date was met and how widely the promised dates varied:

```python
def team_sprint(rng, mean=5):
    return max(1, round(mean + 2 * normal(rng)))                     # the unknown "truth": items finished this sprint

def backtest(history_length, past_mean=5, teams=200, backlog=40, runs=300):
    hits, promises = 0, []
    for team in range(teams):
        rng = random.Random(1000 + team)
        past = [team_sprint(rng, past_mean) for _ in range(history_length)]    # what the team has seen so far
        promised = percentile(forecast(past, backlog, runs=runs, seed=team), 80)
        remaining, sprints = backlog, 0
        while remaining > 0:                                         # now let reality happen (always the true mean of 5)
            sprints += 1
            remaining -= team_sprint(rng)
        hits += sprints <= promised
        promises.append(promised)
    return hits / teams, min(promises), max(promises)

for length in (3, 6, 12, 24):
    coverage, low, high = backtest(length)
    print(f"history of {length:>2} sprints: '80 percent' date met {coverage:.0%} of the time; promised dates ranged from sprint {low} to {high}")
# history of  3 sprints: '80 percent' date met 78% of the time; promised dates ranged from sprint 6 to 19
# history of  6 sprints: '80 percent' date met 81% of the time; promised dates ranged from sprint 6 to 15
# history of 12 sprints: '80 percent' date met 82% of the time; promised dates ranged from sprint 7 to 13
# history of 24 sprints: '80 percent' date met 80% of the time; promised dates ranged from sprint 8 to 11
```

Two findings. First, the method is **honest on average**: whatever the history length, the "80 percent" date is met close to 80 percent of the time (the small differences are noise from 200 teams). Second, a short history makes the promise **unstable**: three sprints of data produce promised dates anywhere from sprint 6 to sprint 19 for teams that are, in truth, identical, while 24 sprints narrows that to sprint 8 to 11. So a forecast from three sprints is not wrong on average, it is just a very wide guess.

The bigger danger is a history that **no longer represents the future**: the team lost a member, the code base got harder, or the work changed. Here the history was gathered when the team finished 6.5 items per sprint, but reality is 5:

```python
for past_mean in (5, 6.5):
    coverage, low, high = backtest(12, past_mean=past_mean)
    print(f"history taken at {past_mean} items per sprint, reality 5: '80 percent' date met {coverage:.0%} of the time")
# history taken at 5 items per sprint, reality 5: '80 percent' date met 82% of the time
# history taken at 6.5 items per sprint, reality 5: '80 percent' date met 34% of the time
```

A stale history turns the claimed 80 percent into a promise kept only about a third of the time (34 percent here). Forecast only from history that resembles the future, and re-check when the team or the work changes. A second practical point: the percentile you promise should reflect the **cost of being late**, not a standard value. A date for an internal demo can be the 50th percentile; a date tied to a contract needs the 90th or more.

## 9. What changes in real systems

- **Where the numbers come from.** Item start and finish dates in the backlog tool give throughput. Teams that cannot trust those dates should fix their habits first (see the flow lesson).
- **Tools.** Many teams use spreadsheets or small scripts like the ones here, and some backlog tools offer built-in Monte Carlo charts.
- **Forecast the whole range, update often.** A forecast is re-run every sprint and shown as a chart with confidence bands, so a slipping date is seen early.
- **Fixed-date contracts.** When a date is fixed, the variable is scope: forecast what fits by the date, and agree in advance which items are cut first.

## 10. Common mistakes

- Quoting one number, or the sum of most-likely numbers, as "the date".
- Averaging throughput into a single date and calling it 100 percent safe: it is about a coin flip.
- Treating an estimate as a commitment, then pressuring the team into shortcuts.
- Comparing story points across teams or turning velocity into a target.
- Forecasting from a tiny or non-representative history (three sprints; a history from a different team or a different kind of work).
- Ignoring scope growth, so the forecast is always for a backlog that no longer exists.
- Skipping the outside view: relying on gut feeling about this task instead of what similar tasks took.

## 11. Two real-world examples

**Example 1: The date that was only a coin flip.** A team told its stakeholders that a 40-item release would take 8 sprints because it averaged 5 items per sprint. Stakeholders heard "8", planned a launch event, and the team missed it by two sprints. On the next release the team ran a Monte Carlo forecast from its sprint history and presented a table: 50% by sprint 8, 80% by sprint 9, 95% by sprint 10. The stakeholders chose the 80% date for the public announcement and asked which items could be cut to bring the 50% date forward. The conversation moved from defending a number to managing risk.

**Example 2: The new-feature estimate that used history.** A developer's gut said a new report page would take three days. A teammate pulled up the last dozen similar pages: the median was six days, the slowest fifteen. The team quoted "about a week, most likely, with a small chance of two", and shipped in six days. Nothing about the developer's skill had changed; the quote simply came from evidence instead of imagination.

## 12. Practice

1. In the cone of uncertainty a project is at the "requirements agreed" stage with a single-number estimate of 60 days. What range should you quote?
2. Using the Monte Carlo `forecast`, find the 50th, 80th and 95th percentile sprint for a backlog of 60 items with the same history. By how many sprints does the naive "backlog divided by average" answer underestimate the 80th percentile?
3. Forecast a backlog of 25 items from the history `[5, 5, 5]`. What do the percentiles say, and why is the answer suspicious?
4. Compute the PERT mean and standard deviation of one task with (O, M, P) = (2, 5, 14), and the plan for roughly 90 percent confidence using the normal approximation (mean plus 1.28 standard deviations).
5. For n identical independent tasks with PERT mean 3.5 and standard deviation 1.0 each, compute the buffer for 80 percent confidence (0.84 standard deviations of the total) as a percentage of the total mean, for n = 1, 4, 16. What happens as n grows, and what assumption does that rely on?
6. A task has a typical duration of 3 days and the skew of section 3. How many days must you quote to be 90 percent sure, and how does that compare with the mean?

<details>
<summary>Solutions</summary>

1. The multipliers for that stage are 0.5 and 2.0.
   ```python
   print(60 * 0.5, 60 * 2.0)  # 30.0 120.0
   ```
   Quote "between 30 and 120 days"; a single number at this stage conveys precision that does not exist.
2. ```python
   big = forecast(history, 60)
   print({p: percentile(big, p) for p in (50, 80, 95)}, math.ceil(60 / statistics.fmean(history)))  # {50: 12, 80: 13, 95: 15} 12
   ```
   The naive answer is 12 sprints, which is about the median; the 80th percentile is one sprint later and the 95th three sprints later than the naive figure.
3. ```python
   short = forecast([5, 5, 5], 25)
   print({p: percentile(short, p) for p in (50, 80, 95)})  # {50: 5, 80: 5, 95: 5}
   ```
   Every percentile is 5 sprints, because the history has no variation. Use more history, or widen the range by judgement.
4. ```python
   o, m, p = 2, 5, 14
   mean, sd = (o + 4 * m + p) / 6, (p - o) / 6
   print(mean, sd, round(mean + 1.28 * sd, 1))  # 6.0 2.0 8.6
   ```
   The mean (6.0) is above the most likely value (5) because of the long pessimistic tail, and a 90 percent plan is 8.6 days.
5. ```python
   for n in (1, 4, 16):
       total_mean, total_sd = 3.5 * n, 1.0 * math.sqrt(n)
       print(n, f"{0.84 * total_sd / total_mean:.0%}")
   # 1 24%
   # 4 12%
   # 16 6%
   ```
   The relative buffer shrinks as tasks are added (24 percent, 12 percent, 6 percent), because independent errors partly cancel. That relies on independence: tasks that share a risk (the same unclear requirement or the same reviewer) do not cancel, and the real buffer stays larger.
6. ```python
   rng = random.Random(7)
   sample = sorted(lognormal(rng, 3, 0.6) for _ in range(10_000))
   print(round(percentile(sample, 90), 1), round(statistics.fmean(sample), 2))  # 6.5 3.61
   ```
   To be 90 percent sure you quote about 6.5 days, more than twice the typical duration and well above the mean.

</details>

## 13. Check yourself

1. What is the cone of uncertainty and what does it say about early estimates?
2. Why do single-number estimates of individual tasks tend to be too low?
3. Why is the median of a task's duration lower than its mean, and why does that matter when adding tasks?
4. Why are story points relative, and why can they not be compared between teams?
5. How does a Monte Carlo forecast from throughput work, and what does "80 percent confident by sprint N" mean?
6. Why is "40 items divided by 5 items per sprint is 8 sprints" only about a 50 percent forecast?
7. What are the PERT mean and standard deviation, and why does adding up the most-likely numbers usually give a date that is missed?
8. How does scope creep change a forecast, and how can you check that your forecasts are calibrated?

<details>
<summary>Answers</summary>

1. The plausible range of the final effort is very wide at the start and narrows as decisions are made and work is done; so an early estimate must be a wide range, and a single number from that stage is not trustworthy.
2. Durations are right-skewed (they cannot drop below zero but can run very long), people estimate the smooth path (the planning fallacy), and a "typical" estimate is met only about half the time.
3. The long upper tail pulls the mean above the median. A plan built from the sum of typical durations ignores that every task's mean is higher, so the total is met only a minority of the time.
4. Points are a relative size judged against a reference story, so they depend on the team's own scale and habits; the forecast is based on that team's own throughput in the same unit, so the unit cancels out, but a point from one team is not worth a point from another.
5. It replays the team's real historical throughput by drawing random sprints with replacement until the backlog is empty, repeats this thousands of times, and reads percentiles from the distribution of sprint counts. "80 percent confident by sprint N" means 80 percent of the simulated futures finished by then.
6. The average only describes the middle: about half of the real futures take longer than the figure computed from it, so it is a median-like answer, and the naive method gives no way to ask for a higher confidence.
7. Mean = (O + 4M + P) / 6 and standard deviation = (P - O) / 6. Each task's mean is above its most likely value because the pessimistic tail is longer, so the sum of the most likely values is below the sum of the means and is met in only a small share of runs.
8. Every new item that arrives reduces the net progress each sprint, so the date stretches disproportionately; track the growth rate and include it in the forecast. To check calibration, backtest: forecast from past history and count how often the "80 percent" date was met; short histories tend to be overconfident.

</details>

[Back to Object-Oriented Design](../README.md)
