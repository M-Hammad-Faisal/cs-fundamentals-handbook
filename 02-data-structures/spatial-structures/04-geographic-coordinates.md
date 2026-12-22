# Indexing Places on Earth: Latitude, Longitude and Cell Codes

**Prerequisites:** [brute force and grids](01-grids-and-brute-force.md), [k-d trees](02-kd-trees.md), [linear algebra](../../00-foundations/math-for-cs/linear-algebra.md).

## 1. In plain words

Latitude and longitude are **angles**, not metres on a flat sheet. Treating them as flat `x, y` gives wrong answers. Three things go wrong:

1. **A degree of longitude shrinks towards the poles.** A degree of latitude is always about 111 km, but a degree of longitude is about 111 km only at the equator and shrinks with `cos(latitude)`. Think of the segments of an orange narrowing towards the tips.
2. **Distance on a sphere is not straight-line distance in degrees.** The **haversine formula** gives the great-circle distance.
3. **Longitude wraps around.** `179.9` and `-179.9` are 0.2 degrees apart, but numerically 359.8 apart.

## 2. Great-circle distance

```python
import math
import random

def dist2(a, b):
    """Squared Euclidean distance."""
    return sum((x - y) ** 2 for x, y in zip(a, b))

R_EARTH_KM = 6371.0088

def haversine_km(a, b):
    """Great-circle distance between (lat, lon) points in degrees on a sphere of mean Earth radius."""
    la1, lo1, la2, lo2 = map(math.radians, (a[0], a[1], b[0], b[1]))
    h = math.sin((la2 - la1) / 2) ** 2 + math.cos(la1) * math.cos(la2) * math.sin((lo2 - lo1) / 2) ** 2
    return 2 * R_EARTH_KM * math.asin(math.sqrt(h))

london, paris = (51.5074, -0.1278), (48.8566, 2.3522)
print(round(haversine_km(london, paris), 1))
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
print(round(euclid_deg(a, b), 1), round(haversine_km(a, b), 1))
# 359.8 22.2
```

At latitude 80 a degree of longitude is only 19.3 km while a degree of latitude is still 111.2 km, so "Euclidean distance on degrees" treats a 19 km east-west gap as if it were 111 km.

## 3. How often does it change the answer?

Count disagreements on seeded high-latitude data. Then apply a standard fix: convert each point to a 3-D unit vector, where straight-line (chord) distance grows exactly when great-circle distance grows. There is no wrap-around in 3-D, because `179.9` and `-179.9` map to nearby vectors.

```python
def to_xyz(p):
    la, lo = math.radians(p[0]), math.radians(p[1])
    return (math.cos(la) * math.cos(lo), math.cos(la) * math.sin(lo), math.sin(la))

def chord_to_km(chord):
    return 2 * R_EARTH_KM * math.asin(min(1.0, chord / 2))

print(round(chord_to_km(math.sqrt(dist2(to_xyz(a), to_xyz(b)))), 1))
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
print(wrong_deg, "of", len(queries))
# 110 of 300
```

The naive search picked the wrong nearest place for 110 of 300 queries. The exact count depends on the data, and the gap is smaller near the equator.

## 4. The fix: a k-d tree on unit vectors

This is a compact copy of the [k-d tree](02-kd-trees.md):

```python
def build_kd(items, depth=0):
    """items: list of (index, point). Returns (index, point, axis, left, right)."""
    if not items:
        return None
    axis = depth % len(items[0][1])
    items = sorted(items, key=lambda t: t[1][axis])
    mid = len(items) // 2
    return (*items[mid], axis, build_kd(items[:mid], depth + 1), build_kd(items[mid + 1:], depth + 1))

def kd_nn(root, q):
    best = [-1, math.inf]
    def visit(node):
        if node is None:
            return
        idx, point, axis, left, right = node
        d = sum((a - b) ** 2 for a, b in zip(point, q))
        if d < best[1]:
            best[0], best[1] = idx, d
        diff = q[axis] - point[axis]
        near, far = (left, right) if diff < 0 else (right, left)
        visit(near)
        if diff * diff < best[1]:
            visit(far)
    visit(root)
    return best[0]

tree3 = build_kd(list(enumerate(map(to_xyz, places))))
wrong_xyz = 0
for qq in queries:
    best_true = min(range(len(places)), key=lambda i: haversine_km(places[i], qq))
    wrong_xyz += kd_nn(tree3, to_xyz(qq)) != best_true
print(wrong_xyz, "of", len(queries))
# 0 of 300
```

The 3-D k-d tree matched the haversine brute force every time.

## 5. Cell codes: turning a place into a string

Another approach names grid cells so that an ordinary B-tree or key-value store can index them. **Geohash** repeatedly halves the longitude range, then the latitude range, records each choice as a bit, and writes every five bits as one character. It is a quadtree-like grid whose cells have names.

```python
BASE32 = "0123456789bcdefghjkmnpqrstuvwxyz"       # the geohash alphabet (no a, i, l, o)

def geohash(lat, lon, length=7):
    ranges = [[-180.0, 180.0], [-90.0, 90.0]]     # longitude first
    values = (lon, lat)
    bits, code, turn = 0, "", 0
    for step in range(length * 5):
        lo, hi = ranges[turn]
        mid = (lo + hi) / 2
        upper = values[turn] >= mid
        ranges[turn] = [mid, hi] if upper else [lo, mid]
        bits = bits * 2 + upper
        turn ^= 1
        if step % 5 == 4:
            code += BASE32[bits]
            bits = 0
    return code

print(geohash(57.64911, 10.40744, 11))
# u4pruydqqvj
for name, place in (("London", (51.5074, -0.1278)), ("nearby", (51.5080, -0.1270)), ("Paris", (48.8566, 2.3522))):
    print(f"{name:<7} {geohash(*place)}")
# London  gcpvj0d
# nearby  gcpvj0e
# Paris   u09tvw0
```

A shared prefix means the same larger cell, so "everything in this cell" is a prefix range scan. The reverse is **not** true: two places a few metres apart on opposite sides of a cell edge can have very different codes.

```python
west, east = (51.5, -0.0001), (51.5, 0.0001)
print(geohash(*west), geohash(*east), round(haversine_km(west, east) * 1000, 1))
# gcpuzzr u10hbp2 13.8
```

So a "within 1 km" query looks up the cell **and its neighbours**, then filters by exact distance.

**S2** (from Google) and **H3** (from Uber) follow the same idea with cells on a sphere-based decomposition: squares projected from a cube, and mostly hexagons, respectively. Check each library's documentation for cell sizes and edge behaviour.

## 6. What changes in real systems

- The Earth is slightly flattened, so the sphere model is an approximation. Surveying work uses an ellipsoid model.
- **Spatial databases** such as PostGIS have geography types that handle this for you.
- **Order matters.** Some formats write `(longitude, latitude)`. Check before mixing sources.
- **Local work** (a few kilometres) can scale longitude by `cos(latitude)` and use flat geometry.

## 7. Common mistakes

1. **Treating latitude and longitude as flat `x, y`.**
2. **Ignoring the antimeridian.**
3. **Passing degrees to `sin` and `cos`**, which expect radians.
4. **Trusting a cell prefix alone** for nearness.
5. **Swapping latitude and longitude.**
6. **Skipping the exact distance check** after a coarse filter.

## 8. Two real-world examples

*Both are illustrative scenarios, not accounts of specific companies.*

**A shop finder** stores a geohash column with an ordinary index. A search reads the user's cell and the eight around it, then sorts the candidates by haversine distance.

**A ship tracker** crossing the Pacific must treat longitudes on both sides of 180 as neighbours; indexing unit vectors avoids the special case.

## 9. Practice

1. **Windows.** A window of `+-1` degree around longitude `179.5` must also find points near `-179.5`. Write `lon_windows(lon, delta)` returning one or two intervals.
2. **Width.** How wide in kilometres is one degree of longitude at latitude 60, using `cos`?
3. **Common prefix.** Write `shared_prefix(a, b)` for two geohashes.
4. **Cell size.** How many degrees of longitude and latitude does a 5 character geohash cell span?
5. **Chord.** What is the chord length between antipodal unit vectors, and what distance does it give?
6. **Local approximation.** Compare a `cos`-scaled flat distance with haversine for two points near latitude 60.

<details>
<summary>Solutions</summary>

1. Split the window when it crosses either end, then run one query per interval.

```python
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

2. About half the equator value.

```python
print(round(111.2 * math.cos(math.radians(60)), 1))
# 55.6
```

3. Count leading matches.

```python
def shared_prefix(a, b):
    n = 0
    while n < min(len(a), len(b)) and a[n] == b[n]:
        n += 1
    return a[:n]

print(repr(shared_prefix(geohash(51.5074, -0.1278), geohash(51.5080, -0.1270))))
# 'gcpvj0'
```

4. Five characters are 25 bits: 13 for longitude and 12 for latitude.

```python
print(360 / 2 ** 13, 180 / 2 ** 12)
# 0.0439453125 0.0439453125
```

5. The chord is 2 (the diameter), giving half the circumference.

```python
print(round(chord_to_km(2.0), 1))
# 20015.1
```

6. Over a short distance the two agree closely.

```python
p1, p2 = (60.0, 10.0), (60.05, 10.1)
x = math.radians(p2[1] - p1[1]) * math.cos(math.radians((p1[0] + p2[0]) / 2))
y = math.radians(p2[0] - p1[0])
print(round(R_EARTH_KM * math.hypot(x, y), 3), round(haversine_km(p1, p2), 3))
# 7.86 7.86
```

</details>

## 10. Check yourself

1. Why does a degree of longitude cover less ground away from the equator?
2. What does the haversine formula compute?
3. What is the antimeridian problem?
4. Why does indexing 3-D unit vectors give correct nearest neighbours?
5. How does a geohash turn a location into a string?
6. Do nearby places always share a geohash prefix?
7. Why finish with an exact distance check?

<details>
<summary>Answers</summary>

1. The meridians converge towards the poles, so the gap scales with `cos(latitude)`.
2. The great-circle distance between two points on a sphere.
3. Longitudes either side of 180 look far apart numerically though they are close.
4. Chord length increases exactly when great-circle distance does, and 3-D has no wrap-around.
5. By alternately halving the longitude and latitude ranges and encoding the bits five at a time.
6. No: a cell boundary can separate them.
7. Cells are a coarse filter that includes points outside the radius.

</details>

[Back to Data Structures](../README.md)
