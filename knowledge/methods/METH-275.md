# METH-275: FlashRetrieve: exact keyword search on one GPU

## Summary

Agents send far more searches than people, so keyword search (BM25/SPLADE) becomes a bottleneck. FlashRetrieve does exact top-k keyword search on a GPU, and is installable with pip. Building the index doesn't need a GPU. It ran BM25 on MS MARCO in 39 µs per query, 14× faster than the best exact baseline, and about 150k queries/s when batched. It handles 134M passages with part of the index in CPU memory. Limits: academic benchmarks only. MIT license, 1 star, last pushed Dec 2 (seanmacavaney/flash-retr; arXiv 2612.04332).

## Details

Reported Dec 3. Next step: benchmark it against your current BM25 at agent-level query load. For: devs. The repo is a source on this row, not a separate TOOL row.

## Sources

- [seanmacavaney/flash-retr](https://github.com/seanmacavaney/flash-retr)
- [FlashRetrieve (arXiv 2612.04332)](https://arxiv.org/abs/2612.04332)
