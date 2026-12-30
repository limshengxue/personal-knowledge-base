# Concurrency

## Core Concepts
- [[Concurrency vs Parallelism]] distinguishes overlapping progress from simultaneous execution.
- [[Race Conditions]] explains why interleaving shared-state operations can change correctness.
- [[CRDT vs Operational Transformation]] compares deterministic merges and operation transformation for concurrent collaborative edits.
- [[Version Vectors]] explains causal ordering and detecting concurrent writes.
- [[Linearizability]] explains atomic operation ordering that respects real-time precedence.
- [[Consensus and Quorum Coordination]] explains distributed agreement, quorum-backed leadership, and the equivalence with fault-tolerant linearizable CAS.
- [[Deadlocks]] explains circular waiting for held resources.
- [[PostgreSQL Transactions and Isolation Levels]] covers database concurrency guarantees and retries.

- [[Optimistic Locking]] detects stale updates at save time.
- [[Pessimistic Locking]] protects a transaction's critical steps with locks.
- [[Zombie Processes and Fencing Tokens]] explains how resource-side epoch checks reject stale owners after lease expiry or leader failover.
- [[Monotonic Clocks and Time-of-Day Clocks]] compares elapsed-time measurement, wall timestamps, clock drift and distributed timeouts.
- [[Connection Pooling]] bounds and reuses database connection resources.

## Related Topics
- [[3 - Tags/database|database]]
- [[3 - Tags/parallelism|parallelism]]
