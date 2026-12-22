# Requirements, Agile Delivery and Flow: Exercises

These problems go with the [Requirements, Agile Delivery and Flow lesson](README.md). Try each one before opening its solution.

## Problems

### Requirements and Delivery Methods

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import math
import random
import re
import statistics

VAGUE = {"fast", "quick", "easy", "secure", "scalable", "robust", "intuitive", "reliable", "user friendly"}

def check_requirement(text):
    problems = []
    lowered = text.lower()
    for word in sorted(VAGUE):
        if re.search(rf"\b{word}\b", lowered):
            problems.append(f"vague word '{word}'")
    if not re.search(r"\d", text):
        problems.append("no number to measure against")
    return problems

requirements = [
    "The checkout page must be fast.",
    "The checkout page responds in under 300 ms for 95% of requests.",
    "The system must be secure and scalable.",
    "Passwords are stored as salted hashes; 5 failed logins lock the account for 15 minutes.",
    "Search results are easy to scan.",
]
for r in requirements:
    print(check_requirement(r) or "ok", "<-", r)
# ["vague word 'fast'", 'no number to measure against'] <- The checkout page must be fast.
# ok <- The checkout page responds in under 300 ms for 95% of requests.
# ["vague word 'scalable'", "vague word 'secure'", 'no number to measure against'] <- The system must be secure and scalable.
# ok <- Passwords are stored as salted hashes; 5 failed logins lock the account for 15 minutes.
# ["vague word 'easy'", 'no number to measure against'] <- Search results are easy to scan.

STORY = re.compile(r"^As an? (?P<who>.+?), I want (?P<what>.+?),? so that (?P<why>.+?)\.?$")

def parse_story(text):
    m = STORY.match(text.strip())
    return m.groupdict() if m else None

def invest_report(story):
    checks = {
        "Independent": not story.get("depends_on"),
        "Valuable": bool(parse_story(story["text"])),
        "Estimable": story.get("estimate_days") is not None,
        "Small": (story.get("estimate_days") or 99) <= 3,
        "Testable": len(story.get("criteria", [])) >= 1,
    }
    checks["Negotiable"] = "needs a human"
    return checks

ready = {"text": "As a shopper, I want free shipping on large baskets, so that I am encouraged to buy more.",
         "estimate_days": 2, "criteria": ["basket of 60 ships free", "basket of 49.99 pays 4.99"], "depends_on": []}
epic = {"text": "Redesign the whole checkout.", "estimate_days": 30, "criteria": [], "depends_on": ["payments v2"]}
for name, story in (("ready", ready), ("epic", epic)):
    report = invest_report(story)
    print(name, [k for k, v in report.items() if v is False], report["Negotiable"])
# ready [] needs a human
# epic ['Independent', 'Valuable', 'Small', 'Testable'] needs a human

def shipping_cost(subtotal, express=False):
    base = 0 if subtotal >= 50 else 4.99
    return round(base + (7.5 if express else 0), 2)

class Scenario:
    def __init__(self, title):
        self.title, self.steps, self.ctx = title, [], {}
    def _add(self, kind, text, fn):
        self.steps.append((kind, text, fn))
        return self
    def given(self, text, fn): return self._add("Given", text, fn)
    def when(self, text, fn): return self._add("When", text, fn)
    def then(self, text, fn): return self._add("Then", text, fn)
    def run(self):
        lines, ok = [f"Scenario: {self.title}"], True
        for kind, text, fn in self.steps:
            if not ok:                                              # after a failure, report the rest as skipped
                lines.append(f"  [skipped] {kind} {text}")
                continue
            try:
                result = fn(self.ctx)
            except Exception as exc:
                ok = False
                lines.append(f"  [error]   {kind} {text}: {exc!r}")
                continue
            if kind == "Then" and result is not True:
                ok = False
                lines.append(f"  [FAILED]  {kind} {text}")
            else:
                lines.append(f"  [ok]      {kind} {text}")
        return ok, "\n".join(lines)

free = (Scenario("Free shipping from 50")
        .given("a basket of 60", lambda c: c.update(subtotal=60))
        .when("shipping is calculated", lambda c: c.update(cost=shipping_cost(c["subtotal"])))
        .then("shipping is free", lambda c: c["cost"] == 0))
small = (Scenario("Small baskets pay for delivery")
         .given("a basket of 49.99", lambda c: c.update(subtotal=49.99))
         .when("shipping is calculated", lambda c: c.update(cost=shipping_cost(c["subtotal"])))
         .then("shipping is free", lambda c: c["cost"] == 0)      # a wrong expectation, on purpose
         .then("a receipt is printed", lambda c: True))
for scenario in (free, small):
    ok, report = scenario.run()
    print(report)
    print("PASS" if ok else "FAIL")
# Scenario: Free shipping from 50
#   [ok]      Given a basket of 60
#   [ok]      When shipping is calculated
#   [ok]      Then shipping is free
# PASS
# Scenario: Small baskets pay for delivery
#   [ok]      Given a basket of 49.99
#   [ok]      When shipping is calculated
#   [FAILED]  Then shipping is free
#   [skipped] Then a receipt is printed
# FAIL

examples = [  # (subtotal, express, expected cost)
    (0, False, 4.99), (49.99, False, 4.99), (50, False, 0), (50.01, False, 0),
    (49.99, True, 12.49), (50, True, 7.5), (120, True, 7.5),
]
for subtotal, express, expected in examples:
    actual = shipping_cost(subtotal, express)
    print(f"{subtotal:>8} {str(express):>7} {expected:>8} {actual:>7}  {'ok' if actual == expected else 'FAILED'}")
#        0   False     4.99    4.99  ok
#    49.99   False     4.99    4.99  ok
#       50   False        0       0  ok
#    50.01   False        0       0  ok
#    49.99    True    12.49   12.49  ok
#       50    True      7.5     7.5  ok
#      120    True      7.5     7.5  ok

def rework_weeks(seed, slices=12, p_wrong=0.25, review_every=None):
    rng = random.Random(seed)
    total = 0.0
    for week in range(1, slices + 1):
        if rng.random() >= p_wrong:
            continue                                                # this slice's assumption was fine
        if review_every is None:
            found = slices                                          # waterfall: discovered at final acceptance
        else:
            found = min(slices, math.ceil(week / review_every) * review_every)
        total += 1 + 0.5 * (found - week)
    return total

def average_rework(review_every, p_wrong=0.25, trials=4000):
    return statistics.fmean(rework_weeks(s, 12, p_wrong, review_every) for s in range(trials))

for label, cadence in (("waterfall (once)", None), ("every 4 weeks", 4), ("every 2 weeks", 2), ("every week", 1)):
    print(f"{label:<22} {average_rework(cadence):>18.2f}")
# waterfall (once)                    11.36
# every 4 weeks                        5.29
# every 2 weeks                        3.78
# every week                           3.02

definition_of_done = ["code reviewed", "tests pass in CI", "acceptance criteria demonstrated", "documentation updated", "deployed to staging"]

def is_done(checks):
    missing = [c for c in definition_of_done if c not in checks]
    return not missing, missing

sprint = {
    "free shipping": {"code reviewed", "tests pass in CI", "acceptance criteria demonstrated", "documentation updated", "deployed to staging"},
    "coupon codes": {"code reviewed", "tests pass in CI", "acceptance criteria demonstrated"},
    "gift wrap": {"code reviewed"},
}
for story, checks in sprint.items():
    done, missing = is_done(checks)
    print(f"{story:<14} {'DONE' if done else 'not done':<9} missing: {len(missing)}")
# free shipping  DONE      missing: 0
# coupon codes   not done  missing: 2
# gift wrap      not done  missing: 4

cards = [  # (column, card, votes)
    ("went well", "pairing on the payment bug", 5),
    ("went well", "the demo produced a real change request", 3),
    ("went well", "on-call handover notes", 1),
    ("went badly", "flaky tests blocked three merges", 7),
    ("went badly", "review requests waited two days", 6),
    ("went badly", "acceptance criteria on story 14 were unclear", 4),
    ("went badly", "standup overran", 1),
]
by_column = {}
for column, card, votes in cards:
    by_column.setdefault(column, []).append((votes, card))
for column in sorted(by_column):
    print(f"{column}: {sum(v for v, _ in by_column[column])} votes in total")
# went badly: 18 votes in total
# went well: 9 votes in total

problems = sorted(by_column["went badly"], reverse=True)
top_two = problems[:2]
actions = [
    {"problem": top_two[0][1], "action": "quarantine the three flakiest tests and fix them", "owner": "Sana", "due": "next Friday"},
    {"problem": top_two[1][1], "action": "agree a 4 hour review target and a review rota", "owner": "Omar", "due": "Wednesday"},
]
for a in actions:
    assert a["owner"] and a["due"], "an action without an owner and a date will not happen"
    print(f"- {a['action']} (for: {a['problem']}; {a['owner']}, {a['due']})")
# - quarantine the three flakiest tests and fix them (for: flaky tests blocked three merges; Sana, next Friday)
# - agree a 4 hour review target and a review rota (for: review requests waited two days; Omar, Wednesday)
```

</details>

1. Run `check_requirement` on these two and rewrite each so it returns `ok`: "Reports load quickly." and "The API is reliable."
2. Write a Given / When / Then scenario for "a coupon `SAVE10` takes 10 percent off an order, and cannot be used twice on the same order", and run it with the `Scenario` class.
3. `parse_story("As a user I want dark mode.")` returns `None`. Find the two things missing from the sentence and write a version that parses.
4. Run `invest_report` on a story with `estimate_days` of 8, one acceptance criterion and no dependencies. Which letters fail, and how would you fix the story?
5. In the rework model, compare waterfall with weekly reviews when `p_wrong` is 0.1 and when it is 0.4. Does the ratio between the two stay the same?
6. Add the entry `"security scan clean"` to the definition of done and re-run `is_done` on the checks of "free shipping". Which stories are still done?

<details>
<summary>Solutions</summary>

1. Both lack a number, and the second also contains a vague word.
   ```python no-run
   for text in ("Reports load quickly.", "The API is reliable.",
                "Reports open in under 2 seconds for 95% of requests.",
                "The API is available for 99.9% of minutes in a month."):
       print(check_requirement(text) or "ok", "<-", text)
   # ['no number to measure against'] <- Reports load quickly.
   # ["vague word 'reliable'", 'no number to measure against'] <- The API is reliable.
   # ok <- Reports open in under 2 seconds for 95% of requests.
   # ok <- The API is available for 99.9% of minutes in a month.
   ```
   Note that "quickly" is not on the vague list, so the linter only catches the missing number there. A linter is a prompt for a human conversation, not a replacement for it.
2. ```python no-run
   def apply_coupon(total, code, used=False):
       if code == "SAVE10" and not used:
           return round(total * 0.9, 2)
       return total

   coupon = (Scenario("SAVE10 takes ten percent off once")
             .given("an order of 80", lambda c: c.update(total=80))
             .when("SAVE10 is applied", lambda c: c.update(after=apply_coupon(c["total"], "SAVE10")))
             .then("the total is 72", lambda c: c["after"] == 72.0)
             .when("SAVE10 is applied a second time", lambda c: c.update(again=apply_coupon(c["after"], "SAVE10", used=True)))
             .then("nothing more is taken off", lambda c: c["again"] == c["after"]))
   print(coupon.run()[1])
   # Scenario: SAVE10 takes ten percent off once
   #   [ok]      Given an order of 80
   #   [ok]      When SAVE10 is applied
   #   [ok]      Then the total is 72
   #   [ok]      When SAVE10 is applied a second time
   #   [ok]      Then nothing more is taken off
   ```
3. The sentence is missing the comma after the user type and, more importantly, the "so that ..." reason (the value).
   ```python no-run
   print(parse_story("As a night-time reader, I want dark mode, so that the screen does not hurt my eyes."))  # {'who': 'night-time reader', 'what': 'dark mode', 'why': 'the screen does not hurt my eyes'}
   ```
   The missing "so that" is the important part: without it nobody can judge whether the story is valuable or what a cheaper alternative would be.
4. ```python no-run
   story = {"text": ready["text"], "estimate_days": 8, "criteria": ["one example"], "depends_on": []}
   print([k for k, v in invest_report(story).items() if v is False])  # ['Small']
   ```
   Only "Small" fails. Split the story into two slices of about 3 days (for example "free shipping for standard delivery" and "express delivery pricing"), each with its own criteria.
5. ```python no-run
   for p in (0.1, 0.4):
       wf, weekly = average_rework(None, p), average_rework(1, p)
       print(f"p_wrong {p}: waterfall {wf:.2f}, weekly {weekly:.2f}, ratio {wf / weekly:.1f}")
   # p_wrong 0.1: waterfall 4.47, weekly 1.19, ratio 3.7
   # p_wrong 0.4: waterfall 18.08, weekly 4.81, ratio 3.8
   ```
   The ratio is almost the same: the expected cost scales with the number of wrong assumptions, and the benefit comes from the review cadence. What changes is the absolute saving, which is larger when more assumptions are wrong.
6. ```python no-run
   definition_of_done.append("security scan clean")
   for story, checks in sprint.items():
       print(story, is_done(checks)[0])
   # free shipping False
   # coupon codes False
   # gift wrap False
   ```
   No story is done any more, because none of them recorded the new check. A changed definition of done applies to new work; existing items need the check added (or an explicit decision to grandfather them).

</details>

### Flow Metrics, Little's Law and the DORA Four

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import math
import random
import statistics
from collections import Counter
from datetime import datetime

items = [  # (id, requested, started, finished)
    ("A", 0, 1, 4), ("B", 0, 2, 5), ("C", 1, 4, 8), ("D", 2, 5, 7), ("E", 3, 6, 17),
    ("F", 4, 8, 11), ("G", 5, 9, 13), ("H", 6, 10, 14), ("I", 8, 12, 18), ("J", 9, 13, 16),
]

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

per_week = Counter(f // 5 for _, _, _, f in items)                  # 5 working days per week

def wip_on(day):
    return sum(1 for _, _, s, f in items if s <= day < f)

def cumulative(day, which):
    index = {"arrived": 1, "started": 2, "finished": 3}[which]
    return sum(1 for item in items if item[index] <= day)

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

for limit in (1, 2, 3, 6, 12, 24):
    wip, throughput, cycle = simulate_flow(limit)
    print(f"{limit:>5} {wip:5.1f} {throughput:11.3f} {cycle:6.2f} {wip / throughput:15.2f}")
#     1   1.0       0.499   2.00            2.00
#     2   2.0       1.000   2.00            2.00
#     3   3.0       1.496   2.01            2.01
#     6   6.0       1.496   4.01            4.01
#    12  12.0       1.496   8.02            8.02
#    24  24.0       1.496  16.04           16.05

for limit in (3, 6, 12, 24):
    clean = simulate_flow(limit)
    costly = simulate_flow(limit, overhead=0.03)
    print(f"{limit:>5} {clean[1]:>25.3f} {costly[1]:>31.3f} {costly[2]:>23.2f}")
#     3                     1.496                           1.407                    2.13
#     6                     1.496                           1.270                    4.73
#    12                     1.496                           0.997                   12.03
#    24                     1.496                           0.743                   32.27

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

by_week = {}
for d in deployments:
    by_week.setdefault(d["deployed"].isocalendar().week, []).append(d)
for week in sorted(by_week):
    group = by_week[week]
    print(f"{week:>4} {len(group):>8} {statistics.median(hours(d['deployed'] - d['commit']) for d in group):>16.1f} {sum(d['failed'] for d in group):>9}")
#   10        3             19.0         1
#   11        3             23.0         0
#   12        2             17.0         1
#   13        2             25.0         0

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

</details>

1. A board has 30 items in progress and the team finishes 5 items per week. What is the average cycle time? What would it be with a WIP limit of 10, if throughput stayed at 5 per week? If cycle time is 4 days and WIP is 12, what is the throughput?
2. For the ten `items` in section 2, what share of the total lead time (summed over all items) was spent waiting before the work started?
3. Run `simulate_flow` with 4 workers for limits 4 and 8. Before you run it, predict the throughput and the cycle time for each, then check.
4. Using the deployment records, count deployments per ISO week and find which week had the most.
5. Change the release train so it leaves every Monday at 09:00 (hour 9 of each week) instead of Thursday at 12:00. What is the mean lead time now, and why is it different from the Thursday train?
6. Re-run the velocity demonstration with inflation of 4% per sprint instead of 8%. What does the reported velocity reach in sprint 12?

<details>
<summary>Solutions</summary>

1. By Little's law, cycle time = WIP / throughput.
   ```python no-run
   print(30 / 5, 10 / 5, 12 / 4)  # 6.0 2.0 3.0
   ```
   Six weeks, then two weeks: the team finishes work at the same rate, but each item is delivered three times sooner. For the last case throughput = WIP / cycle time = 12 / 4 = 3 items per day.
2. ```python no-run
   waiting = sum(s - r for _, r, s, _ in items)
   total_lead = sum(f - r for _, r, _, f in items)
   print(waiting, total_lead, round(waiting / total_lead, 2))  # 32 75 0.43
   ```
   Just under half (32 of 70 days) of the customers' elapsed time was spent waiting for someone to start. That share is often called the "queue" part of lead time, and it is what a WIP limit and a shorter backlog shrink.
3. With 4 workers the saturation point is 4 items in progress, so a limit of 4 should reach about 4 x 0.5 = 2 items per day with a cycle time near 2 days, and a limit of 8 should give the same throughput with a cycle time near 4 days.
   ```python no-run
   for limit in (4, 8):
       wip, throughput, cycle = simulate_flow(limit, workers=4)
       print(limit, round(throughput, 2), round(cycle, 2), round(wip / throughput, 2))
   # 4 2.0 2.0 2.0
   # 8 2.0 3.99 3.99
   ```
4. ```python no-run
   per_week = Counter(d["deployed"].isocalendar().week for d in deployments)
   print(sorted(per_week.items()))  # [(10, 3), (11, 3), (12, 2), (13, 2)]
   ```
   Weeks 10 and 11 had three deployments each, and weeks 12 and 13 had two each.
5. ```python no-run
   monday = [9 + 168 * k for k in range(6)]
   waits = lead_times(commits, monday)
   print(round(statistics.fmean(waits), 1), max(waits))  # 113.1 168
   ```
   The mean is higher (113.1 hours against 78.9 for Thursday) even though the cadence is the same. Commits only happen on weekdays, so a Monday 09:00 departure makes almost every commit wait for the *next* Monday (up to a week), while a mid-week departure lets everything committed from Monday to Thursday morning leave within days. Only the phase of the schedule changed, which is why release managers pick the departure time with care.
6. ```python no-run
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

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Requirements and Delivery Methods](01-requirements-and-delivery-methods.md) · [Flow Metrics, Little's Law and the DORA Four](02-flow-metrics-littles-law-and-dora.md)
