# dbt incremental models cheat sheet

An incremental model builds fully the first time, then processes only new or changed rows on later runs.

## Minimal model

```sql
{{ config(materialized='incremental', unique_key='order_id') }}

SELECT order_id, customer_id, amount, updated_at
FROM {{ ref('stg_orders') }}
{% if is_incremental() %}
  -- look back a few days so late rows aren't skipped; unique_key absorbs the overlap
  WHERE updated_at > (SELECT MAX(updated_at) FROM {{ this }}) - INTERVAL 3 DAY
{% endif %}
```

- `is_incremental()`: true when the table exists, the model is incremental, and the run isn't `--full-refresh`.
- `{{ this }}`: the existing table.

## Strategies (`incremental_strategy`)

| Strategy | What it does | Watch out |
| --- | --- | --- |
| `merge` | Update matching keys, insert the rest | Needs `unique_key` |
| `append` | Insert only | Reruns duplicate rows |
| `delete+insert` | Delete matching keys, insert | Two steps |
| `insert_overwrite` | Replace whole partitions | BigQuery, Spark; set `partition_by` |
| `microbatch` | Process in time-based batches | Set `event_time` and `batch_size` |

Availability depends on your adapter.

## Commands

```bash
dbt run -s orders                     # incremental run
dbt run -s orders --full-refresh      # rebuild from scratch
dbt build -s orders+                  # model, its tests, and everything downstream
```

## Common problems

- **Late data**: rows arriving with an old timestamp are skipped. Use a lookback window.
- **New columns**: not added unless `on_schema_change='append_new_columns'` (or `sync_all_columns`).
- **Changed logic**: old rows keep the old logic until a `--full-refresh`.
- **Deletes**: rows deleted at the source stay. Use soft deletes, partition overwrites, or periodic full refreshes.

---

Longer explanation: [How do dbt incremental models work?](https://midwestdataguy.com/articles/dbt-incremental-models) · Practise it: [dbt](https://midwestdataguy.com/course/sql/dbt) on Midwest Data Guy
