# LLM Prefill and Decoding

Related: [[KV Cache and Prompt Caching]], [[Context Engineering for AI Coding Assistants]]

## Mental model

For a standard causal decoder-only transformer, inference has two logical phases:
- **Prefill:** process the prompt, construct per-layer KV caches, and obtain logits for the first generated token.
- **Decode:** feed each newly generated token through the model, reuse and extend the KV caches, and predict the next token.

## 1. Prefill

Assume "I love eating apples" consists of four tokens (illustrative). With hidden size 4096, the embedding matrix has shape [4, 4096]. Each layer projects its input hidden states into Q, K and V, applies causal attention, and passes contextual hidden states through residual connections, normalization and the feed-forward network.

```python
Q = X @ W_q
K = X @ W_k
V = X @ W_v
scores = Q @ K.T / sqrt(head_dim)
A = softmax(scores + causal_mask, dim=-1)
H_attn = A @ V
```

Simplified single-head example; real models use batched heads, positional encoding such as RoPE, and optimized attention kernels.

Causal attention visibility:

| Query / Key | I | love | eating | apples |
|---|---|---|---|---|
| I | yes | no | no | no |
| love | yes | yes | no | no |
| eating | yes | yes | yes | no |
| apples | yes | yes | yes | yes |

All prompt positions can be processed in parallel within a layer, while layers remain sequential. Each token's hidden state incorporates its permitted prefix. Its K and V are stored independently in every attention layer.

Why compute earlier queries if only the last token predicts the next token? Earlier attention outputs are needed to construct contextual hidden states that become the keys and values of subsequent layers. In principle, some final-layer work for earlier positions can be omitted when only final-position logits are needed, but standard prefill computes all positions.

At the final layer, the last hidden state is projected into vocabulary logits and a token is selected (sampling or greedy decoding). Suppose it is "and".

## 2. Decode

Feed "and" back as the only new input token. At each layer:
1. Compute its Q, K and V.
2. Append new K and V to the layer's existing cache.
3. Attend with the new query against all permitted cached keys and values.
4. Produce the new hidden state and pass it to the next layer.

The final hidden state predicts the next token, for example "bananas".

Past queries are not reused. Causal masking ensures that appending a token does not change prior token representations, so their keys and values remain valid.

```mermaid
flowchart TD
    A[Prompt tokens] --> B[Prefill: all prompt positions]
    B --> C[Per-layer KV cache]
    B --> D[First token logits and sampling]
    D --> E[New token]
    E --> F[Decode: one new position]
    C --> F
    F --> G[Extend KV cache]
    G --> C
    F --> H[Next token logits and sampling]
    H --> E
```

## 3. Hugging Face-style pseudocode

```python
# Illustrative greedy inference; assumes an uncached prompt.
outputs = model(input_ids=prompt_ids, use_cache=True)
cache = outputs.past_key_values
token = outputs.logits[:, -1, :].argmax(-1, keepdim=True)

for step in range(max_new_tokens):
    yield token
    if token.item() == eos_token_id or step + 1 == max_new_tokens:
        break
    outputs = model(
        input_ids=token,
        past_key_values=cache,
        use_cache=True,
    )
    cache = outputs.past_key_values
    token = outputs.logits[:, -1, :].argmax(-1, keepdim=True)
```

Single-sequence pseudocode; actual APIs may require attention masks, cache positions and model-specific cache objects.

## 4. Comparison

| Property | Prefill | Decode |
|---|---|---|
| New input positions | Entire uncached prompt | Usually one per sequence per step |
| Query length | Prompt length | 1 |
| Key/value length | Prompt length | Growing context length |
| Attention work (full attention, fixed head dimension) | O(n²) | O(n) per step |
| Parallelism | Across prompt positions | Sequential token dependency, batching possible |
| Typical bottleneck | Compute | Memory bandwidth |
| User latency metric | TTFT | TPOT / inter-token latency |
| Optimization examples | Prefix caching, FlashAttention, chunked prefill | KV cache management, batching, speculative decoding |

These are typical characteristics, not universal hardware guarantees. FlashAttention reduces memory traffic without changing the quadratic arithmetic complexity of full prefill attention. Speculative decoding can verify multiple candidate tokens in parallel.

For n prompt tokens and m generated tokens, ordinary cached generation needs n(n+1)/2 causal attention pairs during prefill and (m-1)n + m(m-1)/2 during subsequent decode steps, per head and layer. These counts are not total FLOPs or wall-clock latency.

## 5. Relationship to prompt caching

KV caching within inference avoids recomputing past token states during decode. Prefix/prompt caching reuses compatible KV states across requests, avoiding repeated prefill of a shared prefix.

If a 100,000-token prompt has a reusable 90,000-token prefix, only the remaining 10,000 positions need new forward computation, but those positions still attend to the cached prefix. For full attention, new attention work is proportional to p*s + s(s+1)/2, where p is cached prefix length and s is uncached suffix length.

Agent design implications:
- Keep stable system instructions and tool definitions at the beginning.
- Append new messages and dynamic context where practical.
- Avoid unnecessary changes to earlier serialized prompt tokens.
- Track cache-hit tokens, TTFT, TPOT, and cost separately.
- Cache behavior depends on model, provider, eviction policy and exact prefix compatibility.

## References

- [AI Agents in Depth — KV Cache-Friendly Context Design](https://bojieli.github.io/ai-agent-book/astro/book-en/chapter2/#kv-cache-friendly-context-design) — related context engineering reading.
- Technical explanation and pseudocode derived from the accompanying discussion of autoregressive transformer inference.
