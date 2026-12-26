2026-12-26

Tags: [[3 - Tags/database|database]] [[3 - Tags/concurrency|concurrency]]

# Version Vectors

## Core Idea

A version vector records the causal history of a replicated object using a counter per relevant actor (often a replica or writer). It helps determine whether one version supersedes another or whether neither incorporates the other's updates.

A scalar version number is insufficient when independent writers can both increment version 1 to version 2. Physical timestamps can choose a last-writer-wins value but cannot establish causal dependence merely from their order.

## Example: Concurrent Writes

Two replicas share an initial object version, represented as [A:0, B:0]. Alice writes at A while Bob writes independently at B during a partition.

| Version | Value (example) | Version vector |
| --- | --- | --- |
| Initial | RM100 | [0,0] |
| Alice's write at A | RM200 | [1,0] |
| Bob's write at B | RM300 | [0,1] |

Neither new version contains the other writer's update.

```mermaid
flowchart TD
    A["Shared version [0,0]"] --> B["A writes [1,0]"]
    A --> C["B writes [0,1]"]
    B --> D[Detect concurrent versions]
    C --> D
    D --> E["Resolve and write at A: [2,1]"]
```

Each simplified actor increments its own component when it writes and retains the causal context it has observed. The counter must be assigned so a distinct write does not reuse an actor's event identifier. Replica receipt of an existing version is not itself a new user write.

## Comparing Versions

For vectors X and Y, treat a missing actor's component as zero. X dominates Y strictly if every component of X is at least the corresponding component of Y and at least one is larger.

| X | Y | Relationship |
| --- | --- | --- |
| [2,1] | [1,1] | X dominates Y |
| [2,1] | [2,3] | Y dominates X |
| [2,1] | [1,2] | Concurrent (incomparable) |
| [2,1] | [2,1] | Equal causal context |

Do not compare the sum, the largest component, or lexicographic order. Version vectors describe a partial order rather than a total chronological order.

```python
def compare_versions(x: dict[str, int], y: dict[str, int]) -> str:
    actors = x.keys() | y.keys()
    x_ge_y = all(x.get(a, 0) >= y.get(a, 0) for a in actors)
    y_ge_x = all(y.get(a, 0) >= x.get(a, 0) for a in actors)
    if x_ge_y and y_ge_x:
        return "equal"
    if x_ge_y:
        return "x_dominates"
    if y_ge_x:
        return "y_dominates"
    return "concurrent"
```

## Conflict Resolution: Shopping Cart Example

Start with an empty cart and vector [0,0].

1. Alice adds an apple at A and obtains [1,0].
2. Bob independently adds an orange at B and obtains [0,1].
3. When the versions are compared, neither dominates the other.
4. For this add-only example, merging the contents preserves both additions.
5. Merge causal context by taking the maximum for each component, [1,1].
6. A new resolved write at A receives [2,1] (assuming A's next counter is 2).

The resolved version dominates both inputs. Taking a component-wise maximum combines causal metadata but does not automatically merge values. The intended payload merge must be specified separately. A real shopping cart also needs semantics for removals, quantity changes and repeated additions.

Databases may retain concurrent versions as siblings until an application or a data type resolves the conflict. Last-writer-wins is another possible policy, with the cost of losing concurrent updates.

## Client Causal Context and Dotted Version Vectors

A read-modify-write client should carry the causal context returned by its read along with a subsequent write. A server receiving a write must distinguish the versions the client actually observed from other values that arrived at the same server.

A naive node-level counter plus a single shared version vector can be too coarse to attribute individual sibling values to the correct events. Dotted version vectors associate a specific actor/counter event (a dot) with a version, alongside its causal context. This allows a system such as Riak to distinguish more precisely which siblings a new write supersedes.

Version vectors and vector clocks are closely related logical-clock techniques. Vector clocks track ordering of distributed events more generally; version vectors are typically used to describe the update history of replicated state. Terminology varies in the replication literature.

## Trade-offs

- A causal relationship can be identified without synchronized physical clocks.
- Independent writes remain incomparable even if one happened later in wall-clock time.
- The metadata grows with the number of tracked actors, and safe actor retirement or compaction requires careful design.
- Version vectors do not guarantee latest reads, successful writes, linearizability, or correct application-level conflict resolution.
- Equal vectors indicate equivalent causal history under a correct protocol; they are not a general-purpose proof of payload equality.

## Relationship to Related Mechanisms

| Mechanism | Purpose |
| --- | --- |
| [[Leaderless Replication and Quorum Consistency]] | Choose how many replicas must acknowledge reads and writes. |
| Version vectors | Detect causal supersession and concurrent versions. |
| [[CRDT vs Operational Transformation]] | Use deterministic merge semantics or operation transformation to reconcile concurrent edits. |
| [[Replica Read Consistency Guarantees]] | Define constraints on histories or versions visible to readers. |

## References

- Designing Data-Intensive Applications, replication chapter, detecting concurrent writes.
- [Riak causal context](https://docs.riak.com/riak/kv/latest/learn/concepts/causal-context/)
- [Riak conflict resolution](https://docs.riak.com/riak/kv/2.0.4/developing/usage/conflict-resolution/)
- [Dotted version vectors in Riak](https://riak.com/posts/technical/vector-clocks-revisited-part-2-dotted-version-vectors/)
- ChatGPT technical discussion, 2026-12-26.
