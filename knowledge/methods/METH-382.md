# METH-382: EnterpriseSaga: a real-size test company for enterprise RAG

## Summary

Most RAG benchmarks are small and clean. Real company knowledge is messy, spread over many systems, and changes over time. Solution: a made-up B2B SaaS company with 12 systems (Slack, Jira, docs and more), 18 months of history, 966 questions and 809,170 files. The open split (580 questions) and the corpus (776 MB) can be downloaded. Combined score: BM25 20.5, hybrid 25.5, hybrid + reranker 37.3, bash-style agent 45.9. When the reader is given the right files, it scores 96.2. Caveat: the paper was first submitted Oct 20, so it isn't new this week. Why it matters: the bottleneck is finding the right files, not the model. A reranker alone added about 11.8 points. Next: run your pipeline on about 50 open-split questions and compare with these numbers. Who adopts: architects, devs.

## Details

Reported Dec 17 (stage: ingestion).

## Sources

- [EnterpriseSaga paper (arXiv)](https://arxiv.org/abs/2612.25235)
- [Data and leaderboard](https://enterprisesaga-leaderboard.onrender.com/)
