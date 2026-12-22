# Treaps: a Search Tree Balanced by Random Priorities

**Prerequisites:** [trees](../trees/README.md) (binary search trees, rotations), [expected value](../../00-foundations/math-for-cs/probability-distributions-and-bayes.md), [Big-O](../../01-complexity/big-o/README.md). Related: [skip lists](01-skip-lists.md), [balanced trees](../trees/03-balanced-trees-avl.md).

## 1. In plain words

A **treap** is a *tree* plus a *heap* in one structure. Each node has a **key** and a random **priority**. Keys obey the binary search tree rule (smaller left, larger right). Priorities obey the heap rule (a parent's priority beats its children's). Think of seating people in alphabetical order from left to right, while the boss of each group is whoever drew the highest lottery ticket.

Here is the key fact: for a given set of keys and distinct priorities, **exactly one** shape satisfies both rules. It is the shape you would get by inserting the keys *in order of priority*, highest first. Because the priorities are random, that is the shape of a BST built from a random insertion order, no matter in what order the keys really arrived. Random BSTs have expected depth about `2 ln n` and height `O(log n)` with high probability. (The treap is usually credited to Aragon and Seidel, from the late 1980s and 1990s.)

## 2. Rotations

**Insertion** adds the node as an ordinary BST leaf, then **rotates** it upwards while its priority beats its parent's. A rotation changes the shape but preserves the in-order key order:

```text
      y                x
     / \              / \
    x   C    -->     A   y        rotate_right(y); rotate_left is the mirror image
   / \                  / \
  A   B                B   C
```

**Deletion** rotates the node down (always lifting the child with the stronger priority) until it has at most one child, then removes it.

## 3. The code

```python
import math
import random

class TreapNode:
    __slots__ = ("key", "prio", "left", "right")
    def __init__(self, key, prio):
        self.key, self.prio = key, prio
        self.left = self.right = None

def rotate_right(y):          #       y              x
    x = y.left                #      / \            / \
    y.left = x.right          #     x   C   -->    A   y
    x.right = y               #    / \                / \
    return x                  #   A   B              B   C

def rotate_left(x):           #     x                  y
    y = x.right               #    / \                / \
    x.right = y.left          #   A   y      -->     x   C
    y.left = x                #      / \            / \
    return y                  #     B   C          A   B

class Treap:
    def __init__(self, seed=0):
        self.rng = random.Random(seed)
        self.root = None
        self.size = 0

    def insert(self, key):
        added = [False]
        def go(node):
            if node is None:
                added[0] = True
                return TreapNode(key, self.rng.random())      # random priority, drawn once
            if key < node.key:
                node.left = go(node.left)
                if node.left.prio > node.prio:                # heap rule broken: rotate the child up
                    node = rotate_right(node)
            elif key > node.key:
                node.right = go(node.right)
                if node.right.prio > node.prio:
                    node = rotate_left(node)
            return node
        self.root = go(self.root)
        self.size += added[0]
        return added[0]

    def delete(self, key):
        removed = [False]
        def go(node):
            if node is None:
                return None
            if key < node.key:
                node.left = go(node.left)
            elif key > node.key:
                node.right = go(node.right)
            else:
                removed[0] = True
                if node.left is None:  return node.right
                if node.right is None: return node.left
                if node.left.prio > node.right.prio:          # rotate the stronger child above, push the node down
                    node = rotate_right(node)
                    node.right = go(node.right)
                else:
                    node = rotate_left(node)
                    node.left = go(node.left)
            return node
        self.root = go(self.root)
        self.size -= removed[0]
        return removed[0]

    def __contains__(self, key):
        node = self.root
        while node is not None:
            if key == node.key: return True
            node = node.left if key < node.key else node.right
        return False

    def __iter__(self):
        stack, node = [], self.root
        while stack or node:
            while node:
                stack.append(node); node = node.left
            node = stack.pop()
            yield node.key
            node = node.right

    def check(self):
        """Both invariants: BST order on keys, max-heap order on priorities."""
        def go(node, lo, hi):
            if node is None: return
            assert lo < node.key < hi
            for child in (node.left, node.right):
                assert child is None or child.prio <= node.prio
            go(node.left, lo, node.key); go(node.right, node.key, hi)
        go(self.root, float("-inf"), float("inf"))

def depths(root):
    """Depth of every node (root = 1), computed without recursion."""
    out, stack = [], [(root, 1)] if root else []
    while stack:
        node, d = stack.pop()
        out.append(d)
        for c in (node.left, node.right):
            if c: stack.append((c, d + 1))
    return out

class PlainBST:
    def __init__(self):
        self.root = None
    def insert(self, key):
        new = TreapNode(key, 0)
        if self.root is None:
            self.root = new; return
        node = self.root
        while True:
            side = "left" if key < node.key else "right"
            if getattr(node, side) is None:
                setattr(node, side, new); return
            node = getattr(node, side)


n = 1000
plain, treap = PlainBST(), Treap(seed=3)
for k in range(n):                                # keys arrive already sorted: the worst case for a plain BST
    plain.insert(k); treap.insert(k)
treap.check()
dp, dt = depths(plain.root), depths(treap.root)
print(max(dp), round(sum(dp) / n, 1))
# 1000 500.5
print(max(dt), round(sum(dt) / n, 1))
# 21 12.3
print(round(2 * math.log(n), 1), round(math.log2(n), 1))
# 13.8 10.0
```

Sorted insertion turns the plain BST into a linked list of height 1000 with average depth about 500. The treap on the same input has height 21 and average depth 12.3; the printed `2 ln n` and `log2 n` show the theory is in the right range. (Depth counts the root as 1.)

## 4. Differential test

```python
def differential_treap(seed, ops=4000, universe=300):
    rng = random.Random(seed)
    t, ref = Treap(seed=seed), set()
    for step in range(ops):
        k, op = rng.randrange(universe), rng.choice(["ins", "ins", "del", "has"])
        if op == "ins":
            assert t.insert(k) == (k not in ref); ref.add(k)
        elif op == "del":
            assert t.delete(k) == (k in ref); ref.discard(k)
        else:
            assert (k in t) == (k in ref)
        if step % 400 == 0:
            t.check()                                    # BST order and heap order both hold
    t.check()
    assert list(t) == sorted(ref) and t.size == len(ref)
    return len(ref)

print([differential_treap(s) for s in range(5)])
# [208, 201, 197, 204, 198]
```

It checks 4000 operations per seed against a `set`, runs `check()` (BST order and heap order on the whole tree) every 400 steps, and compares the in-order walk with the sorted reference.

## 5. Split and merge: the other way to write a treap

Two operations are enough to build everything, with no rotations:

- **split(tree, x)** cuts a treap into "keys below `x`" and "keys `x` and above".
- **merge(a, b)** joins two treaps when every key in `a` is smaller than every key in `b`. The root with the higher priority wins and the other tree is merged into one of its sides.

If each node also stores the **size** of its subtree, the treap answers "what is the k-th smallest?" and "how many keys are below `x`?" in `O(log n)`. That is something a hash table cannot do at all.

```python
class Node:
    __slots__ = ("key", "prio", "size", "left", "right")
    def __init__(self, key, prio):
        self.key, self.prio, self.size = key, prio, 1
        self.left = self.right = None

def size(t):
    return t.size if t else 0

def pull(t):                                    # recompute the summary after children change
    t.size = 1 + size(t.left) + size(t.right)
    return t

def split(t, x):
    """(keys < x, keys >= x)"""
    if t is None:
        return None, None
    if t.key < x:
        a, b = split(t.right, x)                # t and its left side are all small
        t.right = a
        return pull(t), b
    a, b = split(t.left, x)
    t.left = b
    return a, pull(t)

def merge(a, b):
    """Every key in a must be smaller than every key in b."""
    if a is None or b is None:
        return a or b
    if a.prio > b.prio:
        a.right = merge(a.right, b)
        return pull(a)
    b.left = merge(a, b.left)
    return pull(b)

def kth(t, k):                                  # 0-based k-th smallest
    while True:
        left = size(t.left)
        if k < left:
            t = t.left
        elif k == left:
            return t.key
        else:
            k -= left + 1
            t = t.right

def rank(t, x):                                 # how many keys are < x
    count = 0
    while t:
        if t.key < x:
            count += size(t.left) + 1
            t = t.right
        else:
            t = t.left
    return count

rng = random.Random(4)
root = None
for key in [50, 20, 80, 10, 70, 90, 30]:
    a, b = split(root, key)
    root = merge(merge(a, Node(key, rng.random())), b)

print(size(root), [kth(root, k) for k in range(size(root))])
# 7 [10, 20, 30, 50, 70, 80, 90]
print(kth(root, 3), rank(root, 50), rank(root, 100))
# 50 3 7
low, high = split(root, 50)
print(size(low), size(high), kth(high, 0))
# 3 4 50
root = merge(low, high)
print(size(root))
# 7
```

Insert is "split at the key, merge the new node in the middle". **Removing a range** is just as short: split twice and merge the outer two pieces.

```python
def remove_range(t, lo, hi):
    """Drop every key with lo <= key < hi in expected O(log n), however many keys that is."""
    a, rest = split(t, lo)
    _, c = split(rest, hi)
    return merge(a, c)

root = remove_range(root, 20, 71)
print([kth(root, k) for k in range(size(root))])
# [10, 80, 90]
```

Seven keys were in the tree, four of them (20, 30, 50, 70) lay in the range, and only two splits and one merge were needed. (`split` modifies the tree it is given, so always use the returned roots.)

## 6. Treap, skip list, or a strictly balanced tree?

| Question | Treap | Skip list | AVL or red-black tree |
|----------|-------|-----------|-----------------------|
| Balance guarantee | expected | expected | worst case |
| Code size | small | small | larger (many cases) |
| Split and merge | natural | possible, less natural | possible, fiddly |
| k-th smallest | store subtree sizes | store link widths | store subtree sizes |
| Concurrent versions | harder | comparatively simple | harder |

## 7. What changes in real systems

- Production libraries more often use red-black trees or B-trees, which give worst-case bounds or better memory locality. Treaps are popular where short code matters, such as contests and prototypes, and where split and merge are needed.
- **Persistence.** Copying only the nodes on the path that split and merge touch gives a treap that keeps old versions, at `O(log n)` extra memory per update.
- **Priorities** are usually random integers or floats from a wide range. Predictable priorities let an attacker force a tall tree.
- **Recursion depth** is expected to be `O(log n)`, so recursive `split` and `merge` are safe in Python for a treap, but not for a degenerate plain BST.

## 8. Common mistakes

1. **Equal priorities** make the shape ambiguous. Draw from a wide range and never redraw for an existing node.
2. **Rotating the wrong way.** A heavier left child needs `rotate_right`.
3. **Forgetting `pull`** after changing children leaves wrong sizes.
4. **Merging out of order.** `merge(a, b)` assumes all keys of `a` are smaller; it does not check.
5. **Using the old root** after `split`. The tree has been rearranged.
6. **Deep recursion on a degenerate plain BST** hits Python's recursion limit; that is why `depths` is iterative.
7. **Trusting one lucky seed.** Test with many seeds.

## 9. Two real-world examples

*Both are illustrative scenarios, not descriptions of a specific product.*

**A playlist editor.** Users cut a block of songs and paste it elsewhere. A treap ordered by *position* (using subtree sizes instead of keys, often called an implicit treap) does a cut and paste with a few splits and merges, where a Python list would shift every later element.

**A live price board.** Orders arrive and are cancelled constantly, and the screen shows the median price. A treap with subtree sizes keeps the prices in order and returns `kth(root, size(root) // 2)` in `O(log n)`.

## 10. Practice

1. **By hand.** Keys `A, B, C` have priorities 0.2, 0.9, 0.5. Draw the treap.
2. **Treap luck.** Insert the keys 0..999 in sorted order into 20 treaps with different seeds. How much does the height vary?
3. **Count in a range.** Using `rank`, count the keys with `lo <= key < hi`.
4. **Median.** Write `median(t)` returning the lower median.
5. **Minimum.** Write `smallest(t)` and `largest(t)` without using sizes.
6. **Sums.** What would you change so that the treap can also report the sum of all keys below `x`?

<details>
<summary>Solutions</summary>

1. `B` has the highest priority so it is the root. `A` is smaller, so it goes left; `C` is larger, so it goes right. The result is a perfectly balanced three-node tree.

2. The heights stay in a narrow band, instead of 1000 for the plain BST.

```python
def treap_heights(seeds, n=1000):
    out = []
    for s in seeds:
        t = Treap(seed=s)
        for k in range(n): t.insert(k)
        out.append(max(depths(t.root)))
    return out

hs = treap_heights(range(20))
print(min(hs), max(hs))
# 19 26
```

3. Two descents, so `O(log n)` however many keys are inside.

```python
t = None
r = random.Random(1)
for key in range(0, 100, 7):
    t = merge(t, Node(key, r.random()))      # safe because keys arrive in increasing order

def count_range(t, lo, hi):
    return rank(t, hi) - rank(t, lo)

print(size(t), count_range(t, 10, 50))
# 15 6
```

4. The lower median is at index `(size - 1) // 2`.

```python
def median(t):
    return kth(t, (size(t) - 1) // 2)

print(median(t))
# 49
```

5. Walk as far left, or right, as possible.

```python
def smallest(t):
    while t.left:
        t = t.left
    return t.key

def largest(t):
    while t.right:
        t = t.right
    return t.key

print(smallest(t), largest(t))
# 0 98
```

6. Store a `total` in every node, recompute it in `pull` as `key + total(left) + total(right)`, and accumulate it during the descent exactly as `rank` accumulates sizes.

</details>

## 11. Check yourself

1. What two invariants does a treap maintain?
2. What does a rotation preserve?
3. Why does a treap stay shallow when keys arrive in sorted order?
4. How does deletion by rotation work?
5. What do `split` and `merge` require and return?
6. What must each node store to answer "k-th smallest", and when is it updated?
7. When would you prefer a skip list over a treap, and the reverse?

<details>
<summary>Answers</summary>

1. BST order on keys and max-heap order on random priorities.
2. The in-order sequence of keys, so BST order survives while the heap order is repaired.
3. The shape depends only on the priorities (it equals a BST built in priority order), not on arrival order, so it behaves like a random BST with expected depth `O(log n)`.
4. The node is rotated down, lifting the child with the higher priority, until it has at most one child and can be cut out.
5. `split(t, x)` returns the keys below `x` and the keys from `x` up. `merge(a, b)` needs every key of `a` to be smaller than every key of `b`.
6. The subtree size, recomputed whenever a node's children change.
7. A skip list is easier to make concurrent and to iterate. A treap is a real tree, so subtree summaries, split and merge are natural.

</details>

[Back to Data Structures](../README.md)
