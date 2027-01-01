# PIPE-074: Pipeline: indexing — compare vector size and precision under a memory limit

## Summary

Today's indexing angle, from the Dec 29 review: a model's default vector size is rarely the best use of memory. Set a memory limit and compare 2–3 combinations of vector size and precision on your own questions. More dimensions with lower precision can win. Repeat when your data grows or changes.

## Details

From a Dec 29 review (Practice of the day: indexing) (stage: indexing, after enrichment yesterday; next: permissions/ACL). Source: Bit-aware scaling paper (updated Dec 24). This differs from PIPE-029 (choose vector compression by testing on your own data), which tunes compression alone; this practice compares vector size and precision together under a memory limit.

## Source notes

### Practice

- Audience: architects and developers.
- The default dimensionality of a model's vectors seldom uses memory in the most effective way.

1. Define a limit on memory usage.
2. On your own questions, compare 2–3 combinations of vector dimensionality and numeric precision.
3. Repeat the comparison whenever your data increases in size or changes.

A configuration with more dimensions and lower precision may give the best results.

## Sources

- [Bit-aware scaling paper (updated Dec 24)](https://arxiv.org/abs/2612.05551)
