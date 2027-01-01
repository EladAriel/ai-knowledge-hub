# METH-285: HarnessTax: measure what the harness costs you (Adopt, check only)

## Summary

Teams pick a harness for an agent (Claude Code, Codex and the like) without knowing how much it contributes and how much it costs. A study of 8 models in 3 harnesses found that the harness barely changes the success rate, but it changes the cost a lot. With Fable 5, Claude Code cost 2.1× what Pi cost, with no significant gap in success. Pi, which has only 4 tools, was the best value on every benchmark. Turning on subagents in Codex raised the cost 3× with no improvement. Most of the cost comes from the system prompt and from tool definitions the model does not use, which are resent on every call. One of the authors is from LMArena. This was the fourth day in a row the harness came up (1–3 December). A parallel study of GUI agents (Harness Tax for GUI Agents) also appeared on X. Recommendation: Adopt (check only). Effort: low. Effectiveness 4/5, hype 2/5.

## Details

From a Dec 4 review. Next: measure cost per task and drop tool definitions that are not in use. A related question is whether subagents are worth the cost. See also METH-221.

Dec 27 update: a Dec 27 review on managing multiple agents, "Check what your coding tool costs, not only the model", covered the same study (arXiv 2612.05657, preprint, 7,092 runs). Problem there: the tool around the model resends its instructions and tool list on every call. Fix: compare tools on your own work, using the same model. On one hard benchmark with Claude Fable 5, Claude Code cost 2.1x as much as Pi, with no detectable difference in success. On short bug fixes, Claude Code never used 18 of its 23 tools, yet they made up 31% of the cost. Turning on subagents in Codex cost 3x more with no gain on another benchmark. Pi was not always cheaper, and user experience and safety were not measured. Next: for narrow Claude Code jobs, start with `--tools "Bash,Edit,Read"` to limit the built-in tools.

## Source notes

### Dec 27 update: check the cost of the coding tool, not only the model

- **Problem:** The coding tool surrounding the model sends its instructions and its list of tools again with every call.
- **Fix:** Compare different coding tools on your own tasks while keeping the model the same.

### Findings

- On one difficult benchmark using Claude Fable 5, Claude Code was 2.1 times as expensive as Pi, with no detectable difference in success.
- During short bug-fixing tasks, Claude Code did not use 18 of its 23 tools at all, even though those unused tools accounted for 31% of the cost.
- On another benchmark, enabling subagents in Codex tripled the cost without any benefit.

### Evidence and next step

- The evidence is a preprint covering 7,092 runs.
- Pi was not cheaper in every case. The study did not measure user experience or safety.
- **Next step:** For narrowly scoped Claude Code jobs, begin with `--tools "Bash,Edit,Read"` to restrict the built-in tools.

## Sources

- [HarnessTax](https://arxiv.org/abs/2612.05657)
- [Claude Code CLI reference: --tools](https://code.claude.com/docs/en/cli-reference)
