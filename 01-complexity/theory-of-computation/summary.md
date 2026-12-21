# Theory of Computation: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What does a DFA remember? | Only which of a fixed number of states it is in, so it cannot count without bound. |
| What are regular languages? | Exactly the languages recognised by finite automata and described by regular expressions. |
| Why can a regex not match balanced brackets? | Nesting needs unbounded memory (a stack); a finite automaton cannot tell depth `i` from depth `j` once they share a state. |
| What does a context-free grammar add? | Recursive rules for nested structure; implemented by a pushdown automaton or a recursive-descent parser. |
| What is the Church-Turing thesis? | Anything computable by any reasonable procedure is computable by a Turing machine. |
| What does the halting problem say? | No program can decide, for every program and input, whether it eventually stops; so no tool can find all bugs. |
| What are P and NP? | P: solvable in polynomial time. NP: a yes-answer can be checked in polynomial time. Whether they are equal is open. |
| What is NP-complete? | In NP and at least as hard as every problem in NP; a fast algorithm for one would give one for all (SAT, clique, travelling salesman). |

## Pitfalls

- Using a regular expression to parse nested structure (HTML, JSON, bracketed expressions): finite automata cannot count.
- Nested quantifiers such as `(a+)+` on untrusted input in a backtracking regex engine (exponential time, ReDoS).
- Reading "NP" as "not polynomial": it means a yes-answer is checkable in polynomial time.
- Treating "NP-hard" as "impossible": many instances are easy and approximations and solvers work well; it only rules out a fast worst-case guarantee.
- Promising a linter or analyser that finds every bug or infinite loop: Rice's theorem makes that impossible, so tools must be approximate.
- Proving a problem hard by reducing it to a known hard problem, instead of reducing the known hard problem to it.
- Mixing up undecidable (no algorithm at all) with intractable (an algorithm exists but is too slow).

## Self-check

- **What is a formal "language", and what does it mean for a machine to recognise one?** A set of strings over an alphabet; a machine recognises it if it accepts exactly the strings in the set and rejects all others.
- **What can a DFA remember, and what is its limit?** Only which of a fixed, finite number of states it is in; so it cannot count without bound or remember arbitrarily long history.
- **What does an NFA allow that a DFA does not, and does it recognise more languages?** Several possible next moves (a choice); it accepts if any path accepts. It recognises the same languages as a DFA, but may need exponentially fewer states.
- **What is the relation between regular expressions and finite automata?** They describe exactly the same class of languages (the regular languages); a regex can be compiled into an automaton and back.
- **Why is `a^n b^n` not regular?** A DFA with `k` states cannot tell `a^i` from `a^j` once two counts lead to the same state, so it cannot match the number of `b`s to the number of `a`s for large `n`.
- **What does a context-free grammar add, and which tool implements it in code?** Recursive rules, which allow nested structure; implemented with a pushdown automaton or, in code, a recursive-descent parser (the call stack is the stack).
- **What are the parts of a Turing machine, and what does the Church-Turing thesis claim?** An unbounded tape, a read/write head, a finite set of states and rules; the thesis claims that anything computable by any reasonable procedure can be computed by a Turing machine.
- **State the halting problem, and give the idea of why it cannot be solved.** Given a program and an input, decide whether it stops. A program that did this could be fed a program built to do the opposite of whatever it predicts about itself, so any answer it gives is wrong: contradiction.
- **Why is halting called semi-decidable, and how does a timeout relate to it?** If the program halts, running it eventually shows that; if it does not, no finite run proves it. A timeout is a practical stand-in: it gives up with "unknown" after a step or time limit.
- **What do P and NP stand for informally, and how are they related?** P: problems solvable in polynomial time. NP: problems whose yes-answers can be checked in polynomial time. P is contained in NP; whether they are equal is the open P versus NP question.
- **What is a certificate? Give one for subset sum.** A short proof of a "yes" answer that can be checked quickly; for subset sum it is the list of chosen numbers, whose sum you simply add up.
- **What does a reduction from A to B tell you?** That if you can solve B you can solve A (translate A's inputs into B's), so B is at least as hard as A; used to prove new problems hard by reducing a known hard problem to them.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Automata, Regular Languages and Grammars](01-automata-languages-and-grammars.md) · [Turing Machines, Decidability and NP-Completeness](02-turing-machines-decidability-and-np.md)
