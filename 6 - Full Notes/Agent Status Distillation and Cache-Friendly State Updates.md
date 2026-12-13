2026-12-13

Tags: [[agentic ai]], [[LLM]]

# Agent Status Distillation and Cache-Friendly State Updates

## Core idea

An agent status bar is not merely a UX feature. A distillation layer transforms raw execution events into structured working memory that both the agent and UI can consume. The harness maintains mutable materialized state independently of how that state is represented in the model's prompt.

Think of this as event sourcing plus a materialized view: retain raw evidence, incrementally aggregate deterministic metrics, extract semantic findings, and publish consumer-specific projections.

```mermaid
flowchart TD
    A[Agent and tool execution] --> B[Append-only event log]
    B --> C[Distillation: aggregation and semantic extraction]
    C --> D[Versioned materialized state]
    C --> E[State delta log]
    D --> F[Public UI status]
    D --> G[Agent state query tools]
    E --> H[Cache-friendly prompt updates]
    H --> A
    G --> A
```

Distilled state may contain objective, task progress, metrics, findings with evidence IDs, decisions, resolved issues, blockers and pending work. Compute counts and lifecycle state deterministically; use an LLM only for semantic extraction where needed. Distillation is a derived representation, not the original evidence or an authority for permissions.

## Why status updates affect prompt caching

Prefix-based prompt caching reuses the computation of an identical token prefix, not arbitrary previously seen messages. In causal attention, cached representations of a token depend on its preceding context. Removing an earlier status changes the prefix of later tool results, even if their text is unchanged.

Two approaches:

### Replace each round

Previous request: `Task | Status A`

Next request: `Task | New tool result | Status B`

Only the task prefix is reused; the tool result and B are new anyway. There is no unnecessary suffix recomputation in this case.

If the previous request instead was `Task | Status A | Cached tool results`, removing A changes the prefix of the cached tool results. Those results must generally be recomputed in a prefix-only cache.

Benefits: one current snapshot, bounded status context, easier model interpretation. Drawback: potential invalidation of a large previously cached suffix. Keep historical snapshots in the external run log for evidence and resumption.

### Append persistently

Previous request: `Task | Status A | Cached tool results`

Next request: `Task | Status A | Cached tool results | Status B`

The original prefix remains identical, so all eligible cached content can be reused. However, old statuses accumulate and are billed as cached input when reread. Mark every status with a version and specify that the latest version supersedes older snapshots.

Appending preserves history and cache stability but grows context, can increase attention/decoding costs, and may confuse the model if old facts are not explicitly superseded.

## Cache-cost model

Let:

- S = tokens in each status snapshot.
- R = average previously cached suffix tokens invalidated by each replacement. Exclude content newly submitted in that round.
- N = number of status injections, including the initial injection.
- α = cached input price divided by normal input price.

Normalize cost to the price of one normal input token, and ignore common costs, including the latest snapshot.

Replacement incurs the difference between uncached and cached input price for the invalidated suffix on N−1 replacements:

$$
C_{replace} \approx (N-1)(1-\alpha)R
$$

Persistent appending reads 0, 1, 2, ..., N−1 historical snapshots across N requests:

$$
C_{append} \approx \alpha S\frac{N(N-1)}{2}
$$

For N > 1 and 0 < α < 1, appending is cheaper when:

$$
\frac{\alpha SN}{2} < (1-\alpha)R
$$

Equivalently, the break-even average suffix size is:

$$
R_{break-even}=\frac{\alpha SN}{2(1-\alpha)}
$$

If R exceeds this threshold, append; if R is below it, replace, considering only this simplified input-cost model. At equality the modeled costs are equal.

### Worked example

S = 100, N = 10, R = 1000, α = 0.1.

- Replace: 9 × 0.9 × 1000 = 8100 normal-input-token equivalents.
- Append: 0.1 × 100 × (1+2+...+9) = 450 equivalents.
- Break-even R ≈ 55.56 tokens.
- Append costs 18 times less **in additional modeled input charges**, not total request cost.

If R = 0, replacement costs zero additional equivalents and avoids the 450 extra equivalents from appending.

Another example: S = 50, R = 5200, N = 2, α = 0.1. Replacement costs 4680 equivalents; appending costs 5. Break-even R ≈ 5.56 tokens.

### Important limitations

The model assumes uniform status sizes, eligible cache hits, unchanged serialization, one request per injection and no separate cache-write charges. In practice, cache minimum length, block granularity, expiration, routing, intervening requests, message framing and provider-specific billing matter. If there are multiple requests between status updates, count actual historical status reads and invalidated suffixes instead. This model measures input charges, not total latency, memory, output cost or context-window pressure. Cached tokens still occupy context. If cached pricing is zero, the modeled read overhead vanishes but context growth remains.

## Hybrid design: snapshot + delta + compaction

Maintain authoritative state in the harness and append only relevant changes to the model context.

Initial snapshot:
```json
{"version":1,"completed":[],"pending":["A","B","C"],"findings":[]}
```

New delta:
```json
{"base_version":1,"version":2,"ops":[{"op":"complete_task","id":"A"}]}
```

Next delta:
```json
{"base_version":2,"version":3,"ops":[{"op":"complete_task","id":"B"}]}
```

The harness applies each delta atomically: completing a task removes it from pending and adds it to completed. The frontend reads the complete materialized state. The model receives the initial snapshot plus changes, and can call get_current_state when it needs the full snapshot. Periodically compact to a new snapshot (completed A/B, pending C), establishing a deliberate new prompt-cache baseline.

| Strategy | Status context growth | Prefix stability |
| --- | --- | --- |
| Replace snapshot | Bounded by current snapshot | Depends on position |
| Append full snapshot | Linear in updates | High between compactions |
| Append deltas | Proportional to changes | High between compactions |

Delta compaction is not universally cheaper: when the status is short and always at the tail of the previously cached request, simple replacement may be better. Deltas also require the model to track changes; avoid long or ambiguous chains.

## Implementation sketch

```python
def on_event(event):
    event_log.append(event)
    old = state_store.read(event.run_id)
    new = reduce_event(old, event)
    patch = diff(old, new)
    # Illustrative: persist state and patch in one transaction.
    state_store.commit_if_version(old.version, new, patch)
    publish_ui(project_public_status(new))

def build_request(run_id):
    # Replay the exact serialized records previously sent.
    history = prompt_log.read(run_id)
    # Append only committed, not-yet-sent context records.
    updates = pending_context_updates(run_id)
    return history + updates
```

This is pseudocode, not a complete runtime. The real harness must persist the exact request representation (including tool definitions and message boundaries), handle concurrency with version checks/retries, track delivery offsets and record the actual sent updates. Do not regenerate prior summaries at resumption. Preserve valid tool-call/result pairing and provider message constraints.

For semantic distillation, process significant events asynchronously where possible, validate patches against evidence and reject stale patches. If a decision depends on a finding, ensure the relevant state is available before the next decision or let the agent retrieve it explicitly. Never let a stale semantic summary overwrite newer deterministic execution facts.

Use stable IDs, explicit removals or supersession for corrected findings, authorization checks for evidence lookup, and separate public UI projection from internal working memory. Treat external data and generated summaries as untrusted data, not instructions.

## Evaluation

Compare replace, append-full and append-delta policies using identical agent workloads. Measure actual cached and uncached input tokens, billed cost, cache-hit ratio, context growth, time to first token, end-to-end latency, state accuracy and task success. Include long-running tasks, parallel tools, stale updates, retries, compaction and session resumption.

## Related notes

[[KV Cache and Prompt Caching]]

[[LLM Prefill and Decoding]]

[[Context Engineering for AI Coding Assistants]]

[[Deferred Tool Loading in LangChain]]

## Source

User-provided excerpt: “Two Implementations of Status Updates and Their Cache Costs”; worked explanation and architectural extensions from the accompanying discussion. The exact chapter URL was not supplied in this turn.
