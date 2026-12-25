2026-12-25

Tags: [[3 - Tags/software architecture|software architecture]] [[3 - Tags/database|database]]

# Idempotency

## Core Idea

An operation is idempotent when repeating the same logical operation has no additional intended effect after its first successful application. This does not necessarily require identical response bytes, timestamps or logs.

```text
f(f(state)) = f(state)
```

Setting a status to "complete" is naturally idempotent for that status. Incrementing a counter or sending an email is not naturally idempotent.

## Why Retries Need Idempotency

A timeout does not tell the caller whether the receiver failed before applying the effect or succeeded but lost the response.

```text
Caller -> request -> service applies effect
Caller <- response lost / worker crashes
Caller -> retry same request -> possible duplicate effect
```

This occurs in HTTP APIs, queues, Kafka consumers and [[Durable Workflow Execution and Deterministic Replay]].

## Idempotency Key Pattern

Assign a stable identity to the logical operation, such as `order-123:charge:v1`. Reuse it for every attempt, even after a restart.

The receiving service should:
- atomically claim the key using a uniqueness constraint or an equivalent concurrency-safe primitive;
- apply the mutation and record its completion/result atomically when both are in the same transactional store;
- return or reconstruct the original result on a duplicate;
- reject attempts that reuse a key for conflicting input;
- retain deduplication records for the required retry/replay window.

A naive check-then-insert has a race: two workers can see no record and both execute. A random key generated on every attempt is also wrong, because retries will look like new operations.

### Local transactional example

PostgreSQL-style pseudocode: assume a unique `operation_id` and all durable business changes are in the same database transaction.

```sql
BEGIN;

INSERT INTO processed_operations (operation_id)
VALUES (:operation_id)
ON CONFLICT DO NOTHING
RETURNING operation_id;

-- Application checks whether the insert returned a row.
-- If yes: apply the business mutation and record its result.
-- If no: return the previously recorded result without
-- applying the mutation again.

COMMIT;
```

The unique constraint and transaction must cover the claim and mutation. If the transaction rolls back, the claim rolls back too.

## External Side Effects and the Atomicity Gap

A local transaction cannot normally commit a remote email or payment API and the local completion record atomically.

- Prefer an external API that accepts and enforces idempotency keys.
- Use a stable business-operation key when deduplication must survive workflow restarts or new runs; a run-specific key only protects retries within that run.
- Transactional outbox: store an outgoing message alongside the business mutation in one local transaction; a relay delivers it later. Delivery may repeat, so the receiver still needs deduplication or idempotent processing.
- If a remote provider has no deduplication or suitable status lookup, exactly-once external effects cannot be guaranteed just by a local log. Choose between possible duplicates, possible missed effects, or reconciliation according to the business risk.
- Idempotency is not the same as determinism: determinism concerns repeatable computation; idempotency concerns repeated effects.

## Practical Use

- API POST requests with client-supplied idempotency keys.
- Upserts using unique business operation identifiers.
- Event consumers acknowledging messages only after durable processing.
- Workflow activities making external writes.
- Retrying an LLM call: recorded successful responses avoid replay calls, but retrying an unrecorded attempt may still incur duplicate model cost. Provider support determines whether that call can actually be deduplicated.

## Related Concepts

- [[Durable Workflow Execution and Deterministic Replay]]
- [[Race Conditions]]
- [[Unique Constraints]]
- [[Overload and Retry Storms]]
- [[PostgreSQL Transactions and Isolation Levels]]

# References

- Temporal Activity Definition: https://docs.temporal.io/activity-definition
- ChatGPT technical discussion, 2026-12-25.
