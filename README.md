# Data engineering cheat sheets

Short, practical references for the patterns data engineers use every week. Free to use and share (CC BY 4.0).

Made by [Midwest Data Guy](https://midwestdataguy.com), where you practise each of these hands-on, with real SQL, Python, Spark and dbt running in your browser.

| Cheat sheet | What's in it |
| --- | --- |
| [SQL window functions](sql-window-functions.md) | `ROW_NUMBER`, `RANK`, `DENSE_RANK`, running totals, `LAG`/`LEAD`, frames |
| [Deduplicating in SQL](sql-deduplication.md) | Keep the latest row per key, `QUALIFY`, `DISTINCT ON`, finding duplicates |
| [Idempotent loads](idempotent-loads.md) | Delete and insert, partition overwrite, `MERGE`, and how to test a rerun |
| [Spark partitions](spark-partitions.md) | `repartition` vs `coalesce`, partition sizing, the small files problem |
| [dbt incremental models](dbt-incremental.md) | `is_incremental()`, `unique_key`, strategies, late data, full refresh |
| [Delta Lake maintenance](delta-lake-maintenance.md) | Time travel, `RESTORE`, `VACUUM`, `OPTIMIZE`, retention settings |

## More

- [Articles](https://midwestdataguy.com/articles): longer explanations of each topic, with FAQs.
- [The course, section by section](https://midwestdataguy.com/course): everything from your first query to getting hired.
- [Certification guides](https://midwestdataguy.com/certifications): what's on the Databricks, AWS, Snowflake, dbt, Microsoft and Google Cloud data exams.

Found a mistake? Open an issue or a pull request.
