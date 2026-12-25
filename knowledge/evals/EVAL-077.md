# EVAL-077: Eval: date swap

## Summary

Under a day (Dec 22). Take 10 pairs of conflicting facts that have dates. Ask for the earlier fact and for the later fact. Then swap only the dates and ask both again. A pair passes only if all 4 answers are right.

## Details

The Dec 22 eval to try (stage: retrieval & reranking). It goes with METH-428: the MemReranker-4B reranker passed 0 of 100 test pairs when only the dates of two conflicting reports were swapped. Unlike EVAL-055 (changed-fact test), which checks whether a changed fact keeps its dates, this checks whether the system follows the dates when two sources disagree.

## Sources

- [METH-428: Rerankers don't understand "before" and "after": send both conflicting reports with clear dates](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/methods/METH-428.md)
