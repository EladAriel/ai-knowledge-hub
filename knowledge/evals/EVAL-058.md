# EVAL-058: Eval: paired A/B of the reranker, with a noise check

## Summary

Half a day (Dec 5). Run the same 100–300 golden questions through search with and without the reranker. For each question, record the score difference. Count wins, losses, and ties, and bootstrap a 95% interval. Only ship it if the interval excludes 0 and the extra latency is acceptable. A public notebook is a ready template, sized for a T4 GPU.

## Details

What it catches: a reranker that looks better on average but does not beat noise, or one whose latency is not worth the gain.

Complements the retrieval practice in PIPE-050. Related: EVAL-048 is a depth sweep of pool size, not a with-vs-without test of the reranker itself. The template is at github.com/Tech-Athletes/open-notebooks (rag_retrieval_reranker.ipynb).

## Sources

- [Public reranker A/B notebook](https://github.com/Tech-Athletes/open-notebooks/blob/main/rag_retrieval_reranker.ipynb)
- [Root Cause notebook test](https://rootcause-log.com/blog/cross-encoder-reranker-in-rag-did-not-beat-our-hybrid-retrieval-beyond/)
