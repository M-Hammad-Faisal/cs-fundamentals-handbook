# Sweep Lines: Events, Overlaps, Areas and Crossings

**Prerequisites:** [Orientation and polygons](01-orientation-and-polygons.md), [sorting](../sorting/README.md) and [binary search](../searching/01-linear-and-binary-search.md).

## 1. In plain words

**The idea.** Slide a vertical line from left to right. Only certain **event points** change what the line sees (something starts, ends or crosses). Sort the events, keep a small structure describing the current state of the line, and update it at each event. Between events nothing changes, so you can ignore everything else. It is the same trick as reading a calendar: you do not look at every minute, only at the moments when a meeting starts or ends. A two-dimensional problem becomes a sorted timeline.

## 2. Maximum overlap of intervals (meeting rooms)

Given meetings `[start, end)`, how many rooms are needed? Turn each meeting into two events (+1 at the start, -1 at the end), sort, and keep a running count. The answer is the largest count. At equal times we put `-1` before `+1`, so a meeting that ends at 10 and another that starts at 10 can share a room.

```python
import random
from bisect import bisect_left, bisect_right, insort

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

print(max_overlap([(0, 30), (5, 10), (15, 20)]), max_overlap([(1, 2), (2, 3), (3, 4)]), max_overlap([]))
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
print(ok)
# True
```

In the first example the long meeting `(0, 30)` overlaps both short ones, but those two do not overlap each other, so two rooms suffice. The cost is `O(n log n)` for the sort. The brute force checks every event time against every interval.

## 3. Total length covered

The second classic question is how much of the line is covered by at least one interval. Sort by start and keep the furthest end reached so far; each interval adds only the part beyond it.

```python
def covered_length(intervals):
    total, end = 0, None
    for s, e in sorted(intervals):
        if end is None or s > end:
            total += e - s
            end = e
        elif e > end:
            total += e - end
            end = e
    return total

print(covered_length([(1, 4), (2, 6), (8, 9)]))
# 6
random.seed(6)
ok = True
for _ in range(500):
    iv = [(s, s + random.randint(1, 8)) for s in (random.randint(0, 20) for _ in range(random.randint(0, 10)))]
    ok &= covered_length(iv) == len({x for s, e in iv for x in range(s, e)})
print(ok)
# True
```

## 4. Union area of rectangles

How much floor is covered by a set of axis-aligned rectangles that may overlap? Sweep along x. Between two consecutive x-events, the set of rectangles crossing the sweep line is fixed, so the covered area of that vertical slab is *(the length of the union of the active y-intervals) times (the slab width)*. Add the slabs up. This simple version recomputes the union length at every event (`O(n^2 log n)` overall); a segment tree storing "covered length" brings it to `O(n log n)`.

```python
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

print(union_area([(0, 0, 4, 4), (2, 2, 6, 6)]))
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
print(ok)
# True
```

Two 4 by 4 squares overlapping in a 2 by 2 corner cover `16 + 16 - 4 = 28`. The brute force counts unit grid cells, which works because all coordinates are integers; 300 seeded random sets (including empty ones) agree.

## 5. Crossings of horizontal and vertical segments

To count crossings between horizontal and vertical segments, sweep along x. A horizontal segment is **inserted** into a sorted list of heights when the line reaches its left end and **removed** at its right end. A vertical segment is a **query**: how many active heights lie within its y-range? Two binary searches answer it. At equal x, insert first, then query, then remove, so that touching counts.

```python
def count_crossings(horizontal, vertical):
    """horizontal: (x1, x2, y); vertical: (x, y1, y2). Closed segments."""
    events = []
    for x1, x2, y in horizontal:
        events.append((x1, 0, y, y))
        events.append((x2, 2, y, y))
    for x, y1, y2 in vertical:
        events.append((x, 1, y1, y2))
    events.sort()
    active, total = [], 0
    for _, kind, lo, hi in events:
        if kind == 0:
            insort(active, lo)
        elif kind == 2:
            del active[bisect_left(active, lo)]
        else:
            total += bisect_right(active, hi) - bisect_left(active, lo)
    return total

print(count_crossings([(0, 10, 2), (3, 8, 5)], [(5, 0, 6), (9, 3, 7), (10, 2, 2)]))
# 3

random.seed(8)
bad = 0
for _ in range(300):
    hs = [(x, x + random.randint(1, 8), random.randint(0, 10)) for x in (random.randint(0, 10) for _ in range(6))]
    vs = [(random.randint(0, 18), y, y + random.randint(1, 8)) for y in (random.randint(0, 10) for _ in range(6))]
    brute = sum(x1 <= x <= x2 and y1 <= y <= y2 for x1, x2, y in hs for x, y1, y2 in vs)
    bad += count_crossings(hs, vs) != brute
print(bad)
# 0
```

The queries cost `O(log n)` each. A Python list makes insertion `O(n)` in the worst case; a balanced tree or a binary indexed tree over compressed heights keeps every step logarithmic.

## 6. Segments at any angle: Bentley-Ottmann

**Bentley-Ottmann (in prose).** To report all `k` crossings among `n` segments, sweep a line left to right and keep the segments currently crossing it, ordered by height, in a balanced search tree. Events: a segment's left end (insert it, and test it against its two neighbours), its right end (remove it, and test its former neighbours against each other), and a crossing (swap the two segments in the order, then test the new neighbours). The key fact is that two segments can only cross after becoming neighbours in the order, so only adjacent pairs ever need testing. The running time is `O((n + k) log n)`, which beats the `O(n^2)` of testing every pair when crossings are few. Implementing it robustly needs exact arithmetic and careful handling of vertical segments and several segments meeting at one point, so it is rarely written from scratch; the sections above implement simpler sweeps instead.

In this lesson the two-neighbour idea stays in prose; section 5 covers the special case that is safe to write yourself. If you only need to know **whether any** two segments cross, the related Shamos-Hoey sweep stops at the first hit.

## 7. What changes in real systems

- Games use **sweep and prune**: sort objects' bounding boxes along one axis and run the exact test only on boxes that overlap there.
- Chip design and map overlay tools run large sweeps to find where shapes cross or how much area they cover.
- Databases answer overlap questions with interval or range indexes when data changes continually.

## 8. Common mistakes

- **Tie order at equal coordinates.** Decide whether touching counts, then order the event types to match.
- Forgetting that the area of a slab uses the state **before** the current event is applied.
- Using a structure that makes every update linear and then expecting `O(n log n)`.
- Ignoring vertical segments and triple crossings in a general segment sweep.
- Testing only integer-cell brute force against non-integer coordinates.

## 9. Two real-world examples

*Booking meeting rooms.* An office system needs to know the largest number of simultaneous bookings in a day. Sorting start and end events and keeping a running count answers it directly.

*A game engine finding collisions.* Thousands of objects move each frame. The engine sorts their bounding boxes by left edge and sweeps, keeping only objects whose x-ranges overlap, and passes those few pairs to the precise shape test.

## 10. Practice

1. Write `max_overlap_closed(intervals)` for closed intervals, where meetings that touch at one instant overlap.
2. Return the **time** at which the maximum overlap first occurs.
3. Find the area where at least two of the rectangles overlap, using a brute force on grid cells.
4. Given intervals, decide whether any two overlap (half-open), in `O(n log n)`.
5. Compute the length of the gaps between the first start and the last end.
6. For each point on a line, count the intervals containing it, using two sorted lists.

<details>
<summary>Solutions</summary>

1. Process starts before ends at equal times.

```python
def max_overlap_closed(intervals):
    events = sorted([(s, 0) for s, e in intervals] + [(e, 1) for s, e in intervals])
    cur = best = 0
    for _, kind in events:
        cur += 1 if kind == 0 else -1
        best = max(best, cur)
    return best
print(max_overlap_closed([(1, 2), (2, 3), (3, 4)]), max_overlap([(1, 2), (2, 3), (3, 4)]))
# 2 1
```

2. Remember the time whenever the best improves.

```python
def busiest_time(intervals):
    events = sorted([(s, 1) for s, e in intervals] + [(e, -1) for s, e in intervals])
    cur = best = 0
    when = None
    for t, d in events:
        cur += d
        if cur > best:
            best, when = cur, t
    return when, best
print(busiest_time([(0, 30), (5, 10), (15, 20)]))
# (5, 2)
```

3. Count cells covered at least twice.

```python
from collections import Counter
def doubly_covered(rects):
    cells = Counter((x, y) for x1, y1, x2, y2 in rects for x in range(x1, x2) for y in range(y1, y2))
    return sum(c >= 2 for c in cells.values())
print(doubly_covered([(0, 0, 4, 4), (2, 2, 6, 6)]))
# 4
```

4. After sorting by start, any overlap shows up between neighbours.

```python
def any_overlap(intervals):
    ordered = sorted(intervals)
    return any(b[0] < a[1] for a, b in zip(ordered, ordered[1:]))
print(any_overlap([(1, 3), (3, 5)]), any_overlap([(1, 4), (3, 5)]))
# False True
```

5. Total span minus covered length.

```python
def gap_length(intervals):
    span = max(e for _, e in intervals) - min(s for s, _ in intervals)
    return span - covered_length(intervals)
print(gap_length([(1, 4), (2, 6), (8, 9)]))
# 2
```

6. Intervals that have started minus intervals that have ended.

```python
def count_containing(intervals, points):
    starts = sorted(s for s, _ in intervals)
    ends = sorted(e for _, e in intervals)
    return [bisect_right(starts, p) - bisect_right(ends, p) for p in points]
print(count_containing([(0, 30), (5, 10), (15, 20)], [0, 7, 10, 17, 40]))
# [1, 2, 1, 2, 0]
```

</details>

## 11. Check yourself

1. What is an event in a sweep-line algorithm?
2. Why can the algorithm ignore everything between events?
3. In the meeting rooms sweep, why does `-1` sort before `+1` at equal times?
4. How is the area of one vertical slab computed?
5. What makes the simple union-area code `O(n^2 log n)`, and what improves it?
6. In the crossing sweep, what do horizontal and vertical segments each do?
7. How does Bentley-Ottmann avoid testing every pair?

<details>
<summary>Answers</summary>

1. A coordinate at which the state seen by the line changes.
2. The state is constant there, so any result is the state times the width.
3. So that a meeting ending then frees its room before the next one starts.
4. The covered length of the active y-intervals times the slab width.
5. It recomputes the union at every event; a segment tree storing covered length updates it in logarithmic time.
6. Horizontal ones enter and leave the active list; vertical ones query it.
7. Segments can only cross after becoming neighbours in vertical order, so only neighbours are tested, giving `O((n + k) log n)`.

</details>

[Back to Algorithms](../README.md)
