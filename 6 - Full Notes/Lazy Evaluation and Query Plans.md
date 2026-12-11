2026-12-11

Tags: [[3 - Tags/apache spark|apache spark]]

# Lazy Evaluation and Query Plans

## Core Idea
A Spark DataFrame is a distributed computation description, not a locally materialized Python collection. Most transformations construct a plan; actions request results. Planning itself can consume significant driver CPU and memory before tasks appear.

## How It Works
```text
DataFrame API / SQL
  -> logical plan (relations, projections, predicates)
  -> analysis (resolve names and types)
  -> logical optimization (Catalyst rules)
  -> physical planning (join and scan strategies)
  -> execution (jobs, stages, tasks)
```
This is a conceptual sequence: some analysis may happen during API calls, and adaptive query execution can revise physical decisions at runtime. The driver coordinates planning and scheduling; executors process partitions. Shuffles exchange data between partitions and often create stage boundaries.

## Example
```python
from pyspark.sql import functions as F
base = spark.range(1000)
result = base.filter(F.col('id') > 100).groupBy((F.col('id') % 10).alias('bucket')).count()
result.explain('extended')
result.collect()  # small aggregated result
```
The explain output exposes parsed, analyzed, optimized and physical plans. An explain call itself may be expensive on a huge plan. A filter can be pushed down when the source supports it; a groupBy can introduce an exchange. The optimizer can eliminate redundant operations but does not guarantee all plans remain small.

## Practical Diagnostics
- Time DataFrame construction, planning and action execution separately on a bounded workload.
- Use the Spark UI SQL/jobs/stages pages and driver metrics to distinguish planning from task execution.
- Inspect scans, exchanges, join choices and repeated subtrees.
- No active stages is a clue, not proof: scheduling, external I/O or driver GC can also cause delays.

## Related Concepts
- [[Exponential Query Plan Growth]]
- [[Caching, Persistence and Checkpointing]]
- [[Separation of Storage and Compute]]

# References
- Generalized learning from a user-provided professional presentation (December 2026 ingestion; original internal material intentionally not stored). Examples and broader design guidance are educational synthesis, not company-specific policy.
- https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.DataFrame.explain.html
- https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.DataFrame.localCheckpoint.html
- https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.DataFrame.checkpoint.html
- https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.DataFrame.persist.html
