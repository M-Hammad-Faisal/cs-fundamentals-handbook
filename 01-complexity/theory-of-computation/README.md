# Theory of Computation

What simple machines can recognise, what no program can ever compute, and why some problems resist efficient solutions: automata, grammars, Turing machines, the halting problem, P versus NP.

## Detailed lessons

- [Automata, Regular Languages and Grammars: What Simple Machines Can Recognise](01-automata-languages-and-grammars.md)
- [Turing Machines, Decidability and NP-Completeness: What Can and Cannot Be Computed](02-turing-machines-decidability-and-np.md)

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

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

Back to the [part overview](../README.md).
