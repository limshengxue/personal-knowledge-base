2026-12-25

Tags: [[3 - Tags/software architecture|software architecture]] [[3 - Tags/agentic ai|agentic ai]] [[3 - Tags/data streaming|data streaming]]

# Durable Workflow Execution and Deterministic Replay

## Core Idea

A durable workflow is a long-running computation whose progress is persisted independently of the worker process. When a worker fails, a replacement can reconstruct progress and continue instead of losing everything in memory.

It combines durable execution history or checkpoints, scheduling, retry policies, and coordination with external effects. [[Write-Ahead Logging (WAL)]] provides a useful analogy: persist recoverable information before relying on volatile state. A workflow history is not literally the same thing as a database WAL.

## How Event-History Replay Works

Example AI workflow:

1. Retrieve documents.
2. Call an LLM.
3. Generate a report.
4. Send an email.

A simplified persisted event history:

```text
WorkflowStarted(input)
ActivityScheduled(retrieve_documents)
ActivityCompleted(retrieve_documents, document_refs)
ActivityScheduled(call_llm)
ActivityCompleted(call_llm, llm_output)
ActivityScheduled(generate_report)
-- Worker crashes --
```

In Temporal-style event-history replay:
- A replacement worker reconstructs orchestration state by running workflow logic against the recorded events.
- It obtains completed activity results from history instead of calling those activities again during replay.
- The engine coordinates any unfinished activity using its schedule, timeouts and retry policy. It does not necessarily run it immediately or know whether an earlier attempt is still executing.
- As new work completes, the engine persists new events.

## The Problem of Randomness and Nondeterminism

Replay runs workflow code again. For the same history, it must produce a compatible sequence of workflow commands. This is not equivalent to executing every external action again.

Bad example (illustrative pseudocode):

```python
import random

async def workflow():
    if random.random() < 0.5:
        await execute_activity("send_email")
    else:
        await execute_activity("send_sms")
```

Original run: random value 0.2, therefore schedules send_email.
Replay: random value 0.8, therefore attempts to schedule send_sms.

The existing history describes send_email, so the replayed commands no longer match. An engine such as Temporal may reject the replay for nondeterminism instead of silently changing the workflow's history.

Other sources of nondeterminism:
- Wall-clock reads (datetime.now / time.time).
- Fresh random numbers or UUIDs.
- Database reads, HTTP requests, filesystem reads.
- LLM calls, even with low temperature.
- Iterating through unordered collections where order affects scheduled commands.
- Race-dependent concurrency and deployment-time code changes.

## How to Make Replay Safe

| Nondeterministic operation | Safer workflow approach |
| --- | --- |
| Random branch / UUID | Use a replay-safe deterministic workflow API, or record the choice in an activity result |
| Current time | Use the engine's workflow clock |
| Wait | Use durable workflow timers |
| Database / HTTP / LLM call | Execute as an activity; reuse recorded result during replay |
| Parallel work | Use deterministic orchestration primitives and ordering |
| Workflow code update | Use compatible workflow versioning/patching and replay tests |

Example with a random choice in an activity:

```python
# Pseudocode, not a complete SDK example.
async def workflow():
    choice = await execute_activity("choose_channel")
    if choice == "email":
        await execute_activity("send_email")
    else:
        await execute_activity("send_sms")
```

The chosen channel is saved when the activity completes. On replay, the same recorded choice is returned. If the activity crashes before completion is recorded, it may be run again; no later workflow branch should have relied on an unrecorded result.

The key is not to eliminate randomness from the application. It is to make nondeterministic inputs to orchestration reproducible from the history, either by deterministic SDK facilities or persistence.

## Replay vs Retry vs Idempotency

| Concept | Meaning |
| --- | --- |
| Replay | Reconstruct workflow state from saved history; recorded activity results are reused |
| Retry | Run an activity again because the outcome is failed, timed out or not durably known |
| Determinism | Same workflow history produces compatible orchestration commands |
| Idempotency | Repeated execution of one logical operation does not apply its effect twice |

An activity may successfully send an email, charge an account or write to a database, then crash before the completion event is persisted. The engine sees an unfinished task, even though the external system already applied the effect. Retrying may duplicate it.

Use [[Idempotency]]: stable business operation IDs, transactional deduplication or receiver-side idempotency keys. Durable orchestration alone does not guarantee exactly-once external effects.

## Event History vs Checkpoints

- Event history stores what happened; replay reconstructs progress.
- Snapshot/checkpoint recovery stores execution state at selected boundaries, then resumes from the latest suitable boundary.
- Some designs combine these to bound recovery costs.
- Both require durable storage, consistent state transitions and careful handling of effects that fall between persistence boundaries.

LangGraph-style checkpointing primarily persists graph state at execution boundaries. Temporal-style event history primarily supports deterministic orchestration replay. Neither should be confused with a coding agent's local conversation or file rewind capability.

## Practical Design for AI Workflows

- Separate orchestration from potentially nondeterministic activities, especially retrieval, model invocations and tool calls.
- Persist the exact decision/output or an immutable durable reference needed by later steps. Avoid storing secrets or excessive payloads in workflow history.
- Use separate, meaningful activity boundaries so a failed report write does not ordinarily force an already recorded LLM call to be repeated.
- Choose stable identifiers for side effects, use bounded retries and timeouts, and reconcile ambiguous outcomes when necessary.
- Test crash scenarios: before scheduling, after scheduling, during an activity, after its external effect but before completion, and after completion.
- Replay representative existing histories in CI before deploying orchestration code changes.

## Related Concepts

- [[Write-Ahead Logging (WAL)]]
- [[Idempotency]]
- [[Event Sourcing]]
- [[Reliability and Fault Tolerance]]
- [[Overload and Retry Storms]]
- [[Agent Checkpointing and Recovery]]

# References

- Temporal Activity Definition: https://docs.temporal.io/activity-definition
- Temporal Activities: https://docs.temporal.io/activities
- Temporal Retry Policies: https://docs.temporal.io/encyclopedia/retry-policies
- Temporal Python replay testing: https://docs.temporal.io/develop/python/best-practices/testing-suite
- ChatGPT technical discussion, 2026-12-25.
