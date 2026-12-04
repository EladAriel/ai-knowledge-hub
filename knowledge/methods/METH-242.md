# METH-242: The Cost of Failure: errors left in the agent's history keep hurting later decisions

## Summary

When an action fails, the agent keeps the failed action and the error message in history, and they keep affecting later decisions. With no errors in history, success was 40.1%; when errors were 40% or more of the history, success fell to 6.7%. Inserting errors in a controlled test drops success 1.9–3.8 percentage points more than neutral text of the same length; deleting errors improves results. The authors also propose a training method, TFAS, that reduces the amount of errors by 26.5%–67.7%. Recommendation: Adopt as a check. Effort: low.

## Details

Reported Nov 30. Complements the Nov 14 paper (METH-164), which asked what to write about mistakes when you compact or hand off. The practical rule: compress errors that are already resolved, and leave the ones that are still open. Context management has also come up after 20 November and 26 November. Academic: tested only on an 8B model. Next: measure what share of context is errors, and summarize resolved errors. Term: ETD (Error Token Density).

## Sources

- [The Cost of Failure](https://arxiv.org/abs/2611.35727)
