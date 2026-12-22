# Skip Lists: Express Lanes Built by Coin Flips

**Prerequisites:** [linked lists](../linked-lists/README.md), [expected value](../../00-foundations/math-for-cs/probability-distributions-and-bayes.md), [Big-O](../../01-complexity/big-o/README.md). Related: [balanced trees](../trees/03-balanced-trees-avl.md).

## 1. In plain words

A sorted linked list needs `O(n)` steps to find anything. Now imagine a metro. The local line stops at every station. A second line stops at about every second station, a third at about every fourth, and so on. To reach a station you ride the fastest line as far as you can without overshooting, drop to a slower line, repeat. You never ride more than a few stops on any line.

A **skip list** (described by William Pugh around 1990) builds those lines randomly. Every new key is given a **height** by flipping a coin: start at 1, and while the coin shows heads, grow by one level. A key of height `h` appears on lanes `1..h`. No rebalancing ever happens; the coin flips do the work.

| Operation | Expected cost | Worst case (very unlucky coins) |
|-----------|---------------|---------------------------------|
| Search, insert, delete | `O(log n)` | `O(n)` |
| Walk all keys in order | `O(n)` | `O(n)` |
| Memory | about `2n` pointers for `p = 1/2` | `n` times the level cap |

## 2. Build one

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

**The one idea to remember:** `_predecessors` does all the work. Search looks at the node after the level 0 predecessor, insert splices after the predecessors, and delete unlinks after them.

## 3. Why it is fast: heights are geometric

A key reaches height at least `k+1` with probability `1/2^k`, so about half the keys have height 1, a quarter height 2, and so on (a *geometric distribution*). The expected height is `1/(1-p) = 2`, so the structure stores only about two pointers per key. With `n` keys only a few reach height `log2 n`, and a search makes an expected `O(log n)` moves. Let us see that with 20,000 sequential keys, the order that ruins a plain binary search tree (BST):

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
```

The columns are height, observed count, and the ideal count `n / 2^h`. The average height is almost exactly 2, the number of lanes (15) is close to `log2 20000 = 14.3`, and a search takes about `log2 n` horizontal moves.

## 4. Choosing `p`: pointers against steps

`p` is the chance of growing one more level. A smaller `p` means fewer pointers per key but longer walks along each lane. Measure both with the same 20,000 keys and the same 2,000 searches:

```python
print("     p   pointers/key   levels   horizontal steps")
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
```

The pointer column follows the theory `1/(1-p)` closely, except at `p = 0.75`, where the cap cuts it just short of 4. A small `p` saves memory but walks further along each lane: 26.1 steps at 0.125 against 12.6 at 0.5. The last row shows why the cap matters. With `p = 0.75` hundreds of keys reach level 16, so the top lane is crowded and a search averages 149.9 steps: more pointers **and** slower.

## 5. Ordered queries: ranges, successor and floor

A hash table answers "is `x` here?" but not "what comes after `x`?". A skip list does, because level 0 is a plain sorted linked list. A **range scan** jumps to the start in `O(log n)` and then walks.

```python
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
print(list(irange(s, 15, 41)))
# [20, 30, 40]
print(successor(s, 20), successor(s, 50), floor(s, 35), floor(s, 5))
# 30 None 30 None
```

`floor(s, 5)` is `None` because the predecessor is the head, whose key is `None`.

## 6. Differential test

Random structures can hide bugs behind lucky shapes, so compare with a Python `set` after every step, over several seeds:

```python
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

Each run performs 4000 seeded random insert, delete and lookup operations, then compares the final sorted order. The printed numbers are the final set sizes.

## 7. What changes in real systems

- **Redis** sorted sets are documented as using a skip list together with a hash table for larger sets: the hash table finds a member's score, the skip list keeps members in score order.
- **LevelDB** keeps its in-memory write buffer (the memtable) in a skip list.
- **Concurrency.** Inserting into a skip list touches only a few pointers, which makes lock-free and concurrent versions simpler than concurrent rebalancing trees. Java's `ConcurrentSkipListMap` is one example.
- **Rank queries** need each forward pointer to also store how many keys it jumps over (its *width*). The code above does not do that.
- **Seeds.** We seeded the generator for reproducible lessons. If an attacker can predict the random numbers, they may be able to craft a workload that keeps the list flat, so use an unpredictable seed in production.
- **Cache behaviour.** Every step chases a pointer, so in practice each step costs more than a step through a flat array.

## 8. Common mistakes

1. **No maximum level.** A long run of heads creates an absurdly tall node. Cap the height (we use 16).
2. **A bad `p`.** Keep `p` at 1/2, or 1/4 for fewer pointers. A `p` close to 1 wastes memory and time.
3. **Starting each level from the head again.** Drop down from the node you reached; restarting throws the express lanes away.
4. **Forgetting duplicates.** Decide whether the structure is a set or a multiset, and check before drawing a height.
5. **Not lowering `level` after deletes.** It is harmless for correctness but every search walks through empty lanes.
6. **Redrawing heights.** A node keeps its height for life.
7. **Trusting one lucky seed.** Test with many seeds.

## 9. Two real-world examples

*Both are illustrative scenarios, not descriptions of a specific product.*

**A job scheduler.** Delayed jobs are stored by their due time. The worker repeatedly takes the earliest key, and an operator screen lists "everything due in the next five minutes". A skip list serves both: the smallest key is the first node on level 0, and the window is a range scan. A binary heap would give the earliest job but not the ordered window.

**A write buffer in a storage engine.** New writes arrive in random key order and must be flushed to disk in sorted order. Keeping them in a skip list means each write is `O(log n)` expected and the flush is a single walk along level 0.

## 10. Practice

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

```python
def count_range(sl, lo, hi):
    return sum(1 for _ in irange(sl, lo, hi))

print(count_range(s, 15, 41))
# 3
```

3. The smallest key is the first node on level 0.

```python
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

```python
def ceiling(sl, key):
    node = sl._predecessors(key)[0].next[0]
    return None if node is None else node.key

print(ceiling(s, 30), ceiling(s, 31), ceiling(s, 99))
# 30 40 None
```

5. Keep the keys in the skip list and the values in a dictionary, which is the pairing idea used for sorted sets: the list gives order, the dictionary gives `O(1)` lookup.

```python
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

## 11. Check yourself

1. Why is a skip list balanced without any rebalancing code?
2. What is the expected height of a node when `p = 1/2`, and what distribution describes node heights?
3. Where does a search start, and when does it drop down a level?
4. What does `_predecessors` return, and which three operations use it?
5. Why is a range scan cheap in a skip list but not in a hash table?
6. What do you trade when you lower `p`?
7. Why use an unpredictable seed in production?

<details>
<summary>Answers</summary>

1. Each key's height comes from independent coin flips, so on average half the keys appear on each next lane up. The lanes thin out like a balanced tree, whatever the insertion order.
2. 2 (that is `1/(1-p)`); heights follow a geometric distribution: `P(height >= k+1) = 1/2^k`.
3. At the head on the highest level in use. It drops when the next key on the current level is not smaller than the target, or there is no next key.
4. For every level, the last node with a key smaller than the target. Search, insert and delete all use it.
5. Level 0 is a sorted linked list: jump to the start in `O(log n)` and follow pointers. A hash table has no key order.
6. Fewer pointers per key (less memory) for longer walks along each lane.
7. So that nobody can predict the heights and craft a workload that makes the structure slow.

</details>

[Back to Data Structures](../README.md)
