# METH-472: Make blocking review comments survive a challenge

## Summary

Problem: false alarms teach you to ignore the reviewer. Fix: give each blocking comment to a second agent whose only job is to disprove it. It sees the finding, not the first agent's reasoning. Refuted or unclear → dropped. Why it matters: Stream also runs the PR's code in a sandbox to back up findings. In one week and 998 PRs, authors fixed 90% of blocking findings, and 6% were noise. Median cost: $0.86 per PR. Caveat: company report from a vendor promoting its own agent tools. It doesn't isolate the effect of the second agent. Try: in Claude Code or Cursor, send only the blocking findings to a fresh read-only subagent: "Try to prove this wrong. Run the code if you can."

## Details

From a Dec 26 review on processing agent output.

## Source notes

### Problem and fix

- **Problem:** Repeated false alarms cause people to start ignoring the reviewer.
- **Fix:** Pass every blocking comment to a second agent with a single task: to refute it. This second agent receives the finding itself, without the first agent's reasoning.
- If the finding is refuted or remains unclear, discard it.

### Findings

- Stream additionally executes the pull request's code in a sandbox to support its findings.
- Over one week covering 998 pull requests, authors fixed 90% of blocking findings, and 6% of the findings were noise.
- The median cost was $0.86 per pull request.
- Caveat: this is a report from a company promoting its own agent tools, and it does not separate out the effect of the second agent.

### Try it

- In Claude Code or Cursor, forward only the blocking findings to a new read-only subagent with the instruction: "Try to prove this wrong. Run the code if you can."

## Sources

- [Stream: an AI code reviewer that proves every finding](https://getstream.io/blog/ai-code-review-agent/)
