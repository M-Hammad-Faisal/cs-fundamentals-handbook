# Paxos: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What does single-decree Paxos achieve? | A group agrees on exactly one value that never changes, despite crashes and lossy networks |
| What are the three roles? | Proposer (drives), acceptor (promises and accepts, durable memory), learner (finds out the result) |
| What does phase 1 do? | `Prepare(b)` asks acceptors to promise nothing below `b` and to report their last accepted proposal |
| What does phase 2 do? | `Accept(b, v)` asks acceptors to accept `v`; a majority accepting the same ballot means `v` is chosen |
| Which value goes into phase 2? | The value of the highest-ballot accepted proposal among the promises, else the proposer's own |
| Why is it safe? | Any two majorities share an acceptor; that acceptor reveals an earlier chosen value, and the highest-ballot rule carries it forward |
| How many failures can it survive? | `f` of `2f + 1` acceptors (3 survive 1, 5 survive 2); an even count adds nothing |
| What must acceptors persist? | `promised` and `accepted`, flushed to disk before replying; losing them can choose two values |
| What breaks liveness? | Dueling proposers, heavy loss, too many failures; fix with a leader, random back-off and sound timeouts (FLP says it cannot be guaranteed) |
| What is a ballot? | A unique, totally ordered proposal number, usually `(round, proposer id)` |

## Pitfalls

- An acceptor that does not persist its promises and accepted values.
- Two proposers sharing a ballot number; make it (round, proposer id).
- Proposing your own value after promises reported an accepted one.
- Expecting liveness: dueling proposers can livelock without back-off or a leader.
- Testing only the happy path instead of a randomised safety test with message loss.

## Self-check

- **State the three requirements of single-decree consensus and what FLP says about them.** Agreement (no two different values chosen), validity (the chosen value was proposed by someone) and termination (a value is eventually chosen). FLP: with a fully asynchronous network and even one possible crash, no algorithm can guarantee termination, so Paxos keeps safety always and gives up liveness when the network misbehaves.
- **Name the three Paxos roles and give the committee analogy for each.** Proposers suggest values and drive the two phases (members bringing a motion). Acceptors make promises and accept proposals and are the fault-tolerant memory (voters with a notebook). Learners find out which value was chosen (the secretary reading the minutes).
- **What does an acceptor promise in phase 1, and when does it accept in phase 2?** In phase 1 it promises to ignore any ballot lower than the one in the `Prepare`, and reports the last proposal it accepted. In phase 2 it accepts an `Accept(b, v)` only if `b` is at least its current promise. Both are written to disk before replying.
- **Which value must a proposer send in phase 2, and why the **highest**-numbered one?** If any promise reported an accepted value, the value attached to the **highest** ballot among them; otherwise its own value. The acceptor shared with the earlier majority reports a ballot at least as high as the chosen one, and by induction every ballot from the chosen one up to the new one carries the same value, so the highest is the only safe choice.
- **Explain, using quorum intersection, why a value that has been chosen cannot be replaced.** A chosen value was accepted by a majority. Any later proposer needs promises from a majority, which overlaps the first. The shared acceptor accepted the value before it promised the later ballot (otherwise it would have refused the accept), so its promise reveals the value (or a higher-ballot proposal with the same value) and the proposer must carry it forward.
- **In the hand trace, why was `blue` (accepted by `A0`) not chosen, and what happened to it?** Only one of three acceptors accepted it, which is not a majority. `P2`'s prepare reached `A1` and `A2`, which had accepted nothing, so `P2` proposed `red`; `A0`'s `blue` was overwritten by `red` when `P2`'s `Accept` finally arrived.
- **Which of the two promises, safety or liveness, may fail under heavy message loss, and which must not?** Liveness may fail (no decision while the network is too lossy); safety must not (never two values chosen), whatever the loss.
- **Why can a delayed `Accept` from an old ballot never cause harm?** The acceptor refuses any `Accept` whose ballot is below its promise, using only its own state and the message's ballot. Late delivery makes no difference to that rule.
- **What does a duplicated `Prepare` do in this simulator, and how do you make the acceptor idempotent?** It answers with a `Nack` because `b > promised` is false, which can make the proposer restart. An idempotent acceptor answers a repeated `Prepare` of the same ballot with the same `Promise`.
- **Why does an exact half-and-half partition of an even-sized cluster stall everyone?** Each half has exactly half the acceptors, not more than half, so neither side can collect a majority of promises. With an odd size one side always has a majority.
- **What exactly does an acceptor lose if it does not persist its state, and why can that break safety?** Its `promised` ballot and its `accepted` proposal. After a restart it may promise or accept something it had already ruled out, and it no longer reports a value that was chosen, so a later proposer's majority can miss the chosen value and propose a different one.
- **What is dueling-proposers livelock and why does a random back-off help but not guarantee progress?** Two proposers keep stealing each other's promises with ever higher ballots so no `Accept` round completes. Random waiting makes it likely that one proposer runs both phases alone, but it cannot make that certain (FLP), and it adds delay in the worst case.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Paxos Step by Step](01-the-protocol-step-by-step.md) · [Paxos Under Faults](02-faults-safety-testing-and-liveness.md)
