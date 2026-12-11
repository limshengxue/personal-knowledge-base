2026-12-11

Tags: [[3 - Tags/apache spark|apache spark]]

# Exponential Query Plan Growth

## Core Idea
Repeatedly combining a complex DataFrame with another reference to itself can produce a logical plan with rapidly expanding subtrees. Data volume and plan size are different dimensions of scalability.

## Mechanism
If each iteration embeds two copies of the preceding plan plus a constant number of operators, the conceptual tree size satisfies T(n)=2T(n-1)+c, or O(2^n). A chain that references its predecessor once is O(n) under the same assumptions. Actual Spark representation, optimizer rewrites and reuse may change the observed size; merely assigning a DataFrame to two variables does not inherently cause exponential growth.

## Bounded Reproducer
```python
from pyspark.sql import functions as F

def build(n, cut=False):
    df = spark.range(8).selectExpr('id', 'id as v')
    for i in range(n):
        left, right = df.alias('l'), df.alias('r')
        df = left.join(right, F.col('l.id') == F.col('r.id')).select(
            F.col('l.id').alias('id'),
            (F.col('l.v') + F.col('r.v')).alias('v'))
        if cut and (i + 1) % 2 == 0:
            df = df.localCheckpoint(eager=True)
    return df

# Start small; do not increase n blindly on production clusters.
for cut in (False, True):
    build(4, cut).explain('extended')
```
The join preserves eight rows because IDs are unique, but the uncut logical tree branches repeatedly. Compare plan shape, build time, planning time, execution and checkpoint overhead. This is an illustrative, unexecuted example, not a production benchmark.

## Anonymized Engineering Case
A data pipeline repeatedly reused complex intermediate DataFrames. The driver appeared unresponsive while no stages progressed. Strategic eager local checkpoints reduced accumulated plan complexity and allowed execution to proceed. No proprietary logic or measured timing is reproduced here.

## Prevention
- Materialize at natural iteration boundaries before the plan becomes unmanageable.
- Consider a durable intermediate table if a restart boundary is needed.
- Avoid assuming more executor cores solve driver planning overhead.
- Distinguish repeated subtrees from row explosion caused by non-unique join keys.
- Benchmark checkpoint frequency: too many cuts introduce needless jobs and I/O and limit cross-boundary optimization.

## Related Concepts
- [[Lazy Evaluation and Query Plans]]
- [[Caching, Persistence and Checkpointing]]

# References
- Generalized learning from a user-provided professional presentation (December 2026 ingestion; original internal material intentionally not stored). Examples and broader design guidance are educational synthesis, not company-specific policy.
- https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.DataFrame.explain.html
- https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.DataFrame.localCheckpoint.html
- https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.DataFrame.checkpoint.html
- https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.DataFrame.persist.html
