Tags: [[3 - Tags/database|database]]

# Unity Catalog and Metastores

## Core Idea
A metastore is a metadata repository for discovering and resolving data assets. Unity Catalog (UC) is Databricks' data and AI governance system; a Unity Catalog metastore is its top-level logical container for securable objects and a specific governance boundary. Hive Metastore is another implementation of the general metadata repository concept.

The distinction is system versus governed instance, not a strict mathematical subset or a claim about internal physical service architecture.

## What Is Inside a Metastore?
- Catalogs, schemas, tables, views, volumes, functions and registered models.
- Ownership, grants and governance configuration.
- Shares, recipients and providers.
- Storage credentials, external locations and connections.

The SQL namespace is catalog.schema.table. The metastore is implicit in the workspace's assignment.

## What Unity Catalog Does
| Governed state | Governance functionality |
| --- | --- |
| Registered assets and grants | Authorization and access enforcement with integrated compute |
| Asset metadata | Discovery and search |
| Governed asset identities | Automatic lineage capture |
| Classification tags and policies | Classification and policy evaluation |
| Shares and recipients | Secure sharing |
| Storage credentials and locations | Governed storage access |
| Governed object context | Auditing and activity capture |

These are conceptual distinctions, not assertions about where each record is physically stored. Account-level identities (users, groups and service principals) and workspace assignments are managed at the account level and interact with UC.

## Workspace and Metastore
A workspace is a development and execution environment containing notebooks, jobs and compute. Multiple workspaces can attach to a single regional metastore. Databricks generally recommends one metastore per region per account.

```mermaid
flowchart TD
  A[Databricks account] --> M1[UC metastore: region A]
  A --> M2[UC metastore: region B]
  W1[Workspace 1] --> M1
  W2[Workspace 2] --> M1
  W3[Workspace 3] --> M2
  M1 --> C1[Catalogs and schemas]
  M2 --> C2[Catalogs and schemas]
  M1 -->|OpenSharing| M2
```

Within one metastore, use ordinary UC grants and respect workspace bindings. Across independent metastores, native Databricks-to-Databricks sharing exposes selected assets through a shared catalog without replicating source tables. See [[Delta Sharing and OpenSharing]].

## Metastore vs Delta Transaction Log
| UC metastore | Delta transaction log |
| --- | --- |
| Logical table registration | Transactional state and snapshots |
| Storage location | Active file set |
| Ownership and permissions | Commit history and file changes |
| Governance | ACID table operations |

Physical business records reside in cloud storage, commonly Parquet files. Spark or Photon executes queries. The metastore is not the physical business-data store.

## Example: Query Resolution
1. Resolve catalog.schema.table within the assigned metastore.
2. Evaluate permissions and applicable policies.
3. Obtain governed access to storage.
4. Resolve the Delta snapshot and read relevant data files.
5. Execute the query using compute.

This is a simplified logical flow, not an exact internal call sequence.

## Hive Metastore vs Unity Catalog
Hive Metastore primarily registers tables, schemas, locations and related metadata. UC extends this concept with centralized governance, a three-level namespace, fine-grained access, lineage and sharing. Legacy Databricks Hive Metastore is typically workspace-scoped; standalone Hive Metastore deployments can serve multiple clients.

## Practical Use
Check the current governance context:
```sql
SELECT current_metastore(), current_catalog(), current_schema();
```

Compare metastore identifiers between workspaces before deciding whether ordinary grants or cross-metastore sharing is needed.

## Related Concepts
- [[Delta Sharing and OpenSharing]]
- [[Data Lakes]]
- [[Separation of Storage and Compute]]
- [[System of Record and Derived Data]]

# References
- [Unity Catalog overview](https://docs.databricks.com/aws/en/data-governance/unity-catalog/)
- [Unity Catalog securable objects](https://docs.databricks.com/aws/en/data-governance/unity-catalog/securable-objects)
- [Data lineage](https://docs.databricks.com/aws/en/data-governance/unity-catalog/data-lineage)
- Synthesized from the learning conversation on Unity Catalog and metastores (2026-12-02).
