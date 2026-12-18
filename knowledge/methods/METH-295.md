# METH-295: TraceMetis: turn a long agent run into a goal tree (Pilot)

## Summary

A log of hundreds of tool calls does not answer what the agent tried, what failed, and why it changed direction. TraceMetis (Tencent) turns existing logs (Claude Code, Codex, Cursor, Pi, Antigravity) into a goal tree that updates during the run. Every claim is linked to the raw actions. In a blind test with 14 users on 142 of their own sessions, 78.7% of the trees were found useful, and 86.8% on sessions of more than 450 actions. It fits agent-review UX and observability. The code is open but very new (0 stars). Recommendation: Pilot. Effort: low. Effectiveness 3/5, hype 2/5.

## Details

Reported Dec 5. Next: run it on a few of your own sessions. The repo is a source on this row, not a separate TOOL row.

Dec 12 update: a review of report formats has the same goal-tree idea, as a report format rather than a tool. Problem: a long run reads as one stream of actions, and steps for different goals are mixed together. Fix: the final report is a short tree: task → sub-goals → for each one, "set out to do X → got Y". Mark only the exceptions (failed, changed approach, caveat). Every line points to the command or file behind it. The same TraceMetis study is cited: 14 agent users judged goal trees built from 142 of their own sessions, 78.7% found the trees helpful, and 86.8% for sessions longer than 450 actions; trees with more goals and levels were preferred (small user study, preprint). Next: add one line to CLAUDE.md / AGENTS.md: "End long runs with a goal tree: goal → result, mark only the exceptions, cite the command or file for each line." The review's second item, the Off-plan block, is METH-357.

## Sources

- [TraceMetis (arXiv 2612.05953)](https://arxiv.org/abs/2612.05953)
- [Tencent/TraceMetis](https://github.com/Tencent/TraceMetis)
