2026-12-26

Tags: [[3 - Tags/database|database]] [[3 - Tags/concurrency|concurrency]]

# CRDT vs Operational Transformation

## Core Idea

Conflict-free Replicated Data Types (CRDTs) and Operational Transformation (OT) allow clients to make local changes concurrently and subsequently converge without waiting for every edit to be globally acknowledged.

- OT transforms incoming operations to account for concurrent edits that have already been applied.
- CRDTs encode state or operations with deterministic merge semantics. A sequence CRDT typically uses stable element identifiers and ordering information instead of relying only on a changing numeric index.

Convergence means replicas that have incorporated the same updates produce equivalent state. It does not by itself guarantee correct business decisions, user intent in every edge case, linearizability, or immediate visibility of remote writes.

## The Conflict: Concurrent Text Edits

Alice and Bob start from the same text, ABCD. Using zero-based offsets:

- Alice inserts X at index 1 (before B), giving AXBCD.
- Bob deletes the character at index 2 (C), giving ABD.

If Alice applies Bob's original delete(2, 1), she deletes B instead of C and obtains AXCD. Bob applying Alice's insert(1, X) obtains AXBD. The same operations have produced different outcomes because their positions refer to the original document.

## Operational Transformation (OT)

Operations include the document context or base version in which they were generated. An OT system adjusts a concurrent operation against the intervening operations so that it can be applied accurately in its new context.

In the example:

| Replica | Local operation | Incoming operation | Transformed operation | Result |
| --- | --- | --- | --- | --- |
| Alice | insert(1, X) | delete(2, 1) | delete(3, 1) | AXBD |
| Bob | delete(2, 1) | insert(1, X) | insert(1, X) | AXBD |

```mermaid
flowchart TD
    A[ABCD] --> B[AXBCD - Alice inserts X]
    A --> C[ABD - Bob deletes C]
    B --> D[Transform deletion index 2 to 3]
    C --> E[Insertion stays at index 1]
    D --> F[AXBD]
    E --> G[AXBD]
```

The delete index moves one position to the right because X was inserted earlier in the text. Bob's deletion was after Alice's insertion position, so her index can remain unchanged.

A common centralized OT protocol:

1. Clients apply local edits optimistically and submit them with a base revision.
2. A server sequences incoming operations and transforms outdated operations against relevant intervening edits.
3. The server broadcasts accepted operations with revisions.
4. Clients reconcile remote edits against any local outstanding edits and acknowledge the committed revisions.

OT does not inherently require a central server, but centralized sequencing simplifies the coordination protocol used by many implementations. Disconnected clients can also queue changes and reconcile them on reconnect. Complicated concurrent operation combinations, tie-breaking, transformation functions, and history management require careful correctness design. Example: ShareDB and its OT type plugins.

## Conflict-free Replicated Data Types (CRDTs)

A sequence CRDT uses persistent logical identities for elements, with deterministic ordering and deletion semantics. A text editor still exposes numerical offsets to the user. The CRDT translates those offsets into its internal references.

Illustrative initial state:

| Element ID | Value |
| --- | --- |
| a | A |
| b | B |
| c | C |
| d | D |

Alice creates a new uniquely identified element x, positioned relative to a and b. Bob deletes element c.

```text
Alice: insert(id=x, between=a,b, value=X)
Bob:   delete(id=c)
```

These operations are a conceptual illustration, not a specific CRDT API. Real algorithms may use predecessor links, origin references, position identifiers, tombstones and/or other metadata.

Alice merges the deletion of c into AXBCD. Bob merges the insertion of x into ABD. Both obtain AXBD.

```mermaid
flowchart TD
    A["ABCD: stable IDs a,b,c,d"] --> B["Alice inserts x between a,b"]
    A --> C["Bob deletes c"]
    B --> D["Merge deletion of c"]
    C --> E["Merge insertion of x"]
    D --> F[AXBD]
    E --> G[AXBD]
```

If two users insert different elements into the same gap, the CRDT has a deterministic ordering rule based on its identifiers and metadata. All replicas choose the same order when they have the same updates. This rule need not match every user's preferred ordering.

Sequence CRDTs are useful in local-first editors that may sync through a server or peer-to-peer network. Examples include Yjs and Automerge. Yjs document updates can be combined, delivered in different orders and reapplied without changing the converged result; the implementation handles dependencies and duplicate updates.

## CRDT Variants and Merge Properties

CRDT is a family of data types, including counters, registers, sets, maps and sequences.

### State-based (CvRDT)

Replicas exchange state (or deltas in a delta-state variant). The merge is a join on a semilattice. Its essential properties are:

- Commutative: merge(A,B) = merge(B,A).
- Associative: merge(merge(A,B),C) = merge(A,merge(B,C)).
- Idempotent: merge(A,A) = A.

State must advance monotonically in the lattice ordering. The user-visible data can still decrease or be deleted, depending on the representation.

Example: a grow-only counter (G-counter) keeps a component for each replica. Starting from zero, Alice increments twice, producing {A:2, B:0}. Bob increments three times, producing {A:0, B:3}. Merge by componentwise maximum to get {A:2, B:3}; read by summing to obtain 5. Merging the same state again still gives 5.

### Operation-based (CmRDT)

Replicas exchange operations with suitable delivery and causal-context guarantees. Concurrent operations must commute under the design's assumptions. Depending on the CRDT, causal delivery, deduplication or dependency buffering may be required. Arithmetic increments commute but are not idempotent if a duplicate increment is applied twice. The three merge laws above are specifically properties of state-based joins (and of implementations that explicitly provide them), not arbitrary operation-based messages.

## Comparison

| Dimension | OT | CRDT |
| --- | --- | --- |
| Conflict resolution | Transform operations against concurrent operations | Deterministic merge rules built into data type |
| Text position | Commonly offsets relative to a revision | Commonly stable IDs and ordering references |
| Coordination | Often server-managed operation sequence | Supports decentralized or server-relayed synchronization |
| Offline editing | Possible with queued operations and reconciliation | Natural fit for local-first and long disconnections |
| Metadata/history | Revision and operation context/history | IDs, causal context, deletion metadata and possibly tombstones |
| Ordering requirements | Operations must be interpreted in the correct context | Depends on CRDT variant and transport; concurrent updates designed to converge |
| Complexity | Transformation correctness and protocol | Data structure, merge semantics, metadata and compaction |
| Libraries | ShareDB | Yjs, Automerge |

There is no universal CPU, memory or bandwidth winner. The number of participants, length and shape of edits, document size, offline history, encoding, operation retention, and garbage collection policy matter.

## Choosing a Strategy

- Consider OT for centrally coordinated rich-text or JSON collaboration, particularly where an established implementation already matches the document model.
- Consider CRDTs when users need ongoing local edits during network partitions, multi-device sync, or peer-to-peer collaboration.
- Prefer proven libraries and test adversarial delivery patterns, concurrent inserts/deletes, duplicates, reconnects and long offline sessions.
- For conflicting business updates, define the intended semantics. A last-writer-wins register may discard a concurrent update; a multi-value register preserves alternatives for application resolution; counters and sets have different merge rules.
- Some invariants, such as preventing double booking of a scarce resource or spending more than an account balance, may need coordination, explicit reservation/escrow mechanisms, or an authoritative transaction. A convergent text editor does not solve these problems automatically.

## Relationship to Replication and Consistency

[[Database Replication Strategies]] compares the representation of replicated changes in a leader-based database. OT and CRDT address the additional problem of reconciling concurrent edits, particularly when multiple clients accept local writes.

[[Replica Read Consistency Guarantees]] covers which versions readers may observe. Convergence alone does not provide monotonic reads, read-your-writes across arbitrary replica switches, or a globally ordered prefix. Those guarantees depend on session and system design.

[[Version Vectors]] can identify causal supersession and concurrency. The CRDT's merge rules determine how the concurrent data changes are reconciled.

[[Idempotency]] is related to duplicate handling, but a data type's merge properties do not make external side effects idempotent.

## Mental Model

- OT adjusts the coordinates of an edit as other edits change the document.
- A sequence CRDT attaches edits to stable identities and merges them according to deterministic rules.

# References

- Shapiro et al., [Conflict-free Replicated Data Types (2011)](https://pages.lip6.fr/Marc.Shapiro/papers/CRDTs_SSS-2011.pdf).
- Preguiça et al., [A Commutative Replicated Data Type for Cooperative Editing](https://www.cs.tufts.edu/~nr/cs257/archive/marc-shapiro/treedoc.pdf).
- [Yjs document updates](https://docs.yjs.dev/api/document-updates).
- [ShareDB introduction](https://github.com/share/sharedb/blob/main/docs/index.md).
- [ShareDB OT types](https://share.github.io/sharedb/types/).
- ChatGPT technical discussion, 2026-12-26.
