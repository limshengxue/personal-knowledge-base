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
A workspace is a development and execution environment containing notebooks, jobs and compute. Multiple workspaces can attach to a single regional metastore. Databricks uses at most one UC metastore per region per account in its standard architecture.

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

## Databricks Account and Regional Cardinality
A Databricks account is the organizational administration boundary, not an individual user login. It manages account-level identities, workspace provisioning, metastore assignments and account configuration. Workspace administrators manage individual execution environments.

- One account can contain multiple workspaces and multiple regional UC metastores.
- The standard constraint is at most one UC metastore per account per region; a region need not have a metastore if unused.
- Each UC-enabled workspace is assigned to one metastore in its region; multiple workspaces can share that metastore.
- Each metastore contains many catalogs, each catalog many schemas, and each schema many tables and other assets.
- Shares and recipients have a many-to-many relationship.

## Environment Isolation
Do not create a metastore for every team or DEV/UAT/PROD environment. Within a single account and region, use separate catalogs and, where appropriate, separate workspaces.

| Catalog | DEV workspace | UAT workspace | PROD workspace |
| --- | --- | --- | --- |
| app_dev | Read/write | No access | No access |
| app_uat | No access | Read/write | No access |
| app_prod | No access | No access | Read/write |
| enterprise_edw | Read-only | Read-only | Read-only |

This is an illustrative policy, not the default. Workspace-catalog bindings restrict which workspaces can access a catalog and can impose read-only access; UC privileges separately govern which identities may perform operations. Both restrictions must permit access.

A Databricks account is distinct from an Azure subscription. Workspaces in different Azure subscriptions can share a regional metastore when they belong to the same eligible Databricks account and satisfy assignment requirements. Cloud subscriptions isolate infrastructure and billing resources; catalogs and UC privileges govern data access.

## Choosing the Sharing Mechanism
| Situation | Approach |
| --- | --- |
| Same metastore | Ordinary UC grants and workspace bindings |
| Different regional metastores | Databricks-to-Databricks OpenSharing |
| Different Databricks accounts | Databricks-to-Databricks OpenSharing |
| External non-Databricks consumer | Open sharing protocol |

Verify actual metastore identifiers rather than assuming that workspace names, environment names or cloud subscriptions establish the governance boundary. See [[Delta Sharing and OpenSharing]].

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
- [Databricks Unity Catalog best practices](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/best-practices)
- [Unity Catalog overview](https://docs.databricks.com/aws/en/data-governance/unity-catalog/)
- [Unity Catalog securable objects](https://docs.databricks.com/aws/en/data-governance/unity-catalog/securable-objects)
- [Data lineage](https://docs.databricks.com/aws/en/data-governance/unity-catalog/data-lineage)
- Synthesized from the learning conversation on Unity Catalog and metastores (2026-12-02).
