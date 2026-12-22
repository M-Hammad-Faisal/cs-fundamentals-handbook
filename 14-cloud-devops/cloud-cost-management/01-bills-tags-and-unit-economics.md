# Bills, Tags And Unit Economics

**Prerequisites:** [Python fundamentals](../../00-foundations/python-fundamentals/README.md); you only need dictionaries and lists.

A cloud bill is a long list of small charges. This lesson turns such a list into answers: what drives the cost, who it belongs to, and whether each unit of business (an order, a user, a report) is getting cheaper or dearer. **All prices here are invented**, in a made-up currency called credits (`cr`). Real prices differ by provider, region and date.

## 1. In plain words

Think of a shared flat's electricity bill. The total tells you little. You want to know which appliance uses the most (cost drivers), whose room it is (allocation), and what it costs per meal cooked (unit economics).

| Word | Meaning |
|------|---------|
| Cost driver | The thing whose quantity makes the charge grow |
| Line item | One row of the bill: resource, quantity, price |
| Tag (label) | A key and value attached to a resource, such as `team=search` |
| Allocation | Deciding which team or product pays each charge |
| Shared cost | A charge that serves everyone, such as a common network |
| Unit cost | Cost divided by a business measure |
| Budget | An amount you expect to spend, with alerts near it |

## 2. Where the money goes

Most bills have a few families of charge.

| Family | Grows with | Easy to forget |
|--------|-----------|----------------|
| Compute | Machine size x hours running | Machines left on at night |
| Storage | Gigabytes x months | Old snapshots and unattached disks |
| Data transfer | Gigabytes moved, especially out of a region or provider | Chatty services in different zones |
| Requests and operations | Number of calls | Millions of tiny reads |
| Managed services | Varies: capacity, throughput, logs | Verbose logging |

Each line item is `quantity x unit price`. Store money as integers (hundredths of a credit) so that sums are exact.

```python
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
print(len(bill), "lines, total", cr(total))  # 8 lines, total 923.20 cr
```

## 3. Find the biggest drivers first

Group, sort, and look at the top. A common pattern is that a few items make up most of the total.

```python
from collections import defaultdict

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
```

Compute is about half of this bill and requests are under 4%, so halving the number of requests would change almost nothing. **Effort should follow money.**

## 4. Tags: who owns this?

Without tags, the bill cannot be split by team. Tags are only useful if they are **consistent**: `Shop` and `shop` are two different teams to a computer. Write the rules down and check them, ideally when the resource is created (for example in infrastructure as code).

```python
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
print(f"fully tagged spend: {tagged / total:.1%}")
# old-snap    60.00 cr  missing team, missing env
# cdn        200.00 cr  unknown team 'Shop'
# api         36.00 cr  missing env
# fully tagged spend: 67.9%
```

"Fully tagged spend" (coverage) is a simple health measure. Weigh it by **money**, not by the number of resources: one untagged database matters more than twenty untagged test queues.

## 5. Allocation, including shared costs

First give each line to its owner, with anything unclear in `unallocated`. Never hide it by spreading it silently: a visible bucket creates pressure to fix it.

```python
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
```

`lower()` repaired the `Shop` spelling in the report. Fix the tag at the source too.

The `platform` team runs the shared network. Should its cost stay there, or be **charged back** to the teams that use it? Two common splits:

```python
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
```

Proportional splitting is easy to explain but makes a big team pay more even if it barely uses the network. A split by real usage (bytes, requests) is fairer and costs more to measure. Pick one, publish it, and keep it stable. Rounding can leave the parts a hundredth away from the whole, so check the sum in real reports.

**Showback** means only showing teams their costs; **chargeback** means moving the money in their budgets. Showback is usually the gentler first step.

## 6. Unit economics

A rising bill is not bad if the business rises faster. Divide cost by something the business cares about.

```python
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
```

February's bill rose but each order got **cheaper**. March is the warning: cost grew much faster than orders. That is a question to investigate, not yet a verdict (a new feature or a one-off migration could explain it).

Split the bill into a **fixed** part (paid even with no customers) and a **variable** part (grows with use):

```python
def unit_cost(orders, fixed=5_000, variable_per_order=0.12):
    return (fixed + variable_per_order * orders) / orders

for orders in [10_000, 50_000, 250_000]:
    print(f"{orders:>7} orders: {unit_cost(orders):.3f} cr each")
#   10000 orders: 0.620 cr each
#   50000 orders: 0.220 cr each
#  250000 orders: 0.140 cr each
```

As volume grows, the fixed part is spread thinner and the unit cost approaches the variable cost. Compare this with the income per order to know whether growth helps.

## 7. Budgets, forecasts and anomaly alerts

Do not wait for the invoice. Watch daily spend and flag a day well above the recent normal. The median is a good "normal" because one spike does not drag it.

```python
from statistics import median

daily = [400, 410, 395, 405, 420, 415, 400, 980, 405, 430]

def anomalies(series, window=5, factor=1.5):
    flagged = []
    for i in range(window, len(series)):
        normal = median(series[i - window:i])
        if series[i] > factor * normal:
            flagged.append((i + 1, series[i], normal))
    return flagged

print(anomalies(daily))  # [(8, 980, 405)]

def month_forecast(spent_days, days_in_month=30):
    return sum(spent_days) / len(spent_days) * days_in_month

print(f"{month_forecast(daily):.0f} cr against a budget of 12000 cr")  # 13980 cr against a budget of 12000 cr
```

Day 8 is flagged. The forecast is the average so far multiplied out; the spike pushes it up, which is why a forecast should be read together with the anomaly list. A slow leak (a few per cent more each day) slips under a spike detector, so also compare month with month.

## 8. In real systems

- Providers offer cost reports, billing exports you can query, budgets and alerts. Names and features differ and change.
- Billing data usually arrives with a delay, so an alert is not instant. Hard limits on size and count protect you sooner.
- Tags often do not apply to past charges, and some charges cannot be tagged at all. Plan for an unallocated bucket.
- The people who cause a cost should be able to see it, ideally in the same place they see latency and errors.

## 9. Common mistakes

- Optimising a small line because it is easy, while a large one is untouched.
- Free-text tags with no allowed list.
- Hiding unallocated spend by spreading it over everyone.
- Watching only the total, never the cost per unit of business.
- Alerting at 100% of budget, when it is too late to act.
- Forgetting data transfer when designing across zones or regions.

## 10. Two real-world examples

**The forgotten test environment.** A team copies production for a week of testing and tags nothing. Months later the copy still runs. A rule that every resource needs an owner and an expiry date, checked automatically, would have flagged it.

**Cheaper per user, dearer in total.** A product's bill doubles over a year while its active users triple. Finance asks for cuts; engineering shows that cost per user fell, so the discussion moves to whether the growth is profitable.

## 11. Practice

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

## 12. Check yourself

1. Name four families of cloud charge and what each grows with.
2. Why should you sort costs before optimising?
3. What makes tags useful rather than decorative?
4. Why keep an `unallocated` bucket visible?
5. What is the difference between showback and chargeback?
6. Why can a rising bill be good news?
7. What kind of problem does a spike detector miss?

<details>
<summary>Answers</summary>

1. Compute (size x time), storage (gigabytes x time), data transfer (gigabytes moved), requests (calls).
2. To spend effort where the money is.
3. Required keys, allowed values and automatic checks.
4. It shows how much cannot be explained and pushes someone to fix it.
5. Showback reports costs; chargeback moves money between budgets.
6. If the business grows faster, cost per unit falls.
7. A slow, steady increase.

</details>

[Back to Cloud And DevOps](../README.md)
