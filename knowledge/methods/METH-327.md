# METH-327: Agentic-Grep: ranked grep instead of an index (Pilot)

## Summary

RAG for code needs an index that has to be updated all the time, and plain grep returns a lot of noise. The fix: grep produces candidates, and a reranker orders them by the context of the current step. The reranker was trained on what the agent actually did next: what it opened, edited, and checked. On LocBench, cost fell to 40% of plain grep, with 42% fewer model calls. On SWE-bench Verified it solved the most issues with 10% fewer tokens. These are the authors' own results. The grep-instead-of-an-index topic returns after grepmem and Hatchery (6 December). Next: Pilot, medium effort. Effectiveness 3/5, hype 2/5.

## Details

Reported Dec 9.

## Sources

- [Agentic-Grep](https://arxiv.org/abs/2612.13150)
