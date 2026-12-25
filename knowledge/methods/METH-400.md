# METH-400: LazySweep (Mark Now, Sweep Later): clean context without breaking the cache (Pilot)

## Summary

Problem: shortening or deleting tool outputs in the middle of a session breaks the prefix cache (which makes tokens 10–50x cheaper) and sometimes makes the agent more expensive. Solution: separate marking dead tokens from actually deleting them (a "rent or buy" algorithm): leave them in the cache until the accumulated "rent" equals the cost of recomputing, then clean them all at once. Why it matters: across 7,215 sessions it got within 6.8% of the optimum, and across 5 SWE-bench Verified runs it kept the same accuracy (within 2 points), while immediate cleanup cost 1.6–2.3x more. A classic cache-aware implementation, authors' results only. Recurring topic: cache cost (after Frames the day before). Next: Pilot, low effort.

## Details

Reported Dec 18. Related: METH-384 (Frames).

Dec 23 update: the same numbers were reported again (within 6.8% of the hindsight optimum across 7,215 replayed sessions; immediate cleanup paid 1.6–2.3x more for input in 5 live SWE-bench Verified runs, solve rate within 2 points). The live runs used only two open models and two Python repos. Suggestion for a coding-agent harness: don't clean on every turn; accumulate the cache-read cost of dead tool results and clean once when it passes the recompute price, which matters only if the harness controls context editing. Before changing the cleanup policy, compute from existing logs how much was paid on cache reads of dead tool outputs.

## Sources

- [LazySweep (arXiv 2612.28038)](https://arxiv.org/abs/2612.28038)
