# Skip Lists and Treaps

Two ways to keep data sorted and fast to search without the rebalancing rules of AVL or red-black trees. Both use random numbers so that they are balanced on average, whatever order the data arrives in.

## Detailed lessons

- [Skip lists](01-skip-lists.md): express lanes built by coin flips, range scans, choosing `p`
- [Treaps](02-treaps.md): a search tree that is also a heap, rotations, split and merge, k-th smallest

The rest of this page is the concept overview and quick reference.

## 1. The problem

You want a collection that changes all the time and still answers ordered questions.

| Need | Sorted list | Hash table | Plain BST | Skip list or treap |
|------|-------------|------------|-----------|--------------------|
| Find a key | `O(log n)` | `O(1)` average | `O(height)` | `O(log n)` expected |
| Insert or delete | `O(n)` (shifting) | `O(1)` average | `O(height)` | `O(log n)` expected |
| Next key, range scan | yes | no | yes | yes |
| Stays balanced on sorted input | not applicable | not applicable | **no** | yes, on average |

A plain binary search tree fed sorted keys becomes a chain: every search walks the whole list. Strictly balanced trees fix this with careful rules. Skip lists and treaps fix it with luck that is very reliable.

## 2. Why randomness helps

A bad case for a plain BST is caused by the **input order**, which the person sending the data controls. Here the shape depends on **random numbers the structure draws itself**, so sorted input is no worse than any other. It can still be unlucky, but the chance of a very unbalanced shape shrinks fast as `n` grows. Analogy: shuffling a deck before dealing means nobody can arrange the hand you get.

## 3. Skip lists in one picture

A skip list is a stack of sorted linked lists. Level 1 has every key. Each higher level has a random half of the level below.

```text
L3: head -------------------- 19 ------------- NONE
L2: head -------- 6 --------- 19 ----- 25 ---- NONE
L1: head -- 3 --- 6 --- 7 --- 19 -- 21 - 25 -- NONE
```

Search from the top: move right while the next key is smaller than the target, otherwise drop a level. How tall a new key is comes from coin flips:

```python
import random
from collections import Counter

rng = random.Random(1)

def height(max_level=16):
    h = 1
    while h < max_level and rng.random() < 0.5:
        h += 1
    return h

counts = Counter(height() for _ in range(1000))
print([counts[h] for h in range(1, 6)])
# [528, 235, 123, 54, 34]
```

About half the keys stop at height 1, a quarter at 2, and so on, so there are about two pointers per key.

## 4. Treaps in one picture

Every node has a key (ordered left to right) and a random priority (ordered top to bottom).

```text
              (19, 0.95)
             /          \
      (6, 0.80)        (25, 0.60)
       /     \          /
 (3, 0.30) (7, 0.50) (21, 0.10)
```

Given the priorities, the shape is completely fixed: the highest priority is the root, and the same rule repeats in each side.

```python
def build(items):
    """items: list of (key, priority). Returns a nested tuple (key, left, right)."""
    if not items:
        return None
    key, _ = max(items, key=lambda kv: kv[1])
    return (key,
            build([kv for kv in items if kv[0] < key]),
            build([kv for kv in items if kv[0] > key]))

def height_of(t):
    return 0 if t is None else 1 + max(height_of(t[1]), height_of(t[2]))

keys = range(1, 128)
r = random.Random(7)
print(height_of(build([(k, r.random()) for k in keys])))
# 13
print(height_of(build([(k, -k) for k in keys])))     # priorities that follow the key order: a chain
# 127
```

Random priorities give a shallow tree. Priorities that follow the keys give a chain of 127 nodes, the worst case. A perfect tree of 127 keys would have height 7.

## 5. Which one?

| Choose | When |
|--------|------|
| Skip list | you want simple ordered iteration, or concurrent access |
| Treap | you want split and merge, subtree summaries, or old versions |
| AVL or red-black tree | you need a worst-case guarantee |
| B-tree | the data is on disk or you care about memory locality |
| Hash table | you never ask an ordered question |

## 6. Where they appear

- **Redis** sorted sets are documented as using a skip list plus a hash table for larger sets.
- **LevelDB** uses a skip list for its in-memory write buffer.
- **Java** offers `ConcurrentSkipListMap`.
- **Treaps** are common in contest programming and in code that must cut and join sequences.

## 7. Testing a randomised structure

The shape differs from seed to seed, but the **answers** must not. So compare only answers with a simple reference, over many seeds (a *differential test*). Here the reference idea is shown with the standard library's `bisect`, which gives the same ordered answers as a skip list or treap (with `O(n)` insertion):

```python
import bisect

ordered = []
for key in [30, 10, 50, 20, 40]:
    bisect.insort(ordered, key)

print(ordered)
# [10, 20, 30, 40, 50]
print(ordered[bisect.bisect_left(ordered, 15):bisect.bisect_left(ordered, 45)])    # range scan [15, 45)
# [20, 30, 40]
print(ordered[2], bisect.bisect_left(ordered, 40))                                 # k-th smallest, rank
# 30 3
```

For small collections this sorted list is often the right answer in practice: shifting a few thousand items in a flat array is very fast. Reach for a skip list or treap when the collection is large and changes often.

## 8. Common mistakes

1. Calling `O(log n)` a guarantee. It is an expectation over the structure's own random choices.
2. Forgetting the level cap in a skip list.
3. Redrawing a height or priority for a node that already exists.
4. Using predictable random numbers where users can be hostile.
5. Testing with a single seed, or without comparing against a simple reference such as a Python `set`.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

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

Back to the [part overview](../README.md).
