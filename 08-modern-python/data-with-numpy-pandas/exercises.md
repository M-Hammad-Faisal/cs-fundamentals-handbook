# Data with NumPy and pandas: Exercises

These problems go with the [Data with NumPy and pandas lesson](README.md). Try each one before opening its solution.

<details>
<summary>Setup code the solutions use (copied from the lessons)</summary>

```python
import numpy as np
import pandas as pd
import io

a = np.array([[1, 2, 3], [4, 5, 6]])
print(a.shape, a.dtype, a.ndim, a.size)          # shape = (rows, columns)
# (2, 3) int64 2 6
print(a * 10)                                    # one expression, applied to every element
# [[10 20 30]
#  [40 50 60]]
print(a + np.array([100, 200, 300]))             # broadcasting: the row is added to EVERY row of a
# [[101 202 303]
#  [104 205 306]]


csv = """date,region,product,units,price
2026-01-03,North,pen,10,1.5
2026-01-03,South,book,2,12.0
2026-01-04,North,book,1,12.0
2026-01-05,East,pen,,1.5
2026-01-05,South,pen,7,1.5
2026-01-06,North,mug,3,4.0
"""
df = pd.read_csv(io.StringIO(csv), parse_dates=["date"])      # use pd.read_csv("file.csv") for a real file
print(df.to_string())
#         date region product  units  price
# 0 2026-01-03  North     pen   10.0    1.5
# 1 2026-01-03  South    book    2.0   12.0
# 2 2026-01-04  North    book    1.0   12.0
# 3 2026-01-05   East     pen    NaN    1.5
# 4 2026-01-05  South     pen    7.0    1.5
# 5 2026-01-06  North     mug    3.0    4.0
print(df["units"].dtype, "(float because one value is missing: NaN)")
# float64 (float because one value is missing: NaN)


df["units"] = df["units"].fillna(0).astype(int)               # decide explicitly how to treat missing data
df["revenue"] = df["units"] * df["price"]                     # a new column from vectorized arithmetic
print(df[["region", "units", "revenue"]].to_string())
#   region  units  revenue
# 0  North     10     15.0
# 1  South      2     24.0
# 2  North      1     12.0
# 3   East      0      0.0
# 4  South      7     10.5
# 5  North      3     12.0
```

</details>

## Problems

1. Without a loop, compute the mean of every column of a `(1000, 5)` array of random numbers and the index of the maximum in each row.
2. Use broadcasting to standardise each column of `a = np.array([[1., 2.], [3., 6.], [5., 10.]])` to mean 0 and standard deviation 1 (subtract the column mean, divide by the column standard deviation).
3. Create two views of the same array and show a change through one appears in the other. How do you prove two arrays share memory? (`np.shares_memory`)
4. On the sales `df`, find the product with the highest total revenue and the region with the highest average units per order.
5. Add a column `weekday` and compute the total revenue for each weekday, listing Monday first.
6. Explain why `df.groupby("region")["revenue"].mean().mean()` can differ from `df["revenue"].mean()`.

<details>
<summary>Solutions</summary>

1. ```python
   rng = np.random.default_rng(0)
   data = rng.random((1000, 5))
   col_means = data.mean(axis=0)
   row_argmax = data.argmax(axis=1)
   print(col_means.shape, row_argmax.shape, bool(0.45 < col_means.min() and col_means.max() < 0.55))
   # (5,) (1000,) True
   ```
2. ```python
   a2 = np.array([[1., 2.], [3., 6.], [5., 10.]])
   z = (a2 - a2.mean(axis=0)) / a2.std(axis=0)       # (3,2) minus (2,) broadcasts across rows
   print(z.round(3).tolist(), z.mean(axis=0).round(6).tolist())
   # [[-1.225, -1.225], [0.0, 0.0], [1.225, 1.225]] [0.0, 0.0]
   ```
3. ```python
   base = np.arange(6)
   v1, v2 = base[:4], base[2:]
   v1[2] = 100
   print(v2[0], np.shares_memory(v1, v2))
   # 100 True
   ```
4. ```python
   print(df.groupby("product")["revenue"].sum().idxmax(), df.groupby("region")["units"].mean().idxmax())
   # book North
   ```
   (Book: 24 + 12 = 36, pen: 25.5. North's average of 4.67 units beats South's 4.5 and East's 0.)
5. ```python
   order = ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday", "Saturday", "Sunday"]
   df["weekday"] = df["date"].dt.day_name()
   print(df.groupby("weekday")["revenue"].sum().reindex(order).dropna().to_string())
   # weekday
   # Monday      10.5
   # Tuesday     12.0
   # Saturday    39.0
   # Sunday      12.0
   ```
6. The mean of group means gives every **group** equal weight, while `df["revenue"].mean()` gives every **row** equal weight. They differ whenever the groups have different sizes (North has three rows and East only one).

</details>

### Cleaning, Reshaping and Combining Data

<details>
<summary>Setup code for these problems (copied from the lesson)</summary>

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
# (6, 5) 5 spellings of city

tidy = raw.copy()
tidy["customer"] = tidy["customer"].str.strip().str.title().replace("", "Unknown")
tidy["city"] = tidy["city"].str.strip().str.title()
# city
# Berlin    1
# London    3
# Paris     2
# ['Ada', 'Bo', 'Bo', 'Cy', 'Dee', 'Unknown']

tidy["amount"] = pd.to_numeric(tidy["amount"].str.replace(r"[$,]", "", regex=True), errors="coerce")
tidy["ordered"] = pd.to_datetime(tidy["ordered"], format="%Y-%m-%d", errors="coerce")
tidy["order_id"] = tidy["order_id"].astype("int64")

failed = tidy["amount"].isna() | tidy["ordered"].isna()
# 1 row failed to convert
# order_id amount    ordered
#      103    n/a 2026-02-30

rejected = raw[failed]
# 1 exact duplicate
clean = tidy[~failed].drop_duplicates().reset_index(drop=True)
assert clean["order_id"].is_unique, "one row per order"
assert (clean["amount"] >= 0).all()
#    order_id customer    city   amount    ordered
# 0       101      Ada  London  1200.50 2026-01-05
# 1       102       Bo  London    80.00 2026-01-07
# 2       104      Dee   Paris    45.25 2026-02-02
# 3       105  Unknown  Berlin     0.00 2026-02-11
# 6 rows in = 4 clean + 1 rejected + 1 duplicate

cities = pd.Series(["London", "Paris", "Berlin"] * 100_000)
as_category = cities.astype("category")
# True
# ['Berlin', 'London', 'Paris'] [1, 2, 0, 1] int8

size = pd.CategoricalDtype(["small", "medium", "large"], ordered=True)
shirts = pd.Series(["large", "small", "medium", "small"], dtype=size)
# ['small', 'small', 'medium', 'large'] large [True, False, True, False]

# float64 Int64
# 4

amounts = clean["amount"].to_numpy()
# ['big', 'big', 'small', 'small']
band = np.select([amounts >= 1000, amounts >= 50, amounts > 0], ["gold", "silver", "bronze"], default="none")
# ['gold', 'silver', 'bronze', 'none']
bins = pd.cut(clean["amount"], bins=[0, 50, 1000, np.inf], labels=["low", "mid", "high"], include_lowest=True)
# ['high', 'mid', 'low', 'low']

wide = pd.DataFrame({"store": ["A", "B"], "jan": [10, 7], "feb": [12, 9], "mar": [11, 15]})
long = wide.melt(id_vars="store", var_name="month", value_name="sales")
# store month  sales
#     A   jan     10
#     B   jan      7
#     A   feb     12
#     B   feb      9
#     A   mar     11
#     B   mar     15
back = long.pivot(index="store", columns="month", values="sales")[["jan", "feb", "mar"]]
# month  jan  feb  mar
# store
# A       10   12   11
# B        7    9   15

dup = pd.concat([long, long.iloc[[0]]])          # store A, jan now appears twice
try:
    dup.pivot(index="store", columns="month", values="sales")
except ValueError as error:
    print("pivot failed:", type(error).__name__)
# pivot failed: ValueError
# [20, 7]

long["store_total"] = long.groupby("store")["sales"].transform("sum")
long["share"] = (long["sales"] / long["store_total"]).round(3)
# store month  sales  store_total  share
#     A   jan     10           33  0.303
#     A   feb     12           33  0.364
#     A   mar     11           33  0.333

days = pd.DataFrame({"day": pd.date_range("2026-03-01", periods=6), "visits": [10, 14, 9, 20, 18, 25]})
days["previous"] = days["visits"].shift(1)
days["change"] = days["visits"].diff()
days["running"] = days["visits"].cumsum()
days["avg3"] = days["visits"].rolling(3).mean().round(2)
#        day  visits  previous  change  running  avg3
# 2026-03-01      10       NaN     NaN       10   NaN
# 2026-03-02      14      10.0     4.0       24   NaN
# 2026-03-03       9      14.0    -5.0       33 11.00
# 2026-03-04      20       9.0    11.0       53 14.33
# 2026-03-05      18      20.0    -2.0       71 15.67
# 2026-03-06      25      18.0     7.0       96 21.00

orders = pd.DataFrame({"order_id": [1, 2, 3], "sku": ["pen", "mug", "hat"]})
prices = pd.DataFrame({"sku": ["pen", "mug", "mug", "cap"], "price": [2, 8, 9, 5]})   # "mug" listed twice

# 4 rows from 3 orders
try:
    orders.merge(prices, on="sku", how="left", validate="many_to_one")
except pd.errors.MergeError:
    print("rejected: sku is not unique in prices")
# rejected: sku is not unique in prices

fixed = prices.drop_duplicates(subset="sku", keep="last")
checked = orders.merge(fixed, on="sku", how="outer", validate="many_to_one", indicator=True)
#  order_id sku  price     _merge
#       NaN cap    5.0 right_only
#       3.0 hat    NaN  left_only
#       2.0 mug    9.0       both
#       1.0 pen    2.0       both

stock = pd.DataFrame({"item": ["pen", "mug"], "count": [0, 5]})
subset = stock[stock["count"] == 0]
subset.loc[:, "count"] = 100
# [0, 5] [100]
stock.loc[stock["count"] == 0, "count"] = 100
# [100, 5]

big_file = io.StringIO("region,amount\n" + "".join(f"{'NS'[i % 2]},{i}\n" for i in range(10_000)))
totals = pd.Series(dtype="int64")
chunks = 0
for chunk in pd.read_csv(big_file, chunksize=3_000):
    totals = totals.add(chunk.groupby("region")["amount"].sum(), fill_value=0)
    chunks += 1
# 4 {'N': 24995000, 'S': 25000000}
```

</details>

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

[Lesson](README.md) · [Summary](summary.md)

<!-- go-deeper -->
**Go deeper (detailed step-by-step lessons):** [NumPy and pandas Essentials](01-numpy-and-pandas-essentials.md) · [Cleaning, Reshaping and Combining Data](02-cleaning-reshaping-and-combining-data.md)
