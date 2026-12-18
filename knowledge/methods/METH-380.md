# METH-380: A requirements checklist finds errors faster, but makes you overconfident

## Summary

A tidy report and a process that looks reasonable make you trust wrong results. Fix: lead with requirements → met / not met, plus the agent's assumptions. Then check one thing yourself before approving. Why: Microsoft Research tested a view of requirements plus assumptions. People found errors faster, but accuracy barely improved (effect size g = 0.18). When people accepted a wrong result, their confidence went up a lot (g = 0.85). People often defended a wrong answer by pointing to the agent's "reasonable" process. On wrong tasks, this view still caught the most errors: 65% vs 39% for a step-by-step flowchart view. Study (preprint, small sample). Tomorrow: before you approve a PR, run one requirement yourself (click, curl or test). Don't approve because the trace looks sensible.

## Details

Reported Dec 16.

## Sources

- [Requirements plus assumptions view (arXiv 2602.16844)](https://arxiv.org/abs/2602.16844)
