# METH-421: EvoLog: track doc changes in a log instead of rebuilding the index

## Summary

Problem: when company docs are edited, deleted or restored, RAG keeps pulling old facts. Solution: keep the original docs as they are. Record each change (update, delete, restore) in an "evolution log". At query time, use the log to drop evidence that is no longer valid, without rebuilding the index. Numbers: on the HoH benchmark, F1 is 75.13, which is 22.43 points above plain RAG (52.70). Against the best competing method, VersionRAG (70.46), the gain is only 4.67. On VersionQA, EvoLog scores slightly lower than VersionRAG (48.50 vs 49.06). Caveats: the paper is dated Nov 5 and only appeared on arXiv's new listings on Dec 21. No public code was found. The authors say their fixed search limits can miss evidence in long chains of revisions. Next: keep an append-only log of doc states (active, replaced, deleted) and check it right after retrieval. Who adopts: architects, devs.

## Details

Reported Dec 21 (stage: permissions/ACL). Related: METH-393 (the Monotonic Retrieval Paradox: supersedes links).

## Sources

- [EvoLog paper (arXiv)](https://arxiv.org/abs/2612.30707)
