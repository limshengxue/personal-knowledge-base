# Azure Databricks Compute Families

Tags: [[3 - Tags/apache spark|apache spark]]
Related: [[Databricks ML vs Non-ML Compute - Spark Classic and Spark Connect]]

## Core idea: six dimensions, not six competing cluster types

Databricks terminology is confusing because it mixes the purpose of a workload, infrastructure management, security, software, execution engines and hardware. A useful mental model is to classify a configuration by six questions.

| Dimension | Question | Typical options |
| --- | --- | --- |
| 1. Workload purpose | What am I running? | All-purpose, Jobs, Pipeline, SQL warehouse |
| 2. Infrastructure management | Who manages the machines? | Classic, Serverless |
| 3. Access mode | Who can use compute, and how are identities/data isolated? | Standard, Dedicated (for applicable classic compute) |
| 4. Runtime | What software environment and version are installed? | DBR, DBR ML, managed serverless environment |
| 5. Execution engine | How are supported data operations executed? | Spark's JVM-based execution, Photon |
| 6. Hardware and scaling | What resources does the workload need? | CPU/RAM/GPU, VM family, driver/worker size, autoscaling |

**Memory aid: What runs → Who manages → Who can access → What software → Which engine → Which hardware.**

This is a conceptual framework, not an official list of six independent settings. The available combinations depend on the workload, cloud, runtime, region and workspace policy.

```mermaid
flowchart TD
    A["Databricks workload"] --> W["1. Purpose"]
    W -->|Notebook / development| AP["All-purpose"]
    W -->|Automated tasks| J["Jobs"]
    W -->|Declarative data pipeline| P["Pipeline"]
    W -->|SQL / BI| Q["SQL warehouse"]
    AP --> M["2. Infrastructure management"]
    J --> M
    P --> M
    M --> C["Classic: configure compute"]
    M --> S["Serverless: managed compute"]
    C --> AC["3. Access mode: Standard / Dedicated"]
    AC --> R["4. Runtime: DBR / DBR ML"]
    R --> E["5. Execution engine: Photon or non-Photon"]
    E --> H["6. Hardware / scaling"]
    Q --> Q2["Warehouse type: Serverless / Pro / Classic"]
    S --> S2["Managed isolation, runtime environment, engine and hardware"]
    R -. "DBR ML requires Dedicated" .-> AC
```

The diagram describes major configuration choices, not a forced chronological sequence. Pipelines and SQL warehouses have their own configuration surfaces; not every setting shown for a classic notebook/jobs cluster is selectable for pipelines.

## 1. Workload purpose

| Workload | Description | Lifecycle / example |
| --- | --- | --- |
| All-purpose compute | Interactive development, notebook work, exploration and debugging | A reusable classic cluster, which may stay running between sessions until stopped or auto-terminated. Can also run Jobs tasks, although usually not preferred for production automation. |
| Jobs compute | Execution of automated Lakeflow Jobs tasks | Classic jobs compute is created for a run (or shared among tasks in that run) and released when no longer needed. Serverless jobs is a managed alternative. |
| Pipeline compute | Execution of declarative Lakeflow data pipelines | Managed around pipeline updates; can be classic or serverless. |
| SQL warehouse | SQL queries, BI, dashboards and supported SQL transformations | Warehouse types: Serverless, Pro and Classic. Warehouses support more than just reading data (e.g. authorized SQL DML and DDL). |

Serverless notebooks also support interactive development; they are not a manually managed all-purpose cluster. Model Serving is another Databricks capability for online inference, outside the four main workload categories being compared here.

**All-purpose vs Jobs:** use an interactive workbench for iteration; prefer a run-scoped job environment for automated production workloads unless there is a specific reason to reuse a long-lived cluster.

## 2. Infrastructure management: Classic vs Serverless

| Classic compute | Serverless compute |
| --- | --- |
| Resources deployed in the customer's cloud environment | Infrastructure provisioned and managed by Databricks |
| Configure VM types, worker count, runtime, policies and other supported settings | Databricks manages resource allocation, infrastructure and scaling; specify supported dependencies and workload settings instead |
| Useful when specialized APIs, machine access or custom configuration are required | Useful for supported notebooks, jobs and Lakeflow pipelines with less operational management |

Classic is not the same as Standard; the latter is an **access mode**. Also note that **classic compute** is a Databricks infrastructure category, while **Spark Classic** is the traditional Spark application architecture.

A serverless SQL warehouse is a separately managed product feature optimized for SQL workloads. Serverless compute for notebooks/jobs/pipelines and internal governance services does not require creating or keeping a SQL warehouse running.

## 3. Access mode: Standard vs Dedicated

| Dimension | Standard | Dedicated |
| --- | --- | --- |
| Intended usage | Multiple independently authorized users can share compute | Compute assigned to an eligible individual or group |
| Data authorization | User/session or job's effective execution identity | Assigned principal for cluster-side operations, subject to job/task rules |
| Isolation | Lakeguard separates user code from the trusted engine and other users | Traditional Spark architecture exposes a broader programming/host surface to the assigned trust boundary |
| Attached Python notebook, modern DBR | Spark Connect (DBR 14.3+) | Usually Spark Classic |
| Lower-level RDD / JVM APIs | Restricted; RDDs unsupported | Broader support, subject to policy |
| DBR ML | Not supported | Supported |
| Row filters / column masks | Native fine-grained enforcement on supported DBR | Requires serverless-assisted filtering on supported DBR |

Access mode is a security boundary, not a client-protocol switch. Modern attached Standard Scala notebooks use Connect from DBR 13.3 onward; modern Python notebooks from DBR 14.3 onward. An external Databricks Connect client can also target compatible Dedicated compute without changing its underlying security boundary.

There are three distinct authorization checks: compute ACL/assignment, effective execution identity, and Unity Catalog data privileges.

- A Standard Spark job's Run as identity normally supplies its data permissions; the identity that clicks Run Now does not automatically grant access.
- Dedicated group compute uses the assigned group's permissions for cluster-side operations rather than pooling the personal permissions of group members. Check assignment and task-specific identity rules.
- Having compute access is not equivalent to table access. Unity Catalog permissions and fine-grained policies still apply.

See [[Databricks ML vs Non-ML Compute - Spark Classic and Spark Connect]] for the architecture, group identity and Run as examples, RDD restrictions, and client diagnostics.

### Why an ML cluster can fail to read a masked table

A Unity Catalog column mask is a fine-grained access-control (FGAC) policy, not necessarily a permanently redacted physical copy of a table. Row filters and masks are enforced for the effective identity at query time.

Traditional Dedicated Spark cannot safely expose the raw input to privileged user code and only later filter it: the unfiltered values could become accessible before the policy is applied (over-fetching risk). Standard uses Lakeguard isolation to enforce policies natively; Dedicated uses an isolated serverless filtering path instead.

```mermaid
flowchart LR
    D["Dedicated compute: query protected table"] -->|Delegates protected read| S["Databricks-managed serverless compute"]
    U["Unity Catalog table + grants and policy"] --> S
    S -->|Checks effective identity; filters/masks| A["Authorized result only"]
    A -->|Cloud Fetch via temporary internal storage| D
    D --> M["Downstream feature engineering / ML"]
```

For Dedicated:

- DBR 15.4 LTS or later and workspace serverless compute availability are required for supported FGAC reads.
- Supported write patterns require DBR 16.3 or later; additional restrictions apply to particular DML, partitioning, ABAC and other features.
- Databricks automatically delegates the required filtering and returns the permitted data. The application does not need to issue a separate SQL warehouse query, create a warehouse, or manually launch a serverless job.
- The delegated filtering may incur additional serverless charges.
- Having a Serverless SQL Warehouse available does **not** by itself establish that the workspace has the necessary serverless FGAC capability.

When a protected table is readable on Standard but fails on Dedicated, verify the exact DBR, effective identity and grants, table policy, workspace serverless configuration and network/storage requirements, and the actual error. Do not assume the ML runtime itself bans masked tables.

An approved preparation table can be a valid architectural alternative if it contains only explicitly authorized, appropriately governed fields and rows. It must not be used to bypass masking or other access policies.

## 4. Runtime: Databricks Runtime vs ML Runtime

A runtime is a versioned software environment, not a hardware category. Standard DBR provides the core Spark/Delta and platform libraries. DBR ML builds on DBR with a ready-to-use machine learning and data science environment.

Typical benefits of DBR ML:

- Common libraries (e.g. scikit-learn, XGBoost, PyTorch, TensorFlow; exact versions vary) bundled and tested together.
- For appropriate GPU configurations, preconfigured GPU drivers and supporting libraries such as CUDA.
- Distributed training integrations, such as TorchDistributor, DeepSpeed and Ray, where supported.
- ML ecosystem tools and integrations, reducing dependency installation/configuration effort.

Classic compute using the Databricks ML Runtime requires Dedicated access mode. Auto access mode also defaults to Dedicated for other cases such as GPU or older runtimes. A non-ML runtime can be Dedicated too.

An ML workload does not automatically require DBR ML. CPU-based LightGBM, scikit-learn or similar model training can often run using ordinary DBR plus supported dependencies, including Standard or serverless when its required APIs and execution model are supported. DBR ML itself does not guarantee faster training.

## 5. Execution engine: Photon Acceleration

Photon is Databricks' native C++ vectorized query engine for supported Spark SQL/DataFrame operations. Catalyst still constructs and optimizes the query plan. Photon changes the execution of supported physical operators, processing columnar batches and exploiting CPU SIMD instructions, cache-locality and optimized memory/shuffle operations.

```mermaid
flowchart TD
    A["PySpark DataFrame / SQL"] --> B["Catalyst optimizer"]
    B --> C["Physical plan"]
    C --> D{"Operator supported by Photon?"}
    D -->|Yes| E["Photon C++ columnar execution"]
    D -->|No| F["Spark execution fallback"]
    E --> G["Result"]
    F --> G
```

| Operation | Potential Photon benefit |
| --- | --- |
| Table scans, built-in filters, projections | Yes, for supported operations/formats |
| Joins, groupBy/aggregation, shuffles | Yes, for supported operators |
| Delta/Parquet reads and writes, ETL | Often |
| Feature engineering with built-in SQL/DataFrame functions | Often |
| Python UDFs, RDD operations | Not directly; unsupported operations fall back |
| LightGBM or scikit-learn model.fit() / PyTorch training | No direct model-training acceleration |

Photon is not a GPU, access mode or replacement for Spark Connect. It can accelerate a DataFrame workload whether submitted through a supported Connect or Classic client. It is enabled on SQL warehouses and serverless compute; classic compute allows a compatible runtime/engine configuration (DBR 15.2 ML+ supports enabling Photon). A cluster created through the Jobs/Clusters API may need an explicit engine setting.

Photon can change DBU consumption rate, so judge the end-to-end runtime and cost rather than assuming higher throughput always means cheaper execution. Inspect Spark UI SQL/DataFrame DAGs or serverless/SQL query profiles to confirm which operators actually run on Photon.

## 6. Hardware and scaling

For applicable classic compute, select driver/worker VMs, CPU and RAM, GPUs when genuinely needed, and worker count/autoscaling. Distinguish driver pressure (planning, large collected results, local training) from executor pressure (distributed scans, joins, shuffles). Increasing worker count does not necessarily solve a driver-bound workload.

## Instance families: D-F-E-L-N

These memory aids are not official Azure naming definitions.

| Azure example family | Mnemonic | Resource emphasis | Example workload |
| --- | --- | --- | --- |
| D-series | Default | Balanced CPU/RAM | General ETL |
| F-series | Fast | CPU per unit of RAM | CPU-intensive transformations |
| E-series | Extra memory | RAM per vCPU | Large joins, aggregations, shuffles |
| L-series | Local storage | Local disk throughput and capacity | Disk caching, local I/O-intensive processing |
| N-series (e.g. NC/ND) | Neural network | GPU | GPU-accelerated ML and deep learning |

This is a practical subset of Azure families, not an exhaustive list of Databricks-supported SKUs. Availability depends on workspace, region, policy and quota. Serverless generally abstracts away the instance choice.

## Diagnose before scaling

```mermaid
flowchart TD
    A[Slow Spark job] --> B{Bottleneck?}
    B -->|CPU saturated| F[F-series or more CPU]
    B -->|Memory pressure| E[E-series or better partitioning]
    B -->|Local disk I/O| L[L-series or reduce local I/O]
    B -->|GPU required| N[N-series]
    B -->|Unknown| D[Start with D-series and profile]
```

| Spark UI signal | Investigate / possible action |
| --- | --- |
| High CPU utilization and sustained CPU-bound stages | Compute-optimized nodes, more cores, or optimize expensive expressions |
| High GC time or executor OOM | Memory pressure; increase RAM, reduce partition size, or tune joins |
| High memory/disk spill | Examine partition sizes, skew and join strategy; benchmark more RAM |
| Slow disk I/O | Determine whether local disks, shuffle, or remote storage are the bottleneck |
| Many pending tasks and saturated executors | Benchmark more workers, provided enough parallelism exists |
| One task much slower than peers | Investigate skew and uneven partitions before adding compute |

A hardware change cannot fix a fundamentally poor query plan or skewed partitioning. Compare runtime, failure rate and end-to-end cost using the same data and comparable cache conditions.

## Practical benchmark

For a join-heavy validation/enrichment or forecasting pipeline, use a balanced baseline and benchmark memory-optimized nodes with Photon where supported and appropriate. Compare stage durations, shuffle spill, peak memory, CPU utilization and total cost. Photon accelerates supported operations; it is not a VM family.

## Active recall

1. Large Spark joins spill because executors lack RAM. Which family? **E**.
2. CPU-bound transformations have plenty of RAM. Which family? **F**.
3. CUDA-based training requires a GPU. Which family? **N**.
4. The workload is bottlenecked by local disk I/O. Which family? **L**.
5. New ETL workload without profiling results. Which balanced baseline? **D**.

**Memorize principles. Understand mechanisms. Look up specifications.**


## Putting the six dimensions together

| Example | Purpose | Management | Access | Runtime | Engine | Hardware |
| --- | --- | --- | --- | --- | --- | --- |
| Interactive development | All-purpose | Classic | Standard | DBR | Photon when useful | Balanced D-series |
| Automated large joins | Jobs | Classic | Standard | DBR | Photon when supported | Benchmark D/E-series and workers |
| CPU forecasting with supported APIs | Jobs | Classic | Standard (if compatible) | DBR + Python ML libraries | Photon for feature engineering | Size CPU/RAM to training and ETL |
| GPU/distributed training | Jobs | Classic | Dedicated | DBR ML | Photon only where suitable for data preparation | GPU-capable nodes, appropriate topology |
| Supported automated ETL | Jobs | Serverless | Managed isolation | Managed environment | Photon enabled | Databricks-managed |
| BI reporting | SQL warehouse | Serverless warehouse | Warehouse ACL + UC | Managed SQL engine | Photon | Warehouse size/scale |

These are illustrative combinations, not production recommendations without workload profiling or policy checks.

### Quick operational checklist

1. Define task requirements: SQL only, structured DataFrames, RDDs, custom Python, GPU, or distributed training?
2. Prefer supported serverless or Standard compute for ordinary ETL; select Dedicated when a concrete capability requires it.
3. Verify Unity Catalog policies against the effective identity. If Dedicated reads FGAC tables, confirm serverless-assisted filtering support before migrating.
4. Decide whether DBR ML is necessary or an ordinary runtime with dependencies is sufficient.
5. Benchmark Photon with representative data; compare supported operators, duration and total cost.
6. Profile bottlenecks before changing instance families or scaling workers.

### Additional active recall

1. Is Serverless the opposite of Standard? **No: Classic vs Serverless is infrastructure management; Standard vs Dedicated is access mode.**
2. Which dimensions does DBR ML constrain? **Runtime selection requires Dedicated access mode for classic ML compute; GPU/runtime compatibility can further constrain hardware.**
3. Does Dedicated always use Spark Classic for every client? **No: attached notebooks normally do, but external Databricks Connect uses Connect.**
4. Does a Serverless SQL Warehouse enable masking on Dedicated? **Not by itself; Dedicated FGAC needs workspace serverless compute capability and compatible DBR.**
5. Why delegate filtering before Dedicated receives the data? **To prevent exposure of unfiltered data inside a privileged Spark environment.**
6. Does Photon accelerate model.fit()? **Not directly; it accelerates supported data processing operators.**
7. Can a Job run on all-purpose compute? **Yes, for supported tasks, but classic jobs/serverless is generally preferable for automated production workloads.**

# References

- [Azure Databricks: compute selection recommendations](https://learn.microsoft.com/en-us/azure/databricks/compute/choose-compute)
- [Azure Databricks: classic compute overview](https://learn.microsoft.com/en-us/azure/databricks/compute/use-compute)
- [Azure Databricks: serverless compute](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/)
- [Azure Databricks: SQL warehouse types](https://learn.microsoft.com/en-us/azure/databricks/compute/sql-warehouse/warehouse-types)
- [Azure Databricks: Standard compute overview](https://learn.microsoft.com/en-us/azure/databricks/compute/standard-overview)
- [Azure Databricks: Dedicated compute overview](https://learn.microsoft.com/en-us/azure/databricks/compute/dedicated-overview)
- [Azure Databricks: Lakeguard isolation](https://learn.microsoft.com/en-us/azure/databricks/compute/lakeguard)
- [Azure Databricks: Spark Connect vs Spark Classic](https://learn.microsoft.com/en-us/azure/databricks/spark/connect-vs-classic)
- [Azure Databricks: fine-grained access control on Dedicated](https://learn.microsoft.com/en-us/azure/databricks/compute/single-user-fgac)
- [Azure Databricks: row filters and column masks](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/filters-and-masks/)
- [Azure Databricks: Databricks Runtime ML](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/databricks-runtime-ml)
- [Azure Databricks: Photon](https://learn.microsoft.com/en-us/azure/databricks/compute/photon)
- [Azure virtual machine sizes overview](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/overview)

Platform documentation reviewed December 2026. Recheck version-, feature- and workspace-specific limitations before applying this framework in production.
