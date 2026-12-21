# Advanced Algorithms: Exercises

These problems go with the [Advanced Algorithms lesson](README.md). Try each one before opening its solution.

<details>
<summary>Setup code the solutions use (copied from the lessons)</summary>

```python
import random
import math
from collections import Counter
from itertools import combinations, product
import hashlib
from fractions import Fraction
import random, math

array = [1] * 20 + [0] * 180                                         # 10% ones
random.Random(1).shuffle(array)

def las_vegas_find(arr, rng):
    """Probe random positions until a 1 is found. Always right; the number of probes is random."""
    probes = 0
    while True:
        probes += 1
        i = rng.randrange(len(arr))
        if arr[i] == 1:
            return i, probes

def monte_carlo_find(arr, rng, max_probes):
    """Give up after max_probes. Fast and bounded, but may wrongly report 'none'."""
    for _ in range(max_probes):
        i = rng.randrange(len(arr))
        if arr[i] == 1:
            return i
    return None

rng = random.Random(2)
probe_counts = [las_vegas_find(array, rng)[1] for _ in range(2000)]
# 10.4515 82

rng = random.Random(3)
trials = 5000
misses = sum(monte_carlo_find(array, rng, 10) is None for _ in range(trials))
# 0.3574 0.3486784401000001

def quicksort(a, choose_pivot, counter):
    if len(a) <= 1:
        return a
    pivot = choose_pivot(a)
    counter[0] += len(a)                                             # each element is compared with the pivot once
    less = [x for x in a if x < pivot]
    equal = [x for x in a if x == pivot]
    more = [x for x in a if x > pivot]
    return quicksort(less, choose_pivot, counter) + equal + quicksort(more, choose_pivot, counter)

def comparisons(data, choose_pivot):
    counter = [0]
    result = quicksort(data, choose_pivot, counter)
    assert result == sorted(data)
    return counter[0]

n = 400
sorted_input = list(range(n))
first_pivot = lambda a: a[0]
# first-element pivot on sorted input: 80199

runs = []
for seed in range(30):
    rng = random.Random(seed)
    runs.append(comparisons(sorted_input, lambda a: rng.choice(a)))
# random pivot, 30 seeded runs: min 3601 mean 3916 max 4409
# 2 n ln n = 4793 and n(n+1)/2 = 80200

def quickselect(a, k, rng, counter):
    """k-th smallest (0-based). Las Vegas: always correct, expected O(n) comparisons."""
    while True:
        pivot = rng.choice(a)
        counter[0] += len(a)
        less = [x for x in a if x < pivot]
        equal = [x for x in a if x == pivot]
        if k < len(less):
            a = less
        elif k < len(less) + len(equal):
            return pivot
        else:
            k -= len(less) + len(equal)
            a = [x for x in a if x > pivot]

rng = random.Random(5)
data = [rng.randrange(10_000) for _ in range(2001)]
expected = sorted(data)

ok = all(quickselect(data, k, random.Random(k), [0]) == expected[k] for k in range(0, 2001, 37))
# matches sorted() for 55 values of k: True

for size in (1000, 2000, 4000, 8000):
    sample = [rng.randrange(10 ** 9) for _ in range(size)]
    counter = [0]
    quickselect(sample, size // 2, rng, counter)
    print(size, counter[0], round(counter[0] / size, 2))
# 1000 2100 2.1
# 2000 6125 3.06
# 4000 15560 3.89
# 8000 30729 3.84

def median_of_medians_select(a, k, counter):
    """k-th smallest (0-based) in worst-case O(n) time. Deterministic."""
    if len(a) <= 5:
        counter[0] += len(a)
        return sorted(a)[k]
    counter[0] += len(a)                                             # cost of sorting the small groups
    groups = [sorted(a[i:i + 5]) for i in range(0, len(a), 5)]
    medians = [g[len(g) // 2] for g in groups]
    pivot = median_of_medians_select(medians, len(medians) // 2, counter)
    counter[0] += len(a)                                             # cost of partitioning
    less = [x for x in a if x < pivot]
    equal = [x for x in a if x == pivot]
    if k < len(less):
        return median_of_medians_select(less, k, counter)
    if k < len(less) + len(equal):
        return pivot
    more = [x for x in a if x > pivot]
    return median_of_medians_select(more, k - len(less) - len(equal), counter)

rng = random.Random(8)
for trial in range(300):
    size = rng.randrange(1, 120)
    sample = [rng.randrange(40) for _ in range(size)]                # many duplicates on purpose
    k = rng.randrange(size)
    assert median_of_medians_select(sample, k, [0]) == sorted(sample)[k]
# 300 random tests passed

for size in (1000, 2000, 4000, 8000):
    counter = [0]
    median_of_medians_select(list(range(size)), size // 2, counter)  # sorted input is no problem
    print(size, counter[0], round(counter[0] / size, 2))
# 1000 5892 5.89
# 2000 12205 6.1
# 4000 24922 6.23
# 8000 50508 6.31

def reservoir_sample(stream, k, rng):
    reservoir = []
    for i, item in enumerate(stream, start=1):
        if i <= k:
            reservoir.append(item)
        else:
            j = rng.randrange(i)                                     # uniform in 0..i-1
            if j < k:                                                # happens with probability k/i
                reservoir[j] = item
    return reservoir

rng = random.Random(11)
runs = 30_000
counts = Counter()
for _ in range(runs):
    counts.update(reservoir_sample(iter(range(10)), 3, rng))          # a one-pass iterator, length unknown to the code
expected_each = runs * 3 / 10
# [(0, 9076), (1, 9063), (2, 9044), (3, 9035), (4, 8990), (5, 9002), (6, 8884), (7, 8919), (8, 9043), (9, 8944)]
# largest deviation from 9000.0 is 116

def fisher_yates(a, choices):
    a = list(a)
    for i, j in zip(range(len(a) - 1, 0, -1), choices):              # j is in 0..i
        a[i], a[j] = a[j], a[i]
    return tuple(a)

def naive_shuffle(a, choices):
    a = list(a)
    for i, j in enumerate(choices):                                  # j is in 0..n-1: anywhere
        a[i], a[j] = a[j], a[i]
    return tuple(a)

n = 3
naive = Counter(naive_shuffle(range(n), c) for c in product(range(n), repeat=n))                   # all 27 equally likely choice sequences
fair = Counter(fisher_yates(range(n), c) for c in product(*[range(i + 1) for i in range(n - 1, 0, -1)]))  # all 3*2 = 6
# [((0, 1, 2), 4), ((0, 2, 1), 5), ((1, 0, 2), 5), ((1, 2, 0), 5), ((2, 0, 1), 4), ((2, 1, 0), 4)]
# [((0, 1, 2), 1), ((0, 2, 1), 1), ((1, 0, 2), 1), ((1, 2, 0), 1), ((2, 0, 1), 1), ((2, 1, 0), 1)]

def miller_rabin_round(n, a):
    """False means 'definitely composite'; True means 'probably prime' for this base."""
    d, s = n - 1, 0
    while d % 2 == 0:
        d //= 2
        s += 1
    x = pow(a, d, n)
    if x in (1, n - 1):
        return True
    for _ in range(s - 1):
        x = x * x % n
        if x == n - 1:
            return True
    return False

def is_probable_prime(n, rng, rounds=20):
    if n < 2:
        return False
    for p in (2, 3, 5, 7):
        if n % p == 0:
            return n == p
    return all(miller_rabin_round(n, rng.randrange(2, n - 1)) for _ in range(rounds))

def sieve(limit):
    flags = [True] * limit
    flags[0:2] = [False, False]
    for i in range(2, int(limit ** 0.5) + 1):
        if flags[i]:
            flags[i * i::i] = [False] * len(flags[i * i::i])
    return flags

LIMIT = 10_000
truth = sieve(LIMIT)
rng = random.Random(13)
wrong = [n for n in range(LIMIT) if is_probable_prime(n, rng) != truth[n]]
# disagreements with the sieve below 10000: []

def fermat_passes_all_coprime_bases(n):
    return all(pow(a, n - 1, n) == 1 for a in range(2, n) if math.gcd(a, n) == 1)

carmichael = [561, 1105, 1729, 2465, 2821, 6601, 8911]
# [(561, True, False), (1105, True, False), (1729, True, False), (2465, True, False), (2821, True, False), (6601, True, False), (8911, True, False)]

composites = [n for n in range(4, LIMIT) if not truth[n]]
fermat2 = [n for n in composites if pow(2, n - 1, n) == 1]
strong2 = [n for n in composites if miller_rabin_round(n, 2)]
# 22 composites below 10000 fool a single base-2 Fermat test; 5 fool a single base-2 Miller-Rabin round
# [2047, 3277, 4033, 4681, 8321]

# two K4 cliques (vertices 0-3 and 4-7) joined by two bridge edges: the minimum cut has 2 edges
clique_a = list(combinations(range(4), 2))
clique_b = list(combinations(range(4, 8), 2))
edges = clique_a + clique_b + [(3, 4), (0, 7)]
N = 8

def karger_once(n, edges, rng):
    parent = list(range(n))
    def find(x):
        while parent[x] != x:
            parent[x] = parent[parent[x]]
            x = parent[x]
        return x
    order = edges[:]
    rng.shuffle(order)
    components = n
    for u, v in order:
        if components == 2:
            break
        ru, rv = find(u), find(v)
        if ru != rv:                                                 # skipping self-loops
            parent[ru] = rv
            components -= 1
    return sum(find(u) != find(v) for u, v in edges)

def brute_force_min_cut(n, edges):
    best = len(edges)
    for mask in range(1, 2 ** (n - 1)):                             # vertex n-1 is always on side 0
        best = min(best, sum(((mask >> u) & 1) != ((mask >> v) & 1) for u, v in edges))
    return best

true_min = brute_force_min_cut(N, edges)
rng = random.Random(17)
single = [karger_once(N, edges, rng) for _ in range(3000)]
# true min cut: 2 | single-run success rate: 0.209 | guaranteed at least 0.036

def karger_repeated(n, edges, rng, repeats):
    return min(karger_once(n, edges, rng) for _ in range(repeats))

for repeats in (1, 5, 20, 60):
    successes = sum(karger_repeated(N, edges, rng, repeats) == true_min for _ in range(400))
    print(repeats, "repeats:", successes / 400)
# 1 repeats: 0.2375
# 5 repeats: 0.645
# 20 repeats: 0.9925
# 60 repeats: 1.0


class CountMinSketch:
    def __init__(self, epsilon, delta):
        self.width = math.ceil(math.e / epsilon)
        self.depth = math.ceil(math.log(1 / delta))
        self.table = [[0] * self.width for _ in range(self.depth)]

    def _slot(self, row, item):                                      # blake2b gives the same value in every run (unlike str hash())
        digest = hashlib.blake2b(f"{row}:{item}".encode(), digest_size=8).digest()
        return int.from_bytes(digest, "big") % self.width

    def add(self, item):
        for row in range(self.depth):
            self.table[row][self._slot(row, item)] += 1

    def estimate(self, item):
        return min(self.table[row][self._slot(row, item)] for row in range(self.depth))

rng = random.Random(21)
vocabulary = [f"item{i}" for i in range(20_000)]
weights = [1 / (rank + 1) for rank in range(20_000)]                   # a few items are very common, most are rare
stream = rng.choices(vocabulary, weights=weights, k=50_000)
exact = Counter(stream)

sketch = CountMinSketch(epsilon=0.01, delta=0.01)
for item in stream:
    sketch.add(item)

errors = [sketch.estimate(item) - exact[item] for item in vocabulary]
bound = 0.01 * len(stream)
# table: 5 rows x 272 columns = 1360 counters for 9497 distinct items
# underestimates: 0 | largest overestimate: 198 | bound epsilon*N: 500.0
# items over the bound: 0
# most common item: ('item0', 4804) estimated 4868

def vertex_cover_2approx(edges):
    covered, cover = set(), set()
    for u, v in edges:
        if u not in covered and v not in covered:                    # an edge of the matching: take both ends
            cover |= {u, v}
            covered |= {u, v}
    return cover

def brute_force_vertex_cover(n, edges):
    for size in range(n + 1):
        for subset in combinations(range(n), size):
            chosen = set(subset)
            if all(u in chosen or v in chosen for u, v in edges):
                return size

def greedy_set_cover(universe, sets):
    uncovered, chosen = set(universe), []
    while uncovered:
        best = max(range(len(sets)), key=lambda i: len(sets[i] & uncovered))
        chosen.append(best)
        uncovered -= sets[best]
    return chosen

def brute_force_set_cover(universe, sets):
    for size in range(1, len(sets) + 1):
        for subset in combinations(range(len(sets)), size):
            if set().union(*(sets[i] for i in subset)) >= set(universe):
                return size

rng = random.Random(31)
worst_vc = 0.0
for _ in range(200):
    n = 8
    edges = [e for e in combinations(range(n), 2) if rng.random() < 0.3]
    if not edges:
        continue
    cover = vertex_cover_2approx(edges)
    assert all(u in cover or v in cover for u, v in edges)           # it really is a cover
    worst_vc = max(worst_vc, len(cover) / brute_force_vertex_cover(n, edges))
# vertex cover: worst ratio over 200 random graphs = 2.0

worst_sc, universe = 0.0, range(12)
for _ in range(300):
    sets = [set(rng.sample(universe, rng.randint(2, 6))) for _ in range(8)]
    leftover = set(universe) - set().union(*sets)
    sets += [{x} for x in leftover]                                  # make sure a cover exists
    greedy = greedy_set_cover(universe, sets)
    assert set().union(*(sets[i] for i in greedy)) == set(universe)
    worst_sc = max(worst_sc, len(greedy) / brute_force_set_cover(universe, sets))
# set cover: worst ratio over 300 random instances = 1.333 | harmonic bound H(6) = 2.45

def euclid(p, q):
    return math.dist(p, q)

def mst_preorder_tour(points):
    n = len(points)
    in_tree, parent = {0}, {}
    best = {i: (euclid(points[0], points[i]), 0) for i in range(1, n)}
    children = {i: [] for i in range(n)}
    while len(in_tree) < n:                                          # Prim's algorithm
        v = min(best, key=lambda i: best[i][0])
        children[best[v][1]].append(v)
        in_tree.add(v)
        del best[v]
        for i in best:
            d = euclid(points[v], points[i])
            if d < best[i][0]:
                best[i] = (d, v)
    tour, stack = [], [0]
    while stack:                                                     # preorder walk of the tree
        v = stack.pop()
        tour.append(v)
        stack.extend(reversed(children[v]))
    return tour

def tour_length(points, tour):
    return sum(euclid(points[tour[i]], points[tour[(i + 1) % len(tour)]]) for i in range(len(tour)))

def brute_force_tsp(points):
    from itertools import permutations
    n = len(points)
    return min(tour_length(points, (0,) + p) for p in permutations(range(1, n)))

worst_tsp = 0.0
for _ in range(40):
    pts = [(rng.random(), rng.random()) for _ in range(8)]
    approx = tour_length(pts, mst_preorder_tour(pts))
    worst_tsp = max(worst_tsp, approx / brute_force_tsp(pts))
# metric TSP: worst ratio over 40 random instances = 1.397

def subset_sums(nums):
    sums = [(0, ())]
    for x in nums:
        sums += [(s + x, chosen + (x,)) for s, chosen in sums]
    return sums

def meet_in_the_middle(nums, target):
    half = len(nums) // 2
    left, right = subset_sums(nums[:half]), subset_sums(nums[half:])
    ops = len(left) + len(right)                                     # the work of building both lists
    right_by_sum = {}
    for s, chosen in right:
        right_by_sum.setdefault(s, chosen)
    for s, chosen in left:
        ops += 1                                                     # one lookup per left sum
        if target - s in right_by_sum:
            return chosen + right_by_sum[target - s], ops
    return None, ops

rng = random.Random(41)
for n in (10, 14, 16):                                               # small enough to verify by brute force
    nums = [rng.randrange(1, 1000) for _ in range(n)]
    for target in (sum(nums[::2]), sum(nums) + 1):                   # one reachable target, one impossible one
        found, ops = meet_in_the_middle(nums, target)
        brute = any(s == target for s, _ in subset_sums(nums))
        assert (found is not None) == brute
        assert found is None or sum(found) == target
# meet in the middle agrees with brute force on 6 checks

n = 36
nums = [rng.randrange(10 ** 6, 10 ** 7) for _ in range(n)]
target = sum(nums[1::3])                                             # a subset that definitely exists
found, ops = meet_in_the_middle(nums, target)
# n = 36 | found a valid subset: True | operations: 524449 | brute force would try: 68719476736

def knapsack_branch_and_bound(values, weights, capacity):
    items = sorted(range(len(values)), key=lambda i: values[i] / weights[i], reverse=True)
    v = [values[i] for i in items]
    w = [weights[i] for i in items]
    n = len(items)
    best = 0
    nodes = 0

    def bound(i, value, room):                                       # optimistic value of the remaining items, fractions allowed
        for j in range(i, n):
            if w[j] <= room:
                room -= w[j]
                value += v[j]
            else:
                return value + v[j] * room / w[j]
        return value

    def explore(i, value, room):
        nonlocal best, nodes
        nodes += 1
        best = max(best, value)
        if i == n or bound(i, value, room) <= best:
            return                                                   # prune: cannot beat the best so far
        if w[i] <= room:
            explore(i + 1, value + v[i], room - w[i])                # take item i
        explore(i + 1, value, room)                                  # leave item i

    explore(0, 0, capacity)
    return best, nodes

def knapsack_dp(values, weights, capacity):
    table = [0] * (capacity + 1)
    for val, wt in zip(values, weights):
        for c in range(capacity, wt - 1, -1):
            table[c] = max(table[c], table[c - wt] + val)
    return table[capacity]

rng = random.Random(51)
for n in (15, 20, 25):
    weights = [rng.randrange(5, 40) for _ in range(n)]
    values = [w + rng.randrange(0, 15) for w in weights]             # values correlated with weights: a harder case
    capacity = sum(weights) // 2
    best, nodes = knapsack_branch_and_bound(values, weights, capacity)
    assert best == knapsack_dp(values, weights, capacity)
    print("n =", n, "| best value:", best, "| nodes explored:", nodes, "| full tree:", 2 ** (n + 1) - 1)
# n = 15 | best value: 255 | nodes explored: 27 | full tree: 65535
# n = 20 | best value: 320 | nodes explored: 92 | full tree: 2097151
# n = 25 | best value: 481 | nodes explored: 72 | full tree: 67108863


def cross(o, a, b):
    """Twice the signed area of triangle o, a, b."""
    return (a[0] - o[0]) * (b[1] - o[1]) - (a[1] - o[1]) * (b[0] - o[0])

def orient(o, a, b):
    c = cross(o, a, b)
    return (c > 0) - (c < 0)          # +1 left turn, -1 right turn, 0 collinear

# 12
# 1 -1 0

# decimals that are collinear on paper (all three lie on y = 3x)
p, q, r = (0.1, 0.3), (0.2, 0.6), (0.4, 1.2)
# -1.3877787807814457e-17
P, Q, R = [(Fraction(str(x)), Fraction(str(y))) for x, y in (p, q, r)]
# 0

# the stored floats are NOT exactly on a line; floats lose even the sign
o = (0.762280082457942, 0.0021060533511106927)
a = (1.2076672765127434, 0.7236460856918933)
b = (1.653054470567545, 1.4451861180326757)
# 0.0
exact = cross(*[tuple(map(Fraction, pt)) for pt in (o, a, b)])
# -1.29554947480635e-16 -1

def area2(poly):
    """Twice the signed area (positive when vertices run counter-clockwise)."""
    n = len(poly)
    return sum(poly[i][0] * poly[(i + 1) % n][1] - poly[(i + 1) % n][0] * poly[i][1] for i in range(n))

square = [(0, 0), (4, 0), (4, 4), (0, 4)]
lshape = [(0, 0), (4, 0), (4, 2), (2, 2), (2, 4), (0, 4)]
# 16.0 12.0 -16.0

def on_segment(p, a, b):
    return cross(a, b, p) == 0 and min(a[0], b[0]) <= p[0] <= max(a[0], b[0]) and min(a[1], b[1]) <= p[1] <= max(a[1], b[1])

def locate(p, poly):
    """'inside', 'boundary' or 'outside' for a simple polygon; exact for integer coordinates."""
    n, inside = len(poly), False
    for i in range(n):
        a, b = poly[i], poly[(i + 1) % n]
        if on_segment(p, a, b):
            return "boundary"
        if (a[1] > p[1]) != (b[1] > p[1]):           # half-open rule: edge crosses the horizontal line through p
            if cross(a, b, p) * (b[1] - a[1]) > 0:    # p lies to the left of the edge's crossing point
                inside = not inside
    return inside and "inside" or "outside"

# ['inside', 'outside', 'boundary', 'boundary', 'boundary', 'boundary', 'outside', 'outside', 'inside', 'inside']

def segments_intersect(p1, p2, p3, p4):
    d1, d2 = orient(p3, p4, p1), orient(p3, p4, p2)
    d3, d4 = orient(p1, p2, p3), orient(p1, p2, p4)
    if d1 != d2 and d3 != d4:
        return True                                   # proper crossing (or a T-touch)
    return (d1 == 0 and on_segment(p1, p3, p4)) or (d2 == 0 and on_segment(p2, p3, p4)) \
        or (d3 == 0 and on_segment(p3, p1, p2)) or (d4 == 0 and on_segment(p4, p1, p2))

# True
# True
# True
# False
# True
# False

def seg_brute(p1, p2, p3, p4):
    """Reference: exact test using Fractions and parameters (independent of orient)."""
    (x1, y1), (x2, y2), (x3, y3), (x4, y4) = p1, p2, p3, p4
    dx1, dy1, dx2, dy2 = x2 - x1, y2 - y1, x4 - x3, y4 - y3
    den = dx1 * dy2 - dy1 * dx2
    if den != 0:
        t = Fraction((x3 - x1) * dy2 - (y3 - y1) * dx2, den)
        u = Fraction((x3 - x1) * dy1 - (y3 - y1) * dx1, den)
        return 0 <= t <= 1 and 0 <= u <= 1
    if (x3 - x1) * dy1 - (y3 - y1) * dx1 != 0:
        return False                                   # parallel, different lines
    def key(p): return (p[0], p[1])
    a, b = sorted([p1, p2], key=key); c, d = sorted([p3, p4], key=key)
    return max(key(a), key(c)) <= min(key(b), key(d))

random.seed(7)
bad = 0
for _ in range(20000):
    pts = [(random.randint(0, 4), random.randint(0, 4)) for _ in range(4)]
    if pts[0] == pts[1] or pts[2] == pts[3]:
        continue
    bad += segments_intersect(*pts) != seg_brute(*pts)
# 0

def hull(points):
    """Andrew's monotone chain. Returns the hull counter-clockwise, collinear points dropped."""
    pts = sorted(set(points))
    if len(pts) <= 2:
        return pts
    def half(seq):
        h = []
        for p in seq:
            while len(h) >= 2 and cross(h[-2], h[-1], p) <= 0:    # pop on right turn or collinear
                h.pop()
            h.append(p)
        return h
    lower, upper = half(pts), half(reversed(pts))
    return lower[:-1] + upper[:-1]

demo = [(0, 0), (2, 0), (4, 0), (4, 4), (2, 2), (1, 3), (0, 4), (3, 1)]
# [(0, 0), (4, 0), (4, 4), (0, 4)]
# 2 [(0, 0), (2, 2)]
# [(5, 5)] []

def brute_hull_ok(points, h):
    pts = set(points)
    n = len(h)
    if n <= 2:
        return set(h) == (set(pts) if len(pts) <= 2 else set(h))
    for i in range(n):                                   # every hull edge has all points on its left or on it
        a, b = h[i], h[(i + 1) % n]
        if any(cross(a, b, p) < 0 for p in pts):
            return False
    corners = all(cross(h[i - 1], h[i], h[(i + 1) % n]) > 0 for i in range(n))
    return corners and set(h) <= pts

def true_hull_brute(points):
    """O(n^3) reference: a pair is an edge line if all other points are on one side."""
    pts = sorted(set(points))
    if len(pts) <= 2:
        return set(pts)
    verts = set()
    for a in pts:
        for b in pts:
            if a == b:
                continue
            side = [cross(a, b, p) for p in pts if p != a and p != b]
            if all(s >= 0 for s in side):
                line = [p for p in pts if cross(a, b, p) == 0]
                verts.add(min(line)); verts.add(max(line))
    return verts

random.seed(11)
fails = 0
for trial in range(300):
    n = random.randint(1, 25)
    pts = [(random.randint(0, 8), random.randint(0, 8)) for _ in range(n)]
    h = hull(pts)
    ref = true_hull_brute(pts)
    fails += (set(h) != ref) or (len(set(pts)) > 2 and not brute_hull_ok(pts, h))
# 0

def inside_convex(p, h):
    return all(cross(h[i], h[(i + 1) % len(h)], p) >= 0 for i in range(len(h)))

random.seed(21)
agree = True
for _ in range(300):
    h = hull([(random.randint(0, 9), random.randint(0, 9)) for _ in range(8)])
    if len(h) < 3: continue
    p = (random.randint(-2, 11), random.randint(-2, 11))
    agree &= inside_convex(p, h) == (locate(p, h) != "outside")
# True

def diameter_sq(points):
    """Largest squared distance between two points, by rotating calipers on the hull."""
    h = hull(points)
    n = len(h)
    if n == 1:
        return 0
    d2 = lambda p, q: (p[0] - q[0]) ** 2 + (p[1] - q[1]) ** 2
    if n == 2:
        return d2(h[0], h[1])
    best, j = 0, 1
    for i in range(n):
        a, b = h[i], h[(i + 1) % n]
        while abs(cross(a, b, h[(j + 1) % n])) > abs(cross(a, b, h[j])):   # the far side keeps rotating
            j = (j + 1) % n
        best = max(best, d2(a, h[j]), d2(b, h[j]))
    return best

def diameter_brute(points):
    pts = list(set(points))
    return max((p[0] - q[0]) ** 2 + (p[1] - q[1]) ** 2 for p in pts for q in pts)

random.seed(5)
mismatch = 0
for _ in range(500):
    pts = [(random.randint(-20, 20), random.randint(-20, 20)) for _ in range(random.randint(1, 40))]
    mismatch += diameter_sq(pts) != diameter_brute(pts)
# 0 32

ops = 0

def closest_pair(points):
    """Squared distance of the closest pair, divide and conquer, O(n log n). Counts distance evaluations."""
    global ops
    ops = 0
    pts = sorted(points)
    def d2(p, q):
        global ops
        ops += 1
        return (p[0] - q[0]) ** 2 + (p[1] - q[1]) ** 2
    def solve(lo, hi):                       # works on pts[lo:hi]; returns (best, points sorted by y)
        global ops
        if hi - lo <= 3:
            seg = pts[lo:hi]
            best = min((d2(seg[i], seg[j]) for i in range(len(seg)) for j in range(i + 1, len(seg))), default=float("inf"))
            return best, sorted(seg, key=lambda p: p[1])
        mid = (lo + hi) // 2
        midx = pts[mid][0]
        bl, yl = solve(lo, mid)
        br, yr = solve(mid, hi)
        best = min(bl, br)
        merged, i, j = [], 0, 0              # merge by y, as in merge sort
        while i < len(yl) and j < len(yr):
            ops += 1
            if yl[i][1] <= yr[j][1]:
                merged.append(yl[i]); i += 1
            else:
                merged.append(yr[j]); j += 1
        merged += yl[i:] + yr[j:]
        strip = [p for p in merged if (p[0] - midx) ** 2 < best]       # within delta of the dividing line
        for i, p in enumerate(strip):
            for q in strip[i + 1:]:
                if (q[1] - p[1]) ** 2 >= best:                          # farther than delta in y: stop (at most ~7 survive)
                    break
                best = min(best, d2(p, q))
        return best, merged
    return solve(0, len(pts))[0]

def closest_brute(points):
    return min((p[0] - q[0]) ** 2 + (p[1] - q[1]) ** 2 for i, p in enumerate(points) for q in points[i + 1:])

random.seed(3)
bad = 0
for _ in range(400):
    pts = [(random.randint(0, 30), random.randint(0, 30)) for _ in range(random.randint(2, 60))]   # duplicates allowed
    bad += closest_pair(pts) != closest_brute(pts)
# 0

for n in (1000, 2000, 4000, 8000, 16000):
    pts = [(random.randint(0, 10**6), random.randint(0, 10**6)) for _ in range(n)]
    closest_pair(pts)
    print(n, ops, round(ops / (n * math.log2(n)), 2))
# 1000 9319 0.94
# 2000 20704 0.94
# 4000 45336 0.95
# 8000 98927 0.95
# 16000 213497 0.96

def max_overlap(intervals):
    """Most intervals [start, end) active at once (minimum meeting rooms). Sweep over sorted events."""
    events = []
    for s, e in intervals:
        events.append((s, 1))
        events.append((e, -1))          # at equal times -1 sorts first, so back-to-back meetings share a room
    events.sort()
    cur = best = 0
    for _, d in events:
        cur += d
        best = max(best, cur)
    return best

# 2 1 0

def overlap_brute(intervals):
    times = {t for iv in intervals for t in iv}
    return max((sum(s <= t < e for s, e in intervals) for t in times), default=0)

random.seed(2)
ok = True
for _ in range(500):
    iv = []
    for _ in range(random.randint(0, 12)):
        s = random.randint(0, 20); iv.append((s, s + random.randint(1, 8)))
    ok &= max_overlap(iv) == overlap_brute(iv)
# True

def union_area(rects):
    """Area covered by axis-aligned rectangles (x1, y1, x2, y2): sweep along x, merge the active y-intervals."""
    events = []
    for x1, y1, x2, y2 in rects:
        events.append((x1, 1, y1, y2))
        events.append((x2, -1, y1, y2))
    events.sort()
    active, area, prev_x = [], 0, None
    for x, kind, y1, y2 in events:
        if prev_x is not None and active:
            covered, end = 0, None
            for a, b in sorted(active):                      # length of the union of active y-intervals
                if end is None or a > end:
                    covered += b - a; end = b
                elif b > end:
                    covered += b - end; end = b
            area += covered * (x - prev_x)
        if kind == 1:
            active.append((y1, y2))
        else:
            active.remove((y1, y2))
        prev_x = x
    return area

# 28

def union_brute(rects):
    cells = set()
    for x1, y1, x2, y2 in rects:
        cells |= {(x, y) for x in range(x1, x2) for y in range(y1, y2)}
    return len(cells)

random.seed(9)
ok = True
for _ in range(300):
    rs = []
    for _ in range(random.randint(0, 8)):
        x = random.randint(0, 10); y = random.randint(0, 10)
        rs.append((x, y, x + random.randint(1, 6), y + random.randint(1, 6)))
    ok &= union_area(rs) == union_brute(rs)
# True
```

</details>

## Problems

### Randomised, Selection and Approximation Algorithms

1. Count the comparisons that the first-pivot quicksort from section 3 uses on a **reverse-sorted** list of 300 numbers, and compare them with the random-pivot average over 20 seeds.
2. Use quickselect to find the median of a list of 1,001 seeded random integers and check it against `statistics.median`.
3. Estimate the value of pi by Monte Carlo: sample random points in the unit square and count how many fall inside the quarter circle. Show how the error behaves for 100, 10,000 and 1,000,000 samples (use a fixed seed).
4. List the composites below 3,000 that fool a single Miller-Rabin round with base 2 (strong pseudoprimes to base 2).
5. Build a path graph `0-1-2-3` and show that the vertex-cover 2-approximation can return exactly twice the optimum, so the factor 2 is tight.
6. For the 8-vertex graph in section 9, a single Karger run succeeds with probability at least `2 / (n (n-1))`. How many independent repetitions guarantee a failure probability under 1%? Compute the number.

<details>
<summary>Solutions</summary>

1. Reverse-sorted input is just as bad as sorted for a first-element pivot:

   ```python
   reverse_input = list(range(300, 0, -1))
   print(comparisons(reverse_input, first_pivot))
   # 45149
   averages = []
   for seed in range(20):
       r = random.Random(seed)
       averages.append(comparisons(reverse_input, lambda a: r.choice(a)))
   print(round(sum(averages) / len(averages)), "average with a random pivot")
   # 2755 average with a random pivot
```

2. The median of 1,001 values is the element of index 500:

   ```python
   import statistics
   rng = random.Random(61)
   values = [rng.randrange(100_000) for _ in range(1001)]
   median = quickselect(values, 500, rng, [0])
   print(median, statistics.median(values), median == statistics.median(values))
   # 48182 48182 True
```

3. The fraction of points with `x*x + y*y <= 1` estimates `pi / 4`. The error shrinks roughly like `1 / sqrt(samples)`: 100 times more samples buys about 10 times less error, which is why Monte Carlo is slow to get very precise.

   ```python
   rng = random.Random(71)
   for samples in (100, 10_000, 1_000_000):
       inside = sum(rng.random() ** 2 + rng.random() ** 2 <= 1 for _ in range(samples))
       estimate = 4 * inside / samples
       print(samples, round(estimate, 4), "error", round(abs(estimate - math.pi), 4))
   # 100 3.4 error 0.2584
   # 10000 3.116 error 0.0256
   # 1000000 3.1408 error 0.0008
```

4. Test every composite with one round at base 2:

   ```python
   print([n for n in range(3, 3000, 2) if not truth[n] and n > 2 and miller_rabin_round(n, 2)])
   # [2047]
```

   These are the strong pseudoprimes to base 2 (the smallest is 2047). Using a second base such as 3 catches all of them in this range.

5. Scanning the edges in order, the algorithm takes edge `(0, 1)` (both endpoints), skips `(1, 2)` since 1 is covered, and takes `(2, 3)`: four vertices. The optimum `{1, 2}` has two.

   ```python
   path = [(0, 1), (1, 2), (2, 3)]
   print(len(vertex_cover_2approx(path)), brute_force_vertex_cover(4, path))
   # 4 2
```

6. Failure after `r` independent runs is at most `(1 - 1/28)^r`; solve `(27/28)^r < 0.01`:

   ```python
   p = 2 / (8 * 7)
   print(math.ceil(math.log(0.01) / math.log(1 - p)))
   # 127
```

   The bound is conservative: the measured success rate in section 9 was much higher, so far fewer runs sufficed in practice.

</details>

### Computational Geometry

1. Write `tri_area2(a, b, c)` returning twice the triangle area as an integer, and use it on `(0,0), (5,1), (2,6)`.
2. Write `hull_perimeter_area(points)` returning the hull's perimeter (rounded to 4 places) and area. Test on `demo` and on `[(0,0), (3,0), (3,4), (1,1)]`.
3. Write `is_convex(poly)` for a simple polygon given in order, tolerating collinear consecutive vertices.
4. Show that for a convex polygon, "all cross products non-negative" agrees with ray casting (treating the boundary as inside), on seeded random inputs.
5. Write `max_overlap_closed(intervals)` for *closed* intervals `[s, e]`, where two meetings that touch at one instant do overlap.
6. Decide in `O(n^2)` whether any three of `n` integer points are collinear, using normalised directions instead of testing all `O(n^3)` triples, and check it against brute force.

<details>
<summary>Solutions</summary>

1. The cross product is twice the signed area; take its absolute value.

```python
def tri_area2(a, b, c): return abs(cross(a, b, c))
print(tri_area2((0, 0), (5, 1), (2, 6)))
# 28
```

So the area is 14.

2. Hull, then sum the edge lengths and use the shoelace formula (guarding degenerate hulls).

```python
def hull_perimeter_area(points):
    h = hull(points)
    per = sum(math.dist(h[i], h[(i + 1) % len(h)]) for i in range(len(h)))
    return round(per, 4), area2(h) / 2 if len(h) > 2 else 0
print(hull_perimeter_area(demo))
# (16.0, 16.0)
print(hull_perimeter_area([(0, 0), (3, 0), (3, 4), (1, 1)]))
# (12.0, 6.0)
```

The second hull is the 3-4-5 right triangle: perimeter 12, area 6.

3. A polygon is convex when all turns go the same way. Collect the non-zero orientations; at most one distinct sign may appear.

```python
def is_convex(poly):
    n = len(poly)
    signs = {orient(poly[i], poly[(i + 1) % n], poly[(i + 2) % n]) for i in range(n)}
    signs.discard(0)
    return len(signs) <= 1
print(is_convex(square), is_convex(lshape))
# True False
```

The L-shape has a reflex corner at `(2,2)`, a turn the other way.

4. This is the check shown at the end of section 7: 300 seeded random hulls and query points, and `inside_convex` agreed with `locate` every time (it printed `True`). The convex test is `O(h)` and needs no ray.

5. For closed intervals, starts must be processed before ends at equal times, so sort `(time, 0)` for a start and `(time, 1)` for an end.

```python
def max_overlap_closed(intervals):
    events = sorted([(s, 0) for s, e in intervals] + [(e, 1) for s, e in intervals])   # starts before ends at equal times
    cur = best = 0
    for _, kind in events:
        cur += 1 if kind == 0 else -1
        best = max(best, cur)
    return best
print(max_overlap_closed([(1, 2), (2, 3), (3, 4)]), max_overlap([(1, 2), (2, 3), (3, 4)]))
# 2 1
```

The same three meetings need 2 rooms when touching counts as overlap and 1 when it does not.

6. For each point `p`, compute the direction to every later point, reduced by the gcd and given a canonical sign. Two later points with the same direction from `p` are collinear with `p`. That is `O(n^2)` with hashing.

```python
def has_three_collinear(points):
    pts = list(set(points))
    for i, p in enumerate(pts):
        seen = set()
        for q in pts[i + 1:]:
            dx, dy = q[0] - p[0], q[1] - p[1]
            g = math.gcd(dx, dy)
            dx, dy = dx // g, dy // g
            if dx < 0 or (dx == 0 and dy < 0):
                dx, dy = -dx, -dy
            if (dx, dy) in seen:
                return True
            seen.add((dx, dy))
    return False

def collinear_brute(points):
    pts = list(set(points))
    return any(cross(a, b, c) == 0 for i, a in enumerate(pts) for j, b in enumerate(pts[i + 1:], i + 1) for c in pts[j + 1:])

random.seed(4)
print(all(has_three_collinear(ps) == collinear_brute(ps) for ps in ([(random.randint(0, 6), random.randint(0, 6)) for _ in range(random.randint(1, 8))] for _ in range(300))))
# True
print(has_three_collinear([(0, 0), (1, 1), (5, 2), (2, 2)]))
# True
```

The sign normalisation matters: without it the directions `(1,1)` and `(-1,-1)` would be seen as different even though the points lie on the same line through `p`. Here `(0,0)`, `(1,1)` and `(2,2)` are collinear.

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [Randomised, Selection and Approximation Algorithms](01-randomized-and-approximation-algorithms.md) · [Computational Geometry](02-computational-geometry.md)
