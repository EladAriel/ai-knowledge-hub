# METH-313: Watch status, not transcripts

## Summary

With several sessions open, you miss moments when an agent needs your input, and switching between them costs focus. The fix: use one board with three states (running, needs you, done) and a short summary for each agent so you can jump back in fast. Only open the ones that need you. Why: in a study of 16 developers, a board like this raised the number of tickets finished by 63% on short tasks. People also ran one more agent at their peak, with less effort tracking them. They did not feel more in control of steering agents (ParallelPilot, arXiv 2609.33113, small study). Watching 11 professional developers at work showed they spent 33.4% of their time writing prompts and checking output (arXiv 2610.33588). Tomorrow: start independent tasks from `claude agents` (agent view, a research preview). It shows running, needs input and done for each session.

## Details

Docs: https://code.claude.com/docs/en/agent-view. Next steps from the review: (1) add the Haiku Explore helper (5 minutes) — see METH-312 / DEVX-079; (2) on your next big task, let helpers plan while one agent writes the code, and compare cost with `/cost`; (3) run 2–3 independent tasks through `claude agents` this week.

## Sources

- [Watch status, not transcripts (ParallelPilot)](https://arxiv.org/abs/2609.33113)
- [Developers spent 33.4% of time writing prompts and checking output](https://arxiv.org/abs/2610.33588)
- [Claude Code agent view docs](https://code.claude.com/docs/en/agent-view)
