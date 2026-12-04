# METH-224: ConTra: cheaper contextual retrieval

## Summary

Once a doc is split into chunks, a chunk loses who or what it is about. For example, "the limit is 40 MPa" doesn't say which part. Search then misses it. A small 2B model, trained for this job, writes one short context line for each chunk when the index is built. That replaces asking a big model about every chunk, which is Anthropic's method. It beat a 9B prompted baseline by up to 3.15 points, and indexed short docs 7.7 times faster. Why it matters: your engineering reports are full of chunks that only make sense with their section and part name. Next step: try it on 50 chunks from one report, and compare it with plain section-path prefixes. The repo is new, with 6 stars and no license file, so use it for research only. For: devs. arXiv 2611.34366.

## Details

Reported Nov 27. Complements the section-path prefix practice in PIPE-036, and the earlier contextual-note practice in PIPE-009.

## Sources

- [ConTra: cheaper contextual retrieval](https://arxiv.org/abs/2611.34366)
- [SStan1/ConTra](https://github.com/SStan1/ConTra)
