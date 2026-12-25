# METH-393: The Monotonic Retrieval Paradox: why old decisions keep winning

## Summary

Problem: later Slack or ticket updates cancel earlier decisions, but similarity search never lowers an old message's score. Numbers: an LLM-extraction memory caught the update on all 30 single-update cases, yet still served an outdated value in 46% of conversations with 8 related updates. Solution: store explicit "supersedes" links and check them before the answer is written. Why it matters: freshness filters alone won't stop agents from citing policies that were replaced. Next: tag policy and decision updates with a `supersedes_id` field when they're written. Who adopts: product, architects, devs.

## Details

Reported Dec 18 (stage: parsing/chunking). In short: in RAG memory, a cancelled commitment keeps its high score and beats the newer update (46% errors). Audit repo: cjwu/mrp (no license file). Related: PIPE-051 (freshness gate before every answer).

## Sources

- [MRP paper (arXiv)](https://arxiv.org/abs/2612.28115)
- [Audit repo (no license file)](https://github.com/cjwu/mrp)
