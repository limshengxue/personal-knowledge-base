Tags: [[3 - Tags/database|database]]

# Delta Sharing and OpenSharing

## Core Idea
Delta Sharing is an open protocol for governed cross-platform data access. OpenSharing is the broader Databricks sharing initiative built on this foundation. The key mental model is **share access, not copies**. A recipient querying a directly shared table does not need to synchronize a local replica.

## Share, Recipient and Shared Catalog
- A share is a securable metadata object in the provider's Unity Catalog containing references to selected data assets, not physical copies.
- A recipient represents an authorized external identity (a metastore in native Databricks-to-Databricks sharing).
- A grant connects a share to a recipient. This is many-to-many: one share can serve multiple recipients, and one recipient can access multiple shares.
- A recipient creates a read-only catalog backed by the share. It is a namespace for querying the shared assets, not a destination database replica.
- Adding an asset to a share exposes it to authorized recipients, subject to applicable permissions and policies. Revoking one recipient does not revoke other recipients.
- Organize shares around access requirements rather than automatically creating one per recipient.

## How It Works
```mermaid
flowchart TD
  A[Provider Unity Catalog table] --> B[Share: references and grants]
  B --> C[Recipient shared catalog]
  C --> D[Recipient Spark or SQL warehouse]
  A --> E[Provider cloud storage: Delta and Parquet]
  E -->|Authorized file reads| D
```

For typical direct table sharing, the sharing service authorizes requests and supplies metadata and temporary storage access (signed URLs or supported temporary credentials). The recipient's compute reads relevant files and executes filters, joins and aggregations. A provider SQL warehouse generally need not execute each query. Some shared assets, including views, may use different execution mechanisms.

A fresh query can see newly committed source data without waiting for a replication job. This is near-real-time access, not a push stream. A running query uses a consistent snapshot. Zero-copy means no maintained replica is required, not zero network transfer, compute cost or caching.

## Example
Provider:
```sql
CREATE SHARE sales_share;
ALTER SHARE sales_share ADD TABLE sales.prod.transactions;
CREATE RECIPIENT partner_a USING ID '<sharing-identifier-a>';
CREATE RECIPIENT partner_b USING ID '<sharing-identifier-b>';
GRANT SELECT ON SHARE sales_share TO RECIPIENT partner_a;
GRANT SELECT ON SHARE sales_share TO RECIPIENT partner_b;
```
Recipient:
```sql
CREATE CATALOG shared_sales USING SHARE provider_name.sales_share;
SELECT * FROM shared_sales.prod.transactions;
```
These are illustrative commands; permissions and sharing configuration must be in place. Workspaces attached to the same metastore normally use ordinary Unity Catalog grants instead.

## Live Access vs Physical Replication
| Approach | Data movement and processing |
| --- | --- |
| Native shared catalog | Query source snapshot directly; no sync pipeline |
| Snapshot export | Read current table and optionally replace a local copy |
| Change Data Feed (CDF) | Consume inserts, updates and deletes; apply to local destination |
| Structured Streaming | Incremental micro-batches with persistent progress tracking |
| JDBC / SQL connector | Provider compute executes SQL and returns results |

CDF and Structured Streaming are optional consumption mechanisms, not requirements for a native shared catalog. They are useful when building a writable local replica or downstream derived dataset.

CDF must be enabled and history shared where required. A batch consumer records its last processed version and applies subsequent changes in commit order; update postimages and inserts become upserts, deletes remove rows. Update preimages may be needed if keys change. A streaming consumer uses checkpoints and can run on a schedule with AvailableNow where supported. External sink writes must tolerate retries. Expired history may require reinitializing from a snapshot. Full source overwrites can undermine the efficiency of CDF.

## Trade-offs / Limitations
- Shared tables are read-only; local writable copies require explicit ingestion.
- Recipient-side compute and cross-region transfer can incur costs.
- Direct access depends on provider availability and authorization.
- Bulk analytical access is a natural fit; indexed serving databases may be preferable for frequent small application queries.
- Same-metastore access generally does not require a share.

## Related Concepts
- [[Unity Catalog and Metastores]] — governance boundaries and the distinction between service and metastore.
- [[Data Lakes]] — file-backed storage and governance.
- [[Separation of Storage and Compute]] — recipient compute can process remotely stored data.
- [[Read Replicas]] and [[Replication Lag]] — physical replication differs from live shared access.
- [[System of Record and Derived Data]] — a shared source remains authoritative.
- [[Event Streaming and Log-Based Storage]] — incremental event consumption differs from snapshot access.

# References
- [Databricks Delta Sharing documentation](https://docs.databricks.com/aws/en/delta-sharing/)
- [Open-source Delta Sharing protocol and clients](https://github.com/delta-io/delta-sharing)
- Synthesized from the learning conversation on OpenSharing, shares, recipients, CDF and Structured Streaming (2026-12-02).
