# IVF Vector Indexing

## Mental model
Inverted File Index (IVF) groups vectors around centroids and searches only promising groups.

## Index construction
1. Train k-means on representative embeddings to obtain nlist centroids.
2. Assign each vector to its nearest centroid.
3. Store vector IDs and representations in an inverted list for that centroid.

## Query execution
1. Compute distances from query to centroids.
2. Select the nearest nprobe centroids.
3. Scan their inverted lists and retain top-k candidates.

For one million vectors and 1,000 balanced lists, probing 10 lists scans roughly 10,000 vectors, plus centroid routing. Real lists may be imbalanced.

## Variants
IVF-Flat stores full vectors and computes exact distances within selected lists. IVF-PQ compresses vectors (often centroid residuals) into product quantization codes: split into subspaces, learn codebooks, store code IDs, and use lookup tables for approximate distances. PQ saves memory but introduces quantization error.

## Parameters and limitations
- nlist: number of partitions; changes require retraining/rebuilding.
- nprobe: number of lists searched; higher generally improves recall at higher latency.
- Boundary effects can hide nearest neighbors in unprobed lists.
- Distribution drift can make centroids stale; monitor recall and list imbalance.

## Example
```python
import faiss
index = faiss.IndexIVFFlat(faiss.IndexFlatL2(d), d, 1000)
index.train(training_vectors)
index.add(vectors)
index.nprobe = 10
distances, ids = index.search(queries, 10)
```
Use float32 arrays; normalize vectors if using L2 to rank by cosine similarity.

## Related
[[HNSW Vector Indexing]] · [[ANNOY Vector Indexing]] · [[Vector Indexing Algorithms Comparison]]

Reference: https://github.com/facebookresearch/faiss/wiki/Faiss-indexes
