# METH-413: Use one coordinator thread, and put hard gates in CI, not local hooks

## Summary

Problem: juggling 3–5 separate agent tabs burns your attention on re-explaining rules and checking status. Fix: talk to one coordinator that spawns isolated cloud threads and reports only blockers and finished work. Keep must-pass checks in CI. Why: across 384 runs at 3–5 parallel tasks, a single coordinator cut modeled human attention 20–49% with frontier models (up to 68% with fast models) and kept attention flat as concurrency grew (preprint, simulated user). Cursor reports new Projects users merge 30% more PRs (company report). Watch out: Anthropic notes Claude Code Project cloud threads read root CLAUDE.md, not repo .claude/settings.json hooks or deny rules (company report, Dec 16). Tomorrow: test Claude Code Projects or Cursor Projects for 3–5 related tasks; keep shared rules in root CLAUDE.md and enforcement in GitHub CI.

## Details

Reported Dec 19 (managing multiple agents). Next step: audit any critical .claude/settings.json hook or deny rule and mirror it in GitHub CI if you use cloud threads. Related: DEVX-109 (same point about cloud project threads and hooks).

## Sources

- [Coordinator attention study (arXiv 2612.13801)](https://arxiv.org/abs/2612.13801)
- [Cursor Projects](https://cursor.com/blog/projects)
- [Claude Code best practices (Dec 16)](https://claude.dev/blog/rethinking-claude-code-best-practices/)
