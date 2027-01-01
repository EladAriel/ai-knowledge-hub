# PIPE-070: Pipeline: end-to-end — every added layer must beat the simple version on final answers

## Summary

Today's end-to-end angle, from the Dec 25 review: every added layer (graph, reranker, summaries) must beat the simple version on final answers, not just on search scores.

## Details

From a Dec 25 review (Practice of the day: end-to-end) (stage: end-to-end, after feedback & monitoring yesterday; next: ingestion). The review points to item 1 of the same review (GraphRAG without a graph database): on HotpotQA, search improved but answers didn't. This differs from earlier end-to-end angles such as PIPE-053 (build one thin slice first) and PIPE-062 ("forget" must work everywhere). The "hand it the page" eval from the same review is EVAL-080.

## Source notes

### Practice

- Every additional layer introduced into the pipeline, such as a graph, a reranker, or summaries, should outperform the simpler version when measured by the quality of the final answers. Better search scores alone are not sufficient.

### Example

- In the GraphRAG approach without a graph database, the additional layer improved search on HotpotQA, but did not improve the answers.

## Sources

- [GraphRAG Without a Graph Database (arXiv, Dec 24)](https://arxiv.org/abs/2612.40121)
