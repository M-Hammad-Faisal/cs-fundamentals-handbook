# Infrastructure As Code: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| What is infrastructure as code? | Cloud objects described in versioned files and created by a tool |
| Declarative or imperative? | Declarative says what should exist; imperative says what to do |
| How is the order decided? | References form a graph; create in topological order, delete in reverse |
| What is a plan? | A preview of the changes that modifies nothing |
| What is state? | The record linking names in files to real objects |
| What is drift? | Reality differing from the record, often from manual edits |
| When is a resource replaced? | When a property that cannot be edited in place changes |
| What is a module? | A reusable group of resources with inputs |
| What is immutable infrastructure? | Replacing servers with new images instead of patching them |

## Pitfalls

- Approving a plan without reading it, especially lines that replace or delete.
- Changing things in the console and forgetting to update the files.
- Committing the state file to Git, or keeping it only on one laptop.
- Renaming a resource in the files. To the tool that is one delete and one create, unless you tell it the object moved.
- One giant state for everything, so every change risks everything and plans are slow.
- Writing passwords directly into the files instead of referring to a secret store ([secrets and supply chain](../../10-security/secrets-and-supply-chain/README.md)).

## Self-check

- **What is the difference between a script of steps and a description of desired state?** A script says what to do and may do it twice; a description says what should exist, and the tool computes only the missing steps.
- **Where does the dependency graph come from?** From references between resources.
- **What does the state hold, and why can the tool not do without it?** The link between names in the files and real ids, plus the last applied properties. Without it the tool cannot match objects or know what to delete.
- **When is a resource replaced rather than updated?** When a property that the provider cannot edit in place changes.
- **Why is state saved after each call?** So that a failure part way leaves an accurate record and a second run finishes the job.
- **What is drift, and what are the two ways to resolve it?** A difference between recorded state and reality. Revert reality by applying, or accept it by editing the files.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Infrastructure As Code](01-build-a-toy-planner.md)
