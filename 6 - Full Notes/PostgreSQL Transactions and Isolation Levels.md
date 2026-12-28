2026-10-03 15:43

Tags: [[3 - Tags/database|database]] [[3 - Tags/sql|sql]] [[3 - Tags/concurrency|concurrency]]

# PostgreSQL Transactions and Isolation Levels

## Core Idea
- A transaction puts operations within one commit or rollback boundary; it is not a mutex covering every concurrent request.
- Atomicity prevents partial execution. Consistency requires the resulting state to preserve constraints and business invariants.
- Isolation controls concurrent interaction. Durability concerns retaining committed results under the configured guarantees.
- The last-item example in [[Race Conditions]] shows why using transactions alone can still allow overselling.

## Database Transactions
A transaction treats a group of database operations as one unit of work that commits or rolls back together.

A purchase includes decrementing stock and creating an order. If the decrement succeeds but order creation fails, the database should not retain the half-finished state of reduced stock without an order.

- BEGIN: Start the transaction.
- COMMIT: Commit the transaction.
- ROLLBACK: Undo the transaction's uncommitted changes.

### Transaction Boundaries
A database transaction does not mean that only one request can execute the surrounding code. Isolation levels, query design, and locking determine concurrent behavior.

Database transactions also generally do not cover external systems:
- A database rollback does not retract an email that has already been sent.
- A database rollback does not automatically refund a payment already charged by an external provider.

External operations require additional idempotency, messaging, or compensation mechanisms. Database rollback is not a universal undo button.

## ACID Properties
ACID describes properties that correct, reliable transactions should satisfy. It should not be treated as four automatic, all-purpose features supplied entirely by the database.

### A — Atomicity
All database operations in the transaction take effect together or are rolled back together.

It asks: **Did only part of the operation take effect?**

“Atomic” here does not mean that execution can never interleave with another transaction.

### C — Consistency
A transaction should move the data from a state that satisfies constraints and business invariants to another state that satisfies those rules.

It asks: **Is the resulting state still valid?**

#### Why Is This a Separate Property?
Suppose accounts A and B each contain 100, for a total of 200. Incorrect transfer code:
1. Debits 20 from A.
2. Credits 30 to B.

The database can commit both operations together, satisfying atomicity. However, the total becomes 210, violating the invariant that this transfer must not create or destroy funds.

**Complete execution of incorrect logic is still incorrect.** This distinguishes A from C.

#### Who Is Responsible for C?
- The database enforces declared constraints, such as CHECK, UNIQUE, and FOREIGN KEY.
- The application must express correct business logic and use concurrency controls that preserve its business rules.
- The database does not automatically understand every rule in a requirements document or detect that a credit should have been 20 instead of 30.

For example, -50 is a valid numeric value. A declared CHECK (balance >= 0) constraint rejects an update to that balance. Without such a constraint, a transaction does not somehow infer that negative balances are forbidden.

Even CHECK (stock >= 0) does not prevent the overselling example from ending with stock = 0 and two orders. One valid field does not establish that the complete business state is valid.

ACID consistency concerns integrity and business invariants. **It is not replica synchronization or eventual consistency in distributed systems.**

### I — Isolation
Isolation defines what concurrent transactions can observe and how they may affect one another.

It asks: **How can another operation running concurrently affect mine?**

Isolation has different strengths. Starting a transaction does not automatically select the strongest level.

### D — Durability
Once a transaction is acknowledged as committed, its result should remain after recovery from a failure.

It asks: **Can an acknowledged result be lost?**

This guarantee depends on correct durability settings and reliable storage. It does not promise recovery after all storage is destroyed, and it does not replace backups.

## Isolation Levels
Isolation levels determine which concurrent changes transactions can observe and which anomalies the database prevents. The implementation details below refer to PostgreSQL.

### Read Uncommitted
The minimum guarantees associated with this level allow reading another transaction's uncommitted changes, which may later be rolled back. This is a dirty read.

PostgreSQL implements this level as Read Committed, so selecting it does not enable dirty reads.

### Read Committed
This is PostgreSQL's default isolation level. An ordinary query uses a statement-level snapshot: it sees data committed before that query began, as well as the transaction's own earlier changes.

For example, within one transaction:
1. The first stock query returns 10.
2. Another transaction changes stock to 9 and commits.
3. A second stock query may return 9.

Reading the same row again and observing a changed value is a nonrepeatable read.

Reading committed data does not make that data permanently current or guarantee that a later decision based on it remains valid.

#### Dirty Reads vs Dirty Writes

A dirty read consumes somebody else's **uncommitted** state. A dirty write overwrites somebody else's **uncommitted** state.

| Step | Transaction A | Transaction B |
| --- | --- | --- |
| 1 | UPDATE balance from 100 to 150; not committed | |
| 2 | | Ordinary SELECT would read 150 if dirty reads were allowed |
| 3 | | UPDATE balance to 200 before A finishes would be a dirty write if allowed |
| 4 | ROLLBACK | B's observation or overlapping write depended on a state that never committed |

Read Committed prevents these through different mechanisms:

- **Read visibility:** With MVCC, B's ordinary SELECT reads the previous committed version (100), rather than A's uncommitted 150. In a lock-based implementation, a reader can instead wait for the conflicting writer to finish.
- **Write exclusion:** A's UPDATE obtains a conflicting-write lock and normally retains it until COMMIT or ROLLBACK. B's UPDATE must wait or fail rather than overwrite the uncommitted row. If A rolls back, B can modify the restored committed state. If A commits, B can proceed against the committed new row (subject to its statement conditions).
- Dirty-write prevention is not unique to Read Committed: mainstream transactional engines also prevent dirty writes at Read Uncommitted.

Do not confuse dirty writes with lost updates: B may still overwrite A's **committed** change using an earlier read. The database serialized the writes, but the application made its decision from stale data.

In a traditional lock-based implementation, Read Committed generally releases shared read locks after reading (or at statement end, depending on engine); lock-based Repeatable Read retains shared locks on read rows until transaction completion. Both normally retain exclusive locks on modified rows until transaction completion. PostgreSQL instead uses MVCC for ordinary reads at both levels; it does not need transaction-long shared row locks to make reads repeatable.

### Repeatable Read
PostgreSQL uses a stable transaction snapshot established by the first non-transaction-control statement, not necessarily by BEGIN itself. A transaction can still see its own changes.

In the example above, both ordinary queries see 10 even if another transaction has committed 9.

#### How MVCC Provides Repeatable Reads

MVCC (multi-version concurrency control) keeps multiple versions of changed rows, with transaction visibility metadata. A snapshot is a logical rule for deciding which version a query may see, not a full copy of the database.

Suppose a row contains balance = 100 when A establishes its snapshot.

| Step | Transaction A (Repeatable Read) | Transaction B |
| --- | --- | --- |
| 1 | SELECT -> 100 (snapshot S1) | |
| 2 | | UPDATE balance = 150; COMMIT |
| 3 | SELECT -> 100 (same S1) | |
| 4 | COMMIT | |
| 5 | New transaction: SELECT -> 150 | |

```text
Versions of the row:
  v1: balance = 100 (visible to A's snapshot)
  v2: balance = 150 (committed after A's snapshot)

Read Committed: new SELECT -> new snapshot -> v2
Repeatable Read: new SELECT -> same snapshot -> v1
```

The old version remains available while existing snapshots need it. A transaction also sees its own modifications. Long-running snapshots can delay cleanup of old versions.

The key distinction: Read Committed refreshes the visibility boundary per ordinary SQL statement; snapshot-based Repeatable Read preserves it across ordinary reads in the transaction. Neither necessarily blocks competing writers just because an ordinary read occurred.

PostgreSQL's Repeatable Read also prevents phantom reads: concurrent commits do not change the matching row set observed by repeated queries with the same condition. It still does not provide all Serializable guarantees.

#### MVCC vs Snapshot vs Snapshot Isolation (SI)

These concepts belong to different layers, not competing approaches.

| Concept | Responsibility |
| --- | --- |
| MVCC (Multi-Version Concurrency Control) | Maintain multiple data versions and support visibility checks. |
| Snapshot | Define which committed versions are visible, plus the transaction's own changes. |
| Repeatable Read | A SQL isolation level; the minimum standard does not prohibit phantoms. Implementations differ. |
| Snapshot Isolation (SI) | Use a stable transaction snapshot AND prevent concurrent transactions from committing conflicting writes to the same item. |
| Serializable Snapshot Isolation (SSI) | Extend SI with checks for nonserializable read/write dependencies. |

MVCC is a mechanism, not an isolation guarantee. PostgreSQL uses it for ordinary Read Committed queries (fresh statement snapshot), Repeatable Read (transaction snapshot plus same-row write conflict detection, i.e. SI), and Serializable (SI plus dependency monitoring, i.e. SSI).

For example, A reads balance 100; B changes it to 150 and commits. A's next ordinary read sees 150 under Read Committed and 100 under SI. Both use versioned storage. The key difference is the lifetime of the visibility boundary.

Under SI, if A also tries to update that same row after B commits, the conflict rule rejects the stale concurrent write. First-committer-wins and first-updater-wins are ways to enforce this rule. A stable read view by itself is insufficient: an engine may use snapshots for reads yet use current-row locking for writes and accept stale fixed-value updates (e.g., InnoDB Repeatable Read). Do not infer SI from the names MVCC or Repeatable Read alone.

MVCC storage details vary. PostgreSQL keeps old tuple versions and reclaims obsolete versions using VACUUM; InnoDB uses undo history to reconstruct older versions and purges history when no longer needed. Long-lived snapshots can delay reclamation in either architecture.

| Anomaly | PostgreSQL Read Committed | PostgreSQL Repeatable Read (SI) | PostgreSQL Serializable (SSI) |
| --- | --- | --- | --- |
| Dirty read / dirty write | Prevented | Prevented | Prevented |
| Nonrepeatable read | Possible | Prevented | Prevented |
| Phantom read | Possible | Prevented | Prevented |
| Lost update in a concurrent read-modify-write transaction | Possible | Prevented | Prevented |
| Write skew | Possible | Possible | Prevented |

The lost-update guarantee assumes the read and write are in the same transaction; stale data obtained before the transaction remains an application concern. Serializable protection also requires the transactions participating in the invariant to use appropriate isolation/control.

#### Phantom Reads: When the Matching Row Set Changes

A nonrepeatable read is a change to the value or existence of a previously read row. A phantom read concerns a repeated query's predicate: concurrent committed changes cause a different set of rows to match.

Example: initially two pending orders exist.

| Step | Transaction A (Read Committed) | Transaction B |
| --- | --- | --- |
| 1 | SELECT COUNT(*) FROM orders WHERE status = 'pending' -> 2 | |
| 2 | | INSERT new pending order; COMMIT |
| 3 | Repeat the same query -> 3 | |

The newly matching order is the phantom. An existing row changing status or a matching row being deleted can also change the result set.

Why locking already-read rows is insufficient: the newly inserted row did not exist when A acquired its locks. Protecting a search condition requires protecting the relevant range/predicate, or using a stable snapshot for repeatable visibility.

- PostgreSQL Read Committed allows phantoms; each ordinary statement has a new snapshot.
- PostgreSQL Repeatable Read prevents this read anomaly by retaining its snapshot, although it does not stop other transactions inserting rows.
- Serializable protects against nonserializable dependencies involving predicates, not just different observed results. A stable snapshot can hide new rows and still allow inconsistent write decisions.
- Lock-based Serializable implementations can use key-range, gap or predicate locking to protect qualifying rows and potential new matches. PostgreSQL's SSI predicate locks are instead nonblocking dependency-tracking metadata.

Example of a predicate-based write anomaly: two transactions both observe no reservation for a room at the requested time and insert different reservation rows. Since neither overwrites the other's row, same-row conflict detection alone is inadequate. A suitable exclusion/unique constraint (depending on the invariant), a shared resource lock or Serializable isolation can enforce the booking rule.

#### Can Repeatable Read Still Allow Lost Updates?

A lost update occurs when two transactions read the same state, independently calculate their changes and one overwrites the other's committed result.

Suppose a counter is 100. A wants to add 10 and B wants to add 20. The intended final result is 130.

| Step | Transaction A | Transaction B |
| --- | --- | --- |
| 1 | SELECT value -> 100 | |
| 2 | | SELECT value -> 100 |
| 3 | Calculate 110 and UPDATE value = 110; COMMIT | |
| 4 | | Calculate 120 and UPDATE value = 120; COMMIT |

If both writes are accepted, final value = 120, and A's increment is lost. The writes need not overlap while uncommitted.

**Repeatable reads and lost-update prevention are different guarantees.** The former concerns what you see; the latter concerns whether a write derived from a stale observation is accepted. A stable snapshot alone does not make a read-modify-write operation safe.

The outcome also depends on the engine's implementation:

- PostgreSQL Read Committed: the above fixed-value update can succeed twice, losing A's increment.
- MySQL InnoDB Repeatable Read: ordinary SELECT uses a stable snapshot, but UPDATE operates on current rows with locking. Without a version condition or a locking read, B's fixed-value update can overwrite A's committed value.
- PostgreSQL Repeatable Read implements snapshot isolation with concurrent-update conflict detection. If B's snapshot predates A's committed change to the same target row, B's attempted update fails with a serialization error (SQLSTATE 40001), rather than silently overwriting it. Roll back and retry the whole transaction from fresh reads. This does not protect against a stale value obtained outside the transaction.
- A lock-based Repeatable Read that retains shared locks on the target rows may block competing writers or cause a deadlock when both readers try to upgrade to write locks. One transaction can be aborted and retried.

Do not treat the label Repeatable Read as a universal promise about lost updates. Classical snapshot isolation also rejects conflicting concurrent writes to the same item, whereas stable snapshot visibility alone does not imply that conflict rule.

#### Three Explicit Solutions to Lost Updates

**1. Atomic database operation — express the change, not the stale final value.**

```sql
UPDATE counters SET value = value + 10 WHERE id = 1;
-- Concurrent operation:
UPDATE counters SET value = value + 20 WHERE id = 1;
```

At PostgreSQL Read Committed, competing updates to the same row are coordinated and the waiting update applies its expression to the latest target version. Both additions survive; final value = 130. This avoids the gap between a client-side read and write. At stronger isolation, a conflicting update may need a transaction retry instead. Suitable for counters, simple arithmetic and other changes expressible inside one statement. A single atomic statement that blindly sets a stale constant is not enough.

**2. Conditional write — compare and set (optimistic concurrency control).**

```sql
-- Both clients originally read value = 100, version = 7.
UPDATE counters
SET value = 120, version = version + 1
WHERE id = 1 AND version = 7;
```

If A already changed the row and incremented its version to 8, B's stale condition fails at Read Committed (zero affected rows). Reread and recompute, retry with a bound, or return an edit conflict. Some isolation levels may instead raise a serialization error. The application must check the result and all relevant writers must maintain the version.

A conditional write can also enforce a business precondition directly, for example:

```sql
UPDATE products SET stock = stock - 1
WHERE id = 42 AND stock > 0;
```

Check affected-row count before creating an order in the same transaction. A version check detects intervening changes; a business predicate checks whether the intended operation is still allowed. They are related but not identical. See [[Optimistic Locking]] and [[Race Conditions]].

**3. Explicit locking — protect the read-modify-write sequence (pessimistic concurrency control).**

```sql
BEGIN;
SELECT value FROM counters WHERE id = 1 FOR UPDATE;
-- Compute new_value from the locked row in application code.
UPDATE counters SET value = :new_value WHERE id = 1;
COMMIT;
```

At Read Committed, when both clients follow this protocol, B waits for A's lock, then reads 110 and calculates 130. The lock spans the read, decision and write. With PostgreSQL Repeatable Read, a changed target may instead cause a serialization failure that requires retry. An ordinary MVCC SELECT is not blocked by the row lock; writers must follow the protected protocol or otherwise avoid blind stale writes. See [[Pessimistic Locking]].

| Approach | Core protection | Best fit | Cost / limitation |
| --- | --- | --- | --- |
| Atomic relative update | Execute the calculation on the current row | Counters, increments, simple state changes | Must express operation in database; contention still exists |
| Conditional write | Detect stale data or invalid precondition at update time | User edits, versioned state, stock reservation | Must inspect outcome; may retry or merge |
| Explicit locking | Prevent conflicting writers during protected read/decision/write | Complex short transactions | Waiting, deadlocks, lock scope |
| Database conflict detection | Abort concurrent conflicting updates | PostgreSQL Repeatable Read, stronger isolation | Whole-transaction retries; snapshot isolation still permits write skew |

Conditional writes and atomic operations can be combined. A multi-row invariant may need additional constraints, coordinated locks or Serializable isolation; protecting one row does not automatically protect an entire business rule.

#### Write Skew: A Stable Snapshot Does Not Guarantee Jointly Valid Decisions
Business rule: At least one of doctors A and B must remain on call.

1. A's transaction sees B on call and marks A off duty.
2. B's transaction sees A on call and marks B off duty.
3. The transactions modify different rows and may both commit.
4. Nobody remains on call, violating the rule.

This is write skew. Each decision looks reasonable within its own stable view, but the combined result is invalid.

| Step | Transaction A | Transaction B |
| --- | --- | --- |
| 1 | Read A = on, B = on | |
| 2 | | Read A = on, B = on |
| 3 | UPDATE doctors SET on_call = false WHERE id = 'A' | |
| 4 | | UPDATE doctors SET on_call = false WHERE id = 'B' |
| 5 | COMMIT | COMMIT |

Final state: A = off and B = off. Neither transaction overwrites the same row, so there is no lost update. Snapshot isolation's same-row write conflict rule does not catch the cross-row read/write dependencies.

If A really ran before B, B would see only one doctor on call and refuse to go off duty. If B ran before A, A would refuse. Therefore the observed outcome is not equivalent to either serial order.

Prevention:
- Use Serializable for every transaction participating in the invariant and retry aborted transactions.
- Explicitly lock all relevant existing rows before evaluating the invariant, in a consistent order (and consider new rows/predicates too).
- Materialize the shared invariant into a guard/resource row that every competing transaction locks or updates, then re-evaluate it using appropriate isolation and visibility.
- Prefer a database-enforced constraint where the rule can be expressed correctly.

| Anomaly | Conflict pattern |
| --- | --- |
| Lost update | Two read-modify-write operations overwrite the same item using stale values |
| Write skew | Transactions read overlapping state and write different items, violating a shared invariant |
| Phantom read | A repeated predicate query returns a different matching set |

A phantom read is a read phenomenon; a predicate-based write skew is a correctness failure. A transaction snapshot can prevent the former and still permit the latter.

### Serializable
Successful transactions must have an overall effect equivalent to some serial ordering of those transactions.

This does not physically limit all transaction execution to one at a time. PostgreSQL can execute transactions concurrently but may abort a transaction when conflicts make a safe outcome impossible. The application must retry the entire transaction.

#### Actual Serial Execution vs Serializable Isolation

Serial execution means there is no interleaving between transactions: one transaction runs from start to finish before the next begins. Serializability means the observable result is equivalent to a serial execution, even if the database actually interleaves transactions.

```text
Actual serial execution:
  [ A: read -> write -> commit ][ B: read -> write -> commit ]

Serializable concurrent execution:
  A: [ read -------- write ---- commit ]
  B:       [ read -- write ----------- abort/retry ]
```

Three major implementation approaches:

| Approach | Mechanism | Main trade-off |
| --- | --- | --- |
| Actual serial execution | One execution lane processes each transaction to completion | Simple local concurrency model, limited by lane capacity and stalls |
| Two-phase locking (2PL) | Acquire conflicting read/write and predicate/range locks; retain locks according to protocol | Waiting, lock management and deadlocks |
| Serializable Snapshot Isolation (SSI) | Use snapshots, track read/write dependencies, abort transactions when dangerous patterns threaten serializability | Dependency-tracking overhead and retries |

PostgreSQL Serializable uses SSI, not a single transaction execution thread. Its predicate-read tracking identifies when a concurrent write could have changed a prior read result. The database can abort a transaction to prevent unsafe histories, including write skew. A serialization failure is not a database crash; it is a correctness-preserving rejection.

#### How Serializable Snapshot Isolation (SSI) Detects Unsafe Histories

SI guarantees snapshot visibility and rejects same-item concurrent write conflicts, but it cannot prevent all cross-item dependencies. SSI retains SI and monitors dependencies that could make the committed outcome incompatible with any serial order.

A dependency arrow represents an ordering requirement in an equivalent serial history, not necessarily wall-clock execution order.

| Dependency | Example | Required apparent order |
| --- | --- | --- |
| WR (write-read) | T2 reads a version written by T1 | T1 before T2 |
| WW (write-write) | T2 writes the successor of a version written by T1 | T1 before T2 |
| RW (read-write anti-dependency) | T1 reads an earlier version or predicate result; concurrent T2 writes a change invisible to T1 | T1 before T2 |

The RW anti-dependency can point against the actual commit order. It includes predicate reads: an insert can conflict with a prior query that found no matching rows.

In the two-doctor write-skew example, T1 reads B on duty and writes A off duty; T2 reads A on duty and writes B off duty. This gives two opposed RW dependencies:

```text
T1 --rw (read B, changed by T2)--> T2
T2 --rw (read A, changed by T1)--> T1
```

T1 must precede T2 and T2 must precede T1 to explain both observations. A cycle means no equivalent serial order exists. SI accepts these disjoint writes; SSI rejects an unsafe combination by aborting a transaction.

SSI need not maintain or search the entire serialization graph. Every serialization anomaly under SI contains a dangerous structure of two consecutive RW anti-dependencies:

```text
T_in --rw--> T_pivot --rw--> T_out
```

With relevant overlap and commit-order conditions, this structure signals a possible cycle. PostgreSQL uses commit-order and read-only optimizations to reduce unnecessary aborts. It may still reject a history that could have been serialized, because a dangerous structure is a necessary but not sufficient condition for an actual cycle.

PostgreSQL tracks reads using nonblocking predicate-read markers (SIReadLock), at a granularity that can include tuple, page or relation, depending on the query plan. These markers help detect conflicts involving prior reads followed by writes; version metadata also helps detect a concurrent write that was invisible to a reader. Unlike blocking shared or range locks, SIReadLock does not itself block writes or cause deadlocks. Normal write locks still exist, so SSI is not entirely lock-free.

Practical implications:
- A serialization error (SQLSTATE 40001) requires rollback and retry of the entire transaction, including reads and decisions.
- SSI trades some dependency-tracking overhead and possible wasted work for concurrent execution without using blocking read locks to enforce serializability.
- Compare with lock-based Serializable: 2PL coordinates conflicting operations proactively, while SSI can abort potentially unsafe histories. Neither requires every transaction to execute physically one at a time.

#### Why Actual Single-Threaded Serial Execution Became Feasible

Traditional disk-oriented databases interleave transactions partly because a thread waiting for a random disk read could otherwise leave the CPU idle. Two workload/hardware changes made an alternative practical:

1. **Large, affordable RAM:** An OLTP dataset (or its active working set, including indexes and metadata) can fit in memory. Most record lookups and updates no longer stall on random disk I/O during execution.
2. **Short OLTP transactions:** Operational transactions typically read and update a small number of indexed records. Long scans and analytics can often run on separate systems or suitable read paths, rather than blocking the transaction lane.

A third architectural change is crucial:

3. **Stored procedures or complete transaction requests:** Instead of executing one SQL statement, waiting for the client to decide, then executing another, send the transaction logic and input parameters to the database together. Execute it without network round trips or user/external-service waits between statements.

```text
Interactive transaction:
  client -> SELECT -> client decision -> UPDATE -> client -> COMMIT
                    ^ network and application stalls

Stored procedure invocation:
  client -> [read -> validate -> write -> commit] -> client
             one uninterrupted transaction execution
```

If each transaction completes quickly without waiting on storage or clients, executing one at a time can be efficient. It removes much of the local concurrency-control bookkeeping, such as fine-grained transaction locks, lock contention and deadlock handling for transactions confined to the same execution lane.

Illustrative capacity calculation (not a benchmark): if one partition executes a transaction in 100 microseconds on average and there are no other bottlenecks, its ideal service capacity is 10,000 transactions/second. A single 1-second transaction can instead occupy the lane for as long as 10,000 of those short transactions, creating head-of-line blocking. Queues and tail latency rise sharply as utilization approaches saturation.

#### Scaling Serial Execution Across CPU Cores

One execution lane does not mean the entire database server must use only one CPU core.

- Partition the data, for example by customer ID or warehouse ID.
- Assign one serial transaction execution lane to each partition.
- Run transactions on independent partitions concurrently.
- Transactions that touch several partitions require coordination to preserve global serializability and atomicity. Local serial execution alone cannot guarantee global serializability.

```text
Partition 1 / Core 1: [T1][T4][T7]
Partition 2 / Core 2: [T2][T5][T8]
Partition 3 / Core 3: [T3][T6][T9]
                       each lane is serial; lanes run concurrently
```

This model is attractive when the workload can be partitioned so most transactions stay local; hot partitions, shared global indexes or cross-partition updates reduce scalability. H-Store is a representative research architecture for in-memory, partitioned OLTP with single-threaded partition execution and predeclared transaction procedures.

#### Limitations of Actual Serial Execution

- Memory capacity must include data, indexes and operational overhead; an in-memory system still needs a durability strategy (e.g., logging/checkpoints and/or appropriately durable replication). RAM alone does not provide durability.
- Disk misses, slow commits, long-running queries, network coordination and expensive application logic can stall the lane.
- Scaling by partitioning helps only when the data and workload can be divided effectively.
- Stored procedures reduce communication stalls; they do not themselves guarantee serializability if the engine runs procedures concurrently without adequate concurrency control.

Actual serial execution is a design choice, not the definition of Serializable. The conditions that make it viable are low transaction service time, little blocking I/O, minimized client interaction, and a workload with good locality.

#### Does It Solve the Last-Item Race?
Yes, provided the read, stock check, decrement, and order insertion are all inside the same Serializable transaction, and competing operations use appropriate concurrency controls too.

One possible sequence:
1. A and B both read stock = 1.
2. A decrements stock, creates an order, and commits.
3. B encounters a serialization failure and aborts.
4. The application retries B's transaction from the beginning and reads stock = 0.
5. B reports sold out instead of creating an order.

**Serializable does not necessarily prevent both transactions from initially reading 1. It prevents both purchases from committing unchanged when their combined outcome could not arise from a valid serial execution.**

#### Retry Boundaries
- Retry the entire transaction, including its reads and business decisions, not only the last failed SQL statement.
- Do not check stock outside the transaction and carry that stale decision into it.
- Bound retries and handle eventual failure; do not retry forever or pretend the operation succeeded.
- Do not repeat external charges, emails, or other side effects without appropriate safeguards.
- Serializable does not correct a transaction's own faulty logic, such as debiting 20 and crediting 30.

## Example
For a report that must keep a stable snapshot across multiple queries:

```sql
BEGIN ISOLATION LEVEL REPEATABLE READ READ ONLY;
SELECT albumid, title
FROM album
WHERE artistid = 1;

SELECT albumid, SUM(milliseconds) AS duration_ms
FROM track
GROUP BY albumid;
COMMIT;
```


## Correctness Decisions
- At read committed, two queries can observe different committed states even inside the same transaction.
- A single set-based query can avoid some cross-query inconsistencies, but it does not replace all concurrency controls.
- Snapshot stability alone does not enforce every cross-row business invariant.
- Keep transactions short and avoid waiting for user input while holding them open.
- Retry the entire transaction after a serialization failure, with bounded retries and safe handling of external side effects.
- PostgreSQL Repeatable Read can also produce serialization failures; retry handling is not exclusive to Serializable.

## Related Concepts
- [[Optimistic Locking]]: Reject updates based on stale versions.
- [[Pessimistic Locking]]: Acquire locks before protected reads and changes within one transaction.
- [[Connection Pooling]]: Reuse connections while preserving each transaction's connection and cleanup boundaries.
- [[Race Conditions]]: Fixed-value writes and conditional updates in the inventory example.
- [[Deadlocks]]: Transactions waiting for locks held by one another.
- [[SQL vs Application Business Logic]]: Choose the boundary between database and application rules.
- [[psql Workflows]]: Understand interactive transaction state.

# References
[[2 - Source Materials/Course/Backend Fundamentals 01 - Transactions and Concurrency|Backend Fundamentals 01 - Transactions and Concurrency]]
[[2 - Source Materials/Books/The Art of PostgreSQL/2 - Software Architecture|2 - Software Architecture]]
[[2 - Source Materials/Books/The Art of PostgreSQL/4 - Business Logic|4 - Business Logic]]
[[2 - Source Materials/Books/The Art of PostgreSQL/6 - Psql|6 - Psql]]
- [PostgreSQL Transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html)
- [PostgreSQL Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- [PostgreSQL Glossary](https://www.postgresql.org/docs/current/glossary.html)
- [PostgreSQL Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html)
- [MySQL 8.4: InnoDB Consistent Nonlocking Reads](https://dev.mysql.com/doc/refman/8.4/en/innodb-consistent-read.html)
- [MySQL 8.4: InnoDB Transaction Isolation Levels](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html)
- Designing Data-Intensive Applications, transactions chapter (weak isolation levels and preventing lost updates).
- Designing Data-Intensive Applications, transactions chapter (serializability and actual serial execution).
- [Low Overhead Concurrency Control for Partitioned Main Memory Databases (Jones et al., SIGMOD 2010)](https://www.cs.umd.edu/~abadi/papers/hstore-cc.pdf)
- [PostgreSQL wiki: Serializable — dependency model and SSI algorithm](https://wiki.postgresql.org/wiki/Serializable)
- Ports and Grittner, [Serializable Snapshot Isolation in PostgreSQL (VLDB 2012)](https://cse.buffalo.edu/adblab/people/zzhao35/teaching/cse707_fall21/ssi.pdf)
- ChatGPT technical discussions, 2026-12-27 and 2026-12-28.
