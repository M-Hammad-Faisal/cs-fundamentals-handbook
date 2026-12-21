# Advanced Data Structures: Exercises

These problems go with the [Advanced Data Structures lesson](README.md). Try each one before opening its solution.

<details>
<summary>Setup code the solutions use (copied from the lessons)</summary>

```python
import math
import random
from collections import Counter
from itertools import accumulate
import random, math, heapq
from collections import defaultdict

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

sales = [5, 2, 7, 1, 9, 3, 6, 4]
prefix = [0, *accumulate(sales)]                  # prefix[i] = sum of the first i values
# [0, 5, 7, 14, 15, 24, 27, 33, 37]

def static_range_sum(l, r):                       # sum of sales[l:r], half-open
    return prefix[r] - prefix[l]

# 20 20

sales[3] = 100                                    # one correction...
# 20 119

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
# [5, 7, 7, 15, 9, 12, 6, 37]
# 20 37
fw.add(3, 99)                                     # sales[3] changes from 1 to 100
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

# [3, 4, 8] [7, 6, 4]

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
# [10, 40, 40, 60, 75, 90]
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

# [125, 319, 172, 268]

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
# 37 1
# 20 1
sum_tree.update(3, 100); min_tree.update(3, 100)
# 119 3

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
# 97 28
# [5, 6, 9, 14]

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
# 1 1 1

wrong = SparseTable([5, 2, 7, 1, 9, 3, 6, 4], op=lambda a, b: a + b)
# 17 10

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

# [645, 765, 795, 756]
# 2080 2080


ops = {"dist": 0, "nodes": 0, "pts": 0}   # operation counters, reset before each experiment

def reset():
    ops["dist"] = 0
    ops["nodes"] = 0
    ops["pts"] = 0

def dist2(a, b):
    """Squared Euclidean distance; every call is counted."""
    ops["dist"] += 1
    return sum((x - y) ** 2 for x, y in zip(a, b))

def brute_nn(points, q):
    best_i, best_d = -1, math.inf
    for i, p in enumerate(points):
        d = dist2(p, q)
        if d < best_d:
            best_i, best_d = i, d
    return best_i, best_d

def brute_knn(points, q, k):
    return sorted((dist2(p, q), i) for i, p in enumerate(points))[:k]

def brute_box(points, lo, hi):
    ops["dist"] += len(points)             # one box test per point
    return sorted(i for i, p in enumerate(points)
                  if all(l <= x <= h for x, l, h in zip(p, lo, hi)))

def brute_radius(points, q, r):
    return sorted(i for i, p in enumerate(points) if dist2(p, q) <= r * r)

rng = random.Random(42)
pts = [(rng.random(), rng.random()) for _ in range(10_000)]
q = (0.5, 0.5)
reset()
# (6855, 1.001325378259836e-05) 10000
reset()
# 13 10000


class Grid:
    def __init__(self, points, cell):
        self.points, self.cell = points, cell
        self.cells = defaultdict(list)
        for i, (x, y) in enumerate(points):
            self.cells[(int(x // cell), int(y // cell))].append(i)

    def box(self, lo, hi):
        """Indices of points inside the box lo..hi; counts cells and points looked at."""
        c = self.cell
        out = []
        for cx in range(int(lo[0] // c), int(hi[0] // c) + 1):
            for cy in range(int(lo[1] // c), int(hi[1] // c) + 1):
                ops["nodes"] += 1
                for i in self.cells.get((cx, cy), ()):
                    ops["pts"] += 1
                    x, y = self.points[i]
                    if lo[0] <= x <= hi[0] and lo[1] <= y <= hi[1]:
                        out.append(i)
        return sorted(out)

    def radius(self, q, r):
        cand = self.box((q[0] - r, q[1] - r), (q[0] + r, q[1] + r))
        return sorted(i for i in cand if dist2(self.points[i], q) <= r * r)

    def nn(self, q):
        """Search square rings of cells around q until no unseen cell can beat the best."""
        c = self.cell
        cx, cy = int(q[0] // c), int(q[1] // c)
        best_i, best_d, ring = -1, math.inf, 0
        max_ring = int(1 / c) + 2
        while ring <= max_ring:
            if best_i >= 0 and (max(ring - 1, 0) * c) ** 2 > best_d:
                break                       # every cell in this ring is farther than the best point
            for gx in range(cx - ring, cx + ring + 1):
                for gy in range(cy - ring, cy + ring + 1):
                    if max(abs(gx - cx), abs(gy - cy)) != ring:
                        continue
                    ops["nodes"] += 1
                    for i in self.cells.get((gx, gy), ()):
                        d = dist2(self.points[i], q)
                        if d < best_d:
                            best_i, best_d = i, d
            ring += 1
        return best_i, best_d

r = 0.02
for cell in (0.005, 0.02, 0.1, 0.5):
    g = Grid(pts, cell)
    expected = brute_radius(pts, q, r)
    reset()
    hits = g.radius(q, r)
    assert hits == expected
    print(f"{cell:<10}  {len(g.cells):>15}  {len(pts) / len(g.cells):>12.1f}  {ops['nodes']:>13}  {ops['pts']:>15}  {len(hits):>9}")
# cell size  non-empty cells  avg pts/cell  cells visited  points examined  true hits
# 0.005                  8811           1.1            100               23         13
# 0.02                   2452           4.1             16               61         13
# 0.1                     100         100.0              4              383         13
# 0.5                       4        2500.0              4            10000         13

g = Grid(pts, 0.02)
rng2 = random.Random(7)
total, bad = 0, 0
for _ in range(200):
    qq = (rng2.random(), rng2.random())
    reset(); a = g.nn(qq); total += ops["dist"]
    b = brute_nn(pts, qq)
    bad += a != b
# 0 35.4

class KDNode:
    __slots__ = ("idx", "point", "axis", "left", "right")
    def __init__(self, idx, point, axis, left, right):
        self.idx, self.point, self.axis, self.left, self.right = idx, point, axis, left, right

def build_kd(points):
    dims = len(points[0])
    def build(items, depth):
        if not items:
            return None
        axis = depth % dims                                   # cycle through the axes
        items = sorted(items, key=lambda t: t[1][axis])
        mid = len(items) // 2                                 # the median point becomes this node
        return KDNode(items[mid][0], items[mid][1], axis,
                      build(items[:mid], depth + 1), build(items[mid + 1:], depth + 1))
    return build(list(enumerate(points)), 0)

def kd_height(node):
    return 0 if node is None else 1 + max(kd_height(node.left), kd_height(node.right))

def kd_nn(root, q):
    best = [-1, math.inf]
    def visit(node):
        if node is None:
            return
        ops["nodes"] += 1
        d = dist2(node.point, q)
        if d < best[1]:
            best[0], best[1] = node.idx, d
        diff = q[node.axis] - node.point[node.axis]            # signed distance to the splitting plane
        near, far = (node.left, node.right) if diff < 0 else (node.right, node.left)
        visit(near)
        if diff * diff < best[1]:                              # the plane is closer than our best: far side may hide a better point
            visit(far)
    visit(root)
    return best[0], best[1]

def kd_knn(root, q, k):
    heap = []                                                 # max-heap by distance: store (-d, -idx)
    def visit(node):
        if node is None:
            return
        ops["nodes"] += 1
        d = dist2(node.point, q)
        if len(heap) < k:
            heapq.heappush(heap, (-d, -node.idx))
        elif (d, node.idx) < (-heap[0][0], -heap[0][1]):
            heapq.heapreplace(heap, (-d, -node.idx))
        diff = q[node.axis] - node.point[node.axis]
        near, far = (node.left, node.right) if diff < 0 else (node.right, node.left)
        visit(near)
        if len(heap) < k or diff * diff < -heap[0][0]:
            visit(far)
    visit(root)
    return sorted((-nd, -ni) for nd, ni in heap)

def kd_box(root, lo, hi):
    out = []
    def visit(node):
        if node is None:
            return
        ops["nodes"] += 1
        p, a = node.point, node.axis
        if all(l <= x <= h for x, l, h in zip(p, lo, hi)):
            out.append(node.idx)
        if lo[a] <= p[a]:                                      # box reaches the left side of the plane
            visit(node.left)
        if hi[a] >= p[a]:                                      # box reaches the right side
            visit(node.right)
    visit(root)
    return sorted(out)

tree = build_kd(pts)
# 14
reset()
# (6855, 1.001325378259836e-05) 27 27
reset()
# [(1.001325378259836e-05, 6855), (5.487448907828436e-05, 1215), (8.798070315068562e-05, 7770)]
# [(1.001325378259836e-05, 6855), (5.487448907828436e-05, 1215), (8.798070315068562e-05, 7770)]
reset()
# 103 168

def random_points(n, dims, seed):
    r = random.Random(seed)
    return [tuple(r.random() for _ in range(dims)) for _ in range(n)]

# differential test: k-d tree against brute force, several dimensions, 3 query types
checked = 0
for dims in (1, 2, 3, 5):
    data = random_points(500, dims, seed=dims)
    root = build_kd(data)
    r = random.Random(100 + dims)
    for _ in range(100):
        qq = tuple(r.random() for _ in range(dims))
        assert kd_nn(root, qq) == brute_nn(data, qq)
        assert kd_knn(root, qq, 5) == brute_knn(data, qq, 5)
        lo = tuple(r.random() * 0.7 for _ in range(dims))
        hi = tuple(l + 0.3 for l in lo)
        assert kd_box(root, lo, hi) == brute_box(data, lo, hi)
        checked += 3
# queries checked against brute force: 1200

for n in (1_000, 10_000, 100_000):
    data = random_points(n, 2, seed=n)
    root = build_kd(data)
    r = random.Random(n + 1)
    qs = [(r.random(), r.random()) for _ in range(200)]
    reset()
    for qq in qs:
        a = kd_nn(root, qq)
    print(f"{n:>7}   {n:>16}   {ops['dist'] / 200:>14.1f}   {ops['nodes'] / 200:>9.1f}   {ops['dist'] / 200 / n:>17.4f}")
#       n   brute dist calcs   k-d dist calcs   k-d nodes   fraction examined
#    1000               1000             15.3        15.3              0.0153
#   10000              10000             19.4        19.4              0.0019
#  100000             100000             23.7        23.7              0.0002

for dims in (2, 8, 32):
    data = random_points(10_000, dims, seed=dims)
    root = build_kd(data)
    r = random.Random(5)
    qs = [tuple(r.random() for _ in range(dims)) for _ in range(50)]
    reset()
    answers = [kd_nn(root, qq) for qq in qs]
    examined = ops["dist"] / len(qs)
    assert answers == [brute_nn(data, qq) for qq in qs]          # still exact, just not faster
    ratios = []
    for qq in qs:
        all_d = [math.sqrt(sum((x - y) ** 2 for x, y in zip(p, qq))) for p in data]
        ratios.append(min(all_d) / max(all_d))
    print(f"{dims:>4}   {examined:>29.1f}   {examined / 10_000:>8.3f}   {sum(ratios) / len(ratios):>25.3f}")
# dims   avg points examined (of 10000)   fraction   nearest/farthest distance
#    2                            19.5      0.002                       0.005
#    8                           665.8      0.067                       0.146
#   32                         10000.0      1.000                       0.448

class QuadTree:
    """Point-region quadtree: a square splits into four equal quadrants once it holds more than `capacity` points."""
    def __init__(self, x, y, size, capacity=4, depth=0, max_depth=12):
        self.x, self.y, self.size = x, y, size              # lower-left corner and side length
        self.capacity, self.depth, self.max_depth = capacity, depth, max_depth
        self.items = []                                     # (idx, (px, py)) while this is a leaf
        self.children = None                                # [SW, SE, NW, NE] after splitting

    def _child_for(self, p):
        half = self.size / 2
        return self.children[(p[0] >= self.x + half) + 2 * (p[1] >= self.y + half)]

    def insert(self, idx, p):
        if self.children is not None:
            return self._child_for(p).insert(idx, p)
        self.items.append((idx, p))
        if len(self.items) > self.capacity and self.depth < self.max_depth:   # depth cap stops endless splits of duplicates
            self._split()

    def _split(self):
        half = self.size / 2
        self.children = [QuadTree(self.x + dx * half, self.y + dy * half, half, self.capacity,
                                  self.depth + 1, self.max_depth)
                         for dy in (0, 1) for dx in (0, 1)]
        old, self.items = self.items, []
        for idx, p in old:
            self._child_for(p).insert(idx, p)

    def box(self, lo, hi, out=None):
        out = [] if out is None else out
        ops["nodes"] += 1
        if lo[0] > self.x + self.size or hi[0] < self.x or lo[1] > self.y + self.size or hi[1] < self.y:
            return out                                      # this square does not touch the query box: skip the whole subtree
        if self.children is not None:
            for c in self.children:
                c.box(lo, hi, out)
        else:
            for idx, p in self.items:
                ops["pts"] += 1
                if lo[0] <= p[0] <= hi[0] and lo[1] <= p[1] <= hi[1]:
                    out.append(idx)
        return out

    def stats(self):
        """(leaves, max depth)"""
        if self.children is None:
            return 1, self.depth
        s = [c.stats() for c in self.children]
        return sum(a for a, _ in s), max(b for _, b in s)

    def show(self, indent=0):
        pad = "  " * indent
        if self.children is None:
            pts_txt = ", ".join(f"{i}" for i, _ in self.items)
            return f"{pad}leaf [{pts_txt}]\n"
        names = ("SW", "SE", "NW", "NE")
        return f"{pad}split\n" + "".join(f"{pad}{n}:\n" + c.show(indent + 1) for n, c in zip(names, self.children))

demo = [(0.1, 0.1), (0.2, 0.15), (0.12, 0.3), (0.3, 0.2), (0.15, 0.22), (0.8, 0.85), (0.7, 0.6)]
qt_demo = QuadTree(0.0, 0.0, 1.0, capacity=2)
for i, p in enumerate(demo):
    qt_demo.insert(i, p)
# split
# SW:
#   split
#   SW:
#     split
#     SW:
#       leaf [0]
#     SE:
#       leaf []
#     NW:
#       leaf []
#     NE:
#       leaf [1, 4]
#   SE:
#     leaf [3]
#   NW:
#     leaf [2]
#   NE:
#     leaf []
# SE:
#   leaf []
# NW:
#   leaf []
# NE:
#   leaf [5, 6]
#

def clustered(n, seed):
    """Seeded data: 90 percent in two tight blobs, 10 percent spread everywhere."""
    r = random.Random(seed)
    out = []
    for _ in range(n):
        u = r.random()
        if u < 0.45:   c = (0.2, 0.2)
        elif u < 0.9:  c = (0.75, 0.7)
        else:          c = None
        if c is None:
            out.append((r.random(), r.random()))
        else:
            out.append((min(max(r.gauss(c[0], 0.02), 0), 0.999999), min(max(r.gauss(c[1], 0.02), 0), 0.999999)))
    return out

cdata = clustered(5_000, seed=3)
qt = QuadTree(0.0, 0.0, 1.0, capacity=8)
for i, p in enumerate(cdata):
    qt.insert(i, p)
leaves, depth = qt.stats()
# 1426 10

r = random.Random(11)
checked = 0
for _ in range(200):
    lo = (r.random() * 0.9, r.random() * 0.9)
    hi = (lo[0] + r.random() * 0.1, lo[1] + r.random() * 0.1)
    assert sorted(qt.box(lo, hi)) == brute_box(cdata, lo, hi)
    checked += 1
# box queries checked against brute force: 200

lo, hi = (0.70, 0.65), (0.80, 0.75)                # a window over the dense blob
reset(); hits = qt.box(lo, hi); print(len(hits), ops["nodes"], ops["pts"])
# 2241 897 2288
sparse_lo, sparse_hi = (0.40, 0.45), (0.50, 0.55)  # a window over an almost empty area
reset(); hits = qt.box(sparse_lo, sparse_hi); print(len(hits), ops["nodes"], ops["pts"])
# 7 41 20

# the same 5000 points in a uniform grid: cell size 0.05 is fine for the sparse area but overloaded in the blobs
gc = Grid(cdata, 0.05)
# 600 308

# duplicates: max_depth stops the endless split
dup = QuadTree(0.0, 0.0, 1.0, capacity=2)
for i in range(10):
    dup.insert(i, (0.3, 0.3))
# (37, 12) 10

R_EARTH_KM = 6371.0088

def haversine_km(a, b):
    """Great-circle distance between (lat, lon) points in degrees on a sphere of mean Earth radius."""
    la1, lo1, la2, lo2 = map(math.radians, (a[0], a[1], b[0], b[1]))
    h = math.sin((la2 - la1) / 2) ** 2 + math.cos(la1) * math.cos(la2) * math.sin((lo2 - lo1) / 2) ** 2
    return 2 * R_EARTH_KM * math.asin(math.sqrt(h))

london, paris = (51.5074, -0.1278), (48.8566, 2.3522)
# 343.6

def euclid_deg(a, b):
    return math.hypot(a[0] - b[0], a[1] - b[1])

# one degree of longitude is shorter the further you are from the equator
for lat in (0, 45, 60, 80):
    print(lat, round(haversine_km((lat, 0), (lat, 1)), 1), round(haversine_km((lat, 0), (lat + 1, 0)), 1))
# 0 111.2 111.2
# 45 78.6 111.2
# 60 55.6 111.2
# 80 19.3 111.2

# antimeridian: 0.2 degrees apart on the globe, 359.8 apart on paper
a, b = (0.0, 179.9), (0.0, -179.9)
# 359.8 22.2

def to_xyz(p):
    la, lo = math.radians(p[0]), math.radians(p[1])
    return (math.cos(la) * math.cos(lo), math.cos(la) * math.sin(lo), math.sin(la))

def chord_to_km(chord):
    return 2 * R_EARTH_KM * math.asin(min(1.0, chord / 2))

# 22.2

# how often does "nearest by Euclidean distance on degrees" disagree with the true nearest?
r = random.Random(2024)
places = [(r.uniform(55, 80), r.uniform(-180, 180)) for _ in range(2_000)]   # high latitudes, all longitudes
queries = [(r.uniform(55, 80), r.uniform(-180, 180)) for _ in range(300)]
wrong_deg = 0
for qq in queries:
    best_true = min(range(len(places)), key=lambda i: haversine_km(places[i], qq))
    best_deg = min(range(len(places)), key=lambda i: euclid_deg(places[i], qq))
    wrong_deg += best_true != best_deg
# 110 of 300

# fix: index 3-D unit vectors in a k-d tree; chord distance is monotonic in great-circle distance
xyz = [to_xyz(p) for p in places]
tree3 = build_kd(xyz)
wrong_xyz = 0
for qq in queries:
    i_tree, _ = kd_nn(tree3, to_xyz(qq))
    best_true = min(range(len(places)), key=lambda i: haversine_km(places[i], qq))
    wrong_xyz += i_tree != best_true
# 0 of 300
```

</details>

## Problems

### Skip Lists, Treaps and Range-Query Structures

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

### Spatial Data Structures

1. Write `kd_radius(root, q, r)` returning every point within distance `r` of `q`, pruning with the splitting plane. Test it against `brute_radius` on 100 seeded queries and print the number of nodes it visits for one query.
2. For 10,000 uniform points in the unit square, what cell size gives about 4 points per cell? Derive it, build the grid, and check the average points per non-empty cell.
3. Build k-d trees from 1, 3, 7 and 1,000 points and print their heights. What formula do the heights follow?
4. Insert 500 points **already sorted** into a k-d tree one by one (plain insertion, no rebalancing). Compare the height with the median-built tree. Why is the median build better?
5. A search window of `+-1` degree of longitude around `179.5` must also find points near `-179.5`. Write `lon_windows(lon, delta)` that returns one or two longitude intervals, and test it on `179.5` and `10.0`.
6. Add a **node budget** to the nearest-neighbour search: stop after visiting `budget` nodes and return the best point so far. On the 32-dimensional data from section 5, measure how often the answer equals the exact nearest neighbour for budgets 100, 1000 and 5000. What does this show about approximate search?

<details>
<summary>Solutions</summary>

1. ```python
   def kd_radius(root, q, r):
       out = []
       def visit(node):
           if node is None:
               return
           ops["nodes"] += 1
           if dist2(node.point, q) <= r * r:
               out.append(node.idx)
           diff = q[node.axis] - node.point[node.axis]
           near, far = (node.left, node.right) if diff < 0 else (node.right, node.left)
           visit(near)
           if diff * diff <= r * r:
               visit(far)
       visit(root)
       return sorted(out)

   root2 = build_kd(pts)
   r = random.Random(9)
   for _ in range(100):
       qq = (r.random(), r.random())
       assert kd_radius(root2, qq, 0.05) == brute_radius(pts, qq, 0.05)
   reset(); res = kd_radius(root2, q, 0.05)
   print(len(res), ops["nodes"])
   # 69 150
   ```
   The far side is searched only when the circle crosses the splitting plane (`diff^2 <= r^2`). It matched brute force on all 100 queries and visited 150 of 10,000 nodes for the example.
2. ```python
   cell = math.sqrt(4 / len(pts))
   g2 = Grid(pts, cell)
   print(round(cell, 4), round(len(pts) / len(g2.cells), 2))
   # 0.02 4.08
   ```
   There are `1 / cell^2` cells, so points per cell is `n * cell^2`; setting that to 4 gives `cell = sqrt(4 / n) = 0.02`. The measured 4.08 is slightly above 4 because a few cells are empty and are not counted.
3. ```python
   print([kd_height(build_kd(random_points(n, 2, seed=n))) for n in (1, 3, 7, 1000)])
   # [1, 2, 3, 10]
   ```
   The height is `floor(log2 n) + 1`: choosing the median every time halves the problem, so the tree is as balanced as possible.
4. ```python
   def kd_insert(root, idx, p, dims=2):
       if root is None:
           return KDNode(idx, p, 0, None, None)
       node = root
       while True:
           side = "left" if p[node.axis] < node.point[node.axis] else "right"
           nxt = getattr(node, side)
           if nxt is None:
               setattr(node, side, KDNode(idx, p, (node.axis + 1) % dims, None, None))
               return root
           node = nxt

   sorted_pts = sorted(random_points(500, 2, seed=1))
   bad = None
   for i, p in enumerate(sorted_pts):
       bad = kd_insert(bad, i, p)
   print(kd_height(bad), kd_height(build_kd(sorted_pts)))
   # 34 9
   ```
   Insertion order matters: the sorted input produces a tree of height 34 against 9 for the median build (it is not 500 because the second axis still splits points on alternate levels). A tall tree makes every query visit many more nodes. Median building (or periodic rebuilding) keeps the height near `log2 n`.
5. ```python
   def lon_windows(lon, delta):
       lo, hi = lon - delta, lon + delta
       if lo < -180:
           return [(lo + 360, 180.0), (-180.0, hi)]
       if hi > 180:
           return [(lo, 180.0), (-180.0, hi - 360)]
       return [(lo, hi)]
   print(lon_windows(179.5, 1.0), lon_windows(10.0, 1.0))
   # [(178.5, 180.0), (-180.0, -179.5)] [(9.0, 11.0)]
   ```
   Run the box query once per window and merge the results (then filter with the exact haversine distance).
6. ```python
   def kd_nn_budget(root, q, budget):
       best, used = [-1, math.inf], [0]
       def visit(node):
           if node is None or used[0] >= budget:
               return
           used[0] += 1
           d = dist2(node.point, q)
           if d < best[1]:
               best[0], best[1] = node.idx, d
           diff = q[node.axis] - node.point[node.axis]
           near, far = (node.left, node.right) if diff < 0 else (node.right, node.left)
           visit(near)
           if diff * diff < best[1]:
               visit(far)
       visit(root)
       return best[0]

   data32 = random_points(10_000, 32, seed=32)
   root32 = build_kd(data32)
   r = random.Random(5)
   qs32 = [tuple(r.random() for _ in range(32)) for _ in range(50)]
   exact = [brute_nn(data32, qq)[0] for qq in qs32]
   for budget in (100, 1000, 5000):
       hit = sum(kd_nn_budget(root32, qq, budget) == e for qq, e in zip(qs32, exact))
       print(budget, hit / 50)
   # 100 0.1
   # 1000 0.48
   # 5000 0.8
   ```
   Examining 1 percent of the nodes finds the true neighbour 10 percent of the time, 10 percent of the nodes 48 percent, half of them 80 percent. This is **recall versus work**, the central trade-off of approximate search. A plain budget-limited tree is a poor way to do it in 32-D (IVF and HNSW reach high recall with far less work because they are built for it), but the shape of the trade-off is the same.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Skip Lists, Treaps and Range-Query Structures](01-skip-lists-treaps-and-range-query-structures.md) · [Spatial Data Structures](02-spatial-structures-k-d-trees-and-quadtrees.md)
