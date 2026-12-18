# DEVX-106: MCP events in Claude Code (beta)

## Summary

Claude Code can now subscribe to events from MCP servers, which are the tool servers it connects to. When an event arrives, like a build finishing, Claude can act on it without you prompting it. To try it, start Claude Code v2.1.345 or later in a local terminal with `CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1`. It's opt-in on Pro, Max, and Ultra plans, and it may change. Only if your tools or CI can send MCP events: yes for an experiment, not for production yet. Example: a Python test run finishes on your CI server, and Claude Code picks up the failure and starts fixing it.

## Details

From the Claude changelog (Dec 15).

## Sources

- [MCP events in Claude Code](https://claude.com/changelog/mcp-event-subscriptions-in-claude-code)
