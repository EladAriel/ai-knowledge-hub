# METH-381: Decide what needs your approval with fixed rules, not an AI judge

## Summary

Approval prompts pile up, and it's tempting to let a model decide which steps are "safe". Fix: set fixed ask/allow rules per command type. Move the types you always say yes to into allow. Why: a study replayed 1,540 real approval requests (13 users, 85 days). The best AI judge would have skipped 33% of approvals, but it also let through 13% of the requests humans had declined. No model could skip a real share without letting some declined ones through. How often people said no ranged from 2% to 89% depending on the task type, so the task type is the signal to use. Company case study (preprint, one platform, not coding). Tomorrow: in `.claude/settings.json`, keep `ask` for push, deploy, migrations and secrets, and move your routine commands (tests, lint, reads) into `allow`.

## Details

Reported Dec 16. This study reinforces an existing direction: fixed ask/allow rules per command are better than an AI judge deciding approvals.

## Sources

- [Fixed ask/allow rules vs an AI approval judge (arXiv 2612.21585)](https://arxiv.org/abs/2612.21585)
