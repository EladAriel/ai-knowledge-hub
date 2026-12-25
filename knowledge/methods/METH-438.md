# METH-438: LLM judges agree with each other, not necessarily with humans (Adopt)

## Summary

Problem: when several judge models agree, people tend to assume they are right. Solution: a new measure (SDP) that estimates how much of the agreement between them is not explained by human preference. Numbers: in 5 of 7 benchmarks, the agreement not explained by human preference was 19–48%. None of 5 common fixes helped consistently. Why it matters: adding judges does not replace human labeling. Caveat: the measure assumes the human labelers have no shared bias. Next: Adopt, low-medium effort: label a sample with at least 2 people per item, and calibrate the score threshold against it.

## Details

Reported Dec 23.

## Sources

- [LLM judge agreement study (arXiv 2612.36354)](https://arxiv.org/abs/2612.36354)
