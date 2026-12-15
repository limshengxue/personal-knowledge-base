# Vector Indexing Algorithms Comparison

## Core idea
Approximate nearest neighbor (ANN) indexes reduce candidate comparisons relative to brute-force O(Nd) search. They trade recall for latency, memory and build cost.

| Property | IVF | HNSW | ANNOY |
|---|---|---|---|
| Structure | Centroids and inverted lists | Multilayer proximity graph | Random projection forest |
| Routing | Closest centroids | Greedy graph navigation | Hyperplane traversal |
| Build parameter | nlist | M, efConstruction | n_trees |
| Query parameter | nprobe | efSearch | search_k |
| Incremental insert | Generally yes | Generally yes | No after build |
| Memory | Depends on compression | Graph overhead | Memory-mapped file support |

## Choosing an index
HNSW is a strong baseline for dynamic, low-latency RAG retrieval. IVF-PQ is useful when vector memory is a primary constraint. ANNOY is attractive for static snapshots shared across processes. These are starting hypotheses, not universal performance rankings.

## Evaluation
Build exact top-k ground truth with a flat index using the same distance metric. Recall@k = intersection of ANN and exact top-k divided by k. Measure p50/p95 latency, throughput, memory, disk size, build time and update costs. Sweep nprobe, efSearch or search_k independently and plot recall versus latency. For RAG, also measure labeled relevance (MRR, nDCG, recall) and answer quality: ANN recall alone does not measure semantic relevance.

## Related
[[IVF Vector Indexing]] · [[HNSW Vector Indexing]] · [[ANNOY Vector Indexing]]
