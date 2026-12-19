# Databricks ML vs Non-ML Compute - Spark Classic and Spark Connect

Related: [[Azure Databricks Compute Families]]

## Mental model

A common observation: a non-ML Databricks notebook uses Spark Connect, while an ML notebook has direct access to Spark's lower-level APIs. The observation is valid for a common compute configuration, but **ML libraries do not unlock Spark internals; the access mode and client architecture determine which APIs are available.**

Remember three independent dimensions:

| Dimension | Question | Examples |
| --- | --- | --- |
| Runtime | What software is installed? | Databricks Runtime, Databricks Runtime ML |
| Access mode | Who can run code, and how is it isolated? | Standard (formerly Shared), Dedicated (formerly Single User) |
| Spark client | How does the application interact with the driver? | Spark Classic (Py4J in PySpark), Spark Connect (gRPC) |

Compute management (classic jobs/all-purpose versus serverless) and node hardware (CPU, memory, GPU) are further dimensions. Do not confuse **classic compute** (a Databricks infrastructure category) with **Spark Classic** (an application architecture).

### Why the two configurations often differ

On Azure Databricks, selecting an ML runtime defaults to Dedicated access mode. Recent non-ML runtimes with Auto access mode generally select Standard; exceptions include GPU instances and older runtimes. Standard Python notebooks use Spark Connect from DBR 14.3 onward; Scala notebooks use it from DBR 13.3 onward.

| Typical configuration | Runtime | Access mode | Notebook Spark interface |
| --- | --- | --- | --- |
| Non-ML, Auto, recent DBR | Non-ML DBR | Standard | Connect |
| ML, Auto | DBR ML | Dedicated | Classic |
| Non-ML, explicitly Dedicated | Non-ML DBR | Dedicated | Classic |
| Serverless notebook | Managed environment | Managed isolation | Connect |
| External Databricks Connect application targeting compatible Dedicated compute | Runtime on remote cluster | Dedicated | Connect (external client) |

These are usual configurations, not a universal classifier. Check the actual compute policy, runtime, access mode and session. A Dedicated cluster can still be targeted through Connect. ML workloads can also run on Standard compute using supported APIs and installable libraries, without the ML runtime.

## Architecture

### Spark Classic: application coupled to the Spark driver

```mermaid
flowchart TD
    P["Python application / notebook process"] -->|Py4J| J["Spark driver JVM"]
    subgraph DRIVER["Driver-side Spark application"]
      J --> SS["SparkSession / SparkContext"]
      SS --> C["Catalyst: analyze and optimize"]
      SS --> S["Scheduler / RDD APIs"]
      C --> S
    end
    S --> E1["Executor 1"]
    S --> E2["Executor 2"]
    E1 --> W1["Python workers if needed"]
    E2 --> W2["Python workers if needed"]
```

In classic PySpark, Python interacts with Java/Scala Spark objects through Py4J. The Python process and JVM are distinct processes, normally together on the driver side in an attached classic notebook. A Python DataFrame wraps a JVM DataFrame object. The driver is the coordinator, not the worker processing all the data.

- `SparkSession`: high-level structured-data interface.
- `SparkContext`: core Spark application context, used for RDDs and other application-level mechanisms.
- `df._jdf`, `spark._jvm`, `sc._jsc`: private Py4J handles to JVM-side objects; powerful but not stable public APIs.
- Catalyst turns structured queries into executable plans. The driver schedules stages/tasks on executors; Python workers run Python UDFs where needed.

### Spark Connect: application separated from the Spark driver

```mermaid
flowchart TD
    P["Python notebook or external client"] --> LP["Build unresolved logical plan"]
    LP -->|Protocol Buffers over gRPC| SC["Spark Connect server on driver"]
    subgraph DRIVER["Server-side Spark application"]
      SC --> C["Resolve schema and names"]
      C --> O["Catalyst optimize / physical planning"]
      O --> S["Spark scheduler"]
    end
    S --> E1["Executor 1"]
    S --> E2["Executor 2"]
    E1 --> R["Server returns query results"]
    E2 --> R
    R -->|Arrow record batches over gRPC| P
```

Connect, introduced in Spark 3.4, is an RPC protocol. The client can be an isolated notebook REPL or a remote application. It builds a structured description of the work, encodes it in Protobuf and sends it to the server through gRPC as needed. The driver resolves and executes the plan using Spark's existing optimizer and scheduler. Tabular results are sent back in streamed Arrow batches. A large `collect()` or `toPandas()` can still exhaust client memory.

The client is not given arbitrary access to the server JVM. It can use only APIs that have a supported client implementation and corresponding server operations. RDDs, for example, involve lower-level application and execution concepts that are not exposed as the original RDD interface through Spark Connect.

**Analogy:** Spark Classic is like an application calling objects in the database engine via a local bridge; Spark Connect is like a database client submitting query requests. Both use the actual engine; one exposes a much narrower boundary. This does not imply that classic Spark is single-node or that Connect sends all data over the network.

## Capability comparison

| Feature | Spark Classic on Dedicated notebook | Spark Connect / recent Standard notebook |
| --- | --- | --- |
| SQL, DataFrame, Column, built-in functions | Yes | Yes, check API support |
| Joins, aggregations, windows, repartition | Yes | Yes |
| Catalyst, AQE, distributed Spark execution | Yes | Yes (server side) |
| `df.explain()` | Yes | Yes; analysis request to server |
| RDDs: `df.rdd`, `sc.parallelize` | Yes, subject to policy | No original RDD API |
| Native SparkContext APIs | Yes, subject to policy | Not exposed by upstream Connect; Databricks may provide limited compatibility interfaces |
| Py4J private JVM access: `_jdf`, `_jvm`, `_jsc` | Typically accessible | No arbitrary JVM access |
| Application-level broadcast variables / accumulators | Classic SparkContext APIs available | Original SparkContext APIs unavailable; use supported alternatives |
| SQL broadcast join hint | Yes | Yes, distinct from an application broadcast variable |
| Python UDFs, `mapInPandas`, `applyInPandas` | Yes | Supported, with runtime and dependency constraints |
| Spark ML | Yes | Increasing support; Databricks Standard documents Spark ML from DBR 17.0; verify estimator and version |
| Spark configuration | More control, still policy- and startup-dependent | Supported settings only; additional standard access restrictions |
| User-provided JVM dependencies, listeners and extensions | Broader support, subject to configuration | Restricted or version-specific; verify individual support |
| GPU/distributed ML and prebuilt DBR ML | Dedicated ML/GPU configuration appropriate | DBR ML and GPU compute not supported on Standard |
| Checkpointing DataFrames | Supported with prerequisites | Upstream `localCheckpoint()` / `checkpoint()` support starts in Spark 4.0; verify platform support |

Do not use the presence of the `sc` variable as conclusive evidence. Azure Databricks documents some Python SparkContext compatibility from DBR 14.0 but still expressly excludes RDD APIs on Standard. Upstream Connect itself does not expose the classic SparkContext interface.

### Why Databricks uses this boundary

Standard compute is intended for sharing infrastructure among independently authorized users. Databricks Lakeguard isolates user code from underlying Spark resources and applies platform governance. Giving arbitrary access to driver JVM internals, cluster-wide resources or unrestricted configuration would be incompatible with that isolation model.

Dedicated compute assigns a compute resource to one authorized user or group rather than providing the same multi-user execution model. That enables a broader programming surface. Dedicated is not a permission bypass: Unity Catalog permissions, workspace controls, cluster policies and supported platform features still apply. Spark Connect as an open-source transport is not itself the full security model; authentication, authorization and process isolation must also be provided by the platform.

## Access control: shared compute is not shared identity

**The important distinction is not how many people can use a cluster. It is whether the platform can safely enforce different identities inside the same compute environment.**

Separate three authorization questions:

| Layer | What it controls | Example |
| --- | --- | --- |
| Compute ACL / assignment | Who may use the compute resource? | `CAN ATTACH TO`, plus the Dedicated assigned-principal restriction |
| Execution identity | Whose permissions authorize a workload? | Notebook user, job Run as identity, or Dedicated assigned principal |
| Unity Catalog | Which data and operations may that identity access? | `USE CATALOG`, `USE SCHEMA`, `SELECT`, `MODIFY`, row filters and column masks |

Compute permission alone never grants table permission. Job permission to start a run likewise does not make the triggering user the execution identity.

### Standard: isolate workloads inside a shared cluster

Lakeguard separates untrusted application code from the trusted Spark engine and from other users:

- Client code runs in isolated container environments, rather than sharing direct access to the driver's JVM or classpath.
- Spark Connect limits client-driver communication to supported requests over gRPC. A client can submit DataFrame plans but cannot manipulate arbitrary server-side JVM objects.
- User-defined code on executors is also sandboxed, including restrictions on network egress. Merely isolating the notebook client would not be enough if a UDF could access the host environment.
- The engine enforces Unity Catalog permissions and fine-grained data policies for the effective execution identity before exposing permitted results.

```mermaid
flowchart TD
    A["User A client sandbox"] -->|"Authenticated requests"| S["Trusted Spark engine / Unity Catalog enforcement"]
    B["User B client sandbox"] -->|"Authenticated requests"| S
    S --> E["Spark executors"]
    E --- U["Isolated UDF execution"]
    S -->|"A-authorized results"| A
    S -->|"B-authorized results"| B
```

This is logical/process isolation, not a separate physical cluster per user. Spark Connect helps define the API boundary; Lakeguard provides additional security enforcement. The protocol itself is not the entire access-control mechanism.

### Dedicated: one assigned principal is the compute trust boundary

Classic Spark gives code greater access to shared JVM-side state and host resources. A group member with broader personal table permissions could otherwise bring sensitive data into an environment shared with a member lacking those permissions. Enforcing separate personal permissions at query submission would not sufficiently protect the data after retrieval.

Dedicated compute instead restricts the cluster to an assigned principal:

- **Individual assignment:** the allowed user's identity governs the workload.
- **Group assignment:** authorized group members or users allowed to assume the group can share the cluster. Workloads use the assigned group's permissions for cluster-side operations. The user's personal grants do not augment those permissions. This resembles assuming a role rather than pooling everyone’s individual privileges.
- Group compute requires compatible Unity Catalog configuration and DBR 15.4 or later; users must meet both compute attachment and group membership/assumption requirements. Merely granting a compute ACL does not change its assigned identity.
- Workspace/notebook-context actions can have different permission checks (e.g. `%run` versus cluster-side `dbutils.notebook.run()`).

```mermaid
flowchart TD
    A["Authorized member A"] --> G["Assume assigned group role"]
    B["Authorized member B"] --> G
    G --> C["Dedicated compute: shared Spark Classic environment"]
    C --> U["Unity Catalog evaluates group permissions"]
```

This makes broader Spark APIs possible within the assigned trust boundary. Dedicated still enforces data and workspace permissions; the mode is not a way to bypass authorization.

### Worked example: same cluster, different execution identity

Assume these grants and that all required catalog/schema permissions are satisfied:

| Principal | `sales.quantity` table | `sales.revenue` table |
| --- | --- | --- |
| Analyst A | SELECT | SELECT |
| Analyst B | SELECT | None |
| Analytics group | SELECT | None |

| Scenario | Effective data-access identity | Can read revenue? |
| --- | --- | --- |
| A's notebook on Standard | Analyst A | Yes |
| B's notebook on Standard | Analyst B | No |
| Standard Spark job, Run as A | Analyst A | Yes |
| Same Standard Spark job, Run as B | Analyst B | No |
| A's notebook on Dedicated assigned to Analytics group | Analytics group | No |
| B's notebook on the same Dedicated group cluster | Analytics group | No |
| Job configured to run as Analytics group on its group cluster | Analytics group | No |

If the Analytics group is granted revenue access, both authorized members using its Dedicated cluster can read revenue under the group identity. Granting access only to A has no such effect.

### Job Run as versus who starts the job

- The job ACL controls who can view, trigger, or change a job; the **Run as** setting governs its ordinary Spark/notebook task execution privileges on Standard compute.
- If A clicks Run Now but Run as is B, the job checks B's grants. Changing the initiator does not elevate data access.
- Production jobs generally use a least-privilege service principal for a stable identity independent of staff changes. Users with authority to modify job code must be trusted to run code as that configured identity.
- Where group Run as is available, set it to the assigned group for group Dedicated compute. In the documented group-job behavior, a task using Dedicated compute assigned to another principal executes as that compute's assigned principal instead. Do not conflate the job-level configuration and task compute identity.
- SQL query/alert tasks have their own sharing-mode nuances: an asset set to run as its owner can use that owner's identity rather than the job Run as. Check task type and asset settings.

To confirm the active session principal, use the following in a compatible SQL/notebook session:

```sql
SELECT session_user();
```

On group Dedicated compute the result identifies the group. For debugging, also inspect the job Run as, task assignment and Unity Catalog grants.

### Row filters and column masks: why Dedicated may require serverless

Table-level SELECT permission and fine-grained access control (FGAC) are different. For example, a principal can be allowed to read a table while seeing only authorized regions or masked values.

- **Standard:** the isolated engine can enforce filtering and masking within the compute environment without exposing raw values to user code.
- **Dedicated:** since Classic code can access more of the machine/engine, loading unfiltered data there before applying a mask would undermine the protection. Databricks delegates the required FGAC query to Lakeguard-isolated serverless compute and returns only the authorized result to Dedicated through temporary internal cloud storage (Cloud Fetch).

```mermaid
flowchart LR
    D["Dedicated query"] --> S["Isolated serverless filtering"]
    T["Protected Unity Catalog table"] --> S
    S -->|"Authorized rows / masked values only"| D
```

For supported FGAC reads on Dedicated, DBR 15.4 LTS or later and workspace serverless enablement are required; write support begins with DBR 16.3 for supported operations. ABAC and some other features have additional version and compute requirements. Standard does not require the same dedicated-to-serverless delegation for native enforcement.

This explains a migration symptom: a protected table may be readable on Standard but unavailable on Dedicated even at a modern DBR if the required governance or serverless capability is missing. An approved pre-filtered/prepared Delta table can be a legitimate alternative when the platform team explicitly authorizes its contents and grants; never materialize unmasked data merely to evade a policy. Confirm the actual workspace configuration, table policy and error before diagnosing the cause. Serverless filtering can also incur additional usage cost.

**Mental model:** Standard shares hardware while isolating principals; Dedicated assigns a broader execution environment to one trusted principal. Unity Catalog remains the authority for data access in both.

## Practical coding examples

### 1. RDD operation versus DataFrame operation

```python
from pyspark.sql import functions as F

df = spark.range(10)

# Classic only: Python RDD transformations and action.
classic_result = df.rdd.map(lambda row: row.id * 2).sum()

# Structured version: works with Classic and supported Connect.
portable_result = (
    df.select((F.col("id") * 2).alias("value"))
      .agg(F.sum("value").alias("total"))
      .first()["total"]
)
# Both produce 90 for IDs 0 through 9.
```

Prefer structured expressions even on Dedicated when practical: the optimizer can understand the multiplication and aggregation; the Python RDD lambda is opaque to Catalyst.

### 2. Partition-level operations and Python libraries

For custom Python logic, prefer vectorized/partition-batch APIs over falling back to raw RDDs. Check DBR support for the required API, install dependencies in the supported environment, and avoid accidentally capturing non-serializable client objects.

```python
from typing import Iterator
import pandas as pd

def double_ids(iterator: Iterator[pd.DataFrame]) -> Iterator[pd.DataFrame]:
    for batch in iterator:
        yield batch.assign(doubled=batch["id"] * 2)

result = spark.range(10).mapInPandas(
    double_ids, schema="id long, doubled long"
)
```

A trivial arithmetic transformation should actually use native Spark expressions, as in Example 1. For model inference or custom numerical logic, a batched Pandas API can be useful. Arrow batches are not a guarantee of one batch per partition.

### 3. Debugging query plans and partitions

```python
# Public, portable query-plan interface:
df.explain("extended")
df.explain("formatted")

# Classic-only/private JVM implementation detail:
# df._jdf.queryExecution().executedPlan().toString()

# Portable view of non-empty partition distribution:
(
    df.groupBy(F.spark_partition_id().alias("partition_id"))
      .count()
      .orderBy("partition_id")
      .show()
)
```

Partition counts from the above aggregation represent partitions observed by the expression, not a perfect substitute for `df.rdd.getNumPartitions()` (empty partitions are absent and physical plans can change with AQE). Use the Spark UI and query profile where available.

## Subtle behavioral differences during migration

Both systems delay distributed computation for DataFrame transformations, but they differ in **when the logical plan is analyzed**.

| Operation | Classic | Connect |
| --- | --- | --- |
| `df.filter(...)`, `select(...)` | Analysis generally happens during plan construction; execution deferred | Client builds unresolved plan; analysis and execution deferred |
| `df.schema`, `df.columns` | Schema generally available from resolved plan locally on the driver side | May require a server analysis RPC; schema cached for that DataFrame |
| `df.show()`, `collect()`, `count()` | Triggers computation | Sends plan/execute request and triggers computation |
| UDF closure and session state | Often captured earlier | Some references/serialization resolved later |
| Temporary view references | Plan typically resolved when DataFrame is constructed | Name may resolve against current server session state later |

Example: invalid column.

```python
df = spark.range(10).filter("unknown_column > 0")

# Classic: error may already have been raised above.
# Connect: error may be raised only when analysis is requested.
df.printSchema()
# Or df.show()
```

Example: a reused temporary view name can accidentally change a previously constructed Connect DataFrame.

```python
spark.range(10).createOrReplaceTempView("demo_view")
old_df = spark.table("demo_view")
spark.range(100).createOrReplaceTempView("demo_view")

# In the documented Classic behavior, old_df retains its earlier plan.
# Connect can resolve the name against the replacement view at execution.
print(old_df.count())
```

Use unique view names, avoid changing referenced session state mid-pipeline, validate schemas at meaningful boundaries, and avoid repeatedly querying schemas of newly constructed DataFrames inside hot loops. Do not assume every error will appear on the transformation that introduced it.

## Logical-plan explosion and checkpointing

Repeated joins/unions/self-references in iterative DataFrame pipelines can cause the logical-plan tree to grow rapidly even when the row count is small. This creates analysis/optimization overhead on the driver; with Connect, large serialized plans and analysis RPCs can add overhead too. Changing runtime alone is not a reliable fix.

```python
# At a deliberate boundary in an iterative transformation pipeline:
df = df.localCheckpoint(eager=True)
```

- In Spark Classic, local checkpointing truncates the logical lineage and uses executor-side caching storage. It is experimental and not durable if those blocks are lost.
- Upstream Spark 4.0 added Connect support for DataFrame checkpointing APIs; this is especially relevant to DBR 17.x (e.g. DBR 17.3 LTS uses Spark 4.0.0). Actual API availability still depends on the deployed DBR, compute mode and platform restrictions. Test the exact session, not just the runtime's major version.
- `cache()` / `persist()` can avoid recomputation but do not provide the same guaranteed logical-plan truncation boundary as checkpointing.
- Reliable `checkpoint()` uses configured checkpoint storage, where supported.
- If checkpointing is unsupported or persistence must survive cluster restarts, write a stage result to an approved Delta staging table or location and read it back. This creates a new plan source and explicit recovery boundary, at the cost of I/O and storage management.

```python
# Generic example: provision and authorize a staging table first.
# Use a unique run-specific table or partition in concurrent production jobs.
staging = "example_catalog.example_schema.stage_result"
df.write.format("delta").mode("overwrite").saveAsTable(staging)
df = spark.table(staging)
```

In production, isolate run IDs, manage lifecycle, verify schema and permissions, and clean up staging data through supported governance mechanisms. Measure the time in plan construction/analysis separately from stage execution before deciding which boundary to add.

## Is Spark Connect slower?

Not inherently. Both use the server-side Spark execution engine. A large join is still distributed across executors. Performance differences can come from RPC/serialization overhead, schema lookups, plan shape, result transfer, isolation and runtime settings. Photon is a separate execution capability, not another name for Spark Classic.

Consider:
- Small repeated actions/metadata lookups: RPC overhead may matter.
- Long-running distributed queries: joins, shuffle, skew, I/O and executor resources may dominate.
- Large result collection: transferring/materializing all data can overload the client.
- Iterative pipelines: plan size and driver analysis can dominate even when executor utilization is low.

Benchmark the same data, runtime version, node types, worker count, cache state, Photon settings and query shape where possible. Measure wall-clock time, analysis latency, stages, spill and cost; do not attribute differences to the ML label.

## Verify the actual configuration

1. In Compute -> configuration, identify the exact DBR version and whether ML is selected.
2. Under Advanced -> Access mode, verify Standard, Dedicated or Auto; if Auto, determine the resolved mode. The API field is `data_security_mode`.
3. Inspect the session in the notebook.

```python
print("Spark version:", spark.version)
print("Session implementation:", type(spark).__module__)
print("DataFrame implementation:", type(spark.range(1)).__module__)

# Typical upstream Connect names: pyspark.sql.connect.session/dataframe.
# Classic names vary by Spark version (e.g. pyspark.sql.classic.* in 4.x).
# Databricks may wrap these classes, so treat this only as a diagnostic.

try:
    print("RDD probe:", spark.range(1).rdd.count())
except Exception as exc:
    print("RDD probe failed:", type(exc).__name__, str(exc)[:300])

try:
    print("Checkpoint probe:",
          spark.range(1).localCheckpoint(eager=True).count())
except Exception as exc:
    print("Checkpoint probe failed:", type(exc).__name__, str(exc)[:300])
```

Run the same small probes in each notebook and record the actual configuration, API results and error class. Do not attempt to work around access-mode restrictions by reaching into private fields. Use approved Dedicated compute if a genuinely unsupported requirement needs it.

## Selection guideline

```mermaid
flowchart TD
    A["What does the workload require?"] --> B{"RDD, native JVM, GPU, or unsupported distributed ML?"}
    B -->|No| C["Prefer Standard or supported serverless"]
    B -->|Yes| D["Evaluate Dedicated compute and policy"]
    D --> E{"Need ML runtime libraries?"}
    E -->|Yes| F["Dedicated + DBR ML"]
    E -->|No| G["Dedicated + regular DBR"]
    C --> H["Prefer portable DataFrame APIs"]
    F --> H
    G --> H
```

Treat a missing API individually: an upgrade or structured replacement may avoid changing access mode. Preserve compatibility unless deeper access solves a demonstrated requirement. A forecast pipeline using grouped Pandas model training, for example, does not necessarily need DBR ML or raw RDDs; a GPU/distributed-training workload may.

## Active recall

1. Why can a non-ML Dedicated notebook still use RDDs? **Access mode/client architecture, not the ML libraries.**
2. What is sent across Spark Connect? **A serialized query plan and associated requests; tabular results are streamed back in Arrow batches.**
3. Does Connect remove Catalyst or Spark executors? **No; they run on the server.**
4. Why does `df._jdf` fail in Connect? **There is no local Py4J handle to that server-side JVM DataFrame.**
5. Why can invalid columns fail later in Connect? **Analysis is deferred until a resolved plan is required.**
6. Does `cache()` reliably truncate a recursively growing logical plan? **No; use a supported checkpoint or durable materialization boundary.**
7. Does Dedicated mean Classic for every client? **No; an external Databricks Connect application still uses Connect.**
8. Which Spark version introduced DataFrame local checkpointing support for Connect? **Spark 4.0; verify the deployed platform.**

9. Can several people use Dedicated compute? **Yes, when assigned to an eligible group; cluster-side actions use group permissions, not each member's personal permissions.**
10. If A starts a Standard Spark job configured with Run as B, whose permissions apply? **B's, not A's.**
11. Why might a masked table require serverless when queried from Dedicated? **Filtering must occur outside the privileged Classic environment before the permitted result returns.**

**Memorize: runtime = libraries; access mode = isolation; client = API boundary; execution identity = whose permissions apply.**

## References

- [Azure Databricks: Standard compute overview](https://learn.microsoft.com/en-us/azure/databricks/compute/standard-overview)
- [Azure Databricks: Standard compute requirements and limitations](https://learn.microsoft.com/en-us/azure/databricks/compute/standard-limitations)
- [Azure Databricks: Databricks Runtime for Machine Learning](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/databricks-runtime-ml)
- [Azure Databricks: Compare Spark Connect to Spark Classic](https://learn.microsoft.com/en-us/azure/databricks/spark/connect-vs-classic)
- [Azure Databricks: Databricks Connect](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect)
- [Apache Spark: Spark Connect architecture](https://spark.apache.org/spark-connect/)
- [Apache Spark: Spark Connect overview and supported APIs](https://spark.apache.org/docs/latest/spark-connect-overview.html)
- [Apache Spark: DataFrame.localCheckpoint API](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.DataFrame.localCheckpoint.html)
- [Azure Databricks: DBR 17.3 LTS release notes](https://learn.microsoft.com/en-us/azure/databricks/release-notes/runtime/17.3lts)

- [Azure Databricks: Lakeguard user isolation](https://learn.microsoft.com/en-us/azure/databricks/compute/lakeguard)
- [Azure Databricks: Dedicated compute group access](https://learn.microsoft.com/en-us/azure/databricks/compute/group-access)
- [Azure Databricks: Lakeflow Jobs identities, permissions, and privileges](https://learn.microsoft.com/en-us/azure/databricks/jobs/privileges)
- [Azure Databricks: Fine-grained access control on dedicated compute](https://learn.microsoft.com/en-us/azure/databricks/compute/single-user-fgac)
- [Azure Databricks: Row filters and column masks](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/)

Documentation verified December 2026. Code is illustrative; run probes on the target workspace to validate runtime-specific behavior.
