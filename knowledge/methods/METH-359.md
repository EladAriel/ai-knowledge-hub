# METH-359: RDR: one search model for multi-step questions

## Summary

Questions that take several hops, like "who owns the service that broke ticket X?", usually need a different retriever setup for each kind of search. Solution: one 8B model takes the goal plus what it has found so far, picks the next search, builds a small search tree, and ranks all the evidence it gathered. Numbers: they report Recall@5 of 80.14 on MuSiQue and 25.28 on BrowseComp+, beating the encoders and multi-hop retrievers they tested. Why it matters: it could replace hand-built "search again" loops in an agent. Next: try it on 10 of your real multi-hop questions. At 8B parameters, it needs a GPU. Who adopts: architects and devs.

## Details

Reported Dec 14. Code: UKPLab/RecursiveDenseRetrieval; model: UKPLab/RDR-8B; both Apache-2.0.

## Sources

- [RDR paper (arXiv)](https://arxiv.org/abs/2612.18472)
- [RDR code (Apache-2.0)](https://github.com/UKPLab/RecursiveDenseRetrieval)
- [RDR-8B model (Apache-2.0)](https://huggingface.co/UKPLab/RDR-8B)
