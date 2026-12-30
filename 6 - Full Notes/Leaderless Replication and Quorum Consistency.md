2026-12-26

Tags: [[3 - Tags/database|database]]

# Leaderless Replication and Quorum Consistency

## Core Idea

In leaderless replication, a coordinator or client can send writes and reads to multiple replicas. A write quorum W specifies the number of successful write acknowledgements required. A read quorum R specifies the number of successful read responses required. N is the replication factor.

For strict quorums over the same fixed N replicas, R + W > N ensures the read set intersects the write set. For example, N=3, R=2, W=2 ensures at least one shared replica. If there is an already successful durable write, no conflicting newer writes, no loss of its state, and the reader correctly selects the most recent version, quorum intersection can expose that successful write to a subsequent quorum read.

The inequality is a property of sets, not a complete linearizable replication protocol. See [[Linearizability]] for the required real-time ordering guarantee.

## Partial Write and Non-Monotonic Read

N=3, R=2, W=2. Initially every replica stores X=100, version v1.

A client attempts to set X=200, version v2, but the write times out before it reaches two replicas. The new value is present only on A in this example.

| Replica | A | B | C |
| --- | --- | --- | --- |
| Value | 200 (v2) | 100 (v1) | 100 (v1) |

```mermaid
flowchart TD
    A[Write v2 reaches A only] --> B["Read quorum A,B returns v2"]
    B --> C["Read quorum B,C returns v1"]
    C --> D[Monotonic reads violated]
```

Both reads obtain R=2 responses. However, the first read sees a partially replicated newer version, and the next read can miss it. A timed-out operation has an uncertain outcome and is not necessarily rolled back.

A read overlapping an in-flight write presents a similar risk if it exposes a newer version before it has become sufficiently replicated. Returning an older value during an overlapping write is not inherently a violation of linearizability, but returning a newer version followed by an older one in completed sequential reads can be.

## Other Quorum Limitations

- Concurrent writes may produce divergent versions. A timestamp-based winner can be affected by clock skew. [[Version Vectors]] help identify causally newer and concurrent versions.
- In sloppy quorums, substitutes outside the key's normal replica set can break the expected overlap. Hinted handoff can deliver updates to their intended replica later.
- If replicas lose acknowledged durable state, membership/configuration changes or incorrect recovery are not appropriately coordinated, the overlap argument may no longer apply.
- Selecting the latest timestamp is not a causal conflict-detection or atomicity mechanism.
- Stronger quorum sizes trade latency and availability for the required acknowledgements.

## Blocking Read Repair

If the first read detects v2 on A and v1 on B, a blocking read-repair protocol can propagate v2 to a sufficient quorum and await the relevant acknowledgements before returning v2.

| Replica | A | B | C |
| --- | --- | --- | --- |
| After repair | 200 (v2) | 200 (v2) | 100 (v1) |

Any later strict read quorum of two replicas intersects the repaired set, assuming the same replica membership, durable state and correct version ordering. This prevents the particular backwards-read anomaly.

Cassandra documents blocking read repair as a way to provide monotonic quorum reads under its corresponding read-repair configuration. This property alone does not imply linearizability for arbitrary workloads. Background read repair or anti-entropy can improve convergence but does not by itself guarantee monotonic reads immediately after a read completes.

## Related Concepts

- [[Consensus and Quorum Coordination]] distinguishes leaderless quorum intersection from consensus-backed commitment, leader election and read confirmation.
- [[Database Replication Strategies]]
- [[Replica Read Consistency Guarantees]]
- [[Replication Lag]]
- [[Version Vectors]]
- [[CRDT vs Operational Transformation]]

# References

- Designing Data-Intensive Applications, replication chapter, leaderless replication and quorum limitations.
- [Apache Cassandra read repair](https://cassandra.apache.org/doc/latest/cassandra/managing/operating/read_repair.html)
- ChatGPT technical discussion, 2026-12-26.
