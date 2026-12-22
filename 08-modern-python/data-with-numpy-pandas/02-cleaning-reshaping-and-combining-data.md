# Cleaning, Reshaping and Combining Data

**Prerequisites:** [NumPy and pandas essentials](01-numpy-and-pandas-essentials.md), [files, modules and errors](../../00-foundations/python-fundamentals/05-files-modules-errors.md), [relational SQL](../../05-databases/relational-sql/README.md). **You will learn:** how to take a messy export and turn it into a table you can trust: fix **types and text**, deal with **duplicates and bad values**, **reshape** between wide and long, compute **per-group and rolling** values, **join safely**, and process a file in **chunks**. It needs `pip install numpy pandas`; every output shown was produced by running the code (printing can differ slightly between pandas versions).

## 1. In plain words

Real data arrives the way people typed it: `" north "` and `"North"`, prices with currency signs, the same order twice, a date that does not exist. Think of it as washing vegetables before cooking. The recipe (your totals and charts) is only as good as what you put in.

A safe order of work:

1. **Load everything as text**, so nothing is guessed behind your back.
2. **Clean** text, then **convert** each column to its proper type.
3. **Count what failed** to convert, and decide what to do with it.
4. **Remove duplicates**, then check your assumptions with `assert`.
5. Only then **analyse**.

## 2. A messy export, cleaned step by step

```python
import io
import numpy as np
import pandas as pd

raw_csv = """order_id,customer,city,amount,ordered
101, ada ,london,"$1,200.50",2026-01-05
102,Bo,London ,$80,2026-01-07
102,Bo,London ,$80,2026-01-07
103,CY,paris,n/a,2026-02-30
104,dee,Paris,$45.25,2026-02-02
105,,berlin,$0,2026-02-11
"""
raw = pd.read_csv(io.StringIO(raw_csv), dtype=str, keep_default_na=False)   # every cell stays text
print(raw.shape, raw["city"].nunique(), "spellings of city")
# (6, 5) 5 spellings of city
```

Six rows and five spellings for three cities. Clean the text with the `.str` accessor, which applies a string method to a whole column:

```python
tidy = raw.copy()
tidy["customer"] = tidy["customer"].str.strip().str.title().replace("", "Unknown")
tidy["city"] = tidy["city"].str.strip().str.title()
print(tidy["city"].value_counts().sort_index().to_string())
# city
# Berlin    1
# London    3
# Paris     2
print(tidy["customer"].tolist())
# ['Ada', 'Bo', 'Bo', 'Cy', 'Dee', 'Unknown']
```

Now convert types. `errors="coerce"` turns anything unreadable into a missing value instead of stopping, which is only safe if you then **look at what went missing**:

```python
tidy["amount"] = pd.to_numeric(tidy["amount"].str.replace(r"[$,]", "", regex=True), errors="coerce")
tidy["ordered"] = pd.to_datetime(tidy["ordered"], format="%Y-%m-%d", errors="coerce")
tidy["order_id"] = tidy["order_id"].astype("int64")

failed = tidy["amount"].isna() | tidy["ordered"].isna()
print(int(failed.sum()), "row failed to convert")
# 1 row failed to convert
print(raw.loc[failed, ["order_id", "amount", "ordered"]].to_string(index=False))    # show the ORIGINAL text
# order_id amount    ordered
#      103    n/a 2026-02-30
```

Printing the original text matters: after coercion the evidence (`n/a`, 30 February) is gone from `tidy`. Here we set the bad row aside, not silently delete it, and drop the repeated order:

```python
rejected = raw[failed]
print(int(tidy.duplicated().sum()), "exact duplicate")
# 1 exact duplicate
clean = tidy[~failed].drop_duplicates().reset_index(drop=True)
assert clean["order_id"].is_unique, "one row per order"
assert (clean["amount"] >= 0).all()
print(clean.to_string())
#    order_id customer    city   amount    ordered
# 0       101      Ada  London  1200.50 2026-01-05
# 1       102       Bo  London    80.00 2026-01-07
# 2       104      Dee   Paris    45.25 2026-02-02
# 3       105  Unknown  Berlin     0.00 2026-02-11
print(len(raw), "rows in =", len(clean), "clean +", len(rejected), "rejected + 1 duplicate")
# 6 rows in = 4 clean + 1 rejected + 1 duplicate
```

That last line is a **reconciliation**: every input row is accounted for. Do the same in real pipelines.

`drop_duplicates()` with no arguments removes rows that are equal in **every** column. `drop_duplicates(subset="order_id", keep="last")` means "the newest row for each order wins", which is a business decision, so write it down.

## 3. Types and memory

A column of repeated strings stores many copies of the same text. The `category` type stores each distinct value once and a small integer code per row:

```python
cities = pd.Series(["London", "Paris", "Berlin"] * 100_000)
as_category = cities.astype("category")
print(cities.memory_usage(deep=True) > 5 * as_category.memory_usage(deep=True))
# True
print(as_category.cat.categories.tolist(), as_category.cat.codes.head(4).tolist(), as_category.cat.codes.dtype)
# ['Berlin', 'London', 'Paris'] [1, 2, 0, 1] int8
```

Choose an explicit order when the categories have one, so that sorting follows meaning, not the alphabet:

```python
size = pd.CategoricalDtype(["small", "medium", "large"], ordered=True)
shirts = pd.Series(["large", "small", "medium", "small"], dtype=size)
print(shirts.sort_values().tolist(), shirts.max(), (shirts > "small").tolist())
# ['small', 'small', 'medium', 'large'] large [True, False, True, False]
```

Whole numbers with gaps are another trap. A plain integer column cannot hold a missing value, so pandas uses floats. The nullable type `Int64` (capital I) keeps integers:

```python
print(pd.Series([1, None, 3]).dtype, pd.Series([1, None, 3], dtype="Int64").dtype)
# float64 Int64
print(pd.Series([1, None, 3], dtype="Int64").sum())
# 4
```

For money, floats round in surprising ways. Store whole cents as integers: `(amount * 100).round().astype("int64")`.

## 4. Conditional columns without loops

`np.where(condition, a, b)` is a vectorised `if/else`. `np.select` handles several branches, checked in order, first match wins:

```python
amounts = clean["amount"].to_numpy()
print(np.where(amounts > 50, "big", "small").tolist())
# ['big', 'big', 'small', 'small']
band = np.select([amounts >= 1000, amounts >= 50, amounts > 0], ["gold", "silver", "bronze"], default="none")
print(band.tolist())
# ['gold', 'silver', 'bronze', 'none']
bins = pd.cut(clean["amount"], bins=[0, 50, 1000, np.inf], labels=["low", "mid", "high"], include_lowest=True)
print(bins.astype(str).tolist())
# ['high', 'mid', 'low', 'low']
```

`pd.cut` intervals include their **right** edge by default, so an amount of exactly 50 is `low` there but `silver` in the `np.select` above (`>= 50`). Test the boundary values.

## 5. Reshaping: wide and long

**Wide** tables have one column per period (easy to read). **Long** tables have one row per observation (easy to group, filter and plot). `melt` goes wide to long, `pivot` goes back:

```python
wide = pd.DataFrame({"store": ["A", "B"], "jan": [10, 7], "feb": [12, 9], "mar": [11, 15]})
long = wide.melt(id_vars="store", var_name="month", value_name="sales")
print(long.to_string(index=False))
# store month  sales
#     A   jan     10
#     B   jan      7
#     A   feb     12
#     B   feb      9
#     A   mar     11
#     B   mar     15
back = long.pivot(index="store", columns="month", values="sales")[["jan", "feb", "mar"]]
print(back.to_string())
# month  jan  feb  mar
# store
# A       10   12   11
# B        7    9   15
```

`pivot` refuses to guess when two rows claim the same cell. `pivot_table` accepts them because you tell it how to combine:

```python
dup = pd.concat([long, long.iloc[[0]]])          # store A, jan now appears twice
try:
    dup.pivot(index="store", columns="month", values="sales")
except ValueError as error:
    print("pivot failed:", type(error).__name__)
# pivot failed: ValueError
print(dup.pivot_table(index="store", columns="month", values="sales", aggfunc="sum")["jan"].tolist())
# [20, 7]
```

## 6. Per-group and rolling calculations

`groupby(...).sum()` gives **one row per group**. `transform` gives **one value per original row**, which is what you need for "share of my group's total":

```python
long["store_total"] = long.groupby("store")["sales"].transform("sum")
long["share"] = (long["sales"] / long["store_total"]).round(3)
print(long[long["store"] == "A"].to_string(index=False))
# store month  sales  store_total  share
#     A   jan     10           33  0.303
#     A   feb     12           33  0.364
#     A   mar     11           33  0.333
```

Other order-dependent tools are `shift` (the previous row), `diff`, `cumsum` and `rolling` (a moving window). Sort first, because they trust the current row order:

```python
days = pd.DataFrame({"day": pd.date_range("2026-03-01", periods=6), "visits": [10, 14, 9, 20, 18, 25]})
days["previous"] = days["visits"].shift(1)
days["change"] = days["visits"].diff()
days["running"] = days["visits"].cumsum()
days["avg3"] = days["visits"].rolling(3).mean().round(2)
print(days.to_string(index=False))
#        day  visits  previous  change  running  avg3
# 2026-03-01      10       NaN     NaN       10   NaN
# 2026-03-02      14      10.0     4.0       24   NaN
# 2026-03-03       9      14.0    -5.0       33 11.00
# 2026-03-04      20       9.0    11.0       53 14.33
# 2026-03-05      18      20.0    -2.0       71 15.67
# 2026-03-06      25      18.0     7.0       96 21.00
```

The first two `avg3` values are missing because a window of three is not full yet (`min_periods=1` would change that). With several groups, write `df.groupby("store")["sales"].shift(1)`, otherwise the first row of store B borrows the last value of store A.

## 7. Joining safely

A merge multiplies rows when the key is duplicated on **both** sides, and drops or blanks rows when keys do not match. Two options make both visible: `validate` and `indicator`.

```python
orders = pd.DataFrame({"order_id": [1, 2, 3], "sku": ["pen", "mug", "hat"]})
prices = pd.DataFrame({"sku": ["pen", "mug", "mug", "cap"], "price": [2, 8, 9, 5]})   # "mug" listed twice

print(len(orders.merge(prices, on="sku", how="left")), "rows from", len(orders), "orders")
# 4 rows from 3 orders
try:
    orders.merge(prices, on="sku", how="left", validate="many_to_one")
except pd.errors.MergeError:
    print("rejected: sku is not unique in prices")
# rejected: sku is not unique in prices

fixed = prices.drop_duplicates(subset="sku", keep="last")
checked = orders.merge(fixed, on="sku", how="outer", validate="many_to_one", indicator=True)
print(checked.sort_values("sku").to_string(index=False))
#  order_id sku  price     _merge
#       NaN cap    5.0 right_only
#       3.0 hat    NaN  left_only
#       2.0 mug    9.0       both
#       1.0 pen    2.0       both
```

`_merge` shows `left_only` (an order with no price: a problem) and `right_only` (a price nobody ordered: usually fine). To stack tables with the **same columns**, use `pd.concat`, not `merge`.

## 8. Copy-on-write and files that do not fit

In pandas 3, a selection behaves like a copy whenever you write to it (**copy-on-write**): changing a filtered result never changes the original. To change the original, assign through `.loc` on the original itself:

```python
stock = pd.DataFrame({"item": ["pen", "mug"], "count": [0, 5]})
subset = stock[stock["count"] == 0]
subset.loc[:, "count"] = 100
print(stock["count"].tolist(), subset["count"].tolist())
# [0, 5] [100]
stock.loc[stock["count"] == 0, "count"] = 100
print(stock["count"].tolist())
# [100, 5]
```

On pandas 2 without copy-on-write enabled, the same kind of code could raise `SettingWithCopyWarning`; `.loc` on the original is right in both.

This is different from NumPy, where a basic slice is a view and writing to it **does** change the source.

For a file bigger than memory, `chunksize` yields it in pieces. Keep only a small running summary:

```python
big_file = io.StringIO("region,amount\n" + "".join(f"{'NS'[i % 2]},{i}\n" for i in range(10_000)))
totals = pd.Series(dtype="int64")
chunks = 0
for chunk in pd.read_csv(big_file, chunksize=3_000):
    totals = totals.add(chunk.groupby("region")["amount"].sum(), fill_value=0)
    chunks += 1
print(chunks, {region: int(v) for region, v in totals.sort_index().items()})
# 4 {'N': 24995000, 'S': 25000000}
```

Sums and counts combine across chunks. A mean does not: keep the sum and the count, then divide at the end. A median cannot be combined this way at all.

## 9. What changes in real systems

- Cleaning is **code in version control**, never hand edits to the source file, so it can be run again.
- Rejected rows go to a file or table somebody actually reads, with a reason.
- Columns and types are **checked on arrival** (a small set of `assert`s, or a schema library), because upstream formats change without warning.
- Columnar files such as Parquet keep types, unlike CSV (they need an extra library).
- For data already in a database, filter and aggregate there first ([database access](../database-access/README.md)).

## 10. Common mistakes

- Using `errors="coerce"` and never counting the new missing values.
- Letting `read_csv` guess: an id such as `007` becomes `7`, and the text `NA` (perhaps a country code) becomes missing.
- Calling `drop_duplicates()` when two identical rows are two real events.
- Merging without `validate`, then summing a column whose rows were silently doubled.
- Using `shift` or `rolling` on unsorted data, or across group boundaries.
- Averaging chunk means instead of combining sums and counts.

## 11. Two real-world examples

**Example 1: The doubled revenue.** A monthly report suddenly showed far higher sales for one product. A price table had gained a second row for that product (old and new price), so the merge duplicated every matching order. Adding `validate="many_to_one"` turned a wrong number into an immediate error.

**Example 2: The vanishing leading zeros.** A mailing list export lost the leading zeros of postal codes because the column was read as numbers. Reading that column with `dtype=str` fixed it, and a check that every code has the expected length now guards the step.

## 12. Practice

1. Convert `pd.Series([" 12", "7 ", "seven", ""])` to numbers and report the original strings that failed.
2. Keep the latest row per `user` in `pd.DataFrame({"user": ["a", "b", "a"], "day": [1, 2, 3], "plan": ["free", "pro", "pro"]})`.
3. Turn `pd.DataFrame({"id": [1, 2], "q1": [5, 6], "q2": [7, 8]})` into long form and compute the total per quarter.
4. For `pd.DataFrame({"team": list("xxyy"), "pts": [3, 9, 5, 5]})`, add each row's difference from its team mean without a loop.
5. Find the customers with no orders: `people = pd.DataFrame({"name": ["Ana", "Bo", "Cy"]})`, `bought = pd.DataFrame({"name": ["Bo", "Bo"]})`.
6. Read `"code,qty\n007,2\nNA,5\n"` so that both codes survive as text.

<details>
<summary>Solutions</summary>

1. ```python
   text = pd.Series([" 12", "7 ", "seven", ""])
   numbers = pd.to_numeric(text.str.strip(), errors="coerce")
   print(numbers.dropna().tolist(), text[numbers.isna()].tolist())
   # [12.0, 7.0] ['seven', '']
   ```
2. ```python
   logins = pd.DataFrame({"user": ["a", "b", "a"], "day": [1, 2, 3], "plan": ["free", "pro", "pro"]})
   latest = logins.sort_values("day").drop_duplicates(subset="user", keep="last")
   print(latest.sort_values("user").to_string(index=False))
   # user  day plan
   #    a    3  pro
   #    b    2  pro
   ```
3. ```python
   q = pd.DataFrame({"id": [1, 2], "q1": [5, 6], "q2": [7, 8]})
   print(q.melt(id_vars="id", var_name="quarter").groupby("quarter")["value"].sum().to_dict())
   # {'q1': 11, 'q2': 15}
   ```
4. ```python
   teams = pd.DataFrame({"team": list("xxyy"), "pts": [3, 9, 5, 5]})
   teams["diff"] = teams["pts"] - teams.groupby("team")["pts"].transform("mean")
   print(teams["diff"].tolist())
   # [-3.0, 3.0, 0.0, 0.0]
   ```
5. ```python
   people = pd.DataFrame({"name": ["Ana", "Bo", "Cy"]})
   bought = pd.DataFrame({"name": ["Bo", "Bo"]})
   print(people[~people["name"].isin(bought["name"])]["name"].tolist())
   # ['Ana', 'Cy']
   ```
   `isin` avoids the duplicate rows that a merge on Bo's two orders would create.
6. ```python
   codes = pd.read_csv(io.StringIO("code,qty\n007,2\nNA,5\n"), dtype={"code": str}, keep_default_na=False)
   print(codes["code"].tolist())
   # ['007', 'NA']
   ```

</details>

## 13. Check yourself

1. Why load a messy file as text first?
2. What is the risk of `errors="coerce"`, and how do you manage it?
3. When is the `category` type worth using?
4. What is the difference between wide and long data?
5. How does `transform` differ from `agg`?
6. What do `validate` and `indicator` do in `merge`?
7. Which summaries can be combined across chunks?

<details>
<summary>Answers</summary>

1. So that nothing is converted by guesswork; you choose each conversion and can show the original text of failures.
2. Bad values silently become missing; count them and inspect or set aside those rows.
3. For columns with few distinct values repeated many times, or with a meaningful order.
4. Wide has a column per variable value such as a month; long has one row per observation.
5. `agg` returns one row per group; `transform` returns a value for every original row.
6. `validate` raises if keys are not unique as claimed; `indicator` adds a column saying which side each row came from.
7. Sums, counts, minimums and maximums; a mean needs sum and count, and a median cannot be combined exactly.

</details>

[Back to Modern Python](../README.md)
