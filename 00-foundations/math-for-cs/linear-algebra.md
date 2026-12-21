# Linear Algebra for Programmers: Vectors, Matrices, Eigenvectors and PageRank

**Prerequisites:** [Python fundamentals](../python-fundamentals/README.md), [sums and loops](sums-and-recurrences.md) and basic [NumPy](../../08-modern-python/data-with-numpy-pandas/01-numpy-and-pandas-essentials.md). School algebra is enough; every idea is introduced with a picture in words and a few lines of code.

## 1. In plain words

**Linear algebra** is the mathematics of **lists of numbers** (vectors) and **tables of numbers** (matrices), and of how tables transform lists. It sounds abstract, but it is the working language of graphics (rotating a 3D model), machine learning (every neural network layer is a matrix multiplication), search engines (PageRank), recommendation systems, data compression and scientific computing. If you know loops, you can learn it: a matrix product is just three nested loops, and the reason it matters is that this one operation can be made extremely fast on a GPU.

Three ideas carry the whole subject:

1. A **vector** is a point (or an arrow) described by several numbers, such as a position `(3, 4)`, a pixel colour `(255, 128, 0)` or an embedding with 768 numbers.
2. A **matrix** is a **transformation**: feed it a vector and it gives back another vector (rotated, stretched, projected).
3. Many problems reduce to **solving** `A x = b` for the unknown vector `x`, or to finding the **special directions** (eigenvectors) that a matrix only stretches.

## 2. Vectors: dot product, length, angle

The **dot product** multiplies matching entries and adds them up. The **norm** (length) is the square root of a vector's dot product with itself. The **cosine similarity** divides the dot product by both lengths and gives the cosine of the angle between the vectors: 1 means pointing the same way, 0 means perpendicular (unrelated), -1 means opposite. This is exactly how [embeddings](../../12-ai-ml/llms-and-retrieval/01-how-large-language-models-work.md) are compared in search and language models.

```python
import math
import numpy as np

def dot(a, b):
    return sum(x * y for x, y in zip(a, b))

def norm(a):
    return math.sqrt(dot(a, a))

def cosine(a, b):
    return dot(a, b) / (norm(a) * norm(b))

a, b = [3, 4], [4, 3]
print(dot(a, b), norm(a), round(cosine(a, b), 3))
# 24 5.0 0.96
print(round(cosine([1, 0], [0, 1]), 1), round(cosine([1, 2], [2, 4]), 1), round(cosine([1, 0], [-1, 0]), 1))
# 0.0 1.0 -1.0
print(float(np.dot(a, b)), float(np.linalg.norm(a)))
# 24.0 5.0
```

`(3, 4)` has length 5 (the 3-4-5 triangle). The vectors `(3, 4)` and `(4, 3)` are close in direction (cosine 0.96). Perpendicular vectors give 0, a vector and its double give 1 (cosine ignores length, which is why it compares meaning and not size), and opposite vectors give -1. NumPy computes the same numbers with one function call; use it in real code because it runs compiled loops thousands of times faster than Python's.

## 3. Matrices and matrix multiplication

A matrix is a rectangular table, `m` rows by `n` columns. Multiplying a matrix by a vector takes the dot product of each row with the vector. Multiplying two matrices `A` (`m x k`) and `B` (`k x n`) gives an `m x n` matrix whose entry in row `i`, column `j` is the dot product of row `i` of `A` with column `j` of `B`. The **inner sizes must match**.

```python
def matmul(A, B):
    rows, inner, cols = len(A), len(B), len(B[0])
    return [[sum(A[i][k] * B[k][j] for k in range(inner)) for j in range(cols)] for i in range(rows)]

A = [[1, 2], [3, 4]]
B = [[0, 1], [1, 0]]                                                 # swaps columns
print(matmul(A, B), matmul(B, A))
# [[2, 1], [4, 3]] [[3, 4], [1, 2]]
print(np.array_equal(np.array(matmul(A, B)), np.array(A) @ np.array(B)))
# True
n = 100
print(n ** 3, 1024 ** 3)
# 1000000 1073741824
```

Notice the two products differ: `A @ B` swaps the **columns** of `A`, `B @ A` swaps its **rows**. **Matrix multiplication is not commutative.** Two other facts: it is associative (`(AB)C = A(BC)`), and multiplying by the **identity matrix** (ones on the diagonal) changes nothing.

**Cost:** multiplying two `n x n` matrices takes `n³` multiplications (three nested loops): a million for `n = 100` and over a billion for `n = 1024`. Neural networks do this billions of times, and the loops are independent, which is why GPUs (thousands of simple cores) transformed machine learning.

## 4. A matrix is a transformation

A 2 by 2 matrix moves points in a plane. The matrix `[[0, -1], [1, 0]]` rotates every point 90 degrees anticlockwise; `[[2, 0], [0, 1]]` stretches everything to twice the width. Multiplying matrices **composes** transformations, and since the order matters, "rotate then stretch" differs from "stretch then rotate".

```python
rotate90 = np.array([[0, -1], [1, 0]])
stretch_x = np.array([[2, 0], [0, 1]])
point = np.array([1, 1])
print(rotate90 @ point, stretch_x @ point)
# [-1  1] [2 1]
print((stretch_x @ rotate90) @ point, (rotate90 @ stretch_x) @ point)
# [-2  1] [-1  2]
print(np.array_equal(stretch_x @ rotate90, rotate90 @ stretch_x))
# False
```

The point `(1, 1)` rotated becomes `(-1, 1)` and stretched becomes `(2, 1)`. Rotating first and then stretching gives `(-2, 1)`; stretching first and then rotating gives `(-1, 2)`. A graphics pipeline multiplies the matrices for "scale, rotate, move, project" into **one** matrix and applies it to millions of vertices, which is far cheaper than applying each step separately.

## 5. Solving linear equations

A system such as `2x + y - z = 8`, `-3x - y + 2z = -11`, `-2x + y + 2z = -3` is one matrix equation `A x = b`. **Gaussian elimination** solves it the way you do by hand: use the first equation to eliminate `x` from the others, then the second to eliminate `y`, until the last equation has one unknown, then **back-substitute**. Choosing the largest available number as the **pivot** keeps rounding errors small.

```python
def solve(A, b):
    n = len(A)
    M = [list(map(float, A[i])) + [float(b[i])] for i in range(n)]    # the augmented matrix [A | b]
    for col in range(n):
        pivot = max(range(col, n), key=lambda r: abs(M[r][col]))     # partial pivoting
        if abs(M[pivot][col]) < 1e-12:
            raise ValueError("singular matrix")
        M[col], M[pivot] = M[pivot], M[col]
        for r in range(col + 1, n):                                  # eliminate the unknown below the pivot
            factor = M[r][col] / M[col][col]
            for c in range(col, n + 1):
                M[r][c] -= factor * M[col][c]
    x = [0.0] * n
    for i in range(n - 1, -1, -1):                                   # back-substitution
        x[i] = (M[i][n] - sum(M[i][j] * x[j] for j in range(i + 1, n))) / M[i][i]
    return x

A3 = [[2, 1, -1], [-3, -1, 2], [-2, 1, 2]]
b3 = [8, -11, -3]
x = solve(A3, b3)
print([round(v, 6) for v in x], np.allclose(x, np.linalg.solve(A3, b3)))
# [2.0, 3.0, -1.0] True
try:
    solve([[1, 2], [2, 4]], [3, 6])
except ValueError as e:
    print(e)
# singular matrix
print(round(float(np.linalg.det(np.array(A3))), 3), round(float(np.linalg.det(np.array([[1, 2], [2, 4]]))), 3))
# -1.0 0.0
```

The solution is `x = 2, y = 3, z = -1`, matching NumPy's `solve`. The second system `x + 2y = 3` and `2x + 4y = 6` is **singular**: the second equation is just twice the first, so there are infinitely many solutions (or none). The **determinant** (a single number computed from a matrix) is 0 exactly when a matrix is singular. In practice: call `np.linalg.solve(A, b)`, which uses a robust, fast version of the code above, and **do not compute the inverse matrix** just to solve an equation (slower and less accurate).

## 6. Eigenvectors and PageRank

A matrix usually changes the direction of a vector, but for some special vectors it only **stretches** them: `A v = λ v`. Such a `v` is an **eigenvector** and the stretch factor `λ` its **eigenvalue**. They reveal a matrix's long-run behaviour: apply the matrix again and again and the vector turns towards the eigenvector with the largest eigenvalue.

This is how Google's **PageRank** ranks web pages. Imagine a reader who clicks random links forever. Build a matrix `M` where entry `(i, j)` is the probability of going from page `j` to page `i` (the page's votes split evenly among its links). With probability 0.15 the reader jumps to a random page instead (the **damping factor**, which keeps the process well behaved). The long-run share of time spent on each page is its rank, and it is the eigenvector with eigenvalue 1 of the resulting matrix, found by **power iteration**: start with equal ranks and multiply by the matrix repeatedly.

```python
links = {"A": ["B", "C"], "B": ["C"], "C": ["A"], "D": ["C"]}        # who links to whom
pages = sorted(links)
index = {p: i for i, p in enumerate(pages)}
M = np.zeros((4, 4))
for page, outs in links.items():
    for target in outs:
        M[index[target], index[page]] = 1 / len(outs)                # a page splits its vote among its links
d = 0.85
G = d * M + (1 - d) / 4 * np.ones((4, 4))                            # follow a link 85% of the time, else jump anywhere
rank = np.ones(4) / 4
for step in range(100):
    rank = G @ rank                                                  # follow the links one more step
print({p: round(float(r), 3) for p, r in zip(pages, rank)}, round(float(rank.sum()), 3))
# {'A': 0.373, 'B': 0.196, 'C': 0.394, 'D': 0.037} 1.0
values, vectors = np.linalg.eig(G)
top = np.real(vectors[:, np.argmax(np.real(values))])
print(round(float(np.real(values).max()), 3), np.allclose(rank, top / top.sum()))
# 1.0 True
```

Page `C` ranks highest because three pages vote for it, `A` follows because `C` links to it, and `D`, which nobody links to, keeps only the "random jump" share (`0.15 / 4 = 0.0375`). Power iteration converged to the same vector as the eigenvalue solver (the largest eigenvalue is 1.0 and the ranks sum to 1). The real web has billions of pages, so Google never builds the dense matrix; it multiplies a **sparse** matrix (almost all zeros) by the vector, a good example of choosing a data structure ([graph as adjacency list](../../02-data-structures/graphs/README.md)) that matches the math.

## 7. Eigenvectors for data: PCA

**Principal component analysis (PCA)** finds the directions along which data varies most, using the eigenvectors of the data's **covariance matrix** (a table of how every pair of measurements varies together). Keeping only the strongest directions **compresses** the data with little loss, removes noise and makes high-dimensional data plottable.

```python
rng = np.random.default_rng(0)
x1 = rng.normal(0, 3, 200)
data = np.column_stack([x1, 0.5 * x1 + rng.normal(0, 1, 200)])        # two correlated measurements
centered = data - data.mean(axis=0)
cov = centered.T @ centered / (len(data) - 1)
vals, vecs = np.linalg.eigh(cov)                                     # eigenvalues and eigenvectors of a symmetric matrix
order = np.argsort(vals)[::-1]
vals, vecs = vals[order], vecs[:, order]
print(cov.round(2).tolist(), vals.round(2).tolist(), (vals / vals.sum()).round(3).tolist())
# [[8.36, 3.99], [3.99, 2.95]] [10.47, 0.84] [0.926, 0.074]
proj = centered @ vecs[:, :1]                                        # keep one coordinate instead of two
recon = proj @ vecs[:, :1].T
print(round(float(((centered - recon) ** 2).sum(axis=1).mean()), 3))
# 0.836
```

The two measurements move together (covariance 3.99). The first principal direction carries **92.6 percent** of the variance and the second only 7.4 percent, so one number per point is almost enough: reconstructing from one coordinate loses an average squared error of 0.836, which is exactly the small eigenvalue. The same idea, in its general form (**singular value decomposition, SVD**), underlies image compression, recommendation systems and the word-embedding methods behind language models.

## 8. Where linear algebra shows up

| Area | Use |
|------|-----|
| Machine learning | each layer is `activation(W @ x + b)`; training is matrix calculus; embeddings are vectors compared with cosine similarity |
| Graphics and games | transformation matrices for scaling, rotation, projection; lighting uses dot products |
| Search and ranking | PageRank, TF-IDF vectors, nearest-neighbour search |
| Graph algorithms | the adjacency matrix: its powers count paths; its eigenvalues describe connectivity |
| Data science | PCA, regression (`solve` the "normal equations"), recommendation by matrix factorisation |
| Systems | solving circuits and simulations; cryptography (lattices, error-correcting codes) |

## 9. Common mistakes

- Multiplying matrices with mismatched shapes (the inner sizes must agree: `(3x4) @ (4x2)` is `(3x2)`), or using `*` (element-by-element) when `@` (matrix product) was meant.
- Assuming `A @ B == B @ A`.
- Computing an inverse to solve an equation instead of calling `solve`.
- Looping over vectors in pure Python when a single NumPy operation does the same work orders of magnitude faster.
- Comparing vectors by raw distance when the lengths differ wildly, instead of normalising or using cosine similarity.
- Trusting results for a nearly singular matrix: tiny rounding errors get hugely amplified (check the condition number, `np.linalg.cond`).
- Forgetting to centre the data (subtract the mean) before PCA.

## 10. Two real-world examples

**Example 1: Recommendations as geometry.** A shop represents each customer and each product as a vector of 50 learned numbers so that the dot product predicts how much a customer will like a product. To recommend, it computes one matrix-vector product between the customer's vector and the matrix of all product vectors, then sorts. The expensive part (learning the vectors from purchase history) is done offline by matrix factorisation; the serving cost per request is a single fast multiplication.

**Example 2: The slow game character.** A game developer moved each of 10,000 enemies by applying separate rotate, scale and translate steps in a Python loop and hit 5 frames per second. Combining the three transformations into one matrix per enemy and multiplying all the positions at once with NumPy (and later on the GPU) raised it above 60 frames per second. Same maths, expressed as one big matrix product instead of 30,000 small steps.

## 11. Practice

1. Compute the cosine similarity of `[1, 2, 3]` and `[2, 4, 6]`, and of `[1, 0, 1]` and `[0, 1, 0]`. Explain the results.
2. What is the shape of `(3 x 4) @ (4 x 2)`, and how many multiplications does it need?
3. Solve `x + y = 3` and `x - y = 1`.
4. Why does a singular matrix have no unique solution, and which number reveals it?
5. In the PageRank example, page `D` has no incoming links. Why is its rank `0.0375`?
6. Explain why "rotate then stretch" and "stretch then rotate" give different results.

<details>
<summary>Solutions</summary>

1. ```python
   print(round(cosine([1, 2, 3], [2, 4, 6]), 3), round(cosine([1, 0, 1], [0, 1, 0]), 3))
   # 1.0 0.0
   ```
   The second vector is exactly double the first, so they point the same way (1.0, length is ignored). The other pair shares no positions where both are non-zero, so they are perpendicular (0.0).
2. ```python
   print((np.ones((3, 4)) @ np.ones((4, 2))).shape)
   # (3, 2)
   ```
   The result has 3 x 2 = 6 entries, each a dot product of length 4, so `3 * 2 * 4 = 24` multiplications.
3. ```python
   print(np.linalg.solve([[1, 1], [1, -1]], [3, 1]).tolist())
   # [2.0, 1.0]
   ```
   Adding the two equations gives `2x = 4`, so `x = 2` and `y = 1`.
4. A singular matrix squashes some direction to zero, so different inputs give the same output and the equation cannot be undone; the second row is a multiple of the first (or a combination of others), which leaves fewer independent equations than unknowns. The determinant is 0 for exactly these matrices.
5. Nothing votes for `D`, so its only rank comes from the random jump: with probability 0.15 the reader lands on a random page, one of four, so `0.15 / 4 = 0.0375`. (Power iteration printed 0.037 because the rounding of the stored float falls just below `0.0375`.)
6. Matrix multiplication is not commutative: each matrix changes the point the next one sees. A stretch along the x-axis acts on a different direction after a rotation than before it.

</details>

## 12. Check yourself

1. What are the dot product and the norm of a vector?
2. Why is cosine similarity useful for comparing embeddings?
3. What must be true about the shapes of two matrices to multiply them?
4. Is matrix multiplication commutative? Associative?
5. What does a matrix do to a vector, geometrically?
6. What is an eigenvector?
7. How does PageRank use eigenvectors?
8. What does PCA do, and why is it useful?

<details>
<summary>Answers</summary>

1. The dot product multiplies matching entries and adds them; the norm is the square root of a vector's dot product with itself (its length).
2. It compares direction and ignores length, so two items with the same meaning but different magnitude still look alike.
3. The number of columns of the first must equal the number of rows of the second; the result has the first's rows and the second's columns.
4. It is not commutative (`AB` is usually different from `BA`) but it is associative (`(AB)C = A(BC)`).
5. It transforms it: rotates, stretches, shears or projects it, depending on the matrix.
6. A vector that a matrix only stretches (multiplies by a number, the eigenvalue) without changing its direction.
7. The ranks are the eigenvector with eigenvalue 1 of the link matrix (a random-surfer model), found by repeatedly multiplying a rank vector by the matrix (power iteration).
8. It finds the directions along which data varies most (eigenvectors of the covariance matrix) so you can keep a few of them to compress data, remove noise or visualise it.

</details>

[Back to Foundations](../README.md)
