2026-12-13

Tags: [[agentic ai]], [[LLM]]

# Context Compression and Reasoning Preservation in Agent Harnesses

Source: [AI Agent Book, Chapter 2 — Context Engineering](https://bojieli.github.io/ai-agent-book/astro/book-en/chapter2/), especially [Context Compression Strategies](https://bojieli.github.io/ai-agent-book/astro/book-en/chapter2/#context-compression-strategies). Based on the supplied chapter excerpt and accompanying explanations. Provider-specific behavior below is attributed to the chapter, not independently tested.

## Mental model

Context is the model's decision-time view, not the entire application state. The harness assembles instructions, tool definitions, user requests, observations, previous actions and task state. Compression should preserve the information required for future decisions while reducing repeated computation and context pressure.

Three goals:
- Control per-request length and cost, reserving capacity for future tools, reasoning and output.
- Consolidate facts, constraints, decisions, failures, evidence and open questions so that the model does not repeatedly reconstruct them.
- Sustain long-running tasks through explicit checkpoints and recoverable handoffs.

Context rot means degraded use of information as history grows; overflow means exceeding the context capacity. Context anxiety is premature task termination associated with perceived context pressure. These are distinct problems, and compression alone does not guarantee better performance.

## Compression versus distillation

Distillation creates actionable state proactively, even when the window is not full. Compression changes the representation of history to reduce its size. Both convert repeated work into reusable knowledge.

Example: 100 cage records contain 90 black cats and 10 white cats. Keep deterministic counts for aggregate questions, but retain indexed individual records to answer what is in cage 37. A summary is only sufficient for the questions its fields support.

Likewise, a research agent should retain facts with citations and unresolved conflicts; a coding agent should retain architectural decisions, touched files, test outcomes, failed hypotheses and remaining steps. Archive original evidence and provide retrieval tools.

See [[Agent Status Distillation and Cache-Friendly State Updates]] for the status bar as a materialized semantic state layer, deterministic aggregation, snapshot/delta strategies and cache-cost formulas.

## Batch compression and prompt caching

Prefix caching requires an eligible identical serialized token prefix. Changing a token early in the context can invalidate cached computation for later positions because later representations depend on earlier context. Actual reuse depends on model, chat template, tool ordering, cache granularity, retention and provider configuration.

Avoid rewriting a running summary on every iteration:

```text
Round 1: System | Summary V1 | A
Round 2: System | Summary V2 | B
Round 3: System | Summary V3 | C
```

Instead, freeze the summary and append recent messages until a meaningful compression boundary:

```text
Round 1: System | Summary V1 | A
Round 2: System | Summary V1 | A | B
Round 3: System | Summary V1 | A | B | C
Compaction: System | Summary V2 (V1 + A/B/C) | Recent tail
```

Only the compaction rebuilds the prefix from the replacement point. For 20 rounds with a compression every five rounds, there are four rather than twenty compression calls. This is an illustrative reduction in operations, not a measured 80% cost saving.

Batch when several large results have arrived, a task stage has finished, or the context budget is approaching its threshold. An alternative is append-only immutable summary segments followed by occasional higher-level compaction, analogous to LSM-tree compaction. Avoid excessive deltas or summary chains that force the model to reconstruct state.

Persist the exact previously sent summary or preview, rather than regenerating it on resume. Version changes and establish a new cache baseline deliberately.

A rough economic decision compares future savings from removing tokens against the summarizer cost, lost cache reuse and potential evidence retrieval/quality costs. More remaining rounds generally increase the value of compression. Context capacity and protocol correctness are hard constraints, not optional cost trade-offs.

## Reasoning preservation: compression is a protocol-aware state migration

Some providers return reasoning-related items that the harness must pass back during continuation. These may be plaintext fields, signed thinking blocks, or opaque encrypted items. Do not assume they are interchangeable or editable.

Example:

```text
Original: System | M1 | M2 | M3 | Reasoning R1 | Tool call | Tool result
Edited:   System | Summary(M1–M3) | Reasoning R1 | Tool call | Tool result
```

R1 was produced under the original prefix. Even a semantically equivalent summary can differ in serialized tokens and invalidate prefix-bound reasoning. A provider may reject the request or discard affected blocks, depending on the protocol. The model can still use retained evidence, but may need to reason again.

| Aspect | Prompt cache invalidation | Reasoning invalidation |
| --- | --- | --- |
| Lost resource | Reusable input computation | Prior reasoning continuity |
| Recovery | Prefill the changed suffix | Reason again or use supported compaction |
| Impact | Cost and latency | Potential task-quality degradation or API rejection |

The book describes Claude preserved thinking as checking signatures, originating model and, for certain models, the prefix including top-level instructions, tools and preceding messages. Prefix changes may invalidate subsequent thinking blocks. It also describes contiguous-range retention rules and provider-supported ways to change instructions/tools. These details are model-, account- and API-version-specific; check current vendor documentation before implementing.

Other protocol examples from the chapter:
- DeepSeek thinking mode: certain tool-calling modes require complete reasoning_content to be returned in order.
- Kimi and GLM: continuation rules govern retention of reasoning fields; GLM preserved-thinking configuration affects behavior.
- OpenAI Responses API: typed reasoning items and function calls/results can be continued using supported response chaining or manual replay; encrypted reasoning availability and requirements depend on configuration. Use provider-native compaction where supported.
- Chat templates can determine which prior reasoning is retained. An artificial user-role status message may be interpreted as a new user turn and alter reasoning retention; prefer supported context blocks or tool-result metadata where appropriate.

Never trim required reasoning in an active tool-use exchange merely to save tokens. Preserve complete call/result groups and original IDs. For manual whole-session summarization, prefer completed turns or explicit protocol-safe checkpoints; construct a valid new context with a handoff and omit affected reasoning only when the provider permits. Provider-native compaction/context editing is the alternative when available. Preserve original history securely for recovery and model switching, subject to retention policies; do not reinsert deliberately removed blocks into an edited continuation without protocol support.

## Six compression strategies from Experiment 2-10

The chapter reports a Kimi K3 research task with a configured 128K application budget and at most 15 rounds.

| Strategy | Main-agent cumulative tokens | Rounds | Character ratio |
| --- | ---: | ---: | ---: |
| No compression | 166,043 | 5 (stopped) | — |
| Individual summarization | 276,608 | 12 | 10.9% |
| Combined summarization | 93,449 | 10 | 4.3% |
| Context-aware summarization | 40,157 | 7 | 3.0% |
| Context-aware with citations | 222,992 | 10 | 4.1% |
| Adaptive windowing | 174,601 | 7 | — |

Interpretation:
- Individual summaries are easy to parallelize and preserve source boundaries, but may retain duplicate facts across pages.
- Combined summaries deduplicate and synthesize across sources.
- Context-aware summarization takes the active question and existing knowledge into account, targeting gaps rather than retaining everything.
- Citation-aware summaries should keep fact-to-source mappings, not merely a bibliography.
- Adaptive windowing delays compression until a budget threshold (80% in the example), batches unprocessed results and marks already compressed items to prevent redundant processing.

Do not infer universal superiority from this single run. The recorded baseline and adaptive strategy used a cumulative-input safeguard/trigger; the program was subsequently changed to use latest request size. A request's input determines context occupancy, whereas cumulative usage includes repeated history over multiple requests. Character ratios are not token ratios. Main-agent totals exclude separate summarization-model requests. Completion meant a final reply was produced, not necessarily a factually correct answer: the chapter notes contradictory employer claims across strategies. Evaluate factual accuracy, evidence validity, total billed usage and end-to-end latency separately.

## Five layers of production compression

1. **Tool-result budgeting:** Store full outputs externally; return a bounded preview, artifact ID, and retrieval interface. Freeze the sent preview.
2. **Pre-ingestion cleanup:** Remove irrelevant HTML/navigation, duplicated boilerplate and noise before entering context. Preserve source and trust metadata.
3. **API-level context editing:** Apply supported old-result or reasoning cleanup according to the provider contract.
4. **Archival stage summaries:** Consolidate completed steps, actions, results, decisions, citations and unfinished work into versioned checkpoints.
5. **Whole-session compaction:** When local cleanup is insufficient, construct a handoff summary and a new protocol-valid context or use native compaction. Bound retries; retain recoverable state on failure.

```mermaid
flowchart TD
    A[Raw tool output] --> B[Filter and budget before ingestion]
    B --> C[Stable preview and recent history]
    A --> D[External evidence store]
    C --> E{Budget or stage trigger?}
    E -->|No| F[Append next event]
    F --> C
    E -->|Yes| G[Check provider protocol and tool boundaries]
    G --> H[Batch archive or native compaction]
    H --> I[Versioned checkpoint and new cache baseline]
    I --> C
    D --> J[Retrieve evidence on demand]
    J --> C
```

## Harness implementation sketch

```python
async def maybe_compact(session, provider, budget):
    # Estimate this request, not total historical usage.
    input_tokens = estimate_serialized_input(session)
    trigger = input_tokens >= budget.soft_limit or session.stage_completed
    if not trigger:
        return

    # Reserve output, reasoning and expected next tool-result capacity.
    # Use provider-specific safe-boundary rules.
    if not provider.can_compact(session):
        return handle_budget_pressure_without_breaking_protocol(session)

    if provider.supports_native_compaction:
        new_context = await provider.compact(session.context)
    else:
        older, recent = select_complete_message_groups(session)
        summary = await summarize_for_task(
            older,
            goal=session.goal,
            state=session.distilled_state,
            preserve=["constraints", "decisions", "failures",
                      "evidence_ids", "unfinished_work"],
        )
        new_context = provider.build_valid_checkpoint(summary, recent)

    validate_context(new_context, provider)
    persist_versioned_checkpoint(session, new_context)
```

Pseudocode only. A production implementation needs token accounting for the actual serialized input, output reserve, atomic checkpoint persistence, bounded retries, exact replay, evidence retention and provider-specific validation of retained reasoning. If no safe compression boundary exists near a hard limit, use supported emergency compaction or pause with a recoverable checkpoint rather than sending an invalid/oversized request.

Keep four separate state types: raw conversation/execution log, distilled materialized state, model-visible prompt history, and provider-specific reasoning state. The UI can update immediately without forcing early-prefix edits. Do not blindly flatten structured roles or inject runtime state as a user message if that changes the provider's continuation semantics. Treat summarized external material as untrusted data.

## Broader Chapter 2 design checklist

- Stable system instructions and tool definitions at the front; dynamic observations and versioned state toward the end.
- Preserve role boundaries, tool IDs, result pairing and the chat template; validate and authorize calls in the runtime, not in the model alone.
- Organize prompts into explicit workflows, scoped rules, exceptions and verification. Use curated examples; keep deterministic calculations in code.
- Use progressive disclosure for Skills (metadata catalog, core workflow, references/scripts) and deferred tool schema discovery. Append newly loaded content where the protocol permits.
- Keep provenance through retrieval, distillation and compression. Source labels help distinguish untrusted data; execution authorization, sandboxing and confirmation enforce boundaries.
- Evaluate single-request occupancy, cumulative cached/uncached usage, summarizer usage, latency, task success, citation correctness and checkpoint recovery. Cache ratio alone is insufficient.

## Related notes

[[Agent Status Distillation and Cache-Friendly State Updates]]

[[KV Cache and Prompt Caching]]

[[LLM Prefill and Decoding]]

[[Deferred Tool Loading in LangChain]]

[[Context Engineering for AI Coding Assistants]]

## References

- [Chapter 2: Context Engineering](https://bojieli.github.io/ai-agent-book/astro/book-en/chapter2/)
- [KV Cache-Friendly Context Design](https://bojieli.github.io/ai-agent-book/astro/book-en/chapter2/#kv-cache-friendly-context-design)
- [Agent Status Bar](https://bojieli.github.io/ai-agent-book/astro/book-en/chapter2/#agent-status-bar-using-meta-information-to-manage-the-agent-trajectory)
- [Context Compression Strategies](https://bojieli.github.io/ai-agent-book/astro/book-en/chapter2/#context-compression-strategies)
