# Cloud Cost Management

In the cloud, engineering choices turn directly into money, every hour. This page shows how to see where it goes, who owns it and how to spend less without breaking things. All prices are invented (`cr`, for credits).

## Detailed lessons

- [Bills, tags and unit economics](01-bills-tags-and-unit-economics.md): cost drivers, tag checks, allocating shared costs, cost per order and anomaly alerts
- [Rightsizing, purchase options and storage lifecycle](02-rightsizing-commitments-and-storage-lifecycle.md): sizing from measurements, commitment break-even, spot interruptions and tiering

The rest of this page is the concept overview and quick reference.

## 1. The idea

A bought server is one large payment. A rented cloud is a **meter**: it runs while the resource exists, whether or not anyone uses it, like a taxi waiting outside. Cost management is reading the meter, knowing who hired the taxi and deciding whether the trip was worth it.

It is a shared job. Engineers choose sizes and designs; finance sees the bill; product knows what the work is worth. The practice of bringing them together is often called **FinOps**.

## 2. Cost drivers

Every charge is roughly `quantity x unit price`.

| Family | Grows with | Typical waste |
|--------|-----------|---------------|
| Compute | Size x hours | Idle or oversized machines |
| Storage | Gigabytes x months | Old snapshots, unattached disks |
| Data transfer | Gigabytes moved | Traffic across regions or zones |
| Requests | Number of calls | Polling, chatty designs |
| Logs and metrics | Volume and retention | Debug logging left on |

```python
usage = {"compute": (2000, 0.08), "storage": (5000, 0.02), "transfer": (900, 0.05)}
costs = {name: qty * price for name, (qty, price) in usage.items()}
total = sum(costs.values())
for name, cost in sorted(costs.items(), key=lambda kv: -kv[1]):
    print(f"{name:<9}{cost:7.2f} cr  {cost / total:.0%}")
# compute   160.00 cr  52%
# storage   100.00 cr  33%
# transfer   45.00 cr  15%
```

Start with the biggest line.

## 3. Tagging and allocation

A **tag** is a key and value on a resource, such as `team=search`. Agree a small required set (owner, environment, service), allow only listed values and check them automatically. Costs that serve everyone are **shared**: split them by a published rule, such as in proportion to direct spend. Keep what you cannot attribute in a visible `unallocated` bucket.

```python
spend = [("shop", 60), ("search", 30), (None, 10)]
tagged = sum(c for team, c in spend if team) / sum(c for _, c in spend)
print(f"allocated: {tagged:.0%}")
# allocated: 90%
```

## 4. Rightsizing and switching off

Measure, then size for a high percentile of real use plus headroom. Check CPU **and** memory. Delete what nobody uses, and stop non-production machines outside working hours. Where load changes a lot, scale automatically instead of guessing one size.

```python
def size_for(p95_cores, headroom=0.30, sizes=(2, 4, 8, 16)):
    need = p95_cores * (1 + headroom)
    return next((s for s in sizes if s >= need), sizes[-1])

for p95 in [1.2, 2.4, 7.0]:
    print(f"p95 {p95} cores -> {size_for(p95)} vCPU")
# p95 1.2 cores -> 2 vCPU
# p95 2.4 cores -> 4 vCPU
# p95 7.0 cores -> 16 vCPU
```

A sensible order of work is:

1. Delete what is unused.
2. Switch off what is idle part of the time.
3. Rightsize what remains.
4. Only then commit to the steady part.

## 5. How you buy

| Option | Trade | Use for |
|--------|-------|---------|
| On-demand | Full price, total freedom | Unpredictable work |
| Commitment | Discount for a long promise | The steady base |
| Spot | Large discount, may be reclaimed | Restartable work |

A commitment with discount `d` pays off only if you use it more than `1 - d` of the time.

```python
for discount in [0.2, 0.4, 0.6]:
    print(f"{discount:.0%} discount -> break-even use {1 - discount:.0%}")
# 20% discount -> break-even use 80%
# 40% discount -> break-even use 60%
# 60% discount -> break-even use 40%
```

## 6. Storage lifecycle

Old data is usually read rarely. **Lifecycle rules** move it to cheaper classes and eventually delete it. Cheaper to keep means dearer or slower to read, so look at access patterns, per-object fees and minimum storage periods, and respect retention duties.

| Class | Store | Read | Typical content |
|-------|-------|------|-----------------|
| Hot | Dearest | Cheap and fast | Current files |
| Warm | Middle | A fee per read | Last quarter's reports |
| Cold | Cheapest | Dear, may be slow | Archives and old backups |

```python
def action(age_days):
    if age_days >= 365:
        return "delete"
    if age_days >= 90:
        return "cold"
    return "warm" if age_days >= 30 else "hot"

print([action(a) for a in [1, 45, 200, 400]])
# ['hot', 'warm', 'cold', 'delete']
```

## 7. Unit economics

The total bill alone cannot say whether things are good. Divide by a business measure.

```python
for month, cost, users in [("May", 9000, 3000), ("Jun", 12000, 5000)]:
    print(f"{month}: {cost / users:.2f} cr per user")
# May: 3.00 cr per user
# Jun: 2.40 cr per user
```

The bill rose by a third while the cost per user fell. That is usually healthy. Also compare it with the income per user.

## 8. Keeping it under control

- A **budget** with alerts well before the limit, and a forecast.
- **Anomaly detection** on daily spend, plus a monthly trend check.
- Limits on size and count, so a mistake or a loop cannot grow without end.
- Cost shown next to the team's other dashboards, and reviewed regularly.

## 9. Common mistakes

- Saving on small lines and ignoring the big one.
- Committing before removing waste.
- Forgetting data transfer and logging.
- Cutting the spare capacity that survives failures.
- Spending a week of engineering to save a trivial sum.
- Treating cost as a one-off clean-up instead of a habit.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| What drives a charge? | Quantity used times unit price |
| Where do I start? | The largest lines of the bill |
| Why tag resources? | To know who owns each cost |
| What about shared costs? | Split by a published rule; show what is unallocated |
| How do I rightsize? | High percentile of measured use plus headroom, CPU and memory |
| When to commit? | For the steady base, when use exceeds 1 minus the discount |
| When to use spot? | Work that can be interrupted and repeated |
| What do lifecycle rules do? | Move or delete data automatically by age |
| What is a unit cost? | Cost divided by a business measure such as orders |
| How do I avoid surprises? | Budgets, anomaly alerts and size limits |

## Sources

- [FinOps Foundation: what is FinOps](https://www.finops.org/introduction/what-is-finops/): the practice
- [FinOps Foundation: invoicing and chargeback](https://www.finops.org/framework/capabilities/invoicing-chargeback/): showback versus chargeback
- [AWS: cost allocation tags](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html): tags for cost reports and their delay
- [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html): actual and forecast alerts
- [AWS Savings Plans](https://docs.aws.amazon.com/savingsplans/latest/userguide/what-is-savings-plans.html): commitment discounts
- [AWS: Spot interruption notices](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-instance-termination-notices.html): reclaimable capacity
- [Amazon S3 storage classes](https://aws.amazon.com/s3/storage-classes/): minimum storage periods and retrieval charges
- [Amazon S3: lifecycle transition constraints](https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-transition-general-considerations.html): small objects
- [Amazon EC2 on-demand pricing](https://aws.amazon.com/ec2/pricing/on-demand/): data transfer between zones
- [Amazon VPC pricing](https://aws.amazon.com/vpc/pricing/): NAT processing and public address charges

Back to the [part overview](../README.md).
