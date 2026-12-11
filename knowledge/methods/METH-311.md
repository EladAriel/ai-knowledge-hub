# METH-311: Use extra agents for planning, not for writing code

## Summary

Running more agents in parallel feels faster, but it costs more and leaves you more pieces to stitch together. The fix: let a few helpers explore and plan. One strong agent writes and checks the code. Skip parallel subagents on small, well-defined tasks. Why: on long software tasks, teams of agents beat a single agent but cost 3–7x more. When the lead agent handed off only the planning, it got the same result at half the cost of handing off everything. Cheap planner models recovered 47.5% of the gain for 13.9% of the extra cost. Cheap implementer models made results worse. Past four implementers there was no gain, only more files to merge (arXiv 2610.17471). A second study ran Claude Code, Codex and Kimi Code 2,124 times. Built-in parallel subagents used 1.41–3.31x more tokens and gave little or negative gain on small, well-defined tasks (arXiv 2610.10263). Strength: two studies, preprints, not peer reviewed. Tomorrow: on small tasks, tell Claude Code "no parallel subagents." On big ones: "fan out to explore and plan, then you alone implement."

## Details

## Sources

- [Use extra agents for planning, not for writing code](https://arxiv.org/abs/2610.17471)
- [Parallel subagents: little or negative gain on small tasks](https://arxiv.org/abs/2610.10263)
