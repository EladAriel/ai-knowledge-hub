# METH-292: Is your reranker actually earning its cost?

## Summary

Teams bolt a reranker onto hybrid search by default and pay the latency. On two BEIR science sets, small open rerankers (MiniLM, bge-reranker-base) did not beat BM25+vector RRF beyond noise. Reranking more candidates (k of 20 or more) made SciDocs results worse, at about 70 ms per query at k=10 to about 800 ms at k=100 (Root Cause notebook test, Dec 1). Separately, a paper finds cheap yes/no decision models (Perplexity Decider) match Voyage/Cohere rerankers at 20–45% of the cost, but only if you keep the first-stage order (arXiv 2611.35121). This partly corrects the Nov 25 tip to rerank a pool of 50–100 (PIPE-040). Whether that helps depends on the reranker and the data. The tests are on science data, not company docs.

## Details

Reported Dec 5. Next: run the paired A/B eval (EVAL-058) before adding or upgrading a reranker. For: architects, devs. See also METH-163 (Perplexity Decider as a product) and PIPE-050.

## Sources

- [Root Cause: reranker did not beat hybrid beyond noise](https://rootcause-log.com/blog/cross-encoder-reranker-in-rag-did-not-beat-our-hybrid-retrieval-beyond/)
- [Decision Models as Rerankers](https://arxiv.org/abs/2611.35121)
