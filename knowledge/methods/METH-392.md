# METH-392: Losing Track of Sources: revocation bugs in Graphiti, Mem0 and Cognee

## Summary

Problem: when a company revokes a doc or chat, the merged memory either keeps deleted claims or erases facts that other sources still support. Findings: in 40 two-source cases, Graphiti leaked revoked claims through shared summaries. Mem0 dropped claims that were still supported, because it kept only the first writer's tag. Cognee showed neither error at the tested retrieval level. Fix tested: storing the set of supporting sources for each claim fixed the loss in Mem0, unless one record merged claims that needed different decisions. Why it matters: "delete by source ID" isn't safe if your memory store merges facts across sources. Next: store a list of supporting source IDs on each claim, not a single `source_id`. Who adopts: architects, devs.

## Details

Reported Dec 18 (stage: parsing/chunking). Suggested action: check that deletion really works in your memory store (medium effort). The 40 cases are simulated only, and the paper was accepted to ACM SAC 2027. Cases and scoring tool: ronin207/02-memory-support (no license, no README). Related: METH-324 (deleted docs keep living in agent memory), PIPE-062 ("forget" must work everywhere) and EVAL-057 (revocation-lag test).

## Sources

- [Revocation paper (arXiv)](https://arxiv.org/abs/2612.28144)
- [Cases and scoring tool](https://github.com/ronin207/02-memory-support)
