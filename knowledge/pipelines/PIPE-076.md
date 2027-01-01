# PIPE-076: Pipeline: retrieval & reranking — check how many misses a reranker could fix

## Summary

Today's retrieval angle, from the Dec 31 review: before upgrading your reranker, check how many misses it could actually fix. In a fact-checking study, reranking the top 50 helped a lot. Still, of 5,408 failures left, a perfect reranker could fix at most 718. Combining keyword and meaning-based search found answers to 9,418 claims that keyword search missed, but lost 3,478 that keyword search had found. Track both.

## Details

From a Dec 31 review (Practice of the day: retrieval & reranking) (devs; stage: retrieval & reranking, after permissions/ACL yesterday; next: agent/answer layer). This differs from PIPE-050 (the reranker is optional and has to prove itself): here the check is the upper bound of what a better reranker can fix, plus the answers hybrid search gains and loses.

## Source notes

### Practice

- Audience: developers.
- Before replacing or improving a reranker, determine how many retrieval failures a better reranker would actually be capable of correcting.

### Evidence

- A fact-checking study (arXiv, Dec 29) found that reranking the top 50 results provided a substantial benefit.
- However, 5,408 failures remained, and even a perfect reranker could have corrected no more than 718 of them.
- Combining keyword search with semantic search retrieved answers for 9,418 claims that keyword search had missed, but missed 3,478 answers that keyword search had retrieved.
- Measure both the answers gained and the answers lost.

## Sources

- [Fact-checking study (arXiv, Dec 29)](https://arxiv.org/abs/2612.46836)
