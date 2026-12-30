2026-12-30

Tags: [[3 - Tags/database|database]] [[3 - Tags/concurrency|concurrency]]

# Consensus and Quorum Coordination

## Core Idea

Consensus is a distributed agreement problem: nodes propose values and must agree on one decision despite failures and message delays. Repeated consensus instances can establish a common committed operation log, which replicas apply in order as a replicated state machine.

A quorum is a set of sufficiently many participating nodes, not an agreement protocol on its own. With a fixed membership of N voting replicas, a majority is floor(N / 2) + 1. Any two majorities overlap in at least one replica. Consensus uses that overlap together with persistent voting, term/epoch, log and recovery rules to preserve decisions across leadership changes.

- **Safety:** no two nodes decide conflicting values for the same consensus instance; committed entries cannot be replaced by conflicting entries.
- **Liveness:** a decision is eventually reached when the protocol's progress assumptions hold (e.g. a reachable majority and sufficiently stable communication for leader-based consensus).
- A timeout or incomplete operation is not proof that its write was aborted.

## Why Write Quorums Are Necessary

Suppose a Raft-style cluster has three voting nodes, A (leader), B and C, all initially storing X=0.

An unsafe leader could acknowledge a write X=10 after storing it only locally. If A crashes before replication and B becomes leader, the acknowledged write may be missing.

Instead, the leader appends the operation to its log, replicates it to followers, and commits it according to Raft's commit rules (in the normal case, a current-term entry durably replicated on a majority). It applies the committed operation and acknowledges the client.

```mermaid
sequenceDiagram
    participant U as Client
    participant A as Leader A
    participant B as Follower B
    participant C as Follower C
    U->>A: Set X=10
    A->>A: Append log entry
    A->>B: Replicate entry
    B->>B: Persist entry
    B-->>A: Acknowledge
    Note over A,B: Majority: A + B (2/3)
    A->>A: Commit and apply
    A-->>U: Success
    A-->>C: Catch up later
```

| Stage | A | B | C |
| --- | --- | --- | --- |
| Initial | X=0 | X=0 | X=0 |
| Entry replicated | Stores X=10 entry | Stores X=10 entry | Not yet replicated |
| A commits and responds | Committed X=10 | Entry durable | May still be stale |
| A crashes | Offline | Eligible to lead | Can catch up from B |

A newly elected leader must contain all previously committed entries. The majority intersection ensures at least one voter knows about the committed entry; Raft's election log-freshness checks ensure a candidate missing that entry cannot win. Mere majority replication without those protocol rules is insufficient.

A follower can store an entry before learning that it has committed. Replication, commitment and application are different stages.

## Election Quorums and Split-Brain

A network partition separates A from B and C. Assume A was leader in term 1 and B becomes leader in term 2 after obtaining votes from B and C.

```mermaid
flowchart LR
    subgraph Minority
        A["A: old leader, term 1\n1 of 3"]
    end
    subgraph Majority
        B["B: elected leader, term 2"]
        C["C: follower"]
        B --- C
    end
    A -. "Partition" .- B
```

- A may still believe it is the leader and may accept requests or append tentative entries to its own log.
- A cannot obtain a majority, so it cannot commit new writes or safely acknowledge them as successful.
- B and C can elect a leader and commit new entries.
- When connectivity returns, A observes the higher term, steps down and reconciles its uncommitted log. Committed history is preserved.

It is not impossible for two nodes to temporarily believe they are leaders (in different terms). The key safety property is that they cannot commit conflicting histories. A majority cannot be obtained by two disjoint sets, and term/voting/log rules make majority intersection useful.

For side effects on external resources, consensus-backed leadership alone may not prevent delayed requests from an old leader; resource-side fencing can still be required. See [[Zombie Processes and Fencing Tokens]].

## Why Linearizable Reads Need Leadership and State Confirmation

A read does not necessarily modify anything, but it must not return a stale result that contradicts real-time precedence.

Using the partition above:

1. A has X=10 and still believes it is the leader.
2. B and C elect B as the new leader.
3. A client writes X=20 to B; the write commits and returns success.
4. A different client subsequently reads X from A.
5. If A returns X=10 as the current value, the history violates [[Linearizability]].

```mermaid
sequenceDiagram
    participant U as Writer
    participant B as New leader B
    participant C as Follower C
    participant A as Isolated old leader A
    participant R as Reader
    U->>B: Set X=20
    B->>C: Replicate
    C-->>B: Acknowledge
    B-->>U: Success
    R->>A: Read X after write completed
    A-->>R: X=10 (unsafe stale read)
```

A safe linearizable read must establish valid leadership/authority and ensure its serving replica has applied the necessary committed state. Just routing a read to a node that claims to be leader is insufficient.

Common approaches:

- **Log-based read:** commit the read or a suitable barrier in the consensus log and wait for the necessary entries to be applied.
- **Raft ReadIndex:** after establishing a current-term commit, confirm leadership with a quorum (typically via heartbeats), obtain a safe committed index, and wait until the serving replica applies through that index.
- **Batched confirmations:** multiple reads can share a quorum confirmation where the protocol safely establishes the required boundary for each read.
- **Leader leases:** under carefully defined timing, drift and election/lease rules, a leader may serve reads locally during a valid lease, without a fresh quorum round trip for each read.

A stale follower can still serve explicitly non-linearizable reads if the API offers that consistency level. A node unable to establish current authority must not return an authoritative stale result; it can redirect, block, or return an error.

**Nuance:** the requirement is sufficient quorum-backed authority and state evidence, not literally a separate majority network exchange for each read. A lease is not safe just because a local wall clock says it has not expired.

## Consensus vs Leaderless Quorum Replication

| Concept | Purpose |
| --- | --- |
| Write quorum | Require enough durable acknowledgements to establish replication evidence |
| Election quorum | Establish safe leadership with intersecting votes and log/term rules |
| Read quorum / authority confirmation | Establish a safe linearizable read boundary and sufficient applied state |
| Leaderless read/write quorum | Intersect read and write replica sets (e.g. R + W > N) |
| Consensus | Agree on a decision or committed log even through failures |
| Linearizability | Make operations appear atomic and respect real-time precedence |

A Dynamo-style R + W > N condition does not, by itself, order competing writes or prevent backwards observations caused by partially replicated writes. See [[Leaderless Replication and Quorum Consistency]] for the counterexample and blocking read repair.

Conversely, a linearizable register can be implemented with quorum algorithms such as ABD without needing a consensus-based log for every read/write; a plain read/write register is not a general linearizable CAS primitive. Consensus is a more powerful agreement abstraction.

## Relationship Between CAS and Consensus

CAS (compare-and-swap / compare-and-set) atomically updates an object only when its current value matches an expected value.

With a fault-tolerant linearizable CAS object initialized to null, each proposer attempts CAS(null, proposed_value). Only one non-null proposal can win. All participants can retrieve that winner, yielding one-shot consensus, assuming the CAS/read service makes progress in the stated failure model.

| Operation | Result |
| --- | --- |
| CAS(decision, null, 20) | Succeeds; decision=20 |
| CAS(decision, null, 10) | Fails |
| CAS(decision, null, 30) | Fails |

Conversely, repeated consensus can establish an ordered log of CAS commands applied deterministically by all replicas. If the initial state is X=5 and CAS(X,5,10) is ordered ahead of CAS(X,5,20), the first succeeds and the second fails. With appropriate response and read semantics this implements linearizable CAS.

This equivalence under suitable fault-tolerance and progress assumptions explains why a CAS-based distributed coordination scheme does not bypass the underlying agreement problem. Independent local CAS operations on different replicas do not provide distributed consensus.

## Failure Tolerance, CAP and Network Cost

For a fixed majority-voting cluster of 2f+1 nodes, the cluster can make progress despite up to f crash failures when a functioning majority can communicate and the other liveness requirements hold.

| Voting replicas | Majority | Tolerated unavailable replicas |
| ---: | ---: | ---: |
| 3 | 2 | 1 |
| 5 | 3 | 2 |
| 7 | 4 | 3 |

During a network partition, the minority side normally cannot complete committed writes or newly confirmed linearizable reads. It sacrifices availability to preserve consistency, which is the CP behavior described by CAP. If no majority can communicate, even the majority-based service may be unable to make progress. A valid lease can allow local reads only under its protocol's safety conditions.

When replicas are geographically distributed, write commits and other coordination may wait on cross-region network communication. Long RTTs and unavailable replicas affect latency and tail latency. A majority need not include every node or necessarily every region; placement determines how many acknowledgements can be obtained locally and which failures the deployment tolerates.

## Mental Model

> A write quorum proves enough replicas have stored an entry; election rules preserve committed history; a read barrier or safe lease proves the authority and state needed to answer a linearizable read. Quorum overlap supplies the evidence, while consensus rules make the evidence safe.

Logical timestamps can help order events but do not by themselves prove that a proposed update committed, that the serving leader is still authoritative, or that a read is fresh.

## Related Concepts

- [[Linearizability]]
- [[Leaderless Replication and Quorum Consistency]]
- [[Replica Read Consistency Guarantees]]
- [[Database Replication Strategies]]
- [[Zombie Processes and Fencing Tokens]]
- [[Monotonic Clocks and Time-of-Day Clocks]]
- [[Version Vectors]]

# References

- Designing Data-Intensive Applications, consistency and consensus chapter (user-provided excerpt; quorum confirmation, failover, and the CAS/consensus equivalence).
- Ongaro, D., and Ousterhout, J. (2014). In Search of an Understandable Consensus Algorithm (Raft).
- Attiya, H., Bar-Noy, A., and Dolev, D. (1995). Sharing Memory Robustly in Message-Passing Systems (ABD).
- ChatGPT technical discussion, 2026-12-30.
