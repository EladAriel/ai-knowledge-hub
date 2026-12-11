# METH-285: HarnessTax: measure what the harness costs you (Adopt, check only)

## Summary

Teams pick a harness for an agent (Claude Code, Codex and the like) without knowing how much it contributes and how much it costs. A study of 8 models in 3 harnesses found that the harness barely changes the success rate, but it changes the cost a lot. With Fable 5, Claude Code cost 2.1× what Pi cost, with no significant gap in success. Pi, which has only 4 tools, was the best value on every benchmark. Turning on subagents in Codex raised the cost 3× with no improvement. Most of the cost comes from the system prompt and from tool definitions the model does not use, which are resent on every call. One of the authors is from LMArena. This was the fourth day in a row the harness came up (1–3 December). A parallel study of GUI agents (Harness Tax for GUI Agents) also appeared on X. Recommendation: Adopt (check only). Effort: low. Effectiveness 4/5, hype 2/5.

## Details

Reported Dec 4. Next: measure cost per task and drop tool definitions that are not in use. See also METH-221.

## Sources

- [HarnessTax](https://arxiv.org/abs/2612.05657)
