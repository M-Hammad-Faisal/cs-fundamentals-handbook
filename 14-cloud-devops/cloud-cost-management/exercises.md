# Cloud Cost Management: Exercises

These problems go with the [Cloud Cost Management lesson](README.md). Try each one before opening its solution.

## Problems

### Bills, Tags And Unit Economics

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
from collections import defaultdict
from statistics import median

PRICES = {                       # invented, in hundredths of a credit
    "vm_hour": 8, "gb_month": 2, "egress_gb": 5, "million_requests": 40,
}

def line_cost(item):
    return item["quantity"] * PRICES[item["kind"]]

bill = [
    {"id": "web-1", "kind": "vm_hour", "quantity": 1460, "tags": {"team": "shop", "env": "prod"}},
    {"id": "web-2", "kind": "vm_hour", "quantity": 730, "tags": {"team": "shop", "env": "dev"}},
    {"id": "search", "kind": "vm_hour", "quantity": 2190, "tags": {"team": "search", "env": "prod"}},
    {"id": "photos", "kind": "gb_month", "quantity": 8000, "tags": {"team": "shop", "env": "prod"}},
    {"id": "old-snap", "kind": "gb_month", "quantity": 3000, "tags": {}},
    {"id": "cdn", "kind": "egress_gb", "quantity": 4000, "tags": {"team": "Shop", "env": "prod"}},
    {"id": "api", "kind": "million_requests", "quantity": 90, "tags": {"team": "search"}},
    {"id": "network", "kind": "vm_hour", "quantity": 1460, "tags": {"team": "platform", "env": "prod"}},
]

def cr(hundredths):
    return f"{hundredths / 100:.2f} cr"

total = sum(line_cost(i) for i in bill)

def group(items, key):
    sums = defaultdict(int)
    for item in items:
        sums[key(item)] += line_cost(item)
    return sorted(sums.items(), key=lambda kv: (-kv[1], kv[0]))

running = 0
for kind, cost in group(bill, lambda i: i["kind"]):
    running += cost
    print(f"{kind:<17}{cr(cost):>11}  {cost / total:6.1%}  running {running / total:6.1%}")
# vm_hour            467.20 cr   50.6%  running  50.6%
# gb_month           220.00 cr   23.8%  running  74.4%
# egress_gb          200.00 cr   21.7%  running  96.1%
# million_requests    36.00 cr    3.9%  running 100.0%

REQUIRED = ("team", "env")
TEAMS = {"shop", "search", "platform"}

def tag_problems(item):
    problems = [f"missing {key}" for key in REQUIRED if key not in item["tags"]]
    team = item["tags"].get("team")
    if team is not None and team not in TEAMS:
        problems.append(f"unknown team {team!r}")
    return problems

for item in bill:
    found = tag_problems(item)
    if found:
        print(f"{item['id']:<9} {cr(line_cost(item)):>10}  {', '.join(found)}")

tagged = sum(line_cost(i) for i in bill if not tag_problems(i))
# old-snap    60.00 cr  missing team, missing env
# cdn        200.00 cr  unknown team 'Shop'
# api         36.00 cr  missing env
# fully tagged spend: 67.9%

def owner(item):
    team = item["tags"].get("team", "").lower()
    return team if team in TEAMS else "unallocated"

direct = dict(group(bill, owner))
for team, cost in direct.items():
    print(f"{team:<12}{cr(cost):>11}")
# shop          535.20 cr
# search        211.20 cr
# platform      116.80 cr
# unallocated    60.00 cr

def split_shared(direct, shared="platform", method="proportional"):
    result = {t: c for t, c in direct.items() if t not in (shared, "unallocated")}
    pool = direct.get(shared, 0)
    base = sum(result.values())
    names = sorted(result)
    for name in names:
        share = result[name] / base if method == "proportional" else 1 / len(names)
        result[name] += round(pool * share)
    return result

for method in ["proportional", "even"]:
    shares = split_shared(direct, method=method)
    print(method, {t: cr(c) for t, c in sorted(shares.items())})
# proportional {'search': '244.25 cr', 'shop': '618.95 cr'}
# even {'search': '269.60 cr', 'shop': '593.60 cr'}

months = [("Jan", 12_000, 40_000), ("Feb", 14_500, 52_000), ("Mar", 19_000, 55_000)]
previous = None
for name, cost_cr, orders in months:
    unit = cost_cr / orders
    change = "" if previous is None else f"  ({unit / previous - 1:+.1%})"
    print(f"{name}  cost {cost_cr:>6} cr  orders {orders:>6}  per order {unit:.3f} cr{change}")
    previous = unit
# Jan  cost  12000 cr  orders  40000  per order 0.300 cr
# Feb  cost  14500 cr  orders  52000  per order 0.279 cr  (-7.1%)
# Mar  cost  19000 cr  orders  55000  per order 0.345 cr  (+23.9%)

def unit_cost(orders, fixed=5_000, variable_per_order=0.12):
    return (fixed + variable_per_order * orders) / orders

for orders in [10_000, 50_000, 250_000]:
    print(f"{orders:>7} orders: {unit_cost(orders):.3f} cr each")
#   10000 orders: 0.620 cr each
#   50000 orders: 0.220 cr each
#  250000 orders: 0.140 cr each

daily = [400, 410, 395, 405, 420, 415, 400, 980, 405, 430]

def anomalies(series, window=5, factor=1.5):
    flagged = []
    for i in range(window, len(series)):
        normal = median(series[i - window:i])
        if series[i] > factor * normal:
            flagged.append((i + 1, series[i], normal))
    return flagged

def month_forecast(spent_days, days_in_month=30):
    return sum(spent_days) / len(spent_days) * days_in_month
```

</details>

1. A line has 500 `egress_gb`. What does it cost in this price table?
2. Which tag problems does `{"team": "Search"}` have?
3. Split a shared 300 cr over teams with direct costs 100 cr and 200 cr, proportionally and evenly.
4. Fixed cost 2,000 cr, variable 0.05 cr per report. What is the unit cost at 10,000 reports and at 100,000?
5. Why use a median rather than a mean for the "normal" in anomaly detection?
6. Which measure would you divide by for a video-hosting service, and why is "number of servers" a bad one?

<details>
<summary>Solutions</summary>

1. 500 x 5 = 2500 hundredths, that is 25.00 cr.
2. `env` is missing and `Search` is not in the allowed list.
3. Proportional: 200 and 400 cr in total (shares of 100 and 200). Even: 250 and 350 cr.
4. (2000 + 500) / 10000 = 0.25 cr. (2000 + 5000) / 100000 = 0.07 cr.
5. One earlier spike would raise a mean and hide the next one; the median barely moves.
6. Something customers receive, such as hours watched or videos stored. Server count is part of the cost, not the value.

</details>

### Rightsizing, Purchase Options And Storage Lifecycle

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import random

HOUR_PRICE = 0.08                      # invented, cr per hour for one small machine
always = 24 * 7
office = 10 * 5
print(f"always on {always * HOUR_PRICE:.2f}  office hours {office * HOUR_PRICE:.2f}  "
      f"saving {1 - office / always:.0%}")  # always on 13.44  office hours 4.00  saving 70%

SIZES = [(2, 4, 0.08), (4, 8, 0.16), (8, 16, 0.32), (16, 32, 0.64)]  # vCPU, GiB, cr/hour

def percentile(values, q):
    ordered = sorted(values)
    return ordered[min(len(ordered) - 1, int(q * len(ordered)))]

def rightsize(cpu_used, mem_used, q=0.95, headroom=0.30):
    need_cpu = percentile(cpu_used, q) * (1 + headroom)
    need_mem = percentile(mem_used, q) * (1 + headroom)
    for cpu, mem, price in SIZES:
        if cpu >= need_cpu and mem >= need_mem:
            return cpu, mem, price
    return SIZES[-1]

rng = random.Random(3)
cpu = [rng.uniform(0.5, 2.5) for _ in range(1000)]       # cores actually busy
mem = [rng.uniform(2.0, 5.0) for _ in range(1000)]       # GiB actually used
now = SIZES[3]
cpu_size = rightsize(cpu, mem)
print(f"now {now[0]} vCPU at {now[2]} cr/h, suggested {cpu_size[0]} vCPU "
      f"{cpu_size[1]} GiB at {cpu_size[2]} cr/h, saving {1 - cpu_size[2] / now[2]:.0%}")
# p95 cpu=2.40 mem=4.85
# now 16 vCPU at 0.64 cr/h, suggested 4 vCPU 8 GiB at 0.16 cr/h, saving 75%

heavy_mem = [m + 8 for m in mem]

ON_DEMAND, COMMITTED = 1.00, 0.60       # invented cr per machine-hour

def pair_cost(used_fraction):
    hours = 730
    return used_fraction * hours * ON_DEMAND, hours * COMMITTED

for used in [0.3, 0.6, 0.9]:
    od, com = pair_cost(used)
    best = "commit" if com < od else "on-demand" if od < com else "same"
    print(f"used {used:.0%}: on-demand {od:6.1f}  commitment {com:6.1f}  -> {best}")
# used 30%: on-demand  219.0  commitment  438.0  -> on-demand
# used 60%: on-demand  438.0  commitment  438.0  -> same
# used 90%: on-demand  657.0  commitment  438.0  -> commit

demand = ([4] * 8 + [10] * 10 + [6] * 6) * 30        # machines needed, each hour for 30 days

def cost_with_commit(level):
    committed = level * COMMITTED * len(demand)
    overflow = sum(max(0, d - level) for d in demand) * ON_DEMAND
    return committed + overflow

for level in [0, 4, 6, 8, 10]:
    print(f"commit {level:>2}: {cost_with_commit(level):8.1f} cr")
best = min(range(0, 11), key=cost_with_commit)
# commit  0:   5040.0 cr
# commit  4:   3888.0 cr
# commit  6:   3792.0 cr
# commit  8:   4056.0 cr
# commit 10:   4320.0 cr
# cheapest level: 6

def run_job(units, interrupt_chance, checkpoint_every, seed):
    rng = random.Random(seed)
    done = saved = steps = 0
    while done < units:
        steps += 1
        if rng.random() < interrupt_chance:
            done = saved
            continue
        done += 1
        if checkpoint_every and done % checkpoint_every == 0:
            saved = done
    return steps

def mean_steps(every, runs=200):
    return sum(run_job(100, 0.02, every, seed) for seed in range(runs)) / runs

SPOT = 0.30                              # invented cr per step; on-demand is 1.00
for every in [0, 25, 5]:
    steps = mean_steps(every)
    print(f"spot, checkpoint every {every:>2}: {steps:6.1f} steps, {steps * SPOT:5.1f} cr")
# on-demand: 100 cr
# spot, checkpoint every  0:  321.3 steps,  96.4 cr
# spot, checkpoint every 25:  130.6 steps,  39.2 cr
# spot, checkpoint every  5:  106.2 steps,  31.9 cr

TIERS = {                      # invented: (cr per GB-month, cr per GB read)
    "hot": (0.020, 0.000),
    "warm": (0.010, 0.010),
    "cold": (0.002, 0.050),
}

def monthly(tier, gb, read_gb):
    store, read = TIERS[tier]
    return gb * store + read_gb * read

for read_gb in [0, 500, 2000]:
    row = {t: round(monthly(t, 1000, read_gb), 2) for t in TIERS}
    print(f"read {read_gb:>4} GB/month: {row}  cheapest={min(row, key=row.get)}")
# read    0 GB/month: {'hot': 20.0, 'warm': 10.0, 'cold': 2.0}  cheapest=cold
# read  500 GB/month: {'hot': 20.0, 'warm': 15.0, 'cold': 27.0}  cheapest=warm
# read 2000 GB/month: {'hot': 20.0, 'warm': 30.0, 'cold': 102.0}  cheapest=hot

def tier_for(age_days, policy):
    name = "hot"
    for min_age, target in policy:
        if age_days >= min_age:
            name = target
    return name

POLICY = [(30, "warm"), (90, "cold"), (365, "delete")]   # sorted by age

objects = [("today.log", 0, 50), ("last-month.log", 45, 400),
           ("spring.log", 120, 900), ("ancient.log", 500, 2000)]

before = after = 0.0
for name, age, gb in objects:
    tier = tier_for(age, POLICY)
    before += gb * TIERS["hot"][0]
    after += 0 if tier == "delete" else gb * TIERS[tier][0]
    print(f"{name:<15}{age:>4} d {gb:>5} GB -> {tier}")
# today.log         0 d    50 GB -> hot
# last-month.log   45 d   400 GB -> warm
# spring.log      120 d   900 GB -> cold
# ancient.log     500 d  2000 GB -> delete
# storage per month: 67.0 cr before, 6.8 cr after

def months_to_repay(objects, total_gb, fee_per_1000=0.05, save_per_gb=0.018):
    fee = objects / 1000 * fee_per_1000
    return fee / (total_gb * save_per_gb)

# 0.003 months
# 278 months
```

</details>

1. A discount of 25% gives what break-even utilisation?
2. A machine is needed 8 hours a day. With the invented prices (1.00 on-demand, 0.60 committed), which is cheaper?
3. Using `rightsize`, what size do you get if CPU p95 is 3 cores and memory p95 is 3 GiB?
4. Which of these suit spot: a payment database, an image-resizing batch, a stateless web tier with spare on-demand nodes?
5. 2,000 GB, 100 GB read per month: compare `hot` and `warm`.
6. Why should deletion rules be tried in report-only mode first?

<details>
<summary>Solutions</summary>

1. 75%.
2. 8 of 24 hours is 33% use, below 60%, so on-demand.
3. CPU need 3.9, memory need 3.9: the 4 vCPU, 8 GiB size.
4. The batch job, and part of the web tier. Not the payment database.
5. Hot: 2000 x 0.020 = 40 cr. Warm: 2000 x 0.010 + 100 x 0.010 = 21 cr.
6. Deletion cannot be undone, and a wrong age or filter could remove data you need.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Bills, Tags And Unit Economics](01-bills-tags-and-unit-economics.md) · [Rightsizing, Purchase Options And Storage Lifecycle](02-rightsizing-commitments-and-storage-lifecycle.md)
