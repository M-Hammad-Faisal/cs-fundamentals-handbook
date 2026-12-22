# String Algorithms: One-Page Summary

## Key facts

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

## Pitfalls

- Rabin-Karp can collide: confirm a hash match by comparing the strings; do the modular arithmetic carefully.
- Naive search is `O(nm)`; KMP failure-function indexing is easy to get off by one.
- Repeated substring copies or `+=` make loops quadratic.
- Unicode: characters, code points, bytes and normalisation are different things.
- Building a suffix array when a simple hash or KMP would do.
- Forgetting to merge the failure node's output, so shorter patterns inside longer ones are missed.
- Building failure links depth first: a link may point to a node not processed yet.
- Using a separator or end marker that also appears in the data.

## Self-check

- **How does a rolling hash update in O(1)?** Subtract the leaving character's contribution (`char * base^(m-1)`), multiply by the base, add the entering character, all modulo `M`.
- **Why must Rabin-Karp verify hash matches?** Different strings can have equal hashes (collisions), so a match must be confirmed character by character.
- **What does `z[i]` mean and how is the whole array computed in linear time?** The length of the longest common prefix between the string and the suffix starting at `i`; a window `[l, r)` of the farthest match lets each `z[i]` start from a known value and only extend forward.
- **How does Manacher avoid recomputing palindrome radii?** Inside the current rightmost palindrome, a position's radius is at least the mirror position's radius (capped by the window), so it starts from that value and only extends outward.
- **What is a suffix array and how does it speed up substring queries?** The sorted list of suffix start positions; since every substring is a prefix of a suffix and equal prefixes are adjacent, binary search finds a pattern in `O(m log n)` per query after one preprocessing pass.
- **What does the LCP array tell you?** For adjacent sorted suffixes, how many leading characters they share: the maximum is the longest repeated substring, and `n(n+1)/2 - sum(lcp)` counts distinct substrings.
- **What does a failure link point to?** The node for the longest proper suffix of the current path that is also a path in the trie.
- **Why must failure links be built breadth first?** A node's link depends on the links of shallower nodes, which must already exist.
- **Why is the search linear although one character can cause several failure steps?** The depth rises by at most one per character, and every failure step lowers it, so the total number of failure steps cannot exceed the text length.
- **What does each round of prefix doubling compare?** Pairs of ranks: that of the first `k` characters and that of the following `k`.
- **Why do neighbours in the suffix array give the longest common substring?** Suffixes sharing a long prefix sit next to each other in sorted order.
- **What is the Burrows-Wheeler transform, and why is it useful?** The last column of the sorted rotations; it groups similar characters (helping compression), is reversible, and supports backward search.

[Lesson](README.md) · [Exercises](exercises.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [String Algorithms](01-string-matching-and-suffix-structures.md) · [Many Patterns and Big Indexes](02-aho-corasick-and-burrows-wheeler.md)
