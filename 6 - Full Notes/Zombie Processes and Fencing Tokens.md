2026-12-29

Tags: [[3 - Tags/database|database]] [[3 - Tags/concurrency|concurrency]]

# Zombie Processes and Fencing Tokens

## Core Idea

In a distributed system, a **zombie process** is a worker or former leader that continues operating after its authority has expired or been transferred to another process. It may still be alive, but its ownership is stale. This is different from a Unix zombie process (a terminated process whose exit status has not yet been collected).

A **fencing token** is a monotonically increasing ownership generation (epoch) issued whenever a new owner acquires authority over a resource. Every protected operation carries that token. The resource itself atomically rejects requests from older generations.

> A lease determines who should own a resource. A fencing token lets the resource reject old owners that still try to use it.

## Why Distributed Locks Alone Are Insufficient

Distributed locks often use a lease with an expiration time so that a crashed or unreachable worker cannot hold a lock forever. However, a coordinator cannot reliably distinguish a crashed worker from a slow or temporarily unreachable worker.

Possible causes of stale workers:
- Long garbage collection pauses or process suspension.
- Network partitions or delayed messages.
- CPU starvation, overloaded machines, or VM suspension.
- Leader failover while the former leader is still running.

Checking that a lease is still valid immediately before writing is insufficient: a process can pause after the check, and a request can be delayed in the network after it was sent.

Use an appropriate local monotonic clock for lease-duration measurement instead of subtracting wall-clock timestamps. This avoids wall-clock jumps, but does not solve process pauses, delayed messages, or coordinator failover. See [[Monotonic Clocks and Time-of-Day Clocks]] for clock semantics and limitations.

### Without Fencing

| Event | Worker A | Worker B | Shared resource |
| --- | --- | --- | --- |
| 1 | Acquires lease | Waiting | Initial state |
| 2 | Pauses; lease expires | Waiting | Initial state |
| 3 | Still paused | Acquires new lease | Initial state |
| 4 | Still paused | Writes new result | B's result |
| 5 | Resumes and writes stale result | Running or finished | A overwrites B's result |

The lock service may have correctly granted only one valid lease at a time, yet the data is corrupted because the storage system has no way to identify stale authority.

## How Fencing Tokens Work

Each successful new ownership grant obtains a strictly larger token for the same protected resource. For example, Worker A receives token 41 and Worker B receives token 42.

```mermaid
sequenceDiagram
    participant A as Worker A
    participant L as Lease coordinator
    participant B as Worker B
    participant S as Protected storage
    A->>L: Acquire lease
    L-->>A: Token 41
    Note over A: Long pause; lease expires
    B->>L: Acquire lease
    L-->>B: Token 42
    B->>S: Write with token 42
    S-->>B: Accepted; highest token = 42
    Note over A: Resumes as zombie
    A->>S: Write with token 41
    S-->>A: Rejected (41 < 42)
```

Storage maintains the highest fencing token it has accepted for the relevant resource and checks each write against it:

- Incoming token < highest accepted token: reject.
- Incoming token = highest accepted token: may accept another operation from the same ownership generation.
- Incoming token > highest accepted token: accept the newer generation and advance the recorded token atomically with the operation.

The token is not a timestamp, random UUID, password, or request ID. It represents a reliably ordered ownership epoch. It must not be reused or move backwards across coordinator restarts and failovers.

## Implementation Example: Publishing a Background Job Result

Imagine a scheduled forecast job that publishes results to a shared database. An old job may resume after its replacement has published a newer result. Protect the final publication, not just the scheduler.

Example PostgreSQL schema (assuming a row has already been initialized for each job key):

```sql
CREATE TABLE job_results (
    job_key text PRIMARY KEY,
    result jsonb,
    fence_token bigint NOT NULL DEFAULT 0
);
```

The coordinator grants a new epoch as part of serialized ownership acquisition. The worker passes that token to the storage operation:

```sql
UPDATE job_results
SET result = :result,
    fence_token = :token
WHERE job_key = :job_key
  AND fence_token <= :token
RETURNING fence_token;
```

If storage has already accepted token 42, a write carrying token 41 affects zero rows and must be handled as a rejected stale write (or a missing row, if initialization is not guaranteed). The comparison and mutation must happen atomically, not as a separate SELECT followed by an unconditional UPDATE. This example is conceptual parameterized SQL; use the parameter syntax of the actual driver.

For a multi-row output, stage results separately, then use a fenced transaction or conditional publication of a manifest/pointer. Every downstream mutation requiring protection must participate in the same fencing protocol.

### Token Generation

- A consensus-backed lock or lease service can maintain a durable counter or use a suitably ordered revision/epoch from the ownership-grant protocol.
- A database can serialize ownership acquisition and update an epoch counter in the same transaction.
- A simple process-local integer or wall-clock timestamp is unsafe across restarts, machines, or clock adjustments.
- A random lock-value UUID is useful for ensuring only the owner releases that lock, but does not establish which ownership generation is newer.
- An atomic counter alone is not sufficient unless issuance is correctly coupled to ownership acquisition, and the counter cannot roll back during failover.

## Important Limitation: When Does Fencing Take Effect?

In the standard highest-seen-token design, an expired owner may still write before the newer owner's token reaches storage. Once storage records the newer token, it cannot accept an older one again.

If the business rule requires old writes to stop before the new owner starts its critical work, first establish the new fence at the protected resource (atomically advance its accepted epoch), then perform work whose writes must carry that epoch. If strict rejection immediately upon lease expiry is required, additional enforcement tied to authoritative lease state is needed; fencing alone does not provide that property.

Fencing does not stop a zombie from computing, sending a request, or attempting side effects. It prevents a stale operation from being accepted by a participating resource. An external API, object store, or payment provider that cannot atomically validate ownership needs a different design, such as an authoritative fenced state transition, transactional outbox, or a downstream service with suitable conditional operations and idempotency. An outbox alone cannot fence an arbitrary external side effect.

## Related Mechanisms

| Mechanism | What it protects |
| --- | --- |
| Distributed lease | Coordinates temporary ownership and enables takeover after expiry. |
| Fencing token | Rejects mutations from older ownership generations at the protected resource. |
| [[Optimistic Locking]] | Detects updates based on a stale data version; related conditional-write technique but tracks data versions rather than ownership epochs. |
| [[Pessimistic Locking]] | Prevents conflicting operations within a lock's enforcement boundary. |
| [[Idempotency]] | Prevents duplicate effects from retries of the same logical request; it does not by itself reject stale owners. |
| [[Version Vectors]] | Represent causal history and concurrent writes, rather than assigning a single authoritative ownership order. |

Multiple operations from the same fencing token may still be duplicates or arrive out of order. Use per-operation idempotency keys, sequence numbers, or concurrency control where the application requires them.

## Practical Takeaways

- Use fencing when stale workers or former leaders can modify shared state: scheduled jobs, queue consumers, leader election, distributed locks, and resource controllers.
- A lock timeout provides liveness, not proof that the previous holder stopped executing.
- The protected resource must enforce the token check atomically, persist the accepted epoch, and prevent bypass via unfenced writes.
- Treat stale-write rejection as loss of authority; discard the result or reacquire authority through the proper protocol instead of blindly retrying.
- For correctness-critical workloads, test process pauses, delayed requests, coordinator failover, and attempts to publish from old ownership epochs.

# References

- Designing Data-Intensive Applications, 1st edition, Chapter 8: The Trouble with Distributed Systems (process pauses, leases and fencing tokens).
- [Martin Kleppmann — How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)
- ChatGPT technical discussion, 2026-12-29.
