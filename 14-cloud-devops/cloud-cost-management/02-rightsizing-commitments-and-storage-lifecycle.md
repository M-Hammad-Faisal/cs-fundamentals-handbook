# Rightsizing, Purchase Options And Storage Lifecycle

**Prerequisites:** [bills, tags and unit economics](01-bills-tags-and-unit-economics.md).

Once you know where the money goes, there are four main levers: use less, choose the right size, choose how you buy, and move old data somewhere cheaper. This lesson simulates each. **All prices and discounts are invented**, in credits (`cr`); check real terms with your provider.

## 1. In plain words

Think about getting to work. Rightsizing is not buying a van to carry one person. A commitment is a season ticket: cheaper per ride, but paid whether you travel or not. Spot capacity is a standby seat: very cheap, and you can be bumped. Lifecycle rules are moving old papers from your desk to the loft.

| Word | Meaning |
|------|---------|
| Rightsizing | Matching the machine size to what the workload really needs |
| On-demand | Pay per unit of time, no promise either way |
| Commitment (reserved, savings plan) | Promise to pay for an amount over a long term, for a discount |
| Spot (preemptible) | Spare capacity at a discount that can be taken back at short notice |
| Storage class (tier) | A price and speed level for stored data |
| Lifecycle rule | Automatic moving or deleting of data by age |

## 2. Delete and switch off first

The cheapest resource is the one that does not exist. A development machine used only in working hours does not need to run all week.

```python
HOUR_PRICE = 0.08                      # invented, cr per hour for one small machine
always = 24 * 7
office = 10 * 5
print(f"always on {always * HOUR_PRICE:.2f}  office hours {office * HOUR_PRICE:.2f}  "
      f"saving {1 - office / always:.0%}")  # always on 13.44  office hours 4.00  saving 70%
```

Stopped machines may still be charged for their disks and addresses, so check the whole resource, not just the machine.

## 3. Rightsizing

Look at **measured** use over a representative period. Size for a high percentile plus headroom, not for the average (too small) or the single highest sample (too big). Check memory as well as CPU.

```python
import random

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
print(f"p95 cpu={percentile(cpu, 0.95):.2f} mem={percentile(mem, 0.95):.2f}")
print(f"now {now[0]} vCPU at {now[2]} cr/h, suggested {cpu_size[0]} vCPU "
      f"{cpu_size[1]} GiB at {cpu_size[2]} cr/h, saving {1 - cpu_size[2] / now[2]:.0%}")
# p95 cpu=2.40 mem=4.85
# now 16 vCPU at 0.64 cr/h, suggested 4 vCPU 8 GiB at 0.16 cr/h, saving 75%
```

What if memory, not CPU, is the tight one?

```python
heavy_mem = [m + 8 for m in mem]
print(rightsize(cpu, heavy_mem))  # (16, 32, 0.64)
```

The CPU would fit the smallest sizes, but memory forces a bigger one. A provider may offer memory-heavy shapes that fit better. Change size in steps, watch latency and errors, and keep a way back. Where load varies a lot, autoscaling is better than one fixed size.

## 4. On-demand, commitment and spot

| Way to buy | Price | Risk you take | Good for |
|------------|-------|---------------|----------|
| On-demand | Full | None | New, spiky or short-lived work |
| Commitment | Lower | Paying for capacity you stop using | The steady base load |
| Spot | Lowest, and it can vary | Interruption at short notice | Retryable, stateless, batch work |

A commitment is paid every hour, used or not. So it only wins if you use it more than a certain fraction of the time. With a discount `d` the **break-even utilisation** is `1 - d`.

```python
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
```

With a 40% discount, break-even is 60% use.

Now the real question: **how many machines** to commit to, when demand moves through the day? Try each level and take the cheapest.

```python
demand = ([4] * 8 + [10] * 10 + [6] * 6) * 30        # machines needed, each hour for 30 days

def cost_with_commit(level):
    committed = level * COMMITTED * len(demand)
    overflow = sum(max(0, d - level) for d in demand) * ON_DEMAND
    return committed + overflow

for level in [0, 4, 6, 8, 10]:
    print(f"commit {level:>2}: {cost_with_commit(level):8.1f} cr")
best = min(range(0, 11), key=cost_with_commit)
print("cheapest level:", best)
# commit  0:   5040.0 cr
# commit  4:   3888.0 cr
# commit  6:   3792.0 cr
# commit  8:   4056.0 cr
# commit 10:   4320.0 cr
# cheapest level: 6
```

The best level covers the part of the demand that is present more than 60% of the time. Demand is at least 6 machines for two thirds of the day (above break-even) but above 6 for only ten hours in 24 (below it). Committing to the peak is worse than a smaller commitment.

A warning: if the product shrinks or moves to a different machine type, the commitment stays. Commit to what you are confident of, and add more later.

## 5. Spot capacity and interruptions

Spot work can be interrupted, so it must be **restartable**: save progress (checkpoint) and make steps [idempotent](../serverless/02-queues-and-idempotent-handlers.md). The simulation below runs a job of 100 work units; each step may be interrupted, and on interruption progress returns to the last checkpoint.

```python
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
print(f"on-demand: {100 * ON_DEMAND:.0f} cr")
for every in [0, 25, 5]:
    steps = mean_steps(every)
    print(f"spot, checkpoint every {every:>2}: {steps:6.1f} steps, {steps * SPOT:5.1f} cr")
# on-demand: 100 cr
# spot, checkpoint every  0:  321.3 steps,  96.4 cr
# spot, checkpoint every 25:  130.6 steps,  39.2 cr
# spot, checkpoint every  5:  106.2 steps,  31.9 cr
```

Without checkpoints, a 2% interruption chance per step makes the whole job restart many times, which wipes out most of the discount. Frequent checkpoints keep the work close to 100 steps. Real checkpoints take time and storage too, which this model leaves out, so there is a best interval rather than "as often as possible". Also plan for spot capacity being unavailable: keep a fallback to on-demand for deadlines.

## 6. Storage lifecycle

Data is usually read less as it ages. Colder classes cost less to **store** and more to **read**, and often have a minimum storage period or retrieval delay.

```python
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
```

For 1,000 GB the cheapest class depends on how much you **read**. A rule by age is a guess that old data is rarely read; check the access pattern.

A lifecycle policy written as data, applied to objects by age:

```python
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
print(f"storage per month: {before:.1f} cr before, {after:.1f} cr after")
# today.log         0 d    50 GB -> hot
# last-month.log   45 d   400 GB -> warm
# spring.log      120 d   900 GB -> cold
# ancient.log     500 d  2000 GB -> delete
# storage per month: 67.0 cr before, 6.8 cr after
```

Deletion rules are powerful and permanent. Check legal retention duties and backups first, and try a new rule in report-only mode.

Watch for **many tiny objects**: moving them has a per-request fee and some classes charge a minimum size, so the move can cost more than it saves.

```python
def months_to_repay(objects, total_gb, fee_per_1000=0.05, save_per_gb=0.018):
    fee = objects / 1000 * fee_per_1000
    return fee / (total_gb * save_per_gb)

print(f"{months_to_repay(1_000, 1000):.3f} months")
print(f"{months_to_repay(10_000_000, 100):.0f} months")
# 0.003 months
# 278 months
```

## 7. In real systems

- Providers name their commitment and spot products differently, with different flexibility (machine family, region, term) and notice periods. Read the current terms.
- Managed databases, load balancers and logging have their own levers: instance size, retention period, sampling.
- Transfer charges can be reduced by keeping chatty services close together and by [caching at the edge](../../07-networking/load-balancing-cdn/README.md), but weigh that against resilience: a second zone costs money for a reason.
- Do the steps in order: remove waste, rightsize, then commit. Committing first locks in the waste.

## 8. Common mistakes

- Sizing from average CPU and ignoring memory, disk and network.
- Committing before rightsizing, or to the peak rather than the base.
- Running a single stateful database on spot capacity.
- Cold-tiering data that is read often.
- Deleting by age without checking retention rules.
- Saving money in a way that removes spare capacity needed for failures.

## 9. Two real-world examples

**Nightly video transcoding.** Jobs sit on a queue and each produces one output file. They run on spot machines; an interrupted job returns to the queue and is redone. On-demand machines are added only if the queue will miss the morning deadline.

**Log retention.** A team keeps every debug log for ever. They keep a short period in fast search, archive the audit logs for the legally required time and delete the debug logs. Cost falls, and searches get quicker too.

## 10. Practice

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

## 11. Check yourself

1. Why size from a high percentile rather than the average?
2. What is the trade you make with a commitment?
3. What must a job be able to do to run safely on spot?
4. When is a cold storage class a bad choice?
5. In what order should you apply the levers, and why?
6. Why can moving millions of small files to a cold tier cost more than it saves?
7. Why did committing to the peak cost more than committing to 6 machines?

<details>
<summary>Answers</summary>

1. The average hides busy periods; the percentile plus headroom covers them without paying for rare extremes.
2. A lower price in exchange for paying whether or not you use it.
3. Be interrupted and resume or repeat without harm.
4. When data is read often or needed immediately.
5. Remove waste, rightsize, then commit, so you do not lock in waste.
6. Per-object fees and minimum sizes add up.
7. The extra machines were needed for less than 60% of the time.

</details>

[Back to Cloud And DevOps](../README.md)
