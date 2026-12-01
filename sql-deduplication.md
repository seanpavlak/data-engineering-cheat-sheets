# Deduplicating in SQL cheat sheet

Decide two things first: the **key** (what makes rows the same entity) and the **winner** (which copy to keep).

## Find duplicates

```sql
SELECT customer_id, COUNT(*) AS copies
FROM customers_raw
GROUP BY customer_id
HAVING COUNT(*) > 1
ORDER BY copies DESC;
```

## Keep the latest row per key (works everywhere)

```sql
WITH ranked AS (
  SELECT *,
         ROW_NUMBER() OVER (PARTITION BY customer_id
                            ORDER BY updated_at DESC, ingested_at DESC) AS n
  FROM customers_raw
)
SELECT * FROM ranked WHERE n = 1;
```

## Shorter, where supported

```sql
-- QUALIFY: Snowflake, BigQuery, DuckDB, Databricks
SELECT * FROM customers_raw
QUALIFY ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY updated_at DESC) = 1;

-- DISTINCT ON: Postgres (ORDER BY must start with the DISTINCT ON columns)
SELECT DISTINCT ON (customer_id) *
FROM customers_raw
ORDER BY customer_id, updated_at DESC;
```

## Exact copies only

```sql
SELECT DISTINCT * FROM events;   -- only removes rows identical in every column
```

Real duplicates usually differ somewhere (a load time, a file name), so `DISTINCT` alone rarely fixes them.

## Checks before and after

- Count rows and distinct keys before; after, they should be equal.
- Sort by a tiebreaker, so the same row wins on every run.
- Deleting in place? Back up or work on a copy, and count the rows you'll delete first.

---

Longer explanation: [Remove duplicates and keep the latest](https://midwestdataguy.com/articles/sql-remove-duplicates-keep-latest) · Practice it: [Messy Data](https://midwestdataguy.com/course/sql/messy-data) on Midwest Data Guy
