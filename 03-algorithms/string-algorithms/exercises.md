# String Algorithms: Exercises

These problems go with the [String Algorithms lesson](README.md). Try each one before opening its solution.

<details>
<summary>Setup code the solutions use (copied from the lessons)</summary>

```python
def naive_find_all(text, pattern):
    return [i for i in range(len(text) - len(pattern) + 1) if text[i:i + len(pattern)] == pattern]

def z_function(s):
    n = len(s)
    z = [0] * n
    l = r = 0                                                    # [l, r) is the rightmost segment that matches a prefix
    for i in range(1, n):
        if i < r:
            z[i] = min(r - i, z[i - l])                          # reuse: inside the window, copy a known value (capped by the window)
        while i + z[i] < n and s[z[i]] == s[i + z[i]]:
            z[i] += 1                                            # extend the match character by character
        if i + z[i] > r:
            l, r = i, i + z[i]                                   # a new rightmost window
    return z

def prefix_function(s):
    pi = [0] * len(s)
    k = 0
    for i in range(1, len(s)):
        while k and s[i] != s[k]:
            k = pi[k - 1]                                        # fall back to the next shorter border
        if s[i] == s[k]:
            k += 1
        pi[i] = k
    return pi

def manacher(s):
    t = "#" + "#".join(s) + "#"
    n = len(t)
    radius = [0] * n                                             # radius[i]: palindrome centered at i spans t[i-radius : i+radius+1]
    center = right = 0                                           # the palindrome reaching farthest to the right
    for i in range(n):
        if i < right:
            radius[i] = min(right - i, radius[2 * center - i])   # the mirror position's radius, capped by the window
        while i - radius[i] - 1 >= 0 and i + radius[i] + 1 < n and t[i - radius[i] - 1] == t[i + radius[i] + 1]:
            radius[i] += 1
        if i + radius[i] > right:
            center, right = i, i + radius[i]
    best = max(range(n), key=lambda i: radius[i])
    start = (best - radius[best]) // 2                           # map back to the original string
    return s[start:start + radius[best]], radius

def suffix_array(s):
    return sorted(range(len(s)), key=lambda i: s[i:])           # simple: O(n^2 log n) worst case, fine for learning and moderate n

def count_occurrences(text, sa, pattern):
    def bound(strict):
        lo, hi = 0, len(sa)
        while lo < hi:
            mid = (lo + hi) // 2
            piece = text[sa[mid]:sa[mid] + len(pattern)]
            if piece < pattern or (strict and piece == pattern):
                lo = mid + 1
            else:
                hi = mid
        return lo
    return bound(True) - bound(False)

def lcp_array(s, sa):
    n = len(s)
    rank = [0] * n
    for i, start in enumerate(sa):
        rank[start] = i
    lcp, k = [0] * n, 0
    for i in range(n):                                           # process suffixes in text order: the LCP can drop by at most 1 each step
        if rank[i] == 0:
            k = 0
            continue
        j = sa[rank[i] - 1]
        while i + k < n and j + k < n and s[i + k] == s[j + k]:
            k += 1
        lcp[rank[i]] = k
        if k:
            k -= 1
    return lcp

def distinct_substrings(s):
    sa = suffix_array(s)
    lcp = lcp_array(s, sa)
    n = len(s)
    return n * (n + 1) // 2 - sum(lcp)                           # all substrings minus the repeats counted by the LCP
```

</details>

## Problems

1. Compute `z_function("abacaba")` by hand, then check it.
2. Use `prefix_function` to decide whether `"abcabcabc"` is built by repeating a shorter string (hint: `n - pi[-1]` divides `n`).
3. Write `is_rotation(a, b)` using string matching (hint: `b` must occur in `a + a`).
4. In `rabin_karp`, what happens with `mod = 7`? Explain what correctness and speed do.
5. Find the longest palindromic substring of `"abacdfgdcaba"` with `manacher`.
6. How many distinct substrings does `"abab"` have? Use `distinct_substrings` and verify by listing.
7. Write `count_occurrences` for `"mississippi"` and the pattern `"ss"` using the suffix array.

<details>
<summary>Solutions</summary>

1. ```python
   print(z_function("abacaba"))                                  # [0, 0, 1, 0, 3, 0, 1]
   ```
   For example `z[4] = 3`: the suffix `"aba"` matches the first three characters.
2. ```python
   def repeats(s):
       pi = prefix_function(s)
       p = len(s) - pi[-1]
       return p < len(s) and len(s) % p == 0
   print(repeats("abcabcabc"), repeats("abcabcab"), repeats("aaaa"))      # True False True
   ```
3. ```python
   def is_rotation(a, b):
       return len(a) == len(b) and b in a + a
   print(is_rotation("waterbottle", "erbottlewat"), is_rotation("abc", "acb"))       # True False
   ```
4. It is still **correct** (every hash match is verified by comparing characters) but **slower**: with only 7 possible hash values, about 1 in 7 windows collides, so many pointless character comparisons run; the expected `O(n + m)` degrades toward `O(nm)`.
5. ```python
   print(manacher("abacdfgdcaba")[0])                            # aba
   ```
6. ```python
   print(distinct_substrings("abab"), sorted({"abab"[i:j] for i in range(4) for j in range(i + 1, 5)}))
   # 7 ['a', 'ab', 'aba', 'abab', 'b', 'ba', 'bab']
   ```
7. ```python
   t = "mississippi"; sa2 = suffix_array(t)
   print(count_occurrences(t, sa2, "ss"), naive_find_all(t, "ss"))        # 2 [2, 5]
   ```

</details>

### Many Patterns and Big Indexes

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

```python
from collections import deque
import random

class AhoCorasick:
    def __init__(self, patterns):
        self.children = [{}]                          # node 0 is the root
        self.fail = [0]
        self.output = [[]]                            # patterns that end at this node
        for pattern in patterns:
            node = 0
            for ch in pattern:
                if ch not in self.children[node]:
                    self.children[node][ch] = len(self.children)
                    self.children.append({})
                    self.fail.append(0)
                    self.output.append([])
                node = self.children[node][ch]
            self.output[node].append(pattern)
        queue = deque(self.children[0].values())      # depth 1 fails to the root
        while queue:                                  # breadth first: shallower links are ready first
            node = queue.popleft()
            for ch, child in self.children[node].items():
                self.fail[child] = self.step(self.fail[node], ch)
                self.output[child] += self.output[self.fail[child]]
                queue.append(child)

    def step(self, node, ch):
        while node and ch not in self.children[node]:
            node = self.fail[node]
        return self.children[node].get(ch, 0)

    def search(self, text):
        node, found = 0, []
        for i, ch in enumerate(text):
            node = self.step(node, ch)
            for pattern in self.output[node]:
                found.append((i - len(pattern) + 1, pattern))
        return found

machine = AhoCorasick(["he", "she", "his", "hers"])

def naive_many(text, patterns):
    return sorted((i, p) for p in set(patterns) for i in range(len(text) - len(p) + 1) if text.startswith(p, i))

random.seed(4)
for _ in range(500):
    patterns = sorted({"".join(random.choice("ab") for _ in range(random.randint(1, 4))) for _ in range(5)})
    text = "".join(random.choice("ab") for _ in range(random.randint(0, 30)))
    assert sorted(AhoCorasick(patterns).search(text)) == naive_many(text, patterns)

def suffix_array_doubling(s):
    n = len(s)
    if n < 2:
        return list(range(n))
    rank = [ord(c) for c in s]
    order = list(range(n))
    k = 1
    while True:
        key = lambda i: (rank[i], rank[i + k] if i + k < n else -1)
        order.sort(key=key)
        new_rank = [0] * n
        for previous, current in zip(order, order[1:]):
            new_rank[current] = new_rank[previous] + (key(current) != key(previous))
        rank = new_rank
        if rank[order[-1]] == n - 1:                  # every suffix has its own rank: finished
            return order
        k *= 2

for _ in range(500):
    s = "".join(random.choice("abc") for _ in range(random.randint(0, 40)))
    assert suffix_array_doubling(s) == sorted(range(len(s)), key=lambda i: s[i:])

def longest_common_substring(a, b):
    s = a + "\x00" + b
    order = suffix_array_doubling(s)
    best = ""
    for i, j in zip(order, order[1:]):
        if (i < len(a)) == (j < len(a)):              # both from the same string
            continue
        length = 0
        while (i + length < len(s) and j + length < len(s)
               and s[i + length] == s[j + length] != "\x00"):
            length += 1
        if length > len(best):
            best = s[i:i + length]
    return best

def bwt(text):
    s = text + "$"                                    # text must not contain $ or anything smaller
    return "".join(s[i - 1] for i in suffix_array_doubling(s))

def inverse_bwt(last):
    order = sorted(range(len(last)), key=lambda i: last[i])   # stable sort: gives the first column
    row, out = order[0], []                           # order[0] is the row that starts with $
    for _ in range(len(last) - 1):
        row = order[row]
        out.append(last[row])
    return "".join(out)

class FMIndex:
    def __init__(self, text):
        self.last = bwt(text)
        alphabet = sorted(set(self.last))
        self.first, total = {}, 0
        for c in alphabet:
            self.first[c] = total
            total += self.last.count(c)
        self.occ = {c: [0] for c in alphabet}
        for ch in self.last:
            for c in alphabet:
                self.occ[c].append(self.occ[c][-1] + (ch == c))

    def count(self, pattern):
        lo, hi = 0, len(self.last)                    # all rows of the sorted rotations
        for c in reversed(pattern):
            if c not in self.first:
                return 0
            lo = self.first[c] + self.occ[c][lo]
            hi = self.first[c] + self.occ[c][hi]
            if lo >= hi:
                return 0
        return hi - lo

index = FMIndex("mississippi")

def poly_hash(s, base, mod):
    h = 0
    for c in s:
        h = (h * base + ord(c)) % mod
    return h

def find_collision(base, mod):
    seen = {}
    for i in range(mod + 2):
        word = format(i, "06d")
        h = poly_hash(word, base, mod)
        if h in seen:
            return seen[h], word
        seen[h] = word

a, b = find_collision(31, 1009)
big = (1 << 61) - 1
```

</details>

1. Which matches does `AhoCorasick(["a", "ab", "bab", "bc"])` report in `"ababc"`?
2. Extend the search to report only **how many times** each pattern occurs in `"she sells seashells"` for `["se", "she", "ell"]`.
3. Use `suffix_array_doubling` on `"mississippi"`.
4. Find the longest common substring of `"interview"` and `"preview"`.
5. What is `bwt("abababab")`, and why is it so compressible?
6. Use an `FMIndex` to count `"ana"` and `"nab"` in `"bananabandana"`.

<details>
<summary>Solutions</summary>

1. ```python
   print(AhoCorasick(["a", "ab", "bab", "bc"]).search("ababc"))      # [(0, 'a'), (0, 'ab'), (2, 'a'), (1, 'bab'), (2, 'ab'), (3, 'bc')]
   ```
2. ```python
   from collections import Counter

   counts = Counter(p for _, p in AhoCorasick(["se", "she", "ell"]).search("she sells seashells"))
   print(sorted(counts.items()))                      # [('ell', 2), ('se', 2), ('she', 2)]
   ```
3. ```python
   print(suffix_array_doubling("mississippi"))        # [10, 7, 4, 1, 0, 9, 8, 6, 3, 5, 2]
   ```
4. ```python
   print(longest_common_substring("interview", "preview"))      # view
   ```
5. ```python
   print(bwt("abababab"))                             # bbbb$aaaa
   ```
   Every `a` is preceded by `b` and every `b` by `a` (or the marker), so the transform is a few long runs.
6. ```python
   idx = FMIndex("bananabandana")
   print(idx.count("ana"), idx.count("nab"))          # 3 1
   ```

</details>

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [String Algorithms](01-string-matching-and-suffix-structures.md) · [Many Patterns and Big Indexes](02-aho-corasick-and-burrows-wheeler.md)
