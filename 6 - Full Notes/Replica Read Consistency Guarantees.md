2026-12-26

Tags: [[3 - Tags/database|database]] [[3 - Tags/concurrency|concurrency]]

# Replica Read Consistency Guarantees

## Core Idea

Asynchronous replication allows followers to be behind the leader. Even if all replicas eventually converge, clients can observe confusing intermediate states. Read-your-writes, monotonic reads and consistent prefix reads constrain the versions that a client can observe while replication is still catching up.

## Monotonic Reads

Once a client has observed a version of the data, later reads in the same session must not expose an older version of that data.

Example: an account changes from RM200 (v2) to RM300 (v3).

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Replica A (v3)
    participant B as Replica B (v2)
    C->>A: Read balance
    A-->>C: RM300
    C->>B: Read balance again
    B-->>C: RM200 (violation)
```

The second read travels backwards through the history of the account. A valid subsequent read could still return RM300 even if the primary has since moved to v4. It could also return a lower numerical balance if a later version legitimately reduced it: monotonicity concerns versions, not numerical values or the size of a result set.

### Implementation

- Sticky read routing can keep a session on one replica that advances monotonically. A failover or rebuild to an older replica must be handled.
- Track a session's observed progress using an appropriate version or log-position marker. A new replica must reach at least that marker and the query must use a suitable fresh snapshot.
- If the replica is behind, wait for a bounded interval or route to an eligible caught-up replica or primary.
- Markers must reflect the snapshot actually observed (or a safe upper bound), and their ordering must remain meaningful after failover. For independently replicated shards, progress may require per-shard markers rather than one global scalar.
- PostgreSQL WAL replay positions can help make routing decisions in physical replication. See [[Replication Lag]] for the distinction between receipt, replay and query visibility.

## Consistent Prefix Reads

When writes have an established order, a read must not expose a later write while omitting an earlier prerequisite in that history.

If the relevant history is a total order W1, W2, W3, the allowed prefixes include the empty history, W1, W1-W2 and W1-W2-W3. Observing W2 without W1 is a prefix violation. This describes the visibility of writes in a history; a later update or delete can naturally overwrite an earlier value.

### Conversation Example

1. Alice posts: What is your favourite database? (W1)
2. Bob reads the question and posts: PostgreSQL! (W2)
3. Charlie reads from a replica that has Bob's reply but has not applied Alice's question.

```mermaid
flowchart TD
    A[Alice posts question W1] --> B[Bob reads question]
    B --> C[Bob posts reply W2]
    A --> D[Partition A replica lags]
    C --> E[Partition B replica catches up]
    D --> F[Charlie sees reply without question]
    E --> F
```

The question causally precedes the reply. Independent replication of partitions can create an inconsistent view even when each partition individually applies its own updates in order.

### Implementation

- Co-locate related data and writes on the same ordered partition when practical.
- Use a consistent snapshot that respects a common ordered replication history when available.
- Track dependencies between writes and delay visibility of a dependent write until its prerequisites are visible.
- In a partitioned system, a globally ordered log or causally consistent dependency tracking can provide suitable ordering, depending on the consistency guarantee and workload.
- A total-order prefix is stronger than simply respecting causal dependencies between related events. Causality need not impose an order on independent concurrent writes.

## Read-Your-Writes

After a client's write succeeds, that client must observe its own write (or a later version incorporating/superseding it) in subsequent relevant reads.

Example: a customer creates an order, then immediately opens the order list. Sending the list request to a lagging replica may hide the just-created order.

Options include primary routing for dependent reads, or waiting for the selected replica to reach a commit marker before reading with a fresh snapshot. See [[Replication Lag]] for the PostgreSQL example.

## Comparison

| Guarantee | What it protects | Violation | Typical technique |
| --- | --- | --- | --- |
| Read-your-writes | Visibility of the session's completed writes | My newly created order disappears from my list | Primary routing or commit marker |
| Monotonic reads | Progress across successive reads in a session | I observe v3 and later v2 | Sticky routing or session progress tracking |
| Consistent prefix reads | Ordering of visible writes in a history | A reply appears before its question | Ordered snapshots or causal dependency tracking |

A single stale read may satisfy all three guarantees when it respects the client's prior reads and writes and exposes a valid history prefix. These guarantees do not by themselves require the freshest global state.

[[Linearizability]] is stronger: it respects real-time precedence across clients. A read-your-writes guarantee alone cannot ensure that an independent consumer sees a producer's completed file upload.

## Practical Trade-offs

- Stronger read guarantees may incur coordination, waiting, extra session metadata or more load on the primary.
- Under replica failure or prolonged lag, the system may need to wait, route to a sufficiently current replica or return a retriable error rather than violate the requested guarantee.
- Synchronous versus asynchronous replication describes when writes are acknowledged. Read consistency additionally depends on replica application, query snapshots and routing.
- Replication format describes how changes are represented. It is a separate design choice from the observable read consistency guarantee.

## Mental Model

- Read-your-writes: I can see my own changes.
- Monotonic reads: my view of history never goes backwards.
- Consistent prefix reads: I see writes in a valid order without missing prerequisites.

## Related Concepts

- [[Replication Lag]]
- [[Read Replicas]]
- [[Database Replication Strategies]]
- [[Leaderless Replication and Quorum Consistency]]
- [[Version Vectors]]
- [[CRDT vs Operational Transformation]]
- [[Database Sharding]]
- [[PostgreSQL Transactions and Isolation Levels]]

# References

- Designing Data-Intensive Applications, replication chapter, sections on reading your own writes, monotonic reads, and consistent prefix reads.
- [PostgreSQL log-shipping standby servers](https://www.postgresql.org/docs/current/warm-standby.html)
- [PostgreSQL recovery information functions](https://www.postgresql.org/docs/current/functions-admin.html#FUNCTIONS-RECOVERY-INFO-TABLE)
- ChatGPT technical discussion, 2026-12-26.
