# METH-249: Reviewer habituation: the same person approves more agent PRs, comments less, and takes longer

## Summary

A within-reviewer study on the AIDev dataset followed 400 repeat reviewers and 11,429 reviews over seven months (arXiv 2606.22721, summarized at agentpatterns.ai). Approval rose from 30.1% to 36.8%, inline comments fell 22%, and median review latency rose 3.5×. The gap between a reviewer's first and tenth experience decile was +14.5 percentage points. Rising approvals with falling comments could mean trust, but the longer latency is the signal that this is habituation, not faster pattern recognition. Evidence: single longitudinal study, no independent replication.

## Details

Checked against the agentpatterns.ai page and its source paper. The page's recommended guards: rotate the reviewer of record on agent PRs; route high-risk diffs to a fresh reviewer; keep each PR smaller so inspection still pays; attach reverts to the person who approved them. The finding is a workshop preprint. Next: rotate who signs off on agent PRs, rather than asking the same reviewer to try harder.

## Sources

- [Reviewer habituation in agent PR review](https://agentpatterns.ai/code-review/reviewer-habituation-decay/)
- [Habituation at the Gate (arXiv 2606.22721)](https://arxiv.org/abs/2606.22721)
