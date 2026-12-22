# Quality Attributes and Trade-offs

Features say what a system does; quality attributes say how well it must do it, and they shape the architecture more than any feature. This topic shows how to state them as testable targets and how to choose when they pull against each other.

## Detailed lessons

- [Quality scenarios and availability arithmetic](01-scenarios-and-availability.md): six-part scenarios, percentiles, nines, series and parallel availability
- [Trade-off analysis and the limits of scoring](02-trade-off-scoring.md): gates, weighted matrices, sensitivity, dominance and rank reversal

The rest of this page is the concept overview and quick reference.

## 1. The idea

Two shops sell the same goods online. One serves a village, one serves a country. Their feature lists match, yet their designs should not. The difference is in the qualities: load, uptime, how often the code changes, how sensitive the data is.

A requirement that shapes the structure like this is often called **architecturally significant**.

## 2. The common attributes

| Attribute | Question it answers | A way to measure it |
|-----------|--------------------|---------------------|
| Performance | How fast under load? | Latency percentile, requests per second |
| Availability | Is it usable when needed? | Share of successful requests in a window |
| Scalability | What happens with ten times the load? | Cost and latency as load grows |
| Modifiability | How hard is a likely change? | Modules and teams touched, days of work |
| Testability | Can we show it works? | Time to run a trustworthy check |
| Security | Who can do what, and what if they should not? | Threats mitigated, time to patch |
| Operability | Can we see and fix problems? | Time to detect and to recover |
| Cost | What do running and changing it cost? | Money per month, engineer time |

The standard ISO/IEC 25010 offers a longer catalogue of product quality characteristics; use it as a checklist, not a target list.

## 3. Make it testable

A useful statement names the **stimulus**, the **conditions** and the **measure**.

| Vague | Testable |
|-------|----------|
| "Fast search" | 95% of searches answer within 300 ms at 200 searches per second |
| "Reliable" | 99.9% of checkout requests succeed over 30 days |
| "Easy to extend" | A new payment provider touches one module and takes under a week |

## 4. Availability in four lines

Required parts multiply. Redundant copies multiply their failure chances. Both assume independence.

```python
a = 0.99
print(f"{a * a:.4f}")          # two parts, both needed
# 0.9801
print(f"{1 - (1 - a) ** 2:.4f}")   # two copies, either is enough
# 0.9999
print(round((1 - 0.999) * 30 * 24 * 60, 1))   # minutes of downtime allowed at 99.9% in 30 days
# 43.2
```

## 5. Trade-offs that come up again and again

| You want | You often pay with |
|----------|--------------------|
| Lower read latency (caches, copies) | Stale data, harder invalidation |
| Higher availability (redundancy) | Money, complexity, consistency questions |
| Independent deployment (services) | Network failures, harder debugging and transactions |
| Stronger security checks | Latency, friction for users and developers |
| Flexibility for future change | More indirection today, possibly for nothing |

During a network partition a replicated store must give up either consistency or availability; this is the CAP theorem, covered in [replication and sharding](../../11-distributed-systems/replication-sharding/README.md).

## 6. Choosing

1. Pick the few scenarios that matter most. If everything is top priority, nothing is.
2. Remove options that fail a must-have.
3. Remove options that another option beats everywhere.
4. Compare what is left, and test whether the winner survives changes to the weights.
5. Replace the biggest guess with a measurement or prototype.
6. Record the decision and what would change it.

A weighted total is a conversation aid. It is made of opinions, so a small gap between totals means "no clear winner".

### A small worked choice

A school needs a results page. Results day brings many visitors for a few hours.

| Option | Must-have: cost limit | Peak load | Effort |
|--------|-----------------------|-----------|--------|
| One larger server | Passes | Risky | Low |
| Pre-built static pages | Passes | Strong | Low to medium |
| Several services with autoscaling | Fails | Strong | High |

The third option fails a gate, so it is not scored. Between the first two, the deciding scenario is the peak: static pages can be served from a cache. The price is that a corrected mark appears only after the pages are rebuilt, so the team writes down an acceptable delay. That sentence is the trade-off.

### Who decides

The team can say what each option costs and gives. The person accountable for the service says which quality matters more. Keep those two jobs apart, or technical preference quietly becomes business priority.

## 7. In real systems

- Teams track availability and latency targets as service level objectives; see [observability](../../11-distributed-systems/observability/README.md).
- Targets are revisited: traffic, staff and laws change.
- Automated checks (sometimes called **fitness functions**) stop a quality from eroding, for example a test that fails when a latency budget or a dependency rule is broken. See [keeping architecture honest](../../04-oop/clean-architecture/02-keeping-architecture-honest.md).

### A target sheet

For each scenario that matters, keep one row where everyone can see it.

| Scenario | Target | Measured by | Owner |
|----------|--------|-------------|-------|
| Checkout latency | 99% under 800 ms over 30 days | Load balancer logs | Ordering team |
| Order durability | No accepted order lost | Daily reconciliation | Ordering team |
| Recovery | Service restored within 30 minutes | Restore drills | Operations |

A target without a measurement and an owner is a wish. The numbers above are illustrative, not recommendations.

## 8. Common mistakes

- Adjectives instead of numbers.
- Collecting targets nobody will measure.
- Copying the targets of a much larger system.
- Assuming redundant copies fail independently.
- Optimising a quality no user or owner asked for.

## 9. Where to go next

- [Observability and SLOs](../../11-distributed-systems/observability/README.md): measuring the targets
- [System design basics](../../09-interview-playbook/system-design-basics/README.md): applying them to a design

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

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

## Sources

- [Architecturally significant requirements](https://en.wikipedia.org/wiki/Architecturally_significant_requirements): the term
- [ISO/IEC 25010 (arc42 quality model summary)](https://quality.arc42.org/standards/iso-25010): the 25010 product quality characteristics
- [Software Architecture in Practice, chapter excerpt](https://people.ece.ubc.ca/matei/EECE417/BASS/ch04lev1sec4.html): the six parts of a quality attribute scenario
- [Site Reliability Engineering: Service Level Objectives](https://sre.google/sre-book/service-level-objectives/): SLOs, percentiles against averages
- [Site Reliability Engineering: Embracing Risk](https://sre.google/sre-book/embracing-risk/): nines, error budgets, limits of what users can notice
- [Availability (Wikipedia)](https://en.wikipedia.org/wiki/Availability): series, parallel and MTBF/MTTR formulas
- [Amazon Compute SLA](https://aws.amazon.com/compute/sla/): one provider's commitment and service credits
- [CAP theorem (Wikipedia)](https://en.wikipedia.org/wiki/CAP_theorem): consistency or availability during a partition
- [ATAM: Method for Architecture Evaluation (SEI)](https://www.sei.cmu.edu/documents/629/2000_005_001_13706.pdf): utility trees, sensitivity points, trade-off points and risks
- [Rank reversals in decision-making (Wikipedia)](https://en.wikipedia.org/wiki/Rank_reversals_in_decision-making): rank reversal
- [Level of measurement (Wikipedia)](https://en.wikipedia.org/wiki/Level_of_measurement): what ordinal scores do and do not say
- [Building Evolutionary Architectures: fitness function (Thoughtworks Radar)](https://www.thoughtworks.com/radar/techniques/architectural-fitness-function): fitness functions

Back to the [part overview](../README.md).
