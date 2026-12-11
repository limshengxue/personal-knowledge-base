2026-12-11

Tags: [[agentic ai]], [[LLM]]

# KV Cache and Prompt Caching

## Core distinction

KV cache avoids repeated computation during generation; prompt caching extends reuse across model requests by retaining eligible KV states for shared input prefixes.

| | KV cache | Prompt caching |
|---|---|---|
| Scope | Within a generation | Across requests |
| Reuses | Previous tokens' per-layer K and V | Previously computed prefix KV states |
| Main benefit | Faster autoregressive decoding | Less prefill work, lower TTFT and potentially lower input cost |
| Lifetime | Active sequence | Serving-engine retention policy |

## Transformer mechanics

For an input hidden-state matrix X, each attention layer computes Q = XWq, K = XWk, V = XWv.

$$
Attention(Q,K,V)=softmax(QK^T/\sqrt{d_k}+M)V
$$

M is the causal mask. A query retrieves information from visible keys and values. Earlier queries are not needed again after their attention outputs have been computed. Earlier tokens cannot see future tokens, so appending tokens does not alter their existing states.

### Prefill

For input [A, B, C, D], an ordinary uncached forward pass processes all four positions in parallel within each layer. Each layer stores its own K and V. Earlier query computations are necessary to construct contextual hidden states for subsequent layers. The final hidden state of D produces logits for the first generated token E.

### Decode

Feed E back into the model. Each layer computes Q_E, K_E and V_E, attends to cached K/V for A through D plus E's own K/V, then appends E's K/V to that layer's cache. The final hidden state predicts F.

For fixed hidden dimensions, full causal attention has quadratic prefill work in sequence length and linear attention work per cached decode step. The cache itself grows linearly with sequence length. It is not free: long-context decoding still reads historical K/V.

## Cross-request example

Illustrative agent requests:

```text
Request 1: [system + tools + history (8,000 tokens)] [new task (500)]
Request 2: [system + tools + history (8,000 tokens)] [different task (300)]
            |--------- eligible shared prefix ---------|
```

If the serving engine retains the common prefix, request 2 can reuse its per-layer KV states. Only the uncached suffix needs fresh processing (subject to implementation details). The suffix still attends to the prefix. It is not a response cache: the model generates a new answer.

With an illustrative 8,000 cached tokens out of 8,300 input tokens, the cached-token ratio is 96.4%. This is not a 96.4% latency reduction, since attention over cached tokens, scheduling, decoding and other overhead remain.

## Cache-friendly agent context

An early change can invalidate reuse of a long suffix, because later positions depend on earlier ones. Actual matching is on the model's serialized token prefix, not merely semantically equivalent messages.

```text
Less cache-friendly:
[changing timestamp] [instructions] [tools] [history]

More cache-friendly:
[instructions] [tools] [history] [latest timestamp/state]
```

Practical engineering checklist:
- Make stable instructions and tool schemas deterministic.
- Append new messages and tool results instead of rewriting earlier turns unnecessarily.
- Put volatile runtime information near the end, using appropriate message roles and preserving tool call IDs.
- Do not sacrifice correct context or security boundaries just to preserve caching.
- Treat compaction as a trade-off: it may break prefix reuse but reduce future context length and improve relevance.
- Cache availability depends on model/configuration, minimum length, cache block granularity, retention and isolation scope; discounts depend on provider billing.

## Illustrative harness

```python
def build_request(system, tools, history, runtime_state):
    return {
        "messages": [
            {"role": "system", "content": system},
            *history,
            runtime_state,  # correctly formatted, trusted state message
        ],
        "tools": tools,  # stable schema and order
    }
```

Keep the chat template, serialization and model configuration consistent. This is conceptual pseudocode, not a provider-specific cache API. Measure cached input tokens / total input tokens, streaming TTFT, output tokens/sec and effective input cost separately. Compare warm and cold requests with the same workload.

## Mental model

KV cache prevents recomputing the past while generating the next token. Prompt caching prevents recomputing an eligible shared past when starting a new request. Neither is persistent user memory, semantic retrieval, or a cache of generated answers.

## Related notes

[[Context Engineering for AI Coding Assistants]]

# References

- Bojie Li, AI Agents in Depth, Chapter 2 — [KV Cache-Friendly Context Design](https://bojieli.github.io/ai-agent-book/astro/book-en/chapter2/#kv-cache-friendly-context-design). Conceptual source; numerical examples, pseudocode and explanatory derivations are original illustrations.
