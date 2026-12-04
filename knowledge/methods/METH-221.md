# METH-221: When parallel subagents really help in code (Adopt-check)

## Summary

Delegating to subagents (Codex, Claude Code) doubles the cost, and it is not clear what you get back. On a random task the gain is only 1 to 5 points, at a cost of up to 3.8 times. Most of the gain is kept if you add to the single agent one sentence that tells it to check itself against the original program. On long runs, a clean session from time to time moves faster than continuing the existing chat. Why it matters: before you pay for a multi-agent architecture, it is worth trying a self-check and a clean session first. There is code, and a comparison at equal cost. Orchestration has come up before (November 13 and 15). Recommendation: Adopt-check. Effort: low.

## Details

Reported Nov 26.

## Sources

- [When parallel subagents help in code](https://arxiv.org/abs/2611.33893)
- [cogito233/subagent-study](https://github.com/cogito233/subagent-study)
