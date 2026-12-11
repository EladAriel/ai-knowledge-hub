# METH-312: Make helpers cheap and read-only

## Summary

The main agent spends expensive tokens on searches, repeated commands and end-of-task loops. The fix: give it cheaper, read-only helpers for lookups and review. Why: same main model, with one change: access to cheaper, read-only helpers that close after each task. Median cost fell 13% on issue fixing and 45–83% on code review, with no significant change in quality. The savings came from the main agent repeating fewer commands and looping less at the end (arXiv 2612.02273, Dec 2026 preprint). Claude Code's docs show how to run its Explore helper on Haiku. Tomorrow: add `~/.claude/agents/explore.md` with `model: haiku` and `tools: Read, Grep, Glob`. It's one file and keeps working when models change.

## Details

The how-to for overriding Explore onto Haiku already lives on DEVX-079 (and DEVX-009); the new study numbers were also merged there. Docs: https://code.claude.com/docs/en/sub-agents

## Sources

- [Make helpers cheap and read-only](https://arxiv.org/abs/2612.02273)
- [Claude Code sub-agents docs (Explore on Haiku)](https://code.claude.com/docs/en/sub-agents)
