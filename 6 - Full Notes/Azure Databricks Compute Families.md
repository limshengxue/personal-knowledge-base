# Azure Databricks Compute Families

## Mental model

Do not memorize every Azure VM SKU. Memorize **which resource is the bottleneck** and select compute accordingly.

Two independent questions:
1. How should the workload be executed and managed?
2. What CPU, RAM, local storage or GPU resources does it require?

## Compute types

| Type | When to use |
| --- | --- |
| All-purpose compute (classic) | Interactive development, notebooks, debugging |
| Jobs compute (classic) | Production ETL or scheduled processing requiring custom cluster settings |
| Serverless compute | Supported notebooks, jobs and pipelines without managing cluster infrastructure |
| SQL warehouse | SQL analytics, BI and dashboards |
| Pipeline compute | Declarative ETL and streaming pipelines |
| Model serving | Online model inference |

Serverless is a management model that crosses workload types; the rows are not all mutually exclusive.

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

## References

- [Azure Databricks compute selection recommendations](https://learn.microsoft.com/en-us/azure/databricks/compute/choose-compute)
- [Azure virtual machine sizes overview](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/overview)
