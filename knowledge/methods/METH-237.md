# METH-237: Coding agents add unnecessary code that still passes tests (Adopt-check)

## Summary

Benchmarks check only that the tests pass, not that every change was actually needed. 7,660 successful fixes from 18 models were reviewed. On average 11% of the code is unnecessary, and 44.6% of that excess changes behavior beyond the fix itself. When the agent is asked to check itself, it finds 35.5% of the excess. Why it matters: extra code that passes tests is a regression risk, and code review misses it. This is a study with data, and still a preprint. Next step: Adopt-check, low effort. Add a "what in this change is unnecessary?" step and a change-size metric in evals. arXiv 2611.34875.

## Details

Reported Nov 29.

## Sources

- [Unnecessary code that still passes tests](https://arxiv.org/abs/2611.34875)
