# METH-410: Stop agents from blindly "fixing" review warnings

## Summary

Problem: when a scanner or reviewer flags a PR, agents reflexively edit code, even for false alarms, reply "fixed" with no test, and silently break working code. Fix: require a two-step reply to every warning: first prove it applies here (if not, push back and skip); if fixed, attach the check output. Why: auditing 120 pre-merge concerns across 74 merged agent PRs, agents "fixed" likely false alarms almost as often as real bugs (34/57 vs 18/32). Only 15/55 fix claims matched merged code, 0/22 "fixed" replies cited a test, and 7 edits broke working code unnoticed (5 from false alarms). Preprint study, Dec 16. Tomorrow: add to your review-fix prompt: "First prove each comment applies (otherwise explain why and skip); for any fix, paste the exact check output."

## Details

Reported Dec 18 (processing agent output: PRs, review comments, CI).

## Sources

- [Audit of agent fixes to review concerns (arXiv 2612.25697)](https://arxiv.org/abs/2612.25697)
