# Hierarchical Memory in AI Agents

## Core Idea

An agent needs three distinct classes of persistent records: trajectory, user long-term memory, and business state. They answer different questions: what happened, what is worth remembering about the user, and what must happen next. They are complementary responsibilities, not three cache tiers or necessarily three separate databases.

| Record | Purpose | Scope | Update model |
|---|---|---|---|
| Trajectory | Evidence of execution | Agent run/session | Append events |
| Long-term memory | Reusable user context | Cross-session, user-scoped | Extract, merge, correct, expire |
| Business state | Current workflow progress | Task/entity | Validated state transitions |

## How It Works

- **Trajectory:** chronological user messages, model outputs, tool calls and results. An append-only log preserves evidence. The harness selects or summarizes it for model context; the log itself is not the context window.
- **Long-term memory:** durable preferences, relationships, confirmed facts and meaningful past events. Retrieve only relevant, applicable records. Preserve provenance and distinguish stated facts from inferred preferences.
- **Business state:** authoritative workflow fields such as pending clarification, awaiting approval, awaiting payment, completed or failed. A program should enforce valid transitions rather than treating a model's recollection as proof of completion.

```mermaid
flowchart TD
    A[User request] --> H[Agent harness]
    T[Trajectory] --> H
    M[Long-term memory] --> H
    S[Business state] --> H
    H --> L[Model and tools]
    L --> T
    L --> V[Validated transition]
    V --> S
    T --> E[Memory extraction and consolidation]
    E --> M
```

## Example: Flight Booking

A user requests a Tokyo flight, prefers window seats and approves an ANA option. The trajectory records the dialogue, search results and booking API response. Long-term memory stores the window-seat preference and a dated trip record. Business state moves from searching to awaiting confirmation to booked only when the booking API confirms success.

In a later session, the question “Which flight did I book?” requires the booking record or trajectory evidence; “Which seat do I prefer?” requires user memory; “Should I retry payment?” requires current business state.

## Practical Engineering

An illustrative implementation uses an append-only events table keyed by run ID, a memory table keyed by user ID and memory ID, and a workflow table keyed by task ID with a state version. Use transactions or idempotency keys for external actions, and link extracted memories to their source event IDs. A memory extractor may run after the session; workflow state must be updated reliably as actions occur. Apply authorization to all three stores.

Do not retrieve the whole history on each turn. Build context from recent events, relevant memories and current authoritative task state. For expired or conflicting memories, resolve applicability before presenting them to the model.

## Trade-offs and Failure Modes

- A summary is cheaper than replaying raw history, but may lose evidence; retain the source log according to retention policy.
- Treating a historical intention as current workflow state can cause duplicate bookings or payments.
- Treating every tool output as permanent memory creates noise and may retain unnecessary sensitive data.
- Long-term memory can be stale even when semantically relevant. Scope and effective dates matter.
- Append-only design does not remove obligations to support privacy, deletion and retention.

## Related Concepts

- [[Types of Memory in AI Agents]]
- [[User Memory Storage Formats]]

# References

- [[Chapter 03 - User Memory]]
- [AI Agent Book, Chapter 3 — The Hierarchical Structure of Memory](https://bojieli.github.io/ai-agent-book/astro/book-en/chapter3/#the-hierarchical-structure-of-memory)
