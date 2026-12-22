# Skip Lists and Treaps: One-Page Summary

## Key facts

| Question | Answer |
|----------|--------|
| Why does a skip list work? | Each key is promoted to the next level with probability 1/2, giving expected `O(log n)` search without rebalancing. |
| What is the expected skip list node height? | `1/(1-p)`, which is 2 for `p = 1/2`; heights are geometric. |
| How do you search a skip list? | Start on the top lane, move right while the next key is smaller, then drop a level. |
| What is a treap? | A binary search tree on keys that is also a heap on random priorities. |
| Why is a treap balanced on sorted input? | Its shape depends only on the priorities, so it looks like a randomly built BST. |
| How is heap order repaired after insertion? | Rotate the new node up while its priority beats its parent's; in-order key order is preserved. |
| What do split and merge do? | Cut a treap at a key, or join two treaps whose key ranges do not overlap, both in expected `O(log n)`. |
| How do you get the k-th smallest key? | Store subtree sizes in a treap (or link widths in a skip list) and descend. |
| Worst-case cost? | `O(n)`, very unlikely with unpredictable random numbers. |

## Pitfalls

- **No maximum level.** A long run of heads creates an absurdly tall node. Cap the height (we use 16).
- **A bad `p`.** Keep `p` at 1/2, or 1/4 for fewer pointers. A `p` close to 1 wastes memory and time.
- **Starting each level from the head again.** Drop down from the node you reached; restarting throws the express lanes away.
- **Equal priorities** make the shape ambiguous. Draw from a wide range and never redraw for an existing node.
- **Rotating the wrong way.** A heavier left child needs `rotate_right`.
- **Forgetting `pull`** after changing children leaves wrong sizes.

## Self-check

- **Why is a skip list balanced without any rebalancing code?** Each key's height comes from independent coin flips, so on average half the keys appear on each next lane up. The lanes thin out like a balanced tree, whatever the insertion order.
- **What is the expected height of a node when `p = 1/2`, and what distribution describes node heights?** 2 (that is `1/(1-p)`); heights follow a geometric distribution: `P(height >= k+1) = 1/2^k`.
- **Where does a search start, and when does it drop down a level?** At the head on the highest level in use. It drops when the next key on the current level is not smaller than the target, or there is no next key.
- **What does `_predecessors` return, and which three operations use it?** For every level, the last node with a key smaller than the target. Search, insert and delete all use it.
- **Why is a range scan cheap in a skip list but not in a hash table?** Level 0 is a sorted linked list: jump to the start in `O(log n)` and follow pointers. A hash table has no key order.
- **What do you trade when you lower `p`?** Fewer pointers per key (less memory) for longer walks along each lane.
- **What two invariants does a treap maintain?** BST order on keys and max-heap order on random priorities.
- **What does a rotation preserve?** The in-order sequence of keys, so BST order survives while the heap order is repaired.
- **Why does a treap stay shallow when keys arrive in sorted order?** The shape depends only on the priorities (it equals a BST built in priority order), not on arrival order, so it behaves like a random BST with expected depth `O(log n)`.
- **How does deletion by rotation work?** The node is rotated down, lifting the child with the higher priority, until it has at most one child and can be cut out.
- **What do `split` and `merge` require and return?** `split(t, x)` returns the keys below `x` and the keys from `x` up. `merge(a, b)` needs every key of `a` to be smaller than every key of `b`.
- **What must each node store to answer "k-th smallest", and when is it updated?** The subtree size, recomputed whenever a node's children change.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Skip Lists](01-skip-lists.md) · [Treaps](02-treaps.md)
