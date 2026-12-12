2026-12-12

Tags: [[agentic ai]], [[LLM]]

# Deferred Tool Loading in LangChain

## Core idea

Deferred tool loading is context engineering for agents with large tool catalogs. Rather than exposing all function descriptions and argument schemas to the model immediately, expose core tools and a discovery mechanism. Load relevant schemas only when needed. This is tool-schema discovery, not necessarily lazy initialization of Python objects, MCP connections or remote services.

## Execution flow

```mermaid
flowchart TD
    A[User request] --> B[Model sees core tools and search]
    B --> C[Search tool catalog]
    C --> D[Retrieve relevant tool schemas]
    D --> E[Model selects tool and arguments]
    E --> F[Validate permissions and execute]
    F --> G[Tool result]
    G --> H[Model continues or answers]
```

Example: a revenue question triggers discovery of query_revenue rather than exposing inventory, contracts, recommendation and every other business tool. A catalog of 100 tools at 300 tokens each costs 30,000 schema tokens upfront; five matching schemas cost 1,500 tokens, excluding search overhead. This illustrative 95% reduction is in schema tokens, not total billed tokens or latency.

## LangChain implementation

ToolSearchMiddleware was introduced in LangChain 1.6 and is documented as beta as of 2026-12-12. Mark tools with extras or list names/instances in searchable_tools. Non-deferred tools remain visible.

```python
from langchain.agents import create_agent
from langchain.agents.middleware import ToolSearchMiddleware
from langchain.tools import tool

@tool
def get_current_user() -> str:
    """Get current user information."""
    return "user_123"

@tool(extras={"defer_loading": True})
def query_revenue(region: str) -> str:
    """Retrieve revenue for a region."""
    return "Revenue: $500,000"

agent = create_agent(
    model="openai:gpt-6.1-sol",
    tools=[get_current_user, query_revenue],
    middleware=[ToolSearchMiddleware(loading="dispatch")],
)

agent.invoke({"messages": [
    {"role": "user", "content": "What is the revenue for AP?"}
]})
```

Example uses mock data; code has not been executed. Check installed versions and model availability.

## Loading strategies

| Mode | Execution mechanism | Trade-off |
| --- | --- | --- |
| bind (default) | Adds discovered tools to subsequent model requests | Direct calls, changing tool list |
| dispatch | Search returns schemas; generic call_tool executes named tool | Stable tool definitions, extra dispatch indirection |
| None (Python None) | Discovery only; another component executes tools | Useful for code interpreters |
| native | Provider-side discovery | Requires supported provider/model; no automatic client-search fallback |

In bind mode, discovered tools accumulate instead of being automatically unloaded. In dispatch mode the middleware records execution under the actual tool name for tracing and approval. Native mode delegates discovery to the provider; the catalog can still be transmitted to the API, so model-visible context savings should not be confused with HTTP payload savings. ProviderToolSearchMiddleware is also available for native discovery.

## Retrieval

Client-side search uses BM25 by default and returns up to five matches by default. Semantic retrieval can use EmbeddingToolRetriever with an embedding model or vector store. Custom retrieval can combine lexical and semantic ranking and filter by trusted metadata. Tool names, descriptions, capabilities and examples affect search quality.

```python
from langchain.agents.middleware import (
    ToolSearchMiddleware, EmbeddingToolRetriever,
)
from langchain_core.vectorstores import InMemoryVectorStore
from langchain_openai import OpenAIEmbeddings

store = InMemoryVectorStore(OpenAIEmbeddings(model="text-embedding-3-small"))
middleware = ToolSearchMiddleware(
    searchable_tools=["query_revenue"],
    retriever=EmbeddingToolRetriever(vectorstore=store),
    loading="dispatch",
)
```

## Relationship to prompt caching

See [[KV Cache and Prompt Caching]] and [[LLM Prefill and Decoding]].

Bind mode can alter the serialized tool-definition prefix after discovery. Dispatch keeps the exposed tool definitions stable and appends discovered schemas as tool results, improving the opportunity for shared-prefix reuse. Actual cache hits depend on provider serialization, cache eligibility and retention. Native search is provider-specific. Reduced model context can reduce prefill work, but discovery can add a model iteration and retrieval latency. Benchmark total cost and latency, not only the initial input size.

## Design alternatives

- Bind all tools: simplest for small catalogs.
- Pre-route with embeddings or metadata before the first model call: avoids a model-initiated search iteration but may miss tools needed later.
- Model-initiated discovery: useful for multi-step tasks whose required capabilities emerge during execution.
- Provider-native search: less application-side orchestration but greater provider dependence.

## Production engineering and evaluation

Use a small always-available core and defer specialized tools. For example, an enterprise data agent could discover inventory, forecasting, contract or SQL capabilities as needed. Filter discovery by user permissions and recheck authorization at execution; hiding a schema is not access control. Validate arguments and apply approval rules to sensitive actions. Avoid exposing internal or confidential tool metadata to unauthorized users.

Track retrieval recall@K (whether all required tools are among retrieved candidates, or fraction of required tools retrieved), task success, wrong-tool calls, argument validity, search iterations, cached-input ratio, billed input tokens and end-to-end p50/p95 latency. Evaluate both single-tool and multi-tool tasks, including ambiguous queries and unavailable capabilities. Compare against eager binding using the same workloads.

## Related notes

[[Context Engineering for AI Coding Assistants]]

[[KV Cache and Prompt Caching]]

[[LLM Prefill and Decoding]]

## References

- [LangChain ToolSearchMiddleware reference](https://reference.langchain.com/python/langchain/agents/middleware/tool_search)
- [LangChain prebuilt middleware documentation](https://langchain-ai.github.io/langgraph/tutorials/plan-and-execute/plan-and-execute/)
- [ProviderToolSearchMiddleware reference](https://reference.langchain.com/python/langchain/agents/middleware/provider_tool_search)
