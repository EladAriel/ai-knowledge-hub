# METH-221: When parallel subagents really help in code (Adopt-check)

## Summary

Delegating to subagents (Codex, Claude Code) doubles the cost, and it is not clear what you get back. On a random task the gain is only 1 to 5 points, at a cost of up to 3.8 times. Most of the gain is kept if you add to the single agent one sentence that tells it to check itself against the original program. On long runs, a clean session from time to time moves faster than continuing the existing chat. Why it matters: before you pay for a multi-agent architecture, it is worth trying a self-check and a clean session first. There is code, and a comparison at equal cost. Orchestration has come up before (November 13 and 15). Recommendation: Adopt-check. Effort: low.

## Details

Reported Nov 26.

Dec 11 update: a review of managing multiple agents repeats this study as item 1, "Fix the single agent before you add subagents". Fix: give one agent a self-check line ("before you stop, run the full test suite and compare against the spec") and start a fresh session from its notes when it keeps reworking the same code. In repository-building tasks, subagents raised hidden-test pass rates by only 1–5 points, at up to 3.8x the cost. On one hard task, the single agent stopped at 47%; with subagents it reached 77%, and with one self-check sentence alone it reached 75%. Fresh sessions made faster early progress than resumed ones. Restarting with subagents instead cost 1.3–5x more for no extra gain. Caveats: the sentence didn't carry over to another harness or benchmark, and the gain shrinks as models check their own work more. A Claude Code replication with Opus 5.5 showed similar patterns (preprint, Nov 2026). Next: add one "check before you stop" line to your Claude Code task brief; spawn subagents only when an agent stops checking too early or stalls. The same review's other items are new rows: METH-355 (split work by code clusters) and METH-356 (review same-type changes as groups).

## Sources

- [When parallel subagents help in code](https://arxiv.org/abs/2611.33893)
- [cogito233/subagent-study](https://github.com/cogito233/subagent-study)
