# METH-356: Review same-type changes as groups, not PR by PR

## Summary

When several agents make the same kind of change, you review the same edit over and over. Fix: group identical edits, review one example per group, and look closely only at the exceptions. Why: Microsoft's Compose grouped 4,036 edits across 350 repos into 11 groups for review. 285 repos passed build and regression checks on the first pass, and two more rounds finished the rest (company report, Microsoft, Dec 2026). Tomorrow: after a batch of agent PRs, ask one read-only agent to list groups of identical edits with one diff link each, plus the outliers.

## Details

Reported Dec 11 (managing multiple agents).

## Sources

- [Microsoft Compose (arXiv 2612.06202)](https://arxiv.org/abs/2612.06202)
