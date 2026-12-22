# Data with NumPy and pandas

NumPy stores numbers in compact arrays and computes on all of them at once; pandas adds labelled tables on top. Together they are the usual way to analyse data in Python.

## Detailed lessons

- [NumPy and pandas essentials](01-numpy-and-pandas-essentials.md): arrays, shapes, broadcasting, views, speed, DataFrames, groupby and joins
- [Cleaning, reshaping and combining data](02-cleaning-reshaping-and-combining-data.md): messy text and types, duplicates, wide and long, rolling values, safe merges, chunks

The rest of this page is the concept overview and quick reference.

## 1. The idea: work on a whole column, not one value

A shop assistant who reprices 500 items one label at a time is a Python loop. A machine that takes the whole tray and stamps every label in one pass is **vectorisation**: you say *what* to do to the column, and compiled code does the repetition.

```python
import numpy as np

prices = np.array([2.5, 4.0, 10.0])
quantities = np.array([4, 1, 3])
print(prices * quantities)
# [10.  4. 30.]
print((prices * quantities).sum())
# 44.0
```

Three ideas carry most of the library:

| Idea | Meaning | Analogy |
|------|---------|---------|
| **Array** | One block of memory holding one type | An egg box: identical slots, side by side |
| **Vectorised operation** | One expression applied to every element | One instruction to the whole class |
| **Labelled table** | Rows with an index, named columns | A spreadsheet you can program |

## 2. Why arrays are fast

A Python list holds references to separate objects. A NumPy array holds the raw numbers next to each other, all with the same **dtype**, so the loop runs in compiled code without looking up a type at every step.

```python
values = np.arange(1000, dtype=np.int64)
print(values.dtype, values.itemsize, "bytes each,", values.nbytes, "bytes in total")
# int64 8 bytes each, 8000 bytes in total
```

The price of speed is rigidity: a fixed-size integer can overflow, and appending to an array copies it. Collect values in a list first, then convert once.

## 3. Shapes and axes

The **shape** lists the size of each dimension: `(2, 3)` is two rows of three. A reduction such as `sum` removes the axis you name.

```python
marks = np.array([[70, 80, 90],
                  [60, 50, 40]])       # 2 students, 3 tests
print(marks.shape)
# (2, 3)
print(marks.mean(axis=0))              # down the rows: one value per test
# [65. 65. 65.]
print(marks.mean(axis=1))              # across the columns: one value per student
# [80. 50.]
```

## 4. Broadcasting

Arrays of different shapes can combine. Compare the shapes **from the right**: each pair of sizes must be equal, or one of them must be 1 (or missing). The size-1 side is stretched without copying.

| Shapes | Result | Why |
|--------|--------|-----|
| `(2, 3)` and `()` | `(2, 3)` | A single number goes everywhere |
| `(2, 3)` and `(3,)` | `(2, 3)` | The row is reused for each row |
| `(2, 3)` and `(2, 1)` | `(2, 3)` | The column is reused for each column |
| `(2, 3)` and `(2,)` | error | 3 and 2 do not match |

```python
bonus = np.array([5, 10])
print((marks + bonus[:, np.newaxis]).tolist())     # shape (2, 1): one bonus per student
# [[75, 85, 95], [70, 60, 50]]
try:
    marks + bonus
except ValueError:
    print("shapes (2, 3) and (2,) do not broadcast")
# shapes (2, 3) and (2,) do not broadcast
```

## 5. Views and copies

Basic slicing gives a **view**: a second window onto the same memory. Lists of positions and boolean masks give a **copy**.

```python
row = marks[0]                 # view
picked = marks[[0]]            # copy
row[0] = 0
print(marks[0, 0], picked[0, 0])
# 0 70
```

pandas is different: in pandas 3, writing to a selection never changes the original (copy-on-write). Write to the original with `df.loc[rows, column] = value`.

## 6. pandas: the table on top

A **DataFrame** is a set of named columns sharing one index. Most analysis is a few verbs.

| You want | pandas | SQL equivalent |
|----------|--------|----------------|
| Keep some rows | `df[df["x"] > 0]` | `WHERE` |
| Keep some columns | `df[["a", "b"]]` | `SELECT a, b` |
| New column | `df.assign(c=df["a"] * 2)` | `SELECT a * 2 AS c` |
| Sort | `df.sort_values("a")` | `ORDER BY` |
| Summarise per group | `df.groupby("k")["x"].sum()` | `GROUP BY` |
| Combine tables | `df.merge(other, on="k")` | `JOIN` |

```python
import pandas as pd

sales = pd.DataFrame({"shop": ["A", "B", "A", "B"], "units": [3, 5, 4, None]})
print(int(sales["units"].isna().sum()), "missing value")
# 1 missing value
print(sales.groupby("shop")["units"].sum().to_dict())
# {'A': 7.0, 'B': 5.0}
print(sales.groupby("shop")["units"].mean().to_dict())
# {'A': 3.5, 'B': 5.0}
```

Look at the last two lines: the missing value was **skipped**, not treated as zero. Shop B's mean is over one sale, not two.

## 7. Index alignment

pandas combines values by **label**, not by position. This is helpful and sometimes surprising.

```python
monday = pd.Series({"pen": 2, "mug": 1})
tuesday = pd.Series({"mug": 3, "hat": 4})
print((monday + tuesday).sort_index().to_string())
# hat    NaN
# mug    4.0
# pen    NaN
print(monday.add(tuesday, fill_value=0).sort_index().to_string())
# hat    4.0
# mug    4.0
# pen    2.0
```

## 8. When to use what

| Situation | Reach for |
|-----------|-----------|
| A few hundred mixed records, simple logic | Plain lists and dicts |
| Numeric grids, images, simulations | NumPy |
| Tables with names, dates and gaps | pandas |
| Data already in a database | SQL first, pandas for the result |
| More data than memory | Chunks, or a tool built for it (DuckDB, Polars, a warehouse) |

## 9. Common mistakes

- Looping over rows with `iterrows()` when a column expression exists.
- Writing `and` or `or` between conditions instead of `&` and `|` with parentheses.
- Ignoring `dtype`: numbers read as text, or small integers that wrap around.
- Letting missing values pass into totals without deciding what they mean.
- Merging on a key that is not unique and getting extra rows.
- Trusting a result without checking row counts and a few rows by eye.

## 10. Where it appears in real systems

Reporting scripts, data pipelines, preparing training data for machine learning, scientific computing and notebooks. Many other libraries (scikit-learn, plotting tools) accept NumPy arrays or DataFrames, so they act as a common currency.

## Practice and review

- [Exercises](exercises.md) with solutions
- [One-page summary](summary.md)

## Quick reference

| Question | Answer |
|----------|--------|
| Why is a NumPy array faster than a list for numeric work? | Contiguous typed memory with no per-element objects, and loops run in compiled code. |
| What does `axis=0` mean in `a.sum(axis=0)`? | Collapse down the rows, giving one result per column. |
| What is broadcasting? | Combining arrays of different but compatible shapes by virtually stretching the smaller one, with no explicit loop or copy. |
| What is the difference between a view and a copy, and which operations give which? | A view shares memory with the original (basic slicing); a copy is independent (`.copy()`, fancy indexing, boolean masks). |
| What does `groupby` do conceptually? | Split rows into groups by key, apply an aggregate to each group, and combine the results. |
| How are conditions combined when filtering? | With `&`, `\|` and `~`, each comparison in parentheses. |
| What happens to missing values in pandas sums and means? | They are skipped by default, so decide explicitly what a gap means. |
| How do you stop a merge silently adding rows? | Pass `validate=`, for example `"many_to_one"`, and compare row counts. |
| What is long format? | One row per observation, with the variable name and value in columns; `melt` produces it. |

Back to the [part overview](../README.md).
