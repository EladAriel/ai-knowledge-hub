# METH-345: When the gate before a tool call crashes, the action usually goes through (Adopt)

## Summary

A hook that checks every tool call is software, and software can crash, hang, or return broken output. Finding: 8 agent environments were tested (Claude Code, Codex CLI, Pi, OpenCode and others) over 1,498 runs. In 4 failure modes, in each of the 6 main environments, the action goes through in 100% of cases. Other failure modes behave differently from one environment to another. Why it matters: if your gate crashes, the dangerous action may go through. These are the authors' results only. This continues the agent-control topic (Chaperone on Dec 9, TagOut on Dec 4). Recommendation: Adopt, low effort. Check that your gate blocks when it crashes.

## Details

Reported Dec 11. Related work: a test that every gate failure really stops the run.

## Sources

- [arXiv 2612.16477](https://arxiv.org/abs/2612.16477)
