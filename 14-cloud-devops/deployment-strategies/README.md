# Deployment Strategies

A deployment strategy is the plan for replacing a running version with a new one without hurting users. Good plans limit how many people a mistake reaches, and keep a way back.

## Detailed lessons

- [Rollout strategies and canary analysis](01-rollout-strategies-and-canary-analysis.md): recreate, rolling, blue-green and canary releases, blast radius, and automatic promote or rollback decisions
- [Feature flags, safe database changes and rollback](02-feature-flags-database-changes-and-rollback.md): flags, expand and contract migrations, backfills, rollback and roll forward

The rest of this page is the concept overview and quick reference.

## 1. The idea

Changing running software is like changing a wheel on a moving bus: users keep arriving while you work. Every strategy answers three questions.

1. **How much capacity** do I keep, and what extra do I pay?
2. **How many users** meet the new version before I know it works?
3. **How do I get back** if it does not?

It helps to separate two words. **Deploy**: the code is on the machines. **Release**: users are using it.

## 2. The four rollout strategies

| Strategy | How it works | Good | Bad |
|----------|--------------|------|-----|
| Recreate | stop all old, start all new | simple, never two versions | downtime |
| Rolling | replace a few copies at a time | little extra capacity | versions mix; rollback takes as long |
| Blue-green | run a second full environment, switch traffic | instant switch back | double capacity; shared data |
| Canary | send a small share to the new version, then more | small blast radius | needs traffic splitting and measurement |

```text
rolling      [old old old old] -> [new old old old] -> [new new old old] -> [new new new new]
blue-green   router -> blue(old)            then     router -> green(new)
canary       99% -> old, 1% -> new          then     95/5, 75/25, ... 0/100
```

### 2.1 A rolling update, step by step

The simplest version replaces one copy at a time and waits for it to be ready before touching the next.

```python
fleet = ["v1"] * 4
for i in range(len(fleet)):
    fleet[i] = "v2"
    print(f"step {i + 1}: {' '.join(fleet)}")
# step 1: v2 v1 v1 v1
# step 2: v2 v2 v1 v1
# step 3: v2 v2 v2 v1
# step 4: v2 v2 v2 v2
```

Steps 1 to 3 have **both** versions serving. That is the normal state during a rollout, not an edge case. Many tools can add extra copies first (a **surge**) so that capacity holds. How far it may dip is a setting: a Kubernetes Deployment by default allows both 25% surge and 25% unavailable.

### 2.2 Which one should I choose?

| Situation | Sensible choice |
|-----------|-----------------|
| Internal tool, a short outage is fine | recreate |
| Ordinary stateless web service | rolling |
| Two versions must never serve at once, and downtime is not allowed | blue-green |
| Risky change with plenty of traffic | canary, with automatic analysis |
| New behaviour you want to switch on for chosen users | feature flag, on top of any of these |

## 3. Why the blast radius matters

```python
def failed_requests(share_on_new_version, error_rate=0.10, requests=5000):
    return round(share_on_new_version * error_rate * requests)

for share in (1.0, 0.25, 0.01):
    print(share, failed_requests(share))
# 1.0 500
# 0.25 125
# 0.01 5
```

## 4. Deciding automatically

A canary is only useful if something looks at it. Compare it with the old version over the same period, ask for enough requests before trusting a result, and roll back without waiting for a person when it is clearly broken.

```python
def decide(base_rate, errors, total, enough=500, margin=0.005):
    if total < enough:
        return "wait"
    return "rollback" if errors / total > base_rate + margin else "promote"

print(decide(0.01, 3, 100))
print(decide(0.01, 11, 1000))
print(decide(0.01, 40, 1000))
# wait
# promote
# rollback
```

The fixed margin keeps this sketch short. The [first lesson](01-rollout-strategies-and-canary-analysis.md) replaces it with a statistical test.

## 5. Feature flags

A flag is an `if` whose answer comes from configuration. Code can be deployed switched off, switched on for a few, and switched off again without a rebuild.

```python
import hashlib

def enabled(flag, user, percent):
    return int(hashlib.sha256(f"{flag}:{user}".encode()).hexdigest(), 16) % 100 < percent

first = [u for u in range(200) if enabled("dark-mode", u, 10)]
later = [u for u in range(200) if enabled("dark-mode", u, 50)]
print(set(first) <= set(later))   # True
```

Raising the percentage never takes the feature away from someone who had it. Remove flags when they have done their job.

## 6. Changing the database

Old and new code share the data, so change it in compatible steps: **expand and contract**.

```text
add new column -> write both -> backfill -> read new -> stop writing old -> drop old
```

A tiny picture of why the backfill is needed:

```python
rows = [{"name": "Asha"}, {"name": "Ben"}]
rows.append({"name": "Chen", "full_name": "Chen"})       # written by the new code

print([r.get("full_name") for r in rows])   # [None, None, 'Chen']
for r in rows:
    r.setdefault("full_name", r["name"])                 # backfill the old rows
print([r.get("full_name") for r in rows])   # ['Asha', 'Ben', 'Chen']
```

Each arrow can be undone back to the previous step. Dropping is the step with no undo, so it comes last and late.

## 7. Rollback or roll forward

- **Roll back** when the old version can still work with today's data. It is usually the fastest fix.
- **Turn off the flag** if the fault is behind one.
- **Roll forward** when data has already changed in a way the old code cannot read.
- Some effects (emails, payments) cannot be undone, only compensated.

## 8. Where you meet this

Web services behind load balancers, [orchestrators](../../06-operating-systems/containers/02-images-networking-and-orchestration.md) that do rolling updates, mobile apps (where old versions stay installed for a long time, so servers must stay compatible), and delivery pipelines that run these steps for you. For what happens to requests while a copy shuts down, see [rolling deploys, retries and circuit breakers](../../11-distributed-systems/service-discovery/03-rolling-deploys-retries-and-circuit-breakers.md).

## 9. Common mistakes

- Treating blue-green as a full undo when the database is shared.
- A canary that nobody, and no program, is watching.
- Health checks that pass before the program can really serve.
- Renaming a column in one step.
- Never rehearsing the rollback.
- Leaving old flags in the code for years.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| Which strategy has downtime? | recreate |
| Which needs about double capacity? | blue-green |
| Which limits users exposed to a bad version? | canary (and percentage flags) |
| What must rolling and canary releases tolerate? | two versions running together on the same data |
| What should a canary be compared with? | a baseline running over the same period |
| What does a feature flag separate? | deploying code from releasing it |
| How do you rename a column safely? | expand, write both, backfill, switch reads, contract |
| When can you not simply roll back? | the data changed in a way old code cannot handle |
| What is blast radius? | how many users or requests a mistake can reach |

## Sources

- [Martin Fowler: BlueGreenDeployment](https://martinfowler.com/bliki/BlueGreenDeployment.html): blue-green
- [Martin Fowler: CanaryRelease](https://martinfowler.com/bliki/CanaryRelease.html): canary releases and the origin of the name
- [Google SRE Workbook: canarying releases](https://sre.google/workbook/canarying-releases/): comparing a canary with a control
- [Kubernetes: Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/): surge and unavailability defaults
- [NIST handbook: comparing two proportions](https://www.itl.nist.gov/div898/handbook/prc/section3/prc33.htm): the z-test
- [Evan Miller: How not to run an A/B test](https://www.evanmiller.org/how-not-to-run-an-ab-test.html): the risk of repeated checking
- [Feature Toggles](https://martinfowler.com/articles/feature-toggles.html): kinds of flag and their carrying cost
- [Martin Fowler: ParallelChange](https://martinfowler.com/bliki/ParallelChange.html): expand and contract
- [Martin Fowler: DarkLaunching](https://martinfowler.com/bliki/DarkLaunching.html): dark launches
- [PostgreSQL: ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html): locks taken by schema changes

Back to the [part overview](../README.md).
