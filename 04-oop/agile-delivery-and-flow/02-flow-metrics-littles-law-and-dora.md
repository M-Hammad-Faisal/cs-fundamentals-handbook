# Flow Metrics, Little's Law and the DORA Four

**Prerequisites:** [Requirements and delivery methods](01-requirements-and-delivery-methods.md) (Scrum and Kanban vocabulary), [Statistics for programmers](../../00-foundations/math-for-cs/statistics-for-programmers.md) (mean, median, percentiles). All code is standard-library Python and runs offline.

## 1. In plain words

How do you know whether a team is delivering well? Not by how busy people look. You measure how **work moves**: how many items are in flight, how many finish per week, and how long one item takes. These flow metrics are linked by one simple law (Little's law), and it explains why a team that starts less often finishes more.

Think of a coffee shop. If 12 orders are in the shop and the baristas finish 1.5 orders a minute, an order spends on average 12 / 1.5 = 8 minutes in the shop. Adding more orders to the counter does not make the baristas faster. It only makes everyone wait longer.

This lesson builds the measurements from raw item dates, draws a cumulative flow chart in text, verifies Little's law with a simulation, shows how WIP limits behave, compares release styles (trunk-based development against release trains), computes the four DORA delivery metrics from deployment records, and ends with Goodhart's law: why turning a metric into a target breaks it.

## 2. The four words: WIP, throughput, cycle time, lead time

- **Work in progress (WIP):** items started but not finished.
- **Throughput:** items finished per unit of time (per day, week or sprint).
- **Cycle time:** how long one item takes from "started" to "finished".
- **Lead time:** how long one item takes from "requested" to "finished". It also counts the time the item sat in the backlog, which is what the **customer** experiences.

Lead time = waiting before start + cycle time. A team can have a short cycle time and a terrible lead time if the backlog is a long queue. Here are ten items with day numbers for when each was requested, started and finished (working days from the start of the period):

```python
import math
import random
import statistics
from collections import Counter

items = [  # (id, requested, started, finished)
    ("A", 0, 1, 4), ("B", 0, 2, 5), ("C", 1, 4, 8), ("D", 2, 5, 7), ("E", 3, 6, 17),
    ("F", 4, 8, 11), ("G", 5, 9, 13), ("H", 6, 10, 14), ("I", 8, 12, 18), ("J", 9, 13, 16),
]

print("id  wait  cycle  lead")  # id  wait  cycle  lead
for name, requested, started, finished in items:
    print(f"{name:<3} {started - requested:>4} {finished - started:>6} {finished - requested:>5}")
# A      1      3     4
# B      2      3     5
# C      3      4     7
# D      3      2     5
# E      3     11    14
# F      4      3     7
# G      4      4     8
# H      4      4     8
# I      4      6    10
# J      4      3     7
cycle = [f - s for _, _, s, f in items]
lead = [f - r for _, r, _, f in items]
print("median cycle", statistics.median(cycle), "| median lead", statistics.median(lead), "| mean lead", statistics.fmean(lead))  # median cycle 3.5 | median lead 7.0 | mean lead 7.5

per_week = Counter(f // 5 for _, _, _, f in items)                  # 5 working days per week
print("throughput per week:", sorted(per_week.items()))  # throughput per week: [(0, 1), (1, 3), (2, 3), (3, 3)]

def wip_on(day):
    return sum(1 for _, _, s, f in items if s <= day < f)
print("WIP on days 0..18:", [wip_on(d) for d in range(19)])  # WIP on days 0..18: [0, 1, 2, 2, 2, 2, 3, 2, 2, 3, 4, 3, 4, 4, 3, 3, 2, 1, 0]
```

Three things to notice. Lead time is larger than cycle time for every item, because items wait before they start (the `wait` column). Throughput varies from week to week: the first week finished only one item, the others three (a flat average hides that), and WIP is not constant either. Use the **median and a high percentile** rather than only the mean, because cycle times are right-skewed: one stuck item (item E, which took 11 days) lifts the mean lead time to 7.5 days while the median stays at 7.0.

## 3. The cumulative flow idea

A **cumulative flow diagram** (CFD) plots three running totals over time: how many items have **arrived** (been requested), **started**, and **finished**. The gap between two lines is a queue:

- vertical gap between "started" and "finished" = **WIP** on that day,
- vertical gap between "arrived" and "started" = the **backlog queue**,
- horizontal gap = roughly how long an item takes to cross that stage (Little's law again).

A healthy CFD has parallel, evenly spaced bands. A **widening** band is the early warning: it means work arrives or starts faster than it finishes. You can build one from the item dates without any plotting library:

```python
def cumulative(day, which):
    index = {"arrived": 1, "started": 2, "finished": 3}[which]
    return sum(1 for item in items if item[index] <= day)

print("day  arrived started finished  backlog  WIP  bar (# = WIP)")
# day  arrived started finished  backlog  WIP  bar (# = WIP)
for day in range(0, 19, 2):
    arrived, started, finished = (cumulative(day, w) for w in ("arrived", "started", "finished"))
    print(f"{day:>3} {arrived:>8} {started:>7} {finished:>8} {arrived - started:>8} {started - finished:>4}  {'#' * (started - finished)}")
#   0        2       0        0        2    0
#   2        4       2        0        2    2  ##
#   4        6       3        1        3    2  ##
#   6        8       5        2        3    3  ###
#   8        9       6        4        3    2  ##
#  10       10       8        4        2    4  ####
#  12       10       9        5        1    4  ####
#  14       10      10        7        0    3  ###
#  16       10      10        8        0    2  ##
#  18       10      10       10        0    0
```

Now the failure pattern. In this second team, three items arrive each day but the team finishes only two. The "started" and "finished" lines drift apart, and the WIP bar grows every day, which is exactly what a widening band looks like:

```python
arrivals = [3] * 10                                                 # new items per day
starts = [3] * 10                                                   # the team keeps starting everything that arrives
finishes = [2] * 10                                                 # but only finishes two a day

started = finished = 0
for day, (a, s, f) in enumerate(zip(arrivals, starts, finishes), start=1):
    started += s
    finished += f
    if day % 2 == 0:
        print(f"day {day:>2}: WIP {started - finished:>2}  {'#' * (started - finished)}")
# day  2: WIP  2  ##
# day  4: WIP  4  ####
# day  6: WIP  6  ######
# day  8: WIP  8  ########
# day 10: WIP 10  ##########
```

WIP grows by one item every day with no sign of stopping, and by Little's law the average cycle time grows with it. This is the picture to show a manager who asks for "just one more urgent item".

## 4. Little's law, verified by simulation

John Little proved in 1961 that for any stable system:

> average WIP = throughput x average cycle time, so cycle time = WIP / throughput.

It holds whatever the arrival pattern or job sizes, which is why it is so useful. Let us check it with a simulation. A team of 3 people always has a full backlog. We allow at most `wip_limit` items to be in progress, and each person works on one item at a time (oldest first); every working day an item being worked on finishes with probability 0.5, so a job takes 2 days of work on average. Items beyond the first three wait in the queue. The `overhead` parameter (zero for now) will be used in the next section.

```python
def simulate_flow(wip_limit, workers=3, p_done=0.5, ticks=20_000, seed=3, overhead=0.0):
    rng = random.Random(seed)
    in_progress, cycle_times, wip_total = [], [], 0                 # in_progress holds each item's start tick, oldest first
    for t in range(ticks):
        while len(in_progress) < wip_limit:                         # pull new work only while under the limit
            in_progress.append(t)
        wip_total += len(in_progress)
        speed = max(0.5, 1 - overhead * (len(in_progress) - 1))     # context-switching slows everyone as WIP grows
        still = []
        for i, start in enumerate(in_progress):
            if i < workers and rng.random() < p_done * speed:       # the first `workers` items are being worked on
                cycle_times.append(t - start + 1)
            else:
                still.append(start)
        in_progress = still
    return wip_total / ticks, len(cycle_times) / ticks, statistics.fmean(cycle_times)

print("limit   WIP  throughput  cycle  WIP/throughput")  # limit   WIP  throughput  cycle  WIP/throughput
for limit in (1, 2, 3, 6, 12, 24):
    wip, throughput, cycle = simulate_flow(limit)
    print(f"{limit:>5} {wip:5.1f} {throughput:11.3f} {cycle:6.2f} {wip / throughput:15.2f}")
#     1   1.0       0.499   2.00            2.00
#     2   2.0       1.000   2.00            2.00
#     3   3.0       1.496   2.01            2.01
#     6   6.0       1.496   4.01            4.01
#    12  12.0       1.496   8.02            8.02
#    24  24.0       1.496  16.04           16.05
```

Read the table from the bottom up. The last two columns agree on every row, which is Little's law: measured cycle time equals WIP divided by throughput. Throughput stops growing at about 1.5 items per day once there are 3 items in progress (3 people, 2 days per item): from then on, **extra WIP only adds waiting**. Cutting the limit from 12 to 3 brings the average cycle time from 8.02 to 2.01 days with the same throughput (1.496), so every item reaches the customer four times sooner. Going too far has a price: with a limit of 1 or 2, people sit idle and throughput falls to 0.499 and 1.000.

Little's law also works as a quick forecast on a real board. If 30 items are in progress and the team finishes 5 per week, the average item takes 30 / 5 = 6 weeks. Halve the WIP and, with the same throughput, the average drops to 3 weeks. It is an average for a stable system, not a promise for any single item.

## 5. WIP limits in practice

A **WIP limit** is a cap on how many items may sit in a column (or on the whole board). When the cap is reached nobody pulls new work: they help finish what is already there, swarm on the blocked item, or fix the process. That is the practical meaning of "stop starting, start finishing".

The simulation above leaves out a second benefit: with fewer items in flight people switch context less. Let us add a simple penalty (each extra item in flight slows everyone by 3%, down to a floor of half speed) and see what happens to throughput:

```python
print("limit  throughput (no overhead)  throughput (3% per extra item)  cycle (with overhead)")  # limit  throughput (no overhead)  throughput (3% per extra item)  cycle (with overhead)
for limit in (3, 6, 12, 24):
    clean = simulate_flow(limit)
    costly = simulate_flow(limit, overhead=0.03)
    print(f"{limit:>5} {clean[1]:>25.3f} {costly[1]:>31.3f} {costly[2]:>23.2f}")
#     3                     1.496                           1.407                    2.13
#     6                     1.496                           1.270                    4.73
#    12                     1.496                           0.997                   12.03
#    24                     1.496                           0.743                   32.27
```

Without overhead, extra WIP leaves throughput flat and only stretches cycle time. With the context-switching penalty, extra WIP *lowers* throughput as well, so the team gets less done and is slower to deliver each piece. Real teams usually live in the second world.

How to choose a limit:

| Situation | Starting point | Adjust when |
|-----------|----------------|-------------|
| Team of people who each own one task | about the number of people, or slightly less when pairing is common | people are idle and nothing is blocked: raise it by one |
| Column that often has blocked items | limit the column, not only the board | blocked items fill the column: swarm on them first |
| Support or operations queue | small limit on "in progress", no limit on "incoming" | urgent work keeps jumping the queue: add an explicit expedite lane with its own limit of 1 |

A limit is a **hypothesis**, not a rule. Lower it step by step and watch cycle time and idle time, as in the simulation.

## 6. Release styles: trunk-based development and release trains

Flow does not end when the item is "done". A finished change that waits for the next release is still waiting, and that wait counts in lead time. Two common styles:

| | Trunk-based development | Release train | Long-lived feature branches |
|---|---|---|---|
| **Integration** | every developer merges to the main branch at least daily | features merge when ready | merged when the whole feature is done |
| **Release** | any green commit can go to production, often automatically | a fixed departure time (weekly, fortnightly); what is ready goes | when the branch is merged and tested |
| **Unfinished work** | hidden behind **feature flags** | held back until the next train | lives on the branch |
| **Merge risk** | small, constant | small to medium | large and late |
| **Needs** | strong automated tests, feature flags | a stable schedule, release management | patience with merge conflicts |
| **Good for** | web services, continuous delivery | coordinated products, mobile app stores, regulated sign-off | long experiments (use sparingly) |

The cost of a schedule is easy to measure. Below, the same 20 commits land across two working weeks, with times in hours since Monday 00:00. With trunk-based delivery a commit reaches production about an hour later (automated tests plus the deploy). On a release train it waits for the next departure (Thursday at 12:00 each week, or every second Thursday):

```python
def commit_times(n=20, seed=4):
    rng = random.Random(seed)
    times = []
    for _ in range(n):
        day = int(rng.random() * 10)                                # ten working days over two weeks
        hour = 9 + int(rng.random() * 8)                            # between 09:00 and 16:59
        times.append(24 * (7 * (day // 5) + day % 5) + hour)
    return sorted(times)

commits = commit_times()

def lead_times(commits, departures, deploy_hours=1):
    return [min(d for d in departures if d >= c) - c + deploy_hours for c in commits]

weekly = [84 + 168 * k for k in range(6)]                           # every Thursday at 12:00
fortnightly = [84 + 336 * k for k in range(4)]                      # every second Thursday
for label, departures in (("trunk-based (about 1 hour)", None), ("weekly train", weekly), ("fortnightly train", fortnightly)):
    if departures is None:
        waits = [1.0] * len(commits)
    else:
        waits = lead_times(commits, departures)
    print(f"{label:<26} mean {statistics.fmean(waits):6.1f} h   longest {max(waits):6.1f} h")
# trunk-based (about 1 hour) mean    1.0 h   longest    1.0 h
# weekly train               mean   78.9 h   longest  167.0 h
# fortnightly train          mean  162.9 h   longest  335.0 h
```

The commits are identical in all three cases, but the average commit-to-production time differs enormously: about 1 hour on trunk, about 79 hours on the weekly train and about 163 hours on the fortnightly one. That is why DORA's "lead time for changes" (section 7) is as much about release process as about coding speed. Release trains are not wrong: a mobile store review or a regulated sign-off can make continuous deployment impossible. The trade-off is that you pay for the schedule in lead time, and you should choose the cadence consciously.

## 7. Delivery metrics: the DORA four

The **DORA** research programme (DevOps Research and Assessment, now part of Google Cloud) studied thousands of teams and found that four measures describe delivery performance, two for speed and two for stability. Newer DORA reports have adjusted names and added measures, so check the current definitions before copying thresholds into a dashboard.

| Metric | Question it answers | Kind |
|--------|---------------------|------|
| **Deployment frequency** | how often do we release to production? | speed |
| **Lead time for changes** | how long from commit to running in production? | speed |
| **Change failure rate** | what fraction of deployments cause a failure that needs a fix or rollback? | stability |
| **Time to restore service** | how long to recover when a deployment fails? | stability |

All four are easy to compute from a list of deployment records:

```python
from datetime import datetime

def at(day, hour):
    return datetime(2026, 3, day, hour)

deployments = [
    {"commit": at(2, 9), "deployed": at(2, 15), "failed": False},
    {"commit": at(3, 10), "deployed": at(4, 11), "failed": False},
    {"commit": at(5, 14), "deployed": at(6, 9), "failed": True, "restored": at(6, 10)},
    {"commit": at(9, 9), "deployed": at(9, 16), "failed": False},
    {"commit": at(11, 11), "deployed": at(12, 10), "failed": False},
    {"commit": at(12, 13), "deployed": at(13, 12), "failed": False},
    {"commit": at(16, 10), "deployed": at(17, 15), "failed": True, "restored": at(17, 19)},
    {"commit": at(18, 9), "deployed": at(18, 14), "failed": False},
    {"commit": at(23, 9), "deployed": at(24, 11), "failed": False},
    {"commit": at(25, 10), "deployed": at(26, 10), "failed": False},
]                                                                   # four weeks of deployments

def hours(delta):
    return delta.total_seconds() / 3600

def dora(deployments, weeks):
    failed = [d for d in deployments if d["failed"]]
    return {
        "deployments per week": len(deployments) / weeks,
        "median lead time (h)": statistics.median(hours(d["deployed"] - d["commit"]) for d in deployments),
        "change failure rate": sum(d["failed"] for d in deployments) / len(deployments),
        "median time to restore (h)": statistics.median(hours(d["restored"] - d["deployed"]) for d in failed),
    }

for name, value in dora(deployments, 4).items():
    print(f"{name:<28} {value:.2f}")
# deployments per week         2.50
# median lead time (h)         23.00
# change failure rate          0.20
# median time to restore (h)   2.50
```

The point of the four together is that **speed and stability are not a trade-off**: strong teams deploy often *and* break less, because small changes are easier to test and to undo. Look at a trend rather than a single number. Splitting the same records by ISO week shows whether delivery is steady or bunched:

```python
by_week = {}
for d in deployments:
    by_week.setdefault(d["deployed"].isocalendar().week, []).append(d)
print("week  deploys  median lead (h)  failures")  # week  deploys  median lead (h)  failures
for week in sorted(by_week):
    group = by_week[week]
    print(f"{week:>4} {len(group):>8} {statistics.median(hours(d['deployed'] - d['commit']) for d in group):>16.1f} {sum(d['failed'] for d in group):>9}")
#   10        3             19.0         1
#   11        3             23.0         0
#   12        2             17.0         1
#   13        2             25.0         0
```

With ten deployments in four weeks there is far too little data to conclude anything, and that is the lesson: report DORA numbers with the sample size next to them, over a window long enough to smooth out one bad week. Use them to see trends for your own team, not to rank teams against each other.

## 8. Goodhart's law: when a measure becomes a target

**Goodhart's law** says that when a measure becomes a target, it stops being a good measure. People respond to what is rewarded. Two small demonstrations.

First, velocity. A team reports story points per sprint. Suppose management starts rewarding higher velocity. The honest size of an item stays 3 points, but points quietly inflate by 8% per sprint. The real output (items finished) is the same in both runs and only the incentive differs:

```python
def goodhart(target, sprints=12, seed=5):
    rng = random.Random(seed)
    inflation = 1.0
    rows = []
    for _ in range(sprints):
        done = 5 + [-1, 0, 0, 1][int(rng.random() * 4)]             # items genuinely finished this sprint
        if target:
            inflation *= 1.08                                       # points quietly inflate 8% per sprint
        rows.append((done, round(done * 3 * inflation)))            # honest size: 3 points per item
    return rows

honest, targeted = goodhart(False), goodhart(True)
for s in (0, 3, 7, 11):
    print(f"sprint {s + 1:>2}: items done {honest[s][0]} | points without a target {honest[s][1]:>2} | points when velocity is the target {targeted[s][1]:>2}")
# sprint  1: items done 5 | points without a target 15 | points when velocity is the target 16
# sprint  4: items done 6 | points without a target 18 | points when velocity is the target 24
# sprint  8: items done 5 | points without a target 15 | points when velocity is the target 28
# sprint 12: items done 4 | points without a target 12 | points when velocity is the target 30
```

Second, DORA itself. Suppose deployment frequency becomes a target. The cheapest way to hit it is to deploy trivial no-op changes. Deployments per week rises, median lead time drops (a no-op is quick to ship) and the change failure rate falls (no-ops rarely fail), and every number looks better while nothing improved:

```python
noops = [{"commit": at(day, 9), "deployed": at(day, 10), "failed": False} for day in (2, 3, 4, 5, 6, 9, 10, 11, 12, 13, 16, 17, 18, 19, 20, 23, 24, 25, 26, 27)]
before = dora(deployments, 4)
after = dora(deployments + noops, 4)
for name in before:
    print(f"{name:<28} before {before[name]:>6.2f}   after {after[name]:>6.2f}")
# deployments per week         before   2.50   after   7.50
# median lead time (h)         before  23.00   after   1.00
# change failure rate          before   0.20   after   0.07
# median time to restore (h)   before   2.50   after   2.50
```

The honest defence is to measure **outcomes** (customer value delivered, incidents, time to restore) together with the flow numbers, keep the metrics for the team's own improvement rather than for ranking people, and be suspicious when a metric improves without a story behind it.

## 9. What changes in real systems

- **Where the data comes from.** Backlog tools (Jira, Linear, GitHub Projects) hold requested, started and finished timestamps. Deployment pipelines hold deployment times, and incident tools hold failure and restore times.
- **Dirty data.** Items are often moved to Done in a batch at the end of the sprint, which destroys cycle-time accuracy. Fix the habit before trusting the number.
- **Percentiles, not averages.** Teams usually state cycle time as "85% of items finish within N days", which is what a stakeholder can plan with (see [Estimating and forecasting](../estimation-and-technical-debt/01-estimating-and-forecasting.md)).
- **Different work types.** Bugs, features and chores often have different cycle times, so charts are split by type.

## 10. Common mistakes

- Starting many things at once: WIP rises, cycle time rises, and nothing is finished.
- Reporting only average cycle time instead of a percentile, so one stuck item hides or distorts the picture.
- Measuring lead time from "started" and then wondering why customers say it takes ages.
- Moving items to Done in a batch, so the data is wrong.
- Setting a WIP limit and then ignoring it whenever someone important asks.
- Comparing DORA numbers between unrelated teams, or using any of these metrics to rank individuals (Goodhart's law).
- Believing a metric moved without asking what changed in how the work is done.

## 11. Two real-world examples

**Example 1: The board with 30 items.** A support team had 30 tickets "in progress" and finished about 5 a week, so customers waited about six weeks. After a discussion of Little's law the team set a limit of 10 and agreed that nobody opens a new ticket until one is closed. Throughput stayed near 5 a week, and the average wait fell towards two weeks. The surprise for the manager was that nobody had to work faster: the tickets simply stopped queueing behind each other.

**Example 2: The Thursday train.** A small product team shipped every other Thursday, and a bug fix merged on Friday morning waited almost two weeks to reach customers. The team added automated tests it trusted, put unfinished features behind flags, and moved to deploying every merge to main. Their commit-to-production time dropped from days to under an hour, and the change failure rate did not rise, because each deploy was now small enough to understand and to roll back.

## 12. Practice

1. A board has 30 items in progress and the team finishes 5 items per week. What is the average cycle time? What would it be with a WIP limit of 10, if throughput stayed at 5 per week? If cycle time is 4 days and WIP is 12, what is the throughput?
2. For the ten `items` in section 2, what share of the total lead time (summed over all items) was spent waiting before the work started?
3. Run `simulate_flow` with 4 workers for limits 4 and 8. Before you run it, predict the throughput and the cycle time for each, then check.
4. Using the deployment records, count deployments per ISO week and find which week had the most.
5. Change the release train so it leaves every Monday at 09:00 (hour 9 of each week) instead of Thursday at 12:00. What is the mean lead time now, and why is it different from the Thursday train?
6. Re-run the velocity demonstration with inflation of 4% per sprint instead of 8%. What does the reported velocity reach in sprint 12?

<details>
<summary>Solutions</summary>

1. By Little's law, cycle time = WIP / throughput.
   ```python
   print(30 / 5, 10 / 5, 12 / 4)  # 6.0 2.0 3.0
   ```
   Six weeks, then two weeks: the team finishes work at the same rate, but each item is delivered three times sooner. For the last case throughput = WIP / cycle time = 12 / 4 = 3 items per day.
2. ```python
   waiting = sum(s - r for _, r, s, _ in items)
   total_lead = sum(f - r for _, r, _, f in items)
   print(waiting, total_lead, round(waiting / total_lead, 2))  # 32 75 0.43
   ```
   Just under half (32 of 70 days) of the customers' elapsed time was spent waiting for someone to start. That share is often called the "queue" part of lead time, and it is what a WIP limit and a shorter backlog shrink.
3. With 4 workers the saturation point is 4 items in progress, so a limit of 4 should reach about 4 x 0.5 = 2 items per day with a cycle time near 2 days, and a limit of 8 should give the same throughput with a cycle time near 4 days.
   ```python
   for limit in (4, 8):
       wip, throughput, cycle = simulate_flow(limit, workers=4)
       print(limit, round(throughput, 2), round(cycle, 2), round(wip / throughput, 2))
   # 4 2.0 2.0 2.0
   # 8 2.0 3.99 3.99
   ```
4. ```python
   per_week = Counter(d["deployed"].isocalendar().week for d in deployments)
   print(sorted(per_week.items()))  # [(10, 3), (11, 3), (12, 2), (13, 2)]
   ```
   Weeks 10 and 11 had three deployments each, and weeks 12 and 13 had two each.
5. ```python
   monday = [9 + 168 * k for k in range(6)]
   waits = lead_times(commits, monday)
   print(round(statistics.fmean(waits), 1), max(waits))  # 113.1 168
   ```
   The mean is higher (113.1 hours against 78.9 for Thursday) even though the cadence is the same. Commits only happen on weekdays, so a Monday 09:00 departure makes almost every commit wait for the *next* Monday (up to a week), while a mid-week departure lets everything committed from Monday to Thursday morning leave within days. Only the phase of the schedule changed, which is why release managers pick the departure time with care.
6. ```python
   def goodhart_rate(rate, sprints=12, seed=5):
       rng = random.Random(seed)
       inflation, last = 1.0, None
       for _ in range(sprints):
           done = 5 + [-1, 0, 0, 1][int(rng.random() * 4)]
           inflation *= rate
           last = round(done * 3 * inflation)
       return last
   print(goodhart_rate(1.04), goodhart_rate(1.08))  # 19 30
   ```
   The points still climb (to 19 instead of 30) while the items finished are unchanged: slower inflation is only a slower lie.

</details>

## 13. Check yourself

1. What is the difference between lead time and cycle time, and which one does the customer feel?
2. State Little's law and explain why limiting WIP shortens cycle time without changing throughput.
3. How do you read a cumulative flow diagram, and what does a widening band between "started" and "finished" mean?
4. Why can a WIP limit even raise throughput in a real team?
5. Why does a release train raise lead time for changes even when the code is identical?
6. Name the four DORA metrics and say which two measure speed and which two measure stability.
7. Why must you not use the DORA metrics to rank teams or individuals?
8. What is Goodhart's law? Give an example involving velocity or deployment frequency.

<details>
<summary>Answers</summary>

1. Cycle time runs from "started" to "finished"; lead time runs from "requested" to "finished" and so includes waiting in the backlog. The customer feels lead time.
2. Average WIP = throughput x average cycle time (cycle time = WIP / throughput). Once the team's capacity is saturated, extra items only wait in a queue, so throughput stays the same while cycle time grows with WIP; lowering WIP removes the waiting.
3. The vertical gap between two cumulative lines is the number of items in that stage (WIP between started and finished); the horizontal gap is roughly how long items spend there. A widening band means items are entering that stage faster than they leave it, so WIP and cycle time are growing.
4. Fewer items in flight means less context switching and fewer hand-offs, so people finish things faster and make fewer mistakes; the simulation with an overhead term showed throughput falling as WIP grew.
5. A finished change waits for the next departure, and that wait is part of the time from commit to production, so the longer the interval between departures, the longer the average and worst-case lead time.
6. Deployment frequency and lead time for changes measure speed; change failure rate and time to restore service measure stability.
7. Teams differ in context, product, risk and measurement habits, so numbers are not comparable, and ranking invites gaming (Goodhart's law); the metrics are useful for a team's own trend.
8. When a measure becomes a target, people optimise the measure and it stops measuring what you cared about: rewarded velocity inflates story points; a deployment-frequency target is met with trivial no-op deploys.

</details>

[Back to Object-Oriented Design](../README.md)
