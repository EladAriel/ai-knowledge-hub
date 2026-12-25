# METH-398: Turbopuffer: rescore only as many vectors as each query needs

## Summary

Problem: compressed (quantized) vectors are fast but approximate, so search re-checks the top candidates against the full vectors on disk. A fixed number of re-checks wastes disk reads on easy queries, or misses results on hard ones. Solution: Turbopuffer uses RaBitQ, a compression method that gives an error range for each vector. Each query stops re-checking once its top results are safe. Numbers: on about 20 pinned namespaces, median (p50) latency dropped by almost 30%. On a separate 750-node customer cluster, disk reads fell by more than 4x, from about 1.25 GB/s to about 300 MB/s. Recall stayed above 90%. Caveat: Turbopuffer is a closed hosted service, and these are its own numbers. Open-source Weaviate 1.41 caps how many candidates it re-checks, but it doesn't adjust per query the way Turbopuffer does. Next: check whether your vector store lets you control how many candidates get re-checked, or uses a fixed number. Who adopts: architects, devs.

## Details

Reported Dec 20 (stage: indexing). The indexing practice in PIPE-066 builds on it.

## Sources

- [Turbopuffer engineering blog, Dec 15](https://turbopuffer.com/blog/dynamic-vector-rescoring)
- [Weaviate 1.41 release](https://weaviate.io/blog/weaviate-1-41-release)
