# SQL window functions cheat sheet

A window function calculates across a set of rows related to the current row, without collapsing them like `GROUP BY` does.

```sql
function(...) OVER (
  PARTITION BY group_columns   -- restart for each group (optional)
  ORDER BY sort_columns        -- order within the group
  ROWS BETWEEN ... AND ...     -- which rows count (optional frame)
)
```

## Ranking

| Function | Ties | Example for 61, 63, 63, 65 |
| --- | --- | --- |
| `ROW_NUMBER()` | Always unique | 1, 2, 3, 4 |
| `RANK()` | Shared, then skips | 1, 2, 2, 4 |
| `DENSE_RANK()` | Shared, no gaps | 1, 2, 2, 3 |
| `NTILE(4)` | Splits rows into 4 buckets | 1, 2, 3, 4 |

Make `ROW_NUMBER` repeatable by ending the `ORDER BY` with a unique column.

## Latest row per group

```sql
SELECT *
FROM (
  SELECT *, ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY updated_at DESC, id DESC) AS n
  FROM customers
) t
WHERE n = 1;
-- Snowflake, BigQuery, DuckDB, Databricks: QUALIFY ROW_NUMBER() OVER (...) = 1
```

## Running totals and moving averages

```sql
SUM(amount) OVER (PARTITION BY account ORDER BY day)                                  -- running total
AVG(amount) OVER (ORDER BY day ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)              -- 7-row moving average
SUM(amount) OVER (PARTITION BY account)                                               -- group total on every row
amount / SUM(amount) OVER (PARTITION BY account)                                      -- share of group
```

With an `ORDER BY` and no frame, most databases use `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`, so rows with the same sort value are added together. Use `ROWS` when you mean "this many rows".

## Looking at neighbours

```sql
LAG(amount) OVER (PARTITION BY account ORDER BY day)        -- previous row's value
LEAD(amount, 1, 0) OVER (PARTITION BY account ORDER BY day) -- next row's value, 0 if none
FIRST_VALUE(price) OVER (PARTITION BY sku ORDER BY day)
amount - LAG(amount) OVER (ORDER BY month)                  -- change since last period
```

## Gaps and islands (consecutive runs)

```sql
-- Group consecutive login days per user: day minus row number is constant within a run.
SELECT user_id, MIN(day) AS run_start, MAX(day) AS run_end, COUNT(*) AS days
FROM (
  SELECT user_id, day,
         day - CAST(ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY day) AS INTEGER) AS grp
  FROM logins
) t
GROUP BY user_id, grp;
```

## Rules to remember

- Window functions run after `WHERE`, `GROUP BY` and `HAVING`: filter on them in an outer query or with `QUALIFY`.
- `PARTITION BY` restarts the calculation; without it, the window is the whole result.
- `COUNT(*) OVER ()` gives the total row count on every row.

---

Longer explanation: [ROW_NUMBER vs RANK vs DENSE_RANK](https://midwestdataguy.com/articles/row-number-vs-rank-vs-dense-rank) · Practise it: [Window Functions](https://midwestdataguy.com/course/sql/window-functions) on Midwest Data Guy
