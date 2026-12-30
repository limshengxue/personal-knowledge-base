# Database

## Workloads and Data Flow
- [[OLTP and OLAP]] distinguishes operational requests from analytical scans.
- [[System of Record and Derived Data]] identifies authoritative data and its copies.
- [[Data Warehouses]] and [[Data Lakes]] cover analytical destinations.
- [[Materialized Views]] explains precomputed read results.

## Data Models and Queries
- [[Relational vs Document Data Models]] and [[Graph Data Models]] compare ways to represent relationships.
- [[Normalization and Denormalization]] explains the cost of copying facts.
- [[Star and Snowflake Schemas]] models analytical facts and dimensions.
- [[Declarative Query Languages]] explains how query engines choose execution plans.

## Storage and State Changes
- [[Append-Only Log Storage]] and [[Hash Indexes and Log Compaction]] explain log-based key/value storage.
- [[Write-Ahead Logging (WAL)]] explains database crash recovery and write ordering.
- [[Event Sourcing]] and [[CQRS]] explain history-based state and separate read models.

## Transactions and Concurrent Correctness
- [[PostgreSQL Transactions and Isolation Levels]] distinguishes atomicity, business invariants, isolation, and durability.
- [[Race Conditions]] explains stale check-then-act decisions and conditional inventory updates.
- [[Idempotency]] explains atomic deduplication and safe retries.
- [[Deadlocks]] explains circular lock waits and whole-transaction retry.

- [[Optimistic Locking]] checks for stale versions before accepting updates.
- [[Pessimistic Locking]] coordinates competing changes with explicit locks.
- [[Zombie Processes and Fencing Tokens]] explains how resource-side epoch checks reject stale owners after lease expiry or leader failover.
- [[Monotonic Clocks and Time-of-Day Clocks]] compares elapsed-time measurement, wall timestamps, clock drift and distributed timeouts.

## Request-Level Database Performance
- [[Connection Pooling]] reuses connections and budgets concurrent database access.
- [[N+1 Queries]] identifies repeated queries and compares JOINs with batch loading.
- [[PostgreSQL Indexing Strategy]] selects access paths from workload evidence.

## Query Plans and Schema Integrity
- [[Query Optimization]] reduces measured unnecessary work.
- [[EXPLAIN ANALYZE]] compares planned and observed execution.
- [[Foreign Key Constraints]] protects relationships.
- [[Unique Constraints]] prevents duplicates for the intended business key.
- [[Database Migrations]] versions and tests changes, including Alembic head reconciliation.
- [[Zero-Downtime Migrations]] coordinates compatible rolling changes and backfills.

## Copies and Data Distribution
- [[Unity Catalog and Metastores]] distinguishes governance services, metadata boundaries and workspace access.
- [[Delta Sharing and OpenSharing]] explains governed live access to shared data without maintaining replicas.
- [[Database Replication Strategies]] compares SQL statement replay, physical WAL shipping, and logical row-change replication.
- [[Leaderless Replication and Quorum Consistency]] explains quorum intersection, failed writes and blocking read repair.
- [[Linearizability]] explains real-time visibility across clients and asynchronous video processing.
- [[Consensus and Quorum Coordination]] explains majority commit, safe failover, split-brain prevention and linearizable read authority.
- [[Version Vectors]] detects causal supersession and concurrent versions.
- [[Read Replicas]] moves suitable reads to copies.
- [[Replication Lag]] explains stale reads and read-your-writes safeguards.
- [[Replica Read Consistency Guarantees]] compares read-your-writes, monotonic reads and consistent prefix reads.
- [[CRDT vs Operational Transformation]] explains how concurrent edits can converge across replicas.
- [[Database Sharding]] distributes subsets across nodes.
- [[Table Partitioning]] organizes one logical table into manageable pieces.

## Related Topics
- [[3 - Tags/concurrency|concurrency]]
- [[3 - Tags/sql|sql]]
- [[3 - Tags/olap|olap]]
- [[3 - Tags/indexing|indexing]]
- [[3 - Tags/schema|schema]]
- [[3 - Tags/clickhouse|clickhouse]]
- [[3 - Tags/redis|redis]]
