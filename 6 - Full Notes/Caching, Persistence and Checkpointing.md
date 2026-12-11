2026-12-11

Tags: [[3 - Tags/apache spark|apache spark]]

# Caching, Persistence and Checkpointing

## Core Idea
Caching optimizes repeated computation; checkpointing creates a new lineage boundary. Both can materialize data, but they solve different problems.

| API | Main purpose | Truncates logical plan | Recovery |
|---|---|---|---|
| cache() | Reuse with default storage level | No | Recompute lost partitions from lineage |
| persist(level) | Reuse with selected storage level | No | Recompute lost partitions from lineage |
| checkpoint() | Cut lineage using reliable checkpoint storage | Yes | Read checkpoint files if available |
| localCheckpoint() | Cut lineage using executor-local storage | Yes | Lost blocks may make recovery impossible |

## Mechanism
Caching registers a reusable computation; partitions are populated as actions need them. A cached physical plan can use an in-memory scan, but the original DataFrame logical plan is not replaced with a checkpoint leaf. Persistence lets you select storage levels (memory, disk, serialization, replication where supported). Checkpointing returns a new DataFrame backed by materialized checkpoint data. Eager mode performs the checkpoint immediately; lazy mode defers materialization. Neither reliable checkpointing nor local checkpointing is automatically a reusable business table across sessions.

## Practical Examples
```python
from pyspark import StorageLevel
# Reuse a costly intermediate across consumers
cached = df.persist(StorageLevel.MEMORY_AND_DISK)
cached.count()
# ... use cached ...
cached.unpersist()

# Classic Spark: configure a suitable shared filesystem path first
spark.sparkContext.setCheckpointDir(checkpoint_path)
reliable = df.checkpoint(eager=True)

# Fast local lineage truncation; retain returned DataFrame
local = df.localCheckpoint(eager=True)
```
The example assumes a configured Spark session and checkpoint_path. Spark Connect and managed platforms may require different configuration. Local checkpoints depend on executor storage and are risky under executor removal or failure. Both checkpoint APIs are documented as experimental.

## Choosing a Boundary
- Repeated actions over the same intermediate: cache/persist.
- Growing iterative plan with a recoverable upstream job: consider local checkpoint.
- Need stronger recovery within a job: reliable checkpoint on appropriate shared storage.
- Need cross-job reuse, auditing or restartability: explicitly write and read a durable table or dataset with a defined schema and lifecycle.
- Measure end-to-end time, planning complexity, I/O and recovery implications. Checkpointing can prevent optimizer pushdown across the boundary.

## Related Concepts
- [[Lazy Evaluation and Query Plans]]
- [[Exponential Query Plan Growth]]
- [[Separation of Storage and Compute]]

# References
- Generalized learning from a user-provided professional presentation (December 2026 ingestion; original internal material intentionally not stored). Examples and broader design guidance are educational synthesis, not company-specific policy.
- https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.DataFrame.explain.html
- https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.DataFrame.localCheckpoint.html
- https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.DataFrame.checkpoint.html
- https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.DataFrame.persist.html
