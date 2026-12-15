# ANNOY Vector Indexing

## Mental model
Approximate Nearest Neighbors Oh Yeah uses a forest of randomized projection trees. Different trees partition the same vector collection differently.

## Index construction
Select two initial representatives and refine them with a randomized two-means procedure. For Euclidean distance, the intuitive split is the perpendicular bisector between representatives A and B. Let n=B-A and m=(A+B)/2. The sign of (x-m) dot n determines the side of the split. Actual splitting details depend on the metric. Recursively split until small leaves remain; repeat to build multiple trees.

## Query execution
Initialize a priority queue with tree roots. Use the query's signed splitting margins to prioritize branches, including alternatives near boundaries. Collect candidate IDs under the search budget, deduplicate, compute exact distances for candidates and return top-k. Multiple trees mitigate boundary errors: two nearby vectors separated in one tree may share a leaf in another.

## Parameters
- n_trees: build-time forest size; more trees generally improve recall and increase index size/build time.
- search_k: query-time exploration budget (default n_trees * requested neighbors); higher generally improves recall at higher latency.

Angular distance for nonzero vectors is sqrt(2*(1-cosine_similarity)); cosine similarity = 1 - distance²/2.

## Python example
```python
from annoy import AnnoyIndex
index = AnnoyIndex(768, "angular")
for i, v in enumerate(embeddings):
    index.add_item(i, v)
index.build(50)
index.save("documents.ann")
ids, distances = index.get_nns_by_vector(
    query, 10, search_k=1000, include_distances=True)
```

## Operational trade-offs
Read-only memory-mapped files allow processes to share OS page cache. Adding items after build is unsupported; rebuild when the corpus changes. Exact candidate scoring does not guarantee exact global nearest neighbors.

## Related
[[IVF Vector Indexing]] · [[HNSW Vector Indexing]] · [[Vector Indexing Algorithms Comparison]]

Reference: https://github.com/spotify/annoy/blob/main/src/annoylib.h
