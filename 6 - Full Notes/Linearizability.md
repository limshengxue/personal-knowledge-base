2026-12-29

Tags: [[3 - Tags/database|database]] [[3 - Tags/concurrency|concurrency]]

# Linearizability

## Core Idea

Linearizability is a consistency guarantee in which operations on a shared object appear to take effect atomically at some instant between their invocation and response. The resulting sequential history must obey the object's specification and respect real-time precedence: if operation A finishes before operation B starts, A must appear before B.

A replicated storage system can therefore behave as though it had a single authoritative copy of an object, even though it maintains multiple replicas.

For a read/write register, a read must observe the latest write in that valid sequential history.

## Example: Video Upload and Asynchronous Transcoding

A web server uploads an original video to file storage and then sends a message to a queue. A video transcoder consumes the message, fetches the original video, transcodes it, and stores the output.

```mermaid
sequenceDiagram
    participant U as User
    participant W as Web server
    participant S as File storage
    participant Q as Message queue
    participant T as Video transcoder
    U->>W: 1. Upload video
    W->>S: 2. PUT original video
    S-->>W: Successful write acknowledgment
    W->>Q: 3. Send message with object key
    Q->>T: 4. Deliver message
    T->>S: 5. GET original video
    S-->>T: Return original video
    T->>S: 6. PUT transcoded video
```

The important dependency is that Step 2 must complete successfully before Step 3, and Step 5 starts only after Step 4. Consequently the original video's write completes before its read begins, even though two different clients perform these operations.

### Without Linearizability

Suppose file storage replicates objects asynchronously:

1. The web server writes video.mp4 to Replica A.
2. File storage acknowledges the completed write.
3. The web server publishes a message containing the object's key.
4. The transcoder receives the message and reads from Replica B.
5. Replica B has not yet received the object, so it returns an authoritative "not found" response.
6. Replication eventually catches up, but the transcoding attempt has already failed.

| Moment | Replica A | Replica B |
| --- | --- | --- |
| Before upload | Missing | Missing |
| Upload acknowledged | Video exists | Missing |
| Transcoder reads B | Video exists | Missing (stale read) |
| Replication catches up | Video exists | Video exists |

The message queue is working correctly. The failure arises because the file storage returns a stale state after the write has completed.

### With Linearizability

Once the upload operation completes, any subsequent successful read of the same object must observe the uploaded version or a later change, assuming the object has not been deleted or overwritten.

The storage service can route the read to an authoritative leader, coordinate with replicas, or wait until a suitable replica can answer. It need not synchronize every replica before acknowledging every write, provided it does not expose stale state contrary to the guarantee. If it cannot serve a correct read, it may block or return a service error rather than an authoritative stale result.

The linearizability guarantee applies to the file storage operations, not automatically to the entire upload-and-transcode workflow.

## Linearization Point and Concurrent Operations

A linearization point is the conceptual instant at which an operation takes effect. It must fall within the operation's invocation-response interval.

Assume X initially equals 0.

| History | Valid under linearizability? | Reason |
| --- | --- | --- |
| Write X=1 completes; read begins and returns 1 | Yes | Read observes completed write |
| Write X=1 completes; read begins and returns 0 | No | Read violates real-time precedence |
| Read overlaps write X=1 and returns 0 | Possibly | Read may linearize before the write |
| Read overlaps write X=1 and returns 1 | Possibly | Read may linearize after the write |
| One read returns 1, then another non-overlapping read returns 0, with no intervening write of 0 | No | No valid ordering can explain the backwards observation |

The key is that there must be **one consistent ordering for the whole history**, not a separate convenient ordering for each read.

Linearizability does not require a read to return the value existing at its response instant when another write overlaps it. It does require later non-overlapping operations to respect already observed progress.

## Why Read-Your-Writes Is Not Enough

In the video workflow, the writer and reader are different clients. A guarantee that the web server can read its own write does not guarantee that the transcoder can read it.

| Guarantee | What it provides |
| --- | --- |
| Eventual consistency | Replicas converge when updates stop and communication succeeds |
| Read-your-writes | A session observes its own completed writes or later versions |
| Monotonic reads | A session does not observe an older version after a newer one |
| Causal consistency | Causally dependent operations are observed in a compatible order |
| Linearizability | Operations respect real-time precedence across clients |

Causal consistency could satisfy this particular pipeline dependency without full linearizability, but only if the write's causal dependency is propagated through the queue (e.g. via an appropriate commit/version marker) and the storage read enforces it. The mere existence of a queue does not automatically transfer a storage system's causal context across clients.

See [[Replica Read Consistency Guarantees]].

## Linearizability vs Serializability

| Property | Linearizability | Serializability |
| --- | --- | --- |
| Main concern | Consistency of operations on shared objects | Isolation of transactions |
| Required ordering | Valid sequential history respecting real time | Equivalent to some valid serial transaction execution |
| Must respect completed-before-started ordering? | Yes | Not necessarily |
| Prevents cross-object write skew by itself? | No, if only individual object operations are linearizable | Yes, for transactions enforcing the relevant invariant |

Strict serializability combines transaction serializability with real-time precedence. It can be understood as linearizability of transactions treated as operations on an abstract database state.

See [[PostgreSQL Transactions and Isolation Levels]].

## Implementation and Trade-offs

- A single authoritative leader may serve linearizable operations if leadership, replication/commit, reads and failover are coordinated correctly. Merely routing to a node that believes it is the leader is insufficient.
- Consensus-backed replicated state machines can order updates. Reads must also confirm they observe the necessary committed state (e.g. through a suitable read barrier or correctly implemented leader-lease protocol). See [[Consensus and Quorum Coordination]] for majority commits, leadership changes, read barriers, and CAS.
- Quorum intersection alone (R + W > N) does not establish linearizability. Partial writes and read visibility can still produce backwards observations. See [[Leaderless Replication and Quorum Consistency]].
- In a partition, a system cannot simultaneously guarantee linearizability and CAP availability for all requests to non-failing nodes. A linearizable service may need to block or reject operations on a disconnected side rather than return an incorrect result.
- Linearizable reads do not by themselves guarantee multi-operation atomicity, durability, exactly-once effects, or that a client can tell whether a timed-out write committed.

## Application Design: The Queue Is a Separate Problem

The sequence "write file, then publish message" is a dual-write workflow. Even with linearizable file storage, the web server could crash after successfully storing the video but before publishing the message. The video would exist without a corresponding transcode job.

A separate recovery or coordination mechanism is required, such as:
- Durable workflow state and a reconciler that detects uploads missing a processing job.
- A transactional outbox when the job record and outbox message can be committed together in one transactional database. Object storage upload is still outside that database transaction unless a specific integration provides atomicity.
- Idempotent processing and deterministic output keys to handle duplicate queue deliveries.

These mechanisms address delivery and workflow correctness rather than storage visibility. See [[Idempotency]].

## Practical Use Cases

- File storage reads after another service publishes a reference to a newly written object.
- Atomic compare-and-set and unique resource allocation.
- Distributed lock acquisition and leader election.
- Generation of ordered ownership epochs used by [[Zombie Processes and Fencing Tokens]].

Physical clock synchronization does not create linearizability; the protocol must enforce the observed ordering. See [[Monotonic Clocks and Time-of-Day Clocks]].

## Mental Model

> Once a write finishes, any subsequent successful read of that object must see that write or a later one. Concurrent operations may be ordered either way as long as the entire history has a single valid real-time-respecting interpretation.

# References

- Designing Data-Intensive Applications, 1st edition, Chapter 9: Consistency and Consensus (linearizability and cross-channel timing dependencies, including asynchronous image/video processing).
- Herlihy, M. P., and Wing, J. M. (1990). Linearizability: A Correctness Condition for Concurrent Objects. ACM Transactions on Programming Languages and Systems.
- ChatGPT technical discussion and user-provided video-transcoding architecture diagram, 2026-12-29.
