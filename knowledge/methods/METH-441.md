# METH-441: Cap AI review comments and compare models at low effort

## Summary

Problem: higher reasoning effort looks better mainly because the reviewer posts more comments, so you read more. Fix: set a comment limit before each review, and try models at low effort first. Why it matters: Salesforce tested seven models on 150 benchmark PRs plus 180 open-source PRs. Without a limit, three of four models found more known bugs at high effort, but posted more comments; the gains vanished when comment counts were matched. Under a two-comment limit, high effort raised the cost per matched bug for all five models. At low effort, Claude Haiku 5.5 matched 68 known bugs vs 73 for Sonnet 5.5, at one-twelfth the cost per match (preprint, single-author company study). Next: add to your review prompt or `.cursor/BUGBOT.md`: "Report at most 2 findings, most serious first."

## Details

Reported Dec 22 (processing agent output).

## Sources

- [Salesforce AI review effort study (arXiv 2612.25690)](https://arxiv.org/abs/2612.25690)
