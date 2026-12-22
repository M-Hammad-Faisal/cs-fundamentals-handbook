# Skip Lists and Treaps: Exercises

These problems go with the [Skip Lists and Treaps lesson](README.md). Try each one before opening its solution.

## Problems

### Skip Lists

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
import math
import random
from collections import Counter
from itertools import accumulate

class SkipNode:
    __slots__ = ("key", "next")
    def __init__(self, key, height):
        self.key = key
        self.next = [None] * height          # next[i] is the following node on level i

class SkipList:
    MAX_LEVEL = 16

    def __init__(self, seed=0, p=0.5):
        self.rng = random.Random(seed)       # seeded so every run is identical
        self.p = p
        self.head = SkipNode(None, self.MAX_LEVEL)
        self.level = 1                       # levels currently in use
        self.size = 0

    def _random_height(self):
        h = 1
        while h < self.MAX_LEVEL and self.rng.random() < self.p:   # flip a coin; heads = grow one level
            h += 1
        return h

    def _predecessors(self, key):
        """For every level, the last node whose key is < key (the head if there is none)."""
        update = [self.head] * self.MAX_LEVEL
        node = self.head
        for lvl in range(self.level - 1, -1, -1):          # start on the top lane
            while node.next[lvl] is not None and node.next[lvl].key < key:
                node = node.next[lvl]                      # run along the lane
            update[lvl] = node                             # then drop down one lane
        return update

    def __contains__(self, key):
        nxt = self._predecessors(key)[0].next[0]
        return nxt is not None and nxt.key == key

    def insert(self, key):
        update = self._predecessors(key)
        nxt = update[0].next[0]
        if nxt is not None and nxt.key == key:
            return False                                   # set semantics: no duplicates
        h = self._random_height()
        self.level = max(self.level, h)
        node = SkipNode(key, h)
        for lvl in range(h):                               # splice into each of its lanes
            node.next[lvl] = update[lvl].next[lvl]
            update[lvl].next[lvl] = node
        self.size += 1
        return True

    def delete(self, key):
        update = self._predecessors(key)
        target = update[0].next[0]
        if target is None or target.key != key:
            return False
        for lvl in range(len(target.next)):                # unlink from every lane it is on
            update[lvl].next[lvl] = target.next[lvl]
        while self.level > 1 and self.head.next[self.level - 1] is None:
            self.level -= 1                                # drop empty top lanes
        self.size -= 1
        return True

    def __iter__(self):
        node = self.head.next[0]
        while node is not None:
            yield node.key
            node = node.next[0]

    def heights(self):
        node, out = self.head.next[0], []
        while node is not None:
            out.append(len(node.next))
            node = node.next[0]
        return out

    def draw(self):
        keys, hs = list(self), self.heights()
        rows = []
        for lvl in range(self.level, 0, -1):
            cells = [f"{k:>3}" if h >= lvl else "---" for k, h in zip(keys, hs)]
            rows.append(f"L{lvl}: head " + " ".join(cells))
        return "\n".join(rows)

sl = SkipList(seed=1)
for k in [12, 3, 25, 7, 19, 9, 21, 6]:
    sl.insert(k)
# L4: head --- --- --- --- --- --- ---  25
# L3: head --- --- --- --- ---  19  21  25
# L2: head ---   6 ---   9  12  19  21  25
# L1: head   3   6   7   9  12  19  21  25
# [3, 6, 7, 9, 12, 19, 21, 25] True False
sl.delete(19)
# [3, 6, 7, 9, 12, 21, 25] False

# geometric heights
big = SkipList(seed=42)
N = 20000
for k in range(N):
    big.insert(k)
counts = Counter(big.heights())
for h in range(1, 8):
    print(h, counts[h], N // 2 ** h)
# 1 9965 10000
# 2 5038 5000
# 3 2493 2500
# 4 1242 1250
# 5 626 625
# 6 314 312
# 7 160 156
# 2.00385 15

def search_steps(sl, key):
    """Count horizontal moves while searching, to see the cost."""
    steps, node = 0, sl.head
    for lvl in range(sl.level - 1, -1, -1):
        while node.next[lvl] is not None and node.next[lvl].key < key:
            node = node.next[lvl]
            steps += 1
    return steps

probe = random.Random(0)
avg = sum(search_steps(big, probe.randrange(N)) for _ in range(2000)) / 2000
# 12.6 14.3

for p in (0.125, 0.25, 0.5, 0.75):
    s = SkipList(seed=42, p=p)
    for k in range(N):
        s.insert(k)
    probe = random.Random(0)
    steps = sum(search_steps(s, probe.randrange(N)) for _ in range(2000)) / 2000
    print(f"{p:>6}   {sum(s.heights()) / N:>12.2f}   {s.level:>6}   {steps:>16.1f}")
#  0.125           1.14        7               26.1
#   0.25           1.33        7               17.9
#    0.5           2.00       15               12.6
#   0.75           3.94       16              149.9

def irange(sl, lo, hi):
    """Keys with lo <= key < hi, in order: O(log n) to arrive, O(1) per key after that."""
    node = sl._predecessors(lo)[0].next[0]
    while node is not None and node.key < hi:
        yield node.key
        node = node.next[0]

def successor(sl, key):
    """Smallest key strictly greater than key, or None."""
    node = sl._predecessors(key)[0].next[0]
    if node is not None and node.key == key:
        node = node.next[0]
    return None if node is None else node.key

def floor(sl, key):
    """Largest key <= key, or None."""
    pred = sl._predecessors(key)[0]
    nxt = pred.next[0]
    return key if nxt is not None and nxt.key == key else pred.key

s = SkipList(seed=5)
for k in [10, 20, 30, 40, 50]:
    s.insert(k)
# [20, 30, 40]
# 30 None 30 None

def differential_skiplist(seed, ops=4000, universe=300):
    rng = random.Random(seed)
    sl, ref = SkipList(seed=seed), set()
    for _ in range(ops):
        k, op = rng.randrange(universe), rng.choice(["ins", "ins", "del", "has"])
        if op == "ins":
            assert sl.insert(k) == (k not in ref); ref.add(k)
        elif op == "del":
            assert sl.delete(k) == (k in ref); ref.discard(k)
        else:
            assert (k in sl) == (k in ref)
        assert sl.size == len(ref)
    assert list(sl) == sorted(ref)
    return len(ref)

# [208, 201, 197, 204, 198]
```

</details>

1. **Heights by hand.** With `p = 1/2`, what is the probability that a key has height exactly 3? Height at least 5?
2. **Count in a range.** Write `count_range(sl, lo, hi)` using `irange`. What is its cost?
3. **Minimum and pop.** Write `pop_min(sl)` that removes and returns the smallest key (`None` if empty).
4. **Ceiling.** Write `ceiling(sl, key)`: the smallest key greater than or equal to `key`.
5. **A skip-list map.** Without changing `SkipList`, store key and value pairs so that `get(key)` works.
6. **Level cap.** How many keys can a 16-level list with `p = 1/2` serve well, and why?

<details>
<summary>Solutions</summary>

1. Exactly 3 means heads, heads, tails: `1/2 * 1/2 * 1/2 = 1/8`. At least 5 means four heads: `1/16`.

2. It costs `O(log n + m)` for `m` keys in the range.

```python no-run
def count_range(sl, lo, hi):
    return sum(1 for _ in irange(sl, lo, hi))

print(count_range(s, 15, 41))
# 3
```

3. The smallest key is the first node on level 0.

```python no-run
def pop_min(sl):
    first = sl.head.next[0]
    if first is None:
        return None
    sl.delete(first.key)
    return first.key

print(pop_min(s), list(s))
# 10 [20, 30, 40, 50]
```

4. The node after the level 0 predecessor is already the answer.

```python no-run
def ceiling(sl, key):
    node = sl._predecessors(key)[0].next[0]
    return None if node is None else node.key

print(ceiling(s, 30), ceiling(s, 31), ceiling(s, 99))
# 30 40 None
```

5. Keep the keys in the skip list and the values in a dictionary, which is the pairing idea used for sorted sets: the list gives order, the dictionary gives `O(1)` lookup.

```python no-run
class SkipMap:
    def __init__(self):
        self.keys, self.values = SkipList(seed=9), {}
    def put(self, key, value):
        self.keys.insert(key)
        self.values[key] = value
    def get(self, key):
        return self.values.get(key)
    def items(self):
        return [(k, self.values[k]) for k in self.keys]

m = SkipMap()
m.put("pear", 3); m.put("apple", 5); m.put("pear", 4)
print(m.items(), m.get("pear"))
# [('apple', 5), ('pear', 4)] 4
```

6. The top lane holds about `n / 2^15` keys, so up to roughly `2^16 = 65,536` keys the structure has a full set of useful lanes. Beyond that the top lane grows and searches walk further along it. For millions of keys raise the cap (32 is a common choice).

</details>

### Treaps

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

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
# 1000 500.5
# 21 12.3
# 13.8 10.0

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

# [208, 201, 197, 204, 198]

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

# 7 [10, 20, 30, 50, 70, 80, 90]
# 50 3 7
low, high = split(root, 50)
# 3 4 50
root = merge(low, high)
# 7

def remove_range(t, lo, hi):
    """Drop every key with lo <= key < hi in expected O(log n), however many keys that is."""
    a, rest = split(t, lo)
    _, c = split(rest, hi)
    return merge(a, c)

root = remove_range(root, 20, 71)
# [10, 80, 90]
```

</details>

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

```python no-run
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

```python no-run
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

```python no-run
def median(t):
    return kth(t, (size(t) - 1) // 2)

print(median(t))
# 49
```

5. Walk as far left, or right, as possible.

```python no-run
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

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Skip Lists](01-skip-lists.md) · [Treaps](02-treaps.md)
