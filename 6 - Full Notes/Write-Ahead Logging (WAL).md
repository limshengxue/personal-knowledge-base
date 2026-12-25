2026-12-25

Tags: [[3 - Tags/database|database]] [[3 - Tags/software architecture|software architecture]]

# Write-Ahead Logging (WAL)

## Core Idea

Write-ahead logging is a recovery mechanism: persist information describing a change before the corresponding modified data page is allowed to reach durable storage. The log then contains what recovery needs if the process crashes.

The log is not necessarily a business event history. It can describe physical or logical storage changes, depending on the engine.

## How It Works

Example: a transaction changes a balance from 1,000 to 800.

1. Modify the database page in memory and generate the necessary WAL records. The exact in-memory ordering is implementation-specific.
2. Flush the relevant WAL to durable storage before flushing the modified data page.
3. With ordinary synchronous commit durability, make the transaction's commit record durable before acknowledging success.
4. Flush dirty data pages later, often in batches.
5. After a crash, start recovery at the appropriate log position and redo changes as needed. Transaction visibility/undo rules depend on the database.

```text
Transaction -> WAL records -> durable log
                  |
                  +-> dirty data pages -> later flush
```

Crash after durable commit but before the data-page flush: the committed update is recoverable from the log. Crash before durable commit: the transaction is not guaranteed to survive as committed.

## Why It Matters

- Sequential log writes and group commit can be more efficient than syncing many scattered pages.
- Checkpoints bound the amount of log needed during restart.
- Archived WAL plus a suitable base backup can support point-in-time recovery.
- WAL retention and replication requirements affect how long segments must be kept.

Durability depends on configuration, storage guarantees and the failure model. A log on a failed disk is not a substitute for backup or replication.

## WAL, Event Sourcing and Durable Execution

| Concept | What is recorded | Purpose |
| --- | --- | --- |
| WAL | Storage changes and recovery metadata | Restore consistent durable database state |
| Event sourcing | Accepted domain events | Derive current domain state |
| Workflow event history | Commands, results, timers, signals and execution events | Restore orchestration progress |
| Checkpoint | State at a recovery boundary | Avoid replaying everything from the beginning |

A workflow engine may use a database whose internal durability depends on WAL, but its own event history is a separate abstraction. Logging a task before running it does not guarantee the task's external effect is performed once.

See [[Durable Workflow Execution and Deterministic Replay]] and [[Idempotency]].

## Related Concepts

- [[Database Replication Strategies]] compares direct WAL shipping and logical decoding with statement-based replication.
- [[Append-Only Log Storage]]
- [[Event Sourcing]]
- [[PostgreSQL Transactions and Isolation Levels]]
- [[Reliability and Fault Tolerance]]

# References

- PostgreSQL documentation: https://www.postgresql.org/docs/current/wal-intro.html
- PostgreSQL checkpoints: https://www.postgresql.org/docs/current/wal-configuration.html
- ChatGPT technical discussion, 2026-12-25.
