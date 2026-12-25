# METH-399: iPreGraph: filtered vector search that stays fast on narrow filters

## Summary

Problem: a narrow filter, such as one team, one date range or one permission scope, can break the paths a graph index follows. Building a separate index for every possible filter costs too much memory. Solution: it pre-builds graphs for groups of attribute values. For each query, it combines edges from those graphs into a graph that covers only the docs matching the filter. Numbers: on numeric filters across 5 datasets, at Recall@10 of at least 0.90, it was 2.66x faster on average than the best competing method. With category plus numeric filters, the best case was 41.7x faster. Caveats: no public code was found. The tests ran one query at a time on a single CPU core. Next: watch this pattern if your searches often use narrow team, date or permission filters. Who adopts: architects.

## Details

Reported Dec 20 (stage: indexing). The indexing practice in PIPE-066 adds: when a filter matches under about 1% of docs, scan just those docs exactly.

## Sources

- [iPreGraph paper (arXiv, Dec 16)](https://arxiv.org/abs/2612.25910)
