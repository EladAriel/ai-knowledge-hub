# DEVX-135: Linear Workbench: one place for agents waiting for a decision

## Summary

What it is: a beta interface announced on Dec 17, 2026, for running local and cloud agents in parallel (Codex, Cursor, Devin or an independent agent) and reviewing the diff next to the conversation. Why it helps: sessions waiting for a review or a decision are highlighted, and the rest can be snoozed. A Linear agent session also has 6 states, including awaitingInput and stale. According to Anthropic research, in 71% of the cases where Claude Code stopped on its own initiative, it asked for a choice, clarification, access or approval. This is a share of the stops, not of the tasks. In practice: even without Linear, set up a coding-agent harness so that an agent that stops writes one question in an issue and marks it with a fixed label, creating one queue of everything waiting for a person.

## Details

From a Dec 31 review. Evidence: company report (Linear) and practitioner (Akmatori). Suggested next step: add to the harness a single queue for questions from agents, with one label for every model. Related: METH-413 (one coordinator thread).

## Source notes

### Overview

- Linear Workbench is a beta interface, announced on Dec 17, 2026, for running local and cloud agents in parallel. These can be Codex, Cursor, Devin, or an independent agent. The diff can be reviewed alongside the conversation.
- Sessions that are waiting for a review or a decision are highlighted, and the remaining sessions can be snoozed.
- A Linear agent session has 6 states, including `awaitingInput` and `stale`.

### Research context

- According to Anthropic research, in 71% of the cases where Claude Code stopped on its own initiative, it was asking for a choice, a clarification, access, or approval. This percentage is a share of the stops, not of the tasks.
- Evidence comes from Linear (company report) and Akmatori (practitioner).

### In practice

- Even without Linear, configure a coding-agent harness so that an agent which stops writes a single question in an issue and marks that issue with a fixed label. This creates one queue containing everything that is waiting for a person.

### Next steps

- Search for `pull_request_target` in the workflows of public repositories → switch those workflows to `pull_request`, or define a narrow policy.
- Add a unified queue for agent questions to the harness, using one label across all models.

## Sources

- [Linear Workbench](https://linear.app/workbench)
- [Linear agent session states](https://linear.app/developers/agent-interaction)
- [Anthropic: measuring agent autonomy](https://www.anthropic.com/research/measuring-agent-autonomy)
- [Akmatori: agent workflows board](https://akmatori.com/blog/agent-workflows-board-linear-jira-github-projects)
