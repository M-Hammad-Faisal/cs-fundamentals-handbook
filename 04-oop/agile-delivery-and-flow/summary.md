# Requirements, Agile Delivery and Flow: One-Page Summary

## Key facts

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

## Pitfalls

- Treating Scrum ceremonies as the goal instead of fast feedback.
- Vague requirements with no numbers, so nobody can tell when they are met.
- Starting more work when work is stuck: high work in progress makes every item slower (Little's law).
- Treating velocity or deployment count as a performance target (Goodhart's law).
- Measuring only throughput and ignoring lead time and quality.

## Self-check

- **What is the difference between a functional and a non-functional requirement? Give one example of each.** A functional requirement says what the system does (a customer can pay by card); a non-functional requirement says how well (checkout responds in under 300 ms for 95 percent of requests).
- **Why should a requirement contain a number or an observable condition?** Without a measurable target nobody can say whether it was met, so it becomes an argument of opinions instead of a check.
- **Why is a user story called "a reminder for a conversation"?** The sentence is too short to specify behaviour; its value is to trigger the discussion in which the details and acceptance criteria are agreed.
- **Name the six INVEST letters and say which one a program cannot check.** Independent, Negotiable, Valuable, Estimable, Small, Testable. Negotiable (whether the story is open to discussion about how to deliver it) needs a human.
- **Why write acceptance criteria as Given / When / Then examples, ideally as automated tests?** Concrete examples remove ambiguity, double as tests, and fail loudly when the code or the understanding is wrong; automating them keeps the requirement true over time.
- **What does a scenario outline add compared with a single scenario?** One template plus a table of examples, so many input and output combinations (especially boundaries) are specified and tested in a compact, reviewable form.
- **What is the difference between lead time and cycle time, and which one does the customer feel?** Cycle time runs from "started" to "finished"; lead time runs from "requested" to "finished" and so includes waiting in the backlog. The customer feels lead time.
- **State Little's law and explain why limiting WIP shortens cycle time without changing throughput.** Average WIP = throughput x average cycle time (cycle time = WIP / throughput). Once the team's capacity is saturated, extra items only wait in a queue, so throughput stays the same while cycle time grows with WIP; lowering WIP removes the waiting.
- **How do you read a cumulative flow diagram, and what does a widening band between "started" and "finished" mean?** The vertical gap between two cumulative lines is the number of items in that stage (WIP between started and finished); the horizontal gap is roughly how long items spend there. A widening band means items are entering that stage faster than they leave it, so WIP and cycle time are growing.
- **Why can a WIP limit even raise throughput in a real team?** Fewer items in flight means less context switching and fewer hand-offs, so people finish things faster and make fewer mistakes; the simulation with an overhead term showed throughput falling as WIP grew.
- **Why does a release train raise lead time for changes even when the code is identical?** A finished change waits for the next departure, and that wait is part of the time from commit to production, so the longer the interval between departures, the longer the average and worst-case lead time.
- **Name the four DORA metrics and say which two measure speed and which two measure stability.** Deployment frequency and lead time for changes measure speed; change failure rate and time to restore service measure stability.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Requirements and Delivery Methods](01-requirements-and-delivery-methods.md) · [Flow Metrics, Little's Law and the DORA Four](02-flow-metrics-littles-law-and-dora.md)
