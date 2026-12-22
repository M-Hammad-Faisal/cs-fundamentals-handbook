# Requirements, Agile Delivery and Flow

Software projects fail less from bad code than from building the wrong thing, finding out late, and letting work pile up unfinished. This topic covers how teams decide what "done" means, organise delivery in short feedback loops, and measure how work flows.

## Detailed lessons

- [Requirements and delivery methods](01-requirements-and-delivery-methods.md): functional and non-functional requirements, user stories, executable Given/When/Then criteria, UML in two diagrams, waterfall vs Scrum vs Kanban, definition of done, a worked retrospective
- [Flow metrics, Little's law and the DORA four](02-flow-metrics-littles-law-and-dora.md): lead time and cycle time, cumulative flow, Little's law simulation, WIP limits, trunk-based development vs release trains, DORA metrics from deployment records, Goodhart's law

The rest of this page is the concept overview and quick reference.

## 1. The concept in one picture

Building software is a loop: **decide** what to build, **build** a small piece, **show** it to someone, **learn**, and decide again. Everything in this topic is about making that loop short, cheap and measurable.

```text
  idea --> requirement --> small slice --> working software --> feedback
    ^                                                              |
    +--------------------- re-plan, re-order <---------------------+
```

Analogy: cooking for guests you have never met. You do not cook the whole banquet and hope. You send out a small plate, watch faces, and adjust the next plate. The shorter the time between a plate leaving the kitchen and a reaction, the fewer wasted ingredients.

Three questions organise the topic:

| Question | Tools |
|----------|-------|
| What exactly should we build, and how do we know it is right? | requirements, user stories, acceptance criteria, definition of done |
| How do we organise the work so that mistakes are found early? | waterfall, Scrum, Kanban, release styles |
| How do we know the process is healthy? | flow metrics (WIP, throughput, cycle time), Little's law, DORA metrics |

## 2. Requirements: what and how well

A **functional requirement** says what the system does. A **non-functional requirement** says how well: speed, availability, security, accessibility, maintainability. The test of a good requirement is that two people can independently check it and agree.

| Weak | Strong |
|------|--------|
| "The site must be fast." | "95% of checkout requests respond in under 300 ms." |
| "Users can reset passwords." | "Given a registered email, when the user requests a reset, then a link valid for 30 minutes is sent." |

A **user story** (As a ..., I want ..., so that ...) is a reminder for a conversation. **Acceptance criteria** pin down that conversation as examples. The most useful examples are executable: the same sentence a product owner reads is a test that runs in CI.

```python
def apply_free_shipping(subtotal):
    return 0.0 if subtotal >= 50 else 4.99

def test_baskets_from_50_ship_free():
    assert apply_free_shipping(50) == 0.0                           # the boundary is part of the requirement
    assert apply_free_shipping(49.99) == 4.99

test_baskets_from_50_ship_free()
print("acceptance example passes")  # acceptance example passes
```

If someone changes the rule to "over 50" the example fails loudly and the argument happens before release, not after. The **definition of done** is a different list: a quality bar shared by every story (reviewed, tested, documented, deployed), as opposed to acceptance criteria which belong to one story.

## 3. Ways of organising delivery

| | Waterfall | Scrum | Kanban |
|---|-----------|-------|--------|
| Shape | phases in order, once | fixed-length sprints | continuous flow |
| Feedback | at the end | every sprint review | any time |
| Main control | the plan | the sprint goal | WIP limits |
| Good when | requirements are stable and mistakes are costly | a product is being discovered | work arrives unpredictably |

None of these is "the right one". Many teams run sprints for planning and Kanban-style limits for flow, and regulated teams iterate inside phase gates. The deciding factor is **how expensive a wrong assumption is, and how fast you can find out**.

Scrum adds a small set of events: sprint planning, a daily standup, a sprint review (show the increment) and a retrospective (improve the process). The retrospective is the one most often skipped and the one with the best return, provided it ends with actions that have an owner and a date.

## 4. Flow: WIP, throughput, cycle time

- **WIP** (work in progress): items started, not finished.
- **Throughput**: items finished per unit of time.
- **Cycle time**: from started to finished. **Lead time**: from requested to finished (what the customer feels).

**Little's law** ties them together for any stable system: `WIP = throughput x cycle time`. Knowing any two gives the third:

```python
def littles_law(wip=None, throughput=None, cycle_time=None):
    if wip is None:
        return throughput * cycle_time
    if throughput is None:
        return wip / cycle_time
    return wip / throughput

print(littles_law(wip=30, throughput=5))                            # cycle time in weeks
# 6.0
print(littles_law(wip=10, throughput=5))  # 2.0
print(littles_law(throughput=5, cycle_time=2))                      # WIP needed for a 2-week cycle time
# 10
```

The practical consequence is that **starting more work does not finish more work**. Once the team is saturated, extra items only queue, and every item gets slower. That is the reasoning behind Kanban's WIP limits and the slogan "stop starting, start finishing".

## 5. Why a team running at 100% is slow

Utilisation intuition is wrong in a specific way. If a team is booked at 100% there is no slack to absorb the urgent bug, the sick day or the review request, so waiting time explodes. Queueing theory gives a simple model (a single server with random arrivals and service, the M/M/1 queue): the average time in the system is `service time / (1 - utilisation)`.

```python
service_days = 2.0                                                  # average hands-on time per item
for utilisation in (0.5, 0.7, 0.8, 0.9, 0.95, 0.99):
    cycle = service_days / (1 - utilisation)
    print(f"utilisation {utilisation:.0%}: average cycle time {cycle:6.1f} days ({cycle / service_days:4.1f} times the work itself)")
# utilisation 50%: average cycle time    4.0 days ( 2.0 times the work itself)
# utilisation 70%: average cycle time    6.7 days ( 3.3 times the work itself)
# utilisation 80%: average cycle time   10.0 days ( 5.0 times the work itself)
# utilisation 90%: average cycle time   20.0 days (10.0 times the work itself)
# utilisation 95%: average cycle time   40.0 days (20.0 times the work itself)
# utilisation 99%: average cycle time  200.0 days (100.0 times the work itself)
```

Going from 50% to 80% utilisation multiplies the cycle time by 2.5. Between 90% and 99% it grows tenfold. This is why teams keep deliberate slack and why a WIP limit is a feature, not a restriction.

## 6. Measuring delivery: the DORA four

The DORA research programme found that four measures, taken together, describe how well a team delivers:

| Metric | Measures | Kind |
|--------|----------|------|
| Deployment frequency | how often we release | speed |
| Lead time for changes | commit to production | speed |
| Change failure rate | share of releases that cause a failure | stability |
| Time to restore service | how fast we recover | stability |

The surprising finding is that speed and stability go **together**: small, frequent releases are easier to test, understand and undo. How you release matters as much as how you code: a weekly release train adds an average wait of several days to every change, while trunk-based development with feature flags can ship each merge within hours.

## 7. Goodhart's law: measure to learn, not to rank

When a measure becomes a target, it stops being a good measure. Story points per sprint, lines of code, tickets closed and deployments per week all have the same failure: people optimise the number. A team told to raise velocity will inflate its estimates; a team told to raise deployment frequency will ship empty changes. Use flow and DORA metrics for the team's own improvement, always next to an outcome measure (customer value, incidents), and be suspicious of any improvement that has no story behind it.

## 8. Where this appears in real systems

- **Backlog tools** (Jira, Linear, GitHub Projects): timestamps on items give cycle time and throughput; board columns give WIP.
- **CI/CD pipelines**: deployment records give the DORA metrics; automated acceptance tests (pytest, Playwright, Cypress) give executable requirements.
- **Observability**: non-functional requirements become service level objectives, measured in production.
- **Feature flags**: let unfinished work be merged and deployed without being visible, which makes trunk-based development possible.
- **Retrospectives and post-incident reviews**: the same improvement loop applied to the process and to failures.

## 9. Common mistakes

- Vague requirements, and non-functional requirements discovered only in production.
- Treating a story as a complete specification instead of a conversation starter.
- Splitting work by technical layer instead of by thin end-to-end slices.
- Ceremonies without feedback: a demo nobody outside the team attends changes nothing.
- Starting everything at once, then wondering why nothing finishes.
- Planning for 100% utilisation.
- Reporting averages instead of percentiles, and mixing different kinds of work in one chart.
- Using metrics to rank people or compare teams.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| Functional vs non-functional requirement? | What the system does vs how well it does it (speed, availability, security); both need measurable targets. |
| What makes a requirement testable? | A number or observable condition that two people can check and agree on. |
| What are acceptance criteria and the definition of done? | Criteria are per story (Given/When/Then examples); the definition of done is the shared quality bar every story must pass. |
| Waterfall, Scrum, Kanban in one line each? | Phases once in order; fixed sprints with a review and retrospective; continuous flow limited by WIP. |
| Lead time vs cycle time? | Lead time is request to finish (customer view); cycle time is start to finish. |
| What is Little's law? | Average WIP = throughput x average cycle time; so cutting WIP cuts cycle time when throughput is saturated. |
| Why is 100% utilisation a bad target? | Queues grow without bound as utilisation approaches 100%, so waiting time explodes. |
| Four DORA metrics? | Deployment frequency, lead time for changes (speed); change failure rate, time to restore service (stability). |
| Trunk-based development vs release train? | Merge and deploy small changes continuously behind flags vs ship on a fixed schedule; the train adds waiting time to lead time. |
| What is Goodhart's law? | When a measure becomes a target it stops being a good measure; use metrics to learn, not to rank. |

Back to the [part overview](../README.md).
