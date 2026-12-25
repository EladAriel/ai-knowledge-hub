# METH-443: AI reviewers notice missing tests, but miss weak tests

## Summary

Problem: tests can run without checking the changed behavior, and AI review often misses it. Fix: check yourself whether the changed tests would fail if the behavior broke. Why it matters: FineCR has 500 actionable review comments from 240 PRs in 10 Python repos. Three models raised every reviewer issue in only 25.8–45.8% of cases. Asking for tests was their easiest review type (59.2–67.3%); checking that tests really verify the behavior was among the hardest (13.3–23.3%) (preprint). Next: ask a fresh session: "For each changed test, would it fail if the new behavior were broken? Quote the assertion."

## Details

Reported Dec 22 (processing agent output).

## Sources

- [FineCR (arXiv 2612.01019)](https://arxiv.org/abs/2612.01019)
