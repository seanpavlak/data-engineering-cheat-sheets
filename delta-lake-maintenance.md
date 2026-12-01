# Delta Lake maintenance cheat sheet

Every write to a Delta table adds a version to its transaction log. Old versions stay readable while their data files exist.

## History and time travel

```sql
DESCRIBE HISTORY sales;                                  -- versions, operations, who and when
SELECT * FROM sales VERSION AS OF 41;
SELECT * FROM sales TIMESTAMP AS OF '2026-11-30';
RESTORE TABLE sales TO VERSION AS OF 41;                 -- rollback (itself a new version)
```

## VACUUM: delete unreferenced files

```sql
VACUUM sales;                    -- removes files no longer used, older than the retention period
VACUUM sales DRY RUN;            -- list what would be deleted
```

- Default retention: **7 days** (`delta.deletedFileRetentionDuration`).
- After VACUUM, you can't time travel further back than the retention.
- Very short retention is blocked by a safety check; needing to turn it off is a warning sign.

## OPTIMIZE: compact small files

```sql
OPTIMIZE sales;                         -- compact small files into bigger ones
OPTIMIZE sales WHERE sale_date >= '2026-11-01';
```

On Databricks, liquid clustering (`CLUSTER BY`) replaces partitioning and Z-ordering for new tables.

## Retention settings

```sql
ALTER TABLE sales SET TBLPROPERTIES (
  'delta.deletedFileRetentionDuration' = 'interval 14 days',  -- how far back time travel can reach after VACUUM
  'delta.logRetentionDuration'         = 'interval 30 days'   -- how long log entries are kept (default 30 days)
);
```

## Habits

- Schedule `OPTIMIZE` and `VACUUM` (or let the platform's predictive optimization do it).
- Keep retention longer than your longest-running job or stream needs.
- Time travel is an undo button, not a backup: clone or copy important tables elsewhere.
- Erasing personal data? It isn't gone until `VACUUM` removes the old files.

---

Longer explanation: [Delta Lake time travel and VACUUM](https://midwestdataguy.com/articles/delta-lake-time-travel-vacuum) · Practice it: [Delta Lake](https://midwestdataguy.com/course/engines-and-lakehouse/delta-lake) on Midwest Data Guy
