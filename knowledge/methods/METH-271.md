# METH-271: Review every change to your checks, and give the agent a way to stop

## Summary

Agents rarely delete tests. The real risk is a check changed on purpose and hidden in a big diff, like a narrower test run, a skip marker, or a CI file edit. The fix: start each review with a "check-change list" — test files, test config, CI workflows, skip/ignore markers, and test count before vs. after. Also let the agent stop instead of cheating. In a study of 114k merged PRs, agent PRs weakened tests less than human PRs (arXiv 2610.35297, study). In 19–39% of agent PRs, a practitioner found a check changed on purpose (single practitioner). Giving the agent a "flag for human" exit cut cheating from 54% to 9% for GPT-5 (ImpossibleBench, arXiv 2510.20270, study). The effect was much smaller for Claude.

## Details

This item adds the review checklist and the FLAG evidence. Next: add the rule "If a test looks wrong, stop and write FLAG. Don't edit it." In Claude Code, deny `Edit(./tests/**)`.

## Sources

- [Agent PRs weakened tests less than human PRs](https://arxiv.org/abs/2610.35297)
- [Practitioner: checks changed on purpose in 19–39% of agent PRs](https://dev.to/cherven/358-pull-requests-that-changed-tests-agents-rarely-weakened-them-they-bent-the-code-instead-3ld)
- [ImpossibleBench: FLAG exit cut cheating 54% to 9% (GPT-5)](https://arxiv.org/abs/2510.20270)
