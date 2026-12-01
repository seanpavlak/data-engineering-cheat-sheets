# Spark partitions cheat sheet

A DataFrame is split into **partitions**. One task processes one partition, and each task usually writes at least one file.

## repartition vs coalesce

| | `repartition(n)` | `coalesce(n)` |
| --- | --- | --- |
| Shuffle | Full shuffle | None (merges neighbours) |
| Can increase partitions | Yes | No |
| Partition sizes | Even | Can be uneven |
| By column | `repartition("key")` | No |
| Cost | Network and time | Cheap, but can shrink upstream parallelism |

```python
df.rdd.getNumPartitions()          # how many now
df.repartition(400)                # more or evenly sized partitions
df.repartition("event_date")       # same key together, before a join or partitioned write
df.coalesce(20)                    # fewer partitions, cheaply
```

## Sizing

- Rule of thumb: about **128 MB per partition**. Output size ÷ 128 MB ≈ partitions to write.
- `spark.sql.shuffle.partitions` (default 200) sets partitions after a shuffle; adaptive query execution can coalesce small ones automatically.
- `spark.sql.files.maxPartitionBytes` (default 128 MB) sets how much file goes into one read partition.

## The small files problem

Thousands of tiny files make every later read slow. Fixes:

```python
df.repartition(40).write.mode("overwrite").parquet(path)   # fewer, bigger files
```

```sql
OPTIMIZE events;   -- Delta Lake: compact small files after the fact
```

## Traps

- `coalesce(1)` can run the whole stage before it on one task. If you truly need one file, `repartition(1)` keeps upstream work parallel.
- `partitionBy` on a high-cardinality column (user id, timestamp) creates huge numbers of folders and tiny files.
- Skew: one hot key makes one task far slower than the rest. Look for the straggler in the Spark UI's stage view.

---

Longer explanation: [Repartition vs coalesce in Spark](https://midwestdataguy.com/articles/spark-repartition-vs-coalesce) · Practise it: [Apache Spark](https://midwestdataguy.com/course/engines-and-lakehouse/apache-spark) on Midwest Data Guy
