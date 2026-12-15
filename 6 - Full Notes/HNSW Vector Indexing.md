# HNSW Vector Indexing

## Mental model
Hierarchical Navigable Small World builds a multilayer proximity graph. Upper layers contain fewer nodes and support long jumps; the bottom layer contains all nodes.

## Construction
For each inserted vector, randomly assign a maximum layer with exponentially decreasing probability. Starting from the entry point, greedily descend through upper layers. At layers where the new node participates, search for candidate neighbors using efConstruction, select a bounded set of diverse neighbors, and connect them. Existing neighbor lists may be pruned. Diversity helps avoid redundant links into the same local cluster.

## Query execution
Start at the highest-layer entry point. Move to a closer neighbor until no improvement is possible, then descend. At the bottom layer, use a candidate priority queue and a bounded result set to explore promising nodes, stopping when further exploration cannot improve the retained set under the search rule. Return top-k by distance.

## Parameters
- M: graph connectivity; higher usually improves recall but increases memory and construction cost.
- efConstruction: construction exploration width.
- efSearch: query exploration width; typically at least k. Higher generally improves recall at higher latency.

## Practical considerations
No centroid training is required. Incremental insertion is generally supported; deletion behavior depends on implementation. Graph edges add memory overhead. Search is approximate, not guaranteed logarithmic for arbitrary data.

## pgvector example
```sql
CREATE INDEX ON documents USING hnsw
(embedding vector_cosine_ops)
WITH (m = 16, ef_construction = 64);
SET hnsw.ef_search = 100;
SELECT id FROM documents
ORDER BY embedding <=> :query LIMIT 10;
```

## Related
[[IVF Vector Indexing]] · [[ANNOY Vector Indexing]] · [[Vector Indexing Algorithms Comparison]]

References: https://arxiv.org/abs/1603.09320 and https://github.com/pgvector/pgvector
