# String Algorithms

Beyond a simple `in` test: searching in linear time, finding palindromes and indexing a text so that many queries are fast.

## Detailed lessons

- [Matching, palindromes and suffix arrays](01-string-matching-and-suffix-structures.md): Rabin-Karp and rolling hashes, the Z-function, KMP's prefix function, Manacher's algorithm, suffix arrays and the LCP array
- [Many patterns and big indexes](02-aho-corasick-and-burrows-wheeler.md): Aho-Corasick, suffix arrays by prefix doubling, longest common substring, the Burrows-Wheeler transform and FM-index, attacks on rolling hashes

The rest of this page is the concept overview and quick reference.

## 1. The words

| Term | Meaning | For `"banana"` |
|------|---------|----------------|
| **Substring** | a contiguous slice | `"nan"` |
| **Subsequence** | characters in order, gaps allowed | `"bnn"` |
| **Prefix** | a slice from the start | `"ban"` |
| **Suffix** | a slice to the end | `"ana"` |
| **Border** | both a proper prefix and a suffix | `"abab"` has `"ab"` |
| **Period** | a shift that lines the string up with itself | `"ababab"` has period 2 |

The text has length `n`, the pattern length `m`.

## 2. Why the simple search can be slow

Trying every start position and comparing from scratch is like looking for a phrase in a book and, after each near miss, forgetting everything you just read.

```python
def comparisons(text, pattern):
    count = 0
    for start in range(len(text) - len(pattern) + 1):
        for offset, ch in enumerate(pattern):
            count += 1
            if text[start + offset] != ch:
                break
    return count

print(comparisons("a" * 1000, "a" * 100 + "b"))           # 90900
print(comparisons("the quick brown fox " * 50, "fox!"))   # 1147
```

The first input is the bad case, about `n * m`. The second shows that on ordinary text mismatches come quickly and the simple method does about one comparison per character. That is why it is fine for most everyday work.

## 3. The core idea: never redo work

| Algorithm | What it remembers |
|-----------|-------------------|
| KMP | the longest border of each prefix of the pattern |
| Z-function | how far each position matches the start |
| Rabin-Karp | a hash of the window, updated in constant time |
| Manacher | the mirror image inside a known palindrome |
| Aho-Corasick | a failure link for every trie node |
| Suffix array | the sorted order of all suffixes, computed once |

A border in action:

```python
def longest_border(s):                        # simple version; KMP computes all of them in O(n)
    return next((s[:k] for k in range(len(s) - 1, 0, -1) if s.endswith(s[:k])), "")

print(longest_border("ababab"))               # abab
print(longest_border("abcab"))                # ab
print(repr(longest_border("abc")))            # ''
```

If `abcab` matched and the next character did not, the final `ab` is already a match for the pattern's first two characters, so matching resumes from there.

## 4. Hashing a string

Treat a string as a number written in some base, taken modulo a large number. Equal strings give equal hashes. Different strings usually give different hashes, but not always, so verify.

```python
def h(s, base=256, mod=1_000_000_007):
    value = 0
    for c in s:
        value = (value * base + ord(c)) % mod
    return value

window = h("abc")
rolled = ((window - ord("a") * 256**2) * 256 + ord("d")) % 1_000_000_007
print(rolled == h("bcd"))                     # True
```

Removing the old character and adding the new one costs the same whatever the window length.

## 5. Index the pattern or index the text?

| Situation | Prepare | Examples |
|-----------|---------|----------|
| One pattern, many or streaming texts | the pattern | KMP, Aho-Corasick for many patterns |
| One large text, many later queries | the text | suffix array, FM-index |
| Words in many documents | an inverted index | search engines |
| Prefix completion | a [trie](../../02-data-structures/tries/01-tries.md) | autocomplete |

A suffix array is like the index at the back of a book, except that it can find any substring, not only chosen words.

## 6. Characters are not always what they seem

Python strings are sequences of Unicode code points. One visible character may be several code points, and the same word can be stored two ways. Normalise before comparing.

```python
import unicodedata

a, b = "caf\u00e9", "cafe\u0301"
print(a == b, len(a), len(b))                             # False 4 5
print(unicodedata.normalize("NFC", b) == a)               # True
```

More in [strings in depth](../../02-data-structures/arrays-strings/03-strings-in-depth.md).

## 7. Where it appears in real systems

- **Editors and command-line tools:** find and replace, `grep`.
- **Security tools:** scanning traffic and files for many known signatures.
- **File synchronisation:** rolling checksums find blocks that did not change.
- **Bioinformatics:** locating DNA reads in a genome.
- **Compression:** finding repeated substrings, and the Burrows-Wheeler transform.
- **Spell checkers:** approximate matching with [edit distance](../dynamic-programming/02-dp-on-two-sequences-and-grids.md).

A sensible order of attack for a new string problem:

1. Try the built-in method and check whether it is fast enough for the real input sizes.
2. Ask what is fixed: the pattern, the text, or neither.
3. Ask whether the match must be exact. Approximate matching is a dynamic-programming problem.
4. Write the simple version first and use it to test the clever one on short random strings.

## 8. Common mistakes

- Trusting a hash match without comparing the characters.
- Using `str.count` for overlapping matches: it skips them.
- Building a long string with repeated `+=` in a loop instead of `"".join`.
- Slicing inside a loop and overlooking that every slice copies.
- Lower-casing with `lower()` for international text where `casefold()` is meant.
- Using a regular expression with nested repetition on untrusted input, which can backtrack for a very long time.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| One pattern in a text | KMP or Z-function, `O(n + m)`; Rabin-Karp, `O(n + m)` expected |
| Many patterns | Aho-Corasick, `O(n + total length + matches)`; Rabin-Karp if equal length |
| Period or border of a string | Prefix function or Z-function, `O(n)` |
| Longest palindromic substring | Manacher, `O(n)` |
| Many substring queries on one text | Suffix array plus binary search, `O(m log n)` per query |
| Longest repeated substring, distinct substrings | Suffix array plus LCP array, `O(n log n)` build |
| Longest common substring of two strings | Suffix array of both, joined by a separator |
| Count matches in a compressed index | FM-index backward search, one step per pattern character |
| Everyday searching in Python | `in`, `str.find`, `re` |
| Main hashing risk | Collisions: verify, and use a random base against hostile input |

Related: [strings in depth](../../02-data-structures/arrays-strings/03-strings-in-depth.md) (Unicode, KMP), [tries](../../02-data-structures/tries/01-tries.md), [edit distance](../dynamic-programming/02-dp-on-two-sequences-and-grids.md).

Back to the [part overview](../README.md).
