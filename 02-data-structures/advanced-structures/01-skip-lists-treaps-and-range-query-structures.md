# Skip Lists, Treaps and Range-Query Structures: Fenwick Trees, Segment Trees and Sparse Tables

**Prerequisites:** [trees](../trees/README.md) (binary search trees, rotations), [linked lists](../linked-lists/README.md), [expected value](../../00-foundations/math-for-cs/probability-distributions-and-bayes.md), [Big-O](../../01-complexity/big-o/README.md). Related: [segment and Fenwick trees (short version)](../trees/04-segment-and-fenwick-trees.md), [balanced trees](../trees/03-balanced-trees-avl.md), [array techniques](../arrays-strings/02-array-techniques.md).

## 1. In plain words

This lesson has two halves that share one idea: **spend a little extra memory on summaries, so that a question that would take a long walk takes a short hop**.

- **Randomised search structures** (skip list, treap) keep data sorted and fast to search without the fiddly rebalancing rules of AVL or red-black trees. They use coin flips instead: random luck keeps them balanced *on average*, whatever order the data arrives in.
- **Range-query structures** (prefix sums, Fenwick tree, segment tree, sparse table) answer "what is the sum (or minimum) of positions `l` to `r`?" quickly, even while values change.

| Structure | Analogy | Answers |
|-----------|---------|---------|
| Skip list | A metro with local and express lines; a coin decides how many lines stop at each station | ordered set: insert, delete, search in `O(log n)` expected |
| Treap | Names sit in alphabetical order, but the boss is whoever drew the highest lottery ticket | the same, built from rotations |
| Prefix sums | The running balance on a bank statement | range sum on data that never changes |
| Fenwick tree | Weights of size 1, 2, 4, 8 on a balance scale | prefix sums with updates |
| Segment tree | A tournament bracket where every match stores a result | any range question with updates |
| Sparse table | Pre-printed answer sheets for every block of power-of-two length | range minimum on data that never changes |

Conventions used throughout: arrays are 0-based, and a range `l, r` means the **half-open** slice `a[l:r]` (includes `l`, excludes `r`), exactly like Python slices. Every structure below is checked against a brute-force reference on seeded random operations (differential testing), and the results are printed.

## 2. Skip lists

**Plain words.** A sorted linked list needs `O(n)` steps to find anything. Now imagine a metro. The local line stops at every station. A second line stops at about every second station, a third at about every fourth, and so on. To reach a station you ride the fastest line as far as you can without overshooting, drop to a slower line, repeat. You never ride more than a few stops on any line.

A **skip list** (invented by William Pugh around 1990) builds those lines randomly. Every new key is given a **height** by flipping a coin: start at 1, and while the coin shows heads, grow by one level. A key of height `h` appears on lanes `1..h`. No rebalancing ever happens; the coin flips do the work.

**Worked example.** After inserting 12, 3, 25, 7, 19, 9, 21, 6 with a seeded generator, each column is a key and each row a lane:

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
print(sl.draw())
# L4: head --- --- --- --- --- --- ---  25
# L3: head --- --- --- --- ---  19  21  25
# L2: head ---   6 ---   9  12  19  21  25
# L1: head   3   6   7   9  12  19  21  25
print(list(sl), 19 in sl, 20 in sl)
# [3, 6, 7, 9, 12, 19, 21, 25] True False
sl.delete(19)
print(list(sl), 19 in sl)
# [3, 6, 7, 9, 12, 21, 25] False
```

To search for 21: start at `head` on the top lane L4. The next key there is 25, too big, so drop. On L3 step to 19 (smaller than 21); the next is 21, which is not smaller, so drop. On L2 and L1 the next key is 21: found. Only one horizontal step was needed. Deletion is insertion in reverse: find the predecessor on each lane and unlink the node.

**Why it is fast: heights are geometric.** A key reaches height at least `k+1` with probability `1/2^k`, so about half the keys have height 1, a quarter height 2, and so on (a *geometric distribution*). The expected height is `1/(1-p) = 2`, so the structure stores only about two pointers per key. With `n` keys the top lane holds about one key at height `log2 n`, and a search makes an expected `O(log n)` moves. Let us see that with 20,000 sequential keys, the order that ruins a plain BST:

```python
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
print(sum(big.heights()) / N, big.level)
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
print(round(avg, 1), round(math.log2(N), 1))
# 12.6 14.3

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

print([differential_skiplist(s) for s in range(5)])
# [208, 201, 197, 204, 198]
```

The columns are height, observed count, and the ideal count `n / 2^h`. The average height is almost exactly 2, the number of lanes (15) is close to `log2 20000 ≈ 14.3`, and a search takes about `log2 n` horizontal moves. The last line is the differential test: 4000 seeded random insert, delete and lookup operations per seed, compared with a Python `set` after every step, with the final sorted order compared too. The printed numbers are the final set sizes.

**Real systems.** Redis sorted sets are documented as using a skip list (together with a hash table) for larger sets, and LevelDB's in-memory write buffer (the memtable) is a skip list. A frequently quoted reason is that inserting into a skip list touches only a few pointers, which makes lock-free and concurrent versions simpler than concurrent rebalancing trees; Java's `ConcurrentSkipListMap` is one such example.

## 3. Treaps

**Plain words.** A **treap** is a *tree* plus a *heap* in one structure. Each node has a **key** and a random **priority**. Keys obey the binary search tree rule (smaller left, larger right). Priorities obey the heap rule (a parent's priority beats its children's). Think of seating people alphabetically, while the boss at each table is whoever drew the highest lottery ticket.

Here is the key fact: for a given set of keys and priorities, **exactly one** shape satisfies both rules. It is the shape you would get by inserting the keys *in order of priority*. Because the priorities are random, that is the shape of a BST built from a random insertion order, no matter the real arrival order. Random BSTs have expected depth about `2 ln n` and height `O(log n)` with high probability. (The treap was introduced by Aragon and Seidel in the late 1980s and 1990s.)

**Insertion** adds the node as an ordinary BST leaf, then **rotates** it upwards while its priority beats its parent's. A rotation changes the shape but preserves the in-order key order:

```text
      y                x
     / \              / \
    x   C    -->     A   y        rotate_right(y); rotate_left is the mirror image
   / \                  / \
  A   B                B   C
```

**Deletion** rotates the node down (always lifting the child with the stronger priority) until it has at most one child, then removes it.

```python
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

Sorted insertion turns the plain BST into a linked list of height 1000 with average depth about 500. The treap on the same input has height 21 and average depth 12.3; the printed `2 ln n` and `log2 n` show the theory is in the right range. (Depth counts the root as 1.) The differential test follows:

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

It checks 4000 operations per seed against a `set`, runs `check()` (BST order and heap order on the whole tree) every 400 steps, and compares the in-order walk with the sorted reference. The final sizes equal the skip list's because the same seeds generate the same operations.

Skip list or treap? Both give expected `O(log n)` with simple code. A treap is a real tree, so you can store subtree sizes in each node and answer "what is the k-th smallest?" or "split into keys below and above `x`". A skip list is easier to make concurrent and to iterate.

## 4. The range-query problem and prefix sums

**Problem.** You hold an array `a` of `n` numbers and must answer many queries "combine `a[l:r]`" (sum, minimum, maximum, gcd...). Sometimes you also receive **point updates** "set or change `a[i]`". Two situations:

- **Static array** (never changes): precompute once, answer fast.
- **Dynamic array** (changes between queries): the precomputation must be cheap to repair.

**Prefix sums** are the static answer. Keep the running total `prefix[i] = a[0] + ... + a[i-1]`. The sum of any range is the difference of two running totals, like reading two lines of a bank statement: `sum(a[l:r]) = prefix[r] - prefix[l]`. Build `O(n)`, query `O(1)`.

```python
sales = [5, 2, 7, 1, 9, 3, 6, 4]
prefix = [0, *accumulate(sales)]                  # prefix[i] = sum of the first i values
print(prefix)
# [0, 5, 7, 14, 15, 24, 27, 33, 37]

def static_range_sum(l, r):                       # sum of sales[l:r], half-open
    return prefix[r] - prefix[l]

print(static_range_sum(2, 6), sum(sales[2:6]))
# 20 20

sales[3] = 100                                    # one correction...
print(static_range_sum(2, 6), sum(sales[2:6]))    # ...and the prefix array is stale
# 20 119
```

The weakness: one change to `sales[3]` makes every later prefix entry wrong, and repairing costs `O(n)`. With many updates and many queries interleaved, we need something in between.

| Approach | Update | Range query |
|----------|--------|-------------|
| Plain array, loop | `O(1)` | `O(n)` |
| Prefix sums | `O(n)` | `O(1)` |
| Fenwick or segment tree | `O(log n)` | `O(log n)` |

## 5. Fenwick tree (binary indexed tree)

**Plain words.** Instead of one total per position (too much to fix) or one total per prefix (too much to fix), keep *chunk totals* whose sizes are powers of two. You balance any weight on a scale using weights 1, 2, 4, 8; likewise any prefix is a few chunks. The Fenwick tree, described by Peter Fenwick in the mid 1990s, stores cell `i` (counting from 1) as the sum of the `lowbit(i)` values that end at `i`, where `lowbit(i) = i & -i` is the value of the lowest set bit of `i`.

In two's complement, `-i` flips every bit above the lowest set bit and keeps that bit, so `i & -i` isolates it. The table prints which positions each cell covers:

```python
for i in range(1, 9):
    low = i & -i
    print(f"{i} = {i:04b}  lowbit = {low}  covers ({i - low}, {i}]")
# 1 = 0001  lowbit = 1  covers (0, 1]
# 2 = 0010  lowbit = 2  covers (0, 2]
# 3 = 0011  lowbit = 1  covers (2, 3]
# 4 = 0100  lowbit = 4  covers (0, 4]
# 5 = 0101  lowbit = 1  covers (4, 5]
# 6 = 0110  lowbit = 2  covers (4, 6]
# 7 = 0111  lowbit = 1  covers (6, 7]
# 8 = 1000  lowbit = 8  covers (0, 8]

class Fenwick:
    """Binary indexed tree over n values; public indices are 0-based, internal ones 1-based."""
    def __init__(self, n_or_values):
        if isinstance(n_or_values, int):
            self.n, values = n_or_values, [0] * n_or_values
        else:
            values = list(n_or_values); self.n = len(values)
        self.tree = [0] + values
        for i in range(1, self.n + 1):            # O(n) build: push each cell into its parent
            j = i + (i & -i)
            if j <= self.n:
                self.tree[j] += self.tree[i]

    def add(self, i, delta):                      # a[i] += delta
        i += 1
        while i <= self.n:
            self.tree[i] += delta
            i += i & -i                           # climb to the next cell that covers i

    def prefix(self, i):                          # sum of a[0:i]
        total = 0
        while i > 0:
            total += self.tree[i]
            i -= i & -i                           # strip the lowest set bit
        return total

    def range_sum(self, l, r):                    # sum of a[l:r]
        return self.prefix(r) - self.prefix(l)

fw = Fenwick([5, 2, 7, 1, 9, 3, 6, 4])
print(fw.tree[1:])
# [5, 7, 7, 15, 9, 12, 6, 37]
print(fw.range_sum(2, 6), fw.prefix(8))
# 20 37
fw.add(3, 99)                                     # sales[3] changes from 1 to 100
print(fw.range_sum(2, 6))
# 119

def update_path(i):                               # internal cells touched by add(i)
    i, out = i + 1, []
    while i <= 8:
        out.append(i); i += i & -i
    return out

def query_path(i):                                # internal cells read by prefix(i)
    out = []
    while i > 0:
        out.append(i); i -= i & -i
    return out

print(update_path(2), query_path(7))
# [3, 4, 8] [7, 6, 4]
```

(The first eight lines of the output above are the table; the rest of the block comes next.) As a picture for `n = 8`, cell `i` covers `(i - lowbit(i), i]`:

```text
position:   1   2   3   4   5   6   7   8
cell 8:    [------------------------------]
cell 4:    [----------------]
cell 6:                        [------]
cell 2:    [------]
cell 1,3,5,7: one position each
```

- **Prefix query** `prefix(i)`: add cell `i`, then remove its lowest set bit (`i -= i & -i`) and repeat. For `i = 7`: cells 7, 6, 4, which cover `(6,7]`, `(4,6]`, `(0,4]`: all seven positions. At most `log2 n` cells.
- **Point update** `add(i, d)`: add `d` to cell `i`, then jump to the next cell that covers it (`i += i & -i`). For position 3 (cell 3): cells 3, 4, 8.
- **Range sum** is `prefix(r) - prefix(l)`.
- **Build** in `O(n)`: every cell pushes its total into its parent `i + lowbit(i)`.

The output `[5, 7, 7, 15, 9, 12, 6, 37]` is the tree array: for example cell 4 holds 15 = 5+2+7+1.

**Variants.** *Range add, point query*: store the **difference array** (`d[i] = a[i] - a[i-1]`) in a Fenwick tree; adding `v` to `a[l:r]` is `add(l, v)` and `add(r, -v)`, and a point query is a prefix sum. *Range add, range sum* is possible with two Fenwick trees (a standard trick; not shown). *Order statistics*: use the tree to store **counts** of each value; then "k-th smallest" is a binary descent over the cells, in `O(log n)`.

```python
class RangeAddPointQuery:
    """Add v to every a[l:r]; read one element. A Fenwick tree over the difference array."""
    def __init__(self, n):
        self.fw = Fenwick(n + 1)
    def range_add(self, l, r, v):
        self.fw.add(l, v)
        self.fw.add(r, -v)                        # cancel the bump at r (index n is a harmless spare cell)
    def point(self, i):
        return self.fw.prefix(i + 1)

class CountingFenwick(Fenwick):
    """Fenwick tree of non-negative counts that can also find the k-th smallest item."""
    def kth(self, k):                             # smallest index whose prefix count reaches k (1-based k)
        pos, step = 0, 1 << self.n.bit_length()
        while step:
            nxt = pos + step
            if nxt <= self.n and self.tree[nxt] < k:
                pos = nxt
                k -= self.tree[nxt]               # skip the whole block, then look inside what remains
            step >>= 1
        return pos                                # 0-based index of the answer

scores = CountingFenwick(100)                     # scores are integers 0..99
for s in [40, 90, 40, 75, 10, 60]:
    scores.add(s, 1)
print([scores.kth(k) for k in range(1, 7)])       # the 1st, 2nd, ... smallest score
# [10, 40, 40, 60, 75, 90]
print(scores.prefix(61))                          # how many scores are <= 60
# 4

def differential_fenwick(seed, ops=3000, n=37):
    rng = random.Random(seed)
    ref = [rng.randrange(-5, 20) for _ in range(n)]
    fw = Fenwick(ref)
    rap, rap_ref = RangeAddPointQuery(n), [0] * n
    cnt, cnt_ref = CountingFenwick(n), []
    for _ in range(ops):
        op = rng.randrange(5)
        if op == 0:
            i, d = rng.randrange(n), rng.randrange(-9, 10)
            ref[i] += d; fw.add(i, d)
        elif op == 1:
            l = rng.randrange(n + 1); r = rng.randrange(l, n + 1)
            assert fw.range_sum(l, r) == sum(ref[l:r])
        elif op == 2:
            l = rng.randrange(n + 1); r = rng.randrange(l, n + 1); v = rng.randrange(-4, 5)
            rap.range_add(l, r, v)
            for j in range(l, r): rap_ref[j] += v
        elif op == 3:
            i = rng.randrange(n)
            assert rap.point(i) == rap_ref[i]
        else:
            if cnt_ref and rng.random() < 0.5:
                k = rng.randrange(1, len(cnt_ref) + 1)
                assert cnt.kth(k) == sorted(cnt_ref)[k - 1]
            else:
                x = rng.randrange(n); cnt.add(x, 1); cnt_ref.append(x)
    return sum(ref)

print([differential_fenwick(s) for s in range(4)])
# [125, 319, 172, 268]
```

The first two lines are the order statistic demo (the six scores sorted, and four scores are at most 60). The differential test runs 3000 random operations per seed against plain lists: point updates with range sums, range-add with point queries, and counting inserts with k-th smallest checks.

## 6. Segment trees

**Plain words.** A segment tree is a tournament bracket. The leaves are the values; every internal node stores the combined answer of the range its two children cover; the root answers for the whole array. A query for `a[l:r]` visits only nodes that fit inside the range, and there are at most about `2 log n` of them. It is more general than a Fenwick tree: any associative operation with an identity element works (sum with identity 0, minimum with identity infinity, gcd with 0...).

```text
values: [5, 2, 7, 1, 9, 3, 6, 4]        sum tree
                   37 [0:8]
            15 [0:4]        22 [4:8]
         7 [0:2]  8 [2:4]  12 [4:6]  10 [6:8]
        5   2    7   1     9   3     6   4
```

The recursive code below uses 4n cells (always enough); the existing [short lesson](../trees/04-segment-and-fenwick-trees.md) shows the compact bottom-up version.

```python
INF = float("inf")

class SegmentTree:
    """Recursive segment tree over any associative `combine` with an `identity` (a monoid)."""
    def __init__(self, values, combine, identity):
        self.n, self.combine, self.identity = len(values), combine, identity
        self.t = [identity] * (4 * self.n)               # 4n cells is always enough for the recursive layout
        self._build(1, 0, self.n, values)

    def _build(self, node, lo, hi, values):              # node covers values[lo:hi]
        if hi - lo == 1:
            self.t[node] = values[lo]; return
        mid = (lo + hi) // 2
        self._build(2 * node, lo, mid, values)
        self._build(2 * node + 1, mid, hi, values)
        self.t[node] = self.combine(self.t[2 * node], self.t[2 * node + 1])

    def update(self, i, value, node=1, lo=0, hi=None):   # set values[i] = value
        hi = self.n if hi is None else hi
        if hi - lo == 1:
            self.t[node] = value; return
        mid = (lo + hi) // 2
        if i < mid: self.update(i, value, 2 * node, lo, mid)
        else:       self.update(i, value, 2 * node + 1, mid, hi)
        self.t[node] = self.combine(self.t[2 * node], self.t[2 * node + 1])

    def query(self, l, r, node=1, lo=0, hi=None):        # combine of values[l:r]
        hi = self.n if hi is None else hi
        if r <= lo or hi <= l:   return self.identity    # no overlap: contributes nothing
        if l <= lo and hi <= r:  return self.t[node]     # fully inside: use the stored answer
        mid = (lo + hi) // 2                             # partial overlap: ask both halves
        return self.combine(self.query(l, r, 2 * node, lo, mid),
                            self.query(l, r, 2 * node + 1, mid, hi))

values = [5, 2, 7, 1, 9, 3, 6, 4]
sum_tree = SegmentTree(values, lambda a, b: a + b, 0)
min_tree = SegmentTree(values, min, INF)
print(sum_tree.t[1], min_tree.t[1])
# 37 1
print(sum_tree.query(2, 6), min_tree.query(2, 6))
# 20 1
sum_tree.update(3, 100); min_tree.update(3, 100)
print(sum_tree.query(2, 6), min_tree.query(2, 6))
# 119 3
```

The same class gave a sum tree and a minimum tree just by passing a different `combine` and `identity`. Notice that the `identity` makes the "no overlap" case harmless: it contributes nothing to the answer.

## 7. Lazy propagation: range updates

**Problem.** "Add 10 to every element in `a[l:r]`" touches up to `n` leaves, `O(n)`.

**Plain words.** A manager announces "everyone in this department gets 10 extra". Rather than phoning every employee, she pins a note on the department door: "+10 pending, for everyone inside". The note is only passed down to the sub-teams when somebody needs to look inside. That note is a **lazy tag**.

Rules: when a range update **fully covers** a node, update that node's own answer (sum grows by `v * length`) and store `v` in its tag, then stop. Whenever a later operation must go **below** a node, first **push** the tag down to its two children. Every operation then touches `O(log n)` nodes.

```python
class LazySumTree:
    """Range add + range sum, both O(log n). `lazy[node]` is an add promised to every cell below the node."""
    def __init__(self, values):
        self.n = len(values)
        self.sum, self.lazy = [0] * (4 * self.n), [0] * (4 * self.n)
        self._build(1, 0, self.n, values)

    def _build(self, node, lo, hi, values):
        if hi - lo == 1:
            self.sum[node] = values[lo]; return
        mid = (lo + hi) // 2
        self._build(2 * node, lo, mid, values)
        self._build(2 * node + 1, mid, hi, values)
        self.sum[node] = self.sum[2 * node] + self.sum[2 * node + 1]

    def _apply(self, node, lo, hi, v):                   # add v to a whole node, delay the children
        self.sum[node] += v * (hi - lo)
        self.lazy[node] += v

    def _push(self, node, lo, hi):                       # hand the promise down one level
        if self.lazy[node]:
            mid = (lo + hi) // 2
            self._apply(2 * node, lo, mid, self.lazy[node])
            self._apply(2 * node + 1, mid, hi, self.lazy[node])
            self.lazy[node] = 0

    def range_add(self, l, r, v, node=1, lo=0, hi=None):
        hi = self.n if hi is None else hi
        if r <= lo or hi <= l: return
        if l <= lo and hi <= r:
            self._apply(node, lo, hi, v); return         # stop here: the children can wait
        self._push(node, lo, hi)
        mid = (lo + hi) // 2
        self.range_add(l, r, v, 2 * node, lo, mid)
        self.range_add(l, r, v, 2 * node + 1, mid, hi)
        self.sum[node] = self.sum[2 * node] + self.sum[2 * node + 1]

    def range_sum(self, l, r, node=1, lo=0, hi=None):
        hi = self.n if hi is None else hi
        if r <= lo or hi <= l: return 0
        if l <= lo and hi <= r: return self.sum[node]
        self._push(node, lo, hi)                         # children must be up to date before we read them
        mid = (lo + hi) // 2
        return self.range_sum(l, r, 2 * node, lo, mid) + self.range_sum(l, r, 2 * node + 1, mid, hi)

lz = LazySumTree([5, 2, 7, 1, 9, 3, 6, 4])
lz.range_add(1, 7, 10)                                   # add 10 to six cells in one operation
print(lz.range_sum(0, 8), lz.range_sum(2, 4))
# 97 28
print([i for i, v in enumerate(lz.lazy) if v])           # nodes that still hold a delayed add
# [5, 6, 9, 14]
```

After adding 10 to six cells (positions 1 to 6), the total grew from 37 to 97, and `sum(a[2:4]) = 7 + 10 + 1 + 10 = 28`. The delayed adds sit on nodes 5, 6, 9 and 14, which together cover exactly positions 1 to 6; nothing has been pushed below them yet.

## 8. Sparse tables

**Plain words.** If the array never changes, we can pre-print answers for every block whose length is a power of two. `table[j][i]` is the answer for `a[i : i + 2^j]`, built from the row below: `table[j][i] = op(table[j-1][i], table[j-1][i + 2^(j-1)])`. There are `log n` rows of about `n` entries: `O(n log n)` build time and memory.

**The overlap trick.** For a query `a[l:r]` of length `L`, let `k` be the largest power with `2^k <= L`. Two blocks of length `2^k`, one starting at `l` and one ending at `r`, together cover the whole range and may **overlap** in the middle. If the operation is **idempotent** (`op(x, x) = x`), looking at some elements twice does no harm, so `op(block1, block2)` is exact and the query is `O(1)`: two lookups. Minimum, maximum, gcd, bitwise and/or are idempotent. **Sum is not**: the overlap would be counted twice.

```python
class SparseTable:
    """Static range queries for an idempotent operation (op(x, x) == x): min, max, gcd, and, or."""
    def __init__(self, values, op=min):
        self.op, n = op, len(values)
        self.table = [list(values)]                      # table[j][i] = op over values[i : i + 2**j]
        j = 1
        while (1 << j) <= n:
            prev, half = self.table[-1], 1 << (j - 1)
            self.table.append([op(prev[i], prev[i + half]) for i in range(n - (1 << j) + 1)])
            j += 1

    def query(self, l, r):                               # values[l:r], needs l < r
        k = (r - l).bit_length() - 1                     # biggest power of two that fits: 2**k <= r - l
        return self.op(self.table[k][l], self.table[k][r - (1 << k)])   # two blocks that may overlap

st = SparseTable([5, 2, 7, 1, 9, 3, 6, 4])
for row in st.table:
    print(row)
# [5, 2, 7, 1, 9, 3, 6, 4]
# [2, 2, 1, 1, 3, 3, 4]
# [1, 1, 1, 1, 3]
# [1]
print(st.query(2, 7), st.query(0, 8), st.query(3, 4))
# 1 1 1

wrong = SparseTable([5, 2, 7, 1, 9, 3, 6, 4], op=lambda a, b: a + b)
print(wrong.query(1, 4), 2 + 7 + 1)                      # overlapping blocks count the middle twice
# 17 10
```

The four printed rows are the table levels (block lengths 1, 2, 4, 8). The last line shows the failure on purpose: with `+` as the operation the query `a[1:4]` returns 17 instead of 10, because the middle element `7` is in both blocks (`2 + 7` and `7 + 1`). Use prefix sums for static sums.

## 9. Choosing a structure, and sqrt decomposition

**Sqrt decomposition** splits the array into blocks of about `sqrt(n)` elements and stores each block's total. A query walks a few single elements at the edges and jumps over whole blocks; an update fixes one block total. It is easy to write and works for operations that are awkward in trees.

```python
class SqrtSum:
    """Point update + range sum with ~sqrt(n) blocks: O(1) update, O(sqrt n) query."""
    def __init__(self, values):
        self.a = list(values)
        self.b = max(1, math.isqrt(len(values)))         # block size
        self.blocks = [sum(self.a[i:i + self.b]) for i in range(0, len(self.a), self.b)]
    def update(self, i, value):
        self.blocks[i // self.b] += value - self.a[i]
        self.a[i] = value
    def range_sum(self, l, r):
        total, i = 0, l
        while i < r and i % self.b:                      # ragged left edge, element by element
            total += self.a[i]; i += 1
        while i + self.b <= r:                           # whole blocks in one step each
            total += self.blocks[i // self.b]; i += self.b
        while i < r:                                     # ragged right edge
            total += self.a[i]; i += 1
        return total

def differential_range_structures(seed, ops=2500, n=53):
    rng = random.Random(seed)
    ref = [rng.randrange(-20, 50) for _ in range(n)]
    seg_sum = SegmentTree(ref, lambda a, b: a + b, 0)
    seg_min = SegmentTree(ref, min, INF)
    seg_max = SegmentTree(ref, max, -INF)
    sq = SqrtSum(ref)
    lazy_ref = list(ref); lazy = LazySumTree(ref)
    for _ in range(ops):
        l = rng.randrange(n); r = rng.randrange(l + 1, n + 1)
        op = rng.randrange(4)
        if op == 0:                                      # point update on the point-update structures
            i, v = rng.randrange(n), rng.randrange(-20, 50)
            ref[i] = v
            seg_sum.update(i, v); seg_min.update(i, v); seg_max.update(i, v); sq.update(i, v)
        elif op == 1:                                    # range add on the lazy tree and its reference
            v = rng.randrange(-5, 6)
            lazy.range_add(l, r, v)
            for j in range(l, r): lazy_ref[j] += v
        elif op == 2:
            assert seg_sum.query(l, r) == sq.range_sum(l, r) == sum(ref[l:r])
            assert seg_min.query(l, r) == min(ref[l:r])
            assert seg_max.query(l, r) == max(ref[l:r])
        else:
            assert lazy.range_sum(l, r) == sum(lazy_ref[l:r])
    return sum(ref)

def differential_sparse(seed, n=64):
    rng = random.Random(seed)
    a = [rng.randrange(1, 1000) for _ in range(n)]
    tables = {"min": (SparseTable(a, min), min), "max": (SparseTable(a, max), max),
              "gcd": (SparseTable(a, math.gcd), lambda xs: math.gcd(*xs))}
    for l in range(n):
        for r in range(l + 1, n + 1):
            for st_, ref_fn in tables.values():
                assert st_.query(l, r) == ref_fn(a[l:r])
    return n * (n + 1) // 2

print([differential_range_structures(s) for s in range(4)])
# [645, 765, 795, 756]
print(differential_sparse(0), differential_sparse(1))
# 2080 2080
```

The first line runs 2500 random operations per seed over four seeds (point updates, range add with the lazy tree, range sum, range min and range max) on the segment trees, the lazy tree and the sqrt structure, against plain Python lists; the numbers are the final totals. The second line checks the sparse table for `min`, `max` and `gcd` on **every** possible range `l < r` of a 64-element array (2080 ranges each) against brute force.

| Structure | Build | Point update | Range query | Memory | Works for | Typical uses |
|-----------|-------|--------------|-------------|--------|-----------|--------------|
| Prefix sums | `O(n)` | `O(n)` (rebuild) | `O(1)` | `n` | invertible ops (sum, xor) | static totals, 2D image sums, subarray-sum problems |
| Fenwick tree | `O(n)` | `O(log n)` | `O(log n)` | `n` | invertible ops (sum); counts | leaderboards, rank/k-th, inversion counting |
| Segment tree | `O(n)` | `O(log n)` | `O(log n)` | `2n` to `4n` | any associative op | min/max/gcd with updates, interval problems |
| Lazy segment tree | `O(n)` | `O(log n)` range | `O(log n)` | `4n` x 2 arrays | associative op with composable tags | range add, range assign, range sum/min |
| Sparse table | `O(n log n)` | none (rebuild) | `O(1)` | `n log n` | idempotent ops (min, max, gcd) | static range minimum, LCA, suffix-array queries |
| Sqrt decomposition | `O(n)` | `O(1)` | `O(sqrt n)` | `n` | almost anything | quick solutions, odd operations |
| Skip list / treap | `O(n log n)` | `O(log n)` | ordered search | `O(n)` | sorted keys | ordered sets and maps, memtables |

How to choose, in order:

1. Never updated? Sum: prefix sums. Min or max: sparse table.
2. Point updates and sums (or counts)? Fenwick tree: shortest code, smallest memory.
3. Point updates with min, max, gcd or anything non-invertible? Segment tree.
4. Range updates? Lazy segment tree (or two Fenwick trees for add + sum).
5. Keys come and go, and you need order? Skip list or treap.

## 10. Where it shows up and what changes in real systems

- **Databases.** Table indexes are mostly B-trees (see [trees](../trees/README.md)). The summary-per-block idea appears in block-range indexes that keep the min and max of each chunk of a table (PostgreSQL's BRIN is one) so whole chunks can be skipped; this is the same idea as one level of a segment tree.
- **Leaderboards and rank.** A counting Fenwick tree gives "my rank" and "who is 100th" in `O(log n)`, without sorting after every score.
- **Competitive programming.** Fenwick and segment trees are everyday tools; lazy trees appear in harder problems.
- **Range minimum inside other algorithms.** The lowest common ancestor of two tree nodes reduces to a range minimum over an Euler tour of the tree; the longest common prefix of two suffixes reduces to a range minimum over the LCP array of a suffix array. Both use sparse tables for `O(1)` queries.
- **Memory layout.** Fenwick trees and sparse tables are flat arrays: cache friendly. Skip lists and treaps chase pointers, which is slower per step in practice than their Big-O suggests.
- **Seeds and adversaries.** We seeded the generators for reproducible lessons. In production, an attacker who can predict the random numbers could craft inputs that make a randomised structure slow; use an unpredictable seed.
- **Languages with fixed-width integers.** Python integers never overflow. In C, Java or Rust, sums in a Fenwick tree or segment tree can overflow; pick a wide enough type.

## 11. Common mistakes

1. **Off-by-one confusion** between inclusive `[l, r]` and half-open `[l, r)` ranges, and between 0-based and 1-based indexes. Pick one convention and convert only at the edges (the Fenwick tree is 1-based inside).
2. **Fenwick index 0.** `0 & -0 == 0`, so an update at internal index 0 loops forever. Shift by one first.
3. **Sparse table with sum or product.** The overlap double counts. Only idempotent operations are safe.
4. **A wrong identity.** The identity for `min` is `+infinity`, for `max` is `-infinity`, for sum is 0, for gcd is 0. A wrong one corrupts queries on empty overlaps.
5. **Non-associative operations** (like averaging two averages) break trees: combine totals and counts instead.
6. **Forgetting to push the lazy tag** before descending (in queries as well as updates) returns stale answers.
7. **Skip list with no maximum level, or with a bad `p`.** Cap the height (we use 16) and keep `p` at 1/2 (or 1/4 for fewer pointers).
8. **Equal treap priorities** make the shape ambiguous; draw priorities from a wide range (random floats) and never redraw them for an existing node.
9. **Deep recursion on a degenerate plain BST** hits Python's recursion limit; our helper `depths` is iterative for that reason.
10. **Trusting one lucky run.** Randomised structures need many seeds when you test them.

## 12. Two real-world examples

*Both are illustrative scenarios, not descriptions of a specific product.*

**A game leaderboard.** Scores are integers from 0 to 100,000, thousands of players finish every second, and each player wants to see their rank. Keep a counting Fenwick tree indexed by score. When a score arrives, `add(score, 1)`; the rank of a player is `total - prefix(score + 1) + 1`, and "who is in 100th place" is a `kth` descent. Each is `O(log 100000)`, about 17 steps, with no sorting. If scores were unbounded or players needed names attached, a skip list or treap with subtree sizes would be the alternative.

**A sensor dashboard.** A building stores a temperature every minute. Analysts ask for the minimum temperature in any window of last year's data: that data never changes, so a sparse table answers in two lookups. For the **live** current day, readings are corrected and appended, so a segment tree (with minimum as the operation) handles updates and queries in `O(log n)`. A common design keeps a sparse table or per-chunk summaries for closed periods and a segment tree for the open one.

## 13. Practice

1. **Fenwick paths.** Which internal cells does `prefix(13)` read, and which cells does a point update at internal cell 10 touch when `n = 16`?
2. **Inversions.** Count pairs `i < j` with `a[i] > a[j]` in `O(n log n)` using a Fenwick tree.
3. **Spread.** Given daily temperatures, answer "highest minus lowest temperature in `a[l:r]`" in `O(1)`.
4. **First big value.** On a max segment tree, find the leftmost index whose value is at least `x` in `O(log n)`.
5. **Treap luck.** Insert the keys 0..999 in sorted order into 20 treaps with different seeds. How much does the height vary?
6. **Lazy minimum.** How would you extend the lazy tree to support range add and range minimum?

<details>
<summary>Solutions</summary>

1. `prefix(13)` reads cells 13, 12, 8 (strip the lowest set bit each time: 13 = 1101, 12 = 1100, 8 = 1000). An update at cell 10 touches 10, 12, 16 (10 + 2, 12 + 4, 16 + 16 = 32 is past `n`).

```python
print(query_path(13))
# [13, 12, 8]
```

2. Walk from the right. For each value, count how many smaller values were already seen to its right (those form inversions), then record it. Compress the values to ranks first.

```python
def count_inversions(a):
    rank = {v: i for i, v in enumerate(sorted(set(a)))}
    fw, inv = Fenwick(len(rank)), 0
    for v in reversed(a):
        inv += fw.prefix(rank[v])                       # smaller values already seen to the right
        fw.add(rank[v], 1)
    return inv

demo = [4, 1, 3, 2, 5]
print(count_inversions(demo), sum(demo[i] > demo[j] for i in range(5) for j in range(i + 1, 5)))
# 4 4
```

3. Max and min are idempotent, so build two sparse tables and subtract.

```python
temps = [14, 9, 21, 17, 3, 12, 25, 8]
lo_tab, hi_tab = SparseTable(temps, min), SparseTable(temps, max)
def spread(l, r):
    return hi_tab.query(l, r) - lo_tab.query(l, r)
print(spread(1, 5), spread(4, 8))
# 18 22
```

4. Descend from the root. If the left child's maximum is at least `x`, go left; otherwise go right. If the root's maximum is below `x`, no index qualifies.

```python
def first_at_least(tree, x):
    if tree.t[1] < x: return -1
    node, lo, hi = 1, 0, tree.n
    while hi - lo > 1:
        mid = (lo + hi) // 2
        if tree.t[2 * node] >= x: node, hi = 2 * node, mid
        else:                     node, lo = 2 * node + 1, mid
    return lo

mx = SegmentTree([3, 8, 2, 9, 4, 7], max, -INF)
print(first_at_least(mx, 5), first_at_least(mx, 9), first_at_least(mx, 10))
# 1 3 -1
```

5. The heights stay in a narrow band, instead of 1000 for the plain BST.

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

6. Store a `mn` array next to `sum`. Applying `v` to a whole node does `mn[node] += v` (a minimum shifts by exactly `v`, it does not scale with the length), and the lazy tag is the same pending add. Recombine with `min(mn[left], mn[right])`. Push and pull steps stay the same.

</details>

## 14. Check yourself

1. Why is a skip list balanced without any rebalancing code?
2. What is the expected height of a skip list node when `p = 1/2`, and what distribution describes node heights?
3. What two invariants does a treap maintain, and what does a rotation preserve?
4. Why does a treap stay shallow when keys arrive in sorted order?
5. What does `i & -i` compute, and why does a Fenwick tree use it?
6. When would you choose a segment tree over a Fenwick tree?
7. What is lazy propagation and when must the tag be pushed down?
8. Why does a sparse table only work for idempotent operations, and what does that buy?

<details>
<summary>Answers</summary>

1. Each key's height comes from independent coin flips, so on average half the keys appear on each next lane up. The lanes automatically thin out like a balanced tree, whatever the insertion order.
2. 2 (that is `1/(1-p)`); heights follow a geometric distribution: `P(height >= k+1) = 1/2^k`.
3. BST order on keys and max-heap order on random priorities. A rotation changes the shape but keeps the in-order sequence of keys, so BST order survives while the heap order is repaired.
4. The shape depends only on the random priorities (it equals a BST built in priority order), not on the order the keys arrived, so it behaves like a random BST: expected depth `O(log n)`.
5. It isolates the lowest set bit. It gives the size of the chunk a cell covers, and the amount to subtract (query) or add (update) to hop to the next cell.
6. When the operation is not invertible (minimum, maximum, gcd), when you need range updates, or when each node needs richer data than a single number.
7. It delays a range update by storing a pending tag on a fully covered node. The tag is pushed to the two children just before an operation has to descend below that node, in queries as well as updates.
8. The two overlapping blocks must give the same answer as the range, which holds only if reusing an element changes nothing (`op(x, x) = x`). It buys `O(1)` queries (two lookups) instead of `O(log n)`.

</details>

[Back to Data Structures](../README.md)
