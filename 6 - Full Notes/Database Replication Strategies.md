2026-12-26

Tags: [[3 - Tags/database|database]]

# Database Replication Strategies

## Core Idea

In leader-based replication, the leader accepts writes and sends a stream of changes to followers. The three strategies differ in the representation of those changes.

- Statement-based replication sends the instruction to execute.
- Physical replication (WAL shipping) sends storage-engine redo records.
- Logical replication (row-based replication) sends the resulting changes to data.

## One Update, Three Representations

Assume accounts initially contains Alice (id 1, balance 1000), Bob (id 2, balance 2000) and Charlie (id 3, balance 3000).

```sql
UPDATE accounts
SET balance = balance + 100
WHERE balance >= 2000;
```

Bob becomes 2100 and Charlie becomes 3100.

### Statement-Based Replication

The leader records the SQL statement. The follower executes it again, finding matching rows and evaluating the expression itself.

```sql
UPDATE accounts
SET balance = balance + 100
WHERE balance >= 2000;
```

- The log can be compact even if one statement affects a million rows.
- Expensive scans, joins and calculations may have to be repeated by followers.
- Safe replay depends on deterministic evaluation, equivalent state and correct ordering. Engines can capture some session context to make particular functions reproducible, but operations such as MySQL's UUID() can produce different results when re-executed.
- Example: MySQL statement-based binary logging.

### Physical Replication (WAL Shipping)

The leader's storage engine generates records used for recovery. A follower starts from a compatible physical copy and replays the records in order.

Illustrative payload (actual formats are binary and engine-specific):

```text
REDO table page 42, tuple changes
REDO table page 57, tuple changes
REDO related index and other storage changes
COMMIT transaction
```

- The follower does not re-evaluate the original SQL, predicates or expressions.
- Storage and index changes are replayed. WAL may also include full-page images.
- Strong coupling to storage formats and engine versions makes cross-version migrations and selective replication difficult.
- Well suited to complete standby replicas, high availability and failover. Read-only standby queries can serve suitable workloads.
- Example: PostgreSQL physical streaming replication. Major versions normally need to match.

### Logical Replication (Row-Based)

The leader sends data-level events, and the follower applies them using its own storage engine.

Illustrative payload (actual events include transaction and protocol metadata):

```json
[
  {"op":"UPDATE","table":"accounts","id":2,"balance":2100},
  {"op":"UPDATE","table":"accounts","id":3,"balance":3100}
]
```

- INSERT carries new values; UPDATE identifies the existing row and carries new values; DELETE identifies the removed row. Before-values and changed-column representation depend on the engine and configuration.
- The follower does not re-evaluate the original SQL predicate or calculation. It locates the affected rows and maintains its own indexes and physical layout.
- A usable primary key or replica identity helps identify rows reliably and efficiently.
- Selective replication and cross-version migration are possible, subject to schema and protocol compatibility. Schema changes and other objects may require separate handling.
- Bulk changes can produce large row-event streams.
- Examples: PostgreSQL logical replication and MySQL row-based binary logging.

## Comparison

| Dimension | Statement-based | Physical WAL shipping | Logical row-based |
| --- | --- | --- | --- |
| Sent | SQL command | Storage redo records | Data changes |
| Original query re-executed | Yes | No | No |
| Replica row selection | SQL predicate | Physical redo addressing | Row identity |
| Index maintenance | Execute locally | Replay physical changes | Apply locally |
| SQL replay nondeterminism | Possible | Avoided | Avoided |
| Storage format coupling | Relatively low | High | Relatively low |
| Selective replication | Limited and engine-dependent | Usually difficult | Supported by many engines |
| Cross-version compatibility | Engine-dependent | Typically constrained | Often supported |
| Bulk update volume | Potentially very compact | Depends on redo volume | Grows with affected rows |
| Typical use | Deterministic operation replay | HA and failover | Migration, selective copies, CDC |

## Performance Trade-offs

For an UPDATE that modifies one million rows, the statement log can contain a single command, while a physical log contains storage changes and a logical log contains changes for affected rows. The physical and logical payload sizes depend on storage records, row widths, index work and compression.

For a query that scans ten million rows but updates only two, statement replay repeats the original computation, while row-based replication can transmit the two changed rows. Physical replication replays the associated storage changes.

Avoid assuming a universal performance ranking. CPU, log volume, network bandwidth, locking, index updates and apply throughput all matter.

## Relationship Between WAL, Logical Decoding and CDC

[[Write-Ahead Logging (WAL)]] describes durability and recovery. WAL shipping describes using a storage-level log to synchronize a replica. A WAL need not always be physical, and a database can use WAL for more than one form of replication.

PostgreSQL supports physical replication and logical decoding from its underlying WAL:

```mermaid
flowchart TD
    A[Committed database changes] --> B[WAL]
    B --> C[Physical streaming]
    B --> D[Logical decoding]
    C --> E[Physical standby]
    D --> F[Row-change events]
    F --> G[Logical subscriber]
    F --> H[CDC connector]
    H --> I[Kafka]
    I --> J[Downstream consumers]
```

Logical decoding extracts a stream of data-level changes from internal WAL records. CDC (Change Data Capture) can use these events to incrementally update other databases, search indexes, caches and analytics systems. A consumer should track progress and handle replay/duplicate delivery according to its delivery guarantees. See [[Idempotency]] and [[Event Streaming and Log-Based Storage]].

MySQL has a separate binary log used for replication and CDC, distinct from the InnoDB redo log used for storage recovery. Its binary log can represent statements or row changes.

## Replication Format vs Commit Acknowledgement

Replication format answers what gets transmitted. Synchronous versus asynchronous replication answers when a write can be acknowledged relative to follower progress.

- Asynchronous replication can allow a commit to succeed before a follower receives or applies the change.
- Synchronous configurations can wait for specified acknowledgements, which might represent receipt, durable flush or completed application depending on the engine and settings.
- Synchronous acknowledgement does not automatically imply every replica is query-current.

See [[Replication Lag]] for read-your-writes and apply-position checks, and [[Read Replicas]] for read routing.

## Mental Model

- Statement: increase Bob's and Charlie's balances by 100.
- Logical: set row 2's balance to 2100 and row 3's balance to 3100.
- Physical: replay the storage operations that produced those changes.

## Related Concepts

- [[Leaderless Replication and Quorum Consistency]]
- [[Version Vectors]]
- [[Write-Ahead Logging (WAL)]]
- [[Read Replicas]]
- [[Replication Lag]]
- [[Replica Read Consistency Guarantees]]
- [[System of Record and Derived Data]]
- [[Idempotency]]
- [[Event Streaming and Log-Based Storage]]

# References

- Designing Data-Intensive Applications, chapter on replication (learning context).
- [PostgreSQL WAL](https://www.postgresql.org/docs/current/wal-intro.html)
- [PostgreSQL physical standby and streaming replication](https://www.postgresql.org/docs/current/warm-standby.html)
- [PostgreSQL logical replication](https://www.postgresql.org/docs/current/logical-replication.html)
- [PostgreSQL logical decoding](https://www.postgresql.org/docs/current/logicaldecoding-explanation.html)
- [MySQL replication formats](https://dev.mysql.com/doc/refman/8.4/en/replication-formats.html)
- [MySQL statement versus row-based replication](https://dev.mysql.com/doc/refman/8.4/en/replication-sbr-rbr.html)
- ChatGPT technical discussion, 2026-12-26.
