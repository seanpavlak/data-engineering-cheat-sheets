# Idempotent loads cheat sheet

**Idempotent**: running the load twice for the same input leaves the same result as running it once. Retries and backfills then can't duplicate data.

## Pattern 1: delete and insert a slice

```sql
BEGIN;
DELETE FROM fact_orders WHERE order_date = :run_date;
INSERT INTO fact_orders
SELECT * FROM staging_orders WHERE order_date = :run_date;
COMMIT;
```

## Pattern 2: overwrite a partition

```sql
-- Spark SQL / Databricks, dynamic partition overwrite
INSERT OVERWRITE fact_orders PARTITION (order_date)
SELECT * FROM staging_orders WHERE order_date = '2026-11-30';
```

```python
# Delta Lake: replace only the rows matching a condition
(df.write.format("delta").mode("overwrite")
   .option("replaceWhere", "order_date = '2026-11-30'")
   .saveAsTable("fact_orders"))
```

## Pattern 3: merge on a key

```sql
MERGE INTO dim_customer t
USING staging_customer s
  ON t.customer_id = s.customer_id
WHEN MATCHED THEN UPDATE SET *
WHEN NOT MATCHED THEN INSERT *;
```

(`SET *` / `INSERT *` is Databricks and Delta syntax; other databases list the columns.)

## What makes all three work

- The run knows exactly which slice it owns, usually a **logical date** passed in by the orchestrator, never "now".
- Source rows are deduplicated before the write.
- The write is atomic: a failed run leaves the old data, not half the new data.

## Test it

1. Run the load. Record row count and a few totals.
2. Run it again with the same inputs. Everything should match exactly.
3. Run it into an empty target. It should still work.

## Anti-patterns

- `INSERT INTO ... SELECT` with no delete or key: duplicates on every retry.
- `WHERE updated_at > NOW() - INTERVAL 1 DAY`: a rerun tomorrow loads a different slice.
- Appending first and deduplicating "later".

---

Longer explanation: [What is an idempotent data pipeline?](https://midwestdataguy.com/articles/idempotent-data-pipeline) · Practice it: [Pipelines](https://midwestdataguy.com/course/pipelines) on Midwest Data Guy
