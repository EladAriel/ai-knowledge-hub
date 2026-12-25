# METH-428: Rerankers don't understand "before" and "after": send both conflicting reports with clear dates

## Summary

Problem: when two saved reports disagree, we often trust the reranker (the model that reorders search results) to put the right one first. Numbers: on LongMemEval-S, the MemReranker-4B reranker raised accepted answers from 287 to 323 out of 470. But when only the dates of two conflicting reports were swapped, it passed 0 of 100 test pairs, and it picked the later report on 90 of them. Why it matters: "What was the policy in March?" can get today's policy, with full confidence. Fix tested: giving the model both reports helped, and adding the correct report label raised one model's score from 43/100 to 99/100. Next: when sources conflict, send both to the model with clear dates, instead of letting the reranker choose. No code found. Who adopts: devs.

## Details

Reported Dec 22 (stage: retrieval & reranking). The date-swap eval is EVAL-077, and the practice of measuring what reaches the model is PIPE-067. Related: METH-393 (the Monotonic Retrieval Paradox: old decisions keep winning) and PIPE-047 (facts get dates, not overwrites).

## Sources

- [Reranking conflicts paper (arXiv, Dec 18)](https://arxiv.org/abs/2612.30091)
