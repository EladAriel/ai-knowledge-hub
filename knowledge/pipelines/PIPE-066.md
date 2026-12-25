# PIPE-066: Pipeline: indexing — re-check only as many full vectors as each query needs, and scan exactly when a filter matches very few docs

## Summary

The indexing angle (Dec 20): keep the compressed vectors in memory, and re-check only as many full vectors as each query needs. When a filter matches very few docs (under about 1%), fall back to scanning just those docs exactly, so the graph search doesn't quietly lose recall.

## Details

The per-query rescoring tip comes from METH-398 (Turbopuffer dynamic vector rescoring); the narrow-filter tip goes with METH-399 (iPreGraph). This differs from earlier indexing angles (PIPE-011, PIPE-020, PIPE-029, PIPE-038, PIPE-048, PIPE-057), which were about alias switch and rollback, model upgrades, hybrid indexes with compression tuned on your data, filtering during the search, source IDs on derived items, and indexing relationships. The call-edge coverage eval is EVAL-075.

## Sources

- [Turbopuffer dynamic vector rescoring](https://turbopuffer.com/blog/dynamic-vector-rescoring)
- [iPreGraph paper (arXiv)](https://arxiv.org/abs/2612.25910)
