# METH-414: Raise the bar for spawning subagents: keep narrow edits inline

## Summary

Problem: agents spawn helper subagents for simple edits, causing repeat searches, stale-path errors, and an idle main agent. Fix: have the main agent do focused search-and-edit work itself. Spawn subagents only for broad or independent parallel work, and keep the main agent moving while they run. Why: in a production A/B test, making delegation more selective cut tool failures per session by 23% (−27% search, −18% edit) and lowered P95 user wait time by 5% with no quality drop (company report). Tomorrow: add one rule to CLAUDE.md / Cursor rules: "Do narrow edits directly; spawn a subagent only for broad exploration or independent parallel work, and don't sit idle waiting."

## Details

Reported Dec 19 (managing multiple agents).

## Sources

- [GitHub Copilot CLI selective delegation](https://blog.github.com/ai-and-ml/how-we-made-github-copilot-cli-more-selective-about-delegation/)
