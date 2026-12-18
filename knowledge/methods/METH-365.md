# METH-365: Two or three cheaper reviewers that vote beat one strong reviewer

## Summary

A single AI reviewer misses bugs at random and has its own model's blind spots, and minor nitpicks bury the real findings. Fix: run 2–3 independent reviewers, from different model families if you can. Keep a finding only if 2 or more flag it, or if a checker proves it with file:line. Show yourself only the critical ones. Why: GitHub found that at $3 per PR, mixing GPT-6.1 Sol and Claude Opus 5.5 caught 66.2% of critical bugs vs 61.3% for a single model. Their tiers were tuned in online tests on 1.4M PRs, and on Dec 9 GitHub added a "high severity only" filter. Strength: company report. Tomorrow: have Bugbot and a Claude review subagent review the same PR, then ask: "Keep only the findings both flagged, or ones you can prove with file:line." Use the cheap setup while iterating and the full one close to merge.

## Details

Reported Dec 14 (processing agent output).

## Sources

- [GitHub on mixed-model review](https://blog.github.com/ai-and-ml/github-copilot/more-agents-fewer-blind-spots-inside-github-copilot-code-review/)
- [GitHub severity filter changelog](https://blog.github.com/changelog/2026-12-09-filter-comments-by-severity-in-copilot-code-review-ga/)
