# PIPE-067: Pipeline: retrieval & reranking — measure what reaches the model, not only what is found

## Summary

The retrieval angle (Dec 22): finding the right page isn't enough if the token limit cuts it before the model sees it. Log both numbers, "found" and "delivered to the model".

## Details

In the Dec 22 reranking-conflicts paper (METH-428), widening the candidate pool from 12 to 80 pages raised how often the right page was found, from 91.7% to 100%. But the share that fit inside the 2,048-token limit fell from 66.7% to 62.7%. This differs from earlier retrieval angles (PIPE-004, PIPE-013, PIPE-022, PIPE-031, PIPE-040, PIPE-050, PIPE-059), which were about phased ranking, a flexible budget, sending only the top passages, whether the reranker earns its place, and giving the reranker the whole goal. The date-swap eval is EVAL-077.

## Sources

- [Reranking conflicts paper (arXiv, Dec 18)](https://arxiv.org/abs/2612.30091)
