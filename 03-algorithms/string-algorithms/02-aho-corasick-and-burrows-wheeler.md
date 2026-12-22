# Many Patterns and Big Indexes: Aho-Corasick, Prefix Doubling and Burrows-Wheeler

**Prerequisites:** [matching, palindromes and suffix arrays](01-string-matching-and-suffix-structures.md), [tries](../../02-data-structures/tries/01-tries.md), [merge sort and quicksort](../sorting/02-merge-sort-and-quicksort.md). **You will learn:** how to search for **many patterns in one pass** with **Aho-Corasick**; how to build a suffix array much faster by **prefix doubling**; how to find the **longest common substring** of two strings; how the **Burrows-Wheeler transform** and **FM-index** search a text backwards; and why a predictable rolling hash can be attacked.

## 1. In plain words

A security guard with a list of a thousand banned words could read a document a thousand times, once per word. A better guard reads it once, remembering at every letter which words might be in progress. That is Aho-Corasick: the work depends on the length of the document, hardly at all on the number of words.

The second half of the lesson is about the opposite situation: the **text** is fixed and large, and the patterns arrive later. Then it pays to prepare the text once, the way a book gets an index at the back.

## 2. Aho-Corasick: a trie with shortcuts

Put all patterns into a [trie](../../02-data-structures/tries/01-tries.md). Read the text one character at a time, walking down the trie. When the next character has no child, do not start again from the top: follow a **failure link** to the node for the longest proper suffix of what you have matched that is also a path in the trie. This is KMP's idea, on a tree.

```text
patterns: he, she, his, hers

root -h-> h -e-> he* -r-> her -s-> hers*
            \-i-> hi -s-> his*
root -s-> s -h-> sh -e-> she*

failure links:  sh -> h      she -> he      his -> s      hers -> s
```

After reading `she`, the failure link to `he` also reports the pattern `he`, which ends at the same place.

```python
from collections import deque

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
print(machine.search("ushers"))                       # [(1, 'she'), (2, 'he'), (2, 'hers')]
print(len(machine.children))                          # 10    trie nodes, root included
```

Check it against the obvious method on random input:

```python
import random

def naive_many(text, patterns):
    return sorted((i, p) for p in set(patterns) for i in range(len(text) - len(p) + 1) if text.startswith(p, i))

random.seed(4)
for _ in range(500):
    patterns = sorted({"".join(random.choice("ab") for _ in range(random.randint(1, 4))) for _ in range(5)})
    text = "".join(random.choice("ab") for _ in range(random.randint(0, 30)))
    assert sorted(AhoCorasick(patterns).search(text)) == naive_many(text, patterns)
print("Aho-Corasick matched the naive search on 500 random cases")      # Aho-Corasick matched the naive search on 500 random cases
```

**Cost:** building is proportional to the total pattern length (with dictionary children), and searching is `O(n + number of matches)` amortised: each character moves down at most one level, and each failure step moves up at least one.

## 3. Suffix arrays by prefix doubling

The first lesson sorted suffixes by slicing them, which copies a lot of text. **Prefix doubling** sorts by the first 1 character, then 2, 4, 8 and so on. To compare two suffixes by `2k` characters, compare the pair (rank of the first `k`, rank of the next `k`), both already known.

```python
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

print(suffix_array_doubling("banana"))                # [5, 3, 1, 0, 4, 2]
for _ in range(500):
    s = "".join(random.choice("abc") for _ in range(random.randint(0, 40)))
    assert suffix_array_doubling(s) == sorted(range(len(s)), key=lambda i: s[i:])
print("prefix doubling agreed with slicing on 500 random strings")      # prefix doubling agreed with slicing on 500 random strings
```

There are at most about `log2 n` rounds, each one sort: `O(n log² n)` with a comparison sort, `O(n log n)` with a radix sort.

## 4. Longest common substring of two strings

Join the strings with a separator that occurs in neither, build the suffix array, and look at **neighbours** that start in different strings. The longest prefix they share is the answer.

```python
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

print(longest_common_substring("algorithm", "logarithm"))     # rithm
print(longest_common_substring("banana", "ananas"))           # anana
```

Comparing neighbours character by character is simple; Kasai's LCP array from the first lesson makes the same scan linear.

## 5. The Burrows-Wheeler transform and FM-index

Add an end marker `$` (smaller than every letter), list all rotations, sort them, and keep the **last column**.

```text
sorted rotations of banana$      last column
$banana                          a
a$banan                          n
ana$ban                          n
anana$b                          b
banana$                          $
na$bana                          a
nana$ba                          a        -> annb$aa
```

The last column groups equal characters together, which helps compression, and it can be **undone**. It is also just the character before each suffix in the suffix array.

```python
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

print(bwt("banana"))                                  # annb$aa
print(inverse_bwt(bwt("banana")))                     # banana
print(bwt("the cat sat on the mat the cat sat"))      # eeettttntsccms  hhhttt o   aaaaa$      notice the runs
```

**Backward search** counts occurrences of a pattern, reading it from right to left. It needs two tables: `first[c]`, how many characters in the text are smaller than `c`, and `occ[c][i]`, how often `c` occurs in the first `i` characters of the transform. Together with a suffix array this is the **FM-index**.

```python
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
print([index.count(p) for p in ("ss", "issi", "ppp", "i")])   # [2, 2, 0, 4]
```

Each query takes `O(m)` steps whatever the text length. This teaching version stores a full table; real indexes keep sampled counts and compressed data, so the whole index can be smaller than the text.

## 6. Attacking a predictable hash

A rolling hash with a **known** base and modulus can be defeated: someone can craft different strings with equal hashes. With a small modulus, brute force finds a collision at once.

```python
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
print(a, b, poly_hash(a, 31, 1009) == poly_hash(b, 31, 1009))    # 000000 000233 True
big = (1 << 61) - 1
print(poly_hash(a, 131_542_391, big) == poly_hash(b, 131_542_391, big))      # False
```

Defences: a large prime modulus, a **random base chosen when the program starts** (from `secrets`), and always verifying a match. For security purposes use a cryptographic function (`hashlib`, `hmac`), not a rolling hash.

## 7. In real systems

- Aho-Corasick suits log filtering, intrusion detection rules, virus signatures and fixed-string search for many words at once.
- Suffix-array and FM-index structures are used to align DNA reads against a genome.
- The `bzip2` compressor applies the Burrows-Wheeler transform to blocks before further coding.
- Search engines for ordinary documents mostly use a word-level **inverted index** instead; suffix structures matter when any substring must be found.

## 8. Common mistakes

- Forgetting to merge the failure node's output, so shorter patterns inside longer ones are missed.
- Building failure links depth first: a link may point to a node not processed yet.
- Using a separator or end marker that also appears in the data.
- Reading the pattern left to right in FM-index backward search.
- Building Aho-Corasick for a single pattern when `str.find` will do.
- Fixing the hash base in code that receives hostile input.

## 9. Two real-world examples

**Example 1: Filtering a stream of logs.** A monitoring agent watches for several hundred known error signatures. One Aho-Corasick machine reads each line once, so adding more signatures barely slows it down.

**Example 2: Searching a genome.** The reference sequence is indexed once. Each of millions of short reads is then matched backwards, one character per step, against an index small enough to keep in memory.

## 10. Practice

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

## 11. Check yourself

1. What does a failure link point to?
2. Why must failure links be built breadth first?
3. Why is the search linear although one character can cause several failure steps?
4. What does each round of prefix doubling compare?
5. Why do neighbours in the suffix array give the longest common substring?
6. What is the Burrows-Wheeler transform, and why is it useful?
7. In which direction does FM-index search read the pattern?
8. How can a fixed rolling hash be abused, and what prevents it?

<details>
<summary>Answers</summary>

1. The node for the longest proper suffix of the current path that is also a path in the trie.
2. A node's link depends on the links of shallower nodes, which must already exist.
3. The depth rises by at most one per character, and every failure step lowers it, so the total number of failure steps cannot exceed the text length.
4. Pairs of ranks: that of the first `k` characters and that of the following `k`.
5. Suffixes sharing a long prefix sit next to each other in sorted order.
6. The last column of the sorted rotations; it groups similar characters (helping compression), is reversible, and supports backward search.
7. From the last character to the first.
8. Crafted inputs collide and force slow verification or false matches; use a random base and large modulus, and verify.

</details>

[Back to algorithms](../README.md)
